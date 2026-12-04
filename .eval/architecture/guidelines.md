# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Expose Next.js App Router endpoints with named exports matching the HTTP method.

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

## Mark API route handlers as dynamic when they depend on request-time behavior.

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

## Use default exports for App Router page components.

- `apps/web/app/account/page.tsx`:

  ```
  export default function AccountPage() {
  ```

- `apps/web/app/cart/page.tsx`:

  ```
  export default function CartPage() {
  ```

## Represent chat messages and chat events with explicit TypeScript types.

- `apps/web/components/chat-widget.tsx`:

  ```
  type Msg = { id: number; role: "user" | "assistant"; text: string; failed?: boolean };
  ```

- `apps/web/components/chat-widget.tsx`:

  ```
  type ChatEvent = { type: "session" | "text" | "tool" | "error" | "done"; text?: string; sessionId?: string };
  ```

## Define provider context contracts explicitly and allow the context to be null before a provider supplies a value.

- `apps/web/components/auth-provider.tsx`:

  ```
  type AuthContext = {
  ```

- `apps/web/components/auth-provider.tsx`:

  ```
  const Ctx = createContext<AuthContext | null>(null);
  ```
