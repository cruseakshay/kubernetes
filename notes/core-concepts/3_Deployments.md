# Deployments

Deployments are a higher-level abstraction that manages ReplicaSets and provides declarative updates to applications. They allow you to define the desired state of your application, and the Deployment controller will ensure that the current state matches the desired state.

```bash
kubectl create deployment <deployment-name> --image=nginx --replicas=3
# OR
kubectl create deployment <deployment-name> --image=nginx --replicas=3 --dry-run=client -o yaml > deployment-def.yml
kubectl apply -f deployment-def.yml
```

You can check the status of the Deployment with:
```bash
kubectl get deployments
```

```bash
kubectl get all
```
This command will show all resources in the current namespace, including pods services, and deployments.

```bash
kubectl describe deployment <deployment-name>
```
This command provides detailed information about the specified deployment, including its current state, replicas, and events.

You can delete the Deployment with:
```bash 
kubectl delete -f deployment-def.yml
kubectl delete deployment <deployment-name>
```
Scaling the number of replicas in a Deployment is similar to a ReplicaSet. Modify the `replicas` field in your `deployment-def.yml` file to the desired number of replicas and reapply the configuration:

```bash
kubectl replace -f deployment-def.yml
```
You can also scale the Deployment directly using the `kubectl scale` command:

```bash
kubectl scale deployment <deployment-name> --replicas=<desired-number>
# OR
kubectl scale deploy <deployment-name> --replicas=<desired-number>
```
This command will adjust the number of replicas to the specified count.

```bash
kubectl edit deployment <deployment-name>
```
This command opens the Deployment configuration in your default editor, allowing you to modify the number of replicas directly.
After saving and closing the editor, Kubernetes will automatically apply the changes.
You can also use the `kubectl rollout` command to manage the deployment process, including rolling back to a previous version if needed.

```bash
kubectl rollout history deployment <deployment-name>
```
This command shows the history of revisions for the specified deployment.

```bash
kubectl rollout undo deployment <deployment-name>
```
This command rolls back the deployment to the previous revision.

```bash
kubectl rollout status deployment <deployment-name>
```
This command checks the status of the rollout for the specified deployment.

```bash
kubectl rollout pause deployment <deployment-name>
```
This command pauses the rollout of the deployment, allowing you to make changes without applying them immediately.

```bash
kubectl rollout resume deployment <deployment-name>
```
This command resumes a paused rollout, applying any changes made while the rollout was paused.

```bash
kubectl rollout restart deployment <deployment-name>
```
This command restarts the deployment, causing all pods to be terminated and recreated.

Set Node Affinity to the deployment to place the pods on specific nodes. Node affinity is a set of rules that constrain which nodes your pod is eligible to be scheduled on, based on labels on the node.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
    name: my-deployment
spec:
    replicas: 3
    selector:
    matchLabels:
        app: my-app
    template:
    metadata:
        labels:
        app: my-app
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
This node affinity rule ensures that the pods are scheduled on nodes with the specified label.

Following can be used to set the Service Account for all pods managed by the Deployment.

```bash
kubectl set serviceaccount deploy/my-deployment my-service-account
```