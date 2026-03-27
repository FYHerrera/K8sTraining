# 04-01 — CNI (Container Network Interface)

## What is CNI?

**CNI (Container Network Interface)** is a specification and set of libraries for configuring network interfaces in Linux containers. When a pod is created, kubelet calls the CNI plugin to:

1. Create a **network namespace** for the pod
2. Attach a **virtual network interface** to it
3. Assign an **IP address** from the pod CIDR
4. Set up **routing** so the pod can communicate with others

```
kubelet creates pod → calls CNI plugin → pod gets an IP and network
```

Without a CNI plugin, pods can't communicate with each other.

---

## Popular CNI Plugins

| Plugin | Approach | Best For |
|--------|----------|----------|
| **Flannel** | VXLAN overlay (encapsulates packets) | Simple setups, easy install |
| **Calico** | BGP routing or VXLAN, NetworkPolicies | Production, security-focused |
| **Cilium** | eBPF-based, no iptables | High performance, observability |
| **Weave** | Mesh overlay | Multi-cloud |
| **Canal** | Flannel + Calico networking policies | Combines simplicity + security |

In minikube, the default CNI is based on `kindnet` or `bridge`.

---

## How Pod Networking Works (Node Level)

When a pod is created:

```
Node's physical interface: eth0 (192.168.49.2)

Pod Network (virtual):
  veth0 ──── bridge (cni0: 10.244.0.1)
  veth1 ──── bridge        (Pod A: 10.244.0.5)
  veth2 ──── bridge        (Pod B: 10.244.0.6)

Routing table:
  10.244.0.0/24 → cni0      (local pods on this node)
  10.244.1.0/24 → 192.168.49.3  (pods on node 2, via node's IP)
```

Each pod gets a **veth pair** — one end in the pod's network namespace, other end on the host bridge.

---

## Exploring Pod Networking in minikube

```bash
minikube ssh

# See the bridge interface
ip addr show cni0 2>/dev/null || ip addr show

# List all interfaces
ip link show

# See routing table
ip route

# See veth pairs connecting pods to the bridge
ip link show | grep veth

exit
```

```bash
# Get pod IPs
kubectl get pods -n kube-system -o wide
kubectl get pods -o wide

# Pods have IPs in the range you configured (--pod-network-cidr)
# In minikube: 10.244.0.0/16
```

---

## Installing Calico (on kind)

Let's install Calico on a kind cluster to see CNI installation:

```bash
# Create a kind cluster WITHOUT default CNI
cat <<EOF > /tmp/kind-no-cni.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  disableDefaultCNI: true
  podSubnet: "192.168.0.0/16"   # Calico's default
nodes:
  - role: control-plane
  - role: worker
EOF

kind create cluster --name calico-demo --config /tmp/kind-no-cni.yaml

# Nodes are NotReady (no CNI yet)
kubectl --context kind-calico-demo get nodes
# NAME                        STATUS     ROLES
# calico-demo-control-plane   NotReady   control-plane
# calico-demo-worker          NotReady   <none>

# Pods in kube-system are Pending
kubectl --context kind-calico-demo get pods -n kube-system
```

### Install Calico

```bash
# Install Calico operator
kubectl --context kind-calico-demo create -f \
  https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml

# Configure Calico
cat <<EOF | kubectl --context kind-calico-demo apply -f -
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
    - blockSize: 26
      cidr: 192.168.0.0/16
      encapsulation: VXLANCrossSubnet
      natOutgoing: Enabled
      nodeSelector: all()
EOF

# Wait for Calico to be ready
kubectl --context kind-calico-demo get pods -n calico-system -w
```

### Verify Calico Installation

```bash
# Nodes should now be Ready
kubectl --context kind-calico-demo get nodes
# NAME                        STATUS   ROLES
# calico-demo-control-plane   Ready    control-plane
# calico-demo-worker          Ready    <none>

# Deploy test pods
kubectl --context kind-calico-demo run pod-a --image=busybox:1.36 -- sleep 3600
kubectl --context kind-calico-demo run pod-b --image=busybox:1.36 -- sleep 3600

kubectl --context kind-calico-demo get pods -o wide
# Each pod has a 192.168.x.x IP from Calico's pool

# Test pod-to-pod communication
POD_B_IP=$(kubectl --context kind-calico-demo get pod pod-b -o jsonpath='{.status.podIP}')
kubectl --context kind-calico-demo exec pod-a -- ping -c 3 $POD_B_IP
```

### Clean up the kind cluster

```bash
kind delete cluster --name calico-demo
```

---

## CNI Plugin Installation (How It Works)

CNI plugins are installed as:
1. **Binary files** in `/opt/cni/bin/` on each node
2. **Config files** in `/etc/cni/net.d/` — kubelet reads these to know which plugin to call

```bash
minikube ssh

# See CNI binaries
ls /opt/cni/bin/

# See CNI config
ls /etc/cni/net.d/
cat /etc/cni/net.d/*.conflist 2>/dev/null || cat /etc/cni/net.d/*.conf 2>/dev/null

exit
```

---

## Installing Cilium (Advanced — eBPF-based)

Cilium is the next generation CNI using eBPF:

```bash
# Install cilium CLI
brew install cilium-cli  # macOS

# Create kind cluster
kind create cluster --name cilium-demo

# Install Cilium
cilium install --context kind-cilium-demo

# Verify
cilium status --context kind-cilium-demo

# Run connectivity tests
cilium connectivity test --context kind-cilium-demo

# Clean up
kind delete cluster --name cilium-demo
```

---

## Lab 04-01-A: Trace a Packet

```bash
# 1. Create two pods on the same cluster
kubectl run sender --image=busybox:1.36 -- sleep 3600
kubectl run receiver --image=nginx:1.25

kubectl get pods -o wide
# SENDER_IP: 10.244.0.x
# RECEIVER_IP: 10.244.0.y

# 2. Ping from sender to receiver
RECEIVER_IP=$(kubectl get pod receiver -o jsonpath='{.status.podIP}')
kubectl exec sender -- ping -c 3 $RECEIVER_IP

# 3. SSH into the node and watch the traffic
minikube ssh
# Run tcpdump on the bridge interface
sudo tcpdump -i cni0 -n icmp &
exit

# 4. Ping again and see the traffic
kubectl exec sender -- ping -c 3 $RECEIVER_IP

# Clean up
kubectl delete pod sender receiver
```

---

## Next: [02 — CoreDNS](./02-coredns.md)
