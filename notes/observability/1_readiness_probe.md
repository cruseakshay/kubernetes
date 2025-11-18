# Readiness Probes

A **readiness probe** is a Kubernetes mechanism used to determine if a container within a Pod is ready to accept traffic. It helps ensure that only healthy and fully initialized containers receive requests.

When a Pod is created, Kubernetes uses the readiness probe to check if the application inside the container is ready to serve requests. If the readiness probe fails, the Pod is marked as "not ready," and it will not receive any traffic from services or load balancers.


Pod Status:
Pending -> ContainerCreating -> Running -> Ready
`kubectl get pods` shows the status of the Pod, including whether it is ready to accept traffic. READY column indicates if the containers are ready.

Pod Conditions:
PodScheduled -> Initialized -> ContainersReady -> Ready
`kubectl describe pod <pod-name>` Conditions section shows the status of each condition, including whether the containers are ready.


How does k8s know whether the app inside the container is running?
By default, Kubernetes assumes that if a container is running, the application inside it is also running. However, this assumption may not always hold true, especially if the application takes time to initialize or if it encounters issues after starting. To address this, Kubernetes provides readiness probes that allow you to define custom checks to determine the actual readiness of the application inside the container.

Readiness Probe provides a way to tie the ready condition of the Pod to the actual state of the application inside the container.

Types of Readiness Probes:
1. **HTTP GET Probe**: Kubernetes sends an HTTP GET request to a specified endpoint within the container. If the response status code is in the range of 200-399, the probe is considered successful.
2. **TCP Socket Probe**: Kubernetes attempts to establish a TCP connection to a specified port within the container. If the connection is successful, the probe is considered successful.
3. **Exec Probe**: Kubernetes executes a specified command inside the container. If the command exits with a status code of 0, the probe is considered successful.

Configuration Parameters:
- initialDelaySeconds: Time to wait before performing the first probe.
- periodSeconds: Frequency of performing the probe.
- timeoutSeconds: Time to wait for a response before considering the probe failed.
- successThreshold: Number of consecutive successes required to consider the container ready.
- failureThreshold: Number of consecutive failures required to consider the container not ready.

Example of Readiness Probe Configuration (httpGet):
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-app
spec:
    containers:
    - name: my-container
      image: my-app-image
      readinessProbe:
        httpGet:
          path: /healthz
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 10
        timeoutSeconds: 2
        successThreshold: 1
        failureThreshold: 3
```

In this example, Kubernetes will send an HTTP GET request to the `/healthz` endpoint on port `8080` of the container every `10` seconds, starting `5` seconds after the container starts. If the endpoint responds with a status code in the range of `200-399`, the probe is considered successful.

Example of Readiness Probe Configuration (tcpSocket):
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-app
spec:
    containers:
    - name: my-container
      image: my-app-image
      readinessProbe:
        tcpSocket:
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 10
        timeoutSeconds: 2
        successThreshold: 1
        failureThreshold: 3
```
In this example, Kubernetes will attempt to establish a TCP connection to port `8080` of the container every `10` seconds, starting `5` seconds after the container starts. If the connection is successful, the probe is considered successful.

Example of Readiness Probe Configuration (exec):
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-app
spec:
    containers:
    - name: my-container
      image: my-app-image
      readinessProbe:
        exec:
          command:
          - cat
          - /tmp/ready
        initialDelaySeconds: 5
        periodSeconds: 10
        timeoutSeconds: 2
        successThreshold: 1
        failureThreshold: 3
```
In this example, Kubernetes will execute the command `cat /tmp/ready` inside the container every `10` seconds, starting `5` seconds after the container starts. If the command exits with a status code of `0`, the probe is considered successful.

---

Pod Status lifecycle is managed by Kubernetes. The lifecycle of a pod can be divided into several phases:
    - Pending: The pod has been accepted by the Kubernetes system, but one or more of the containers are not yet running.
    - ContainerCreating: The pod is being created, and the container is not yet running.
    - Running: The pod has been bound to a node, and all of the containers are running.
    - Succeeded: All containers in the pod have terminated successfully, and the pod will not be restarted.
    - Failed: All containers in the pod have terminated, and at least one container has terminated with a failure.
    - Unknown: The state of the pod could not be obtained, typically due to a communication error with the node.
    - CrashLoopBackOff: The pod is repeatedly crashing and being restarted by Kubernetes.
    - Terminating: The pod is being terminated, and the containers are being stopped.
    - ImagePullBackOff: The pod is unable to pull the container image from the registry.
    - ErrImagePull: The pod is unable to pull the container image from the registry due to an error.
    - Terminated: The pod has been terminated, and the containers have stopped running.

Pod Condition is a field in the Pod status that describes the current state of the pod. It can have several conditions, including:
    - PodScheduled: Indicates whether the pod has been scheduled to a node.
    - Ready: Indicates whether the pod is ready to accept traffic.
    - Initialized: Indicates whether all init containers have completed successfully.
    - ContainersReady: Indicates whether all containers in the pod are ready.
    - Unschedulable: Indicates whether the pod is unschedulable due to resource constraints or other reasons.
    - Initialized: Indicates whether all init containers have completed successfully.