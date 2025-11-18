# Resource Requirements

## Resource Requests

Resource requests specify the minimum amount of CPU and memory that a container needs to run. The Kubernetes scheduler uses these values to determine which node to place the pod on.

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
```

## Resource Limits

Resource limits specify the maximum amount of CPU and memory that a container can use. If a container tries to use more than the limit, it may be terminated or throttled.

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

A container cannot use more CPU resources than its limit. If it tries to use more, it may be throttled. If a container exceeds its memory limit, it may be terminated by the OOM killer.



## LimitRange Example

How do we ensure that every pod created has some default resource requests and limits?

This can be achieved by using a LimitRange object in the namespace. 
A LimitRange can specify default resource requests and limits for all pods created in the namespace.


LimitRange is a Kubernetes resource that sets limits on the resources (CPU and memory) that can be requested by pods in a namespace. It allows you to enforce resource quotas and ensure that pods do not exceed certain resource limits.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
    name: cpu-constraints
    namespace: <namespace-name>
spec:
    limits:
    - default:
        cpu: "500m"
      defaultRequest:
        cpu: "200m"
      max:
        cpu: "1"
      min:
        cpu: "100m"
      type: Container
```

## Resource Quotas

Is there any way to limit the total resources used by all pods in a namespace?

This can be achieved by using ResourceQuota object in the namespace. A ResourceQuota can specify the maximum amount of resources that can be used by all pods in the namespace.

ResourceQuota is a Kubernetes resource that sets limits on the total resources (CPU and memory) that can be used by all pods in a namespace. It allows you to enforce resource quotas and ensure that the total resource usage does not exceed certain limits.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
    name: my-resource-quota
    namespace: <namespace-name>
spec:
    hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
```