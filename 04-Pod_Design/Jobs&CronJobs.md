
# Kubernetes Jobs and CronJobs

## 1. Jobs in Kubernetes

- A **Job** creates Pods to execute a task and ensures that the task completes successfully.
- Once the task completes, the Pod enters the `Completed` state.
- If a Pod fails, Kubernetes can create another Pod to retry the task.
- Used for database backups, batch processing, migrations, etc.

### Job Architecture

```text
Job
 └── Pod
      └── Container
           └── Executes Task
                └── Completed
```

### Example: Create a Job

**job.yaml**

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: demo-job
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 3
  template:
    spec:
      containers:
        - name: worker
          image: busybox
          command: ["sh", "-c", "echo Hello Kubernetes"]
      restartPolicy: Never
```

**Create Job:**

```bash
kubectl apply -f job.yaml
```

**Check Job:**

```bash
kubectl get jobs
```

Expected Output:

```text
NAME       COMPLETIONS   DURATION
demo-job   1/1           3s
```

**Check Pod:**

```bash
kubectl get pods
```

Expected Output:

```text
NAME             READY   STATUS      RESTARTS
demo-job-xxxxx   0/1     Completed   0
```

**Check Logs:**

```bash
kubectl logs job/demo-job
```

Output:

```text
Hello Kubernetes
```

### Important Job Fields

| Field | Description |
|---|---|
| `completions` | Number of successful executions required |
| `parallelism` | Maximum number of Pods running simultaneously |
| `backoffLimit` | Maximum retry attempts after failures |
| `activeDeadlineSeconds` | Maximum time allowed for the Job |
| `restartPolicy` | Must be `Never` or `OnFailure` |

### Job with Multiple Completions

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: multi-job
spec:
  completions: 5
  parallelism: 2
  template:
    spec:
      containers:
        - name: worker
          image: busybox
          command: ["sh", "-c", "echo Task completed; sleep 5"]
      restartPolicy: Never
```

- `completions: 5` → Five successful executions required.
- `parallelism: 2` → Maximum two Pods execute simultaneously.

---

## 2. CronJobs in Kubernetes

- A **CronJob** creates Jobs automatically according to a predefined schedule.
- Uses standard cron expression syntax.
- Used for automated backups, database cleanup, report generation, etc.

### CronJob Architecture

```text
CronJob
   |
   v
  Job
   |
   v
  Pod
   |
   v
Execute Task
   |
   v
Completed
```

### Cron Syntax

```text
* * * * *
│ │ │ │ │
│ │ │ │ └── Day of Week (0-6)
│ │ │ └──── Month (1-12)
│ │ └────── Day of Month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

### Important Cron Expressions

| Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour |
| `0 9 * * *` | Every day at 9 AM |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 0 1 * *` | First day of every month |

### Example: Create a CronJob

**cronjob.yaml**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: demo-cron
spec:
  schedule: "*/5 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: worker
              image: busybox
              command: ["sh", "-c", "echo Hello from CronJob"]
          restartPolicy: OnFailure
```

**Create CronJob:**

```bash
kubectl apply -f cronjob.yaml
```

**Check CronJobs:**

```bash
kubectl get cronjobs
```

Expected Output:

```text
NAME        SCHEDULE      SUSPEND   ACTIVE
demo-cron   */5 * * * *   False     0
```

**Check Created Jobs:**

```bash
kubectl get jobs
```

**Check Job Logs:**

```bash
kubectl logs job/JOB_NAME
```

Output:

```text
Hello from CronJob
```

### Important CronJob Fields

| Field | Description |
|---|---|
| `schedule` | Defines execution schedule |
| `jobTemplate` | Defines the Job configuration |
| `suspend` | Pauses future scheduled executions |
| `concurrencyPolicy` | Controls overlapping Jobs |
| `successfulJobsHistoryLimit` | Number of successful Jobs to retain |
| `failedJobsHistoryLimit` | Number of failed Jobs to retain |

### Concurrency Policies

| Policy | Description |
|---|---|
| `Allow` | Allows multiple Jobs simultaneously (default) |
| `Forbid` | Skips new execution if the previous Job is still running |
| `Replace` | Replaces the currently running Job with a new one |

---

## 3. Important kubectl Commands

### Jobs

```bash
kubectl get jobs
kubectl describe job JOB_NAME
kubectl logs job/JOB_NAME
kubectl delete job JOB_NAME
```

### CronJobs

```bash
kubectl get cronjobs
kubectl describe cronjob CRONJOB_NAME
kubectl delete cronjob CRONJOB_NAME
```

### Manually Trigger a CronJob

```bash
kubectl create job manual-job --from=cronjob/demo-cron
```

Creates a Job immediately without waiting for the scheduled time.

### Suspend a CronJob

```bash
kubectl patch cronjob demo-cron -p '{"spec":{"suspend":true}}'
```

### Resume a CronJob

```bash
kubectl patch cronjob demo-cron -p '{"spec":{"suspend":false}}'
```

---

## 4. Difference Between Job, CronJob and Deployment

| Feature | Job | CronJob | Deployment |
|---|---|---|---|
| Purpose | One-time task | Scheduled task | Long-running application |
| Execution | Finite | Repeated | Continuous |
| Creates Pods | Yes | Through Jobs | Yes |
| Completion | Stops after success | Each Job completes | Keeps Pods running |
| Example | Database migration | Daily backup | Nginx application |

---

## 5. Quick Revision

- **Job:** Executes a task and ensures successful completion.
- **CronJob:** Creates Jobs based on a schedule.
- **completions:** Number of successful executions required.
- **parallelism:** Maximum concurrent Pods.
- **backoffLimit:** Controls retries after failures.
- **schedule:** Defines CronJob execution time.
- **concurrencyPolicy:** Controls overlapping Job executions.

### Important Commands

```bash
# Jobs
kubectl get jobs
kubectl describe job demo-job
kubectl logs job/demo-job
kubectl delete job demo-job

# CronJobs
kubectl get cronjobs
kubectl describe cronjob demo-cron
kubectl create job manual-job --from=cronjob/demo-cron
kubectl delete cronjob demo-cron
```

### Interview Point

**Job = Execute a task.**

**CronJob = Execute a task on a schedule.**

**Deployment = Keep an application running continuously.**
