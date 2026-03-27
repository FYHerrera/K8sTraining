# 03-01 — Container Runtime

## What is it?

The **container runtime** is the software that **actually runs containers** on a node. Kubernetes doesn't run containers directly — it delegates to a container runtime via the **Container Runtime Interface (CRI)**.

```
kubelet  ──CRI──►  container runtime  ──►  container
                   (containerd/CRI-O)
```

---

## Container Runtime Interface (CRI)

The CRI is a standard interface (defined as a gRPC API) that kubelet uses to talk to any compliant runtime:

```
kubelet calls:
  RunPodSandbox()       → create network namespace for pod
  CreateContainer()     → create the container
  StartContainer()      → start it
  StopContainer()       → stop it
  RemoveContainer()     → delete it
  ListContainers()      → get status of all containers
  PullImage()           → download a container image
```

Any runtime that implements CRI can be plugged in.

---

## Supported Runtimes

| Runtime | Description | Used by |
|---------|-------------|---------|
| **containerd** | CNCF graduated project, extracted from Docker | Most K8s distributions |
| **CRI-O** | Lightweight runtime built for K8s by Red Hat | OpenShift, many others |
| **docker** (via dockershim) | Removed in K8s 1.24 — no longer supported | Legacy |

> **Note**: When you install Docker Desktop and use it with minikube, the actual container runtime is **containerd**. Docker is a higher-level tool that uses containerd underneath.

---

## containerd Deep Dive

`containerd` is the most widely used container runtime. Architecture:

```
containerd
├── containerd-shim-runc-v2   (isolates container from containerd crashes)
│   └── runc                  (OCI runtime: actually calls Linux kernel APIs)
│       ├── namespaces        (isolate process, network, mounts...)
│       ├── cgroups           (limit CPU, memory, I/O)
│       └── seccomp/apparmor  (system call filtering)
└── snapshotter               (manages container image layers)
```

`runc` is the actual process that creates Linux namespaces and cgroups for isolation.

---

## Observing the Container Runtime

### Inside minikube

```bash
minikube ssh

# containerd is the runtime
systemctl status containerd

# Use crictl to interact with container runtime directly
# (crictl = CRI CLI, equivalent of docker for CRI)
which crictl

# List all pods as seen by the runtime
sudo crictl pods

# List all containers
sudo crictl ps

# List images cached locally
sudo crictl images

# Pull an image
sudo crictl pull nginx:1.25

# Inspect a container
CONTAINER_ID=$(sudo crictl ps --name etcd -q)
sudo crictl inspect $CONTAINER_ID | head -40

exit
```

### Container Runtime in Kubernetes

```bash
# See which runtime each node uses
kubectl get node minikube -o jsonpath='{.status.nodeInfo.containerRuntimeVersion}'
# containerd://1.7.x
```

---

## How Images Work

Container images are **layered filesystems**:

```
nginx:1.25 image:
  Layer 1: Ubuntu 22.04 base
  Layer 2: apt packages (libssl, etc.)
  Layer 3: nginx binary
  Layer 4: nginx config
  Layer 5: default HTML page

When running container:
  Layers 1-5 (read-only) ─┐
  Layer 6: writable overlay ─┘  ← your container writes here
```

containerd uses **snapshots** to manage these layers efficiently. Multiple containers can share the same base layers without duplicating them.

```bash
minikube ssh
# See image layers stored by containerd
sudo ls /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/
exit
```

---

## OCI Standard

The **Open Container Initiative (OCI)** defines two standards:
- **Image spec** — what a container image looks like (layers, config, manifest)
- **Runtime spec** — how to run a container (namespaces, cgroups, etc.)

`runc` is the reference OCI runtime implementation. Any OCI-compliant image can run on any OCI-compliant runtime.

```bash
# Inspect an OCI image
docker image inspect nginx:1.25 | python3 -m json.tool | head -50
```

---

## Container Isolation: Linux Primitives

Containers are NOT virtual machines. They are **Linux processes** with isolation enforced by the kernel:

| Feature | Linux Mechanism | What it Isolates |
|---------|----------------|-----------------|
| Process isolation | **namespaces (pid)** | Process IDs |
| Network isolation | **namespaces (net)** | Network interfaces, routes |
| Filesystem isolation | **namespaces (mnt)** | Mount points |
| Hostname isolation | **namespaces (uts)** | Hostname |
| User isolation | **namespaces (user)** | User IDs |
| IPC isolation | **namespaces (ipc)** | Inter-process communication |
| **Resource limits** | **cgroups** | CPU, memory, I/O limits |
| **Security** | **seccomp** | Allowed syscalls |
| **Security** | **AppArmor/SELinux** | File access policies |

```bash
# Prove it: find a running container's PID on the host
minikube ssh
POD_ID=$(sudo crictl pods --name coredns -q | head -1)
CONTAINER_ID=$(sudo crictl ps --pod $POD_ID -q | head -1)

# Find the PID
sudo crictl inspect $CONTAINER_ID | grep '"pid"'

# List its namespaces (it's just a Linux process!)
# PID=$(sudo crictl inspect $CONTAINER_ID | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['info']['pid'])")
# ls -la /proc/$PID/ns/
exit
```

---

## Lab 03-01-A: Interact with containerd Directly

```bash
minikube ssh

# 1. List running pods
sudo crictl pods

# 2. List running containers
sudo crictl ps

# 3. Pull an image
sudo crictl pull alpine:3.19

# 4. Check image
sudo crictl images | grep alpine

# 5. Compare with kubectl view
exit
kubectl get pods -n kube-system -o wide
```

## Lab 03-01-B: Runtime Resource Usage

```bash
minikube ssh

# Check cgroup hierarchy for a container
sudo crictl ps | head -5

# Get the container ID for kube-apiserver
API_SERVER=$(sudo crictl ps | grep kube-apiserver | awk '{print $1}')
sudo crictl stats $API_SERVER

# View all container stats
sudo crictl stats

exit
```

---

## Next: [02 — kubelet](./02-kubelet.md)
