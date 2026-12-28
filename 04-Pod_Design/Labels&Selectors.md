# Kubernetes – Labels and Selectors

## 1. Labels

Labels are key-value pairs attached to Kubernetes objects such as Pods, Services, and ReplicaSets. They help organize and identify resources.

Example labels:

```yaml
labels:
  env: dev
  bu: finance
  tier: frontend
```

## 2. Select Pods Using Labels

Use `--selector` or its shorthand `-l` to filter resources based on labels.

```bash
# Select Pods with env=dev
kubectl get pods --selector env=dev

# Select Pods with bu=finance
kubectl get pods --selector bu=finance

# Display all labels attached to Pods
kubectl get pods --show-labels
```

## 3. Multiple Label Selectors

Use commas to specify multiple label conditions.

```bash
kubectl get pods -l env=prod,bu=finance,tier=frontend
```

**Important:** Multiple comma-separated selectors use logical **AND**. A Pod must match all specified labels to be selected.

Do not separate selectors with spaces:

```bash
# Incorrect
kubectl get pods -l env=prod bu=finance tier=frontend

# Correct
kubectl get pods -l env=prod,bu=finance,tier=frontend
```

## 4. Select Multiple Resource Types

The `--selector` option can also be used with `kubectl get all`.

```bash
kubectl get all --selector env=prod
```

This displays supported resource types matching the specified label selector.

---

**Key Takeaway:** Use `-l key=value` for label selection and commas to combine multiple conditions using logical AND.