# TYDZIEŃ 19 - DZIEŃ 5-7: Monitoring, Logging & Go-Live

## 1. CEL LEKCJI

Po ukończeniu będziesz umieć:
- Deployować Prometheus + Grafana
- Agregować logi (ELK Stack)
- Setupować alerting
- Monitorować production
- Certifikaty SSL (Let's Encrypt)
- Gotowy do go-live

## 2. CZAS POTRZEBNY

**150 minut** (30 min monitoring, 40 min logging, 40 min SSL, 40 min go-live)

## 3. WYMAGANE NARZĘDZIA

- K8s klaster ✅
- Prometheus ✅
- Elasticsearch ✅
- Kibana ✅
- cert-manager ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Observability Stack

```
Application
├── Metrics → Prometheus
├── Logs → Elasticsearch
├── Traces → Jaeger (optional)
└── Alerts → AlertManager

Dashboards:
├── Grafana (metrics)
└── Kibana (logs)
```

### 4.2 Production Checklist

```
✅ SSL/TLS certificates
✅ Metrics collection
✅ Log aggregation
✅ Alerting system
✅ Backup strategy
✅ Disaster recovery
✅ Auto-scaling
✅ Load balancing
```

## 5. KROK PO KROKU

### Krok 1: Prometheus Helm Chart

```bash
# Add Prometheus Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install Prometheus
helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --create-namespace \
  -f prometheus-values.yaml
```

**Plik: `prometheus-values.yaml`**

```yaml
prometheus:
  prometheusSpec:
    retention: 15d
    resources:
      requests:
        cpu: 500m
        memory: 2Gi
      limits:
        cpu: 1000m
        memory: 4Gi
    
    serviceMonitorSelectorNilUsesHelmValues: false
    
    additionalScrapeConfigs:
    - job_name: 'saas-backend'
      kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
          - saas-prod
      relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        action: keep
        regex: saas-backend

grafana:
  enabled: true
  adminPassword: changeme
  
  datasources:
    datasources.yaml:
      apiVersion: 1
      datasources:
      - name: Prometheus
        type: prometheus
        url: http://prometheus:9090
        access: proxy
        isDefault: true

alertmanager:
  enabled: true
  config:
    global:
      slack_api_url: 'YOUR_SLACK_WEBHOOK'
    route:
      receiver: 'slack'
    receivers:
    - name: 'slack'
      slack_configs:
      - channel: '#alerts'
        title: 'Production Alert'
```

### Krok 2: Metrics Scrape Config

**Plik: `k8s/servicemonitor.yaml`**

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: saas-backend-monitor
  namespace: saas-prod
spec:
  selector:
    matchLabels:
      app: saas-backend
  endpoints:
  - port: http
    interval: 30s
    path: /metrics
```

### Krok 3: ELK Stack - Elasticsearch

```bash
# Add Elastic Helm repo
helm repo add elastic https://Helm.elastic.co
helm repo update

# Install Elasticsearch
helm install elasticsearch elastic/elasticsearch \
  -n logging \
  --create-namespace \
  -f elasticsearch-values.yaml
```

**Plik: `elasticsearch-values.yaml`**

```yaml
replicas: 1

resources:
  requests:
    cpu: 500m
    memory: 2Gi
  limits:
    cpu: 1000m
    memory: 4Gi

volumeClaimTemplate:
  accessModes: [ "ReadWriteOnce" ]
  storageClassName: standard
  resources:
    requests:
      storage: 50Gi

env:
  ELASTIC_PASSWORD: changeme
```

### Krok 4: Kibana

```bash
helm install kibana elastic/kibana \
  -n logging \
  -f kibana-values.yaml
```

**Plik: `kibana-values.yaml`**

```yaml
kibanaConfig:
  kibana.yml:
    elasticsearch.hosts:
    - "http://elasticsearch-master:9200"
    elasticsearch.username: elastic
    elasticsearch.password: changeme

resources:
  requests:
    cpu: 100m
    memory: 512Mi
```

### Krok 5: Logstash (Log Shipper)

**Plik: `k8s/logstash-deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: logstash
  namespace: logging
spec:
  replicas: 1
  selector:
    matchLabels:
      app: logstash
  template:
    metadata:
      labels:
        app: logstash
    spec:
      containers:
      - name: logstash
        image: docker.elastic.co/logstash/logstash:8.0.0
        
        volumeMounts:
        - name: logstash-config
          mountPath: /usr/share/logstash/pipeline
        
        env:
        - name: ELASTICSEARCH_URL
          value: "http://elasticsearch-master:9200"
        - name: ELASTICSEARCH_USERNAME
          value: elastic
        - name: ELASTICSEARCH_PASSWORD
          valueFrom:
            secretKeyRef:
              name: elastic-secret
              key: password
      
      volumes:
      - name: logstash-config
        configMap:
          name: logstash-config
```

**Plik: `k8s/logstash-configmap.yaml`**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: logstash-config
  namespace: logging
data:
  logstash.conf: |
    input {
      syslog {
        port => 5000
      }
    }
    filter {
      if [type] == "syslog" {
        grok {
          match => { "message" => "%{SYSLOGLINE}" }
        }
      }
    }
    output {
      elasticsearch {
        hosts => ["elasticsearch-master:9200"]
        user => "elastic"
        password => "${ELASTICSEARCH_PASSWORD}"
        index => "logs-%{+YYYY.MM.dd}"
      }
    }
```

### Krok 6: SSL Certificates (cert-manager)

```bash
# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# Wait for CRDs
kubectl wait --for=condition=available --timeout=300s deployment/cert-manager -n cert-manager
```

**Plik: `k8s/letsencrypt-issuer.yaml`**

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
    - http01:
        ingress:
          class: nginx
    - dns01:
        route53:
          region: us-east-1
          hostedZoneID: YOUR_ZONE_ID
          accessKeyID: YOUR_ACCESS_KEY
          secretAccessKeySecretRef:
            name: route53-credentials
            key: secret-access-key
```

### Krok 7: Update Ingress with SSL

**Plik: `k8s/ingress-ssl.yaml`** (updated)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: saas-ingress
  namespace: saas-prod
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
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

### Krok 8: Grafana Dashboard

```bash
# Port forward
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80

# Open http://localhost:3000
# Login: admin / password from values
# Import dashboard from Prometheus
```

### Krok 9: Alerting Rules

**Plik: `k8s/prometheus-rules.yaml`**

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: saas-alerts
  namespace: saas-prod
spec:
  groups:
  - name: saas.rules
    interval: 30s
    rules:
    - alert: HighErrorRate
      expr: |
        rate(http_errors_total[5m]) > 0.05
      for: 5m
      annotations:
        summary: "High error rate detected"
    
    - alert: PodNotReady
      expr: |
        kube_pod_status_ready{condition="false"} > 0
      for: 10m
      annotations:
        summary: "Pod not ready"
    
    - alert: HighMemoryUsage
      expr: |
        container_memory_usage_bytes / container_spec_memory_limit_bytes > 0.9
      for: 5m
      annotations:
        summary: "High memory usage"
```

### Krok 10: Go-Live Checklist

```bash
# 1. Verify DNS pointing to K8s cluster
nslookup example.com

# 2. Check SSL certificate
kubectl get certificate -n saas-prod

# 3. Verify all pods running
kubectl get pods -n saas-prod
kubectl get pods -n monitoring
kubectl get pods -n logging

# 4. Test endpoints
curl https://api.example.com/health
curl https://example.com/

# 5. Check logs
kubectl logs -f deployment/saas-backend -n saas-prod

# 6. Verify metrics
kubectl port-forward -n monitoring svc/prometheus 9090:9090

# 7. Test alerting
# Send test alert

# 8. Database backups
kubectl get pvc -n saas-prod

# 9. Documentation updated
# 10. Team notified
```

## 6. KOD DO SKOPIOWANIA

- Wszystko z kroków 1-10 powyżej

## 7. ĆWICZENIA PRAKTYCZNE

1. Deploy Prometheus + Grafana
2. Deploy ELK Stack
3. Setup SSL certificates
4. Create monitoring dashboard
5. Test alerting
6. Full end-to-end test
7. Go-live!

## 8. CZĘSTE BŁĘDY

- ❌ Brak monitoring od początku
- ❌ Secrets w Gicie
- ❌ Brak SSL certificates
- ❌ Brak alertów
- ❌ Insufficient storage

## 9. PODSUMOWANIE

✅ Prometheus setup  
✅ Grafana dashboards  
✅ ELK Stack  
✅ SSL certificates  
✅ Alerting rules  
✅ Production ready!  

## 10. NASTĘPNA LEKCJA

**Tydzień 20: Final Polish & Scaling**
- Performance tuning
- Auto-scaling
- Final testing
- Production optimization

---

**Godzina**: 150 minut  
**Typ**: Production Deployment  
**Status**: 🚀 GOTOWY DO GO-LIVE!