# Design Document: Conversational Database Dashboard

## Overview

The Conversational Database Dashboard is a three-tier web application that provides natural language query capabilities over SQL databases. The system architecture consists of:

1. **Frontend Layer**: React-based single-page application providing the user interface
2. **Backend API Layer**: Python Flask REST API handling authentication, query processing, and database operations
3. **Data Layer**: User database (for auth/config) and connected target databases (MySQL/PostgreSQL)

The core workflow is:
1. User submits a natural language question through the web interface
2. Backend authenticates the request and validates user permissions
3. Query Engine uses an LLM (via LangChain) to generate SQL from the natural language input
4. Query Executor validates and executes the SQL against the target database
5. Results are formatted and returned to the user with visualizations
6. All actions are logged to the audit trail

**Key Design Decisions:**

- **LangChain Integration**: Use LangChain's SQL chain with few-shot learning for query generation rather than building custom prompt engineering
- **Security-First**: All queries are validated before execution; only SELECT statements allowed
- **Stateless API**: JWT-based authentication enables horizontal scaling
- **Schema Caching**: Database schemas are cached to reduce metadata queries
- **Async Query Processing**: Long-running queries use async execution to prevent blocking

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Dashboard]
        Auth[Auth Context]
        API_Client[API Client]
    end
    
    subgraph "Backend API Layer"
        Gateway[API Gateway]
        Auth_Service[Authentication Service]
        Query_Service[Query Service]
        DB_Service[Database Service]
        Audit_Service[Audit Service]
    end
    
    subgraph "AI Layer"
        LLM[LLM Provider<br/>Groq/OpenAI]
        Query_Engine[Query Engine<br/>LangChain]
        Vector_Store[Vector Store<br/>FAISS]
    end
    
    subgraph "Data Layer"
        System_DB[(System DB<br/>Users/Config)]
        Target_DB1[(Target DB 1<br/>MySQL)]
        Target_DB2[(Target DB 2<br/>PostgreSQL)]
    end
    
    UI --> API_Client
    API_Client --> Gateway
    Gateway --> Auth_Service
    Gateway --> Query_Service
    Gateway --> DB_Service
    
    Query_Service --> Query_Engine
    Query_Engine --> LLM
    Query_Engine --> Vector_Store
    Query_Service --> Target_DB1
    Query_Service --> Target_DB2
    
    Auth_Service --> System_DB
    DB_Service --> System_DB
    Audit_Service --> System_DB
    
    Query_Service --> Audit_Service
```

### Component Responsibilities

**Frontend Layer:**
- **React Dashboard**: Renders UI, manages local state, handles user interactions
- **Auth Context**: Manages JWT tokens, user session, role-based UI rendering
- **API Client**: Centralized HTTP client with interceptors for auth headers and error handling

**Backend API Layer:**
- **API Gateway**: Routes requests, applies rate limiting, handles CORS
- **Authentication Service**: Validates credentials, issues JWT tokens, enforces RBAC
- **Query Service**: Orchestrates query generation, validation, execution, and result formatting
- **Database Service**: Manages database connections, schema extraction, connection pooling
- **Audit Service**: Logs all queries and system events to audit trail

**AI Layer:**
- **LLM Provider**: External AI service (Groq, OpenAI, Azure OpenAI) for query generation
- **Query Engine**: LangChain SQL chain that generates SQL from natural language
- **Vector Store**: FAISS vector database storing few-shot examples for semantic retrieval

**Data Layer:**
- **System DB**: PostgreSQL database storing users, roles, connections, audit logs, query history
- **Target Databases**: User's MySQL/PostgreSQL databases being queried

## Components and Interfaces

### 1. Authentication Service

**Purpose**: Manage user authentication and authorization

**Interface:**
```python
class AuthenticationService:
    def authenticate(email: str, password: str) -> AuthToken
    def authenticate_oauth(provider: str, token: str) -> AuthToken
    def validate_token(token: str) -> User
    def refresh_token(refresh_token: str) -> AuthToken
    def check_permission(user: User, resource: str, action: str) -> bool
    def enable_mfa(user_id: str, method: str) -> MFASecret
    def verify_mfa(user_id: str, code: str) -> bool
```

**Implementation Notes:**
- Use bcrypt for password hashing with cost factor 12
- JWT tokens include user_id, role, and expiration (24 hours)
- Refresh tokens valid for 30 days, stored hashed in database
- OAuth integration uses standard OAuth 2.0 authorization code flow
- MFA uses TOTP (Time-based One-Time Password) algorithm
- Permission checks use role-based access control matrix

### 2. Query Engine

**Purpose**: Translate natural language to SQL using AI

**Interface:**
```python
class QueryEngine:
    def __init__(llm_provider: LLMProvider, vector_store: VectorStore)
    def generate_sql(question: str, schema: DatabaseSchema, 
                     few_shots: List[FewShotExample]) -> GeneratedQuery
    def add_few_shot_example(example: FewShotExample) -> None
    def get_relevant_examples(question: str, k: int) -> List[FewShotExample]
```

**Implementation Notes:**
- Use LangChain's SQLDatabaseChain with custom prompt template
- Semantic similarity search uses sentence-transformers/all-MiniLM-L6-v2 embeddings
- Few-shot examples selected using cosine similarity (top-k=5)
- Prompt includes: database schema, few-shot examples, question, output format instructions
- Temperature set to 0.2 for deterministic SQL generation
- Max tokens limited to 500 to prevent excessive generation

**Prompt Template Structure:**
```
You are a MySQL/PostgreSQL expert. Given a database schema and question, generate valid SQL.

Database Schema:
{schema}

Example Questions and Queries:
{few_shot_examples}

Rules:
- Only use SELECT statements
- Limit results to 1000 rows unless specified
- Use proper JOIN syntax for relationships
- Return only the SQL query, no explanations

Question: {question}
SQL Query:
```

### 3. Query Executor

**Purpose**: Validate and execute SQL queries safely

**Interface:**
```python
class QueryExecutor:
    def execute_query(sql: str, connection: DatabaseConnection, 
                      timeout: int = 30) -> QueryResult
    def validate_query(sql: str, allowed_tables: List[str]) -> ValidationResult
    def explain_query(sql: str, connection: DatabaseConnection) -> QueryPlan
```

**Implementation Notes:**
- Parse SQL using sqlparse library to detect forbidden operations
- Whitelist: SELECT, WITH (for CTEs)
- Blacklist: INSERT, UPDATE, DELETE, DROP, ALTER, TRUNCATE, CREATE, GRANT, REVOKE
- Use database-specific timeout mechanisms (MySQL: max_execution_time, PostgreSQL: statement_timeout)
- Execute queries using parameterized statements via SQLAlchemy
- Capture execution time, row count, and column metadata
- Implement circuit breaker pattern for database failures

**Validation Algorithm:**
```python
def validate_query(sql: str, allowed_tables: List[str]) -> ValidationResult:
    # Parse SQL into AST
    parsed = sqlparse.parse(sql)[0]
    
    # Check statement type
    if parsed.get_type() not in ['SELECT', 'WITH']:
        return ValidationResult(valid=False, error="Only SELECT queries allowed")
    
    # Extract referenced tables
    tables = extract_tables(parsed)
    
    # Check table permissions
    for table in tables:
        if table not in allowed_tables:
            return ValidationResult(valid=False, 
                                   error=f"Access denied to table: {table}")
    
    # Check for dangerous functions
    dangerous_funcs = ['LOAD_FILE', 'INTO OUTFILE', 'SYSTEM', 'EXEC']
    if any(func in sql.upper() for func in dangerous_funcs):
        return ValidationResult(valid=False, error="Forbidden function detected")
    
    return ValidationResult(valid=True)
```

### 4. Database Connector

**Purpose**: Manage connections to multiple databases

**Interface:**
```python
class DatabaseConnector:
    def add_connection(config: ConnectionConfig) -> Connection
    def test_connection(config: ConnectionConfig) -> ConnectionTestResult
    def get_connection(connection_id: str) -> Connection
    def get_schema(connection_id: str) -> DatabaseSchema
    def close_connection(connection_id: str) -> None
    def get_connection_pool(connection_id: str) -> ConnectionPool
```

**Implementation Notes:**
- Use SQLAlchemy for database abstraction (supports MySQL and PostgreSQL)
- Connection strings encrypted using Fernet (symmetric encryption) with key from environment
- Connection pooling: min_size=5, max_size=20, recycle=3600 seconds
- Schema extraction queries:
  - Tables: `SELECT table_name FROM information_schema.tables WHERE table_schema = ?`
  - Columns: `SELECT column_name, data_type FROM information_schema.columns WHERE table_name = ?`
  - Foreign Keys: `SELECT constraint_name, table_name, referenced_table_name FROM information_schema.key_column_usage WHERE referenced_table_name IS NOT NULL`
- Schema cached in Redis with 5-minute TTL
- Health checks run every 60 seconds using `SELECT 1` query

### 5. Audit Logger

**Purpose**: Record all queries and system events

**Interface:**
```python
class AuditLogger:
    def log_query(user_id: str, query: QueryExecution) -> None
    def log_auth_event(user_id: str, event_type: str, success: bool) -> None
    def log_config_change(user_id: str, change: ConfigChange) -> None
    def get_audit_logs(filters: AuditFilters, pagination: Pagination) -> List[AuditLog]
    def export_logs(start_date: datetime, end_date: datetime, 
                    format: str) -> bytes
```

**Implementation Notes:**
- Audit logs stored in PostgreSQL with partitioning by month
- Indexed on: user_id, timestamp, event_type
- Retention policy: 90 days in hot storage, 1 year in cold storage (S3/archive)
- Log entries include: timestamp, user_id, event_type, query_text, sql_generated, execution_time, row_count, success, error_message, ip_address, user_agent
- Async logging using background task queue (Celery) to avoid blocking requests
- Export formats: CSV, JSON, Parquet

### 6. Query History Service

**Purpose**: Store and retrieve user query history

**Interface:**
```python
class QueryHistoryService:
    def save_query(user_id: str, query: QueryExecution) -> None
    def get_history(user_id: str, limit: int = 100) -> List[QueryExecution]
    def get_saved_queries(user_id: str) -> List[SavedQuery]
    def save_query_as_favorite(user_id: str, query_id: str, 
                               name: str) -> SavedQuery
    def delete_query(user_id: str, query_id: str) -> None
```

**Implementation Notes:**
- Store last 100 queries per user in PostgreSQL
- Saved queries stored indefinitely until user deletes
- Query results cached for 1 hour to enable instant re-execution
- Results larger than 10MB stored in S3 with reference in database

### 7. Result Formatter

**Purpose**: Format query results for presentation

**Interface:**
```python
class ResultFormatter:
    def format_result(result: QueryResult, format_type: str) -> FormattedResult
    def detect_visualization_type(result: QueryResult) -> VisualizationType
    def generate_summary(result: QueryResult) -> str
    def export_result(result: QueryResult, format: str) -> bytes
```

**Implementation Notes:**
- Single value results: Display prominently with appropriate formatting
- Tabular results: Return as JSON array with column metadata
- Time series detection: Check for date/timestamp column + numeric column
- Categorical detection: Check for string column + count/sum column
- Summary generation: Use simple template-based approach (e.g., "Found {count} results with total {sum}")
- Export formats: CSV (using pandas), Excel (using openpyxl), JSON

**Visualization Detection Logic:**
```python
def detect_visualization_type(result: QueryResult) -> VisualizationType:
    if result.row_count == 1 and result.column_count == 1:
        return VisualizationType.SINGLE_VALUE
    
    columns = result.columns
    
    # Check for time series: date column + numeric column
    has_date = any(col.type in ['date', 'datetime', 'timestamp'] for col in columns)
    has_numeric = any(col.type in ['int', 'float', 'decimal'] for col in columns)
    
    if has_date and has_numeric and result.row_count > 2:
        return VisualizationType.LINE_CHART
    
    # Check for categorical: string column + numeric column
    has_string = any(col.type in ['varchar', 'text', 'char'] for col in columns)
    
    if has_string and has_numeric and result.row_count <= 20:
        return VisualizationType.BAR_CHART
    
    # Default to table
    return VisualizationType.TABLE
```

## Data Models

### User Model
```python
class User:
    user_id: UUID
    email: str
    password_hash: str
    full_name: str
    role: UserRole  # ADMIN, ANALYST, VIEWER
    created_at: datetime
    last_login: datetime
    mfa_enabled: bool
    mfa_secret: Optional[str]
    is_active: bool
```

### Database Connection Model
```python
class DatabaseConnection:
    connection_id: UUID
    name: str
    database_type: str  # mysql, postgresql
    host: str
    port: int
    database_name: str
    username: str
    password_encrypted: bytes
    created_by: UUID
    created_at: datetime
    last_tested: datetime
    is_active: bool
    connection_pool: Optional[ConnectionPool]
```

### Query Execution Model
```python
class QueryExecution:
    query_id: UUID
    user_id: UUID
    connection_id: UUID
    natural_language_query: str
    generated_sql: str
    execution_time_ms: int
    row_count: int
    success: bool
    error_message: Optional[str]
    timestamp: datetime
    result_cache_key: Optional[str]
```

### Few-Shot Example Model
```python
class FewShotExample:
    example_id: UUID
    connection_id: UUID
    question: str
    sql_query: str
    expected_result: str
    natural_language_answer: str
    embedding: List[float]  # 384-dimensional vector
    created_by: UUID
    created_at: datetime
```

### Audit Log Model
```python
class AuditLog:
    log_id: UUID
    user_id: UUID
    event_type: str  # QUERY_EXECUTED, AUTH_SUCCESS, AUTH_FAILURE, CONFIG_CHANGE
    event_data: dict  # JSON field with event-specific data
    ip_address: str
    user_agent: str
    timestamp: datetime
    success: bool
```

### Query Result Model
```python
class QueryResult:
    columns: List[ColumnMetadata]
    rows: List[dict]
    row_count: int
    execution_time_ms: int
    
class ColumnMetadata:
    name: str
    type: str
    nullable: bool
```

### Saved Query Model
```python
class SavedQuery:
    saved_query_id: UUID
    user_id: UUID
    name: str
    description: Optional[str]
    natural_language_query: str
    generated_sql: str
    connection_id: UUID
    created_at: datetime
    last_executed: Optional[datetime]
```

### Configuration Model
```python
class SystemConfiguration:
    config_key: str
    config_value: str
    config_type: str  # string, int, bool, json
    description: str
    updated_by: UUID
    updated_at: datetime

# Example configurations:
# - query_timeout_seconds: 30
# - max_result_rows: 1000
# - rate_limit_per_minute: 60
# - llm_provider: groq
# - llm_model: llama-3.3-70b-versatile
# - enable_query_history: true
# - enable_visualizations: true
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Generated SQL Syntax Validity

*For any* natural language query and database schema, when the Query_Engine generates SQL, the resulting SQL string should be syntactically valid for the target database type (MySQL or PostgreSQL).

**Validates: Requirements 1.1, 1.5**

### Property 2: SQL Query Validation Completeness

*For any* SQL query string, the Query_Executor validation should reject all forbidden operations (INSERT, UPDATE, DELETE, DROP, ALTER, TRUNCATE, CREATE, GRANT, REVOKE) and accept only SELECT and WITH statements, and should reject queries referencing non-existent tables or columns from the schema.

**Validates: Requirements 2.1, 2.2, 2.5**

### Property 3: Audit Log Completeness

*For any* query execution (successful or failed), the Audit_Logger should record all required fields: user_id, timestamp, natural_language_query, generated_sql, execution_time, row_count, success status, and error_message (if failed).

**Validates: Requirements 5.1, 5.8**

### Property 4: Query History Size Limit

*For any* user, after executing more than 100 queries, the Query_History should contain exactly the most recent 100 queries in reverse chronological order.

**Validates: Requirements 5.4, 5.5**

### Property 5: Connection Credential Encryption

*For any* database connection saved to the system, when reading the password field directly from storage, it should be encrypted (not plaintext) and should decrypt back to the original password using the system encryption key.

**Validates: Requirements 3.3**

### Property 6: Connection String Validation

*For any* connection string with missing or malformed required fields (host, port, database, username, password), the Database_Connector validation should reject it before attempting to save.

**Validates: Requirements 3.2**

### Property 7: Database Schema Loading

*For any* valid database connection, when a user selects that database, the system should load a Database_Schema containing all tables, columns with data types, and foreign key relationships from that database.

**Validates: Requirements 3.4, 10.1**

### Property 8: Multi-Connection Isolation

*For any* two different database connections, few-shot examples added to one connection should not appear when querying the other connection.

**Validates: Requirements 7.7**

### Property 9: Role-Based Database Connection Management

*For any* user with Admin role, operations to create, edit, and delete database connections should succeed, and for any user with Analyst or Viewer role, these operations should be rejected with a permission error.

**Validates: Requirements 3.8, 3.9**

### Property 10: Role-Based Query Execution

*For any* user with Admin or Analyst role, executing a new natural language query should succeed (given valid input), and for any user with Viewer role, executing a new query should be rejected with a permission error.

**Validates: Requirements 4.4, 4.5, 4.6**

### Property 11: API Endpoint Permission Enforcement

*For any* API endpoint and user role combination, calling the endpoint should return a permission error if the role is not authorized for that endpoint, and should succeed if authorized.

**Validates: Requirements 4.7**

### Property 12: JWT Token Expiration

*For any* successful login, the issued JWT token should have an expiration claim set to exactly 24 hours from the issuance time.

**Validates: Requirements 4.2**

### Property 13: Rate Limiting Enforcement

*For any* user or API key, after making requests up to the configured rate limit within the time window, subsequent requests should be rejected with a rate limit error until the window resets.

**Validates: Requirements 2.8, 11.6**

### Property 14: SQL Injection Prevention

*For any* SQL query containing common injection patterns (e.g., `'; DROP TABLE`, `' OR '1'='1`, `UNION SELECT`), the Query_Executor should either safely escape the input or reject the query, and should never execute the injected malicious SQL.

**Validates: Requirements 2.7**

### Property 15: Default Row Limit

*For any* generated SQL query where the natural language question does not specify a limit, the generated SQL should include a LIMIT clause with a value of 1000 or less.

**Validates: Requirements 1.6**

### Property 16: Query Result Metadata

*For any* executed query, the returned QueryResult should include execution_time_ms and row_count fields with non-negative integer values.

**Validates: Requirements 6.6**

### Property 17: Result Export Format Validity

*For any* query result, exporting to CSV, Excel, or JSON format should produce a valid file in that format that can be parsed by standard libraries.

**Validates: Requirements 6.3, 5.9**

### Property 18: Visualization Type Detection

*For any* query result with a date/timestamp column and a numeric column and more than 2 rows, the visualization type detector should suggest LINE_CHART, and for any result with a string column and numeric column and 20 or fewer rows, it should suggest BAR_CHART.

**Validates: Requirements 6.4, 6.5**

### Property 19: Pagination Threshold

*For any* query result with more than 1000 rows, the system should apply pagination and return only the first page of results while providing a mechanism to download the full dataset.

**Validates: Requirements 6.7**

### Property 20: Few-Shot Example Semantic Retrieval

*For any* natural language question and set of few-shot examples, the Query_Engine should select the k most semantically similar examples (by cosine similarity of embeddings) where k ≤ 5.

**Validates: Requirements 7.2, 7.5**

### Property 21: Few-Shot Example Storage Completeness

*For any* few-shot example added to the system, it should be stored with all required fields: question, sql_query, expected_result, natural_language_answer, and embedding vector.

**Validates: Requirements 7.3**

### Property 22: Schema Cache Expiration

*For any* database schema loaded into cache, it should be served from cache for requests within 5 minutes of the initial load, and should be refreshed from the database for requests after 5 minutes.

**Validates: Requirements 9.3**

### Property 23: Query Generation Performance

*For any* batch of 100 natural language queries, at least 95 of them should have SQL generated within 3 seconds.

**Validates: Requirements 9.4**

### Property 24: Simple Query Execution Performance

*For any* batch of 100 simple queries (single table, no joins, < 1000 rows), at least 95 of them should execute within 2 seconds.

**Validates: Requirements 9.5**

### Property 25: Foreign Key JOIN Generation

*For any* natural language query that requires data from two tables with a foreign key relationship, the generated SQL should include a JOIN clause using the foreign key columns.

**Validates: Requirements 10.3**

### Property 26: Indexed Column Preference

*For any* natural language query that could use multiple columns in a WHERE clause, if one column is indexed and others are not, the generated SQL should prefer the indexed column.

**Validates: Requirements 10.6**

### Property 27: API Authentication Requirement

*For any* protected API endpoint, calling it without a valid JWT token or API key should return a 401 Unauthorized error.

**Validates: Requirements 11.2**

### Property 28: API Response Format Consistency

*For any* API endpoint response (success or error), it should be valid JSON and error responses should include a consistent structure with "error" field containing the error message.

**Validates: Requirements 11.3**

### Property 29: Configuration Persistence

*For any* configuration value set by an administrator, after restarting the system, the configuration should retain the same value.

**Validates: Requirements 12.4**

### Property 30: AI Credential Validation

*For any* AI provider configuration with invalid API credentials, the system should reject the configuration and return a validation error before saving.

**Validates: Requirements 12.5**

## Error Handling

### Error Categories

The system handles errors in the following categories:

1. **Authentication Errors**: Invalid credentials, expired tokens, insufficient permissions
2. **Validation Errors**: Invalid SQL, forbidden operations, malformed input
3. **Database Errors**: Connection failures, query syntax errors, timeouts
4. **AI Service Errors**: API failures, rate limits, model unavailability
5. **System Errors**: Resource exhaustion, internal server errors

### Error Response Format

All API errors follow a consistent JSON structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "User-friendly error message",
    "details": "Technical details for debugging",
    "timestamp": "2024-01-15T10:30:00Z",
    "request_id": "uuid"
  }
}
```

### Error Handling Strategies

**Database Connection Failures:**
- Retry with exponential backoff (3 attempts)
- Display clear error message with troubleshooting steps
- Log full error details for admin review
- Suggest checking credentials, network access, firewall rules

**Query Timeout:**
- Terminate query execution after 30 seconds
- Return timeout error with suggestion to simplify query
- Log the query for performance analysis
- Suggest adding filters or limiting result size

**AI Service Unavailable:**
- Detect AI service failures (HTTP 5xx, timeouts)
- Display status message to user
- Offer fallback: direct SQL query builder
- Queue requests if temporary rate limit hit

**SQL Syntax Errors:**
- Parse database error message
- Translate to user-friendly language
- Highlight the problematic part of the query
- Suggest corrections based on common mistakes

**Zero Results:**
- Detect empty result set
- Suggest alternative phrasings
- Offer related questions based on schema
- Check if filters are too restrictive

**Permission Denied:**
- Return 403 Forbidden with clear message
- Explain what permission is required
- Suggest contacting administrator
- Log unauthorized access attempt

### Circuit Breaker Pattern

For external dependencies (databases, AI services), implement circuit breaker:

- **Closed State**: Normal operation, requests pass through
- **Open State**: After 5 consecutive failures, stop sending requests for 60 seconds
- **Half-Open State**: After timeout, allow 1 test request to check if service recovered

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases (empty input, null values, boundary conditions)
- Error conditions (invalid input, service failures)
- Integration points between components
- Mock external dependencies (databases, AI services)

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Minimum 100 iterations per property test
- Each test tagged with feature name and property number

### Property-Based Testing Configuration

**Library Selection:**
- Python: Use Hypothesis library for property-based testing
- Minimum 100 iterations per test (configured via `@given` decorator)
- Use strategies for generating test data (strings, integers, SQL queries, etc.)

**Test Tagging Format:**
```python
@given(st.text(), st.integers())
def test_property_1_sql_syntax_validity(question, db_type):
    """
    Feature: conversational-database-dashboard, Property 1: Generated SQL Syntax Validity
    
    For any natural language query and database schema, when the Query_Engine 
    generates SQL, the resulting SQL string should be syntactically valid for 
    the target database type.
    """
    # Test implementation
```

### Test Coverage Requirements

**Unit Test Coverage:**
- Authentication Service: Login, OAuth, token validation, MFA
- Query Engine: SQL generation, few-shot selection, prompt formatting
- Query Executor: Validation, execution, timeout handling
- Database Connector: Connection management, schema extraction, pooling
- Audit Logger: Log creation, retrieval, export
- Result Formatter: Single value, table, visualization detection, export

**Property Test Coverage:**
- All 30 correctness properties must have corresponding property tests
- Each property test must reference its design document property number
- Property tests should use realistic data generators (valid SQL, realistic queries, etc.)

**Integration Test Coverage:**
- End-to-end query flow: NL query → SQL generation → execution → result formatting
- Authentication flow: Login → token issuance → API access
- Multi-database workflow: Add connection → switch databases → execute queries
- Audit trail: Execute query → verify audit log entry
- Error scenarios: Connection failure, timeout, invalid SQL

### Test Data Generators

**For Property-Based Tests:**

```python
# Natural language query generator
@st.composite
def natural_language_queries(draw):
    templates = [
        "How many {items} are in {table}?",
        "What is the total {column} for {condition}?",
        "Show me all {items} where {column} is {value}",
    ]
    template = draw(st.sampled_from(templates))
    # Fill in template with random values
    return template.format(...)

# SQL query generator (valid SELECT only)
@st.composite
def valid_select_queries(draw):
    table = draw(st.sampled_from(['users', 'orders', 'products']))
    columns = draw(st.lists(st.sampled_from(['id', 'name', 'price']), min_size=1))
    return f"SELECT {','.join(columns)} FROM {table}"

# Forbidden SQL generator (for validation tests)
@st.composite
def forbidden_sql_queries(draw):
    operations = ['INSERT', 'UPDATE', 'DELETE', 'DROP', 'ALTER', 'TRUNCATE']
    operation = draw(st.sampled_from(operations))
    table = draw(st.text(min_size=1))
    return f"{operation} {table}"

# Database schema generator
@st.composite
def database_schemas(draw):
    num_tables = draw(st.integers(min_value=1, max_value=10))
    tables = []
    for _ in range(num_tables):
        table_name = draw(st.text(min_size=1, max_size=20))
        num_columns = draw(st.integers(min_value=1, max_value=20))
        columns = [...]
        tables.append(Table(name=table_name, columns=columns))
    return DatabaseSchema(tables=tables)
```

### Performance Testing

**Load Testing:**
- Simulate 50 concurrent users executing queries
- Measure response times at 50th, 95th, and 99th percentiles
- Verify system remains stable under load
- Check for memory leaks and resource exhaustion

**Stress Testing:**
- Gradually increase load until system fails
- Identify breaking point and bottlenecks
- Verify graceful degradation
- Test recovery after overload

**Benchmark Queries:**
- Simple query (single table, no joins): < 2 seconds
- Complex query (multiple joins, aggregations): < 10 seconds
- SQL generation: < 3 seconds
- Schema extraction: < 5 seconds

### Security Testing

**SQL Injection Tests:**
- Attempt common injection patterns
- Verify all are blocked or safely escaped
- Test with various encoding schemes
- Verify audit logs capture attempts

**Authentication Tests:**
- Attempt access without token
- Use expired tokens
- Use tokens with wrong signature
- Attempt privilege escalation

**Authorization Tests:**
- Attempt operations beyond role permissions
- Try to access other users' data
- Verify RBAC enforcement on all endpoints

### Continuous Integration

**CI Pipeline:**
1. Run unit tests (must pass 100%)
2. Run property tests (must pass 100%)
3. Run integration tests (must pass 100%)
4. Check code coverage (minimum 80%)
5. Run security scans (no high/critical vulnerabilities)
6. Run performance benchmarks (must meet SLAs)

**Test Execution Time:**
- Unit tests: < 2 minutes
- Property tests: < 10 minutes (100 iterations each)
- Integration tests: < 5 minutes
- Total CI time: < 20 minutes
