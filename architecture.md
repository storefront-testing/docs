# Architecture Documentation

## Overview

This ecommerce platform uses a **consolidated microservice architecture** with 4 backend services + 1 frontend, grouped by business domain to minimize inter-service communication while maintaining independent deployability.

---

## Service Details

### 0. Storefront Web (Port 3010)

**Purpose**: Customer-facing frontend (Next.js 14, App Router)

**Technology**: Next.js, TypeScript, Tailwind CSS, Zustand, Stripe Elements

> Full documentation: [docs/frontend.md](frontend.md) | [storefront-web/README.md](../storefront-web/README.md)

**Architecture**:
```
Browser → Next.js (SSR/SSG, port 3010) → API Gateway (port 3000) → Services
                                                │
                                          JWT in httpOnly cookies
```

**Key Pages**:
| Page | Rendering | Auth |
|------|-----------|------|
| Home (`/`) | SSG + ISR (60s) | No |
| Product detail (`/products/[slug]`) | SSG + ISR (300s) | No |
| Product list (`/products`) | SSR | No |
| Cart (`/cart`) | CSR | No |
| Checkout (`/checkout`) | CSR | Yes |
| Orders (`/orders`) | SSR | Yes |
| Account (`/account`) | SSR | Yes |

**Communication**: HTTP only → API Gateway. No direct access to internal services.

### 1. API Gateway (Port 3000)

**Purpose**: Single entry point, authentication, request routing

**Responsibilities**:
- JWT token validation & refresh
- Request routing to downstream services
- Rate limiting (Redis-backed)
- Request/Response logging

**Structure:**
```
api-gateway/src/
├── config/
│   └── configuration.ts
├── auth/
│   ├── auth.controller.ts
│   ├── auth.module.ts
│   ├── guards/jwt-auth.guard.ts
│   └── strategies/jwt.strategy.ts
├── proxy/
│   ├── catalog.controller.ts
│   ├── commerce.controller.ts
│   └── proxy.module.ts
├── common/
│   ├── filters/
│   ├── interceptors/
│   └── decorators/
├── app.module.ts
└── main.ts
```

**Endpoints:**
| Method | Endpoint | Routes To |
|--------|----------|-----------|
| POST | /auth/register | commerce-service |
| POST | /auth/login | commerce-service |
| POST | /auth/refresh | local |
| GET | /products/* | catalog-service |
| GET | /categories/* | catalog-service |
| ALL | /cart/* | commerce-service |
| ALL | /orders/* | commerce-service |
| ALL | /users/* | commerce-service |

---

### 2. Catalog Service (HTTP Port 3001)

**Purpose**: Product catalog, categories, inventory management

**Database**: `catalog_db` (PostgreSQL)

**Entities:**
```typescript
// Product
- id: UUID (PK)
- name: string
- sku: string (unique)
- description: text
- price: decimal
- compareAtPrice: decimal
- isActive: boolean
- isFeatured: boolean
- categoryId: UUID (FK)
- attributes: JSONB
- tags: string[]
- rating: decimal
- reviewCount: integer
// Inventory fields (consolidated)
- stockQuantity: integer
- reservedQuantity: integer
- lowStockThreshold: integer (default: 10)
- trackInventory: boolean

// Category
- id: UUID (PK)
- name: string
- slug: string (unique)
- description: text
- parentId: UUID (self-reference)
- isActive: boolean
- sortOrder: integer

// ProductImage
- id: UUID (PK)
- productId: UUID (FK)
- url: string
- altText: string
- isPrimary: boolean
- sortOrder: integer

// StockTransaction (for audit)
- id: UUID (PK)
- productId: UUID (FK)
- type: enum (RESERVE, RELEASE, SALE, RESTOCK)
- quantity: integer
- referenceId: UUID (orderId)
- createdAt: timestamp
```

**REST API Endpoints:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | List products (paginated, filterable) |
| GET | `/products/:id` | Get product by ID |
| POST | `/products/by-ids` | Get multiple products by IDs (for cart) |
| POST | `/products` | Create product (admin) |
| PUT | `/products/:id` | Update product (admin) |
| DELETE | `/products/:id` | Soft delete product (admin) |
| GET | `/categories` | List categories |
| POST | `/categories` | Create category (admin) |
| GET | `/inventory/:productId` | Check stock availability |
| POST | `/inventory/reserve` | Reserve stock for order |
| POST | `/inventory/release` | Release reserved stock |
| POST | `/inventory/deduct` | Deduct stock after payment |
| POST | `/inventory/restock` | Add stock (admin) |

**Events Emitted (RabbitMQ):**
- `catalog.product.created`
- `catalog.product.updated`
- `catalog.inventory.low_stock` → notification-service

**Events Consumed:**
- `commerce.order.cancelled` → Release reserved stock
- `commerce.payment.completed` → Deduct stock

---

### 3. Commerce Service (HTTP Port 3002)

**Purpose**: Users, shopping cart, orders, payments - the complete transaction flow

**Database**: `commerce_db` (PostgreSQL)

**Why Combined**: Cart → Order → Payment is a single business transaction. Keeping them together:
- Avoids distributed transactions
- Single database = ACID guarantees
- No network latency between cart/order/payment operations

**Entities:**
```typescript
// User
- id: UUID (PK)
- email: string (unique)
- password: string (hashed)
- firstName: string
- lastName: string
- phone: string
- role: enum (CUSTOMER, ADMIN)
- isActive: boolean
- isEmailVerified: boolean
- refreshToken: string

// UserAddress
- id: UUID (PK)
- userId: UUID (FK)
- label: string
- addressLine1, addressLine2: string
- city, state, postalCode, country: string
- isDefault: boolean

// Cart (or use Redis for session-based carts)
- id: UUID (PK)
- userId: UUID (FK, unique)
- items: JSONB [{ productId, quantity, price, name }]
- updatedAt: timestamp

// Order
- id: UUID (PK)
- orderNumber: string (unique)
- userId: UUID (FK)
- status: enum (PENDING, CONFIRMED, PROCESSING, SHIPPED, DELIVERED, CANCELLED, REFUNDED)
- subtotal: decimal
- taxAmount: decimal
- shippingAmount: decimal
- discountAmount: decimal
- totalAmount: decimal
- currency: string
- shippingAddress: JSONB
- billingAddress: JSONB
- notes: text
- trackingNumber: string
- carrier: string

// OrderItem
- id: UUID (PK)
- orderId: UUID (FK)
- productId: UUID
- productName: string
- productSku: string
- productImage: string
- unitPrice: decimal
- quantity: integer
- totalPrice: decimal

// Payment
- id: UUID (PK)
- orderId: UUID (FK)
- userId: UUID (FK)
- stripePaymentIntentId: string
- amount: decimal
- currency: string
- status: enum (PENDING, COMPLETED, FAILED, REFUNDED)
- method: string
- metadata: JSONB
```

**REST API Endpoints:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| | **Users** | |
| POST | `/users/register` | Register new user |
| POST | `/users/login` | Authenticate, return JWT |
| GET | `/users/:id` | Get user profile |
| PUT | `/users/:id` | Update profile |
| GET | `/users/:id/addresses` | List addresses |
| POST | `/users/:id/addresses` | Add address |
| | **Cart** | |
| GET | `/cart` | Get user's cart |
| POST | `/cart/items` | Add item (calls catalog for product info) |
| PUT | `/cart/items/:productId` | Update quantity |
| DELETE | `/cart/items/:productId` | Remove item |
| DELETE | `/cart` | Clear cart |
| | **Orders** | |
| POST | `/orders` | Create order from cart |
| GET | `/orders` | List user orders |
| GET | `/orders/:id` | Get order details |
| PUT | `/orders/:id/status` | Update status (admin) |
| POST | `/orders/:id/cancel` | Cancel order |
| | **Payments** | |
| POST | `/payments/intent` | Create Stripe PaymentIntent |
| POST | `/payments/webhook` | Handle Stripe webhook |
| POST | `/payments/:id/refund` | Initiate refund |

**Events Emitted (RabbitMQ):**
- `commerce.user.created` → notification-service (welcome email)
- `commerce.order.created` → catalog-service (reserve stock), notification-service
- `commerce.order.confirmed` → notification-service
- `commerce.order.shipped` → notification-service
- `commerce.order.cancelled` → catalog-service (release stock)
- `commerce.payment.completed` → catalog-service (deduct stock), notification-service
- `commerce.payment.failed` → notification-service

**Internal Flow (No Inter-Service Calls):**
```
Cart.checkout() {
  1. Validate cart items exist (HTTP call to catalog-service)
  2. Create Order (same DB)
  3. Create Payment Intent (same DB + Stripe API)
  4. Reserve stock (RabbitMQ event to catalog-service)
  5. Return order + clientSecret
}

Payment.webhookHandler() {
  1. Verify Stripe signature
  2. Update Payment status (same DB)
  3. Update Order status (same DB)
  4. Emit payment.completed event (RabbitMQ)
}
```

---

### 4. Notification Service (HTTP Port 3003)

**Purpose**: Send emails, SMS, push notifications (purely event-driven)

**Database**: `notification_db` (PostgreSQL) - for logging sent notifications

**Note**: This service has NO synchronous callers. It only listens to RabbitMQ events.

**Entities:**
```typescript
// Notification
- id: UUID (PK)
- userId: UUID
- type: enum (WELCOME, ORDER_CONFIRMATION, PAYMENT_RECEIPT, SHIPPING_UPDATE, LOW_STOCK_ALERT)
- channel: enum (EMAIL, SMS, PUSH)
- recipient: string
- subject: string
- content: text
- templateId: string
- variables: JSONB
- status: enum (PENDING, SENT, FAILED)
- sentAt: timestamp
- errorMessage: string
```

**Email Templates:**
- `welcome.hbs`
- `order-confirmation.hbs`
- `payment-receipt.hbs`
- `shipping-update.hbs`
- `low-stock-alert.hbs` (admin)

**Events Consumed (RabbitMQ only - no synchronous callers):**
| Event | Action |
|-------|--------|
| `commerce.user.created` | Send welcome email |
| `commerce.order.created` | Send order confirmation |
| `commerce.order.shipped` | Send shipping notification |
| `commerce.payment.completed` | Send payment receipt |
| `commerce.payment.failed` | Send payment failure notice |
| `catalog.inventory.low_stock` | Send admin alert |

---

## Communication Flow

### Full Stack Flow
```
┌──────────────────┐     HTTP     ┌──────────────┐     HTTP     ┌──────────────────┐
│ Storefront Web   │─────────────→│ API Gateway  │─────────────→│ Catalog Service  │
│   (3010)         │              │   (3000)     │              │     (3001)       │
└──────────────────┘              └──────────────┘              └──────────────────┘
                                         │
                                         │ HTTP
                                         ▼
                                  ┌──────────────────┐     HTTP (cart validation)
                                  │ Commerce Service │──────────────────────→ Catalog Service
                                  │     (3002)       │
                                  └──────────────────┘
```

### Synchronous (HTTP) - Minimal
```
┌──────────────┐     HTTP     ┌──────────────────┐
│ API Gateway  │─────────────→│ Catalog Service  │
│   (3000)     │              │     (3001)       │
└──────────────┘              └──────────────────┘
       │
       │ HTTP
       ▼
┌──────────────────┐     HTTP (only for cart validation)
│ Commerce Service │────────────────────────────────→ Catalog Service
│     (3002)       │
└──────────────────┘
```

### Asynchronous (RabbitMQ) - Primary
```
Commerce Service ──→ RabbitMQ ──→ Catalog Service (stock operations)
       │                              │
       │                              │
       ▼                              ▼
Notification Service ←───────────────┘
```

---

## Environment Variables

Create a `.env` file in the root directory:

```env
# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

# Redis
REDIS_PASSWORD=redis123

# RabbitMQ
RABBITMQ_USER=guest
RABBITMQ_PASSWORD=guest

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-in-production

# Stripe
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# SMTP (for notifications)
SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=587
SMTP_USER=your_smtp_user
SMTP_PASSWORD=your_smtp_password
```

---

## Design Patterns

### 1. Saga Pattern (Choreography) - Checkout Flow

The checkout process spans catalog-service (stock) and commerce-service (order/payment). Uses **Choreography Saga** with compensation events to maintain consistency without distributed transactions.

```
Happy Path:
  Commerce                         Catalog                    Notification
     │                               │                            │
     │ 1. Create Order (PENDING)     │                            │
     │ 2. emit order.created ───────→│                            │
     │                               │ 3. Reserve stock           │
     │                               │ 4. emit stock.reserved ──→ │
     │ 5. ←── stock.reserved         │                            │
     │ 6. Update Order → CONFIRMED   │                            │
     │ 7. Create Stripe PaymentIntent│                            │
     │                               │                            │

Compensation (stock reservation fails):
  Commerce                         Catalog
     │                               │
     │ 1. Create Order (PENDING)     │
     │ 2. emit order.created ───────→│
     │                               │ 3. Reserve stock → FAIL (out of stock)
     │                               │ 4. emit stock.failed ──→
     │ 5. ←── stock.failed           │
     │ 6. Update Order → CANCELLED   │
     │ 7. Refund if payment taken    │
     │ 8. emit order.cancelled       │

Compensation (payment fails):
  Commerce                         Catalog
     │                               │
     │ 1. Order CONFIRMED            │
     │ 2. Stripe payment → FAILED    │
     │ 3. Update Order → CANCELLED   │
     │ 4. emit order.cancelled ─────→│
     │                               │ 5. Release reserved stock
```

### 2. Event Schema Contract (shared-lib)

All RabbitMQ events must have typed payload contracts defined in `shared-lib`. Prevents runtime failures from mismatched payloads between producer and consumer.

```typescript
// shared-lib/src/events/commerce.events.ts
export const COMMERCE_EVENTS = {
  USER_CREATED: 'commerce.user.created',
  ORDER_CREATED: 'commerce.order.created',
  ORDER_CONFIRMED: 'commerce.order.confirmed',
  ORDER_SHIPPED: 'commerce.order.shipped',
  ORDER_CANCELLED: 'commerce.order.cancelled',
  PAYMENT_COMPLETED: 'commerce.payment.completed',
  PAYMENT_FAILED: 'commerce.payment.failed',
} as const;

export interface UserCreatedEvent {
  userId: string;
  email: string;
  firstName: string;
}

export interface OrderCreatedEvent {
  orderId: string;
  userId: string;
  orderNumber: string;
  items: { productId: string; productName: string; quantity: number; price: number }[];
  totalAmount: number;
  shippingAddress: object;
}

export interface PaymentCompletedEvent {
  orderId: string;
  userId: string;
  paymentId: string;
  amount: number;
  currency: string;
}

export interface PaymentFailedEvent {
  orderId: string;
  userId: string;
  reason: string;
}

// shared-lib/src/events/catalog.events.ts
export const CATALOG_EVENTS = {
  PRODUCT_CREATED: 'catalog.product.created',
  PRODUCT_UPDATED: 'catalog.product.updated',
  INVENTORY_LOW_STOCK: 'catalog.inventory.low_stock',
  STOCK_RESERVED: 'catalog.stock.reserved',
  STOCK_FAILED: 'catalog.stock.failed',
} as const;

export interface StockReservedEvent {
  orderId: string;
  items: { productId: string; quantity: number }[];
}

export interface StockFailedEvent {
  orderId: string;
  reason: string;
  failedItems: { productId: string; requested: number; available: number }[];
}

export interface LowStockEvent {
  productId: string;
  productName: string;
  currentStock: number;
  threshold: number;
}
```

### 3. DTO + Validation Pattern

All REST API endpoints use DTOs with `class-validator` decorators. Validated at the controller level via `ValidationPipe`.

```typescript
// shared-lib/src/dto/catalog.dto.ts
export class CreateProductDto {
  @IsString() @MinLength(3)
  name: string;

  @IsString()
  sku: string;

  @IsNumber() @Min(0)
  price: number;

  @IsOptional() @IsNumber()
  compareAtPrice?: number;

  @IsUUID()
  categoryId: string;

  @IsOptional() @IsObject()
  attributes?: Record<string, any>;

  @IsOptional() @IsArray() @IsString({ each: true })
  tags?: string[];

  @IsOptional() @IsInt() @Min(0)
  stockQuantity?: number;
}

export class ProductFilterDto {
  @IsOptional() @IsInt() @Min(1)
  page?: number = 1;

  @IsOptional() @IsInt() @Min(1) @Max(100)
  limit?: number = 20;

  @IsOptional() @IsUUID()
  categoryId?: string;

  @IsOptional() @IsNumber() @Min(0)
  minPrice?: number;

  @IsOptional() @IsNumber()
  maxPrice?: number;

  @IsOptional() @IsString()
  search?: string;

  @IsOptional() @IsEnum(['price_asc', 'price_desc', 'newest', 'rating'])
  sortBy?: string;
}

// shared-lib/src/dto/commerce.dto.ts
export class RegisterUserDto {
  @IsEmail()
  email: string;

  @IsString() @MinLength(8)
  password: string;

  @IsString()
  firstName: string;

  @IsString()
  lastName: string;
}

export class CreateOrderDto {
  @IsUUID()
  shippingAddressId: string;

  @IsOptional() @IsString()
  notes?: string;
}

export class CheckoutDto {
  @IsUUID()
  shippingAddressId: string;

  @IsOptional() @IsUUID()
  billingAddressId?: string;

  @IsOptional() @IsString()
  couponCode?: string;
}
```

### 4. Repository Pattern

Services use the Repository pattern to separate data access from business logic. Each entity has a dedicated repository that encapsulates all SQL queries.

```typescript
// Example: catalog-service
// repositories/product.repository.ts
@Injectable()
export class ProductRepository {
  constructor(private dataSource: DataSource) {}

  async findFullDetail(productId: string): Promise<ProductDetail | null> {
    // JSON Aggregation query (encapsulated)
    const result = await this.dataSource.query(`SELECT ...`, [productId]);
    return result[0] || null;
  }

  async findAll(filter: ProductFilterDto): Promise<PaginatedResult<Product>> {
    // Individual + Merge query (encapsulated)
  }

  async findByIds(ids: string[]): Promise<Product[]> { ... }
  async create(dto: CreateProductDto): Promise<Product> { ... }
  async update(id: string, dto: UpdateProductDto): Promise<Product> { ... }
  async softDelete(id: string): Promise<void> { ... }
}

// repositories/inventory.repository.ts
@Injectable()
export class InventoryRepository {
  constructor(private dataSource: DataSource) {}

  async checkStock(productId: string): Promise<StockInfo> { ... }
  async reserve(productId: string, qty: number, orderId: string): Promise<void> { ... }
  async release(productId: string, qty: number, orderId: string): Promise<void> { ... }
  async deduct(productId: string, qty: number, orderId: string): Promise<void> { ... }
}

// Service uses repository (not raw queries)
@Injectable()
export class ProductService {
  constructor(
    private productRepo: ProductRepository,
    private inventoryRepo: InventoryRepository,
    private cacheService: CacheService,
  ) {}

  async findOne(id: string) {
    const cached = await this.cacheService.get(`product:${id}`);
    if (cached) return cached;

    const product = await this.productRepo.findFullDetail(id);
    await this.cacheService.set(`product:${id}`, product, 300);
    return product;
  }
}
```

### 5. Circuit Breaker Pattern

API Gateway and commerce-service use Circuit Breaker when calling downstream HTTP services. Prevents cascade failures when a service is down.

```typescript
// shared-lib/src/patterns/circuit-breaker.ts
enum CircuitState { CLOSED, OPEN, HALF_OPEN }

@Injectable()
export class CircuitBreaker {
  private state = CircuitState.CLOSED;
  private failureCount = 0;
  private lastFailureTime: number;
  private readonly threshold = 5;        // failures before OPEN
  private readonly timeout = 30_000;     // 30s before HALF_OPEN

  async call<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === CircuitState.OPEN) {
      if (Date.now() - this.lastFailureTime > this.timeout) {
        this.state = CircuitState.HALF_OPEN;
      } else {
        throw new ServiceUnavailableException('Service temporarily unavailable');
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
    this.state = CircuitState.CLOSED;
  }

  private onFailure() {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    if (this.failureCount >= this.threshold) {
      this.state = CircuitState.OPEN;
    }
  }
}

// Usage in api-gateway:
@Injectable()
export class CatalogProxyService {
  private circuitBreaker = new CircuitBreaker();

  constructor(private httpService: HttpService) {}

  async getProduct(id: string) {
    return this.circuitBreaker.call(() =>
      firstValueFrom(this.httpService.get(`http://catalog-service:3001/products/${id}`))
    );
  }
}
```

### 6. Health Check Pattern

Every service exposes health endpoints for K8s probes.

```typescript
// shared-lib/src/health/health.module.ts
@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private db: TypeOrmHealthIndicator,
    private redis: RedisHealthIndicator,    // custom
    private rabbitmq: RabbitMQHealthIndicator, // custom
  ) {}

  // K8s liveness probe - is the process alive?
  @Get()
  liveness() {
    return { status: 'ok', uptime: process.uptime() };
  }

  // K8s readiness probe - can it handle traffic?
  @Get('ready')
  readiness() {
    return this.health.check([
      () => this.db.pingCheck('database'),
      () => this.redis.pingCheck('redis'),
      () => this.rabbitmq.pingCheck('rabbitmq'),
    ]);
  }
}

// Response:
// GET /health → { "status": "ok", "uptime": 3600 }
// GET /health/ready → {
//   "status": "ok",
//   "details": {
//     "database": { "status": "up" },
//     "redis": { "status": "up" },
//     "rabbitmq": { "status": "up" }
//   }
// }
```

```yaml
# K8s deployment (per service)
livenessProbe:
  httpGet:
    path: /health
    port: 3001
  initialDelaySeconds: 10
  periodSeconds: 15
readinessProbe:
  httpGet:
    path: /health/ready
    port: 3001
  initialDelaySeconds: 5
  periodSeconds: 10
```

### 7. Idempotency Pattern

Commerce-service uses idempotency keys for payment webhooks and order creation to prevent duplicate processing.

```typescript
// commerce-service: Stripe webhook handler
async handleWebhook(event: Stripe.Event) {
  // Check if already processed (idempotent)
  const existing = await this.paymentRepo.findByStripeEventId(event.id);
  if (existing) {
    this.logger.log(`Webhook ${event.id} already processed, skipping`);
    return { received: true, duplicate: true };
  }

  switch (event.type) {
    case 'payment_intent.succeeded':
      await this.processPaymentSuccess(event);
      break;
    case 'payment_intent.payment_failed':
      await this.processPaymentFailure(event);
      break;
  }

  return { received: true };
}

// Order creation with idempotency key
async createOrder(userId: string, dto: CreateOrderDto, idempotencyKey?: string) {
  if (idempotencyKey) {
    const existing = await this.redis.get(`idempotency:order:${idempotencyKey}`);
    if (existing) return JSON.parse(existing);
  }

  const order = await this.checkout(userId, dto);

  if (idempotencyKey) {
    await this.redis.setex(`idempotency:order:${idempotencyKey}`, 86400, JSON.stringify(order));
  }

  return order;
}
```

### 8. Interceptors & Exception Filters (API Gateway)

Unified request/response handling across all endpoints.

```typescript
// api-gateway/src/common/interceptors/transform.interceptor.ts
// Wraps all responses in unified format
@Injectable()
export class TransformInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      map(data => ({
        success: true,
        data,
        timestamp: new Date().toISOString(),
      })),
    );
  }
}
// Response: { "success": true, "data": { ... }, "timestamp": "..." }

// api-gateway/src/common/interceptors/timeout.interceptor.ts
// HTTP call timeout protection
@Injectable()
export class TimeoutInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      timeout(5000),
      catchError(err => {
        if (err instanceof TimeoutError) {
          throw new GatewayTimeoutException('Downstream service timeout');
        }
        throw err;
      }),
    );
  }
}

// api-gateway/src/common/filters/http-exception.filter.ts
// Unified error response
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    const status = exception instanceof HttpException
      ? exception.getStatus()
      : HttpStatus.INTERNAL_SERVER_ERROR;

    response.status(status).json({
      success: false,
      error: {
        statusCode: status,
        message: exception instanceof HttpException
          ? exception.message
          : 'Internal server error',
        timestamp: new Date().toISOString(),
      },
    });
  }
}
```

### 9. Strategy Pattern (Notification Channels)

Notification-service uses the Strategy pattern to support multiple notification channels (EMAIL, SMS, PUSH) with a unified interface.

```typescript
// notification-service/src/channels/channel.interface.ts
export interface NotificationChannel {
  send(notification: Notification): Promise<SendResult>;
  supports(channel: ChannelType): boolean;
}

export interface SendResult {
  success: boolean;
  messageId?: string;
  error?: string;
}

// notification-service/src/channels/email.channel.ts
@Injectable()
export class EmailChannel implements NotificationChannel {
  constructor(private mailerService: MailerService) {}

  supports(channel: ChannelType) { return channel === ChannelType.EMAIL; }

  async send(notification: Notification): Promise<SendResult> {
    const html = await this.renderTemplate(notification.templateId, notification.variables);
    await this.mailerService.sendMail({
      to: notification.recipient,
      subject: notification.subject,
      html,
    });
    return { success: true, messageId: notification.id };
  }
}

// notification-service/src/channels/sms.channel.ts (future)
@Injectable()
export class SmsChannel implements NotificationChannel {
  supports(channel: ChannelType) { return channel === ChannelType.SMS; }
  async send(notification: Notification): Promise<SendResult> { /* Twilio */ }
}

// notification-service/src/notification.service.ts
@Injectable()
export class NotificationService {
  constructor(
    @Inject('NOTIFICATION_CHANNELS')
    private channels: NotificationChannel[],
  ) {}

  async send(notification: Notification): Promise<SendResult> {
    const channel = this.channels.find(c => c.supports(notification.channel));
    if (!channel) throw new Error(`No channel for: ${notification.channel}`);

    const result = await channel.send(notification);
    await this.saveResult(notification, result);
    return result;
  }
}
```

### 10. Soft Delete + Audit Trail

Entities use soft delete (`deletedAt` column) and order status changes are tracked in an audit log.

```typescript
// Soft Delete - Product entity (catalog-service)
@Entity('products')
export class Product {
  @PrimaryGeneratedColumn('uuid') id: string;
  // ... other fields
  @DeleteDateColumn() deletedAt: Date;  // null = active, set = deleted
}

// Usage: productRepo.softDelete(id) → sets deletedAt, doesn't remove row
// All queries filter: WHERE deleted_at IS NULL (automatic with TypeORM)

// Audit Trail - Order status changes (commerce-service)
@Entity('order_status_history')
export class OrderStatusHistory {
  @PrimaryGeneratedColumn('uuid') id: string;

  @Column('uuid') orderId: string;
  @ManyToOne(() => Order) order: Order;

  @Column({ type: 'enum', enum: OrderStatus })
  fromStatus: OrderStatus;

  @Column({ type: 'enum', enum: OrderStatus })
  toStatus: OrderStatus;

  @Column({ nullable: true })
  reason: string;

  @Column({ nullable: true })
  changedBy: string;  // userId or 'system'

  @CreateDateColumn() createdAt: Date;
}

// Usage in OrderService:
async updateStatus(orderId: string, newStatus: OrderStatus, reason?: string) {
  const order = await this.orderRepo.findOne(orderId);

  await this.statusHistoryRepo.save({
    orderId,
    fromStatus: order.status,
    toStatus: newStatus,
    reason,
    changedBy: 'system',
  });

  order.status = newStatus;
  await this.orderRepo.save(order);
}
```

---

## Implementation Order

| Order | Service | Reason | Est. Time |
|-------|---------|--------|-----------|
| 1 | Infrastructure | PostgreSQL, Redis, RabbitMQ | Day 1 |
| 2 | shared-lib | Common DTOs, interfaces, events | Day 1 |
| 3 | catalog-service | Products needed first | Days 2-3 |
| 4 | commerce-service | Users, cart, orders, payments | Days 4-7 |
| 5 | api-gateway | Connects everything | Day 8 |
| 6 | notification-service | Last (event consumer) | Day 9 |
| 7 | Testing & Docker | Integration testing | Day 10 |
