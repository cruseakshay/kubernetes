# ConfigMap

A ConfigMap is a Kubernetes object that allows you to store non-confidential configuration data in key-value pairs. ConfigMaps enable you to decouple configuration artifacts from image content to keep containerized applications portable.
This is particularly useful for managing environment-specific configurations, such as database connection strings, feature flags, or application settings, without modifying the application code or Docker images.

```bash
kubectl create configmap <configmap-name> --from-literal=<key>=<value> --from-literal=<key2>=<value2>
# OR
kubectl create configmap <configmap-name> --from-file=<file-path>
# OR
kubectl create -f config-map-def.yml
```

To view all ConfigMaps:

```bash
kubectl get configmaps
```

To view a specific ConfigMap:

```bash
kubectl describe configmap <configmap-name>
```

To delete a ConfigMap:

```bash
kubectl delete configmap <configmap-name>
```

Using ConfigMaps in a Pod envFrom:
You can use ConfigMaps to set environment variables in a Pod or mount them as files.

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: pod-with-configmap
spec:
    containers:
    - name: my-container
      image: nginx
      envFrom:
        - configMapRef:
            name: my-config
```

Single ENV Variable from ConfigMap:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: pod-with-configmap
spec:
    containers:
    - name: my-container
      image: nginx
      env:
        - name: MY_ENV_VAR
          valueFrom:
            configMapKeyRef:
              name: my-config
              key: MY_ENV_VAR
```

Volume Mounting ConfigMap:
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: pod-with-configmap
spec:
    containers:
    - name: my-container
      image: nginx
      volumeMounts:
        - name: config-volume
          mountPath: /etc/config
          readOnly: true
    volumes:
    - name: config-volume
      configMap:
        name: my-config
```

To create a Pod using the above ConfigMap, save the YAML to a file (e.g., `pod-with-configmap.yml`) and apply it:

```bash
kubectl apply -f pod-with-configmap.yml
```