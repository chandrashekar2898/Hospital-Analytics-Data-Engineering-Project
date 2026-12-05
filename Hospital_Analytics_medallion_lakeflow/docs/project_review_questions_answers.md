# Project Review Questions and Answers -- Hospital Billing Analytics

## 1. Why do we keep the raw data in Bronze instead of cleaning the file directly?

**Answer:**

We keep the original data in the Bronze layer so that the source records
are preserved.

If we make a mistake during cleaning, we can return to the original data
and process it again. Bronze also helps us compare the original records
with the cleaned records.

## 2. What is the difference between removing a row and putting it in the rejected table?

**Answer:**

Removing a row means that it is not included in the clean output.

Putting a row in the rejected table means that we keep a separate copy
of the invalid record and store the reason why it was rejected.

In this project, records with zero or negative quantity or negative unit
price are excluded from the clean table and stored in
`silver_billing_rejected`.

## 3. Why can bill_id find duplicates but visit_id cannot?

**Answer:**

`bill_id` is unique for each real bill line, so repeated `bill_id`
values indicate duplicate billing records.

`visit_id` is not unique because one hospital visit can have multiple
bill lines, such as consultation, laboratory tests, scans, medicines or
room charges.

Therefore, we use `bill_id` to identify duplicate bill records, not
`visit_id`.

## 4. Why do we use TRIM before INITCAP?

**Answer:**

`TRIM()` removes extra spaces at the beginning and end of a text value.

`INITCAP()` changes the text into title case.

We use `TRIM()` first so that spaces are removed before the text is
standardized.

Example:

``` sql
INITCAP(TRIM(department))
```

## 5. Why is it OK to fill a blank total_amount with quantity × unit_price?

**Answer:**

The dataset defines `total_amount` as quantity multiplied by unit price.

If the total amount is blank, we can calculate it using those two
available values.

``` sql
COALESCE(total_amount, quantity * unit_price)
```

This fills the missing amount while keeping the billing calculation
consistent with the dataset definition.

## 6. How does the reconciliation check prove that no row was lost?

**Answer:**

Reconciliation checks whether the original Bronze records are accounted
for as clean records, rejected records or duplicates removed.

The project uses this formula:

``` text
Bronze records = Clean records + Rejected records + Duplicates removed
```

The reference counts in the project specification are:

``` text
1,010 = 968 + 22 + 20
```

We must verify the actual pipeline counts to confirm that reconciliation
passes.

## 7. Why does the dashboard read Gold tables instead of Bronze?

**Answer:**

Bronze contains raw data, and Silver contains cleaned records.

Gold contains business-ready summary tables such as monthly revenue,
department summary, branch summary and payer summary.

The dashboard reads Gold tables because they are prepared for business
reporting and visualization.

## 8. Which dashboard tool did you choose, and why?

**Answer:**

The project specification allows either Databricks AI/BI or Power BI.

Use the answer that matches the dashboard you actually built:

-   **If you used Databricks AI/BI:** I chose Databricks AI/BI because
    it can use the Gold tables directly inside Databricks to create
    dashboard visualizations.
-   **If you used Power BI:** I chose Power BI because it provides
    interactive visuals, KPI cards, charts and slicers for analyzing
    hospital billing data.

Do not claim both tools were used if you built the dashboard in only one
of them.
