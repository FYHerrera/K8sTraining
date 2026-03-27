# Module 00 — Prerequisites

Before touching Kubernetes, we install and understand the **tools** needed for the entire course.

---

## What You'll Install

| Tool | Version | Purpose |
|------|---------|---------|
| `docker` | 24.x+ | Container runtime on your workstation |
| `kubectl` | 1.29+ | K8s command-line client |
| `minikube` | 1.32+ | Local single-node K8s cluster |
| `kind` | 0.22+ | Multi-node K8s cluster in Docker containers |
| `helm` | 3.14+ | K8s package manager |

---

## 1. Docker

### What is it?

Docker is a **container runtime** — it packages code + dependencies into isolated units called *containers*. Kubernetes orchestrates these containers, but Docker (or compatible runtimes) is what actually *runs* them.

```
Your App Code
      +
  Dependencies     →  Container Image  →  Running Container
      +
  OS Libraries
```

### Install (macOS)

```bash
# Download Docker Desktop
brew install --cask docker

# Verify
docker --version
docker run hello-world
```

### Install (Linux)

```bash
# Add Docker's official GPG key
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add your user to the docker group (avoids using sudo)
sudo usermod -aG docker $USER
newgrp docker

# Verify
docker --version
docker run hello-world
```

---

## 2. kubectl

### What is it?

`kubectl` is the **official Kubernetes CLI**. Every interaction you have with a K8s cluster — creating resources, inspecting pods, reading logs — goes through `kubectl`. Under the hood, it sends HTTP requests to the **Kubernetes API Server**.

```
You  →  kubectl  →  HTTPS  →  kube-apiserver  →  Cluster
```

`kubectl` reads a config file (`~/.kube/config`) that contains:
- **Cluster** endpoint URLs
- **Credentials** (certificates or tokens)
- **Context** (which cluster/user combination is active)

### Install (macOS)

```bash
brew install kubectl

# Verify
kubectl version --client
```

### Install (Linux)

```bash
# Download the latest release
curl -LO "https://dl.k8s.io/release/$(curl -L -s \
  https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Install
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify
kubectl version --client
```

### Essential kubectl Commands

```bash
# Cluster info
kubectl cluster-info
kubectl get nodes

# Resource inspection
kubectl get pods                          # list pods in current namespace
kubectl get pods -n kube-system           # list pods in kube-system namespace
kubectl get pods --all-namespaces         # list all pods everywhere
kubectl describe pod <pod-name>           # detailed info about a pod
kubectl logs <pod-name>                   # view container logs
kubectl logs <pod-name> -c <container>    # multi-container pod

# Apply/delete manifests
kubectl apply -f manifest.yaml
kubectl delete -f manifest.yaml

# Interactive debugging
kubectl exec -it <pod-name> -- /bin/sh    # shell into a pod
kubectl port-forward pod/<name> 8080:80   # forward a local port to pod

# Context management
kubectl config get-contexts               # list contexts
kubectl config use-context <name>         # switch context
```

---

## 3. minikube

### What is it?

`minikube` runs a **complete Kubernetes cluster** inside a single VM or Docker container on your machine. It's the fastest way to get K8s running locally for learning.

```
Your Machine
└── minikube (VM or Docker container)
    ├── Control Plane (API server, etcd, scheduler ...)
    └── Worker Node  (kubelet, kube-proxy, pods ...)
```

### Install (macOS)

```bash
brew install minikube

# Start a cluster
minikube start --cpus=4 --memory=8g --driver=docker

# Verify
minikube status
kubectl get nodes
```

### Install (Linux)

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start
minikube start --cpus=4 --memory=8g --driver=docker
```

### Useful minikube Commands

```bash
minikube start                   # start the cluster
minikube stop                    # stop the cluster
minikube delete                  # destroy the cluster completely
minikube status                  # check cluster status
minikube dashboard               # open the K8s web UI
minikube ssh                     # SSH into the node
minikube addons list             # list available add-ons
minikube addons enable ingress   # enable the ingress add-on
```

---

## 4. kind (Kubernetes in Docker)

### What is it?

`kind` creates **multi-node Kubernetes clusters** where each "node" is a Docker container. This lets you test more realistic cluster topologies (multiple control plane nodes, multiple workers) locally.

```
Your Machine (Docker)
├── kind-control-plane  (container = K8s control plane node)
├── kind-worker         (container = K8s worker node)
└── kind-worker2        (container = K8s worker node)
```

### Install

```bash
# macOS
brew install kind

# Linux
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.22.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### Create a Multi-Node Cluster

```bash
# Create a simple kind config
cat <<EOF > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF

kind create cluster --name training --config kind-config.yaml
kubectl get nodes
```

---

## 5. Helm

### What is it?

`helm` is the **package manager for Kubernetes**. Applications on K8s often require many YAML files (Deployments, Services, ConfigMaps, RBAC rules...). Helm bundles these into a **Chart** — a reusable, versioned package.

```
helm install my-app stable/nginx-ingress
         ↓
Installs all needed K8s YAML manifests at once
```

### Install

```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
helm version
```

---

## Verification Checklist

Run these commands to confirm everything is ready:

```bash
docker --version          # Docker version 24.x+
kubectl version --client  # v1.29+
minikube version          # v1.32+
kind version              # v0.22+
helm version              # v3.14+
```

Start your first cluster:

```bash
minikube start --cpus=4 --memory=8g --driver=docker
kubectl get nodes
# NAME       STATUS   ROLES           AGE   VERSION
# minikube   Ready    control-plane   1m    v1.29.x
```

---

## Lab 00-A: Explore your kubeconfig

```bash
# View your kubeconfig
kubectl config view

# Where is it stored?
cat ~/.kube/config
```

Notice the structure:
- `clusters` — the API server addresses
- `users` — credentials (certificates, tokens)
- `contexts` — cluster + user combinations

---

## Next Module

Proceed to [Module 01 — Cluster Setup & Architecture](../01-cluster-setup/README.md)
