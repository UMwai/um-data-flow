# um-data-flow API Specification

## Overview

The um-data-flow platform exposes REST APIs for data access, pipeline management, and system administration. All APIs follow OpenAPI 3.0 specification and use JSON for request/response bodies.

---

## Base Configuration

### Endpoints

| Environment | Base URL |
|-------------|----------|
| Development | `http://localhost:8000/api/v1` |
| Staging | `https://api.staging.um-data-flow.io/v1` |
| Production | `https://api.um-data-flow.io/v1` |

### Authentication

All API requests require authentication via Bearer token or API key:

```http
Authorization: Bearer <jwt_token>
X-API-Key: <api_key>
```

### Rate Limiting

| Tier | Requests/min | Burst |
|------|--------------|-------|
| Free | 60 | 10 |
| Standard | 600 | 100 |
| Enterprise | 6000 | 1000 |

### Response Format

```json
{
  "status": "success|error",
  "data": {},
  "meta": {
    "request_id": "uuid",
    "timestamp": "ISO8601",
    "pagination": {}
  },
  "errors": []
}
```

---

## Data Access API

### Query Datasets

Execute SQL queries against the data warehouse.

```http
POST /datasets/query
```

**Request Body:**

```json
{
  "sql": "SELECT * FROM gold.sales__daily WHERE date >= :start_date",
  "parameters": {
    "start_date": "2024-01-01"
  },
  "options": {
    "limit": 1000,
    "timeout_seconds": 30,
    "format": "json|csv|parquet"
  }
}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "columns": ["date", "revenue", "orders"],
    "rows": [
      ["2024-01-01", 10000.00, 150],
      ["2024-01-02", 12000.00, 180]
    ],
    "row_count": 2
  },
  "meta": {
    "query_id": "q-abc123",
    "execution_time_ms": 245,
    "bytes_scanned": 1048576
  }
}
```

### List Datasets

Retrieve available datasets and their metadata.

```http
GET /datasets
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| schema | string | Filter by schema (bronze/silver/gold) |
| domain | string | Filter by business domain |
| search | string | Full-text search |
| page | int | Page number (default: 1) |
| per_page | int | Items per page (default: 20, max: 100) |

**Response:**

```json
{
  "status": "success",
  "data": [
    {
      "id": "ds-001",
      "name": "gold.sales__daily",
      "schema": "gold",
      "domain": "sales",
      "description": "Daily aggregated sales metrics",
      "columns": [
        {"name": "date", "type": "DATE", "nullable": false},
        {"name": "revenue", "type": "DECIMAL(18,2)", "nullable": false},
        {"name": "orders", "type": "INTEGER", "nullable": false}
      ],
      "row_count": 365000,
      "size_bytes": 52428800,
      "last_updated": "2024-01-15T08:00:00Z",
      "owner": "data-team",
      "tags": ["sales", "revenue", "kpi"]
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "per_page": 20,
      "total": 45,
      "total_pages": 3
    }
  }
}
```

### Get Dataset Details

```http
GET /datasets/{dataset_id}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "id": "ds-001",
    "name": "gold.sales__daily",
    "schema": "gold",
    "description": "Daily aggregated sales metrics",
    "columns": [...],
    "statistics": {
      "row_count": 365000,
      "size_bytes": 52428800,
      "distinct_values": {...},
      "null_percentages": {...}
    },
    "lineage": {
      "upstream": ["silver.orders__fact", "silver.products__dim"],
      "downstream": ["dashboard.sales_kpi", "export.revenue_report"]
    },
    "quality": {
      "score": 0.98,
      "last_check": "2024-01-15T06:00:00Z",
      "tests_passed": 12,
      "tests_failed": 0
    },
    "access": {
      "readers": ["analyst-role", "exec-role"],
      "writers": ["data-pipeline"]
    }
  }
}
```

### Download Dataset

```http
GET /datasets/{dataset_id}/download
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| format | string | csv, parquet, json (default: parquet) |
| compression | string | gzip, snappy, none (default: gzip) |
| filters | string | JSON-encoded filter conditions |

**Response:** Binary file stream with appropriate Content-Type header.

---

## Pipeline Management API

### List Pipelines

```http
GET /pipelines
```

**Response:**

```json
{
  "status": "success",
  "data": [
    {
      "id": "pipe-001",
      "name": "daily_sales_ingestion",
      "type": "ingestion",
      "schedule": "0 6 * * *",
      "status": "active",
      "last_run": {
        "id": "run-abc123",
        "status": "success",
        "started_at": "2024-01-15T06:00:00Z",
        "completed_at": "2024-01-15T06:15:00Z",
        "rows_processed": 50000
      },
      "next_run": "2024-01-16T06:00:00Z"
    }
  ]
}
```

### Get Pipeline Details

```http
GET /pipelines/{pipeline_id}
```

### Trigger Pipeline

```http
POST /pipelines/{pipeline_id}/trigger
```

**Request Body:**

```json
{
  "parameters": {
    "start_date": "2024-01-01",
    "end_date": "2024-01-15"
  },
  "options": {
    "full_refresh": false,
    "priority": "high"
  }
}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "run_id": "run-xyz789",
    "pipeline_id": "pipe-001",
    "status": "queued",
    "queued_at": "2024-01-15T10:30:00Z"
  }
}
```

### Get Pipeline Run Status

```http
GET /pipelines/{pipeline_id}/runs/{run_id}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "run_id": "run-xyz789",
    "pipeline_id": "pipe-001",
    "status": "running",
    "started_at": "2024-01-15T10:30:15Z",
    "tasks": [
      {"name": "extract", "status": "completed", "duration_ms": 5000},
      {"name": "transform", "status": "running", "progress": 0.65},
      {"name": "load", "status": "pending"}
    ],
    "metrics": {
      "rows_extracted": 50000,
      "rows_transformed": 32500
    },
    "logs_url": "/pipelines/pipe-001/runs/run-xyz789/logs"
  }
}
```

### Cancel Pipeline Run

```http
POST /pipelines/{pipeline_id}/runs/{run_id}/cancel
```

---

## Ingestion API

### Create Ingestion Job

```http
POST /ingestion/jobs
```

**Request Body:**

```json
{
  "source": {
    "type": "rest_api",
    "config": {
      "base_url": "https://api.example.com",
      "endpoint": "/v1/data",
      "auth_type": "oauth2",
      "credentials_secret": "secret/example-api"
    }
  },
  "destination": {
    "schema": "bronze",
    "table": "example__events",
    "write_mode": "append"
  },
  "schedule": "0 */6 * * *",
  "options": {
    "batch_size": 10000,
    "retry_attempts": 3
  }
}
```

### Upload File

```http
POST /ingestion/upload
Content-Type: multipart/form-data
```

**Form Fields:**

| Field | Type | Description |
|-------|------|-------------|
| file | binary | File to upload |
| destination_schema | string | Target schema |
| destination_table | string | Target table |
| options | json | Upload options |

**Response:**

```json
{
  "status": "success",
  "data": {
    "upload_id": "up-abc123",
    "file_name": "data.csv",
    "file_size": 1048576,
    "status": "processing",
    "estimated_rows": 50000
  }
}
```

---

## Quality API

### Run Quality Check

```http
POST /quality/check
```

**Request Body:**

```json
{
  "dataset": "gold.sales__daily",
  "suite": "standard",
  "options": {
    "fail_on_warning": false
  }
}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "check_id": "qc-abc123",
    "dataset": "gold.sales__daily",
    "overall_status": "passed",
    "score": 0.98,
    "results": [
      {
        "expectation": "expect_column_values_to_not_be_null",
        "column": "date",
        "success": true,
        "observed_value": 0.0
      },
      {
        "expectation": "expect_column_values_to_be_between",
        "column": "revenue",
        "success": true,
        "observed_value": {"min": 0, "max": 100000}
      }
    ],
    "summary": {
      "total_expectations": 12,
      "passed": 12,
      "failed": 0,
      "warnings": 0
    }
  }
}
```

### Get Quality History

```http
GET /quality/datasets/{dataset_id}/history
```

---

## Catalog API

### Search Catalog

```http
GET /catalog/search
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| q | string | Search query |
| type | string | asset,column,tag |
| domain | string | Business domain |
| owner | string | Asset owner |

### Get Lineage

```http
GET /catalog/lineage/{dataset_id}
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| direction | string | upstream, downstream, both |
| depth | int | Traversal depth (default: 3) |

**Response:**

```json
{
  "status": "success",
  "data": {
    "root": "gold.sales__daily",
    "nodes": [
      {"id": "silver.orders__fact", "type": "table", "schema": "silver"},
      {"id": "silver.products__dim", "type": "table", "schema": "silver"},
      {"id": "bronze.orders__raw", "type": "table", "schema": "bronze"}
    ],
    "edges": [
      {"from": "bronze.orders__raw", "to": "silver.orders__fact", "type": "transform"},
      {"from": "silver.orders__fact", "to": "gold.sales__daily", "type": "aggregate"}
    ]
  }
}
```

---

## Admin API

### Health Check

```http
GET /health
```

**Response:**

```json
{
  "status": "healthy",
  "components": {
    "database": {"status": "healthy", "latency_ms": 5},
    "warehouse": {"status": "healthy", "latency_ms": 120},
    "object_storage": {"status": "healthy"},
    "orchestrator": {"status": "healthy"}
  },
  "version": "1.2.0",
  "uptime_seconds": 864000
}
```

### Get System Metrics

```http
GET /admin/metrics
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "pipelines": {
      "total": 25,
      "active": 20,
      "failed_last_24h": 2
    },
    "storage": {
      "raw_zone_bytes": 1099511627776,
      "warehouse_bytes": 549755813888
    },
    "queries": {
      "last_24h": 5000,
      "avg_duration_ms": 250
    }
  }
}
```

---

## Webhooks

### Register Webhook

```http
POST /webhooks
```

**Request Body:**

```json
{
  "url": "https://example.com/webhook",
  "events": ["pipeline.completed", "pipeline.failed", "quality.failed"],
  "secret": "webhook-secret-key",
  "active": true
}
```

### Webhook Payload Format

```json
{
  "event": "pipeline.completed",
  "timestamp": "2024-01-15T06:15:00Z",
  "data": {
    "pipeline_id": "pipe-001",
    "run_id": "run-abc123",
    "status": "success",
    "duration_seconds": 900,
    "rows_processed": 50000
  },
  "signature": "sha256=..."
}
```

---

## Error Codes

| Code | Description |
|------|-------------|
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Invalid credentials |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 409 | Conflict - Resource already exists |
| 422 | Unprocessable Entity - Validation error |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

### Error Response Format

```json
{
  "status": "error",
  "errors": [
    {
      "code": "VALIDATION_ERROR",
      "message": "Invalid date format",
      "field": "start_date",
      "details": "Expected ISO8601 format"
    }
  ],
  "meta": {
    "request_id": "req-abc123"
  }
}
```

---

## SDK Usage Examples

### Python

```python
from um_data_flow import Client

client = Client(api_key="your-api-key")

# Query dataset
result = client.datasets.query(
    sql="SELECT * FROM gold.sales__daily WHERE date >= '2024-01-01'",
    limit=100
)

# Trigger pipeline
run = client.pipelines.trigger(
    pipeline_id="pipe-001",
    parameters={"start_date": "2024-01-01"}
)

# Check status
status = client.pipelines.get_run(
    pipeline_id="pipe-001",
    run_id=run.run_id
)
```

### JavaScript/TypeScript

```typescript
import { UMDataFlowClient } from '@um/data-flow-sdk';

const client = new UMDataFlowClient({ apiKey: 'your-api-key' });

// Query dataset
const result = await client.datasets.query({
  sql: "SELECT * FROM gold.sales__daily WHERE date >= '2024-01-01'",
  limit: 100
});

// Trigger pipeline
const run = await client.pipelines.trigger('pipe-001', {
  parameters: { start_date: '2024-01-01' }
});
```

---

## Versioning

The API uses URL-based versioning (`/v1/`, `/v2/`). Major versions may introduce breaking changes. Minor updates are backward-compatible.

### Deprecation Policy

- Deprecated endpoints include `X-Deprecated: true` header
- 6-month notice before removal
- Migration guides provided in changelog
