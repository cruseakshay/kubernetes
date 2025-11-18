# Services 

Services in Kubernetes provide a stable endpoint to access a set of pods, enabling load balancing and service discovery within the cluster. They abstract away the underlying pods, allowing for seamless communication between different components of an application.

## Service Types

### NodePort Service
Listens to a port on the node and forwards traffic to the port running the application inside the pod. This ensures that even if the pod restarts or is recreated, the service continues forwarding traffic to the new pod.

target port: The port on the pod that the service should forward traffic to.
port: The port that the service will listen on.
nodePort: The port on each node where the service is exposed. This port is in the range 30000-32767.

Here's a sample YAML definition for a NodePort service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  ports:
  - targetPort: 80  # Port on the pod to forward traffic to
    port: 80  # Port exposed by the service
    nodePort: 30008  # Port on each node to expose the service
  selector:
    app: my-app  # Select pods with this label
```

### ClusterIP Service
The default type of service that exposes the service on a cluster-internal IP. Creates a virtual IP inside the cluster to enable communication between different services. This type makes the service reachable only from within the cluster.

Here's a sample YAML definition for a ClusterIP service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP  # Default type, accessible only within the cluster
  ports:
  - port: 80  # Port exposed by the service
    targetPort: 80  # Port on the pod to forward traffic to
  selector:
    app: my-app  # Select pods with this label
```

### LoadBalancer Service
Exposes the service externally using a cloud provider's load balancer. This type is used to expose applications to the internet.

### ExternalName Service
Maps the service to an external DNS name, allowing you to access an external service using a Kubernetes service name.

## Creating a Service



To create the Service, save the YAML to a file (e.g., `service-def.yml`) and apply it:

```bash
kubectl apply -f service-def.yml
```

## Managing Services

Check the status of services:

```bash
kubectl get services
kubectl describe service my-service
```

Delete a service:

```bash
kubectl delete service my-service
```