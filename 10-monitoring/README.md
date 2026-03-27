# Module 10 — Monitoring & Logging

Knowing your cluster is running is not enough — you need to know **how** it's running. This module covers:

- **Metrics Server** — core CPU/memory metrics
- **Prometheus + Grafana** — full metrics stack
- **Log aggregation** — centralized logging patterns

---

## The Observability Pillars

```
┌──────────────────────────────────────────────────────┐
│                   Observability                      │
│                                                      │
│  Metrics     │  Logs          │  Traces              │
│  (numbers)   │  (events/text) │  (request flow)      │
│              │                │                      │
│  Prometheus  │  Fluentbit     │  Jaeger/Zipkin       │
│  Grafana     │  Loki          │  OpenTelemetry       │
└──────────────────────────────────────────────────────┘
```

---

## 1. Metrics Server

The **Metrics Server** is a lightweight in-cluster metrics aggregator. It collects CPU/memory from kubelets and exposes them via the Kubernetes Metrics API. Required for:

- `kubectl top nodes`
- `kubectl top pods`
- **Horizontal Pod Autoscaler (HPA)**

```bash
# Enable in minikube
minikube addons enable metrics-server

# Verify
kubectl get pods -n kube-system | grep metrics-server

# Wait for it to collect data (about 60s)
sleep 60

# Node resource usage
kubectl top nodes

# Pod resource usage
kubectl top pods -n kube-system
kubectl top pods --all-namespaces --sort-by=memory
```

### Horizontal Pod Autoscaler (HPA)

HPA uses Metrics Server data to automatically scale deployments:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50    # Scale up when avg CPU > 50%
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 70
```

```bash
# Create HPA
kubectl autoscale deployment web --cpu-percent=50 --min=2 --max=10

# Watch HPA
kubectl get hpa -w

# Apply load to trigger scaling (separate terminal)
kubectl run load-gen --image=busybox:1.36 --rm -it -- \
  /bin/sh -c "while true; do wget -q -O- http://web; done"
```

---

## 2. Prometheus & Grafana

The standard K8s monitoring stack:

```
Applications/K8s → expose metrics at /metrics (Prometheus format)
                              │
                         Prometheus   (scrapes, stores time-series)
                              │
                           Grafana    (visualizes dashboards)
```

### Install with Helm (kube-prometheus-stack)

```bash
# Add Prometheus community chart repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install the full stack (Prometheus + Grafana + exporters)
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false

# Wait for all components to be ready
kubectl get pods -n monitoring -w
```

### Access Grafana

```bash
# Get Grafana password
kubectl get secret monitoring-grafana -n monitoring \
  -o jsonpath='{.data.admin-password}' | base64 -d && echo

# Port forward to Grafana
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &

# Open http://localhost:3000
# Username: admin
# Password: from above command
```

Pre-built dashboards:
- **K8s / Cluster Overview** — node capacity, pod counts
- **K8s / Nodes** — per-node CPU, memory, disk, network
- **K8s / Workloads** — per-namespace/deployment metrics
- **K8s / Pods** — per-pod details

### Access Prometheus

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 &
# Open http://localhost:9090
```

Try these PromQL queries:
```promql
# CPU usage by pod
rate(container_cpu_usage_seconds_total{container!=""}[5m])

# Memory usage by pod
container_memory_working_set_bytes{container!=""}

# Pods not running
kube_pod_status_phase{phase!="Running", phase!="Succeeded"}

# Node CPU usage %
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (node)
```

---

## 3. Custom Application Metrics

Your app can expose metrics in **Prometheus format**:

```python
# Python example with prometheus_client
from prometheus_client import Counter, Histogram, start_http_server
import time

REQUEST_COUNT = Counter('app_requests_total', 'Total requests', ['method', 'endpoint'])
REQUEST_LATENCY = Histogram('app_request_duration_seconds', 'Request latency')

@app.route('/api/data')
def get_data():
    REQUEST_COUNT.labels(method='GET', endpoint='/api/data').inc()
    with REQUEST_LATENCY.time():
        return process_data()

start_http_server(8080)  # Exposes /metrics on port 8080
```

### ServiceMonitor — Tell Prometheus to Scrape Your App

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-monitor
  namespace: default
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
  - port: metrics     # Port name in your Service
    interval: 30s
    path: /metrics
```

---

## 4. Alerting with AlertManager

```yaml
# PrometheusRule — define alerts
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: my-alerts
  namespace: monitoring
spec:
  groups:
  - name: workload-alerts
    rules:
    - alert: PodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod {{ $labels.pod }} is crash looping"
        description: "Pod {{ $labels.namespace }}/{{ $labels.pod }} restarts: {{ $value }}"

    - alert: HighCPUUsage
      expr: |
        sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod, namespace)
        / sum(kube_pod_container_resource_limits{resource="cpu"}) by (pod, namespace)
        > 0.9
      for: 10m
      labels:
        severity: critical
      annotations:
        summary: "High CPU on {{ $labels.pod }}"
```

---

## 5. Logging

### Reading Logs with kubectl

```bash
# Single pod
kubectl logs my-pod

# Follow (like tail -f)
kubectl logs my-pod -f

# Last 100 lines
kubectl logs my-pod --tail=100

# Multi-container pod
kubectl logs my-pod -c my-container

# Previous container instance (post-crash)
kubectl logs my-pod --previous

# All pods with a label
kubectl logs -l app=my-app --tail=50

# With timestamps
kubectl logs my-pod --timestamps
```

### Log Architecture

K8s itself doesn't aggregate logs. You need a log collector + storage:

```
Node 1: Pods → stdout/stderr → /var/log/containers/*.log
Node 2: Pods → stdout/stderr → /var/log/containers/*.log
         │
         ▼
  Fluentbit DaemonSet (reads log files from each node)
         │
         ▼
  Log Storage:
    - Elasticsearch + Kibana (EFK stack)
    - Loki + Grafana (lightweight, label-based)
    - Splunk, Datadog, CloudWatch...
```

### Install Loki + Grafana (lightweight logging)

```bash
helm repo add grafana https://grafana.github.io/helm-charts

# Install Loki stack (Loki + Promtail)
helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set promtail.enabled=true \
  --set loki.enabled=true

# Loki is now available in Grafana as a data source
# Explore → Loki → query logs
```

LogQL queries in Grafana:
```logql
# All logs from nginx pods
{app="nginx"}

# Error logs from all pods in production namespace
{namespace="production"} |= "error"

# Log rate by pod
rate({namespace="default"}[5m])
```

---

## 6. Vertical Pod Autoscaler (VPA)

VPA automatically **adjusts resource requests/limits** for pods:

```bash
# Install VPA
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-install.sh

# Create VPA for a deployment
kubectl apply -f - <<EOF
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Off"    # Off | Initial | Recreate | Auto
  resourcePolicy:
    containerPolicies:
    - containerName: my-container
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 4
        memory: 4Gi
EOF

# See recommendations
kubectl describe vpa my-app-vpa
```

---

## Lab 10-A: HPA in Action

```bash
# 1. Deploy an app with CPU requests
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
      - name: php-apache
        image: registry.k8s.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 200m
EOF

kubectl expose deployment php-apache --port=80

# 2. Create HPA
kubectl autoscale deployment php-apache \
  --cpu-percent=50 \
  --min=1 \
  --max=10

kubectl get hpa

# 3. Generate load (separate terminal)
kubectl run --rm -i load-generator \
  --image=busybox:1.36 \
  -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done" &

# 4. Watch scaling
kubectl get hpa -w &
kubectl get pods -l app=php-apache -w &

sleep 60

# 5. Stop load
kill %2   # Stop load generator
kill %1   # Stop hpa watch

# 6. Watch scale down (takes a few minutes)
kubectl get hpa
kubectl get pods -l app=php-apache

kubectl delete deployment php-apache
kubectl delete service php-apache
kubectl delete hpa php-apache
```

---

## Lab 10-B: Deploy Prometheus and Query Metrics

```bash
# (Requires helm and metrics-server enabled)

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install prom prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=1h

kubectl get pods -n monitoring -w
# Wait until all are Running

# Port forward Grafana
kubectl port-forward -n monitoring svc/prom-grafana 3000:80 &

echo "Open http://localhost:3000 — admin / admin123"
echo "Go to Dashboards → Browse → Kubernetes"

# Clean up
kill %1
helm uninstall prom -n monitoring
kubectl delete namespace monitoring
```

---

## Summary: K8s Training Complete!

You've covered the full Kubernetes stack:

| Module | What You Learned |
|--------|-----------------|
| 00 | Tools: kubectl, minikube, kind, helm |
| 01 | Architecture: the 2-plane model |
| 02 | Control plane: API server, etcd, scheduler, controller-manager |
| 03 | Worker nodes: container runtime, kubelet, kube-proxy |
| 04 | Networking: CNI, CoreDNS, NetworkPolicies |
| 05 | Workloads: Pods, Deployments, StatefulSets, DaemonSets, Jobs |
| 06 | Services & Ingress: ClusterIP, NodePort, LoadBalancer |
| 07 | Config & Secrets: ConfigMaps, Secrets |
| 08 | Storage: PV, PVC, StorageClasses |
| 09 | Security: RBAC, ServiceAccounts |
| 10 | Observability: Prometheus, Grafana, Logging |

### What to Study Next

- **CKA** (Certified Kubernetes Administrator) — admin skills, cluster setup, troubleshooting
- **CKAD** (Certified Kubernetes Application Developer) — workload design, deployments
- **CKS** (Certified Kubernetes Security Specialist) — hardening, policies, security tooling
- **GitOps** — ArgoCD, Flux — deploy K8s resources from git
- **Service Mesh** — Istio, Linkerd — mTLS, traffic management, observability
- **Operators** — writing custom controllers for your own resources
