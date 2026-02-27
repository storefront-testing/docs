# Spring Boot Alternative — Backend Architecture

This document mirrors the [NestJS architecture](architecture.md) but uses **Spring Boot 3.x** with equivalent Java/Kotlin patterns. Same 4-service consolidation, same database schema, same RabbitMQ events — different runtime.

> **Decision**: See [NestJS vs Spring Boot Comparison](#nestjs-vs-spring-boot-comparison) at the bottom for a detailed trade-off analysis.

---

## Technology Stack Mapping

| Concern | NestJS (Current) | Spring Boot (Alternative) |
|---------|-------------------|---------------------------|
| **Framework** | NestJS 10 | Spring Boot 3.3 |
| **Language** | TypeScript | Java 21 (or Kotlin) |
| **HTTP Server** | Express/Fastify | Tomcat (embedded) |
| **Microservice Transport** | `@nestjs/microservices` TCP | Spring Cloud Stream / Spring AMQP |
| **API Gateway** | NestJS + `ClientProxy` | Spring Cloud Gateway |
| **ORM** | TypeORM | Spring Data JPA + Hibernate |
| **Validation** | `class-validator` decorators | Jakarta Bean Validation (`@Valid`) |
| **Auth** | `@nestjs/jwt` + Passport | Spring Security + `jjwt` |
| **Cache** | `ioredis` (manual) | Spring Data Redis / `@Cacheable` |
| **Message Broker** | `amqplib` + `@nestjs/microservices` | Spring AMQP / Spring Cloud Stream |
| **Payments** | `stripe` (Node.js SDK) | `stripe-java` |
| **Logging** | Pino (`nestjs-pino`) | SLF4J + Logback (structured JSON) |
| **Metrics** | `prom-client` (manual) | Micrometer + Spring Actuator (auto) |
| **Tracing** | OpenTelemetry SDK (manual) | Micrometer Tracing + OpenTelemetry (auto) |
| **Health Checks** | `@nestjs/terminus` (manual) | Spring Actuator `/actuator/health` (auto) |
| **DI Container** | NestJS IoC | Spring IoC (auto-wiring) |
| **Build Tool** | npm / tsc | Gradle (Kotlin DSL) or Maven |
| **Containerization** | `node:20-alpine` (~150MB) | `eclipse-temurin:21-jre-alpine` (~200MB) |

---

## Project Structure

```
f:\code\microservice-springboot\
├── api-gateway/                      # Spring Cloud Gateway
│   ├── src/main/java/com/ecommerce/gateway/
│   │   ├── config/
│   │   │   ├── GatewayConfig.java
│   │   │   ├── SecurityConfig.java
│   │   │   └── RedisConfig.java
│   │   ├── auth/
│   │   │   ├── AuthController.java
│   │   │   ├── JwtAuthFilter.java
│   │   │   ├── JwtTokenProvider.java
│   │   │   └── AuthService.java
│   │   ├── filter/
│   │   │   ├── RateLimitFilter.java
│   │   │   ├── LoggingFilter.java
│   │   │   └── CircuitBreakerFilter.java
│   │   ├── exception/
│   │   │   └── GlobalExceptionHandler.java
│   │   └── ApiGatewayApplication.java
│   ├── src/main/resources/
│   │   └── application.yml
│   ├── build.gradle.kts
│   └── Dockerfile
│
├── catalog-service/                  # Products + Inventory
│   ├── src/main/java/com/ecommerce/catalog/
│   │   ├── config/
│   │   │   ├── RabbitMQConfig.java
│   │   │   ├── RedisConfig.java
│   │   │   └── JpaConfig.java
│   │   ├── product/
│   │   │   ├── ProductController.java
│   │   │   ├── ProductService.java
│   │   │   ├── ProductRepository.java
│   │   │   ├── Product.java
│   │   │   ├── ProductImage.java
│   │   │   └── dto/
│   │   │       ├── CreateProductRequest.java
│   │   │       ├── ProductFilterRequest.java
│   │   │       └── ProductResponse.java
│   │   ├── category/
│   │   │   ├── CategoryController.java
│   │   │   ├── CategoryService.java
│   │   │   ├── CategoryRepository.java
│   │   │   └── Category.java
│   │   ├── inventory/
│   │   │   ├── InventoryService.java
│   │   │   ├── InventoryRepository.java
│   │   │   └── StockTransaction.java
│   │   ├── event/
│   │   │   ├── CatalogEventPublisher.java
│   │   │   └── CommerceEventListener.java
│   │   └── CatalogServiceApplication.java
│   ├── src/main/resources/
│   │   └── application.yml
│   ├── build.gradle.kts
│   └── Dockerfile
│
├── commerce-service/                 # Cart + Orders + Payments
│   ├── src/main/java/com/ecommerce/commerce/
│   │   ├── config/
│   │   │   ├── RabbitMQConfig.java
│   │   │   ├── RedisConfig.java
│   │   │   ├── StripeConfig.java
│   │   │   └── SecurityConfig.java
│   │   ├── user/
│   │   │   ├── UserController.java
│   │   │   ├── UserService.java
│   │   │   ├── UserRepository.java
│   │   │   ├── User.java
│   │   │   ├── UserAddress.java
│   │   │   └── dto/
│   │   │       ├── RegisterRequest.java
│   │   │       ├── LoginRequest.java
│   │   │       └── UserResponse.java
│   │   ├── cart/
│   │   │   ├── CartController.java
│   │   │   ├── CartService.java
│   │   │   ├── CartRepository.java
│   │   │   └── Cart.java
│   │   ├── order/
│   │   │   ├── OrderController.java
│   │   │   ├── OrderService.java
│   │   │   ├── OrderRepository.java
│   │   │   ├── Order.java
│   │   │   ├── OrderItem.java
│   │   │   └── OrderStatusHistory.java
│   │   ├── payment/
│   │   │   ├── PaymentController.java
│   │   │   ├── PaymentService.java
│   │   │   ├── PaymentRepository.java
│   │   │   └── Payment.java
│   │   ├── event/
│   │   │   ├── CommerceEventPublisher.java
│   │   │   └── CatalogEventListener.java
│   │   └── CommerceServiceApplication.java
│   ├── src/main/resources/
│   │   └── application.yml
│   ├── build.gradle.kts
│   └── Dockerfile
│
├── notification-service/             # Email/SMS (event-driven)
│   ├── src/main/java/com/ecommerce/notification/
│   │   ├── config/
│   │   │   ├── RabbitMQConfig.java
│   │   │   └── MailConfig.java
│   │   ├── channel/
│   │   │   ├── NotificationChannel.java       # interface
│   │   │   ├── EmailChannel.java
│   │   │   ├── SmsChannel.java
│   │   │   └── PushChannel.java
│   │   ├── template/
│   │   │   └── TemplateService.java
│   │   ├── event/
│   │   │   ├── CommerceEventListener.java
│   │   │   └── CatalogEventListener.java
│   │   ├── NotificationService.java
│   │   ├── NotificationRepository.java
│   │   ├── Notification.java
│   │   └── NotificationServiceApplication.java
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── templates/                # Thymeleaf email templates
│   │       ├── welcome.html
│   │       ├── order-confirmation.html
│   │       ├── payment-receipt.html
│   │       ├── shipping-update.html
│   │       └── low-stock-alert.html
│   ├── build.gradle.kts
│   └── Dockerfile
│
├── shared-lib/                       # Shared Maven/Gradle module
│   ├── src/main/java/com/ecommerce/shared/
│   │   ├── dto/
│   │   │   ├── catalog/
│   │   │   │   ├── CreateProductDto.java
│   │   │   │   └── ProductFilterDto.java
│   │   │   ├── commerce/
│   │   │   │   ├── RegisterUserDto.java
│   │   │   │   ├── CheckoutDto.java
│   │   │   │   └── CreateOrderDto.java
│   │   │   └── common/
│   │   │       ├── ApiResponse.java
│   │   │       └── PaginatedResult.java
│   │   ├── event/
│   │   │   ├── CommerceEvents.java
│   │   │   ├── CatalogEvents.java
│   │   │   └── payload/
│   │   │       ├── OrderCreatedEvent.java
│   │   │       ├── PaymentCompletedEvent.java
│   │   │       ├── StockReservedEvent.java
│   │   │       └── LowStockEvent.java
│   │   └── exception/
│   │       ├── BusinessException.java
│   │       └── ErrorCode.java
│   └── build.gradle.kts
│
├── docker-compose.yml
├── settings.gradle.kts               # Gradle multi-project
└── .env.example
```

---

## Service Details

### 1. API Gateway (Port 3000)

**Spring Cloud Gateway** replaces NestJS proxy controllers. Routes are declarative in YAML.

#### Dependencies (build.gradle.kts)

```kotlin
dependencies {
    implementation("org.springframework.cloud:spring-cloud-starter-gateway")
    implementation("org.springframework.boot:spring-boot-starter-data-redis-reactive")
    implementation("org.springframework.cloud:spring-cloud-starter-circuitbreaker-resilience4j")
    implementation("io.jsonwebtoken:jjwt-api:0.12.5")
    runtimeOnly("io.jsonwebtoken:jjwt-impl:0.12.5")
    runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.12.5")
    implementation("io.micrometer:micrometer-tracing-bridge-otel")
    implementation("io.opentelemetry:opentelemetry-exporter-otlp")
}
```

#### Route Configuration (application.yml)

```yaml
server:
  port: 3000

spring:
  cloud:
    gateway:
      routes:
        # Catalog Service routes
        - id: products
          uri: http://catalog-service:3001
          predicates:
            - Path=/products/**, /categories/**
          filters:
            - name: CircuitBreaker
              args:
                name: catalogCB
                fallbackUri: forward:/fallback/catalog

        # Commerce Service routes
        - id: cart
          uri: http://commerce-service:3002
          predicates:
            - Path=/cart/**
          filters:
            - JwtAuthFilter

        - id: orders
          uri: http://commerce-service:3002
          predicates:
            - Path=/orders/**
          filters:
            - JwtAuthFilter

        - id: users
          uri: http://commerce-service:3002
          predicates:
            - Path=/users/**
          filters:
            - JwtAuthFilter

        - id: auth
          uri: http://commerce-service:3002
          predicates:
            - Path=/auth/**

  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: 6379
      password: ${REDIS_PASSWORD:redis123}

# Resilience4j Circuit Breaker
resilience4j:
  circuitbreaker:
    instances:
      catalogCB:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
      commerceCB:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s

# Actuator (auto health checks, metrics)
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus, info
  endpoint:
    health:
      show-details: always
  metrics:
    export:
      prometheus:
        enabled: true
```

#### JWT Auth Filter

```java
@Component
public class JwtAuthFilter implements GatewayFilter, Ordered {

    private final JwtTokenProvider jwtTokenProvider;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = extractToken(exchange.getRequest());

        if (token == null) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        try {
            Claims claims = jwtTokenProvider.validateToken(token);
            // Add userId header for downstream services
            ServerHttpRequest mutatedRequest = exchange.getRequest().mutate()
                .header("X-User-Id", claims.getSubject())
                .header("X-User-Role", claims.get("role", String.class))
                .build();
            return chain.filter(exchange.mutate().request(mutatedRequest).build());
        } catch (JwtException e) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
    }

    private String extractToken(ServerHttpRequest request) {
        String bearer = request.getHeaders().getFirst(HttpHeaders.AUTHORIZATION);
        if (bearer != null && bearer.startsWith("Bearer ")) {
            return bearer.substring(7);
        }
        return null;
    }

    @Override
    public int getOrder() { return -1; }
}
```

#### Rate Limiting (Redis-backed)

```java
@Bean
public RedisRateLimiter redisRateLimiter() {
    // 20 requests per second, burst of 40
    return new RedisRateLimiter(20, 40);
}

// In route config:
// filters:
//   - name: RequestRateLimiter
//     args:
//       redis-rate-limiter.replenishRate: 20
//       redis-rate-limiter.burstCapacity: 40
//       key-resolver: "#{@userKeyResolver}"
```

#### Unified Error Response

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<?>> handleException(Exception ex) {
        int status = ex instanceof ResponseStatusException rse
            ? rse.getStatusCode().value()
            : 500;

        return ResponseEntity.status(status).body(ApiResponse.error(
            status,
            ex.getMessage(),
            Instant.now().toString()
        ));
    }
}

// All responses wrapped:
// { "success": true, "data": { ... }, "timestamp": "..." }
// { "success": false, "error": { "statusCode": 500, "message": "..." } }
```

---

### 2. Catalog Service (HTTP Port 3001)

Spring Boot REST API with Spring Data JPA + RabbitMQ.

> **Key difference from NestJS**: Uses HTTP REST instead of TCP transport. Spring Cloud Gateway routes HTTP natively — no need for TCP transport layer.

#### Dependencies

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-data-redis")
    implementation("org.springframework.boot:spring-boot-starter-amqp")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("io.micrometer:micrometer-registry-prometheus")
    implementation("io.micrometer:micrometer-tracing-bridge-otel")
    runtimeOnly("org.postgresql:postgresql")
    compileOnly("org.projectlombok:lombok")
}
```

#### Entity — Product

```java
@Entity
@Table(name = "products")
@SQLDelete(sql = "UPDATE products SET deleted_at = NOW() WHERE id = ?")
@Where(clause = "deleted_at IS NULL")
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true, nullable = false)
    private String sku;

    @Column(columnDefinition = "TEXT")
    private String description;

    @Column(precision = 10, scale = 2)
    private BigDecimal price;

    @Column(precision = 10, scale = 2)
    private BigDecimal compareAtPrice;

    private boolean isActive = true;
    private boolean isFeatured = false;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "category_id")
    private Category category;

    @Type(JsonType.class)
    @Column(columnDefinition = "jsonb")
    private Map<String, Object> attributes;

    @Type(JsonType.class)
    @Column(columnDefinition = "jsonb")
    private List<String> tags;

    @Column(precision = 3, scale = 2)
    private BigDecimal rating = BigDecimal.ZERO;

    private int reviewCount = 0;

    // Inventory fields (consolidated)
    private int stockQuantity = 0;
    private int reservedQuantity = 0;
    private int lowStockThreshold = 10;
    private boolean trackInventory = true;

    @OneToMany(mappedBy = "product", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderBy("sortOrder ASC")
    private List<ProductImage> images = new ArrayList<>();

    private LocalDateTime deletedAt;  // Soft delete

    @CreationTimestamp
    private LocalDateTime createdAt;

    @UpdateTimestamp
    private LocalDateTime updatedAt;
}
```

#### Repository (Spring Data JPA)

```java
public interface ProductRepository extends JpaRepository<Product, UUID>,
                                           JpaSpecificationExecutor<Product> {

    Optional<Product> findBySlug(String slug);

    List<Product> findByIdIn(List<UUID> ids);

    @Query("SELECT p FROM Product p LEFT JOIN FETCH p.images WHERE p.id = :id")
    Optional<Product> findByIdWithImages(@Param("id") UUID id);

    // Full detail with native query (JSON Aggregation equivalent)
    @Query(value = """
        SELECT p.*,
          COALESCE(json_agg(DISTINCT jsonb_build_object(
            'id', pi.id, 'url', pi.url, 'altText', pi.alt_text,
            'isPrimary', pi.is_primary, 'sortOrder', pi.sort_order
          )) FILTER (WHERE pi.id IS NOT NULL), '[]') AS images,
          json_build_object(
            'id', c.id, 'name', c.name, 'slug', c.slug
          ) AS category
        FROM products p
        LEFT JOIN product_images pi ON pi.product_id = p.id
        LEFT JOIN categories c ON c.id = p.category_id
        WHERE p.id = :id AND p.deleted_at IS NULL
        GROUP BY p.id, c.id
        """, nativeQuery = true)
    Optional<Map<String, Object>> findFullDetail(@Param("id") UUID id);

    @Query("SELECT p FROM Product p WHERE p.isFeatured = true AND p.isActive = true")
    List<Product> findFeatured();
}
```

#### Service with Caching

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class ProductService {

    private final ProductRepository productRepository;
    private final InventoryRepository inventoryRepository;
    private final RedisTemplate<String, Object> redisTemplate;
    private final CatalogEventPublisher eventPublisher;

    @Cacheable(value = "products", key = "#id", unless = "#result == null")
    public ProductResponse findOne(UUID id) {
        return productRepository.findByIdWithImages(id)
            .map(ProductResponse::from)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found: " + id));
    }

    public PaginatedResult<ProductResponse> findAll(ProductFilterRequest filter) {
        Specification<Product> spec = ProductSpecification.build(filter);
        Pageable pageable = PageRequest.of(
            filter.getPage() - 1,
            filter.getLimit(),
            Sort.by(resolveSortBy(filter.getSortBy()))
        );

        Page<Product> page = productRepository.findAll(spec, pageable);
        return PaginatedResult.from(page, ProductResponse::from);
    }

    @CacheEvict(value = "products", key = "#id")
    @Transactional
    public ProductResponse update(UUID id, UpdateProductRequest request) {
        Product product = productRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
        // ... update fields
        Product saved = productRepository.save(product);
        eventPublisher.productUpdated(saved);
        return ProductResponse.from(saved);
    }

    @CacheEvict(value = "products", key = "#id")
    @Transactional
    public void softDelete(UUID id) {
        productRepository.deleteById(id);  // @SQLDelete → sets deleted_at
    }
}
```

#### DTO with Jakarta Validation

```java
// Replaces NestJS class-validator
public record CreateProductRequest(
    @NotBlank @Size(min = 3) String name,
    @NotBlank String sku,
    @NotNull @DecimalMin("0") BigDecimal price,
    @DecimalMin("0") BigDecimal compareAtPrice,
    @NotNull UUID categoryId,
    Map<String, Object> attributes,
    List<String> tags,
    @Min(0) Integer stockQuantity
) {}

public record ProductFilterRequest(
    @Min(1) Integer page,
    @Min(1) @Max(100) Integer limit,
    UUID categoryId,
    @DecimalMin("0") BigDecimal minPrice,
    BigDecimal maxPrice,
    String search,
    String sortBy    // price_asc, price_desc, newest, rating
) {
    public ProductFilterRequest {
        if (page == null) page = 1;
        if (limit == null) limit = 20;
    }
}
```

#### REST Controller

```java
@RestController
@RequestMapping("/products")
@RequiredArgsConstructor
@Validated
public class ProductController {

    private final ProductService productService;

    @GetMapping
    public PaginatedResult<ProductResponse> findAll(@Valid ProductFilterRequest filter) {
        return productService.findAll(filter);
    }

    @GetMapping("/{id}")
    public ProductResponse findOne(@PathVariable UUID id) {
        return productService.findOne(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ProductResponse create(@Valid @RequestBody CreateProductRequest request) {
        return productService.create(request);
    }

    @PutMapping("/{id}")
    public ProductResponse update(@PathVariable UUID id,
                                  @Valid @RequestBody UpdateProductRequest request) {
        return productService.update(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable UUID id) {
        productService.softDelete(id);
    }
}
```

#### RabbitMQ Event Publishing

```java
@Component
@RequiredArgsConstructor
public class CatalogEventPublisher {

    private final RabbitTemplate rabbitTemplate;
    private static final String EXCHANGE = "ecommerce.events";

    public void productCreated(Product product) {
        rabbitTemplate.convertAndSend(EXCHANGE, "catalog.product.created",
            new ProductCreatedEvent(product.getId(), product.getName(), product.getSku()));
    }

    public void lowStock(Product product) {
        rabbitTemplate.convertAndSend(EXCHANGE, "catalog.inventory.low_stock",
            new LowStockEvent(product.getId(), product.getName(),
                product.getStockQuantity(), product.getLowStockThreshold()));
    }

    public void stockReserved(UUID orderId, List<StockItem> items) {
        rabbitTemplate.convertAndSend(EXCHANGE, "catalog.stock.reserved",
            new StockReservedEvent(orderId, items));
    }

    public void stockFailed(UUID orderId, String reason, List<FailedStockItem> items) {
        rabbitTemplate.convertAndSend(EXCHANGE, "catalog.stock.failed",
            new StockFailedEvent(orderId, reason, items));
    }
}
```

#### RabbitMQ Event Consuming

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class CommerceEventListener {

    private final InventoryService inventoryService;

    @RabbitListener(queues = "catalog.order.created")
    public void onOrderCreated(OrderCreatedEvent event) {
        log.info("Reserving stock for order: {}", event.orderId());
        try {
            inventoryService.reserveStock(event.orderId(), event.items());
        } catch (InsufficientStockException e) {
            log.warn("Stock reservation failed for order: {}", event.orderId());
            // stockFailed event emitted inside inventoryService
        }
    }

    @RabbitListener(queues = "catalog.order.cancelled")
    public void onOrderCancelled(OrderCancelledEvent event) {
        log.info("Releasing stock for cancelled order: {}", event.orderId());
        inventoryService.releaseStock(event.orderId());
    }

    @RabbitListener(queues = "catalog.payment.completed")
    public void onPaymentCompleted(PaymentCompletedEvent event) {
        log.info("Deducting stock for paid order: {}", event.orderId());
        inventoryService.deductStock(event.orderId());
    }
}
```

#### application.yml

```yaml
server:
  port: 3001

spring:
  application:
    name: catalog-service
  datasource:
    url: jdbc:postgresql://${DATABASE_HOST:localhost}:${DATABASE_PORT:5432}/${DATABASE_NAME:catalog_db}
    username: ${DATABASE_USER:postgres}
    password: ${DATABASE_PASSWORD:postgres}
  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: 6379
      password: ${REDIS_PASSWORD:redis123}
  rabbitmq:
    host: ${RABBITMQ_HOST:localhost}
    port: 5672
    username: ${RABBITMQ_USER:guest}
    password: ${RABBITMQ_PASSWORD:guest}
  cache:
    type: redis
    redis:
      time-to-live: 300s   # 5 minutes

management:
  endpoints:
    web:
      exposure:
        include: health, prometheus
  endpoint:
    health:
      show-details: always
  tracing:
    sampling:
      probability: 1.0
```

---

### 3. Commerce Service (HTTP Port 3002)

Handles Users, Cart, Orders, Payments with ACID transactions.

#### Key Entities

```java
@Entity
@Table(name = "users")
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class User {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private String password;  // BCrypt hashed

    private String firstName;
    private String lastName;
    private String phone;

    @Enumerated(EnumType.STRING)
    private UserRole role = UserRole.CUSTOMER;

    private boolean isActive = true;
    private boolean isEmailVerified = false;
    private String refreshToken;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL)
    private List<UserAddress> addresses = new ArrayList<>();
}

@Entity
@Table(name = "orders")
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class Order {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(unique = true, nullable = false)
    private String orderNumber;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;

    @Enumerated(EnumType.STRING)
    private OrderStatus status = OrderStatus.PENDING;

    @Column(precision = 10, scale = 2)
    private BigDecimal subtotal;
    @Column(precision = 10, scale = 2)
    private BigDecimal taxAmount;
    @Column(precision = 10, scale = 2)
    private BigDecimal shippingAmount;
    @Column(precision = 10, scale = 2)
    private BigDecimal discountAmount;
    @Column(precision = 10, scale = 2)
    private BigDecimal totalAmount;

    private String currency = "USD";

    @Type(JsonType.class)
    @Column(columnDefinition = "jsonb")
    private Map<String, Object> shippingAddress;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    @OneToOne(mappedBy = "order", cascade = CascadeType.ALL)
    private Payment payment;

    private String trackingNumber;
    private String carrier;

    @CreationTimestamp private LocalDateTime createdAt;
    @UpdateTimestamp private LocalDateTime updatedAt;
}

@Entity
@Table(name = "payments")
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class Payment {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    private Order order;

    @Column(name = "user_id")
    private UUID userId;

    private String stripePaymentIntentId;

    @Column(precision = 10, scale = 2)
    private BigDecimal amount;

    private String currency = "USD";

    @Enumerated(EnumType.STRING)
    private PaymentStatus status = PaymentStatus.PENDING;

    private String stripeEventId;  // For idempotency
}
```

#### Checkout Service (Saga + Idempotency)

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class CheckoutService {

    private final CartService cartService;
    private final OrderRepository orderRepository;
    private final OrderItemRepository orderItemRepository;
    private final PaymentService paymentService;
    private final CommerceEventPublisher eventPublisher;
    private final CatalogClient catalogClient;
    private final RedisTemplate<String, String> redisTemplate;

    @Transactional
    public CheckoutResponse checkout(UUID userId, CheckoutDto dto, String idempotencyKey) {
        // Idempotency check
        if (idempotencyKey != null) {
            String cached = redisTemplate.opsForValue().get("idempotency:order:" + idempotencyKey);
            if (cached != null) {
                return objectMapper.readValue(cached, CheckoutResponse.class);
            }
        }

        // 1. Get cart
        Cart cart = cartService.getCart(userId);
        if (cart.getItems().isEmpty()) {
            throw new BusinessException("Cart is empty");
        }

        // 2. Validate products exist (HTTP call to catalog-service)
        List<ProductResponse> products = catalogClient.getProductsByIds(
            cart.getItems().stream().map(CartItem::getProductId).toList()
        );

        // 3. Create Order (single transaction — ACID)
        Order order = Order.builder()
            .orderNumber(generateOrderNumber())
            .user(User.builder().id(userId).build())
            .status(OrderStatus.PENDING)
            .subtotal(calculateSubtotal(cart, products))
            .taxAmount(calculateTax(cart))
            .totalAmount(calculateTotal(cart, products))
            .shippingAddress(getShippingAddress(userId, dto.shippingAddressId()))
            .build();
        orderRepository.save(order);

        // 4. Create order items
        List<OrderItem> items = createOrderItems(order, cart, products);
        orderItemRepository.saveAll(items);

        // 5. Create Stripe PaymentIntent
        String clientSecret = paymentService.createPaymentIntent(order);

        // 6. Clear cart
        cartService.clearCart(userId);

        // 7. Emit event → catalog reserves stock
        eventPublisher.orderCreated(order, items);

        CheckoutResponse response = new CheckoutResponse(
            order.getId(), order.getOrderNumber(), clientSecret
        );

        // Cache for idempotency (24h)
        if (idempotencyKey != null) {
            redisTemplate.opsForValue().set(
                "idempotency:order:" + idempotencyKey,
                objectMapper.writeValueAsString(response),
                Duration.ofHours(24)
            );
        }

        return response;
    }
}
```

#### Stripe Webhook (Idempotent)

```java
@RestController
@RequestMapping("/payments")
@RequiredArgsConstructor
@Slf4j
public class PaymentController {

    private final PaymentService paymentService;

    @PostMapping("/webhook")
    public ResponseEntity<Map<String, Object>> handleWebhook(
            @RequestBody String payload,
            @RequestHeader("Stripe-Signature") String signature) {

        Event event = Webhook.constructEvent(payload, signature, stripeWebhookSecret);

        // Idempotency: check if event already processed
        if (paymentService.isEventProcessed(event.getId())) {
            return ResponseEntity.ok(Map.of("received", true, "duplicate", true));
        }

        switch (event.getType()) {
            case "payment_intent.succeeded" -> paymentService.processSuccess(event);
            case "payment_intent.payment_failed" -> paymentService.processFailure(event);
        }

        return ResponseEntity.ok(Map.of("received", true));
    }
}
```

#### Audit Trail (Order Status History)

```java
@Entity
@Table(name = "order_status_history")
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class OrderStatusHistory {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(name = "order_id")
    private UUID orderId;

    @Enumerated(EnumType.STRING)
    private OrderStatus fromStatus;

    @Enumerated(EnumType.STRING)
    private OrderStatus toStatus;

    private String reason;
    private String changedBy;  // userId or "system"

    @CreationTimestamp
    private LocalDateTime createdAt;
}

// In OrderService:
@Transactional
public void updateStatus(UUID orderId, OrderStatus newStatus, String reason) {
    Order order = orderRepository.findById(orderId)
        .orElseThrow(() -> new ResourceNotFoundException("Order not found"));

    statusHistoryRepository.save(OrderStatusHistory.builder()
        .orderId(orderId)
        .fromStatus(order.getStatus())
        .toStatus(newStatus)
        .reason(reason)
        .changedBy("system")
        .build());

    order.setStatus(newStatus);
    orderRepository.save(order);
}
```

---

### 4. Notification Service (Port 3003)

Purely event-driven. No REST endpoints (only health checks via Actuator).

#### Strategy Pattern (Notification Channels)

```java
// Interface
public interface NotificationChannel {
    SendResult send(Notification notification);
    boolean supports(ChannelType type);
}

@Component
@RequiredArgsConstructor
public class EmailChannel implements NotificationChannel {
    private final JavaMailSender mailSender;
    private final TemplateService templateService;

    @Override
    public boolean supports(ChannelType type) { return type == ChannelType.EMAIL; }

    @Override
    public SendResult send(Notification notification) {
        String html = templateService.render(notification.getTemplateId(), notification.getVariables());
        MimeMessage message = mailSender.createMimeMessage();
        MimeMessageHelper helper = new MimeMessageHelper(message, true);
        helper.setTo(notification.getRecipient());
        helper.setSubject(notification.getSubject());
        helper.setText(html, true);
        mailSender.send(message);
        return new SendResult(true, notification.getId().toString(), null);
    }
}

@Component
public class SmsChannel implements NotificationChannel {
    @Override public boolean supports(ChannelType type) { return type == ChannelType.SMS; }
    @Override public SendResult send(Notification n) { /* Twilio — future */ }
}

// Service selects correct channel
@Service
@RequiredArgsConstructor
public class NotificationService {
    private final List<NotificationChannel> channels;
    private final NotificationRepository repository;

    public SendResult send(Notification notification) {
        NotificationChannel channel = channels.stream()
            .filter(c -> c.supports(notification.getChannel()))
            .findFirst()
            .orElseThrow(() -> new IllegalArgumentException("No channel for: " + notification.getChannel()));

        SendResult result = channel.send(notification);
        notification.setStatus(result.success() ? NotificationStatus.SENT : NotificationStatus.FAILED);
        notification.setSentAt(result.success() ? LocalDateTime.now() : null);
        repository.save(notification);
        return result;
    }
}
```

#### Event Listeners

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class CommerceEventListener {

    private final NotificationService notificationService;

    @RabbitListener(queues = "notification.user.created")
    public void onUserCreated(UserCreatedEvent event) {
        log.info("Sending welcome email to: {}", maskEmail(event.email()));
        notificationService.send(Notification.builder()
            .userId(event.userId())
            .type(NotificationType.WELCOME)
            .channel(ChannelType.EMAIL)
            .recipient(event.email())
            .subject("Welcome to MyStore!")
            .templateId("welcome")
            .variables(Map.of("firstName", event.firstName()))
            .build());
    }

    @RabbitListener(queues = "notification.order.created")
    public void onOrderCreated(OrderCreatedEvent event) {
        log.info("Sending order confirmation for: {}", event.orderNumber());
        notificationService.send(Notification.builder()
            .userId(event.userId())
            .type(NotificationType.ORDER_CONFIRMATION)
            .channel(ChannelType.EMAIL)
            .recipient(getUserEmail(event.userId()))
            .subject("Order Confirmed: " + event.orderNumber())
            .templateId("order-confirmation")
            .variables(Map.of(
                "orderNumber", event.orderNumber(),
                "items", event.items(),
                "totalAmount", event.totalAmount()
            ))
            .build());
    }

    @RabbitListener(queues = "notification.payment.completed")
    public void onPaymentCompleted(PaymentCompletedEvent event) {
        notificationService.send(Notification.builder()
            .type(NotificationType.PAYMENT_RECEIPT)
            .channel(ChannelType.EMAIL)
            .templateId("payment-receipt")
            .variables(Map.of("amount", event.amount(), "currency", event.currency()))
            .build());
    }

    @RabbitListener(queues = "notification.payment.failed")
    public void onPaymentFailed(PaymentFailedEvent event) { /* ... */ }

    @RabbitListener(queues = "notification.order.shipped")
    public void onOrderShipped(OrderShippedEvent event) { /* ... */ }
}

@Component
@RequiredArgsConstructor
public class CatalogEventListener {

    @RabbitListener(queues = "notification.inventory.low_stock")
    public void onLowStock(LowStockEvent event) {
        // Send admin alert
    }
}
```

#### Email Templates (Thymeleaf)

```html
<!-- src/main/resources/templates/order-confirmation.html -->
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
  <h1>Order Confirmed!</h1>
  <p>Order Number: <strong th:text="${orderNumber}"></strong></p>
  <table>
    <tr th:each="item : ${items}">
      <td th:text="${item.productName}"></td>
      <td th:text="${item.quantity}"></td>
      <td th:text="${'$' + item.price}"></td>
    </tr>
  </table>
  <p>Total: <strong th:text="${'$' + totalAmount}"></strong></p>
</body>
</html>
```

---

## Shared Library (shared-lib)

Gradle module published as internal dependency.

```java
// shared-lib/src/main/java/com/ecommerce/shared/dto/common/ApiResponse.java
public record ApiResponse<T>(
    boolean success,
    T data,
    String timestamp
) {
    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, Instant.now().toString());
    }

    public static ApiResponse<?> error(int statusCode, String message, String timestamp) {
        return new ApiResponse<>(false,
            Map.of("statusCode", statusCode, "message", message),
            timestamp);
    }
}

// shared-lib/src/main/java/com/ecommerce/shared/dto/common/PaginatedResult.java
public record PaginatedResult<T>(
    List<T> data,
    PaginationMeta meta
) {
    public record PaginationMeta(int page, int limit, long total, int totalPages) {}

    public static <T, E> PaginatedResult<T> from(Page<E> page, Function<E, T> mapper) {
        return new PaginatedResult<>(
            page.getContent().stream().map(mapper).toList(),
            new PaginationMeta(page.getNumber() + 1, page.getSize(),
                page.getTotalElements(), page.getTotalPages())
        );
    }
}

// shared-lib/src/main/java/com/ecommerce/shared/event/CommerceEvents.java
public final class CommerceEvents {
    public static final String USER_CREATED = "commerce.user.created";
    public static final String ORDER_CREATED = "commerce.order.created";
    public static final String ORDER_CONFIRMED = "commerce.order.confirmed";
    public static final String ORDER_SHIPPED = "commerce.order.shipped";
    public static final String ORDER_CANCELLED = "commerce.order.cancelled";
    public static final String PAYMENT_COMPLETED = "commerce.payment.completed";
    public static final String PAYMENT_FAILED = "commerce.payment.failed";
}

// Event payload records
public record OrderCreatedEvent(
    UUID orderId,
    UUID userId,
    String orderNumber,
    List<OrderItemEvent> items,
    BigDecimal totalAmount,
    Map<String, Object> shippingAddress
) {}

public record PaymentCompletedEvent(
    UUID orderId,
    UUID userId,
    UUID paymentId,
    BigDecimal amount,
    String currency
) {}

public record StockReservedEvent(UUID orderId, List<StockItem> items) {}
public record StockFailedEvent(UUID orderId, String reason, List<FailedStockItem> failedItems) {}
public record LowStockEvent(UUID productId, String productName, int currentStock, int threshold) {}
```

---

## RabbitMQ Configuration

```java
// Shared RabbitMQ config (per service)
@Configuration
public class RabbitMQConfig {

    public static final String EXCHANGE = "ecommerce.events";

    @Bean
    public TopicExchange ecommerceExchange() {
        return new TopicExchange(EXCHANGE, true, false);
    }

    @Bean
    public Jackson2JsonMessageConverter messageConverter() {
        return new Jackson2JsonMessageConverter();
    }

    @Bean
    public RabbitTemplate rabbitTemplate(ConnectionFactory connectionFactory) {
        RabbitTemplate template = new RabbitTemplate(connectionFactory);
        template.setMessageConverter(messageConverter());
        template.setExchange(EXCHANGE);
        return template;
    }

    // Queue bindings (catalog-service example)
    @Bean public Queue orderCreatedQueue() { return new Queue("catalog.order.created"); }
    @Bean public Queue orderCancelledQueue() { return new Queue("catalog.order.cancelled"); }
    @Bean public Queue paymentCompletedQueue() { return new Queue("catalog.payment.completed"); }

    @Bean
    public Binding orderCreatedBinding() {
        return BindingBuilder.bind(orderCreatedQueue())
            .to(ecommerceExchange())
            .with("commerce.order.created");
    }
}
```

---

## Monitoring (Built-in Advantages)

Spring Boot provides monitoring **out of the box** via Spring Actuator + Micrometer:

| Feature | NestJS (Manual Setup) | Spring Boot (Built-in) |
|---------|----------------------|------------------------|
| Health checks | `@nestjs/terminus` + manual indicators | `spring-boot-starter-actuator` (auto DB, Redis, RabbitMQ) |
| Metrics | `prom-client` + manual counters | Micrometer (auto HTTP, JVM, DB pool, cache) |
| Prometheus endpoint | Manual `/metrics` setup | `GET /actuator/prometheus` (one dependency) |
| Distributed tracing | OpenTelemetry SDK (manual instrumentation) | Micrometer Tracing (auto-instruments everything) |
| JVM metrics | N/A (Node.js) | GC, heap, threads, class loading (auto) |

```yaml
# application.yml — all services
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus, info
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true  # K8s liveness/readiness auto
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
    tags:
      application: ${spring.application.name}
  tracing:
    sampling:
      probability: 1.0  # 100% in dev, 10% in prod
```

Auto-exposed metrics (no code needed):
- `http_server_requests_seconds` — request duration by method, path, status
- `jvm_memory_used_bytes` — heap/non-heap memory
- `jvm_gc_pause_seconds` — garbage collection pauses
- `hikaricp_connections_active` — DB connection pool
- `spring_data_repository_invocations` — JPA query count/duration
- `cache_gets_total` — Redis cache hit/miss
- `rabbitmq_consumed_total` — RabbitMQ messages consumed

---

## Docker Configuration

### Dockerfile (per service)

```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY gradle/ gradle/
COPY gradlew build.gradle.kts settings.gradle.kts ./
COPY shared-lib/ shared-lib/
RUN ./gradlew :shared-lib:build -x test
COPY catalog-service/ catalog-service/
RUN ./gradlew :catalog-service:bootJar -x test

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/catalog-service/build/libs/*.jar app.jar
ENV JAVA_OPTS="-Xmx256m -Xms128m"
EXPOSE 3001
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

### docker-compose.yml additions

```yaml
services:
  api-gateway:
    build:
      context: .
      dockerfile: api-gateway/Dockerfile
    ports:
      - "3000:3000"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - REDIS_HOST=redis
      - REDIS_PASSWORD=redis123
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      - redis
      - catalog-service
      - commerce-service

  catalog-service:
    build:
      context: .
      dockerfile: catalog-service/Dockerfile
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - DATABASE_HOST=postgres
      - DATABASE_NAME=catalog_db
      - DATABASE_USER=postgres
      - DATABASE_PASSWORD=postgres
      - RABBITMQ_HOST=rabbitmq
      - REDIS_HOST=redis
      - JAVA_OPTS=-Xmx256m
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_started

  commerce-service:
    build:
      context: .
      dockerfile: commerce-service/Dockerfile
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - DATABASE_HOST=postgres
      - DATABASE_NAME=commerce_db
      - DATABASE_USER=postgres
      - DATABASE_PASSWORD=postgres
      - RABBITMQ_HOST=rabbitmq
      - REDIS_HOST=redis
      - STRIPE_SECRET_KEY=${STRIPE_SECRET_KEY}
      - STRIPE_WEBHOOK_SECRET=${STRIPE_WEBHOOK_SECRET}
      - JWT_SECRET=${JWT_SECRET}
      - JAVA_OPTS=-Xmx256m
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_started

  notification-service:
    build:
      context: .
      dockerfile: notification-service/Dockerfile
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - DATABASE_HOST=postgres
      - DATABASE_NAME=notification_db
      - RABBITMQ_HOST=rabbitmq
      - SMTP_HOST=${SMTP_HOST}
      - SMTP_PORT=${SMTP_PORT}
      - SMTP_USER=${SMTP_USER}
      - SMTP_PASSWORD=${SMTP_PASSWORD}
      - JAVA_OPTS=-Xmx192m
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_started
```

---

## Kubernetes Differences

| Concern | NestJS | Spring Boot |
|---------|--------|-------------|
| Liveness probe | `GET /health` | `GET /actuator/health/liveness` (auto) |
| Readiness probe | `GET /health/ready` | `GET /actuator/health/readiness` (auto) |
| Startup probe | Not needed (~1-2s) | **Recommended** (~5-15s JVM startup) |
| Memory request | 128Mi | 256Mi |
| Memory limit | 256Mi | 512Mi |
| CPU request | 100m | 250m |
| CPU limit | 200m | 500m |
| **Total (4 services)** | **~1GB RAM** | **~2GB RAM** |

```yaml
# K8s deployment snippet (Spring Boot service)
containers:
  - name: catalog-service
    image: your-registry/catalog-service:latest
    ports:
      - containerPort: 3001
    env:
      - name: JAVA_OPTS
        value: "-Xmx256m -Xms128m"
    resources:
      requests:
        memory: "256Mi"
        cpu: "250m"
      limits:
        memory: "512Mi"
        cpu: "500m"
    startupProbe:            # Important for JVM
      httpGet:
        path: /actuator/health/liveness
        port: 3001
      initialDelaySeconds: 10
      periodSeconds: 5
      failureThreshold: 10   # 10 * 5s = 50s max startup
    livenessProbe:
      httpGet:
        path: /actuator/health/liveness
        port: 3001
      periodSeconds: 15
    readinessProbe:
      httpGet:
        path: /actuator/health/readiness
        port: 3001
      periodSeconds: 10
```

---

## Design Patterns Comparison

| Pattern | NestJS Implementation | Spring Boot Implementation |
|---------|----------------------|---------------------------|
| **Saga (Choreography)** | RabbitMQ events + manual compensation | RabbitMQ events + `@RabbitListener` + `@Transactional` |
| **Circuit Breaker** | Custom `CircuitBreaker` class | `Resilience4j` (declarative YAML config) |
| **Repository** | Custom classes with `DataSource` | Spring Data JPA interfaces (auto-implemented) |
| **DTO Validation** | `class-validator` decorators | Jakarta `@Valid` + `record` types |
| **Health Check** | `@nestjs/terminus` (manual) | Spring Actuator (auto-discovered) |
| **Idempotency** | Redis manual check | Redis manual check (same) |
| **Strategy** | `@Inject('TOKEN')` multi-provider | `List<Interface>` auto-injection |
| **Soft Delete** | `@DeleteDateColumn()` TypeORM | `@SQLDelete` + `@Where` Hibernate |
| **Interceptors** | `NestInterceptor` | `HandlerInterceptor` / `@ControllerAdvice` |
| **Audit Trail** | Manual entity + save | Same (Spring Data) |

---

## NestJS vs Spring Boot Comparison

### Resource Comparison (4 Backend Services)

| Resource | NestJS | Spring Boot |
|----------|--------|-------------|
| RAM per service | ~80-150MB | ~256-512MB |
| Total RAM (4 services) | ~600MB | ~1.5-2GB |
| Startup time per service | ~1-2s | ~5-15s |
| Docker image size | ~150MB | ~200-300MB |
| CPU idle | ~0.01 core | ~0.05 core |
| CPU under load | Single-threaded | Multi-threaded (better) |

### Feature Comparison

| Feature | NestJS | Spring Boot | Winner |
|---------|--------|-------------|--------|
| **Shared types with Next.js FE** | Same TypeScript | Need OpenAPI codegen or separate types | **NestJS** |
| **Startup time** | 1-2s | 5-15s (JVM cold start) | **NestJS** |
| **Memory footprint** | ~150MB/service | ~400MB/service | **NestJS** |
| **Built-in monitoring** | Manual (prom-client, OTel) | Actuator + Micrometer (auto) | **Spring Boot** |
| **Circuit breaker** | Custom implementation | Resilience4j (production-grade) | **Spring Boot** |
| **API Gateway** | Custom proxy controllers | Spring Cloud Gateway (declarative) | **Spring Boot** |
| **ORM maturity** | TypeORM (decent) | Hibernate (20+ years, battle-tested) | **Spring Boot** |
| **Ecosystem** | Growing (7 years) | Massive (20+ years) | **Spring Boot** |
| **Multi-threading** | Single-threaded (event loop) | Thread-per-request + virtual threads (Java 21) | **Spring Boot** |
| **Developer velocity** | Fast iteration, hot reload | Slower compile, better IDE tooling | **NestJS** |
| **Hiring (fullstack JS teams)** | Same language as FE | Different language | **NestJS** |
| **Hiring (enterprise Java teams)** | New framework to learn | Familiar ecosystem | **Spring Boot** |
| **K8s cost (4 services)** | ~1GB total | ~2GB total | **NestJS** |
| **Stripe integration** | stripe (Node.js) — excellent | stripe-java — good | Tie |
| **Testing** | Jest (fast) | JUnit 5 + Testcontainers | Tie |

### When to Choose NestJS

- Small/medium team with fullstack JavaScript developers
- Sharing TypeScript types between Next.js frontend and backend
- Cost-sensitive deployment (lower memory per service)
- Rapid prototyping and iteration speed
- This ecommerce app scale (not CPU-bound)

### When to Choose Spring Boot

- Enterprise team with Java/Kotlin expertise
- Need production-grade resilience patterns (Resilience4j, Sleuth)
- High-throughput, CPU-intensive workloads
- Existing Java infrastructure and CI/CD pipelines
- Need automatic observability (Actuator + Micrometer)
- GraalVM native compilation for near-instant startup (future)

### Recommendation for This Project

**NestJS** is the better choice for this specific ecommerce application because:

1. **Shared TypeScript** with Next.js frontend — same DTOs, types, interfaces
2. **Lower K8s cost** — ~600MB vs ~2GB RAM for 4 services
3. **Faster development** — hot reload, same language across stack
4. **Sufficient throughput** — ecommerce is I/O-bound (DB, Stripe API), not CPU-bound
5. **Simpler deployment** — lighter containers, faster scaling

Spring Boot would be preferred if the team is Java-native or expects enterprise-scale traffic volumes.

---

## Migration Path (NestJS → Spring Boot)

If you decide to migrate later:

1. **Same databases** — PostgreSQL schema is identical
2. **Same RabbitMQ events** — event names and payloads are the same
3. **Same API contracts** — REST endpoints return same JSON structure
4. **Service-by-service migration** — replace one service at a time (polyglot architecture)
5. **Same Docker/K8s** — only Dockerfile and resource limits change

Migration order: notification-service (simplest) → catalog-service → commerce-service → api-gateway (last, most complex)
