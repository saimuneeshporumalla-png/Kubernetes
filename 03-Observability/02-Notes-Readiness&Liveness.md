# Readiness and Liveness Probes in Kubernetes

## 1. Introduction

Kubernetes uses Probes to monitor the health and availability of containers running inside Pods.

Probes help Kubernetes understand:
- Whether an application is ready to receive traffic.
- Whether an application is stuck or unhealthy.
- Whether a container needs to be restarted.

There are three main types of Probes:

1. Readiness Probe
2. Liveness Probe
3. Startup Probe

This document focuses on Readiness and Liveness Probes.

---

# 2. Readiness Probe

## Definition

A Readiness Probe checks whether an application container is ready to accept incoming traffic.

If the Readiness Probe fails, Kubernetes marks the Pod as **NotReady** and removes it from the Service's available endpoints.

**Important Points:**

- Determines whether a container can handle incoming requests.
- If the probe fails, the Pod is marked as NotReady.
- Kubernetes removes the Pod from Service endpoints.
- The container is NOT restarted just because its Readiness Probe fails.
- When the probe succeeds again, the Pod becomes Ready and can receive traffic.
- Useful during application startup, temporary overload, or dependency unavailability.

## Mental Model

Imagine a restaurant with three employees serving customers.

- Employee A is working.
- Employee B is working.
- Employee C is temporarily unavailable because they are preparing something.

The restaurant should not assign new customers to Employee C until they are ready.

Similarly, a Readiness Probe tells Kubernetes whether a Pod should receive traffic.

### Diagram

```text
                 Kubernetes Service
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Pod A         Pod B       Pod C
          Ready         Ready      NotReady
             |           |           |
             v           v           X
          Traffic     Traffic     No Traffic
```

Pod C continues running, but Kubernetes does not send it new Service traffic while it is NotReady.

## Example: Readiness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-demo
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80

      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 3
```

### Configuration Explanation

| Property | Description |
|---|---|
| `readinessProbe` | Defines the Readiness Probe |
| `httpGet` | Performs an HTTP health check |
| `path: /` | Checks the root endpoint |
| `port: 80` | Sends the request to port 80 |
| `initialDelaySeconds: 5` | Waits 5 seconds before the first probe |
| `periodSeconds: 5` | Runs the probe every 5 seconds |
| `failureThreshold: 3` | Marks the container NotReady after 3 consecutive failures |

## Practical Commands

Create the Pod:

```bash
kubectl apply -f readiness.yaml
```

Check Pod status:

```bash
kubectl get pods
```

Check detailed information:

```bash
kubectl describe pod readiness-demo
```

Check Service endpoints:

```bash
kubectl get endpoints
```

---

# 3. Liveness Probe

## Definition

A Liveness Probe checks whether an application container is still functioning properly.

If the Liveness Probe fails repeatedly, Kubernetes considers the container unhealthy and automatically restarts it.

**Important Points:**

- Determines whether an application is alive and functioning.
- Detects stuck, frozen, or unresponsive applications.
- If the probe fails the configured number of consecutive times, Kubernetes restarts the container.
- The Pod itself is not necessarily deleted.
- The container's restart count increases.
- Useful for recovering applications that become deadlocked or unresponsive.

## Mental Model

Imagine a computer that becomes completely frozen.

The screen is still on, but it does not respond to any input.

Simply checking whether the computer is switched on is not enough.

You need to check whether it is actually functioning.

A Liveness Probe works similarly.

If the application becomes unresponsive, Kubernetes restarts the container to recover it.

### Diagram

```text
             Kubernetes
                  |
                  v
          Liveness Probe
                  |
                  v
          Is App Healthy?
             /       \
           Yes        No
            |          |
            v          v
       Continue    Failure Count
       Running         |
                       v
               Threshold Reached?
                       |
                       v
                Restart Container
                       |
                       v
                Application Starts
```

## Example: Liveness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-demo
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80

      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 5
        failureThreshold: 3
```

### Configuration Explanation

| Property | Description |
|---|---|
| `livenessProbe` | Defines the Liveness Probe |
| `httpGet` | Performs an HTTP health check |
| `path: /` | Checks the root endpoint |
| `port: 80` | Sends the request to port 80 |
| `initialDelaySeconds: 10` | Waits 10 seconds before the first probe |
| `periodSeconds: 5` | Runs the probe every 5 seconds |
| `failureThreshold: 3` | Restarts the container after 3 consecutive failures |

## Practical Commands

Create the Pod:

```bash
kubectl apply -f liveness.yaml
```

Check Pod status:

```bash
kubectl get pods
```

Watch restart count:

```bash
kubectl get pods -w
```

Describe the Pod:

```bash
kubectl describe pod liveness-demo
```

Check container logs:

```bash
kubectl logs liveness-demo
```

Check logs from the previous container instance:

```bash
kubectl logs liveness-demo --previous
```

---

# 4. Readiness Probe vs Liveness Probe

| Feature | Readiness Probe | Liveness Probe |
|---|---|---|
| Purpose | Checks traffic readiness | Checks application health |
| Failure result | Pod becomes NotReady | Container gets restarted |
| Removes Pod from Service endpoints | Yes | Not directly |
| Restarts container | No | Yes |
| Application continues running | Yes | Container is restarted |
| Main use case | Stop traffic temporarily | Recover unhealthy applications |

### Important Interview Question

**What happens if the Readiness Probe fails?**

Kubernetes marks the Pod as NotReady and removes it from Service endpoints. The container continues running.

**What happens if the Liveness Probe fails?**

After the configured consecutive failures, Kubernetes restarts the container.

---

# 5. Can We Configure Both Probes in the Same Pod?

Yes. We can configure both Readiness and Liveness Probes in the same container.

They work independently and serve different purposes.

### Example: Both Probes Together

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: health-check-demo
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80

      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5

      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10
```

### How They Work Together

1. Kubernetes starts the container.
2. The Readiness Probe checks whether the application can receive traffic.
3. The Liveness Probe checks whether the application is functioning.
4. If Readiness fails, the Pod stops receiving Service traffic.
5. If Liveness fails repeatedly, Kubernetes restarts the container.

**Important:** A failed Readiness Probe does not automatically cause a Liveness Probe failure. Each probe has its own health-check result.

---

# 6. Types of Probe Mechanisms

Kubernetes supports different mechanisms to perform health checks.

| Mechanism | Description |
|---|---|
| `httpGet` | Sends an HTTP GET request to an endpoint |
| `tcpSocket` | Checks whether a TCP connection can be established |
| `exec` | Executes a command inside the container |

### Example: HTTP Probe

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
```

Checks whether the application's HTTP health endpoint responds successfully.

### Example: TCP Probe

```yaml
livenessProbe:
  tcpSocket:
    port: 3306
```

Checks whether a TCP connection can be established on port 3306.

### Example: Exec Probe

```yaml
livenessProbe:
  exec:
    command:
      - sh
      - -c
      - "test -f /tmp/healthy"
```

Checks whether the `/tmp/healthy` file exists inside the container.

If the command exits with status code `0`, the probe succeeds. Otherwise, it fails.

---

# 7. Important Probe Configuration Parameters

| Parameter | Description |
|---|---|
| `initialDelaySeconds` | Delay before the first probe |
| `periodSeconds` | Time interval between probes |
| `timeoutSeconds` | Maximum time allowed for a probe |
| `successThreshold` | Consecutive successes required to consider the probe successful |
| `failureThreshold` | Consecutive failures required to consider the probe failed |

**Defaults:**
- `initialDelaySeconds`: 0
- `periodSeconds`: 10
- `timeoutSeconds`: 1
- `successThreshold`: 1
- `failureThreshold`: 3

Note: For Liveness Probes, `successThreshold` must be 1.

---

# 8. Key Takeaways

1. Readiness Probe determines whether a Pod should receive traffic.
2. Liveness Probe determines whether a container should be restarted.
3. Readiness failure does not restart the container.
4. Liveness failure causes a container restart after the configured failure threshold.
5. Both probes can be configured in the same container.
6. Kubernetes supports HTTP, TCP and Exec probe mechanisms.
7. A Pod can be Running but NotReady.
8. A container restart does not necessarily mean the Pod is deleted and recreated.

## Quick Revision

- **Readiness = Traffic Management**
- **Liveness = Container Recovery**

