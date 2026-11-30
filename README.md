# it_suport_tickets
# IT Support Tickets Data Engineering Project

### End-to-End Data Pipeline using Azure Databricks, PySpark, Delta Lake and dbt

## 1. Project Overview

This project implements an end-to-end data engineering pipeline to process IT support ticket data using the **Medallion Architecture (Bronze, Silver, and Gold)**.

The pipeline ingests raw CSV files, performs data quality checks, cleans and transforms records, handles incremental data processing, and creates business-ready analytical tables using PySpark and dbt.

Databricks Jobs are used to orchestrate the initial and incremental processing workflows.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Azure Databricks | Data processing platform |
| PySpark | Data ingestion and transformation |
| SQL | Data querying and analysis |
| Delta Lake | Reliable storage and incremental MERGE |
| dbt | SQL transformations and dimensional modelling |
| Unity Catalog | Data organization and governance |
| Databricks Jobs | Workflow orchestration |
| GitHub | Version control |

## 3. Project Architecture

The project follows the Medallion Architecture.

```text
          Source CSV Files
                 |
                 v
          BRONZE LAYER
             PySpark
                 |
        Data Quality Checks
                 |
        +--------+--------+
        |                 |
    Valid Data       Invalid Data
        |              Quarantine
        v
          SILVER LAYER
             PySpark
                 |
       Data Cleaning and
        Standardization
                 |
       Incremental MERGE
                 |
                 v
             dbt LAYER
                 |
          Staging Model
           stg_tickets
                 |
          dbt Snapshot
                 |
                 v
            GOLD LAYER
                dbt
                 |
       +---------+---------+
       |         |         |
    dim_date  dim_employee ...
       |         |         |
       +---------+---------+
                 |
        fact_support_tickets
                 |
                 v
          Business KPIs
```

## 4. Implementation Details

### Bronze Layer – Data Ingestion

- Ingested raw IT support ticket CSV files using PySpark.
- Added metadata columns such as `file_path`, `ingestion_timestamp`, and `batch_id`.
- Implemented data quality validations for ticket IDs, dates, employees, locations, priorities, categories, and statuses.
- Separated valid and invalid records.
- Stored raw data in Delta tables and maintained invalid records for quarantine.

### Silver Layer – Data Cleaning

- Standardized text and corrected inconsistent values.
- Handled invalid categories, priorities, and ticket statuses.
- Performed duplicate and data quality checks.
- Calculated `total_resolution_cost` using resolution hours and hourly cost.
- Stored cleaned data in the Silver Delta table.

**Silver Table:**

`it_support_tickets.silver.silver_support_tickets`

### Incremental Data Processing

- Ingested additional ticket records through a separate incremental CSV file.
- Processed incremental records using PySpark.
- Applied the required cleaning and validation logic.
- Used Delta MERGE operations with `ticket_id` as the matching key.
- Updated existing records and inserted new records into the Silver table.

### dbt – SQL Transformations

Used dbt to build SQL-based transformation models on top of the Silver layer.

- **Source:** Configured the Silver Delta table as a dbt source.
- **Staging:** Created `stg_tickets` as the staging view.
- **Snapshots:** Implemented dbt snapshots to track historical changes.
- **Dimensional Modelling:** Created business-ready dimensions and fact tables.

### Gold Layer – Dimensional Modelling

Developed a star-schema model consisting of four dimension tables and one fact table.

| Model | Description |
|---|---|
| dim_date | Ticket date information |
| dim_employee | Employee details |
| dim_support | Support category, priority, engineer, and status |
| dim_location | Location details |
| fact_support_tickets | Ticket-level measures and dimension keys |

The fact table includes:

- Ticket ID
- Date, employee, support, and location surrogate keys
- Resolution hours
- Hourly cost
- Total resolution cost

**Target Catalog:** `it_support_tickets`

**Target Schema:** `gold`

## 5. Business KPIs

Developed analytical SQL queries using Gold dimension and fact tables.

Key business metrics include:

1. **Total Support Cost by Employee:** Analyze support expenditure by employee, engineer, and location.
2. **Monthly Ticket Volume:** Identify monthly ticket trends using the date dimension.
3. **Average Resolution Time:** Measure the average time required to resolve support tickets.
4. **Support Cost Analysis:** Analyze total support expenditure across different categories and locations.
5. **Engineer Workload:** Understand ticket distribution across support engineers.

## 6. Databricks Jobs – Orchestration

Designed two separate workflows to demonstrate initial and incremental processing.

**Job 1 – Initial Processing**

```text
Initial Bronze
      |
Initial Silver
      |
dbt Staging
      |
dbt Snapshot
      |
Gold Dimensions
      |
Gold Fact
      |
Business KPI Queries
```

**Job 2 – Incremental Processing**

```text
Incremental Bronze
      |
Incremental Silver
      |
Delta MERGE
      |
Refresh dbt Staging
      |
dbt Snapshot
      |
Refresh Gold Dimensions
      |
Refresh Gold Fact
      |
Updated Business KPIs
```

This approach demonstrates how newly arriving data can be processed and reflected in downstream analytical tables.

## 7. Project Structure

```text
it_suport_tickets/
│
├── analyses/
├── macros/
│   └── generate_schema_name.sql
├── models/
│   ├── staging/
│   │   ├── stg_tickets.sql
│   │   └── source.yml
│   └── marts/
│       ├── dim_date.sql
│       ├── dim_employee.sql
│       ├── dim_support.sql
│       ├── dim_location.sql
│       └── fact_support_tickets.sql
├── seeds/
├── snapshots/
├── tests/
├── dbt_project.yml
├── .gitignore
└── README.md
```

## 8. Key Learnings and Outcomes

- Implemented an end-to-end data engineering pipeline.
- Gained practical experience with Bronze, Silver, and Gold architecture.
- Performed data quality checks and invalid record handling.
- Implemented incremental processing using Delta Lake MERGE.
- Built SQL transformation models using dbt.
- Implemented historical tracking using dbt snapshots.
- Developed star-schema dimensional models.
- Created business KPIs using SQL.
- Designed Databricks Jobs for pipeline orchestration.
- Managed project code using GitHub.

## 9. Future Enhancements

- Add automated dbt data tests.
- Integrate Gold tables with Power BI.
- Implement pipeline monitoring and failure notifications.
- Develop interactive business dashboards.

---

**Author:** Harsha

**Project:** IT Support Tickets Data Engineering Pipeline

**GitHub:** [it_suport_tickets](https://github.com/harsha475/it_suport_tickets)