# Node Affinity

Node affinity is a more advanced way to constrain pods to specific nodes based on labels. It allows you to specify rules for scheduling pods on nodes with specific labels, including required and preferred rules.

To use node affinity in a pod definition:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
          - matchExpressions:
            - key: <label-key>
              operator: In # or NotIn, Exists, DoesNotExist, Gt, Lt
              values:
                - <label-value>
    containers:
    - name: my-container
        image: nginx
```

This node affinity rule ensures that the pod is scheduled on nodes with the specified label.

- **preferredDuringSchedulingIgnoredDuringExecution:** This rule specifies preferred node affinity rules. Kubernetes will try to schedule the pod on nodes that match the preferred rules, but it is not a hard requirement. If no suitable nodes are available, the pod may be scheduled on other nodes.
- **requiredDuringSchedulingIgnoredDuringExecution:** This rule specifies required node affinity rules. Kubernetes will only schedule the pod on nodes that match the required rules. If no suitable nodes are available, the pod will remain in a pending state.

Refer to the [Kubernetes documentation](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) for more details on node affinity and node selectors.

Certification Tips:
https://medium.com/@harioverhere/ckad-certified-kubernetes-application-developer-my-journey-3afb0901014

