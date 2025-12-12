# Comprehensive Data Storage & Schema Plan

## 1. Objectives & Assumptions
- Deliver a scalable storage backbone that can ingest, persist, and serve data for analytics, ML, and operational workloads.
- Support multiple upstream services (transactional DBs, SaaS APIs, event streams) and downstream consumers (BI, notebooks, model training, reverse ETL).
- Assume primary development in Python with CLI orchestration, cloud object storage (e.g., AWS S3 or GCS), and a warehouse (e.g., Snowflake, BigQuery, or DuckDB for local workflows).
- Data freshness target: near-real-time for critical datasets (<15 minutes), daily cadence acceptable for long-tail sources.

## 2. Storage Architecture Overview
```
External Sources → Landing (Raw Zone) → Structured Warehouse (Bronze/Silver/Gold) → Serving Interfaces
                                        ↓
                                 Metadata & Governance
```
- **Raw Zone (`storage/raw/<source>/<ingest_ts>/`)**: Immutable, schema-on-read files (Parquet/JSON). Use bucket lifecycle to auto-expire outdated dumps.
- **Structured Warehouse**: Three-layer model.
  - Bronze: lightly cleaned replicas of raw data with ingestion metadata.
  - Silver: conformed, deduplicated tables ready for cross-domain joins.
  - Gold: domain-specific marts (star/snowflake schemas), curated aggregates, feature tables.
- **Serving**: Materialized views, REST/GraphQL APIs, semantic layer (e.g., dbt + metrics), and optional data extracts for downstream services.

## 3. Data Organization & Naming Conventions
- Buckets/directories: `s3://<env>-um-data-flow/{raw,structured}/`.
- Warehouse schemas: `raw_<source>`, `stg_<domain>`, `mart_<business_area>`.
- Tables: `<domain>__<entity>__<granularity>` (double underscore separates logical tiers).
- Columns:
  - Primary keys: `<entity>_id`.
  - Foreign keys: `<related_entity>_id`.
  - Timestamps: `*_at` (UTC), ingestion meta as `ingested_at`, `ingest_batch_id`.
- File formats: Parquet (columnar, snappy compression) for analytics; optionally Avro for event logs.

## 4. Schema Strategy
- **Discovery**: For each source, document source schema in `docs/schemas/<source>.yaml` with field names, types, nullability, and lineage.
- **Modeling**:
  - Start with 3NF in Bronze/Silver to maintain fidelity.
  - Transition to dimensional or data vault models for Gold depending on downstream needs.
  - Document fact vs. dimension tables; maintain slowly changing dimensions (Type 2) via `valid_from`/`valid_to`.
- **Schema Evolution**:
  - Enforce schema contracts with Great Expectations or Soda tests.
  - Use migration scripts in `ddl/` tracked via Alembic/Liquibase; ensure backward-compatible changes get deployed off-hours.
- **Data Types**:
  - Use warehouse native types; convert booleans/enum strings to integers when beneficial.
  - Standardize currency `DECIMAL(18,2)`; amounts always stored in minor units where possible.

## 5. Metadata, Catalog, & Lineage
- Deploy an internal catalog (e.g., DataHub or OpenMetadata) to capture dataset owners, SLAs, and usage.
- Build ingestion manifest files (`manifests/<source>/<yyyymmdd>.json`) describing run ID, file counts, checksum.
- Track lineage through Airflow/dbt metadata or an event bus:
  - Each pipeline emits lineage events with `source_table`, `target_table`, `transformation`.
  - Surface lineage in the catalog for auditing.

## 6. Integration Patterns
- **Batch Connectors**: Python ingestion scripts under `src/ingestion/`, each exporting a `run()` that lands files and writes Bronze tables.
- **Streaming**: Kafka/Kinesis connectors for high-volume events; manage schemas with Confluent Schema Registry.
- **API Syncs**: Use Singer taps or custom clients; throttle and cache responses.
- **Reverse ETL**: Deploy Hightouch/Segment-style syncs for curated outputs to SaaS tools; maintain config in `configs/reverse_etl/`.
- **Secrets**: Centralize credentials in a vault (AWS Secrets Manager, HashiCorp Vault); mount via environment variables during runs.

## 7. Governance, Quality, & Security
- Access model: role-based (reader, writer, admin) with row/column-level policies for PII.
- Set up automated quality checks:
  - `pytest -m data_quality` suite calling Great Expectations against Bronze/Silver.
  - Warehouse dbt tests (`dbt test --select state:modified+`).
- Data retention: define retention tiers (raw 90 days, Bronze 1 year, Gold 3 years). Apply bucket lifecycle rules and warehouse partition pruning.
- Logging: central log aggregation (CloudWatch/Stackdriver) with structured JSON logs including run IDs.
- Monitoring: metrics for ingestion latency, row counts, schema drift; alerting via PagerDuty/Slack.

## 8. Implementation Roadmap
1. **Foundation (Weeks 1-2)**  
   - Provision storage buckets and warehouse schemas in dev.  
   - Bootstrap repository structure (`src/`, `tests/`, `configs/`, `docs/`).  
   - Implement .env management and secrets integration.
2. **Core Ingestion (Weeks 3-4)**  
   - Build ingestion framework (common loader base class, retry/backoff).  
   - Land first two sources into Raw/Bronze; set up manifest + catalog registration.  
   - Establish CI checks (lint, tests, schema validation).
3. **Modeling & Serving (Weeks 5-6)**  
   - Author Silver models with dbt or SQL scripts; add unit tests.  
   - Publish Gold marts for primary BI use case; connect BI tool.  
   - Configure reverse ETL path for at least one downstream service.
4. **Hardening (Weeks 7-8)**  
   - Add monitoring dashboards, SLA alerts, and automated data quality pipelines.  
   - Conduct security review (access audits, encryption at rest/in transit).  
   - Document runbooks and onboarding guides.

## 9. Tooling & Automation
- **Orchestration**: Prefers Apache Airflow or Prefect; define DAGs under `src/orchestration/`.
- **Infrastructure as Code**: Terraform modules in `infra/` for buckets, IAM roles, warehouse objects.
- **Local Dev**: Provide `Makefile` targets (`make bootstrap`, `make ingest SOURCE=orders`, `make dbt-test`).
- **Testing**: Leverage mocked warehouse (DuckDB) and local object storage (MinIO) for developer feedback loops.

## 10. Next Steps
- Design detailed schemas for initial domains (Orders, Customers, Events) and commit to `docs/schemas/`.
- Decide on preferred warehouse and streaming tech stack to finalize connector requirements.
- Implement proof-of-concept ingestion for one source to validate folder structure, catalog registration, and quality checks.
