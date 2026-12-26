# Olist E-Commerce Data Pipeline (Bronze Layer)

Automated ETL pipeline that loads raw **Brazilian E-Commerce (Olist)** CSV datasets into **Bronze** tables in **SQL Server**, orchestrated with **Apache Airflow** and containerized via **Docker Compose**.

## Architecture

```text
Raw CSV Files (data/raw/)
        │
        ▼
Apache Airflow DAG: ecommerce_data_pipeline
  ├── Task 1: load_orders       (src/load_orders.py)
  └── Task 2: load_core_tables  (src/load_core_tables.py)
        │
        ▼
SQL Server (Database: EcommerceDW, schema: bronze)
  ├── bronze.orders
  ├── bronze.customers
  ├── bronze.order_items
  └── bronze.products
```

## Tech Stack
- **Language:** Python (`pandas`, `pyodbc`)
- **Database:** SQL Server (`EcommerceDW`)
- **Orchestration:** Apache Airflow `3.3.2` (CeleryExecutor with PostgreSQL 16 & Redis 7.2)
- **Containerization:** Docker Compose

## Project Structure

```text
.
├── config/
│   └── airflow.cfg
├── dags/
│   └── ecommerce_pipeline.py   # Airflow DAG: load_orders >> load_core_tables
├── src/
│   ├── load_orders.py          # Loads olist_orders_dataset.csv -> bronze.orders
│   └── load_core_tables.py     # Loads customers, order_items, products -> bronze.*
├── docker-compose.yaml         # Airflow, Postgres, Redis services
└── .gitignore
```

## How to Run
1. Download the [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and place the CSV files inside `data/raw/`.
2. Start a SQL Server instance with database `EcommerceDW` and schema `bronze` created.
3. Configure environment variables (`AIRFLOW_UID`, SQL Server connection host/user/password).
4. Start Airflow services:
   ```bash
   docker compose up -d
   ```
5. Trigger the DAG `ecommerce_data_pipeline` from the Airflow Web UI.

## Next Improvements
- Read SQL Server credentials & host from environment variables instead of script constants.
- Unify SQL Server hostname configuration across both loader scripts.
- Add Silver/Gold transformation layers and data quality checks.
