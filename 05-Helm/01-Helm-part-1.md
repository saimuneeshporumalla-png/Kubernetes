
# Helm – Introduction, Architecture & CLI Commands

## 1. Course Overview

Helm is a Kubernetes package manager used to install, upgrade, manage and delete applications running inside Kubernetes clusters.

A Helm Chart contains all the necessary Kubernetes configuration files required to deploy an application.

**Main topics covered:**
- Introduction to Helm and Kubernetes.
- Helm installation and setup.
- Helm architecture and chart structure.
- Creating your first Helm chart.
- Essential Helm CLI commands.
- Managing application deployments using Helm.

---

## 2. Chapter 1 – Introduction & Setup

### 2.1 What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to automate:

- Container deployment.
- Container scaling.
- Load balancing.
- Application recovery.
- Application management.

### 2.2 What is Helm?

Helm is a package manager for Kubernetes that simplifies application deployment and management.

Instead of manually maintaining multiple Kubernetes YAML files, Helm allows us to package them into a reusable Helm Chart.

### 2.3 Why Do We Need Helm?

Without Helm:
- We manually create multiple Kubernetes YAML files.
- We manage configurations separately.
- Updating applications requires modifying multiple manifests.
- Reusing deployments across environments becomes difficult.

With Helm:
- Package multiple Kubernetes manifests into one chart.
- Reuse charts across different environments.
- Manage configurations using `values.yaml`.
- Easily install, upgrade and rollback applications.
- Maintain application deployment versions.

### 2.4 Kubernetes YAML vs Helm Chart

| Kubernetes YAML | Helm Chart |
|---|---|
| Uses static YAML manifests. | Uses templates and configurable values. |
| Configuration changes require manual editing. | Configuration can be overridden using values. |
| Difficult to manage large applications. | Simplifies application management. |
| Manual version management. | Supports release revision and rollback. |
| Less reusable. | Highly reusable and configurable. |

### 2.5 Helm Architecture

Helm 3 and Helm 4 use a client-side architecture.

**Important components:**

1. **Helm CLI:** Command-line interface used to interact with Helm.
2. **Chart:** Package containing Kubernetes templates and configuration.
3. **Release:** An installed instance of a Helm chart.
4. **Repository:** A location where Helm charts are stored and distributed.
5. **Kubernetes API Server:** Receives the rendered Kubernetes manifests and manages cluster resources.

**Deployment workflow:**

```text
        Helm CLI
           |
           v
      Helm Chart
           |
           v
    values.yaml
           |
           v
   Template Rendering
           |
           v
 Kubernetes YAML Manifests
           |
           v
  Kubernetes API Server
           |
           v
 Kubernetes Resources
 (Pods, Services, Deployments)
```

**Note:** Helm 3 and Helm 4 do not require Tiller. Helm communicates with the Kubernetes API server using the configured Kubernetes credentials.

### 2.6 Helm Installation

Check whether Helm is installed:

```bash
helm version
```

Check Kubernetes cluster:

```bash
kubectl cluster-info
```

Check cluster nodes:

```bash
kubectl get nodes
```

Check Helm CLI commands:

```bash
helm --help
```

---

## 3. Chapter 2 – Architecture, CLI & First Chart

### 3.1 Important Helm Terminology

| Term | Description |
|---|---|
| Chart | Package containing Kubernetes templates and configuration files. |
| Release | An installed instance of a Helm chart. |
| Repository | Stores and distributes Helm charts. |
| Values | Configuration parameters used by chart templates. |
| Revision | Version number of a release after installation or upgrade. |
| Templates | Kubernetes manifests containing Go template expressions. |

### 3.2 Create Your First Helm Chart

Create a chart named `helloworld`:

```bash
helm create helloworld
```

Verify chart creation:

```bash
ls -l
```

View the complete directory structure:

```bash
tree -a helloworld
```

### 3.3 Helm Chart Directory Structure

```text
helloworld/
├── charts/
├── Chart.yaml
├── .helmignore
├── templates/
│   ├── deployment.yaml
│   ├── _helpers.tpl
│   ├── hpa.yaml
│   ├── httproute.yaml
│   ├── ingress.yaml
│   ├── NOTES.txt
│   ├── serviceaccount.yaml
│   ├── service.yaml
│   └── tests/
│       └── test-connection.yaml
└── values.yaml
```

### 3.4 Important Files

| File | Purpose |
|---|---|
| `Chart.yaml` | Contains chart metadata such as name and version. |
| `values.yaml` | Contains default configuration values. |
| `templates/` | Contains Kubernetes resource templates. |
| `_helpers.tpl` | Defines reusable template snippets. |
| `NOTES.txt` | Displays installation information. |
| `charts/` | Stores chart dependencies. |
| `.helmignore` | Excludes files when packaging a chart. |

### 3.5 Understanding Chart.yaml

Example:

```yaml
apiVersion: v2
name: helloworld
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.16.0"
```

- `name`: Chart name.
- `version`: Helm chart version.
- `appVersion`: Application version.
- `description`: Chart description.

**Important:** Increase the chart version when making changes to the chart.

### 3.6 Understanding values.yaml

Contains configurable values used by templates.

Example:

```yaml
replicaCount: 1

image:
  repository: nginx
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
```

Access values inside templates:

```yaml
replicas: {{ .Values.replicaCount }}
```

If `replicaCount` is `3`, Helm renders:

```yaml
replicas: 3
```

### 3.7 Render Templates Without Installing

```bash
helm template myapp ./helloworld
```

This generates Kubernetes YAML manifests locally without deploying resources to the cluster.

### 3.8 Install Your First Helm Chart

```bash
helm install myrelease ./helloworld
```

Install in a specific namespace:

```bash
helm install myrelease ./helloworld -n helm-practice --create-namespace
```

### 3.9 Verify Deployment

```bash
helm list -A
```

Check Kubernetes resources:

```bash
kubectl get all -n helm-practice
```

Check deployments:

```bash
kubectl get deployments -n helm-practice
```

Check pods:

```bash
kubectl get pods -n helm-practice
```

---

## 4. Chapter 3 – Helm CLI Commands Mastery

### 4.1 helm install – Install a Chart

Used to install a new Helm release.

**Syntax:**

```bash
helm install <release-name> <chart-path>
```

**Example:**

```bash
helm install myapp ./helloworld
```

Install with a specific namespace:

```bash
helm install myapp ./helloworld -n helm-practice
```

Install with a custom replica count:

```bash
helm install myapp ./helloworld --set replicaCount=3
```

### 4.2 helm list – List Releases

Used to list installed Helm releases.

```bash
helm list
```

List all releases, including failed and pending releases:

```bash
helm list --all
```

List releases in a particular namespace:

```bash
helm list -n helm-practice
```

List releases across all namespaces:

```bash
helm list -A
```

List failed releases:

```bash
helm list --failed
```

**Important:** `-A` is uppercase and represents all namespaces.

### 4.3 helm upgrade – Update an Existing Release

Used to update an already installed Helm release.

**Syntax:**

```bash
helm upgrade <release-name> <chart-path>
```

**Example:**

```bash
helm upgrade myapp ./helloworld
```

Update replica count:

```bash
helm upgrade myapp ./helloworld --set replicaCount=3
```

Upgrade using a custom values file:

```bash
helm upgrade myapp ./helloworld -f my-values.yaml
```

Upgrade or install if the release does not exist:

```bash
helm upgrade --install myapp ./helloworld
```

**Important:** Helm does not have a `helm update` command. Use `helm upgrade`.

### 4.4 helm rollback – Roll Back a Release

Used to restore a previously deployed release revision.

Check release history:

```bash
helm history myapp
```

Example output:

```text
REVISION    STATUS       DESCRIPTION
1           superseded   Install complete
2           superseded   Upgrade complete
3           deployed     Upgrade complete
```

Rollback to revision 1:

```bash
helm rollback myapp 1
```

Rollback in a specific namespace:

```bash
helm rollback myapp 1 -n helm-practice
```

Verify history:

```bash
helm history myapp -n helm-practice
```

**Important:** Rollback creates a new revision based on the selected previous revision.

### 4.5 --debug --dry-run – Test an Installation

Used to preview an installation or upgrade without actually deploying resources.

```bash
helm install myapp ./helloworld --debug --dry-run
```

For an upgrade:

```bash
helm upgrade myapp ./helloworld --debug --dry-run
```

**Benefits:**
- Checks template rendering.
- Helps identify configuration errors.
- Displays generated Kubernetes manifests.
- Does not create or update Kubernetes resources.

### 4.6 helm template – Render Kubernetes YAML

Used to render chart templates into Kubernetes YAML without installing the chart.

```bash
helm template myapp ./helloworld
```

Save rendered manifests to a file:

```bash
helm template myapp ./helloworld > output.yaml
```

Useful for debugging and inspecting generated Kubernetes manifests.

### 4.7 helm lint – Validate a Chart

Used to check a Helm chart for potential errors and best-practice issues.

```bash
helm lint ./helloworld
```

Expected successful output:

```text
1 chart(s) linted, 0 chart(s) failed
```

**Important:** Run `helm lint` before installing or upgrading a chart.

### 4.8 helm uninstall – Delete a Release

Used to uninstall an installed Helm release.

```bash
helm uninstall myapp
```

Uninstall from a specific namespace:

```bash
helm uninstall myapp -n helm-practice
```

Verify:

```bash
helm list -n helm-practice
```

**Important:** Uninstalling a release removes its associated managed Kubernetes resources. It does not delete the chart files from your local system.

---

## 5. Complete Helm Command Reference

| Command | Purpose |
|---|---|
| `helm version` | Check Helm version. |
| `helm create mychart` | Create a new Helm chart. |
| `helm install myapp ./mychart` | Install a chart. |
| `helm list` | List releases. |
| `helm list -A` | List releases across all namespaces. |
| `helm upgrade myapp ./mychart` | Upgrade an existing release. |
| `helm upgrade --install myapp ./mychart` | Upgrade or install a release. |
| `helm history myapp` | View release revision history. |
| `helm rollback myapp 1` | Roll back to revision 1. |
| `helm template myapp ./mychart` | Render Kubernetes manifests locally. |
| `helm lint ./mychart` | Validate a Helm chart. |
| `helm uninstall myapp` | Uninstall a release. |

---

## 6. Important Differences

### helm install vs helm upgrade

| helm install | helm upgrade |
|---|---|
| Installs a new release. | Updates an existing release. |
| Used for first-time deployment. | Used for subsequent changes. |
| Creates the initial revision. | Creates a new release revision. |

### helm template vs helm install

| helm template | helm install |
|---|---|
| Renders Kubernetes YAML locally. | Deploys resources to Kubernetes. |
| Does not create a release. | Creates a Helm release. |
| Useful for debugging. | Used for actual deployment. |

### helm rollback vs helm uninstall

| helm rollback | helm uninstall |
|---|---|
| Restores a previous release revision. | Removes an installed release. |
| Keeps the release managed by Helm. | Removes the release record by default. |
| Used to recover from unwanted upgrades. | Used when an application is no longer required. |

---

## 7. Practical Workflow – Helm Application Deployment

Follow this workflow when deploying an application using Helm:

```bash
# 1. Create a Helm chart
helm create helloworld

# 2. Validate the chart
helm lint ./helloworld

# 3. Preview Kubernetes manifests
helm template myapp ./helloworld

# 4. Create namespace and install chart
helm install myapp ./helloworld -n helm-practice --create-namespace

# 5. Verify Helm release
helm list -n helm-practice

# 6. Check Kubernetes resources
kubectl get all -n helm-practice

# 7. Upgrade the release
helm upgrade myapp ./helloworld -n helm-practice --set replicaCount=3

# 8. Check release history
helm history myapp -n helm-practice

# 9. Roll back if required
helm rollback myapp 1 -n helm-practice

# 10. Uninstall the release
helm uninstall myapp -n helm-practice
```

---

## 8. Key Takeaways

1. Helm is a package manager for Kubernetes.
2. Helm Charts package Kubernetes manifests and configuration.
3. A Release is an installed instance of a Helm Chart.
4. `Chart.yaml` stores chart metadata.
5. `values.yaml` stores configurable default values.
6. `templates/` contains Kubernetes resource templates.
7. `helm install` deploys an application.
8. `helm upgrade` updates an existing release.
9. `helm rollback` restores a previous revision.
10. `helm template` renders YAML without deploying.
11. `helm lint` validates chart configurations.
12. `helm uninstall` removes an installed release.

**Conclusion:** Helm simplifies Kubernetes application deployment by providing reusable charts, centralized configuration and release management.
