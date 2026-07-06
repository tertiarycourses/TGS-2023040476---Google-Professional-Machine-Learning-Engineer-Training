# Lab 02 - Data Ingestion, BigQuery, Cloud Storage, Profiling

## Objectives

- Create a Cloud Storage bucket for datasets.
- Create a BigQuery dataset and table.
- Profile data quality with SQL.
- Identify missing values, imbalance, leakage, and privacy risks.
- Prepare a dataset readiness checklist.

## Scenario

The churn project team provides a CSV export. You must stage the data, inspect its quality, and decide whether it is ready for model training.

## Steps

### 1. Create a Storage Bucket

1. Search for `Cloud Storage`.
2. Create a bucket named with a unique suffix, such as `pmle-lab-data-<unique>`.
3. Select a region close to the training region.
4. Enable uniform bucket-level access.
5. Upload a small CSV training file supplied by the instructor.

### 2. Create a BigQuery Dataset

1. Search for `BigQuery`.
2. Create a dataset named `pmle_lab`.
3. Select the same region used for the bucket if possible.
4. Create a table from the uploaded CSV.
5. Let BigQuery auto-detect schema for the lab, then review the detected types.

### 3. Profile the Data

Run SQL queries like:

```sql
SELECT COUNT(*) AS row_count
FROM `PROJECT_ID.pmle_lab.churn_raw`;
```

```sql
SELECT
  COUNTIF(target = 1) AS positive_count,
  COUNTIF(target = 0) AS negative_count
FROM `PROJECT_ID.pmle_lab.churn_raw`;
```

```sql
SELECT
  COUNTIF(customer_id IS NULL) AS missing_customer_id,
  COUNTIF(target IS NULL) AS missing_target
FROM `PROJECT_ID.pmle_lab.churn_raw`;
```

### 4. Check for Leakage

1. List columns that would not be known at prediction time.
2. Mark post-outcome fields as leakage risks.
3. Remove or flag those columns before training.

### 5. Check Privacy and Governance

1. Identify direct identifiers such as name, email, phone, or national ID.
2. Decide whether each field should be removed, masked, or transformed.
3. Record the data owner and retention requirement.

### 6. Create a Readiness Checklist

Document:

```text
Target column defined
Prediction time defined
Training rows sufficient
Missing values reviewed
Class imbalance reviewed
Sensitive data reviewed
Leakage columns removed
Evaluation split strategy selected
```

## Validation

Confirm that the BigQuery table exists, row count is known, and at least three data quality risks are documented.

## Checkpoint Questions

1. Why is prediction time important for leakage detection?
2. Why can class imbalance make accuracy misleading?
3. When should data be transformed before training?
4. Why should region choices be consistent across data and ML services?

## Cleanup

Keep the bucket and BigQuery dataset for later labs. Delete only accidental duplicate uploads or test tables.

## Exam Focus

Data preparation scenarios test whether you can identify data quality problems, leakage, privacy risk, and appropriate data storage services.
