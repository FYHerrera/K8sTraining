# 02-03 — kube-scheduler

## What is it?

The `kube-scheduler` is responsible for **deciding which node a Pod should run on**. It does **not** start containers — that's the kubelet's job. The scheduler only makes the placement decision.

```
New Pod (no node assigned)
         │
         ▼
  kube-scheduler
  "Which node should this pod go on?"
         │
         ▼
  Pod.spec.nodeName = "node-3"   ← written to etcd via API server
         │
         ▼
  kubelet on node-3:
  "I have a new pod to start!"
```

---

## The Scheduling Cycle

Scheduling happens in two phases:

### Phase 1: Filtering (Predicates)

The scheduler **eliminates nodes** that cannot run the pod:

| Filter | Description |
|--------|-------------|
| `NodeName` | Pod requests a specific node name |
| `NodeUnschedulable` | Node is marked unschedulable (cordoned) |
| `NodeResourcesFit` | Node has enough CPU/memory |
| `NodePorts` | Required host ports are not in use |
| `PodToleratesNodeTaints` | Pod tolerates the node's taints |
| `NodeAffinity` | Node matches pod's nodeAffinity rules |
| `VolumeBinding` | Required PersistentVolumes can be bound |

After filtering, you have a **list of feasible nodes**.

### Phase 2: Scoring (Priorities)

The scheduler **ranks** the feasible nodes by score:

| Scorer | Description |
|--------|-------------|
| `LeastAllocated` | Prefers nodes with most free resources |
| `BalancedAllocation` | Balances CPU and memory usage |
| `ImageLocality` | Prefer nodes that already have the container image |
| `InterPodAffinity` | Prefers nodes near (or far from) other pods |

The highest-scoring node wins.

```
All Nodes:  [node1, node2, node3, node4, node5]
                          │
                     Filtering
                          │
Feasible Nodes:   [node2, node4, node5]
                          │
                      Scoring
                          │
Scores:           node2=70, node4=85, node5=60
                          │
                    Winner: node4
```

---

## Influencing Scheduling Decisions

### 1. Node Selector (Simple)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  nodeSelector:
    gpu: "true"           # Only schedule on nodes with this label
  containers:
  - name: app
    image: nvidia/cuda:12.0-base
```

```bash
# Label a node
kubectl label node minikube gpu=true
kubectl run gpu-pod --image=nvidia/cuda:12.0-base
kubectl get pod gpu-pod -o wide   # Should land on minikube
```

### 2. Node Affinity (Flexible)

More expressive than nodeSelector. Supports `In`, `NotIn`, `Exists`, `Gt`, `Lt` operators.

```yaml
spec:
  affinity:
    nodeAffinity:
      # MUST be on a node in us-east-1a or us-east-1b
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values:
            - us-east-1a
            - us-east-1b
      # PREFER nodes with SSD
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 50
        preference:
          matchExpressions:
          - key: disk-type
            operator: In
            values:
            - ssd
```

### 3. Pod Affinity & Anti-Affinity

Schedule pods **near or away from** other pods:

```yaml
spec:
  affinity:
    # Run on same node as pods labeled app=cache
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: cache
        topologyKey: kubernetes.io/hostname

    # Don't run on same node as other pods labeled app=web
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: web
          topologyKey: kubernetes.io/hostname
```

### 4. Taints and Tolerations

**Taints** repel pods from nodes. **Tolerations** allow pods to schedule on tainted nodes.

```bash
# Taint a node: "This node is dedicated to GPU workloads"
kubectl taint nodes minikube gpu=true:NoSchedule

# Now regular pods won't be scheduled here
# To schedule on this node, a pod must tolerate the taint:
```

```yaml
spec:
  tolerations:
  - key: "gpu"
    operator: "Equal"
    value: "true"
    effect: "NoSchedule"
```

Taint effects:
| Effect | Description |
|--------|-------------|
| `NoSchedule` | New pods won't be scheduled here (existing pods stay) |
| `PreferNoSchedule` | Try not to schedule here, but allowed |
| `NoExecute` | New pods won't be scheduled + existing pods are evicted |

```bash
# Remove a taint
kubectl taint nodes minikube gpu=true:NoSchedule-
```

### 5. Resource Requests (most important!)

The scheduler uses **resource requests** (not limits) for placement:

```yaml
spec:
  containers:
  - name: app
    image: myapp:1.0
    resources:
      requests:
        cpu: "500m"       # 0.5 CPU cores — scheduler uses this
        memory: "256Mi"   # 256 MB RAM — scheduler uses this
      limits:
        cpu: "1"          # Max CPU
        memory: "512Mi"   # Max memory (OOM kill if exceeded)
```

A node won't be selected if it doesn't have enough **allocatable** resources to satisfy the requests.

---

## Observing the Scheduler

```bash
# Scheduler pod
kubectl get pod kube-scheduler-minikube -n kube-system

# Scheduler logs
kubectl logs kube-scheduler-minikube -n kube-system | tail -30

# Static pod manifest
minikube ssh
cat /etc/kubernetes/manifests/kube-scheduler.yaml
exit
```

---

## What happens when no node can be scheduled?

The pod stays in **Pending** state:

```bash
# Force a pod with impossible requirements
kubectl run impossible \
  --image=nginx \
  --overrides='{"spec":{"nodeSelector":{"nonexistent-label":"true"}}}'

kubectl get pod impossible
# STATUS: Pending

kubectl describe pod impossible
# Events:
#   Warning  FailedScheduling  0/1 nodes are available: 1 node(s) didn't match Pod's node affinity/selector.
```

---

## Custom Schedulers

Kubernetes allows you to run **multiple schedulers**. A pod can reference a custom scheduler:

```yaml
spec:
  schedulerName: my-custom-scheduler   # default: "default-scheduler"
```

Custom schedulers are useful for:
- ML/AI workloads with special hardware requirements
- Cost-optimized placement
- Gang scheduling (all-or-nothing placement)

---

## Lab 02-03-A: Observe Scheduling

```bash
# 1. Create a deployment and watch scheduling events
kubectl create deployment test-sched --image=nginx --replicas=3
kubectl get pods -o wide   # See which node each pod landed on (minikube only has 1)

# 2. Check events for scheduling decisions
kubectl get events --field-selector reason=Scheduled

# 3. Cordon the node (mark unschedulable)
kubectl cordon minikube
kubectl scale deployment test-sched --replicas=5
kubectl get pods    # New pods will be Pending

# 4. Uncordon it
kubectl uncordon minikube
kubectl get pods    # Pending pods now get scheduled

# 5. Clean up
kubectl delete deployment test-sched
```

## Lab 02-03-B: Resource-Based Scheduling

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: big-pod
spec:
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        cpu: "100"       # Impossible: 100 CPUs
        memory: "100Gi"  # Impossible: 100 GB RAM
EOF

kubectl get pod big-pod
# Status: Pending

kubectl describe pod big-pod
# Events: 0/1 nodes are available: 1 Insufficient cpu, 1 Insufficient memory.

kubectl delete pod big-pod
```

---

## Next: [04 — kube-controller-manager](./04-controller-manager.md)
