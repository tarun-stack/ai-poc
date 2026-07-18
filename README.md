# ai-poc — Spark jobs

SparkApplication definitions deployed to the `spark-jobs` namespace.

This repo is wired into the self-healing pipeline:

- The **healing agent** watches SparkApplications; on failure it fetches the
  driver logs and diagnoses the root cause with an LLM.
- For `config_change` / `code_fix` diagnoses it hands off to the **remediation
  agent**, which clones this repo, applies a minimal fix, and opens a PR.
- A human reviews and merges the PR; CI then redeploys.

## Jobs

| File | Description |
|---|---|
| [`spark-jobs/test-failing-job.yaml`](spark-jobs/test-failing-job.yaml) | Example SparkApplication (SparkPi). |

## Running a job manually

```bash
kubectl apply -f spark-jobs/test-failing-job.yaml
kubectl get sparkapplications -n spark-jobs -w
```
