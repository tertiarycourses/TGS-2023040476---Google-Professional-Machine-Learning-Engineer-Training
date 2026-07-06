# Lab 03 - Vertex AI Workbench, Experiment Baseline

## Objectives

- Create or open a Vertex AI Workbench environment.
- Connect to BigQuery data.
- Explore a dataset in a notebook.
- Train a simple baseline model.
- Record experiment assumptions and results.

## Scenario

Before using managed training, you need a simple baseline model. The baseline helps you decide whether later models are actually better.

## Steps

### 1. Open Vertex AI Workbench

1. Search for `Vertex AI`.
2. Open `Workbench`.
3. Create a small managed notebook or open an instructor-provided instance.
4. Use a low-cost machine type.
5. Stop the notebook when not in use.

### 2. Create a Notebook

1. Open JupyterLab.
2. Create a Python notebook named `pmle-baseline.ipynb`.
3. Add a markdown cell with the problem statement and metrics.

### 3. Load Data

Use BigQuery client libraries or export a small sample from BigQuery. In the notebook, document:

```text
Source table
Row count
Feature columns
Target column
Train/test split method
```

### 4. Build a Baseline

1. Split the data into training and test sets.
2. Train a simple baseline such as logistic regression or a decision tree.
3. Evaluate with metrics such as accuracy, precision, recall, F1, and ROC AUC.
4. Record the confusion matrix.

### 5. Interpret Results

1. Identify whether the model meets the business requirement.
2. Compare false positives and false negatives.
3. Identify features that may need cleaning or transformation.
4. Document assumptions and limitations.

### 6. Save Artifacts

1. Save the notebook.
2. Export key metrics into your notes.
3. Upload any required artifacts to the lab bucket.

## Validation

You should have:

- A running or stopped Workbench instance.
- A notebook with a baseline experiment.
- Documented metrics and limitations.

## Checkpoint Questions

1. Why do teams build baseline models?
2. Why can a notebook be risky as the only production artifact?
3. Which metric matters most for your scenario and why?
4. How would you make the experiment reproducible?

## Cleanup

Stop the Workbench instance when finished. Delete it only if your instructor confirms it will not be reused.

## Exam Focus

Expect questions about experimentation, metric selection, reproducibility, and the transition from notebook exploration to production training.
