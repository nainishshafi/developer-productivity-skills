# SIEM on ELK (Elastic Security) & Log Pipelines

Running a **SIEM** on the **ELK Stack** (Elasticsearch, Logstash, Kibana — officially **Elastic Security**, or **OpenSearch Security Analytics**) turns a search cluster into a centralized security detection and threat-hunting platform.

## Ingestion & Normalization (ECS)

- **Choose the right collector**:
  - **Elastic Agent (Fleet) / Beats**: Lightweight edge collectors for endpoints, Windows Event Logs, Kubernetes, and cloud audit logs (e.g., CloudTrail).
  - **Logstash**: Heavyweight ETL hub for complex parsing (Grok/Dissect), multi-source enrichment (GeoIP, threat-intel lookups), fan-out routing, and persistent disk-backed buffering (`queue.type: persisted`).
  - **Elasticsearch Ingest Pipelines**: Prefer for lightweight JSON/Grok transforms when you want to avoid managing a separate Logstash tier.
- **Normalize to ECS (Elastic Common Schema)**: Map heterogeneous logs (firewalls, Linux syslog, Okta, Windows) into canonical fields (`@timestamp`, `event.kind`, `event.category`, `source.ip`, `destination.ip`, `user.name`, `host.name`) so detection rules and dashboards work across vendors.

## Data Streams & Retention (ILM / ISM)

- **Use Data Streams (`logs-<dataset>-<namespace>`)**: Append-only time-series abstraction that automatically routes writes to the current backing index.
- **Hot → Warm → Cold → Frozen/Delete**:
  - **Hot**: Fast NVMe/SSD nodes for active ingestion and recent threat hunting (e.g., 7–30 days).
  - **Warm/Cold**: Higher-density storage, `forcemerge` to 1 segment, and `shrink` shards for older logs.
  - **Frozen (Searchable Snapshots) / Delete**: Keep 90–365+ days of compliance logs in object storage (S3/GCS/Azure Blob) without paying hot JVM heap costs.
- **Rollover by size, not just time**: Roll over at **30 GB – 50 GB per shard** (or 30 days max) to prevent tiny daily shards from exhausting cluster state.

## Detection Rules & Threat Hunting

- **KQL / Threshold Rules**: Single-event or count-based detections (e.g., `event.category: authentication and event.outcome: failure` > 10 in 5m).
- **EQL (Event Query Language)**: Correlate multi-step sequences across events (e.g., `process` start followed by `network` connection within 1m).
- **Sigma Rules & MITRE ATT&CK**: Author vendor-neutral **Sigma** rules and transpile to Elasticsearch/OpenSearch queries; tag rules with MITRE ATT&CK tactics/techniques (`T1078`, `T1059`) for coverage tracking.

## SIEM-Specific Pitfalls

- **Dynamic mapping explosion**: Unparsed JSON or arbitrary log keys create thousands of fields and crash master nodes. Enforce `"dynamic": "strict"` or `"dynamic": false` on templates, use `flattened` for arbitrary metadata, and use **runtime fields** for rare ad-hoc extractions.
- **Alert fatigue & noisy rules**: Tune allowlists/exceptions per environment (`host.name`, service accounts) and test rules against historical data before enabling automated paging.
