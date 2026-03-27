# Kubernetes Training — From Zero to Production

A hands-on, step-by-step Kubernetes training that installs and explains **every component** of a K8s cluster. Instead of treating Kubernetes as a black box, we build it piece by piece so you understand exactly what runs, why it runs, and what happens when it breaks.

---

## Philosophy

> "You don't truly understand a system until you've taken it apart."

Each module focuses on **one component or concept**, follows this structure:
1. **What is it?** — The problem this component solves.
2. **How does it work?** — Internal mechanics.
3. **Install it** — Hands-on commands.
4. **Verify it** — Confirm it's running correctly.
5. **Labs** — Practical exercises that break and fix things.

---

## Prerequisites

- macOS / Linux workstation  
- 8 GB RAM minimum (16 GB recommended)  
- 4 CPU cores  
- 20 GB free disk space  
- Basic Linux command-line familiarity  
- Basic networking knowledge (TCP/IP, DNS)

---

## Curriculum

| Module | Topic | Description |
|--------|-------|-------------|
| [00](./00-prerequisites/README.md) | Prerequisites | Install required tools: `kubectl`, `docker`, `minikube`, `kind`, `helm` |
| [01](./01-cluster-setup/README.md) | Cluster Setup & Architecture | K8s architecture overview, spin up your first cluster |
| [02](./02-control-plane/README.md) | Control Plane | `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager` |
| [03](./03-worker-nodes/README.md) | Worker Nodes | Container runtime, `kubelet`, `kube-proxy` |
| [04](./04-networking/README.md) | Networking & CNI | Pod networking, CNI plugins, `CoreDNS` |
| [05](./05-workloads/README.md) | Workloads | Pods, Deployments, StatefulSets, DaemonSets, Jobs, CronJobs |
| [06](./06-services/README.md) | Services & Ingress | ClusterIP, NodePort, LoadBalancer, Ingress controllers |
| [07](./07-config-secrets/README.md) | Config & Secrets | ConfigMaps, Secrets, environment injection |
| [08](./08-storage/README.md) | Storage | Volumes, PersistentVolumes, PersistentVolumeClaims, StorageClasses |
| [09](./09-rbac/README.md) | RBAC & Security | Roles, ClusterRoles, ServiceAccounts, Pod security |
| [10](./10-monitoring/README.md) | Monitoring & Logging | Metrics Server, Prometheus, Grafana, log aggregation |

---

## How to Use This Guide

Clone it, read it in order, and run every command yourself:

```bash
git clone <this-repo>
cd K8sTraining
```

Start with [Module 00 — Prerequisites](./00-prerequisites/README.md).

---

## Tools We Use

| Tool | Purpose |
|------|---------|
| `kubectl` | The K8s CLI — talks to the API server |
| `minikube` | Single-node local cluster for learning |
| `kind` | K8s in Docker — multi-node local clusters |
| `helm` | Package manager for K8s applications |
| `docker` | Container runtime on your workstation |

---

## Conventions

- Commands prefixed with `$` run on your **local machine**
- Commands prefixed with `#` run as **root / sudo**
- YAML manifests are in the `manifests/` folder inside each module
- Each module has a `labs/` section with exercises

---

*Built with curiosity. Break things. Fix them. Learn.*
