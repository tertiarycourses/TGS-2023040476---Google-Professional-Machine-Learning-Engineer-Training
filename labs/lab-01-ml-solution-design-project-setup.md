# Lab 01 - ML Solution Design, Project Setup, Governance

## Objectives

- Translate a business problem into an ML problem.
- Define business metrics and ML metrics.
- Prepare a Google Cloud project for ML work.
- Configure budget, labels, APIs, and service accounts.
- Identify governance and privacy requirements.

## Scenario

A business team wants to predict customer churn. You must decide whether machine learning is appropriate and prepare a controlled Google Cloud environment for experimentation.

## Steps

### 1. Write the ML Problem Statement

1. Describe the business decision the model will support.
2. Identify the prediction target.
3. Identify who will use the prediction.
4. Define the cost of false positives and false negatives.
5. Record a first version of the problem statement.

### 2. Define Success Metrics

Create a table in your notes:

| Metric Type | Example |
| --- | --- |
| Business metric | Reduce churn by 5 percent |
| Model metric | Improve recall for high-risk customers |
| Operational metric | Prediction latency under 300 ms |
| Governance metric | No restricted data in training set |

### 3. Prepare the Project

1. Open the Google Cloud Console.
2. Select the instructor-provided project.
3. Add labels:

```text
course=pmle
environment=lab
owner=<your-name>
```

4. Create or confirm a budget alert.

### 4. Enable APIs

In Cloud Shell, run:

```bash
gcloud services enable aiplatform.googleapis.com
gcloud services enable bigquery.googleapis.com
gcloud services enable storage.googleapis.com
gcloud services enable logging.googleapis.com
gcloud services enable monitoring.googleapis.com
```

### 5. Create a Service Account

1. Search for `Service Accounts`.
2. Create `pmle-lab-sa`.
3. Add a short description.
4. Grant only the roles required for lab work, such as Vertex AI User and BigQuery Data Viewer when instructed.
5. Do not create a JSON key unless your instructor specifically requires it.

### 6. Identify Risks

Document risks in four groups:

1. Data privacy.
2. Model bias.
3. Operational reliability.
4. Cost and quota.

## Validation

Run:

```bash
gcloud config get-value project
gcloud services list --enabled --filter="aiplatform OR bigquery"
gcloud iam service-accounts list
```

Confirm that the project, APIs, and service account are visible.

## Checkpoint Questions

1. What makes a business problem suitable for ML?
2. Why should business metrics and model metrics both be defined?
3. Why should service account keys be avoided?
4. What governance requirements must be known before training?

## Cleanup

Keep the project setup for later labs. Remove any accidental service account keys.

## Exam Focus

Expect scenarios that ask whether to use ML, how to define success, and how to prepare a secure and cost-aware ML environment.
