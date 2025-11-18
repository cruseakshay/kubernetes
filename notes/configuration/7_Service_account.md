# Service Account

There are two types of accounts in Kubernetes: User Accounts and Service Accounts.

Service Accounts are used to provide an identity for processes that run in a Pod. They can be used to authenticate to the Kubernetes API and access resources.

User Accounts are used for human users, while Service Accounts are used for applications and services.

When kubernetes is setup, a default Service Account named `default` is created in every namespace. This Service Account is automatically assigned to Pods that do not specify a Service Account.

Service Accounts gets mounted into pods as projected volume within the pod filesystem at `/var/run/secrets/kubernetes.io/serviceaccount`.

This command creates a new Service Account in the current namespace.
```bash
kubectl create serviceaccount <service-account-name>
```

To view all Service Accounts:
```bash
kubectl get serviceaccounts
# OR
kubectl get sa
```

To view a specific Service Account:
```bash
kubectl describe serviceaccount <service-account-name>
# OR
kubectl describe sa <service-account-name>
```

To delete a Service Account:
```bash
kubectl delete serviceaccount <service-account-name>
```

To find the Service Account token, you can use the following command:
```bash
kubectl get secret $(kubectl get serviceaccount <service-account-name> -o jsonpath='{.secrets[0].name}') -o jsonpath='{.data.token}' | base64 --decode
```

To create a token for the newly created service account, you can use the following command:

```bash
kubectl create token <service-account-name>
```
This command generates a short-lived (1h) token for the specified Service Account. --duration flag can be used to specify the duration for which the token is valid.

`jq -R 'split(".) | select(length > 0) | .[0],.[1] | @base64d | fromjson' <<< eyJ...` can be used to decode the token and view its contents. 

In every namespace, there is a default Service Account named `default`. 
This Service Account is automatically created by Kubernetes and can be used by Pods that do not specify a Service Account.

To use a specific Service Account in a Pod, you can specify it in the Pod definition:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    serviceAccountName: <service-account-name>
    containers:
    - name: my-container
        image: nginx
```

Also, kubectl set serviceaccount <pod-name> <service-account-name> can be used to set the Service Account for an existing Pod.

```bash
kubectl set serviceaccount my-pod my-service-account
```

`automountServiceAccountToken` is a field in the Service Account that controls whether the Service Account token is automatically mounted into Pods. By default, this field is set to `true`, which means the token will be mounted. You can set it to `false` to prevent the token from being mounted.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
    name: my-service-account
automountServiceAccountToken: false
```

`TokenRequestAPI` is a Kubernetes API that allows you to request a short-lived token for a Service Account. This token can be used to authenticate to the Kubernetes API and access resources. The token is valid for a limited time and is automatically rotated by Kubernetes.

```bash
kubectl create token <service-account-name>
```
This command generates a short-lived token for the specified Service Account.


Post v1.24 to create secret the old way, use the following yaml which creates a non expiring token:
```yaml
apiVersion: v1
kind: Secret
type: kubernetes.io/service-account-token
metadata:
    name: my-service-account-token
    annotations:
    kubernetes.io/service-account.name: my-service-account
```