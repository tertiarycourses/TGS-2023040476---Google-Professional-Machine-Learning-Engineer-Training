# Lab 05 - Custom Training, Containers, Hyperparameter Tuning

## Objectives

- Understand custom training job structure.
- Package training code for Vertex AI.
- Review container-based training.
- Configure machine type and worker settings.
- Explain hyperparameter tuning.

## Scenario

The data science team needs a custom model that AutoML cannot fully support. You will prepare the design for a custom Vertex AI training job.

## Steps

### 1. Review Training Code Structure

Create a simple folder plan:

```text
trainer/
  task.py
  model.py
  requirements.txt
  README.md
```

Document expected inputs:

```text
Training data URI
Validation data URI
Model output URI
Hyperparameters
```

### 2. Define the Training Command

Write the intended command in your notes:

```bash
python -m trainer.task \
  --train-data gs://BUCKET/train.csv \
  --validation-data gs://BUCKET/validation.csv \
  --model-dir gs://BUCKET/model-output \
  --learning-rate 0.01
```

### 3. Review Container Options

Compare:

| Option | Use When |
| --- | --- |
| Pre-built container | Standard TensorFlow, PyTorch, scikit-learn, or XGBoost training |
| Custom container | Custom dependencies, OS packages, or specialized runtime |

### 4. Configure a Custom Job

1. Open Vertex AI `Training`.
2. Review the custom training job flow.
3. Select a low-cost machine type for lab review.
4. Identify where to configure container image, command, arguments, and output directory.
5. Do not run large training jobs unless instructed.

### 5. Plan Hyperparameter Tuning

Define:

```text
Metric to optimize
Goal: maximize or minimize
Search space
Trial count
Parallel trial count
Early stopping rule
```

Example search space:

```text
learning_rate: 0.001 to 0.1
max_depth: 3 to 10
batch_size: 32, 64, 128
```

### 6. Review Logs

1. Open Cloud Logging.
2. Filter for Vertex AI training job logs if a job was run.
3. Identify where errors, package failures, and metric logs appear.

## Validation

You should have a custom training design with code structure, training command, container choice, machine type, and tuning plan.

## Checkpoint Questions

1. Why use custom training instead of AutoML?
2. What belongs in a custom container?
3. Why should machine type and accelerator choices be justified?
4. How can hyperparameter tuning create unexpected cost?

## Cleanup

Delete failed or test training jobs if instructed. Remove temporary container images only after confirming they are unused.

## Exam Focus

Custom training scenarios test packaging, runtime selection, compute choices, tuning tradeoffs, logging, and cost awareness.
