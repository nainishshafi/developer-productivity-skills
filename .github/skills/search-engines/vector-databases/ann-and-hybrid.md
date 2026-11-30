# Vector / ANN Databases (Qdrant, Milvus, Pinecone, Weaviate)

**Technical Category:** Vector Database / Approximate Nearest Neighbor (ANN) Engine.
Designed for **semantic similarity search** over high-dimensional embeddings (e.g., 384–3072 dims) using graph or clustering indexes.

## Core Index & Quantization Concepts

- **HNSW (Hierarchical Navigable Small World)**: Graph-based ANN index. Fast recall and low latency, but **RAM-intensive** because the graph and vectors are typically held in memory.
  - Key tuning knobs: `M` (edges per node; higher = better recall, more RAM) and `ef_construct` / `ef_search` (beam width; higher = better recall, slower).
- **IVF / DiskANN**: Partition/disk-backed indexes for billion-scale datasets where holding all raw float32 vectors in RAM is cost-prohibitive.
- **Quantization (SQ / PQ / Binary)**: Compresses `float32` vectors to `int8` (Scalar Quantization, ~4x smaller) or 1-bit (Binary Quantization, ~32x smaller). Always **oversample + rescore** against original vectors (or a cross-encoder) to recover recall.

## Critical Design Rules

1. **Payload Filtering (Pre-filtering vs. Post-filtering)**:
   - Never run ANN search first and filter metadata afterward (post-filtering starves `top_k` when filters are selective).
   - Use **payload indexes** (e.g., `tenant_id`, `category`, `created_at`) so the engine performs **single-stage / filterable HNSW** traversal.
2. **Multi-Tenancy**:
   - Prefer **single collection + `tenant_id` payload index** (with custom shard keys if supported, e.g., Qdrant `tenant` sharding) over creating thousands of separate collections/indexes.
3. **Hybrid Retrieval (Dense + Sparse / BM25)**:
   - Pure dense vectors struggle with exact identifiers (SKUs, error codes, proper nouns).
   - Combine dense vectors with **sparse vectors** (SPLADE / BM25) merged via **Reciprocal Rank Fusion (RRF)**, or pair with a lexical index.
4. **Match Distance Metric to Embedding Model**:
   - Check whether the model was trained for **Cosine**, **Dot Product**, or **L2 (Euclidean)**—using the wrong metric degrades ranking.

## Performance Testing & Benchmarking

Vector benchmarks must measure **both speed and accuracy**—a fast ANN index with low recall is broken.

- **Recall@K vs. QPS / Latency Curve**:
  1. Compute exact ground-truth `top_k` neighbors using brute-force / flat scan on a sample of 1,000+ queries.
  2. Sweep `ef_search` (HNSW) and quantization settings (e.g., `int8` SQ vs `float32` + rescore), measuring **Recall@10**, **QPS**, and **P95/P99 latency**.
- **Standard Tools**: Use **`vector-db-benchmark`** (open-source suite supporting Qdrant, Milvus, Weaviate, Elasticsearch, pgvector) or **`k6` / `locust`** for custom filtered + hybrid queries.
- **Test Filtered & Concurrent Write Workloads**: Benchmark with realistic **metadata filters** (e.g., 1% and 10% selectivity) and concurrent upserts, as HNSW graph updates and selective filters dramatically impact tail latency.
