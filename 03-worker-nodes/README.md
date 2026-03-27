# Module 03 — Worker Node Components

Worker nodes are where your **application workloads actually run**. Every worker node runs three core components:

```
┌─────────────────────────────────────────────────┐
│                  WORKER NODE                    │
│                                                 │
│  ┌────────────────────────────────────────────┐ │
│  │              kubelet                       │ │
│  │  (node agent: starts/stops containers,     │ │
│  │   reports status to API server)            │ │
│  └────────────────────────────────────────────┘ │
│                                                 │
│  ┌────────────────────────────────────────────┐ │
│  │           kube-proxy                       │ │
│  │  (manages iptables/ipvs rules for          │ │
│  │   Service networking)                      │ │
│  └────────────────────────────────────────────┘ │
│                                                 │
│  ┌────────────────────────────────────────────┐ │
│  │        Container Runtime                   │ │
│  │  (containerd / CRI-O — actually runs       │ │
│  │   containers from images)                  │ │
│  └────────────────────────────────────────────┘ │
│                                                 │
│  [Pod: nginx]   [Pod: app]   [Pod: redis]       │
└─────────────────────────────────────────────────┘
```

---

## Guides in this Module

| File | Component |
|------|-----------|
| [01-container-runtime.md](./01-container-runtime.md) | Container Runtime (containerd) |
| [02-kubelet.md](./02-kubelet.md) | `kubelet` — node agent |
| [03-kube-proxy.md](./03-kube-proxy.md) | `kube-proxy` — service networking |

---

## How They Work Together

```
API server assigns Pod to this node (Pod.spec.nodeName = "node-1")
         │
         ▼
  kubelet  (watches API server for pods assigned to this node)
  "New pod for me! Need to start it."
         │
         ▼
  kubelet calls Container Runtime (via CRI interface)
  "Please pull image nginx:1.25 and start a container"
         │
         ▼
  containerd  (pulls image, creates container, manages lifecycle)
         │
         ▼
  kubelet reports status back to API server
  Pod.status.phase = "Running"
         │
         ▼
  kube-proxy  (watches Services and Endpoints)
  "Service nginx-svc should route to pod 10.244.1.5"
  Programs iptables rules on this node
```

---

## Next

Start with [01 — Container Runtime](./01-container-runtime.md)
