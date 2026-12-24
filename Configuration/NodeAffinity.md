# Kubernetes – NodeSelector and Node Affinity

## 1. NodeSelector

- Used to schedule Pods on specific nodes based on node labels.
- Uses exact key-value matching.
- Simplest method of node selection.
- If no matching node is available, the Pod remains in `Pending` state.

### Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeSelector:
    disktype: ssd
  containers:
    - name: nginx
      image: nginx
```

**Add a label to a node:**

```bash
kubectl label nodes node1 disktype=ssd
```

---

## 2. Node Affinity

- Advanced version of NodeSelector.
- Used to attract Pods towards specific nodes based on node labels.
- Supports advanced matching expressions.
- More flexible than NodeSelector.

### Types of Node Affinity

There are two main types:

### A. requiredDuringSchedulingIgnoredDuringExecution

- **Hard rule:** The condition must be satisfied.
- Pod is scheduled only on a matching node.
- If no matching node is available, the Pod remains Pending.
- Changes to node labels after scheduling do not automatically evict the running Pod.

**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-required
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd
  containers:
    - name: nginx
      image: nginx
```

**Meaning:** The Pod must be scheduled on a node having `disktype=ssd`.

### B. preferredDuringSchedulingIgnoredDuringExecution

- **Soft rule:** Kubernetes tries to schedule the Pod on a matching node.
- If no matching node is available, Kubernetes can schedule it on another suitable node.
- Uses weight values from 1 to 100.
- Higher weight indicates a stronger preference.

**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-preferred
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 80
          preference:
            matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd
  containers:
    - name: nginx
      image: nginx
```

**Meaning:** Prefer nodes with `disktype=ssd`, but allow scheduling on another suitable node if necessary.

---

## 3. Node Affinity Operators

| Operator | Meaning |
|---|---|
| `In` | Value must match one of the specified values. |
| `NotIn` | Value must not match the specified values. |
| `Exists` | Label key must exist. |
| `DoesNotExist` | Label key must not exist. |
| `Gt` | Numeric value must be greater than the specified value. |
| `Lt` | Numeric value must be less than the specified value. |

---

## 4. NodeSelector vs Node Affinity

| Feature | NodeSelector | Node Affinity |
|---|---|---|
| Matching | Exact match | Advanced expressions |
| Flexibility | Limited | High |
| Hard requirement | Yes | Yes |
| Soft preference | No | Yes |
| Complexity | Simple | Advanced |

---

## 5. Important Points to Remember

1. Both NodeSelector and Node Affinity use node labels.
2. `required` = Hard rule (must match).
3. `preferred` = Soft rule (try to match).
4. `IgnoredDuringExecution` means changes to node labels do not automatically evict already-running Pods.
5. Node Affinity controls where Pods should be scheduled.
6. Node Affinity attracts Pods towards matching nodes.
7. Taints repel Pods from nodes unless they have matching tolerations.
8. A toleration does not guarantee that a Pod will be scheduled on a tainted node.

---

## 6. Important Commands

```bash
# List nodes
kubectl get nodes

# Display node labels
kubectl get nodes --show-labels

# Add a label
kubectl label nodes node1 disktype=ssd

# Update an existing label
kubectl label nodes node1 disktype=hdd --overwrite

# Remove a label
kubectl label nodes node1 disktype-

# Check Pod placement
kubectl get pods -o wide

# Describe Pod
kubectl describe pod nginx
```

---

## 7. Interview Quick Revision

- **NodeSelector:** Simple node selection using exact key-value matching.
- **Node Affinity:** Advanced node selection using expressions.
- **Required:** Pod must satisfy the scheduling condition.
- **Preferred:** Kubernetes tries to satisfy the scheduling preference.
- **IgnoredDuringExecution:** Existing running Pods are not automatically evicted when node labels change.