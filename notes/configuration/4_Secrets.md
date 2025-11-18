# Secrets

Secrets are used to store sensitive information, such as passwords, OAuth tokens, and SSH keys. 
Secrets are base64 encoded and can be used in a similar way to ConfigMaps.


In order to safely use Secrets, take at least the following steps:

- Enable [Encryption at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) for Secrets. 

- Enable or [configure RBAC](https://kubernetes.io/docs/reference/access-authn-authz/authorization/) rules with least-privilege access to Secrets.

- Restrict Secret access to specific containers.
[Consider using external Secret store providers](https://secrets-store-csi-driver.sigs.k8s.io/concepts.html#provider-for-the-secrets-store-csi-driver).

```bash
kubectl create secret generic <secret-name> --from-literal=<key>=<value> --from-literal=<key2>=<value2>
# OR
kubectl create secret generic <secret-name> --from-file=<file-path>
# OR
kubectl create -f secret-def.yml
```

```yaml
apiVersion: v1
kind: Secret
metadata:
    name: my-secret
type: Opaque
data:
    username: <base64-encoded-username>
    password: <base64-encoded-password>
```
To create a Secret using the above YAML, save it to a file (e.g., `secret-def.yml`) and apply it:

```bash
kubectl apply -f secret-def.yml
```

To view all Secrets:

```bash
kubectl get secrets
```

To view Secrets and values in plain text (not recommended for production):
    
```bash
kubectl get secret <secret-name> -o yaml 
# OR
kubectl get secret <secret-name> -o jsonpath="{.data}" | jq -r 'to_entries[] | "\(.key)=\(.value | @base64d)"'
```

To view a specific Secret:

```bash
kubectl describe secret <secret-name>
```

To delete a Secret:

```bash
kubectl delete secret <secret-name>
```
For encoding and decoding base64 values, you can use the following commands:

```bash
# Encode a value
echo -n "my-secret-value" | base64
# Decode a base64 value 
echo "bXktc2VjcmV0LXZhbHVl" | base64 --decode
```

To use Secrets in a Pod, you can set environment variables or mount them as files, similar to ConfigMaps.

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    containers:
    - name: my-container
      image: nginx
      envFrom:
        - secretRef:
          name: my-secret
```

Single Env Variable from Secret:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    containers:
    - name: my-container
      image: nginx
      env:
        - name: USERNAME
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: username
        - name: PASSWORD
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: password
```   

Volume Mounting Secret:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: pod-with-secret
spec:
    containers:
    - name: my-container
      image: nginx
      volumeMounts:
        - name: secret-volume
          mountPath: /etc/secret-volume
          readOnly: true
    volumes:
    - name: secret-volume
      secret:
        secretName: my-secret
```

To create a Pod using the above Secret, save the YAML to a file (e.g., `pod-with-secret.yml`) and apply it:

```bash
kubectl apply -f pod-with-secret.yml
```

## Notes on secrets in Kubernetes

Remember that secrets encode data in base64 format. Anyone with the base64 encoded secret can easily decode it. As such the secrets can be considered as not very safe.

The concept of safety of the Secrets is a bit confusing in Kubernetes. The Kubernetes documentation page and a lot of blogs out there refer to secrets as a “safer option” to store sensitive data. They are safer than storing in plain text as they reduce the risk of accidentally exposing passwords and other sensitive data. In my opinion, it’s not the secret itself that is safe, it is the practices around it.

Secrets are not encrypted, so it is not safer in that sense. However, some best practices around using secrets make it safer. As in best practices like:

Not checking in secret object definition files to source code repositories.

Enabling Encryption at Rest[https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/] for Secrets so they are stored encrypted in ETCD.
Also, the way Kubernetes handles secrets. Such as:

A secret is only sent to a node if a pod on that node requires it.

Kubelet stores the secret into a tmpfs so that the secret is not written to disk storage.

Once the Pod that depends on the secret is deleted, kubelet will delete its local copy of the secret data as well.

Read about the protections and risks of using secrets here[https://kubernetes.io/docs/concepts/configuration/secret/]

Having said that, there are other better ways of handling sensitive data like passwords in Kubernetes, such as using tools like Helm Secrets, and HashiCorp Vault.

Dive deep into the world of Kubernetes security with comprehensive guide to Secret Store CSI Driver.
[https://www.youtube.com/watch?v=MTnQW9MxnRI]