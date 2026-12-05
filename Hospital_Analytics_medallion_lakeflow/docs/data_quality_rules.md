# Data Quality Rules -- Hospital Billing Analytics

## 1. Overview

The purpose of data cleaning in this project is to improve the accuracy
and consistency of hospital billing records before creating business
summary tables.

The cleaning process is performed in the Silver layer of the Medallion
Architecture.

-   **Clean records:** Stored in `silver_billing_clean`.
-   **Rejected records:** Stored in `silver_billing_rejected` with a
    reason for rejection.
-   **Raw records:** Preserved in the Bronze table,
    `bronze_hospital_billing`.

## 2. Data Quality Rules

  --------------------------------------------------------------------------------------------------------------
  Data issue        Example                 Cleaning method   SQL function / approach
  ----------------- ----------------------- ----------------- --------------------------------------------------
  Duplicate records Same `bill_id` appears  Keep only one     `SELECT DISTINCT`
                    more than once          copy              

  Extra spaces and  `" cardiology"`,        Remove extra      `INITCAP(TRIM(column_name))`
  mixed case        `"PRIVATE INSURANCE"`   spaces and        
                                            standardize text  

  Blank department  Department is empty     Replace with      `COALESCE(column_name, 'Unknown')`
                                            `Unknown`         

  Blank payer type  Payer type is empty     Replace with      `COALESCE(column_name, 'Unknown')`
                                            `Unknown`         

  Blank total       `total_amount` is empty Calculate         `COALESCE(total_amount, quantity * unit_price)`
  amount                                    quantity          
                                            multiplied by     
                                            unit price        

  Blank patient ID  `patient_id` is empty   Keep the row      No change
                                            because the       
                                            revenue is still  
                                            valid             

  Invalid quantity  Quantity is zero or     Exclude from the  `EXPECT (quantity > 0) ON VIOLATION DROP ROW`
                    negative                clean table and   
                                            keep in the       
                                            rejected table    

  Negative unit     Unit price is negative  Exclude from the  `EXPECT (unit_price >= 0) ON VIOLATION DROP ROW`
  price                                     clean table and   
                                            keep in the       
                                            rejected table    
  --------------------------------------------------------------------------------------------------------------

## 3. SQL Cleaning Example

The following is a starter example based on the project specification.
Include the remaining source columns in the actual pipeline query.

``` sql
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

## 4. Rejected Records

Invalid records are stored separately in `silver_billing_rejected`. The
`reject_reason` column explains why each record was rejected.

``` sql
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

## 5. Data Quality Validation

The project uses the `gold_data_quality` table to count data problems
and compare Bronze, clean, rejected and duplicate records.

The project specification gives these reference counts:

  Record category               Reference count
  --------------------------- -----------------
  Bronze records                          1,010
  Clean records                             968
  Rejected records                           22
  Duplicate records removed                  20

The reference reconciliation is:

``` text
Bronze records = Clean records + Rejected records + Duplicates removed

1,010 = 968 + 22 + 20
```

These are reference values from the project specification. Verify the
actual pipeline output before reporting that reconciliation has passed.

## 6. Expected Result

After applying the data quality rules:

-   Duplicate billing rows are removed from the clean output.
-   Text values are trimmed and standardized.
-   Blank department and payer values are represented as `Unknown`.
-   Missing total amounts are calculated using quantity and unit price.
-   Rows with invalid quantities or negative unit prices are excluded
    from the clean output and captured in the rejected table.
-   The original raw data remains available in the Bronze layer.
