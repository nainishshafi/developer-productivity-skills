# Log Aggregation & Columnar OLAP (Grafana Loki & ClickHouse)

When the workload is **append-heavy logs, events, or analytical aggregations** rather than relevance-ranked full-text search, **Label-Indexed Log Stores** and **Columnar OLAP Databases** are usually faster and far cheaper than Elasticsearch.

## 1. Grafana Loki (Label-Indexed Log Store)

- **How it works**: Instead of building a full inverted index over every word in every log line, Loki indexes only **metadata labels** (e.g., `cluster`, `namespace`, `app`, `env`) and stores compressed log chunks in object storage (S3/GCS/MinIO).
- **Querying (LogQL)**: Always filter by indexed labels first, then apply line filters (`|= "error"`, `| json | status >= 500`).

### Critical Rule: Avoid High-Cardinality Labels
Never put unbounded values (`user_id`, `request_id`, `ip_address`, `trace_id`) into Loki **stream labels**. High-cardinality labels create millions of tiny streams and crash the ingester/index. Keep those inside the log line and filter with LogQL parsers (`| json` / `| logfmt`) or structured metadata.

## 2. ClickHouse (Columnar OLAP Database)

- **How it works**: Stores data by **column** instead of row, using aggressive compression (LZ4/ZSTD) and vectorized execution. Ideal for `GROUP BY`, percentiles (`quantile(0.99)`), and time-series log/event analytics at billions of rows.
- **Primary Engine**: `MergeTree` family (`MergeTree`, `ReplacingMergeTree`, `SummingMergeTree`).

### Schema & Ordering Key Design

In ClickHouse, `ORDER BY` defines the **physical sort order** and the **sparse primary index** (granules of 8,192 rows):

```sql
CREATE TABLE app_logs (
    timestamp DateTime64(3),
    service LowCardinality(String),
    level Enum8('DEBUG'=1, 'INFO'=2, 'WARN'=3, 'ERROR'=4),
    trace_id String,
    message String
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(timestamp)
ORDER BY (service, level, timestamp)
TTL timestamp + INTERVAL 30 DAY;
```

- Put **low-to-medium cardinality filter columns first** in `ORDER BY` (`service`, `level`), and `timestamp` last.
- Use **`LowCardinality(String)`** for repeated strings (services, regions, status codes).
- **Batch inserts**: Never send 1-row `INSERT`s to ClickHouse (creates too many parts). Batch 1,000–100,000+ rows per insert or use async inserts.
- Use **Materialized Views** to pre-aggregate frequent dashboard rollups at write time.

## Performance Testing & Benchmarking

### ClickHouse
- **Load & Query Benchmarking**: Use **`clickhouse-benchmark`** (`--concurrency=16 --iterations=1000 < queries.sql`) to measure QPS and P50/P95/P99 latency.
- **Execution & Scan Inspection**:
  - Run `EXPLAIN indexes = 1` to verify the sparse primary index prunes granules effectively.
  - Query `system.query_log` (`WHERE type = 'QueryFinish'`) to inspect `query_duration_ms`, `read_rows`, `read_bytes`, and `memory_usage` on real workloads.
- **Insert Throughput**: Benchmark batch sizes (e.g., 10k vs 50k rows) and monitor `system.parts` to ensure background merges keep active part counts low.

### Grafana Loki
- **Query Latency**: Benchmark representative LogQL range and metric queries (`rate({app="api"} |= "error" [5m])`) using **`logcli`** or **`k6`** across short (15m) and wide (24h) time windows.
- **Ingestion & Cardinality**: Simulate target MB/sec ingestion (e.g., via Alloy/Promtail or `k6-loki`) and monitor `loki_ingester_streams_created_total` and chunk flush rates to catch label cardinality spikes early.
