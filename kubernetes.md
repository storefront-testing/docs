# Kubernetes Deployment

## Project Structure

```
k8s/
├── namespace.yaml
├── configmaps/
│   └── app-config.yaml
├── secrets/
│   └── app-secrets.yaml
├── infrastructure/
│   ├── postgres-statefulset.yaml
│   ├── redis-deployment.yaml
│   └── rabbitmq-statefulset.yaml
├── services/
│   ├── api-gateway/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── hpa.yaml
│   ├── catalog-service/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── hpa.yaml
│   ├── commerce-service/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── hpa.yaml
│   ├── notification-service/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── storefront-web/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── hpa.yaml
├── ingress/
│   └── ingress.yaml
└── kustomization.yaml
```

---

## Namespace

```yaml
# k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ecommerce
  labels:
    app: ecommerce
```

---

## ConfigMap

```yaml
# k8s/configmaps/app-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: ecommerce
data:
  NODE_ENV: "production"
  DATABASE_PORT: "5432"
  REDIS_PORT: "6379"
  RABBITMQ_PORT: "5672"
  POSTGRES_HOST: "postgres-service"
  REDIS_HOST: "redis-service"
  RABBITMQ_HOST: "rabbitmq-service"
  CATALOG_SERVICE_HOST: "catalog-service"
  CATALOG_SERVICE_PORT: "3001"
  COMMERCE_SERVICE_HOST: "commerce-service"
  COMMERCE_SERVICE_PORT: "3002"
  API_GATEWAY_HOST: "api-gateway"
  API_GATEWAY_PORT: "3000"
```

---

## Secrets

```yaml
# k8s/secrets/app-secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: ecommerce
type: Opaque
stringData:
  POSTGRES_USER: "postgres"
  POSTGRES_PASSWORD: "postgres-secure-password"
  REDIS_PASSWORD: "redis-secure-password"
  RABBITMQ_USER: "rabbitmq"
  RABBITMQ_PASSWORD: "rabbitmq-secure-password"
  JWT_SECRET: "your-super-secret-jwt-key"
  STRIPE_SECRET_KEY: "sk_live_your_stripe_key"
  STRIPE_WEBHOOK_SECRET: "whsec_your_webhook_secret"
  STRIPE_PUBLISHABLE_KEY: "pk_live_your_publishable_key"
  SMTP_USER: "smtp-user"
  SMTP_PASSWORD: "smtp-password"
```

---

## Infrastructure

### PostgreSQL StatefulSet

```yaml
# k8s/infrastructure/postgres-statefulset.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
  namespace: ecommerce
spec:
  ports:
    - port: 5432
      targetPort: 5432
  clusterIP: None
  selector:
    app: postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: ecommerce
spec:
  serviceName: postgres-service
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_PASSWORD
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
            - name: init-scripts
              mountPath: /docker-entrypoint-initdb.d
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 5
            periodSeconds: 5
      volumes:
        - name: init-scripts
          configMap:
            name: postgres-init
  volumeClaimTemplates:
    - metadata:
        name: postgres-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-init
  namespace: ecommerce
data:
  01-create-databases.sql: |
    CREATE DATABASE catalog_db;
    CREATE DATABASE commerce_db;
    CREATE DATABASE notification_db;
```

### Redis Deployment

```yaml
# k8s/infrastructure/redis-deployment.yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-service
  namespace: ecommerce
spec:
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: ecommerce
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
          command:
            - redis-server
            - --requirepass
            - $(REDIS_PASSWORD)
          env:
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: REDIS_PASSWORD
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "200m"
```

### RabbitMQ StatefulSet

```yaml
# k8s/infrastructure/rabbitmq-statefulset.yaml
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq-service
  namespace: ecommerce
spec:
  ports:
    - name: amqp
      port: 5672
      targetPort: 5672
    - name: management
      port: 15672
      targetPort: 15672
  selector:
    app: rabbitmq
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: rabbitmq
  namespace: ecommerce
spec:
  serviceName: rabbitmq-service
  replicas: 1
  selector:
    matchLabels:
      app: rabbitmq
  template:
    metadata:
      labels:
        app: rabbitmq
    spec:
      containers:
        - name: rabbitmq
          image: rabbitmq:3.12-management-alpine
          ports:
            - containerPort: 5672
            - containerPort: 15672
          env:
            - name: RABBITMQ_DEFAULT_USER
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: RABBITMQ_USER
            - name: RABBITMQ_DEFAULT_PASS
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: RABBITMQ_PASSWORD
          volumeMounts:
            - name: rabbitmq-data
              mountPath: /var/lib/rabbitmq
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
  volumeClaimTemplates:
    - metadata:
        name: rabbitmq-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
```

---

## Microservices Deployments

### API Gateway

```yaml
# k8s/services/api-gateway/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: ecommerce
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
        - name: api-gateway
          image: your-registry/api-gateway:latest
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: JWT_SECRET
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: REDIS_PASSWORD
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "200m"
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
  namespace: ecommerce
spec:
  type: ClusterIP
  ports:
    - port: 3000
      targetPort: 3000
  selector:
    app: api-gateway
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-gateway-hpa
  namespace: ecommerce
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-gateway
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Catalog Service

```yaml
# k8s/services/catalog-service/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog-service
  namespace: ecommerce
spec:
  replicas: 2
  selector:
    matchLabels:
      app: catalog-service
  template:
    metadata:
      labels:
        app: catalog-service
    spec:
      containers:
        - name: catalog-service
          image: your-registry/catalog-service:latest
          ports:
            - containerPort: 3001
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: TCP_PORT
              value: "3001"
            - name: DATABASE_NAME
              value: "catalog_db"
            - name: DATABASE_USER
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_USER
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_PASSWORD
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
  name: catalog-service
  namespace: ecommerce
spec:
  ports:
    - port: 3001
      targetPort: 3001
  selector:
    app: catalog-service
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: catalog-service-hpa
  namespace: ecommerce
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: catalog-service
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Commerce Service

```yaml
# k8s/services/commerce-service/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: commerce-service
  namespace: ecommerce
spec:
  replicas: 2
  selector:
    matchLabels:
      app: commerce-service
  template:
    metadata:
      labels:
        app: commerce-service
    spec:
      containers:
        - name: commerce-service
          image: your-registry/commerce-service:latest
          ports:
            - containerPort: 3002
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: TCP_PORT
              value: "3002"
            - name: DATABASE_NAME
              value: "commerce_db"
            - name: DATABASE_USER
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_USER
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_PASSWORD
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: REDIS_PASSWORD
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: JWT_SECRET
            - name: STRIPE_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: STRIPE_SECRET_KEY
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
  name: commerce-service
  namespace: ecommerce
spec:
  ports:
    - port: 3002
      targetPort: 3002
  selector:
    app: commerce-service
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: commerce-service-hpa
  namespace: ecommerce
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: commerce-service
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Notification Service

```yaml
# k8s/services/notification-service/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-service
  namespace: ecommerce
spec:
  replicas: 1
  selector:
    matchLabels:
      app: notification-service
  template:
    metadata:
      labels:
        app: notification-service
    spec:
      containers:
        - name: notification-service
          image: your-registry/notification-service:latest
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: DATABASE_NAME
              value: "notification_db"
            - name: DATABASE_USER
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_USER
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: POSTGRES_PASSWORD
            - name: SMTP_HOST
              value: "smtp.mailtrap.io"
            - name: SMTP_PORT
              value: "587"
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
  name: notification-service
  namespace: ecommerce
spec:
  ports:
    - port: 3003
      targetPort: 3003
  selector:
    app: notification-service
```

### Storefront Web (Next.js)

```yaml
# k8s/services/storefront-web/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: storefront-web
  namespace: ecommerce
spec:
  replicas: 2
  selector:
    matchLabels:
      app: storefront-web
  template:
    metadata:
      labels:
        app: storefront-web
    spec:
      containers:
        - name: storefront-web
          image: your-registry/storefront-web:latest
          ports:
            - containerPort: 3010
          env:
            - name: NODE_ENV
              value: "production"
            - name: PORT
              value: "3010"
            - name: API_INTERNAL_URL
              value: "http://api-gateway:3000"
            - name: NEXT_PUBLIC_API_URL
              value: "https://api.yourdomain.com"
            - name: NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: STRIPE_PUBLISHABLE_KEY
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "200m"
          livenessProbe:
            httpGet:
              path: /api/health
              port: 3010
            initialDelaySeconds: 15
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /api/health
              port: 3010
            initialDelaySeconds: 5
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: storefront-web
  namespace: ecommerce
spec:
  ports:
    - port: 3010
      targetPort: 3010
  selector:
    app: storefront-web
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: storefront-web-hpa
  namespace: ecommerce
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: storefront-web
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

## Ingress

```yaml
# k8s/ingress/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ecommerce-ingress
  namespace: ecommerce
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.yourdomain.com
        - yourdomain.com
      secretName: ecommerce-tls
  rules:
    - host: yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: storefront-web
                port:
                  number: 3010
    - host: api.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-gateway
                port:
                  number: 3000
```

---

## Kustomization

```yaml
# k8s/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: ecommerce

resources:
  - namespace.yaml
  - configmaps/app-config.yaml
  - secrets/app-secrets.yaml
  - infrastructure/postgres-statefulset.yaml
  - infrastructure/redis-deployment.yaml
  - infrastructure/rabbitmq-statefulset.yaml
  - services/api-gateway/deployment.yaml
  - services/catalog-service/deployment.yaml
  - services/commerce-service/deployment.yaml
  - services/notification-service/deployment.yaml
  - services/storefront-web/deployment.yaml
  - ingress/ingress.yaml

commonLabels:
  app.kubernetes.io/name: ecommerce
  app.kubernetes.io/managed-by: kustomize
```

---

## Deployment Commands

```bash
# Create namespace and deploy all resources
kubectl apply -k k8s/

# Check deployment status
kubectl get all -n ecommerce

# View logs
kubectl logs -f deployment/api-gateway -n ecommerce
kubectl logs -f deployment/catalog-service -n ecommerce
kubectl logs -f deployment/commerce-service -n ecommerce

# Scale manually
kubectl scale deployment api-gateway --replicas=5 -n ecommerce

# Port forward for local testing
kubectl port-forward svc/api-gateway 3000:3000 -n ecommerce

# View HPA status
kubectl get hpa -n ecommerce

# Delete all resources
kubectl delete -k k8s/
```

---

## Architecture Diagram

```
                    ┌─────────────────────────────────────────────────────────┐
                    │                    Kubernetes Cluster                    │
                    │                                                          │
    Internet        │   ┌──────────────┐                                      │
        │           │   │   Ingress    │                                      │
        │           │   │   (NGINX)    │                                      │
        ▼           │   └──────┬───────┘                                      │
   ┌─────────┐      │          │                                              │
   │  Load   │──────┼──────────┤                                              │
   │Balancer │      │          ├────────────────────┐                         │
   └─────────┘      │          │                    │                         │
                    │          ▼                    ▼                         │
                    │   ┌──────────────┐    ┌──────────────┐                  │
                    │   │ Storefront   │    │ API Gateway  │                  │
                    │   │    Web       │───▶│  (2+ pods)   │                  │
                    │   │  (2+ pods)   │HTTP│   HPA: 2-10  │                  │
                    │   │  HPA: 2-10   │    └──────┬───────┘                  │
                    │   └──────────────┘           │                          │
                    │   yourdomain.com        TCP  │  TCP                     │
                    │                     ┌────────┴────────┐                 │
                    │                     ▼                 ▼                 │
                    │              ┌────────────────┐┌──────────────┐         │
                    │              │ Catalog Service ││  Commerce    │         │
                    │              │   (2+ pods)    ││   Service    │         │
                    │              │   HPA: 2-8     ││  (2+ pods)   │         │
                    │              └───────┬────────┘│   HPA: 2-8   │         │
                    │                     │         └──────┬───────┘         │
                    │                     │  RabbitMQ      │                  │
                    │                     ▼                ▼                  │
                    │              ┌────────────────┐┌────────────────┐       │
                    │              │   RabbitMQ     ││  Notification  │       │
                    │              │ (StatefulSet)  ││    Service     │       │
                    │              └────────────────┘│   (1 pod)      │       │
                    │                                └────────────────┘       │
                    │   ┌──────────────┐      ┌────────────────┐             │
                    │   │   Redis      │      │   PostgreSQL   │             │
                    │   │ (Deployment) │      │ (StatefulSet)  │             │
                    │   │              │      │   + PVC 10Gi   │             │
                    │   └──────────────┘      └────────────────┘             │
                    │                                                          │
                    └─────────────────────────────────────────────────────────┘
```
