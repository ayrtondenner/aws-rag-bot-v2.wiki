# Google ADK Agent

## Overview

This project includes an agent layer built with **Google Agent Development Kit (ADK)**. A root agent coordinates user requests by delegating to three specialised sub-agents, each with domain-specific tools.

Agent tools are defined in shared modules (`shared/s3_tools.py`, `shared/document_tools.py`, `shared/opensearch_tools.py`) so they can be reused by both the ADK agent and the [MCP Server](MCP-Server).

## Agent Architecture

```mermaid
graph TD
    User["User Request"]
    Root["root_agent\n(coordinator)"]
    S3A["s3_agent\n3 tools + transfer"]
    DocA["document_agent\n2 tools + transfer"]
    OSA["opensearch_agent\n5 tools + transfer"]

    User --> Root
    Root -->|S3 request| S3A
    Root -->|Local docs request| DocA
    Root -->|Search/index request| OSA
    S3A -->|transfer_to_root| Root
    DocA -->|transfer_to_root| Root
    OSA -->|transfer_to_root| Root
```

## Root Agent

The root agent is the main coordinator. It analyses user requests and delegates to the appropriate sub-agent. It does not have its own tools — it only routes.

- **Model**: AWS Bedrock Claude Sonnet 4 via LiteLLM
- **Sub-agents**: `s3_agent`, `document_agent`, `opensearch_agent`

**Key file**: `agent/agent_factory.py` — `build_root_agent()`

## S3 Sub-Agent

Handles S3 bucket operations. If the user omits a bucket name, it defaults to the SageMaker docs bucket from `S3_BUCKET_NAME`.

| Tool | Description |
|------|-------------|
| `s3_bucket_exists` | Check whether an S3 bucket exists and is accessible |
| `s3_list_bucket_files` | List objects in the configured bucket (optional prefix filter) |
| `s3_get_file_content` | Fetch an object's content by key |
| `s3_transfer_to_root` | Transfer control back to the root agent |

**Key files**: `agent/agent_factory.py` — `build_s3_agent()`, `shared/s3_tools.py`

## Document Sub-Agent

Handles local documentation operations — listing and reading files from the `sagemaker-docs/` folder.

| Tool | Description |
|------|-------------|
| `list_local_sagemaker_docs` | List files in the local `sagemaker-docs/` folder |
| `get_local_sagemaker_doc_content` | Fetch a local doc file's content by filename |
| `document_transfer_to_root` | Transfer control back to the root agent |

**Key files**: `agent/agent_factory.py` — `build_document_agent()`, `shared/document_tools.py`

## OpenSearch Sub-Agent

Handles search and index operations against the OpenSearch index.

| Tool | Description |
|------|-------------|
| `opensearch_query` | Search documents using hybrid (BM25 + neural), text-only, or vector-only strategies |
| `opensearch_index_document` | Index a single document (auto-chunks, skips duplicates) |
| `opensearch_document_exists` | Check whether a document filename is already indexed |
| `opensearch_list_indexed_documents` | List all unique indexed document filenames |
| `opensearch_get_index_stats` | Get index-level statistics (document count, status) |
| `transfer_to_root` | Transfer control back to the root agent |

**Key files**: `agent/agent_factory.py` — `build_opensearch_agent()`, `shared/opensearch_tools.py`

## Shared Tools

Tool functions live in the `shared/` package and are used by both the ADK agent and the MCP server. Each module exposes a `build_<domain>_tools()` factory function that returns a list of `FunctionTool` instances.

| Module | Factory | Tools |
|--------|---------|-------|
| `shared/s3_tools.py` | `build_s3_tools()` | S3 bucket operations |
| `shared/document_tools.py` | `build_document_tools()` | Local document operations |
| `shared/opensearch_tools.py` | `build_opensearch_tools()` | OpenSearch search and index |

The `shared/__init__.py` module also defines cross-cutting helpers like `transfer_to_root` and `DEFAULT_SAGEMAKER_DOCS_BUCKET_NAME`.

## LLM Model

The agent uses **AWS Bedrock — Claude Sonnet 4** via LiteLLM:

| Setting | Default Value |
|---------|---------------|
| Inference profile ID | `global.anthropic.claude-sonnet-4-20250514-v1:0` |
| Model ID | `anthropic.claude-sonnet-4-20250514-v1:0` |

The cross-region inference profile is preferred for reliability. Override with `ANTHROPIC_MODEL` environment variable if needed.

**Key file**: `agent/settings.py`

## Running the Agent

To avoid port conflicts with the FastAPI app (port 8000), run the ADK web UI on **port 8001**:

```bash
adk web --port 8001
```

This launches a browser-based chat interface for interacting with the agent.

## Example Conversations

### Example 1 — S3 bucket checks, listing, and file content

```text
User: hi!
Agent: Hello! I can help with S3 operations (bucket exists, list files, fetch content). What would you like to do?

User: Check if the bucket for sagemaker docs is created
Agent: (delegates to s3_agent) The SageMaker docs bucket exists and is accessible.

User: And what about the "opensearch-vectors" bucket? Was it created already?
Agent: (s3_agent) The "opensearch-vectors" bucket does not exist or is not accessible.

User: Ok, back to sagemaker bucket. How many texts do we have stored in it?
Agent: (s3_agent) Lists objects and summarizes the count (example output: 336 markdown files under `sagemaker-docs/`).

User: Ok, give me content for file "sagemaker-algo-common-data-formats" in this bucket then
Agent: (s3_agent) Fetches `sagemaker-docs/sagemaker-algo-common-data-formats.md` and returns its content.

User: Is there a file named "sagemaker-random-ideas" stored in this bucket?
Agent: (s3_agent) Searches by prefix and confirms no matching files.
```

**Notes:**
- If you omit a bucket name, the agent uses the default bucket from `S3_BUCKET_NAME`.
- For content fetches, providing the full key (e.g. `sagemaker-docs/<name>.md`) is the most reliable.

### Example 2 — Comparing local docs vs S3 docs (agent delegation)

```text
User: hi there!
Agent: Hello! I can help with S3 bucket operations and local documentation tasks.

User: I wanna check if we have the same amount of documents in both local folder and S3 bucket for sagemaker documentation.
Agent: (root_agent) Starts with local docs.
Agent: (delegates to document_agent) Counts files in `sagemaker-docs/`.
Agent: (document_agent -> root_agent) Reports local count (example: 336).
Agent: (delegates to s3_agent) Lists objects in the configured S3 bucket.
Agent: Summarizes whether the counts match.
```

This is a good "handoff" example: the root agent coordinates the work, while sub-agents do the specialist operations and transfer control back when done.

## Agent Settings

The `Settings` frozen dataclass (`agent/settings.py`) holds all agent configuration:

| Field | Default | Description |
|-------|---------|-------------|
| `app_name` | `aws_rag_bot` | ADK application name |
| `session_id` | Random UUID | Unique session identifier |
| `bedrock_inference_profile_id` | Cross-region Claude Sonnet 4 | LLM inference profile |
| `bedrock_model_id` | Claude Sonnet 4 model ID | Bedrock model identifier |
| `_anthropic_model` | Derived from env vars | LiteLLM model string (auto-computed) |

The `validate()` method checks that the model configuration is properly set before use.
