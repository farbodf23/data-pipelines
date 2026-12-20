# 🏞️ Orchestrated Data Lakehouse Pipeline (Airflow + LocalStack S3 + Parquet + PostgreSQL)

A containerized **Extract, Load, Transform (ELT)** data lakehouse pipeline orchestrated with Apache Airflow, using LocalStack to emulate AWS S3 object storage, Pandas + PyArrow for columnar Parquet serialization, and PostgreSQL as the target data warehouse—paired with pgAdmin for database inspection.

The project demonstrates a multi-service lakehouse workflow with automated DAG execution, dynamic branching via `BranchPythonOperator`, persistent storage volumes, and a visual orchestration UI.

## 🏗️ Architecture Overview

```text
                [ Mock Sales Dataset ]
                          │
                          ▼
               (Stage 1: Bucket Setup)
               boto3 -> LocalStack S3
                          │
                          ▼
              [ landing-zone Bucket ]
                          │
                          ▼
            (Stage 2: Extract & Land)
            Pandas + PyArrow -> Parquet
                          │
                          ▼
       [ s3://landing-zone/raw_sales.parquet ]
                          │
                          ▼
            (Stage 3: Transform & Load)
          SQLAlchemy + Pandas -> PostgreSQL
                          │
                          ▼
         [ PostgreSQL: warehouse.public.sales ]
                          │
                          ▼
              [ pgAdmin (Port 8081) ]
```

## 📂 Project Structure

```text
lakehouse_pipeline/
├── docker-compose.yml
│   # Multi-container stack (postgres_warehouse, localstack, airflow, pgadmin)
└── dags/
    ├── lakehouse_landing_pipeline.py
    │   # Main 3-stage S3 Parquet -> PostgreSQL ELT DAG
    └── branching_pipeline_example.py
        # Dynamic branching DAG using BranchPythonOperator & Airflow Variables
```

## ⚙️ Technical Architecture & Implementation

### 1. Multi-Container Orchestration (`docker-compose.yml`)

Docker Compose coordinates four services with named volumes for persistence:

- **postgres_warehouse (PostgreSQL Data Warehouse):** Runs `postgres:15-alpine` with database `warehouse`, exposes port `5432`, mounts `pgdata_warehouse`, and defines a `pg_isready` health check.
- **localstack (Local AWS S3 Mock):** Runs `localstack/localstack:3.8.0` (`SERVICES=s3`, `us-east-1`), exposes port `4566`, and persists object state in `localstack_data`.
- **airflow (Apache Airflow Orchestrator):** Runs `apache/airflow:2.8.1-python3.10` (`airflow_orchestrator`) in standalone mode with `LocalExecutor`, waits for `postgres_warehouse` to be healthy, installs runtime packages via `_PIP_ADDITIONAL_REQUIREMENTS`, mounts `./dags`, `./logs`, and `./plugins`, and exposes the UI on host port `8083` (mapped from container port `8080`).
- **pgadmin (Management Dashboard):** Runs `dpage/pgadmin4` on host port `8081` (mapped from container port `80`), dependent on `postgres_warehouse` health.

### 2. Primary DAG: `lakehouse_landing_pipeline`

A sequential three-task pipeline configured with:

- `schedule_interval=None`
- `start_date=datetime(2026, 1, 1)`
- `catchup=False`
- `retries=1`

**Task 1: `create_s3_bucket`**

Uses `boto3` (`s3v4`, `http://localstack:4566`) to check whether the `landing-zone` bucket exists using `head_bucket()` and creates it if missing.

**Task 2: `extract_and_land_parquet`**

- Builds a mock sales DataFrame.
- Serializes it to `/tmp/raw_sales.parquet` using PyArrow (`index=False`).
- Uploads the Parquet file to `s3://landing-zone/raw_sales.parquet`.

**Task 3: `transform_and_load`**

- Downloads `raw_sales.parquet` from LocalStack S3.
- Casts `transaction_date` to datetime and `amount` to float.
- Derives a boolean `is_completed` column (`status == "COMPLETED"`).
- Writes the resulting DataFrame to the PostgreSQL `sales` table using SQLAlchemy (`if_exists="replace"`, `index=False`).

#### Target Table: `public.sales`

| Column | Description |
|---|---|
| `transaction_id` | Transaction identifier (e.g., TXN1001) |
| `customer_id` | Customer identifier (e.g., CUST_A) |
| `transaction_date` | Transaction date parsed as timestamp/datetime |
| `amount` | Transaction amount cast to float |
| `status` | Raw transaction status (COMPLETED, PENDING) |
| `is_completed` | Derived boolean flag indicating whether status equals COMPLETED |

### 3. Dynamic Branching DAG: `branching_pipeline_example`

Demonstrates runtime routing and re-convergence in Airflow.

- **`start_pipeline` and `finalize_pipeline`:** `EmptyOperator` boundary tasks. The final task uses `trigger_rule="none_failed"`.
- **`evaluate_data_condition`:** A `BranchPythonOperator` that reads the Airflow Variable `data_volume_is_large` and routes execution to one of two tasks:
  - `process_large_dataset`
  - `process_small_dataset`

This demonstrates conditional execution and dynamic workflow branching based on runtime configuration.

### 4. Runtime Dependencies & Environment

The following packages are installed in the Airflow container through `_PIP_ADDITIONAL_REQUIREMENTS`:

| Package | Purpose |
|---|---|
| `pandas` | DataFrame construction, type casting, and SQL loading |
| `boto3` | S3 API client for bucket checks, uploads, and downloads |
| `pyarrow` | Columnar Parquet serialization and deserialization |
| `psycopg2-binary` | PostgreSQL driver for SQLAlchemy |
| `sqlalchemy` | Database engine and connection management |

## 🚀 Quick Start & Installation

### 1. Start the Stack

From the project root containing `docker-compose.yml`, run:

```bash
docker compose up -d
```

Docker Compose will:

1. Start `postgres_warehouse` and wait for its `pg_isready` health check.
2. Start LocalStack on port `4566` and pgAdmin on port `8081`.
3. Start `airflow_orchestrator` with DAGs mounted from `./dags` and expose the Airflow UI on port `8083`.

### 2. Trigger & Monitor DAGs

Open the Airflow UI:

```text
http://localhost:8083
```

Unpause and trigger `lakehouse_landing_pipeline` or `branching_pipeline_example`.

To inspect available tasks:

```bash
docker exec -it airflow_orchestrator airflow tasks list lakehouse_landing_pipeline
```

You can also inspect individual task logs through the Airflow UI.

### 3. Verify S3 & PostgreSQL Data

**Verify that the Parquet object exists in LocalStack S3:**

```bash
docker exec -it airflow_orchestrator python3 -c "import boto3; s3 = boto3.client('s3', endpoint_url='http://localstack:4566', aws_access_key_id='test', aws_secret_access_key='test'); print([o['Key'] for o in s3.list_objects_v2(Bucket='landing-zone').get('Contents', [])])"
```

**Query the loaded sales table in PostgreSQL:**

```bash
docker exec -it postgres_warehouse psql -U postgres -d warehouse -c "SELECT * FROM sales;"
```

### 4. Access pgAdmin Dashboard

Open:

```text
http://localhost:8081
```

Sign in with the following credentials:

| Field | Value |
|---|---|
| Email | `admin@example.com` |
| Password | `admin` |

Register the PostgreSQL warehouse server using these connection settings:

| Setting | Value |
|---|---|
| Host | `postgres_warehouse` |
| Port | `5432` |
| Maintenance Database | `warehouse` |
| Username | `postgres` |
| Password | `postgres` |

## ⚠️ Notes & Production Hardening

The project is designed as a local learning environment. The following considerations would need to be addressed before using a similar architecture in production.

1. **Destructive Reload:** `transform_and_load` uses `if_exists="replace"`, which recreates the `sales` table on every run. For production workloads, consider a staging table combined with `MERGE`/upsert operations or partitioned keys to support incremental loading and preserve historical data.

2. **Shared `/tmp` Path:** Tasks 2 and 3 both read and write `/tmp/raw_sales.parquet`. This assumes local task execution with `LocalExecutor`. A distributed executor would require shared storage or passing the object through S3 rather than relying on a local filesystem.

3. **Variable Side Effect:** `branching_pipeline_example` calls `Variable.set("data_volume_is_large", False)` at module import time. In production, variable initialization should be moved out of top-level DAG parsing to avoid unnecessary metadata database operations during DAG discovery.

4. **Credentials & Configuration:** Dummy LocalStack credentials, inline database URIs, and `AIRFLOW__WEBSERVER__EXPOSE_CONFIG=True` are suitable only for local development. Production deployments should use Airflow Connections, Variables, environment-based configuration, or dedicated secrets managers.