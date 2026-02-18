# AWS Technologies

This project relies on several AWS managed services for storage, inference, search, and access control.

## Amazon S3

**Purpose**: Document storage for the SageMaker documentation corpus.

- Async client via **aioboto3** (non-blocking I/O)
- Auto-provisioned at startup by `S3SetupService` (idempotent, creates bucket if absent)
- Supports listing, uploading, and fetching object content
- Config: `S3Config` frozen dataclass loaded from env vars

**Key files**: `app/services/s3_service.py`, `app/services/setup/s3_setup_service.py`, `app/services/config/__init__.py`

## Amazon Bedrock — Claude Sonnet 4

**Purpose**: LLM backbone for the Google ADK agent layer.

- Accessed via **LiteLLM** with Bedrock cross-region inference profiles
- Default inference profile: `global.anthropic.claude-sonnet-4-20250514-v1:0`
- Default model ID: `anthropic.claude-sonnet-4-20250514-v1:0`
- Configurable via `BEDROCK_INFERENCE_PROFILE_ID`, `BEDROCK_MODEL_ID`, or `ANTHROPIC_MODEL` (override)

**Key files**: `agent/settings.py`, `agent/agent_factory.py`

## Amazon Bedrock — Titan Text Embeddings V2

**Purpose**: Generate 1024-dimensional vector embeddings for document chunks.

Two embedding paths are available:

1. **Client-side** — `DocumentService.embed_text()` uses LangChain's `BedrockEmbeddings` wrapper to call Titan V2 directly from the application.
2. **Server-side** — An OpenSearch **ML Connector** invokes Titan V2 automatically during document ingestion via the ingest pipeline.

- Model: `amazon.titan-embed-text-v2:0`
- Embedding dimensions: 1024 (configurable via `BEDROCK_EMBEDDING_DIM`)

**Key files**: `app/services/document_service.py`, `docs/opensearch_index_setup.md`

## Amazon OpenSearch Serverless

**Purpose**: Hybrid search index combining BM25 text matching and neural vector search.

- Sync `opensearch-py` client wrapped with `asyncio.to_thread()` for async compatibility
- **AWS SigV4 authentication** via `requests-aws4auth` + `boto3` session credentials
- Service name: `aoss` (OpenSearch Serverless)
- Configurable timeout via `OPENSEARCH_TIMEOUT_SECONDS` (default 30s)

**Key files**: `app/services/opensearch_service.py`, `app/services/config/__init__.py`

See [RAG and OpenSearch](RAG-and-OpenSearch) for search pipelines, index mappings, and setup instructions.

## IAM

**Purpose**: Service roles and credentials for AWS access.

- **`opensearch-bedrock-connector-role`**: Allows OpenSearch Serverless to invoke Bedrock Titan Embed V2 via ML Connector. Requires:
  - `bedrock:InvokeModel` permission on the Titan V2 foundation model ARN
  - Trust policy allowing `aoss.amazonaws.com` to assume the role
- **Standard AWS credentials**: Used by the application for S3 and OpenSearch access. Supported via:
  - Explicit keys: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`
  - Profile-based: `AWS_PROFILE`
  - Instance role / SSO

## Python Libraries for AWS

| Library | Purpose |
|---------|---------|
| **aioboto3** | Async S3 operations (non-blocking I/O) |
| **opensearch-py** | OpenSearch data-plane client (sync, wrapped with `asyncio.to_thread()`) |
| **requests-aws4auth** | AWS SigV4 request signing for OpenSearch Serverless |
| **langchain-aws** | LangChain integration for `BedrockEmbeddings` |
| **boto3 / botocore** | AWS SDK (used internally by aioboto3 and for credential retrieval) |

## Environment Variables Reference

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `S3_BUCKET_NAME` | Yes | — | Default S3 bucket name |
| `AWS_REGION` / `AWS_DEFAULT_REGION` | No | — | AWS region for S3 and fallback for OpenSearch |
| `S3_ENDPOINT_URL` | No | — | Custom S3 endpoint (e.g. LocalStack) |
| `OPENSEARCH_ENDPOINT` | Yes | — | OpenSearch Serverless collection endpoint URL |
| `OPENSEARCH_INDEX_NAME` | Yes | — | OpenSearch index name |
| `OPENSEARCH_REGION` | No | Falls back to `AWS_REGION` | Region for OpenSearch SigV4 signing |
| `OPENSEARCH_SERVICE_NAME` | No | `aoss` | OpenSearch service name for SigV4 |
| `OPENSEARCH_TIMEOUT_SECONDS` | No | `30` | OpenSearch client timeout |
| `BEDROCK_EMBEDDING_MODEL_ID` | Yes | — | Titan Embed model ID (e.g. `amazon.titan-embed-text-v2:0`) |
| `BEDROCK_EMBEDDING_DIM` | No | `1024` | Embedding vector dimensions |
| `BEDROCK_INFERENCE_PROFILE_ID` | No | `global.anthropic.claude-sonnet-4-20250514-v1:0` | LLM inference profile for agent |
| `BEDROCK_MODEL_ID` | No | `anthropic.claude-sonnet-4-20250514-v1:0` | LLM model ID |
| `ANTHROPIC_MODEL` | No | — | LiteLLM model string override |
| `ANTHROPIC_API_KEY` | No | — | API key (if using Anthropic directly instead of Bedrock) |
| `AWS_ACCESS_KEY_ID` | No* | — | Explicit AWS access key |
| `AWS_SECRET_ACCESS_KEY` | No* | — | Explicit AWS secret key |
| `AWS_SESSION_TOKEN` | No | — | Temporary session token |
| `AWS_PROFILE` | No | — | AWS named profile |

*Either explicit keys, a profile, or an instance role must be available.
