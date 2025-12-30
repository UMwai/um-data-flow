# um-data-flow Data Model Specification

## Overview

This document defines the data structures, schemas, and modeling patterns used throughout the um-data-flow platform. It covers the medallion architecture layers (Bronze/Silver/Gold), common entities, and data typing standards.

---

## Naming Conventions

### Schema Naming

```
bronze       - Raw data replicas with minimal transformation
silver       - Conformed, deduplicated staging tables
gold         - Business-ready marts and aggregates
metadata     - System catalog and lineage data
quality      - Data quality test results
```

### Table Naming

```
{schema}.{domain}__{entity}__{granularity}

Examples:
bronze.orders__raw
silver.sales__orders__fact
gold.sales__daily__agg
gold.customers__dim
```

### Column Naming

| Pattern | Usage | Example |
|---------|-------|---------|
| `{entity}_id` | Primary keys | `order_id`, `customer_id` |
| `{related}_id` | Foreign keys | `customer_id`, `product_id` |
| `{field}_at` | Timestamps (UTC) | `created_at`, `updated_at` |
| `{field}_date` | Date only | `order_date`, `birth_date` |
| `is_{condition}` | Boolean flags | `is_active`, `is_deleted` |
| `{metric}_{unit}` | Measured values | `amount_usd`, `weight_kg` |
| `{field}_count` | Counts | `order_count`, `item_count` |

---

## Data Types

### Standard Type Mappings

| Logical Type | PostgreSQL | Snowflake | DuckDB |
|--------------|------------|-----------|--------|
| Integer | INTEGER | INTEGER | INTEGER |
| Big Integer | BIGINT | BIGINT | BIGINT |
| Decimal | DECIMAL(18,2) | NUMBER(18,2) | DECIMAL(18,2) |
| String | VARCHAR(255) | VARCHAR | VARCHAR |
| Text | TEXT | TEXT | VARCHAR |
| Boolean | BOOLEAN | BOOLEAN | BOOLEAN |
| Date | DATE | DATE | DATE |
| Timestamp | TIMESTAMPTZ | TIMESTAMP_TZ | TIMESTAMPTZ |
| JSON | JSONB | VARIANT | JSON |
| UUID | UUID | VARCHAR(36) | UUID |
| Binary | BYTEA | BINARY | BLOB |

### Type Guidelines

1. **Monetary Values**: Always use `DECIMAL(18,2)`, store in minor units when possible
2. **Timestamps**: Always UTC with timezone (`TIMESTAMPTZ`)
3. **IDs**: Prefer UUID for new tables, BIGINT for high-volume sequences
4. **Strings**: Use VARCHAR with explicit length for indexed columns
5. **Booleans**: Never use strings ('Y'/'N'), always native BOOLEAN

---

## Bronze Layer Models

### Purpose
Lightly transformed replicas of source data with ingestion metadata.

### Standard Metadata Columns

Every bronze table includes:

```sql
CREATE TABLE bronze.{source}__{entity} (
    -- Source data columns
    ...

    -- Ingestion metadata
    _ingested_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    _ingest_batch_id VARCHAR(64) NOT NULL,
    _source_file VARCHAR(512),
    _row_hash VARCHAR(64),  -- SHA256 of source row
    _is_deleted BOOLEAN DEFAULT FALSE
);
```

### Example: Orders Raw

```sql
CREATE TABLE bronze.ecommerce__orders (
    order_id VARCHAR(64) NOT NULL,
    customer_id VARCHAR(64),
    order_date TIMESTAMP,
    status VARCHAR(50),
    total_amount DECIMAL(18,2),
    currency VARCHAR(3),
    items JSONB,
    shipping_address JSONB,

    -- Raw source metadata
    _source_created_at TIMESTAMP,
    _source_updated_at TIMESTAMP,

    -- Ingestion metadata
    _ingested_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    _ingest_batch_id VARCHAR(64) NOT NULL,
    _source_file VARCHAR(512),
    _row_hash VARCHAR(64)
);

CREATE INDEX idx_bronze_orders_ingest ON bronze.ecommerce__orders(_ingested_at);
CREATE INDEX idx_bronze_orders_batch ON bronze.ecommerce__orders(_ingest_batch_id);
```

---

## Silver Layer Models

### Purpose
Conformed, deduplicated, and enriched staging tables ready for cross-domain joins.

### Standard Columns

```sql
CREATE TABLE silver.{domain}__{entity} (
    -- Business key
    {entity}_key VARCHAR(64) PRIMARY KEY,

    -- Source reference
    source_system VARCHAR(50) NOT NULL,
    source_id VARCHAR(64) NOT NULL,

    -- Conformed data columns
    ...

    -- Standard timestamps
    created_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ,

    -- SCD metadata (Type 2)
    valid_from TIMESTAMPTZ NOT NULL,
    valid_to TIMESTAMPTZ,
    is_current BOOLEAN NOT NULL DEFAULT TRUE
);
```

### Example: Orders Fact

```sql
CREATE TABLE silver.sales__orders__fact (
    order_key VARCHAR(64) PRIMARY KEY,

    -- Source reference
    source_system VARCHAR(50) NOT NULL,
    source_order_id VARCHAR(64) NOT NULL,

    -- Dimension keys
    customer_key VARCHAR(64) NOT NULL,
    product_keys VARCHAR[] NOT NULL,
    date_key INTEGER NOT NULL,

    -- Measures
    order_date DATE NOT NULL,
    gross_amount_usd DECIMAL(18,2) NOT NULL,
    discount_amount_usd DECIMAL(18,2) DEFAULT 0,
    net_amount_usd DECIMAL(18,2) NOT NULL,
    tax_amount_usd DECIMAL(18,2) DEFAULT 0,
    total_amount_usd DECIMAL(18,2) NOT NULL,
    item_count INTEGER NOT NULL,

    -- Status
    order_status VARCHAR(50) NOT NULL,
    payment_status VARCHAR(50),
    fulfillment_status VARCHAR(50),

    -- Timestamps
    ordered_at TIMESTAMPTZ NOT NULL,
    shipped_at TIMESTAMPTZ,
    delivered_at TIMESTAMPTZ,

    -- Metadata
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL,
    valid_from TIMESTAMPTZ NOT NULL,
    valid_to TIMESTAMPTZ,
    is_current BOOLEAN NOT NULL DEFAULT TRUE,

    CONSTRAINT fk_customer FOREIGN KEY (customer_key)
        REFERENCES silver.customers__dim(customer_key),
    CONSTRAINT fk_date FOREIGN KEY (date_key)
        REFERENCES silver.calendar__dim(date_key)
);

CREATE INDEX idx_orders_customer ON silver.sales__orders__fact(customer_key);
CREATE INDEX idx_orders_date ON silver.sales__orders__fact(order_date);
CREATE INDEX idx_orders_status ON silver.sales__orders__fact(order_status);
```

### Example: Customers Dimension

```sql
CREATE TABLE silver.customers__dim (
    customer_key VARCHAR(64) PRIMARY KEY,

    -- Source reference
    source_system VARCHAR(50) NOT NULL,
    source_customer_id VARCHAR(64) NOT NULL,

    -- Natural key
    email VARCHAR(255) NOT NULL,

    -- Attributes
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    full_name VARCHAR(255),
    phone VARCHAR(50),

    -- Demographics
    birth_date DATE,
    gender VARCHAR(20),
    age_group VARCHAR(20),

    -- Geography
    country_code VARCHAR(2),
    region VARCHAR(100),
    city VARCHAR(100),
    postal_code VARCHAR(20),

    -- Segmentation
    customer_segment VARCHAR(50),
    acquisition_channel VARCHAR(50),

    -- Metrics
    first_order_date DATE,
    last_order_date DATE,
    lifetime_order_count INTEGER DEFAULT 0,
    lifetime_value_usd DECIMAL(18,2) DEFAULT 0,

    -- Status
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,

    -- SCD Type 2
    valid_from TIMESTAMPTZ NOT NULL,
    valid_to TIMESTAMPTZ,
    is_current BOOLEAN NOT NULL DEFAULT TRUE,

    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);

CREATE UNIQUE INDEX idx_customers_email ON silver.customers__dim(email)
    WHERE is_current = TRUE;
CREATE INDEX idx_customers_segment ON silver.customers__dim(customer_segment);
```

### Example: Calendar Dimension

```sql
CREATE TABLE silver.calendar__dim (
    date_key INTEGER PRIMARY KEY,  -- YYYYMMDD format

    -- Core date
    calendar_date DATE NOT NULL UNIQUE,

    -- Day attributes
    day_of_week INTEGER NOT NULL,       -- 1-7 (Monday=1)
    day_of_month INTEGER NOT NULL,      -- 1-31
    day_of_year INTEGER NOT NULL,       -- 1-366
    day_name VARCHAR(10) NOT NULL,      -- Monday, Tuesday...
    day_name_short VARCHAR(3) NOT NULL, -- Mon, Tue...
    is_weekend BOOLEAN NOT NULL,
    is_holiday BOOLEAN DEFAULT FALSE,
    holiday_name VARCHAR(100),

    -- Week attributes
    week_of_year INTEGER NOT NULL,      -- 1-53
    week_of_month INTEGER NOT NULL,     -- 1-5
    week_start_date DATE NOT NULL,
    week_end_date DATE NOT NULL,

    -- Month attributes
    month_number INTEGER NOT NULL,      -- 1-12
    month_name VARCHAR(20) NOT NULL,    -- January, February...
    month_name_short VARCHAR(3) NOT NULL, -- Jan, Feb...
    month_start_date DATE NOT NULL,
    month_end_date DATE NOT NULL,
    days_in_month INTEGER NOT NULL,

    -- Quarter attributes
    quarter_number INTEGER NOT NULL,    -- 1-4
    quarter_name VARCHAR(10) NOT NULL,  -- Q1, Q2...
    quarter_start_date DATE NOT NULL,
    quarter_end_date DATE NOT NULL,

    -- Year attributes
    year_number INTEGER NOT NULL,
    year_start_date DATE NOT NULL,
    year_end_date DATE NOT NULL,
    is_leap_year BOOLEAN NOT NULL,

    -- Fiscal calendar (configurable)
    fiscal_year INTEGER,
    fiscal_quarter INTEGER,
    fiscal_month INTEGER,

    -- Relative flags
    is_current_day BOOLEAN NOT NULL,
    is_current_week BOOLEAN NOT NULL,
    is_current_month BOOLEAN NOT NULL,
    is_current_quarter BOOLEAN NOT NULL,
    is_current_year BOOLEAN NOT NULL
);
```

---

## Gold Layer Models

### Purpose
Business-ready, aggregated, and optimized tables for analytics and reporting.

### Example: Daily Sales Aggregate

```sql
CREATE TABLE gold.sales__daily (
    -- Grain: One row per day per dimension combination
    date_key INTEGER NOT NULL,
    customer_segment VARCHAR(50) NOT NULL,
    product_category VARCHAR(100) NOT NULL,
    region VARCHAR(100) NOT NULL,

    -- Measures
    order_count INTEGER NOT NULL,
    unique_customer_count INTEGER NOT NULL,
    new_customer_count INTEGER NOT NULL,
    item_count INTEGER NOT NULL,

    gross_revenue_usd DECIMAL(18,2) NOT NULL,
    discount_amount_usd DECIMAL(18,2) NOT NULL,
    net_revenue_usd DECIMAL(18,2) NOT NULL,
    tax_amount_usd DECIMAL(18,2) NOT NULL,
    total_revenue_usd DECIMAL(18,2) NOT NULL,

    avg_order_value_usd DECIMAL(18,2) NOT NULL,
    avg_items_per_order DECIMAL(10,2) NOT NULL,

    -- Conversion metrics
    conversion_rate DECIMAL(5,4),
    cart_abandonment_rate DECIMAL(5,4),

    -- Metadata
    updated_at TIMESTAMPTZ NOT NULL,

    PRIMARY KEY (date_key, customer_segment, product_category, region)
);

CREATE INDEX idx_sales_daily_date ON gold.sales__daily(date_key);
```

### Example: Customer 360 View

```sql
CREATE TABLE gold.customer__360 (
    customer_key VARCHAR(64) PRIMARY KEY,

    -- Identity
    email VARCHAR(255) NOT NULL,
    full_name VARCHAR(255),
    phone VARCHAR(50),

    -- Demographics
    age_group VARCHAR(20),
    gender VARCHAR(20),
    region VARCHAR(100),
    country_code VARCHAR(2),

    -- Acquisition
    acquisition_date DATE,
    acquisition_channel VARCHAR(50),
    days_since_acquisition INTEGER,

    -- Purchase behavior
    first_order_date DATE,
    last_order_date DATE,
    days_since_last_order INTEGER,

    -- Lifetime metrics
    lifetime_order_count INTEGER NOT NULL DEFAULT 0,
    lifetime_item_count INTEGER NOT NULL DEFAULT 0,
    lifetime_value_usd DECIMAL(18,2) NOT NULL DEFAULT 0,
    avg_order_value_usd DECIMAL(18,2),
    avg_days_between_orders DECIMAL(10,2),

    -- Recency/Frequency/Monetary scores
    rfm_recency_score INTEGER,      -- 1-5
    rfm_frequency_score INTEGER,    -- 1-5
    rfm_monetary_score INTEGER,     -- 1-5
    rfm_combined_score INTEGER,     -- 3-15
    rfm_segment VARCHAR(50),        -- Champions, At Risk, etc.

    -- Predicted metrics
    predicted_next_order_date DATE,
    predicted_churn_probability DECIMAL(5,4),
    predicted_ltv_usd DECIMAL(18,2),

    -- Engagement
    email_engagement_score DECIMAL(5,4),
    last_email_open_date DATE,
    last_email_click_date DATE,

    -- Segmentation
    customer_tier VARCHAR(20),      -- Platinum, Gold, Silver, Bronze
    lifecycle_stage VARCHAR(50),    -- New, Active, At Risk, Churned

    -- Status
    is_active BOOLEAN NOT NULL,

    -- Metadata
    updated_at TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_customer360_segment ON gold.customer__360(rfm_segment);
CREATE INDEX idx_customer360_tier ON gold.customer__360(customer_tier);
```

---

## Metadata Models

### Ingestion Manifest

```sql
CREATE TABLE metadata.ingest_manifest (
    manifest_id VARCHAR(64) PRIMARY KEY,

    -- Job info
    job_name VARCHAR(255) NOT NULL,
    source_system VARCHAR(100) NOT NULL,
    source_entity VARCHAR(255) NOT NULL,

    -- Execution details
    started_at TIMESTAMPTZ NOT NULL,
    completed_at TIMESTAMPTZ,
    status VARCHAR(20) NOT NULL,  -- running, success, failed

    -- Stats
    files_processed INTEGER,
    rows_extracted INTEGER,
    rows_loaded INTEGER,
    rows_rejected INTEGER,
    bytes_processed BIGINT,

    -- Files
    source_files JSONB,         -- [{path, size, checksum}]
    output_path VARCHAR(512),

    -- Error handling
    error_message TEXT,
    error_details JSONB,

    -- Metadata
    parameters JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_manifest_job ON metadata.ingest_manifest(job_name);
CREATE INDEX idx_manifest_status ON metadata.ingest_manifest(status);
CREATE INDEX idx_manifest_date ON metadata.ingest_manifest(started_at);
```

### Data Lineage

```sql
CREATE TABLE metadata.lineage_edge (
    edge_id VARCHAR(64) PRIMARY KEY,

    -- Source
    source_type VARCHAR(50) NOT NULL,      -- table, file, api
    source_system VARCHAR(100) NOT NULL,
    source_name VARCHAR(255) NOT NULL,

    -- Target
    target_type VARCHAR(50) NOT NULL,
    target_system VARCHAR(100) NOT NULL,
    target_name VARCHAR(255) NOT NULL,

    -- Transformation
    transformation_type VARCHAR(50),       -- extract, transform, aggregate
    transformation_sql TEXT,
    transformation_job VARCHAR(255),

    -- Column-level lineage
    column_mappings JSONB,  -- [{source_col, target_col, transform}]

    -- Metadata
    discovered_at TIMESTAMPTZ NOT NULL,
    last_observed_at TIMESTAMPTZ NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE INDEX idx_lineage_source ON metadata.lineage_edge(source_name);
CREATE INDEX idx_lineage_target ON metadata.lineage_edge(target_name);
```

---

## Quality Models

### Expectation Results

```sql
CREATE TABLE quality.expectation_results (
    result_id VARCHAR(64) PRIMARY KEY,

    -- Run info
    run_id VARCHAR(64) NOT NULL,
    suite_name VARCHAR(255) NOT NULL,
    dataset_name VARCHAR(255) NOT NULL,

    -- Expectation details
    expectation_type VARCHAR(100) NOT NULL,
    kwargs JSONB NOT NULL,

    -- Results
    success BOOLEAN NOT NULL,
    observed_value JSONB,
    element_count INTEGER,
    unexpected_count INTEGER,
    unexpected_percent DECIMAL(5,4),
    unexpected_list JSONB,

    -- Metadata
    executed_at TIMESTAMPTZ NOT NULL,
    execution_time_ms INTEGER
);

CREATE INDEX idx_quality_run ON quality.expectation_results(run_id);
CREATE INDEX idx_quality_dataset ON quality.expectation_results(dataset_name);
CREATE INDEX idx_quality_success ON quality.expectation_results(success);
```

---

## Entity Relationship Diagram

```
                            +------------------+
                            |  Calendar Dim    |
                            +------------------+
                                    |
                                    | date_key
                                    |
+------------------+        +-------v----------+        +------------------+
|  Customer Dim    |<-------+   Orders Fact    +------->|   Product Dim    |
+------------------+        +------------------+        +------------------+
| customer_key (PK)|        | order_key (PK)   |        | product_key (PK) |
| email            |        | customer_key (FK)|        | sku              |
| full_name        |        | date_key (FK)    |        | name             |
| customer_segment |        | product_keys[]   |        | category         |
| lifetime_value   |        | total_amount_usd |        | price_usd        |
+------------------+        | item_count       |        +------------------+
                            +------------------+
                                    |
                                    | aggregates to
                                    v
                            +------------------+
                            | Sales Daily Agg  |
                            +------------------+
                            | date_key         |
                            | order_count      |
                            | total_revenue_usd|
                            +------------------+
```

---

## Data Quality Expectations

### Bronze Layer

```yaml
expectations:
  - expectation_type: expect_column_to_exist
    columns: [_ingested_at, _ingest_batch_id, _row_hash]

  - expectation_type: expect_column_values_to_not_be_null
    columns: [_ingested_at, _ingest_batch_id]

  - expectation_type: expect_column_values_to_be_unique
    column: _row_hash
    mostly: 0.99  # Allow small duplicate tolerance
```

### Silver Layer

```yaml
expectations:
  - expectation_type: expect_column_values_to_be_unique
    column: "{entity}_key"
    where: "is_current = TRUE"

  - expectation_type: expect_column_values_to_not_be_null
    columns: [valid_from, created_at, updated_at]

  - expectation_type: expect_column_values_to_be_in_set
    column: is_current
    value_set: [true, false]
```

### Gold Layer

```yaml
expectations:
  - expectation_type: expect_column_values_to_be_between
    column: total_revenue_usd
    min_value: 0

  - expectation_type: expect_column_mean_to_be_between
    column: order_count
    min_value: 0
    max_value: 1000000

  - expectation_type: expect_table_row_count_to_be_between
    min_value: 1
```

---

## Schema Evolution Guidelines

### Backward Compatible Changes

- Adding new columns (with defaults)
- Adding new tables
- Widening column types (VARCHAR(100) -> VARCHAR(255))
- Adding new indexes

### Breaking Changes (Require Migration)

- Renaming columns/tables
- Changing column types incompatibly
- Removing columns
- Changing primary keys

### Migration Workflow

1. Create migration script in `ddl/migrations/`
2. Test in dev environment
3. Review with data team
4. Deploy to staging
5. Validate with quality checks
6. Deploy to production during maintenance window
7. Update documentation
