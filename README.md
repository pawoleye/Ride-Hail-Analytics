# NYC Ride-Hailing Analytics Platform

End-to-end ELT platform on Azure Databricks that turns raw NYC TLC trip
records into a star-schema model for Power BI reporting.

## Overview
Ingests ~X million trips (Month–Month YYYY) from [dataset], cleans and
models them using a Bronze/Silver/Gold medallion architecture, and serves
dashboards on demand, revenue, and trip behavior.

## Architecture
![Architecture](docs/architecture.png)

| Layer  | Purpose                                         | Format |
|--------|-------------------------------------------------|--------|
| Bronze | Raw ingest, unchanged + audit columns           | Delta  |
| Silver | Cleaned, typed, deduplicated, rules applied     | Delta  |
| Gold   | Star schema: fact_trips + dimensions            | Delta  |

## Tech Stack
Azure Databricks · PySpark · Spark SQL · Delta Lake · Azure Storage · Power BI · Git

## Data Model
![Star schema](docs/star_schema.png)
- **Fact:** `fact_trips` (grain: one row per trip)
- **Dimensions:** `dim_date`, `dim_time`, `dim_zone`, `dim_vendor`, `dim_payment_type`, `dim_rate_code`

## Data Quality Rules
- Removed/quarantined: negative fares, zero-distance trips, dropoff before pickup, out-of-range dates
- X% of rows rejected; rejected rows stored in `silver_quarantine`

## Repo Structure
├── notebooks/
│   ├── 01_bronze_ingest
│   ├── 02_silver_clean
│   └── 03_gold_model
├── sql/
├── powerbi/
├── docs/
└── README.md

## How to Run
1. Create a storage account and upload the raw files to `/raw`
2. Import the notebooks into Databricks and set the config values
3. Run notebooks 01 → 02 → 03 in order
4. Open `powerbi/dashboard.pbix` and point it at the Gold tables

## Dashboard
![Dashboard](docs/dashboard.png)

## Key Insights
- Peak demand occurs at ___
- Airport trips average ___ higher fares

## Limitations & Next Steps
- Currently full reloads; would add incremental loads with Auto Loader/MERGE
- Add orchestration (Workflows/ADF) and automated data quality tests
