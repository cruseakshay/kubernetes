# Environment Variables in Pods

Environment variables can be set in the pod definition file. The `env` field is an array of environment variables to set in the container. Each variable is defined with a `name` and a `value`.

- Direct assignment: You can directly assign a value to an environment variable.
For example, to set an environment variable `MY_ENV_VAR` with a value of `my_value`, you can modify the `pod-def.yml` file as follows:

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
        - name: MY_ENV_VAR
          value: "my_value"
```

- From ConfigMap: You can also set environment variables from a ConfigMap. This allows you to manage configuration data separately from your application code.

First, create a ConfigMap:
```bash
kubectl create configmap my-config --from-literal=MY_ENV_VAR=my_value
```

Then, modify the `pod-def.yml` file to use the ConfigMap:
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
        - name: MY_ENV_VAR
          valueFrom:
            configMapKeyRef:
              name: my-config
              key: MY_ENV_VAR
```

- From Secret: You can also set environment variables from a Secret. This is useful for sensitive data like passwords or API keys.
First, create a Secret:
```bash
kubectl create secret generic my-secret --from-literal=MY_SECRET_VAR=my_secret_value
```

Then, modify the `pod-def.yml` file to use the Secret:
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
        - name: MY_SECRET_VAR
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: MY_SECRET_VAR
```
