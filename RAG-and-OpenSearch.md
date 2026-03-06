# RAG and Search

## Overview

This project implements a **Retrieval-Augmented Generation (RAG)** pipeline that ingests documents, splits them into chunks, generates vector embeddings, and indexes them for hybrid retrieval (BM25 text matching + FAISS vector search) via an AWS Lambda function.

> **Historical note:** This project originally used Amazon OpenSearch Serverless for hybrid search. Due to its high idle cost (~US$536/month), the infrastructure was migrated to Lambda + FAISS + BM25 + S3 (~US$0.05/month). See [docs/opensearch-alternatives-comparison.md](../docs/opensearch-alternatives-comparison.md) and the [Terraform implementation analysis](https://github.com/ayrtondenner/aws-rag-bot-v2/pull/12) for the full evaluation.

## RAG Pipeline

```mermaid
flowchart LR
    subgraph Ingest
        Doc["Document\n(markdown)"]
        Chunk["Chunking\n500 chars / 50 overlap"]
        Embed["Bedrock\nTitan V2 embed"]
        Index["FAISS + BM25\nartifacts in S3"]
    end

    subgraph Search
        Query["User Query"]
        Lambda["Lambda Function\nFAISS + BM25"]
        Fusion["Hybrid Fusion\nmin_max + arithmetic_mean\n0.3 / 0.7 weights"]
        Results["Ranked Results"]
    end

    Doc --> Chunk --> Embed --> Index
    Query --> Lambda --> Fusion --> Results
    Index -.-> Lambda
```

## Document Corpus

The project includes **336 markdown files** in the `sagemaker-docs/` folder — AWS SageMaker CloudFormation resource definitions and service documentation. These serve as the default corpus for indexing and search.

Documents can be indexed:
- **In bulk** via the `/search/index-local-docs` or `/search/bulk-index` API endpoints — documents are indexed **in parallel** using `asyncio.gather()` with a configurable semaphore (`max_concurrency`, default 5). A `tqdm` progress bar is displayed in the server console during bulk operations. Already-indexed files are automatically skipped (idempotent).
- **Individually** via `/search/index` with filename and content in the request body
- **Via the agent** using the `search_index_document` tool

## Parallelism Strategy

Bulk indexing uses `asyncio.gather()` with an `asyncio.Semaphore(max_concurrency)` to process multiple documents concurrently. This approach was chosen over alternatives for the following reasons:

| Approach | Verdict | Rationale |
|----------|---------|-----------|
| **`asyncio.gather()` + semaphore** | **Chosen** | The work is I/O-bound (Lambda network calls). `index_document()` already uses `asyncio.to_thread()` internally, which offloads blocking I/O to real OS threads. `asyncio.gather()` is the natural async primitive — no new dependencies, minimal code change, and the semaphore caps concurrent requests to avoid overwhelming the Lambda function. |
| `concurrent.futures.ThreadPoolExecutor` | Rejected | The service methods are already `async` and use `asyncio.to_thread()` internally. Wrapping them in an additional thread pool would create nested threading with no benefit and require restructuring the async interface. |
| `concurrent.futures.ProcessPoolExecutor` | Rejected | Network I/O is not CPU-bound, so process-level parallelism is overkill. boto3 sessions and tqdm progress bars cannot be pickled across process boundaries. |

**Key file**: `app/services/search_service.py` — `bulk_index_documents()`

## Chunking Strategy

Text splitting uses LangChain's `RecursiveCharacterTextSplitter`:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `chunk_size` | 500 | Maximum characters per chunk |
| `chunk_overlap` | 50 | Overlap between consecutive chunks |

Both parameters are configurable via API query parameters or request body fields. The splitter recursively tries separators (`\n\n`, `\n`, ` `, `""`) to find natural break points.

**Key file**: `app/services/document_service.py` — `chunk_text()` method

## Embedding

`DocumentService.embed_text()` generates embeddings using LangChain's `BedrockEmbeddings` wrapper:

- Model: **Amazon Titan Text Embeddings V2** (`amazon.titan-embed-text-v2:0`)
- Dimensions: **1024** (configurable via `BEDROCK_EMBEDDING_DIM`)
- Supports both `langchain_aws` and `langchain_community` providers (automatic fallback)

The Lambda function also generates embeddings directly via the Bedrock `InvokeModel` API when processing search queries and indexing documents.

**Key file**: `app/services/document_service.py` — `embed_text()` and `_get_bedrock_embeddings_client()`

## Search Index Architecture

The search index consists of three artifacts stored in S3:

| Artifact | Format | Purpose |
|----------|--------|---------|
| `faiss.index` | FAISS IndexFlatIP | Inner product on L2-normalized vectors (cosine similarity) |
| `corpus.pkl` | Pickled list of dicts | Document metadata: `{doc_id, filename, content}` per chunk |
| `bm25.pkl` | Pickled BM25Okapi | Tokenized corpus for BM25 lexical scoring |

These artifacts are loaded by the Lambda function at invocation time and cached in `/tmp/` for warm invocations.

### Building the Index

Two methods are available:

1. **App startup** — `SearchSetupService.setup_index()` checks if artifacts exist, builds them if missing, and bulk-indexes local docs.
2. **Offline script** — `scripts/build_search_index.py` reads all `sagemaker-docs/`, chunks, embeds, builds indexes, and uploads to S3. Supports `--deploy-lambda` flag to also create/update the Lambda function.

## Hybrid Search

The search engine supports three modes:

| Mode | Description |
|------|-------------|
| `hybrid` (default) | Combines BM25 text matching with FAISS vector search using weighted fusion |
| `text` | BM25-only search on tokenized content |
| `vector` | FAISS embedding similarity search only |

### How Hybrid Search Works

1. A **BM25 query** scores documents by term-frequency relevance against the tokenized corpus.
2. A **vector query** computes cosine similarity (inner product on L2-normalized vectors) between the query embedding and all indexed embeddings via FAISS.
3. **Fusion**: Both score sets are min-max normalized to [0, 1], then combined with a weighted arithmetic mean using weights `[0.3, 0.7]` (BM25 / vector).

**Key file**: `lambda_search/handler.py` — `_hybrid_search()`, `_fuse_scores()`

## Index Fields

| Field | Type | Purpose |
|-------|------|---------|
| `doc_id` | UUID string | Unique chunk identifier |
| `filename` | string | Source document filename (for dedup and filtering) |
| `content` | string | Chunk text content (used for BM25 and display) |
| embedding | float32 vector (1024 dims) | FAISS vector for similarity search |

## Deduplication

Before indexing a document, `document_exists()` checks whether the filename already has chunks in the corpus. If it does, the indexing is skipped silently. This makes all index operations idempotent. The check works correctly during parallel bulk indexing — each document's existence check runs independently via `asyncio.to_thread()`.

**Key file**: `app/services/search_service.py` — `document_exists()`, `index_document()`, `bulk_index_documents()`

## Infrastructure (Terraform)

The search infrastructure is defined as code in `infra/`:

| File | Resources |
|------|-----------|
| `main.tf` | Terraform/provider config |
| `variables.tf` | Configurable variables (region, names, weights, etc.) |
| `s3.tf` | S3 bucket + versioning + encryption + public access block |
| `iam.tf` | Lambda execution role + policies (S3, Bedrock, CloudWatch) |
| `lambda.tf` | Lambda function + CloudWatch log group |
| `outputs.tf` | Output values (ARNs, names) |

Deploy with:

```bash
cd infra
terraform init
terraform apply -var="index_bucket_name=your-bucket-name"
```
