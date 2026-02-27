# Monitoring & Logging

## Overview

Unified observability stack for all 4 services using **Loki + Prometheus + Jaeger + Grafana**.

```
┌─────────────────────────────────────────────────────┐
│  Each Service (NestJS)                              │
│                                                     │
│  1. Structured Logging (Pino)  → stdout → Loki      │
│  2. Metrics (Prometheus)       → /metrics → Prom     │
│  3. Distributed Tracing (OTel) → Collector → Jaeger  │
└─────────────────────────────────────────────────────┘
```

---

## Stack

| Component | Purpose | Resource |
|-----------|---------|----------|
| **Pino** (nestjs-pino) | Structured JSON logs → stdout | Per service |
| **Promtail** | Collects stdout logs → sends to Loki | DaemonSet |
| **Loki** | Log aggregation & search | 256MB RAM |
| **Prometheus** | Metrics collection (scrapes /metrics) | 512MB RAM |
| **Jaeger** | Distributed tracing UI | 256MB RAM |
| **OpenTelemetry SDK** | Auto-instrument HTTP/DB in NestJS | Per service |
| **OTel Collector** | Receives traces → forwards to Jaeger | 128MB RAM |
| **Grafana** | Unified UI for logs + metrics + traces | 128MB RAM |

### Resource Estimate

| Component | RAM | CPU | Storage |
|-----------|-----|-----|---------|
| Prometheus | 512MB | 0.5 core | 10GB |
| Loki | 256MB | 0.2 core | 10GB |
| Jaeger | 256MB | 0.2 core | 5GB |
| Grafana | 128MB | 0.1 core | 1GB |
| OTel Collector | 128MB | 0.1 core | - |
| **Total** | **~1.3GB** | **~1.1 core** | **~26GB** |

### Why This Stack

- **Single UI** (Grafana) for logs + metrics + traces
- **Low resource** - Loki uses ~200MB RAM vs ELK's 2GB+
- **K8s-native** - Prometheus auto-discovers pods, Promtail runs as DaemonSet
- **OpenTelemetry** - one SDK in NestJS sends to all 3 backends

---

## Architecture

```
Client → API Gateway → Commerce Service → Catalog Service (HTTP)
              │                │                  │
              ▼                ▼                  ▼
         [OTel SDK]       [OTel SDK]         [OTel SDK]
              │                │                  │
              └────────────────┼──────────────────┘
                               ▼
                      OTel Collector
                     ┌─────┼─────┐
                     ▼     ▼     ▼
                  Loki  Prom  Jaeger
                     └─────┼─────┘
                           ▼
                        Grafana
```

---

## NestJS Dependencies (per service)

```bash
npm install nestjs-pino pino-http pino-pretty @opentelemetry/sdk-node @opentelemetry/auto-instrumentations-node @opentelemetry/exporter-prometheus @opentelemetry/exporter-trace-otlp-http prom-client
```

---

## Per-Service Detail

### 1. API Gateway (Port 3000)

The **most critical** service to monitor - sees every request.

#### Logging

| Log Point | Level | Data |
|-----------|-------|------|
| Incoming HTTP request | `info` | method, path, IP, user-agent |
| JWT validation result | `warn` on failure | userId, token expiry, reason |
| Rate limit triggered | `warn` | IP, endpoint, current count |
| Proxy to downstream service | `debug` | target service, endpoint, latency |
| Response sent | `info` | statusCode, latency, userId |
| Downstream service timeout | `error` | service name, endpoint, timeout duration |

```json
{
  "level": "info",
  "time": 1707600000000,
  "service": "api-gateway",
  "traceId": "abc123",
  "method": "POST",
  "path": "/orders",
  "userId": "user-uuid",
  "statusCode": 201,
  "latencyMs": 45,
  "downstream": "commerce-service",
  "endpoint": "POST /orders"
}
```

#### Metrics

| Metric Name | Type | What it Tracks |
|-------------|------|----------------|
| `http_requests_total` | Counter | Total requests by method, path, status |
| `http_request_duration_seconds` | Histogram | Response time distribution (p50, p95, p99) |
| `http_proxy_duration_seconds` | Histogram | Time spent calling downstream services |
| `http_proxy_errors_total` | Counter | Failed calls to catalog/commerce service |
| `rate_limit_hits_total` | Counter | Rate limit rejections by endpoint |
| `auth_failures_total` | Counter | JWT validation failures |
| `active_connections` | Gauge | Current open HTTP connections |

#### Tracing

```
Client Request (span 1)
  └─ JWT Validation (span 2)
  └─ Rate Limit Check - Redis (span 3)
  └─ HTTP Call to Commerce Service (span 4)
       └─ ... (commerce service continues the trace)
```

#### Alerts

| Alert | Condition | Severity |
|-------|-----------|----------|
| High error rate | >5% requests return 5xx in 5min | Critical |
| High latency | p95 > 500ms for 5min | Warning |
| Downstream unreachable | HTTP proxy errors > 10 in 1min | Critical |
| Rate limit spike | Rate limit hits > 100/min | Warning |

---

### 2. Catalog Service (HTTP Port 3001)

**Read-heavy** service - focus on query performance and cache hit rates.

#### Logging

| Log Point | Level | Data |
|-----------|-------|------|
| HTTP request received | `info` | endpoint, payload size |
| Database query executed | `debug` | query type, table, latency, row count |
| Redis cache hit/miss | `debug` | key, hit/miss, TTL remaining |
| Stock reservation | `info` | productId, quantity, orderId |
| Low stock threshold | `warn` | productId, current stock, threshold |
| RabbitMQ event received | `info` | event name, payload |
| RabbitMQ event emitted | `info` | event name, payload |
| Query slow (>100ms) | `warn` | full query, params, latency |

```json
{
  "level": "info",
  "time": 1707600000000,
  "service": "catalog-service",
  "traceId": "abc123",
  "endpoint": "GET /products",
  "queryStrategy": "individual+merge",
  "queries": 3,
  "totalLatencyMs": 15,
  "resultCount": 20,
  "cacheHit": false
}
```

#### Metrics

| Metric Name | Type | What it Tracks |
|-------------|------|----------------|
| `http_requests_total` | Counter | Requests by endpoint |
| `http_request_duration_seconds` | Histogram | Processing time per endpoint |
| `db_query_duration_seconds` | Histogram | Query latency by type (findAll, findOne) |
| `db_query_count_total` | Counter | Total queries by table |
| `redis_cache_hits_total` | Counter | Cache hits |
| `redis_cache_misses_total` | Counter | Cache misses |
| `redis_cache_hit_ratio` | Gauge | hit / (hit + miss) percentage |
| `inventory_stock_level` | Gauge | Current stock per product (top 100) |
| `inventory_reservations_total` | Counter | Stock reservations by status |
| `rabbitmq_events_consumed_total` | Counter | Events consumed by type |
| `rabbitmq_events_emitted_total` | Counter | Events emitted by type |

#### Tracing

```
HTTP Request: GET /products (span 1, continues from gateway)
  └─ Redis Cache Check (span 2)              // 1ms
  └─ DB Query 1: products + JOIN (span 3)    // 8ms
  └─ DB Query 2: product_images (span 4)     // 3ms  ← parallel
  └─ DB Query 3: reviews (span 5)            // 4ms  ← parallel
  └─ Application Merge (span 6)              // <1ms
```

#### Alerts

| Alert | Condition | Severity |
|-------|-----------|----------|
| Cache hit ratio drop | < 80% for 10min | Warning |
| Slow queries | p95 query time > 100ms | Warning |
| Low stock | stockQuantity < threshold | Info (→ notification-service) |
| DB connection pool exhausted | available connections = 0 | Critical |

---

### 3. Commerce Service (HTTP Port 3002)

**Most complex** - handles transactions, payments, multiple entities.

#### Logging

| Log Point | Level | Data |
|-----------|-------|------|
| User registration | `info` | email (masked), userId |
| Login attempt | `info`/`warn` | email, success/failure, IP |
| Cart modification | `info` | userId, action, productId, quantity |
| Order created | `info` | orderId, orderNumber, userId, totalAmount, itemCount |
| Order status changed | `info` | orderId, fromStatus, toStatus |
| Payment intent created | `info` | orderId, amount, currency |
| Stripe webhook received | `info` | eventType, paymentIntentId |
| Payment completed | `info` | orderId, paymentId, amount |
| Payment failed | `error` | orderId, error, stripeError |
| Transaction rollback | `error` | operation, reason, affected entities |
| Checkout flow | `info` | userId, cartItems, totalAmount, latency |
| HTTP call to catalog | `debug` | endpoint, latency |
| RabbitMQ event emitted | `info` | event name, payload |

```json
{
  "level": "info",
  "service": "commerce-service",
  "traceId": "abc123",
  "operation": "checkout",
  "userId": "user-uuid",
  "orderId": "order-uuid",
  "orderNumber": "ORD-20260211-001",
  "itemCount": 3,
  "totalAmount": 299.97,
  "currency": "USD",
  "steps": {
    "cartValidation": "12ms",
    "stockReservation": "8ms",
    "orderCreation": "5ms",
    "paymentIntent": "120ms",
    "total": "145ms"
  }
}
```

#### Metrics

| Metric Name | Type | What it Tracks |
|-------------|------|----------------|
| **Users** | | |
| `user_registrations_total` | Counter | New registrations |
| `user_login_total` | Counter | Logins by success/failure |
| **Cart** | | |
| `cart_operations_total` | Counter | add/update/remove/clear by type |
| `cart_items_count` | Histogram | Items per cart at checkout |
| `cart_value_amount` | Histogram | Cart value distribution |
| **Orders** | | |
| `orders_created_total` | Counter | Orders by status |
| `order_status_transitions_total` | Counter | from_status → to_status |
| `order_amount_total` | Histogram | Order value distribution |
| `checkout_duration_seconds` | Histogram | Full checkout flow time |
| `checkout_failures_total` | Counter | Failed checkouts by reason |
| **Payments** | | |
| `payment_intents_total` | Counter | By status (completed/failed) |
| `payment_amount_total` | Counter | Total revenue processed |
| `stripe_webhook_total` | Counter | Webhooks by event type |
| `stripe_api_duration_seconds` | Histogram | Stripe API call latency |
| `refunds_total` | Counter | Refund count and amount |
| **Infrastructure** | | |
| `db_transaction_duration_seconds` | Histogram | Transaction time |
| `db_transaction_rollbacks_total` | Counter | Rollback count |
| `http_outbound_duration_seconds` | Histogram | Calls to catalog-service |
| `rabbitmq_events_emitted_total` | Counter | By event type |

#### Tracing

```
HTTP: POST /orders (checkout) ─ total: 145ms
  └─ Validate Cart (span 2)                     // 2ms
  └─ HTTP → GET /inventory/check (span 3)        // 8ms
  └─ DB Transaction Start (span 4)
       └─ Create Order (span 5)                  // 3ms
       └─ Create OrderItems (span 6)             // 2ms
       └─ Create Payment record (span 7)         // 2ms
       └─ Clear Cart (span 8)                    // 1ms
       └─ DB Transaction Commit (span 9)         // 2ms
  └─ Stripe: Create PaymentIntent (span 10)      // 120ms ← external
  └─ RabbitMQ: Emit order.created (span 11)      // 1ms
```

#### Alerts

| Alert | Condition | Severity |
|-------|-----------|----------|
| Checkout failure spike | >10% failures in 5min | Critical |
| Payment failures | >3 consecutive failures | Critical |
| Stripe API slow | p95 > 2s | Warning |
| Transaction rollbacks | >5 in 5min | Critical |
| Login brute force | >20 failed logins same IP in 5min | Critical |
| Order stuck in PENDING | Order pending > 30min | Warning |

---

### 4. Notification Service (HTTP Port 3003)

**Event-driven only** - focus on delivery success/failure rates.

#### Logging

| Log Point | Level | Data |
|-----------|-------|------|
| Event consumed from RabbitMQ | `info` | event type, payload |
| Template rendered | `debug` | templateId, variables |
| Email sent | `info` | type, recipient (masked), subject |
| Email failed | `error` | type, recipient, SMTP error, attempt number |
| Retry scheduled | `warn` | notificationId, attempt, nextRetryAt |
| Max retries exceeded | `error` | notificationId, totalAttempts |
| Event processing latency | `info` | event → notification sent duration |

```json
{
  "level": "info",
  "service": "notification-service",
  "traceId": "abc123",
  "event": "commerce.order.created",
  "notificationType": "ORDER_CONFIRMATION",
  "channel": "EMAIL",
  "recipient": "t***@test.com",
  "templateId": "order-confirmation.hbs",
  "status": "SENT",
  "smtpLatencyMs": 230,
  "totalProcessingMs": 245
}
```

#### Metrics

| Metric Name | Type | What it Tracks |
|-------------|------|----------------|
| `rabbitmq_events_consumed_total` | Counter | Events by type |
| `notifications_sent_total` | Counter | By type, channel, status |
| `notifications_failed_total` | Counter | By type, error reason |
| `notification_delivery_duration_seconds` | Histogram | Event received → sent |
| `smtp_request_duration_seconds` | Histogram | SMTP send latency |
| `smtp_errors_total` | Counter | SMTP failures |
| `notification_retry_total` | Counter | Retry attempts |
| `rabbitmq_queue_lag` | Gauge | Messages pending in queue |
| `template_render_duration_seconds` | Histogram | Handlebars render time |

#### Tracing

```
RabbitMQ: commerce.order.created (continues trace from commerce-service)
  └─ Load User Info (span 2)           // 3ms
  └─ Render Template (span 3)          // 2ms
  └─ SMTP Send Email (span 4)          // 230ms ← external
  └─ Save to DB (span 5)               // 3ms
```

#### Alerts

| Alert | Condition | Severity |
|-------|-----------|----------|
| Email delivery failure | >10% failure rate in 10min | Critical |
| SMTP unreachable | Connection refused for 2min | Critical |
| Queue backlog | >100 pending messages | Warning |
| Event processing slow | p95 > 5s | Warning |

---

## Grafana Dashboards

| Dashboard | Panels | Source |
|-----------|--------|--------|
| **Gateway Overview** | Request rate, error rate, latency p50/p95/p99, downstream health | api-gateway |
| **Catalog Performance** | Query latency, cache hit ratio, stock levels, slow queries | catalog-service |
| **Commerce Business** | Checkouts/min, revenue, payment success rate, order funnel | commerce-service |
| **Notifications** | Delivery rate, failure rate, queue lag, SMTP latency | notification-service |
| **Infrastructure** | DB connections, Redis memory, RabbitMQ queue depth, CPU/RAM per pod | All |

---

## Kubernetes Deployment

```yaml
# k8s/monitoring/prometheus.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: ecommerce
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      containers:
        - name: prometheus
          image: prom/prometheus:v2.50.0
          ports:
            - containerPort: 9090
          volumeMounts:
            - name: config
              mountPath: /etc/prometheus
            - name: data
              mountPath: /prometheus
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
      volumes:
        - name: config
          configMap:
            name: prometheus-config
        - name: data
          persistentVolumeClaim:
            claimName: prometheus-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
  namespace: ecommerce
spec:
  ports:
    - port: 9090
      targetPort: 9090
  selector:
    app: prometheus
```

```yaml
# k8s/monitoring/loki.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loki
  namespace: ecommerce
spec:
  replicas: 1
  selector:
    matchLabels:
      app: loki
  template:
    metadata:
      labels:
        app: loki
    spec:
      containers:
        - name: loki
          image: grafana/loki:2.9.4
          ports:
            - containerPort: 3100
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "200m"
---
apiVersion: v1
kind: Service
metadata:
  name: loki
  namespace: ecommerce
spec:
  ports:
    - port: 3100
      targetPort: 3100
  selector:
    app: loki
```

```yaml
# k8s/monitoring/promtail-daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: promtail
  namespace: ecommerce
spec:
  selector:
    matchLabels:
      app: promtail
  template:
    metadata:
      labels:
        app: promtail
    spec:
      containers:
        - name: promtail
          image: grafana/promtail:2.9.4
          args:
            - -config.file=/etc/promtail/config.yml
          volumeMounts:
            - name: logs
              mountPath: /var/log/pods
              readOnly: true
            - name: config
              mountPath: /etc/promtail
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "100m"
      volumes:
        - name: logs
          hostPath:
            path: /var/log/pods
        - name: config
          configMap:
            name: promtail-config
```

```yaml
# k8s/monitoring/jaeger.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
  namespace: ecommerce
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jaeger
  template:
    metadata:
      labels:
        app: jaeger
    spec:
      containers:
        - name: jaeger
          image: jaegertracing/all-in-one:1.53
          ports:
            - containerPort: 16686  # UI
            - containerPort: 4318   # OTLP HTTP
          env:
            - name: COLLECTOR_OTLP_ENABLED
              value: "true"
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "200m"
---
apiVersion: v1
kind: Service
metadata:
  name: jaeger
  namespace: ecommerce
spec:
  ports:
    - name: ui
      port: 16686
      targetPort: 16686
    - name: otlp
      port: 4318
      targetPort: 4318
  selector:
    app: jaeger
```

```yaml
# k8s/monitoring/otel-collector.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-collector
  namespace: ecommerce
spec:
  replicas: 1
  selector:
    matchLabels:
      app: otel-collector
  template:
    metadata:
      labels:
        app: otel-collector
    spec:
      containers:
        - name: collector
          image: otel/opentelemetry-collector-contrib:0.93.0
          ports:
            - containerPort: 4317  # gRPC
            - containerPort: 4318  # HTTP
          volumeMounts:
            - name: config
              mountPath: /etc/otelcol
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "100m"
      volumes:
        - name: config
          configMap:
            name: otel-collector-config
---
apiVersion: v1
kind: Service
metadata:
  name: otel-collector
  namespace: ecommerce
spec:
  ports:
    - name: grpc
      port: 4317
      targetPort: 4317
    - name: http
      port: 4318
      targetPort: 4318
  selector:
    app: otel-collector
```

```yaml
# k8s/monitoring/grafana.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: ecommerce
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:10.3.0
          ports:
            - containerPort: 3000
          env:
            - name: GF_SECURITY_ADMIN_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: GRAFANA_PASSWORD
          volumeMounts:
            - name: data
              mountPath: /var/lib/grafana
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "100m"
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: grafana-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: grafana
  namespace: ecommerce
spec:
  ports:
    - port: 3000
      targetPort: 3000
  selector:
    app: grafana
```

---

## Environment Variables (per service)

```env
# Add to each service
OTEL_SERVICE_NAME=api-gateway          # or catalog-service, commerce-service, notification-service
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
OTEL_METRICS_EXPORTER=prometheus
LOG_LEVEL=info                         # debug in development
```

---

## Docker Compose (Development)

Add to `docker-compose.yml`:

```yaml
  # Monitoring
  prometheus:
    image: prom/prometheus:v2.50.0
    volumes:
      - ./docker/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"

  loki:
    image: grafana/loki:2.9.4
    ports:
      - "3100:3100"

  jaeger:
    image: jaegertracing/all-in-one:1.53
    environment:
      - COLLECTOR_OTLP_ENABLED=true
    ports:
      - "16686:16686"   # Jaeger UI
      - "4318:4318"     # OTLP HTTP

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.93.0
    volumes:
      - ./docker/otel/otel-collector-config.yaml:/etc/otelcol/config.yaml
    ports:
      - "4317:4317"
    depends_on:
      - jaeger
      - prometheus

  grafana:
    image: grafana/grafana:10.3.0
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - "3001:3000"    # 3001 to avoid conflict with api-gateway
    depends_on:
      - prometheus
      - loki

volumes:
  prometheus_data:
  grafana_data:
```

---

## Access URLs (Development)

| Tool | URL | Purpose |
|------|-----|---------|
| Grafana | http://localhost:3001 | Logs + Metrics + Traces dashboards |
| Prometheus | http://localhost:9090 | Raw metrics queries |
| Jaeger | http://localhost:16686 | Distributed trace viewer |
| RabbitMQ | http://localhost:15672 | Queue monitoring |
