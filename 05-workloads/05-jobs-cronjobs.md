# 05-05 — Jobs & CronJobs

## What is a Job?

A **Job** runs one or more pods **to completion** and ensures they succeed. Unlike Deployments (which run forever), Jobs are for **finite tasks**:

- Database migrations
- Batch data processing
- Report generation
- One-time setup tasks

```
Job "db-migration":
  Pod 1 → runs migration script → exits 0 → Job: 1/1 Complete ✓
```

If a pod fails (non-zero exit), the Job restarts it (up to `backoffLimit` retries).

---

## Job Manifest

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  completions: 1           # Total successful pods needed
  parallelism: 1           # How many pods run at once
  backoffLimit: 4          # Max retry attempts before Job fails
  activeDeadlineSeconds: 600  # Job deadline (10 min)
  ttlSecondsAfterFinished: 300  # Auto-delete after 5 min

  template:
    spec:
      restartPolicy: OnFailure   # Never | OnFailure (NOT Always!)
      containers:
      - name: migrator
        image: my-app:1.0
        command: ["./migrate.sh", "--env=production"]
        env:
        - name: DB_HOST
          value: "postgres.default.svc.cluster.local"
```

---

## Job Patterns

### Sequential Jobs (completions > 1, parallelism = 1)

```yaml
spec:
  completions: 5      # Run 5 pods, one at a time
  parallelism: 1      # Sequential
```

### Parallel Jobs with Fixed Count

```yaml
spec:
  completions: 10     # Need 10 successes
  parallelism: 3      # Run 3 at a time
```

### Parallel Jobs with Work Queue

```yaml
spec:
  completions: null   # Run until pods succeed
  parallelism: 3      # 3 workers always running
  # Pods read from a queue and stop when queue is empty
```

---

## CronJobs

A **CronJob** creates Jobs on a **schedule** using cron syntax:

```
┌──────────── minute (0-59)
│ ┌────────── hour (0-23)
│ │ ┌──────── day of month (1-31)
│ │ │ ┌────── month (1-12)
│ │ │ │ ┌──── day of week (0-6, Sun=0)
│ │ │ │ │
* * * * *

Examples:
0 * * * *      → every hour
*/5 * * * *    → every 5 minutes
0 2 * * *      → daily at 2am
0 0 * * 0      → weekly on Sunday midnight
0 0 1 * *      → first day of each month
```

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup
spec:
  schedule: "0 2 * * *"       # Daily at 2am
  concurrencyPolicy: Forbid    # Allow | Forbid | Replace
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  startingDeadlineSeconds: 300  # If missed, skip if >5min late
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: backup-tool:latest
            command: ["/backup.sh"]
```

### Concurrency Policies

| Policy | Behavior |
|--------|---------|
| `Allow` | Multiple jobs can run concurrently (default) |
| `Forbid` | Skip new job if previous is still running |
| `Replace` | Cancel current job and start new one |

---

## Job vs CronJob vs Deployment

| Workload | Runs until | Use case |
|---------|-----------|---------|
| Deployment | Continuously | Web servers, APIs |
| Job | Completion | One-off batch task |
| CronJob | (creates Jobs on schedule) | Recurring tasks |

---

## Hands-On Practice

### Simple Job

```bash
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-job
spec:
  template:
    spec:
      restartPolicy: OnFailure
      containers:
      - name: hello
        image: busybox:1.36
        command: ['echo', 'Hello from Kubernetes Job!']
EOF

kubectl get jobs
kubectl get pods -l job-name=hello-job

# View output
kubectl logs -l job-name=hello-job

# Job is Complete
kubectl describe job hello-job

kubectl delete job hello-job
```

### Parallel Job

```bash
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: parallel-job
spec:
  completions: 6
  parallelism: 3
  template:
    spec:
      restartPolicy: OnFailure
      containers:
      - name: worker
        image: busybox:1.36
        command: ['sh', '-c', 'echo "Worker on $(hostname) processing item"; sleep 3']
EOF

kubectl get pods -l job-name=parallel-job -w &
sleep 15
kill %1

kubectl get job parallel-job
# COMPLETIONS: 6/6

kubectl delete job parallel-job
```

### CronJob

```bash
# Create a CronJob that runs every minute
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: CronJob
metadata:
  name: minutely-report
spec:
  schedule: "* * * * *"
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: reporter
            image: busybox:1.36
            command: ['sh', '-c', 'echo "Report generated at $(date)"']
EOF

# Wait a couple minutes
kubectl get cronjob minutely-report -w &
sleep 130
kill %1

# See the Jobs and Pods created
kubectl get jobs
kubectl get pods

# See logs from one run
POD=$(kubectl get pods -l job-name=$(kubectl get jobs -o name | head -1 | cut -d/ -f2) -o name | head -1)
kubectl logs $POD

# Manually trigger a CronJob immediately
kubectl create job manual-run --from=cronjob/minutely-report
kubectl logs -l job-name=manual-run

kubectl delete cronjob minutely-report
```

---

## Lab 05-05: Batch Processing with Jobs

```bash
# Simulate batch image processing (just echo commands)
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-processor
spec:
  completions: 10
  parallelism: 5
  backoffLimit: 3
  template:
    metadata:
      labels:
        job: batch-processor
    spec:
      restartPolicy: OnFailure
      containers:
      - name: processor
        image: busybox:1.36
        command:
        - sh
        - -c
        - |
          ITEM=$((RANDOM % 100))
          echo "Processing item $ITEM on $(hostname)"
          sleep 2
          # Simulate occasional failure (10% chance)
          [ $((RANDOM % 10)) -ne 0 ] && exit 0 || exit 1
EOF

kubectl get pods -l job=batch-processor -w &
sleep 30
kill %1

kubectl get job batch-processor
kubectl describe job batch-processor

kubectl delete job batch-processor
```

---

## Next Module: [Module 06 — Services & Ingress](../06-services/README.md)
