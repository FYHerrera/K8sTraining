# 05-02 — Deployments

## What is a Deployment?

A **Deployment** is the standard way to run **stateless applications** in Kubernetes. It provides:

- **Declarative updates** — describe what you want, K8s figures out how to get there
- **Replica management** — always maintains the desired number of pods
- **Rolling updates** — deploy new versions without downtime
- **Rollback** — instantly revert to a previous version

```
Deployment (desired: 3 replicas of nginx:1.25)
  └── ReplicaSet (nginx-abc123)
        ├── Pod 1: nginx:1.25
        ├── Pod 2: nginx:1.25
        └── Pod 3: nginx:1.25
```

---

## Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 3                    # How many pods to run

  selector:                      # How the Deployment finds "its" pods
    matchLabels:
      app: nginx

  strategy:
    type: RollingUpdate          # RollingUpdate | Recreate
    rollingUpdate:
      maxUnavailable: 1          # Max pods offline during update
      maxSurge: 1                # Max extra pods during update

  template:                      # Pod template
    metadata:
      labels:
        app: nginx               # Must match selector above
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 200m
            memory: 128Mi
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

---

## Deployment Operations

```bash
# Create
kubectl apply -f deployment.yaml
kubectl create deployment nginx --image=nginx:1.25 --replicas=3

# Scale
kubectl scale deployment nginx --replicas=5

# Update image (triggers rolling update)
kubectl set image deployment/nginx nginx=nginx:1.26

# Check rollout status
kubectl rollout status deployment/nginx

# Rollout history
kubectl rollout history deployment/nginx

# Rollback to previous version
kubectl rollout undo deployment/nginx

# Rollback to specific revision
kubectl rollout undo deployment/nginx --to-revision=2

# Pause rolling update (for staged deployments)
kubectl rollout pause deployment/nginx
kubectl rollout resume deployment/nginx

# Restart all pods (e.g., to pick up new ConfigMap)
kubectl rollout restart deployment/nginx
```

---

## Rolling Update Strategy

When you update a Deployment, the ReplicaSet controller performs a **rolling update**:

```
Before update (nginx:1.25):
  RS-old: [Pod1, Pod2, Pod3]

Update starts (nginx:1.26):
  RS-old: [Pod1, Pod2, Pod3]  ← maxUnavailable=1 means we keep 2 running
  RS-new: []

Step 1: Create 1 new pod (maxSurge=1 allows 4 total)
  RS-old: [Pod1, Pod2, Pod3]
  RS-new: [newPod1]          ← Waiting to be Ready

Step 2: newPod1 becomes Ready. Terminate 1 old pod.
  RS-old: [Pod2, Pod3]
  RS-new: [newPod1]

Step 3: Create another new pod
  RS-old: [Pod2, Pod3]
  RS-new: [newPod1, newPod2]

Step 4: newPod2 Ready. Terminate another old.
  ... continues until all pods are updated
```

The old ReplicaSet is kept (with 0 replicas) for rollback purposes.

---

## Recreate Strategy

```yaml
strategy:
  type: Recreate    # ALL old pods are killed BEFORE new ones start
```

Used when you **cannot run two versions simultaneously** (e.g., database schema incompatibility). Causes brief downtime.

---

## Deployment vs ReplicaSet vs Pod

| Object | Creates | Direct Use |
|--------|---------|-----------|
| Deployment | ReplicaSets | Use for deployments you update |
| ReplicaSet | Pods | Rarely used directly |
| Pod | (nothing) | Only for one-off tasks |

> **Best practice**: Always use Deployments, not bare ReplicaSets or Pods.

---

## Revision History

Each rolling update creates a new ReplicaSet:

```bash
# Create deployment
kubectl create deployment history-demo --image=nginx:1.23 --record  # deprecated
kubectl annotate deployment history-demo kubernetes.io/change-cause="Initial version 1.23"

# Update a couple times
kubectl set image deployment/history-demo nginx=nginx:1.24
kubectl annotate deployment history-demo kubernetes.io/change-cause="Update to 1.24"

kubectl set image deployment/history-demo nginx=nginx:1.25
kubectl annotate deployment history-demo kubernetes.io/change-cause="Update to 1.25"

# View history
kubectl rollout history deployment/history-demo

# REVISION  CHANGE-CAUSE
# 1         Initial version 1.23
# 2         Update to 1.24
# 3         Update to 1.25

# View specific revision
kubectl rollout history deployment/history-demo --revision=2

# Rollback to revision 1
kubectl rollout undo deployment/history-demo --to-revision=1
kubectl get deployment history-demo -o jsonpath='{.spec.template.spec.containers[0].image}'
# nginx:1.23

kubectl delete deployment history-demo
```

---

## Lab 05-02-A: Rolling Update with Zero Downtime

```bash
# 1. Create deployment + service
kubectl create deployment zero-downtime --image=nginx:1.23 --replicas=4
kubectl expose deployment zero-downtime --port=80

# 2. In one terminal, continuously send requests (watch for failures)
kubectl run lb-test --image=busybox:1.36 --rm -it -- /bin/sh
# Inside: while true; do wget -qO- http://zero-downtime 2>&1 | head -1; sleep 0.5; done
# (leave this running, open new terminal)

# 3. Trigger rolling update
kubectl set image deployment/zero-downtime nginx=nginx:1.25

# 4. Watch the rollout
kubectl rollout status deployment/zero-downtime

# 5. Observe: no 502/503 errors in step 2 terminal (rolling update)

# 6. Rollback
kubectl rollout undo deployment/zero-downtime
kubectl rollout status deployment/zero-downtime

kubectl delete deployment zero-downtime
kubectl delete service zero-downtime
```

## Lab 05-02-B: Simulate a Bad Deployment

```bash
kubectl create deployment bad-deploy --image=nginx:1.25 --replicas=3

# Trigger a bad update (nonexistent image)
kubectl set image deployment/bad-deploy nginx=nginx:nonexistent-version

# Watch it fail
kubectl rollout status deployment/bad-deploy
# Ctrl+C after a few seconds

kubectl get pods   # Some will be ImagePullBackOff/ErrImagePull

# Rollback immediately
kubectl rollout undo deployment/bad-deploy

# All pods healthy again
kubectl get pods

kubectl delete deployment bad-deploy
```

---

## Next: [03 — StatefulSets](./03-statefulsets.md)
