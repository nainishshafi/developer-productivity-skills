# Elasticsearch & OpenSearch Operations, Performance & Security

## Bulk Indexing & Backpressure

- **Never index one-by-one** in high-throughput pipelines; use `_bulk` with **5 MB – 15 MB** per batch.
- **Inspect per-item errors**: `_bulk` can return HTTP `200` with per-item `429` (`es_rejected_execution_exception`) inside `items[].index.error`. Retry failed items with exponential backoff + jitter.
- **Initial bulk loads**: Temporarily set `refresh_interval: "-1"` and `number_of_replicas: 0`, then restore after loading.

## JVM Heap & Memory Hygiene

- Set JVM heap (`-Xms` == `-Xmx`) to **at most 50% of physical RAM** and **never above ~31 GB** (preserves JVM Compressed Oops). Leave the rest for the **OS filesystem cache**, which Lucene uses for hot segments.
- Monitor **Circuit Breakers** (`parent`, `fielddata`, `request`) to catch unbounded aggregations or sorting on `text` fields.

## Cluster Health States

| State | Meaning | Action |
| :--- | :--- | :--- |
| **`green`** | All primary and replica shards allocated. | Healthy. |
| **`yellow`** | Primaries allocated; one or more replicas unassigned. | Check node count, disk watermarks, or `_cluster/allocation/explain`. |
| **`red`** | One or more **primary** shards unassigned (data unavailable). | Immediate incident: inspect `_cluster/allocation/explain` and node/disk health. |

## Security & Testing

- Enable **TLS** (HTTP + Transport), **least-privilege RBAC** scoped to aliases, and **Document-Level Security (DLS)** / filtered aliases for multi-tenancy.
- In integration tests (e.g., Testcontainers), call `_refresh` explicitly after indexing before asserting on search results.

## Performance Testing & Benchmarking

- **Standard Benchmark Tools**: Use **Rally (`esrally`)** for Elasticsearch or **OpenSearch Benchmark (`opensearch-benchmark`)** to test realistic indexing throughput (docs/s, MB/s) and query latency (P50/P95/P99) against your actual mappings.
- **Query Profiling**: Append `"profile": true` to slow `_search` requests (dev/staging only) to inspect per-shard Lucene query execution time and rewrite overhead.
- **Warm vs. Cold Cache**: Run warmup iterations first to populate the OS page cache and bitset filter cache, and measure both cold-cache and steady-state P95/P99 under target concurrency.
- **Cluster Bottleneck Checks**: Watch `_nodes/stats/indices` (query/merge/indexing time), `_nodes/stats/jvm` (GC pauses), and `_cat/thread_pool?v` (`rejected` counts on `write` and `search` pools).
