# Node Selectors

Node selectors are used to constrain pods to run on specific nodes based on labels. You can use node selectors to ensure that certain pods are scheduled on nodes with specific characteristics (e.g., GPU, SSD, etc.).

To add a label to a node:

```bash
kubectl label nodes <node-name> <label-key>=<label-value>
```

To view the labels on a node:

```bash
kubectl describe node <node-name>
```

To use a node selector in a pod definition:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    nodeSelector:
      <label-key>: <label-value>
    containers:
    - name: my-container
      image: nginx
```
This node selector ensures that the pod is scheduled on nodes with the specified label.

Limitations of Node Selectors:
- Node selectors are a simple way to constrain pods to specific nodes, but they are not very flexible. If you need more complex scheduling rules, consider using node affinity or node anti-affinity.
- Node selectors are not dynamic. If the labels on the nodes change, the pods will not be rescheduled automatically. You need to update the pod definition and reapply it to take advantage of the new labels.
- Node selectors do not provide any guarantees about the availability of resources on the selected nodes. If the nodes are under heavy load or have resource constraints, the pods may not be able to run as expected.