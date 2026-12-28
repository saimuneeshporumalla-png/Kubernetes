# Init Containers in Kubernetes

## 1. Introduction

In a multi-container Pod, application containers generally run continuously throughout the Pod's lifecycle.

For example:
- **Web Application Container:** Runs the actual web application.
- **Logging Agent Container:** Collects application logs and forwards them to a centralized logging system.

Both containers are expected to run alongside each other.

However, sometimes we need to execute a process that runs only once and completes before the main application starts.

Examples:
- Pulling application code or binaries from a Git repository.
- Downloading configuration files.
- Waiting for an external service or database to become available.
- Performing initialization tasks before starting the application.

This is where **Init Containers** come into the picture.

## 2. What are Init Containers?

Init Containers are special containers in Kubernetes that execute initialization tasks before the main application containers start.

The process running inside an Init Container must complete successfully before Kubernetes starts the application containers.

### Important Points

- Init Containers are configured inside the `initContainers` section of the Pod specification.
- They execute before application containers.
- Multiple Init Containers execute sequentially, one after another.
- The next Init Container starts only after the previous one completes successfully.
- If an Init Container fails, Kubernetes retries it according to the Pod's restart policy.
- Application containers will not start until all Init Containers complete successfully.

## 3. Basic Init Container Example

In this example:
- The Init Container executes a Git clone command.
- The process completes its initialization task.
- Once the Init Container finishes successfully, the main application container starts.

### YAML Configuration

**init-container.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp

spec:
  initContainers:
    - name: init-myservice
      image: busybox:1.28
      command:
        - sh
        - -c
        - echo "Initialization completed"

  containers:
    - name: myapp-container
      image: busybox:1.28
      command:
        - sh
        - -c
        - echo "The app is running!" && sleep 3600
```

### Execution Flow

1. Kubernetes creates the Pod.
2. The Init Container starts.
3. The initialization process executes.
4. The Init Container exits successfully.
5. The main application container starts.

**Note:** To share downloaded code or files with the application container, configure a shared Volume and mount it in both containers.

## 4. Multiple Init Containers

Kubernetes allows us to configure multiple Init Containers inside a single Pod.

In this case, each Init Container executes **one at a time in sequential order**.

The next Init Container starts only after the previous Init Container completes successfully.

### Example: Waiting for Multiple Services

Consider an application that depends on two external services:

- `myservice`
- `mydb`

Before starting the main application:
1. The first Init Container waits until `myservice` becomes available.
2. The second Init Container waits until `mydb` becomes available.
3. Once both checks succeed, the main application container starts.

### YAML Configuration

**multiple-init-containers.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp

spec:
  initContainers:
    - name: init-myservice
      image: busybox:1.28
      command:
        - sh
        - -c
        - |
          until nslookup myservice; do
            echo "Waiting for myservice..."
            sleep 2
          done

    - name: init-mydb
      image: busybox:1.28
      command:
        - sh
        - -c
        - |
          until nslookup mydb; do
            echo "Waiting for mydb..."
            sleep 2
          done

  containers:
    - name: myapp-container
      image: busybox:1.28
      command:
        - sh
        - -c
        - echo "The app is running!" && sleep 3600
```

### Execution Flow

```text
          Pod Created
               |
               v
      Init Container 1
        (myservice)
               |
               v
      Service Available?
               |
          Yes  |
               v
      Init Container 2
           (mydb)
               |
               v
      Database Available?
               |
          Yes  |
               v
      Main Application
          Container
               |
               v
         Application
           Running
```

**Important:** If either service is unavailable, its corresponding Init Container continues waiting. The main application container will not start until both Init Containers complete successfully.

## 5. What Happens When an Init Container Fails?

- If an Init Container exits with a failure status, Kubernetes retries it according to the Pod's restart policy.
- By default, Pods have `restartPolicy: Always`.
- With the default policy, a failed Init Container is restarted until it succeeds.
- The application containers remain unstarted until all Init Containers succeed.
- If the Pod uses `restartPolicy: Never`, Kubernetes does not restart the failed Init Container, and the Pod fails.

## 6. Useful Kubernetes Commands

**Create a Pod:**

```bash
kubectl apply -f init-container.yaml
```

**Check Pod status:**

```bash
kubectl get pods
```

**Describe the Pod:**

```bash
kubectl describe pod myapp-pod
```

**View Init Container logs:**

```bash
kubectl logs myapp-pod -c init-myservice
```

**Check Init Container status:**

```bash
kubectl get pod myapp-pod -o jsonpath='{.status.initContainerStatuses[*].state}'
```

**View application container logs:**

```bash
kubectl logs myapp-pod -c myapp-container
```

## 7. Important Interview Points

1. Init Containers run before the main application containers.
2. Init Containers must complete successfully before application containers start.
3. Multiple Init Containers execute sequentially, not in parallel.
4. Init Containers are useful for performing initialization tasks.
5. If an Init Container fails, Kubernetes retries it based on the Pod's restart policy.
6. Init Containers can share Volumes with application containers.
7. Init Containers are different from regular application containers because they are expected to run to completion.

### Quick Revision

| Init Containers | Description |
|---|---|
| Purpose | Perform initialization tasks |
| Execution | Before application containers |
| Multiple Init Containers | Execute sequentially |
| Successful completion | Required before application startup |
| Failure | Retried according to restart policy |
| Common use case | Waiting for database or downloading configuration |

**Remember:** Init Containers ensure that all required initialization tasks are completed successfully before the main application starts.