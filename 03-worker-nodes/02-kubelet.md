# 03-02 — kubelet

## What is it?

The `kubelet` is the **node agent** — the main process running on every worker node that makes things happen. It is the bridge between the control plane and the container runtime.

```
Control Plane                    Worker Node
─────────────                    ───────────
API Server  ◄────────────────►  kubelet
                (watches for     (starts/stops containers,
                 my pods)         reports status back)
                                      │
                                      ▼
                                container runtime
                               (containerd/CRI-O)
```

The kubelet is started as a **systemd service** on each node (not as a pod) — it has to exist before pods can run.

---

## What kubelet Does

The kubelet continuously:

1. **Watches the API server** for pods assigned to its node (`spec.nodeName = "this-node"`)
2. **Calls the container runtime** (via CRI) to start/stop/restart containers
3. **Mounts volumes** into pods
4. **Injects ConfigMaps and Secrets** into pods as files or environment variables
5. **Runs health checks** (liveness, readiness, startup probes)
6. **Reports status** back to the API server (pod status, resource usage)
7. **Manages Static Pods** — reads YAML from `/etc/kubernetes/manifests/`

---

## kubelet and Static Pods

Static pods are pods defined by YAML files in a directory that kubelet watches (`--pod-manifest-path`). The kubelet starts them directly, without going through the scheduler.

This is how **control plane components** run in minikube!

```bash
minikube ssh
ls /etc/kubernetes/manifests/
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml

# If you modify or delete one of these, kubelet immediately acts on it
exit
```

```bash
# Their mirror objects show up in kube-system
kubectl get pods -n kube-system | grep minikube
# etcd-minikube
# kube-apiserver-minikube
# kube-controller-manager-minikube
# kube-scheduler-minikube
```

---

## Pod Lifecycle Management

### Pod Phases

| Phase | Description |
|-------|-------------|
| `Pending` | Pod accepted, containers not yet started |
| `Running` | At least one container is running |
| `Succeeded` | All containers completed successfully |
| `Failed` | At least one container failed |
| `Unknown` | Cannot get pod status (node problem) |

### Container States

| State | Description |
|-------|-------------|
| `Waiting` | Not running yet (pulling image, pending) |
| `Running` | Container is executing |
| `Terminated` | Container finished or was killed |

```bash
kubectl run lifecycle-demo --image=nginx
kubectl get pod lifecycle-demo

# Detailed status
kubectl describe pod lifecycle-demo | grep -A20 "Containers:"
```

---

## Health Probes

kubelet runs health checks on containers and acts based on the result:

### Liveness Probe — Is this container healthy?

If the liveness probe fails, kubelet **restarts** the container.

```yaml
spec:
  containers:
  - name: app
    image: myapp:1.0
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 30    # Wait 30s after start before probing
      periodSeconds: 10          # Probe every 10s
      failureThreshold: 3        # Restart after 3 consecutive failures
```

### Readiness Probe — Is this container ready to serve traffic?

If the readiness probe fails, kubelet **removes the pod from Service endpoints** (stops sending traffic) but does NOT restart it.

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

### Startup Probe — Has the app started yet?

Disables liveness/readiness until the startup probe succeeds. For slow-starting apps.

```yaml
startupProbe:
  httpGet:
    path: /started
    port: 8080
  failureThreshold: 30    # Give app 30 * 10s = 5 minutes to start
  periodSeconds: 10
```

### Probe Methods

| Method | Description |
|--------|-------------|
| `httpGet` | HTTP GET request — success if 200-399 |
| `exec` | Run a command — success if exit code 0 |
| `tcpSocket` | TCP connection — success if port is open |
| `grpc` | gRPC health check |

---

## Observing the kubelet

```bash
# kubelet runs as a systemd service on the node
minikube ssh
systemctl status kubelet

# kubelet configuration
sudo cat /var/lib/kubelet/config.yaml

# kubelet logs
journalctl -u kubelet -n 50 --no-pager

exit
```

### kubelet in the API Server

```bash
# The kubelet registers the node and reports status
kubectl describe node minikube | grep -A20 "Conditions:"
kubectl describe node minikube | grep -A10 "Capacity:"
kubectl describe node minikube | grep -A10 "Allocatable:"
```

`Capacity` = total node resources  
`Allocatable` = Capacity minus resources reserved for system/kubelet

---

## Resource Management

### Requests and Limits

```yaml
resources:
  requests:
    cpu: "250m"      # 0.25 cores — used for scheduling
    memory: "64Mi"   # Used for scheduling
  limits:
    cpu: "500m"      # Max CPU (throttled if exceeded)
    memory: "128Mi"  # Max memory (OOM killed if exceeded)
```

### Quality of Service (QoS) Classes

kubelet uses QoS classes to decide which pods to evict first when the node is under memory pressure:

| QoS Class | Condition | Eviction Priority |
|-----------|-----------|-------------------|
| `Guaranteed` | requests == limits for all containers | Last — safest |
| `Burstable` | requests < limits, or only some set | Middle |
| `BestEffort` | No requests or limits set | First — evicted first |

```bash
# See QoS class of a pod
kubectl describe pod <pod-name> | grep "QoS Class"
```

---

## Node Conditions Reported by kubelet

The kubelet reports these conditions:

```bash
kubectl describe node minikube | grep -A15 "Conditions:"

# Conditions:
#   MemoryPressure    False   → sufficient memory
#   DiskPressure      False   → sufficient disk
#   PIDPressure       False   → sufficient PIDs available
#   Ready             True    → node is healthy
```

If `Ready = False` for > 40 seconds, the node controller marks pods as Unknown and eventually evicts them.

---

## Lab 03-02-A: Health Probe Demo

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: probe-demo
spec:
  containers:
  - name: app
    image: nginx:1.25
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 3
      periodSeconds: 3
EOF

kubectl get pod probe-demo -w &
sleep 10
# Pod should become Running and Ready

# Now simulate a failure by breaking the probe endpoint
kubectl exec probe-demo -- nginx -s stop
# Watch: probe fails → kubelet restarts container → pod recovers

kill %1
kubectl delete pod probe-demo
```

## Lab 03-02-B: OOM Kill Demo

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: oom-demo
spec:
  containers:
  - name: memory-hog
    image: polinux/stress
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "200M", "--vm-hang", "1"]
    resources:
      limits:
        memory: "100Mi"   # Will be OOM killed
EOF

kubectl get pod oom-demo -w
# Status: OOMKilled → Restarting

kubectl describe pod oom-demo | grep -E "State|Reason|Exit Code"
kubectl delete pod oom-demo
```

---

## Next: [03 — kube-proxy](./03-kube-proxy.md)
