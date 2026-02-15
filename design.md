# Design Document: CodeSaarthi

## Overview

CodeSaarthi is a production-quality AI application that helps developers understand large and unfamiliar codebases through natural language interaction. The system combines repository parsing, semantic search via embeddings, and LLM-powered question answering to provide an intelligent code exploration experience.

The architecture follows a clean separation between frontend (Next.js), backend API (FastAPI), and AI/data layers. The system uses RAG (Retrieval-Augmented Generation) to ground LLM responses in actual codebase content, ensuring accurate and contextual answers.

Key design principles:
- Modular architecture with clear separation of concerns
- Scalable processing with background workers
- Production-ready error handling and logging
- Authentication-ready structure for future multi-tenancy
- Fast response times through caching and optimization

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend                             │
│                  (Next.js + Tailwind)                        │
│  ┌──────────┐  ┌──────────┐  ┌────────────────────┐       │
│  │File Tree │  │   Chat   │  │  Response Details  │       │
│  │  Panel   │  │  Panel   │  │      Panel         │       │
│  └──────────┘  └──────────┘  └────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
                            │
                    REST API (HTTP/JSON)
                            │
┌─────────────────────────────────────────────────────────────┐
│                      Backend API                             │
│                      (FastAPI)                               │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐      │
│  │   Upload     │  │   Query      │  │   File      │      │
│  │   Service    │  │   Service    │  │   Service   │      │
│  └──────────────┘  └──────────────┘  └─────────────┘      │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐      │
│  │   Indexing   │  │  Embedding   │  │    Doc      │      │
│  │   Service    │  │   Service    │  │  Generator  │      │
│  └──────────────┘  └──────────────┘  └─────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼────────┐  ┌───────▼────────┐  ┌──────▼──────┐
│ Object Storage │  │   Metadata DB  │  │Vector Store │
│  (Repos/Files) │  │  (PostgreSQL)  │  │  (Pinecone/ │
│                │  │                │  │   Chroma)   │
└────────────────┘  └────────────────┘  └─────────────┘
                            │
                    ┌───────▼────────┐
                    │   LLM API      │
                    │ (OpenAI/etc)   │
                    └────────────────┘
```

### Component Responsibilities

**Frontend (Next.js)**
- Three-panel layout: file tree, chat, details
- Repository upload interface with drag-and-drop
- Real-time chat with typing animations
- File tree navigation with click-to-explain
- Dark/light mode theming
- Loading states and progress indicators

**Backend API (FastAPI)**
- RESTful endpoints for all operations
- Request validation and error handling
- Background task processing for indexing
- Rate limiting hooks (ready for implementation)
- Structured logging with request IDs
- CORS configuration for frontend

**Upload Service**
- Zip file validation and extraction
- Binary and build folder filtering
- Object storage integration
- Repository ID generation
- Cleanup of temporary files

**Indexing Service**
- File tree parsing and traversal
- Language detection via file extensions
- File chunking with overlap for context
- Metadata extraction and storage
- Progress tracking for UI updates

**Embedding Service**
- Chunk embedding generation
- Batch processing for efficiency
- Vector storage with metadata
- Retry logic for API failures
- Caching of embeddings

**Query Service**
- Query embedding generation
- Semantic similarity search
- Context retrieval and ranking
- Chunk merging for continuous context
- Response formatting with citations

**File Service**
- File content retrieval
- File explanation generation
- Dependency analysis
- Syntax highlighting preparation

**Documentation Generator**
- Module analysis and summarization
- README template generation
- Code comment extraction
- Markdown formatting

## Components and Interfaces

### Data Models

```typescript
// Repository metadata
interface Repository {
  id: string;
  name: string;
  uploadedAt: Date;
  fileCount: number;
  totalSize: number;
  indexingStatus: 'pending' | 'processing' | 'completed' | 'failed';
  indexingProgress: number; // 0-100
}

// File metadata
interface FileMetadata {
  id: string;
  repositoryId: string;
  path: string;
  language: string;
  size: number;
  lastModified: Date;
  chunkCount: number;
}

// Code chunk for embedding
interface CodeChunk {
  id: string;
  fileId: string;
  content: string;
  startLine: number;
  endLine: number;
  embedding?: number[]; // Vector embedding
}

// Query request
interface QueryRequest {
  repositoryId: string;
  query: string;
  conversationHistory?: Message[];
}

// Query response
interface QueryResponse {
  answer: string;
  sources: SourceReference[];
  processingTime: number;
}

// Source reference
interface SourceReference {
  filePath: string;
  startLine: number;
  endLine: number;
  content: string;
  relevanceScore: number;
}

// File explanation
interface FileExplanation {
  filePath: string;
  purpose: string;
  keyComponents: string[];
  dependencies: string[];
  exports: string[];
}
```

### API Endpoints

**Repository Management**
```
POST   /api/repositories/upload
  - Body: multipart/form-data with zip file
  - Returns: Repository object with ID
  - Triggers: Background indexing task

GET    /api/repositories
  - Returns: List of all repositories

GET    /api/repositories/{id}
  - Returns: Repository details and status

DELETE /api/repositories/{id}
  - Deletes repository and all associated data

GET    /api/repositories/{id}/files
  - Returns: File tree structure
```

**Query and Chat**
```
POST   /api/query
  - Body: QueryRequest
  - Returns: QueryResponse with answer and sources

GET    /api/repositories/{id}/conversations
  - Returns: Chat history for repository
```

**File Operations**
```
GET    /api/files/{id}
  - Returns: File content and metadata

POST   /api/files/{id}/explain
  - Returns: FileExplanation

GET    /api/repositories/{id}/architecture
  - Returns: Architecture overview
```

**Documentation**
```
POST   /api/documentation/generate
  - Body: { repositoryId, path }
  - Returns: Generated markdown documentation
```

### Service Interfaces

```python
# Upload Service
class UploadService:
    def validate_zip(self, file: UploadFile) -> bool
    def extract_repository(self, file: UploadFile) -> str  # Returns repo_id
    def filter_ignored_files(self, file_paths: List[str]) -> List[str]
    def store_in_object_storage(self, repo_id: str, files: Dict[str, bytes]) -> None

# Indexing Service
class IndexingService:
    def index_repository(self, repo_id: str) -> None
    def parse_file_tree(self, repo_path: str) -> List[FileMetadata]
    def detect_language(self, file_path: str) -> str
    def chunk_file(self, content: str, max_tokens: int) -> List[CodeChunk]
    def update_progress(self, repo_id: str, progress: int) -> None

# Embedding Service
class EmbeddingService:
    def generate_embedding(self, text: str) -> List[float]
    def batch_embed(self, texts: List[str]) -> List[List[float]]
    def store_embeddings(self, chunks: List[CodeChunk]) -> None

# Query Service
class QueryService:
    def process_query(self, request: QueryRequest) -> QueryResponse
    def retrieve_context(self, query_embedding: List[float], top_k: int) -> List[CodeChunk]
    def merge_chunks(self, chunks: List[CodeChunk]) -> List[CodeChunk]
    def generate_response(self, query: str, context: List[CodeChunk]) -> str
    def format_sources(self, chunks: List[CodeChunk]) -> List[SourceReference]

# File Service
class FileService:
    def get_file_content(self, file_id: str) -> str
    def explain_file(self, file_id: str) -> FileExplanation
    def analyze_dependencies(self, file_id: str) -> List[str]

# Documentation Generator
class DocumentationGenerator:
    def generate_readme(self, repo_id: str, path: str) -> str
    def extract_comments(self, file_content: str) -> List[str]
    def generate_architecture_overview(self, repo_id: str) -> str
```

## Data Models

### Database Schema (PostgreSQL)

```sql
-- Repositories table
CREATE TABLE repositories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    file_count INTEGER DEFAULT 0,
    total_size BIGINT DEFAULT 0,
    indexing_status VARCHAR(50) DEFAULT 'pending',
    indexing_progress INTEGER DEFAULT 0,
    user_id UUID  -- For future authentication
);

-- Files table
CREATE TABLE files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id UUID REFERENCES repositories(id) ON DELETE CASCADE,
    path TEXT NOT NULL,
    language VARCHAR(50),
    size BIGINT,
    last_modified TIMESTAMP,
    chunk_count INTEGER DEFAULT 0,
    UNIQUE(repository_id, path)
);

-- Chunks table
CREATE TABLE chunks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    file_id UUID REFERENCES files(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    start_line INTEGER,
    end_line INTEGER,
    vector_id VARCHAR(255)  -- Reference to vector store
);

-- Conversations table
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id UUID REFERENCES repositories(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Messages table
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID REFERENCES conversations(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL,  -- 'user' or 'assistant'
    content TEXT NOT NULL,
    sources JSONB,  -- Store source references
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create indexes
CREATE INDEX idx_files_repo ON files(repository_id);
CREATE INDEX idx_chunks_file ON chunks(file_id);
CREATE INDEX idx_messages_conversation ON messages(conversation_id);
```

### Vector Store Schema

```python
# Pinecone/Chroma metadata structure
{
    "id": "chunk_uuid",
    "values": [0.1, 0.2, ...],  # Embedding vector
    "metadata": {
        "repository_id": "repo_uuid",
        "file_id": "file_uuid",
        "file_path": "src/main.py",
        "language": "python",
        "start_line": 10,
        "end_line": 50,
        "content": "actual code content..."
    }
}
```

### Object Storage Structure

```
repositories/
  {repo_id}/
    files/
      src/
        main.py
        utils.py
      tests/
        test_main.py
    metadata.json
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Core System Properties

Property 1: Repository extraction completeness
*For any* valid zip file uploaded, all non-ignored files should be extracted and stored in object storage with a unique repository ID.
**Validates: Requirements 1.1, 1.4**

Property 2: Ignored file filtering
*For any* repository containing binary files, node_modules, build directories, or .git directories, these items should not appear in the extracted file list.
**Validates: Requirements 1.2**

Property 3: Format validation
*For any* non-zip file uploaded, the system should reject it with an error message before attempting extraction.
**Validates: Requirements 1.5**

Property 4: File tree completeness
*For any* repository structure, all files should be discovered during parsing and their hierarchy should be reconstructable from stored metadata.
**Validates: Requirements 2.1, 2.5**

Property 5: Language detection consistency
*For any* file with a recognized extension, the detected language should match the extension mapping consistently.
**Validates: Requirements 2.2**

Property 6: Metadata completeness
*For any* processed file, the stored metadata should contain path, language, size, and last modified timestamp.
**Validates: Requirements 2.3**

Property 7: Chunk size limits
*For any* file larger than 1MB, all generated chunks should not exceed 2000 tokens.
**Validates: Requirements 2.4**

Property 8: Unsupported file handling
*For any* repository containing unsupported file types, processing should continue and complete for all supported files.
**Validates: Requirements 2.6**

Property 9: Embedding generation completeness
*For any* code chunk with meaningful content, an embedding vector should be generated and stored.
**Validates: Requirements 3.1**

Property 10: Embedding storage round-trip
*For any* stored embedding, retrieving it from the vector store should return the original chunk metadata including file path, line numbers, and content.
**Validates: Requirements 3.2, 3.3**

Property 11: Partial failure resilience
*For any* repository where some files fail to index, the system should log errors and successfully complete indexing for all other files.
**Validates: Requirements 3.5, 12.5**

Property 12: Query embedding generation
*For any* user query string, an embedding vector should be generated for semantic search.
**Validates: Requirements 4.1**

Property 13: Retrieval result limits
*For any* query against a repository, the system should return at most 5 chunks (or fewer if less than 5 chunks exist in the repository).
**Validates: Requirements 4.2**

Property 14: Chunk merging for continuity
*For any* set of retrieved chunks from the same file with adjacent or overlapping line ranges, they should be merged into continuous context.
**Validates: Requirements 4.3**

Property 15: Retrieved chunk metadata completeness
*For any* chunk returned from semantic search, it should include file path, start line, end line, and language metadata.
**Validates: Requirements 4.4**

Property 16: Response source formatting
*For any* generated response that uses retrieved context, the formatted output should include clickable file paths with line numbers.
**Validates: Requirements 5.2, 5.3**

Property 17: Conversation history persistence
*For any* conversation session, adding messages should preserve all previous messages in chronological order.
**Validates: Requirements 5.4**

Property 18: Code snippet formatting
*For any* response containing code snippets, they should be formatted with appropriate syntax highlighting markers.
**Validates: Requirements 5.6**

Property 19: Code element extraction
*For any* parseable source file, the system should identify and list functions, classes, and exports.
**Validates: Requirements 6.2**

Property 20: Dependency analysis
*For any* source file, the system should identify import statements and track what other files depend on it.
**Validates: Requirements 6.3**

Property 21: Technology detection
*For any* repository containing package.json, requirements.txt, or similar dependency files, the system should identify the primary technologies and frameworks.
**Validates: Requirements 7.4**

Property 22: Architecture overview structure
*For any* generated architecture overview, it should contain structured sections for components, modules, and their relationships.
**Validates: Requirements 7.5**

Property 23: Documentation markdown validity
*For any* generated documentation, the output should be valid markdown with required sections for overview, key files, and dependencies.
**Validates: Requirements 8.1, 8.2**

Property 24: Comment extraction
*For any* file containing docstrings or comments, they should be extracted and included in generated documentation.
**Validates: Requirements 8.3**

Property 25: Package file detection
*For any* repository containing package.json, requirements.txt, Cargo.toml, or go.mod, the generated documentation should include installation instructions.
**Validates: Requirements 8.4**

Property 26: Loading state visibility
*For any* operation in progress, the UI should display loading indicators or progress information.
**Validates: Requirements 9.3**

Property 27: Indexing progress updates
*For any* repository being indexed, progress updates should be reflected in the UI with increasing percentage values.
**Validates: Requirements 9.4**

Property 28: Error message display
*For any* error that occurs, the UI should display a user-friendly error message.
**Validates: Requirements 9.5**

Property 29: Multi-repository storage
*For any* number of repository uploads, all should be stored with unique IDs and retrievable independently.
**Validates: Requirements 10.1**

Property 30: Chat history isolation
*For any* repository, its conversation history should be separate from other repositories and contain only messages related to that repository.
**Validates: Requirements 10.3**

Property 31: Cascade deletion
*For any* repository deletion, all associated data including files, chunks, embeddings, and conversations should be removed.
**Validates: Requirements 10.5**

Property 32: File content caching
*For any* file content retrieved twice within a session, the second retrieval should use cached data rather than re-fetching from storage.
**Validates: Requirements 11.4**

Property 33: Duplicate file tracking
*For any* repository with duplicate file paths, all instances should be processed and their locations tracked separately.
**Validates: Requirements 12.2**

Property 34: Empty content handling
*For any* file containing only whitespace or comments, embedding generation should be skipped.
**Validates: Requirements 12.4**

Property 35: Configuration from environment
*For any* configuration value required by the system, it should be read from environment variables.
**Validates: Requirements 13.1**

Property 36: Missing configuration detection
*For any* required environment variable that is missing, the system should fail to start with a clear error message.
**Validates: Requirements 13.2**

Property 37: Invalid configuration validation
*For any* environment variable with an invalid value, the system should detect it at startup and report the specific issue.
**Validates: Requirements 13.4**

Property 38: Query logging completeness
*For any* user query processed, a log entry should be created containing the query text, timestamp, and repository ID.
**Validates: Requirements 14.1**

Property 39: Error logging completeness
*For any* error that occurs, a log entry should be created containing the error message, stack trace, and request ID.
**Validates: Requirements 14.2**

Property 40: Structured logging format
*For any* log entry created, it should be valid JSON with required fields for timestamp, level, and message.
**Validates: Requirements 14.4**

Property 41: Metrics tracking
*For any* query or indexing operation, metrics should be recorded including operation type, duration, and status.
**Validates: Requirements 14.3**

## Error Handling

### Error Categories

**Upload Errors**
- Invalid file format (non-zip)
- File size exceeds limit (>500MB)
- Empty zip file
- Corrupted zip file
- Insufficient storage space

**Indexing Errors**
- File parsing failures
- Unsupported file encodings
- Permission errors reading files
- Embedding API failures
- Vector store connection failures

**Query Errors**
- Empty query string
- Embedding generation failure
- Vector store query timeout
- LLM API unavailable
- LLM API rate limit exceeded
- Invalid repository ID

**System Errors**
- Database connection failures
- Object storage unavailable
- Configuration errors
- Out of memory
- Disk space exhausted

### Error Handling Strategies

**Graceful Degradation**
```python
# Example: Continue indexing despite individual file failures
def index_repository(repo_id: str):
    files = get_files(repo_id)
    failed_files = []
    
    for file in files:
        try:
            process_file(file)
        except Exception as e:
            logger.error(f"Failed to process {file.path}: {e}")
            failed_files.append(file.path)
            continue  # Continue with next file
    
    if failed_files:
        logger.warning(f"Indexing completed with {len(failed_files)} failures")
    
    return IndexingResult(
        status="completed" if not failed_files else "partial",
        failed_files=failed_files
    )
```

**Retry Logic**
```python
# Example: Retry embedding generation with exponential backoff
@retry(max_attempts=3, backoff=exponential_backoff)
def generate_embedding(text: str) -> List[float]:
    try:
        return embedding_client.embed(text)
    except APIError as e:
        if e.status_code == 429:  # Rate limit
            raise RetryableError("Rate limited")
        elif e.status_code >= 500:  # Server error
            raise RetryableError("Server error")
        else:
            raise  # Don't retry client errors
```

**User-Friendly Error Messages**
```python
ERROR_MESSAGES = {
    "invalid_format": "Please upload a valid ZIP file containing your code repository.",
    "file_too_large": "The uploaded file exceeds the 500MB limit. Please reduce the repository size.",
    "empty_zip": "The uploaded ZIP file is empty. Please ensure it contains your code files.",
    "indexing_failed": "We encountered issues indexing your repository. Some files may not be searchable.",
    "llm_unavailable": "The AI service is temporarily unavailable. Please try again in a moment.",
    "no_results": "No relevant code was found for your query. Try rephrasing or asking about different aspects.",
}
```

**Circuit Breaker Pattern**
```python
# Example: Circuit breaker for LLM API
class LLMCircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = "closed"  # closed, open, half-open
    
    def call(self, func, *args, **kwargs):
        if self.state == "open":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "half-open"
            else:
                raise ServiceUnavailableError("Circuit breaker is open")
        
        try:
            result = func(*args, **kwargs)
            if self.state == "half-open":
                self.state = "closed"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = "open"
            raise
```

## Testing Strategy

### Dual Testing Approach

CodeSaarthi requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples demonstrating correct behavior
- Edge cases (empty files, large files, special characters)
- Error conditions (invalid inputs, API failures)
- Integration points between components
- UI component rendering and interactions

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Data integrity across operations
- Consistency of behavior across random inputs
- Round-trip properties (store/retrieve, parse/format)
- Invariants that must be maintained

Together, these approaches provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness.

### Property-Based Testing Configuration

**Framework Selection:**
- Python backend: Use `hypothesis` library
- TypeScript/JavaScript frontend: Use `fast-check` library

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: codesaarthi, Property {number}: {property_text}`

**Example Property Test Structure:**

```python
from hypothesis import given, strategies as st
import pytest

# Feature: codesaarthi, Property 1: Repository extraction completeness
@given(st.binary(min_size=100, max_size=10000))
def test_repository_extraction_completeness(zip_data):
    """For any valid zip file uploaded, all non-ignored files should be 
    extracted and stored with a unique repository ID."""
    
    # Create a valid zip from random data
    zip_file = create_valid_zip(zip_data)
    
    # Upload and extract
    repo_id = upload_service.extract_repository(zip_file)
    
    # Verify unique ID generated
    assert repo_id is not None
    assert len(repo_id) > 0
    
    # Verify files are stored
    stored_files = object_storage.list_files(repo_id)
    expected_files = get_non_ignored_files(zip_file)
    
    assert set(stored_files) == set(expected_files)

# Feature: codesaarthi, Property 7: Chunk size limits
@given(st.text(min_size=10000, max_size=100000))
def test_chunk_size_limits(large_file_content):
    """For any file larger than 1MB, all generated chunks should not exceed 2000 tokens."""
    
    chunks = indexing_service.chunk_file(large_file_content, max_tokens=2000)
    
    for chunk in chunks:
        token_count = count_tokens(chunk.content)
        assert token_count <= 2000, f"Chunk exceeded limit with {token_count} tokens"
```

### Unit Test Examples

```python
def test_empty_zip_rejection():
    """Empty zip files should be rejected with clear error message."""
    empty_zip = create_empty_zip()
    
    with pytest.raises(ValidationError) as exc_info:
        upload_service.validate_zip(empty_zip)
    
    assert "empty" in str(exc_info.value).lower()

def test_node_modules_ignored():
    """node_modules directory should be filtered out during extraction."""
    zip_with_node_modules = create_zip_with_structure({
        "src/index.js": "console.log('hello')",
        "node_modules/package/index.js": "module.exports = {}"
    })
    
    repo_id = upload_service.extract_repository(zip_with_node_modules)
    files = file_service.get_file_tree(repo_id)
    
    file_paths = [f.path for f in files]
    assert "src/index.js" in file_paths
    assert not any("node_modules" in path for path in file_paths)

def test_llm_timeout_handling():
    """LLM timeout should display appropriate message."""
    mock_llm = Mock(side_effect=TimeoutError())
    query_service.llm_client = mock_llm
    
    response = query_service.process_query(QueryRequest(
        repository_id="test-repo",
        query="What does this code do?"
    ))
    
    assert "timeout" in response.error.lower()
    assert response.answer is None
```

### Integration Testing

```python
@pytest.mark.integration
def test_end_to_end_query_flow():
    """Test complete flow from upload to query response."""
    # Upload repository
    zip_file = create_test_repository()
    repo_id = upload_service.extract_repository(zip_file)
    
    # Wait for indexing
    wait_for_indexing(repo_id, timeout=60)
    
    # Submit query
    response = query_service.process_query(QueryRequest(
        repository_id=repo_id,
        query="Where is the main function?"
    ))
    
    # Verify response
    assert response.answer is not None
    assert len(response.sources) > 0
    assert any("main" in source.content.lower() for source in response.sources)
```

### Frontend Testing

```typescript
// Unit test for UI component
describe('FileTree', () => {
  it('should render file hierarchy', () => {
    const files = [
      { path: 'src/index.ts', language: 'typescript' },
      { path: 'src/utils.ts', language: 'typescript' },
    ];
    
    render(<FileTree files={files} />);
    
    expect(screen.getByText('src')).toBeInTheDocument();
    expect(screen.getByText('index.ts')).toBeInTheDocument();
    expect(screen.getByText('utils.ts')).toBeInTheDocument();
  });
  
  it('should call onFileClick when file is clicked', () => {
    const onFileClick = jest.fn();
    const files = [{ path: 'src/index.ts', language: 'typescript' }];
    
    render(<FileTree files={files} onFileClick={onFileClick} />);
    
    fireEvent.click(screen.getByText('index.ts'));
    
    expect(onFileClick).toHaveBeenCalledWith('src/index.ts');
  });
});

// Property test for chat message formatting
import fc from 'fast-check';

// Feature: codesaarthi, Property 16: Response source formatting
test('response formatting includes file paths', () => {
  fc.assert(
    fc.property(
      fc.array(fc.record({
        filePath: fc.string(),
        startLine: fc.nat(),
        endLine: fc.nat(),
        content: fc.string(),
      })),
      (sources) => {
        const formatted = formatResponseWithSources('Answer', sources);
        
        // All file paths should appear in formatted output
        sources.forEach(source => {
          expect(formatted).toContain(source.filePath);
        });
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Coverage Goals

- Unit test coverage: >80% for business logic
- Property test coverage: All 41 correctness properties implemented
- Integration test coverage: All major user flows
- Frontend test coverage: >70% for components

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests nightly
- Monitor test execution time and optimize slow tests
