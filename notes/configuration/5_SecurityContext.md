# Security Context

## Security in Docker

By default docker runs containers as root user. 

Use USER option in Dockerfile to specify a non-root user to run the container.
Or use --user option with docker run command.
`docker run --user 1001 my-image:latest` # runs container as user with UID 1001

root user in Docker is different from root user on the host system. It has limited privileges and cannot access host system resources unless explicitly granted.

Linux capabilities can be added or dropped using the `--cap-add` and `--cap-drop` options with `docker run` command.
`docker run --cap-add MAC_ADMIN ubuntu` # adds MAC_ADMIN capability to the container.

## Security Context in Kubernetes

Constainers are encapsulated and run in Pods. 

Choice is to implement security at the container level or at the Pod level.
- If configured at pod level, all containers in the pod will inherit the security context.
- If configured at container level, it will override the pod level settings for that specific container.
- If both pod and container level security contexts are defined, the container level settings take precedence over the pod level settings.

A Security Context defines privilege and access control settings for a Pod or Container. It can be used to set user IDs, group IDs, and capabilities.

Example Pod level Security Context:
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    securityContext:
      runAsUser: 1000
    containers:
    - name: my-container
      image: nginx
```

Example Container level Security Context:
```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    containers:
    - name: my-container
      image: nginx
      securityContext:
        runAsUser: 1000
      capabilities:
        add: ["NET_ADMIN", "SYS_TIME"]
```

example above sets the `runAsUser` to `1000` for the container, It also adds the `NET_ADMIN` and `SYS_TIME` capabilities to the container.


## Useful Commands

kubectl exec <pod-name> -- whoami # to check the user running inside the container
