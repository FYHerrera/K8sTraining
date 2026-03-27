# 02-02 — etcd

## What is it?

`etcd` is the **distributed key-value store** that Kubernetes uses as its database. It stores the **entire cluster state**:

- All pod definitions
- All node registrations
- All service configurations
- All secrets, configmaps, deployments...
- Everything you've ever applied with `kubectl apply`

```
etcd = the single source of truth for the entire cluster
```

Without etcd, kubernetes has no memory. If etcd is lost and you have no backup, your cluster state is gone forever.

---

## Why etcd?

etcd was chosen because it provides:

| Property | Description |
|----------|-------------|
| **Consistency** | All nodes always see the same data (uses Raft consensus) |
| **High Availability** | Runs as a cluster with leader election |
| **Watch** | Clients can subscribe to key changes in real time |
| **MVCC** | Multi-version concurrency — multiple readers don't block each other |
| **HTTPS** | TLS encrypted communication |

### The Raft Consensus Algorithm

etcd uses **Raft** to ensure all cluster nodes agree on the same data. In a 3-node etcd cluster:

```
┌──────────┐       ┌──────────┐       ┌──────────┐
│  etcd-1  │◄─────►│  etcd-2  │◄─────►│  etcd-3  │
│ (leader) │       │(follower)│       │(follower)│
└──────────┘       └──────────┘       └──────────┘

Write to Leader → Leader replicates to followers →
Majority ack (quorum) → Write committed
```

- A **quorum** of `(N/2) + 1` nodes must agree before a write is committed
- For 3 nodes: quorum = 2 → can tolerate **1 node failure**
- For 5 nodes: quorum = 3 → can tolerate **2 node failures**
- Always run etcd with an **odd number** of nodes (3 or 5 in production)

---

## What's in etcd?

All K8s data is stored under the `/registry` prefix:

```
/registry/pods/<namespace>/<pod-name>
/registry/deployments/<namespace>/<deployment-name>
/registry/services/specs/<namespace>/<service-name>
/registry/secrets/<namespace>/<secret-name>
/registry/nodes/<node-name>
...
```

Values are **protobuf-encoded** (binary), not plain JSON.

---

## Observing etcd

### Find the Pod

```bash
kubectl get pod etcd-minikube -n kube-system -o yaml
```

### View the Static Pod Manifest

```bash
minikube ssh
cat /etc/kubernetes/manifests/etcd.yaml
exit
```

Key flags:
```
--data-dir=/var/lib/minikube/etcd          # Where data is stored
--listen-client-urls=https://127.0.0.1:2379  # Only API server can reach it
--cert-file=...                             # TLS cert
--key-file=...                              # TLS key
--peer-cert-file=...                        # Cert for peer (cluster) communication
--initial-cluster=minikube=https://...      # Cluster members
```

### etcd Logs

```bash
kubectl logs etcd-minikube -n kube-system | tail -30
```

---

## Reading etcd Directly with etcdctl

`etcdctl` is the etcd CLI. Let's use it to see what's actually stored.

```bash
# SSH into minikube
minikube ssh

# etcdctl is included in the minikube image
# Point it at etcd with TLS credentials
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/minikube/certs/etcd/ca.crt \
  --cert=/var/lib/minikube/certs/etcd/server.crt \
  --key=/var/lib/minikube/certs/etcd/server.key \
  member list

# List all keys (truncated)
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/minikube/certs/etcd/ca.crt \
  --cert=/var/lib/minikube/certs/etcd/server.crt \
  --key=/var/lib/minikube/certs/etcd/server.key \
  get / --prefix --keys-only | head -40

# Read a specific key (binary output, but instructive)
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/minikube/certs/etcd/ca.crt \
  --cert=/var/lib/minikube/certs/etcd/server.crt \
  --key=/var/lib/minikube/certs/etcd/server.key \
  get /registry/pods/kube-system --prefix --keys-only

exit
```

---

## Backup and Restore

**etcd backup is critical.** Always take snapshots before cluster upgrades or destructive operations.

### Create a Snapshot

```bash
minikube ssh

ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/minikube/certs/etcd/ca.crt \
  --cert=/var/lib/minikube/certs/etcd/server.crt \
  --key=/var/lib/minikube/certs/etcd/server.key \
  snapshot save /tmp/etcd-backup.db

# Verify the snapshot
ETCDCTL_API=3 etcdctl snapshot status /tmp/etcd-backup.db --write-out=table

exit
```

### Restore from a Snapshot (Production Pattern)

```bash
# Stop the API server (so no writes happen during restore)
# Move the etcd data directory
# Restore snapshot
ETCDCTL_API=3 etcdctl snapshot restore /tmp/etcd-backup.db \
  --data-dir /var/lib/etcd-restored \
  --name master \
  --initial-cluster master=https://127.0.0.1:2380 \
  --initial-advertise-peer-urls https://127.0.0.1:2380

# Update etcd manifest to point to new data-dir
# Restart etcd
```

> **CKA Exam Tip**: backup and restore etcd is a required skill for the Certified Kubernetes Administrator exam.

---

## etcd in Production

Production etcd recommendations:

| Setting | Recommendation |
|---------|---------------|
| Node count | 3 or 5 (odd number) |
| Disk | SSD, dedicated disk, low latency |
| RAM | 8 GB+ |
| Compaction | Enable periodic compaction (`--auto-compaction-retention`) |
| Quotas | Set storage quota (`--quota-backend-bytes`) |
| Backups | Automated snapshots every 30 minutes, stored off-cluster |
| Encryption | Enable encryption at rest (`--encryption-provider-config`) |

---

## Lab 02-02-A: Create a Resource and Watch etcd

```bash
# 1. Open a watch on etcd keys in one terminal
minikube ssh
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/minikube/certs/etcd/ca.crt \
  --cert=/var/lib/minikube/certs/etcd/server.crt \
  --key=/var/lib/minikube/certs/etcd/server.key \
  watch /registry/pods/default --prefix &

exit
```

```bash
# 2. In another terminal, create a pod
kubectl run test-pod --image=nginx:1.25

# 3. Watch the etcd terminal — you'll see a write event
# 4. Delete the pod and watch for the delete event
kubectl delete pod test-pod
```

## Lab 02-02-B: Take and Verify a Backup

```bash
minikube ssh

# Create backup
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/minikube/certs/etcd/ca.crt \
  --cert=/var/lib/minikube/certs/etcd/server.crt \
  --key=/var/lib/minikube/certs/etcd/server.key \
  snapshot save /tmp/training-backup.db

# Check it
ETCDCTL_API=3 etcdctl snapshot status /tmp/training-backup.db --write-out=table
# Should show: hash, revision, totalKey, totalSize

exit
```

---

## Next: [03 — kube-scheduler](./03-scheduler.md)
