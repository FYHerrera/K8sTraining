# Module 05 — Workloads

Kubernetes workloads are the different ways you can run containers. Each workload type solves a different problem:

| Type | Use Case |
|------|----------|
| **Pod** | Lowest-level unit — rarely used directly |
| **Deployment** | Stateless apps (web servers, APIs) |
| **StatefulSet** | Stateful apps (databases, queues) |
| **DaemonSet** | One pod per node (log collectors, monitors) |
| **Job** | Run-to-completion tasks (batch processing) |
| **CronJob** | Scheduled tasks |

---

## Guides in this Module

| File | Workload |
|------|---------|
| [01-pods.md](./01-pods.md) | Pods — the atomic unit |
| [02-deployments.md](./02-deployments.md) | Deployments — stateless apps |
| [03-statefulsets.md](./03-statefulsets.md) | StatefulSets — stateful apps |
| [04-daemonsets.md](./04-daemonsets.md) | DaemonSets — per-node pods |
| [05-jobs-cronjobs.md](./05-jobs-cronjobs.md) | Jobs & CronJobs — batch workloads |

---

## The Workload Hierarchy

```
CronJob
  └── Job (creates on schedule)
        └── Pod (runs to completion)

Deployment
  └── ReplicaSet (manages replicas)
        └── Pod × N (stateless, interchangeable)

StatefulSet
  └── Pod-0, Pod-1, Pod-2 (ordered, stable identity)

DaemonSet
  └── Pod (one per node)
```

---

## Next

Start with [01 — Pods](./01-pods.md)
