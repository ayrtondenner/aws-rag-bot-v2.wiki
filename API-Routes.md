# API Routes

The FastAPI app exposes three route groups. Full interactive Swagger documentation is available at `/docs` when the server is running.

## OpenSearch Routes

Base path: `/opensearch`

| Method | Path | Description | Query Params | Body |
|--------|------|-------------|-------------|------|
| POST | `/opensearch/index` | Index a single document (auto-chunks, skips if already indexed) | `chunk_size`, `chunk_overlap` | `{ "filename": "...", "content": "..." }` |
| POST | `/opensearch/bulk-index` | Bulk-index multiple documents in parallel (skips already-indexed files) | — | `{ "documents": [...], "chunk_size": 500, "chunk_overlap": 50, "max_concurrency": 5 }` |
| POST | `/opensearch/index-local-docs` | Index all local `sagemaker-docs/` files in parallel (idempotent) | `chunk_size`, `chunk_overlap`, `max_concurrency` | — |
| POST | `/opensearch/search` | Search documents (hybrid, text, or vector) | — | `{ "query": "...", "size": 10, "search_type": "hybrid" }` |
| GET | `/opensearch/index/stats` | Get index statistics (doc count, status) | — | — |
| GET | `/opensearch/documents` | List all indexed document filenames | — | — |
| GET | `/opensearch/document/exists` | Check if a document filename is indexed | `filename` (required) | — |
| DELETE | `/opensearch/document/{doc_id}` | Delete a single document chunk by ID | — | — |
| DELETE | `/opensearch/documents` | Delete all chunks for a filename | `filename` (required) | — |

**Key file**: `app/routes/opensearch.py`

## S3 Routes

Base path: `/s3`

| Method | Path | Description | Query Params |
|--------|------|-------------|-------------|
| GET | `/s3/bucket/exists` | Check whether the configured S3 bucket exists (and is accessible) | — |
| GET | `/s3/bucket/files/count` | Count objects in the configured S3 bucket | `prefix` (optional) |
| GET | `/s3/files` | List objects in the configured S3 bucket | `prefix` (optional) |
| GET | `/s3/file/content` | Get raw content of an object by key | `file_name` (required) |

**Key file**: `app/routes/s3.py`

## Document Routes

Base path: `/document`

| Method | Path | Description | Query Params | Body |
|--------|------|-------------|-------------|------|
| POST | `/document/chunks` | Split text into overlapping chunks | `chunk_size` (optional), `chunk_overlap` (optional) | `{ "text": "..." }` |
| GET | `/document/local-docs` | List files in the local `sagemaker-docs/` folder | — | — |
| GET | `/document/local-docs/content` | Get the text content of a local `sagemaker-docs/` file by filename | `filename` (required) | — |
| POST | `/document/embed` | Generate an embedding vector for input text (Amazon Bedrock) | — | `{ "text": "..." }` |

**Key file**: `app/routes/document.py`

## Swagger UI

FastAPI auto-generates interactive API documentation. With the server running:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`
- **OpenAPI JSON**: `http://localhost:8000/openapi.json`

## Error Handling

Errors are handled centrally in `app/error_handlers.py`:

| Exception | HTTP Status | Response |
|-----------|-------------|----------|
| `S3ServiceError` | 502 Bad Gateway | `{"detail": "..."}` |
| `OpenSearchServiceError` | 502 Bad Gateway | `{"detail": "..."}` |
| `ValueError` (in routes) | 400 Bad Request | `{"detail": "..."}` |
| `FileNotFoundError` (in routes) | 404 Not Found | `{"detail": "..."}` |

Service-layer errors are mapped to 502 to prevent internal AWS/infrastructure details from leaking to API consumers.
