# 05-01 — Pods

## What is a Pod?

A **Pod** is the **smallest deployable unit** in Kubernetes. It wraps one or more containers that:

- Share the **same network namespace** (same IP, communicate via localhost)
- Share the **same storage volumes** (if specified)
- Are **scheduled together** on the same node
- **Live and die together**

```
Pod (IP: 10.244.0.5)
├── Container 1: main app (port 8080)
├── Container 2: sidecar (e.g., log shipper)
└── Volume: /data (shared between both containers)
```

In practice, **most pods have one container**. Multi-container pods are used for specific patterns (sidecar, ambassador, adapter).

---

## Pod Specification

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  namespace: default
  labels:
    app: my-app
    version: v1
  annotations:
    description: "Example pod"
spec:
  # Container definitions
  containers:
  - name: main
    image: nginx:1.25
    ports:
    - containerPort: 80
      protocol: TCP
    env:
    - name: ENV_VAR
      value: "hello"
    resources:
      requests:
        cpu: "100m"
        memory: "64Mi"
      limits:
        cpu: "200m"
        memory: "128Mi"
    volumeMounts:
    - name: config-vol
      mountPath: /etc/config

  # Init containers run before main containers start
  initContainers:
  - name: init-setup
    image: busybox:1.36
    command: ['sh', '-c', 'echo initializing... && sleep 2']

  # Volumes available to containers
  volumes:
  - name: config-vol
    emptyDir: {}     # Temp dir, lives as long as the pod

  # Scheduling preferences
  restartPolicy: Always   # Always | OnFailure | Never
  nodeSelector:
    kubernetes.io/os: linux
```

---

## Pod Lifecycle

```
Pending
  │  (image pull, scheduling)
  ▼
Running
  │  (containers executing)
  ├──► Succeeded (all containers exited 0)
  └──► Failed    (at least one container exited non-0)
```

### Container Restart Policies

| Policy | Behavior |
|--------|---------|
| `Always` | Always restart (default for Deployments) |
| `OnFailure` | Restart only if exit code != 0 |
| `Never` | Never restart |

---

## Labels and Selectors

**Labels** are key-value pairs attached to objects. **Selectors** filter objects by labels. This is how Services find pods, how Deployments track their pods, and how NetworkPolicies target pods.

```bash
# Label a pod
kubectl label pod my-pod env=production tier=backend

# Select pods by label
kubectl get pods -l app=my-app
kubectl get pods -l env=production,tier=backend   # AND
kubectl get pods -l 'env in (production, staging)' # IN
kubectl get pods -l 'env notin (test)'             # NOT IN

# Remove a label
kubectl label pod my-pod env-
```

---

## Multi-Container Patterns

### Sidecar Pattern

A helper container runs alongside the main container:

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
    # Writes logs to /var/log/app.log

  - name: log-shipper
    image: fluentbit:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log/app

  volumes:
  - name: logs
    emptyDir: {}
```

### Init Container Pattern

Init containers run **sequentially** before main containers start. Used for:
- Waiting for dependencies
- Populating config files
- Database migrations

```yaml
spec:
  initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command: ['sh', '-c',
      'until nc -z database 5432; do echo waiting for DB; sleep 2; done']
  - name: run-migrations
    image: my-app:1.0
    command: ['./migrate.sh']

  containers:
  - name: app
    image: my-app:1.0
    # Only starts after both init containers succeed
```

---

## Pod Commands and Debugging

```bash
# Create a pod imperatively
kubectl run nginx --image=nginx:1.25 --port=80

# Create from YAML
kubectl apply -f pod.yaml

# Get pod details
kubectl get pod nginx
kubectl get pod nginx -o wide
kubectl get pod nginx -o yaml
kubectl describe pod nginx

# Logs
kubectl logs nginx
kubectl logs nginx --follow
kubectl logs nginx --previous  # Previous container instance (after crash)

# Exec into pod
kubectl exec nginx -- ls /etc/nginx
kubectl exec -it nginx -- /bin/bash

# Copy files
kubectl cp nginx:/etc/nginx/nginx.conf ./nginx.conf  # Pod → local
kubectl cp ./config.yaml nginx:/tmp/config.yaml       # Local → pod

# Port forward
kubectl port-forward pod/nginx 8080:80

# Watch all pod events
kubectl get events --field-selector involvedObject.name=nginx
```

---

## Pod Disruption Budget (PDB)

A PDB limits the number of pods that can be **simultaneously unavailable** during voluntary disruptions (node drain, updates):

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2     # OR: maxUnavailable: 1
  selector:
    matchLabels:
      app: my-app
```

```bash
# Create PDB
kubectl apply -f - <<EOF
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: nginx-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: nginx
EOF

kubectl get pdb
```

---

## Lab 05-01-A: Multi-Container Pod

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: multi-container
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ['sh', '-c', 'while true; do date >> /shared/data.txt; sleep 5; done']
    volumeMounts:
    - name: shared
      mountPath: /shared

  - name: reader
    image: busybox:1.36
    command: ['sh', '-c', 'tail -f /shared/data.txt']
    volumeMounts:
    - name: shared
      mountPath: /shared

  volumes:
  - name: shared
    emptyDir: {}
EOF

# They share the same volume
kubectl logs multi-container -c reader -f &
sleep 15
kill %1

# They share the same network (localhost)
kubectl exec multi-container -c writer -- hostname
kubectl exec multi-container -c reader -- hostname  # Same hostname!

kubectl delete pod multi-container
```

## Lab 05-01-B: Init Container Sequencing

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
  - name: step-1
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Step 1 done" && sleep 3']
  - name: step-2
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Step 2 done" && sleep 3']
  containers:
  - name: main
    image: nginx:1.25
EOF

# Watch the init containers run sequentially
kubectl get pod init-demo -w &
sleep 15
kill %1

# View init container logs
kubectl logs init-demo -c step-1
kubectl logs init-demo -c step-2

kubectl delete pod init-demo
```

---

## Next: [02 — Deployments](./02-deployments.md)
