# Experiments

## Overview

The `experiments/` folder contains Jupyter notebooks for evaluating and comparing search strategies. These notebooks call the project's REST API (`POST /opensearch/search`) and do **not** modify any application code — they are purely observational.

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

## Summary

| Experiment | Notebook | Key Question |
|------------|----------|-------------|
| Search Type Comparison | `search_type_comparison.ipynb` | When does each search type (hybrid/text/vector) excel? |
| Reranking Strategies | `reranking_strategies.ipynb` | Should we add post-retrieval reranking, and which strategy? |
