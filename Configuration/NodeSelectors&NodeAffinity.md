Kubernetes: NodeSelector and Node Affinity
1. NodeSelector
- nodeSelector schedules a Pod onto a node with matching labels.
- It uses exact key-value matching.
- It is the simplest node-selection method.
- If no node matches, the Pod remains Pending.
Example
apiVersion: v1
kind: Pod
metadata:
  name: nginx-nodeselector
spec:
  nodeSelector:
    disktype: ssd
  containers:
    - name: nginx
      image: nginx
Add a label to a node
kubectl label nodes <node-name> disktype=ssd
kubectl get nodes --show-labels
2. Node Affinity
- Node Affinity is an advanced and more flexible alternative to
  nodeSelector.
- It schedules Pods based on node labels using match expressions.
- Supported operators include In, NotIn, Exists, DoesNotExist,
  Gt, and Lt.
- It has two main types: required (hard rule) and preferred
  (soft rule).
Type 1: requiredDuringSchedulingIgnoredDuringExecution
- A hard requirement: the Pod can be scheduled only on a node that
  satisfies the rule.
- If no node matches, the Pod remains Pending.
- IgnoredDuringExecution means a change to node labels after
  scheduling does not automatically evict the running Pod.
Example
apiVersion: v1
kind: Pod
metadata:
  name: nginx-required-affinity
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
Meaning: Schedule this Pod only on a node whose disktype label is
ssd.
Type 2: preferredDuringSchedulingIgnoredDuringExecution
- A soft preference: Kubernetes tries to place the Pod on a matching
  node.
- If no preferred node is available, the Pod may be scheduled on
  another suitable node.
- weight ranges from 1 to 100; a higher value gives the
  preference more weight.
Example
apiVersion: v1
kind: Pod
metadata:
  name: nginx-preferred-affinity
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
Meaning: Prefer nodes with disktype=ssd, but allow scheduling on
another suitable node if needed.
3. Common Node Affinity Operators
  Operator                            Meaning
  In                                Label value must be one of the
specified values.

  NotIn                             Label value must not be one of the
specified values.

  Exists                            The label key must exist on the
node.

  DoesNotExist                      The label key must not exist on the
node.

  Gt                                Label value must be greater than
the specified value (numeric
comparison).
Lt                                Label value must be less than the
specified value (numeric
comparison).
4. NodeSelector vs Node Affinity
  Feature            NodeSelector            Node Affinity
  Matching           Exact key-value match   Match expressions and conditions
Flexibility        Limited                 More flexible
Hard requirement   Yes                     Yes (required...)
Soft preference    No                      Yes (preferred...)
Configuration      Simple                  More advanced
5. Important Points to Remember
1. Both nodeSelector and Node Affinity use node labels to
   influence Pod placement.
2. required = hard rule; the node must satisfy the condition.
3. preferred = soft rule; Kubernetes tries to satisfy the preference.
4. IgnoredDuringExecution means changes to node labels do not
   automatically evict an already-running Pod.
5. Node Affinity controls where a Pod is eligible or preferred to run;
   it does not guarantee that a preferred node will be selected.
6. Node Affinity is different from Taints and Tolerations:
   - Node Affinity: attracts Pods to matching nodes.
   - Taints: repel Pods from nodes unless the Pods have matching
     tolerations.
7. A toleration permits a Pod to use a tainted node; it does not
   guarantee that the Pod will be scheduled there.
6. Useful Commands
# List nodes
kubectl get nodes

# Display node labels
kubectl get nodes --show-labels

# Add a label
kubectl label nodes <node-name> disktype=ssd

# Update an existing label
kubectl label nodes <node-name> disktype=hdd --overwrite

# Remove a label
kubectl label nodes <node-name> disktype-

# Check Pod placement
kubectl get pods -o wide

# Describe a Pod and inspect scheduling events
kubectl describe pod <pod-name>
Interview Quick Revision
- NodeSelector: Simple exact-match node selection.
- Node Affinity: Flexible node selection using expressions.
- Required: Must match; otherwise the Pod cannot be scheduled on a
  node.
- Preferred: Try to match; another suitable node can be selected.
- IgnoredDuringExecution: Existing Pods are not automatically
  evicted when node labels change.