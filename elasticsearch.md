# Elasticsearch Product Search

## Overview

Replace the current PostgreSQL `ILIKE` full-text search with **Elasticsearch** to provide fast, relevance-ranked product search with support for autocomplete, faceted filtering, typo tolerance, and highlighting.

### Current State

Products are searched via a simple `ILIKE` query in `ProductsRepository.findAll()`:

```sql
(p.name ILIKE $N OR p.description ILIKE $N)
```

This approach has limitations:
- No relevance scoring — results are ordered by creation date, not relevance
- No typo tolerance or fuzzy matching
- No stemming or synonym support
- Performance degrades as the product catalog grows
- No autocomplete / search-as-you-type capability

### Target State

```
┌──────────────┐       ┌─────────────────┐       ┌───────────────────┐
│ Storefront   │──────▶│  API Gateway    │──────▶│  Catalog Service  │
│ (Next.js)    │       │  (port 3000)    │       │  (port 3001)      │
│              │       │                 │       │                   │
│ SearchBar    │       │ /products/search│       │ SearchModule      │
│ Autocomplete │       │                 │       │  ├ SearchService  │
│ Facets       │       │                 │       │  └ SearchIndex    │
└──────────────┘       └─────────────────┘       └───────┬───────────┘
                                                         │
                                                    ┌────▼────┐
                                                    │ Elastic │
                                                    │ Search  │
                                                    │ (9200)  │
                                                    └─────────┘
```

---

## 1. Infrastructure Setup

### 1.1 Docker Compose

Add the Elasticsearch service and update `catalog-service` in `docker-compose.yml`:

```yaml
services:
  # ... existing services ...

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.12.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:9200/_cluster/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10

  catalog-service:
    # ... existing config ...
    environment:
      # ... existing env vars ...
      - ELASTICSEARCH_NODE=http://elasticsearch:9200
    depends_on:
      # ... existing depends ...
      elasticsearch:
        condition: service_healthy

volumes:
  # ... existing volumes ...
  elasticsearch_data:
```

### 1.2 Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ELASTICSEARCH_NODE` | `http://localhost:9200` | Elasticsearch connection URL |
| `ELASTICSEARCH_INDEX` | `products` | Product index name |

---

## 2. Catalog Service Changes

### 2.1 Install Dependencies

```bash
cd catalog-service
npm install @nestjs/elasticsearch @elastic/elasticsearch
```

### 2.2 Configuration

**`catalog-service/src/config/configuration.ts`** — add Elasticsearch config:

```typescript
export default () => ({
  // ... existing config ...
  elasticsearch: {
    node: process.env.ELASTICSEARCH_NODE || 'http://localhost:9200',
    index: process.env.ELASTICSEARCH_INDEX || 'products',
  },
});
```

### 2.3 New Files

#### Module: `catalog-service/src/search/search.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { ElasticsearchModule } from '@nestjs/elasticsearch';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { SearchService } from './search.service';
import { SearchController } from './search.controller';

@Module({
  imports: [
    ElasticsearchModule.registerAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        node: config.get<string>('elasticsearch.node'),
      }),
    }),
  ],
  controllers: [SearchController],
  providers: [SearchService],
  exports: [SearchService],
})
export class SearchModule {}
```

#### Service: `catalog-service/src/search/search.service.ts`

```typescript
import { Injectable, Logger, OnModuleInit } from '@nestjs/common';
import { ElasticsearchService } from '@nestjs/elasticsearch';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class SearchService implements OnModuleInit {
  private readonly logger = new Logger(SearchService.name);
  private readonly index: string;

  constructor(
    private readonly esService: ElasticsearchService,
    private readonly configService: ConfigService,
  ) {
    this.index = this.configService.get<string>('elasticsearch.index') || 'products';
  }

  async onModuleInit() {
    await this.createIndexIfNotExists();
  }

  /** Create the product index with custom mapping */
  private async createIndexIfNotExists() {
    const exists = await this.esService.indices.exists({ index: this.index });
    if (!exists) {
      await this.esService.indices.create({
        index: this.index,
        body: {
          settings: {
            analysis: {
              analyzer: {
                product_analyzer: {
                  type: 'custom',
                  tokenizer: 'standard',
                  filter: ['lowercase', 'asciifolding', 'edge_ngram_filter'],
                },
                product_search_analyzer: {
                  type: 'custom',
                  tokenizer: 'standard',
                  filter: ['lowercase', 'asciifolding'],
                },
              },
              filter: {
                edge_ngram_filter: {
                  type: 'edge_ngram',
                  min_gram: 2,
                  max_gram: 15,
                },
              },
            },
          },
          mappings: {
            properties: {
              id:              { type: 'keyword' },
              name:            { type: 'text', analyzer: 'product_analyzer', search_analyzer: 'product_search_analyzer', fields: { keyword: { type: 'keyword' } } },
              description:     { type: 'text', analyzer: 'standard' },
              sku:             { type: 'keyword' },
              price:           { type: 'float' },
              compareAtPrice:  { type: 'float' },
              categoryId:      { type: 'keyword' },
              categoryName:    { type: 'keyword' },
              tags:            { type: 'keyword' },
              attributes:      { type: 'object', enabled: false },
              rating:          { type: 'float' },
              reviewCount:     { type: 'integer' },
              stockQuantity:   { type: 'integer' },
              isActive:        { type: 'boolean' },
              isFeatured:      { type: 'boolean' },
              createdAt:       { type: 'date' },
              updatedAt:       { type: 'date' },
            },
          },
        },
      });
      this.logger.log(`Index "${this.index}" created`);
    }
  }

  /** Index a single product document */
  async indexProduct(product: any) {
    await this.esService.index({
      index: this.index,
      id: product.id,
      body: {
        id: product.id,
        name: product.name,
        description: product.description,
        sku: product.sku,
        price: Number(product.price),
        compareAtPrice: product.compareAtPrice ? Number(product.compareAtPrice) : null,
        categoryId: product.categoryId,
        categoryName: product.category?.name || null,
        tags: product.tags || [],
        attributes: product.attributes || {},
        rating: Number(product.rating || 0),
        reviewCount: product.reviewCount || 0,
        stockQuantity: product.stockQuantity || 0,
        isActive: product.isActive,
        isFeatured: product.isFeatured,
        createdAt: product.createdAt,
        updatedAt: product.updatedAt,
      },
    });
  }

  /** Remove a product from the index */
  async removeProduct(productId: string) {
    await this.esService.delete({
      index: this.index,
      id: productId,
      refresh: true,
    }).catch(() => { /* ignore if not found */ });
  }

  /** Full-text search with filters, facets, and highlighting */
  async search(params: {
    query?: string;
    categoryId?: string;
    minPrice?: number;
    maxPrice?: number;
    tags?: string[];
    sortBy?: string;
    page?: number;
    limit?: number;
  }) {
    const { query, categoryId, minPrice, maxPrice, tags, sortBy, page = 1, limit = 20 } = params;
    const from = (page - 1) * limit;

    // Build bool query
    const must: any[] = [];
    const filter: any[] = [{ term: { isActive: true } }];

    if (query) {
      must.push({
        multi_match: {
          query,
          fields: ['name^3', 'description', 'tags^2', 'sku'],
          type: 'best_fields',
          fuzziness: 'AUTO',
        },
      });
    }

    if (categoryId) {
      filter.push({ term: { categoryId } });
    }
    if (minPrice !== undefined || maxPrice !== undefined) {
      const range: any = {};
      if (minPrice !== undefined) range.gte = minPrice;
      if (maxPrice !== undefined) range.lte = maxPrice;
      filter.push({ range: { price: range } });
    }
    if (tags?.length) {
      filter.push({ terms: { tags } });
    }

    // Sort
    let sort: any[] = [];
    switch (sortBy) {
      case 'price_asc':  sort = [{ price: 'asc' }]; break;
      case 'price_desc': sort = [{ price: 'desc' }]; break;
      case 'rating':     sort = [{ rating: 'desc' }]; break;
      case 'newest':     sort = [{ createdAt: 'desc' }]; break;
      default:           sort = query ? ['_score', { createdAt: 'desc' }] : [{ createdAt: 'desc' }];
    }

    const result = await this.esService.search({
      index: this.index,
      body: {
        from,
        size: limit,
        query: {
          bool: {
            must: must.length ? must : [{ match_all: {} }],
            filter,
          },
        },
        sort,
        highlight: {
          fields: {
            name: { pre_tags: ['<mark>'], post_tags: ['</mark>'] },
            description: { pre_tags: ['<mark>'], post_tags: ['</mark>'], fragment_size: 150 },
          },
        },
        aggs: {
          categories: { terms: { field: 'categoryName', size: 20 } },
          price_ranges: {
            range: {
              field: 'price',
              ranges: [
                { key: 'Under $25',    to: 25 },
                { key: '$25 - $50',    from: 25, to: 50 },
                { key: '$50 - $100',   from: 50, to: 100 },
                { key: '$100 - $500',  from: 100, to: 500 },
                { key: 'Over $500',    from: 500 },
              ],
            },
          },
          avg_rating: { avg: { field: 'rating' } },
          tags: { terms: { field: 'tags', size: 30 } },
        },
      },
    });

    const hits = result.hits.hits.map((hit: any) => ({
      ...hit._source,
      _score: hit._score,
      _highlight: hit.highlight,
    }));
    const total = (result.hits.total as any).value || 0;

    return {
      data: hits,
      meta: {
        total,
        page,
        limit,
        totalPages: Math.ceil(total / limit),
      },
      facets: {
        categories: (result.aggregations?.categories as any)?.buckets || [],
        priceRanges: (result.aggregations?.price_ranges as any)?.buckets || [],
        tags: (result.aggregations?.tags as any)?.buckets || [],
        avgRating: (result.aggregations?.avg_rating as any)?.value || 0,
      },
    };
  }

  /** Autocomplete suggestions (search-as-you-type) */
  async autocomplete(query: string, limit = 5) {
    const result = await this.esService.search({
      index: this.index,
      body: {
        size: limit,
        query: {
          bool: {
            must: {
              multi_match: {
                query,
                fields: ['name^3', 'tags'],
                type: 'bool_prefix',
              },
            },
            filter: [{ term: { isActive: true } }],
          },
        },
        _source: ['id', 'name', 'price', 'categoryName'],
      },
    });

    return result.hits.hits.map((hit: any) => hit._source);
  }

  /** Bulk index all products (for initial sync / reindex) */
  async bulkIndex(products: any[]) {
    if (!products.length) return;

    const body = products.flatMap((p) => [
      { index: { _index: this.index, _id: p.id } },
      {
        id: p.id,
        name: p.name,
        description: p.description,
        sku: p.sku,
        price: Number(p.price),
        compareAtPrice: p.compareAtPrice ? Number(p.compareAtPrice) : null,
        categoryId: p.categoryId,
        categoryName: p.category?.name || null,
        tags: p.tags || [],
        attributes: p.attributes || {},
        rating: Number(p.rating || 0),
        reviewCount: p.reviewCount || 0,
        stockQuantity: p.stockQuantity || 0,
        isActive: p.isActive,
        isFeatured: p.isFeatured,
        createdAt: p.createdAt,
        updatedAt: p.updatedAt,
      },
    ]);

    const result = await this.esService.bulk({ body, refresh: true });
    this.logger.log(`Bulk indexed ${products.length} products, errors: ${result.errors}`);
    return result;
  }

  /** Delete and recreate the index */
  async reindex() {
    const exists = await this.esService.indices.exists({ index: this.index });
    if (exists) {
      await this.esService.indices.delete({ index: this.index });
    }
    await this.createIndexIfNotExists();
  }
}
```

#### Controller: `catalog-service/src/search/search.controller.ts`

```typescript
import { Controller, Get, Post, Query } from '@nestjs/common';
import { SearchService } from './search.service';
import { ProductFilterDto } from '@ecommerce/shared-lib';

@Controller('products')
export class SearchController {
  constructor(private readonly searchService: SearchService) {}

  /** GET /products/search?q=...&categoryId=...&minPrice=...&maxPrice=... */
  @Get('search')
  search(@Query() filter: ProductFilterDto, @Query('q') q?: string) {
    return this.searchService.search({
      query: q || filter.search,
      categoryId: filter.categoryId,
      minPrice: filter.minPrice,
      maxPrice: filter.maxPrice,
      sortBy: filter.sortBy,
      page: filter.page,
      limit: filter.limit,
    });
  }

  /** GET /products/autocomplete?q=phone */
  @Get('autocomplete')
  autocomplete(@Query('q') q: string) {
    return this.searchService.autocomplete(q);
  }

  /** POST /products/reindex — admin-only: rebuild the entire index */
  @Post('reindex')
  async reindex() {
    // In production, protect this with an admin guard
    await this.searchService.reindex();
    return { message: 'Reindex started. Products will be re-synced.' };
  }
}
```

### 2.4 Keep Index in Sync

The index must stay in sync with PostgreSQL. Use a **dual-write** pattern in `ProductsService`:

```typescript
// products.service.ts — updated methods

@Injectable()
export class ProductsService {
  constructor(
    private readonly productsRepo: ProductsRepository,
    private readonly eventsService: EventsService,
    private readonly searchService: SearchService,  // ← inject
  ) {}

  async create(dto: CreateProductDto) {
    const product = await this.productsRepo.create({ ... });
    this.eventsService.emitProductCreated(product);
    await this.searchService.indexProduct(product);   // ← index
    return product;
  }

  async update(id: string, dto: UpdateProductDto) {
    await this.findOne(id);
    const updated = await this.productsRepo.update(id, dto as any);
    this.eventsService.emitProductUpdated(updated);
    await this.searchService.indexProduct(updated);   // ← re-index
    return updated;
  }

  async remove(id: string) {
    await this.findOne(id);
    await this.productsRepo.softDelete(id);
    await this.searchService.removeProduct(id);       // ← remove from index
    this.eventsService.emitProductDeleted(id);
    return { deleted: true };
  }
}
```

### 2.5 Register Module

Add `SearchModule` to `AppModule`:

```typescript
// app.module.ts
import { SearchModule } from './search/search.module';

@Module({
  imports: [
    // ... existing imports ...
    SearchModule,
  ],
})
export class AppModule {}
```

### 2.6 Initial Data Sync

Create a CLI command or one-time script to bulk-index existing products:

```typescript
// catalog-service/src/search/search-sync.command.ts
import { Injectable, Logger } from '@nestjs/common';
import { DataSource } from 'typeorm';
import { SearchService } from './search.service';

@Injectable()
export class SearchSyncCommand {
  private readonly logger = new Logger(SearchSyncCommand.name);

  constructor(
    private readonly searchService: SearchService,
    private readonly dataSource: DataSource,
  ) {}

  async syncAll() {
    this.logger.log('Starting full product sync to Elasticsearch...');
    await this.searchService.reindex();

    const batchSize = 500;
    let offset = 0;
    let total = 0;

    while (true) {
      const products = await this.dataSource.query(
        `SELECT p.*, row_to_json(c.*) as category
         FROM products p
         LEFT JOIN categories c ON p."categoryId" = c.id
         WHERE p."deletedAt" IS NULL
         ORDER BY p.id
         LIMIT $1 OFFSET $2`,
        [batchSize, offset],
      );
      if (products.length === 0) break;

      await this.searchService.bulkIndex(products);
      total += products.length;
      offset += batchSize;
      this.logger.log(`Synced ${total} products so far...`);
    }

    this.logger.log(`Sync complete. Total: ${total} products indexed.`);
  }
}
```

---

## 3. API Gateway Changes

### 3.1 Proxy Routes

Add search endpoints in `api-gateway/src/proxy/catalog.controller.ts`:

```typescript
// Add to existing CatalogController

@Get('products/search')
searchProducts(@Query() query: any, @Req() req: Request) {
  return this.proxyService.forwardTo('catalog', req);
}

@Get('products/autocomplete')
autocomplete(@Query('q') q: string, @Req() req: Request) {
  return this.proxyService.forwardTo('catalog', req);
}
```

> **Note:** These routes must be declared **before** the `@Get('products/:id')` route to avoid path conflicts.

---

## 4. Shared Library Changes

### 4.1 New DTO (optional)

Add a search-specific DTO to `shared-lib/src/dto/catalog.dto.ts`:

```typescript
export class ProductSearchDto extends ProductFilterDto {
  @IsOptional()
  @IsString()
  q?: string;

  @IsOptional()
  @IsArray()
  @IsString({ each: true })
  tags?: string[];
}
```

### 4.2 New Event

Add `PRODUCT_DELETED` to `shared-lib/src/events/catalog.events.ts`:

```typescript
export const CATALOG_EVENTS = {
  // ... existing events ...
  PRODUCT_DELETED: 'catalog.product.deleted',
} as const;
```

---

## 5. Storefront Web (Frontend) Changes

### 5.1 API Client

Add search functions to `storefront-web/src/lib/api/products.ts`:

```typescript
export interface SearchResult<T> {
  data: T[];
  meta: { total: number; page: number; limit: number; totalPages: number };
  facets: {
    categories: Array<{ key: string; doc_count: number }>;
    priceRanges: Array<{ key: string; doc_count: number }>;
    tags: Array<{ key: string; doc_count: number }>;
    avgRating: number;
  };
}

/** Full-text search with facets */
export async function searchProducts(params: ProductFilter & { q?: string }): Promise<SearchResult<Product>> {
  const client = getServerClient();
  const res = await client.get('/products/search', { params });
  return res.data as SearchResult<Product>;
}

/** Autocomplete suggestions for the search bar */
export async function autocompleteProducts(q: string): Promise<Pick<Product, 'id' | 'name' | 'price'>[]> {
  const res = await apiClient.get('/products/autocomplete', { params: { q } });
  return res.data;
}
```

### 5.2 Autocomplete Search Bar

Create `storefront-web/src/components/search/SearchBar.tsx`:

```tsx
"use client";

import { useState, useEffect, useRef, useCallback } from 'react';
import { useRouter } from 'next/navigation';
import { autocompleteProducts } from '@/lib/api/products';
import Link from 'next/link';

function useDebounce<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}

export function SearchBar() {
  const router = useRouter();
  const [query, setQuery] = useState('');
  const [suggestions, setSuggestions] = useState<any[]>([]);
  const [isOpen, setIsOpen] = useState(false);
  const wrapperRef = useRef<HTMLDivElement>(null);
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery.length < 2) {
      setSuggestions([]);
      return;
    }
    autocompleteProducts(debouncedQuery).then(setSuggestions);
  }, [debouncedQuery]);

  // Close dropdown on outside click
  useEffect(() => {
    const handleClick = (e: MouseEvent) => {
      if (wrapperRef.current && !wrapperRef.current.contains(e.target as Node)) {
        setIsOpen(false);
      }
    };
    document.addEventListener('mousedown', handleClick);
    return () => document.removeEventListener('mousedown', handleClick);
  }, []);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (query.trim()) {
      router.push(`/products?search=${encodeURIComponent(query)}`);
      setIsOpen(false);
    }
  };

  return (
    <div ref={wrapperRef} className="relative w-full max-w-md">
      <form onSubmit={handleSubmit}>
        <input
          type="text"
          value={query}
          onChange={(e) => { setQuery(e.target.value); setIsOpen(true); }}
          placeholder="Search products..."
          className="w-full rounded-md border px-4 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </form>
      {isOpen && suggestions.length > 0 && (
        <ul className="absolute z-50 mt-1 w-full rounded-md border bg-white shadow-lg">
          {suggestions.map((item) => (
            <li key={item.id}>
              <Link
                href={`/products/${item.id}`}
                onClick={() => setIsOpen(false)}
                className="flex items-center justify-between px-4 py-2 text-sm hover:bg-slate-100"
              >
                <span>{item.name}</span>
                <span className="text-slate-500">${item.price}</span>
              </Link>
            </li>
          ))}
          <li>
            <button
              onClick={handleSubmit}
              className="w-full px-4 py-2 text-left text-sm text-blue-600 hover:bg-slate-50"
            >
              See all results for "{query}"
            </button>
          </li>
        </ul>
      )}
    </div>
  );
}
```

### 5.3 Add SearchBar to Header

Update `storefront-web/src/components/layout/Header.tsx`:

```tsx
import Link from 'next/link';
import { CartIcon } from '../cart/CartIcon';
import { SearchBar } from '../search/SearchBar';

export function Header() {
  return (
    <header className="border-b">
      <div className="mx-auto flex max-w-6xl items-center justify-between gap-4 px-4 py-4">
        <Link href="/" className="text-lg font-semibold">Commerce</Link>
        <SearchBar />
        <nav className="flex items-center gap-4 text-sm text-slate-600">
          <Link href="/products">Products</Link>
          <Link href="/orders">Orders</Link>
          <Link href="/account">Account</Link>
          <CartIcon />
        </nav>
      </div>
    </header>
  );
}
```

### 5.4 Search Facets Sidebar

Create `storefront-web/src/components/search/SearchFacets.tsx`:

```tsx
"use client";

import { useRouter, useSearchParams } from 'next/navigation';

interface FacetBucket {
  key: string;
  doc_count: number;
}

interface Props {
  categories: FacetBucket[];
  priceRanges: FacetBucket[];
  tags: FacetBucket[];
}

export function SearchFacets({ categories, priceRanges, tags }: Props) {
  const router = useRouter();
  const params = useSearchParams();

  const toggleFilter = (key: string, value: string) => {
    const query = new URLSearchParams(params.toString());
    query.set(key, value);
    query.delete('page');
    router.push(`/products?${query.toString()}`);
  };

  return (
    <aside className="w-56 space-y-6 text-sm">
      {categories.length > 0 && (
        <div>
          <h3 className="font-semibold mb-2">Categories</h3>
          <ul className="space-y-1">
            {categories.map((b) => (
              <li key={b.key}>
                <button onClick={() => toggleFilter('category', b.key)}
                  className="text-slate-600 hover:text-black">
                  {b.key} ({b.doc_count})
                </button>
              </li>
            ))}
          </ul>
        </div>
      )}
      {priceRanges.length > 0 && (
        <div>
          <h3 className="font-semibold mb-2">Price</h3>
          <ul className="space-y-1">
            {priceRanges.filter((b) => b.doc_count > 0).map((b) => (
              <li key={b.key}>
                <button onClick={() => toggleFilter('priceRange', b.key)}
                  className="text-slate-600 hover:text-black">
                  {b.key} ({b.doc_count})
                </button>
              </li>
            ))}
          </ul>
        </div>
      )}
      {tags.length > 0 && (
        <div>
          <h3 className="font-semibold mb-2">Tags</h3>
          <div className="flex flex-wrap gap-1">
            {tags.map((b) => (
              <button key={b.key} onClick={() => toggleFilter('tag', b.key)}
                className="rounded-full border px-2 py-0.5 text-xs hover:bg-slate-100">
                {b.key} ({b.doc_count})
              </button>
            ))}
          </div>
        </div>
      )}
    </aside>
  );
}
```

### 5.5 Updated Products Page

Update `storefront-web/src/app/products/page.tsx` to use Elasticsearch search with facets:

```tsx
import { searchProducts } from '@/lib/api/products';
import { ProductGrid } from '@/components/product/ProductGrid';
import { Pagination } from '@/components/ui/Pagination';
import { SearchFacets } from '@/components/search/SearchFacets';

export default async function ProductsPage({
  searchParams,
}: {
  searchParams: Record<string, string | string[] | undefined>;
}) {
  const page = Number(searchParams.page || 1);
  const search = typeof searchParams.search === 'string' ? searchParams.search : undefined;

  const data = await searchProducts({
    page,
    limit: 12,
    q: search,
    categoryId: typeof searchParams.categoryId === 'string' ? searchParams.categoryId : undefined,
  });

  return (
    <div className="flex gap-8">
      <SearchFacets
        categories={data.facets.categories}
        priceRanges={data.facets.priceRanges}
        tags={data.facets.tags}
      />
      <div className="flex-1 space-y-6">
        <div className="flex items-center justify-between">
          <h1 className="text-2xl font-semibold">
            {search ? `Results for "${search}"` : 'Products'}
          </h1>
          <span className="text-sm text-slate-500">{data.meta.total} products</span>
        </div>
        <ProductGrid products={data.data || []} />
        <Pagination page={data.meta.page} totalPages={data.meta.totalPages} basePath="/products" />
      </div>
    </div>
  );
}
```

---

## 6. API Reference

### Search Products

```
GET /products/search?q=wireless+headphones&categoryId=xxx&minPrice=10&maxPrice=200&sortBy=rating&page=1&limit=20
```

**Response:**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Wireless Headphones Pro",
      "description": "...",
      "price": 79.99,
      "categoryName": "Electronics",
      "tags": ["wireless", "bluetooth"],
      "rating": 4.5,
      "_score": 12.34,
      "_highlight": {
        "name": ["<mark>Wireless</mark> <mark>Headphones</mark> Pro"],
        "description": ["Premium <mark>wireless</mark> audio..."]
      }
    }
  ],
  "meta": { "total": 42, "page": 1, "limit": 20, "totalPages": 3 },
  "facets": {
    "categories": [{ "key": "Electronics", "doc_count": 25 }],
    "priceRanges": [{ "key": "$50 - $100", "doc_count": 15 }],
    "tags": [{ "key": "wireless", "doc_count": 30 }],
    "avgRating": 4.2
  }
}
```

### Autocomplete

```
GET /products/autocomplete?q=wire
```

**Response:**
```json
[
  { "id": "uuid-1", "name": "Wireless Headphones Pro", "price": 79.99, "categoryName": "Electronics" },
  { "id": "uuid-2", "name": "Wireless Charger Pad", "price": 29.99, "categoryName": "Accessories" }
]
```

### Reindex (Admin)

```
POST /products/reindex
```

---

## 7. Index Mapping Summary

| Field | ES Type | Purpose |
|-------|---------|---------|
| `name` | `text` (custom analyzer + edge_ngram) | Full-text + autocomplete |
| `description` | `text` (standard) | Full-text search |
| `sku` | `keyword` | Exact match |
| `price` | `float` | Range filters, facets |
| `categoryId` | `keyword` | Filter |
| `categoryName` | `keyword` | Facet aggregation |
| `tags` | `keyword` | Filter + facet |
| `rating` | `float` | Sort + facet |
| `isActive` | `boolean` | Filter (always true for public) |

---

## 8. Data Sync Strategy

| Method | When | Mechanism |
|--------|------|-----------|
| **Dual-write** | Product created/updated/deleted | `ProductsService` calls `SearchService` after DB write |
| **Bulk reindex** | Initial setup or index corruption | `POST /products/reindex` + `SearchSyncCommand.syncAll()` |
| **Event-driven** (future) | Scale beyond single service | Consume `catalog.product.*` events from RabbitMQ in a dedicated indexer worker |

### Failure Handling

- If ES write fails, the DB write has already succeeded — log the error and rely on periodic reindex to fix drift
- Consider adding a retry queue (RabbitMQ dead-letter) for failed index operations in production

---

## 9. Testing

### Manual Testing

```bash
# 1. Start infrastructure
docker compose up -d postgres rabbitmq elasticsearch

# 2. Verify Elasticsearch is running
curl http://localhost:9200/_cluster/health

# 3. Start catalog service
cd catalog-service && npm run start:dev

# 4. Trigger reindex (seed data must exist)
curl -X POST http://localhost:3001/products/reindex

# 5. Search
curl "http://localhost:3001/products/search?q=headphones"

# 6. Autocomplete
curl "http://localhost:3001/products/autocomplete?q=wire"

# 7. Check index stats
curl http://localhost:9200/products/_stats
```

### Verify Index Mapping

```bash
curl http://localhost:9200/products/_mapping?pretty
```

---

## 10. Performance Considerations

| Topic | Recommendation |
|-------|----------------|
| **Index refresh** | Use default 1s refresh interval; don't set `refresh: true` on every write |
| **Pagination** | ES default `max_result_window` is 10,000. For deep pagination, use `search_after` |
| **Memory** | Allocate 512MB–1GB heap for ES in development; 2–4GB in production |
| **Replicas** | Single-node dev uses 0 replicas; production should have ≥1 replica |
| **Fallback** | If ES is down, fall back to the existing PostgreSQL `ILIKE` search |
