# Hospital Billing Analytics -- Reconciliation

This document proves that data moved through the Bronze → Silver → Gold
layers completely and correctly. Every source row is either retained in
trusted reporting or accounted for as rejected or removed as a
duplicate, with a reason.

**Important:** The project brief provides reference row counts, not the
results of your actual Databricks pipeline run. Reference counts are
shown where available. Fill every `TODO` with values from your pipeline
run before treating this document as final.

## 1. Reconciliation Objectives

-   Source row count equals Bronze row count (nothing was lost during
    ingestion).
-   Bronze rows are accounted for as Silver trusted rows, rejected rows
    and duplicate rows removed.
-   Gold totals equal Silver trusted totals (aggregation introduced no
    drift).
-   Every difference is explained by the documented cleaning rules.

## 2. Row Count Reconciliation

  ------------------------------------------------------------------------------------
  Stage            Object                                   Row count Notes
  ---------------- ---------------------------- --------------------- ----------------
  Source           `hospital_billing_raw.csv`                   1,010 Reference count
                                                                      from the project
                                                                      brief

  Bronze           `bronze_hospital_billing`                     TODO Should equal
                                                                      source

  Silver (trusted) `silver_billing_clean`             968 (reference) Expected
                                                                      clean-row count
                                                                      from the project
                                                                      brief; verify
                                                                      actual run

  Rejected         `silver_billing_rejected`           22 (reference) Expected
                                                                      rejected-row
                                                                      count; verify
                                                                      actual run

  Duplicates       Duplicate bill rows                 20 (reference) Expected
  removed                                                             duplicate count;
                                                                      verify actual
                                                                      run
  ------------------------------------------------------------------------------------

**Formula:** Bronze rows = Silver trusted rows + rejected rows +
duplicate rows removed

`1,010 = 968 + 22 + 20` (reference reconciliation; confirm with actual
pipeline results).

## 3. Rejected and Duplicate Records

  ---------------------------------------------------------------------------------------------
  Reason        Rule                            Count Treatment                   In Gold?
  ------------- ------------------- ----------------- --------------------------- -------------
  Exact         Duplicate `bill_id`    20 (reference) Keep one copy; remove extra No
  duplicate     / `SELECT DISTINCT`                   duplicate rows from clean   
  bill rows                                           output                      

  Zero or       `quantity > 0`                   TODO Exclude from clean table    No
  negative                                            and retain in               
  quantity                                            `silver_billing_rejected`   
                                                      with a reason               

  Negative unit `unit_price >= 0`                TODO Exclude from clean table    No
  price                                               and retain in               
                                                      `silver_billing_rejected`   
                                                      with a reason               

  Total         Invalid quantity or    22 (reference) Retain in rejected table;   No
  rejected rows negative unit price                   verify actual run           

  Missing       Cleaning rule                    TODO Replace blank value with    Yes
  department                                          `Unknown`                   

  Missing payer Cleaning rule                    TODO Replace blank value with    Yes
  type                                                `Unknown`                   

  Missing total Cleaning rule                    TODO Calculate as                Yes
  amount                                              `quantity * unit_price`     

  Missing       Cleaning rule                    TODO Keep the row; patient ID is Yes
  patient ID                                          not used as a rejection     
                                                      condition                   
  ---------------------------------------------------------------------------------------------

A row can have more than one data issue. Therefore, individual issue
counts may overlap and must not be added together to calculate the
number of rejected rows. Reconcile using distinct bill rows and the
actual Silver outputs.

## 4. Key Total Reconciliation

  ------------------------------------------------------------------------------------
  Measure                  Bronze       Silver         Gold   Difference Explained by
                                     (trusted)                           
  ------------------ ------------ ------------ ------------ ------------ -------------
  Total revenue              TODO         TODO         TODO         TODO Duplicate
  (`total_amount`)                                                       rows removed
                                                                         and invalid
                                                                         rows rejected

  Total insurance            TODO         TODO         TODO         TODO Same excluded
  amount                                                                 rows, if
                                                                         applicable

  Total bill lines           TODO         TODO         TODO         TODO Duplicate
                                                                         rows removed
                                                                         and invalid
                                                                         rows rejected

  Distinct visits            TODO         TODO         TODO         TODO Count
                                                                         distinct
                                                                         `visit_id`;
                                                                         one visit can
                                                                         contain
                                                                         multiple bill
                                                                         lines
  ------------------------------------------------------------------------------------

**Pass criteria:** Silver trusted totals must equal the corresponding
Gold totals. The difference must be `0`. Bronze-to-Silver differences
must be explained by duplicate and rejected rows. Compare the same
measures and use the same inclusion rules at each layer.

## 5. Gold Table Checks

  ------------------------------------------------------------------------------------------
  Gold table                  Check             Expected       Actual         Status
  --------------------------- ----------------- -------------- -------------- --------------
  `gold_monthly_revenue`      Sum of monthly    Equal          TODO           TODO
                              `total_revenue`                                 
                              equals Silver                                   
                              trusted revenue                                 

  `gold_department_summary`   Sum of department Equal          TODO           TODO
                              `total_revenue`                                 
                              equals Silver                                   
                              trusted revenue                                 

  `gold_branch_summary`       Sum of branch     Equal          TODO           TODO
                              `total_revenue`                                 
                              equals Silver                                   
                              trusted revenue                                 

  `gold_payer_summary`        Sum of payer      Equal          TODO           TODO
                              `total_revenue`                                 
                              equals Silver                                   
                              trusted revenue                                 

  `gold_data_quality`         Bronze, clean,    Equal          TODO           TODO
                              rejected and                                    
                              duplicate counts                                
                              match                                           
                              reconciliation                                  
  ------------------------------------------------------------------------------------------

## 6. Validation Queries

Save these queries in `validation/reconciliation_checks.sql`. The
catalog and schema below follow the project setup in the project brief.
Adjust names only if your actual workspace uses different names.

``` sql
-- 1. Row counts across the layers
SELECT 'bronze' AS layer, COUNT(*) AS row_count
FROM healthcare_catalog.billing.bronze_hospital_billing

UNION ALL

SELECT 'silver_trusted', COUNT(*)
FROM healthcare_catalog.billing.silver_billing_clean

UNION ALL

SELECT 'silver_rejected', COUNT(*)
FROM healthcare_catalog.billing.silver_billing_rejected;


-- 2. Reconciliation of Bronze, clean, rejected and duplicate rows
-- Reference formula: Bronze = clean + rejected + duplicates removed
SELECT
    (SELECT COUNT(*)
     FROM healthcare_catalog.billing.bronze_hospital_billing) AS bronze_rows,

    (SELECT COUNT(*)
     FROM healthcare_catalog.billing.silver_billing_clean) AS clean_rows,

    (SELECT COUNT(*)
     FROM healthcare_catalog.billing.silver_billing_rejected) AS rejected_rows,

    (SELECT COUNT(*)
     FROM healthcare_catalog.billing.bronze_hospital_billing)
    - (SELECT COUNT(*)
       FROM healthcare_catalog.billing.silver_billing_clean)
    - (SELECT COUNT(*)
       FROM healthcare_catalog.billing.silver_billing_rejected) AS remaining_rows_to_explain;


-- 3. Duplicate bill_id check in the trusted Silver table
-- This should return no rows if bill_id is unique after cleaning.
SELECT bill_id, COUNT(*) AS row_count
FROM healthcare_catalog.billing.silver_billing_clean
GROUP BY bill_id
HAVING COUNT(*) > 1;


-- 4. Revenue total: Silver trusted vs Gold monthly
SELECT
    s.silver_revenue,
    g.gold_revenue,
    s.silver_revenue - g.gold_revenue AS difference
FROM
    (SELECT SUM(total_amount) AS silver_revenue
     FROM healthcare_catalog.billing.silver_billing_clean) s
CROSS JOIN
    (SELECT SUM(total_revenue) AS gold_revenue
     FROM healthcare_catalog.billing.gold_monthly_revenue) g;


-- 5. Revenue totals across Gold summary tables
SELECT
    (SELECT SUM(total_revenue)
     FROM healthcare_catalog.billing.gold_monthly_revenue) AS monthly_revenue,

    (SELECT SUM(total_revenue)
     FROM healthcare_catalog.billing.gold_department_summary) AS department_revenue,

    (SELECT SUM(total_revenue)
     FROM healthcare_catalog.billing.gold_branch_summary) AS branch_revenue,

    (SELECT SUM(total_revenue)
     FROM healthcare_catalog.billing.gold_payer_summary) AS payer_revenue;


-- 6. Check invalid quantity and negative unit price in rejected data
SELECT
    SUM(CASE WHEN quantity <= 0 THEN 1 ELSE 0 END) AS invalid_quantity_rows,
    SUM(CASE WHEN unit_price < 0 THEN 1 ELSE 0 END) AS negative_unit_price_rows,
    COUNT(*) AS rejected_rows
FROM healthcare_catalog.billing.silver_billing_rejected;


-- 7. Check missing values after Silver cleaning
-- Department and payer_type should be filled as 'Unknown'.
SELECT
    SUM(CASE WHEN department IS NULL OR TRIM(department) = ''
             THEN 1 ELSE 0 END) AS missing_department_rows,
    SUM(CASE WHEN payer_type IS NULL OR TRIM(payer_type) = ''
             THEN 1 ELSE 0 END) AS missing_payer_rows,
    SUM(CASE WHEN total_amount IS NULL
             THEN 1 ELSE 0 END) AS missing_total_amount_rows
FROM healthcare_catalog.billing.silver_billing_clean;
```

**Note:** The project brief defines `silver_billing_clean` as the
trusted table and `silver_billing_rejected` as the rejected table. The
brief does not specify a separate `is_valid_for_reporting` flag, so
these checks use the actual clean and rejected tables instead.

## 7. Differences and Explanations

  ------------------------------------------------------------------------
  Difference                                  Amount Explanation
  --------------------- ---------------------------- ---------------------
  Bronze vs. Source                             TODO Expected `0`; all
  rows                                               1,010 source rows
                                                     should load into
                                                     Bronze

  Bronze vs. Silver                             TODO Explained by
  trusted rows                                       duplicate rows
                                                     removed and invalid
                                                     rows sent to the
                                                     rejected table

  Silver trusted                                TODO Expected `0`; Gold
  vs. Gold monthly                                   aggregates the
  revenue                                            trusted Silver data

  Gold monthly                                  TODO Expected `0`; both
  vs. department                                     summarize the same
  revenue                                            trusted billing rows

  Gold monthly                                  TODO Expected `0`; both
  vs. branch revenue                                 summarize the same
                                                     trusted billing rows

  Gold monthly                                  TODO Expected `0`; both
  vs. payer revenue                                  summarize the same
                                                     trusted billing rows
  ------------------------------------------------------------------------

## 8. Sign-off Checklist

-   [ ] Source row count = Bronze row count.
-   [ ] Bronze rows = Silver clean rows + rejected rows + duplicate rows
    removed.
-   [ ] Duplicate rows are removed from the trusted Silver table.
-   [ ] Invalid quantity and negative unit-price rows are retained in
    the rejected table with a reason.
-   [ ] Missing department and payer values are handled as `Unknown`.
-   [ ] Missing total amounts are calculated using
    `quantity * unit_price`.
-   [ ] Gold revenue totals match Silver trusted revenue.
-   [ ] No duplicate `bill_id` values remain in trusted Silver data.
-   [ ] A full pipeline refresh produces the same counts and totals when
    the source data and rules have not changed.

**Run date:** TODO\
**Pipeline run ID:** TODO\
**Result:** TODO (Pass / Fail)

## 9. Rerun Behavior

The pipeline is repeatable. A full refresh should reproduce the same row
counts and totals when the source CSV and transformation rules have not
changed. If the results change between runs, investigate the source
file, duplicate handling, rejected-row logic and pipeline configuration
before publishing the dashboard.
