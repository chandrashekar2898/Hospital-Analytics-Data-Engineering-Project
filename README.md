# Hospital Billing Analytics Platform | Medallion Architecture with Lakeflow Spark Declarative Pipelines
An end-to-end hospital billing data engineering pipeline built on Azure Databricks using Lakeflow Spark Declarative Pipelines (SQL) and the Medallion Architecture (Bronze → Silver → Gold).

This project transforms a raw hospital billing CSV into clean, validated and business-ready reporting tables. It includes data-quality checks, rejected-record handling, reconciliation across layers and an interactive dashboard for hospital revenue analysis.
       <img width="678" height="382" alt="architecture png" src="https://github.com/user-attachments/assets/95d93949-d471-480c-b138-7af1c20078f8" />


## 2. Table of Contents

- [Project Overview](#1-project-overview)
- [Business Problem](#3-business-problem)
- [Architecture](#4-architecture)
- [Pipeline Lineage](#5-pipeline-lineage)
- [Tech Stack](#6-tech-stack)
- [Dataset](#7-dataset)
- [Repository Structure](#8-repository-structure)
- [Layer Details](#9-layer-details)
- [Data Quality Rules](#10-data-quality-rules)
- [Reconciliation](#11-reconciliation)
- [How to Run](#12-how-to-run)
- [Business Requirements Coverage](#13-business-requirements-coverage)
- [Key Learnings](#14-key-learnings)
- [Future Improvements](#15-future-improvements)
- [License](#16-license)

## 3. Business Problem

A hospital chain operates six branches across three regions in India. The hospital generates billing records for Outpatient, Inpatient and Emergency visits.

Each visit may generate multiple billing records, including consultation fees, laboratory tests, scans, medicines and room charges.

The raw billing data contains several issues that affect reporting and business decisions.

**Challenges:**
- Extra spaces and inconsistent capitalization in text columns.
- Missing values in department, payer type, patient ID and total amount.
- Duplicate billing records.
- Zero or negative quantities and negative unit prices.
- Manual reporting using Excel, which is time-consuming and error-prone.

**Objectives:**
- Load raw hospital billing data into Databricks.
- Maintain original records in the Bronze layer.
- Clean and validate records in the Silver layer.
- Store invalid records separately.
- Create Gold summary tables for business analysis.
- Perform data-quality checks and reconciliation.
- Build a dashboard to visualize hospital billing performance.

## 4. Architecture

The project follows the Medallion Architecture to organize data into three layers.

**Architecture Flow:**

```text
              Hospital Billing CSV
                       |
                       v
               Unity Catalog Volume
                       |
                       v
                BRONZE LAYER
             bronze_hospital_billing
                       |
                       v
                 SILVER LAYER
                /              \
               v                v
      silver_billing_clean   silver_billing_rejected
               |
               v
                 GOLD LAYER
        /          |          |          \
       v           v          v           v
  Monthly      Department   Branch      Payer
  Revenue      Summary      Summary     Summary
               |
               v
        gold_data_quality
               |
               v
             Dashboard
```

**Layer Responsibilities:**

| Layer | Responsibility |
|---|---|
| Bronze | Stores raw hospital billing records with source metadata. |
| Silver | Cleans, validates and separates rejected records. |
| Gold | Creates business-level summary tables and data-quality results. |
| Dashboard | Visualizes business insights using Gold tables. |

## 5. Pipeline Lineage

The pipeline uses Lakeflow Spark Declarative Pipelines to manage dependencies and transformations.
    <img width="808" height="401" alt="pipeline_lineage png" src="https://github.com/user-attachments/assets/d3998ce8-8868-4b7f-a8dd-872a24ec43b8" />

**Pipeline Tables:**

| Layer | Table Name | Type |
|---|---|---|
| Bronze | bronze_hospital_billing | Streaming Table |
| Silver | silver_billing_clean | Materialized View |
| Silver | silver_billing_rejected | Materialized View |
| Gold | gold_monthly_revenue | Materialized View |
| Gold | gold_department_summary | Materialized View |
| Gold | gold_branch_summary | Materialized View |
| Gold | gold_payer_summary | Materialized View |
| Gold | gold_data_quality | Materialized View |

## 6. Tech Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Cloud data processing platform |
| Lakeflow Spark Declarative Pipelines | Pipeline creation and orchestration |
| Databricks SQL | Data ingestion and transformation |
| Unity Catalog | Data governance and storage management |
| Delta Lake | Reliable data storage |
| CSV | Source dataset |
| Power BI / Databricks AI/BI | Dashboard and visualization |

## 7. Dataset

**Dataset Name:** `hospital_billing_raw.csv`

The dataset is synthetic and created for learning purposes. It does not contain real patient information.

| Attribute | Details |
|---|---|
| Total Rows | 1,010 |
| Total Columns | 20 |
| Patient Visits | 330 |
| Time Period | 2025 |
| Hospital Branches | 6 |
| Regions | 3 |
| Data Format | CSV |
| Record Level | One row represents one bill line |

**Dataset Columns:**

| Column Name | Description |
|---|---|
| bill_id | Unique billing record ID |
| visit_id | Patient visit ID |
| patient_id | Patient identification |
| patient_gender | Patient gender |
| patient_age | Patient age |
| visit_date | Date of hospital visit |
| visit_type | Outpatient, Inpatient or Emergency |
| department | Hospital department |
| doctor_name | Treating doctor |
| service_category | Category of medical service |
| service_name | Name of the service |
| hospital_branch | Hospital branch code |
| city | Branch city |
| region | Hospital region |
| payer_type | Self Pay, Private Insurance, Government Scheme or Corporate |
| quantity | Number of units billed |
| unit_price | Price per unit |
| total_amount | Total billing amount |
| insurance_amount | Insurance-covered amount |
| payment_status | Paid or Pending |

**Data Issues:**
- Duplicate billing records.
- Missing values.
- Inconsistent text formats.
- Extra spaces.
- Invalid quantities.
- Negative unit prices.

## 8. Repository Structure

```text
Hospital_Billing_Data_Engineering_Project/
│
├── README.md
│
├── data/
│   └── hospital_billing_raw.csv
│
├── pipeline/
│   ├── bronze/
│   │   └── bronze_transformation.sql
│   │
│   ├── silver/
│   │   ├── silver_clean_transformation.sql
│   │   └── silver_rejected_transformation.sql
│   │
│   └── gold/
│       ├── gold_monthly_revenue.sql
│       ├── gold_department_summary.sql
│       ├── gold_branch_summary.sql
│       ├── gold_payer_summary.sql
│       └── gold_data_quality.sql
│
├── validation/
│   └── reconciliation_checks.sql
│
├── docs/
│   ├── data_quality_rules.md
│   ├── reconciliation.md
│   └── project_review_questions_answers.md
│
└── images/
    ├── architecture.png
    ├── pipeline_lineage.png
    └── dashboard.png
```

*Note: This is a suggested repository structure. Update it according to the files actually present in your GitHub repository.*

## 9. Layer Details

### Bronze Layer

**Table:** `bronze_hospital_billing`

The Bronze layer stores raw hospital billing records loaded from the Unity Catalog Volume.

**Operations:**
- Read the CSV file using `read_files()`.
- Load the source records into a streaming table.
- Preserve the original source data.
- Add source file name and load timestamp.

```sql
CREATE OR REFRESH STREAMING TABLE bronze_hospital_billing AS
SELECT *,
       _metadata.file_name AS source_file,
       current_timestamp() AS loaded_at
FROM STREAM read_files(
    '/Volumes/healthcare_catalog/billing/raw_files/',
    format => 'csv',
    header => true
);
```

### Silver Layer

The Silver layer performs data cleaning, transformation and validation.

**1. Clean Table**

Table: `silver_billing_clean`

Operations:
- Remove duplicate records using `DISTINCT`.
- Remove extra spaces using `TRIM()`.
- Standardize text using `INITCAP()`.
- Replace missing department and payer type with `Unknown`.
- Calculate missing total amount using quantity multiplied by unit price.
- Remove invalid quantity and negative unit price records from the clean output.

```sql
CREATE OR REFRESH MATERIALIZED VIEW silver_billing_clean (
    CONSTRAINT valid_quantity
    EXPECT (quantity > 0) ON VIOLATION DROP ROW,

    CONSTRAINT valid_unit_price
    EXPECT (unit_price >= 0) ON VIOLATION DROP ROW
) AS
SELECT DISTINCT
    bill_id,
    visit_id,
    patient_id,
    COALESCE(INITCAP(TRIM(department)), 'Unknown') AS department,
    INITCAP(TRIM(service_category)) AS service_category,
    COALESCE(total_amount, quantity * unit_price) AS total_amount
FROM bronze_hospital_billing;
```

*The query above is a starter example; include the remaining dataset columns in the actual pipeline.*

**2. Rejected Table**

Table: `silver_billing_rejected`

Stores records that contain invalid quantities or negative unit prices.

```sql
CREATE OR REFRESH MATERIALIZED VIEW silver_billing_rejected AS
SELECT *,
    CASE
        WHEN quantity <= 0
            THEN 'Quantity is zero or negative'
        ELSE 'Unit price is negative'
    END AS reject_reason
FROM bronze_hospital_billing
WHERE quantity <= 0
   OR unit_price < 0;
```

### Gold Layer

The Gold layer creates business-ready summary tables for hospital management.

**1. Monthly Revenue**

Table: `gold_monthly_revenue`

- Monthly visits.
- Total revenue.
- Insurance amount.

```sql
CREATE OR REFRESH MATERIALIZED VIEW gold_monthly_revenue AS
SELECT
    DATE_TRUNC('MONTH', visit_date) AS visit_month,
    COUNT(DISTINCT visit_id) AS visits,
    SUM(total_amount) AS total_revenue,
    SUM(insurance_amount) AS insurance_amount
FROM silver_billing_clean
GROUP BY DATE_TRUNC('MONTH', visit_date);
```

**2. Department Summary**

Table: `gold_department_summary`

- Department-wise visits.
- Number of bills.
- Total revenue.
- Average revenue per visit.

**3. Branch Summary**

Table: `gold_branch_summary`

- Region-wise performance.
- City-wise performance.
- Hospital branch visits.
- Total revenue.

**4. Payer Summary**

Table: `gold_payer_summary`

- Payer-wise visits.
- Total revenue.
- Insurance amount.
- Pending amount using `CASE WHEN payment_status = 'Pending'`.

**5. Data Quality**

Table: `gold_data_quality`

- Bronze row count.
- Duplicate row count.
- Invalid quantity count.
- Missing department count.
- Missing payer count.
- Missing amount count.
- Clean row count.
- Rejected row count.
- Reconciliation results.

## 10. Data Quality Rules

Data cleaning is performed in the Silver layer to improve data accuracy and consistency.

| Data Issue | Cleaning Method | SQL Function |
|---|---|---|
| Duplicate records | Remove duplicate rows | DISTINCT |
| Extra spaces | Remove leading and trailing spaces | TRIM() |
| Mixed capitalization | Standardize text | INITCAP() |
| Missing department | Replace with Unknown | COALESCE() |
| Missing payer type | Replace with Unknown | COALESCE() |
| Missing total amount | Calculate quantity × unit price | COALESCE() |
| Missing patient ID | Retain the record | No change |
| Zero or negative quantity | Move to rejected table | EXPECT / WHERE |
| Negative unit price | Move to rejected table | EXPECT / WHERE |

**Data Quality Objective:**

Ensure that the clean table contains valid billing records and that rejected records are stored separately with a reason.

## 11. Reconciliation

Reconciliation ensures that all source records are accounted for after data cleaning.

**Reference Record Counts:**

| Description | Expected Count |
|---|---:|
| Bronze Records | 1,010 |
| Clean Records | 968 |
| Rejected Records | 22 |
| Duplicate Records Removed | 20 |

**Reconciliation Formula:**

```text
Bronze Records = Clean Records + Rejected Records + Duplicates Removed

1010 = 968 + 22 + 20
```

**Validation Query:**

```sql
SELECT
    (SELECT COUNT(*)
     FROM bronze_hospital_billing) AS bronze_rows,

    (SELECT COUNT(*)
     FROM silver_billing_clean) AS clean_rows,

    (SELECT COUNT(*)
     FROM silver_billing_rejected) AS rejected_rows;
```

The expected counts are reference values from the project specification. Verify actual pipeline results before reporting that reconciliation has passed.

## 12. How to Run

**Step 1: Create Catalog**

```sql
CREATE CATALOG IF NOT EXISTS healthcare_catalog;
```

**Step 2: Create Schema**

```sql
CREATE SCHEMA IF NOT EXISTS healthcare_catalog.billing;
```

**Step 3: Create Volume**

```sql
CREATE VOLUME IF NOT EXISTS healthcare_catalog.billing.raw_files;
```

**Step 4: Upload Dataset**

Upload `hospital_billing_raw.csv` into:

```text
/Volumes/healthcare_catalog/billing/raw_files/
```

**Step 5: Preview Dataset**

```sql
SELECT *
FROM read_files(
    '/Volumes/healthcare_catalog/billing/raw_files/',
    format => 'csv',
    header => true
)
LIMIT 10;
```

**Step 6: Create Lakeflow Pipeline**

- Open Azure Databricks.
- Navigate to Workflows and create a new ETL pipeline.
- Select Lakeflow Spark Declarative Pipelines.
- Set the catalog as `healthcare_catalog`.
- Set the schema as `billing`.
- Add the SQL transformation files.

**Step 7: Run Pipeline**

Start the pipeline and verify that Bronze, Silver and Gold tables are created successfully.

**Step 8: Validate Results**

Check the record counts, rejected records and reconciliation results.

**Step 9: Build Dashboard**

Connect the Gold tables to Databricks AI/BI or Power BI and create the dashboard.

## 13. Business Requirements Coverage

| Requirement ID | Business Requirement | Implementation |
|---|---|---|
| BR-01 | Monthly Revenue | `gold_monthly_revenue` |
| BR-02 | Department Performance | `gold_department_summary` |
| BR-03 | Branch Performance | `gold_branch_summary` |
| BR-04 | Payer Analysis | `gold_payer_summary` |
| BR-05 | Data Quality Visibility | `gold_data_quality` |
| BR-06 | Reconciliation | Bronze, Silver and Gold validation |
| BR-07 | Repeatability | Lakeflow Spark Declarative Pipelines |
| BR-08 | Dashboard | Databricks AI/BI or Power BI |

## 14. Key Learnings

- Understanding Medallion Architecture and its three layers.
- Working with Azure Databricks and Unity Catalog.
- Creating Lakeflow Spark Declarative Pipelines using SQL.
- Loading CSV files into Databricks Volumes.
- Performing data cleaning and transformation.
- Handling duplicates, missing values and invalid records.
- Creating materialized views and streaming tables.
- Building business summary tables using SQL aggregations.
- Performing data-quality checks and reconciliation.
- Connecting Gold tables to dashboards.

## 15. Future Improvements

- Integrate multiple hospital data sources.
- Automate data ingestion from different sources.
- Implement advanced data validation and monitoring.
- Add patient visit trend analysis.
- Develop department and branch performance comparisons.
- Implement advanced data modelling and Slowly Changing Dimensions (SCD).
- Add production-level pipeline monitoring and alerting.

## 16. License

This project is created for educational and portfolio purposes.

The hospital billing dataset used in this project is synthetic and does not contain real patient information.
