# NYC Ride-Hailing Analytics Platform

End-to-end ELT platform on Azure Databricks that turns raw NYC TLC trip
records into a star-schema model for Power BI reporting.

## Overview
Ingests ~X million trips (Month–Month YYYY) from [dataset], cleans and
models them using a Bronze/Silver/Gold medallion architecture, and serves
dashboards on demand, revenue, and trip behavior.

## Architecture

| Layer  | Purpose                                         | Format |
|--------|-------------------------------------------------|--------|
| Bronze | Raw ingest, unchanged + audit columns           | Delta  |
| Silver | Cleaned, typed, deduplicated, rules applied     | Delta  |
| Gold   | Star schema: fact_trips + dimensions            | Delta  |

## Tech Stack
Azure Databricks · PySpark · Spark SQL · Delta Lake · Azure Storage · Power BI · Git

## Data Model
- **Fact:** `fact_trips` (grain: one row per trip)
- **Dimensions:** `dim_date`, `dim_time`, `dim_zone`, `dim_vendor`, `dim_payment_type`, `dim_rate_code`

## Data Quality Rules
- Removed/quarantined: negative fares, zero-distance trips, dropoff before pickup, out-of-range dates
