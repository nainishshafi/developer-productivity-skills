# Search Engine Taxonomy & Selection

Understanding the technical classification of search and analytics systems prevents over-engineering and mismatched workloads.

## Technical Taxonomy

| System Examples | Technical Classification | Primary Index / Storage | Best-Fit Workload |
| :--- | :--- | :--- | :--- |
| **Elasticsearch, OpenSearch, Apache Solr** | **Distributed Search & Analytics Engine** (Document-Oriented IR Engine) | Inverted index + columnar doc values + HNSW | Complex full-text search, faceted filtering, hybrid RAG, SIEM/observability |
| **Meilisearch, Typesense, Algolia** | **Instant / Site-Search Engine** (Search-as-a-Service when hosted) | Memory-first prefix / inverted index | Low-latency app & e-commerce search with out-of-the-box typo tolerance |
| **Grafana Loki** | **Log Aggregation System** (Label-Indexed Log Store) | Metadata label index + compressed chunks | Cost-effective log tailing and label-filtered log search |
| **ClickHouse** | **Columnar OLAP Database** (Column-Oriented DBMS) | Columnar compressed blocks + sparse primary index | High-volume log analytics, time-series aggregations, real-time BI |
| **PostgreSQL (`tsvector`/GIN), SQLite FTS5, MongoDB Atlas Search** | **General-Purpose DBMS with Built-in FTS** | Secondary GIN / FTS5 / Lucene index | Moderate search volume where avoiding a separate cluster matters |
| **Qdrant, Milvus, Weaviate, Pinecone** | **Vector Database** (ANN — Approximate Nearest Neighbor — Engine) | HNSW / IVF / DiskANN vector graphs | Pure semantic similarity search over high-dimensional embeddings |

## Decision Matrix

1. **Under ~1M rows & already on PostgreSQL?**
   Use PostgreSQL `tsvector` + GIN (with `pg_trgm` for fuzzy matching and `pgvector` for embeddings). Zero sync pipeline, ACID consistency.
2. **User-facing product/docs search needing instant typo tolerance & minimal ops?**
   Use **Typesense** or **Meilisearch** (self-hosted), or **Algolia** (managed).
3. **High-volume logs/metrics where you filter by service/pod/time and rarely need BM25 relevance?**
   Use **Grafana Loki** (cheapest storage) or **ClickHouse** (fastest analytical aggregations).
4. **Complex relevance ranking, nested/faceted queries, multi-language analyzers, or hybrid BM25 + vector search at scale?**
   Use **Elasticsearch** or **OpenSearch**.
5. **Pure semantic/embedding retrieval at large scale?**
   Use a dedicated **Vector DB** (Qdrant, Milvus) or **Elasticsearch/OpenSearch** if you also need rich keyword/metadata filtering.

## Dual-Write & Sync Pitfalls

When pairing a primary OLTP database (e.g., PostgreSQL) with an external search engine:
- **Avoid naive dual-writes** in request handlers (if one write fails, the index drifts silently).
- **Prefer Change Data Capture (CDC)** (e.g., Debezium) or an **outbox table** pattern for eventual consistency with guaranteed delivery.
- Always design indexing to be **idempotent** using the source primary key as the document `_id`.
