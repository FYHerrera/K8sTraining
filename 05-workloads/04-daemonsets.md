# 05-04 — DaemonSets

## What is a DaemonSet?

A **DaemonSet** ensures that **one pod runs on every node** (or a subset of nodes). When a new node joins the cluster, the DaemonSet controller automatically adds a pod to it. When a node is removed, the pod is garbage collected.

```
Cluster:           DaemonSet "log-collector":
  Node 1  ──────►  log-collector-abc
  Node 2  ──────►  log-collector-def
  Node 3  ──────►  log-collector-ghi

New node joins:
  Node 4  ──────►  log-collector-jkl  (automatic!)
```

---

## When to Use a DaemonSet

- **Log collection** — Fluentd, Fluentbit — must collect logs from every node
- **Monitoring agents** — Prometheus node-exporter, Datadog agent
- **Network plugins** — CNI plugins, kube-proxy itself
- **Storage plugins** — CSI drivers
- **Security agents** — Falco, Sysdig
- **Node-level config** — anything that needs to run once per node

```bash
# kube-proxy IS a DaemonSet
kubectl get daemonset -n kube-system
# NAME         DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR
# kube-proxy   1         1         1       1            1           kubernetes.io/os=linux
```

---

## DaemonSet Manifest

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter

  updateStrategy:
    type: RollingUpdate          # RollingUpdate | OnDelete
    rollingUpdate:
      maxUnavailable: 1

  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      # Run on all nodes including control plane
      tolerations:
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule

      # Access host network (for network metrics)
      hostNetwork: true
      hostPID: true

      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.7.0
        ports:
        - containerPort: 9100
          hostPort: 9100         # Expose on node's IP directly
        securityContext:
          readOnlyRootFilesystem: true
          runAsNonRoot: true
          runAsUser: 65534
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true

      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
```

---

## DaemonSet on Subset of Nodes

You can run a DaemonSet on only certain nodes using `nodeSelector` or `nodeAffinity`:

```yaml
spec:
  template:
    spec:
      nodeSelector:
        gpu: "true"     # Only on GPU nodes
```

Or with taints/tolerations:
```yaml
spec:
  template:
    spec:
      tolerations:
      - key: "gpu"
        operator: "Exists"
        effect: "NoSchedule"
```

---

## DaemonSet vs Deployment

| Feature | DaemonSet | Deployment |
|---------|-----------|-----------|
| Replicas | 1 per node (automatic) | Fixed count |
| Scaling | Auto when nodes added/removed | Manual or HPA |
| Pod per node? | Yes | No (scheduler decides) |
| Use case | Node-level infrastructure | Application replicas |

---

## Lab 05-04-A: Deploy a Log Collector DaemonSet

```bash
# 1. Deploy a simple DaemonSet
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: logger
  labels:
    app: logger
spec:
  selector:
    matchLabels:
      app: logger
  template:
    metadata:
      labels:
        app: logger
    spec:
      tolerations:
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
      containers:
      - name: logger
        image: busybox:1.36
        command: ['sh', '-c', 'while true; do echo "Log from $(hostname) at $(date)"; sleep 5; done']
        resources:
          requests:
            cpu: 10m
            memory: 10Mi
EOF

# 2. One pod per node
kubectl get daemonset logger
kubectl get pods -l app=logger -o wide

# 3. View logs (one per node)
kubectl logs -l app=logger

# 4. Add a node (minikube limitation — add a fake label to see behavior)
# With kind multi-node:
# kind create cluster --name ds-test --config kind-multi-node.yaml
# kubectl get pods -l app=logger -o wide  # Shows one pod per node

# 5. Update the DaemonSet (rolling update)
kubectl set image daemonset/logger logger=busybox:latest
kubectl rollout status daemonset/logger

# 6. Clean up
kubectl delete daemonset logger
```

---

## Lab 05-04-B: Node Exporter DaemonSet

```bash
# 1. Create monitoring namespace
kubectl create namespace monitoring

# 2. Deploy node exporter
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      tolerations:
      - operator: Exists   # Tolerate ALL taints — run on every node
      hostPID: true
      hostNetwork: true
      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.7.0
        args:
        - "--path.procfs=/host/proc"
        - "--path.sysfs=/host/sys"
        ports:
        - containerPort: 9100
          hostPort: 9100
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
EOF

kubectl get pods -n monitoring -o wide

# 3. Port forward and see metrics
kubectl port-forward -n monitoring daemonset/node-exporter 9100:9100 &
curl http://localhost:9100/metrics | head -30

kill %1

# 4. Clean up
kubectl delete namespace monitoring
```

---

## Next: [05 — Jobs & CronJobs](./05-jobs-cronjobs.md)
