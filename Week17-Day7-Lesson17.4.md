# TYDZIEŃ 17 - DZIEŃ 7: Sesja praktyczna - Production-Grade System

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Wdrożyć production system
- K8s + CI/CD
- Monitoring all the way
- Backup & disaster recovery
- Scaling strategy

## 2. CZAS POTRZEBNY

**90 minut** (70 min kodowanie + 20 min testing)

## 3. PROJEKT: Production System

**Components:**
- K8s cluster
- CI/CD pipeline
- Monitoring stack
- ELK logs
- Backup automation

## 4. DEPLOYMENT ARCHITECTURE

```
GitHub Push → GitHub Actions
    ↓
Build & Test
    ↓
Push to Registry
    ↓
K8s Deploy
    ↓
Monitoring (Prometheus + Grafana)
    ↓
Logging (ELK)
    ↓
Alerting (Slack)
```

## 5. FILES STRUCTURE

```
production-system/
├── .github/workflows/
│   ├── ci.yml
│   ├── deploy.yml
│   └── notify.yml
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── configmap.yaml
├── monitoring/
│   ├── prometheus.yml
│   ├── grafana-dashboard.json
│   └── alertmanager.yml
├── app/
├── docker-compose.yml
└── README.md
```

## 6. COMPLETE SETUP

### kubernetes/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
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
        image: my-app:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: LOG_LEVEL
          value: "info"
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

### GitHub Actions Workflow

```yaml
name: Production Deploy

on:
  push:
    branches: [main]

jobs:
  test-and-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm test
      - run: npm run lint
      
      - name: Build and Push
        run: |
          docker build -t my-app:${{ github.sha }} .
          docker push registry/my-app:${{ github.sha }}

  deploy:
    needs: test-and-build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to K8s
        run: |
          kubectl set image deployment/my-app \
            app=registry/my-app:${{ github.sha }}
          kubectl rollout status deployment/my-app
```

## 7. PRODUCTION CHECKLIST

```
✅ Dockerfile optimized
✅ K8s manifests
✅ CI/CD pipeline
✅ Monitoring setup
✅ Logging aggregation
✅ Alerting configured
✅ Backup strategy
✅ Disaster recovery plan
✅ Security scanning
✅ Performance testing
✅ Load testing
✅ Documentation
```

## 8. KEY LEARNINGS

**Containerization:**
- ✅ Multi-stage builds
- ✅ Alpine images
- ✅ Security scanning

**Orchestration:**
- ✅ K8s deployments
- ✅ Service discovery
- ✅ Auto-scaling

**CI/CD:**
- ✅ Automated testing
- ✅ Build automation
- ✅ Deployment automation

**Monitoring:**
- ✅ Metrics collection
- ✅ Log aggregation
- ✅ Distributed tracing
- ✅ Alerting

**Production:**
- ✅ SSL/TLS
- ✅ Load balancing
- ✅ Backup & recovery
- ✅ Disaster planning

---

**Status**: 🎉 TYDZIEŃ 17 - PRODUCTION READY!

**Następnie: TYDZIEŃ 18 - FINAL PROJECT!**