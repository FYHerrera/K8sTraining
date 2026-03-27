# 02-04 — kube-controller-manager

## What is it?

The `kube-controller-manager` is a **collection of controllers** compiled into a single binary. Controllers are control loops that:

1. **Watch** the current state of resources (via the API server)
2. **Compare** current state to desired state
3. **Act** to make current state match desired state

```
loop forever:
  current_state = api_server.get(resource)
  desired_state = spec.desired
  if current_state != desired_state:
      take_action()
```

This is called the **reconciliation loop** — the fundamental mechanism behind all of Kubernetes.

---

## The Controllers

The controller manager runs **dozens of controllers** simultaneously. Here are the most important ones:

| Controller | Watches | Action |
|-----------|---------|--------|
| **Deployment** | Deployments | Creates/updates ReplicaSets |
| **ReplicaSet** | ReplicaSets | Creates/deletes Pods to maintain replica count |
| **StatefulSet** | StatefulSets | Creates/deletes ordered, numbered Pods |
| **DaemonSet** | DaemonSets | Ensures one pod per node |
| **Job** | Jobs | Creates pods to run to completion |
| **CronJob** | CronJobs | Creates Jobs on a schedule |
| **Node** | Nodes | Evicts pods from unhealthy nodes |
| **Service Account** | Namespaces | Creates default ServiceAccounts |
| **Namespace** | Namespaces | Cleans up resources in deleted namespaces |
| **Endpoint** | Services & Pods | Populates Endpoints objects |
| **PersistentVolume** | PVs, PVCs | Binds PVs to PVCs |
| **TTLAfterFinished** | Jobs | Cleans up completed Jobs |

---

## How Controllers Work — The Deployment Controller in Detail

Let's trace what happens when you create a Deployment:

```
kubectl apply -f deployment.yaml
        │
        ▼
  API Server writes Deployment to etcd
        │
        ▼
  Deployment Controller (watching Deployments)
  "New Deployment! No ReplicaSet exists yet."
  Creates ReplicaSet → API server writes to etcd
        │
        ▼
  ReplicaSet Controller (watching ReplicaSets)
  "New ReplicaSet! Wants 3 replicas, has 0."
  Creates 3 Pod objects → API server writes to etcd
        │
        ▼
  Scheduler (watching Pods with no nodeName)
  "3 unscheduled pods! Assign them to nodes."
  Updates Pod.spec.nodeName → API server writes to etcd
        │
        ▼
  kubelet on each node (watching pods assigned to it)
  "New pod assigned to me! Starting container..."
```

### Scale a Deployment

```
kubectl scale deployment nginx --replicas=5
        │
        ▼
  API server updates Deployment.spec.replicas = 5
        │
        ▼
  Deployment Controller:
  "Deployment wants 5, has 3. Update ReplicaSet."
  Updates ReplicaSet.spec.replicas = 5
        │
        ▼
  ReplicaSet Controller:
  "ReplicaSet wants 5, has 3. Create 2 pods."
  Creates 2 new Pod objects
```

---

## The Node Controller

The node controller monitors node health:

```
Every 5s: kubelet sends heartbeat to API server
         (updates Node.status.conditions)

Node Controller watches Node conditions:
  if node.Ready = True  → all good
  if node.Ready = False for 40s → mark pods as Unknown
  if node.Ready = Unknown/False for 5min → evict pods (mark for rescheduling)
```

```bash
# Simulate a node failure (minikube only has 1 node, so be careful)
kubectl describe node minikube | grep -A10 "Conditions:"
```

---

## Observing the Controller Manager

```bash
# Controller manager pod
kubectl get pod kube-controller-manager-minikube -n kube-system

# Logs
kubectl logs kube-controller-manager-minikube -n kube-system | tail -30

# Static pod manifest
minikube ssh
cat /etc/kubernetes/manifests/kube-controller-manager.yaml
exit
```

Key flags:
```
--controllers=*                    # Run all controllers ("*" = all)
--leader-elect=true               # Use leader election (for HA)
--cluster-cidr=10.244.0.0/16      # Pod IP range
--service-cluster-ip-range=10.96.0.0/12  # Service IP range
--node-monitor-period=5s           # How often to check nodes
--node-monitor-grace-period=40s    # Before marking node unhealthy
--pod-eviction-timeout=5m          # Before evicting pods from Dead node
```

---

## Leader Election

In HA clusters, multiple controller manager instances run simultaneously — but **only one is active**. The others are on standby. This is **leader election**.

Leader election uses a **Lease** object in Kubernetes:

```bash
# Watch the leader lease
kubectl get lease kube-controller-manager -n kube-system -o yaml
```

The holder of the lease is the active leader. If the leader crashes, another instance acquires the lease within a few seconds.

---

## Custom Controllers (Operators)

You can write **your own controllers** using the Kubernetes API. This is the basis of the **Operator pattern**:

```
Your Custom Resource (CRD):
  kind: PostgresCluster
  spec:
    replicas: 3
    version: "15"

Your Operator (custom controller):
  Watches PostgresCluster objects
  Creates Deployments, Services, PVCs
  Handles upgrades, failover, backups
```

Popular operators:
- Prometheus Operator
- cert-manager
- ArgoCD
- Strimzi (Kafka)
- CockroachDB Operator

---

## Lab 02-04-A: Watch Reconciliation in Action

```bash
# 1. Create a deployment
kubectl create deployment reconcile-demo --image=nginx --replicas=3

# 2. Wait for all pods
kubectl get pods -l app=reconcile-demo -w &

# 3. Manually delete one pod (controller will recreate it)
POD=$(kubectl get pods -l app=reconcile-demo -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod $POD

# 4. Watch the controller recreate it immediately
# (within a second or two, a new pod appears)

kill %1

# 5. Clean up
kubectl delete deployment reconcile-demo
```

## Lab 02-04-B: Observe the Owner Reference Chain

```bash
# Create a deployment
kubectl create deployment chain-demo --image=nginx --replicas=2

# See the owner references (Deployment → ReplicaSet → Pod)
kubectl get replicasets -l app=chain-demo -o yaml | grep -A5 ownerReferences
kubectl get pods -l app=chain-demo -o yaml | grep -A5 ownerReferences

# If you delete the ReplicaSet, the Deployment controller recreates it
RS=$(kubectl get rs -l app=chain-demo -o jsonpath='{.items[0].metadata.name}')
kubectl delete rs $RS
kubectl get rs -l app=chain-demo  # New RS appears

kubectl delete deployment chain-demo
```

---

## Summary: How Control Plane Fits Together

```
You: kubectl apply -f desired-state.yaml
         │
         ▼
  kube-apiserver  (validates, stores in etcd)
         │
         ▼
  kube-controller-manager  (reconciles desired vs actual)
         │
         ▼
  kube-scheduler  (assigns pods to nodes)
         │
         ▼
  kubelet  (actually starts containers)
```

---

## Next Module: [Module 03 — Worker Nodes](../03-worker-nodes/README.md)
