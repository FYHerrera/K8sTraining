# 04-02 — CoreDNS

## What is it?

**CoreDNS** is the **cluster DNS server**. It allows pods to find each other and reach services using **names** instead of IP addresses.

Without CoreDNS, you'd have to hardcode IP addresses everywhere — impossible in a dynamic K8s environment where pods come and go.

```
Pod: "I want to talk to the database"
CoreDNS: "database.default.svc.cluster.local → 10.96.0.50"
Pod: connects to 10.96.0.50 (the Service ClusterIP)
kube-proxy routes it to one of the database pods
```

---

## How Pods Find CoreDNS

When a pod is created, kubelet configures its `/etc/resolv.conf`:

```bash
kubectl run dns-test --image=busybox:1.36 --rm -it -- cat /etc/resolv.conf
```

Output:
```
nameserver 10.96.0.10          ← CoreDNS ClusterIP
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

- `nameserver` → CoreDNS's ClusterIP (always `10.96.0.10` by default)
- `search` → Domain suffixes tried when resolving short names

---

## DNS Name Structure

Kubernetes uses a structured naming convention:

```
<service-name>.<namespace>.svc.<cluster-domain>

Examples:
  my-service.default.svc.cluster.local
  database.production.svc.cluster.local
  kube-dns.kube-system.svc.cluster.local
```

Short names work within the same namespace:
```
# Inside a pod in the "default" namespace:
curl http://my-service          → resolves as my-service.default.svc.cluster.local
curl http://my-service.staging  → resolves as my-service.staging.svc.cluster.local
```

### Pod DNS Names

Pods also get DNS entries:

```
<pod-ip-with-dashes>.<namespace>.pod.<cluster-domain>
10-244-0-5.default.pod.cluster.local
```

---

## CoreDNS Architecture

CoreDNS runs as a **Deployment** in `kube-system`:

```bash
kubectl get deployment coredns -n kube-system
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

It's exposed via a **Service**:

```bash
kubectl get service kube-dns -n kube-system
# NAME       TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)
# kube-dns   ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP,9153/TCP
```

---

## Corefile — CoreDNS Configuration

CoreDNS is configured via a **Corefile** stored in a ConfigMap:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

The Corefile:
```
.:53 {
    errors                     # Log errors
    health {                   # Health check endpoint
       lameduck 5s
    }
    ready                      # Readiness endpoint
    kubernetes cluster.local in-addr.arpa ip6.arpa {   # Handle K8s DNS
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
       ttl 30
    }
    prometheus :9153           # Metrics
    forward . /etc/resolv.conf {   # Forward other queries to upstream DNS
       max_concurrent 1000
    }
    cache 30                   # Cache DNS responses for 30s
    loop                       # Detect forwarding loops
    reload                     # Reload config without restart
    loadbalance                # Round-robin load balancing
}
```

---

## Hands-On DNS Exploration

```bash
# Create services to test with
kubectl create deployment web --image=nginx
kubectl expose deployment web --port=80

kubectl create deployment api --image=httpd
kubectl expose deployment api --port=80

# Test DNS resolution from inside a pod
kubectl run dns-explorer --image=busybox:1.36 --rm -it -- /bin/sh
```

Once inside the pod:
```sh
# Short name (same namespace)
nslookup web
# Server: 10.96.0.10
# Address: 10.96.0.10:53
# Name: web.default.svc.cluster.local

# Full FQDN
nslookup web.default.svc.cluster.local

# Cross-namespace service
nslookup kube-dns.kube-system.svc.cluster.local

# External DNS (forwarded upstream)
nslookup google.com

# Reverse lookup (IP → name)
nslookup 10.96.0.1    # The kubernetes ClusterIP

# Multiple IPs? (Services with multiple endpoints)
nslookup api

exit
```

---

## Customizing CoreDNS

### Stub Zones — Forward specific domains elsewhere

```yaml
# Custom ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health
        kubernetes cluster.local in-addr.arpa ip6.arpa {
          pods insecure
          fallthrough in-addr.arpa ip6.arpa
        }
        # Forward internal.company.com queries to corporate DNS
        forward internal.company.com 10.0.0.1 10.0.0.2
        prometheus :9153
        forward . /etc/resolv.conf
        cache 30
        loop
        reload
        loadbalance
    }
```

```bash
# Apply and CoreDNS reloads automatically (reload plugin)
kubectl apply -f custom-coredns.yaml

# Verify no errors
kubectl logs -n kube-system -l k8s-app=kube-dns | tail -20
```

### Hosts Plugin — Add static entries

```
hosts {
  192.168.1.100  myservice.internal
  fallthrough
}
```

---

## Debugging DNS Issues

DNS problems are common. Here's a systematic approach:

```bash
# 1. Is CoreDNS running?
kubectl get pods -n kube-system -l k8s-app=kube-dns

# 2. Are there errors in CoreDNS logs?
kubectl logs -n kube-system -l k8s-app=kube-dns | grep -i error

# 3. Can you reach CoreDNS IP?
kubectl run debug --image=busybox:1.36 --rm -it -- /bin/sh
nslookup kubernetes.default    # Should always work
nslookup kubernetes.default 10.96.0.10  # Explicit DNS server
exit

# 4. Is the kube-dns Service correct?
kubectl get endpoints kube-dns -n kube-system

# 5. Enable CoreDNS logging temporarily
kubectl edit configmap coredns -n kube-system
# Add: log
# Under .:53 {
#   log         ← add this
#   errors
#   ...
# }

kubectl logs -n kube-system -l k8s-app=kube-dns -f | grep your-service
```

---

## Lab 04-02-A: DNS Resolution Chain

```bash
# 1. Create in different namespaces
kubectl create namespace ns-a
kubectl create namespace ns-b

kubectl create deployment app-a --image=nginx -n ns-a
kubectl expose deployment app-a --port=80 -n ns-a

kubectl create deployment app-b --image=nginx -n ns-b
kubectl expose deployment app-b --port=80 -n ns-b

# 2. From ns-a, try to reach ns-b service
kubectl run test --image=busybox:1.36 --rm -it -n ns-a -- /bin/sh

# Inside pod:
# Short name (within same namespace)
nslookup app-a        # Works (same namespace)
nslookup app-b        # Fails! Different namespace

# Full FQDN (cross namespace)
nslookup app-b.ns-b.svc.cluster.local  # Works!

# wget
wget -qO- http://app-b.ns-b.svc.cluster.local
exit

# 3. Clean up
kubectl delete namespace ns-a ns-b
```

---

## Next: [03 — Network Policies](./03-network-policies.md)
