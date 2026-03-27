# Module 02 — Control Plane Components

The **control plane** is the brain of Kubernetes. It stores cluster state, makes scheduling decisions, and continuously reconciles desired state with actual state.

In this module we deep-dive into **each control plane component**, understand what it does, and observe it running in our cluster.

---

## Components Overview

```
┌────────────────────────────────────────────────────────────┐
│                      CONTROL PLANE                         │
│                                                            │
│  ┌──────────────────┐         ┌──────────────────────────┐ │
│  │  kube-apiserver  │◄───────►│          etcd            │ │
│  │  (the front door)│         │  (the cluster database)  │ │
│  └────────┬─────────┘         └──────────────────────────┘ │
│           │                                                │
│           ├───────────────────────────────┐               │
│           │                               │               │
│  ┌────────▼─────────┐         ┌───────────▼────────────┐  │
│  │  kube-scheduler  │         │  kube-controller-      │  │
│  │  (pod placement) │         │  manager (state fixer) │  │
│  └──────────────────┘         └────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
```

**Rule**: All components communicate **only through the API server**. No component talks directly to another. No component talks directly to etcd except the API server.

---

## Guides in this Module

| File | Component |
|------|-----------|
| [01-api-server.md](./01-api-server.md) | `kube-apiserver` — The API gateway |
| [02-etcd.md](./02-etcd.md) | `etcd` — The cluster database |
| [03-scheduler.md](./03-scheduler.md) | `kube-scheduler` — Pod placement |
| [04-controller-manager.md](./04-controller-manager.md) | `kube-controller-manager` — State reconciliation |

---

## How They Work Together: A Story

When you run `kubectl create deployment nginx --image=nginx`:

```
1. kubectl  ──HTTPS──►  kube-apiserver
                              │
                              ▼
2.                      Validates request
                        Authenticates you
                        Authorizes (RBAC)
                              │
                              ▼
3.                      Writes to etcd
                        "A Deployment named nginx exists"
                              │
                              ▼
4.           kube-controller-manager  (watching etcd via apiserver)
             "A Deployment exists but no ReplicaSet!"
             Creates a ReplicaSet → writes to etcd
                              │
                              ▼
5.           kube-controller-manager (ReplicaSet controller)
             "A ReplicaSet exists but no Pods!"
             Creates Pod objects → writes to etcd
                              │
                              ▼
6.           kube-scheduler  (watching for unscheduled pods)
             "A Pod exists with no nodeName assigned!"
             Picks a node → updates Pod.spec.nodeName → writes to etcd
                              │
                              ▼
7.           kubelet on Node X  (watching for pods assigned to its node)
             "I have a new Pod to run!"
             Pulls image, starts container, reports status
```

Every step is a **write to etcd** followed by another component **reacting** to that write. This is the **event-driven reconciliation loop**.

---

## Viewing Control Plane Pods

In minikube, control plane components run as **Static Pods**:

```bash
kubectl get pods -n kube-system

# Look for:
# etcd-minikube
# kube-apiserver-minikube
# kube-controller-manager-minikube
# kube-scheduler-minikube
```

Static pods are defined by YAML files in `/etc/kubernetes/manifests/` on the control plane node. The `kubelet` watches this directory and starts them automatically — even before the API server is up.

```bash
# SSH into minikube to see static pod manifests
minikube ssh
ls /etc/kubernetes/manifests/
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml
exit
```

---

## Next

Start with [01 — kube-apiserver](./01-api-server.md)
