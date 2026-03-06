# AWS Technologies

This project relies on several AWS managed services for storage, inference, search, and access control.

## Amazon S3

**Purpose**: Document storage for the SageMaker documentation corpus and search index artifacts.

- Async client via **aioboto3** (non-blocking I/O)
- Auto-provisioned at startup by `S3SetupService` (idempotent, creates bucket if absent)
- Supports listing, uploading, and fetching object content
- Also stores FAISS/BM25 index artifacts (`faiss.index`, `corpus.pkl`, `bm25.pkl`)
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
2. **Lambda-side** — The search Lambda function calls Bedrock Titan V2 directly when indexing documents and generating query embeddings.

- Model: `amazon.titan-embed-text-v2:0`
- Embedding dimensions: 1024 (configurable via `BEDROCK_EMBEDDING_DIM`)

**Key files**: `app/services/document_service.py`, `lambda_search/handler.py`

## AWS Lambda — Search Function

**Purpose**: Hybrid search engine combining FAISS vector search and BM25 lexical search.

- Function name: configurable via `SEARCH_LAMBDA_FUNCTION_NAME` (default: `ragbot-search`)
- Runtime: Python 3.11, 512 MB memory, 30s timeout
- Invoked via `boto3.client("lambda").invoke()` wrapped in `asyncio.to_thread()`
- Loads FAISS/BM25 artifacts from S3 (cached in `/tmp/` for warm invocations)
- Supports actions: `search`, `index_documents`, `document_exists`, `list_documents`, `delete_document`, `delete_by_filename`, `get_stats`
- Hybrid fusion: min-max normalization + weighted arithmetic mean (0.3 BM25 + 0.7 vector)

**Key files**: `lambda_search/handler.py`, `app/services/search_service.py`, `app/services/config/__init__.py`

## IAM

**Purpose**: Service roles and credentials for AWS access.

- **Lambda execution role** (`ragbot-search-execution-role`): Allows the search Lambda to access S3 (index artifacts), Bedrock (embeddings), and CloudWatch (logs). Managed via Terraform in `infra/iam.tf`.
- **Standard AWS credentials**: Used by the application for S3 and Lambda access. Supported via:
  - Explicit keys: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`
  - Profile-based: `AWS_PROFILE`
  - Instance role / SSO

## Python Libraries for AWS

| Library | Purpose |
|---------|---------|
| **aioboto3** | Async S3 operations (non-blocking I/O) |
| **boto3 / botocore** | AWS SDK — Lambda invoke, S3 operations, credential retrieval |
| **faiss-cpu** | FAISS vector similarity search (used by Lambda and index builder) |
| **rank-bm25** | BM25Okapi lexical search (used by Lambda and index builder) |
| **langchain-aws** | LangChain integration for `BedrockEmbeddings` |

## Environment Variables Reference

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `S3_BUCKET_NAME` | Yes | — | Default S3 bucket name |
| `AWS_REGION` / `AWS_DEFAULT_REGION` | No | — | AWS region for S3 and Lambda |
| `S3_ENDPOINT_URL` | No | — | Custom S3 endpoint (e.g. LocalStack) |
| `SEARCH_LAMBDA_FUNCTION_NAME` | Yes | `ragbot-search` | Lambda function name for search |
| `SEARCH_INDEX_BUCKET` | Yes | — | S3 bucket for FAISS/BM25 index artifacts |
| `SEARCH_INDEX_PREFIX` | No | `search-index/` | S3 key prefix for index artifacts |
| `BM25_WEIGHT` | No | `0.3` | BM25 score weight in hybrid fusion |
| `VECTOR_WEIGHT` | No | `0.7` | Vector score weight in hybrid fusion |
| `SEARCH_LAMBDA_TIMEOUT_SECONDS` | No | `30` | Lambda invoke timeout |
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

## Infrastructure History

This project originally used **Amazon OpenSearch Serverless** for hybrid search (BM25 + neural vector via ML Connector). While fully functional, OpenSearch Serverless had a significant cost problem: **~US$536/month idle** due to its minimum 2-OCU requirement.

After evaluating alternatives (see [docs/opensearch-alternatives-comparison.md](../docs/opensearch-alternatives-comparison.md) and [PR #12](https://github.com/ayrtondenner/aws-rag-bot-v2/pull/12)), the project migrated to **Lambda + FAISS + BM25 + S3** — achieving the same hybrid search quality at **~US$0.05/month** (a 99.99% cost reduction). The Terraform infrastructure is defined in `infra/`.
