# Orders Medallion Pipeline

A Databricks medallion (Bronze, Silver, Gold) pipeline for daily order CSV files, orchestrated with Lakeflow Jobs and deployed as a bundle.

## Flow

`setup → bronze → silver → dq_gate → gold`

**Source:** `/Volumes/databricks_practice/bronze/raw_s3/<yyyy-MM-dd>/*.csv`

## Project structure

```
orders_medallion/
├── databricks.yml        # job, schedule and target definition
├── README.md
└── src/
    ├── 00_common.ipynb   # shared config, loaded with %run
    ├── 01_setup.ipynb    # schemas, volume and tables
    ├── 02_bronze.ipynb   # Auto Loader ingestion
    ├── 03_silver.ipynb   # cleanse, quarantine, dedupe, merge
    ├── 04_dq_gate.ipynb  # data quality checks
    └── 05_gold.ipynb     # fact, dimensions and daily aggregate
```

## Layers

| Layer | Objects | Notes |
|---|---|---|
| Bronze | `bronze.orders_raw` | Raw values with file lineage, incremental |
| Silver | `silver.orders`, `silver.orders_quarantine` | One row per `order_id` + `sku` |
| Gold | `gold.fact_sales`, `dim_customer`, `dim_product`, `dim_store`, `agg_daily_sales` | Rebuilt on each run |
| Ops | `ops.dq_results` | Quality check history |

## Data quality

- Invalid rows go to the quarantine table with the failed rule names.
- The job stops before Gold if Silver is empty, has duplicate keys, or the quarantined share exceeds `max_quarantine_pct`.

## Job parameters

| Name | Default |
|---|---|
| `catalog` | `databricks_practice` |
| `max_quarantine_pct` | `5` |
| `run_id` | set from the job run ID |

## Deploy and run

From the workspace: open `databricks.yml`, click the deployments icon, deploy to `dev`, then run the job.

From the CLI:

```bash
databricks bundle validate
databricks bundle deploy
databricks bundle run orders_medallion
```

The schedule (06:00 Asia/Kolkata) is paused by default.

## Future improvements

- Incremental Gold using Change Data Feed
- PII masking for customer columns
- Unit tests, CI/CD and a production target