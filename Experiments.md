# Experiments

## Overview

The `experiments/` folder contains Jupyter notebooks for evaluating and comparing search strategies. These notebooks call the project's REST API and do **not** modify any application code — they are purely observational. Experiments 1-2 are read-only; Experiments 3-4 temporarily modify the OpenSearch index (clearing and re-indexing with different parameters) but restore the default configuration at the end.

All result sections are **placeholders** that will be updated after running the notebooks with the actual OpenSearch index populated with sagemaker-docs.

## Prerequisites

- FastAPI server running on `localhost:8000`
- OpenSearch index populated with sagemaker-docs (336 documents)
- Additional Python packages:

```bash
pip install -r experiments/requirements.txt
```

## Running the Experiments

```bash
# Start the FastAPI server (in a separate terminal)
conda run --prefix .venv uvicorn main:app --host 0.0.0.0 --port 8000

# Launch Jupyter from the experiments/ directory
jupyter notebook experiments/
```

---

## Experiment 1: Search Type Comparison

**Notebook:** `experiments/search_type_comparison.ipynb`

### What It Tests

Compares the three search types supported by the project — **hybrid**, **text** (BM25), and **vector** (neural) — across 9 carefully designed queries to understand when each search type excels and how much their result sets overlap.

### Query Categories

| Category | Example Query | Expected Winner | Rationale |
|----------|--------------|-----------------|-----------|
| **Exact technical terms** | `"RetainAllVariantProperties"` | Text (BM25) | BM25 matches exact tokens directly; embeddings dilute rare technical identifiers |
| **Conceptual / semantic** | `"How do I make sure my notebook isn't exposed to the internet?"` | Vector (Neural) | No exact token overlap with documents; embeddings capture meaning |
| **Mixed terms + concepts** | `"What IAM permissions does an execution role need to run a training job?"` | Hybrid | Contains precise terms that anchor the domain + conceptual framing |

### Search Types Explained

| Search Type | Mechanism | Strengths | Weaknesses |
|-------------|-----------|-----------|------------|
| **Text (BM25)** | Term-frequency matching via `multi_match` on `filename` + `content` | Fast, excellent for exact keyword matches, well-understood scoring | Misses semantically similar content, no understanding of meaning |
| **Vector (Neural)** | Embedding similarity search via ML Connector → Titan V2 on `content_embedding` | Captures semantic meaning, handles paraphrasing and conceptual queries | May dilute rare technical terms, requires embedding infrastructure |
| **Hybrid** | Combines both via search pipeline: min_max normalization + arithmetic_mean [0.3 BM25, 0.7 neural] | Best of both worlds — combines keyword precision with semantic understanding | Weights are static (not query-dependent), adds pipeline complexity |

### Metrics

- **Jaccard Similarity**: Proportion of shared results between search types (set-based, ignores ranking)
- **Rank-Biased Overlap (RBO)**: Position-weighted overlap — agreement at the top of the list matters more (p=0.9)
- **Score Distributions**: How relevance scores compare across search types for each query category
- **Unique Documents**: Documents that appear exclusively in one search type's results

### Results

_To be filled after running the notebook._

### Key Questions

1. Which search type produced the most relevant results for each query category?
2. How much overlap exists between search types?
3. Are the current hybrid weights (0.3 BM25, 0.7 neural) appropriate?
4. Should hybrid remain the default, or should users be able to select search type?

---

## Experiment 2: Reranking Strategies

**Notebook:** `experiments/reranking_strategies.ipynb`

### What It Tests

Compares four post-retrieval reranking strategies applied to hybrid search results. The current system performs **no reranking** — results are returned directly from OpenSearch's search pipeline. This experiment evaluates whether adding a reranking step improves result quality and at what cost.

### Strategy 1: No Reranking (Baseline)

The current production behavior. OpenSearch's search pipeline combines BM25 and neural scores:

1. **Normalization**: `min_max` — scales each score set to [0, 1]
2. **Combination**: `arithmetic_mean` with weights `[0.3, 0.7]` — 30% BM25 + 70% neural

| Aspect | Details |
|--------|---------|
| **Quality** | Moderate — simple weighted average |
| **Latency** | Lowest — single OpenSearch call |
| **Cost** | Free |
| **Complexity** | None |

### Strategy 2: Reciprocal Rank Fusion (RRF)

Retrieves text and vector results separately, then fuses using the RRF formula: `score(d) = sum(1 / (k + rank))` across result lists.

| Aspect | Details |
|--------|---------|
| **Quality** | Moderate+ — robust to score scale differences |
| **Latency** | Low — two OpenSearch calls + arithmetic |
| **Cost** | Free |
| **Complexity** | Low — pure algorithm, no model |
| **Parameters** | k=60 (standard default) |

**Pros:**
- No model required, fast, well-studied in IR literature
- Robust to score scale differences between rankers
- Simple to implement and maintain

**Cons:**
- Ignores actual relevance scores — only uses rank positions
- Cannot distinguish between a document that barely made the cutoff vs. one that scored very highly

### Strategy 3: Cross-Encoder Reranking

Retrieves top-20 hybrid results, reranks each (query, passage) pair using `cross-encoder/ms-marco-MiniLM-L-6-v2` (22M parameters, ~80MB).

| Aspect | Details |
|--------|---------|
| **Quality** | High — joint query-passage cross-attention |
| **Latency** | Medium — ~100-500ms for 20 passages (local inference) |
| **Cost** | Free (runs locally) |
| **Complexity** | Medium — requires model download |
| **Parameters** | top_k=10 output from 20 candidates |

**Pros:**
- Full cross-attention between query and passage tokens captures nuanced relevance
- Runs locally — no API cost or rate limits
- Well-established approach in the IR community

**Cons:**
- Requires ~80MB model download on first use
- Adds latency proportional to number of passages
- Model trained on general web data — may not perfectly fit AWS technical docs

### Strategy 4: LLM-Based Reranking (Bedrock Claude 3 Haiku)

Retrieves top-10 hybrid results, asks Claude 3 Haiku to rate each passage's relevance on a 0-10 scale via Bedrock.

| Aspect | Details |
|--------|---------|
| **Quality** | Highest potential — full language understanding |
| **Latency** | High — ~1-2s per passage, ~10-20s per query |
| **Cost** | ~$0.01 per full run (60 API calls) |
| **Complexity** | Medium — requires AWS credentials and Bedrock access |
| **Parameters** | Claude 3 Haiku model, 0-10 scoring scale |

**Pros:**
- Highest potential quality — understands nuance, context, intent
- Handles domain-specific terminology well
- No local model download

**Cons:**
- Expensive at scale (cost per result per query)
- Slow due to sequential API calls
- Rate limits may throttle concurrent requests
- Score parsing can be fragile

### Metrics

- **Side-by-side result comparison**: Top-5 results from each strategy per query
- **Kendall's Tau rank correlation**: How much strategies agree on ranking (1.0 = perfect agreement)
- **Latency comparison**: Average, min, and max latency per strategy

### Results

_To be filled after running the notebook._

### Key Questions

1. Did any reranking strategy consistently improve over the baseline?
2. How much rank correlation exists between strategies?
3. Is the latency cost of cross-encoder reranking acceptable for production?
4. Did the LLM reranker agree with the cross-encoder? (If so, the cheaper cross-encoder may suffice)
5. Which strategy offers the best quality/latency/cost tradeoff for production?

---

## Experiment 3: Chunking Strategy Comparison

**Notebook:** `experiments/chunking_strategy_comparison.ipynb`

### What It Tests

Evaluates how chunk size and overlap parameters affect search result quality. The current system uses a fixed `chunk_size=500` and `chunk_overlap=50`. This experiment tests whether different configurations produce measurably different search results.

### Phase 1: Chunk Size Comparison

Tests three chunk sizes with proportional overlap (~10% of chunk size):

| Configuration | chunk_size | chunk_overlap | Rationale |
|---------------|-----------|---------------|-----------|
| **Small** | 256 | 25 | Fine-grained chunks — more chunks per document, higher precision, but each chunk carries less context |
| **Medium** | 512 | 50 | Close to current production setting (500/50) — balanced tradeoff |
| **Large** | 1024 | 100 | Coarser chunks — fewer chunks per document, more context per chunk, but may dilute relevance |

### Phase 2: Overlap Sensitivity

For the best-performing chunk_size from Phase 1, tests four overlap values:

| Overlap | % of chunk_size | Expected Effect |
|---------|----------------|-----------------|
| 0 | 0% | No redundancy — risk of losing context at chunk boundaries |
| 50 | ~10% | Minimal overlap (current default) |
| 100 | ~20% | Moderate overlap — more boundary context preserved |
| 200 | ~40% | High overlap — significant chunk redundancy, larger index |

### Methodology

Each configuration requires a full delete-reindex-search cycle:
1. Clear all documents from the index
2. Re-index all sagemaker-docs with the new parameters
3. Run 9 test queries (same as Experiment 1) using hybrid search
4. Collect results for comparison

Total runtime: ~20-30 minutes for all 7 configurations.

### Metrics

- **Chunk statistics**: Total chunks and average chunk size per configuration
- **Jaccard Similarity**: Result set overlap between configurations (set-based)
- **Rank-Biased Overlap (RBO)**: Position-weighted agreement between configurations (p=0.9)
- **Score Distributions**: Relevance score comparison across configurations by query category

### Results

_To be filled after running the notebook._

### Key Questions

1. Does chunk size significantly affect search result quality for this corpus?
2. Is the current chunk_size=500 near-optimal, or is there a clearly better option?
3. How sensitive are results to overlap size?
4. Do larger chunks improve results for conceptual queries at the expense of precise term matching?
5. Should we update the default chunk_size and chunk_overlap?

---

## Experiment 4: Text Splitter Comparison

**Notebook:** `experiments/text_splitter_comparison.ipynb`

### What It Tests

Compares different LangChain text splitting strategies for the markdown document corpus. The current system uses `RecursiveCharacterTextSplitter` with generic separators. Since all documents are markdown, markdown-aware splitters may produce higher-quality chunks.

### Splitters Compared

| Splitter | Approach | Key Difference |
|----------|----------|---------------|
| **RecursiveCharacterTextSplitter** (baseline) | Generic separators: `\n\n`, `\n`, ` `, `""` | Current production splitter |
| **RecursiveCharacterTextSplitter (Markdown)** | Markdown-aware separators: headers, code fences, lists | Respects markdown structure in split decisions |
| **MarkdownHeaderTextSplitter** | Splits on `#`/`##`/`###` headers, preserves hierarchy | Structurally-driven chunks with header context |

### Two-Part Analysis

**Part A — Local Chunk Analysis (no API needed):**
- Chunk count per splitter across all documents
- Chunk size distributions (histograms)
- Example chunks from the same document under each splitter
- Qualitative comparison of chunk boundaries

**Part B — Search Quality Comparison:**
- Each splitter's chunks are indexed into OpenSearch using a pre-chunked indexing approach (each chunk indexed as a separate document with `chunk_size=99999` to prevent re-splitting)
- Same 6 test queries (from Experiment 2) run against each splitter's index
- Search result quality compared across splitters

### Metrics

- **Chunk statistics**: Count, size distribution, min/max/std per splitter
- **Jaccard Similarity**: Result set overlap between splitter results (by source filename)
- **Rank-Biased Overlap (RBO)**: Position-weighted agreement between splitters
- **Score Distributions**: Relevance scores per splitter
- **Qualitative comparison**: Example chunk content from each splitter

### Results

_To be filled after running the notebook._

### Key Questions

1. Do markdown-aware splitters produce meaningfully different chunks for this corpus?
2. Does the MarkdownHeaderTextSplitter's structural awareness improve search quality?
3. Is there a clear winner, or are the differences marginal?
4. Should the project switch from the generic RecursiveCharacterTextSplitter to a markdown-aware alternative?

---

## Summary

| Experiment | Notebook | Key Question |
|------------|----------|-------------|
| Search Type Comparison | `search_type_comparison.ipynb` | When does each search type (hybrid/text/vector) excel? |
| Reranking Strategies | `reranking_strategies.ipynb` | Should we add post-retrieval reranking, and which strategy? |
| Chunking Strategy | `chunking_strategy_comparison.ipynb` | What chunk size and overlap produce the best search results? |
| Text Splitter Comparison | `text_splitter_comparison.ipynb` | Should we use a markdown-aware splitter instead of the generic one? |
