# Frontend Documentation

## Overview

The **storefront-web** is a Next.js 14 (App Router) application serving as the customer-facing frontend. It connects exclusively to the API Gateway via HTTP — no direct access to internal services.

```
Browser → Next.js (port 3010) ──HTTP──→ API Gateway (port 3000) → Services
                                              │
                                        JWT in httpOnly cookies
```

---

## Technology Stack

| Category | Choice | Why |
|----------|--------|-----|
| **Framework** | Next.js 14 (App Router) | SSR/SSG/ISR for SEO, React ecosystem |
| **Language** | TypeScript | Shared types with NestJS backend |
| **Styling** | Tailwind CSS | Utility-first, fast prototyping |
| **State** | Zustand | Lightweight (1KB), simple cart/auth state |
| **Data Fetching** | SWR (client) + fetch (server) | Caching, revalidation, deduplication |
| **Forms** | React Hook Form + Zod | Performant forms, schema validation |
| **Payments** | Stripe Elements | PCI-compliant, pre-built card inputs |
| **HTTP Client** | Axios | Interceptors for token refresh |
| **Icons** | Heroicons | Tailwind-native icon set |
| **UI Primitives** | Headless UI | Accessible modals, dropdowns, tabs |

---

## Page Architecture

### Rendering Strategy per Page

```
                    ┌─ SSG + ISR ─── / (home)
                    │                /products/[slug] (product detail)
                    │
  Next.js Server ───┼─ SSR ───────── /products (listing + filters)
                    │                /categories/[slug]
                    │                /orders, /orders/[id]
                    │                /account, /account/addresses
                    │
                    └─ CSR ───────── /cart
                                     /checkout
                                     /login, /register
```

| Rendering | When to Use | Ecommerce Pages |
|-----------|-------------|-----------------|
| **SSG + ISR** | Content rarely changes, SEO critical | Home, product detail |
| **SSR** | Dynamic content, SEO needed | Product list, categories, orders |
| **CSR** | Interactive, no SEO needed | Cart, checkout, auth |

### ISR Revalidation Strategy

| Page | Revalidate | Why |
|------|-----------|-----|
| Home page | 60s | Featured products change occasionally |
| Product detail | 300s (5min) | Price/stock updates, reviews |
| Category pages | SSR (no cache) | Filtered, paginated, always fresh |

---

## Data Flow Diagrams

### Product List Page (SSR)

```
1. Browser requests /products?category=shoes&page=2
2. Next.js Server Component:
   → fetch('http://api-gateway:3000/products?category=shoes&page=2')
   → API Gateway → Catalog Service → PostgreSQL
   → Returns rendered HTML with products
3. Client hydrates:
   → ProductFilters (Client Component) handles filter changes
   → URL updates → triggers new SSR request
```

### Add to Cart Flow (CSR)

```
1. User clicks "Add to Cart" on product page
2. AddToCartButton (Client Component):
   → calls useCartStore().addItem(product, qty)
   → Zustand store → POST /cart/items (via Axios)
   → Axios → API Gateway → Commerce Service
   → Commerce Service validates product (TCP → Catalog)
   → Returns updated cart
3. CartDrawer slides open with animation
4. CartIcon badge count updates (Zustand reactive)
```

### Checkout Flow (CSR + Stripe)

```
1. /checkout loads (auth required via middleware.ts)
2. Fetch user addresses (SSR or client):
   → GET /users/addresses → API Gateway → Commerce Service

3. User selects shipping address, clicks "Place Order":
   → POST /orders { shippingAddressId }
   → API Gateway → Commerce Service
   → Commerce creates Order (PENDING) + Stripe PaymentIntent
   → Returns { orderId, clientSecret }

4. Stripe PaymentElement renders with clientSecret:
   → User enters card → stripe.confirmPayment()
   → Stripe processes payment
   → Redirects to /checkout/success?payment_intent=pi_xxx

5. Stripe Webhook (async):
   → Stripe → API Gateway → Commerce Service
   → Updates Order PENDING → CONFIRMED
   → Emits order.confirmed → Catalog (deduct stock)
   → Emits order.confirmed → Notification (email)

6. /checkout/success page:
   → SSR fetches order by payment_intent
   → Shows "Order #ORD-20260211-001 confirmed!"
```

### Authentication Flow

```
Login:
  Browser → POST /api/auth/login (Next.js API Route)
    → Next.js → POST http://api-gateway:3000/auth/login
    → Returns { accessToken, refreshToken, user }
    → Next.js sets httpOnly cookies (not accessible via JS)
    → Returns { user } to browser

Protected SSR Pages:
  Browser → GET /orders
    → middleware.ts checks access_token cookie
    → Present: forward to page, pass cookie to API Gateway
    → Missing: redirect to /login?redirect=/orders

Token Refresh:
  API call returns 401
    → Axios interceptor calls /api/auth/refresh
    → Next.js API Route uses refresh_token cookie
    → Gets new access_token from API Gateway
    → Sets new httpOnly cookie
    → Retries original request (transparent to user)
```

---

## Security

| Concern | Solution |
|---------|----------|
| **XSS** | JWT in httpOnly cookies (not localStorage) |
| **CSRF** | SameSite=Strict cookie + origin check |
| **Token exposure** | Tokens never sent to browser JS |
| **Input validation** | Zod schemas on all forms |
| **Stripe PCI** | Stripe Elements (card data never touches our server) |
| **API keys** | NEXT_PUBLIC_ prefix only for publishable keys |
| **Rate limiting** | Handled by API Gateway |

---

## Performance Optimizations

| Optimization | Implementation |
|-------------|----------------|
| **Image optimization** | `next/image` with WebP, responsive sizes, lazy load |
| **Code splitting** | Automatic per-page (App Router) |
| **Font optimization** | `next/font` for self-hosted Google Fonts |
| **Prefetching** | `<Link>` auto-prefetches visible links |
| **Static generation** | Product detail pages pre-rendered (ISR) |
| **Bundle analysis** | `@next/bundle-analyzer` for tree-shaking audits |
| **API caching** | SWR with stale-while-revalidate pattern |
| **Skeleton loading** | Per-page `loading.tsx` with Tailwind animate-pulse |

### Target Web Vitals

| Metric | Target | How |
|--------|--------|-----|
| **LCP** | < 2.5s | SSR/SSG, next/image, font preload |
| **FID** | < 100ms | Minimal client JS, code splitting |
| **CLS** | < 0.1 | Image dimensions, font display:swap |
| **TTFB** | < 500ms | SSG pages cached at CDN/edge |

---

## Shared Types with Backend

Types from `shared-lib` can be consumed by the frontend for type safety across the stack:

```typescript
// shared-lib/src/types/api-response.ts
export interface ApiResponse<T> {
  success: boolean;
  data: T;
  timestamp: string;
}

export interface ApiError {
  success: false;
  error: {
    statusCode: number;
    message: string;
    timestamp: string;
  };
}

export interface PaginatedResult<T> {
  data: T[];
  meta: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
  };
}

// Usage in frontend:
// const res = await apiClient.get<ApiResponse<PaginatedResult<Product>>>('/products');
// Type-safe: res.data.data[0].name ✓
```

---

## Implementation Order

| Order | Task | Est. Time |
|-------|------|-----------|
| 1 | Project setup (Next.js + Tailwind + dependencies) | Day 1 |
| 2 | Layout (Header, Footer, MobileMenu) + Tailwind theme | Day 1 |
| 3 | API client layer (Axios, interceptors) | Day 2 |
| 4 | Product pages (list SSR + detail SSG/ISR) | Days 2-3 |
| 5 | Category pages + product filters | Day 3 |
| 6 | Auth (login, register, middleware, httpOnly cookies) | Day 4 |
| 7 | Cart (Zustand store, drawer, add/remove/update) | Day 5 |
| 8 | Checkout + Stripe integration | Days 6-7 |
| 9 | Orders (history, detail) + Account pages | Day 8 |
| 10 | SEO (metadata, sitemap, structured data) | Day 9 |
| 11 | Testing + Docker + K8s deployment | Day 10 |
