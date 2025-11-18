# TYDZIEŃ 20 - DZIEŃ 1-2: Performance Tuning & Optimization

## 1. CEL LEKCJI

Po ukończeniu będziesz umieć:
- Profilować aplikację (metrics, logs)
- Optymalizować database queries
- Tuning Node.js performance
- Frontend code splitting & lazy loading
- Caching strategies optimization
- Bottleneck identification

## 2. CZAS POTRZEBNY

**110 minut** (30 min analysis, 50 min optimization, 30 min validation)

## 3. WYMAGANE NARZĘDZIA

- Node.js profiler ✅
- Chrome DevTools ✅
- Grafana dashboards ✅
- Load testing tool (k6/wrk) ✅
- Database profiler ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Performance Pyramid

```
    Response Time (User-facing)
         ↑
    ┌────────────┐
    │   Frontend │ < 2s
    └────────────┘
         ↑
    ┌────────────┐
    │   API      │ < 200ms
    └────────────┘
         ↑
    ┌────────────┐
    │ Database   │ < 50ms
    └────────────┘
         ↑
    ┌────────────┐
    │   Cache    │ < 1ms
    └────────────┘
```

### 4.2 Performance Metrics

```
Core Web Vitals:
- Largest Contentful Paint (LCP): < 2.5s
- First Input Delay (FID): < 100ms
- Cumulative Layout Shift (CLS): < 0.1

Backend:
- API Response: < 200ms (p95)
- Database Query: < 50ms (p95)
- Error Rate: < 0.1%
- Uptime: 99.99%
```

## 5. KROK PO KROKU

### Krok 1: Node.js Profiling

**Plik: `backend/src/profiler.ts`**

```typescript
import { performance } from 'perf_hooks';
import v8 from 'v8';

export class Profiler {
  private marks: Map<string, number> = new Map();
  
  // CPU Profiling
  startCPUProfile(filename: string) {
    const profiler = v8.createCpuProfile('main');
    v8.writeCpuProfile('./', profiler);
    console.log(`CPU profile written to ${filename}`);
  }
  
  // Memory Profiling
  startMemoryProfile() {
    const snapshot = v8.writeHeapSnapshot();
    console.log(`Heap snapshot written to ${snapshot}`);
  }
  
  // Request timing
  mark(label: string) {
    this.marks.set(label, performance.now());
  }
  
  measure(label: string, startMark: string, endMark: string) {
    const start = this.marks.get(startMark);
    const end = this.marks.get(endMark);
    
    if (start && end) {
      const duration = end - start;
      console.log(`${label}: ${duration.toFixed(2)}ms`);
      return duration;
    }
  }
}

// Middleware for request timing
export function timingMiddleware(req, res, next) {
  const profiler = new Profiler();
  profiler.mark('request-start');
  
  res.on('finish', () => {
    profiler.mark('request-end');
    profiler.measure('Request Duration', 'request-start', 'request-end');
  });
  
  next();
}
```

**Użycie:**
```bash
# Start profiler
node --prof backend/dist/server.js

# Process profile
node --prof-process isolate-*.log > profile.txt

# Analyze
cat profile.txt | grep -A 10 "ticks"
```

### Krok 2: Database Query Optimization

**Plik: `backend/src/services/analytics.service.ts`**

```typescript
export class AnalyticsService {
  // ❌ BAD: N+1 queries
  async getMetricsBad(teamId: string) {
    const events = await Event.find({ teamId });
    
    // This queries DB for EACH event!
    return events.map(async (event) => {
      const user = await User.findById(event.userId);
      return { ...event, user };
    });
  }
  
  // ✅ GOOD: Optimized with indexes & aggregation
  async getMetricsGood(teamId: string) {
    // Use aggregation pipeline
    const metrics = await Event.aggregate([
      {
        $match: { teamId: new ObjectId(teamId) }
      },
      {
        $group: {
          _id: '$event',
          count: { $sum: 1 },
          avgDuration: { $avg: '$metrics.duration' }
        }
      },
      {
        $sort: { count: -1 }
      }
    ]);
    
    return metrics;
  }
  
  // Add indexes
  static setupIndexes() {
    Event.collection.createIndex({ teamId: 1, timestamp: -1 });
    Event.collection.createIndex({ event: 1 });
    User.collection.createIndex({ email: 1 });
  }
}
```

### Krok 3: Caching Optimization

**Plik: `backend/src/middleware/cache.ts`**

```typescript
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

export function cacheMiddleware(
  key: string,
  ttl: number = 3600
) {
  return async (req, res, next) => {
    const cacheKey = `${key}:${JSON.stringify(req.query)}`;
    
    try {
      // Try cache first
      const cached = await redis.get(cacheKey);
      if (cached) {
        console.log(`Cache hit: ${cacheKey}`);
        return res.json(JSON.parse(cached));
      }
    } catch (err) {
      console.error('Cache error:', err);
    }
    
    // Original res.json
    const originalJson = res.json.bind(res);
    res.json = function(data) {
      // Cache successful responses
      if (res.statusCode === 200) {
        redis.setex(cacheKey, ttl, JSON.stringify(data))
          .catch(err => console.error('Cache set error:', err));
      }
      return originalJson(data);
    };
    
    next();
  };
}

// Apply to routes
app.get('/api/analytics/metrics', 
  cacheMiddleware('metrics', 300), // 5 min cache
  analyticsController.getMetrics
);
```

### Krok 4: Node.js Tuning

**Plik: `backend/src/config/performance.ts`**

```typescript
export const performanceConfig = {
  // Connection pool size
  mongodb: {
    maxPoolSize: 10,
    minPoolSize: 2,
  },
  
  // Redis client
  redis: {
    retryStrategy: (times: number) => {
      return Math.min(times * 50, 2000);
    },
    enableReadyCheck: false,
    maxRetriesPerRequest: null,
  },
  
  // Express settings
  express: {
    // Compression
    compressionLevel: 6,
    
    // Body parser limits
    bodyLimit: '100kb',
    
    // Trust proxy
    trustProxy: 1,
  },
  
  // Cluster mode (use all CPU cores)
  cluster: {
    enabled: process.env.CLUSTER_MODE === 'true',
    workers: require('os').cpus().length,
  },
};

// Enable clustering
if (performanceConfig.cluster.enabled) {
  import cluster from 'cluster';
  
  if (cluster.isMaster) {
    for (let i = 0; i < performanceConfig.cluster.workers; i++) {
      cluster.fork();
    }
    
    cluster.on('exit', (worker) => {
      console.log(`Worker ${worker.process.pid} died`);
      cluster.fork(); // Restart
    });
  } else {
    // Worker process
    startServer();
  }
} else {
  startServer();
}
```

### Krok 5: Frontend Optimization

**Plik: `frontend/vite.config.ts`**

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      open: true,
      gzipSize: true,
    }),
  ],
  
  build: {
    // Code splitting
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom'],
          'ui-vendor': ['@tanstack/react-query', 'zustand'],
          'charts': ['recharts'],
        },
      },
    },
    
    // Minification
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
      },
    },
    
    // Chunk size warnings
    chunkSizeWarningLimit: 500,
  },
  
  // Server optimization
  server: {
    middlewareMode: false,
    hmr: {
      host: 'localhost',
      port: 5173,
    },
  },
});
```

### Krok 6: Lazy Loading

**Plik: `frontend/src/App.tsx`**

```typescript
import { lazy, Suspense } from 'react';

// Lazy load components
const Dashboard = lazy(() => import('./pages/DashboardPage'));
const Analytics = lazy(() => import('./pages/AnalyticsPage'));
const Reports = lazy(() => import('./pages/ReportsPage'));

// Loading component
function PageLoader() {
  return <div>Loading...</div>;
}

export function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<PageLoader />}>
        <Routes>
          <Route path="/dashboard" element={<Dashboard />} />
          <Route path="/analytics" element={<Analytics />} />
          <Route path="/reports" element={<Reports />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

### Krok 7: Load Testing

**Plik: `tests/load.k6.js`**

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 }, // Ramp-up
    { duration: '5m', target: 100 }, // Stay at 100
    { duration: '2m', target: 0 },   // Ramp-down
  ],
  thresholds: {
    http_req_duration: ['p(95)<200', 'p(99)<500'],
    http_req_failed: ['rate<0.1'],
  },
};

export default function () {
  // Test API
  const res = http.get('https://api.example.com/api/analytics/metrics');
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'duration < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}
```

**Uruchomienie:**
```bash
k6 run tests/load.k6.js
```

### Krok 8: Monitoring Performance

**Plik: `backend/src/metrics/performance.ts`**

```typescript
import prometheus from 'prom-client';

export class PerformanceMetrics {
  private httpDuration: prometheus.Histogram;
  private dbQueryDuration: prometheus.Histogram;
  private cacheHits: prometheus.Counter;
  private cacheMisses: prometheus.Counter;
  
  constructor() {
    this.httpDuration = new prometheus.Histogram({
      name: 'http_request_duration_ms',
      help: 'Duration of HTTP requests in ms',
      labelNames: ['method', 'route', 'status'],
      buckets: [10, 50, 100, 200, 500, 1000, 2000, 5000],
    });
    
    this.dbQueryDuration = new prometheus.Histogram({
      name: 'db_query_duration_ms',
      help: 'Duration of DB queries',
      labelNames: ['operation', 'collection'],
      buckets: [1, 5, 10, 50, 100, 500],
    });
    
    this.cacheHits = new prometheus.Counter({
      name: 'cache_hits_total',
      help: 'Total cache hits',
      labelNames: ['cache_type'],
    });
    
    this.cacheMisses = new prometheus.Counter({
      name: 'cache_misses_total',
      help: 'Total cache misses',
      labelNames: ['cache_type'],
    });
  }
  
  recordHttpRequest(duration: number, method: string, route: string, status: number) {
    this.httpDuration.labels(method, route, status).observe(duration);
  }
  
  recordDbQuery(duration: number, operation: string, collection: string) {
    this.dbQueryDuration.labels(operation, collection).observe(duration);
  }
  
  recordCacheHit(type: string) {
    this.cacheHits.labels(type).inc();
  }
  
  recordCacheMiss(type: string) {
    this.cacheMisses.labels(type).inc();
  }
}

export const metrics = new PerformanceMetrics();
```

### Krok 9: Benchmarking

```bash
# Node.js benchmark
node --expose-gc node_modules/.bin/clinic doctor -- node dist/server.js

# Database queries
mongostat -u admin -p password -n 10

# Redis performance
redis-benchmark -h localhost -p 6379

# HTTP benchmarking
ab -n 10000 -c 100 https://api.example.com/health

# Frontend lighthouse
lighthouse https://example.com --view
```

### Krok 10: Performance Dashboard

**Grafana Dashboard JSON snippet:**

```json
{
  "dashboard": {
    "title": "Performance Metrics",
    "panels": [
      {
        "title": "API Response Time (p95)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, http_request_duration_ms)"
          }
        ]
      },
      {
        "title": "Cache Hit Ratio",
        "targets": [
          {
            "expr": "cache_hits_total / (cache_hits_total + cache_misses_total)"
          }
        ]
      },
      {
        "title": "Database Query Time (p95)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, db_query_duration_ms)"
          }
        ]
      }
    ]
  }
}
```

## 6. KOD DO SKOPIOWANIA

- Wszystko z kroków 1-10 powyżej

## 7. ĆWICZENIA PRAKTYCZNE

1. Profile Node.js application
2. Identify bottlenecks
3. Optimize database queries
4. Implement caching
5. Load test (k6)
6. Measure improvements
7. Create dashboard

## 8. CZĘSTE BŁĘDY

- ❌ Brak profiling przed optimization
- ❌ Over-caching (stale data)
- ❌ No load testing
- ❌ Premature optimization
- ❌ Brak monitoring

## 9. PODSUMOWANIE

✅ Node.js profiling  
✅ Query optimization  
✅ Caching strategy  
✅ Frontend code splitting  
✅ Load testing  
✅ Performance monitoring  
✅ 2x-10x faster! 🚀  

## 10. NASTĘPNA LEKCJA

**Dzień 3-4: Auto-Scaling & Resilience**
- Horizontal Pod Autoscaler
- Vertical scaling
- Circuit breakers
- Retry logic

---

**Godzina**: 110 minut  
**Typ**: Performance Engineering  
**Impact**: 2-10x performance improvement