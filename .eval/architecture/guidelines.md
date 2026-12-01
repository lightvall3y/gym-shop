# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Mark API route handlers that should not be statically rendered as dynamic.

- `apps/web/app/api/[...path]/route.ts`:

  ```
  export const dynamic = "force-dynamic";
  ```

- `apps/web/app/api/auth/login/route.ts`:

  ```
  export const dynamic = "force-dynamic";
  ```

- `apps/web/app/api/auth/logout/route.ts`:

  ```
  export const dynamic = "force-dynamic";
  ```

- `apps/web/app/api/auth/me/route.ts`:

  ```
  export const dynamic = "force-dynamic";
  ```

- `apps/web/app/api/auth/register/route.ts`:

  ```
  export const dynamic = "force-dynamic";
  ```

## Expose API operations through route handlers with explicit HTTP-method exports, matching the operation’s intent.

- `apps/web/app/api/auth/login/route.ts`:

  ```
  export function POST(request: Request) {
  ```

- `apps/web/app/api/auth/logout/route.ts`:

  ```
  export function POST() {
  ```

- `apps/web/app/api/auth/me/route.ts`:

  ```
  export async function GET() {
  ```

- `apps/web/app/api/auth/register/route.ts`:

  ```
  export function POST(request: Request) {
  ```

## Use explicit TypeScript types for shared context shapes and structured chat messages or events.

- `apps/web/components/auth-provider.tsx`:

  ```
  type AuthContext = {
  ```

- `apps/web/components/chat-widget.tsx`:

  ```
  type Msg = { id: number; role: "user" | "assistant"; text: string; failed?: boolean };
  ```

- `apps/web/components/chat-widget.tsx`:

  ```
  type ChatEvent = { type: "session" | "text" | "tool" | "error" | "done"; text?: string; sessionId?: string };
  ```

## Keep cart persistence keys and quantity limits in named constants rather than scattering those values through cart logic.

- `apps/web/components/cart-provider.tsx`:

  ```
  const LS_KEY = "gs_cart";
  ```

- `apps/web/components/cart-provider.tsx`:

  ```
  const MAX_PER_LINE = 10;
  ```

## Read both the authenticated user and the authentication loading state in UI that depends on session status.

- `apps/web/app/cart/page.tsx`:

  ```
  const { user, loading: authLoading } = useAuth();
  ```

- `apps/web/components/site-header.tsx`:

  ```
  const { user, loading } = useAuth();
  ```
