# UDALI layer model

Within **AADM** (**Agentic Authority Delivery Model**), **[UDALI](udali-personas.md)** names five collaboration stances (**U, D, A, L, I**). This page is the **optional finer slice**: **20 layers in five bands, plus three overlays that run across every layer. Each layer has one owner and one job.**

- **Accountability spine (required for AADM framing):** the five personas — see **[UDALI coding personas](udali-personas.md)**.  
- **Discussion lattice (optional):** L1–L20 and the three overlays below — a program may adopt, adapt, or ignore numbering; if you ignore it, record **N/A** with a one-line rationale where your process expects a layer callout.

This document is **not** a repository folder mandate. Map layers onto your stack however it fits; record the mapping per meaningful change ([layer map template](../templates/layer-map.md)).

---

## Why a finer slice exists

Finer slices help teams answer:

- **Where** a specific concern lives (UI rendering vs DTO vs gateway policy).  
- **What evidence** is expected before promotion (tests, reviews, integration checks).  
- **How** agent or human work stays bounded so cross-layer “helpful” edits do not silently violate invariants.

The numbers are a **shared vocabulary**, not a linear factory line. Real delivery revisits layers out of order; production promotion should still **close gaps** rather than assume skipped layers “do not apply.”

---

## The model at a glance

```
┌───────────── Verification · Release · Observability (overlays across every layer) ─────────────┐
│                                                                                                  │
│  U  Unifier    — Interface                 L1 UI implementation · L2 View model · L3 UI guards   │
│  D  Designer   — Data shape                L4 Database · L5 Entity · L6 Domain rules ·           │
│                                            L7 DTO · L8 Mapper                                    │
│  A  Adapter    — Access and authorization  L9 Repository interface · L10 Repository ·            │
│                                            L11 Authorization · L12 Cache                         │
│  L  Logician   — Business orchestration    L13 Service · L14 Events · L15 AI services ·          │
│                                            L16 Integrations                                      │
│  I  Integrator — Request edge              L17 Middleware · L18 Controller · L19 Routes ·        │
│                                            L20 Gateway                                           │
│                                                                                                  │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

*Numbers are IDs, not order.* The three overlays are unnumbered: they wrap the whole stack and apply at every layer.

**Request flow:** a request enters at the **Gateway (L20)**, is dispatched by **Routes (L19)**, passes **Middleware (L17)**, and reaches a **Controller (L18)**, which calls a **Service (L13)**.

---

## Layer index (L1–L20)

*Numbers are IDs, not order.*

| Layer | Name | Band | One-line job |
|------:|------|------|--------------|
| **L1** | UI implementation | Unifier (U) | Renders UI and handles direct user interaction. |
| **L2** | View model | Unifier (U) | Shapes backend data for the UI (formatting, view state) without carrying business rules. |
| **L3** | UI guards and routing | Unifier (U) | Client routing and UX guards that show users what they can do. Never a substitute for L11. |
| **L4** | Database | Designer (D) | Schema, migrations, and storage the app owns deliberately. Infrastructure the domain does not depend on. |
| **L5** | Entity | Designer (D) | Domain entities and aggregates: typed, bounded shapes with identity. (Persistence models live with L10.) |
| **L6** | Domain rules | Designer (D) | Business rules and invariants, free of I/O. |
| **L7** | DTO | Designer (D) | Versioned contracts at API and integration boundaries. |
| **L8** | Mapper | Designer (D) | Explicit, tested translation between DTOs and domain meaning. |
| **L9** | Repository interface | Adapter (A) | The port: how the app asks for data, without storage details. |
| **L10** | Repository | Adapter (A) | The adapter: implements L9 against real stores, transactions, idempotency. |
| **L11** | Authorization | Adapter (A) | Permission checks next to the operation they protect, in domain verbs. Identity (authentication) is established at the edge (L17/L20) and passed in. |
| **L12** | Cache | Adapter (A) | Speeds reads without breaking freshness or permissions. Edge caches (CDN, gateway) follow the same rules. |
| **L13** | Service | Logician (L) | Application orchestration of domain outcomes. |
| **L14** | Events | Logician (L) | Async messaging, outbox, event contracts. |
| **L15** | AI services | Logician (L) | Model calls as bounded integrations with explicit inputs, outputs, evals and governance. |
| **L16** | Integrations | Logician (L) | Calls to other systems with explicit failure handling. |
| **L17** | Middleware | Integrator (I) | Request pipeline concerns: authentication, request IDs, rate limits, logging hooks. |
| **L18** | Controller | Integrator (I) | Thin entry points (HTTP handlers, RPC, consumers) that delegate inward. |
| **L19** | Routes | Integrator (I) | The public API shape: endpoints and dispatch. |
| **L20** | Gateway | Integrator (I) | Edge policy: traffic, external auth, publish barriers. N/A for many apps — record why. |

The **Adapter** band is named for hexagonal adapters: **L10** is the adapter; **L9** is its port.

---

## Overlays (unnumbered)

Overlays are not layers. They run across and around every layer, L1 through L20.

| Overlay | Machine id | Job |
|---------|-----------|-----|
| **Verification** | `verification` | Tests and checks mapped to risk, at every layer. Missing proof stays unknown. |
| **Release** | `release` | Deploy, config and secrets discipline, rollback, production-like validation. |
| **Observability** | `observability` | Logs, metrics and traces that let you see each layer working in production. |

---

## Zones (roll-up view)

Grouping L1–L20 into five zones is a common teaching aid; zone names are not a second standard—they summarize the table above. Proof and ship are the Verification and Release overlays, not a zone.

| Zone | Layers | Theme |
|------|--------|--------|
| **1 — Client surface** | L1–L3 | What users touch; coherence, safety, and honest client/server boundaries. |
| **2 — Data and meaning** | L4–L8 | Persistence shapes, domain truth, boundary contracts, and mappings. |
| **3 — Access and performance** | L9–L12 | Data access, AUTH, caching—must stay correct under real loads and threats. |
| **4 — Behavior through time** | L13–L16 | Orchestration, async, AI, and external systems with explicit failure modes. |
| **5 — Edge and traffic** | L17–L20 | Middleware, controllers, routes, gateways—how the system is entered and governed. |

---

## Mapping to known architectures

UDALI does not replace established architecture vocabulary; it gives each familiar concept one numbered home.

| UDALI | Clean Architecture | Hexagonal | DDD | MVC / n-tier |
|---|---|---|---|---|
| L1–L3 | Frameworks & drivers (UI) | Driving adapter (UI) | — | View |
| L4 | Frameworks & drivers (DB) | Driven adapter (infra) | — | Data tier |
| L5–L6 | Entities | Domain core | Entities, aggregates, invariants | Model |
| L7–L8 | Interface adapters | Port DTOs / mapping | Anti-corruption layer | — |
| L9 | Use-case boundary (gateway interface) | Driven port | Repository (interface) | — |
| L10 | Interface adapters | Driven adapter | Repository (impl) | Data access |
| L11 | Use cases (policy) | Domain-side policy | Domain service / policy | Business tier |
| L13 | Use cases | Application service | Application service | Controller/business tier |
| L14–L16 | Interface adapters | Driven adapters | Domain events, integrations | — |
| L17–L20 | Frameworks & drivers (web) | Driving adapters | — | Controller / web tier |

---

## Principles for using the stack

1. **No silent skips** — If a layer is “not involved,” record why (especially AUTH, async, and gateway surfaces). The same holds for the overlays: missing proof is recorded as unknown, not assumed.  
2. **Single primary home** — Each change should have a clear primary layer; cross-layer work moves through **contracts** (DTOs, events, interfaces), not leaked internals.  
3. **AUTH follows meaning** — Presentation hints are not a substitute for enforcement where domain operations are interpreted (see [AUTH-aware delivery](auth-aware-delivery.md)).  
4. **Client stability** — L1–L3 should not absorb backend volatility without an explicit contract change (L7/L8) and review.  
5. **Evidence, not labels** — Layer tags in tickets help; tests, reviews, and integration runs **prove** readiness.

---

## Layer deep dive (L1–L20)

Each subsection follows the same shape: **band**, **purpose**, **review and evidence** (prompts for humans and agents—not a tooling spec).

### L1 — UI implementation (Unifier)

**Purpose:** Render interactive interfaces: components, layout, accessibility, and local UI state that does not invent authority.

**Review and evidence:** Visual and accessibility checks; loading and error states; destructive action confirmations; alignment with design tokens or agreed UI patterns.

### L2 — View model (Unifier)

**Purpose:** Shape backend data for the UI: formatting, view state, and client-side presentation logic—without carrying business rules out of the server’s authority.

**Review and evidence:** Clear mapping to DTOs or API fields; no duplicate domain rules that conflict with L6/L13; documented assumptions when the API changes.

### L3 — UI guards and routing (Unifier)

**Purpose:** Client routing, route protection, feature flags at the UX level, optimistic UX constraints—**clarity** about what users can do, never a substitute for L11.

**Review and evidence:** Users see denial and recovery paths; guards match server decisions; security-sensitive paths do not rely on hiding controls alone.

### L4 — Database (Designer)

**Purpose:** Tables, indexes, migrations, and storage choices the program owns deliberately. Infrastructure: the domain (L5/L6) does not depend on it; L10 does.

**Review and evidence:** Migration review; rollback story; performance-sensitive access patterns noted; separation from ad hoc reporting hacks where applicable.

### L5 — Entity (Designer)

**Purpose:** Domain entities and aggregates—typed, bounded shapes with identity, nullability, and invariants at the shape level. Persistence models (ORM rows, table mappings) live with L10.

**Review and evidence:** Types align with domain language; breaking changes flagged; validation at boundaries coordinated with L7.

### L6 — Domain rules (Designer)

**Purpose:** Pure domain rules: invariants, policies, and calculations that express **business meaning**, free of I/O and independent of HTTP or SQL dialect.

**Review and evidence:** Unit tests on rules; no direct I/O; conflicts with DTO or UI naming resolved through L8 mappers, not duplication.

### L7 — DTO (Designer)

**Purpose:** Versioned contracts for requests, responses, events, and integration payloads—compatibility conscious.

**Review and evidence:** Schema or OpenAPI (or equivalent) updated with the change; compatibility path for consumers; validation rules co-owned with consumer expectations.

### L8 — Mapper (Designer)

**Purpose:** Translate between L7 shapes and L5/L6 meaning—one direction for ingress, one for egress—kept thin, explicit, and tested.

**Review and evidence:** Mapper tests for edge cases; no hidden defaults that bypass domain rules; round-trip clarity for critical flows.

### L9 — Repository interface (Adapter)

**Purpose:** The port. Define how the application **asks** for data: queries, commands, pagination—without leaking storage or ORM details to L13 callers.

**Review and evidence:** Interface changes ripple to implementations deliberately; transactional boundaries visible; naming matches ubiquitous language where possible.

### L10 — Repository (Adapter)

**Purpose:** The adapter. Implement L9 against real databases, APIs, or stores; own persistence models; enforce consistency, transactions, and idempotency choices.

**Review and evidence:** Integration tests or contract tests; N+1 and migration risk called out; alignment with L4 migrations.

### L11 — Authorization (Adapter)

**Purpose:** Enforce permissions **where operations acquire authority**—next to the operation they protect, in domain verbs, not only route prefixes. Identity (authentication) is established at the edge (L17/L20) and passed in.

**Review and evidence:** Threat model touchpoints; denial paths tested; audit or logging hooks where policy requires; no “UI-only” security claims.

### L12 — Cache (Adapter)

**Purpose:** Memoization, distributed cache, or read models that speed reads without breaking freshness or permission semantics. Edge caches (CDN, gateway) follow the same rules.

**Review and evidence:** Invalidation rules; TTL rationale; cache poisoning and stale-read risks reviewed with L11 and L6; cache keys respect permission scope.

### L13 — Service (Logician)

**Purpose:** Application services orchestrating use cases: call repositories, domain, integrations, and emit events with explicit ordering and failure behavior.

**Review and evidence:** Service-level tests; timeouts and retries documented; sagas or compensations where partial failure is possible.

### L14 — Events (Logician)

**Purpose:** Publish and consume async messages with contracts, outbox patterns, ordering expectations, and idempotent handlers where needed.

**Review and evidence:** Event schema versioning; dead-letter and replay posture; consumer tests; alignment with L7 event DTOs.

### L15 — AI services (Logician)

**Purpose:** Model calls, retrieval, tool use, and guardrails as **bounded integrations**—explicit inputs and outputs, evals, governance, and human checkpoints when policy demands.

**Review and evidence:** Prompt and tool contracts reviewed; PII and secret handling; evals or golden traces for regressions; cost and latency limits.

### L16 — Integrations (Logician)

**Purpose:** Third-party APIs, partner systems, file transfers—explicit failure handling, backoff, and semantic mapping to domain outcomes.

**Review and evidence:** Sandbox or contract tests; mapping errors surfaced to operators; secrets rotation path; vendor incident assumptions.

### L17 — Middleware (Integrator)

**Purpose:** Request pipeline concerns: authentication, request IDs, rate limits, logging hooks—**policy** without replacing L18 logic. Identity established here is passed inward to L11.

**Review and evidence:** Order of middleware documented; failure responses consistent; no business rules that belong in L6/L13 alone.

### L18 — Controller (Integrator)

**Purpose:** Thin entry points from transport (HTTP/RPC/message consumers) to services: parse, call L13, map errors to responses.

**Review and evidence:** Controllers stay thin; input validation coordinated with L7; error contract stable for clients (L1–L3).

### L19 — Routes (Integrator)

**Purpose:** The public API shape: paths, methods, endpoint tables, and dispatch; API versioning surfaced consistently.

**Review and evidence:** Route map updated; breaking route changes communicated; gateway (L20) rules stay in sync.

### L20 — Gateway (Integrator)

**Purpose:** Edge policy: TLS termination, WAF, external auth federation, traffic splitting, publish barriers—**organizational** safety nets in addition to L11. N/A for many apps — record why.

**Review and evidence:** Rule changes reviewed with security; canary and rollback tie to the Release overlay; rate limits match abuse expectations.

---

## Overlay deep dive

Overlays have no number and no single home. Each one asks the same question at every layer a change touches.

### Verification overlay

**Purpose:** Automated tests, exploratory passes, and checks mapped to the **risk** of the change, at every layer it touches. Missing proof stays unknown—never assumed.

**Review and evidence:** Test plan linked to ticket; critical paths covered per touched layer; flake policy; non-functional checks (performance, a11y) when touched.

### Release overlay

**Purpose:** Deploy pipelines, environment config and secrets discipline, feature flags, database promotion, rollback, and smoke tests under **production-like** constraints.

**Review and evidence:** Rollback verified; config diff reviewed; secrets handled through the approved path; integration smoke in staging.

### Observability overlay

**Purpose:** Logs, metrics, and traces that let you see each layer working in production—and notice when it is not.

**Review and evidence:** New failure modes emit a signal; request IDs (L17) carry through to logs and traces; dashboards or alerts exist for the paths the change touches (conceptual: your org defines tooling).

---

## Execution flow (conceptual)

Requests and jobs rarely move in a single straight line, but a **common read/write mental path** helps teach boundaries:

**Client (L1–L3)** → **Gateway (L20)** → **Routes (L19)** → **Middleware (L17)** → **Controller (L18)** uses **L7** validation → **Service (L13)** checks **L11** and coordinates **L6**, **L10**, **L14–L16** → persistence via **L4**. Verification, Release, and Observability apply across the whole path.

Use this as a **communication aid**, not a mandatory runtime diagram.

---

## Relationship to AUTH and evidence

AUTH controls in AADM materials are mapped to layers in companion standards (for example [AUTH-aware delivery](auth-aware-delivery.md) and the [UDALI × AUTH enforcement mapping](../standards/udali-auth-enforcement-mapping.md)). In general:

- **Contracts and validation** lean on **L7** (and callers L18).  
- **Enforcement** leans on **L11** adjacent to real operations (**L10**, **L13**).  
- **Publish barriers** may involve **L20** and the **Release** overlay together with organizational policy.

Your evidence system should show **which layers** a change touched and **what proof** exists per layer—not only a layer tag in a title.

---

## Further reading

- [UDALI coding personas](udali-personas.md) — five groupings (U, D, A, L, I) that roll up L1–L20  
- [Architecture principles](architecture-principles.md)  
- [AUTH-aware delivery](auth-aware-delivery.md)  
- [Build intent specification](build-intent-specification.md)  
- [UDALI layer boundaries](../standards/udali-layer-boundaries.md)  
- [Glossary](glossary.md)
