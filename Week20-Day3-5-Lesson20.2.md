# TYDZIEŃ 20 - DZIEŃ 3-5: Auto-Scaling, Resilience & Security

## 1. CEL LEKCJI

Po ukończeniu będziesz umieć:
- Konfigurować Horizontal Pod Autoscaler
- Vertical Pod Autoscaling
- Circuit breakers
- Retry logic & exponential backoff
- Rate limiting
- Security hardening

## 2. CZAS POTRZEBNY

**130 minut** (30 min theory, 70 min implementation, 30 min testing)

## 3. WYMAGANE NARZĘDZIA

- K8s cluster ✅
- Helm ✅
- Load testing tool ✅
- Chaos Engineering tool ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Scaling Strategy

```
Horizontal Scaling (HPA):
- Add more Pod replicas
- Distribute load across instances
- Better for stateless services

Vertical Scaling (VPA):
- Increase CPU/Memory per Pod
- Better for databases
- Usually requires restart

Combined Strategy:
- HPA for API layer
- VPA for databases
```

### 4.2 Resilience Patterns

```
Circuit Breaker:
CLOSED → request fails → OPEN (reject requests)
OPEN → after timeout → HALF_OPEN (test 1 request)
HALF_OPEN → success → CLOSED

Bulkhead:
- Isolate resources
- Prevent cascading failures
- Thread pools
```

## 5. KROK PO KROKU

### Krok 1: Horizontal Pod Autoscaler

**Plik: `k8s/hpa.yaml`**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: saas-backend-hpa
  namespace: saas-prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: saas-backend
  
  # Min/max replicas
  minReplicas: 2
  maxReplicas: 10
  
  # Multiple metrics
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: 1000
  
  # Scaling behavior
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
      - type: Pods
        value: 1
        periodSeconds: 60
      selectPolicy: Min
    
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
      - type: Pods
        value: 2
        periodSeconds: 15
      selectPolicy: Max
```

### Krok 2: Vertical Pod Autoscaler

**Plik: `k8s/vpa.yaml`**

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: saas-backend-vpa
  namespace: saas-prod
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: saas-backend
  
  updatePolicy:
    updateMode: "Auto"  # Can be "Off", "Initial", "Recreate"
  
  resourcePolicy:
    containerPolicies:
    - containerName: backend
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 1000m
        memory: 2Gi
      controlledResources:
      - cpu
      - memory
```

### Krok 3: Circuit Breaker

**Plik: `backend/src/utils/circuitBreaker.ts`**

```typescript
export enum CircuitState {
  CLOSED = 'CLOSED',
  OPEN = 'OPEN',
  HALF_OPEN = 'HALF_OPEN'
}

export class CircuitBreaker {
  private state: CircuitState = CircuitState.CLOSED;
  private failureCount: number = 0;
  private successCount: number = 0;
  private lastFailureTime: number = 0;
  
  constructor(
    private failureThreshold: number = 5,
    private successThreshold: number = 2,
    private timeout: number = 60000 // 1 minute
  ) {}
  
  async execute<T>(
    fn: () => Promise<T>,
    fallback?: () => T
  ): Promise<T> {
    if (this.state === CircuitState.OPEN) {
      if (Date.now() - this.lastFailureTime > this.timeout) {
        this.state = CircuitState.HALF_OPEN;
        this.successCount = 0;
      } else if (fallback) {
        return fallback();
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }
    
    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess() {
    this.failureCount = 0;
    
    if (this.state === CircuitState.HALF_OPEN) {
      this.successCount++;
      if (this.successCount >= this.successThreshold) {
        this.state = CircuitState.CLOSED;
        this.successCount = 0;
      }
    }
  }
  
  private onFailure() {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.failureCount >= this.failureThreshold) {
      this.state = CircuitState.OPEN;
    }
  }
  
  getState() {
    return this.state;
  }
}

// Usage
const mongoBreaker = new CircuitBreaker(5, 2, 60000);

async function getUser(id: string) {
  return mongoBreaker.execute(
    () => User.findById(id),
    () => ({ id, name: 'Cached User' }) // Fallback
  );
}
```

### Krok 4: Retry with Exponential Backoff

**Plik: `backend/src/utils/retry.ts`**

```typescript
export async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  options = {
    maxRetries: 3,
    initialDelay: 100,
    maxDelay: 10000,
    backoffMultiplier: 2,
  }
): Promise<T> {
  let lastError;
  let delay = options.initialDelay;
  
  for (let attempt = 0; attempt <= options.maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;
      
      if (attempt < options.maxRetries) {
        console.log(`Retry attempt ${attempt + 1}, waiting ${delay}ms`);
        await new Promise(resolve => setTimeout(resolve, delay));
        
        delay = Math.min(
          delay * options.backoffMultiplier,
          options.maxDelay
        );
      }
    }
  }
  
  throw lastError;
}

// Usage with circuit breaker
async function fetchUserData(userId: string) {
  return retryWithBackoff(
    () => mongoBreaker.execute(
      () => User.findById(userId)
    ),
    { maxRetries: 3, initialDelay: 100 }
  );
}
```

### Krok 5: Rate Limiting

**Plik: `backend/src/middleware/rateLimit.ts`**

```typescript
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';
import redis from 'redis';

const redisClient = redis.createClient({
  url: process.env.REDIS_URL
});

export const apiLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'rl:', // Rate limit prefix
  }),
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Requests per window
  message: 'Too many requests',
  standardHeaders: true,
  legacyHeaders: false,
});

export const authLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'auth-rl:',
  }),
  windowMs: 60 * 1000, // 1 minute
  max: 5, // 5 attempts per minute
  skipSuccessfulRequests: true,
});

export const stripeWebhookLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'webhook-rl:',
  }),
  windowMs: 1000, // 1 second
  max: 100,
  skip: (req) => req.headers['stripe-signature'], // Skip rate limit for valid webhooks
});

// Apply globally
app.use('/api/', apiLimiter);
app.post('/api/auth/login', authLimiter, loginController.handle);
app.post('/webhooks/stripe', stripeWebhookLimiter, webhookController.handle);
```

### Krok 6: Request Timeout

**Plik: `backend/src/middleware/timeout.ts`**

```typescript
export function requestTimeout(timeoutMs: number = 30000) {
  return (req, res, next) => {
    const id = setTimeout(() => {
      res.status(408).json({
        error: 'Request timeout',
        timeout: timeoutMs
      });
    }, timeoutMs);
    
    res.on('finish', () => clearTimeout(id));
    res.on('close', () => clearTimeout(id));
    
    next();
  };
}

app.use(requestTimeout(30000)); // 30 second timeout
```

### Krok 7: Bulkhead Pattern

**Plik: `backend/src/utils/bulkhead.ts`**

```typescript
import pLimit from 'p-limit';

export class Bulkhead {
  private readonly limits: Map<string, any> = new Map();
  
  getLimit(name: string, concurrency: number = 10) {
    if (!this.limits.has(name)) {
      this.limits.set(name, pLimit(concurrency));
    }
    return this.limits.get(name);
  }
  
  async execute<T>(
    name: string,
    fn: () => Promise<T>,
    concurrency: number = 10
  ): Promise<T> {
    const limit = this.getLimit(name, concurrency);
    return limit(() => fn());
  }
}

// Usage
const bulkhead = new Bulkhead();

// Limit MongoDB operations to 10 concurrent
async function queryUsers() {
  return bulkhead.execute('mongodb', 
    () => User.find({}),
    10
  );
}

// Limit API calls to 5 concurrent
async function callExternalAPI() {
  return bulkhead.execute('external-api',
    () => fetch('https://api.example.com'),
    5
  );
}
```

### Krok 8: Security Hardening

**Plik: `backend/src/middleware/security.ts`**

```typescript
import helmet from 'helmet';
import cors from 'cors';
import mongoSanitize from 'express-mongo-sanitize';
import hpp from 'hpp';

export function setupSecurity(app) {
  // Helmet - Set various HTTP headers
  app.use(helmet());
  
  // CORS
  app.use(cors({
    origin: process.env.ALLOWED_ORIGINS?.split(',') || ['https://example.com'],
    credentials: true,
  }));
  
  // MongoDB injection prevention
  app.use(mongoSanitize());
  
  // Parameter pollution prevention
  app.use(hpp());
  
  // HTTPS redirect
  app.use((req, res, next) => {
    if (process.env.NODE_ENV === 'production' && req.header('x-forwarded-proto') !== 'https') {
      res.redirect(`https://${req.header('host')}${req.url}`);
    } else {
      next();
    }
  });
}
```

### Krok 9: Load Testing & Chaos Engineering

**Plik: `tests/chaos.k6.js`**

```javascript
import http from 'k6/http';
import { check, sleep, fail } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 100 },  // Ramp up
    { duration: '3m', target: 100 },  // Steady
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.05'],
  },
};

export default function () {
  // Simulate various failures
  const failures = Math.random();
  
  let res;
  if (failures < 0.1) {
    // 10% timeout
    res = http.get('https://api.example.com/api/analytics/metrics', {
      timeout: '100ms',
    });
  } else if (failures < 0.2) {
    // 10% invalid auth
    res = http.get('https://api.example.com/api/analytics/metrics', {
      headers: { 'Authorization': 'Bearer invalid' },
    });
  } else {
    // 80% normal
    res = http.get('https://api.example.com/api/analytics/metrics');
  }
  
  check(res, {
    'status is 2xx': (r) => r.status >= 200 && r.status < 300,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  
  sleep(1);
}
```

### Krok 10: Deployment Strategy

```bash
# Blue-Green Deployment
# Current: "blue" (stable)
# New: "green" (testing)

# 1. Deploy to green
kubectl set image deployment/saas-backend-green \
  backend=saas-backend:2.0 -n saas-prod

# 2. Wait for health
kubectl rollout status deployment/saas-backend-green -n saas-prod

# 3. Switch traffic
kubectl patch service saas-backend -p \
  '{"spec":{"selector":{"version":"green"}}}' -n saas-prod

# 4. If issues, rollback
kubectl patch service saas-backend -p \
  '{"spec":{"selector":{"version":"blue"}}}' -n saas-prod
```

## 6. KOD DO SKOPIOWANIA

- Wszystko z kroków 1-10 powyżej

## 7. ĆWICZENIA PRAKTYCZNE

1. Configure HPA
2. Test autoscaling
3. Implement circuit breaker
4. Add retry logic
5. Setup rate limiting
6. Chaos engineering test
7. Blue-green deployment

## 8. CZĘSTE BŁĘDY

- ❌ Brak HPA limits
- ❌ Too aggressive scaling
- ❌ Circuit breaker too strict
- ❌ No rate limiting
- ❌ Brak fallback strategy

## 9. PODSUMOWANIE

✅ Horizontal Pod Autoscaling  
✅ Vertical Pod Autoscaling  
✅ Circuit breaker pattern  
✅ Retry logic  
✅ Rate limiting  
✅ Security hardening  
✅ Resilient & scalable  

## 10. NASTĘPNA LEKCJA

**Dzień 6-7: Documentation & Celebration**
- Project documentation
- API docs (Swagger)
- Runbooks
- Team handoff
- GO-LIVE & CELEBRATION!

---

**Godzina**: 130 minut  
**Typ**: Resilience & Scale