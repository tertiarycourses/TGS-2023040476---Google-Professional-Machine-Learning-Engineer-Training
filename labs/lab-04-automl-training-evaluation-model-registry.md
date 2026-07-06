# Lab 04 - AutoML Training, Evaluation, Model Registry

## Objectives

- Create a Vertex AI dataset.
- Train an AutoML model.
- Review evaluation metrics.
- Register a model.
- Decide whether AutoML is appropriate for a scenario.

## Scenario

The business team wants a fast proof of concept. You will use Vertex AI AutoML to train a managed model and compare its results with the baseline.

## Steps

### 1. Create a Vertex AI Dataset

1. Open `Vertex AI`.
2. Go to `Datasets`.
3. Create a tabular dataset named `pmle-lab-churn`.
4. Import from BigQuery or Cloud Storage.
5. Confirm the target column.

### 2. Start AutoML Training

1. Select the dataset.
2. Choose `Train new model`.
3. Select AutoML for tabular data.
4. Choose classification or regression based on your target.
5. Set a small training budget suitable for the lab.
6. Start training.

### 3. Review Training Configuration

Document:

```text
Target column
Optimization objective
Training budget
Data split strategy
Excluded columns
Region
```

### 4. Review Evaluation Metrics

1. Open the trained model.
2. Review precision, recall, ROC AUC, confusion matrix, and feature importance where available.
3. Compare results with the baseline model.
4. Identify whether the improvement is meaningful for the business goal.

### 5. Register the Model

1. Confirm the model appears in the Vertex AI model registry.
2. Add a description with dataset version and training notes.
3. Record the model name and version.

### 6. Decide AutoML Fit

In your notes, write when AutoML is a good fit:

- Fast proof of concept.
- Standard tabular, image, text, or forecasting problem.
- Limited custom algorithm requirements.
- Need managed training and evaluation.

Also write when custom training is better:

- Custom architecture.
- Complex preprocessing.
- Specialized training loop.
- Custom explainability or compliance requirements.

## Validation

You should have an AutoML model, evaluation results, and a decision note comparing AutoML against the baseline.

## Checkpoint Questions

1. What problem types can AutoML help with?
2. Why should columns be excluded before training?
3. Why is ROC AUC not always enough?
4. When would custom training be more appropriate?

## Cleanup

Keep the model for Lab 07 if you will deploy it. Delete duplicate failed training jobs if instructed.

## Exam Focus

AutoML questions test service selection, evaluation interpretation, training constraints, and when managed training is preferable.
