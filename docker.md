# Docker Configuration

## docker-compose.yml

```yaml
version: '3.8'

services:
  # Infrastructure
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./docker/postgres/init:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass redis123
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"

  rabbitmq:
    image: rabbitmq:3.12-management-alpine
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    ports:
      - "5672:5672"
      - "15672:15672"

  # Services
  api-gateway:
    build: ./api-gateway
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - JWT_SECRET=${JWT_SECRET}
      - REDIS_HOST=redis
      - REDIS_PASSWORD=redis123
      - CATALOG_SERVICE_HOST=catalog-service
      - CATALOG_SERVICE_PORT=3001
      - COMMERCE_SERVICE_HOST=commerce-service
      - COMMERCE_SERVICE_PORT=3002
    depends_on:
      - redis
      - catalog-service
      - commerce-service

  catalog-service:
    build: ./catalog-service
    environment:
      - NODE_ENV=production
      - TCP_PORT=3001
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_USER=postgres
      - DATABASE_PASSWORD=postgres
      - DATABASE_NAME=catalog_db
      - RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_started

  commerce-service:
    build: ./commerce-service
    environment:
      - NODE_ENV=production
      - TCP_PORT=3002
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_USER=postgres
      - DATABASE_PASSWORD=postgres
      - DATABASE_NAME=commerce_db
      - REDIS_HOST=redis
      - REDIS_PASSWORD=redis123
      - RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672
      - CATALOG_SERVICE_HOST=catalog-service
      - CATALOG_SERVICE_PORT=3001
      - STRIPE_SECRET_KEY=${STRIPE_SECRET_KEY}
      - STRIPE_WEBHOOK_SECRET=${STRIPE_WEBHOOK_SECRET}
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_started
      redis:
        condition: service_started

  notification-service:
    build: ./notification-service
    environment:
      - NODE_ENV=production
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_USER=postgres
      - DATABASE_PASSWORD=postgres
      - DATABASE_NAME=notification_db
      - RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672
      - SMTP_HOST=${SMTP_HOST}
      - SMTP_PORT=${SMTP_PORT}
      - SMTP_USER=${SMTP_USER}
      - SMTP_PASSWORD=${SMTP_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_started

  storefront-web:
    build: ./storefront-web
    ports:
      - "3010:3010"
    environment:
      - NODE_ENV=production
      - NEXT_PUBLIC_API_URL=http://localhost:3000
      - API_INTERNAL_URL=http://api-gateway:3000
      - NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=${STRIPE_PUBLISHABLE_KEY}
    depends_on:
      - api-gateway

volumes:
  postgres_data:
  redis_data:
  rabbitmq_data:
```

---

## Database Initialization Script

```sql
-- docker/postgres/init/01-create-databases.sql
CREATE DATABASE catalog_db;
CREATE DATABASE commerce_db;
CREATE DATABASE notification_db;
```

---

## Dockerfile Template

Each service uses a similar Dockerfile:

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./
ENV NODE_ENV=production
CMD ["node", "dist/main.js"]
```

---

## Commands

```bash
# Start infrastructure only
docker-compose up -d postgres redis rabbitmq

# Start all services
docker-compose up -d

# Build and start
docker-compose up --build -d

# View logs
docker-compose logs -f api-gateway
docker-compose logs -f catalog-service

# Stop all
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

---

## Ports

| Service | Port | Description |
|---------|------|-------------|
| API Gateway | 3000 | HTTP API |
| Storefront Web | 3010 | Next.js frontend |
| PostgreSQL | 5432 | Database |
| Redis | 6379 | Cache |
| RabbitMQ | 5672 | AMQP |
| RabbitMQ | 15672 | Management UI |
