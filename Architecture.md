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
        Routes["Routes\ns3 | document | opensearch"]
        ErrorHandlers["Error Handlers"]
        Lifespan["Lifespan\nlogging, session, S3 setup,\nOpenSearch setup"]
    end

    subgraph Service Layer
        S3Svc["S3Service\naioboto3"]
        DocSvc["DocumentService\nLangChain"]
        OSSvc["OpenSearchService\nopensearch-py"]
        S3Setup["S3SetupService"]
        OSSetup["OpenSearchSetupService"]
    end

    subgraph Config
        S3Cfg["S3Config"]
        OSCfg["OpenSearchConfig"]
    end

    subgraph Shared Tools
        SharedS3["shared/s3_tools"]
        SharedDoc["shared/document_tools"]
        SharedOS["shared/opensearch_tools"]
    end

    subgraph Agent Layer - Google ADK
        RootAgent["root_agent"]
        S3Agent["s3_agent"]
        DocAgent["document_agent"]
        OSAgent["opensearch_agent"]
    end

    subgraph MCP Server :8002
        MCPInst["FastMCP"]
        MCPS3["mcp s3_tools"]
        MCPDoc["mcp document_tools"]
        MCPOS["mcp opensearch_tools"]
    end

    subgraph AWS
        S3["Amazon S3"]
        Bedrock["Bedrock\nClaude Sonnet 4"]
        BedrockEmbed["Bedrock\nTitan V2 Embed"]
        OpenSearch["OpenSearch\nServerless"]
    end

    Client --> Routes
    AgentUI --> RootAgent
    MCPClient --> MCPInst

    Routes --> S3Svc & DocSvc & OSSvc
    Lifespan --> S3Setup
    Lifespan --> OSSetup
    S3Setup --> S3Svc
    OSSetup --> OSSvc & DocSvc

    S3Svc --> S3
    DocSvc --> BedrockEmbed
    OSSvc --> OpenSearch
    OpenSearch -.->|ML Connector| BedrockEmbed

    RootAgent --> S3Agent & DocAgent & OSAgent
    S3Agent --> SharedS3
    DocAgent --> SharedDoc
    OSAgent --> SharedOS

    MCPInst --> MCPS3 & MCPDoc & MCPOS
    MCPS3 --> SharedS3
    MCPDoc --> SharedDoc
    MCPOS --> SharedOS

    SharedS3 --> S3Svc
    SharedDoc --> DocSvc
    SharedOS --> OSSvc

    RootAgent -.->|LiteLLM| Bedrock

    S3Cfg -.-> S3Svc
    OSCfg -.-> OSSvc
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
│   └── opensearch_tools.py           # OpenSearch tool functions + build_opensearch_tools()
├── mcp_server/
│   ├── __init__.py                   # FastMCP instance (mcp = FastMCP(...))
│   ├── main.py                       # MCP server entry point (port 8002)
│   ├── s3_tools.py                   # MCP resource wrappers for S3
│   ├── document_tools.py             # MCP resource wrappers for local documents
│   └── opensearch_tools.py           # MCP resource wrappers for OpenSearch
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
├── plans/                            # Planning/prompt documents
├── scripts/                          # Utility/smoke-test scripts
│   └── setup_opensearch.py           # Automated AOSS infrastructure setup (IAM, policies, collection, index)
├── docs/
│   └── opensearch_index_setup.md     # OpenSearch setup guide (automated + manual reference)
├── wiki/                             # GitHub Wiki (git submodule)
├── main.py                           # FastAPI app entry point (lifespan, routers)
└── environment.yml                   # Conda environment definition
```

## Layered Design

The codebase follows a strict layered architecture. Each layer has a single responsibility:

| Layer | Location | Responsibility |
|-------|----------|---------------|
| **Config** | `app/services/config/` | Frozen dataclasses loaded from environment variables (`S3Config`, `OpenSearchConfig`) |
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
4. **OpenSearch document indexing** — `OpenSearchSetupService.setup_index()` reads all local `sagemaker-docs/` files and bulk-indexes them into OpenSearch (idempotent — already-indexed documents are skipped). **Non-fatal on failure** — if OpenSearch is unreachable, the app logs a warning and continues. Documents can be indexed later via `POST /opensearch/index-local-docs`.
5. **Router registration** — S3, document, and OpenSearch routers are included on the app.
6. **Error handler registration** — `register_error_handlers(app)` attaches service-error → HTTP-response mappings.

On shutdown, the aiohttp session is closed.

## Copilot Instructions

This project uses [VS Code custom instruction files](https://aka.ms/vscode-ghcp-custom-instructions) to guide GitHub Copilot:

| File | Scope | Description |
|------|-------|-------------|
| `.github/copilot-instructions.md` | General (always included) | Project overview, tech stack, coding conventions, env vars |
| `.github/copilot-code-instructions.md` | Code generation | Step-by-step workflow: Config → Models → Service → Dependencies → Routes → Tests → Shared Tools → Agent → MCP |

These files are git-tracked and automatically picked up by VS Code — no `settings.json` configuration required.
