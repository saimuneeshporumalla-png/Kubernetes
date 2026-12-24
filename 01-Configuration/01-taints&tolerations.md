
# Taints and Tolerations in Kubernetes

## 1. What are Taints?

- Taints are applied to Kubernetes nodes.
- They prevent pods from being scheduled on a node unless the pod has a matching toleration.
- They are used to control which pods can be scheduled on particular nodes.

## 2. What are Tolerations?

- Tolerations are applied to pods.
- They allow pods to tolerate matching taints on nodes.
- A toleration does not guarantee that a pod will be scheduled on that node.

## 3. Taint Effects

1. NoSchedule
2. PreferNoSchedule
3. NoExecute

## 4. Important Commands

### Add a taint

```bash
kubectl taint nodes node1 app=backend:NoSchedule
```

### View node taints

```bash
kubectl describe node node1
```

### Remove a taint

```bash
kubectl taint nodes node1 app=backend:NoSchedule-
```

## 5. Important Point

A pod with a matching toleration is allowed
to be scheduled on a tainted node, but it is
not guaranteed to be scheduled there.

Other scheduling conditions must also be satisfied.

## 6. Practical Example

A node has the following taint:

```bash
kubectl taint nodes worker1 environment=production:NoSchedule
```

Pod toleration:

```yaml
tolerations:
  - key: "environment"
    operator: "Equal"
    value: "production"
    effect: "NoSchedule"
```
