# Pods in Kubernetes

A Pod is the smallest and simplest unit in the Kubernetes object model that you can create or deploy. A Pod represents a single instance of a running process in your cluster and can contain one or more containers, such as Docker containers.

Using `kubectl run --dry-run=client -o yaml` will create a pod definition file. The `--dry-run=client` flag allows you to generate the YAML without actually creating the pod.

```bash
    kubectl run my-pod --image=nginx --restart=Never --dry-run=client -o yaml > pod-def.yml
```
This command creates a pod named `my-pod` using the `nginx` image.

Following command tells Kubernetes to create the resources defined in `pod-def.yml`.

```bash
kubectl apply -f pod-def.yml
```

Check the status of your newly created pod.
```bash
kubectl get pods
```

```bash
kubectl get po <pod-name> -o yaml | grep -A2 "..."
```

You should see `my-pod` in the list with a status of `Running`.

```bash
kubectl replace --force -f pod-def.yml
```
This command will delete the existing pod and create a new one based on the updated definition in `pod-def.yml`.

Environment variables can be set in the pod definition file. env is an array of environment variables to set in the container. Each variable is defined with a name and a value.
    
For example, to set an environment variable `MY_ENV_VAR` with a value of `my_value`, you can modify the `pod-def.yml` file as follows:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    containers:
    - name: my-container
        image: nginx
        env:
        - name: MY_ENV_VAR
            value: "my_value"
```

kubectl exec command allows you to run commands inside a running pod. This is useful for debugging or interacting with the application running in the pod.

```bash
kubectl exec -it my-pod -- /bin/bash
```

Resource Request and Limit can be set in the pod definition file. This allows you to specify the minimum and maximum resources (CPU and memory) that the container can use.
For example, to set a resource request of 100m CPU and 128Mi memory, and a limit of 200m CPU and 256Mi memory, you can modify the `pod-def.yml` file as follows:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    containers:
    - name: my-container
        image: nginx
        resources:
        requests:
            memory: "128Mi"
            cpu: "100m"
        limits:
            memory: "256Mi"
            cpu: "200m"
```

By default, cpu or memory requests are not set, which means the container can use as much CPU or memory as it needs. Setting requests and limits helps to ensure that your application has the resources it needs to run efficiently without overloading the node.

Pod CPU behaviour, when no requests or limits are set, the container can use as much CPU as it needs. When requests are set, the container will be guaranteed that amount of CPU. When limits are set (requests = limits), the container will be limited to that amount of CPU. If the container tries to use more than its limit, it may be throttled.

Pod Memory behaviour, when no requests or limits are set, the container can use as much memory as it needs. When requests are set, the container will be guaranteed that amount of memory. When limits are set (requests = limits), the container will be limited to that amount of memory. If the container tries to use more than its limit, it may be terminated by the OOM killer.

OOM (Out of Memory) killer is a Linux kernel feature that terminates processes when the system runs out of memory. Kubernetes uses OOM killer to terminate pods that exceed their memory limits. When a pod exceeds its memory limit, the OOM killer will terminate the pod, and Kubernetes will automatically restart it based on the pod's restart policy.
The restart policy for a pod can be set in the pod definition file. The `restartPolicy` field specifies the behavior when a container in the pod exits. The possible values are:
- `Always`: The container will be restarted regardless of its exit status.
- `OnFailure`: The container will be restarted only if it exits with a non-zero status.
- `Never`: The container will not be restarted regardless of its exit status.

Multi-container pods can be created by adding multiple containers to the `containers` array in the pod definition file. Each container can have its own image, command, and environment variables.
Patterns for multi-container pods include:
- **Sidecar**: A secondary container that provides support to the main container. For example, a logging agent that collects logs from the main application.
- **Ambassador**: A secondary container that acts as a proxy for the main container. For example, a reverse proxy that forwards requests to the main application.
- **Adapter**: A secondary container that transforms the output of the main container. For example, a container that converts logs from one format to another.

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-multi-container-pod
spec:
    containers:
    - name: main-container
        image: nginx
    - name: sidecar-container
        image: logging-agent
    - name: ambassador-container
        image: reverse-proxy
    - name: adapter-container
        image: log-transformer
```
This example creates a pod with four containers: a main container running nginx, a sidecar container running a logging agent, an ambassador container running a reverse proxy, and an adapter container running a log transformer.

initContainers are special containers that run before the main containers in a pod. They are used to perform initialization tasks, such as setting up the environment or waiting for a service to be available.
You can configure multiple such initContainers as well, like how we did for multi-pod containers. In that case each init container is run one at a time in sequential order.
If any of the initContainers fail to complete, Kubernetes restarts the Pod repeatedly until the Init Container succeeds.

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-init-container-pod
spec:
    initContainers:
    - name: init-myservice
        image: busybox
        command: ['sh', '-c', 'until nslookup myservice; do echo waiting for myservice; sleep 2; done;']
    containers:
    - name: main-container
        image: nginx
```

Pod logs can be viewed using the following command:

```bash
kubectl logs my-pod
kubectl logs -f my-pod
# in case of multi-container pod
kubectl logs -f my-pod <container-name>
```

restartPolicy is a field in the Pod spec that defines the behavior of the pod when a container exits. The possible values are:
- `Always`: The container will be restarted regardless of its exit status.
- `OnFailure`: The container will be restarted only if it exits with a non-zero status.
- `Never`: The container will not be restarted regardless of its exit status.

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    restartPolicy: OnFailure
    containers:
    - name: my-container
        image: nginx
```
This example creates a pod with a restart policy of `OnFailure`, meaning the container will be restarted only if it exits with a non-zero status.

## Pod Design

### Labels and Selectors

Labels are key-value pairs that are attached to Kubernetes objects, such as pods, services, and deployments. They are used to organize and select subsets of objects. Labels can be used to identify the environment (e.g., `env: production`), version (e.g., `version: v1`), or any other custom attribute.

Selectors are used to filter objects based on their labels. You can use selectors to select a specific set of objects based on their labels.

Annotations are similar to labels but are intended for storing non-identifying metadata. They can be used to store information such as build information, release notes, or any other custom data.

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
    labels:
    app: my-app
    env: production
    annotations:
    build-version: "1.0.0"
    release-notes: "Initial release"
spec:
    containers:
    - name: my-container
      image: nginx
```

```bash
kubectl get pods --show-labels
kubectl get pods -l key1=value1,key2=value2
kubectl get pods --selector key1=value1,key2=value2
kubectl get all --selector key1=value1,key2=value2
```

ReplicaSets and Deployments use labels and selectors to manage the pods they control. When you create a ReplicaSet or Deployment, you specify a selector that matches the labels of the pods it should manage.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
    name: my-replicaset
spec:
    replicas: 3
    selector:
    matchLabels:
        app: my-app
    template: my-template
    metadata:
        labels:
        app: my-app
    spec:
        containers:
        - name: my-container
          image: nginx
```

This ReplicaSet will manage pods with the label `app: my-app`. The selector `matchLabels` specifies that it should match pods with this label.
You can also use `matchExpressions` to create more complex selectors based on label keys and values.

## Multicontainer Pods

Multicontainer pods are pods that contain more than one container. These containers share the same lifecycle, network namespace, which means they can communicate with each other using localhost. They also share the same storage volumes, which allows them to share data.

Colocated Example:
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-multicontainer-pod
spec:
    containers:
    - name: main-container
      image: nginx
    - name: sidecar-container
      image: busybox
      command: ['sh', '-c', 'while true; do echo Hello from the sidecar; sleep 5; done;']
```

### Design patterns for Multicontainer Pods

- **colocated helper**: A secondary container that provides support to the main container. No ability to determine which started first. 
- **init container**: A special container that runs before the main containers in a pod. They are used to perform initialization tasks, such as setting up the environment or waiting for a service to be available.
- **sidecar**: A secondary container that provides support to the main container. Order of startup can be controlled using `initContainers`.
For example, a logging agent that collects logs from the main application.

init Example:
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-multicontainer-pod
spec:
    containers:
    - name: main-container
      image: nginx
    initContainers:
    - name: init-sidecar
      image: busybox
      command: ['sh', '-c', 'echo Initializing sidecar; sleep 5;']
```

Sidecar Example:
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-multicontainer-pod
spec:
    containers:
    - name: main-container
      image: nginx
    initContainers:
    - name: init-sidecar
      image: busybox
      command: ['sh', '-c', 'echo Initializing sidecar; sleep 5;']
      restartPolicy: Always # Restart policy sidecar
```

In a multi-container Pod, each container is expected to run a process that stays alive for the entire lifecycle of the Pod.

For example, in a Pod with a web application and a logging agent, both containers are expected to remain active throughout the Pod’s lifecycle. The process in the logging agent container must stay alive as long as the web application is running. If any main container fails and the Pod's restartPolicy is Always or OnFailure, the entire Pod is restarted.

### Pod Restart Behavior in Multi-Container Pods

It's important to understand how restarts work in multi-container Pods:

If any main container (i.e., containers listed under spec.containers) exits and the Pod's restartPolicy is set to Always or OnFailure, all containers in the Pod are restarted.
Kubernetes does not restart individual containers within a Pod. Instead, it treats the Pod as a single unit of execution and restarts the entire Pod if needed.
This applies only to main containers, not init containers. Init containers are always run to completion before main containers begin and are not restarted individually.

However, sometimes you may want to run a process that completes and exits before the main containers start. This is where init containers are used.

Examples include:

A script that pulls code or binaries from a repository before the application starts.
A script that waits for an external service (like a database) to become available.

### What is an Init Container?
An init container is a special container that runs before the main containers in a Pod. Each init container must succeed (exit 0) before the next one is started. Once all init containers complete, the regular containers start simultaneously.

They are configured similarly to other containers but are placed in the initContainers section of the Pod spec.

If any init container fails, the entire Pod is restarted and all init containers are rerun from the beginning.

Native Sidecar Containers (Kubernetes 1.33+)
Starting with Kubernetes v1.33, sidecar containers are natively supported. This allows sidecar containers to follow a defined lifecycle relative to the main containers in the Pod — without requiring entrypoint hacks.

✳️ How Native Sidecars Work
- Declared using the restartPolicy: Always field inside the initContainers block.
- Kubernetes treats such containers as sidecars, ensuring they:
    Start before main containers.
    Run alongside them.
    Shut down after the main containers complete.


Note: initContainers and Sidecar
https://kubernetes.io/docs/concepts/workloads/pods/init-containers/
https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/

---

A Note on Editing Existing Pods
In any of the practical quizzes, if you are asked to edit an existing POD, please note the following:

If you are given a pod definition file, edit that file and use it to create a new pod.
If you are not given a pod definition file, you may extract the definition to a file using the below command:
kubectl get pod  -o yaml > pod-definition.yaml
Then edit the file to make the necessary changes, delete, and re-create the pod.
To modify the properties of the pod, you can utilize the
kubectl edit pod 
command. Please note that only the properties listed below are editable.

spec.containers[*].image
spec.initContainers[*].image
spec.activeDeadlineSeconds
spec.tolerations
spec.terminationGracePeriodSeconds

