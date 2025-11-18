# Taints and Tolerations

Taints are used to mark nodes so that pods can only be scheduled on them if they tolerate the taint. Tolerations are applied to pods to allow them to be scheduled on nodes with specific taints.

Taints are applied to nodes, while tolerations are applied to pods.

Taint effects can be `NoSchedule`, `PreferNoSchedule`, or `NoExecute`.
- `NoSchedule`: Pods that do not tolerate the taint will not be scheduled on the node.
- `PreferNoSchedule`: Kubernetes will try to avoid scheduling pods that do not tolerate the taint, but it is not a hard requirement.
- `NoExecute`: Pods that do not tolerate the taint will be evicted from the node.

Taints and tolerations does not gurantee that a pod will be scheduled on a node with a specific taint. It only allows the pod to be scheduled on that node if it has a matching toleration. If there are no available nodes that match the pod's tolerations, the pod will remain in a pending state until a suitable node becomes available.
Taints and tolerations are used to control which pods can be scheduled on which nodes. They are useful for isolating workloads, managing resource allocation, and ensuring that certain pods run on specific nodes.
Taints and tolerations are not used to control access to resources or enforce security policies. They are primarily used for scheduling and resource management.

To add a taint to a node, you can use the following command:

```bash
kubectl taint nodes <node-name> key=value:<taint-effect>
```
This command adds a taint to the specified node, preventing pods from being scheduled on it unless they have a matching toleration.
To view the taints on a node:

```bash
kubectl describe node <node-name>
```
**To remove a taint from a node:**

```bash
kubectl taint nodes <node-name> key=value:<taint-effect>-
```
This command removes the specified taint from the node, allowing pods to be scheduled on it without a matching toleration.

To add a toleration to a pod, you can specify it in the pod definition:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    tolerations:
    - key: "<>"
      value: "value"
      effect: "NoSchedule"
      operator: "Equal"
```
This toleration allows the pod to be scheduled on nodes with the specified taint.
To view the tolerations on a pod:

```bash
kubectl describe pod <pod-name>
```