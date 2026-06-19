<div align="center">

# mise. — Architecture

**SaaS POS & management system for restaurants.**
Real-time orders · connected kitchen (KDS) · checkout with electronic invoicing (SUNAT) · delivery · inventory & food cost · analytics.

![.NET](https://img.shields.io/badge/.NET-8-512BD4)
![React](https://img.shields.io/badge/React-19-61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1)
![SignalR](https://img.shields.io/badge/Realtime-SignalR-5A0FC8)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

</div>

> This repository documents the **design and architecture** of **mise.**, a product in production.
> The source code is **private** — what is shared here is the system design and the engineering decisions, not the implementation.
> Full-stack design & development: **Matías Castro Mendoza**.

---

## 1. Context

**mise.** is a point-of-sale (POS) and end-to-end management system for restaurants, built for the Peruvian market (electronic tax invoicing with SUNAT). It replaces the three or four disconnected tools a restaurant usually juggles — taking orders, coordinating the kitchen, charging and invoicing, managing delivery, tracking inventory, and understanding the numbers — with a single platform.

Every role works on its own screen: the **waiter** takes orders from a phone, the **kitchen** sees them instantly on its display (KDS), the **cashier** charges and invoices, and the **owner** reads the reports. It runs on any device with a browser — nothing to install.

One codebase powers **two deployment models**:

- **Local** — a single restaurant on its own machine; runs **fully offline**.
- **Cloud (SaaS)** — multi-tenant: many isolated restaurants on shared infrastructure.

---

## 2. System overview

```mermaid
flowchart LR
    subgraph Clients [In-venue devices]
      M[Waiter · mobile]
      KDS[Kitchen · KDS]
      CA[Cashier]
      DU[Owner]
    end

    Clients -->|HTTPS| FE["Frontend<br/>React 19 · Vite · nginx"]
    FE <-->|REST + WebSocket| API["API<br/>ASP.NET Core 8 · SignalR"]
    API --> DB[("PostgreSQL 16")]

    API -. invoice .-> NB["Nubefact · SUNAT"]
    API -. email .-> SMTP["SMTP"]
    FE -. notifications .-> WA["WhatsApp · wa.me"]

    classDef ext fill:#f3ecde,stroke:#c87f3d,color:#2a251f;
    class NB,SMTP,WA ext;
```

The whole product ships as a **PWA**: it runs on the waiter's phone, the kitchen tablet, and the cashier's PC with nothing to install. The frontend proxies internally to the API, so the client's browser never talks directly to the database or the API.

---

## 3. Backend — Clean Architecture

The backend follows **Clean Architecture**: dependencies always point inward, toward a domain that depends on nothing. Business rules stay pure and testable, decoupled from EF Core, the web layer, or any external service.

```mermaid
flowchart TD
    API["API<br/>Controllers · SignalR Hubs · Auth"]
    INFRA["Infrastructure<br/>EF Core · DbContext · External services"]
    APP["Application<br/>DTOs · Interfaces · Use cases"]
    DOM["Domain<br/>Entities · Enums · Business rules"]

    API --> APP
    API --> INFRA
    INFRA --> APP
    APP --> DOM
    INFRA --> DOM

    classDef core fill:#7ba87c,stroke:#3f7a52,color:#fff;
    class DOM core;
```

```
RestauranteApp.Domain/          → Entities, enums, invariants (no dependencies)
RestauranteApp.Application/     → DTOs, interfaces, use-case orchestration
RestauranteApp.Infrastructure/  → EF Core, DbContext, integrations (SUNAT, email…)
RestauranteApp.API/             → Controllers, SignalR Hubs, JWT auth
RestauranteApp.AgenteImpresion/ → On-prem print agent (network printers)
```

---

## 4. Multi-tenancy

In cloud mode, dozens of restaurants share one database with **strict per-tenant isolation**:

- Every business entity implements `ITenantEntity` (carries a `TenantId`).
- EF Core **global query filters** automatically inject `WHERE TenantId = @current` into every query — it is impossible to "forget" the filter and leak another venue's data.
- The `TenantId` is resolved from the JWT on every request (or from the venue slug at login).
- **Per-tenant secrets** (e.g. each restaurant's invoicing token) are stored **encrypted with AES-256-GCM**, with the key derived from an environment passphrase.

```mermaid
flowchart LR
    REQ["Request + JWT"] --> TS["TenantService<br/>resolves TenantId"]
    TS --> QF["Global query filter<br/>WHERE TenantId = current"]
    QF --> DB[("PostgreSQL<br/>all tenants' data")]
    DB --> R["Only the current<br/>restaurant's rows"]
```

The same code, with `DEPLOYMENT_MODE=local`, collapses to a single tenant and seeds demo data — no duplicated business branches.

---

## 5. Real time — from order to kitchen

The operational core is the live flow between floor, kitchen, and cashier, over **SignalR** (WebSockets), with every message scoped to its tenant.

```mermaid
sequenceDiagram
    actor Waiter
    participant API
    participant Hub as SignalR Hub
    participant KDS as Kitchen (KDS)
    actor Cashier

    Waiter->>API: Create order (table / delivery)
    API->>Hub: orderCreated (tenant group)
    Hub-->>KDS: Ticket appears instantly
    KDS->>API: Mark items ready
    API->>Hub: statusUpdated
    Hub-->>Waiter: "Ready to serve"
    Cashier->>API: Charge & pick document type
    API->>API: Issue electronic invoice
    API-->>Cashier: Receipt (PDF + send to customer)
```

---

## 6. Electronic invoicing (SUNAT)

The cashier issues **electronic receipts and invoices** valid before SUNAT (Peru's tax authority) via Nubefact. Key design points:

- **Immutable snapshot** — on issue, the document stores its own line items and payments (`ItemsJson` / `PagosJson`). The PDF and any resend always come from the snapshot, never from the live order, so the fiscal document never changes if the order is edited later.
- **SUNAT retries** — if a document is rejected, the reason is kept and the submission can be retried without charging again.
- **Per-restaurant credentials** — each tenant connects its own invoicing account (endpoint + token), encrypted at rest.

---

## 7. Deployment & CI/CD

Fully **containerized** (Docker Compose: frontend, API, PostgreSQL), with continuous integration and delivery on **GitHub Actions**.

```mermaid
flowchart LR
    PUSH["git push · master"] --> CI{"CI · GitHub Actions"}
    CI -->|backend build + tests| T1["xUnit (~498)"]
    CI -->|frontend build| T2["Vite"]
    CI -->|images| T3["Docker build"]
    CI -->|on success| CD["Deploy · SSH"]
    CD --> HOST["Server · Docker Compose<br/>frontend + API + PostgreSQL"]

    classDef ok fill:#7ba87c,stroke:#3f7a52,color:#fff;
    class CD ok;
```

Portable to any container host (VPS, DigitalOcean App Platform, etc.); `docker-compose.prod.yml` adds automatic SSL with Caddy.

---

## 8. Tech stack

| Layer | Technology |
|-------|-----------|
| API | ASP.NET Core 8 · Clean Architecture |
| Real time | SignalR (WebSockets) |
| Database | PostgreSQL 16 · EF Core |
| Frontend | React 19 · Vite · Tailwind CSS 4 · PWA |
| Auth | JWT · role-based access control |
| Documents / Email | QuestPDF · MailKit · Nubefact (SUNAT) |
| Infra | Docker Compose · GitHub Actions (CI/CD) |
| Testing | xUnit · Moq · FluentAssertions (~498) |

---

## 9. Design decisions & challenges solved

- **One codebase, two models** — local (offline, single-restaurant) and cloud (multi-tenant SaaS) from the same base, with no duplicated business logic.
- **Fail-safe multi-tenant isolation** — global query filters by `TenantId`: security doesn't depend on remembering to filter.
- **Encrypted per-tenant secrets** (AES-256-GCM) — each restaurant stores its invoicing credentials securely.
- **Real-time operations** — kitchen KDS and floor/cashier states kept in sync via SignalR, scoped per tenant.
- **Immutable fiscal documents** — invoices issued from a snapshot, with SUNAT retry.
- **Food-cost engine** — recipes → per-dish cost and margin; physical counts and inventory variance reporting.
- **Tax-position layer** — VAT (IGV) estimate, formalization index, and a payroll simulator (a private tool for the owner).
- **Quality from day one** — ~498 automated tests, containerization, and CI/CD.

---

## 10. Product modules

Floor · Orders · Kitchen (KDS) · Checkout & payments · Delivery · Reservations · Inventory & food cost · Analytics & tax position · Per-station printing · Schedules & time tracking · Multi-branch · Audit log.

---

<div align="center">

**mise.** — design & development: Matías Castro Mendoza
Source code private · architecture shared for portfolio purposes

</div>
