# Tools Guide

## Required Tools

| Tool | Purpose |
| --- | --- |
| Google Cloud Console | Browser-based management for Google Cloud resources. |
| Cloud Shell | Browser-based terminal with Google Cloud CLI preinstalled. |
| Google Cloud CLI | Command-line resource management. |
| Cloud Storage | Object storage for datasets, model artifacts, and pipeline outputs. |
| BigQuery | SQL analytics, data profiling, and ML-ready datasets. |
| Vertex AI | Managed ML platform for training, evaluation, deployment, pipelines, and monitoring. |
| Cloud Logging | Logs for jobs, endpoints, pipelines, and troubleshooting. |
| Cloud Monitoring | Operational metrics, dashboards, and alerts. |

## Optional Tools

| Tool | Purpose |
| --- | --- |
| diagrams.net | ML architecture and pipeline diagrams. |
| GitHub | Version control for scripts, notebooks, and pipeline code. |
| VS Code | Editing notebooks, Python scripts, and pipeline definitions. |

## Recommended Naming Convention

Use a consistent prefix:

```text
pmle-lab-<number>-<resource>
```

Examples:

```text
pmle-lab-01-sa
pmle-lab-04-automl
pmle-lab-07-endpoint
```

## Cleanup Checklist

At the end of each lab, check for:

- Running Vertex AI Workbench instances.
- Active Vertex AI endpoints.
- Deployed models on endpoints.
- Custom training jobs and pipeline runs.
- Temporary Cloud Storage buckets and objects.
- BigQuery tables created only for lab work.
- Artifact Registry repositories.
- Service accounts and IAM bindings created only for labs.
