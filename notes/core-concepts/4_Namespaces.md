# Namespaces

Namespaces in Kubernetes provide a way to divide cluster resources between multiple users (via resource quota). They are intended for use in environments with many users spread across multiple teams, or projects.

By default, Kubernetes starts with three initial namespaces:
- `default`: The default namespace for objects with no other namespace.
- `kube-system`: The namespace for objects created by the Kubernetes system.
- `kube-public`: This namespace is created automatically and is readable by all users (including those not authenticated). It is mostly reserved for cluster usage, in case that some resources should be visible and readable publicly throughout the cluster.

`Namespace quotas` can be set to limit resource consumption per namespace. This helps in managing resources effectively and preventing any single team or project from consuming all the cluster resources.

`Namespace Resource Limits` can be defined to restrict the amount of CPU and memory that can be used by all pods within a namespace. This ensures fair resource distribution among different namespaces.

`Namespace policies` can be applied to enforce specific rules and restrictions on the resources within a namespace. This can include security policies, resource limits, and other configurations.


`<service name>.<namespace>.svc.cluster.local` is the full DNS name for a service within a specific namespace. This allows services to communicate with each other across different namespaces using their fully qualified domain names (FQDN).

Pods running in a specific namespace can connect to each other using their service names. For example, if you have a pod named web-app in the `dev` namespace, it can connect to a `db-service` in the same namespace using the service name `db-service`.
For a `db-service` service in a different namespace, you can use the full DNS name: `db-service.<namespace-name>.svc.cluster.local`.

`kubectl config set-context $(kubectl config current-context) --namespace=<namespace-name>` can be used to set the default namespace for the current context. This means that all subsequent `kubectl` commands will be executed in the specified namespace unless overridden by the `--namespace` flag.


```bash
kubectl create namespace <namespace-name>
```

To use a specific namespace, you can set the context:

```bash
kubectl config set-context --current --namespace=<namespace-name>
# OR
kubectl config set-context $(kubectl config current-context) --namespace=<namespace-name>
```

To view all namespaces:

```bash
kubectl get namespaces
kubectl get ns
```

pods & namespaces:

```bash
kubectl get pods --all-namespaces 
kubectl get pods -A
kubectl get pods --namespace=<namespace-name>
kubectl get pods -n <namespace-name>
kubectl run <pod-name> --image=<image-name> -n <namespace-name>
```



```bash

To view all resources in a specific namespace:

```bash
kubectl get all -n <namespace-name>
```
To delete a namespace and all its resources:

```bash
kubectl delete namespace <namespace-name>
```
This command will remove the specified namespace and all resources within it.

ResourceQuotas can be set on namespaces to limit the amount of resources (CPU, memory, etc.) that can be used within that namespace. This is useful for managing resource allocation in a multi-tenant environment.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
    name: my-quota
    namespace: <namespace-name>
spec:
    hard:
    requests.cpu: "2"
    requests.memory: "4Gi"
    limits.cpu: "4"
    limits.memory: "8Gi"
```
To create a ResourceQuota, save the above YAML to a file (e.g., `resource-quota.yml`) and apply it:

```bash
kubectl apply -f resource-quota.yml
```
To view the ResourceQuota in a namespace:

```bash
kubectl get resourcequota -n <namespace-name>
```
To view the details of a specific ResourceQuota:

```bash
kubectl describe resourcequota <resource-quota-name> -n <namespace-name>
```
To delete a ResourceQuota:

```bash
kubectl delete resourcequota <resource-quota-name> -n <namespace-name>
```
This command will remove the specified ResourceQuota from the namespace.