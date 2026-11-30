# Query DSL, Relevance & Hybrid Search

## Query Context vs. Filter Context

Place non-scoring predicates (status, tenant ID, date ranges, price bounds) inside **`filter`**, never `must`:
- **`must` / `should`**: Computes a BM25 relevance `_score` per hit.
- **`filter`**: Binary yes/no match, skips scoring, and uses the **bitset filter cache**.

```json
GET /products_read/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": { "query": "noise cancelling headphones", "operator": "and" } } }
      ],
      "filter": [
        { "term": { "category": "electronics" } },
        { "range": { "price_cents": { "lte": 30000 } } }
      ]
    }
  },
  "aggs": {
    "by_brand": { "terms": { "field": "brand", "size": 10 } }
  }
}
```

## Nested vs. Object Arrays

- Default **`object` arrays** flatten inner fields in Lucene, breaking correlation between fields in the same array element.
- Use **`nested`** only when you must correlate multiple fields within the *same* array element (each element becomes a hidden Lucene document).

## Deep Pagination

Never use `from + size` beyond a few thousand hits (`index.max_result_window` defaults to `10,000`). Use **`search_after`** paired with a **Point in Time (PIT)** ID and a unique tie-breaker field (e.g., `_id`).

## BM25 & Hybrid Search (RRF)

- Boost fields via `multi_match` (`"fields": ["title^3", "description"]`). Avoid leading wildcards (`*term`).
- Combine lexical precision (BM25) with semantic recall (`dense_vector` kNN) via **Reciprocal Rank Fusion (RRF)**:

```json
GET /products_read/_search
{
  "retriever": {
    "rrf": {
      "retrievers": [
        { "standard": { "query": { "match": { "title": "wireless audio" } } } },
        { "knn": { "field": "embedding", "query_vector": [0.012, -0.045], "k": 50, "num_candidates": 100 } }
      ],
      "rank_window_size": 50,
      "rank_constant": 60
    }
  }
}
```

- In OpenSearch, use a **Search Pipeline** with `normalization-processor` + `combination-processor` for hybrid queries.
