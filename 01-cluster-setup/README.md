# Module 01 — Cluster Setup & Architecture

Before diving into individual components, you need to understand **what a Kubernetes cluster is** and how all the pieces fit together.

---

## What is Kubernetes?

Kubernetes (K8s) is a **container orchestration platform**. It answers the question:

> "I have 100 containers. How do I run them reliably across 10 machines?"

Without orchestration, you manually SSH into servers and run containers. That breaks the moment a server crashes or load spikes. Kubernetes automates:
- **Scheduling** — placing containers on nodes with available resources
- **Self-healing** — restarting containers that crash
- **Scaling** — adding/removing container replicas
- **Service Discovery** — finding containers by name, not IP
- **Rolling Updates** — deploying new versions without downtime
- **Storage** — attaching storage volumes to containers

---

## The Big Picture: Cluster Architecture

A Kubernetes cluster is divided into two planes:

```
┌─────────────────────────────────────────────────────────────────┐
│                        CONTROL PLANE                            │
│                                                                 │
│  ┌─────────────┐  ┌──────┐  ┌───────────┐  ┌────────────────┐ │
│  │ kube-       │  │ etcd │  │ kube-     │  │ kube-          │ │
│  │ apiserver   │  │      │  │ scheduler │  │ controller-    │ │
│  │             │  │      │  │           │  │ manager        │ │
│  └──────┬──────┘  └──────┘  └───────────┘  └────────────────┘ │
│         │  (all components talk ONLY via the API server)        │
└─────────┼───────────────────────────────────────────────────────┘
          │
          │ HTTPS
          │
┌─────────┼───────────────────────────────────────────────────────┐
│         ▼              WORKER NODES                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Node 1                                                  │  │
│  │  ┌─────────┐  ┌────────────┐  ┌──────────────────────┐  │  │
│  │  │ kubelet │  │ kube-proxy │  │ container runtime    │  │  │
│  │  └─────────┘  └────────────┘  │ (containerd/docker)  │  │  │
│  │                               └──────────────────────┘  │  │
│  │  [Pod]  [Pod]  [Pod]                                     │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Node 2  ...                                             │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Control Plane (the brain)

The control plane **makes decisions** about the cluster. It does NOT run your application workloads (usually). It runs on dedicated nodes called **master nodes** or **control plane nodes**.

| Component | Role |
|-----------|------|
| `kube-apiserver` | The front door — all K8s communication goes here |
| `etcd` | The database — stores ALL cluster state |
| `kube-scheduler` | Decides which node a new pod runs on |
| `kube-controller-manager` | Watches state and fixes drift (e.g., restarts crashed pods) |

### Worker Nodes (the hands)

Worker nodes **run your workloads**. Each worker runs:

| Component | Role |
|-----------|------|
| `kubelet` | The node agent — talks to API server, runs/stops containers |
| `kube-proxy` | Handles networking rules for Service access |
| Container runtime | Actually runs containers (containerd, CRI-O, docker) |

---

## The Declarative Model

Kubernetes uses a **declarative** approach. You describe the *desired state* and K8s makes it happen:

```yaml
# "I want 3 nginx containers running"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3          # desired state: 3 replicas
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
```

You apply this, and the **controller manager** watches continuously:
- If 3 pods are running → do nothing
- If 2 pods are running → create 1 more
- If 4 pods are running → delete 1

This is called the **reconciliation loop** — the heart of Kubernetes.

---

## Setting Up Your Training Cluster

We'll use **minikube** for most modules (single-node, simpler), and switch to **kind** for modules requiring multiple nodes.

### Start minikube

```bash
minikube start \
  --cpus=4 \
  --memory=8g \
  --driver=docker \
  --kubernetes-version=v1.29.0

# Check status
minikube status
kubectl get nodes -o wide
```

Expected output:
```
NAME       STATUS   ROLES           AGE   VERSION   INTERNAL-IP    OS-IMAGE
minikube   Ready    control-plane   1m    v1.29.0   192.168.49.2   Ubuntu 22.04
```

### Explore the Cluster Immediately

```bash
# All system pods (the K8s components themselves run as pods!)
kubectl get pods -n kube-system

# You'll see something like:
# NAME                               READY   STATUS    RESTARTS
# coredns-5d78c9869d-xxxxx           1/1     Running   0
# etcd-minikube                      1/1     Running   0
# kube-apiserver-minikube            1/1     Running   0
# kube-controller-manager-minikube   1/1     Running   0
# kube-proxy-xxxxx                   1/1     Running   0
# kube-scheduler-minikube            1/1     Running   0
# storage-provisioner                1/1     Running   0
```

> **Key insight**: In minikube, the control plane components run as **Static Pods** — pods managed directly by the `kubelet`, without going through the API server scheduler. We'll learn about this in Module 02.

---

## Kubernetes API: The Source of Truth

Everything in K8s is a **resource** accessible via the REST API.

```bash
# What API versions are available?
kubectl api-versions

# What resource types exist?
kubectl api-resources

# Get raw API data
kubectl get nodes -o json
kubectl get pods -n kube-system -o yaml
```

All `kubectl` does is send REST calls. You can verify:
```bash
# Run kubectl with verbose output to see HTTP calls
kubectl get pods -v=8 2>&1 | grep "GET\|POST\|PUT"
```

---

## Namespaces: Logical Isolation

Kubernetes uses **namespaces** to logically partition cluster resources:

```bash
kubectl get namespaces
# NAME              STATUS   AGE
# default           Active   10m   ← your workloads go here (by default)
# kube-system       Active   10m   ← K8s system components
# kube-public       Active   10m   ← publicly readable resources
# kube-node-lease   Active   10m   ← node heartbeat objects
```

```bash
# Work in a specific namespace
kubectl get pods -n kube-system

# Create your own namespace
kubectl create namespace training
kubectl get pods -n training   # empty for now
```

---

## Lab 01-A: Inspect the Cluster

```bash
# 1. List nodes with detailed info
kubectl get nodes -o wide

# 2. Describe a node to see its capacity and conditions
kubectl describe node minikube

# 3. Look at all system components
kubectl get pods -n kube-system -o wide

# 4. Inspect the API server pod
kubectl describe pod kube-apiserver-minikube -n kube-system

# 5. Check component health
kubectl get componentstatuses   # (deprecated but still informative)
```

## Lab 01-B: Your First Workload

```bash
# Deploy a simple nginx pod
kubectl run nginx --image=nginx:1.25 --port=80

# Watch it start
kubectl get pod nginx -w

# Get details
kubectl describe pod nginx

# Access it (port-forward)
kubectl port-forward pod/nginx 8080:80 &
curl http://localhost:8080

# Clean up
kill %1
kubectl delete pod nginx
```

---

## Understanding Events

Kubernetes records everything as **Events**. They tell the story of what happened:

```bash
kubectl get events -n default --sort-by='.lastTimestamp'
```

Events show: scheduling decisions, image pulls, container starts, errors. Always check events when debugging.

---

## Next Module

Proceed to [Module 02 — Control Plane Components](../02-control-plane/README.md)
