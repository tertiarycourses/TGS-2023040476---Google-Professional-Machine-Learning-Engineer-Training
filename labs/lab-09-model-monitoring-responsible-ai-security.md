# Lab 09 - Model Monitoring, Responsible AI, Security

## Objectives

- Design model monitoring for production.
- Identify drift, skew, and quality signals.
- Apply responsible AI review practices.
- Review IAM, service accounts, and data access.
- Plan incident response for ML systems.

## Scenario

Your model is deployed, but production behavior may change over time. You must define monitoring and governance controls.

## Steps

### 1. Define Monitoring Signals

Document signals for:

```text
Prediction volume
Prediction latency
Endpoint error rate
Feature drift
Training-serving skew
Prediction distribution drift
Model quality feedback
Cost and quota usage
```

### 2. Review Vertex AI Model Monitoring

1. Open Vertex AI.
2. Review model monitoring options for deployed models.
3. Identify baseline data requirements.
4. Identify alert configuration options.
5. Discuss what monitoring cannot detect without ground truth labels.

### 3. Create an Operations Dashboard Plan

Include:

| Panel | Purpose |
| --- | --- |
| Endpoint latency | Detect serving performance issues |
| Error rate | Detect failed predictions |
| Prediction volume | Detect traffic changes |
| Feature drift | Detect input changes |
| Cost trend | Detect runaway usage |

### 4. Responsible AI Review

Answer:

1. Who may be harmed by incorrect predictions?
2. Are protected or sensitive attributes used?
3. Is the training data representative?
4. Can users appeal or override decisions?
5. Is model behavior explainable enough for the use case?

### 5. Security Review

1. Review IAM roles assigned to users and service accounts.
2. Confirm least privilege for training and serving.
3. Check whether data buckets are public.
4. Confirm secrets are not stored in notebooks or code.
5. Review whether encryption, audit logs, and retention requirements are met.

### 6. Incident Response Plan

Create a response checklist:

```text
Identify symptom
Check recent model or data changes
Compare current metrics with baseline
Reduce traffic or roll back model
Notify owner
Document root cause
Schedule retraining or data fix
```

## Validation

You should have a monitoring plan, responsible AI checklist, security review, and incident response plan.

## Checkpoint Questions

1. What is the difference between drift and skew?
2. Why is ground truth important for model quality monitoring?
3. What makes an ML system different from a normal software service?
4. Why is responsible AI review part of production readiness?

## Cleanup

Remove temporary alert policies, test monitoring jobs, and dashboards created only for the lab.

## Exam Focus

Monitoring and governance scenarios test whether you can keep ML systems reliable, secure, fair, explainable, and maintainable after deployment.
