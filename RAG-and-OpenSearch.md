# RAG and OpenSearch

## Overview

This project implements a **Retrieval-Augmented Generation (RAG)** pipeline that ingests documents, splits them into chunks, generates vector embeddings, and indexes them into Amazon OpenSearch Serverless for hybrid retrieval (BM25 text matching + neural vector search).

## RAG Pipeline

```mermaid
flowchart LR
    subgraph Ingest
        Doc["Document\n(markdown)"]
        Chunk["Chunking\n500 chars / 50 overlap"]
        Embed["Ingest Pipeline\nTitan V2 auto-embed"]
        Index["OpenSearch Index\nsagemaker-docs"]
    end

    subgraph Search
        Query["User Query"]
        Hybrid["Hybrid Query\nBM25 + Neural"]
        Pipeline["Search Pipeline\nmin_max + arithmetic_mean\n0.3 / 0.7 weights"]
        Results["Ranked Results"]
    end

    Doc --> Chunk --> Embed --> Index
    Query --> Hybrid --> Pipeline --> Results
    Index -.-> Pipeline
```

## Document Corpus

The project includes **336 markdown files** in the `sagemaker-docs/` folder — AWS SageMaker CloudFormation resource definitions and service documentation. These serve as the default corpus for indexing and search.

Documents can be indexed:
- **In bulk** via the `/opensearch/index-local-docs` or `/opensearch/bulk-index` API endpoints — documents are indexed **in parallel** using `asyncio.gather()` with a configurable semaphore (`max_concurrency`, default 5). A `tqdm` progress bar is displayed in the server console during bulk operations. Already-indexed files are automatically skipped (idempotent).
- **Individually** via `/opensearch/index` with filename and content in the request body
- **Via the agent** using the `opensearch_index_document` tool

## Parallelism Strategy

Bulk indexing uses `asyncio.gather()` with an `asyncio.Semaphore(max_concurrency)` to process multiple documents concurrently. This approach was chosen over alternatives for the following reasons:

| Approach | Verdict | Rationale |
|----------|---------|-----------|
| **`asyncio.gather()` + semaphore** | **Chosen** | The work is I/O-bound (OpenSearch network calls). `index_document()` already uses `asyncio.to_thread()` internally, which offloads blocking I/O to real OS threads. `asyncio.gather()` is the natural async primitive — no new dependencies, minimal code change, and the semaphore caps concurrent requests to avoid overwhelming OpenSearch. |
| `concurrent.futures.ThreadPoolExecutor` | Rejected | The service methods are already `async` and use `asyncio.to_thread()` internally. Wrapping them in an additional thread pool would create nested threading with no benefit and require restructuring the async interface. |
| `concurrent.futures.ProcessPoolExecutor` | Rejected | Network I/O is not CPU-bound, so process-level parallelism is overkill. OpenSearch clients, boto3 sessions, and tqdm progress bars cannot be pickled across process boundaries. |

**Key file**: `app/services/opensearch_service.py` — `bulk_index_documents()`

## Chunking Strategy

Text splitting uses LangChain's `RecursiveCharacterTextSplitter`:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `chunk_size` | 500 | Maximum characters per chunk |
| `chunk_overlap` | 50 | Overlap between consecutive chunks |

Both parameters are configurable via API query parameters or request body fields. The splitter recursively tries separators (`\n\n`, `\n`, ` `, `""`) to find natural break points.

**Key file**: `app/services/document_service.py` — `chunk_text()` method

## Embedding

### Client-Side (API)

`DocumentService.embed_text()` generates embeddings using LangChain's `BedrockEmbeddings` wrapper:

- Model: **Amazon Titan Text Embeddings V2** (`amazon.titan-embed-text-v2:0`)
- Dimensions: **1024** (configurable via `BEDROCK_EMBEDDING_DIM`)
- Supports both `langchain_aws` and `langchain_community` providers (automatic fallback)

### Server-Side (ML Connector)

The OpenSearch **ingest pipeline** automatically generates embeddings during indexing:

- ML Connector calls Bedrock Titan V2 via SigV4-signed requests
- Maps the `content` field to `content_embedding` automatically
- No client-side embedding call needed when using the ingest pipeline

**Key file**: `app/services/document_service.py` — `embed_text()` and `_get_bedrock_embeddings_client()`

## OpenSearch Index Setup

> **Recommended**: Use the automated setup script `scripts/setup_opensearch.py` which handles the entire process — IAM roles, AOSS policies, collection creation, ML connector, pipelines, and index — in a single idempotent run. See `docs/opensearch_index_setup.md` for full details.
>
> The manual Dashboard Dev Tools commands are preserved below as a reference.

> **Prerequisites**: Before creating the index, the IAM connector role, AOSS encryption/network/data access policies, and the collection must exist. The setup script handles these automatically. For a deep dive on the permissions model, see `docs/opensearch-aoss-permissions-summary.md`.

### 1. Create the ML Connector (Bedrock Titan Embed V2)

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "Amazon Bedrock - Titan Embed v2",
  "description": "Connector for Amazon Titan Text Embeddings V2 via Bedrock",
  "version": 1,
  "protocol": "aws_sigv4",
  "parameters": {
    "region": "us-west-2",
    "service_name": "bedrock"
  },
  "credential": {
    "roleArn": "arn:aws:iam::916475406025:role/opensearch-bedrock-connector-role"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://bedrock-runtime.us-west-2.amazonaws.com/model/amazon.titan-embed-text-v2:0/invoke",
      "headers": {
        "content-type": "application/json",
        "x-amz-content-sha256": "required"
      },
      "request_body": "{ \"inputText\": \"${parameters.inputText}\" }",
      "pre_process_function": "\n    StringBuilder builder = new StringBuilder();\n    builder.append(\"{\" );\n    builder.append(\"\\\"parameters\\\":{\" );\n    builder.append(\"\\\"inputText\\\":\\\"\" );\n    builder.append(params.text_docs[0]);\n    builder.append(\"\\\"\" );\n    builder.append(\"}\" );\n    builder.append(\"}\" );\n    def result = builder.toString();\n    return result;\n  ",
      "post_process_function": "\n    def name = \"sentence_embedding\";\n    def dataType = \"FLOAT32\";\n    if (params.embedding != null) {\n      def shape = [params.embedding.length];\n      def json = \"{\" +\n        \"\\\"name\\\":\\\"\" + name + \"\\\",\" +\n        \"\\\"data_type\\\":\\\"\" + dataType + \"\\\",\" +\n        \"\\\"shape\\\":\" + shape + \",\" +\n        \"\\\"data\\\":\" + params.embedding +\n        \"}\";\n      return json;\n    }\n    return \"{\\\"error\\\":\\\"No embedding returned\\\"}\";\n  "
    }
  ]
}
```

> Save the `connector_id` from the response.

### 2. Register the Model

Replace `<CONNECTOR_ID>` with the value from step 1.

```json
POST /_plugins/_ml/models/_register
{
  "name": "Bedrock Titan Embed v2",
  "function_name": "remote",
  "description": "Titan Text Embedding V2 via Bedrock connector",
  "connector_id": "<CONNECTOR_ID>"
}
```

> Save the `model_id` from the response.

### 3. Deploy the Model

Replace `<MODEL_ID>` with the value from step 2.

```json
POST /_plugins/_ml/models/<MODEL_ID>/_deploy
```

Verify deployment:

```json
GET /_plugins/_ml/models/<MODEL_ID>
```

You should see `"model_state": "DEPLOYED"`.

### 4. Create the Ingest Pipeline

Replace `<MODEL_ID>` with the value from step 2.

```json
PUT /_ingest/pipeline/sagemaker-docs-ingest-pipeline
{
  "description": "Embeds the 'content' field using Titan Embed v2",
  "processors": [
    {
      "text_embedding": {
        "model_id": "<MODEL_ID>",
        "field_map": {
          "content": "content_embedding"
        }
      }
    }
  ]
}
```

### 5. Create the Search Pipeline

```json
PUT /_search/pipeline/sagemaker-docs-search-pipeline
{
  "description": "Normalisation + weighted combination for hybrid search",
  "phase_results_processors": [
    {
      "normalization-processor": {
        "normalization": {
          "technique": "min_max"
        },
        "combination": {
          "technique": "arithmetic_mean",
          "parameters": {
            "weights": [0.3, 0.7]
          }
        }
      }
    }
  ]
}
```

> Weights: `0.3` for BM25 (text), `0.7` for neural (vector). Adjust as needed.

### 6. Create the Index

```json
PUT /sagemaker-docs
{
  "settings": {
    "index": {
      "knn": true,
      "default_pipeline": "sagemaker-docs-ingest-pipeline"
    }
  },
  "mappings": {
    "properties": {
      "filename": {
        "type": "keyword"
      },
      "content": {
        "type": "text",
        "analyzer": "standard"
      },
      "content_embedding": {
        "type": "knn_vector",
        "dimension": 1024,
        "method": {
          "engine": "faiss",
          "space_type": "l2",
          "name": "hnsw",
          "parameters": {}
        }
      }
    }
  }
}
```

### 7. Verify

Test the ingest pipeline by indexing a document:

```json
POST /sagemaker-docs/_doc
{
  "filename": "test-doc.md",
  "content": "Amazon SageMaker is a fully managed machine learning service."
}
```

Retrieve it and confirm `content_embedding` was populated:

```json
GET /sagemaker-docs/_search
{
  "query": { "match_all": {} },
  "size": 1
}
```

Clean up:

```json
POST /sagemaker-docs/_delete_by_query
{
  "query": { "term": { "filename": "test-doc.md" } }
}
```

## Hybrid Search

The search engine supports three modes:

| Mode | Description |
|------|-------------|
| `hybrid` (default) | Combines BM25 text matching with neural vector search via the search pipeline |
| `text` | BM25-only search on `filename` and `content` fields |
| `vector` | Neural embedding search only on `content_embedding` field |

### How Hybrid Search Works

1. A **BM25 query** (`multi_match` on `filename` + `content`) scores documents by text relevance.
2. A **neural query** computes cosine/L2 similarity between the query embedding and `content_embedding`.
3. The **search pipeline** normalises both score sets using `min_max` and combines them with `arithmetic_mean` using weights `[0.3, 0.7]` (BM25 / neural).

**Key file**: `app/services/opensearch_service.py` — `search()`, `_build_search_body()`, `_build_search_params()`

## Index Mappings

| Field | Type | Purpose |
|-------|------|---------|
| `filename` | `keyword` | Exact-match filtering and deduplication |
| `content` | `text` (standard analyzer) | BM25 text search |
| `content_embedding` | `knn_vector` (1024 dims, FAISS, HNSW, L2) | Neural vector search |

## Pipelines

| Pipeline | Type | Purpose |
|----------|------|---------|
| `sagemaker-docs-ingest-pipeline` | Ingest | Auto-embeds `content` → `content_embedding` using Titan V2 via ML Connector |
| `sagemaker-docs-search-pipeline` | Search | Normalises and combines BM25 + neural scores |

Pipeline names must match the constants in `app/services/opensearch_service.py`.

## Deduplication

Before indexing a document, `document_exists()` checks whether the filename already has chunks in the index. If it does, the indexing is skipped silently. This makes all index operations idempotent. The check works correctly during parallel bulk indexing — each document's existence check runs independently via `asyncio.to_thread()`.

**Key file**: `app/services/opensearch_service.py` — `document_exists()`, `index_document()`, `bulk_index_documents()`

## Notes

- The **connector IAM role** (`opensearch-bedrock-connector-role`) must have `bedrock:InvokeModel` permission on the Titan V2 model ARN and a trust policy allowing `aoss.amazonaws.com` to assume it.
- Pipeline names and index name must match the constants in the application code and `OPENSEARCH_INDEX_NAME` in `.env`.
