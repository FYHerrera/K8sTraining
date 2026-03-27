# 02-01 — kube-apiserver

## What is it?

The `kube-apiserver` is the **single entry point** for all Kubernetes operations. It is an HTTP/HTTPS REST API server that:

- Receives every `kubectl` command
- Receives communication from every K8s component
- Authenticates and authorizes all requests
- Validates request payloads
- Reads/writes cluster state to etcd
- Notifies watchers (controllers, schedulers, kubelets) of changes

```
kubectl       ──►
kube-scheduler ──►
kubelet        ──►   kube-apiserver  ──► etcd (read/write)
controllers    ──►
external tools ──►
```

**Nothing in Kubernetes bypasses the API server.** etcd is never accessed directly by any component other than the API server.

---

## How It Works

### Request Pipeline

Every request to the API server passes through a pipeline:

```
1. Authentication     — Who are you? (certificate, token, webhook)
2. Authorization      — Are you allowed? (RBAC, ABAC, Webhook)
3. Admission Control  — Mutation & Validation (webhooks + built-ins)
4. Validation         — Is the object schema valid?
5. Persistence        — Write to etcd
6. Response           — Return result to caller
```

### Watch Mechanism

The API server implements a **watch** mechanism. Instead of polling, components open a long-lived HTTP connection and receive events when objects change:

```bash
# See it yourself — watch pods in real time
kubectl get pods --watch
```

Behind the scenes: `kubectl` sends `GET /api/v1/namespaces/default/pods?watch=true` and the API server streams changes.

### API Groups and Versioning

The K8s API is organized into **groups** and **versions**:

```
/api/v1                        → core group (pods, services, nodes...)
/apis/apps/v1                  → apps group (deployments, daemonsets...)
/apis/batch/v1                 → batch group (jobs, cronjobs...)
/apis/networking.k8s.io/v1     → networking (ingress, networkpolicies...)
/apis/rbac.authorization.k8s.io/v1  → RBAC
```

```bash
# List all API endpoints
kubectl api-resources
kubectl api-versions
```

---

## Observing the API Server

### Find the Pod

```bash
kubectl get pod kube-apiserver-minikube -n kube-system -o yaml
```

### Inspect the Static Pod Manifest

```bash
minikube ssh
cat /etc/kubernetes/manifests/kube-apiserver.yaml
```

Key flags you'll see:
```
--advertise-address=192.168.49.2          # IP where API server listens
--etcd-servers=https://127.0.0.1:2379     # Where etcd is
--client-ca-file=/var/lib/minikube/certs/ca.crt    # CA for client auth
--tls-cert-file=...                        # TLS certificate
--tls-private-key-file=...                 # TLS private key
--authorization-mode=Node,RBAC             # Authorization methods
--enable-admission-plugins=...             # Admission controllers
--service-cluster-ip-range=10.96.0.0/12   # IP range for services
```

### API Server Logs

```bash
kubectl logs kube-apiserver-minikube -n kube-system | tail -50
```

---

## Communicating with the API Server Directly

The API server is just an HTTP server. You can talk to it directly:

```bash
# Start a proxy to the API server (handles auth for you)
kubectl proxy --port=8001 &

# Now hit the API directly
curl http://localhost:8001/api/v1/namespaces/default/pods
curl http://localhost:8001/api/v1/nodes
curl http://localhost:8001/apis/apps/v1/deployments

# Stop the proxy
kill %1
```

### Raw Request with Certificate Auth

```bash
# Get the credentials from kubeconfig
APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
TOKEN=$(kubectl create token default --duration=1h)

curl -k -H "Authorization: Bearer $TOKEN" $APISERVER/api/v1/namespaces/default/pods
```

---

## Admission Controllers

**Admission controllers** are plugins that intercept API requests **after** authentication/authorization but **before** persistence. They can:
- **Mutate** — add/change fields (e.g., inject sidecars, add default resource limits)
- **Validate** — reject requests that don't meet policy

```bash
# See which admission controllers are active
minikube ssh
grep admission /etc/kubernetes/manifests/kube-apiserver.yaml
exit
```

Common built-in admission controllers:
| Controller | What it does |
|-----------|-------------|
| `NamespaceLifecycle` | Prevents creating resources in terminating namespaces |
| `LimitRanger` | Enforces resource limits from LimitRange objects |
| `ResourceQuota` | Enforces ResourceQuota objects |
| `ServiceAccount` | Auto-mounts service account tokens |
| `NodeRestriction` | Limits what kubelets can modify |

---

## High Availability

In production, the API server is **replicated** across multiple control plane nodes (typically 3). A load balancer sits in front:

```
                    ┌─────────────────────────┐
kubectl  ──HTTPS──► │   Load Balancer (VIP)   │
                    └──────────┬──────────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
       apiserver-1        apiserver-2       apiserver-3
              │                │                │
              └────────────────┼────────────────┘
                               ▼
                         etcd cluster
```

All API servers are **stateless** — state lives only in etcd.

---

## Lab 02-01-A: Explore the API

```bash
# 1. Proxy and browse
kubectl proxy --port=8001 &

# 2. What's at the root?
curl http://localhost:8001/ | python3 -m json.tool

# 3. List all pods in kube-system via raw API
curl http://localhost:8001/api/v1/namespaces/kube-system/pods | \
  python3 -m json.tool | grep '"name"' | head -20

# 4. Watch pods (press Ctrl+C after a few seconds)
curl "http://localhost:8001/api/v1/namespaces/default/pods?watch=1"

kill %1
```

## Lab 02-01-B: Test Authentication

```bash
# Try without credentials (should fail)
APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
curl -k $APISERVER/api/v1/pods
# Should return: 401 Unauthorized

# With a token
TOKEN=$(kubectl create token default --duration=1h)
curl -k -H "Authorization: Bearer $TOKEN" $APISERVER/api/v1/namespaces/default/pods
```

---

## Next: [02 — etcd](./02-etcd.md)
