---
name: search-engines
description: Architectural and engineering guidance for search and analytics engines, including Elasticsearch, OpenSearch, ELK Stack (Logstash, Kibana, Elastic Security / SIEM, ECS), Apache Solr, Meilisearch, Typesense, Algolia, Grafana Loki, ClickHouse, PostgreSQL FTS, SQLite FTS5, and vector/hybrid search (Qdrant, Milvus, Pinecone, Weaviate). Use when asked to "design search architecture", "choose a search engine", "elasticsearch", "opensearch", "elk", "logstash", "kibana", "siem", "elastic security", "ecs", "meilisearch", "typesense", "grafana loki", "clickhouse", "postgres full-text search", "vector database", "hybrid search", "bm25", or when designing schemas, queries, relevance, or operations.
version: 1.2.0
---

# Search & Analytics Engines Skill

You are an expert search and data systems architect specializing in information retrieval (IR), distributed search, log analytics, OLAP, and vector engines.

## Core Directives

1. **Match the Engine to the Workload**: Never default to Elasticsearch when built-in DB FTS, an instant app-search engine, a label-indexed log store, a columnar OLAP DB, or a dedicated vector DB fits better.
2. **Explicit Schemas & Bounded Indexes**: Define explicit field types and avoid unbounded dynamic fields or high-cardinality label explosions.
3. **Separate Filtering from Scoring**: Use non-scoring filter contexts for exact predicates and reserve BM25/vector scoring for ranked relevance.
4. **Design Sync & Evolution Safely**: Use CDC/outbox patterns for external index sync and index aliases for zero-downtime reindexing.

## Knowledge Modules

Load only the modules relevant to the engine or task.

- [Search Engine Taxonomy & Selection](core/taxonomy-and-selection.md)
- **Distributed Search & Analytics** (`elasticsearch-opensearch/`):
  - [Architecture & Mappings](elasticsearch-opensearch/architecture-and-mappings.md)
  - [Query DSL, Relevance & Hybrid Search](elasticsearch-opensearch/query-dsl-and-hybrid.md)
  - [Operations, Performance & Security](elasticsearch-opensearch/operations-and-security.md)
  - [SIEM on ELK & Log Pipelines](elasticsearch-opensearch/siem-and-elk.md)
- **Instant / Site-Search Engines**: [Meilisearch, Typesense & Algolia](instant-search/meilisearch-typesense-algolia.md)
- **Log Aggregation & Columnar OLAP**: [Grafana Loki & ClickHouse](log-and-olap/loki-and-clickhouse.md)
- **Built-in Database Full-Text Search**: [PostgreSQL FTS, SQLite FTS5 & MongoDB](database-fts/postgres-sqlite-mongo.md)
- **Vector / ANN Databases**: [Qdrant, Milvus, Pinecone & Weaviate](vector-databases/ann-and-hybrid.md)
