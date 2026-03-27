# 04-03 — Network Policies

## What is it?

By default, **all pods in Kubernetes can communicate with all other pods** — no restrictions. **NetworkPolicies** let you define firewall rules at the pod level, restricting which pods can talk to which.

```
Default (no NetworkPolicy):
  Pod A ──►  Pod B  ✓
  Pod A ──►  Pod C  ✓
  Pod B ──►  Pod C  ✓

With NetworkPolicy on Pod C (deny all except from Pod B):
  Pod A ──►  Pod C  ✗ denied
  Pod B ──►  Pod C  ✓ allowed
```

NetworkPolicies are implemented by the **CNI plugin** (not kube-proxy). Not all CNI plugins support them — Calico, Cilium, and Weave do, but Flannel alone does not.

> **Note**: Minikube uses a basic CNI that DOES support NetworkPolicies via the included network plugin. For full support, use Calico or Cilium.

---

## How NetworkPolicies Work

A NetworkPolicy selects pods using **labels** and defines ingress/egress rules:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: my-policy
  namespace: default
spec:
  podSelector:              # Which pods this policy applies to
    matchLabels:
      app: database
  policyTypes:
  - Ingress                 # Control incoming traffic
  - Egress                  # Control outgoing traffic
  ingress:
  - from:                   # Allow traffic FROM these sources
    - podSelector:
        matchLabels:
          app: api          # Only pods labeled app=api
    ports:
    - protocol: TCP
      port: 5432
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system # Allow DNS queries to kube-system
    ports:
    - protocol: UDP
      port: 53
```

---

## Important Concepts

### Additive Policies

Multiple NetworkPolicies for the same pod are **additive** (OR logic). A connection is allowed if **any** matching policy allows it.

### Pods with No NetworkPolicy

Pods not selected by any NetworkPolicy are **fully open** (allow all in, all out).

### Default Deny Pattern

The most secure setup uses explicit default-deny policies, then whitelists specific traffic:

```yaml
# Deny ALL ingress to pods in this namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}   # Selects ALL pods
  policyTypes:
  - Ingress
  # No ingress rules = deny all
```

```yaml
# Deny ALL egress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}
  policyTypes:
  - Egress
  # No egress rules = deny all
```

---

## Selector Types

### podSelector — Select pods by label

```yaml
ingress:
- from:
  - podSelector:
      matchLabels:
        role: frontend
```

### namespaceSelector — Select pods in specific namespaces

```yaml
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        env: production
```

### ipBlock — Select specific IP ranges

```yaml
ingress:
- from:
  - ipBlock:
      cidr: 10.0.0.0/8
      except:
      - 10.1.0.0/16    # Exclude this subnet
```

### Combining Selectors (AND vs OR)

```yaml
# AND: both conditions must match (same - item)
- from:
  - podSelector:
      matchLabels:
        app: frontend
    namespaceSelector:
      matchLabels:
        env: prod

# OR: either condition (separate - items)
- from:
  - podSelector:
      matchLabels:
        app: frontend
  - namespaceSelector:
      matchLabels:
        env: prod
```

---

## Practical Example: 3-Tier Application

```
Internet → [Frontend] → [API Server] → [Database]
```

```yaml
# Allow API Server to receive from Frontend only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-server-policy
spec:
  podSelector:
    matchLabels:
      tier: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: frontend
    ports:
    - port: 8080

---
# Allow Database to receive from API Server only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-policy
spec:
  podSelector:
    matchLabels:
      tier: database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: api
    ports:
    - port: 5432
```

---

## Lab 04-03-A: Block Traffic with NetworkPolicy

```bash
# Enable network policy support in minikube
minikube start --cni=calico  # Or use kind with Calico from previous module

# 1. Create test namespace and pods
kubectl create namespace netpol-demo
kubectl label namespace netpol-demo name=netpol-demo

kubectl run server --image=nginx -n netpol-demo --labels="app=server"
kubectl expose pod server --port=80 -n netpol-demo

kubectl run client-allowed --image=busybox:1.36 -n netpol-demo \
  --labels="app=client-allowed" -- sleep 3600
kubectl run client-blocked --image=busybox:1.36 -n netpol-demo \
  --labels="app=client-blocked" -- sleep 3600

# 2. Verify both clients can reach server (no policy yet)
kubectl exec client-allowed -n netpol-demo -- wget -qO- --timeout=3 http://server
kubectl exec client-blocked -n netpol-demo -- wget -qO- --timeout=3 http://server

# 3. Apply NetworkPolicy allowing only client-allowed
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-only-client-allowed
  namespace: netpol-demo
spec:
  podSelector:
    matchLabels:
      app: server
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: client-allowed
    ports:
    - port: 80
EOF

# 4. Test again
kubectl exec client-allowed -n netpol-demo -- wget -qO- --timeout=3 http://server
# Should succeed

kubectl exec client-blocked -n netpol-demo -- wget -qO- --timeout=3 http://server
# Should time out / fail

# 5. Clean up
kubectl delete namespace netpol-demo
```

---

## Lab 04-03-B: DNS Egress Policy

A common mistake: after applying default-deny egress, DNS stops working!

```bash
kubectl create namespace dns-test

# Default deny all egress
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: dns-test
spec:
  podSelector: {}
  policyTypes:
  - Egress
EOF

kubectl run test-pod --image=busybox:1.36 -n dns-test -- sleep 3600

# Try DNS — it fails
kubectl exec test-pod -n dns-test -- nslookup google.com
# connection timed out

# Fix: allow DNS egress to kube-system
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: dns-test
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
EOF

# DNS works now
kubectl exec test-pod -n dns-test -- nslookup google.com

kubectl delete namespace dns-test
```

---

## Next Module: [Module 05 — Workloads](../05-workloads/README.md)
