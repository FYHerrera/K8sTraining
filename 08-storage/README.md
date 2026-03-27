# Module 08 — Storage

Containers are **ephemeral** — their filesystem is discarded when the container restarts. For any data that must survive pod restarts, you need **persistent storage**.

---

## Storage Concepts

```
Volume Types:
  emptyDir          → scratch space, lives with the pod
  hostPath          → mounts a host directory (avoid in production)
  configMap/secret  → config files, certificates

Persistent Storage:
  PersistentVolume (PV)      → a piece of actual storage (disk, NFS...)
  PersistentVolumeClaim (PVC) → a request for storage by a pod
  StorageClass (SC)          → defines how PVs are provisioned
```

---

## Volumes (Pod-Scoped)

### emptyDir — Temporary scratch space

```yaml
spec:
  containers:
  - name: app
    volumeMounts:
    - name: cache
      mountPath: /tmp/cache
  volumes:
  - name: cache
    emptyDir:
      medium: Memory   # Optional: use RAM (tmpfs) instead of disk
      sizeLimit: 256Mi
```

Survives container restarts within the same pod. **Deleted when the pod is deleted.**

### hostPath — Mount a host directory

```yaml
volumes:
- name: host-data
  hostPath:
    path: /var/log/myapp
    type: DirectoryOrCreate   # Directory|File|DirectoryOrCreate|FileOrCreate
```

> **Warning**: hostPath creates a hard dependency on a specific node. Avoid in production except for DaemonSets (log collectors, monitoring agents).

---

## PersistentVolumes (PV)

A **PersistentVolume** is a piece of storage in the cluster, provisioned by an admin or dynamically by a StorageClass. It exists independently of any pod.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-manual-1
spec:
  capacity:
    storage: 10Gi
  accessModes:
  - ReadWriteOnce          # RWO: single node, read-write
  persistentVolumeReclaimPolicy: Retain  # Retain|Delete|Recycle
  storageClassName: manual
  hostPath:                # In production: nfs, awsEBS, gcePD, etc.
    path: /mnt/pv-data
```

### Access Modes

| Mode | Description | Abbreviation |
|------|-------------|-------------|
| `ReadWriteOnce` | Read-write by ONE node | RWO |
| `ReadOnlyMany` | Read-only by MANY nodes | ROX |
| `ReadWriteMany` | Read-write by MANY nodes | RWX |
| `ReadWriteOncePod` | Read-write by ONE pod | RWOP |

---

## PersistentVolumeClaims (PVC)

A **PVC** is a request for storage by a user/pod. The cluster finds a matching PV and **binds** them.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 5Gi
```

```bash
kubectl apply -f pvc.yaml
kubectl get pvc
# NAME     STATUS   VOLUME           CAPACITY   ACCESS MODES
# my-pvc   Bound    pv-manual-1      10Gi       RWO
```

### Using a PVC in a Pod

```yaml
spec:
  containers:
  - name: app
    image: mysql:8.0
    volumeMounts:
    - name: mysql-storage
      mountPath: /var/lib/mysql
  volumes:
  - name: mysql-storage
    persistentVolumeClaim:
      claimName: my-pvc
```

---

## StorageClasses — Dynamic Provisioning

**StorageClasses** allow volumes to be provisioned **on-demand** when a PVC is created — no need for an admin to pre-create PVs.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard
provisioner: kubernetes.io/gce-pd    # Cloud provider plugin
parameters:
  type: pd-ssd                       # SSD disk
reclaimPolicy: Delete                # Delete PV when PVC deleted
allowVolumeExpansion: true           # Allow resizing
volumeBindingMode: WaitForFirstConsumer  # Create PV when pod is scheduled
```

### Common Provisioners

| Provisioner | Platform |
|------------|---------|
| `kubernetes.io/gce-pd` | GCP Persistent Disk |
| `kubernetes.io/aws-ebs` | AWS EBS |
| `disk.csi.azure.com` | Azure Disk |
| `file.csi.azure.com` | Azure Files |
| `ebs.csi.aws.com` | AWS EBS CSI |
| `docker.io/hostpath` | Local (Docker/minikube) |
| `rancher.io/local-path` | Local path provisioner |

```bash
# See StorageClasses in minikube
kubectl get storageclass
# NAME                 PROVISIONER                RECLAIMPOLICY   VOLUMEBINDINGMODE
# standard (default)   k8s.io/minikube-hostpath   Delete          Immediate
```

### Dynamic PVC (no need to pre-create PV)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: standard    # References the StorageClass
  resources:
    requests:
      storage: 1Gi
```

The StorageClass provisioner automatically creates a PV and binds it.

---

## Reclaim Policies

| Policy | Behavior when PVC deleted |
|--------|--------------------------|
| `Retain` | PV stays, manually clean up / reuse |
| `Delete` | PV and underlying storage deleted |
| `Recycle` | Deprecated: `rm -rf` the volume (use Delete instead) |

---

## Volume Expansion

```bash
# Resize a PVC (StorageClass must allow it)
kubectl patch pvc my-pvc \
  --patch '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'

kubectl get pvc my-pvc
# CAPACITY will show the new size after expansion
```

---

## CSI (Container Storage Interface)

Modern Kubernetes uses **CSI** (similar to CRI for containers) — a standard interface for storage plugins. CSI drivers allow any storage vendor to integrate without modifying K8s core.

```bash
# View installed CSI drivers
kubectl get csidrivers
```

---

## Lab 08-A: Manual PV and PVC

```bash
# 1. Create a host directory on the node
minikube ssh
sudo mkdir -p /mnt/training-pv
sudo chmod 777 /mnt/training-pv
exit

# 2. Create PV
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: training-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/training-pv
EOF

kubectl get pv

# 3. Create PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: training-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 500Mi
EOF

kubectl get pvc
# STATUS: Bound

# 4. Create pod using the PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: pvc-demo
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Data from pod $(hostname)" > /data/test.txt && sleep 3600']
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: training-pvc
EOF

kubectl wait --for=condition=Ready pod/pvc-demo --timeout=60s
kubectl exec pvc-demo -- cat /data/test.txt

# 5. Delete the pod — data persists on the PV
kubectl delete pod pvc-demo

# 6. Create a new pod with the same PVC — data is still there!
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: pvc-reader
spec:
  containers:
  - name: reader
    image: busybox:1.36
    command: ['cat', '/data/test.txt']
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: training-pvc
  restartPolicy: Never
EOF

kubectl logs pvc-reader
# "Data from pod pvc-demo" — survives pod deletion!

# 7. Clean up
kubectl delete pod pvc-reader
kubectl delete pvc training-pvc
kubectl delete pv training-pv
```

## Lab 08-B: Dynamic Provisioning

```bash
# 1. Create PVC using default StorageClass (no need to create PV!)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 256Mi
EOF

# PV created automatically
kubectl get pvc dynamic-pvc
kubectl get pv

# 2. Use it
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: dynamic-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Dynamic storage works!" > /data/message && sleep 60']
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: dynamic-pvc
EOF

kubectl wait --for=condition=Ready pod/dynamic-pod --timeout=60s
kubectl exec dynamic-pod -- cat /data/message

kubectl delete pod dynamic-pod
kubectl delete pvc dynamic-pvc
# Note: PV is also deleted (reclaimPolicy: Delete)
```

---

## Next Module: [Module 09 — RBAC & Security](../09-rbac/README.md)
