# Module 04 — Networking & CNI

Networking is one of the most complex parts of Kubernetes. This module covers:

- The **Kubernetes networking model** (what K8s requires)
- **CNI plugins** (how pod networking is implemented)
- **CoreDNS** (service discovery and DNS in the cluster)
- **Network Policies** (firewall rules for pods)

---

## The Four Networking Problems K8s Solves

```
1. Container-to-Container     → Shared network namespace per pod (localhost)
2. Pod-to-Pod                 → CNI plugin provides pod network (flat, routable)
3. Pod-to-Service             → kube-proxy programs iptables rules
4. External-to-Service        → NodePort, LoadBalancer, Ingress
```

---

## Guides in this Module

| File | Topic |
|------|-------|
| [01-cni.md](./01-cni.md) | CNI plugins and Pod networking |
| [02-coredns.md](./02-coredns.md) | CoreDNS — cluster DNS |
| [03-network-policies.md](./03-network-policies.md) | NetworkPolicy — pod-level firewall |

---

## The Kubernetes Networking Model

K8s mandates:

1. **Every pod has a unique IP** — no NAT between pods
2. **Pods on any node can reach pods on any other node** — directly by IP
3. **Agents on a node can communicate with all pods on that node**

This is the **flat networking model**. No need to map ports or use NAT for pod-to-pod traffic.

```
Node 1:                           Node 2:
  Pod A: 10.244.1.5   ─────────►  Pod C: 10.244.2.7  (direct, no NAT)
  Pod B: 10.244.1.6               Pod D: 10.244.2.8
```

How this is implemented across multiple physical nodes is up to the **CNI plugin**.

---

## Next

Start with [01 — CNI](./01-cni.md)
