# Architecture

## High-Level Overview

aws-rag-bot-v2 is a **RAG (Retrieval-Augmented Generation) backend** built with a layered architecture. It provides three entry points into the same underlying services:

1. **FastAPI REST API** (port 8000) — traditional HTTP endpoints for document management, search, and S3 operations.
2. **Google ADK Agent** (port 8001) — conversational agent with root + sub-agent delegation.
3. **MCP Server** (port 8002) — FastMCP tool server exposing the same capabilities via the Model Context Protocol.

All three entry points share the same service layer and AWS integrations via a `shared/` tools module.

## System Architecture Diagram

```mermaid
graph TB
    subgraph Entry Points
        Client["REST Client"]
        AgentUI["ADK Web UI\n:8001"]
        MCPClient["MCP Client"]
    end

    subgraph FastAPI App :8000
        Routes["Routes\ns3 | document | search"]
        ErrorHandlers["Error Handlers"]
        Lifespan["Lifespan\nlogging, session, S3 setup,\nSearch setup"]
    end

    subgraph Service Layer
        S3Svc["S3Service\naioboto3"]
        DocSvc["DocumentService\nLangChain"]
        SearchSvc["SearchService\nboto3 Lambda"]
        S3Setup["S3SetupService"]
        SearchSetup["SearchSetupService"]
    end

    subgraph Config
        S3Cfg["S3Config"]
        SearchCfg["SearchConfig"]
    end

    subgraph Shared Tools
        SharedS3["shared/s3_tools"]
        SharedDoc["shared/document_tools"]
        SharedSearch["shared/search_tools"]
    end

    subgraph Agent Layer - Google ADK
        RootAgent["root_agent"]
        S3Agent["s3_agent"]
        DocAgent["document_agent"]
        SearchAgent["search_agent"]
    end

    subgraph MCP Server :8002
        MCPInst["FastMCP"]
        MCPS3["mcp s3_tools"]
        MCPDoc["mcp document_tools"]
        MCPSearch["mcp search_tools"]
    end

    subgraph AWS
        S3["Amazon S3"]
        Bedrock["Bedrock\nClaude Sonnet 4"]
        BedrockEmbed["Bedrock\nTitan V2 Embed"]
        Lambda["AWS Lambda\nFAISS + BM25"]
        IndexBucket["S3\nIndex Artifacts"]
    end

    Client --> Routes
    AgentUI --> RootAgent
    MCPClient --> MCPInst

    Routes --> S3Svc & DocSvc & SearchSvc
    Lifespan --> S3Setup
    Lifespan --> SearchSetup
    S3Setup --> S3Svc
    SearchSetup --> SearchSvc & DocSvc

    S3Svc --> S3
    DocSvc --> BedrockEmbed
    SearchSvc -->|boto3 invoke| Lambda
    Lambda --> IndexBucket
    Lambda --> BedrockEmbed

    RootAgent --> S3Agent & DocAgent & SearchAgent
    S3Agent --> SharedS3
    DocAgent --> SharedDoc
    SearchAgent --> SharedSearch

    MCPInst --> MCPS3 & MCPDoc & MCPSearch
    MCPS3 --> SharedS3
    MCPDoc --> SharedDoc
    MCPSearch --> SharedSearch

    SharedS3 --> S3Svc
    SharedDoc --> DocSvc
    SharedSearch --> SearchSvc

    RootAgent -.->|LiteLLM| Bedrock

    S3Cfg -.-> S3Svc
    SearchCfg -.-> SearchSvc
```

## Project Structure

```
├── .github/
│   ├── copilot-instructions.md       # General Copilot instructions
│   └── copilot-code-instructions.md  # Code generation workflow & patterns
├── .githooks/
│   └── post-checkout                 # Auto-init submodules after clone/checkout
├── app/
│   ├── error_handlers.py             # Centralised exception-to-HTTP-response handlers
│   ├── models/                       # Pydantic request/response models
│   ├── routes/                       # FastAPI route modules (one per domain)
│   ├── services/
│   │   ├── config/                   # Frozen dataclass configs loaded from env vars
│   │   ├── setup/                    # One-time infrastructure provisioning services
│   │   ├── dependencies.py           # FastAPI dependency providers (factory functions)
│   │   └── *_service.py              # Domain service classes
├── agent/
│   ├── agent_factory.py              # Agent builder functions (root + sub-agents)
│   ├── agent.py                      # ADK entry point (root_agent symbol)
│   ├── runtime.py                    # Session/runner initialization
│   └── settings.py                   # Agent settings (frozen dataclass)
├── shared/
│   ├── __init__.py                   # Cross-cutting helpers
│   ├── s3_tools.py                   # S3 tool functions + build_s3_tools()
│   ├── document_tools.py             # Local-document tool functions + build_document_tools()
│   └── search_tools.py               # Search tool functions + build_search_tools()
├── mcp_server/
│   ├── __init__.py                   # FastMCP instance (mcp = FastMCP(...))
│   ├── main.py                       # MCP server entry point (port 8002)
│   ├── s3_tools.py                   # MCP resource wrappers for S3
│   ├── document_tools.py             # MCP resource wrappers for local documents
│   └── search_tools.py               # MCP resource wrappers for search
├── lambda_search/
│   ├── __init__.py
│   ├── handler.py                    # Lambda function: FAISS + BM25 hybrid search
│   └── requirements.txt              # Lambda-specific dependencies
├── infra/                            # Terraform infrastructure (Lambda, S3, IAM)
├── tests/
│   ├── conftest.py                   # Shared pytest fixtures (FastAPI test app, TestClient)
│   ├── services/                     # Service-layer unit tests (fake client pattern)
│   └── routes/                       # Route-layer tests (stub service + dependency override)
├── sagemaker-docs/                   # Local markdown documentation corpus (336 files)
├── experiments/                      # Jupyter notebooks for search experiments
│   ├── helpers.py                    # Shared utilities for notebooks
│   ├── requirements.txt             # Experiment-only Python dependencies
│   ├── search_type_comparison.ipynb  # Experiment 1: hybrid vs text vs vector
│   └── reranking_strategies.ipynb   # Experiment 2: reranking strategies
├── scripts/
│   └── build_search_index.py         # Build FAISS+BM25 artifacts and upload to S3
├── archive/                          # Archived scripts (e.g. former OpenSearch setup)
├── docs/
│   └── search_index_setup.md         # Search index setup guide
├── wiki/                             # GitHub Wiki (git submodule)
├── main.py                           # FastAPI app entry point (lifespan, routers)
└── environment.yml                   # Conda environment definition
```

## Layered Design

The codebase follows a strict layered architecture. Each layer has a single responsibility:

| Layer | Location | Responsibility |
|-------|----------|---------------|
| **Config** | `app/services/config/` | Frozen dataclasses loaded from environment variables (`S3Config`, `SearchConfig`) |
| **Models** | `app/models/` | Pydantic `BaseModel` classes for request/response validation |
| **Services** | `app/services/*_service.py` | Domain logic with private `_client()` factories for testability |
| **Dependencies** | `app/services/dependencies.py` | FastAPI `Depends()` factory functions |
| **Routes** | `app/routes/` | FastAPI endpoints (one module per domain) |
| **Error Handlers** | `app/error_handlers.py` | Maps service errors to HTTP responses (e.g. `S3ServiceError` → 502) |
| **Shared Tools** | `shared/` | Tool functions reused by both Agent and MCP layers |
| **Agent** | `agent/` | Google ADK agents (root + sub-agents) |
| **MCP** | `mcp_server/` | FastMCP resource wrappers over shared tools |

## Startup Process

When the FastAPI app starts (`main.py`), the lifespan context manager runs the following steps:

1. **Logging initialization** — `_ensure_logging()` configures a consistent `%(levelname)s: %(message)s` format.
2. **HTTP session creation** — Creates a singleton `aiohttp.ClientSession` stored on `app.state` for reuse across the app lifetime.
3. **S3 bucket provisioning** — `S3SetupService.setup_bucket()` ensures the configured S3 bucket exists, creating it if absent (idempotent, region-aware). **Fatal on failure** — the app will not start without S3.
4. **Search index setup** — `SearchSetupService.setup_index()` checks if the Lambda function and FAISS/BM25 artifacts exist in S3, builds/deploys them if missing, and bulk-indexes local `sagemaker-docs/` files (idempotent — already-indexed documents are skipped). **Non-fatal on failure** — if setup fails, the app logs a warning and continues. Documents can be indexed later via `POST /search/index-local-docs`.
5. **Router registration** — S3, document, and search routers are included on the app.
6. **Error handler registration** — `register_error_handlers(app)` attaches service-error → HTTP-response mappings.

On shutdown, the aiohttp session is closed.

## Copilot Instructions

This project uses [VS Code custom instruction files](https://aka.ms/vscode-ghcp-custom-instructions) to guide GitHub Copilot:

| File | Scope | Description |
|------|-------|-------------|
| `.github/copilot-instructions.md` | General (always included) | Project overview, tech stack, coding conventions, env vars |
| `.github/copilot-code-instructions.md` | Code generation | Step-by-step workflow: Config → Models → Service → Dependencies → Routes → Tests → Shared Tools → Agent → MCP |

These files are git-tracked and automatically picked up by VS Code — no `settings.json` configuration required.
