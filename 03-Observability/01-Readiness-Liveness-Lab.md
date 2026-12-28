# Kubernetes Liveness Probe – Container Failure and Automatic Restart

## 1. Introduction

A Kubernetes Liveness Probe checks whether an application container is still running properly.

If an application becomes unresponsive or gets stuck, the Liveness Probe detects the failure and Kubernetes automatically restarts the container.

In this practical, we intentionally freeze an application to observe how the Liveness Probe detects the failure and recovers the container.

## 2. Practical Implementation

### Step 1: Freeze the Application

Execute the following script:

```bash
./freeze-app.sh
```

- The script freezes the application running in one of the Pods.
- The service randomly selects which Pod gets frozen.
- It prints the name of the affected Pod.

### Step 2: Test Application Requests

Execute:

```bash
./curl-test.sh
```

This script sends requests to the application and displays whether they succeed or fail.

### Step 3: Monitor Pod Status

Execute:

```bash
kubectl get pods -w
```

- The `-w` flag continuously watches Pod status changes.
- Press `Ctrl + C` to stop monitoring.

## 3. What Happens After Freezing the Application?

### 1. Liveness Probe Detects Failure

- The Liveness Probe checks the `/live` endpoint every 1 second.
- The frozen application fails the health check.
- After 3 consecutive failures, Kubernetes considers the container unhealthy.
- The Pod events show messages similar to:

```text
Liveness probe failed: HTTP probe failed with statuscode: 500

Container simple-webapp failed liveness probe,
will be restarted
```

### 2. Kubernetes Terminates the Container

- Kubernetes attempts to stop the unhealthy container.
- The application ignores the termination signal.
- Kubernetes waits for the termination grace period.
- The default termination grace period is 30 seconds.
- After the grace period expires, Kubernetes forcefully terminates the container.

### 3. Readiness Probe Removes the Pod from Service Traffic

- The Readiness Probe detects that the application is not ready.
- Kubernetes removes the affected Pod from Service endpoints.
- Until the readiness check detects the failure, some requests may still reach the frozen Pod.
- As a result, `curl-test.sh` may display `Failed` for some requests.

### 4. Container Restarts Automatically

- Approximately 30–40 seconds after freezing, the container restarts.
- The `RESTARTS` count increases by 1.
- The Pod itself is not deleted; only its container is restarted.
- During application startup, the Pod temporarily shows `0/1`.
- The application takes approximately 80 seconds to warm up.
- During this period, traffic is routed to the other healthy Pod.

### 5. Application Becomes Healthy Again

After the warm-up period:

- The application passes its health checks.
- The Pod status changes from `0/1` to `1/1`.
- The Pod becomes Ready again.
- Kubernetes starts routing traffic to both Pods.
- Requests are distributed between the two healthy Pods.

## 4. Expected Observation

| Stage | Pod / Application Behavior |
|---|---|
| Application frozen | Application becomes unresponsive |
| Liveness failure | 3 consecutive probe failures |
| Termination | Kubernetes waits for 30 seconds by default |
| Container restart | Restart count increases by 1 |
| Warm-up | Pod temporarily shows `0/1` |
| Application ready | Pod returns to `1/1` |
| Traffic recovery | Requests reach both Pods |

## 5. Important Note: Freezing from the Web Portal

You can also freeze the application directly from the browser by accessing the `/freeze` endpoint on the Web Portal.

However, keep the following points in mind:

- The browser tab may display an error when the container gets restarted.
- Do not refresh the browser tab.
- Every refresh triggers another freeze operation on a Pod.
- If both Pods are restarting simultaneously, all application requests may fail.
- The Web Portal may display `502 Bad Gateway` until at least one Pod becomes Ready again.

## 6. Important Kubernetes Concepts

### Liveness Probe
Checks whether the application is alive. If it fails repeatedly, Kubernetes restarts the container.

### Readiness Probe
Checks whether the application is ready to receive traffic. If it fails, Kubernetes removes the Pod from Service endpoints.

### Termination Grace Period
The time Kubernetes waits for a container to terminate gracefully before forcefully killing it. The default is 30 seconds.

### Restart Count
Indicates how many times a container has restarted inside the Pod.

## 7. Key Takeaways

1. Liveness Probes detect unhealthy or frozen application containers.
2. Kubernetes automatically restarts containers when their Liveness Probe repeatedly fails.
3. Readiness Probes prevent unready Pods from receiving Service traffic.
4. A container restart does not necessarily mean the entire Pod is deleted and recreated.
5. The termination grace period affects how quickly an unhealthy container is restarted.
6. Liveness Probes provide recovery, but they do not guarantee that the first failed requests will be prevented.

**Remember:**

- **Liveness Probe:** Should the container be restarted?
- **Readiness Probe:** Should the container receive traffic?
- **Startup Probe:** Has the application finished starting up?