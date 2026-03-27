# 05-03 — StatefulSets

## What is a StatefulSet?

A **StatefulSet** manages **stateful applications** — apps that need:

- **Stable, unique network identity** — `pod-0`, `pod-1`, `pod-2` (not random names)
- **Stable storage** — each pod gets its own PersistentVolume that sticks to it
- **Ordered deployment and scaling** — pods start 0→1→2, stop 2→1→0

```
StatefulSet "mysql" with 3 replicas:
  mysql-0  ← Started first, PVC: mysql-data-mysql-0
  mysql-1  ← Started second (after mysql-0 is Ready), PVC: mysql-data-mysql-1
  mysql-2  ← Started third, PVC: mysql-data-mysql-2

If mysql-1 crashes, a new mysql-1 comes up on a NEW node
but gets the SAME PVC (mysql-data-mysql-1) with the same data.
```

---

## Deployment vs StatefulSet

| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Pod names | Random (`nginx-abc123-xyz`) | Ordered (`nginx-0`, `nginx-1`) |
| Storage | Shared or ephemeral | Unique PVC per pod |
| Startup order | Parallel | Ordered (0, 1, 2...) |
| Scaling | Parallel | Ordered |
| Network identity | Ephemeral ClusterIP | Stable DNS per pod |
| Use case | Stateless (web, API) | Stateful (DB, cache, queue) |

---

## StatefulSet Manifest

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: "mysql"      # Required: headless service name
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: "changeme"
        volumeMounts:
        - name: mysql-data
          mountPath: /var/lib/mysql

  # Each pod gets its own PVC
  volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

---

## Headless Service

StatefulSets require a **Headless Service** (`clusterIP: None`) to give each pod a stable DNS name:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None    # This makes it headless
  selector:
    app: mysql
  ports:
  - port: 3306
```

With a headless service, each pod gets a DNS entry:
```
mysql-0.mysql.default.svc.cluster.local  → 10.244.1.5
mysql-1.mysql.default.svc.cluster.local  → 10.244.2.3
mysql-2.mysql.default.svc.cluster.local  → 10.244.3.7
```

This allows pods to address each other by stable name (essential for clustering — e.g., MySQL replication, Kafka brokers, etcd members).

---

## Ordered Operations

### Ordered Startup

```
Pod mysql-0 starts → Wait for Ready → 
  Pod mysql-1 starts → Wait for Ready → 
    Pod mysql-2 starts
```

```bash
kubectl get pods -l app=mysql -w
# mysql-0   0/1   Pending           0    0s
# mysql-0   0/1   ContainerCreating 0    5s
# mysql-0   1/1   Running           0    10s
# mysql-1   0/1   Pending           0    10s   ← only after mysql-0 Ready
```

### Ordered Shutdown (Scale Down)

Terminates in **reverse order**: mysql-2 first, then mysql-1, then mysql-0.

---

## Persistent Storage Per Pod

```bash
# After creating a StatefulSet, each pod has its own PVC
kubectl get pvc
# NAME                     STATUS   VOLUME     CAPACITY
# mysql-data-mysql-0       Bound    pvc-xxx    1Gi
# mysql-data-mysql-1       Bound    pvc-yyy    1Gi
# mysql-data-mysql-2       Bound    pvc-zzz    1Gi

# If you delete a pod, its PVC stays
kubectl delete pod mysql-1
# mysql-1 is recreated and reattaches to mysql-data-mysql-1
# Data is preserved!
```

---

## Real-World Example: Redis Sentinel

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  serviceName: redis
  replicas: 3
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7.2
        command: ["redis-server", "--appendonly", "yes"]
        ports:
        - containerPort: 6379
        volumeMounts:
        - name: redis-data
          mountPath: /data
  volumeClaimTemplates:
  - metadata:
      name: redis-data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

---

## Lab 05-03-A: StatefulSet with Stable Identity

```bash
# 1. Create headless service
kubectl apply -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: stateful-svc
spec:
  clusterIP: None
  selector:
    app: stateful-demo
  ports:
  - port: 80
EOF

# 2. Create StatefulSet
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: stateful-demo
spec:
  serviceName: "stateful-svc"
  replicas: 3
  selector:
    matchLabels:
      app: stateful-demo
  template:
    metadata:
      labels:
        app: stateful-demo
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 100Mi
EOF

# 3. Watch ordered startup
kubectl get pods -l app=stateful-demo -w &
sleep 30
kill %1

# 4. Notice pod names: stateful-demo-0, stateful-demo-1, stateful-demo-2
kubectl get pods -l app=stateful-demo

# 5. Verify stable DNS
kubectl run dns-test --image=busybox:1.36 --rm -it -- /bin/sh
# nslookup stateful-demo-0.stateful-svc.default.svc.cluster.local
# nslookup stateful-demo-1.stateful-svc.default.svc.cluster.local
# nslookup stateful-svc  # Returns ALL pod IPs (headless)
# exit

# 6. Write unique data to each pod
kubectl exec stateful-demo-0 -- sh -c 'echo "I am pod 0" > /usr/share/nginx/html/index.html'
kubectl exec stateful-demo-1 -- sh -c 'echo "I am pod 1" > /usr/share/nginx/html/index.html'

# 7. Delete pod-0 and verify data persists (PVC reattaches)
kubectl delete pod stateful-demo-0
kubectl get pods -l app=stateful-demo -w &
sleep 15
kill %1

kubectl exec stateful-demo-0 -- cat /usr/share/nginx/html/index.html
# "I am pod 0" — data survived pod restart!

# 8. Clean up
kubectl delete statefulset stateful-demo
kubectl delete service stateful-svc
kubectl delete pvc -l app=stateful-demo
```

---

## Next: [04 — DaemonSets](./04-daemonsets.md)
