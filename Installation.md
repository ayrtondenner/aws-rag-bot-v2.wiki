# Installation

## Prerequisites

- **Python 3.11**
- **Conda** (Miniconda or Anaconda)
- **AWS account** with access to S3, Bedrock, and OpenSearch Serverless
- **AWS CLI** configured with credentials (explicit keys, named profile, or instance role)

## Clone the Repository

Clone with submodules in one step:

```bash
git clone --recurse-submodules https://github.com/ayrtondenner/aws-rag-bot-v2.git
```

If you already cloned without `--recurse-submodules`, initialise the submodule manually:

```bash
git submodule update --init --recursive
```

### Automatic Submodule Updates (optional)

The repo ships a `post-checkout` git hook in `.githooks/` that runs `git submodule update --init --recursive` automatically after every clone or branch switch. Activate it once:

```bash
git config core.hooksPath .githooks
```

## Create the Conda Environment

Install all dependencies from the `environment.yml` file:

```bash
conda env create -f environment.yml
conda activate aws-rag-bot
```

This installs Python 3.11 and all required packages including FastAPI, LangChain, Google ADK, FastMCP, aioboto3, opensearch-py, pytest, and more.

## Environment Variables

Create a `.env` file (see `.env.example` for reference) with the required variables:

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `S3_BUCKET_NAME` | Yes | — | Default S3 bucket name |
| `AWS_REGION` / `AWS_DEFAULT_REGION` | No | — | AWS region |
| `S3_ENDPOINT_URL` | No | — | Custom S3 endpoint (e.g. LocalStack) |
| `OPENSEARCH_ENDPOINT` | Yes | — | OpenSearch Serverless collection endpoint URL |
| `OPENSEARCH_INDEX_NAME` | Yes | — | OpenSearch index name |
| `OPENSEARCH_REGION` | No | Falls back to `AWS_REGION` | Region for OpenSearch SigV4 signing |
| `OPENSEARCH_SERVICE_NAME` | No | `aoss` | OpenSearch service name for SigV4 |
| `OPENSEARCH_TIMEOUT_SECONDS` | No | `30` | OpenSearch client timeout |
| `BEDROCK_EMBEDDING_MODEL_ID` | Yes | — | Embedding model (e.g. `amazon.titan-embed-text-v2:0`) |
| `BEDROCK_EMBEDDING_DIM` | No | `1024` | Embedding vector dimensions |
| `BEDROCK_INFERENCE_PROFILE_ID` | No | `global.anthropic.claude-sonnet-4-20250514-v1:0` | LLM inference profile |
| `BEDROCK_MODEL_ID` | No | `anthropic.claude-sonnet-4-20250514-v1:0` | LLM model ID |
| `ANTHROPIC_MODEL` | No | — | LiteLLM model string override |
| `ANTHROPIC_API_KEY` | No | — | API key (if using Anthropic directly) |

AWS credentials can be provided via:
- Explicit keys: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`
- Named profile: `AWS_PROFILE`
- Instance role / SSO (auto-detected by boto3)

## OpenSearch One-Time Setup

Before using search and indexing features, the OpenSearch infrastructure must be provisioned (IAM roles, AOSS policies, collection, ML connector, pipelines, and index).

**Automated (recommended):**

```bash
conda run --prefix .venv python scripts/setup_opensearch.py
```

The script handles the entire setup end-to-end and is idempotent (safe to re-run). See `docs/opensearch_index_setup.md` for configuration options and troubleshooting.

**Manual:** See [RAG and OpenSearch — OpenSearch Index Setup](RAG-and-OpenSearch#opensearch-index-setup) for Dashboard Dev Tools commands.

## Running the Application

### FastAPI Server

```bash
uvicorn main:app --reload
```

Starts on port 8000. Swagger docs available at `http://localhost:8000/docs`.

### Google ADK Agent

```bash
adk web --port 8001
```

Launches the ADK web UI for interacting with the agent.

### MCP Server

```bash
python -m mcp_server.main
```

Starts the MCP server on port 8002. Endpoint: `http://127.0.0.1:8002/mcp`.
