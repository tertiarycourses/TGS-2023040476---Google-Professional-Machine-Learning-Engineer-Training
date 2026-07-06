# Lab 10 - Capstone Production ML Solution and Exam Review

## Objectives

- Design an end-to-end Google Cloud ML solution.
- Select services for data, training, deployment, monitoring, and governance.
- Present tradeoffs and production risks.
- Map the design to certification skill areas.
- Complete final cleanup.

## Scenario

You are the ML engineer for a company deploying a customer churn prediction system. You must propose a production-ready design and defend your choices.

## Steps

### 1. Confirm Requirements

Write clear requirements:

```text
Prediction target
Prediction frequency
Latency requirement
Training refresh frequency
Business success metric
Model quality metric
Data sources
Privacy constraints
Budget constraints
Operational owner
```

### 2. Choose Services

Create a service map:

| Need | Service |
| --- | --- |
| Raw and curated data | Cloud Storage and BigQuery |
| Experimentation | Vertex AI Workbench |
| Managed training | Vertex AI AutoML or custom training |
| Feature management | BigQuery transformations or feature store pattern |
| Model registry | Vertex AI Model Registry |
| Online serving | Vertex AI Endpoint |
| Batch scoring | Vertex AI Batch Prediction |
| Orchestration | Vertex AI Pipelines |
| Monitoring | Vertex AI Model Monitoring, Cloud Logging, Cloud Monitoring |
| Governance | IAM, audit logs, labels, encryption, responsible AI review |

### 3. Draw the Architecture

Include:

1. Data sources.
2. Storage and analytics layer.
3. Training workflow.
4. Model registry.
5. Deployment target.
6. Monitoring and feedback loop.
7. Security boundaries.

### 4. Define Evaluation and Promotion

Document:

```text
Baseline model
Primary metric
Secondary metrics
Fairness checks
Latency target
Approval owner
Rollback trigger
Retraining trigger
```

### 5. Present the Design

In a 5-minute presentation, explain:

1. Why ML is appropriate.
2. Why each Google Cloud service was selected.
3. How the solution scales.
4. How the model is monitored.
5. How risks are controlled.
6. How the design can be improved later.

### 6. Exam Domain Review

Map your design:

| Skill Area | Capstone Evidence |
| --- | --- |
| Architect low-code AI solutions | AutoML and managed services selection |
| Collaborate within and across teams | Requirements, owners, approval gates |
| Scale prototypes into models | Workbench to training jobs and registry |
| Serve and scale models | Endpoints, batch prediction, traffic split |
| Automate ML pipelines | Vertex AI Pipelines and CI/CD plan |
| Monitor AI solutions | Drift, skew, errors, latency, cost alerts |

### 7. Final Cleanup

1. Stop or delete Workbench instances.
2. Undeploy models from endpoints.
3. Delete endpoints not needed after class.
4. Delete temporary buckets and BigQuery tables.
5. Delete pipeline runs and artifacts if instructed.
6. Remove test IAM bindings and service accounts.
7. Check billing reports.

## Checkpoint Questions

1. Which service choice in your design has the biggest tradeoff?
2. What would you monitor first after launch?
3. What is your rollback strategy?
4. What data issue would most likely break this model?
5. How would you explain the solution to a non-technical stakeholder?

## Exam Focus

The certification rewards practical judgment. Choose managed services when they meet requirements, design for reliable operations, protect data, monitor the model after deployment, and make tradeoffs explicit.
