# Module 07 — ConfigMaps & Secrets

Applications need configuration (database hostnames, feature flags, API endpoints) and sensitive data (passwords, API keys, certificates). Kubernetes provides two resources for this:

| Resource | For | Encoding |
|----------|-----|---------|
| **ConfigMap** | Non-sensitive configuration | Plain text |
| **Secret** | Sensitive data | Base64-encoded (not encrypted by default!) |

---

## ConfigMaps

A **ConfigMap** stores non-sensitive key-value pairs or entire config files.

### Creating ConfigMaps

```bash
# From literal values
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=DB_HOST=postgres \
  --from-literal=MAX_CONNECTIONS=100

# From a file
echo "server.port=8080" > app.properties
kubectl create configmap app-settings --from-file=app.properties

# From a directory (all files become keys)
kubectl create configmap app-dir --from-file=./config/

# From YAML
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
data:
  nginx.conf: |
    server {
      listen 80;
      server_name localhost;
      location / {
        root /usr/share/nginx/html;
        index index.html;
      }
    }
  LOG_LEVEL: "info"
  MAX_WORKERS: "4"
EOF
```

### Injecting ConfigMaps into Pods

#### As Environment Variables (individual keys)

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
    env:
    - name: LOG_LEVEL                    # env var name in container
      valueFrom:
        configMapKeyRef:
          name: app-config               # ConfigMap name
          key: LOG_LEVEL                 # Key in ConfigMap
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DB_HOST
```

#### As Environment Variables (all keys at once)

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
    envFrom:
    - configMapRef:
        name: app-config    # ALL keys become env vars
```

#### As Volume (files)

```yaml
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    volumeMounts:
    - name: config-vol
      mountPath: /etc/nginx/conf.d      # Mounted here

  volumes:
  - name: config-vol
    configMap:
      name: nginx-config
      items:                             # Optional: pick specific keys
      - key: nginx.conf
        path: default.conf
```

---

## Secrets

A **Secret** stores sensitive data: passwords, tokens, certificates. Data is **base64-encoded** (not encrypted). Encryption at rest requires additional configuration.

> **Security Note**: Base64 is encoding, NOT encryption. Anyone with access to etcd or the Secret object can read the values. Use proper encryption at rest and restrict access via RBAC.

### Secret Types

| Type | Use Case |
|------|---------|
| `Opaque` | Generic key-value (default) |
| `kubernetes.io/service-account-token` | ServiceAccount token |
| `kubernetes.io/dockerconfigjson` | Docker registry credentials |
| `kubernetes.io/tls` | TLS certificate and key |
| `kubernetes.io/basic-auth` | Username/password |
| `kubernetes.io/ssh-auth` | SSH private key |

### Creating Secrets

```bash
# Generic secret
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=s3cr3tP@ssword

# From file
kubectl create secret generic ssl-cert \
  --from-file=tls.crt=./cert.pem \
  --from-file=tls.key=./key.pem

# TLS secret
kubectl create secret tls my-tls-secret \
  --cert=tls.crt \
  --key=tls.key

# Docker registry credentials
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=myuser \
  --docker-password=mypassword \
  --docker-email=me@example.com

# From YAML (values must be base64-encoded)
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: YWRtaW4=         # echo -n "admin" | base64
  password: czNjcjN0UEBzc3dvcmQ=  # echo -n "s3cr3tP@ssword" | base64
EOF
```

```bash
# View a secret (values are base64)
kubectl get secret db-credentials -o yaml

# Decode a value
kubectl get secret db-credentials -o jsonpath='{.data.password}' | base64 -d
```

### Injecting Secrets into Pods

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
    # As env vars
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password

    # All keys as env vars
    envFrom:
    - secretRef:
        name: db-credentials

    # As volume files
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secrets
      readOnly: true

  volumes:
  - name: secret-vol
    secret:
      secretName: db-credentials
      defaultMode: 0400       # File permissions: owner read-only
```

### Pull Images from Private Registry

```yaml
spec:
  imagePullSecrets:
  - name: regcred           # The docker-registry secret
  containers:
  - name: app
    image: registry.example.com/myapp:1.0
```

---

## Dynamic Updates

### ConfigMaps mounted as volumes

When a ConfigMap is updated, **volume-mounted files update automatically** (within ~1-2 minutes). Environment variables do NOT update until the pod restarts.

```bash
# Update a ConfigMap
kubectl edit configmap app-config
# Or:
kubectl patch configmap app-config \
  --patch '{"data":{"LOG_LEVEL":"info"}}'

# Verify update inside a pod (volume mount)
kubectl exec my-pod -- cat /etc/config/LOG_LEVEL
```

---

## Encryption at Rest

By default, Secrets are stored as **plain base64 in etcd**. To truly encrypt them, configure the **Encryption Provider**:

```yaml
# /etc/kubernetes/encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <base64-encoded-32-byte-key>
  - identity: {}   # fallback for reading unencrypted
```

This is configured on `kube-apiserver` with `--encryption-provider-config`.

**Better alternatives for production**:
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) — encrypted Secrets safe to commit to git
- [External Secrets Operator](https://external-secrets.io/) — sync from Vault, AWS Secrets Manager, etc.
- [HashiCorp Vault](https://www.vaultproject.io/) — dedicated secrets management

---

## Lab 07-A: ConfigMap File Mount

```bash
# 1. Create a custom nginx config
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-custom
data:
  default.conf: |
    server {
      listen 80;
      location / {
        return 200 "Hello from custom nginx config!\n";
        add_header Content-Type text/plain;
      }
      location /health {
        return 200 "OK\n";
        add_header Content-Type text/plain;
      }
    }
EOF

# 2. Create pod using this config
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx-custom
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    volumeMounts:
    - name: config
      mountPath: /etc/nginx/conf.d
  volumes:
  - name: config
    configMap:
      name: nginx-custom
EOF

kubectl wait --for=condition=Ready pod/nginx-custom --timeout=60s

# 3. Test
kubectl port-forward pod/nginx-custom 8080:80 &
curl http://localhost:8080/
curl http://localhost:8080/health

# 4. Update ConfigMap and watch the file change
kubectl patch configmap nginx-custom \
  --patch '{"data":{"default.conf":"server {\n  listen 80;\n  location / {\n    return 200 \"Updated config!\\n\";\n    add_header Content-Type text/plain;\n  }\n}\n"}}'

# Wait ~60s for the volume to update
sleep 65
kubectl exec nginx-custom -- cat /etc/nginx/conf.d/default.conf

kill %1
kubectl delete pod nginx-custom
kubectl delete configmap nginx-custom
```

## Lab 07-B: Secrets as Environment Variables

```bash
# 1. Create secret
kubectl create secret generic app-secret \
  --from-literal=DB_PASSWORD=SuperSecret123 \
  --from-literal=API_KEY=abc123xyz

# 2. Create pod using secret
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'echo DB_PASSWORD=$DB_PASSWORD && echo API_KEY=$API_KEY && sleep 60']
    envFrom:
    - secretRef:
        name: app-secret
EOF

kubectl wait --for=condition=Ready pod/secret-demo --timeout=30s
kubectl logs secret-demo

# 3. Notice: secret values appear in container (env vars are readable!)
# This is why encryption at rest and RBAC matter

kubectl delete pod secret-demo
kubectl delete secret app-secret
```

---

## Next Module: [Module 08 — Storage](../08-storage/README.md)
