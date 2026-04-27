# 🔩 PROJECT_REWIRE.md

> **Single source of truth for refactoring this Next.js + Prisma + PostgreSQL project into senior-grade architecture, security, performance, and code quality.**
>
> Stack: **Next.js (App Router) · TypeScript (strict) · Prisma · PostgreSQL · pnpm**
>
> Audience: AI coding agents (Claude Code, Cursor, Copilot, etc.) and human reviewers.
> Voice: Imperative. Rules > suggestions. Code > prose.

---

## 0. How to use this document (READ FIRST — for the AI agent)

1. **Treat every "MUST", "MUST NOT", "NEVER", and "ALWAYS" as load-bearing.** They override your defaults.
2. **Order of operations is fixed.** Do `§19. Refactor Procedure` phase-by-phase. Do not skip ahead. A later phase assumes the earlier phase is green.
3. **When you change a file, you own the consequences.** Update callers, update tests, update types. Half-refactors are forbidden.
4. **If a rule conflicts with the existing code, the rule wins.** The existing code is what we are fixing.
5. **Ask the human only when:** (a) a destructive migration loses data, (b) a public API contract changes, (c) two rules genuinely conflict, (d) an external secret/credential is needed. Otherwise: do the work.
6. **No silent skips.** If you cannot apply a rule to a file, leave a `// REWIRE-TODO: <reason>` comment and list it in the final report.
7. **Definition of done for any task:** `pnpm typecheck && pnpm lint && pnpm test && pnpm build` is green AND the changed files conform to every rule in this document.

---

## 1. North-Star Invariants (NEVER violate these)

These are the twelve rules that must hold at every commit, in every file, forever.

1. **`any` is banned.** `unknown` + narrowing, or a real type. Lint rule: `@typescript-eslint/no-explicit-any: error`.
2. **No `process.env.*` access outside `src/env.ts` / `src/env.client.ts`.** All env reads go through a Zod-validated config object.
3. **No untrusted input reaches the domain layer unvalidated.** Every HTTP boundary (Route Handler, Server Action, `middleware.ts`) parses input through Zod before anything else.
4. **No raw SQL except in `src/server/db/raw/*.ts`** with a justifying comment, parameterized inputs, and an integration test.
5. **No business logic in Route Handlers, Server Actions, or pages.** They orchestrate; they do not decide. Logic lives in `src/server/core/usecases/*`.
6. **No `useEffect` for data fetching in client components.** Use Server Components, Server Actions, or TanStack Query.
7. **No default exports from `.ts`/`.tsx` files** except: Next.js convention files (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, `route.ts`, `default.tsx`, `template.tsx`, `middleware.ts`, `instrumentation.ts`).
8. **No barrel files (`index.ts` re-exports)** except at clearly defined module boundaries documented in §2. They break tree-shaking and create import cycles.
9. **No `console.*` in committed code.** Use the logger.
10. **No secrets, tokens, or PII in logs, errors, URLs, or git history.** Redact at the logger level, not at call sites.
11. **No N+1 queries.** If a loop performs a query, it is a bug. Use `include`/`select`, batch queries, or DataLoader.
12. **Every Prisma model has `id`, `createdAt`, `updatedAt`.** Soft-deletable models also have `deletedAt`. Concurrency-sensitive models have `version Int @default(0)`.

---

## 2. Project topology (single Next.js app, strict layering)

```
.
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── src/
│   ├── app/                          # Next.js routes — UI + Route Handlers
│   │   ├── (marketing)/              # public site routes
│   │   ├── (app)/                    # authenticated app routes
│   │   │   └── _actions/             # Server Actions colocated by feature
│   │   ├── api/                      # Route Handlers (REST surface)
│   │   │   └── v1/
│   │   ├── layout.tsx
│   │   ├── error.tsx
│   │   └── not-found.tsx
│   │
│   ├── server/                       # SERVER-ONLY. First line of every file: import "server-only";
│   │   ├── core/                     # Pure domain. No framework imports allowed here.
│   │   │   ├── domain/               # entities, value objects, domain errors
│   │   │   ├── usecases/             # one file per use-case: verb-noun.usecase.ts
│   │   │   └── ports/                # interfaces (repositories, clock, mailer, ...)
│   │   ├── infrastructure/           # adapters that implement ports
│   │   │   ├── repositories/         # Prisma-backed repositories
│   │   │   ├── mailer/
│   │   │   ├── queue/
│   │   │   └── storage/
│   │   ├── db/                       # Prisma client singleton + raw query escape hatch
│   │   │   ├── client.ts
│   │   │   └── raw/
│   │   ├── auth/                     # session, password hashing, RBAC policies
│   │   ├── http/                     # defineRoute factory, error mapper, rate limit
│   │   ├── observability/            # logger, telemetry, request context
│   │   ├── cache/                    # tag registry + invalidation helpers
│   │   └── container.ts              # composition root (manual DI)
│   │
│   ├── shared/                       # SHARED between server and client
│   │   ├── contracts/                # Zod schemas (request/response/DTOs/events)
│   │   ├── result.ts                 # Result<T,E> helpers
│   │   └── errors/                   # serializable error codes (no Error subclasses here)
│   │
│   ├── components/                   # React components
│   │   ├── ui/                       # primitives (shadcn-derived)
│   │   └── features/                 # feature-scoped composites
│   │
│   ├── lib/                          # tiny client/server-safe utilities (cn, dates, formatters)
│   ├── env.ts                        # validated server env
│   ├── env.client.ts                 # validated client env (NEXT_PUBLIC_*)
│   └── middleware.ts                 # edge middleware (headers, auth gating)
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/
│   ├── adr/                          # Architecture Decision Records
│   └── runbooks/
├── .github/workflows/
├── package.json
├── tsconfig.json
└── PROJECT_REWIRE.md                 # this file
```

**Boundary rules (enforced by `eslint-plugin-import` `no-restricted-paths`):**

- `src/server/core/**` MUST NOT import from `next`, `react`, `@prisma/client`, `src/server/db/**`, `src/server/infrastructure/**`, or `src/components/**`. It depends only on `src/shared/**` and Node built-ins.
- `src/server/infrastructure/**` and `src/server/db/**` MAY import from `src/server/core/**` and `src/shared/**`. They implement ports defined in core.
- `src/server/**` MUST start every file with `import "server-only";`. CI fails if a server module ends up in the client bundle.
- `src/shared/**` MUST be runtime-neutral: no Node-only or browser-only imports. Only `zod` and pure TS.
- `src/components/**` (client components especially) MUST NOT import from `src/server/**`.
- `src/app/**/page.tsx` and `src/app/**/route.ts` MAY import from `src/server/**` and `src/shared/**` but MUST NOT contain business logic — see §5 and §6.

**No deep imports across module boundaries.** Inside a module (e.g. within `src/server/core/usecases`) deep imports are fine. Cross-module access goes through the module's documented entry points.

---

## 3. TypeScript discipline

### 3.1 `tsconfig.json`

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "jsx": "preserve",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": true,
    "exactOptionalPropertyTypes": true,
    "useUnknownInCatchVariables": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "forceConsistentCasingInFileNames": true,
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": {
      "@/*": ["./src/*"],
      "@/server/*": ["./src/server/*"],
      "@/shared/*": ["./src/shared/*"]
    }
  },
  "include": ["next-env.d.ts", "src/**/*", "tests/**/*", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

Every option here is mandatory. `noUncheckedIndexedAccess` alone catches a class of production bugs.

### 3.2 Patterns (use these; reject deviations)

**Branded types** for IDs and primitive-shaped values that are not interchangeable:

```ts
type Brand<T, B> = T & { readonly __brand: B };
export type UserId    = Brand<string, "UserId">;
export type OrderId   = Brand<string, "OrderId">;
export type EmailAddr = Brand<string, "EmailAddr">;

export const UserId = (s: string): UserId => s as UserId;
```

A function that takes a `UserId` cannot be passed an `OrderId`, even though both are strings.

**Discriminated unions** for results, not booleans + optional fields:

```ts
// ❌ BAD
type Result = { ok: boolean; value?: User; error?: string };

// ✅ GOOD
type Result =
  | { ok: true;  value: User }
  | { ok: false; error: DomainError };
```

**Exhaustiveness** in switches:

```ts
function handle(e: DomainEvent) {
  switch (e.type) {
    case "user.created": return onCreated(e);
    case "user.deleted": return onDeleted(e);
    default: {
      const _exhaustive: never = e;
      throw new Error(`Unhandled event: ${(_exhaustive as { type: string }).type}`);
    }
  }
}
```

**`satisfies` over type assertion:**

```ts
// ❌ const config = {...} as Config;          // can hide missing fields
// ✅ const config = {...} satisfies Config;   // verifies shape, keeps literal types
```

**`as const`** for static config and route maps. **`readonly`** for arrays and tuples that must not mutate.

**Never** use `!` (non-null assertion) outside test code. Narrow with a guard or throw with a real error.

---

## 4. Domain modeling (`src/server/core`)

### 4.1 Layering

```
Route Handler / Server Action / page  ──►  use-case  ──►  domain entity / value object
       (src/app)                           (core)                  (core)
                                              │
                                              └──►  port (interface) ──► adapter
                                                                          (db, http, mail, queue)
```

- **Entities** encapsulate state + invariants. Constructors are `private`; create via `static create(...)` or `static fromPersistence(...)`.
- **Value objects** are immutable, equality by value, validated in their constructor (e.g. `EmailAddr.parse("...")`).
- **Use-cases** are single-purpose classes/functions. One file = one use-case. Naming: `verb-noun.usecase.ts`.
- **Ports** are interfaces declared in `core/ports/`. Adapters live in `src/server/infrastructure/` (or `src/server/db/`) and implement them.

### 4.2 Use-case shape (mandatory)

```ts
// src/server/core/usecases/register-user.usecase.ts
import type { UserRepository } from "../ports/user.repository";
import type { PasswordHasher } from "../ports/password-hasher";
import type { Clock }          from "../ports/clock";
import { User }                from "../domain/user.entity";
import { EmailAlreadyTaken }   from "../domain/errors";
import type { Result }         from "@/shared/result";
import { ok, err }             from "@/shared/result";

export interface RegisterUserInput  { email: string; password: string }
export interface RegisterUserOutput { userId: string }

export class RegisterUserUseCase {
  constructor(
    private readonly users: UserRepository,
    private readonly hasher: PasswordHasher,
    private readonly clock: Clock,
  ) {}

  async execute(
    input: RegisterUserInput,
  ): Promise<Result<RegisterUserOutput, EmailAlreadyTaken>> {
    const existing = await this.users.findByEmail(input.email);
    if (existing) return err(new EmailAlreadyTaken(input.email));

    const passwordHash = await this.hasher.hash(input.password);
    const user = User.create({ email: input.email, passwordHash, now: this.clock.now() });

    await this.users.save(user);
    return ok({ userId: user.id });
  }
}
```

Notes:
- No HTTP, no Prisma, no `Date.now()`, no `console`. **All side effects flow through ports.** This is what makes use-cases unit-testable in milliseconds.
- Errors are typed and returned, not thrown.

### 4.3 Errors

```ts
// src/server/core/domain/errors.ts
export abstract class DomainError extends Error {
  abstract readonly code: string;
  constructor(message: string) { super(message); this.name = this.constructor.name; }
}

export class EmailAlreadyTaken extends DomainError {
  readonly code = "EMAIL_ALREADY_TAKEN";
  constructor(email: string) { super(`Email already taken: ${email}`); }
}
```

Domain errors carry a stable `code` (string literal). HTTP layer maps `code` → HTTP status. UI layer maps `code` → translation key. **Never** show `error.message` to end users.

### 4.4 Composition root

A single `src/server/container.ts` wires concrete adapters to ports and exposes ready-to-use use-cases. App code imports from the container — never directly from `infrastructure`.

```ts
// src/server/container.ts
import "server-only";
import { prisma } from "@/server/db/client";
import { PrismaUserRepository }   from "@/server/infrastructure/repositories/prisma-user.repository";
import { Argon2PasswordHasher }   from "@/server/infrastructure/crypto/argon2-password-hasher";
import { SystemClock }            from "@/server/infrastructure/clock/system-clock";
import { RegisterUserUseCase }    from "@/server/core/usecases/register-user.usecase";

const usersRepo  = new PrismaUserRepository(prisma);
const hasher     = new Argon2PasswordHasher();
const clock      = new SystemClock();

export const container = {
  usecases: {
    registerUser: new RegisterUserUseCase(usersRepo, hasher, clock),
  },
} as const;
```

In tests, build a separate container with in-memory adapters. Do not mock the production container.

---

## 5. Next.js (App Router) — UI + BFF

### 5.1 Defaults

- App Router only. **No Pages Router.**
- Every component is a **Server Component by default**. Add `"use client"` only when you need state, effects, refs, browser APIs, or event handlers.
- File conventions: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, `route.ts` — exactly as Next.js documents them.
- Routing groups `(group)/` for organization; private folders `_internal/` for non-routes.

### 5.2 Server vs Client component rules

| Concern                                  | Where it goes                       |
|------------------------------------------|-------------------------------------|
| Data fetching                            | Server Component or Server Action   |
| Reading cookies / headers                | Server only                         |
| Talking to DB or auth                    | Server only                         |
| Forms                                    | Server Action + RHF on client       |
| Mutations triggered by user              | Server Action (preferred) or Route Handler |
| Local UI state (`useState`)              | Client                              |
| Animations, charts, drag-drop            | Client (lazy-loaded)                |
| `localStorage` / `window` / `document`   | Client                              |

**Client components MUST NOT import server-only modules.** Use `import "server-only"` in any module that must never ship to the browser, and `import "client-only"` in client-only modules. CI fails if a server-only module ends up in the client bundle.

### 5.3 When to use Server Action vs Route Handler

Both run on the server. Pick by intent:

| Use Server Action when…                                       | Use Route Handler when…                                          |
|---------------------------------------------------------------|------------------------------------------------------------------|
| The caller is your own UI                                     | The caller is a third party, mobile app, webhook, or cron        |
| You want progressive enhancement (works without JS)           | You need a stable REST surface with versioning                   |
| You want automatic CSRF protection via Origin/Host check      | You need fine-grained HTTP semantics (status codes, streaming)   |
| You'll revalidate cache tags inline                           | You need to expose OpenAPI                                       |

Default to Server Actions for the app's own UI; expose Route Handlers only for cross-system integration.

### 5.4 Caching directives (be explicit, always)

Next.js caching is powerful and dangerous. Every fetch and route MUST declare its caching intent.

```ts
// Static, revalidated every 60s
export const revalidate = 60;

// Always dynamic
export const dynamic = "force-dynamic";

// Per-fetch
const data = await fetch(url, { next: { revalidate: 60, tags: ["product"] } });

// On-demand invalidation after a mutation
import { revalidateTag, revalidatePath } from "next/cache";
revalidateTag("product");
```

**Rule:** if you write a Server Action or Route Handler that mutates data, you MUST call `revalidateTag` or `revalidatePath` for every read path that the mutation invalidates. Tags live in a single registry — see §11.1.

### 5.5 Server Actions — the canonical shape

```ts
// src/app/(app)/products/_actions/create-product.ts
"use server";
import { revalidateTag } from "next/cache";
import { requireSession } from "@/server/auth/session";
import { container }      from "@/server/container";
import { CreateProductBody } from "@/shared/contracts/products";
import { CACHE_TAGS }     from "@/server/cache/tags";

export async function createProduct(formData: FormData) {
  const session = await requireSession();                               // 1. authenticate
  const parsed  = CreateProductBody.parse(Object.fromEntries(formData));// 2. validate
  const result  = await container.usecases.createProduct.execute({     // 3. delegate
    actorId: session.userId, ...parsed,
  });
  if (!result.ok) return { ok: false as const, code: result.error.code };
  revalidateTag(CACHE_TAGS.products);                                   // 4. invalidate
  return { ok: true as const, id: result.value.id };
}
```

Rules:
- First line: `"use server"`.
- Step 1 — **authenticate**.
- Step 2 — **validate** with Zod.
- Step 3 — **delegate** to a use-case.
- Step 4 — **revalidate** affected tags.
- Return a serializable, discriminated result. Never throw to the client except for `notFound()` / `redirect()`.

### 5.6 Forms

Use `react-hook-form` + `@hookform/resolvers/zod`. The same Zod schema lives in `src/shared/contracts/` and is used by both client (resolver) and Server Action (validator). One source of truth.

### 5.7 Streaming & Suspense

- Wrap slow data in `<Suspense fallback={<Skeleton />}>`.
- Co-locate `loading.tsx` per route.
- Co-locate `error.tsx` per route. It MUST log to the logger and offer a `reset()` action.
- Use Partial Prerendering once stable in your Next.js version.

### 5.8 Metadata, SEO, accessibility

- Every page exports `generateMetadata` (not static `metadata`) so OG/title can use route params.
- All images via `next/image`. Width/height required. `alt` required (lint enforced).
- All fonts via `next/font`. No external `<link rel="stylesheet">` for fonts.
- Lighthouse CI runs in PR. Budgets: Performance ≥ 90, Accessibility ≥ 95, Best Practices ≥ 95, SEO ≥ 95.

### 5.9 Client state

- **Server state on the client** → TanStack Query. Cache key = the same key your Server Action revalidates.
- **URL state** → `nuqs` (typed search params). Never `useState` for things that should survive a refresh.
- **Local UI state** → `useState` / `useReducer`.
- **Global UI state** → Zustand if and only if the state crosses three+ unrelated components. Otherwise lift.
- **Forbidden:** Redux, MobX, React Context for derived state.

### 5.10 Styling

- Tailwind CSS. Design tokens centralized in `tailwind.config.ts`.
- Component primitives via `shadcn/ui` (copied into `src/components/ui`, not installed as a package).
- `cn()` helper (clsx + tailwind-merge) for conditional classes.
- No inline styles except for dynamic values that cannot be expressed in Tailwind.

---

## 6. Route Handlers — `src/app/api/**/route.ts`

Use Route Handlers for the REST surface (third parties, mobile, webhooks). The app's own UI uses Server Actions (§5.5).

### 6.1 The one true handler factory

Do **not** write Route Handlers by hand. Wrap them in a single factory that bakes in auth, validation, rate limiting, and error mapping.

```ts
// src/server/http/define-route.ts
import "server-only";
import { NextRequest, NextResponse } from "next/server";
import { ZodError, type ZodTypeAny, type z } from "zod";
import { requireSession, type Session } from "@/server/auth/session";
import { rateLimit } from "@/server/http/rate-limit";
import { toApiError } from "@/server/http/error-mapper";
import { newRequestId, withCtx } from "@/server/observability/context";

interface Opts<B extends ZodTypeAny, Q extends ZodTypeAny, P extends ZodTypeAny> {
  auth?: "required" | "optional" | "none";
  body?: B;
  query?: Q;
  params?: P;
  rateLimit?: { points: number; durationSec: number };
  idempotent?: boolean; // set true on POST/PUT/PATCH/DELETE that should accept Idempotency-Key
}

type AuthFor<A extends Opts<never, never, never>["auth"]> =
  A extends "none" ? null : A extends "optional" ? Session | null : Session;

export function defineRoute<
  B extends ZodTypeAny = ZodTypeAny,
  Q extends ZodTypeAny = ZodTypeAny,
  P extends ZodTypeAny = ZodTypeAny,
>(
  opts: Opts<B, Q, P>,
  handler: (ctx: {
    req: NextRequest;
    body: B extends ZodTypeAny ? z.infer<B> : undefined;
    query: Q extends ZodTypeAny ? z.infer<Q> : undefined;
    params: P extends ZodTypeAny ? z.infer<P> : undefined;
    session: AuthFor<typeof opts.auth>;
  }) => Promise<unknown>,
) {
  return async (req: NextRequest, route: { params: Promise<Record<string, string>> }) => {
    const requestId = req.headers.get("x-request-id") ?? newRequestId();
    return withCtx({ requestId }, async () => {
      try {
        if (opts.rateLimit) await rateLimit(req, opts.rateLimit);

        const session = (opts.auth === "none"
          ? null
          : await requireSession(req, opts.auth ?? "required")) as AuthFor<typeof opts.auth>;

        const body   = opts.body   ? opts.body.parse(await req.json().catch(() => ({}))) : undefined;
        const query  = opts.query  ? opts.query.parse(Object.fromEntries(req.nextUrl.searchParams)) : undefined;
        const params = opts.params ? opts.params.parse(await route.params) : undefined;

        const result = await handler({ req, body: body as never, query: query as never, params: params as never, session });
        return NextResponse.json(result, { headers: { "x-request-id": requestId } });
      } catch (e) {
        return toApiError(e, requestId);
      }
    });
  };
}
```

Now every route is uniform:

```ts
// src/app/api/v1/users/route.ts
import { defineRoute } from "@/server/http/define-route";
import { CreateUserBody } from "@/shared/contracts/users";
import { container } from "@/server/container";

export const POST = defineRoute(
  { auth: "required", body: CreateUserBody, rateLimit: { points: 5, durationSec: 60 }, idempotent: true },
  async ({ body, session }) => {
    const result = await container.usecases.createUser.execute({ actorId: session.userId, ...body });
    if (!result.ok) throw result.error;
    return { id: result.value.id };
  },
);
```

```ts
// src/app/api/v1/users/[id]/route.ts
import { z } from "zod";
import { defineRoute } from "@/server/http/define-route";
import { container } from "@/server/container";

const Params = z.object({ id: z.string().uuid() });

export const GET = defineRoute(
  { auth: "required", params: Params },
  async ({ params, session }) => {
    const result = await container.usecases.getUser.execute({ actorId: session.userId, userId: params.id });
    if (!result.ok) throw result.error;
    return result.value;
  },
);
```

### 6.2 Versioning

All public REST routes live under `/api/v1/...`. Breaking changes ship under `/api/v2/...`. Both versions run in parallel until the deprecation date in the ADR.

### 6.3 Webhooks

- Verify signatures **before** parsing the body. Use a signature-aware helper that reads the raw body once.
- Webhooks are idempotent: store `(provider, event_id)` for 90 days; reject duplicates.
- Webhook handlers respond `200` quickly and enqueue work. Do not do heavy lifting inline.

### 6.4 Edge runtime

- Default to **Node**. Move to **Edge** only for: geo-aware redirects, A/B routing, lightweight auth/header checks. Edge has no `node:*` modules and limited DB connectivity (use the Prisma Data Proxy / Accelerate or skip the DB at the edge).

---

## 7. Database: PostgreSQL + Prisma — `prisma/` and `src/server/db`

### 7.1 Schema conventions

```prisma
// prisma/schema.prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["postgresqlExtensions", "fullTextSearchPostgres"]
}

datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  directUrl  = env("DIRECT_DATABASE_URL")            // used by `prisma migrate` when DATABASE_URL points at a pooler
  extensions = [pgcrypto, citext, pg_trgm]
}

model User {
  id           String     @id @default(dbgenerated("gen_random_uuid()")) @db.Uuid
  email        String     @unique @db.Citext
  passwordHash String     @map("password_hash")
  status       UserStatus @default(ACTIVE)
  version      Int        @default(0)                 // optimistic concurrency

  createdAt    DateTime   @default(now())            @map("created_at") @db.Timestamptz(6)
  updatedAt    DateTime   @updatedAt                 @map("updated_at") @db.Timestamptz(6)
  deletedAt    DateTime?                             @map("deleted_at") @db.Timestamptz(6)

  orders       Order[]

  @@index([status, createdAt(sort: Desc)])
  @@index([deletedAt])                                // partial-index candidate; see §7.2
  @@map("users")
}

enum UserStatus {
  ACTIVE
  SUSPENDED
  DELETED
}
```

**Mandatory rules:**

- **Table names:** `snake_case`, plural. `@@map("users")`.
- **Column names:** `snake_case`. `@map("password_hash")`.
- **TS field names:** `camelCase`. The mapping is one-way at the schema layer; application code stays idiomatic.
- **Primary keys:** UUIDv7 if available (`uuid_generate_v7()` from an extension) else `gen_random_uuid()` (UUIDv4). **Never** auto-increment ints for public-facing IDs (enumeration leaks). Internal-only join tables MAY use compound PKs.
- **Timestamps:** `Timestamptz(6)`. Always store UTC. Never `Timestamp` (no tz).
- **Booleans:** named affirmatively (`isActive`, not `notDisabled`).
- **Money:** `Decimal @db.Decimal(19,4)` — never `Float`. Always store the smallest unit (cents) if the currency is fixed.
- **Strings with case-insensitive equality (emails, usernames):** `@db.Citext`.
- **Enums:** Postgres enums via Prisma, named in `SCREAMING_SNAKE`. For enums that change often, use a lookup table instead.
- **Foreign keys:** every relation MUST declare `onDelete` and `onUpdate` explicitly. Default is silent and dangerous.
- **Soft delete:** `deletedAt` nullable timestamp. All read queries filter `deletedAt: null` via a Prisma extension (see §7.5).
- **Optimistic concurrency:** `version Int @default(0)` on aggregates; updates check + increment.

### 7.2 Indexing rules

Indexes are not free. Add an index only when at least one of these holds:

1. The column is a foreign key.
2. The column appears in a `WHERE`, `ORDER BY`, or `JOIN` of a hot-path query.
3. A `@@unique` is required for correctness.

**Composite index column order:** equality predicates first, then range predicates, then sort columns. Wrong order = scan.

**Partial indexes** for soft-deleted tables (huge win):

```sql
-- migrations/.../migration.sql
CREATE INDEX users_active_email_idx ON users (email) WHERE deleted_at IS NULL;
CREATE INDEX users_active_status_created_idx
  ON users (status, created_at DESC) WHERE deleted_at IS NULL;
```

**Trigram indexes** for `ILIKE '%foo%'`:

```sql
CREATE INDEX products_name_trgm_idx ON products USING gin (name gin_trgm_ops);
```

**Full-text search:** generated `tsvector` column + GIN index, populated by a Postgres trigger or `GENERATED ALWAYS`. Never compute `to_tsvector` per query.

**Every new index ships with `EXPLAIN (ANALYZE, BUFFERS)` output in the PR description**, before and after, on a realistic dataset.

### 7.3 Migrations

- `prisma migrate dev` for local; `prisma migrate deploy` in CI/CD.
- Migrations are **append-only** once merged. Never edit a merged migration.
- **Destructive migrations** (drop column, change type, rename) follow the **expand → migrate data → contract** pattern over at least two deploys. Never drop in the same deploy that introduces the replacement.
- Long-running migrations (index creation on large tables) use `CREATE INDEX CONCURRENTLY` in a hand-edited SQL migration.
- Every migration has a name in `kebab-case` describing intent: `20260101120000_add_user_status_index/`.

### 7.4 Prisma client (singleton)

```ts
// src/server/db/client.ts
import "server-only";
import { PrismaClient } from "@prisma/client";
import { env } from "@/env";

const make = () => new PrismaClient({
  log: env.NODE_ENV === "production"
    ? [{ emit: "event", level: "error" }]
    : [{ emit: "event", level: "query" }, { emit: "event", level: "error" }],
  errorFormat: "minimal",
});

declare global { var __prisma: PrismaClient | undefined; }
export const prisma = globalThis.__prisma ?? make();
if (env.NODE_ENV !== "production") globalThis.__prisma = prisma;
```

**Connection pooling:** in serverless (Vercel, AWS Lambda) the client MUST go through PgBouncer (transaction mode) or Prisma Accelerate. `DATABASE_URL` points at the pooler; `DIRECT_DATABASE_URL` (used only by `prisma migrate`) points at the primary.

### 7.5 Query patterns

**Select only what you need** — `select` is mandatory on hot paths:

```ts
// ❌ leaks fields, slower
await prisma.user.findUnique({ where: { id } });

// ✅
await prisma.user.findUnique({
  where: { id },
  select: { id: true, email: true, status: true },
});
```

**Avoid N+1 with `include` or batched `findMany`:**

```ts
// ❌
const users = await prisma.user.findMany();
for (const u of users) u.orders = await prisma.order.findMany({ where: { userId: u.id } });

// ✅
const users = await prisma.user.findMany({ include: { orders: true } });
```

**Cursor pagination, never offset for large tables:**

```ts
const page = await prisma.order.findMany({
  where: { userId, deletedAt: null },
  orderBy: [{ createdAt: "desc" }, { id: "desc" }],
  take: 21,
  ...(cursor && { cursor: { id: cursor }, skip: 1 }),
});
const nextCursor = page.length > 20 ? page.pop()!.id : null;
```

**Transactions** wrap multi-step writes. Use `prisma.$transaction` with **interactive** transactions for read-then-write logic; pass `isolationLevel: "Serializable"` when correctness depends on snapshot consistency. Set a `maxWait` and `timeout`.

**Optimistic concurrency:**

```ts
const updated = await prisma.user.updateMany({
  where: { id, version: expectedVersion },
  data:  { ...patch, version: { increment: 1 } },
});
if (updated.count === 0) throw new ConcurrencyConflict(id);
```

**Soft-delete extension** (apply once, globally, in `client.ts`):

```ts
prisma.$extends({
  query: {
    $allModels: {
      async findMany ({ args, query }) { args.where = { deletedAt: null, ...args.where }; return query(args); },
      async findFirst({ args, query }) { args.where = { deletedAt: null, ...args.where }; return query(args); },
      // …extend findUnique, count, aggregate similarly
    },
  },
});
```

Hard-delete is reserved for compliance (GDPR erasure) and uses a dedicated repository method.

### 7.6 Audit log

A single `audit_events` table captures who did what, when, on which entity, with `actor_id`, `entity_type`, `entity_id`, `action`, `before` (jsonb), `after` (jsonb), `request_id`, `created_at`. Writes flow through a Prisma extension on `update`/`delete`. PRs that add a new mutating use-case MUST verify an audit event is emitted (test gate).

### 7.7 Forbidden

- ❌ `prisma.$queryRawUnsafe` — outright banned.
- ❌ `prisma.$queryRaw` outside `src/server/db/raw/*.ts` and without a justifying comment + integration test.
- ❌ Importing `@prisma/client` outside `src/server/db/**` and `src/server/infrastructure/**`. The rest of the app talks to repositories, not the client.
- ❌ Reading `process.env.DATABASE_URL` outside `src/env.ts`.

---

## 8. API contract & validation — `src/shared/contracts`

### 8.1 One schema, both sides

For every endpoint and Server Action, define request and response Zod schemas in `src/shared/contracts/<resource>.ts`. **Never** duplicate them between client form validation and server validation.

```ts
// src/shared/contracts/users.ts
import { z } from "zod";

export const CreateUserBody = z.object({
  email:    z.string().trim().toLowerCase().email(),
  password: z.string().min(12).max(128),
  name:     z.string().trim().min(1).max(120),
});
export type CreateUserBody = z.infer<typeof CreateUserBody>;

export const UserDTO = z.object({
  id:        z.string().uuid(),
  email:     z.string().email(),
  name:      z.string(),
  createdAt: z.string().datetime(),
});
export type UserDTO = z.infer<typeof UserDTO>;

export const ApiErrorBody = z.object({
  error: z.object({
    code:      z.string(),
    message:   z.string(),
    details:   z.unknown().optional(),
    requestId: z.string(),
  }),
});
export type ApiErrorBody = z.infer<typeof ApiErrorBody>;
```

### 8.2 Error envelope

Every error response, everywhere, looks exactly like `ApiErrorBody`. The HTTP status code reflects the kind of error, but the body shape is uniform.

| Domain code                | HTTP |
|---------------------------|------|
| `UNAUTHENTICATED`         | 401  |
| `FORBIDDEN`               | 403  |
| `NOT_FOUND`               | 404  |
| `VALIDATION_FAILED`       | 422  |
| `CONFLICT`                | 409  |
| `RATE_LIMITED`            | 429  |
| `<any other domain code>` | 400  |
| `INTERNAL`                | 500  |

The mapping is centralized in `src/server/http/error-mapper.ts`. Adding a new domain error means adding a single entry.

### 8.3 Pagination

Cursor-based, always:

```ts
export const Page = <T extends z.ZodTypeAny>(item: T) => z.object({
  items: z.array(item),
  nextCursor: z.string().nullable(),
});
```

Offset pagination is allowed only for admin tools backed by datasets ≤ 10k rows, and must be explicitly justified in the PR.

### 8.4 Idempotency

Every state-mutating Route Handler accepts an `Idempotency-Key` header (UUID). The server stores `(key, request_hash, response)` for 24h in an `idempotency_keys` Postgres table and returns the stored response on replay. Server Actions tied to forms get idempotency for free via React's action dedupe; for sensitive flows (payments) wrap the use-case in the same idempotency check.

### 8.5 Rate limiting

Per-route limits declared in the handler (see §6.1). Backed by Redis (`rate-limiter-flexible`) — or by a Postgres-backed token-bucket if Redis is not provisioned. Keys: `rl:<route>:<userId|ip>`. On 429, set `Retry-After`.

### 8.6 OpenAPI (optional but recommended)

If the REST surface is consumed by external clients, generate OpenAPI from Zod via `zod-to-openapi`. Commit `openapi.json` and serve at `/api/v1/openapi.json`. Generate clients — never hand-write them. If the only consumer is your own UI (using Server Actions), skip OpenAPI.

---

## 9. Authentication & authorization — `src/server/auth`

### 9.1 Sessions over JWTs (default)

- **Server-side sessions** stored in Redis (or Postgres for low-traffic apps), indexed by an opaque `sessionId` cookie.
- Cookie attributes: `HttpOnly; Secure; SameSite=Lax; Path=/`. `__Host-` prefix on the cookie name in production.
- Sliding expiration: 30 days idle, 90 days absolute. Rotate `sessionId` on privilege change (login, password change, role grant).
- JWTs only for short-lived, audience-restricted service tokens (e.g. signed download URLs).
- Use `next/headers` `cookies()` API to read/write — never roll your own.

### 9.2 Passwords

- **Argon2id** (`argon2` package). Parameters: `memoryCost: 19456, timeCost: 2, parallelism: 1` minimum; tune with the maintainer's benchmark on the target host.
- **Never** bcrypt for new code. Never SHA-anything. Never roll your own.
- Password input: minimum 12 chars, no max within reason (128). Check against the HIBP k-anonymity API on registration and password change. Reject if pwned.
- On login, run a constant-time hash even when the user does not exist (timing attack mitigation).

### 9.3 CSRF

- **Server Actions** are protected by Next.js's built-in Origin/Host check — verify it is enabled and unmodified.
- **Route Handlers** that accept cookies and mutate state require either a same-site assertion (the default `SameSite=Lax` cookie) plus an explicit Origin/Referer check, or a double-submit CSRF token. Helper lives in `src/server/auth/csrf.ts`.
- `SameSite=Strict` is preferred where practical.

### 9.4 Authorization (RBAC + policies)

```ts
// src/server/auth/policies.ts
import "server-only";
import type { Session } from "./session";
import type { Order }   from "@/server/core/domain/order.entity";
import { Forbidden }    from "@/server/core/domain/errors";

export const policies = {
  "order.read":   (s: Session, o: Order) => s.userId === o.ownerId || s.role === "admin",
  "order.cancel": (s: Session, o: Order) => s.userId === o.ownerId && o.status === "PENDING",
} as const;

export function authorize<K extends keyof typeof policies>(
  policy: K, session: Session, resource: Parameters<(typeof policies)[K]>[1],
) {
  if (!(policies[policy] as (s: Session, r: unknown) => boolean)(session, resource)) {
    throw new Forbidden(policy);
  }
}
```

- **Authorization is server-side only.** Client-side checks exist purely to hide UI; they are never load-bearing.
- Every use-case that touches a resource calls `authorize(...)` before the side effect.
- Roles: `admin`, `member`, `guest` (extend in ADR). Multi-tenant apps add an explicit `tenantId` predicate to every query — enforce via a Prisma extension that injects it from the session.

### 9.5 Multi-factor

TOTP (RFC 6238) via `otplib`. Recovery codes: 10 single-use, hashed at rest. Add WebAuthn for phishing-resistant 2FA when the threat model warrants it.

---

## 10. Security hardening (OWASP Top 10 baseline)

### 10.1 HTTP headers (set globally in `middleware.ts`)

```
Strict-Transport-Security:    max-age=63072000; includeSubDomains; preload
Content-Security-Policy:      <strict per-app policy with nonces — no 'unsafe-inline', no 'unsafe-eval'>
X-Content-Type-Options:       nosniff
Referrer-Policy:              strict-origin-when-cross-origin
Permissions-Policy:           camera=(), microphone=(), geolocation=(), interest-cohort=()
X-Frame-Options:              DENY
Cross-Origin-Opener-Policy:   same-origin
Cross-Origin-Resource-Policy: same-origin
```

CSP uses **nonces** (Next.js supports this natively in middleware — generate a per-request nonce, attach via response header, read in `<Script nonce>`). No hash- or `unsafe-inline`-based CSPs.

### 10.2 Input & output

- Every HTTP boundary parses with Zod (§8). No exceptions.
- Every render of user content uses React's default escaping. **Never** `dangerouslySetInnerHTML` without DOMPurify and a justifying comment + a unit test that proves XSS payloads are stripped.
- File uploads: validate MIME by sniffing (`file-type`), not by extension or `Content-Type`. Store outside the web root. Rename to a UUID. Scan with ClamAV in a worker before serving.
- URLs to user-supplied destinations are resolved through an allow-list (`URL` parsed, host checked).
- SSRF: outbound HTTP from the server passes through a helper that blocks RFC1918, link-local, loopback, and metadata IPs (`169.254.169.254`).

### 10.3 Secrets

- All secrets in env vars, validated by Zod in `src/env.ts`.
- Never commit `.env*`. `.env.example` lists keys only.
- In production, secrets come from the platform's secret manager (Vault, AWS Secrets Manager, Doppler, Vercel Encrypted Env, 1Password Connect). Rotation is automated.
- Logging redaction: `pino` `redact: ["password", "token", "authorization", "cookie", "*.passwordHash"]`. Add fields as the schema grows.

### 10.4 Dependencies

- Renovate enabled. Auto-merge for patch updates that pass CI; PR for minor/major.
- `pnpm audit --prod --audit-level=high` runs in CI; fails the build on high+ vulns.
- `npm-package-json-lint` enforces dependency hygiene (no `*`, no `latest`).
- Lockfile committed and integrity-checked.

### 10.5 Supply chain

- Subresource Integrity for any third-party `<script>`/`<link>` (there should be near-zero of these — bundle locally).
- SBOM generated per release (`syft`); stored with the release artifact.
- Pin Docker base images by digest, not tag.

### 10.6 OWASP Top 10 mapping (quick reference)

| OWASP                            | Mitigation in this project                         |
|---------------------------------|----------------------------------------------------|
| A01 Broken Access Control       | §9.4 server-side policies, tenant predicate        |
| A02 Cryptographic Failures      | §9.2 Argon2id, §10.1 HSTS, TLS via platform        |
| A03 Injection                   | §7.7 Prisma only, §8 Zod everywhere                |
| A04 Insecure Design             | This document                                      |
| A05 Security Misconfiguration   | §10.1 headers, §15 CI security scan                |
| A06 Vulnerable Components       | §10.4                                              |
| A07 Identification/Auth Failures | §9 sessions, MFA, lockout                          |
| A08 Software & Data Integrity   | §10.5                                              |
| A09 Logging & Monitoring        | §13                                                |
| A10 SSRF                        | §10.2                                              |

---

## 11. Caching & performance

### 11.1 Cache layers (think in this order)

1. **Browser** — `Cache-Control` for static assets (`immutable, max-age=31536000`).
2. **CDN** — Vercel/Cloudflare edge cache for HTML and `/_next/static/*`.
3. **Next.js Data Cache** — `fetch(..., { next: { revalidate, tags } })`, `unstable_cache` for non-fetch reads.
4. **Application cache (Redis)** — for cross-request, cross-instance state (sessions, rate limits, computed aggregates).
5. **Database** — Postgres shared buffers, prepared statements, materialized views for heavy reports.

Picking the wrong layer is the single biggest source of staleness bugs. Every cached read declares its TTL and invalidation path in code, near the read.

**Tag registry** — a single source for all cache tags:

```ts
// src/server/cache/tags.ts
export const CACHE_TAGS = {
  products:       "products",
  product:        (id: string) => `product:${id}`,
  userOrders:     (userId: string) => `user:${userId}:orders`,
} as const;
```

String literals scattered across `revalidateTag` calls are forbidden — always go through this registry.

### 11.2 Bundle discipline

- `next build` in CI uploads bundle-size to a GitHub status check. Per-route JS budget: **150 KB gzipped** initial, hard fail at 200.
- `import` only what you use. Lodash → `lodash-es` + named imports, or just write the helper. Date handling: `date-fns` or Temporal polyfill, never moment.
- Dynamic-import heavy widgets (charts, editors, maps): `next/dynamic` with `{ ssr: false }` only when the component genuinely needs the browser.
- Tree-shake icons (`lucide-react` named imports — never `import * as Icons`).

### 11.3 Images & fonts

- `next/image` with `sizes` and `priority` correctly set for LCP.
- `next/font` with `display: "swap"` and only the weights you use.
- Self-host images; never hot-link.

### 11.4 Database performance

- **Prepared statements** are on by default in Prisma; do not disable.
- **Connection pool sizing:** `(num_app_instances) * (pool_size) ≤ Postgres max_connections * 0.8`. With PgBouncer in transaction mode, app pool is small (e.g. 5–10 per instance). On serverless, prefer a pooler over per-invocation connections.
- **Slow query log:** enable `log_min_duration_statement = 200ms` in Postgres. Triage weekly.
- **`EXPLAIN (ANALYZE, BUFFERS)` is mandatory** in any PR that adds or modifies a query touching > 1 table or > 10k rows.
- **Materialized views** for reports, refreshed off-peak. Never JOIN your way through 8 tables on a hot path.

---

## 12. Error handling

### 12.1 Categorization

- **Domain errors** (`DomainError` subclasses) — expected, mapped to a user-facing code & message.
- **Validation errors** (`ZodError`) — mapped to 422 + field-level details.
- **Infrastructure errors** (DB down, network) — mapped to 500/503; logged with full stack; surfaced to the user as a generic message + request ID.
- **Programmer errors** (assertion failures, unreachable cases) — crash hard in dev/test, log + 500 in prod.

### 12.2 Boundaries

- HTTP boundary (Route Handlers, Server Actions) — only place where errors are converted to responses. The mapper lives in `src/server/http/error-mapper.ts`.
- React error boundary in every route via `error.tsx` — logs and offers retry; never reveals internals.
- Background jobs — wrap each handler; failed jobs go to a DLQ with the original payload + error.

### 12.3 No silent catches

```ts
// ❌
try { await thing(); } catch {}

// ❌
try { await thing(); } catch (e) { console.log(e); }

// ✅
try { await thing(); }
catch (e) {
  logger.error({ err: e, op: "thing" }, "thing failed");
  throw e; // or convert to a typed domain error
}
```

ESLint rule `no-empty: ["error", { allowEmptyCatch: false }]`.

---

## 13. Observability

### 13.1 Logging

- `pino` everywhere on the server.
- One factory in `src/server/observability/logger.ts`. App code does `import { logger } from "@/server/observability/logger"` and calls `logger.child({ requestId, userId })` per request via async-local-storage.
- Log levels: `trace`, `debug`, `info`, `warn`, `error`, `fatal`. Default prod level is `info`.
- Every log entry has: `level`, `time`, `msg`, `requestId`, `service`, `version`, plus structured fields. **Never** string-concatenate; use the object form.
- Redaction config (§10.3) is in the factory — single source.

### 13.2 Tracing

- OpenTelemetry SDK initialized in `src/instrumentation.ts` (Next.js convention).
- Auto-instrument: HTTP, Prisma, Redis. Custom spans inside use-cases for non-trivial work.
- Propagate `traceparent` across hops (incoming requests, outgoing fetches, queue messages).

### 13.3 Metrics

- RED: Rate, Errors, Duration per HTTP route. USE for system resources.
- Domain metrics: `signup.completed`, `payment.captured`, etc. Naming: `<domain>_<entity>_<action>_total` / `_seconds`.
- Backend: Prometheus endpoint via OTel collector, or OTLP push to vendor (Datadog, Honeycomb, Grafana Cloud, etc.).

### 13.4 Health & readiness

- `/api/health` (liveness): always 200 unless the process is dying.
- `/api/ready` (readiness): 200 only if DB ping + Redis ping (if used) succeed within 200ms.
- These are **separate** endpoints. Do not collapse them.

---

## 14. Testing

### 14.1 Pyramid

- **Unit** (Vitest) — pure functions, domain entities, use-cases with in-memory port impls. Fast (< 5s for the suite).
- **Integration** — repositories, Route Handlers, Server Actions, against a real Postgres in `testcontainers`. Migrations run before the suite.
- **E2E** (Playwright) — happy-path user journeys only. One per critical flow.
- **Component** (Vitest + Testing Library, or Playwright Component) — only for non-trivial client components with branching state.
- **Mutation** (Stryker) — for `src/server/core` only. Threshold: 70%+.

### 14.2 Rules

- Every use-case has a unit test. Every public repository method has an integration test. Every Zod schema has a "rejects bad input" test.
- **Factories, not fixtures.** `userFactory.build({ email: "..." })`. No JSON files of test data.
- **No mocks of code you own.** Mock at the port; let real domain code run.
- **No snapshot tests** for code; sparingly for serialization formats.
- Coverage gate: 85% lines in `src/server/core`, 70% elsewhere. Coverage is a floor, not a goal.

### 14.3 Test database

- `testcontainers` boots a Postgres per test run, applies migrations, seeds nothing. Tests create what they need via factories.
- Each test runs in a transaction that is rolled back on teardown — fast and hermetic.

---

## 15. CI/CD & tooling

### 15.1 Local hooks (Husky + lint-staged)

- `pre-commit`: format + lint + typecheck on changed files.
- `commit-msg`: `commitlint` enforces Conventional Commits.
- `pre-push`: full typecheck + unit tests.

### 15.2 CI (GitHub Actions, one workflow per concern)

| Job              | What it runs                                                        | Fail criteria         |
|------------------|---------------------------------------------------------------------|-----------------------|
| `lint`           | Biome (or ESLint + Prettier), `tsc --noEmit`                        | any error             |
| `unit`           | `vitest run`                                                        | failure or coverage   |
| `integration`    | `vitest --config integration` with testcontainers                   | failure               |
| `e2e`            | `playwright test`                                                   | failure               |
| `build`          | `pnpm build`, with bundle-size check                                | size budget exceeded  |
| `security`       | `pnpm audit`, `gitleaks`, `trivy` on Docker images                  | high+ findings        |
| `migrations`     | apply migrations to a clean DB; `prisma migrate diff --exit-code`   | drift                 |
| `openapi`        | (if enabled) regenerate spec; `git diff --exit-code openapi.json`   | uncommitted changes   |

Branch protection: PRs require all jobs green + 1 review. `main` is always deployable.

### 15.3 Tooling versions

- Node: pinned in `.nvmrc` and `package.json#engines`. LTS only.
- pnpm: pinned in `packageManager` field.
- Docker: pinned base image digests.

### 15.4 Linting & formatting

Prefer **Biome** (single tool for lint + format, fast). If keeping ESLint + Prettier, the configs live in `.eslintrc.cjs` / `prettier.config.cjs` at the repo root.

Mandatory lint rules beyond defaults:
- `@typescript-eslint/no-floating-promises: error`
- `@typescript-eslint/no-misused-promises: error`
- `@typescript-eslint/consistent-type-imports: error`
- `@typescript-eslint/explicit-module-boundary-types: error` (in `src/server/core`)
- `import/no-cycle: error`
- `import/no-restricted-paths: error` (encodes §2 boundaries)
- `unicorn/prefer-node-protocol: error`
- `react-hooks/exhaustive-deps: error`
- Custom rule: forbid `process.env.*` outside `src/env.ts` and `src/env.client.ts`.

---

## 16. Environment & configuration

```ts
// src/env.ts
import "server-only";
import { createEnv } from "@t3-oss/env-nextjs";
import { z }         from "zod";

export const env = createEnv({
  server: {
    NODE_ENV:            z.enum(["development", "test", "production"]),
    DATABASE_URL:        z.string().url(),
    DIRECT_DATABASE_URL: z.string().url(),
    REDIS_URL:           z.string().url().optional(),
    SESSION_SECRET:      z.string().min(32),
    LOG_LEVEL:           z.enum(["trace", "debug", "info", "warn", "error"]).default("info"),
    SENTRY_DSN:          z.string().url().optional(),
  },
  client: {
    NEXT_PUBLIC_APP_URL:    z.string().url(),
    NEXT_PUBLIC_SENTRY_DSN: z.string().url().optional(),
  },
  experimental__runtimeEnv: {
    NEXT_PUBLIC_APP_URL:    process.env.NEXT_PUBLIC_APP_URL,
    NEXT_PUBLIC_SENTRY_DSN: process.env.NEXT_PUBLIC_SENTRY_DSN,
  },
  emptyStringAsUndefined: true,
});
```

- Reading `process.env` directly anywhere else is a lint error.
- Server-only values stay in the `server` block; they cannot leak to the client.
- `.env.example` lists every required key with a comment describing it.

---

## 17. Git & commit discipline

- **Conventional Commits.** Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `chore`, `test`, `build`, `ci`, `revert`. Scope is the area: `feat(auth): …`, `fix(db): …`.
- **One concern per commit.** A refactor and a feature do not share a commit.
- **Squash-merge** PRs. The PR title is the merged commit message and follows Conventional Commits.
- **Branches:** `feat/<short-desc>`, `fix/<short-desc>`. No personal prefixes.
- **PR template** requires: summary, motivation, screenshots (if UI), migration notes, rollback plan, test evidence.
- **ADRs** in `docs/adr/NNNN-<slug>.md` for any decision that is hard to reverse: stack changes, schema changes that span teams, auth model changes, third-party service adoption.

---

## 18. Documentation

- `README.md` at repo root — what, why, how to run locally in < 10 minutes.
- `docs/architecture.md` — diagrams (C4 Level 1 & 2), the ports & adapters map.
- `docs/runbooks/*.md` — one per on-call scenario (DB connection storm, payment provider down, token rotation, etc.).
- TSDoc on every exported function in `src/server/core` and `src/shared/contracts`. Public types are documented; private types are not required to be.
- If OpenAPI is generated, it is the API doc — there is no separate Markdown listing endpoints.

---

## 19. The Refactor Procedure (run in order)

This is the operational order an AI agent must follow when applying this document to an existing codebase. **Do not skip phases.**

### Phase 0 — Audit (no code changes yet)

1. Run `pnpm install`, `pnpm typecheck`, `pnpm lint`, `pnpm test`, `pnpm build`. Record pass/fail and metrics (errors, warnings, build size, test count, coverage).
2. Run `npx depcheck`, `pnpm audit`, `npx ts-prune`, `npx madge --circular ./src`.
3. Inventory:
   - all `process.env.*` reads outside `env.ts`
   - all `any`, `as any`, `// @ts-ignore`, `// @ts-expect-error`
   - all `console.*` calls
   - all `prisma.$queryRawUnsafe` and `prisma.$queryRaw`
   - all default exports outside Next.js convention files
   - all `useEffect` with a fetch inside
   - all Route Handlers and Server Actions without input validation or auth
   - all Prisma models missing `createdAt`/`updatedAt`/`deletedAt`/indexes on FKs
   - all `dangerouslySetInnerHTML` usages
4. Produce `REWIRE_AUDIT.md` in the repo root with the inventory and a phase-by-phase plan.
5. Commit: `chore(rewire): phase 0 audit`.

### Phase 1 — Foundation

1. Adopt `pnpm` if not already.
2. Apply `tsconfig.json` (§3.1).
3. Add `src/env.ts` and migrate every `process.env` read.
4. Add `src/server/observability/logger.ts` and replace every `console.*`.
5. Add Biome (or ESLint + Prettier) configs from §15.4.
6. Add Husky + lint-staged + commitlint.
7. CI workflows from §15.2 — get them green.
8. Commit per concern. Phase 1 ends when `pnpm typecheck && pnpm lint` is clean.

### Phase 2 — Architecture

1. Create `src/server/`, `src/shared/`, and the sub-folders from §2.
2. Move pure logic (no React, no Prisma, no Next) into `src/server/core/`. Identify ports.
3. Move shared types/schemas into `src/shared/contracts/`.
4. Add `import/no-restricted-paths` and ensure boundaries are clean.
5. Add `import "server-only"` to every file in `src/server/`.

### Phase 3 — Data layer

1. Audit `schema.prisma` against §7.1. Add missing `createdAt`/`updatedAt`/`deletedAt`/`version`/`@@map`/`@map`.
2. Add missing FK indexes; add partial indexes for soft-deleted tables; add trigram/FTS indexes where searches exist.
3. Generate migrations, name them properly, run on a copy of prod-shaped data and capture `EXPLAIN` evidence.
4. Move all Prisma access behind repositories (`src/server/infrastructure/repositories/*`) implementing core ports.
5. Replace any raw SQL with parameterized queries in `src/server/db/raw/`.
6. Apply the soft-delete extension and audit-log extension globally.
7. Add a load test on the top-5 hot queries; record p50/p95/p99 before & after.

### Phase 4 — API surface

1. For every Route Handler: wrap in `defineRoute`, attach Zod schemas from `@/shared/contracts`, attach rate limit, ensure auth.
2. For every Server Action: enforce the four-step shape from §5.5 (auth → validate → delegate → revalidate).
3. Centralize the error envelope; remove ad-hoc error responses.
4. (Optional) Generate OpenAPI; commit it.
5. Add idempotency middleware to all mutating Route Handlers.

### Phase 5 — Frontend

1. Convert client components to Server Components wherever possible (the inventory of `useEffect`-fetches from Phase 0 is the hit list).
2. Replace ad-hoc fetches with Server Actions and TanStack Query where client-side caching matters.
3. Add `loading.tsx` and `error.tsx` per route; introduce Suspense boundaries.
4. Migrate forms to RHF + Zod with shared schemas.
5. Audit `next/image` and `next/font` usage; fix Lighthouse regressions.
6. Implement explicit caching (`revalidate`, tags) per page; centralize tags in the registry.

### Phase 6 — Observability & performance

1. Add OpenTelemetry instrumentation in `src/instrumentation.ts`. Verify traces span Next request → Prisma → Postgres.
2. Add Sentry (or equivalent) with redaction.
3. Wire RED metrics. Add a Grafana dashboard JSON to `docs/observability/`.
4. Run Lighthouse CI; meet the budgets in §5.8.
5. Run k6/Artillery load tests against the top routes; meet target p95 (< 300ms simple, < 1s heavy).

### Phase 7 — Security audit

1. Verify every header from §10.1 is set.
2. Run `zap-baseline` against a staging deploy; resolve all medium+ findings.
3. Pen-test checklist (OWASP ASVS L2 minimum).
4. Rotate any secret that appeared in git history; force re-rotation if found.
5. Verify CSP has no `unsafe-inline` / `unsafe-eval`.

### Phase 8 — Tests & CI hardening

1. Bring coverage to the gates in §14.2.
2. Add integration tests for every repository.
3. Add E2E tests for critical journeys.
4. Turn on mutation testing for `src/server/core`.

### Phase 9 — Docs

1. Update `README`, write `docs/architecture.md`, generate the C4 diagrams.
2. Write ADRs retroactively for major decisions adopted during the rewire.
3. Write runbooks for the top 5 incident scenarios.
4. Final commit: `docs(rewire): phase 9 documentation`.

### Final acceptance

A reviewer reading this file and inspecting the repo MUST be able to verify every rule mechanically (lint, type, test) or by inspection (folder layout, ADRs). Any rule that cannot be verified is a gap — file an issue.

---

## 20. Anti-pattern catalogue (do NOT do these)

A non-exhaustive list of things AI agents tend to produce and that this codebase rejects. If a PR contains any of these without a `// REWIRE-EXEMPT: <reason + ADR link>` comment, it is rejected.

**TypeScript**
- `any`, `as any`, `// @ts-ignore`, `// @ts-expect-error` without an issue link
- `!` non-null assertion in production code
- `Object`, `Function` as types
- Enums (use `as const` objects + union types)
- `namespace` declarations

**Next.js — Server Components & Pages**
- `useEffect(() => { fetch(...) }, [])` for initial data load
- Reading cookies/session in client components
- `getServerSideProps` / `getStaticProps` (we are App Router)
- Missing `revalidate` / `dynamic` directive on pages that read data
- `dangerouslySetInnerHTML` without DOMPurify
- Ad-hoc `<img>` instead of `next/image`
- Importing `src/server/**` into client components

**Next.js — Server Actions**
- Skipping the `"use server"` directive
- Doing DB work before authenticating + validating
- Throwing arbitrary errors back to the client (return a discriminated result)
- Mutating without a `revalidateTag` / `revalidatePath` follow-up

**Next.js — Route Handlers**
- Hand-writing `export async function GET(req)` without `defineRoute`
- Reading `req.json()` without Zod
- Returning ad-hoc error JSON instead of the standard envelope
- Mixing v1 and v2 logic in a single file

**Prisma / Postgres**
- `findMany()` without `select` or pagination on tables that grow unboundedly
- `.findMany()` followed by `for…of` with another query (N+1)
- `prisma.$queryRawUnsafe`
- Missing FK indexes
- `Float` or `Number` for money
- `Timestamp` (no tz) for dates
- Auto-incrementing integer PKs on user-facing entities
- Editing a merged migration

**Auth / security**
- Comparing passwords or tokens with `==` / `===` (timing attack — use constant-time compare)
- Logging request headers verbatim
- Storing JWTs in `localStorage`
- Authorization checks in client components only
- Wildcard CORS (`Access-Control-Allow-Origin: *`) on authenticated routes
- Mixing tenants without a tenant predicate in every query

**Performance**
- Importing entire libraries (`import _ from "lodash"`)
- Loading heavy widgets in the initial bundle
- Computing aggregates in JS that the DB can compute
- Caching responses without an invalidation path

**Testing**
- Mocks of code we own
- Tests that hit the network
- Tests sharing mutable global state
- `expect(true).toBe(true)` placeholder tests

**General**
- `// TODO` without an issue link
- Commented-out code
- Files > 400 lines (split)
- Functions > 50 lines (split)
- Cyclic imports
- Two ways to do the same thing (pick one, document why, delete the other)

---

## 21. Ready-to-paste reference snippets

### 21.1 Result type

```ts
// src/shared/result.ts
export type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };
export const ok  = <T>(value: T): Result<T, never> => ({ ok: true,  value });
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error });
```

### 21.2 Logger factory

```ts
// src/server/observability/logger.ts
import "server-only";
import pino from "pino";
import { env } from "@/env";

export const logger = pino({
  level: env.LOG_LEVEL,
  redact: {
    paths: [
      "req.headers.authorization",
      "req.headers.cookie",
      "*.password",
      "*.passwordHash",
      "*.token",
      "*.secret",
    ],
    censor: "[REDACTED]",
  },
  base: { service: "web", version: process.env.GIT_SHA ?? "dev" },
  timestamp: pino.stdTimeFunctions.isoTime,
});
```

### 21.3 Async-local-storage request context

```ts
// src/server/observability/context.ts
import "server-only";
import { AsyncLocalStorage } from "node:async_hooks";
import { randomUUID } from "node:crypto";

export interface RequestCtx { requestId: string; userId?: string }
const als = new AsyncLocalStorage<RequestCtx>();

export const newRequestId = () => randomUUID();
export const getCtx       = () => als.getStore();
export const withCtx      = <T>(ctx: RequestCtx, fn: () => Promise<T>) => als.run(ctx, fn);
```

### 21.4 HTTP error mapper

```ts
// src/server/http/error-mapper.ts
import "server-only";
import { NextResponse } from "next/server";
import { ZodError } from "zod";
import { DomainError } from "@/server/core/domain/errors";
import { logger } from "@/server/observability/logger";

const STATUS_BY_CODE: Record<string, number> = {
  UNAUTHENTICATED: 401, FORBIDDEN: 403, NOT_FOUND: 404,
  VALIDATION_FAILED: 422, CONFLICT: 409, RATE_LIMITED: 429,
};

export function toApiError(e: unknown, requestId: string): NextResponse {
  if (e instanceof ZodError) {
    return NextResponse.json(
      { error: { code: "VALIDATION_FAILED", message: "Invalid input", details: e.flatten(), requestId } },
      { status: 422, headers: { "x-request-id": requestId } },
    );
  }
  if (e instanceof DomainError) {
    const status = STATUS_BY_CODE[e.code] ?? 400;
    return NextResponse.json(
      { error: { code: e.code, message: e.message, requestId } },
      { status, headers: { "x-request-id": requestId } },
    );
  }
  logger.error({ err: e, requestId }, "unhandled error");
  return NextResponse.json(
    { error: { code: "INTERNAL", message: "Internal error", requestId } },
    { status: 500, headers: { "x-request-id": requestId } },
  );
}
```

### 21.5 Repository pattern

```ts
// src/server/core/ports/user.repository.ts
import type { User } from "../domain/user.entity";

export interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
}

// src/server/infrastructure/repositories/prisma-user.repository.ts
import "server-only";
import type { PrismaClient } from "@prisma/client";
import type { UserRepository } from "@/server/core/ports/user.repository";
import { User } from "@/server/core/domain/user.entity";

export class PrismaUserRepository implements UserRepository {
  constructor(private readonly db: PrismaClient) {}

  async findById(id: string) {
    const row = await this.db.user.findUnique({
      where: { id },
      select: { id: true, email: true, passwordHash: true, status: true, createdAt: true, version: true },
    });
    return row ? User.fromPersistence(row) : null;
  }
  async findByEmail(email: string) {
    const row = await this.db.user.findFirst({
      where: { email },
      select: { id: true, email: true, passwordHash: true, status: true, createdAt: true, version: true },
    });
    return row ? User.fromPersistence(row) : null;
  }
  async save(user: User) {
    const data = user.toPersistence();
    await this.db.user.upsert({ where: { id: data.id }, create: data, update: data });
  }
}
```

### 21.6 Edge middleware (security headers + nonce)

```ts
// src/middleware.ts
import { NextResponse, type NextRequest } from "next/server";

export function middleware(req: NextRequest) {
  const nonce = crypto.randomUUID().replaceAll("-", "");
  const csp = [
    `default-src 'self'`,
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'`,
    `style-src 'self' 'nonce-${nonce}'`,
    `img-src 'self' data: blob:`,
    `font-src 'self'`,
    `connect-src 'self'`,
    `frame-ancestors 'none'`,
    `base-uri 'self'`,
    `form-action 'self'`,
  ].join("; ");

  const reqHeaders = new Headers(req.headers);
  reqHeaders.set("x-nonce", nonce);
  reqHeaders.set("content-security-policy", csp);

  const res = NextResponse.next({ request: { headers: reqHeaders } });
  res.headers.set("Content-Security-Policy", csp);
  res.headers.set("Strict-Transport-Security", "max-age=63072000; includeSubDomains; preload");
  res.headers.set("X-Content-Type-Options", "nosniff");
  res.headers.set("Referrer-Policy", "strict-origin-when-cross-origin");
  res.headers.set("Permissions-Policy", "camera=(), microphone=(), geolocation=(), interest-cohort=()");
  res.headers.set("X-Frame-Options", "DENY");
  res.headers.set("Cross-Origin-Opener-Policy", "same-origin");
  return res;
}

export const config = {
  matcher: [{ source: "/((?!_next/static|_next/image|favicon.ico).*)", missing: [{ type: "header", key: "next-router-prefetch" }] }],
};
```

---

## 22. Final checklist (the "ready to merge the rewire" gate)

A PR closing the rewire epic MUST tick every box:

- [ ] All 12 north-star invariants (§1) hold across the codebase, verified mechanically.
- [ ] `pnpm typecheck && pnpm lint && pnpm test && pnpm build` green on a clean clone.
- [ ] Coverage gates (§14.2) met.
- [ ] (If enabled) OpenAPI spec generated, committed, and consumed by external clients.
- [ ] Lighthouse CI passes the §5.8 budgets.
- [ ] Bundle-size budget (§11.2) met.
- [ ] All headers from §10.1 verified by an automated test against staging.
- [ ] `pnpm audit` clean at high+ severity.
- [ ] Every Route Handler goes through `defineRoute`; every Server Action follows the four-step shape.
- [ ] Every Prisma model has the mandatory fields and indexes from §7.
- [ ] Every long-running migration is `CONCURRENTLY` and documented.
- [ ] Sentry + OpenTelemetry receiving events from staging.
- [ ] `/api/health` and `/api/ready` distinct and correct.
- [ ] ADRs written for every irreversible choice.
- [ ] `REWIRE_AUDIT.md` removed; `docs/architecture.md` and `docs/adr/` are the new source of truth.
- [ ] `PROJECT_REWIRE.md` (this file) retained as the standing contract.

When every box is ticked, ship it.
