1. Co-located Containers
Definition: Multiple containers running inside a single Pod are called co-located containers.

Important Points:
1. All containers run on the same worker node.
2. They share the same network namespace and Pod IP.
3. Containers communicate using localhost.
4. They can share storage through Kubernetes Volumes.
5. They are used when containers need to work closely together.
6. All containers share the Pod lifecycle.
Example: An Nginx container serving an application while another container collects its logs.
2. Init Containers
Definition: Init Containers are special containers that run before the main application containers start.

Important Points:
1. They execute before application containers.
2. They run sequentially, one after another.
3. The next Init Container starts only after the previous one completes successfully.
4. If an Init Container fails, Kubernetes restarts it until it succeeds (by default).
5. They are used for initialization tasks such as:
   - Checking database availability.
   - Downloading configuration files.
   - Setting up directories.
   - Waiting for dependent services.
6. Once all Init Containers complete successfully, application containers start.
Example YAML:
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
    - name: init-container
      image: busybox
      command: ["sh", "-c", "echo Initialization completed"]

  containers:
    - name: nginx
      image: nginx
Remember: Init Containers must complete successfully before application containers start.
3. Sidecar Containers
Definition: A Sidecar Container is an additional container running alongside the main application container in the same Pod to provide supporting functionality.

Important Points:
1. Sidecar containers run alongside the main application container.
2. They provide additional functionality without modifying the main application.
3. They share the same Pod network namespace.
4. They can share volumes with the main container.
5. They are commonly used for:
   - Log collection.
   - Monitoring.
   - Proxy services.
   - Configuration synchronization.
6. Unlike traditional Init Containers, regular sidecars run throughout the application's lifecycle.
Example:
- Main container: Runs the Nginx application.
- Sidecar container: Collects and forwards Nginx logs to a centralized logging system.
Important Differences (Interview Point)
Feature	Co-located	Init Container	Sidecar
Purpose	Run multiple containers together	Initialization tasks	Supporting functionality
Execution	Together	Before main containers	Alongside main container
Lifetime	Depends on containers	Until successful completion	Usually alongside application
Sequential execution	No	Yes	No
Example	App + logger	DB readiness check	App + log collector
Remember for interviews
- Co-located: Multiple containers in one Pod.
- Init: Runs before the main application.
- Sidecar: Runs alongside the main application and supports it.