# ReplicaSet

Replication Controllers are deprecated. Use ReplicaSets instead.

A ReplicaSet ensures that a specified number of pod replicas are running at any given time. If a pod fails or is deleted, the ReplicaSet automatically creates a new pod to maintain the desired number of replicas.

Replicaset provides HA (High Availability) to the application by ensuring that multiple instances of a pod are running simultaneously.

Load balacing and scaling can be achieved by using ReplicaSets in conjunction with Services. A Service can distribute traffic across the pods managed by a ReplicaSet, allowing for better resource utilization and improved performance.

Replicaset spans multiple nodes in a cluster, ensuring that the desired number of pod replicas are distributed across the available nodes. This helps to improve fault tolerance and availability of the application.

Replicasets can manage pods created before the replicaset itself is created. This is done by using label selectors to identify the pods that should be managed by the replicaset.

ReplicaSets need a label `selector` to identify the pods they manage. The `replicas` field specifies how many replicas you want.

Here is an example of a ReplicaSet configuration in YAML format:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-replicaset
  labels:
    app: my-app
spec:
    template:
      metadata:
        labels:
          app: my-app
      spec:
        containers:
        - name: my-container
          image: my-image:latest
          ports:
          - containerPort: 80
    replicas: 3
    selector:
      matchLabels:
        app: my-app
```

`kubectl create -f replicaset.yaml` to create a ReplicaSet from the above configuration file.

`kubectl get replicasets` or `kubectl get rs` to list all ReplicaSets in the cluster.

You can delete the ReplicaSet with:
```bash 
kubectl delete -f replicaset-def.yml
kubectl delete rs <replicaset-name>
```

Scaling the number of replicas in a ReplicaSet is straightforward. Modify the `replicas` field in your `replicaset-def.yml` file to the desired number of replicas and reapply the configuration:
    
```bash
kubectl replace -f replicaset-def.yml
```
You can also scale the ReplicaSet directly using the `kubectl scale` command:

```bash
kubectl scale rs <replicaset-name> --replicas=<desired-number>
# OR
kubectl scale replicaset <replicaset-name> --replicas=<desired-number>
```
This command will adjust the number of replicas to the specified count.

```bash
kubectl edit rs <replicaset-name>
```

This command opens the ReplicaSet configuration in your default editor, allowing you to modify the number of replicas directly.
After saving and closing the editor, Kubernetes will automatically apply the changes.