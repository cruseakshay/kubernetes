# Getting Started with Kubernetes (K8s)

This guide will help you set up a local Kubernetes environment using Kind (Kubernetes in Docker).

## Prerequisites

Before you begin, ensure you have the following tools installed:

*   **Docker:** Kind uses Docker to run Kubernetes nodes.
*   **kubectl:** The Kubernetes command-line tool.
*   **Kind:** The tool for running local Kubernetes clusters.

You can install these on macOS using Homebrew:

```bash
# Install Docker (ensure Docker Desktop is running after installation)
brew install --cask docker

# Install kubectl
brew install kubectl

# Install Kind
brew install kind
```

## Setting Up Your First Cluster

1.  **Create a Kubernetes cluster:**
  This command will create a new local Kubernetes cluster named "kind" by default.

  ```bash
  kind create cluster
  ```

2.  **Verify your cluster:**
    Check that your cluster is running and `kubectl` is configured to connect to it.

    ```bash
    kubectl cluster-info --context kind-kind
    ```
    You should see information about your Kubernetes control plane.

3.  **View your nodes:**
    A Kind cluster typically consists of one or more Docker containers acting as nodes.

    ```bash
    kubectl get nodes
    ```
    You should see a single node with the role `control-plane,master`.

## Core Concepts
<!-- TODO: Re-write for Imperative and Delcative methods of K8s -->

Now that your environment is set up, you can deploy your first Pod using the `pod-def.yml` file:
1. Pod
2. ReplicaSet
3. **Deployment:**
    

4. **Namespace:**
    


5. **ConfigMap:**
    

    

6. **Secret:**
    

7. **Security Context:**
    

8. **Service Accounts:**
    

9. **LimitRange and ResourceQuota:**
    

   

10. **Taints and Tolerations:**
    

11. **Node Selectors and Node Affinity:**
    

    


## Observability
1. **Readiness and Liveness Probes:**


2. **Monitoring:**
    Monitoring is the process of collecting and analyzing metrics from your Kubernetes cluster to ensure that it is running smoothly. 
    
    Metrics Server is a core component of Kubernetes that collects metrics from the nodes and pods in your cluster. It provides a REST API for accessing these metrics, which can be used by other components like the Horizontal Pod Autoscaler (HPA) to scale applications based on resource usage. cadvisor is a container monitoring tool that collects metrics from the containers running on the nodes. It provides detailed information about CPU, memory, and network usage for each container.

    ```bash
    kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
    ```
    This command will deploy the Metrics Server in your cluster. You can check the status of the Metrics Server with:

    ```bash
    kubectl get pods -n kube-system
    ```
    To view the metrics for all nodes:

    ```bash
    kubectl top node
    kubectl top pod
    ```
    
    
    You can use tools like Prometheus, Grafana, and ELK stack to monitor your cluster.

    - **Prometheus**: A powerful monitoring and alerting toolkit that collects metrics from configured targets at specified intervals.
    - **Grafana**: A visualization tool that integrates with Prometheus to create dashboards and visualize metrics.
    - **ELK Stack**: A combination of Elasticsearch, Logstash, and Kibana for logging and searching logs.

    
    


## Pod Design

    
  
2. **Rollout and Versions:**
    Rollouts are used to manage the deployment of new versions of applications in Kubernetes. When you update a Deployment, Kubernetes creates a new ReplicaSet for the new version and gradually replaces the old pods with new ones.
  
    Deployment strategies can be configured to control how updates are rolled out. The default strategy is `RollingUpdate`, which gradually replaces old pods with new ones. You can also use `Recreate` strategy, which terminates all old pods before creating new ones.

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
      strategy:
        type: Recreate # or RollingUpdate
      template:
        metadata:
          labels:
            app: my-app
        spec:
          containers:
            - name: my-container
              image: nginx:latest
    ```
    In the example above, the Deployment is configured to use the `Recreate` strategy, which means that all old pods will be terminated before new ones are created. If you want to use the default `RollingUpdate` strategy, you can omit the `strategy` field or set it to `RollingUpdate`.

    ```bash
    kubectl create -f deployment-def.yml --record
    ```
    This command creates a Deployment from the specified YAML file and records the command in the deployment's history.
    
    You can use the `kubectl rollout` command to manage rollouts:

    ```bash
    kubectl rollout status deployment <deployment-name>
    ```
    This command checks the status of the rollout for the specified deployment.

    ```bash
    kubectl rollout history deployment <deployment-name>
    kubectl rollout history deployment <deployment-name> --revision=<revision-number>

    ```
    This command shows the history of revisions for the specified deployment.

    ```bash
    kubectl rollout undo deployment <deployment-name>
    kubectl rollout undo deployment <deployment-name> --to-revision=<revision-number>
    ```
    This command rolls back the deployment to the previous revision.

    You can also use `kubectl set image` to update the image of a container in a Deployment:

    ```bash
    kubectl set image deployment/<deployment-name> <container-name>=<new-image>
    ```
    This command updates the specified container in the deployment to use the new image. Kubernetes will automatically create a new ReplicaSet and start rolling out the new version.

    Blue/Green deployments and Canary releases are advanced deployment strategies that allow you to test new versions of applications with minimal risk.
    - **Blue/Green Deployment**: In this strategy, you have two identical environments (blue and green). The blue environment runs the current version of the application, while the green environment runs the new version. Once the new version is tested and verified, traffic is switched from blue to green.
    - **Canary Release**: In this strategy, you deploy the new version of the application alongside the old version and gradually route a small percentage of traffic to the new version. This allows you to test the new version in production with real users before fully rolling it out.

    To create a Blue/Green deployment, you can use two separate Deployments (one for blue and one for green) and switch the service selector to point to the new version when ready.
    To create a Canary release, you can create a new Deployment for the new version and use a service to route a small percentage of traffic to the new version while keeping the old version running.

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-canary-deployment
    spec:
      replicas: 1 # traffic split is controlled by the number of replicas
      selector:
        matchLabels:
          app: my-app
          version: canary
      template:
        metadata:
          labels:
            app: my-app
            version: canary
        spec:
          containers:
            - name: my-container
              image: nginx:canary
    ```
    This Deployment creates a canary version of the application with the label `version: canary`. You can then use a service to route a small percentage of traffic to this canary deployment while keeping the main deployment running.

    ```yaml
    apiVersion: apps/v1
    kind: Service
    metadata:
      name: my-app-service
    spec:
      selector:
        app: my-app
        # not mentioning version here, so it will route to both canary and main deployments
        # traffic will be split based on the number of replicas in each deployment so canary will get 1/3 of the traffic if main deployment has 2 replicas
        # if you want to route only to canary, use version: canary
        # version: canary
      ports:
        - protocol: TCP
          port: 80
          targetPort: 80
    ```
    This Service routes traffic to the pods with the label `version: canary`, allowing you to test the new version while keeping the old version running.

3. **Job**
    Jobs are used to run batch processes or one-time tasks in Kubernetes. They ensure that a specified number of pods successfully terminate after completing their work. Jobs are useful for tasks like data processing, backups, or any task that needs to run to completion.
  
    ```bash
    kubectl create job my-job --image=busybox -- /bin/sh -c "echo Hello Kubernetes! && sleep 30"
    ``` 
    This command creates a Job named `my-job` that runs a single pod with the BusyBox image, executing the command to print "Hello Kubernetes!" and then sleep for 30 seconds.
    
    To create a Job, you can use the following YAML definition:

    ```yaml
    apiVersion: batch/v1
    kind: Job
    metadata:
      name: my-job
    spec:
      template:
        spec:
          completions: 1 # Number of successful completions required
          parallelism: 1 # Number of pods to run in parallel
          containers:
            - name: my-container
              image: busybox
              command: ["sh", "-c", "echo Hello Kubernetes! && sleep 30"]
          restartPolicy: Never
      backoffLimit: 4 # Number of retries before marking the job as failed
    ```

    To create the Job, save the above YAML to a file (e.g., `job-def.yml`) and apply it:

    ```bash
    kubectl apply -f job-def.yml
    ```

    You can check the status of the Job with:

    ```bash
    kubectl get jobs
    kubectl describe job my-job
    ```

    To delete a Job and its associated pods:

    ```bash
    kubectl delete job my-job
    ```

4. **CronJob:**
    CronJobs are used to run scheduled tasks in Kubernetes. They allow you to run Jobs at specified intervals, similar to the cron utility in Unix/Linux systems. CronJobs are useful for tasks like periodic backups, data processing, or any task that needs to run on a schedule.

    To create a CronJob, you can use the following YAML definition:

    ```yaml
    apiVersion: batch/v1
    kind: CronJob
    metadata:
      name: my-cronjob
    spec:
      schedule: "*/5 * * * *" # Run every 5 minutes
      jobTemplate:
        spec:
          template:
            spec:
              containers:
                - name: my-container
                  image: busybox
                  command: ["sh", "-c", "echo Hello Kubernetes! && sleep 30"]
              restartPolicy: Never
    ```

    To create the CronJob, save the above YAML to a file (e.g., `cronjob-def.yml`) and apply it:

    ```bash
    kubectl apply -f cronjob-def.yml
    ```

    You can check the status of the CronJob with:

    ```bash
    kubectl get cronjobs
    kubectl describe cronjob my-cronjob
    ```

    To delete a CronJob and its associated Jobs:

    ```bash
    kubectl delete cronjob my-cronjob
    ```

## **Services and Networking**
1. **Service:**
    

2. **Ingress:**
    Ingress is a Kubernetes resource that provides HTTP and HTTPS routing to services based on hostnames and paths. It allows you to expose multiple services under a single IP address and route traffic based on the request's hostname or path.
    Ingress solves the problem of exposing multiple services under a single IP address, allowing you to use hostnames and paths to route traffic to the appropriate service. It also provides features like SSL termination, path-based routing, and load balancing.

    K8s does not provide a built-in Ingress controller, but you can use third-party controllers like NGINX Ingress Controller, Traefik, or HAProxy Ingress Controller to implement Ingress functionality.

    Ingress Controller and Ingress Resource are two components of the Ingress system in Kubernetes:
    - **Ingress Controller**: A controller that watches for Ingress resources and configures the underlying load balancer or reverse proxy to route traffic based on the Ingress rules. It is responsible for implementing the Ingress functionality.
    - **Ingress Resource**: A Kubernetes resource that defines the rules for routing HTTP and HTTPS traffic to services based on hostnames and paths. It specifies how incoming requests should be handled and which services they should be routed to.

    To create an Ingress Resource, you can use the following YAML definition:

    ```yaml
    apiVersion: extensions/v1beta1
    kind: Deployment
    metadata:
      name: nginx-ingress-controller
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: nginx-ingress
      template:
        metadata:
          labels:
            app: nginx-ingress
        spec:
          containers:
            - name: nginx-ingress-controller
              image: quay.io/kubernetes-ingress-controller:0.21.0
          args:
            - /nginx-ingress-controller
            - --configmap=$(POD_NAMESPACE)/nginx-configuration
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
    ---
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: nginx-configuration
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: nginx-ingress
    spec:
      type: NodePort
      ports:
        - port: 80
          targetPort: 80
          protocol: TCP
          name: http
      selector:
        app: nginx-ingress
    ---
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: nginx-ingress-serviceaccount
    ```

    This YAML defines an Ingress Controller using the NGINX Ingress Controller image, a ConfigMap for configuration, and a Service to expose the Ingress Controller.

    ```yaml
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      name: my-ingress
    spec:
      rules:
          http:
            paths:
            - path: /app1
              backend:
                serviceName: app1-service
                servicePort: 80
            - path: /app2
              backend:
                serviceName: app2-service
                servicePort: 80
    ```
    This Ingress Resource defines rules for routing traffic to two services (`app1-service` and `app2-service`) based on the request path. Requests to `/app1` will be routed to `app1-service`, and requests to `/app2` will be routed to `app2-service`.

    Sub-domain routing is also supported in Ingress. You can define rules based on hostnames to route traffic to different services based on the requested hostname.

    ```yaml
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      name: my-ingress
    spec:
      rules:
        - host: app1.example.com
          http:
            paths:
            - backend:
                serviceName: app1-service
                servicePort: 80
        - host: app2.example.com
          http:
            paths:
            - backend:
                serviceName: app2-service
              servicePort: 80
    ```
    This Ingress Resource defines rules for routing traffic to `app1-service` when the request is made to `app1.example.com` and to `app2-service` when the request is made to `app2.example.com`.

    In k8s version 1.20+, 
    ```bash
    kubectl create ingress <ingress-name> --rule="host/path=service:port"
    ```
    This command creates an Ingress Resource with the specified rules, routing traffic to the specified service and port.

    Use the command `kubectl get svc -n <namespace>` to know the service and port details.
    
    To view the Ingress Resource, you can use the following commands:
    ```bash
    kubectl get ingress <ingress-name>
    kubectl get ingress --all-namespaces
    kubectl describe ingress <ingress-name>
    kubectl describe ingress <ingress-name> --namespace=<namespace-name>
    kubectl edit ingress <ingress-name>
    kubectl edit ingress <ingress-name> --namespace=<namespace-name>
    kubectl delete ingress <ingress-name>
    kubectl delete ingress <ingress-name> --namespace=<namespace-name>
    ```

    ```bash
    kubectl expose deploy ingress-controller --type=NodePort --name=ingress-service --port=80 --target-port=80 -o yaml --dry-run=client > ingress-service.yaml
    ```
    This command exposes the Ingress Controller deployment as a NodePort service, allowing external access to the Ingress Controller.

3. **Network Policies:**
    Network Policies are used to control the traffic flow between pods in a Kubernetes cluster. They allow you to define rules for allowing or denying traffic based on pod labels, namespaces, and IP addresses. Network Policies are useful for securing your applications by restricting access to specific pods or services.

    To create a Network Policy, you can use the following YAML definition:

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
      name: my-network-policy
      namespace: <namespace-name>
    spec:
      podSelector:
        matchLabels:
          app: my-app # Select pods with this label
      policyTypes:
        - Ingress # Allow incoming traffic
        - Egress # Allow outgoing traffic
      ingress:
        - from:
            - podSelector:
                matchLabels:
                  role: frontend # Allow traffic from pods with this label from the same namespace
              namespaceSelector:
                matchLabels:
                  name: frontend-namespace # Allow traffic from pods in this namespace having label role: frontend
            - namespaceSelector:
                matchLabels:
                  name: frontend-namespace # Allow traffic from pods in this namespace
            - ipBlock:
                cidr: 192.168.5.10/32 # Allow traffic from this specific IP
          ports:
            - protocol: TCP
              port: 80 # Allow traffic on port 80
      egress:
        - to:
            - podSelector:
                matchLabels:
                  role: backend # Allow traffic to pods with this label
          ports:
            - protocol: TCP
              port: 443 # Allow traffic on port 443
    ```

    To create the Network Policy, save the above YAML to a file (e.g., `network-policy-def.yml`) and apply it:

    ```bash
    kubectl apply -f network-policy-def.yml
    ```

    You can check the status of the Network Policy with:

    ```bash
    kubectl get networkpolicies --namespace=<namespace-name>
    kubectl describe networkpolicy my-network-policy --namespace=<namespace-name>
    ```

    To delete a Network Policy:

    ```bash
    kubectl delete networkpolicy my-network-policy --namespace=<namespace-name>
    ```
    

## **State Persistence**
1. **Volumes:**
    Volumes are used to persist data in Kubernetes. They provide a way to store data that can be shared between pods or retained even after a pod is deleted. Volumes can be backed by various storage systems, such as local disk, NFS, or cloud storage.

    To create a Volume, you can use the following YAML definition:

    ```yaml
    apiVersion: v1
    kind: PersistentVolume
    metadata:
      name: my-pv
    spec:
      capacity:
        storage: 1Gi # Size of the volume
      accessModes:
        - ReadWriteOnce # Access mode for the volume
      persistentVolumeReclaimPolicy: Retain # Policy for reclaiming the volume
      hostPath: 
        path: /data/my-pv # Path on the host where the volume is stored
        type: DirectoryOrCreate # Create the directory if it does not exist
    ```

    Kubernetes supports various types of volumes, including:
    - **emptyDir**: A temporary directory that is created when a pod is started and deleted when the pod is terminated. It is useful for storing temporary data.
    - **hostPath**: A directory on the host node that is mounted into the pod. It allows you to access files on the host node from within the pod.
    - **nfs**: A Network File System (NFS) volume that allows you to share files between pods and nodes.
    - **persistentVolumeClaim**: A claim for a Persistent Volume that allows you to request storage resources from the cluster.


    Kubernetes supports NFS, GlusterFS, CephFS, AWS EBS, Azure Disk, Google Persistent Disk, and many other storage systems as volume types. You can use these storage systems to create Persistent Volumes that can be used by pods.

2. **Persistent Volumes:**
    Persistent Volumes (PV) are a way to manage storage resources in Kubernetes. They represent a piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using Storage Classes. Persistent Volume Claims (PVC) are requests for storage by users. They allow users to request specific storage resources without needing to know the details of the underlying storage system.

    To create a Persistent Volume Claim, you can use the following YAML definition:

    ```yaml
    apiVersion: v1
    kind: PersistentVolume
    metadata:
      name: my-pv
    spec:
      accessModes:
        - ReadWriteOnce # Access mode for the claim
      capacity:
        storage: 1Gi # Size of the claim
      awsElasticBlockStore:
        volumeID: <volume-id> # ID of the AWS EBS volume
        fsType: ext4 # Filesystem type for the volume
    ```

    To create the Persistent Volume, save the above YAML to a file (e.g., `pv-def.yml`) and apply it:

    persistentVolumeReclaimPolicy: determines what happens to the Persistent Volume when it is released from its claim. The options are:
    - **Retain**: The Persistent Volume is retained and can be reused by another claim.
    - **Recycle**: The Persistent Volume is scrubbed and made available for reuse.
    - **Delete**: The Persistent Volume is deleted along with the underlying storage resource.


    ```bash
    kubectl apply -f pv-def.yml
    ```
    You can check the status of the Persistent Volume with:

    ```bash
    kubectl get persistentvolumes
    kubectl describe persistentvolume my-pv
    ```
    To delete a Persistent Volume:

    ```bash
    kubectl delete persistentvolume my-pv
    ```

3. **Persistent Volume Claims:**
    Persistent Volume Claims (PVC) are used to request storage resources from the cluster. They allow users to specify the size and access mode of the storage they need without needing to know the details of the underlying storage system.

    Every Persistent Volume Claim is associated with a Persistent Volume, which provides the actual storage resources. When a PVC is created, Kubernetes will try to find a matching PV that satisfies the request. If a suitable PV is found, it will be bound to the PVC.

    one to one relationship between a Persistent Volume and a Persistent Volume Claim. A Persistent Volume can be bound to only one Persistent Volume Claim at a time, and a Persistent Volume Claim can be bound to only one Persistent Volume.



    To create a Persistent Volume Claim, you can use the following YAML definition:

    ```yaml
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: my-pvc
    spec:
      accessModes:
        - ReadWriteOnce # Access mode for the claim
      resources:
        requests:
          storage: 1Gi # Size of the claim
    ```

    To create the Persistent Volume Claim, save the above YAML to a file (e.g., `pvc-def.yml`) and apply it:

    ```bash
    kubectl apply -f pvc-def.yml
    ```

    You can check the status of the Persistent Volume Claim with:

    ```bash
    kubectl get persistentvolumeclaims
    kubectl describe persistentvolumeclaim my-pvc
    ```

    To delete a Persistent Volume Claim:

    ```bash
    kubectl delete persistentvolumeclaim my-pvc
    ```

    Once we create a PVC use it in a POD definition file by specifying the PVC Claim name under persistentVolumeClaim section in the volumes section like this:
    ```yaml
        apiVersion: v1
    kind: Pod
    metadata:
      name: mypod
    spec:
      containers:
        - name: myfrontend
          image: nginx
          volumeMounts:
          - mountPath: "/var/www/html"
            name: mypd
      volumes:
        - name: mypd
          persistentVolumeClaim:
            claimName: myclaim
    ```

    The same is true for ReplicaSets or Deployments. Add this to the pod template section of a Deployment on ReplicaSet.

4. **Storage Classes:**
    Storage Classes are used to define different types of storage available in the cluster. They allow administrators to specify the characteristics of the storage, such as performance, availability, and replication. Users can then request storage using a specific Storage Class when creating Persistent Volume Claims.

    Dynamic provisioning is a feature in Kubernetes that allows Persistent Volume Claims to automatically create Persistent Volumes based on the specified Storage Class. When a PVC is created with a specific Storage Class, Kubernetes will dynamically provision a PV that matches the request.
    This eliminates the need for administrators to manually create Persistent Volumes for each claim, making it easier to manage storage resources in the cluster.
    
    To create a Storage Class, you can use the following YAML definition:

    ```yaml
    apiVersion: storage.k8s.io/v1
    kind: StorageClass
    metadata:
      name: my-storage-class
    provisioner: kubernetes.io/aws-ebs # Provisioner for AWS EBS
    parameters:
      type: gp2 # Type of EBS volume
      fsType: ext4 # Filesystem type for the volume
    reclaimPolicy: Retain # Policy for reclaiming the volume
    ```

    To create the Storage Class, save the above YAML to a file (e.g., `storage-class-def.yml`) and apply it:

    ```bash
    kubectl apply -f storage-class-def.yml
    ```

    You can check the status of the Storage Class with:

    ```bash
    kubectl get storageclasses
    kubectl describe storageclass my-storage-class
    ```

    To delete a Storage Class:

    ```bash
    kubectl delete storageclass my-storage-class
    ```

5. **StatefulSets:**
    StatefulSets are used to manage stateful applications in Kubernetes. They provide a way to deploy and manage applications that require stable network identities, persistent storage, and ordered deployment and scaling. StatefulSets are useful for applications like databases, message queues, and other stateful services.

    To create a StatefulSet, you can use the following YAML definition:

    ```yaml
    apiVersion: apps/v1
    kind: StatefulSet
    metadata:
      name: my-statefulset
    spec:
      serviceName: my-service # Service to manage network identities, headless service 
      replicas: 3 # Number of replicas
      selector:
        matchLabels:
          app: my-app # Select pods with this label
      template:
        metadata:
          labels:
            app: my-app
        spec:
          containers:
            - name: my-container
              image: nginx
              volumeMounts:
                - name: my-volume
                  mountPath: /data # Mount path for the volume
      volumeClaimTemplates:
        - metadata:
            name: my-volume # Name of the volume claim template
          spec:
            accessModes:
              - ReadWriteOnce # Access mode for the claim
            resources:
              requests:
                storage: 1Gi # Size of the claim
    ```

    To create the StatefulSet, save the above YAML to a file (e.g., `statefulset-def.yml`) and apply it:

    ```bash
    kubectl apply -f statefulset-def.yml
    ```

    You can check the status of the StatefulSet with:

    ```bash
    kubectl get statefulsets
    kubectl describe statefulset my-statefulset
    ```

    To delete a StatefulSet:

    ```bash
    kubectl delete statefulset my-statefulset
    ```

    Ordered deployment and scaling are key features of StatefulSets. When you scale a StatefulSet, Kubernetes will create or delete pods in the order specified by their ordinal index (e.g., `my-statefulset-0`, `my-statefulset-1`, etc.). This ensures that the pods are created and deleted in a predictable order, which is important for stateful applications.

    Orinal index is a unique identifier assigned to each pod in a StatefulSet. It is used to maintain the order of pods and their associated resources. The ordinal index is appended to the pod name, allowing you to identify each pod uniquely (e.g., `my-statefulset-0`, `my-statefulset-1`, etc.).
    The `serviceName` field in the StatefulSet spec is used to specify a headless service that manages the network identities of the pods. This allows each pod to have a stable DNS name that can be used to access it, even if the pod is rescheduled or restarted.

    Headless services are a special type of service that do not have a cluster IP. They are used to manage the network identities of StatefulSet pods, allowing them to be accessed by their stable DNS names. Headless services are created by specifying `clusterIP: None` in the service definition.

    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: my-service
    spec:
      clusterIP: None # Headless service, no cluster IP
      selector:
        app: my-app # Select pods with this label
      ports:
        - protocol: TCP
          port: 80 # Port exposed by the service
          targetPort: 80 # Port on the pod to forward traffic to
    ```

    This allows each pod in the StatefulSet to be accessed by its stable DNS name, such as `my-statefulset-0.my-service.default.svc.cluster.local`.

    ServiceName is mentioned in StatefulSet spec to manage network identities, which allows each pod to have a stable DNS name that can be used to access it, even if the pod is rescheduled or restarted.

    ```yaml
    spec:
      serviceName: my-service # Service to manage network identities
    ```

    This allows each pod in the StatefulSet to be accessed by its stable DNS name, such as `my-statefulset-0.my-service.default.svc.cluster.local`.

    VolumeClaimTemplates are used in StatefulSets to define the persistent storage requirements for each pod. They allow you to specify the storage class, access mode, and size of the persistent volume that will be created for each pod in the StatefulSet.

    ```yaml
    volumeClaimTemplates:
      - metadata:
          name: my-volume # Name of the volume claim template
        spec:
          accessModes:
            - ReadWriteOnce # Access mode for the claim
          resources:
            requests:
              storage: 1Gi # Size of the claim
    ```

    This ensures that each pod in the StatefulSet has its own persistent volume that can be used to store stateful data.




## **Security**
1. **Authentication, Authorization, and Admission Control:**
    - **Authentication**: The process of verifying the identity of a user or service trying to access the Kubernetes API. Kubernetes supports various authentication methods, including certificates, tokens, and external authentication providers.
    - **Authorization**: The process of determining whether a user or service has permission to perform a specific action on a Kubernetes resource. Kubernetes supports Role-Based Access Control (RBAC), ABAC, and Node authorization for managing permissions.
    - **Admission Control**: A mechanism that intercepts requests to the Kubernetes API server before they are persisted in the cluster. Admission controllers can enforce policies, validate requests, and modify resources before they are created or updated.

    TLS Encryption is used to secure communication between the Kubernetes API server and clients. It ensures that data transmitted over the network is encrypted and protected from eavesdropping or tampering.
    
    User Access:
    K8s does not manage user accounts directly. Instead, it relies on external authentication providers (like LDAP, OIDC, etc.) or uses certificates and tokens for authentication. Users can be authenticated using client certificates, bearer tokens, or external identity providers.

2. **Authentication Mechanisms:**
    Kubernetes supports several authentication mechanisms to verify the identity of users and services accessing the API server. The most common methods include:
      Static Password File
      Static Token File
      Certificate-based Authentication
      Identity Services (OIDC, LDAP, Kerberos, etc.)

    Static Password File: A file containing usernames and passwords for authentication. This method is not recommended for production use due to security concerns.

    ```csv
    username,password,uid,gid
    user1,password1,1000,1000
    user2,password2,1001,1001
    ```

    --basic-auth-file=/path/to/authfile.csv is used to specify the path to the static password file for authentication. This is used in the API server configuration to enable basic authentication using the provided username and password.
    
    /etc/kubernetes/manifests/kube-apiserver.yaml has the API server configuration, including the authentication methods and admission controllers to be used.
  
    ```bash
    curl -v -k https://master:6443/api/v1/pods --u "user1:password1"
    ```
    
    Static Token File: A file containing bearer tokens for authentication. This method is also not recommended for production use due to security concerns.

    ```csv
    token,uid,gid,username
    token1,1000,1000,user1
    token2,1001,1001,user2
    ```

    --token-auth-file=/path/to/tokenfile.csv is used to specify the path to the static token file for authentication. This is used in the API server configuration to enable token-based authentication using the provided tokens.

    ```bash
    curl -v -k https://master:6443/api/v1/pods --headers "Authorization: Bearer token1"
    ```

3. **KubeConfig:**
    The kubeconfig file is used to configure access to the Kubernetes cluster. It contains information about the cluster, user credentials, and context settings. The kubeconfig file is typically located at `~/.kube/config` and can be used with the `kubectl` command-line tool to interact with the cluster.

    You can create a kubeconfig file manually or use the `kubectl config` command to manage contexts, users, and clusters.

    Without kubeconfig, you can still access the Kubernetes API server using curl or other HTTP clients by providing the necessary authentication credentials (like client certificates or bearer tokens) directly in the request headers.

    ```bash
    curl -v -k https://master:6443/api/v1/pods --cert /path/to/client.crt --key /path/to/client.key --cacert /path/to/ca.crt
    ```
    OR
    ```bash
    kubectl get pods --server=https://master:6443 --certificate-authority=/path/to/ca.crt --client-certificate=/path/to/client.crt --client-key=/path/to/client.key
    ```
    These approaches are tedious and error-prone, especially when managing multiple clusters or users. The kubeconfig file simplifies this process by allowing you to define multiple contexts, users, and clusters in a single file.

    Usinf kubeconfig file this becomes easy:
    ```bash
    kubectl get pods --kubeconfig=/path/to/kubeconfig
    ```

    Cluster, user, and context are three key components of a kubeconfig file:
    - **Cluster**: Represents a Kubernetes cluster, including its API server address and certificate authority information. It defines how to connect to the cluster.
    - **User**: Represents a user or service account that can access the Kubernetes cluster. It includes authentication credentials, such as client certificates or bearer tokens.
    - **Context**: Represents a combination of a cluster and a user. It defines the default cluster and user to use when executing `kubectl` commands. You can switch between contexts to interact with different clusters or users.

    Example of a kubeconfig file:
    ```yaml
    apiVersion: v1
    kind: Config
    current-context: my-user@my-cluster
    clusters:
      - name: my-cluster
        cluster:
          server: https://master:6443
          certificate-authority: /path/to/ca.crt
          certificate-authority-data: <base64-encoded-ca-cert> # optional, if you want to embed the CA cert directly
    users:
      - name: my-user
        user:
          client-certificate: /path/to/client.crt
          client-key: /path/to/client.key
    contexts:
      - name: my-user@my-cluster
        context:
          cluster: my-cluster
          user: my-user
          namespace: default # optional, default namespace to use
    ```

    ```bash
    kubectl config view # View the current kubeconfig file
    kubectl config view --kubeconfig=/path/to/kubeconfig # View a specific kubeconfig file
    kubectl config use-context my-user@my-cluster # Switch to a specific context
    ```

    To use kubeconfig:
    Option 1:
      Add the `my-kube-config` file to the KUBECONFIG environment variable.

      Open your shell configuration file:
      `vi ~/.bashrc`
      
      Add the following line to export the variable:
      `export KUBECONFIG=/root/my-kube-config`
      
      Apply the Changes:

      Reload the shell configuration to apply the changes in the current session:

      `source ~/.bashrc`
  

4. **Authorization Mechanisms:**
    Kubernetes supports several authorization mechanisms to control access to resources in the cluster. The most common methods include:
    - **Role-Based Access Control (RBAC)**: A method of regulating access to resources based on the roles assigned to users or service accounts. RBAC allows you to define roles with specific permissions and bind them to users or service accounts.
    - **Attribute-Based Access Control (ABAC)**: A method of regulating access based on attributes associated with users, resources, and actions. ABAC allows you to define policies that specify which attributes must match for a user to access a resource.
    - **Node Authorization**: A method of authorizing requests made by nodes in the cluster. It ensures that nodes can only access resources they are allowed to manage.
    - **Webhook Authorization**: A method of authorizing requests by calling an external webhook service. This allows you to implement custom authorization logic based on your specific requirements.
    - **AlwaysAllow**: A simple authorization mode that allows all requests to pass through without any checks. This is not recommended for production use as it does not enforce any access control.
    - **AlwaysDeny**: A simple authorization mode that denies all requests. This is useful for testing and debugging purposes but should not be used in production environments.

    RBAC is the most commonly used authorization mechanism in Kubernetes. It allows you to define roles with specific permissions and bind them to users or service accounts.

    To create a Role, you can use the following YAML definition:

    ```yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: Role
    metadata:
      name: my-role
      namespace: <namespace-name>
    rules:
      - apiGroups: [""]
        resources: ["pods"]
        verbs: ["get", "list", "watch"] # Allowed actions on pods
        resourceNames: ["my-pod"] # Optional, specify a specific pod
    ```

    To create the Role, save the above YAML to a file (e.g., `role-def.yml`) and apply it:

    ```bash
    kubectl apply -f role-def.yml
    ```

    You can check the status of the Role with:

    ```bash
    kubectl get roles --namespace=<namespace-name>
    kubectl describe role my-role --namespace=<namespace-name>
    ```

    To delete a Role:

    ```bash
    kubectl delete role my-role --namespace=<namespace-name>
    ```

    To bind the Role to a user or service account, you can create a RoleBinding:

    ```yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    metadata:
      name: my-role-binding
      namespace: <namespace-name>
    subjects:
      - kind: User # or ServiceAccount
        name: my-user # Name of the user or service account
        apiGroup: rbac.authorization.k8s.io
    roleRef:
      kind: Role
      name: my-role # Name of the Role to bind
      apiGroup: rbac.authorization.k8s.io
    ```

    ```bash
    kubectl apply -f role-binding-def.yml
    kubectl get rolebindings --namespace=<namespace-name>
    kubectl describe rolebinding my-role-binding --namespace=<namespace-name>
    kubectl delete rolebinding my-role-binding --namespace=<namespace-name>
    ```

    Check Access:
    To check if a user or service account has access to a resource, you can use the `kubectl auth can-i` command:

    ```bash
    kubectl auth can-i get pods --namespace=<namespace-name> --as=my-user
    kubectl auth can-i create pods --namespace=<namespace-name> --as=my-user
    ```
    
    ```bash
    kubectl describe pod kube-apiserver-controlplane -n kube-system
    # or
    ps -aux | grep authorization
    ```
    To check which authorization mode is being used by the API server, you can look for the `--authorization-mode` flag in the API server configuration file (usually located at `/etc/kubernetes/manifests/kube-apiserver.yaml`).

    Roles and RoleBindings are namespace-scoped resources, meaning they apply to a specific namespace. If you want to create cluster-wide roles and bindings, you can use ClusterRoles and ClusterRoleBindings.

    ```bash
    kubectl api-resources --namespaced=true # List all namespaced resources
    kubectl api-resources --namespaced=false # List all cluster-scoped resources
    ```

5. **Admission Control:**
    Admission controllers are plugins that intercept requests to the Kubernetes API server before they are persisted in the cluster. They can enforce policies, validate requests, and modify resources before they are created or updated. Admission controllers are used to implement security policies, resource quotas, and other custom logic.

    Some common admission controllers include:
    - **NamespaceLifecycle**: Ensures that namespaces are created and deleted properly.
    - **LimitRanger**: Enforces resource limits on pods and containers.
    - **ServiceAccount**: Automatically creates and manages service accounts for pods.
    - **NodeRestriction**: Restricts nodes from modifying their own resources.
    - **PodSecurityPolicy**: Enforces security policies for pods.

    To enable admission controllers, you can specify them in the API server configuration file (usually located at `/etc/kubernetes/manifests/kube-apiserver.yaml`) using the `--enable-admission-plugins` flag.

    ```yaml
    spec:
      containers:
        - name: kube-apiserver
          command:
            - kube-apiserver
            - --enable-admission-plugins=NamespaceLifecycle,LimitRanger,ServiceAccount,NodeRestriction,PodSecurityPolicy # Enable specific admission controllers
            - --disable-admission-plugins=DefaultStorageClass # Disable specific admission controllers if needed
    ```

    You can check the status of admission controllers by looking at the API server logs or by checking the configuration file.

    Some common use cases for admission controllers where RBAC is not sufficient include:
    - Enforcing security policies for pods, such as requiring specific labels or annotations.
    - Validating resource requests to ensure they meet certain criteria, such as minimum or maximum resource limits.
    - Automatically injecting sidecar containers into pods for logging or monitoring purposes.
    - Enforcing naming conventions for resources, such as requiring specific prefixes or suffixes in resource names.
    - Automatically creating or modifying resources based on specific conditions, such as creating a ConfigMap when a pod is created.
    - Implementing custom logic for resource management, such as automatically scaling deployments based on resource usage.
    - Enforcing network policies to control traffic flow between pods and services.
    - Allowing or denying access to specific resources based on user roles or permissions.
    - Allowing or denying access to specific namespaces based on user roles or permissions.
    - Allowing or denying access to public container repositories.
    - Enforcing security policies for container images, such as requiring signed images or specific image registries.

    Pre built admission controllers are provided by Kubernetes, and you can also create custom admission controllers using the Kubernetes API. Custom admission controllers can be implemented as webhooks that receive requests from the API server and return responses indicating whether the request should be allowed or denied.

    Pre-built admission controllers are:
    - AlwaysPullImages: Ensures that images are always pulled from the registry before being used in a pod.
    - DefaultStorageClass: Automatically assigns a default storage class to Persistent Volume Claims that do not specify one.
    - EventRateLimit: Limits the rate of events generated by the API server to prevent excessive load.
    - NameSpaceExists: Ensures that namespaces exist before allowing operations on them.
    - NameSpaceAutoProvision: Automatically provisions namespaces based on specific criteria. Not enabled by default.
    etc.

    Note that the NamespaceExists and NamespaceAutoProvision admission controllers are deprecated and now replaced by NamespaceLifecycle admission controller.


    ```bash
    cat /etc/kubernetes/manifests/kube-apiserver.yaml
    # or
    ps -ef | grep kube-apiserver | grep admission-plugins
    # or
    kubectl get pods -n kube-system
    kubectl exec -it kube-apiserver-controlplane -n kube-system -- kube-apiserver --help | grep 'enable-admission-plugins'
    ```
    This command will show the API server configuration, including the enabled admission controllers.
    
    You can also check the API server logs for information about admission controllers and their actions.
    ```bash
    journalctl -u kubelet -f
    ```

    Validating Admission Controllers are a type of admission controller that validate requests before they are persisted in the cluster. They can enforce policies, validate resource requests, and ensure that resources meet specific criteria.

    Mutating Admission Controllers are a type of admission controller that can modify requests before they are persisted in the cluster. They can automatically inject sidecar containers, add labels or annotations, and modify resource specifications based on specific conditions.

    MutatingAdmissionWebhook and ValidatingAdmissionWebhook are two types of admission controllers that allow you to implement custom logic for validating and mutating requests. They can be used to enforce security policies, validate resource requests, and modify resources based on specific conditions.
    To use these admission controllers, you need to create a webhook service that implements the validation or mutation logic and configure the API server to call the webhook for specific resources.

6. **API Deprecation**
    API deprecation is a process in Kubernetes where older API versions are marked as deprecated and eventually removed in future releases. This allows users to transition to newer API versions while maintaining backward compatibility for a certain period.

    To check for deprecated APIs in your cluster, you can use the following command:

    ```bash
    kubectl get --raw /api | jq '.versions[] | select(.deprecated == true) | .version'
    ```
    This command retrieves the list of API versions and filters out the deprecated ones using `jq`.


    You have to install `kubectl convert` plugin to convert resources from one API version to another. This plugin is not included in the default `kubectl` installation, so you need to install it separately.

    ```bash
    kubectl convert -f <old-api-def.yml> --output-version=<new-api-version>
    ```
    The `kubectl convert` command is used to convert Kubernetes resources from one API version to another. It can be useful when migrating resources from a deprecated API version to a newer one.

    ```bash
    kubectl proxy 8001&
    curl http://localhost:8001/apis/authorization.k8s.io/ # check preferred API version
    curl http://localhost:8001/apis/authorization.k8s.io/v1beta1/ # check deprecated API version
    ```
    The `kubectl proxy` command starts a local HTTP proxy that allows you to access the Kubernetes API server. You can specify a port (e.g., 8001) to listen on, and then use `curl` to make requests to the API server through the proxy.

7. **Custom Resource Definitions (CRDs):**
    Custom Resource Definitions (CRDs) allow you to extend the Kubernetes API by defining your own custom resources. CRDs enable you to create, manage, and interact with resources that are not part of the default Kubernetes API.

    To create a CRD, you can use the following YAML definition:

    ```yaml
    apiVersion: apiextensions.k8s.io/v1
    kind: CustomResourceDefinition
    metadata:
      name: myresources.mygroup.example.com # Name of the CRD
    spec:
      group: mygroup.example.com # Group for the CRD
      names:
        plural: myresources # Plural name for the resource
        singular: myresource # Singular name for the resource
        kind: MyResource # Kind of the resource
        shortNames:
          - mr # Short name for the resource
      scope: Namespaced # Scope of the resource (Namespaced or Cluster)
      versions:
        - name: v1 # Version of the resource
          served: true # Whether this version is served by the API server
          storage: true # Whether this version is used for storage
          schema:
            openAPIV3Schema:
              type: object
              properties:
                spec:
                  type: object
                  properties:
                    field1:
                      type: string # Define fields for the custom resource
                    field2:
                      type: integer
    ```

    To create the CRD, save the above YAML to a file (e.g., `crd-def.yml`) and apply it:

    ```bash
    kubectl apply -f crd-def.yml
    ```

    You can check the status of the CRD with:

    ```bash
    kubectl get crds
    kubectl describe crd myresources.mygroup.example.com
    ```

    To delete a CRD:

    ```bash
    kubectl delete crd myresources.mygroup.example.com
    ```

8. **Operators:**
    Operators are a way to extend Kubernetes functionality by automating the management of complex applications. They use custom resources and controllers to manage the lifecycle of applications, including deployment, scaling, and updates.

    Operators can be built using the Operator SDK, which provides tools and libraries for creating operators in various programming languages (Go, Ansible, Helm, etc.).

    To create an operator, you typically define a custom resource that represents the application you want to manage and implement a controller that watches for changes to that resource and takes appropriate actions.

    Example of a custom resource definition for an operator:

    ```yaml
    apiVersion: mygroup.example.com/v1
    kind: MyApp
    metadata:
      name: myapp-instance
    spec:
      replicas: 3 # Number of replicas for the application
      image: myapp-image:latest # Docker image for the application
      config:
        setting1: value1 # Configuration settings for the application
        setting2: value2
    ```

    You can then create a controller that watches for changes to `MyApp` resources and manages the deployment of the application accordingly.

## **Helm**
    Helm is a package manager for Kubernetes that simplifies the deployment and management of applications on Kubernetes clusters. It allows you to define, install, and upgrade applications using Helm charts, which are collections of YAML files that describe the resources needed for an application.

    ```bash
    # identify the OS
    uname -s
    cat /etc/*release*
    ```

    Refer to the [Helm installation guide](https://helm.sh/docs/intro/install/) for detailed instructions on how to install Helm on your system.

    After installing Helm, you can verify the installation by checking the version:

    ```bash
    helm version
    ```

    Helm uses a client-server architecture, where the Helm client interacts with the Kubernetes API server to manage resources. The Helm server (Tiller) is responsible for managing the state of the deployed applications.
    However, starting from Helm 3, Tiller has been removed, and Helm now directly interacts with the Kubernetes API server.

    Helm charts are packages of pre-configured Kubernetes resources that can be easily deployed and managed. They consist of a directory structure containing YAML files, templates, and metadata.

    Helm Search
    You can search for available Helm charts using the `helm search` command. For example, to search for charts related to Nginx:

    ```bash
    helm search hub nginx
    ```
    This command searches the Helm Hub for charts related to Nginx. You can also search in specific repositories using `helm search repo <repo-name>`.

    Helm Repositories
    Helm repositories are collections of Helm charts that can be shared and installed. You can add repositories to your Helm client using the `helm repo add` command. For example, to add the official Helm stable repository:

    ```bash
    helm repo add stable https://charts.helm.sh/stable
    helm repo add bitnami https://charts.bitnami.com/bitnami
    ```

    After adding a repository, you can update the local cache of available charts using:

    ```bash
    helm repo update
    helm repo list
    helm repo search <package-name>
    ```

    Helm Install
    To install a Helm chart, you can use the `helm install` command. For example, to install the Nginx chart from the stable repository:

    ```bash
    helm install <release-name> <repo-name>/<chart-name> --namespace <namespace>
    ```

    Replace `<release-name>` with a name for the release, `<repo-name>` with the name of the repository (e.g., `stable`), and `<chart-name>` with the name of the chart (e.g., `nginx`).

    You can also specify additional options, such as values for configuration parameters, using the `--set` flag or by providing a values file with the `-f` flag:

    ```bash
    helm install my-nginx stable/nginx --namespace my-namespace --set service.type=LoadBalancer
    ```
    This command installs the Nginx chart with a LoadBalancer service type in the specified namespace.

    Helm List
    To list the installed Helm releases in a specific namespace, you can use the `helm list` command:
    ```bash
    helm list --namespace <namespace>
    ```
    This command shows the installed releases in the specified namespace. You can also use `helm list --all-namespaces` to list releases across all namespaces.

    Helm Uninstall
    To uninstall a Helm release, you can use the `helm uninstall` command:
    ```bash
    helm uninstall <release-name> --namespace <namespace>
    ```
    Replace `<release-name>` with the name of the release you want to uninstall and `<namespace>` with the namespace where the release is installed.

    Helm Pull
    If you want to download a Helm chart without installing it, you can use the `helm pull` command. This is useful for inspecting the chart or modifying it before installation:

    ```bash
    helm pull <repo-name>/<chart-name> --version <version> --untar
    ```
    This command downloads the specified chart from the repository and extracts its contents into a directory.
    After pulling the chart, you can inspect its contents, modify the values file, or customize the templates before installing it.

    ```bash
    helm install <release-name> ./<chart-directory> --namespace <namespace>
    ```

## **Kustomize**
    Kustomize is a tool for customizing Kubernetes YAML configurations. It allows you to create overlays, patches, and transformations to modify existing Kubernetes resources without changing the original files. Kustomize is built into `kubectl`, so you can use it directly with `kubectl` commands.

    To use Kustomize, you need to create a `kustomization.yaml` file that defines the resources you want to customize and any patches or overlays you want to apply.

    Example of a `kustomization.yaml` file:

    ```yaml
    apiVersion: kustomize.config.k8s.io/v1beta1
    kind: Kustomization
    resources:
      - deployment.yaml # Original resource file
      - service.yaml # Original resource file
    patchesStrategicMerge:
      - patch.yaml # Patch file to apply changes
    ```

    You can then apply the customization using the following command:

    ```bash
    kubectl apply -k .
    ```
    This command applies the customizations defined in the `kustomization.yaml` file to the resources specified in the `resources` field.

    ```bash
    kustomize build . | kubectl apply -f -
    ```
    To apply the customizations defined in the `kustomization.yaml` file, you can use the `kustomize build` command to generate the final YAML output and then pipe it to `kubectl apply`.

    









## Cleaning Up

When you're finished experimenting, you can clean up the resources:

2.  **Delete your pod:**
    ```bash
    kubectl delete -f pod-def.yml
    # or
    # kubectl delete pod my-pod
    ```
3.  **Delete the Kind cluster:**
    This command will remove the local Kubernetes cluster created by Kind.

    ```bash
    kind delete cluster
    ```

This concludes the basic setup and teardown for a local Kubernetes environment using Kind.