# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Implement Next.js API endpoints as route handlers that export the relevant HTTP method; mark handlers dynamic where request-time behavior is required.

- `apps/web/app/api/auth/login/route.ts`:

  ```
  export const dynamic = "force-dynamic";
  ```

- `apps/web/app/api/auth/login/route.ts`:

  ```
  export function POST(request: Request) {
  ```

- `apps/web/app/api/auth/logout/route.ts`:

  ```
  export const dynamic = "force-dynamic";
  ```

- `apps/web/app/api/auth/logout/route.ts`:

  ```
  export function POST() {
  ```

- `apps/web/app/api/auth/me/route.ts`:

  ```
  export const dynamic = "force-dynamic";
  ```

- `apps/web/app/api/auth/me/route.ts`:

  ```
  export async function GET() {
  ```

## Keep server-rendered pages responsible for loading page data, and use asynchronous fetching when assembling data for the rendered view.

- `apps/web/app/page.tsx`:

  ```
  export default async function HomePage() {
  ```

- `apps/web/app/page.tsx`:

  ```
  const [featured, categories] = await Promise.all([
  ```

- `apps/web/app/products/[slug]/page.tsx`:

  ```
  async function getProduct(slug: string): Promise<ProductDetail | null> {
  ```

- `apps/web/app/products/[slug]/page.tsx`:

  ```
  const res = await fetch(`${API_URL}/api/products/${encodeURIComponent(slug)}`, { cache: "no-store" });
  ```

## Build reusable UI features as focused components that receive their required data through typed props.

- `apps/web/components/add-to-cart.tsx`:

  ```
  export function AddToCart({ product }: { product: ProductDetail }) {
  ```

- `apps/web/components/product-card.tsx`:

  ```
  export function ProductCard({ product }: { product: ProductSummary }) {
  ```
