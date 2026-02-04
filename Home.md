# [WIP]
# Opinionated Development Template for Agentic Coding Assistants

## Vision

Create an opinionated template that can be used by agentic coding assistants, minimizing errors by providing very specific guidelines for a predefined set of technologies, architecture, and good practices.

The template leverages BDD / PBT testing strategies, well-defined domains (domain-driven / hexagonal architecture), a strong set of static checks, and a strict development process to provide clear signals to coding agents — allowing them to self-correct and reduce the level of human oversight.

---

## Architecture: Modulith

One deployable application, but internally **strictly modular**: clear boundaries, limited dependencies, "ports/adapters" style. Modules can evolve independently _inside_ the codebase.

---

## Core Stack

|Layer|Technology|
|---|---|
|Backend|.NET 10 / C#|
|Backend API|Minimal APIs + Carter|
|Backend DI|Microsoft.Extensions.DependencyInjection + Scrutor|
|Serving|Single-origin SPA (Vite build → .NET static files)|
|Frontend|Vue.js 3.5|
|Frontend DI|Vue `provide` / `inject` (built-in)|
|UI Framework|Vuetify|
|Build Tooling (client)|Vite|
|Runtime (client)|Node.js (LTS)|
|Source Control / Project Mgmt|GitHub (tickets, discussions)|
|Containerization|Docker|

---

## Technology Rationale

### Why C#

- Best-in-class reflection, enabling packages that reduce boilerplate (e.g. automock).
- State-of-the-art static analysis via Roslyn.
- Easy to customize with complex custom rules.

### Why Vue.js

- Plays well with AI — less hidden context/state.
- More focused ecosystem compared with React, helping LLMs align on conventions.

### Why Vuetify

- Mature, widely-used Vue UI framework with consistent component behaviour and styling.
- Strong official documentation and large real-world usage footprint — AI agents are less likely to invent APIs and more likely to generate working code patterns.
- Opinionated but coherent Material Design system (great for speed and UX consistency).
- Built-in theming for quick alignment of colours/typography without designing every component from scratch.
- _Choosing pragmatism over uniqueness._

### Why Node.js (LTS) over Bun/others

- Drama-free, stable runtime experience.

---

## Dependency Injection

### Backend — Built-in Container + Scrutor

Use **Microsoft.Extensions.DependencyInjection** (the default) extended with **Scrutor** for convention-based registration.

**Why not a third-party container (e.g. Autofac)?**

Autofac has a great module system, but it introduces a second API surface (`ContainerBuilder`, Autofac modules, `ILifetimeScope`, etc.) alongside the standard `IServiceCollection`. That dual-path ambiguity is exactly where agents start mixing conventions or inventing wrong patterns. MS DI is what every tutorial, library, and template uses — it's overwhelmingly represented in training data.

**Why add Scrutor?**

Scrutor stays _inside_ the MS DI model (it's just extension methods on `IServiceCollection`) but adds two things the modulith needs without boilerplate:

- **Assembly scanning** — register all implementations of an interface by convention rather than one-by-one. Agents won't forget to register a new service.
- **Decoration** — cleanly wrap services (logging, validation, caching) without changing the registrations. Keeps the ports/adapters boundaries clean.

**Module boundary pattern:** each module exposes a single `IServiceCollection.Add{ModuleName}()` extension method. This is idiomatic .NET, agents generate it reliably, and it enforces the "one entry point per module" contract with no extra framework.

### Frontend — No DI Library (use Vue's `provide` / `inject`)

Vue's built-in **`provide` / `inject`** is sufficient. Adding a DI framework on top would fight the framework rather than work with it.

How it maps to the architecture:

- **App-level `provide`** for cross-cutting concerns (API clients, auth, feature flags). Registered once at the app root or per-module plugin.
- **`inject` in composables and components** to consume dependencies — keeping components as black boxes that receive what they need through explicit seams.
- **Props and events** remain the primary interface for component-to-component communication.

This keeps the black-box testing model clean: in component tests, you `provide` mocks/stubs at the test wrapper level and the component under test doesn't know the difference. No library needed, no special test utilities — just Vue's own API.

---

## API & Page Serving

### Single-Origin SPA served by .NET

The .NET application serves everything — it's both the API and the static file host for the Vite-built Vue SPA. One process, one port, one deployment.

**Development:** Vite dev server runs on its own port with HMR; `vite.config.ts` proxies `/api/*` to the .NET process. One `dotnet run` + one `npm run dev`. Agents only need to know: "API is on .NET, UI is on Vite, proxy connects them."

**Production:** `vite build` outputs static files → .NET serves them via `UseStaticFiles()` + SPA fallback → single process, single port, no CORS.

**Why not fully decoupled (separate SPA hosting)?**

A separate static host (CDN, Nginx, etc.) sounds clean in theory but works against the architecture:

- Two things to deploy instead of one — breaks the modulith "single deployable" principle.
- CORS configuration becomes an agent trap (easy to misconfigure, silently breaks in production but works in dev).
- Two dev servers to coordinate — more surface area for agents to get wrong.
- Infrastructure divergence — dev vs. production behave differently, which agents can't reason about.

**Why not SSR / Nuxt?**

Nuxt adds a Node.js server runtime alongside .NET. That's two server processes to deploy, coordinate, and health-check. It contradicts the single-deployment philosophy and doubles the infrastructure surface agents need to understand. If SEO is eventually needed for specific pages, build-time pre-rendering is the simpler escape hatch.

### Endpoints — Carter (on top of Minimal APIs)

Use **Carter** as the thin organizational layer for API endpoints.

Carter sits directly on top of .NET Minimal APIs (not a replacement — just structure). It provides one concept: `ICarterModule`, which maps 1:1 to the modulith module boundary.

**Why Carter over raw Minimal APIs?**

- **Auto-discovery of endpoint modules.** Carter scans assemblies and registers all `ICarterModule` implementations automatically. Agents can't forget to wire up a new module in `Program.cs` — the most common mistake with raw Minimal APIs at scale.
- **One pattern per module, zero wiring.** Each module is self-contained: it declares its routes, its group prefix, and its handlers. `Program.cs` stays clean (`app.MapCarter()`— done).
- **Stays on Minimal APIs underneath.** No new abstraction for request handling, middleware, or DI. Agents familiar with Minimal APIs generate correct Carter code naturally.
- **Built-in FluentValidation integration.** Request validation without manual plumbing — one less thing for agents to wire incorrectly.

**Why not Controllers?**

Controllers add implicit conventions (inheritance, `[ApiController]` magic, attribute routing ambiguity, implicit model binding) that agents can misapply. Minimal APIs make everything explicit and visible.

**Recommended conventions for endpoint handlers:**

- **`TypedResults`** for compile-time response type safety. Agents get compiler errors instead of runtime surprises when return types don't match the endpoint signature.
- **`[AsParameters]`** to bind complex request parameters into a single typed object — reduces parameter noise and makes the handler signature clean and scannable.

**Module endpoint pattern:**

```csharp
public class OrdersModule : ICarterModule
{
    public void AddRoutes(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/orders");

        group.MapGet("/", GetOrders);
        group.MapPost("/", CreateOrder);
    }

    private static async Task<Ok<List<OrderDto>>> GetOrders(IOrderService service)
        => TypedResults.Ok(await service.GetAll());

    private static async Task<Created<OrderDto>> CreateOrder(
        [AsParameters] CreateOrderRequest request,
        IOrderService service)
        => TypedResults.Created($"/api/orders/{result.Id}", await service.Create(request));
}
```

This gives agents a single repeatable shape: one class per module, routes declared in `AddRoutes`, handlers as static methods with typed results. No base classes, no attributes to guess, no registration to remember.

---

## Testing Strategy

### Backend

#### BDD — LightBDD (code-first)

Code-first BDD over Gherkin for the following reasons:

- **Compile-time feedback beats runtime surprises.** In Gherkin, the binding between a step and C# code is largely string matching (plus regex). If an agent renames something or changes wording, it can silently create an unbound step that only fails at runtime. In code-first BDD, renames/refactors break at compile time, which agents can repair deterministically.
- **Refactoring is mechanically safer.** Agents refactor aggressively (naming, extracted helpers, moved classes). Code-first stays inside C# tooling — IDE/compilers enforce correctness. Gherkin adds a second language layer with weaker tooling guarantees.
- **Less surface area for brittle conventions.** Gherkin stacks tend to accumulate step regexes, shared step libraries, ambiguous matches, duplicated phrases, etc. AI agents can create those accidentally because it "looks DRY".
- **Easier to keep the scenario layer thin.** With code-first you can enforce: scenario = orchestration, reusing _typed_ drivers/fixtures (API client, domain harness, UI page objects). That's the shape you want for agent-generated tests.

#### Test Runner — NUnit

**More robust for AI / fewer surprises / less boilerplate:**

- **Parallelism is opt-in.** Tests don't suddenly start running concurrently unless explicitly enabled with `[Parallelizable]`, reducing accidental shared-state flakiness (DB/filesystem/statics) when agents generate lots of tests quickly.
- **Lifecycle is straightforward and explicit.** `[SetUp]`/`[TearDown]` (plus one-time setup) is a simple mental model for agents to apply consistently without inventing fixture patterns or mixing scopes.

**Easier to run ad-hoc subsets quickly:**

- **First-class categories.** `[Category("Smoke")]`, `[Category("Integration")]`, etc. are built in — tagging subsets is frictionless.
- **`dotnet test --filter` works cleanly with categories** for quick selective runs (smoke, integration, quarantine).

#### Property-Based Testing — FsCheck

FsCheck is the strongest default choice for PBT in .NET when you care about AI friendliness, robustness, and low surprises:

- **Most mature + widely used PBT library in .NET.** Stable behaviour, lots of examples in the wild, fewer ecosystem gotchas.
- **Excellent runner integrations.** `FsCheck.NUnit` lets you write properties that look like normal test methods and run in the existing `dotnet test` pipeline — reducing bespoke wiring (a common source of agent mistakes).
- **Low boilerplate for properties.** "Attribute + typed arguments" is a pattern agents can generate consistently and refactor safely (no custom DSL required).
- **Good shrinking and actionable counterexamples.** When a property fails, FsCheck typically shrinks to a small failing input, making the agent loop (fix code → rerun) fast and deterministic.
- **Less policy surface than Hedgehog in practice.** Fewer separate packages/conventions to standardize — important when multiple agents are emitting tests and you want uniformity.

### Frontend

The frontend follows the same BDD and PBT principles as the backend. The testing philosophy is consistent across the entire stack.

|Concern|Tool|
|---|---|
|BDD (unit/component)|Vitest (code-first)|
|BDD (e2e)|Playwright Test|
|Property-Based Testing|fast-check + `@fast-check/vitest`|

#### Black-Box Testing Model

All tests — e2e, component, and unit — are treated as **black-box tests at different scales**. The system is one large black box; component and unit tests simply split it into smaller black boxes, each tested through its public interface.

- **E2e tests** exercise the full application as a single black box (user clicks, sees results).
- **Component tests** exercise an isolated component as a smaller black box — rendered in isolation, interacted with through its public API (props, events, slots, rendered output). Internal implementation details (refs, internal state, private methods) are never asserted on.
- **Unit tests** exercise a single function or composable as the smallest black box — inputs in, outputs out.

This framing keeps every test level focused on **behaviour, not implementation**, which means agents can refactor internals freely without breaking tests. It also gives agents a single mental model to apply everywhere: _"what goes in, what comes out, what side effects are visible?"_

---

## Static Analysis

### Backend — Roslyn Analyzers

- MSBuild-integrated Roslyn analyzers for compile-time enforcement.
- Supports custom complex rules tailored to the project's conventions.

### Frontend

- **`tsc --noEmit`** for correctness — type system as the hard gate.
- **ESLint + typescript-eslint** for extensible rules (including custom, type-aware rules).

---

## Frontend Architecture

### Monorepo + Modular UI

- One repo, one build pipeline, one deployment (per environment).
- Strong module boundaries inside the app (feature folders / domains).
- Shared **design system + component library** (versioned in-repo).
- Optional: split into multiple apps (MPA) only if routes are truly independent.

This gives you most benefits people _want_ from microfrontends (team velocity, code ownership, reuse) without the runtime and operational tax.