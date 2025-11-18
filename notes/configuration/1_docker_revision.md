# Getting Started with Docker CLI

## Useful Docker Commands

### Basic Commands

```bash
# List all Docker containers
docker ps -a

# List all Docker images
docker images
```

### Building and Running Containers

```bash
# Build a Docker image from a Dockerfile
docker build -t my-image:latest .

# Run a Docker container from an image
docker run -d --name my-container my-image:latest

# Run a Docker container from an image with port mapping where 8080 on the host maps to 80 in the container
docker run -d -p 8080:80 --name my-container my-image:latest 
```

### Difference Between ENTRYPOINT and CMD
- **ENTRYPOINT**: Sets the command that will always run when the container starts. It is not overridden by CMD.
- **CMD**: Provides default arguments for the ENTRYPOINT command. It can be overridden by command line arguments when running the container.

Example: If you have a Dockerfile with `ENTRYPOINT ["python", "app.py"]` and `CMD ["--help"]`, running the container without arguments will execute `python app.py --help`. If you run it with `docker run my-image:latest --version`, it will execute `python app.py --version`.```

Pod definition mapping of Docker concepts:
EntryPoint -> command
Cmd -> args



### Creating a Pod Definition File from a Docker Image

```yaml
# pod-def.yml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
    containers:
        - name: my-container
        image: my-image:latest
        # command overrides the ENTRYPOINT of the image
        command: ["echo", "Hello, World!"]
        # args overrides the CMD of the image
        args: ["-n", "my-container"]
```

### Docker Security

Namespace: Docker containers run in their own namespace, which provides isolation from the host system. This means that processes running inside a container cannot see or interact with processes running on the host system or in other containers.

Process isolation: Docker uses Linux kernel features like cgroups and namespaces to provide process isolation. 
By default, containers run as root, but you can specify a different user in the Dockerfile using the `USER` instruction. This helps to limit the permissions of the processes running inside the container.
- **Capabilities**: Docker containers run with a limited set of capabilities by default. You can add or drop capabilities using the `--cap-add` and `--cap-drop` flags when running a container. --privileged flag gives the container all capabilities and disables all capability restrictions. This is not recommended for production use.
- **Seccomp**: Docker uses seccomp to restrict the system calls that a container can make. You can use a custom seccomp profile to further limit the system calls available to a container.
- **AppArmor**: Docker can use AppArmor to enforce security policies on containers. You can specify an AppArmor profile when running a container using the `--security-opt` flag.
