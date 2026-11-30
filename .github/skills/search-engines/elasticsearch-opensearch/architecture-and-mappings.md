# Elasticsearch & OpenSearch Architecture & Mappings

Both Elasticsearch and OpenSearch (and Apache Solr) are built on **Apache Lucene**. Understanding Lucene's storage model is key to good schema and cluster design.

## Core Storage Primitives

- **Shard = Lucene Index**: Every index is split into primary shards (for horizontal scale) and replica shards (for high availability and read throughput).
- **Immutable Segments**: Writes go to an in-memory buffer, flush into immutable Lucene segments on disk, and merge in the background. Updates are **delete-tombstone + new document**.
- **Inverted Index**: Maps normalized terms (tokens) to sorted lists of document IDs (postings lists) for fast full-text lookup.
- **Doc Values**: On-disk columnar structure enabled by default on non-`text` fields (`keyword`, `integer`, `date`) for fast sorting, aggregations, and script access.

## Mapping Design Rules

Disable or restrict dynamic mapping (`"dynamic": "strict"` or `"dynamic": false`) in production to prevent **mapping explosion** (hundreds of thousands of fields exhausting cluster state and JVM heap).

- **`text`**: Analyzed (tokenized, lowercased, stemmed). Use for full-text search. Cannot be sorted or aggregated directly.
- **`keyword`**: Exact, unanalyzed string. Use for IDs, statuses, tags, exact filters, sorting, and aggregations.
- **Multi-fields**: Index a field as both when needed (`title` as `text` + `title.raw` as `keyword` with `ignore_above: 256`).
- **`flattened`**: Use for arbitrary key-value metadata bags instead of dynamic `object` fields.

```json
PUT /products_v1
{
  "settings": { "number_of_shards": 3, "number_of_replicas": 1, "refresh_interval": "5s" },
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "product_id": { "type": "keyword" },
      "title": {
        "type": "text",
        "analyzer": "english",
        "fields": { "raw": { "type": "keyword", "ignore_above": 256 } }
      },
      "category": { "type": "keyword" },
      "price_cents": { "type": "long" },
      "attributes": { "type": "flattened" },
      "embedding": { "type": "dense_vector", "dims": 1536, "index": true, "similarity": "cosine" },
      "created_at": { "type": "date" }
    }
  }
}
```

## Shard Sizing & Lifecycle

- **Target shard size**: **10 GB – 50 GB** per shard. Oversharding wastes heap; undersharding limits parallelism.
- **Index Aliases**: Always read and write through aliases (`products_read`, `products_write`) so you can create `products_v2`, `_reindex`, and atomically swap aliases without downtime.
- **ILM / ISM**: Automate rollover (e.g., 50 GB or 30d) and tiering (`hot` -> `warm` -> `cold` -> `delete`) for time-series indices.
