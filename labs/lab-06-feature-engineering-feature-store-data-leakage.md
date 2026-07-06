# Lab 06 - Feature Engineering, Feature Store Concepts, Data Leakage

## Objectives

- Design useful and reliable model features.
- Identify leakage and training-serving skew.
- Understand feature store concepts.
- Create a feature quality checklist.
- Plan reproducible transformations.

## Scenario

Your baseline and AutoML models show unstable results. You must improve feature design and reduce the risk of data leakage.

## Steps

### 1. Classify Features

Create a feature inventory:

| Feature | Type | Available at Prediction Time | Risk |
| --- | --- | --- | --- |
| tenure_days | Numeric | Yes | Low |
| cancellation_date | Date | No | Leakage |
| support_ticket_count_30d | Numeric | Yes | Medium |

### 2. Remove Leakage Features

1. Identify fields created after the target event.
2. Remove future-looking aggregates.
3. Remove direct proxies for the target.
4. Record why each excluded feature was removed.

### 3. Design Transformations

Plan transformations such as:

```text
Missing value handling
Categorical encoding
Numeric scaling
Date interval features
Text cleanup
Outlier handling
```

### 4. Check Training-Serving Skew

For each feature, answer:

1. How is it computed during training?
2. How will it be computed during prediction?
3. Is the same code or logic reused?
4. Is the value fresh enough for the use case?

### 5. Review Feature Store Concepts

Document:

```text
Entity
Feature
Feature view
Online serving
Offline training
Point-in-time correctness
```

Discuss when a feature store is helpful:

- Features reused across models.
- Need consistent online and offline values.
- Need feature lineage and governance.
- Need low-latency feature serving.

### 6. Create a Feature Quality Checklist

Include:

```text
Available at prediction time
No target leakage
Stable definition
Known owner
Tested for missing values
Tested for drift
Compliant with privacy requirements
Reusable transformation code
```

## Validation

You should have a feature inventory, leakage exclusions, transformation plan, and training-serving skew notes.

## Checkpoint Questions

1. What is target leakage?
2. Why does training-serving skew reduce model reliability?
3. When is a feature store worth the extra operational work?
4. Why should transformations be versioned?

## Cleanup

No Google Cloud cleanup is required unless you created temporary tables or files.

## Exam Focus

Feature engineering questions often focus on data leakage, point-in-time correctness, reusable transformations, and serving consistency.
