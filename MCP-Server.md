# MCP Server

## Overview

This project includes an **MCP (Model Context Protocol) server** built with **FastMCP**. It exposes the same tool-style capabilities as the ADK agent, allowing MCP-compatible clients (such as Claude Desktop, Cursor, or other LLM tools) to interact with the project's S3, document, and OpenSearch functionality.

## Architecture

The MCP server delegates to the same shared tool functions used by the ADK agent:

```
mcp_server/
├── __init__.py          # Creates the FastMCP instance: mcp = FastMCP("aws-rag-bot-mcp")
├── main.py              # Entry point: sets port 8002, runs streamable-http transport
├── s3_tools.py          # @mcp.resource decorators wrapping shared/s3_tools functions
├── document_tools.py    # @mcp.resource decorators wrapping shared/document_tools functions
└── opensearch_tools.py  # @mcp.resource decorators wrapping shared/opensearch_tools functions
```

- Tool modules are **side-effect imports** — importing them registers `@mcp.resource` decorators on the shared `mcp` instance.
- All tool implementations call the same functions in `shared/s3_tools.py`, `shared/document_tools.py`, and `shared/opensearch_tools.py`.

## Available Tools (10 total)

### S3 Tools

| Tool | Description |
|------|-------------|
| `s3_bucket_exists` | Check whether the configured S3 bucket exists and is accessible |
| `s3_list_bucket_files` | List objects in the configured S3 bucket (optional prefix filter, max keys) |
| `s3_get_file_content` | Fetch an object's content by key (optional encoding) |

### Document Tools

| Tool | Description |
|------|-------------|
| `list_local_sagemaker_docs` | List files in the local `sagemaker-docs/` folder |
| `get_local_sagemaker_doc_content` | Read a local doc file's content by filename |

### OpenSearch Tools

| Tool | Description |
|------|-------------|
| `opensearch_query` | Search indexed documents (hybrid, text, or vector mode) |
| `opensearch_index_document` | Index a single document (auto-chunks, skips duplicates) |
| `opensearch_document_exists` | Check if a document filename is already indexed |
| `opensearch_list_indexed_documents` | List all unique indexed document filenames |
| `opensearch_get_index_stats` | Get index-level statistics (document count, status) |

## Running the Server

```bash
python -m mcp_server.main
```

The server starts on **port 8002** using the **streamable-http** transport. The MCP endpoint is available at:

```
http://127.0.0.1:8002/mcp
```

## Required Environment

S3 tools require `S3_BUCKET_NAME` (unless you pass `bucket_name` to tools that accept it) and AWS credentials via the usual AWS environment variables or config.

OpenSearch tools require `OPENSEARCH_ENDPOINT` and `OPENSEARCH_INDEX_NAME`.

See [AWS Technologies — Environment Variables](AWS-Technologies#environment-variables-reference) for the full list.

## Integration with MCP Clients

To connect an MCP-compatible client to this server, configure it with the endpoint URL:

```
http://127.0.0.1:8002/mcp
```

The server uses FastMCP's streamable-http transport, which supports both request-response and streaming patterns.

## Smoke Testing

A smoke test script is available at `scripts/mcp_smoke_test.py`:

```bash
# With the server already running:
python scripts/mcp_smoke_test.py --url http://127.0.0.1:8002/mcp

# Or let the script start/stop the server automatically:
python scripts/mcp_smoke_test.py --start-server --host 127.0.0.1 --port 8002
```
