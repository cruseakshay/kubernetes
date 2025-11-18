# CKAD Hands-On Practice Guide

This guide is structured according to the official CKAD curriculum. Each section includes hands-on tasks and command examples for practice.

## Alias Setup
To simplify command usage, set up the following aliases in your shell configuration file (e.g., `.bashrc` or `.zshrc`):

```bash
alias k='kubectl'
```

---

## 1. Core Concepts
- Create, view, and delete Pods
  - Pod with init containers
  - Pod with multiple containers
- Practice using imperative and declarative commands
- Understand Pod status and troubleshooting

### Tasks

#### Namespace Management
- create namespace <namespace>  
    <details>
    <summary>show</summary>
    
    ```bash
    kubectl create namespace <namespace>
    ```
    </details>
- set default namespace to <namespace>
    <details>
    <summary>show</summary>

    ```bash
    kubectl config set-context --current --namespace=<namespace>
    ```
    </details>

#### Basic Pod Operations
- Create a Pod using `kubectl run` with image nginx called nginx on this namespace
    <details>
    <summary>show</summary>

    ```bash
    kubectl run nginx --image=nginx --restart=Never
    ```
    </details>
- Create a Pod from a YAML file (nginx.yaml)
    <details>
    <summary>show</summary>

    ```bash
    kubectl run nginx --image=nginx --restart=Never -o yaml --dry-run=client > nginx.yaml
    kubectl apply -f nginx.yaml
    ```
    </details>
- Create nginx pod and expose traffic on port 80
    <details>
    <summary>show</summary>

    ```bash
    kubectl run nginx --image=nginx --restart=Never --port=80 
    # or
    kubectl expose pod nginx --port=80 --target-port=80 --type=ClusterIP
    ```
    </details>
- Create nginx pod with 1.23 version and then update it to 1.24
    <details>
    <summary>show</summary>

    ```bash
    kubectl run nginx --image=nginx:1.23 --restart=Never
    kubectl set image pod/nginx nginx=nginx:1.24
    ```
    </details>
- Delete a Pod (nginx)
    <details>
    <summary>show</summary>

    ```bash
    kubectl delete pod nginx
    ```
    </details>

#### Multi-Container Pods
- Create a Pod with an Init Container
    <details>
    <summary>show</summary>

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: nginx-with-init
    spec:
      initContainers:
      - name: init-myservice
        image: busybox
        command: ['sh', '-c', 'echo Initializing...']
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
    ```

    ```bash
    kubectl apply -f nginx-with-init.yaml
    ```
    </details>
- Create a Pod with multiple containers
    <details>
    <summary>show</summary>
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
        name: multi-container-pod
    spec:
        containers:
        - name: nginx
          image: nginx
          ports:
          - containerPort: 80
        - name: busybox
          image: busybox
          command: ['sh', '-c', 'while true; do echo Hello from Busybox; sleep 5; done']
    ``` 

    ```bash
    kubectl apply -f multi-container-pod.yaml
    ```
    </details>
- Multi Container: Create a Pod with two containers (nginx and busybox)
    <details>
    <summary>show</summary>

    ```bash
    kubectl run multi-container --image=nginx --restart=Never -o yaml --dry-run=client > multi-container.yaml
    ```
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: multi-container
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
      - name: busybox
        image: busybox
        command: ['sh', '-c', 'while true; do echo Hello from Busybox; sleep 5; done']
    ```
    </details>

#### Labels and Annotations
- Create a Pod with a specific label
    <details>
    <summary>show</summary>

    ```bash
    kubectl run nginx --image=nginx --restart=Never --labels="app=web,env=production"
    ```

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: nginx
      labels:
        app: web
        env: production
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
    ``` 

    ```bash
    kubectl apply -f nginx-with-label.yaml
    ```

    </details>
- Change the labels of pod 'nginx' from app=v1 to be app=v2
    <details>
    <summary>show</summary>

    ```bash
    kubectl run nginx --image=nginx --restart=Never --labels="app=v1"
    kubectl label pod nginx app=v2 --overwrite
    
    ```
    </details>
- Add a new label tier=web to all pods having 'app=v2' or 'app=v1' labels
    <details>
    <summary>show</summary>

    ```bash
    kubectl label pods -l 'app in (v2,v1)' tier=web --overwrite

    ```
    </details>
- Remove the 'app' label from the pods nginx1, nginx2, and nginx3
    <details>
    <summary>show</summary>

    ```bash
    kubectl label pods nginx1 nginx2 nginx3 app-
    ```
    </details>
- Add an annotation 'owner: marketing' to all pods having 'app=v2' label
    <details>
    <summary>show</summary>

    ```bash
    kubectl annotate pods -l app=v2 owner=marketing --overwrite
    ```
    </details>
- Check the annotations for pod nginx1
    <details>
    <summary>show</summary>

    ```bash
    kubectl get pod nginx1 -o jsonpath='{.metadata.annotations}'
    # or
    kubectl annotate pod nginx1 --list
    ```
    </details>
- Remove the annotations for present pods
    <details>
    <summary>show</summary>

    ```bash
    kubectl annotate pods --all owner-
    # or
    kubectl annotate pods -l app=v2 owner-
    ```
    </details>

#### Node Scheduling
- nodeSelector: Create a pod that will be deployed to a Node that has the label 'accelerator=nvidia-tesla-p100'
    <details>
    <summary>show</summary>
    ```bash
    kubectl get nodes --show-labels # Check available node labels
    kubectl label nodes <your-node-name> accelerator=nvidia-tesla-p100 # Label a node
    ```
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: gpu-pod
    spec:
      containers:
      - name: gpu-container
        image: nvidia/cuda:11.0-base
      nodeSelector:
        accelerator: nvidia-tesla-p100
    ```

    ```bash
    kubectl apply -f gpu-pod.yaml
    ```
    </details>
- Taint a node with key tier and value frontend with the effect NoSchedule. Then, create a pod that tolerates this taint.
    <details>
    <summary>show</summary>

    ```bash
    kubectl taint nodes <your-node-name> tier=frontend:NoSchedule
    ```
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: tolerating-pod
    spec:
      containers:
      - name: nginx
        image: nginx
      tolerations:
      - key: "tier"
        operator: "Equal"
        value: "frontend"
        effect: "NoSchedule"
    ```

    ```bash
    kubectl apply -f tolerating-pod.yaml
    ```
    </details>
- Create a pod that will be placed on node controlplane. Use nodeSelector and tolerations.
    <details>
    <summary>show</summary>

    ```bash
    kubectl get nodes --show-labels # Check available node labels
    ```
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: controlplane-pod
    spec:
      containers:
      - name: nginx
        image: nginx
      nodeSelector:
        kubernetes.io/hostname: controlplane
      tolerations:
      - key: "node-role.kubernetes.io/control-plane"
        operator: "Exists"
        effect: "NoSchedule"
    ```

    ```bash
    kubectl apply -f controlplane-pod.yaml
    ```
    </details>
#### Additional Practice
- Experiment with `kubectl exec` to run commands in a Pod
- Create a busybox pod (using kubectl command) that runs the command "env" and check output
- Show all labels of the pods

---

## 2. Configuration
- ConfigMaps and Secrets
- Environment variables and ConfigMap/Secret mounting
- Resource requests and limits
- Service accounts and RBAC basics

### Tasks

#### ConfigMaps and Secrets
- Create and use a ConfigMap
    <details>
    <summary>show</summary>

    ```bash
    kubectl create configmap my-config --from-literal=key1=value1 --from-literal=key2=value2
    ```
    </details>
- Create and use a Secret
    <details>
    <summary>show</summary>

    ```bash
    kubectl create secret generic my-secret --from-literal=secret1=value1 --from-literal=secret2=value2
    ```
    </details>


#### Resource Management
- Create Quota for created namespace, e.g. 1 CPU and 1Gi memory and 2 Pods
- Set resource requests and limits in a Pod

---

## 3. Multi-Container Pods
- Sidecar, Ambassador, and Adapter patterns

### Tasks

#### Container Patterns
- Create a Pod with two containers (sidecar)

#### Volume Sharing
- Share data between containers using a volume

---

## 4. Observability
- Liveness and readiness probes
- Logging and monitoring basics

### Tasks

#### Health Checks
- Add liveness and readiness probes to a Pod

#### Logging and Monitoring
- View logs for a Pod

---

## 5. Pod Design
- Labels, selectors, and annotations
- Deployments, ReplicaSets, and rolling updates
- Jobs and CronJobs

### Tasks

#### Label Selectors and Filtering
- Get only the 'app=v2' pods
    <details>
    <summary>show</summary>

    ```bash
    kubectl get pods -l app=v2
    ```
    </details>
- Get pod with label 'app=v2' and not 'tier=frontend' pods
    <details>
    <summary>show</summary>

    ```bash
    kubectl get pods -l app=v2,tier!=frontend
    # or
    kubectl get po -l 'app in (v2), tier notin (frontend)'
    # or
    kubectl get pods --selector='app=v2,tier!=frontend' 
    ```
    </details>

#### Deployments and ReplicaSets
- Create a Deployment
- Scale a Deployment
- Perform a rolling update
- Use labels and selectors to filter resources

Exercise:
- Create a deployment with image nginx:1.18.0, called nginx, having 2 replicas, defining port 80 as the port that this container exposes (don't create a service for this deployment)
  <details>
    <summary>show</summary>
    
    ```bash
    kubectl create deployment nginx --image=nginx:1.18.0 --replicas=2 --port=80
    ```
  </details>
- Update the nginx image to nginx:1.19.8
  <details>
    <summary>show</summary>
    
    ```bash
    kubectl set image deployment/nginx nginx=nginx:1.19.8
    # alternatively
    kubectl edit deployment nginx
    ```
  </details>
- Check rollout status
  <details>
    <summary>show</summary>
    
    ```bash
    kubectl rollout status deployment/nginx
    ```
  </details>
- Undo the latest rollout and verify that new pods have the old image (nginx:1.18.0)
  <details>
    <summary>show</summary>
    
    ```bash
    kubectl rollout undo deployment/nginx
    kubectl get pods -l app=nginx -o jsonpath='{.items[*].spec.containers[*].image}'
    ```
  </details>
- Do an on-purpose update of the deployment with a wrong image nginx:1.91
  <details>
    <summary>show</summary>
    ```bash
    kubectl set image deployment/nginx nginx=nginx:1.91
    ```
  </details>
- Check the status of the deployment and pods
  <details>
    <summary>show</summary> 
    ```bash
    kubectl get deployment nginx
    kubectl get pods -l app=nginx
    ```
  </details>
- Return the deployment to the second revision (number 2) and verify the image is nginx:1.19.8
  <details>
    <summary>show</summary> 
    ```bash
    kubectl rollout undo deployment/nginx --to-revision=2
    kubectl get pods -l app=nginx -o jsonpath='{.items[*].spec.containers[*].image}'
    ```
  </details>
- Scale the deployment to 5 replicas
  <details>
    <summary>show</summary>
    ```bash
    kubectl scale deployment/nginx --replicas=5
    kubectl get pods -l app=nginx
    ```
  </details>
- Autoscale the deployment, pods between 5 and 10, targeting CPU utilization at 80%
  <details>
    <summary>show</summary>
    ```bash
    kubectl autoscale deployment nginx --min=5 --max=10 --cpu-percent=80
    kubectl get hpa
    ```
  </details>
- Pause the rollout of the deployment
  <details>
    <summary>show</summary>
    ```bash
    kubectl rollout pause deployment/nginx
    ```
  </details>
- Update the image to nginx:1.19.9 and check that there's nothing going on, since we paused the rollout
  <details>
    <summary>show</summary>
    ```bash
    kubectl set image deployment/nginx nginx=nginx:1.19.9
    kubectl rollout status deployment/nginx
    ```
  </details>
- Resume the rollout and check the status
  <details>
    <summary>show</summary> 
    ```bash
    kubectl rollout resume deployment/nginx
    kubectl rollout status deployment/nginx
    ```
  </details>
- Delete the deployment and hpa
  <details>
    <summary>show</summary>
    ```bash
    kubectl delete deployment nginx
    kubectl delete hpa nginx
    ```
  </details>

#### Jobs and CronJobs
- Create a job with the image busybox that executes the command 'echo hello;sleep 30;echo world'
    <details>
    <summary>show</summart>
    ```bash
    kubectl create job hello-job --image=busybox -- /bin/sh -c "echo hello; sleep 30; echo world"
    ```
    </details>
- See the status of the job, describe it and see the logs
    <details>
    <summary>show</summary>
    ```bash
    kubectl get jobs
    kubectl describe job hello-job
    kubectl logs job/hello-job
    ```
    </details>
- Delete the job
    <details>
    <summary>show</summary>
    ```bash
    kubectl delete job hello-job
    ```
    </details>
-  Create the same job, make it run 5 times, one after the other. Verify its status and delete it
    <details>
    <summary>show</summary>
    ```bash
    kubectl create job hello-job --image=busybox --dry-run=client -o yaml -- /bin/sh -c "echo hello; sleep 30; echo world" > hello-job.yaml
    kubectl apply -f hello-job.yaml
    kubectl patch job hello-job -p '{"spec": {"completions": 5}}'
    kubectl get jobs
    kubectl describe job hello-job
    kubectl logs job/hello-job
    kubectl delete job hello-job
    ```
    </details>
- Create a job but ensure that it will be automatically terminated by kubernetes if it takes more than 30 seconds to execute
    <details>
    <summary>show</summary>
    ```bash
    kubectl create job hello-job --image=busybox -- /bin/sh -c "echo hello; sleep 30; echo world"
    kubectl patch job hello-job -p '{"spec": {"activeDeadlineSeconds": 30}}'
    kubectl get jobs
    kubectl describe job hello-job
    kubectl logs job/hello-job
    kubectl delete job hello-job
    ```
    </details>
- Create a cron job with image busybox that runs on a schedule of "*/1 * * * *" and writes 'date; echo Hello from the Kubernetes cluster' to standard output
    <details>
    <summary>show</summary>
    ```bash
    kubectl create cronjob hello-cronjob --image=busybox --schedule="*/1 * * * *" -- /bin/sh -c "date; echo Hello from the Kubernetes cluster"
    ```
    </details>
- Check the status of the cron job, describe it and see the logs and delete it
    <details>
    <summary>show</summary>
    ```bash
    kubectl get cronjobs
    kubectl describe cronjob hello-cronjob
    kubectl get jobs --watch # to see the jobs created by the cron job
    kubectl logs job/<job-name> # replace <job-name> with the actual job name created by the cron job
    kubectl delete cronjob hello-cronjob
    ```
    </details>
- startingDeadlineSeconds: Create a cron job with image busybox that runs on a schedule of "*/1 * * * *" and writes 'date; echo Hello from the Kubernetes cluster' to standard output, but ensure that it will not run if it is more than 30 seconds late
    <details>
    <summary>show</summary>
    ```bash
    kubectl create cronjob timely-cronjob --image=busybox --schedule="*/1 * * * *" -- /bin/sh -c "date; echo Hello from the Kubernetes cluster" --dry-run=client -o yaml > timely-cronjob.yaml
    kubectl apply -f timely-cronjob.yaml
    kubectl patch cronjob timely-cronjob -p '{"spec": {"startingDeadlineSeconds": 30}}'
    ```
    </details>
- create a cron job that runs every 5 minutes, but only runs 3 times in total
    <details>
    <summary>show</summary>
    ```bash
    kubectl create cronjob limited-cronjob --image=busybox --schedule="*/5 * * * *" -- /bin/sh -c "date; echo Hello from the Kubernetes cluster"
    kubectl patch cronjob limited-cronjob -p '{"spec": {"successfulJobsHistoryLimit": 3}}'
    ```
    </details>
- create a job that runs every minute but if it takes more than 12 seconds to complete execution it will be terminated
    <details>
    <summary>show</summary>
    ```bash
    kubectl create job long-running-job --image=busybox -- /bin/sh -c "echo hello; sleep 12; echo world"
    kubectl patch job long-running-job -p '{"spec": {"activeDeadlineSeconds": 12}}'
    ```
    </details>
- Create a job from cronjob.
    <details>
    <summary>show</summary>
    ```bash
    kubectl create job --from=cronjob/timely-cronjob sample-job
    ```
    </details>

## 6. Services & Networking
- ClusterIP, NodePort, and LoadBalancer services
- Network policies basics

### Tasks

#### Service Types
- Expose a Deployment as a Service

#### Network Policies
- Create a NetworkPolicy to restrict traffic

---

## 7. State Persistence
- PersistentVolume (PV) and PersistentVolumeClaim (PVC)
- StorageClass basics

### Tasks

#### Persistent Volumes
- Create a PVC and use it in a Pod

#### Storage Classes
- Practice with different access modes

---

## 8. Practice Exam Scenarios
- Time-boxed hands-on scenarios
- Troubleshooting broken resources

### Tasks

#### Exam Simulation
- Time-boxed hands-on scenarios

#### Troubleshooting
- Troubleshooting broken resources

---

## Resources
- [CKAD Curriculum](https://github.com/cncf/curriculum)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

---

> **Tip:** Use `kubectl explain <resource>` for quick help on resource fields.
