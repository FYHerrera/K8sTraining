# 03-03 — kube-proxy

## What is it?

`kube-proxy` is a network proxy that runs on every node. Its job is to implement **Kubernetes Services** networking — allowing pods to communicate with each other using stable DNS names and IPs, regardless of which node they run on.

```
Without kube-proxy:
  Pod A (10.244.1.5) wants to talk to "database-service"
  How? Pod IPs change when pods are restarted.

With kube-proxy:
  "database-service" → stable ClusterIP: 10.96.0.50
  kube-proxy programs rules: 10.96.0.50 → [10.244.1.5, 10.244.2.3, 10.244.3.7]
  Load balances traffic across healthy pod IPs
```

---

## How It Works

`kube-proxy` watches the API server for:
- **Service** objects (which define a virtual IP and port)
- **Endpoints** objects (which list the pod IPs backing each service)

When Services or Endpoints change, kube-proxy updates the networking rules on its node.

### Modes of Operation

| Mode | Mechanism | Notes |
|------|-----------|-------|
| **iptables** (default) | Linux iptables rules | Random load balancing, good performance |
| **ipvs** | IP Virtual Server (kernel module) | Better performance at scale, more LB algorithms |
| **userspace** | Old mode, kube-proxy handles traffic | Slow, deprecated |

### iptables Mode (how it actually works)

```bash
minikube ssh
# See the iptables rules kube-proxy created
sudo iptables -t nat -L KUBE-SERVICES | head -20
sudo iptables -t nat -L KUBE-SVC-XXXX | head -20  # Replace XXXX with a real chain
exit
```

When a packet is sent to a ClusterIP, iptables rewrites the destination to a real pod IP (DNAT):

```
Pod A sends packet to ClusterIP 10.96.0.50:80
         │
         ▼
iptables rule: DNAT → 10.244.2.3:8080  (randomly pick one endpoint)
         │
         ▼
Packet arrives at Pod B (10.244.2.3)
```

---

## Services and kube-proxy

### ClusterIP (default)

Only reachable inside the cluster:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
  - port: 80        # Port clients use
    targetPort: 8080  # Port the pod listens on
  type: ClusterIP     # default
```

```bash
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: proxy-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: proxy-demo
  template:
    metadata:
      labels:
        app: proxy-demo
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
EOF

kubectl expose deployment proxy-demo --port=80 --target-port=80

# Get the ClusterIP
kubectl get service proxy-demo
```

### NodePort

Exposes the service on each node's IP at a static port (30000-32767):

```yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080   # Accessible at <node-ip>:30080
```

```bash
# With minikube:
kubectl expose deployment proxy-demo --type=NodePort --port=80 --name proxy-nodeport
minikube service proxy-nodeport --url
```

### LoadBalancer

Provisions an external load balancer (cloud provider):

```yaml
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 80
```

In minikube, use `minikube tunnel` to simulate:
```bash
minikube tunnel  # run in separate terminal
kubectl expose deployment proxy-demo --type=LoadBalancer --port=80 --name proxy-lb
kubectl get service proxy-lb  # EXTERNAL-IP will be populated
```

---

## Endpoints and EndpointSlices

When you create a Service, Kubernetes creates an **Endpoints** object that lists the Pod IPs:

```bash
kubectl get endpoints proxy-demo
# NAME          ENDPOINTS                     AGE
# proxy-demo    10.244.0.5:80,10.244.0.6:80   5m
```

If a pod fails its readiness probe, it's removed from Endpoints. kube-proxy updates its rules, and traffic stops going to that pod.

```bash
# EndpointSlices (newer, more scalable)
kubectl get endpointslices -l kubernetes.io/service-name=proxy-demo
```

---

## Observing kube-proxy

```bash
# kube-proxy pod
kubectl get pod -n kube-system -l k8s-app=kube-proxy

# kube-proxy logs
kubectl logs -n kube-system -l k8s-app=kube-proxy | tail -20

# kube-proxy daemonset (runs on every node)
kubectl get daemonset -n kube-system kube-proxy

# kube-proxy config
kubectl get configmap -n kube-system kube-proxy -o yaml
```

```bash
# See the actual iptables rules
minikube ssh

# List all custom chains created by kube-proxy
sudo iptables -t nat -L | grep KUBE | head -30

# See rules for a specific service
# (replace SVC name with actual hash from above output)
sudo iptables -t nat -L KUBE-SERVICES

exit
```

---

## DNS and Service Discovery

kube-proxy handles IP routing, but **CoreDNS** (next module) handles name resolution.

```
Pod wants to connect to "my-service"
         │
         ▼
CoreDNS: "my-service" → 10.96.0.50 (ClusterIP)
         │
         ▼
iptables (kube-proxy): 10.96.0.50 → 10.244.2.3 (pod IP)
         │
         ▼
Pod receives the request
```

```bash
# DNS name format:
# <service-name>.<namespace>.svc.cluster.local

# Test from inside a pod
kubectl run dns-test --image=busybox:1.36 --rm -it -- /bin/sh
# Inside the pod:
nslookup kubernetes.default.svc.cluster.local
nslookup proxy-demo.default.svc.cluster.local
exit
```

---

## Lab 03-03-A: Service Traffic Routing

```bash
# 1. Create app + service
kubectl create deployment svc-demo --image=nginx --replicas=3
kubectl expose deployment svc-demo --port=80 --target-port=80

# 2. See what endpoints are registered
kubectl get endpoints svc-demo

# 3. Test round-robin from within cluster
kubectl run tester --image=busybox:1.36 --rm -it -- /bin/sh
# Inside pod:
for i in $(seq 1 5); do wget -qO- http://svc-demo; done
exit

# 4. Watch endpoints update when pods are killed
kubectl scale deployment svc-demo --replicas=1
kubectl get endpoints svc-demo   # Now only 1 IP

kubectl scale deployment svc-demo --replicas=3
kubectl get endpoints svc-demo   # Back to 3 IPs

# 5. Clean up
kubectl delete deployment svc-demo
kubectl delete service svc-demo
```

---

## Next Module: [Module 04 — Networking & CNI](../04-networking/README.md)
