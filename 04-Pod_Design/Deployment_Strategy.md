# Kubernetes Deployment Strategies

## 1. Blue/Green Deployment

**Definition:** Blue/Green Deployment maintains two identical environments (Blue – current production, Green – new version) and switches traffic to Green after successful testing, enabling zero-downtime releases and quick rollbacks.

### Architecture

- **Blue:** Current production version.
- **Green:** New application version.
- **Service:** Routes traffic to either Blue or Green using label selectors.

### Example

**Step 1: Create Blue Deployment**

`blue-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
      version: blue
  template:
    metadata:
      labels:
        app: frontend
        version: blue
    spec:
      containers:
      - name: frontend
        image: nginx:1.24
```

**Step 2: Create Green Deployment**

`green-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
      version: green
  template:
    metadata:
      labels:
        app: frontend
        version: green
    spec:
      containers:
      - name: frontend
        image: nginx:1.25
```

**Step 3: Create Service pointing to Blue**

`service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: NodePort
  selector:
    app: frontend
    version: blue
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

**Step 4: Apply configurations**

```bash
kubectl apply -f blue-deployment.yaml
kubectl apply -f green-deployment.yaml
kubectl apply -f service.yaml
```

**Step 5: Switch traffic from Blue to Green**

```bash
kubectl patch svc frontend-service -p '{"spec":{"selector":{"app":"frontend","version":"green"}}}'
```

Now all new Service traffic goes to Green.

**Step 6: Rollback to Blue if Green fails**

```bash
kubectl patch svc frontend-service -p '{"spec":{"selector":{"app":"frontend","version":"blue"}}}'
```

### Important Commands

```bash
kubectl get deployments
kubectl get pods --show-labels
kubectl get svc
kubectl describe svc frontend-service
```

**Key Point:** Traffic switches between two complete environments using Service label selectors.

---

## 2. Canary Deployment

**Definition:** Canary Deployment gradually releases a new application version to a small percentage of users, monitors its performance, and progressively rolls it out to everyone if successful.

### Architecture

- **Stable:** Existing production version.
- **Canary:** New application version.
- **Service:** Distributes traffic across both versions using common labels.

### Example

**Step 1: Create Stable Deployment**

`stable-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-stable
spec:
  replicas: 4
  selector:
    matchLabels:
      app: frontend
      version: stable
  template:
    metadata:
      labels:
        app: frontend
        version: stable
    spec:
      containers:
      - name: frontend
        image: nginx:1.24
```

**Step 2: Create Canary Deployment**

`canary-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
      version: canary
  template:
    metadata:
      labels:
        app: frontend
        version: canary
    spec:
      containers:
      - name: frontend
        image: nginx:1.25
```

**Step 3: Create Service**

`service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

**Important:** Notice that the Service selects only `app: frontend`, not `version`. Therefore, it selects Pods from both Stable and Canary deployments.

**Step 4: Apply configurations**

```bash
kubectl apply -f stable-deployment.yaml
kubectl apply -f canary-deployment.yaml
kubectl apply -f service.yaml
```

**Step 5: Check Pods and Endpoints**

```bash
kubectl get pods --show-labels
kubectl get endpoints frontend-service
```

Expected Pod distribution:

| Version | Replicas |
|---|---:|
| Stable | 4 |
| Canary | 1 |

Canary has 1 out of 5 Pods, approximately 20% of the available Pod replicas.

**Note:** Kubernetes Service does not guarantee an exact 20% user traffic split. Actual distribution depends on connection and traffic patterns.

**Step 6: Increase Canary traffic**

For example, increase Canary replicas:

```bash
kubectl scale deployment frontend-canary --replicas=2
```

Now:
- Stable: 4 replicas
- Canary: 2 replicas
- Canary represents approximately 33% of available replicas.

**Step 7: Promote Canary to Stable**

After successful testing, scale down Stable and increase Canary:

```bash
kubectl scale deployment frontend-stable --replicas=0

kubectl scale deployment frontend-canary --replicas=6
```

**Step 8: Rollback if Canary fails**

```bash
kubectl scale deployment frontend-canary --replicas=0
```

Stable deployment continues serving traffic.

### Important Commands

```bash
kubectl get deployments
kubectl get pods --show-labels
kubectl get svc
kubectl get endpoints frontend-service
kubectl scale deployment frontend-canary --replicas=2
```

**Key Point:** Canary gradually introduces a new version alongside the stable version, allowing testing with a limited portion of production traffic.

---

## 3. Blue/Green vs Canary Deployment

| Feature | Blue/Green | Canary |
|---|---|---|
| Traffic switching | All at once | Gradually |
| Environments | Two complete environments | Stable + new version |
| Risk | Lower release exposure after testing | Limited initial exposure |
| Rollback | Switch Service selector | Scale down Canary |
| Traffic control | Service selector | Replica ratio or traffic-routing tools |
| Main purpose | Instant version switching | Gradual release and monitoring |

## 4. Interview Points

- **Blue/Green:** Two environments, switch traffic, quick rollback.
- **Canary:** Gradual rollout, monitor performance, progressively increase traffic.
- Kubernetes Services use label selectors to identify matching Pods.
- Kubernetes Deployments manage ReplicaSets and Pods.
- For precise percentage-based Canary traffic routing, use an Ingress controller or service mesh that supports weighted traffic splitting.