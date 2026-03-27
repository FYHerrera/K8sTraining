# Module 09 — RBAC & Security

**RBAC (Role-Based Access Control)** controls who can do what in your Kubernetes cluster. It's the authorization layer that runs after authentication.

---

## Authentication vs Authorization

```
Request arrives at API server:
  1. Authentication  → Who are you?       (certificate, token, OIDC)
  2. Authorization   → Are you allowed?   (RBAC, ABAC, Webhook)
  3. Admission       → Is it valid?       (admission controllers)
```

RBAC controls step 2.

---

## RBAC Concepts

| Object | Scope | Description |
|--------|-------|-------------|
| `Role` | Namespace | Permissions within one namespace |
| `ClusterRole` | Cluster-wide | Permissions across all namespaces (or non-namespaced resources) |
| `RoleBinding` | Namespace | Grants a Role to a subject |
| `ClusterRoleBinding` | Cluster-wide | Grants a ClusterRole cluster-wide |

### Subjects (Who gets permissions)

| Subject | Description |
|---------|-------------|
| `User` | Human user (authenticated via cert, OIDC...) |
| `Group` | Group of users |
| `ServiceAccount` | Identity for pods/workloads |

---

## Roles

A **Role** defines a set of permissions — **verbs** on **resources**:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
- apiGroups: [""]               # "" = core API group
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]

- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
```

### Common Verbs

| Verb | HTTP Equivalent | Description |
|------|----------------|-------------|
| `get` | GET | Read a single resource |
| `list` | GET (collection) | List resources |
| `watch` | GET + watch param | Stream changes |
| `create` | POST | Create new resource |
| `update` | PUT | Replace resource |
| `patch` | PATCH | Partially update |
| `delete` | DELETE | Delete resource |
| `deletecollection` | DELETE (collection) | Delete multiple |

### Resource Names (restrict to specific objects)

```yaml
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["app-config", "feature-flags"]  # Only THESE configmaps
  verbs: ["get"]
```

---

## RoleBinding

A RoleBinding **grants** a Role to subjects:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
- kind: ServiceAccount
  name: my-service-account
  namespace: default
roleRef:
  kind: Role           # Or ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

---

## ClusterRoles & ClusterRoleBindings

For cluster-wide resources (nodes, namespaces, PVs) or cross-namespace access:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-nodes
subjects:
- kind: Group
  name: ops-team
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

> **Tip**: You can use a `RoleBinding` (namespace-scoped) to bind a `ClusterRole` — this limits the ClusterRole's permissions to that namespace only.

---

## ServiceAccounts

A **ServiceAccount** is an identity for **pods** (not humans). By default, every pod gets the `default` ServiceAccount.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: default
```

Pods can use a ServiceAccount to call the Kubernetes API:

```yaml
spec:
  serviceAccountName: my-app-sa
  containers:
  - name: app
    image: my-app:1.0
    # Inside the container, the SA token is at:
    # /var/run/secrets/kubernetes.io/serviceaccount/token
```

### Grant the ServiceAccount Permissions

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: configmap-reader
  namespace: default
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-reads-configmaps
  namespace: default
subjects:
- kind: ServiceAccount
  name: my-app-sa
  namespace: default
roleRef:
  kind: Role
  name: configmap-reader
  apiGroup: rbac.authorization.k8s.io
```

---

## Testing RBAC Permissions

```bash
# Can user "jane" list pods in default namespace?
kubectl auth can-i list pods --as jane

# Can service account "my-app-sa" get configmaps?
kubectl auth can-i get configmaps \
  --as system:serviceaccount:default:my-app-sa

# List all permissions for a user
kubectl auth can-i --list --as jane
```

---

## Default ClusterRoles

Kubernetes ships with built-in ClusterRoles:

| ClusterRole | Access Level |
|------------|-------------|
| `cluster-admin` | Full access to everything |
| `admin` | Full access within a namespace |
| `edit` | Read/write most resources in a namespace |
| `view` | Read-only within a namespace |

```bash
kubectl get clusterroles | grep -v system:
kubectl describe clusterrole edit
```

---

## Principle of Least Privilege

**Best practice**: Pods should only have the permissions they need.

```bash
# Bad: default SA with cluster-admin
# Good: custom SA with minimal permissions

# Check what the default SA can do
kubectl auth can-i --list \
  --as system:serviceaccount:default:default
```

---

## Lab 09-A: Create a Restricted User

```bash
# 1. Create a namespace for the experiment
kubectl create namespace team-a

# 2. Create a ServiceAccount to simulate a user
kubectl create serviceaccount developer -n team-a

# 3. Before any RBAC — they can't do anything
kubectl auth can-i list pods -n team-a \
  --as system:serviceaccount:team-a:developer
# no

# 4. Create a Role with limited permissions
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer-role
  namespace: team-a
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update"]
EOF

# 5. Bind it
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: team-a
subjects:
- kind: ServiceAccount
  name: developer
  namespace: team-a
roleRef:
  kind: Role
  name: developer-role
  apiGroup: rbac.authorization.k8s.io
EOF

# 6. Test permissions
kubectl auth can-i list pods -n team-a \
  --as system:serviceaccount:team-a:developer
# yes

kubectl auth can-i delete pods -n team-a \
  --as system:serviceaccount:team-a:developer
# no

kubectl auth can-i list pods -n default \
  --as system:serviceaccount:team-a:developer
# no (only in team-a namespace)

# 7. List all permissions
kubectl auth can-i --list -n team-a \
  --as system:serviceaccount:team-a:developer

# Clean up
kubectl delete namespace team-a
```

---

## Lab 09-B: Pod with Limited API Access

```bash
# 1. Create SA
kubectl create serviceaccount configmap-reader

# 2. Grant it read access to ConfigMaps
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: cm-reader
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: cm-reader-binding
subjects:
- kind: ServiceAccount
  name: configmap-reader
roleRef:
  kind: Role
  name: cm-reader
  apiGroup: rbac.authorization.k8s.io
EOF

# 3. Create a test ConfigMap
kubectl create configmap app-config --from-literal=key=value

# 4. Pod that reads ConfigMaps via the K8s API
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: api-reader
spec:
  serviceAccountName: configmap-reader
  containers:
  - name: reader
    image: curlimages/curl:latest
    command:
    - sh
    - -c
    - |
      TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
      CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
      curl -s --cacert $CA \
        -H "Authorization: Bearer $TOKEN" \
        https://kubernetes.default.svc/api/v1/namespaces/default/configmaps
    restartPolicy: Never
EOF

kubectl logs api-reader   # Shows configmap data via API

# 5. Try to list pods (should fail — no permission)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: api-reader-pods
spec:
  serviceAccountName: configmap-reader
  containers:
  - name: reader
    image: curlimages/curl:latest
    command:
    - sh
    - -c
    - |
      TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
      CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
      curl -s --cacert $CA \
        -H "Authorization: Bearer $TOKEN" \
        https://kubernetes.default.svc/api/v1/namespaces/default/pods
    restartPolicy: Never
EOF

kubectl logs api-reader-pods   # Should show 403 Forbidden

kubectl delete pod api-reader api-reader-pods
kubectl delete sa configmap-reader
kubectl delete role cm-reader
kubectl delete rolebinding cm-reader-binding
kubectl delete configmap app-config
```

---

## Next Module: [Module 10 — Monitoring & Logging](../10-monitoring/README.md)
