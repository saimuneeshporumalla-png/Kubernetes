# Kubernetes – Rolling Updates and Rollbacks

## 1. Rolling Updates

A Rolling Update is the default Deployment strategy in Kubernetes. It gradually replaces old Pods with new Pods without taking the application completely offline.

**Example:** Updating an Nginx Deployment from version `1.25` to `1.26`.

### Create a Deployment

```bash
kubectl create deployment nginx --image=nginx:1.25 --replicas=4
```

### Update the Image

```bash
kubectl set image deployment/nginx nginx=nginx:1.26
```

### Check Rollout Status

```bash
kubectl rollout status deployment/nginx
```

### Check Rollout History

```bash
kubectl rollout history deployment/nginx
```

### Describe Deployment

```bash
kubectl describe deployment nginx
```

## 2. Rollbacks

A Rollback allows us to revert a Deployment to a previous revision when an update causes problems.

### Undo the Latest Update

```bash
kubectl rollout undo deployment/nginx
```

This reverts the Deployment to its previous revision.

### View Rollout History

```bash
kubectl rollout history deployment/nginx
```

### Roll Back to a Specific Revision

```bash
kubectl rollout undo deployment/nginx --to-revision=1
```

### Verify the Rollback

```bash
kubectl rollout status deployment/nginx
kubectl describe deployment nginx
```

## 3. Rolling Update Strategy

Kubernetes provides two main Deployment strategies:

| Strategy | Description |
|---|---|
| RollingUpdate | Gradually replaces old Pods with new Pods. |
| Recreate | Terminates all existing Pods before creating new Pods. |

**RollingUpdate parameters:**

- `maxSurge`: Maximum number of extra Pods that can be created during an update.
- `maxUnavailable`: Maximum number of Pods that can be unavailable during an update.

### Example YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

Apply the configuration:

```bash
kubectl apply -f deployment.yaml
```

## 4. Important Commands – Quick Revision

| Command | Purpose |
|---|---|
| `kubectl set image deployment/nginx nginx=nginx:1.26` | Update container image |
| `kubectl rollout status deployment/nginx` | Check rollout status |
| `kubectl rollout history deployment/nginx` | View revision history |
| `kubectl rollout undo deployment/nginx` | Undo latest update |
| `kubectl rollout undo deployment/nginx --to-revision=1` | Roll back to a specific revision |
| `kubectl rollout pause deployment/nginx` | Pause rollout |
| `kubectl rollout resume deployment/nginx` | Resume rollout |
| `kubectl rollout restart deployment/nginx` | Restart Deployment Pods |

## Key Takeaways

- RollingUpdate is the default Deployment update strategy.
- Rolling Updates gradually replace old Pods with new Pods.
- Rollbacks help recover from unsuccessful updates.
- Kubernetes maintains Deployment revision history.
- `maxSurge` controls additional Pods; `maxUnavailable` controls unavailable Pods.
- Rollback restores a previous Deployment revision, not necessarily external application data or database changes.