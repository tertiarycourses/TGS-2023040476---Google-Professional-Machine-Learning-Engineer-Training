# Lab 08 - Pipelines, CI/CD, MLOps Orchestration

## Objectives

- Understand Vertex AI Pipelines.
- Break an ML workflow into repeatable components.
- Identify pipeline inputs, outputs, and artifacts.
- Design CI/CD for ML code.
- Plan model promotion and rollback.

## Scenario

The prototype works, but the team needs repeatable training, evaluation, registration, and deployment. You will design an MLOps workflow.

## Steps

### 1. Draw the ML Pipeline

Create a diagram with these stages:

```text
Data extraction
Data validation
Feature transformation
Training
Evaluation
Model registration
Deployment approval
Endpoint deployment
Monitoring
```

### 2. Define Pipeline Components

For each component, document:

```text
Input artifacts
Output artifacts
Container image or runtime
Parameters
Failure behavior
Owner
```

### 3. Review Vertex AI Pipelines

1. Open Vertex AI `Pipelines`.
2. Review the interface for pipeline runs.
3. Identify where parameters, artifacts, lineage, and run status appear.
4. If an instructor provides a sample pipeline, run it with a small dataset.

### 4. Plan Evaluation Gates

Define promotion rules:

```text
Model must beat baseline metric
No unacceptable fairness regression
Prediction latency within target
Model artifact registered with metadata
Human approval required for production
```

### 5. Design CI/CD for ML

Create a simple flow:

```text
Code commit
Unit tests
Container build
Pipeline compile
Pipeline run in dev
Evaluation gate
Model registration
Deployment to staging
Manual approval
Deployment to production
```

### 6. Plan Rollback

Document:

1. Previous model version.
2. Endpoint traffic split.
3. Model artifact location.
4. Monitoring signal that triggers rollback.
5. Approval owner.

## Validation

You should have a pipeline diagram, component inventory, evaluation gates, CI/CD flow, and rollback plan.

## Checkpoint Questions

1. Why are pipelines better than manual notebook execution?
2. What is the difference between CI/CD for application code and ML systems?
3. Why should evaluation gates be automated?
4. What artifacts are needed for rollback?

## Cleanup

Delete sample pipeline runs, temporary artifacts, and container images only if they are no longer needed.

## Exam Focus

MLOps questions focus on reproducibility, automation, artifacts, model promotion, pipeline orchestration, and rollback.
