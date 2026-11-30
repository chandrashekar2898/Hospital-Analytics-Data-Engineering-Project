# Hospital Billing Analytics Platform: Medallion Architecture with Lakeflow Spark Declarative Pipelines

An end-to-end Hospital Billing Data Engineering project built on Azure Databricks using Lakeflow Spark Declarative Pipelines (SQL) and the Medallion Architecture (Bronze → Silver → Gold). It transforms raw hospital billing CSV data into clean, validated, and business-ready analytical tables for healthcare revenue, department, branch, and payer analysis.

## Table of Contents

- [Business Problem](#business-problem)
- [Architecture](#architecture)
- [Pipeline Lineage](#pipeline-lineage)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [Layer Details](#layer-details)
- [Data Quality Rules](#data-quality-rules)
- [Reconciliation](#reconciliation)
- [How to Run](#how-to-run)
- [Business Requirements Coverage](#business-requirements-coverage)
- [Key Learnings](#key-learnings)
- [Future Improvements](#future-improvements)
- [License](#license)

## Business Problem

Hospitals generate large amounts of billing data related to patient visits, departments, hospital branches, medical services, insurance payments, and outstanding balances.

Analyzing raw billing data can be challenging due to duplicate records, missing values, inconsistent text formats, and invalid quantities or prices. Manual data cleaning also makes reporting difficult and less reliable.

**Goal:** Build a repeatable data engineering pipeline that ingests raw hospital billing data, cleans and validates records, and creates trusted Gold tables for healthcare billing analytics and business reporting.

## Architecture

`hospital_billing_raw.csv` (Unity Catalog Volume) → Bronze (raw data) → Silver (cleaned and validated data) → Gold (business aggregations) → Databricks AI/BI Dashboard

| Layer | Purpose | Key Actions |
|---|---|---|
| Bronze | Preserve source data | CSV ingestion, retain original records, add ingestion metadata |
| Silver | Improve data quality | Remove duplicates, trim text, standardize values, cast data types, validate records |
| Gold | Support business reporting | Monthly revenue, department performance, branch analysis, payer analysis |

## Pipeline Lineage

| Object | Type | Description |
|---|---|---|
| `bronze_hospital_billing` | Streaming Table | Raw hospital billing records |
| `silver_billing_clean` | Materialized View | Cleaned and validated billing records |
| `silver_billing_rejected` | Materialized View | Records rejected due to invalid business conditions |
| `gold_monthly_revenue` | Materialized View | Monthly visits, revenue and insurance analysis |
| `gold_department_summary` | Materialized View | Department-wise visits and revenue |
| `gold_branch_summary` | Materialized View | Region-wise, city-wise and branch-wise performance |
| `gold_payer_summary` | Materialized View | Payer-wise revenue, insurance and pending payments |

## Tech Stack

- Azure Databricks
- Lakeflow Spark Declarative Pipelines (SQL)
- Unity Catalog
- Delta Lake
- Databricks SQL
- Databricks AI/BI Dashboard
- SQL

## Dataset

**Dataset:** Hospital Billing Raw Data

**Source file:** `hospital_billing_raw.csv`

**Dataset size:** 1,010 rows × 20 columns.

The synthetic dataset contains hospital billing information, including patient visits, departments, service categories, billing amounts, insurance details, payment status, hospital branches, and payer information.

The dataset is used to demonstrate data ingestion, transformation, data quality validation, and healthcare billing analytics.

## Repository Structure

```text
Hospital_Billing_Data_Engineering/
│
├── README.md
├── LICENSE
│
├── dataset/
│   └── hospital_billing_raw.csv
│
├── pipeline/
│   ├── bronze/
│   │   └── bronze_transformation.sql
│   │
│   ├── silver/
│   │   └── silver_transformation.sql
│   │
│   └── gold/
│       ├── gold_monthly_revenue.sql
│       ├── gold_department_summary.sql
│       ├── gold_branch_summary.sql
│       └── gold_payer_summary.sql
│
├── validation/
│   └── data_validation.sql
│
├── docs/
│   ├── business_requirements.md
│   ├── data_quality_rules.md
│   └── project_documentation.pdf
│
└── images/
    ├── medallion_architecture.png
    ├── pipeline_lineage.png
    └── dashboard.png
```

## Layer Details

### Bronze

- Reads the hospital billing CSV file from a Unity Catalog Volume.
- Preserves original source records.
- Adds ingestion metadata such as source file name and load timestamp.
- Creates the raw table `bronze_hospital_billing`.

### Silver

- Removes duplicate billing records using `bill_id`.
- Removes leading and trailing spaces using `TRIM()`.
- Standardizes text values using `INITCAP()`.
- Handles missing department and payer information using `COALESCE()`.
- Calculates missing total amounts using `quantity * unit_price` where applicable.
- Converts columns into appropriate data types.
- Applies data quality expectations for quantity and unit price.
- Separates valid and rejected records.

**Output tables:**
- `silver_billing_clean`
- `silver_billing_rejected`

### Gold

Creates business-ready analytical tables from cleaned Silver data.

**1. gold_monthly_revenue**

- Monthly patient visits.
- Total hospital revenue.
- Insurance amount collected.
- Monthly revenue trends.

**2. gold_department_summary**

- Department-wise patient visits.
- Number of bills.
- Total revenue.
- Average revenue per visit.

**3. gold_branch_summary**

- Region-wise performance.
- City-wise hospital performance.
- Hospital branch visits.
- Total revenue by branch.

**4. gold_payer_summary**

- Payer-wise patient visits.
- Total revenue.
- Insurance amount.
- Pending payment amount.

## Data Quality Rules

| Rule | Treatment |
|---|---|
| Duplicate billing records | Remove duplicate `bill_id` records |
| Extra spaces | Apply `TRIM()` |
| Mixed text formats | Standardize using `INITCAP()` |
| Blank department or payer | Replace with `Unknown` |
| Missing total amount | Calculate using quantity × unit price |
| Invalid quantity | Reject zero or negative quantities |
| Invalid unit price | Reject negative unit prices |
| Missing patient ID | Retain the record if other billing information is valid |
| Auditability | Preserve original records in Bronze |

## Reconciliation

Reconciliation ensures that source records are accounted for across the Bronze and Silver layers.

| Check | Expected Result |
|---|---|
| Source CSV rows | 1,010 |
| Bronze records | Verify against source count |
| Silver clean records | Actual pipeline result |
| Silver rejected records | Actual pipeline result |
| Duplicate records | Actual duplicate count |
| Reconciliation | Bronze = Clean + Rejected + Duplicates |

**Validation:** The reconciliation check verifies that no source records are silently lost during data processing.

## How to Run

1. Create a catalog and schema in Unity Catalog.
2. Create a Unity Catalog Volume for raw data storage.
3. Upload `hospital_billing_raw.csv` into the Volume.
4. Create a Lakeflow Spark Declarative Pipeline.
5. Configure the target catalog and schema.
6. Add the Bronze SQL transformation to ingest raw billing data.
7. Add the Silver SQL transformations for cleaning and validation.
8. Add the Gold SQL transformations for business aggregations.
9. Run the pipeline and verify the generated tables.
10. Execute validation and reconciliation queries.
11. Create a Databricks AI/BI Dashboard using Gold tables.
12. Publish the dashboard for reporting and analysis.

## Business Requirements Coverage

| ID | Requirement | Gold Table |
|---|---|---|
| BR-01 | Monthly revenue analysis | `gold_monthly_revenue` |
| BR-02 | Department-wise billing analysis | `gold_department_summary` |
| BR-03 | Hospital branch performance | `gold_branch_summary` |
| BR-04 | Payer and pending payment analysis | `gold_payer_summary` |
| BR-05 | Data quality validation | Silver clean and rejected tables |
| BR-06 | Data reconciliation | Validation queries |
| BR-07 | Business reporting | Databricks AI/BI Dashboard |
| BR-08 | Repeatable data processing | Lakeflow pipeline |

## Key Learnings

- Understanding and implementing Medallion Architecture.
- Ingesting raw CSV data into Databricks using Unity Catalog Volumes.
- Building managed data pipelines using Lakeflow Spark Declarative Pipelines.
- Performing SQL-based data cleaning and transformations.
- Implementing data quality expectations.
- Creating materialized views for business aggregations.
- Performing reconciliation between data processing layers.
- Building interactive dashboards using Gold layer tables.

## Future Improvements

- Automate daily hospital billing data ingestion.
- Implement incremental processing using Auto Loader.
- Integrate Power BI for advanced healthcare reporting.
- Add automated data quality monitoring and alerts.
- Develop predictive analytics for hospital revenue forecasting.
- Implement advanced healthcare reporting and performance metrics.

## License

MIT License (see `LICENSE`).
