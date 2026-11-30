# Built-in Database Full-Text Search (PostgreSQL, SQLite, MongoDB)

Before adding a separate search cluster, evaluate whether your primary database's built-in **Full-Text Search (FTS)** meets latency and relevance needs—eliminating sync pipelines and eventual consistency bugs.

## 1. PostgreSQL FTS (`tsvector` + GIN + `pg_trgm`)

- **`tsvector` / `tsquery`**: Tokenizes and stems text into lexemes; ranked with `ts_rank` or `ts_rank_cd`.
- **Generated Stored Column + GIN Index**: Keep `tsvector` precomputed and indexed so queries don't tokenize rows at read time.

```sql
ALTER TABLE articles
ADD COLUMN search_vec tsvector
GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(body, '')), 'B')
) STORED;

CREATE INDEX idx_articles_search_vec ON articles USING GIN (search_vec);

SELECT id, title, ts_rank_cd(search_vec, query) AS rank
FROM articles, websearch_to_tsquery('english', 'distributed search') AS query
WHERE search_vec @@ query
ORDER BY rank DESC
LIMIT 20;
```

- Use **`websearch_to_tsquery`** for user-supplied search strings (safe against syntax errors, supports quotes and `-exclude`).
- Pair with **`pg_trgm` (GIN/GiST trigram index)** for `ILIKE '%term%'` substring or fuzzy typo matching, and **`pgvector` (HNSW)** for semantic/hybrid search.
- **When to graduate out of Postgres**: Multi-hundred-million-row text corpora, complex multi-facet aggregations across millions of hits, or heavy BM25/LTR tuning.

## 2. SQLite FTS5

- Ideal for **embedded, desktop, mobile, or single-node apps** (including local RAG/code search).
- Uses an `FTS5` virtual table with built-in **BM25 ranking** (`bm25(table)`—note that FTS5 `bm25()` returns *negative* scores, so `ORDER BY bm25(docs)` sorts best-first) and `snippet()` highlighting.
- Use **external content tables** (`content='docs', content_rowid='id'`) with triggers to avoid duplicating large text columns.

## 3. MongoDB Atlas Search

- Runs an embedded **Apache Lucene** process (`mongot`) alongside MongoDB Atlas nodes, avoiding external ETL/CDC pipelines while supporting analyzers, facets, autocomplete, and `$vectorSearch`.
- Keep `$search` as the **first stage** in the aggregation pipeline so Lucene handles filtering before `$match`/`$limit`.

## Performance Testing & Benchmarking

- **PostgreSQL**:
  - Run `EXPLAIN (ANALYZE, BUFFERS)` on FTS queries to confirm PostgreSQL uses `Bitmap Index Scan` on the GIN index (not a `Seq Scan`) and check `shared hit` vs `read` buffers.
  - Load-test concurrent search + write contention using **`pgbench`** with a custom `-f search.sql` script to measure TPS and P95/P99 latency.
  - Check GIN `pending list` bloat (`gin_pending_list_limit`) if write-heavy tables experience sudden query latency spikes.
- **SQLite FTS5**:
  - Use `EXPLAIN QUERY PLAN` to verify the `FTS5` virtual table index is used, and benchmark query times with `.timer on` or an automated script over production-sized datasets.
- **MongoDB Atlas Search**:
  - Run `.explain("executionStats")` on the aggregation pipeline to inspect `$search` (`mongot`) execution time vs downstream `$lookup`/`$match` stages.
