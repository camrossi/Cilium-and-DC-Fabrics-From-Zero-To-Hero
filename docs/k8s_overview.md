# Kubernetes Overview

Kubernetes is an open-source platform for automating deployment, scaling, and management of containerized applications. It provides a robust framework to run distributed systems resiliently, handling scaling and failover for your applications, and offering deployment patterns and service discovery.

## Key Concepts

- **Cluster**: A set of nodes (machines) running containerized applications managed by Kubernetes.
- **Node**: A single machine (virtual or physical) in the cluster.
- **Namespace**: A way to divide cluster resources between multiple users or teams.
- **Pod**: The smallest deployable unit in Kubernetes, usually running one or more containers.
- **Deployment**: Manages the creation and scaling of Pods.
- **Service**: An abstraction that defines a logical set of Pods and a policy by which to access them.
- **ConfigMap/Secret**: Mechanisms to inject configuration data into Pods.

## Exploring Your Cluster with `oc`

The `oc` command-line tool is used to interact with OpenShift clusters (which are Kubernetes-based). You can use it to explore and manage Kubernetes objects.

### 1. List All Namespaces
```sh
oc get namespaces
```
**Example output:**

```
NAME              STATUS   AGE
default           Active   10d
kube-system       Active   10d
my-app            Active   2d
```

- **NAME**: The name of the namespace.
- **STATUS**: Whether the namespace is active.
- **AGE**: How long the namespace has existed.

### 2. List All Pods in All Namespaces

```sh
oc get pods --all-namespaces
```

**Example output:**

```
NAMESPACE     NAME                                  READY   STATUS    RESTARTS   AGE
kube-system   coredns-558bd4d5db-7x9k2              1/1     Running   0          10d
default       my-app-deployment-7c9b7c8d6b-2j4k5    1/1     Running   0          2d
```

- **NAMESPACE**: Namespace the pod belongs to.
- **NAME**: Name of the pod.
- **READY**: Number of containers ready/total in the pod.
- **STATUS**: Current status (Running, Pending, etc.).
- **RESTARTS**: Number of times the pod has restarted.
- **AGE**: How long the pod has been running.

### 3. List All Services in a Namespace

```sh
oc get services -n <namespace>
```

**Example output:**

```
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1      <none>        443/TCP        10d
my-service   NodePort    10.96.12.34    <none>        80:30001/TCP   2d
```

- **NAME**: Name of the service.
- **TYPE**: How the service is exposed (ClusterIP, NodePort, LoadBalancer).
- **CLUSTER-IP**: Internal IP address of the service.
- **EXTERNAL-IP**: External IP (if any).
- **PORT(S)**: Ports exposed by the service.
- **AGE**: How long the service has existed.

### 4. Get Details of a Pod

```sh
oc describe pod <pod-name> -n <namespace>
```

**Example output (excerpt):**
```
Name:         my-app-deployment-7c9b7c8d6b-2j4k5
Namespace:    default
Node:         worker-1/192.168.1.10
Containers:
  my-app:
    Image:      my-app:latest
    State:      Running
    Ready:      True
    Restarts:   0
```

- **Name**: Pod name.
- **Namespace**: Namespace of the pod.
- **Node**: Node where the pod is running.
- **Containers**: List of containers in the pod, their image, state, and readiness.

### 5. List Deployments

```sh
oc get deployments -n <namespace>
```

**Example output:**

```
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
my-app          1/1     1            1           2d
```

- **NAME**: Name of the deployment.
- **READY**: Number of pods ready/desired.
- **UP-TO-DATE**: Number of pods updated to the latest spec.
- **AVAILABLE**: Number of available pods.
- **AGE**: How long the deployment has existed.

### 6. View Nodes in the Cluster

```sh
oc get nodes
```

**Example output:**
```
NAME         STATUS   ROLES    AGE   VERSION
worker-1     Ready    worker   10d   v1.29.0
master-1     Ready    master   10d   v1.29.0
```

- **NAME**: Node name.
- **STATUS**: Node health (Ready, NotReady, etc.).
- **ROLES**: Node role (master, worker).
- **AGE**: How long the node has been part of the cluster.
- **VERSION**: Kubernetes version running on the node.

### 7. View Events in a Namespace

```sh
oc get events -n <namespace>
```

**Example output:**
[text](../../ltrdcn-2419-clamer25/docs/lab_access.md)
```
LAST SEEN   TYPE      REASON              OBJECT                         MESSAGE
1m          Normal    Scheduled           pod/my-app-7c9b7c8d6b-2j4k5    Successfully assigned default/my-app-... to worker-1
30s         Normal    Pulled              pod/my-app-7c9b7c8d6b-2j4k5    Container image "my-app:latest" already present on machine
```

- **LAST SEEN**: When the event last occurred.
- **TYPE**: Event type (Normal, Warning).
- **REASON**: Short reason for the event.
- **OBJECT**: The object involved (pod, deployment, etc.).
- **MESSAGE**: Human-readable message about the event.

### 8. Explore ConfigMaps and Secrets

```sh
oc get configmaps -n <namespace>
oc get secrets -n <namespace>
```

**Example output (ConfigMaps):**

```
NAME               DATA   AGE
app-config         2      2d
kube-root-ca.crt   1      10d
```

- **NAME**: Name of the ConfigMap.
- **DATA**: Number of data entries.
- **AGE**: How long the ConfigMap has existed.

**Example output (Secrets):**

```
NAME                  TYPE                                  DATA   AGE
default-token-abcde   kubernetes.io/service-account-token   3      10d
my-app-secret         Opaque                                1      2d
```

- **NAME**: Name of the Secret.
- **TYPE**: Type of secret (Opaque, service-account-token, etc.).
- **DATA**: Number of data entries.
- **AGE**: How long the Secret has existed.

## Exercises

1. **List all namespaces and identify the default one.**
   - Command: `oc get namespaces`
2. **List all pods running in the `default` namespace.**
   - Command: `oc get pods -n default`
3. **Find all services in the `kube-system` namespace.**
   - Command: `oc get services -n kube-system`
4. **Pick a pod and describe it. What containers are running inside?**
   - Command: `oc get pods -n <namespace>` then `oc describe pod <pod-name> -n <namespace>`
5. **List all deployments in your user/project namespace.**
   - Command: `oc get deployments -n <your-namespace>`
6. **Check the status of all nodes in the cluster.**
   - Command: `oc get nodes`
7. **View recent events in the `default` namespace.**
   - Command: `oc get events -n default`
8. **List all ConfigMaps and Secrets in your namespace.**
   - Command: `oc get configmaps -n <your-namespace>` and `oc get secrets -n <your-namespace>`

---

These exercises will help you become familiar with the basic Kubernetes objects and how to explore them using the `oc` command-line tool.