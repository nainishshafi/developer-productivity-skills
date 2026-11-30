# Instant / Site-Search Engines (Meilisearch, Typesense, Algolia)

**Technical Category:** Instant / Site-Search Engine (or Search-as-a-Service for managed Algolia).
Optimized for **sub-50ms search-as-you-type** on user-facing catalogs, documentation, and apps—with minimal operational overhead compared to Elasticsearch.

## Engine Comparison

| Feature | Meilisearch | Typesense | Algolia |
| :--- | :--- | :--- | :--- |
| **Hosting** | Self-hosted (Rust) or Cloud | Self-hosted (C++) or Cloud | Fully managed SaaS |
| **Memory Model** | Memory-mapped LMDB (disk + RAM) | In-memory index (RAM-first) | Managed distributed |
| **Typo Tolerance** | Built-in, automatic | Built-in, configurable | Built-in, highly tunable |
| **Vector / Hybrid** | Built-in hybrid (embedders + keyword) | Built-in vector + hybrid | NeuralSearch (hybrid) |
| **Best For** | Quickest setup, docs/product search | Predictable ultra-low latency, large faceted catalogs | Zero-ops enterprise e-commerce & merchandising |

## Schema & Ranking Design

1. **Explicitly Separate Searchable vs. Filterable/Sortable Attributes**:
   - Indexing every field as filterable/searchable bloats RAM (especially in Typesense).
   - Restrict `searchableAttributes` to fields users actually query (e.g., `title`, `brand`, `tags`), ordered by priority.
2. **Custom Ranking Rules**:
   - Place business signals (`popularity`, `in_stock`, `sales_count`) in the ranking tie-breaker rules so relevant *and* available items surface first.
3. **Scoped API Keys**:
   - Never expose admin keys to browsers or mobile clients. Issue **search-only keys** (or tenant-scoped **secured API keys** with embedded `filters` for multi-tenant apps).

## Common Pitfalls

- **RAM Sizing (Typesense)**: Because Typesense keeps indexed data in RAM, size memory for ~2–3x your raw indexed JSON size.
- **Large Documents**: Instant-search engines are designed for **short, structured records** (products, articles, users), not multi-megabyte PDFs or raw application logs.
- **Sync Lag**: Use async worker queues or CDC with batch upserts (`addDocuments` / `import`) rather than blocking user HTTP requests on index writes.

## Performance Testing & Benchmarking

- **Search Latency Under Concurrency**: Use **`k6`**, **`hey`**, or **`vegeta`** against `POST /indexes/{uid}/search` (Meilisearch) or `GET /collections/{name}/documents/search` (Typesense) with a realistic mix of:
  - 1–2 character prefix queries (typeahead bursts)
  - Multi-word queries with 1–2 typos
  - Faceted filter combinations
  - Track **P95 / P99 latency** (target < 50 ms) and **QPS** before CPU saturates.
- **Indexing & Re-indexing Speed**: Measure batch upsert throughput (records/sec) and watch Meilisearch's `/tasks` queue drain time or Typesense's `import` response times.
- **Memory & Headroom**: Monitor RSS memory usage during concurrent search + background index updates to ensure Typesense doesn't hit OOM or Meilisearch's LMDB doesn't thrash disk I/O.
