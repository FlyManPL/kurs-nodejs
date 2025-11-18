# TYDZIEŃ 17 - DZIEŃ 1-2: Kubernetes Basics & Orchestration

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Rozumieć Kubernetes
- Deployować na K8s
- Konfigurować pods i deployments
- Skalować aplikacje
- Implementować auto-scaling

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- kubectl ✅
- Minikube lub Docker Desktop K8s ✅
- Docker images ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 K8s Architecture

```
Master → Control Plane (scheduling)
Workers → Nodes (running pods)
Pod → Smallest unit (containers)
Deployment → Manages replicas
Service → Network exposure
```

### 4.2 Main Objects

```
Pod: container wrapper
Deployment: replica manager
Service: network
Ingress: HTTP routing
ConfigMap: configuration
Secret: sensitive data
```

## 5. KROK PO KROKU

### Krok 1: Local K8s Setup

```bash
# Docker Desktop: Enable Kubernetes
# Or use Minikube
minikube start

# Check
kubectl cluster-info
kubectl get nodes
```

### Krok 2: Pod Definition

**Plik: `pod.yaml`**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
  - name: app
    image: my-app:1.0
    ports:
    - containerPort: 3000
```

**Deploy:**

```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl logs my-app
```

### Krok 3: Deployment

**Plik: `deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: app
        image: my-app:1.0
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
```

**Deploy:**

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl scale deployment app-deployment --replicas=5
```

### Krok 4: Service

**Plik: `service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app-service
spec:
  selector:
    app: my-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

### Krok 5: ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  NODE_ENV: "production"
  LOG_LEVEL: "info"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: app
        envFrom:
        - configMapRef:
            name: app-config
```

### Krok 6: Secrets

```bash
kubectl create secret generic db-secret \
  --from-literal=password=mypassword

# Reference in Deployment
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: password
```

### Krok 7: Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-service
            port:
              number: 80
```

### Krok 8: Helm Charts

```bash
# Create chart
helm create my-app-chart

# Install
helm install my-release ./my-app-chart

# List
helm list
```

### Krok 9: Monitoring

```bash
# Pod metrics
kubectl top pods

# Node metrics
kubectl top nodes

# Events
kubectl get events
```

### Krok 10: Useful Commands

```bash
# Get resources
kubectl get pods/deployments/services

# Describe resource
kubectl describe pod my-app

# Logs
kubectl logs my-app

# Execute in pod
kubectl exec -it my-app -- bash

# Delete resource
kubectl delete deployment app-deployment
```

## 6. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ K8s architecture  
✅ Pods & Deployments  
✅ Services  
✅ ConfigMaps & Secrets  
✅ Ingress & Helm  

---

**Godzina**: 50 min  
**Typ**: Praktyczna