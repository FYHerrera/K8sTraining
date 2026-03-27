# Module 06 — Services & Ingress

Pods have ephemeral IPs that change when they restart. **Services** provide stable network addresses. **Ingress** handles external HTTP/HTTPS traffic routing.

---

## Service Types

| Type | Reachable From | Use Case |
|------|---------------|---------|
| `ClusterIP` | Inside cluster only | Internal microservices |
| `NodePort` | Outside cluster via node IP | Dev/testing, simple external access |
| `LoadBalancer` | External IP (cloud LB) | Production external access |
| `ExternalName` | DNS alias | Point to external services |
| Headless (ClusterIP: None) | DNS returns pod IPs directly | StatefulSets, service discovery |

---

## ClusterIP

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: ClusterIP      # default
  selector:
    app: backend
  ports:
  - port: 80           # Service port (what clients use)
    targetPort: 8080   # Container port
    protocol: TCP
```

```bash
# Create
kubectl apply -f service.yaml

# Or imperatively
kubectl expose deployment backend --port=80 --target-port=8080

# Get ClusterIP assigned
kubectl get service backend
# NAME      TYPE        CLUSTER-IP     PORT(S)
# backend   ClusterIP   10.96.100.50   80/TCP

# Accessible inside cluster:
# http://backend:80 (by DNS name, within same namespace)
# http://backend.default.svc.cluster.local:80
```

---

## NodePort

```yaml
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
  - port: 80           # ClusterIP port
    targetPort: 8080   # Pod port
    nodePort: 30080    # External port (30000-32767)
```

```bash
kubectl expose deployment frontend --type=NodePort --port=80

# Access via any node's IP at the assigned port
kubectl get service frontend
# PORT(S): 80:30080/TCP

# In minikube:
minikube service frontend --url
# http://192.168.49.2:30080
```

---

## LoadBalancer

```yaml
spec:
  type: LoadBalancer
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 8080
```

In cloud (AWS, GCP, Azure): automatically provisions an external load balancer.  
In minikube: requires `minikube tunnel`.

```bash
kubectl expose deployment frontend --type=LoadBalancer --port=80

# In minikube (separate terminal):
minikube tunnel

# Then:
kubectl get service frontend
# EXTERNAL-IP will be populated (e.g., 127.0.0.1)
curl http://127.0.0.1
```

---

## Ingress

An **Ingress** is an API object that manages external access to services, typically HTTP. It provides:

- **Host-based routing** — send `api.example.com` to API service, `www.example.com` to web service
- **Path-based routing** — send `/api/*` to backend, `/` to frontend
- **TLS termination** — HTTPS at the edge
- **Name-based virtual hosting**

```
Internet
    │
    ▼
Ingress Controller (nginx/traefik/haproxy)
    │
    ├── api.example.com     → api-service:8080
    ├── www.example.com     → web-service:80
    └── www.example.com/v2  → web-v2-service:80
```

### Ingress Controller

An **Ingress object** alone does nothing. You need an **Ingress Controller** — a pod that reads Ingress objects and programs an actual HTTP proxy.

Popular choices:
| Controller | Description |
|-----------|-------------|
| nginx-ingress | Most popular, nginx-based |
| Traefik | Cloud-native, dynamic config |
| HAProxy | High performance |
| AWS ALB Ingress | AWS Application Load Balancer |
| GCE Ingress | GCP Load Balancer |

### Enable Ingress in minikube

```bash
minikube addons enable ingress

# Verify controller is running
kubectl get pods -n ingress-nginx
# NAME                                       READY   STATUS
# ingress-nginx-controller-xxx               1/1     Running
```

---

## Ingress Manifest

### Path-Based Routing

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

### Host-Based Routing

```yaml
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
  - host: web.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

### TLS Termination

```yaml
spec:
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls          # TLS cert stored as Secret
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

```bash
# Create TLS secret from cert files
kubectl create secret tls myapp-tls \
  --cert=tls.crt \
  --key=tls.key
```

---

## Lab 06-A: Full Ingress Setup

```bash
# 1. Enable ingress in minikube
minikube addons enable ingress

# 2. Create two apps
kubectl create deployment web --image=nginx --replicas=2
kubectl create deployment api --image=hashicorp/http-echo \
  --port=5678 -- /http-echo -text="Hello from API"

kubectl expose deployment web --port=80
kubectl expose deployment api --port=5678

# 3. Create Ingress with path-based routing
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: demo.local
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 5678
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
EOF

# 4. Get the ingress controller IP
kubectl get ingress demo-ingress
INGRESS_IP=$(kubectl get ingress demo-ingress -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

# 5. Add to /etc/hosts (or use --resolve with curl)
echo "$INGRESS_IP demo.local" | sudo tee -a /etc/hosts

# 6. Test
curl http://demo.local/       # → nginx default page
curl http://demo.local/api    # → "Hello from API"

# 7. Clean up
kubectl delete ingress demo-ingress
kubectl delete deployment web api
kubectl delete service web api
sudo sed -i '' '/demo.local/d' /etc/hosts
```

---

## Lab 06-B: Service Discovery

```bash
# Prove service discovery works between namespaces
kubectl create namespace svc-a
kubectl create namespace svc-b

kubectl create deployment server --image=nginx -n svc-b
kubectl expose deployment server --port=80 -n svc-b

# From svc-a, reach server in svc-b
kubectl run client --image=busybox:1.36 --rm -it -n svc-a -- /bin/sh
# nslookup server.svc-b.svc.cluster.local
# wget -qO- http://server.svc-b.svc.cluster.local

kubectl delete namespace svc-a svc-b
```

---

## Next Module: [Module 07 — ConfigMaps & Secrets](../07-config-secrets/README.md)
