# TYDZIEŃ 19 - DZIEŃ 3-4: Helm Charts & Package Management

## 1. CEL LEKCJI

Po ukończeniu będziesz umieć:
- Tworzyć Helm charts
- Templateizować K8s manifesty
- Zarządzać releasami
- Upgrading & rollback
- Helm repository

## 2. CZAS POTRZEBNY

**110 minut** (20 min teoria, 50 min Helm, 40 min deployment)

## 3. WYMAGANE NARZĘDZIA

- Helm 3 zainstalowany ✅
- Kubectl ✅
- K8s klaster ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Helm Structure

```
saas-chart/
├── Chart.yaml
├── values.yaml
├── values-prod.yaml
├── values-dev.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl
│   └── NOTES.txt
├── charts/
└── README.md
```

### 4.2 Helm vs Raw YAML

```
Raw YAML:
- Manual parameter substitution
- Difficult to manage multiple envs
- Copy-paste errors

Helm:
- Template engine
- Values files for different envs
- Package management
- Easy upgrades
```

## 5. KROK PO KROKU

### Krok 1: Create Helm Chart

```bash
helm create saas-chart

# Structure created automatically
cd saas-chart
```

### Krok 2: Chart.yaml

**Plik: `Chart.yaml`**

```yaml
apiVersion: v2
name: saas-analytics
description: SaaS Analytics Platform
type: application
version: 1.0.0
appVersion: "1.0"
keywords:
  - saas
  - analytics
  - nodejs
home: https://example.com
sources:
  - https://github.com/username/saas-analytics
maintainers:
  - name: Your Name
    email: your@example.com
```

### Krok 3: values.yaml (Default)

**Plik: `values.yaml`**

```yaml
# Global settings
global:
  environment: production
  domain: example.com

# Backend settings
backend:
  replicaCount: 3
  image:
    repository: saas-backend
    tag: "1.0"
    pullPolicy: IfNotPresent
  
  service:
    type: ClusterIP
    port: 80
    targetPort: 3000
  
  resources:
    requests:
      cpu: 250m
      memory: 512Mi
    limits:
      cpu: 500m
      memory: 1Gi
  
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 5
    targetCPUUtilizationPercentage: 80

# Frontend settings
frontend:
  replicaCount: 2
  image:
    repository: saas-frontend
    tag: "1.0"
    pullPolicy: IfNotPresent
  
  service:
    type: LoadBalancer
    port: 80
  
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 200m
      memory: 512Mi

# MongoDB
mongodb:
  enabled: true
  auth:
    rootPassword: changeme
  persistence:
    storageClass: standard
    size: 10Gi

# Redis
redis:
  enabled: true
  master:
    resources:
      requests:
        cpu: 100m
        memory: 128Mi

# Ingress
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: example.com
      paths:
        - path: /
          pathType: Prefix
    - host: api.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: saas-tls
      hosts:
        - example.com
        - api.example.com

# ConfigMap
configMap:
  NODE_ENV: production
  LOG_LEVEL: info

# Secrets (values)
secrets:
  jwtSecret: changeme
  mongoPassword: changeme
```

### Krok 4: values-prod.yaml

**Plik: `values-prod.yaml`**

```yaml
backend:
  replicaCount: 5
  resources:
    requests:
      cpu: 500m
      memory: 1Gi
    limits:
      cpu: 1000m
      memory: 2Gi
  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10
    targetCPUUtilizationPercentage: 70

frontend:
  replicaCount: 3

mongodb:
  persistence:
    size: 100Gi

configMap:
  NODE_ENV: production
  LOG_LEVEL: warn
```

### Krok 5: Backend Deployment Template

**Plik: `templates/backend-deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "saas.fullname" . }}-backend
  labels:
    {{- include "saas.labels" . | nindent 4 }}
    app: backend
spec:
  {{- if not .Values.backend.autoscaling.enabled }}
  replicas: {{ .Values.backend.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "saas.selectorLabels" . | nindent 6 }}
      app: backend
  template:
    metadata:
      labels:
        {{- include "saas.selectorLabels" . | nindent 8 }}
        app: backend
    spec:
      containers:
      - name: {{ .Chart.Name }}-backend
        image: "{{ .Values.backend.image.repository }}:{{ .Values.backend.image.tag }}"
        imagePullPolicy: {{ .Values.backend.image.pullPolicy }}
        
        ports:
        - name: http
          containerPort: {{ .Values.backend.service.targetPort }}
          protocol: TCP
        
        envFrom:
        - configMapRef:
            name: {{ include "saas.fullname" . }}-config
        - secretRef:
            name: {{ include "saas.fullname" . }}-secret
        
        resources:
          {{- toYaml .Values.backend.resources | nindent 10 }}
        
        livenessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10
        
        readinessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5
```

### Krok 6: Helper Templates

**Plik: `templates/_helpers.tpl`**

```tpl
{{/*
Expand the name of the chart.
*/}}
{{- define "saas.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a default fully qualified app name.
*/}}
{{- define "saas.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Create chart name and version as used by the chart label.
*/}}
{{- define "saas.chart" -}}
{{- printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "saas.labels" -}}
helm.sh/chart: {{ include "saas.chart" . }}
{{ include "saas.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "saas.selectorLabels" -}}
app.kubernetes.io/name: {{ include "saas.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

### Krok 7: ConfigMap Template

**Plik: `templates/configmap.yaml`**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "saas.fullname" . }}-config
  labels:
    {{- include "saas.labels" . | nindent 4 }}
data:
  {{- range $key, $value := .Values.configMap }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}
```

### Krok 8: Secret Template

**Plik: `templates/secret.yaml`**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "saas.fullname" . }}-secret
  labels:
    {{- include "saas.labels" . | nindent 4 }}
type: Opaque
stringData:
  {{- range $key, $value := .Values.secrets }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}
```

### Krok 9: Install Helm Release

```bash
# Validate chart
helm lint saas-chart/

# Template preview
helm template my-release saas-chart/ -f values-prod.yaml

# Install
helm install my-release saas-chart/ \
  --namespace saas-prod \
  --create-namespace \
  -f values-prod.yaml

# Verify
helm list -n saas-prod
helm status my-release -n saas-prod

# Get values
helm get values my-release -n saas-prod
```

### Krok 10: Update & Rollback

```bash
# Update values
helm upgrade my-release saas-chart/ \
  --namespace saas-prod \
  -f values-prod.yaml

# Check history
helm history my-release -n saas-prod

# Rollback
helm rollback my-release 1 -n saas-prod

# Uninstall
helm uninstall my-release -n saas-prod
```

## 6. KOD DO SKOPIOWANIA

- Wszystko z kroków 1-10 powyżej

## 7. ĆWICZENIA PRAKTYCZNE

1. Stwórz Helm chart
2. Edytuj values.yaml
3. Stwórz values-prod.yaml
4. Validate chart
5. Install release
6. Test upgrade
7. Rollback
8. Uninstall

## 8. CZĘSTE BŁĘDY

- ❌ Brak default values
- ❌ Hardcoded values w templates
- ❌ Brak validation w values
- ❌ Złe templating syntax
- ❌ Brak NOTES.txt

## 9. PODSUMOWANIE

✅ Helm charts  
✅ Template engine  
✅ Values management  
✅ Release lifecycle  
✅ Upgrade & rollback  

## 10. NASTĘPNA LEKCJA

**Dzień 5-6: Monitoring & Logging**
- Prometheus
- Grafana
- ELK Stack

---

**Godzina**: 110 minut  
**Typ**: Infrastructure as Code