# [WIP]
# Opinionated Development Template for Agentic Coding Assistants

## Vision

Create an opinionated template that can be used by agentic coding assistants, minimizing errors by providing very specific guidelines for a predefined set of technologies, architecture, and good practices.

The template leverages BDD / PBT testing strategies, well-defined domains (domain-driven / hexagonal architecture), a strong set of static checks, and a strict development process to provide clear signals to coding agents — allowing them to self-correct and reduce the level of human oversight.

The architecture is deliberately designed so that its most important constraints are **structural** — expressible as file locations, import paths, and export shapes — rather than semantic. This makes the rules enforceable by the TypeScript compiler and ESLint at edit-time, giving agents immediate feedback without relying on runtime checks or human review.

---

## Architecture: Modulith

One deployable application, but internally **strictly modular**: clear boundaries, limited dependencies, "ports/adapters" style. Modules can evolve independently _inside_ the codebase.

Module isolation is enforced through **directory conventions and import rules**, not framework abstractions. Every architectural boundary maps to a file-system boundary that ESLint can police.

---

## Core Stack

| Layer | Technology |
|---|---|
| Runtime | Bun (latest stable) |
| Backend | TypeScript on Bun |
| Backend API | Fastify |
| Backend DI | awilix |
| Serving | Single-origin SPA (Vite build → Fastify static files) |
| Frontend | Vue.js 3.5 |
| Frontend DI | Vue `provide` / `inject` (built-in) |
| UI Framework | Vuetify |
| Build Tooling (client) | Vite |
| Package Manager | bun (built-in) |
| Testing (full stack) | Vitest + Playwright |
| Property-Based Testing | fast-check |
| Source Control / Project Mgmt | GitHub (tickets, discussions) |
| Containerization | Docker |

---

## Technology Rationale

### Why TypeScript (Full Stack)

- **Highest LLM generation quality among typed languages.** Scaling-law research shows TypeScript achieves near-Python benchmark performance (~81%) while providing real type safety — a combination no other typed language matches.
- **One language across the entire stack.** Frontend and backend share types, validation schemas, and domain models with zero translation layer. Agents never context-switch between language ecosystems.
- **Massive effective training corpus.** TypeScript drafts off JavaScript's position as the most-used language on GitHub. LLMs have seen millions of real-world TypeScript patterns, producing fewer hallucinated APIs and more idiomatic code.
- **Favorable scaling trajectory.** Unlike compiled languages whose LLM performance plateaus early, TypeScript continues to benefit aggressively from larger models and more training data — the gap will widen in our favor with each model generation.
- **Architecture enforcement by design.** By encoding architectural rules as file-location conventions and import-path constraints, the type system and ESLint enforce module boundaries at edit-time — no custom compiler plugins required.

### Why Fastify

- **Plugin system is the module system.** Fastify's encapsulated plugin architecture maps directly to modulith boundaries. Plugins can't see each other's internal registrations unless explicitly shared — module isolation is a framework feature, not a convention to enforce.
- **First-class TypeScript support.** Full type inference for routes, request/reply schemas, and plugin decorations. Agents get type errors at edit-time when handler signatures don't match route schemas.
- **Schema-based validation with Zod.** Via `fastify-type-provider-zod`, request/response validation and TypeScript types derive from the same Zod schema — single source of truth, zero drift between runtime validation and compile-time types.
- **High representation in training data.** Second most popular server framework in the Node.js/Bun ecosystem, well-documented, with patterns agents generate reliably.

### Why Vue.js

- Plays well with AI — less hidden context/state.
- More focused ecosystem compared with React, helping LLMs align on conventions.

### Why Vuetify

- Mature, widely-used Vue UI framework with consistent component behaviour and styling.
- Strong official documentation and large real-world usage footprint — AI agents are less likely to invent APIs and more likely to generate working code patterns.
- Opinionated but coherent Material Design system (great for speed and UX consistency).
- Built-in theming for quick alignment of colours/typography without designing every component from scratch.
- _Choosing pragmatism over uniqueness._

### Why Bun

- **Anthropic-backed, long-term stability.** Bun was acquired by Anthropic in December 2025. Claude Code ships as a Bun executable — if Bun breaks, Claude Code breaks. This gives Bun stronger long-term backing than most open-source runtimes.
- **Native TypeScript execution.** No transpilation step, no `ts-node`, no build config. Write `.ts`, run it. One less tool for agents to misconfigure.
- **Dramatically faster tooling.** Package installs are 10–30x faster than npm. Script execution and cold starts are 5–8x faster than Node.js. These gains compound in agent workflows where installs and restarts happen frequently.
- **Node.js compatibility.** Bun aims for drop-in Node.js API compatibility. Fastify, Vitest, and the npm ecosystem run on Bun without changes. If a compatibility edge case surfaces, falling back to Node.js for that specific task is always an option.
- **All-in-one binary.** Runtime, package manager, bundler, and test runner in a single install. Fewer tools to install, fewer version mismatches, simpler CI setup.

**Important convention:** Write Node.js-compatible code. Do not use Bun-native APIs (`Bun.serve()`, `Bun.file()`, etc.). This keeps the codebase portable and ensures agents — whose training data is overwhelmingly Node.js — generate correct code by default. Bun is the runtime; the Node.js API is the interface.

---

## Dependency Injection

### Backend — awilix

Use **awilix** for lightweight, convention-based dependency injection.

**Why awilix?**

awilix provides the two things the modulith needs without introducing framework-level abstractions:

- **Auto-scanning and convention-based registration.** Agents can't forget to register a new service — awilix discovers and registers implementations by directory convention. This is the TypeScript equivalent of Scrutor's assembly scanning.
- **No decorators required.** awilix supports both class and function-based injection using pure constructor/parameter signatures. No experimental decorator syntax that agents may misapply.
- **Stays within standard idioms.** No separate container API to learn. Registration is explicit, resolution is transparent, and the whole thing is a plain JavaScript object under the hood.

**Module boundary pattern:** each module exposes a single `registerModule(container)` function that scans its own directory and registers its services. The composition root in `app.ts` calls each module's registration function explicitly. This is the structural equivalent of .NET's `IServiceCollection.Add{ModuleName}()` pattern.

```typescript
// modules/orders/container.ts
export function registerOrdersModule(container: AwilixContainer) {
  container.register({
    orderService: asClass(OrderService).scoped(),
    orderRepository: asClass(OrderRepository).scoped(),
  });
}

// app.ts (composition root)
registerOrdersModule(container);
registerPaymentsModule(container);
```

### Frontend — No DI Library (use Vue's `provide` / `inject`)

Vue's built-in **`provide` / `inject`** is sufficient. Adding a DI framework on top would fight the framework rather than work with it.

How it maps to the architecture:

- **App-level `provide`** for cross-cutting concerns (API clients, auth, feature flags). Registered once at the app root or per-module plugin.
- **`inject` in composables and components** to consume dependencies — keeping components as black boxes that receive what they need through explicit seams.
- **Props and events** remain the primary interface for component-to-component communication.

This keeps the black-box testing model clean: in component tests, you `provide` mocks/stubs at the test wrapper level and the component under test doesn't know the difference. No library needed, no special test utilities — just Vue's own API.

---

## API & Page Serving

### Single-Origin SPA served by Fastify

The Fastify application serves everything — it's both the API and the static file host for the Vite-built Vue SPA. One process, one port, one deployment.

**Development:** Vite dev server runs on its own port with HMR; `vite.config.ts` proxies `/api/*` to the Fastify process. One `bun run dev:server` + one `bun run dev:client`. Agents only need to know: "API is on Fastify, UI is on Vite, proxy connects them."

**Production:** `vite build` outputs static files → Fastify serves them via `@fastify/static` + SPA fallback → single process, single port, no CORS.

**Why not fully decoupled (separate SPA hosting)?**

A separate static host (CDN, Nginx, etc.) sounds clean in theory but works against the architecture:

- Two things to deploy instead of one — breaks the modulith "single deployable" principle.
- CORS configuration becomes an agent trap (easy to misconfigure, silently breaks in production but works in dev).
- Two dev servers to coordinate — more surface area for agents to get wrong.
- Infrastructure divergence — dev vs. production behave differently, which agents can't reason about.

**Why not SSR / Nuxt?**

Nuxt adds a second server runtime and framework alongside Fastify. That's two server processes to deploy, coordinate, and health-check. It contradicts the single-deployment philosophy and doubles the infrastructure surface agents need to understand. If SEO is eventually needed for specific pages, build-time pre-rendering is the simpler escape hatch.

### Endpoints — Fastify Plugins as Modules

Each modulith module registers its routes as an encapsulated **Fastify plugin**, mapping 1:1 to the module boundary.

**Why Fastify plugins over flat route files?**

- **Encapsulation is automatic.** Fastify plugins create isolated scopes — decorations, hooks, and services registered inside a plugin are invisible to other plugins. Module isolation comes from the framework, not from discipline.
- **Auto-discovery via convention.** Using `@fastify/autoload`, plugins in designated directories are registered automatically. Agents can't forget to wire up a new module.
- **One pattern per module, zero wiring.** Each module declares its routes, its prefix, and its handlers in a self-contained plugin. The app root stays clean — one `autoload` call, done.
- **Schema-driven validation with Zod.** Each route declares its request/response schema as Zod objects. Validation happens automatically, TypeScript types are inferred from the schema, and agents get compile errors when the handler return type doesn't match the declared response.

**Module endpoint pattern:**

```typescript
// modules/orders/routes.ts
import { z } from "zod";
import type { RouteRegistrar } from "../../shared/types";

const OrderDto = z.object({
  id: z.string().uuid(),
  item: z.string(),
  quantity: z.number().int().positive(),
});

const CreateOrderRequest = z.object({
  item: z.string().min(1),
  quantity: z.number().int().positive(),
});

export default (async function ordersRoutes(app) {
  app.get("/", {
    schema: { response: { 200: z.array(OrderDto) } },
    handler: async (request, reply) => {
      const service = request.diScope.resolve<OrderService>("orderService");
      return service.getAll();
    },
  });

  app.post("/", {
    schema: {
      body: CreateOrderRequest,
      response: { 201: OrderDto },
    },
    handler: async (request, reply) => {
      const service = request.diScope.resolve<OrderService>("orderService");
      const order = await service.create(request.body);
      reply.status(201);
      return order;
    },
  });
} satisfies RouteRegistrar);
```

This gives agents a single repeatable shape: one file per module's routes, Zod schemas co-located with handlers, DI resolution explicit. No decorators, no base classes, no registration to remember.

---

## Module Structure & Architectural Enforcement

### Design Principle: Structural Constraints over Semantic Rules

The architecture is designed so that every important constraint can be expressed as a **file-location rule** or an **import-path rule**. This is a deliberate design choice: ESLint with typescript-eslint can enforce structural conventions at edit-time through the LSP, giving agents the same instant feedback that more complex semantic analysis would provide.

The trade-off is explicit: we give up the ability to write rules like "every class implementing interface X must have method Y" (which would require Roslyn-level semantic analysis). In exchange, we design the architecture so that equivalent guarantees come from the file system itself: "every module must have a `routes.ts` that default-exports a `RouteRegistrar`."

### Canonical Module Layout

```
modules/
  orders/
    index.ts              # barrel export — public API only
    routes.ts             # default-exports RouteRegistrar
    container.ts          # registerOrdersModule() function
    services/
      order.service.ts    # business logic
    domain/
      types.ts            # domain types and Zod schemas
      validation.ts       # domain validation rules
    infrastructure/
      order.repository.ts # data access
  payments/
    index.ts
    routes.ts
    container.ts
    services/
    domain/
    infrastructure/
shared/
  types.ts                # shared type definitions (RouteRegistrar, etc.)
  middleware/              # cross-cutting Fastify hooks
```

### ESLint Rules that Enforce Architecture

These rules run via typescript-eslint's type-aware mode and surface as real-time diagnostics through the LSP. Agents see violations as red squiggles at edit-time.

**1. Module isolation (no deep imports):**
No file outside `modules/orders/` may import from anything except `modules/orders/index.ts`. All cross-module access goes through the barrel export.

```jsonc
// eslint rule: no-restricted-imports (per-module overrides)
// or @nx/enforce-module-boundaries if using Nx
```

**2. Layer enforcement (dependency direction):**
Files in `domain/` cannot import from `infrastructure/`. Files in `infrastructure/` cannot import from other modules' internals. The dependency arrow points inward: infrastructure → services → domain.

```jsonc
// eslint rule: import/no-restricted-paths
{
  "zones": [
    { "target": "./modules/*/domain/**", "from": "./modules/*/infrastructure/**" },
    { "target": "./modules/*/domain/**", "from": "./modules/*/routes.*" }
  ]
}
```

**3. Export shape constraints:**
Every `routes.ts` must default-export a value. Every `container.ts` must export a named function matching `register*Module`. These are AST-level checks that ESLint handles natively.

**4. No `any` types anywhere:**
`@typescript-eslint/no-explicit-any` as an error, not a warning. The type system can only enforce boundaries if types are present everywhere.

**5. No cross-module infrastructure access:**
A module's `infrastructure/` directory is private to that module. Only `services/` within the same module can import from it.

### What This Enforcement Covers (~60-70% of Roslyn-equivalent)

- Module boundary isolation (import-level)
- Layer dependency direction (import-level)
- Public API surface control (barrel export enforcement)
- Type safety (tsc strict mode)
- Naming and structural conventions (AST-level)
- Route and container file existence (CI lint step)

### What Falls to Tests and Human Review (~30-40%)

- DI graph completeness (does every service resolve at runtime?) → integration test that boots the container
- Cross-module semantic consistency → BDD scenarios that exercise module interactions
- Correct handler behavior → standard unit and integration tests
- Business logic correctness → always requires human judgment regardless of language

---

## Testing Strategy

The testing philosophy is consistent across the entire stack. One framework (Vitest) for unit, component, and integration tests. Playwright for e2e.

### Code-First BDD — Vitest

Code-first BDD over Gherkin for the following reasons:

- **Compile-time feedback beats runtime surprises.** In Gherkin, the binding between a step and code is string matching. If an agent renames something or changes wording, it can silently create an unbound step that only fails at runtime. In code-first BDD, renames/refactors break at compile time, which agents can repair deterministically.
- **Refactoring is mechanically safer.** Agents refactor aggressively (naming, extracted helpers, moved modules). Code-first stays inside TypeScript tooling — the compiler enforces correctness. Gherkin adds a second language layer with weaker tooling guarantees.
- **Less surface area for brittle conventions.** Gherkin stacks tend to accumulate step regexes, shared step libraries, ambiguous matches, duplicated phrases, etc. AI agents can create those accidentally because it "looks DRY".
- **Easier to keep the scenario layer thin.** With code-first you can enforce: scenario = orchestration, reusing _typed_ drivers/fixtures (API client, domain harness, UI page objects). That's the shape you want for agent-generated tests.

**BDD pattern for backend tests:**

```typescript
describe("Order creation", () => {
  it("should create an order and return it with an ID", async () => {
    // Given
    const app = await buildTestApp();
    const request = { item: "Widget", quantity: 5 };

    // When
    const response = await app.inject({
      method: "POST",
      url: "/api/orders",
      payload: request,
    });

    // Then
    expect(response.statusCode).toBe(201);
    expect(response.json()).toMatchObject({
      item: "Widget",
      quantity: 5,
      id: expect.any(String),
    });
  });
});
```

### Test Runner — Vitest

**Why Vitest over Bun's built-in test runner?**

Bun ships its own test runner that is extremely fast for synchronous tests (~11x faster than Vitest). However, for this template, Vitest is the better choice:

- **Test isolation by default.** Bun's test runner does not isolate test suites — mocks from one suite leak into the next. In an agent-driven workflow where many tests with varying mock configurations are generated rapidly, this causes hard-to-diagnose failures. Vitest isolates by default.
- **Async test performance.** Most real-world tests (hitting databases, APIs, validating responses) are async. Bun's test runner is single-threaded for async work and can be dramatically slower than Vitest on async-heavy suites.
- **Feature completeness.** Vitest has mature support for fake timers, browser mode, IDE integrations, type testing, and sharding. Bun's test runner is still catching up on several of these.
- **Vue ecosystem integration.** Vitest shares Vite's config, aliases, and plugin pipeline. Component tests for Vue work seamlessly without extra setup.

**Why Vitest over Jest?**

- **Native TypeScript and ESM support.** No transpilation config, no `ts-jest`, no `babel-jest`. Agents don't need to debug build tooling — it just works.
- **Same config as Vite.** Frontend and backend share the same build tooling mental model. One less thing for agents to misconfigure.
- **Fast watch mode with HMR-like re-execution.** Tight feedback loop for agent-driven test/fix cycles.
- **First-class `workspace` support.** Run backend and frontend test suites from a single command with shared configuration and independent scoping.

Note: Vitest runs on Bun's runtime, getting Bun's fast startup and TypeScript execution. The combination gives you Vitest's mature test features with Bun's runtime speed.

### Property-Based Testing — fast-check

fast-check is the standard PBT library for the TypeScript ecosystem:

- **Most mature and widely used PBT library in JavaScript/TypeScript.** Stable behaviour, lots of examples in the wild, fewer ecosystem gotchas.
- **Excellent Vitest integration.** `@fast-check/vitest` lets you write properties that look like normal test methods and run in the existing `vitest` pipeline — reducing bespoke wiring (a common source of agent mistakes).
- **Low boilerplate for properties.** A natural API that agents can generate consistently and refactor safely (no custom DSL required).
- **Good shrinking and actionable counterexamples.** When a property fails, fast-check typically shrinks to a small failing input, making the agent loop (fix code → rerun) fast and deterministic.

**PBT pattern:**

```typescript
import { test, fc } from "@fast-check/vitest";

test.prop([fc.string({ minLength: 1 }), fc.integer({ min: 1 })])(
  "creating an order always returns an ID",
  async (item, quantity) => {
    const app = await buildTestApp();
    const response = await app.inject({
      method: "POST",
      url: "/api/orders",
      payload: { item, quantity },
    });
    expect(response.statusCode).toBe(201);
    expect(response.json().id).toBeDefined();
  }
);
```

### E2E — Playwright Test

Playwright Test for end-to-end testing. Exercises the full application as a single black box: user clicks, sees results.

### Black-Box Testing Model

All tests — e2e, component, and unit — are treated as **black-box tests at different scales**. The system is one large black box; component and unit tests simply split it into smaller black boxes, each tested through its public interface.

- **E2e tests** exercise the full application as a single black box (user clicks, sees results).
- **Component tests** exercise an isolated component as a smaller black box — rendered in isolation, interacted with through its public API (props, events, slots, rendered output). Internal implementation details (refs, internal state, private methods) are never asserted on.
- **Unit tests** exercise a single function or composable as the smallest black box — inputs in, outputs out.

This framing keeps every test level focused on **behaviour, not implementation**, which means agents can refactor internals freely without breaking tests. It also gives agents a single mental model to apply everywhere: _"what goes in, what comes out, what side effects are visible?"_

---

## Static Analysis

### TypeScript Compiler — The Hard Gate

- **`tsc --noEmit` with strict mode.** The type system is the primary enforcement layer. All strict flags enabled: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`.
- Types are not optional. No `any` escapes. Every function boundary, every module contract, every API schema is typed.
- TypeScript's structural type system means Zod schemas and domain types compose naturally — no separate "runtime types vs compile-time types" problem.

### ESLint — Architectural Enforcement

- **typescript-eslint in type-aware mode.** Access to the full type checker enables rules that go beyond syntax — checking import paths against type information, enforcing return types, validating generic constraints.
- **Custom rules for architectural conventions.** Module boundary isolation, layer dependency direction, export shape requirements — all enforced as ESLint errors that surface through the LSP at edit-time.
- **`eslint-plugin-import` for dependency graph rules.** `no-restricted-paths` and `no-cycle` prevent structural violations before they compile.

### CI Verification

- **Module completeness check.** A simple CI script verifies that every directory under `modules/` contains the required files: `index.ts`, `routes.ts`, `container.ts`. This catches what ESLint can't — missing files rather than wrong imports.
- **DI container boot test.** An integration test that instantiates the full DI container and resolves every registered service, catching missing registrations that no static analysis can detect.

---

## Frontend Architecture

### Monorepo + Modular UI

- One repo, one build pipeline, one deployment (per environment).
- Strong module boundaries inside the app (feature folders / domains).
- Shared **design system + component library** (versioned in-repo).
- Optional: split into multiple apps (MPA) only if routes are truly independent.

This gives you most benefits people _want_ from microfrontends (team velocity, code ownership, reuse) without the runtime and operational tax.

---

## Development Process

### Agent Feedback Loop

The stack is designed to give agents **three layers of feedback**, each catching what the layer above can't:

1. **Type checker + ESLint (instant, at edit-time via LSP).** Catches type errors, import violations, structural convention breaches. Agent sees red squiggles immediately and can self-correct.
2. **Tests (seconds, on save or on demand).** Catches behavioral errors, DI resolution failures, integration issues. Agent runs tests after each change and iterates.
3. **Human review (asynchronous).** Catches business logic correctness, security implications, and genuinely subjective design decisions — the things no static tool can validate.

Each layer is deterministic except the last. The goal is to push as much validation as possible into layers 1 and 2, so that layer 3 (human review) is only needed for decisions that require human judgment — not for catching structural drift that a linter could have prevented.
