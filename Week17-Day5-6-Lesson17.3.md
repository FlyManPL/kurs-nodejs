# TYDZIEŃ 17 - DZIEŃ 5-6: Advanced Monitoring & Observability

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Implementować monitoring
- Logging aggregation
- Distributed tracing
- Alerting
- Performance monitoring

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. KONCEPCJE

### 3.1 Observability Stack

```
Metrics → Prometheus
Logs → ELK (Elasticsearch, Logstash, Kibana)
Traces → Jaeger
Alerts → AlertManager
```

## 5. KROK PO KROKU

### Krok 1: Prometheus

```yaml
# docker-compose.yml
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
    
  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
```

**prometheus.yml:**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'app'
    static_configs:
      - targets: ['localhost:3000']
```

### Krok 2: Node.js Metrics

```javascript
const prometheus = require('prom-client');

// Create metrics
const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_ms',
  help: 'Duration of HTTP requests in ms',
  labelNames: ['method', 'route', 'status_code']
});

// Middleware
app.use((req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    httpRequestDuration
      .labels(req.method, req.route?.path, res.statusCode)
      .observe(duration);
  });
  
  next();
});

// Expose metrics
app.get('/metrics', (req, res) => {
  res.set('Content-Type', prometheus.register.contentType);
  res.end(prometheus.register.metrics());
});
```

### Krok 3: ELK Stack

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.0.0
    environment:
      - discovery.type=single-node
    ports:
      - "9200:9200"

  logstash:
    image: docker.elastic.co/logstash/logstash:8.0.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf

  kibana:
    image: docker.elastic.co/kibana/kibana:8.0.0
    ports:
      - "5601:5601"
```

### Krok 4: Node.js Logging

```javascript
const winston = require('winston');

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});

// Add console for development
if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }));
}

app.use((err, req, res, next) => {
  logger.error({
    message: err.message,
    stack: err.stack,
    method: req.method,
    url: req.url
  });
  
  res.status(500).json({ error: 'Internal error' });
});
```

### Krok 5: Distributed Tracing

```yaml
services:
  jaeger:
    image: jaegertracing/all-in-one
    ports:
      - "16686:16686"
```

```javascript
const initTracer = require('jaeger-client').initTracer;

const tracer = initTracer({
  serviceName: 'my-app',
  sampler: { type: 'const', param: 1 },
  reporter: { logSpans: true }
});

// Use in routes
app.get('/api/users/:id', (req, res) => {
  const span = tracer.startSpan('get-user');
  
  User.findById(req.params.id)
    .then(user => {
      span.finish();
      res.json(user);
    })
    .catch(err => {
      span.setTag('error', true);
      span.finish();
      throw err;
    });
});
```

### Krok 6: Alerting

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets: ['localhost:9093']

rule_files:
  - 'alerts.yml'
```

**alerts.yml:**

```yaml
groups:
  - name: my_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_errors_total[5m]) > 0.05
        for: 5m
        annotations:
          summary: "High error rate detected"
```

### Krok 7: Custom Dashboards

```javascript
// Grafana dashboard JSON
{
  "dashboard": {
    "title": "My App Dashboard",
    "panels": [
      {
        "title": "Request Rate",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])"
          }
        ]
      }
    ]
  }
}
```

### Krok 8: Health Checks

```javascript
app.get('/health', (req, res) => {
  const health = {
    status: 'UP',
    timestamp: new Date(),
    uptime: process.uptime(),
    checks: {
      database: await checkDatabase(),
      redis: await checkRedis()
    }
  };
  
  res.json(health);
});
```

### Krok 9: Performance Monitoring

```javascript
// Using clinic.js
const clinic = require('clinic');

clinic.collect(
  [process.execPath, 'app.js'],
  function (err, report) {
    if (err) throw err;
    console.log('Clinic report generated');
  }
);
```

### Krok 10: Alerts Integration

```javascript
// Send to Slack
const sendAlert = async (message) => {
  await fetch(process.env.SLACK_WEBHOOK, {
    method: 'POST',
    body: JSON.stringify({ text: message })
  });
};
```

## 6. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Prometheus & Grafana  
✅ ELK Stack  
✅ Distributed tracing  
✅ Alerting  
✅ Custom metrics  

---

**Godzina**: 50 min