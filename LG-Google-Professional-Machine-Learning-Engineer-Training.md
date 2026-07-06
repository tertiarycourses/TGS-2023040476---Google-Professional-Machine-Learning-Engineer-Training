# Learner Guide - Google Professional Machine Learning Engineer Training

## Course Information

| Item | Details |
| --- | --- |
| Course Code | TGS-2023040476 |
| Course Title | Google Professional Machine Learning Engineer Training |
| Duration | 4 days / 32 hours |
| Level | Intermediate |
| Registration | https://www.tertiarycourses.com.sg/wsq-google-professional-machine-learning-engineer-training.html |
| Certification Reference | https://www.skills.google/paths/17 |

## Course Goal

This course prepares learners to design, build, deploy, operate, and govern machine learning systems on Google Cloud. The labs focus on practical ML engineering work: translating business requirements into ML designs, preparing data, training models, evaluating results, deploying predictions, automating pipelines, monitoring behavior, and applying responsible AI and security practices.

## Prerequisites

- Working knowledge of Python.
- Basic understanding of supervised machine learning.
- Familiarity with SQL and tabular datasets.
- Basic Google Cloud navigation skills.
- Access to a Google Cloud training project with billing controls enabled.

## Learning Outcomes

By the end of the course, learners should be able to:

- Translate business problems into ML use cases and measurable success criteria.
- Prepare data using Cloud Storage and BigQuery.
- Use Vertex AI Workbench for exploration and experimentation.
- Train models with AutoML and custom training jobs.
- Evaluate model quality using appropriate metrics and validation methods.
- Register, deploy, and test models with Vertex AI endpoints and batch prediction.
- Design feature engineering workflows while avoiding data leakage.
- Build and reason about MLOps pipelines and CI/CD practices.
- Monitor model performance, prediction drift, and operational health.
- Apply responsible AI, IAM, service account, and data governance practices.

## Recommended 4-Day Flow

### Day 1 - ML Design and Data Foundations

1. Course briefing and certification overview.
2. Lab 01: ML Solution Design, Project Setup, Governance.
3. Lab 02: Data Ingestion, BigQuery, Cloud Storage, Profiling.
4. Lab 03: Vertex AI Workbench, Experiment Baseline.
5. Review: business metrics, ML metrics, data readiness, and cost controls.

### Day 2 - Training and Evaluation

1. Recap of ML workflow and experiment tracking.
2. Lab 04: AutoML Training, Evaluation, Model Registry.
3. Lab 05: Custom Training, Containers, Hyperparameter Tuning.
4. Lab 06: Feature Engineering, Feature Store Concepts, Data Leakage.
5. Review: model selection, reproducibility, and evaluation tradeoffs.

### Day 3 - Deployment and MLOps

1. Deployment patterns and serving requirements.
2. Lab 07: Model Serving, Endpoints, Batch Prediction.
3. Lab 08: Pipelines, CI/CD, MLOps Orchestration.
4. Troubleshooting clinic: failed jobs, bad metrics, and serving issues.
5. Review: managed services versus custom build decisions.

### Day 4 - Monitoring, Governance, and Exam Readiness

1. Model monitoring and responsible AI discussion.
2. Lab 09: Model Monitoring, Responsible AI, Security.
3. Lab 10: Capstone Production ML Solution and Exam Review.
4. Final cleanup and exam readiness checklist.
5. Learner reflection and next-step plan.

## Lab Environment Setup

### Step 1 - Confirm Project and Billing

1. Open https://console.cloud.google.com/.
2. Select the instructor-provided project or create a training project.
3. Confirm that billing is enabled.
4. Create a budget alert before running training jobs.
5. Record the project ID, region, and billing account name in your notes.

### Step 2 - Configure Cloud Shell

1. Open Cloud Shell.
2. Confirm the active account:

```bash
gcloud auth list
```

3. Set the active project:

```bash
gcloud config set project PROJECT_ID
```

4. Set a default region:

```bash
gcloud config set ai/region asia-southeast1
gcloud config set compute/region asia-southeast1
```

### Step 3 - Enable APIs

Enable the services used in the labs:

```bash
gcloud services enable aiplatform.googleapis.com
gcloud services enable bigquery.googleapis.com
gcloud services enable storage.googleapis.com
gcloud services enable cloudbuild.googleapis.com
gcloud services enable artifactregistry.googleapis.com
gcloud services enable logging.googleapis.com
gcloud services enable monitoring.googleapis.com
```

### Step 4 - Create a Lab Workspace

1. Create a Cloud Storage bucket for training artifacts.
2. Create a BigQuery dataset for lab tables.
3. Create a folder in Cloud Shell for notebooks and scripts.
4. Use consistent names such as:

```text
pmle-lab-bucket-<unique-suffix>
pmle_lab_dataset
pmle-lab-sa
```

## Lab Completion Standard

For each lab, learners should complete:

1. Scenario interpretation.
2. Guided implementation steps.
3. Validation checks.
4. Reflection questions.
5. Cost and cleanup review.
6. One exam-style takeaway.

## Cost and Safety Guidelines

- Use small datasets for lab work.
- Stop or delete Vertex AI Workbench instances when not in use.
- Undeploy models from endpoints after testing.
- Delete endpoints, custom jobs, pipelines, and temporary buckets when finished.
- Avoid GPU jobs unless explicitly instructed.
- Do not commit secrets, service account keys, or personal data.
- Prefer service accounts with least privilege.

## Assessment Activities

Learners should demonstrate the ability to:

- Explain the full ML lifecycle from business requirement to monitoring.
- Select the right Google Cloud ML service for a scenario.
- Prepare and validate training data.
- Train, evaluate, deploy, and test a model.
- Identify operational and ethical risks.
- Produce a production handover checklist for an ML solution.

## Final Exam Readiness Checklist

Before attempting the certification exam, confirm that you can:

- Identify when ML is appropriate and define success metrics.
- Choose between AutoML, custom training, pre-trained APIs, and generative AI options.
- Prepare and split data while avoiding leakage and bias.
- Use Vertex AI for experiments, training, model registry, endpoints, and pipelines.
- Compare online prediction, batch prediction, and embedded inference patterns.
- Design monitoring for model drift, skew, latency, errors, and cost.
- Explain security, privacy, IAM, service accounts, encryption, and governance requirements.
- Recommend operational practices for retraining, rollback, and incident response.
