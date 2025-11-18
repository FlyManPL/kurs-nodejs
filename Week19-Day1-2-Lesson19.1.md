# TYDZIEŃ 19 - DZIEŃ 1-2: Kubernetes Setup & K8s Manifests

## 1. CEL LEKCJI

Po ukończeniu będziesz umieć:
- Tworzyć K8s manifesty dla SaaS aplikacji
- Deployować na klastrze Kubernetes
- Konfigurować ConfigMaps i Secrets
- Setupować networking i ingress
- Monitorować health checks

## 2. CZAS POTRZEBNY

**120 minut** (30 min teoria, 60 min manifesty, 30 min deployment)

## 3. WYMAGANE NARZĘDZIA

- kubectl zainstalowany ✅
- K8s klaster (Docker Desktop lub Minikube) ✅
- Docker images z Week 18 ✅
- YAML editor ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 K8s Architecture dla SaaS

```
┌─────────────────────────────────────────────┐
│         Kubernetes Cluster                  │
├─────────────────────────────────────────────┤
│ Namespace: saas-prod                        │
├─────────────────────────────────────────────┤
│ ┌──────────────────────────────────────┐   │
│ │ Deployment: saas-backend             │   │
│ │  ├─ Replicas: 3                      │   │
│ │  ├─ Image: saas-backend:1.0          │   │
│ │  ├─ Resource limits                  │   │
│ │  └─ Health checks                    │   │
│ └──────────────────────────────────────┘   │
│                                             │
│ ┌──────────────────────────────────────┐   │
│ │ Deployment: saas-frontend            │   │
│ │  ├─ Replicas: 2                      │   │
│ │  ├─ Image: saas-frontend:1.0         │   │
│ │  └─ Static files                     │   │
│ └──────────────────────────────────────┘   │
│                                             │
│ ┌──────────────────────────────────────┐   │
│ │ StatefulSet: mongodb                 │   │
│ │  ├─ Replicas: 1                      │   │
│ │  └─ PersistentVolume                 │   │
│ └──────────────────────────────────────┘   │
│                                             │
│ ┌──────────────────────────────────────┐   │
│ │ Deployment: redis                    │   │
│ │  ├─ Replicas: 1                      │   │
│ │  └─ Cache layer                      │   │
│ └──────────────────────────────────────┘   │
│                                             │
│ ┌──────────────────────────────────────┐   │
│ │ Service: backend-svc (ClusterIP)     │   │
│ │ Service: frontend-svc (NodePort)     │   │
│ │ Ingress: saas-ingress (nginx)        │   │
│ └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

### 4.2 K8s Object Model

```
Pod → Container(s)
       ↓
Deployment → Pod replicas
       ↓
Service → Expose Pod(s)
       ↓
Ingress → HTTP routing
```

## 5. KROK PO KROKU

### Krok 1: Namespace Setup

**Plik: `k8s/namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: saas-prod
  labels:
    environment: production
```

**Uruchom:**
```bash
kubectl apply -f k8s/namespace.yaml
kubectl get namespace
```

### Krok 2: ConfigMap

**Plik: `k8s/configmap.yaml`**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: saas-config
  namespace: saas-prod
data:
  NODE_ENV: "production"
  LOG_LEVEL: "info"
  API_URL: "https://api.example.com"
  FRONTEND_URL: "https://example.com"
  DATABASE_NAME: "saas-analytics"
  JWT_EXPIRY: "15m"
  REFRESH_TOKEN_EXPIRY: "7d"
  MAX_CONNECTIONS: "100"
  CACHE_TTL: "3600"
```

### Krok 3: Secrets

**Plik: `k8s/secrets.yaml`**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: saas-secrets
  namespace: saas-prod
type: Opaque
stringData:
  JWT_SECRET: "your-super-secret-jwt-key-here"
  JWT_REFRESH_SECRET: "your-super-secret-refresh-key"
  MONGODB_URI: "mongodb://admin:password@mongodb:27017/saas-analytics"
  REDIS_URL: "redis://redis:6379"
  STRIPE_SECRET_KEY: "sk_live_..."
  MONGO_INITDB_ROOT_PASSWORD: "secure-password-123"
```

**⚠️ WARNING:** Nie commituj secrets do Git! Użyj:

```bash
# Twórz secrets z linii poleceń
kubectl create secret generic saas-secrets \
  --from-literal=JWT_SECRET='your-secret' \
  -n saas-prod

# Lub użyj tool jak Sealed Secrets, Vault
```

### Krok 4: Backend Deployment

**Plik: `k8s/backend-deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: saas-backend
  namespace: saas-prod
  labels:
    app: saas-backend
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: saas-backend
  template:
    metadata:
      labels:
        app: saas-backend
        version: "1.0"
    spec:
      # Pod Disruption Budget
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - saas-backend
              topologyKey: kubernetes.io/hostname
      
      containers:
      - name: backend
        image: saas-backend:1.0
        imagePullPolicy: IfNotPresent
        
        ports:
        - name: http
          containerPort: 3000
          protocol: TCP
        
        # Environment variables from ConfigMap
        envFrom:
        - configMapRef:
            name: saas-config
        
        # Secrets as env vars
        env:
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: saas-secrets
              key: JWT_SECRET
        - name: JWT_REFRESH_SECRET
          valueFrom:
            secretKeyRef:
              name: saas-secrets
              key: JWT_REFRESH_SECRET
        - name: MONGODB_URI
          valueFrom:
            secretKeyRef:
              name: saas-secrets
              key: MONGODB_URI
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: saas-secrets
              key: REDIS_URL
        - name: STRIPE_SECRET_KEY
          valueFrom:
            secretKeyRef:
              name: saas-secrets
              key: STRIPE_SECRET_KEY
        
        # Resource limits
        resources:
          requests:
            cpu: 250m
            memory: 512Mi
          limits:
            cpu: 500m
            memory: 1Gi
        
        # Health checks
        livenessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        
        readinessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 2
        
        # Graceful shutdown
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 15"]
        
        # Security context
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
              - ALL
        
        # Volume mounts
        volumeMounts:
        - name: tmp
          mountPath: /tmp
      
      # Restart policy
      restartPolicy: Always
      
      # Service account
      serviceAccountName: saas-backend
      
      volumes:
      - name: tmp
        emptyDir: {}
```

### Krok 5: Backend Service

**Plik: `k8s/backend-service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: saas-backend
  namespace: saas-prod
  labels:
    app: saas-backend
spec:
  type: ClusterIP
  ports:
  - name: http
    port: 80
    targetPort: 3000
    protocol: TCP
  selector:
    app: saas-backend
  # Session affinity (optional)
  sessionAffinity: None
```

### Krok 6: Frontend Deployment

**Plik: `k8s/frontend-deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: saas-frontend
  namespace: saas-prod
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: saas-frontend
  template:
    metadata:
      labels:
        app: saas-frontend
    spec:
      containers:
      - name: frontend
        image: saas-frontend:1.0
        imagePullPolicy: IfNotPresent
        
        ports:
        - name: http
          containerPort: 80
        
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 200m
            memory: 512Mi
        
        livenessProbe:
          httpGet:
            path: /
            port: http
          initialDelaySeconds: 15
          periodSeconds: 10
        
        readinessProbe:
          httpGet:
            path: /
            port: http
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Krok 7: Frontend Service

**Plik: `k8s/frontend-service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: saas-frontend
  namespace: saas-prod
spec:
  type: LoadBalancer
  ports:
  - name: http
    port: 80
    targetPort: 80
    protocol: TCP
  selector:
    app: saas-frontend
```

### Krok 8: Ingress

**Plik: `k8s/ingress.yaml`**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: saas-ingress
  namespace: saas-prod
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  tls:
  - hosts:
    - example.com
    - api.example.com
    secretName: saas-tls-cert
  
  rules:
  - host: example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: saas-frontend
            port:
              number: 80
  
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: saas-backend
            port:
              number: 80
```

### Krok 9: MongoDB StatefulSet

**Plik: `k8s/mongodb-statefulset.yaml`**

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongodb
  namespace: saas-prod
spec:
  serviceName: mongodb
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:7
        ports:
        - containerPort: 27017
        
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          value: admin
        - name: MONGO_INITDB_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: saas-secrets
              key: MONGO_INITDB_ROOT_PASSWORD
        
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 1000m
            memory: 2Gi
        
        volumeMounts:
        - name: data
          mountPath: /data/db
  
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: standard
      resources:
        requests:
          storage: 10Gi
```

### Krok 10: Deploy all

```bash
# Apply all manifests
kubectl apply -f k8s/

# Verify
kubectl get all -n saas-prod

# Check deployments
kubectl get deployments -n saas-prod
kubectl get pods -n saas-prod

# View logs
kubectl logs -f deployment/saas-backend -n saas-prod

# Port forward (local testing)
kubectl port-forward svc/saas-backend 3000:80 -n saas-prod
kubectl port-forward svc/saas-frontend 8080:80 -n saas-prod
```

## 6. KOD DO SKOPIOWANIA

- Wszystko z kroków 1-10 powyżej

## 7. ĆWICZENIA PRAKTYCZNE

1. Stwórz wszystkie manifesty
2. Apply namespace
3. Apply ConfigMap & Secrets
4. Deploy backend (3 replicas)
5. Deploy frontend (2 replicas)
6. Deploy MongoDB
7. Verify: `kubectl get all -n saas-prod`
8. Port forward & test

## 8. CZĘSTE BŁĘDY

- ❌ Secrets w Gicie
- ❌ Brak resource limits
- ❌ Brak health checks
- ❌ Image nie Tagged
- ❌ Brak PVC dla data
- ❌ Environment variables nie injected

## 9. PODSUMOWANIE

✅ K8s manifesty dla SaaS  
✅ Deployments i Services  
✅ ConfigMaps & Secrets  
✅ Ingress routing  
✅ StatefulSet dla MongoDB  
✅ Production deployment  

## 10. NASTĘPNA LEKCJA

**Dzień 3-4: Helm Charts & Automation**
- Helm templating
- Helm values
- Automated deployments

---

**Godzina**: 120 minut  
**Typ**: Kubernetes Infrastructure