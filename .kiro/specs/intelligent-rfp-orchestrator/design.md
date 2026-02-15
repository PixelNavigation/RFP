# Design Document: Intelligent RFP Orchestrator

## Overview

The Intelligent RFP Orchestrator is a multi-agent AI system that automates the end-to-end RFP response process for B2B manufacturing companies. The system employs four specialized agents coordinated by a main orchestrator to transform raw tender documents into submission-ready proposals.

The architecture follows a microservices pattern with asynchronous workflow orchestration, enabling independent scaling of components and graceful failure handling. Each agent specializes in a specific domain (sales qualification, technical matching, pricing calculation) and communicates through a central orchestrator that maintains workflow state and coordinates the proposal generation pipeline.

Key design principles:
- **Separation of concerns**: Each agent has a single, well-defined responsibility
- **Asynchronous processing**: Long-running operations don't block the system
- **Resilience**: Retry logic and failure handling at every integration point
- **Observability**: Comprehensive logging and metrics for troubleshooting
- **Security**: Authentication, authorization, and encryption throughout

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Web Interface]
    end
    
    subgraph "API Layer"
        API[FastAPI Backend]
    end
    
    subgraph "Orchestration Layer"
        MO[Main Orchestrator]
        WF[Workflow Engine]
    end
    
    subgraph "Agent Layer"
        SA[Sales Agent]
        TA[Technical Agent]
        PA[Pricing Agent]
    end
    
    subgraph "AI/ML Layer"
        LLM[Gemini API]
        VDB[Vector Database<br/>Chroma/Pinecone]
        EMB[Embedding Model]
    end
    
    subgraph "Data Layer"
        PG[(PostgreSQL<br/>Workflow State)]
        S3[(AWS S3<br/>Documents)]
    end
    
    subgraph "External Systems"
        ERP[ERP System]
        CPQ[CPQ System]
        URLS[Target URLs<br/>Tender Sources]
    end
    
    UI --> API
    API --> MO
    MO --> WF
    WF --> SA
    WF --> TA
    WF --> PA
    
    SA --> LLM
    SA --> URLS
    TA --> VDB
    TA --> ERP
    TA --> LLM
    PA --> CPQ
    PA --> LLM
    
    VDB --> EMB
    
    MO --> PG
    MO --> S3
    SA --> S3
    
    style MO fill:#e1f5ff
    style SA fill:#fff4e1
    style TA fill:#fff4e1
    style PA fill:#fff4e1
```

### Data Flow

1. **Tender Discovery**: Sales Agent monitors configured URLs, extracts tender documents
2. **Qualification**: Sales Agent analyzes tender for OEM relevance, assigns score
3. **Technical Matching**: Technical Agent performs vector search against product catalog
4. **Pricing Calculation**: Pricing Agent retrieves pricing from CPQ and applies business rules
5. **Proposal Generation**: Main Orchestrator combines all outputs into PDF proposal
6. **Storage & Notification**: Proposal stored in S3, status updated in UI

### Technology Stack

- **Backend**: Python 3.11+, FastAPI for REST API
- **Orchestration**: LangChain for agent coordination, Celery for async task queue
- **AI/ML**: Gemini API for LLM operations, spaCy for text processing
- **Vector Database**: Chroma (development) / Pinecone (production)
- **Data Storage**: PostgreSQL (workflow state), AWS S3 (documents)
- **Data Validation**: Pydantic v2 for schema validation
- **Frontend**: React 18+, TypeScript, hosted on Vercel
- **Infrastructure**: AWS (S3, RDS), Docker for containerization

## Components and Interfaces

### 1. Sales Agent

**Responsibility**: Monitor tender sources, extract content, qualify based on OEM relevance

**Key Functions**:
- `monitor_urls()`: Continuously poll configured URLs for new tenders
- `extract_tender(url: str) -> TenderDocument`: Extract and parse tender content
- `qualify_tender(tender: TenderDocument) -> QualificationResult`: Analyze OEM relevance and assign score
- `extract_requirements(tender: TenderDocument) -> List[Requirement]`: Structure key requirements

**Data Models**:
```python
class TenderDocument(BaseModel):
    id: UUID
    source_url: str
    title: str
    content: str
    deadline: datetime
    project_scope: str
    contact_info: ContactInfo
    extracted_at: datetime
    raw_document_s3_key: str

class QualificationResult(BaseModel):
    tender_id: UUID
    relevance_score: int  # 0-100
    oem_keywords: List[str]
    priority: Literal["low", "medium", "high"]
    reasoning: str

class Requirement(BaseModel):
    requirement_text: str
    category: str  # e.g., "technical", "commercial", "delivery"
    priority: Literal["must-have", "nice-to-have"]
```

**External Dependencies**:
- Gemini API for content extraction and qualification
- AWS S3 for document storage
- Target URLs (configured by administrators)

**Error Handling**:
- URL monitoring failures: Log error, continue with next URL
- Extraction failures: Retry up to 3 times with exponential backoff
- LLM API failures: Retry with backoff, fallback to basic keyword matching

### 2. Technical Agent

**Responsibility**: Match tender requirements to product catalog using semantic search

**Key Functions**:
- `match_products(requirements: List[Requirement]) -> List[ProductMatch]`: Perform vector search
- `retrieve_datasheets(sku: str) -> ProductDatasheet`: Fetch product details from ERP
- `extract_specifications(datasheet: ProductDatasheet, requirements: List[Requirement]) -> Dict[str, Any]`: Extract relevant specs

**Data Models**:
```python
class ProductMatch(BaseModel):
    sku: str
    product_name: str
    similarity_score: float  # 0.0-1.0
    match_classification: Literal["strong", "potential", "weak"]
    datasheet_reference: str
    relevant_specifications: Dict[str, Any]

class ProductDatasheet(BaseModel):
    sku: str
    product_name: str
    category: str
    specifications: Dict[str, Any]
    description: str
    datasheet_url: str
```

**Vector Search Implementation**:
- Chunk product datasheets into 500-1000 token segments using spaCy
- Generate embeddings using Gemini embedding model
- Store in vector database with metadata (SKU, category, product name)
- Query using cosine similarity, retrieve top 10 matches
- Filter results based on similarity thresholds (>0.85 strong, 0.70-0.85 potential, <0.70 excluded)

**External Dependencies**:
- Vector Database (Chroma/Pinecone) for semantic search
- ERP system API for product data retrieval
- Gemini API for embedding generation

**Error Handling**:
- Vector search failures: Retry query, fallback to keyword-based search
- ERP API failures: Retry with backoff, use cached data if available (max 24h old)
- Missing datasheets: Log warning, exclude from results

### 3. Pricing Agent

**Responsibility**: Calculate commercial estimates based on matched products and business rules

**Key Functions**:
- `calculate_pricing(products: List[ProductMatch], quantities: Dict[str, int]) -> PricingResult`: Calculate itemized pricing
- `apply_business_rules(base_price: Decimal, rules: List[PricingRule]) -> Decimal`: Apply discounts and adjustments
- `validate_margins(pricing: PricingResult, min_margin: float) -> bool`: Ensure margin requirements met

**Data Models**:
```python
class PricingResult(BaseModel):
    tender_id: UUID
    currency: str
    line_items: List[LineItem]
    subtotal: Decimal
    discounts: List[Discount]
    taxes: Decimal
    total: Decimal
    margin_percentage: float

class LineItem(BaseModel):
    sku: str
    product_name: str
    quantity: int
    unit_price: Decimal
    subtotal: Decimal

class PricingRule(BaseModel):
    rule_type: Literal["volume_discount", "regional_adjustment", "margin_requirement"]
    condition: Dict[str, Any]
    adjustment: Decimal
```

**Business Rules Engine**:
- Volume discounts: Apply tiered discounts based on quantity thresholds
- Regional adjustments: Apply location-based pricing multipliers
- Margin requirements: Ensure minimum margin percentage is met
- Currency conversion: Convert to tender-specified currency if needed

**External Dependencies**:
- CPQ system API for base pricing retrieval
- Configuration database for business rules

**Error Handling**:
- CPQ API failures: Retry with backoff, return error if pricing unavailable
- Missing pricing data: Return detailed error specifying missing SKUs
- Margin validation failures: Flag for manual review, don't block proposal generation

### 4. Main Orchestrator

**Responsibility**: Coordinate agent workflows, generate proposals, manage state

**Key Functions**:
- `create_workflow(tender_id: UUID) -> WorkflowInstance`: Initialize new workflow
- `execute_workflow(workflow_id: UUID) -> WorkflowResult`: Coordinate agent execution
- `generate_proposal(workflow_id: UUID) -> ProposalDocument`: Combine outputs into PDF
- `handle_failure(workflow_id: UUID, error: Exception) -> None`: Implement retry logic

**Data Models**:
```python
class WorkflowInstance(BaseModel):
    id: UUID
    tender_id: UUID
    status: Literal["pending", "in_progress", "completed", "failed"]
    current_step: str
    steps_completed: List[str]
    created_at: datetime
    updated_at: datetime
    error_message: Optional[str]

class WorkflowResult(BaseModel):
    workflow_id: UUID
    tender: TenderDocument
    qualification: QualificationResult
    product_matches: List[ProductMatch]
    pricing: PricingResult
    proposal_s3_key: str

class ProposalDocument(BaseModel):
    id: UUID
    tender_id: UUID
    workflow_id: UUID
    generated_at: datetime
    pdf_s3_key: str
    sections: Dict[str, Any]  # structured proposal content
```

**Workflow State Machine**:
```
pending -> qualifying -> matching -> pricing -> generating -> completed
                ↓           ↓          ↓           ↓
              failed      failed     failed      failed
```

**Proposal Template Structure**:
1. Cover page (company branding, tender title, date)
2. Executive summary (project understanding, value proposition)
3. Technical specifications (matched products, specifications table)
4. Commercial proposal (itemized pricing, payment terms)
5. Terms and conditions (legal disclaimers, delivery terms)
6. Company credentials (certifications, references)

**External Dependencies**:
- PostgreSQL for workflow state persistence
- AWS S3 for proposal document storage
- PDF generation library (ReportLab or WeasyPrint)

**Error Handling**:
- Agent failures: Retry up to 3 times with exponential backoff (1s, 2s, 4s)
- Persistent failures: Mark workflow as failed, notify administrators
- State recovery: Resume workflows from last successful step after system restart

### 5. API Layer (FastAPI)

**Responsibility**: Expose REST API for frontend and external integrations

**Key Endpoints**:
- `POST /api/v1/tenders/trigger`: Manually trigger tender processing
- `GET /api/v1/tenders`: List all tenders with filtering
- `GET /api/v1/tenders/{id}`: Get tender details and status
- `GET /api/v1/workflows/{id}`: Get workflow status and results
- `GET /api/v1/proposals/{id}`: Get proposal details
- `GET /api/v1/proposals/{id}/download`: Download proposal PDF
- `POST /api/v1/config/urls`: Configure monitoring URLs
- `POST /api/v1/config/rules`: Configure pricing rules
- `GET /api/v1/health`: Health check endpoint

**Authentication & Authorization**:
- JWT-based authentication
- Role-based access control (Administrator, Sales Manager, Viewer)
- API key authentication for external integrations

**Rate Limiting**:
- 100 requests per minute per user
- 1000 requests per hour per API key

### 6. Frontend (React)

**Responsibility**: Provide user interface for monitoring and review

**Key Views**:
- **Dashboard**: Overview of tender processing metrics, recent activity
- **Tender List**: Filterable table of all tenders with status indicators
- **Tender Detail**: Full tender information, workflow progress, matched products
- **Proposal Preview**: PDF preview with download option
- **Configuration**: URL management, business rules editor
- **Admin Panel**: User management, system health monitoring

**Real-time Updates**:
- WebSocket connection for live workflow status updates
- Automatic refresh of tender list when new tenders detected

## Data Models

### Core Entities

**Tender**:
- Represents a discovered RFP opportunity
- Stored in PostgreSQL with full-text search indexing
- Original document stored in S3

**Workflow**:
- Tracks processing state for each tender
- Persisted in PostgreSQL for recovery
- Includes retry count and error history

**Product**:
- Product catalog synchronized from ERP
- Vector embeddings stored in vector database
- Metadata cached in PostgreSQL for quick access

**Proposal**:
- Generated PDF stored in S3
- Metadata and structured content in PostgreSQL
- Linked to source tender and workflow

### Database Schema

```sql
-- Tenders table
CREATE TABLE tenders (
    id UUID PRIMARY KEY,
    source_url TEXT NOT NULL,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    deadline TIMESTAMP NOT NULL,
    project_scope TEXT,
    contact_info JSONB,
    extracted_at TIMESTAMP NOT NULL,
    raw_document_s3_key TEXT NOT NULL,
    relevance_score INTEGER,
    priority TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Workflows table
CREATE TABLE workflows (
    id UUID PRIMARY KEY,
    tender_id UUID REFERENCES tenders(id),
    status TEXT NOT NULL,
    current_step TEXT,
    steps_completed TEXT[],
    retry_count INTEGER DEFAULT 0,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Proposals table
CREATE TABLE proposals (
    id UUID PRIMARY KEY,
    tender_id UUID REFERENCES tenders(id),
    workflow_id UUID REFERENCES workflows(id),
    pdf_s3_key TEXT NOT NULL,
    sections JSONB,
    generated_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Product matches table (for audit trail)
CREATE TABLE product_matches (
    id UUID PRIMARY KEY,
    workflow_id UUID REFERENCES workflows(id),
    sku TEXT NOT NULL,
    product_name TEXT NOT NULL,
    similarity_score DECIMAL(3,2),
    match_classification TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Pricing results table (for audit trail)
CREATE TABLE pricing_results (
    id UUID PRIMARY KEY,
    workflow_id UUID REFERENCES workflows(id),
    currency TEXT NOT NULL,
    subtotal DECIMAL(12,2),
    total DECIMAL(12,2),
    margin_percentage DECIMAL(5,2),
    line_items JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Configuration tables
CREATE TABLE monitoring_urls (
    id UUID PRIMARY KEY,
    url TEXT NOT NULL UNIQUE,
    enabled BOOLEAN DEFAULT TRUE,
    check_interval_minutes INTEGER DEFAULT 30,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE pricing_rules (
    id UUID PRIMARY KEY,
    rule_type TEXT NOT NULL,
    condition JSONB NOT NULL,
    adjustment DECIMAL(10,4),
    enabled BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_tenders_deadline ON tenders(deadline);
CREATE INDEX idx_tenders_relevance_score ON tenders(relevance_score);
CREATE INDEX idx_workflows_status ON workflows(status);
CREATE INDEX idx_workflows_tender_id ON workflows(tender_id);
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Tender Extraction Completeness

*For any* extracted tender document, the result must contain all required metadata fields: deadline, project scope, and contact information.

**Validates: Requirements 1.3**

### Property 2: Tender Storage Round-Trip

*For any* extracted tender document, storing it to the document storage system and then retrieving it should produce an equivalent document with the same content and metadata.

**Validates: Requirements 1.4**

### Property 3: OEM Keyword Extraction

*For any* tender document analyzed for OEM relevance, the qualification result must include a list of identified OEM-related keywords (which may be empty if none found).

**Validates: Requirements 2.1**

### Property 4: Relevance Score Bounds

*For any* tender qualification result, the relevance score must be an integer in the range [0, 100] inclusive.

**Validates: Requirements 2.2**

### Property 5: Priority Classification Correctness

*For any* tender with a relevance score, the priority classification must follow these rules:
- Score < 30 → priority = "low"
- Score >= 70 → priority = "high"
- 30 <= Score < 70 → priority = "medium"

**Validates: Requirements 2.3, 2.4**

### Property 6: Workflow Triggering for High-Relevance Tenders

*For any* tender with relevance score >= 70, the qualification process must trigger the technical matching workflow.

**Validates: Requirements 2.4**

### Property 7: Structured Requirements Format

*For any* tender, the extracted requirements must conform to the standardized Requirement schema with required fields: requirement_text, category, and priority.

**Validates: Requirements 2.5**

### Property 8: Search Result Size Limit

*For any* semantic search query against the product catalog, the result set must contain at most 10 product matches.

**Validates: Requirements 3.2**

### Property 9: Match Classification by Similarity Score

*For any* product match with a similarity score, the classification must follow these rules:
- Score > 0.85 → classification = "strong"
- 0.70 <= Score <= 0.85 → classification = "potential"
- Score < 0.70 → excluded from results

**Validates: Requirements 3.3, 3.4, 3.5**

### Property 10: Similarity Score Filtering

*For any* list of product matches returned by semantic search, all matches must have similarity scores >= 0.70.

**Validates: Requirements 3.5**

### Property 11: Product Match Completeness

*For any* product match in search results, the match must include all required fields: SKU, datasheet reference, similarity score, and relevant specifications.

**Validates: Requirements 3.6, 3.7**

### Property 12: Embedding Generation for Datasheets

*For any* product datasheet added to the catalog, vector embeddings must be generated and stored in the vector database.

**Validates: Requirements 4.1**

### Property 13: Datasheet Chunking Token Bounds

*For any* product datasheet chunked for embedding generation, all chunks except possibly the last must have token counts in the range [500, 1000].

**Validates: Requirements 4.2**

### Property 14: Vector Embedding Storage Round-Trip

*For any* product datasheet with generated embeddings, storing the embeddings with metadata (SKU, product name, category) and then retrieving them should return the same metadata.

**Validates: Requirements 4.3**

### Property 15: Business Rules Application

*For any* pricing calculation with applicable business rules (volume discounts, regional adjustments, margin requirements), the output pricing must reflect the application of those rules according to their defined conditions and adjustments.

**Validates: Requirements 5.2**

### Property 16: Minimum Margin Enforcement

*For any* pricing result where a minimum margin percentage is specified, the calculated margin_percentage must be greater than or equal to the specified minimum.

**Validates: Requirements 5.3**

### Property 17: Pricing Error Detail

*For any* pricing calculation that fails due to missing data, the error response must include specific details about which data is missing (e.g., which SKUs lack pricing).

**Validates: Requirements 5.4**

### Property 18: Pricing Result Completeness

*For any* successful pricing calculation, the result must include all required fields: currency, line_items (with unit_price, quantity, subtotal for each), subtotal, discounts, taxes, and total.

**Validates: Requirements 5.5**

### Property 19: Currency Matching

*For any* pricing calculation based on a tender, the output currency must match the currency specified in the tender requirements.

**Validates: Requirements 5.6**

### Property 20: Proposal Document Completeness

*For any* proposal generated from complete agent outputs (tender details, product matches, pricing), the proposal must include all required sections: tender details, matched products, technical specifications, and pricing information.

**Validates: Requirements 6.1**

### Property 21: Proposal Template Elements

*For any* generated proposal document, the content must include company branding elements, terms and conditions, and required legal disclaimers as defined in the template.

**Validates: Requirements 6.2**

### Property 22: Technical Specifications Formatting

*For any* proposal with technical specifications, the specifications must be formatted as structured tables with headers and units of measurement.

**Validates: Requirements 6.3**

### Property 23: Pricing Section Completeness

*For any* proposal with pricing information, the pricing section must display itemized costs, subtotals, taxes, and grand total.

**Validates: Requirements 6.4**

### Property 24: Proposal Storage Round-Trip

*For any* generated proposal, storing it in the document storage system with a link to the original tender and then retrieving it should return the same proposal linked to the same tender ID.

**Validates: Requirements 6.6**

### Property 25: Workflow Creation for New Tenders

*For any* new tender detected by the system, an asynchronous workflow instance must be created with status "pending" and the tender ID.

**Validates: Requirements 7.1**

### Property 26: Workflow Sequencing

*For any* workflow where an agent completes its task successfully, the workflow state must transition to trigger the next agent in the defined sequence (Sales → Technical → Pricing → Proposal Generation).

**Validates: Requirements 7.2**

### Property 27: Retry Behavior on Failure

*For any* agent task that fails, the system must retry the task up to 3 times before marking it as permanently failed.

**Validates: Requirements 7.3, 8.3**

### Property 28: Failure Notification

*For any* agent task that fails after all retry attempts, the system must log the failure details and create a notification for system administrators.

**Validates: Requirements 7.4**

### Property 29: Workflow State Persistence Round-Trip

*For any* workflow instance, storing its state (status, current_step, steps_completed, error_message) to the persistent data store and then retrieving it should return equivalent state information.

**Validates: Requirements 7.5**

### Property 30: API Call Audit Logging

*For any* external API call (to ERP, CPQ, or other systems), a log entry must be created containing timestamp, request parameters, response status, and latency.

**Validates: Requirements 8.6, 15.2**

### Property 31: Document Storage with Metadata

*For any* document (tender or proposal) stored in the system, the storage must include metadata with all required fields: unique identifier, upload timestamp, document type, and associated tender ID.

**Validates: Requirements 9.3**

### Property 32: Document Authorization Check

*For any* document retrieval request, the system must verify user authorization before granting access, denying access if authorization fails.

**Validates: Requirements 9.5**

### Property 33: Pre-signed URL Generation

*For any* document download request, the system must generate a pre-signed URL with an expiration time set to 1 hour from generation.

**Validates: Requirements 9.6**

### Property 34: Pydantic Schema Validation

*For any* data received from an agent, the system must validate the data structure against the corresponding Pydantic schema, rejecting invalid data with validation errors.

**Validates: Requirements 10.1**

### Property 35: Validation Error Detail

*For any* data validation failure, the error response must specify which fields failed validation and the reason for each failure.

**Validates: Requirements 10.2**

### Property 36: LLM Error Handling

*For any* LLM API call that fails, the system must log the error details and return a user-friendly error message (not exposing internal error details).

**Validates: Requirements 10.3**

### Property 37: Tender Required Fields Validation

*For any* tender document processed by the system, validation must confirm that required fields (deadline, project scope, contact information) are present, failing validation if any are missing.

**Validates: Requirements 10.4**

### Property 38: Proposal Section Validation

*For any* proposal generation request, the system must validate that all required sections (technical specifications, pricing, terms) are populated before rendering the PDF, failing if any section is missing.

**Validates: Requirements 10.5**

### Property 39: Tender Filtering Correctness

*For any* tender list query with filter criteria (status, relevance score range, date range), all returned tenders must satisfy the specified filter criteria.

**Validates: Requirements 11.5**

### Property 40: Configuration Storage Round-Trip

*For any* configuration change (monitoring URLs, relevance thresholds, pricing rules), storing the configuration and then retrieving it should return the same configuration values.

**Validates: Requirements 12.2, 12.3**

### Property 41: Configuration Application

*For any* configuration change that is saved, subsequent tender processing operations must use the new configuration values without requiring system restart.

**Validates: Requirements 12.4**

### Property 42: Configuration Validation

*For any* configuration change request with invalid settings (e.g., negative thresholds, malformed URLs), the system must reject the change and return validation errors.

**Validates: Requirements 12.5**

### Property 43: Configuration Audit Trail

*For any* configuration change, the system must create a history entry containing timestamp, user identifier, changed fields, old values, and new values.

**Validates: Requirements 12.6**

### Property 44: Performance Warning Logging

*For any* vector database query that exceeds 500 milliseconds execution time, the system must log a performance warning with query details and actual execution time.

**Validates: Requirements 13.4**

### Property 45: Rate Limiting Enforcement

*For any* sequence of external API calls to the same system, the call rate must not exceed the configured rate limit (calls per time window).

**Validates: Requirements 13.5**

### Property 46: Authentication Requirement

*For any* request to the web interface or API endpoints (excluding public health checks), the system must require valid authentication credentials, denying access to unauthenticated requests.

**Validates: Requirements 14.1**

### Property 47: Role-Based Permission Enforcement

*For any* user action, the system must verify that the user's role has permission to perform that action, denying actions that exceed the user's role permissions.

**Validates: Requirements 14.2**

### Property 48: Viewer Role Restriction

*For any* configuration modification request from a user with Viewer role, the system must deny the request and return an authorization error.

**Validates: Requirements 14.3**

### Property 49: User Action Audit Logging

*For any* user action (login attempt, configuration change, document access), the system must create an audit log entry containing timestamp, user identifier, action type, and action details.

**Validates: Requirements 14.5**

### Property 50: Workflow State Transition Logging

*For any* workflow state transition, the system must create a log entry containing timestamp, workflow ID, previous state, new state, and relevant context (e.g., which agent completed).

**Validates: Requirements 15.1**

### Property 51: Health Check Response Completeness

*For any* health check request, the response must include system status and the availability status of all dependencies (database, vector database, S3, external APIs).

**Validates: Requirements 15.3**

### Property 52: Metrics Emission

*For any* significant system operation (tender processed, workflow completed, workflow failed), the system must emit corresponding metrics (processing rate, success rate, processing time).

**Validates: Requirements 15.4**

### Property 53: Critical Error Alerting

*For any* critical error (workflow failures after retries, system component unavailability, data corruption), the system must send an alert to all configured notification channels.

**Validates: Requirements 15.5**

## Error Handling

### Error Categories

1. **Validation Errors**: Invalid input data, missing required fields
   - Return 400 Bad Request with detailed field-level errors
   - Log validation failures for monitoring

2. **Authentication/Authorization Errors**: Invalid credentials, insufficient permissions
   - Return 401 Unauthorized or 403 Forbidden
   - Log security events for audit

3. **External System Errors**: ERP/CPQ API failures, S3 unavailability
   - Retry with exponential backoff (1s, 2s, 4s)
   - Use cached data if available
   - Return 503 Service Unavailable if persistent

4. **LLM API Errors**: Rate limits, timeouts, invalid responses
   - Retry with backoff
   - Fallback to simpler methods (e.g., keyword matching instead of semantic analysis)
   - Return 500 Internal Server Error with user-friendly message

5. **Workflow Errors**: Agent failures, state corruption
   - Retry failed steps up to 3 times
   - Persist error state for recovery
   - Notify administrators for manual intervention

### Error Response Format

All API errors follow a consistent structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid tender document",
    "details": [
      {
        "field": "deadline",
        "issue": "Missing required field"
      }
    ],
    "request_id": "uuid",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Retry Strategy

- **Exponential Backoff**: 1s, 2s, 4s delays between retries
- **Maximum Attempts**: 3 retries for transient failures
- **Idempotency**: All operations designed to be safely retried
- **Circuit Breaker**: Temporarily disable failing external systems after threshold

### Graceful Degradation

- **Cached Data**: Use stale data (up to 24h) when external systems unavailable
- **Partial Results**: Return available data even if some components fail
- **Manual Fallback**: Allow administrators to manually complete workflows

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Both approaches are complementary and necessary. Unit tests catch concrete bugs and validate specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Unit Testing

**Focus Areas**:
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions (missing data, invalid formats, API failures)
- Integration points between components
- Mock external dependencies (ERP, CPQ, LLM APIs)

**Example Unit Tests**:
- Test tender extraction with a specific sample document
- Test pricing calculation with known product and quantity
- Test workflow state transitions for specific sequences
- Test error handling when ERP API returns 500 error
- Test authentication with valid and invalid credentials

**Unit Test Balance**:
- Avoid writing too many unit tests for scenarios covered by property tests
- Focus unit tests on concrete examples and integration scenarios
- Use unit tests to validate error handling and edge cases

### Property-Based Testing

**Framework**: Use `hypothesis` library for Python

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each test must reference its design document property
- Tag format: `# Feature: intelligent-rfp-orchestrator, Property {number}: {property_text}`

**Property Test Implementation**:
- Each correctness property must be implemented by a SINGLE property-based test
- Generate random valid inputs using hypothesis strategies
- Verify the property holds for all generated inputs
- Shrink failing examples to minimal reproducible cases

**Example Property Tests**:

```python
from hypothesis import given, strategies as st

# Feature: intelligent-rfp-orchestrator, Property 4: Relevance Score Bounds
@given(tender_document=st.builds(TenderDocument))
def test_relevance_score_bounds(tender_document):
    """For any tender qualification, relevance score must be in [0, 100]"""
    result = sales_agent.qualify_tender(tender_document)
    assert 0 <= result.relevance_score <= 100

# Feature: intelligent-rfp-orchestrator, Property 10: Similarity Score Filtering
@given(requirements=st.lists(st.builds(Requirement), min_size=1))
def test_similarity_score_filtering(requirements):
    """For any search results, all matches must have similarity >= 0.70"""
    matches = technical_agent.match_products(requirements)
    assert all(match.similarity_score >= 0.70 for match in matches)

# Feature: intelligent-rfp-orchestrator, Property 19: Currency Matching
@given(
    tender=st.builds(TenderDocument),
    products=st.lists(st.builds(ProductMatch), min_size=1),
    currency=st.sampled_from(["USD", "EUR", "GBP", "INR"])
)
def test_currency_matching(tender, products, currency):
    """For any pricing calculation, output currency must match tender currency"""
    tender.currency = currency
    pricing = pricing_agent.calculate_pricing(products, tender)
    assert pricing.currency == currency
```

**Hypothesis Strategies**:
- Define custom strategies for domain models (TenderDocument, ProductMatch, etc.)
- Use constraints to generate valid data (e.g., scores in range, valid dates)
- Combine strategies for complex scenarios

### Integration Testing

**Focus Areas**:
- End-to-end workflow execution
- External system integration (ERP, CPQ, S3)
- Database operations and transactions
- Async task execution and coordination

**Test Environment**:
- Use Docker Compose for local integration testing
- Mock external APIs with configurable responses
- Use test database and S3 bucket
- Seed test data for reproducible scenarios

### Performance Testing

**Focus Areas**:
- Vector search query performance (<500ms)
- API response times (<2s for 95th percentile)
- Concurrent workflow processing (100 workflows)
- Proposal generation time (<2 minutes)

**Tools**:
- Locust for load testing
- pytest-benchmark for micro-benchmarks
- Database query profiling

### Security Testing

**Focus Areas**:
- Authentication and authorization
- Input validation and sanitization
- SQL injection prevention (using parameterized queries)
- XSS prevention (using React's built-in escaping)
- Credential management (using AWS Secrets Manager)

**Tools**:
- OWASP ZAP for vulnerability scanning
- Bandit for Python security linting
- npm audit for frontend dependencies

### Test Coverage Goals

- **Line Coverage**: Minimum 80% for all components
- **Branch Coverage**: Minimum 75% for business logic
- **Property Coverage**: 100% of correctness properties implemented as tests
- **Integration Coverage**: All external system integrations tested

### Continuous Integration

- Run unit tests and property tests on every commit
- Run integration tests on pull requests
- Run performance tests nightly
- Run security scans weekly
- Block merges if tests fail or coverage drops
