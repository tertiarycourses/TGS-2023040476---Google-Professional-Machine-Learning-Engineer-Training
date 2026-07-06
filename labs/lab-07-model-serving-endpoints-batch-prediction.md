# Lab 07 - Model Serving, Endpoints, Batch Prediction

## Objectives

- Deploy a model to a Vertex AI endpoint.
- Test online prediction.
- Compare online and batch prediction.
- Review scaling, machine type, and traffic split settings.
- Undeploy models to control cost.

## Scenario

The business wants predictions available to an application and also a nightly batch scoring job. You must choose the right serving patterns.

## Steps

### 1. Select a Registered Model

1. Open Vertex AI `Model Registry`.
2. Select the model trained in Lab 04 or provided by your instructor.
3. Review model metadata and evaluation results.

### 2. Create an Endpoint

1. Click `Deploy to endpoint`.
2. Create an endpoint named `pmle-lab-endpoint`.
3. Choose a low-cost machine type for the lab.
4. Set minimum replica count to the smallest practical value.
5. Deploy the model.

### 3. Test Online Prediction

1. Prepare a sample prediction request.
2. Use the Console or CLI to send a prediction.
3. Record the response.
4. Confirm the prediction format matches application expectations.

### 4. Review Traffic Splitting

1. Open endpoint details.
2. Review deployed model traffic percentage.
3. Discuss how traffic split supports canary testing and rollback.
4. Identify what metrics should be monitored during rollout.

### 5. Run or Design Batch Prediction

1. Open `Batch predictions`.
2. Select the model.
3. Choose input data from BigQuery or Cloud Storage.
4. Choose an output location.
5. If running the job, use a small dataset.
6. Compare batch prediction with online prediction.

### 6. Document Serving Decision

Create a table:

| Requirement | Best Pattern |
| --- | --- |
| Real-time application response | Online endpoint |
| Nightly scoring for all customers | Batch prediction |
| Low traffic prototype | Serverless or smallest endpoint option |
| Strict latency SLA | Online endpoint with scaling plan |

## Validation

You should have endpoint settings, a sample prediction result, and a serving pattern decision table.

## Checkpoint Questions

1. What is the difference between a model and an endpoint?
2. Why do deployed models continue to cost money?
3. When is batch prediction better than online prediction?
4. How does traffic splitting reduce deployment risk?

## Cleanup

1. Undeploy the model from the endpoint.
2. Delete the endpoint if it is no longer needed.
3. Delete batch prediction output files if they are temporary.

## Exam Focus

Serving questions test deployment pattern selection, cost awareness, scaling, endpoint management, and rollback strategy.
