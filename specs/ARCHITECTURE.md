# um-data-flow System Architecture

## Overview

um-data-flow is a modular data platform implementing the medallion architecture pattern (Bronze/Silver/Gold) with support for batch and streaming ingestion, SQL and Python transformations, and multi-consumer serving.

---

## High-Level Architecture

```
                                    +------------------+
                                    |   Data Sources   |
                                    +------------------+
                                           |
            +------------------------------+------------------------------+
            |                              |                              |
      +-----------+                 +-----------+                  +-----------+
      | Databases |                 |   APIs    |                  |  Streams  |
      +-----------+                 +-----------+                  +-----------+
            |                              |                              |
            +------------------------------+------------------------------+
                                           |
                                    +------v------+
                                    |  INGESTION  |
                                    |   LAYER     |
                                    +------+------+
                                           |
                    +----------------------+----------------------+
                    |                      |                      |
             +------v------+        +------v------+        +------v------+
             |  RAW ZONE   |        |   BRONZE    |        |  STREAMING  |
             | (S3/Object) |------->|   SCHEMA    |<-------| (Kinesis)   |
             +-------------+        +------+------+        +-------------+
                                           |
                                    +------v------+
                                    | TRANSFORM   |
                                    |   LAYER     |
                                    +------+------+
                                           |
                    +----------------------+----------------------+
                    |                                             |
             +------v------+                               +------v------+
             |   SILVER    |                               |    GOLD     |
             |  (Staging)  |------------------------------>|   (Marts)   |
             +-------------+                               +------+------+
                                                                  |
                    +----------------------+----------------------+
                    |                      |                      |
             +------v------+        +------v------+        +------v------+
             |     BI      |        |    APIs     |        | Reverse ETL |
             | Dashboards  |        |  (FastAPI)  |        |   Syncs     |
             +-------------+        +-------------+        +-------------+
```

---

## Component Architecture

### 1. Ingestion Layer

```
src/ingestion/
├── __init__.py
├── base.py                 # BaseConnector abstract class
├── connectors/
│   ├── __init__.py
│   ├── database.py         # SQL database connector
│   ├── rest_api.py         # REST API connector
│   ├── file.py             # File-based connector
│   ├── sftp.py             # SFTP watcher
│   └── stream.py           # Kafka/Kinesis consumer
├── registry.py             # Connector plugin registry
├── telemetry.py            # Metrics and logging
└── utils/
    ├── retry.py            # Retry/backoff logic
    ├── checksum.py         # Data validation
    └── manifest.py         # Ingest manifest generation
```

#### BaseConnector Interface

```python
class BaseConnector(ABC):
    """Abstract base class for all data connectors."""

    @abstractmethod
    def extract(self) -> Iterator[Dict]:
        """Extract data from source."""
        pass

    @abstractmethod
    def load_raw(self, data: Iterator[Dict]) -> str:
        """Load to raw zone, return manifest path."""
        pass

    @abstractmethod
    def load_bronze(self, manifest_path: str) -> int:
        """Load from raw to bronze, return row count."""
        pass

    def run(self) -> IngestResult:
        """Execute full ingestion pipeline."""
        pass
```

### 2. Storage Layer

#### Object Storage (S3/MinIO)

```
s3://{env}-um-data-flow/
├── raw/
│   ├── {source}/
│   │   └── {ingest_date}/{ingest_ts}/
│   │       ├── data.parquet
│   │       └── manifest.json
│   └── ...
├── staging/
│   └── {transform_job}/{run_id}/
└── exports/
    └── {destination}/{export_date}/
```

#### Data Warehouse Schemas

```sql
-- Bronze: Raw replicas with metadata
CREATE SCHEMA bronze;
-- Tables: bronze.{source}__{entity}

-- Silver: Conformed, deduplicated
CREATE SCHEMA silver;
-- Tables: silver.{domain}__{entity}

-- Gold: Business marts
CREATE SCHEMA gold;
-- Tables: gold.{business_area}__{entity}

-- System schemas
CREATE SCHEMA metadata;    -- Catalog and lineage
CREATE SCHEMA quality;     -- Data quality results
```

### 3. Transformation Layer

```
src/transforms/
├── __init__.py
├── dbt/
│   ├── dbt_project.yml
│   ├── models/
│   │   ├── bronze/         # Source staging
│   │   ├── silver/         # Business logic
│   │   └── gold/           # Marts
│   ├── tests/
│   ├── macros/
│   └── seeds/
└── python/
    ├── base.py             # BaseTransform class
    ├── transforms/
    │   ├── deduplication.py
    │   ├── enrichment.py
    │   └── aggregation.py
    └── feature_engineering/
        ├── base.py
        └── features/
```

### 4. Orchestration Layer

```
src/orchestration/
├── __init__.py
├── dags/
│   ├── ingestion/
│   │   ├── daily_batch.py
│   │   └── hourly_incremental.py
│   ├── transforms/
│   │   ├── bronze_to_silver.py
│   │   └── silver_to_gold.py
│   └── exports/
│       └── reverse_etl.py
├── sensors/
│   ├── s3_sensor.py
│   └── kafka_sensor.py
├── operators/
│   ├── ingest_operator.py
│   └── dbt_operator.py
└── utils/
    ├── alerts.py
    └── metrics.py
```

### 5. Serving Layer

```
src/serving/
├── __init__.py
├── api/
│   ├── main.py             # FastAPI application
│   ├── routes/
│   │   ├── datasets.py
│   │   ├── queries.py
│   │   └── health.py
│   ├── models/
│   │   ├── request.py
│   │   └── response.py
│   └── middleware/
│       ├── auth.py
│       └── rate_limit.py
├── semantic/
│   ├── metrics.yml         # Metrics layer definitions
│   └── dimensions.yml
└── reverse_etl/
    ├── base.py
    ├── destinations/
    │   ├── salesforce.py
    │   └── hubspot.py
    └── sync.py
```

---

## Data Flow Patterns

### Batch Ingestion Flow

```
1. Scheduler triggers DAG
2. Connector extracts from source
3. Data lands in raw zone (Parquet)
4. Manifest generated with checksum
5. Data loaded to Bronze table
6. Quality checks executed
7. Metrics emitted
8. Success/failure notification
```

### Streaming Flow

```
1. Event published to Kafka/Kinesis
2. Consumer polls messages
3. Messages buffered (micro-batch)
4. Data landed to raw zone
5. Bronze table updated (upsert)
6. Real-time quality checks
7. Downstream subscribers notified
```

### Transformation Flow

```
1. Orchestrator triggers dbt run
2. Bronze -> Silver transformations
   - Deduplication
   - Type casting
   - Null handling
3. Silver -> Gold transformations
   - Business logic
   - Aggregations
   - Dimensional modeling
4. dbt tests executed
5. Documentation generated
```

---

## Technology Stack

### Core Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| Object Storage | AWS S3 / MinIO | Raw data landing |
| Data Warehouse | Snowflake / DuckDB | Analytics storage |
| Orchestration | Airflow / Prefect | Workflow management |
| Transformations | dbt / Pandas | Data modeling |
| Streaming | Kafka / Kinesis | Real-time ingestion |
| API | FastAPI | Data serving |
| Quality | Great Expectations | Data validation |
| Catalog | DataHub | Metadata management |

### Development Tools

| Tool | Purpose |
|------|---------|
| Docker | Local development |
| Terraform | Infrastructure as code |
| pytest | Testing framework |
| pre-commit | Code quality |
| MkDocs | Documentation |

---

## Security Architecture

### Authentication & Authorization

```
┌─────────────────────────────────────────────────────────────┐
│                      IAM / Identity Provider                 │
├─────────────────────────────────────────────────────────────┤
│  Service Accounts      │  User Accounts    │  Machine IDs   │
│  - Ingestion pipelines │  - Analysts       │  - CI/CD       │
│  - Orchestrator        │  - Engineers      │  - Monitoring  │
│  - API servers         │  - Admins         │                │
└─────────────────────────────────────────────────────────────┘
                              │
                              v
┌─────────────────────────────────────────────────────────────┐
│                        RBAC Roles                           │
├─────────────────────────────────────────────────────────────┤
│  reader    │  writer    │  admin    │  pipeline_executor    │
│  - SELECT  │  - INSERT  │  - ALL    │  - INSERT/UPDATE      │
│  - Gold    │  - Bronze  │  - DDL    │  - Bronze/Silver      │
└─────────────────────────────────────────────────────────────┘
```

### Data Security

- **Encryption at Rest**: KMS-managed keys for S3, warehouse
- **Encryption in Transit**: TLS 1.3 for all connections
- **Column-Level Security**: PII masking for non-privileged roles
- **Row-Level Security**: Tenant isolation where applicable
- **Audit Logging**: All data access logged

---

## Scalability Considerations

### Horizontal Scaling

- **Ingestion**: Stateless connectors, scale via replicas
- **Streaming**: Kafka partition scaling
- **Transforms**: dbt Cloud / Spark for large datasets
- **API**: Load-balanced FastAPI instances

### Performance Optimization

- **Partitioning**: Date/tenant-based partitioning
- **Clustering**: Query-optimized sort keys
- **Caching**: Redis for hot data paths
- **Materialization**: Pre-computed aggregates

---

## Deployment Architecture

### Environment Strategy

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│     DEV      │--->│   STAGING    │--->│    PROD      │
├──────────────┤    ├──────────────┤    ├──────────────┤
│ Local/Cloud  │    │    Cloud     │    │    Cloud     │
│ Small data   │    │ Prod mirror  │    │ Full scale   │
│ All features │    │ Integration  │    │ Live data    │
└──────────────┘    └──────────────┘    └──────────────┘
```

### Infrastructure Layout

```
                        ┌─────────────────┐
                        │   CloudFront    │
                        │   (CDN/WAF)     │
                        └────────┬────────┘
                                 │
                        ┌────────v────────┐
                        │   API Gateway   │
                        └────────┬────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
      ┌───────v───────┐  ┌──────v──────┐  ┌───────v───────┐
      │   API (ECS)   │  │  Airflow    │  │   Workers     │
      │   FastAPI     │  │  (ECS/MWAA) │  │   (Lambda)    │
      └───────┬───────┘  └──────┬──────┘  └───────┬───────┘
              │                 │                  │
              └─────────────────┼──────────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
      ┌───────v───────┐  ┌─────v─────┐   ┌───────v───────┐
      │      S3       │  │ Warehouse │   │    Kafka      │
      │  (Data Lake)  │  │(Snowflake)│   │   (MSK)       │
      └───────────────┘  └───────────┘   └───────────────┘
```

---

## Monitoring & Observability

### Metrics Stack

```
Application Metrics (StatsD/Prometheus)
           │
           v
┌─────────────────────┐
│     Prometheus      │───> Grafana Dashboards
└─────────────────────┘
           │
           v
┌─────────────────────┐
│    AlertManager     │───> PagerDuty/Slack
└─────────────────────┘
```

### Key Metrics

| Category | Metric | Target |
|----------|--------|--------|
| Latency | Ingestion time | <15 min |
| Latency | Transform time | <30 min |
| Quality | Test pass rate | >95% |
| Availability | Pipeline success | >99% |
| Cost | $/TB processed | <$X |

---

## Disaster Recovery

### Backup Strategy

- **S3**: Cross-region replication
- **Warehouse**: Time-travel + snapshots
- **Configs**: Git-versioned
- **Secrets**: Multi-region vault

### Recovery Procedures

| Scenario | RTO | RPO | Procedure |
|----------|-----|-----|-----------|
| Data corruption | 4h | 1h | Point-in-time restore |
| Service outage | 1h | 0 | Failover to standby |
| Region failure | 8h | 1h | Cross-region activation |

---

## Future Considerations

### Potential Enhancements

1. **ML Platform Integration**: Feature store, model serving
2. **Real-time Analytics**: Apache Flink, Materialize
3. **Data Mesh**: Domain-oriented ownership
4. **Cost Optimization**: Spot instances, tiered storage
5. **Multi-Cloud**: Portable abstractions
