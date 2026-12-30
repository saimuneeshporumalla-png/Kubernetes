
# Helm – Writing Your First Helm Chart (Hello World)

## 1. Introduction

A **Helm Chart** is a collection of files that defines and manages Kubernetes resources required to deploy an application.

Helm provides a reusable and configurable way to deploy applications into Kubernetes clusters.

In this example, we will create our first Helm chart named `helloworld`.

## 2. Create Your First Helm Chart

Use the following command to create a new Helm chart:

```bash
helm create helloworld
```

**Explanation:**
- `helm create` – Creates a new Helm chart with the default directory structure.
- `helloworld` – Name of the Helm chart.

This command automatically creates a directory named `helloworld` containing all the required chart files.

## 3. Verify Chart Creation

Use the following command to verify whether the chart directory was created:

```bash
ls -lart | grep helloworld
```

**Expected Output:**

```bash
drwxr-xr-x 4 vagrant vagrant 4096 Oct 10 19:57 helloworld
```

## 4. View Helm Chart Directory Structure

Install the `tree` utility if it is not already installed:

```bash
sudo apt install tree
```

Display the complete directory structure:

```bash
tree -a helloworld
```

**Expected Directory Structure:**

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

## 5. Understanding Helm Chart Files and Directories

| File / Directory | Purpose |
|---|---|
| `Chart.yaml` | Contains chart metadata such as name, version, appVersion and description. |
| `values.yaml` | Contains default configuration values such as image, replicas, service type and resources. |
| `templates/` | Contains Kubernetes manifests written using Go template syntax. |
| `_helpers.tpl` | Contains reusable template snippets such as standard labels and full resource names. |
| `NOTES.txt` | Displays useful information after installing the Helm chart. |
| `tests/` | Contains test resources executed using `helm test`. |
| `charts/` | Stores dependent Helm charts (sub-charts). |
| `.helmignore` | Specifies files and directories to exclude when packaging the chart. |

### 5.1 Chart.yaml – Chart Metadata

Contains metadata and basic information about the Helm chart.

Important fields:

- `name` – Name of the Helm chart.
- `version` – Version of the Helm chart. Increment this whenever the chart changes.
- `appVersion` – Version of the application being deployed.
- `description` – Description of the Helm chart.

Example:

```yaml
apiVersion: v2
name: helloworld
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.16.0"
```

### 5.2 values.yaml – Default Configuration

Contains the default configuration values used by the Kubernetes templates.

Examples of configurable values:

- Container image
- Number of replicas
- Service type
- Container port
- Resource requests and limits

Helm allows us to override these values during installation.

**Using --set:**

```bash
helm install myapp ./helloworld --set replicaCount=3
```

**Using a custom values file:**

```bash
helm install myapp ./helloworld -f my-values.yaml
```

### 5.3 templates/ – Kubernetes Manifests

Contains Kubernetes resource definitions written using Go template syntax.

Example:

```yaml
replicas: {{ .Values.replicaCount }}
```

Here:

- `.Values` refers to the values provided by Helm.
- `replicaCount` refers to the key inside `values.yaml`.

If `replicaCount` is set to `3`, Helm replaces the template expression with:

```yaml
replicas: 3
```

**Important:** Helm dynamically generates Kubernetes YAML manifests by replacing template expressions with actual configuration values.

### 5.4 _helpers.tpl – Reusable Templates

Contains reusable template snippets to avoid repeating code across Kubernetes manifests.

Common examples include:
- Standard Kubernetes labels.
- Chart names.
- Full resource names.

### 5.5 NOTES.txt – Installation Information

Contains instructions displayed after installing a Helm chart.

For example, it can provide commands to access the deployed application.

### 5.6 tests/ – Helm Tests

Contains Kubernetes resources used to verify whether the deployed application is working correctly.

Execute chart tests using:

```bash
helm test <release-name>
```

### 5.7 charts/ – Chart Dependencies

Stores dependent Helm charts (sub-charts) required by the main chart.

### 5.8 .helmignore – Ignored Files

Specifies files and directories that should not be included when packaging the Helm chart.

It works similarly to `.gitignore` in Git.

## 6. What Does the Default Helm Chart Deploy?

The chart generated using:

```bash
helm create helloworld
```

comes with a sample **NGINX application configuration**.

This acts as our first Hello World application.

The generated chart includes templates for:

- Deployment
- Service
- ServiceAccount
- Ingress
- Horizontal Pod Autoscaler (HPA)
- HTTPRoute
- Test Pod

### Important: Optional Templates

Some resources are disabled by default and are rendered only when their corresponding configuration is enabled in `values.yaml`.

| Template | Purpose |
|---|---|
| `deployment.yaml` | Creates the application Deployment. |
| `service.yaml` | Exposes the application through a Kubernetes Service. |
| `ingress.yaml` | Configures external HTTP/HTTPS access through an Ingress controller. |
| `hpa.yaml` | Configures automatic horizontal scaling. |
| `httproute.yaml` | Configures Gateway API HTTPRoute routing. |

**Note:**
- `ingress.yaml` is controlled by the Ingress enabled setting.
- `hpa.yaml` is controlled by the autoscaling enabled setting.
- `httproute.yaml` is controlled by `httpRoute.enabled`.
- HTTPRoute is a Gateway API resource supported by the generated Helm 4 chart.

## 7. Important Helm Commands

| Command | Description |
|---|---|
| `helm create helloworld` | Creates a new Helm chart. |
| `ls -lart` | Lists files and directories. |
| `tree -a helloworld` | Displays the complete chart directory structure. |
| `cat helloworld/Chart.yaml` | Displays chart metadata. |
| `cat helloworld/values.yaml` | Displays default configuration values. |
| `helm lint ./helloworld` | Checks the chart for errors and issues. |
| `helm template myapp ./helloworld` | Renders Kubernetes YAML without installing the chart. |

## 8. Key Takeaways

1. `helm create` generates a starter Helm chart with a predefined directory structure.
2. `Chart.yaml` stores chart metadata.
3. `values.yaml` stores default configuration values.
4. `templates/` contains Kubernetes manifests written using Go templates.
5. `_helpers.tpl` contains reusable template definitions.
6. Helm dynamically generates Kubernetes YAML using values from `values.yaml`.
7. The default generated chart provides an NGINX application configuration.
8. Helm makes Kubernetes application deployment reusable and configurable.

## Next Step

**Install the `helloworld` Helm chart into the Kubernetes cluster and verify the NGINX Deployment and Service.**
