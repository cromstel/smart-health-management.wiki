# Welcome To Smart MediCare

> Generated 2026-10-16 by the `CITGROUP`.
> Analysis method: AST/regex extraction (LSP was unavailable in this environment), direct file reads, and a runtime probe under `tsx`. Every non-obvious claim below is annotated with its evidence.
>
> **Scope note.** `docs/` is listed in `.gitignore` (line 54), so this file is **local-only and never committed**. Unlike the public `CHANGELOG.md`, it may name file paths, table identifiers and configuration internals.

---

## Table of contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Project Structure](#3-project-structure)
4. [Core Components](#4-core-components)
5. [Data Flow](#5-data-flow)
6. [Data Model](#6-data-model)
7. [API Reference](#7-api-reference)
8. [Configuration](#8-configuration)
9. [Getting Started](#9-getting-started)
10. [Development Guide](#10-development-guide)
11. [Known Issues and Gaps (verified)](#11-known-issues-and-gaps-verified)

---

## 1. Project Overview

**Smart MediCare (SHMS)** is an enterprise healthcare management platform: patient records, appointments, a clinical AI workspace, pharmacy/inventory, hospital operations, staff, financial accounting, RBAC, and a site-owner (super-admin) control plane.

It is a **two-package monorepo**:

| Package | Location | Runtime |
|---|---|---|
| `smart-medicare` (v1.3.1) | repo root | Browser SPA + PWA |
| `smart-health-manager-server` (v1.0.0) | `server/` | Node.js REST API |

Both are `"type": "module"` (ESM). There is no shared workspace manifest and no monorepo tool — the two packages are installed independently and communicate only over HTTP.

### 1.1 Frontend stack

| Layer | Choice | Version (root `package.json`) |
|---|---|---|
| UI runtime | React + React DOM | `^19.3.0` |
| Language | TypeScript | `^6.0.3` |
| Bundler | Vite (rolldown-based) | `^8.2.2` |
| Styling | Tailwind CSS v4 (CSS-first, **no** `tailwind.config`) | `^4.3.3` |
| Component kit | shadcn/ui on Radix primitives, `src/components/ui/` | Radix 12 pkgs |
| Routing | react-router-dom, declarative `<Routes>` (no data router) | `^7.18.3` |
| Forms | react-hook-form + zod | `^7.87.0` / `^4.6.1` |
| Animation | motion | `^13.2.0` |
| Charts | recharts + d3 | `^3.10.1` / `^7.9.0` |
| PWA | vite-plugin-pwa (Workbox) | `^1.3.0` |
| Auth protocol client | `@simplewebauthn/browser` | `^14.0.0` |
| Reports | jspdf, html2canvas, qrcode, input-otp | various |
| Class merging | `clsx` + `tailwind-merge` (`cn()` in `src/lib/utils.ts`) | `^2.1.1` / `^3.6.0` |
| Icons | lucide-react | `^1.43.0` |

Notes:

- **Tailwind v4 is configured entirely in CSS.** The only `tailwind.config.js` in the repo is `src/docs/tailwind.config.js`, which belongs to the separate docs site, not the app. The app is styled via `@theme inline` in `src/index.css` plus the `@tailwindcss/vite` plugin.
- **Fonts are self-hosted** (`@fontsource/newsreader`, `@fontsource/ibm-plex-sans`, `@fontsource/ibm-plex-mono`) and served from the app origin. No font CDN request is made at runtime — deliberate, so every outbound request stays auditable for HIPAA scope (`src/index.css:15-93`).
- `@google/genai` is declared in the **frontend** dependency list but is **not imported anywhere** (see [§11](#11-known-issues-and-gaps-verified)).

### 1.2 Backend stack

| Layer | Choice | Version (`server/package.json`) |
|---|---|---|
| HTTP | Express | `^5.2.1` |
| Language | TypeScript, run by `tsx watch` | `^7.0.2` (dev runner `tsx ^4.23.13`) |
| Database | mysql2 (pooled, positional `?` params) | `^3.24.4` |
| Auth | jsonwebtoken, bcryptjs, `@simplewebauthn/server` | `^9.0.3`, `^3.0.3`, `^14.0.1` |
| Hardening | helmet, cors, express-rate-limit, express-validator, express-session, cookie-parser | 8 / 2 / 8 / 7 / 1 / 1 |
| Jobs | node-cron | `^4.6.0` |
| Integrations | twilio, stripe, nodemailer, axios | `^6.1.0`, `^22.6.2`, `^10.0.9`, `^1.20.0` |
| Documents | multer, check-disk-space | `^2.4.0`, `^3.4.0` |
| Reports | exceljs, pdfkit, ical-generator, rrule | `^4.4.0`, `^0.20.2`, `^11.1.1`, `^2.8.1` |

### 1.3 Ports

| Service | Port | Source |
|---|---|---|
| Frontend dev/preview | **5175** (`VITE_PORT`), `strictPort: true` | `vite.config.ts:145-154` |
| API (HTTP) | **5000** (`PORT`) | `server/src/index.ts:46` |
| API (HTTPS) | **8443** (`HTTPS_PORT`) | `server/src/index.ts:47` |
| MySQL | **3306** | `.env.example` |

The API is a **separate origin** from the app (`:5000` vs `:5175`). This is why CSRF needs the header fallback and why the SSE stream passes the JWT in a query string (§5.5).

### 1.4 Quality gates

Enforced in `AGENTS.md` §4 and mirrored by the `verify` scripts and CI (§10.1).

| Layer | Command | Gate |
|---|---|---|
| Frontend lint | `npm run lint` | no new errors |
| Frontend types | `npm run type-check` | clean |
| Frontend tests | `npm test -- --run` | all green |
| Frontend build | `npm run build` | clean |
| Backend lint | `cd server && npm run lint` | no new errors |
| Backend build | `cd server && npm run build` | clean |
| Backend tests | `cd server && npm test -- --run` | all green |
| E2E | `npx playwright test` | all green |

---

## 2. Architecture

### 2.1 System context

```mermaid
flowchart TB
    subgraph Browser["Browser — React SPA + Service Worker"]
        UI["Pages &amp; components"]
        CTX["AuthContext / ThemeContext / NotificationContext / AuditContext"]
        CLIENT["ApiService — src/services/api.ts<br/>fetch, Bearer + X-XSRF-Token"]
        SW["Service Worker — Workbox<br/>NetworkOnly for /api/patients"]
        LSTORE[("localStorage<br/>JWT, cached patients, vitals")]
        UI --> CTX --> CLIENT
        UI <--> LSTORE
        CLIENT -. pre-cache only .-> SW
    end

    subgraph API["Express API — server/src"]
        MW["helmet · cors · json · session · CSRF · rate limit"]
        ROUTES["routes/ — mount + RBAC guard"]
        CTRL["controllers/ — validation + orchestration"]
        SERV["services/ — business logic, cron, integrations"]
        DBPOOL["config/database.ts<br/>mysql2 pool, connectionLimit 10"]
        MW --> ROUTES --> CTRL --> SERV --> DBPOOL
    end

    subgraph Data["Storage"]
        MYSQL[("MySQL 8 — 32 tables")]
        UPLOADS[("server/uploads — local docs<br/>onedrive:// · googledrive://")]
        BACKUPS[("server/backups — mysqldump")]
    end

    subgraph External["Third parties"]
        TWILIO["Twilio — SMS + WhatsApp"]
        STRIPE["Stripe — charges"]
        SMTP["SMTP — nodemailer"]
        MS["Microsoft Graph — OneDrive"]
        GD["Google Drive API"]
        GHS[("External Ghana Health Service DB")]
    end

    CLIENT -- "HTTPS/JSON<br/>Bearer JWT" --> MW
    API --> MYSQL
    API --> UPLOADS
    API --> BACKUPS
    SERV --> TWILIO & STRIPE & SMTP & MS & GD & GHS
```

### 2.2 Backend layering

The API is strictly layered, and the rule is enforced by convention throughout `server/src`:

```mermaid
flowchart LR
    R["routes/*.routes.ts<br/>mount path, router verbs,<br/>authenticate + requirePermission"]
    C["controllers/*.controller.ts<br/>express-validator chains,<br/>validation + orchestration"]
    S["services/*.service.ts<br/>business logic, integrations,<br/>external APIs"]
    D["config/database.ts<br/>mysql2 pool, parameterized SQL"]
    X["database/*.sql<br/>schema.sql · seed.sql"]

    R --> C --> S --> D
    S -.-> U["utils/*<br/>crypto · totp · webauthn · mail · sms"]
    X -.-> D
```

- **routes** declare the path, HTTP verb, the guard, and the controller function. Business rules do not live here.
- **controllers** run `express-validator` chains and orchestrate. They call `pool.query` for simple CRUD and delegate anything with real logic to a service.
- **services** hold domain logic and all third-party integrations. They never touch Express.
- **database** holds `schema.sql` (516 lines, 32 tables) and `seed.sql` (dependency-ordered, idempotent).

### 2.3 Middleware chain

Order matters and is fixed in `server/src/index.ts:74-156`:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Express app
    participant MW as Global middleware
    participant RT as Route + guards
    participant CT as Controller
    participant DB as MySQL pool

    C->>S: request
    S->>MW: helmet() → CORS allow-list → express.json()
    S->>MW: morgan('dev') → cookieParser() → session()
    S->>MW: generateCsrfToken (sets XSRF-TOKEN + X-XSRF-Token)
    S->>MW: validateCsrfToken (skips safe verbs, Bearer reqs)
    S->>MW: apiLimiter (100 / 15 min per IP)
    S->>RT: dispatch to mounted router
    RT->>RT: authenticate (JWT) → enforcePasswordChange
    RT->>RT: requirePermission(module, action) + hospital scope
    RT->>RT: validate (express-validator) + upload (multer)
    RT->>CT: controller(req, res)
    CT->>DB: parameterized SELECT / INSERT / UPDATE
    DB-->>CT: rows
    CT-->>C: JSON
    Note over S: notFoundHandler (404) → errorHandler (4xx/5xx)
```

Exact order from source (`server/src/index.ts`): `helmet` (75) → `cors` (84) → `express.json` (98) → `morgan` (99) → `cookieParser` (100) → `session` (101) → `generateCsrfToken` (107) → `validateCsrfToken` (108) → `apiLimiter` on `/api/` (112) → `/uploads` static (115) → routes (134-152) → `notFoundHandler` (155) → `errorHandler` (156).

`scheduleBackups()` is invoked at line 109 as a side effect of module loading.

### 2.4 Frontend provider tree

From `src/App.tsx:166-182`:

```mermaid
flowchart TD
    BR["BrowserRouter"] --> TP["ThemeProvider<br/>dark default, localStorage"]
    TP --> AP["AuthProvider<br/>JWT in localStorage['token']"]
    AP --> AUD["AuditProvider"]
    AUD --> NP["NotificationProvider<br/>30s poll when authenticated"]
    NP --> SM["ShortcutManager"]
    NP --> EB["ErrorBoundary<br/>class, getDerivedStateFromError"]
    EB --> AR["AppRoutes — Suspense + &lt;Routes&gt;"]
    NP --> DO["ApiDebugOverlay<br/>DEV only"]
```

- `AuditProvider` and `NotificationProvider` must sit **inside** `AuthProvider` because both call `useAuth()`.
- All 39 page components are lazy via `timedLazy()` (`React.lazy` + User Timing marks). Layouts and guards are eagerly imported.
- `ThemeProvider` applies the theme class to `<html>`, `<body>` **and** a wrapper `<div>`, and defaults to **dark**.

### 2.5 Route guards

```mermaid
flowchart LR
    PUB["PublicLayout<br/>/ · /landing · /about-us · /contact-us · /faq"]
    AUTH["Standalone auth pages<br/>/auth/login · /auth/register · /auth/two-factor · ..."]
    SA["SuperAdminRoute<br/>role = super_admin and scope ≠ hospital"]
    PR["ProtectedRoute<br/>isAuthenticated only — no role gate"]
    CATCH["path='*' → Navigate to '/'"]

    PUB --> AUTH
    AUTH --> SA
    SA --> PR
    PR --> CATCH
```

- `ProtectedRoute` (`src/App.tsx:81-86`) checks **authentication only**. There is no route-level role gate on the 16 application routes — per-page RBAC is done ad hoc through `useAuth().hasPermission()`.
- `SuperAdminRoute` (`src/components/SuperAdminRoute.tsx:6-37`) additionally requires role `super_admin`/`Super Admin`, rejects hospital-scoped identities, and redirects to the matching privileged login page.
- Both guards call `useSessionTimeout()` (30-minute idle timeout, 5-minute warning).

---

## 3. Project Structure

```
smart-health-management/
├── index.html                     # SPA entry, loads /src/main.tsx
├── package.json                   # frontend manifest, type: module
├── components.json                # shadcn/ui config (new-york, cssVariables)
├── tsconfig.json                  # solution-style: references app + node
├── tsconfig.app.json              # strict, bundler resolution, @/* alias
├── tsconfig.node.json             # for vite.config.ts
├── vite.config.ts                 # react + tailwindcss + VitePWA
├── vitest.config.ts               # root unit tests (happy-dom)
├── playwright.config.ts           # e2e (chromium, reuseExistingServer)
├── playwright.preview.config.ts   # e2e against `vite preview` on :3001
├── eslint.config.js               # flat config
├── setupTests.ts → src/setupTests.ts
│
├── e2e/                           # Playwright specs (gitignored, force-added)
├── public/                        # index.html assets, images/, pwa icons
│
├── src/                           # ── FRONTEND ──────────────────────────
│   ├── main.tsx                   # entry: StrictMode + createRoot
│   ├── App.tsx                    # provider shell + <Routes> tree
│   ├── index.css                  # Tailwind v4 theme + design tokens
│   ├── api/                       # secondary, Zod-validated clients
│   │   ├── patientService.ts
│   │   ├── services/patientService.ts
│   │   └── schemas/               # patient, appointment, user schemas
│   ├── assets/images/
│   ├── components/
│   │   ├── ui/                    # 26 shadcn/ui primitives
│   │   ├── auth/ common/ dashboard/ emergency/ handover/ layout/
│   │   ├── patients/ pharmacy/ search/ security/ staff/
│   │   ├── super-admin/ vitals/ voice/
│   │   ├── Logo.tsx  SuperAdminRoute.tsx  ShortcutManager.tsx
│   │   ├── OfflineIndicator.tsx  PWAInstallButton.tsx  ApiDebugOverlay.tsx
│   │   └── VoiceDictationButton.tsx
│   ├── contexts/                  # Auth, Theme, Audit, Notification
│   ├── hooks/                     # use-mobile, useSessionTimeout, useFormAutoSave,
│   │                              # useOnlineStatus, usePWAInstall
│   ├── layouts/SuperAdminLayout.tsx
│   ├── lib/                       # api.ts (safeApiCall), hospitalScope.ts,
│   │                              # postAuthRoute.ts, utils.ts (cn)
│   ├── pages/                     # 39 route components (+ colocated tests)
│   ├── services/                  # api.ts (ApiService), analytics.ts, vitalsService.ts
│   ├── tests/                     # auth.test.tsx, CriticalVitalsAlertWidget.test.tsx
│   ├── types/vitals.ts
│   ├── utils/                     # appointments, auditExport, csv, triage,
│   │                              # vitalsVoiceParser, webauthn
│   ├── docs/                      # SEPARATE docs site (own package.json) — not app code
│   └── server/                    # empty (legacy mock API removed)
│
├── server/                        # ── BACKEND ───────────────────────────
│   ├── package.json               # type: module, scripts incl. db:setup
│   ├── tsconfig.json              # strict; excludes src/tests from build
│   ├── vitest.config.ts           # node environment, src/tests/**
│   ├── certs/                     # gitignored TLS material (key.pem, cert.pem)
│   ├── uploads/                   # local document storage root
│   ├── backups/                   # mysqldump output
│   └── src/
│       ├── index.ts               # app assembly, middleware order, mounts
│       ├── config/                # env.ts (getSecret), database.ts (pool)
│       ├── routes/                # 20 route modules → 134 endpoints
│       ├── controllers/           # 20 controllers
│       ├── services/              # 13 services + reportFormatters/
│       ├── middleware/            # auth, csrf, errorHandler, notFoundHandler, validator
│       ├── utils/                 # encryption, mail, sms, totp, webauthn
│       ├── jobs/                  # backup.job.ts, inventory.job.ts
│       ├── events/permissions.ts  # in-memory SSE broadcaster
│       ├── database/              # schema.sql, seed.sql, run-sql.ts, create-db.ts
│       ├── types/                 # express.d.ts, pdfkit.d.ts
│       └── tests/                 # 18 backend test files
│
├── docs/                          # LOCAL ONLY (gitignored) — this file, logs
├── ai/                            # LOCAL ONLY — agent memory
├── .opencode/                     # LOCAL ONLY — agents, skills, commands
├── scripts/generate-secrets.mjs   # LOCAL ONLY — hex secret generator
└── .github/workflows/ci.yml       # 3 required status checks
```

> **Stale directory:** `src/server/` is empty and `src/server/mockApi.ts` (the dev mock API referenced by `AGENTS.md` §1, `README.md:118`, `DOCUMENTATION.md:332` and `playwright.config.ts:35`) **no longer exists**. `vite.config.ts` has no `server.proxy` and no mock middleware.

---

## 4. Core Components

### 4.1 Entry points

| File | Role |
|---|---|
| `server/src/index.ts` | Backend entry. Loads env **first** (`import './config/env.js'` at line 5), assembles middleware, mounts 20 routers, registers CSRF + rate limiting, starts HTTP and (conditionally) HTTPS listeners. |
| `src/main.tsx` | Frontend entry. Imports `index.css`, emits `performance.mark('app:bootstrap')`, renders `<StrictMode><App /></StrictMode>`. |
| `src/App.tsx` | Provider shell (`App`) + route tree (`AppRoutes`), wrapped in one `<Suspense fallback={<PageLoader />}>`. |

> The comment at `server/src/index.ts:1-4` documents a hard-won constraint: because ESM hoists imports, env loading **must** be the first import statement, or `config/database.ts` builds its pool from an empty `process.env`.

### 4.2 Frontend contexts

| Context | State | Persistence | Notes |
|---|---|---|---|
| `AuthContext.tsx` | `user`, `isAuthLoading`, `mfaPending`, `mfaPendingUser`, `mfaPendingToken` | `localStorage['token']` | Rehydrates via `api.getMe()`; on failure removes the token. Opens an SSE stream on `/api/roles/stream` to live-update permissions. |
| `ThemeContext.tsx` | `theme: 'dark' \| 'light'` | `localStorage['health_manager_theme']` | **Dark is the default.** |
| `NotificationContext.tsx` | `notifications[]`, unread/pending counts | `health_manager_notifications`, `health_manager_prescriptions`, `health_manager_alerted_15min_appts` | Polls every 30 s **only when authenticated**. |
| `AuditContext.tsx` | stateless | `localStorage['auditLogs']` (last 100) | `logAction(action, module, details?)`; no-op when logged out. |

`AuthContext.hasPermission()` grants everything to `super_admin`/`Super Admin`; hospital-scoped checks test `HOSP-001:patients:view`, then `HOSP-001:view`, then the legacy `all:view`.

### 4.3 The API client

`src/services/api.ts` exports a single flat instance — **not** namespaced sub-clients:

```ts
export const api = new ApiService();   // src/services/api.ts:1120
export const API_ORIGIN = ...;         // base URL with a trailing /api stripped
```

| Concern | Implementation |
|---|---|
| Transport | native `fetch` (no axios, no interceptors, **no timeout**, no `AbortController`) |
| Base URL | `import.meta.env.VITE_API_URL \|\| '/api'` (line 106); DEV-only rewrite when it contains `localhost:5600` |
| Auth header | `Authorization: Bearer <localStorage['token']>` via `getHeaders()` (178-198) |
| CSRF | `ensureCsrfToken()` → `GET /auth/csrf` → read `x-xsrf-token`; falls back to the `XSRF-TOKEN` cookie (151-198) |
| CSRF send rule | sent **only when no Bearer token is present** (193-195) |
| 401 handling | **none** — no auto-refresh, no replay queue. `AuthContext` force-logs-out instead (215-219) |
| Errors | `handleResponse` throws `new Error(body.error)`, **discarding the HTTP status** (200-206) |
| Caching | a private in-memory `cache` object (line 115) written by the `getPatients`/`getPatient`/`getAppointments`/`getHospitals`/`getStaff`/`getDocuments` reads, with **no eviction or invalidation** |

Method surface (~90 methods): `login`, `register`, `requestDemo`, `forgotPassword`, `resetPassword`, `verifyTwoFactor`, `verifyRecovery`, `totpEnroll/Confirm/Disable`, `changePassword`, `postponePasswordChange`, `getMe`, `getMfaEvents`, `webauthn*` (6), `get/create/update/deletePatients`, `getDashboardStats`, `getFinancialForecast`, `getResourceOptimization`, `importGhanaHealthData`, `getPatientLoadPredictions`, `getGhanaHealthData`, appointment CRUD + `getDoctorAvailability`, hospital CRUD + `getDepartmentsByHospital`, staff CRUD, document CRUD + `uploadDocument`/`downloadDocument`/`previewDocument`, account/transaction CRUD, `getPharmacyReport`, `getMedicines`, supplier/purchase-order CRUD, `getRoles`/`createRole`, `getSettings`/`updateSettings`, and 14 super-admin operations (`triggerBackup`, `triggerRestore`, `getBackups`, `getAuditLogs`, `getSystemStatus`/`Health`, `getAllHospitalsAdmin`, `triggerUpgrade`, `getSystemSettings`/`updateSystemSetting`, `getAllUsers`, `updateUserStatus`, `resetUserPassword`).

A second, partially duplicate layer exists: `src/api/patientService.ts`, `src/api/services/patientService.ts` and `src/lib/api.ts` (`safeApiCall`, `handleApiError`, `getApiMetrics`). `src/api/patientService.ts` is imported nowhere — dead code.

### 4.4 Backend middleware

| Export | File | Behaviour |
|---|---|---|
| `authenticate` | `middleware/auth.ts:15-46` | Reads the token from `Authorization` (naively `split(' ')[1]`, not validated as `Bearer`) **or** `req.query.token` (SSE workaround). `jwt.verify` with no `algorithms`/`issuer`/`audience` constraint. Sets `req.user = { id, email, role, hospital_id? }`. 401 on missing/invalid. |
| `requirePermission(module, action)` | `middleware/auth.ts:64-161` | See §4.5. |
| `authorize(...roles)` | `middleware/auth.ts` | Role-string allow-list; 401/403. |
| `enforcePasswordChange` | `middleware/auth.ts:163-202` | 403 when `password_must_change` and `password_postpone_count >= PASSWORD_MAX_POSTPONES` (default 3). Exempts `/api/auth/change-password`, `/api/auth/postpone-password-change`, `/api/auth/logout`, `/api/auth/me`. |
| `generateCsrfToken` | `middleware/csrf.ts` | Seeds `req.session._csrfSecret` (100 random bytes), emits `sha1(secret)` base64 as both the `XSRF-TOKEN` cookie and the `X-XSRF-Token` header. |
| `validateCsrfToken` | `middleware/csrf.ts` | Skips `GET`/`HEAD`/`OPTIONS`, `/api/analytics/event`, `/api/demo-requests`, and **any request bearing a `Bearer` header**. Accepts `body._csrf` or `x-xsrf-token`; 403 on mismatch. |
| `validate` | `middleware/validator.ts` | `validationResult(req)` → 400 `{ errors: [...] }`, else `next()`. |
| `errorHandler` | `middleware/errorHandler.ts` | 4-arg terminal handler; maps `MulterError` → 400 and `entity.parse.failed` → 400 `Invalid JSON payload`; otherwise `err.message`; 500 default. |
| `notFoundHandler` | `middleware/notFoundHandler.ts` | 404 `{ error: 'Not found' }`. |

### 4.5 RBAC model

`requirePermission(module, action)` where `action ∈ 'view' | 'add' | 'edit' | 'delete'` interpolates into the column `` `p.can_${action}` ``.

**13 module strings are used across the routes**, and they must match the seeded `permissions.module` values exactly:

`appointments`, `dashboard`, `documents`, `financial`, `hospitals`, `patients`, `pharmacy`, `purchaseOrder`, `role`, `settings`, `staff`, `superAdmin`, `supplier`

Plus the wildcard row `module = 'all'`.

Evaluation order, **with no caching of any kind** — every guarded request costs up to three round trips:

1. `SELECT role_id FROM users WHERE id = ?`
2. `SELECT can_<action> FROM permissions WHERE role_id = ? AND module = 'all'`
3. `SELECT can_<action> FROM permissions WHERE role_id = ? AND module = ?`

Then **hospital scoping** for `patients`, `staff`, `appointments` and `purchaseOrder`: `req.user.hospital_id` must exist (403 `Missing hospital context`) and must equal the requested hospital, read from `req.query.hospital || req.query.hospitalId || req.body.hospitalId || req.params.hospitalId` (403 `Hospital mismatch`).

### 4.6 Services

| Service | Responsibility | External deps |
|---|---|---|
| `storage.service.ts` | `IStorageProvider` interface, local-disk provider, provider factory (`local`/`onedrive`/`googledrive`), `getStorageUsage()` | fs, `check-disk-space`, uuid |
| `onedrive.storage.service.ts` | `OneDriveStorageProvider`; paths stored `onedrive://<itemId>` | axios → Microsoft Graph |
| `googledrive.storage.service.ts` | `GoogleDriveStorageProvider`; paths stored `googledrive://<fileId>` | axios → Google Drive API |
| `oauth.service.ts` | Refresh-token exchanges for both cloud providers | axios |
| `stripe.service.ts` | Lazy Stripe singleton; `createStripeCustomer`, `createStripeCharge` | stripe |
| `whatsapp.service.ts` | `sendWhatsAppMessage` — **swallows errors** | twilio |
| `drugInteractions.service.ts` | Category-pair interaction rules; `validatePrescription()` aggregates severity | pool |
| `inventory.service.ts` | Low-stock scan → auto purchase orders per supplier, in a transaction | pool, uuid |
| `patientLoadPrediction.service.ts` | Deterministic 7-day load forecast from 12 weeks of appointments | pool |
| `ghanaHealthService.service.ts` | Optional read-only import from an **external** GHS MySQL database | mysql2, pool |
| `cron.service.ts` | `scheduleBackups()` — daily `0 0 * * *` mysqldump | node-cron |
| `reportFormatters/pdf.ts` | A4 PDF report builder (returns a `PDFDocument`, not a Buffer) | pdfkit |
| `reportFormatters/xlsx.ts` | `.xlsx` workbook buffer; sanitises the sheet name | exceljs |

### 4.7 Storage provider hierarchy

```mermaid
classDiagram
    class IStorageProvider {
        <<interface>>
        +upload(file, patientId, category)
        +download(documentId)
        +preview(documentId)
        +getMetadata(documentId)
        +delete(documentId)
        +getSignedUrl(documentId, mode)? 
    }

    class LocalStorageProvider {
        +calculateDirectorySize(dir)
        -uploadsBase
        -enforceQuota()
    }

    class OneDriveStorageProvider {
        -userId
        -getValidAccessToken()
    }

    class GoogleDriveStorageProvider {
        -userId
        -getValidAccessToken()
        +getSignedUrl()
    }

    IStorageProvider <|.. LocalStorageProvider
    IStorageProvider <|.. OneDriveStorageProvider
    IStorageProvider <|.. GoogleDriveStorageProvider

    class storageFactory {
        <<module function>>
        +getStorageProvider(storageType, userId)
        +getStorageUsage()
    }

    storageFactory ..> IStorageProvider : instantiates
```

Local layout: `server/uploads/{patientId|unassigned}/{category|uncategorized}/{documentId}/version-1/{filename}`, quota from `LOCAL_STORAGE_QUOTA_BYTES`.

> Both cloud providers' `upload(file)` takes one parameter while the interface declares three (`file, patientId, category`) — the extra arguments are dropped.

### 4.8 Utils

| File | Provides |
|---|---|
| `encryption.ts` | **AES-256-CBC**. `ENCRYPTION_KEY` must be 32-byte hex, `ENCRYPTION_IV` 16-byte hex, both read at import time. The IV is **static per key** and CBC carries **no auth tag**. In production an unset key **throws at import**; otherwise it warns and `encrypt`/`decrypt` become identity functions. Consumers: `patient.controller.ts:5`, `staff.controller.ts:5`. |
| `totp.ts` | Pure `node:crypto`, zero deps. RFC 6238 TOTP (HMAC-SHA1, 6 digits, 30 s period, ±1 step window), `timingSafeEqual` comparison, `randomBytes(20)` secrets, 10 recovery codes `XXXXX-XXXXX` hashed with **SHA-256, no salt** (justified in-code by ~30 bits of entropy). |
| `webauthn.ts` | RP config from env; `userHandleFor(userId)` = first 16 bytes of `sha256(userId)`; challenges transported as a **5-minute JWT** (`purpose: 'webauthn-challenge'`); `sanitizeDeviceName`. |
| `mail.ts` | nodemailer transport from `SMTP_*`; `sendEmail({to, subject, text, html})`; rethrows with `cause`. |
| `sms.ts` | Twilio client built **lazily** (so an unset SID cannot abort boot); `sendSms` rethrows. |

### 4.9 Scheduled jobs

| Job | Schedule | Effect |
|---|---|---|
| `cron.service.ts` → `scheduleBackups()` | `0 0 * * *` | `mysqldump` to `backups/backup_<ts>.sql`. Password passed **only** via the `MYSQL_PWD` env var, never argv. Invoked with a stub `req = {}`, so the `audit_logs` insert inside `triggerBackup` is skipped. |
| `jobs/backup.job.ts` | `BACKUP_CRON`, default `0 3 * * *` | Recursive `fs.copyFileSync` of `uploads/` into `backups/`. **No rotation or pruning.** (`.env.example` ships `0 2 * * *`, overriding the code default.) |
| `jobs/inventory.job.ts` | hardcoded `0 0 * * *` | `checkStockAndCreatePurchaseOrders()`. `REORDER_THRESHOLD = 10`; quantity **50**, unit price **10** and `hospital_id = 'your-hospital-id'` are hardcoded placeholders. |

Both `jobs/*` are imported purely for side effects at `server/src/index.ts:40-41`.

### 4.10 Realtime permission broadcast

```mermaid
sequenceDiagram
    participant SA as SuperAdmin / admin
    participant RC as role.controller
    participant EV as events/permissions.ts
    participant RT as roles.routes /stream
    participant APP as Any signed-in SPA
    participant AC as AuthContext

    SA->>RC: PUT /api/roles/:id/permissions
    RC->>EV: broadcast({type:'permission_updated', roleId, module})
    EV->>RT: write data: {...}
    RT-->>APP: SSE frame
    APP->>AC: onmessage → type in [permission_updated, role_updated, role_deleted, role_created]
    AC->>AC: fetchUser() → re-read /auth/me → new permission set
```

`events/permissions.ts` is an **in-process `Set` of response writers**, not an `EventEmitter`. Only `role.controller.ts` publishes; only `GET /api/roles/stream` subscribes. `removeClient(res)` is a **no-op** (it cannot key by `res`), so listeners are only reclaimed when the client disconnects — a known leak (acknowledged in its own comment).

---

## 5. Data Flow

### 5.1 Password login with optional TOTP

Source: `server/src/controllers/auth.controller.ts:12-137`.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant LP as LoginPage
    participant AP as ApiService
    participant AL as apiLimiter + loginLimiter
    participant LC as auth.controller.login
    participant DB as MySQL

    U->>LP: submit email + password
    LP->>AP: api.login() — awaits ensureCsrfToken()
    AP->>AL: POST /api/auth/login<br/>X-XSRF-Token, no Bearer
    AL->>LC: after CSRF validation (5 req / 5 min per IP)
    LC->>DB: SELECT u.*, h.hospital_id AS hospital_code<br/>FROM users u LEFT JOIN hospitals h
    DB-->>LC: user row

    alt no user
        LC-->>AP: 401 Invalid credentials
    else status='locked' and locked_until in future
        LC-->>AP: 423 Account is locked
    else password mismatch
        LC->>DB: login_attempts = login_attempts + 1
        LC->>DB: if attempts ≥ 5 → status='locked', locked_until = now+15min
        LC-->>AP: 401 Invalid credentials
    else password ok
        LC->>DB: reset attempts, status='active', last_login=NOW()
        LC->>DB: SELECT name FROM roles WHERE id = ?
        alt totp_secret present
            LC-->>AP: requiresMfa + tempToken (5 min, mfa_pending) — NO full JWT
            AP-->>LP: mfaPendingUser
            U->>LP: 6-digit code
            LP->>AP: api.verifyTwoFactor(tempToken, code)
            AP->>LC: POST /api/auth/verify-2fa (twoFactorLimiter 5 / 5 min)
            LC->>DB: log MFA event
            LC-->>AP: full JWT (24 h) + permissions[]
        else no TOTP
            LC-->>AP: JWT (24 h) + permissions[] + password_must_change
        end
    end
    AP-->>LP: store localStorage['token']
    LP->>AP: api.getMe() on reload → rehydrate user
```

### 5.2 Authenticated PHI request (RBAC + hospital scoping)

```mermaid
sequenceDiagram
    autonumber
    participant PG as Page component
    participant AP as ApiService
    participant EX as Express
    participant AU as authenticate
    participant PC as enforcePasswordChange
    participant PP as requirePermission
    participant CT as Controller
    participant POOL as mysql2 pool

    PG->>AP: api.getPatients({ hospitalId })
    AP->>EX: GET /api/patients?hospitalId=H1<br/>Authorization: Bearer <JWT>
    Note over AP: No X-XSRF-Token — CSRF validation is skipped<br/>for any request carrying a Bearer header
    EX->>AU: verify JWT → req.user {id, email, role, hospital_id}
    EX->>PC: 403 if password change overdue and postpones exhausted
    EX->>PP: requirePermission('patients', 'view')
    PP->>POOL: 1) SELECT role_id FROM users WHERE id = ?
    PP->>POOL: 2) permissions WHERE module = 'all'
    PP->>POOL: 3) permissions WHERE module = 'patients'
    Note over PP: 3 round trips per request — no cache
    PP->>PP: hospital scope: req.user.hospital_id must equal requested hospital
    PP-->>EX: allow (or 403 Hospital mismatch)
    EX->>CT: getAllPatients
    CT->>POOL: SELECT … WHERE hospital_id = ? (parameterized ?)
    POOL-->>CT: rows
    CT-->>AP: 200 JSON
    AP-->>PG: patients[] (+ writes localStorage['cached_patients'])
```

### 5.3 Document upload through the storage abstraction

```mermaid
sequenceDiagram
    autonumber
    participant DP as DocumentsPage
    participant AP as ApiService
    participant MU as multer (memoryStorage)
    participant DC as document.controller
    participant FA as getStorageProvider()
    participant SP as IStorageProvider impl
    participant DB as MySQL
    participant FS as server/uploads | cloud API

    DP->>AP: api.uploadDocument(file, patientId, category)
    Note over AP: bare headers — no Content-Type, so the<br/>FormData boundary survives
    AP->>MU: POST /api/documents (multipart)
    MU-->>DC: req.file.buffer
    DC->>FA: getStorageProvider('local' | 'onedrive' | 'googledrive', userId)
    FA-->>DC: provider instance
    DC->>SP: upload(file, patientId, category)
    SP->>SP: enforce LOCAL_STORAGE_QUOTA_BYTES (local only)
    SP->>FS: write buffer / PUT to Graph or Drive API
    FS-->>SP: ok (or fileId)
    SP-->>DC: metadata
    DC->>DB: INSERT INTO documents (document_id UUID, file_path, storage_type, file_size …)
    DC-->>AP: 201 document row
```

### 5.4 Offline write path (patient mutations)

```mermaid
sequenceDiagram
    autonumber
    participant U as User (offline)
    participant PP as PatientsPage
    participant AP as ApiService
    participant LS as localStorage
    participant EX as Express

    U->>PP: create / update / delete a patient
    PP->>AP: api.createPatient(...) — fetch throws (offline)
    AP->>LS: push record + offlineAction CREATE|UPDATE|DELETE<br/>+ clientUpdatedAt, id = 'offline-' + Date.now()
    AP-->>PP: { message: '… offline' } (resolved, not rejected)

    Note over U,LS: Reads fall back to the cached_patients snapshot<br/>with search/status/hospital filtering applied client-side

    U->>PP: reconnect
    PP->>AP: subsequent getPatients() succeeds
    AP-->>PP: server truth (the queued writes are never replayed)
```

Note: queued offline mutations are stored but **never automatically replayed**; `src/services/api.ts:509-564` writes them, and no sync routine reads them back. The UI's "Sync PWA Offline Data" button (`OfflineStatusBadge.tsx:46-52`) is a simulated no-op (`setTimeout` + toast).

### 5.5 SSE permission stream

The JWT is passed as `?token=` because `EventSource` cannot set headers (`AuthContext.tsx:228-233`), which is why `authenticate` accepts `req.query.token` as a fallback. The trade-off is documented in-code: the token can appear in access logs and referrers. Mitigation is that the endpoint sits behind `authenticate` + `enforcePasswordChange` and the token is short-lived.

---

## 6. Data Model

32 tables in `server/src/database/schema.sql` (516 lines). Conventions throughout:

- Primary keys are `BIGINT UNSIGNED AUTO_INCREMENT` on the identity/finance tables; the pharmacy tables use `VARCHAR(64)` UUID-style keys.
- Business tables carry a human-readable surrogate id (`patient_id`, `staff_id`, `appointment_id`, `invoice_id`, …) that is `UNIQUE` and indexed.
- Every table has `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`; mutable tables add `updated_at … ON UPDATE CURRENT_TIMESTAMP`.
- Enum status columns are used liberally (`active|inactive|locked`, `scheduled|completed|cancelled`, `pending|ordered|shipped|delivered|cancelled`, …).

### 6.1 Identity, RBAC and tenancy

```mermaid
erDiagram
    roles ||--o{ users : "employs"
    roles ||--o{ permissions : "grants"
    hospitals ||--o{ departments : "contains"
    hospitals ||--o{ users : "scopes"
    departments ||--o{ users : "scopes"
    users ||--o| staff : "profile"
    users ||--o{ audit_logs : "writes"
    users ||--o{ webauthn_credentials : "registers"
    users ||--o{ settings : "updates"
    users ||--o{ super_admin_settings : "updates"
    hospitals ||--o{ staff : "employs"
    departments ||--o{ staff : "employs"

    roles {
        BIGINT id PK
        VARCHAR name UK
        TEXT description
        INT user_count
    }
    permissions {
        BIGINT id PK
        BIGINT role_id FK
        VARCHAR module UK
        BOOLEAN can_view
        BOOLEAN can_add
        BOOLEAN can_edit
        BOOLEAN can_delete
    }
    users {
        BIGINT id PK
        BIGINT role_id FK
        VARCHAR email UK
        VARCHAR password
        ENUM status
        INT login_attempts
        DATETIME locked_until
        BOOLEAN password_must_change
        INT password_postpone_count
        VARCHAR totp_secret
        JSON recovery_codes
        BIGINT hospital_id FK
        BIGINT department_id FK
    }
    webauthn_credentials {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR credential_id UK
        TEXT public_key
        INT counter
        VARCHAR device_name
        DATETIME last_used_at
    }
    audit_logs {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR action
        VARCHAR module
        BIGINT record_id
        TEXT old_value
        TEXT new_value
        VARCHAR ip_address
    }
```

> `users.hospital_id` and `users.department_id` are added by a **follow-up `ALTER TABLE`** (`schema.sql:102-104`) because those tables are created after `users`. The header comment at lines 90-101 states plainly that re-running the schema against a populated database is **not** a supported path (the constraints have no `IF NOT EXISTS` and fail with `ER_FK_DUP_NAME`); use `seed.sql`, which is idempotent.

### 6.2 Clinical

```mermaid
erDiagram
    hospitals ||--o{ patients : "treats"
    patients ||--o{ medical_history : "has"
    patients ||--o{ allergies : "has"
    patients ||--o{ appointments : "books"
    patients ||--o{ prescriptions : "receives"
    staff ||--o{ appointments : "attends"
    staff ||--o{ prescriptions : "writes"
    departments ||--o{ appointments : "hosts"
    appointments ||--o{ appointment_reminders : "reminds"
    medicines_inventory ||--o{ medicine_batches : "batched"

    patients {
        BIGINT id PK
        VARCHAR patient_id UK
        VARCHAR first_name
        VARCHAR last_name
        INT age
        ENUM gender
        VARCHAR phone
        VARCHAR email
        TEXT address
        BIGINT hospital_id FK
        DATE last_visit
        ENUM status
    }
    medical_history {
        BIGINT id PK
        BIGINT patient_id FK
        VARCHAR condition_name
        DATE diagnosis_date
        TEXT notes
    }
    allergies {
        BIGINT id PK
        BIGINT patient_id FK
        VARCHAR allergen
        ENUM severity
        TEXT notes
    }
    appointments {
        BIGINT id PK
        VARCHAR appointment_id UK
        BIGINT patient_id FK
        BIGINT doctor_id FK
        BIGINT department_id FK
        DATE appointment_date
        TIME appointment_time
        VARCHAR type
        ENUM status
        TEXT notes
    }
    appointment_reminders {
        BIGINT id PK
        BIGINT appointment_id FK
        DATETIME reminder_date
    }
    prescriptions {
        VARCHAR id PK
        BIGINT patient_id FK
        BIGINT doctor_id FK
        VARCHAR medicine_id FK
        VARCHAR dose
        VARCHAR frequency
        INT quantity
        ENUM status
    }
```

### 6.3 Pharmacy and supply chain

```mermaid
erDiagram
    suppliers ||--o{ purchase_orders : "fulfils"
    medicines_inventory ||--o{ medicine_batches : "batched"
    medicines_inventory ||--o{ prescriptions : "dispensed"

    medicines {
        BIGINT id PK
        VARCHAR medicine_id UK
        VARCHAR name
        VARCHAR category
        INT stock
        INT min_stock
        DECIMAL price
        DATE expiry_date
        ENUM status
    }
    medicines_inventory {
        VARCHAR id PK
        VARCHAR medicine_name
        VARCHAR category
        VARCHAR supplier
        INT stock_level
        INT low_stock_threshold
        DECIMAL unit_price
        DATE expiry_date
        VARCHAR storage_location
    }
    medicine_batches {
        VARCHAR id PK
        VARCHAR medicine_id FK
        VARCHAR batch_number
        DATE expiry_date
        INT quantity
        BOOLEAN recalled
    }
    suppliers {
        BIGINT id PK
        VARCHAR name UK
        VARCHAR contact_person
        VARCHAR email
        VARCHAR phone
        TEXT address
    }
    purchase_orders {
        BIGINT id PK
        VARCHAR order_id UK
        BIGINT supplier_id FK
        DATE order_date
        DATE expected_delivery_date
        ENUM status
        DECIMAL total_amount
        BIGINT created_by FK
    }
```

> Two overlapping medicine tables exist: `medicines` (BIGINT, `medicine_id` surrogate) and `medicines_inventory` (VARCHAR id). Pharmacy CRUD routes guard `/pharmacy/medicines`; batches and prescriptions key off `medicines_inventory`. Worth confirming which is canonical before extending the module.

### 6.4 Finance

```mermaid
erDiagram
    accounts ||--o{ transactions : "posted_to"
    accounts ||--o{ accounts : "parent_of"
    patients ||--o{ invoices : "billed"
    invoices ||--o{ invoice_items : "line_items"
    invoices ||--o{ payments : "settled_by"
    staff ||--o{ payroll : "paid"
    users ||--o{ transactions : "creates"

    accounts {
        BIGINT id PK
        VARCHAR account_code UK
        VARCHAR name
        ENUM type
        BIGINT parent_id FK
        INT level
        DECIMAL balance
    }
    transactions {
        BIGINT id PK
        VARCHAR transaction_id UK
        DATE date
        BIGINT account_id FK
        DECIMAL debit
        DECIMAL credit
        DECIMAL balance
        VARCHAR reference
    }
    invoices {
        BIGINT id PK
        VARCHAR invoice_id UK
        BIGINT patient_id FK
        DATE date
        DATE due_date
        ENUM status
        DECIMAL total_amount
    }
    invoice_items {
        BIGINT id PK
        BIGINT invoice_id FK
        VARCHAR description
        INT qty
        DECIMAL unit_price
        DECIMAL tax_rate
        DECIMAL total
    }
    payments {
        BIGINT id PK
        VARCHAR payment_id UK
        BIGINT invoice_id FK
        DECIMAL amount
        ENUM method
        DATE date
    }
    expenses {
        BIGINT id PK
        VARCHAR expense_id UK
        VARCHAR category
        DECIMAL amount
        DATE date
    }
    payroll {
        BIGINT id PK
        VARCHAR payroll_id UK
        BIGINT staff_id FK
        DATE period_start
        DATE period_end
        DECIMAL gross_amount
        DECIMAL deductions
        DECIMAL net_amount
    }
    tax_rules {
        BIGINT id PK
        VARCHAR name
        DECIMAL rate
        ENUM applies_to
        DATE effective_from
        DATE effective_to
    }
    forecasts {
        BIGINT id PK
        ENUM metric
        DATE period_start
        DATE period_end
        DECIMAL predicted_value
        VARCHAR model
    }
```

### 6.5 Documents

```mermaid
erDiagram
    patients ||--o{ documents : "owns"
    users ||--o{ documents : "uploads"
    documents ||--o{ document_tags : "tagged"
    tags ||--o{ document_tags : "labels"

    documents {
        BIGINT id PK
        BIGINT patient_id FK
        VARCHAR document_id UK
        VARCHAR name
        VARCHAR file_type
        ENUM category
        VARCHAR file_path
        BIGINT file_size
        VARCHAR storage_type
        BIGINT uploaded_by FK
        DATETIME uploaded_at
    }
    tags {
        BIGINT id PK
        VARCHAR name UK
    }
    document_tags {
        BIGINT document_id FK
        BIGINT tag_id FK
    }
```

### 6.6 Referential-integrity notes

| Relationship | `ON DELETE` |
|---|---|
| `patients` → `medical_history`, `allergies`, `appointments`, `prescriptions` | `CASCADE` |
| `hospitals` → `departments` | `CASCADE` |
| `roles` → `permissions` | `CASCADE` |
| `accounts` → `transactions` | `CASCADE` |
| `prescriptions.medicine_id` | **`RESTRICT`** (history is preserved) |
| `users.hospital_id`, `users.department_id`, `staff.user_id`, `appointments.doctor_id`, `documents.patient_id` | `SET NULL` |

---

## 7. API Reference

**Base URL:** `VITE_API_URL` (default `/api`, typically `http://localhost:5000/api`).
**Auth:** `Authorization: Bearer <JWT>`; JWT payload is `{ id, email, role, hospital_id? }`, lifetime `JWT_EXPIRES_IN` (default `24h`).
**Errors:** `{ "error": "message" }`; validation failures add `{ "errors": [...] }`.

### 7.1 Mount points

| Prefix | Module | Endpoints | Guard |
|---|---|---|---|
| `/api/auth` | `auth.routes` | 15 | login/2FA/public + `authenticate` where noted |
| `/api/auth/webauthn` | `webauthn.routes` | 6 | `authenticate` (+ challenge/assertion limiters) |
| `/api/dashboard` | `dashboard.routes` | 6 | `requirePermission('dashboard', …)` |
| `/api/patients` | `patient.routes` | 5 | `requirePermission('patients', …)` |
| `/api/appointments` | `appointment.routes` | 7 | `requirePermission('appointments', …)` |
| `/api/hospitals` | `hospital.routes` | 6 | `requirePermission('hospitals', …)` |
| `/api/staff` | `staff.routes` | 2 | `requirePermission('staff', …)` |
| `/api/documents` | `document.routes` | 12 | `requirePermission('documents', …)` |
| `/api/pharmacy` | `pharmacy.routes` | 6 | `requirePermission('pharmacy', …)` |
| `/api/financial` | `financial.routes` | 23 | `requirePermission('financial', …)` |
| `/api/roles` | `role.routes` | 7 | `requirePermission('role', …)` + SSE `/stream` |
| `/api/settings` | `settings.routes` | 2 | `requirePermission('settings', …)` |
| `/api/super-admin` | `superAdmin.routes` | 13 | `requirePermission('superAdmin', …)` |
| `/api/suppliers` | `supplier.routes` | 5 | `requirePermission('supplier', …)` |
| `/api/purchase-orders` | `purchaseOrder.routes` | 5 | `requirePermission('purchaseOrder', …)` |
| `/api/batches` | `batch.routes` | 6 | `requirePermission('pharmacy', …)` |
| `/api/prescriptions` | `prescription.routes` | 5 | `requirePermission('pharmacy', …)` |
| `/api/patient-load-predictions` | `patientLoadPrediction.routes` | 2 | `requirePermission('dashboard', …)` |
| `/api/demo-requests` | `demoRequest.routes` | 1 | public, limiter + `validate` |

Plus `GET /` (health), `GET /api/auth/csrf`, `POST /api/analytics/event`, and static `/uploads`.
**Total: 134 endpoints across 20 route modules.**

### 7.2 Authentication (`/api/auth`)

| Method | Path | Guard |
|---|---|---|
| POST | `/login` | `loginLimiter` (5 / 5 min) |
| POST | `/register` | public |
| POST | `/refresh` | — |
| POST | `/logout` | exempt from `enforcePasswordChange` |
| POST | `/forgot-password` | public |
| POST | `/reset-password` | public |
| POST | `/change-password` | `authenticate` (enforcement-exempt) |
| POST | `/postpone-password-change` | `authenticate` (enforcement-exempt) |
| POST | `/verify-2fa` | `twoFactorLimiter` (5 / 5 min) + `tempToken` |
| POST | `/verify-recovery` | consumes one recovery code, single use |
| POST | `/totp/enroll` | `authenticate` |
| POST | `/totp/confirm` | `authenticate` |
| POST | `/totp/disable` | `authenticate` |
| GET | `/me` | `authenticate` (enforcement-exempt) |
| GET | `/mfa-events` | `authenticate` |

### 7.3 Patients (`/api/patients`) — PHI, `NetworkOnly` in the service worker

| Method | Path | Guard |
|---|---|---|
| GET | `/` | `patients:view` + hospital scope |
| GET | `/:id` | `patients:view` + hospital scope |
| POST | `/` | `patients:add` + `validate` |
| PUT | `/:id` | `patients:edit` + hospital scope |
| DELETE | `/:id` | `patients:delete` + hospital scope |

### 7.4 Financial (`/api/financial`)

`accounts` (5), `transactions` (5), `reports` (`/reports`, `/reports/pdf`, `/reports/excel`), and write endpoints `POST /invoices`, `POST /invoices/:id/finalize`, `POST /payments`, `POST /expenses`, `POST /payroll`, `POST /tax-rules`, `POST /tax/calculate`, `GET /forecast`, `POST /customers`, `POST /charges` — all under `financial:view|add|edit|delete`.

### 7.5 Super-admin (`/api/super-admin`)

`GET /system-status`, `GET /users`, `PATCH /users/:userId/status`, `POST /users/:userId/reset-password`, `GET /hospitals`, `GET /audit-logs`, `POST /backup`, `POST /upgrade`, `POST /restore`, `GET /health`, `GET /backups`, `GET /settings`, `PATCH /settings/:id` — all `superAdmin:*`.

### 7.6 WebAuthn (`/api/auth/webauthn`)

`POST /register/options` (challengeLimiter 20/5min), `POST /register/verify` (assertionLimiter 10/5min), `POST /login/options`, `POST /login/verify`, `GET /credentials`, `DELETE /credentials/:id`.

### 7.7 Rate limits

| Scope | Default | Env override |
|---|---|---|
| All `/api/` per IP | 100 / 15 min | `RATE_LIMIT_MAX_REQUESTS`, `RATE_LIMIT_WINDOW_MS` |
| `/api/auth/login` | 5 / 5 min | `LOGIN_RATE_LIMIT_MAX` |
| `/api/auth/verify-2fa` | 5 / 5 min | `TWO_FACTOR_RATE_LIMIT_MAX` |
| `/api/demo-requests` | 10 / 1 h | — |
| WebAuthn options / assertion | 20 / 10 per 5 min | — |

All use `standardHeaders: true, legacyHeaders: false`, so `RateLimit-*` headers are emitted.

### 7.8 Frontend endpoints with no backend implementation

The SPA calls **`POST /api/gemini/chat`** (`AiAssistantPage.tsx:191`) and **`POST /api/gemini/insights`** (`AiClinicalInsightsSidebar.tsx:46`). Neither exists: no `gemini` string occurs anywhere in `server/src`, and `index.ts` mounts no such router. These requests fall through to `notFoundHandler` → **404**. See §11.

---

## 8. Configuration

### 8.1 Backend environment loading

`server/src/config/env.ts` runs at import time, before anything reads `process.env`:

1. snapshot the real `process.env` into `realEnv`
2. `dotenv` → **repo-root** `.env`
3. `dotenv` (override) → **repo-root** `.env.local`
4. `dotenv` (override) → **CWD** `.env.local` (i.e. `server/.env.local`)
5. write `realEnv` back on top

Effective precedence: **real process env > `server/.env.local` > repo-root `.env.local` > repo-root `.env`**. Paths resolve from the repo root, so the API behaves identically regardless of CWD.

`getSecret(name, devFallback)` returns `process.env[name]` when non-blank, **throws `Missing required environment variable: <name>` when `NODE_ENV === 'production'`**, and otherwise returns the labelled dev fallback. Only `JWT_SECRET` and `SESSION_SECRET` route through it.

### 8.2 Variable catalogue (names only — no values)

**Required in production**

| Name | Purpose |
|---|---|
| `JWT_SECRET` | Signs all JWTs (access tokens, MFA temp tokens, WebAuthn challenges) |
| `SESSION_SECRET` | express-session signing |
| `ENCRYPTION_KEY` | AES-256-CBC key — exactly 32 bytes hex |
| `ENCRYPTION_IV` | AES-256-CBC IV — exactly 16 bytes hex |
| `DB_HOST` `DB_PORT` `DB_NAME` `DB_USER` `DB_PASSWORD` | MySQL connection |
| `PORT` `HTTPS_PORT` `FRONTEND_URL` `NODE_ENV` | Transport + CORS |

**Optional integrations**

| Group | Names |
|---|---|
| Database | `DB_DIALECT`, `DB_SSL`, `DB_CHARSET` |
| Auth policy | `JWT_EXPIRES_IN`, `BCRYPT_ROUNDS`, `MAX_LOGIN_ATTEMPTS`, `LOCKOUT_DURATION`, `PASSWORD_MAX_POSTPONES` |
| Session | `SESSION_COOKIE_NAME`, `SESSION_COOKIE_MAX_AGE`, `SESSION_HTTP_ONLY`, `SESSION_SAME_SITE`, `SESSION_SECURE`, `SESSION_RESAVE`, `SESSION_SAVE_UNINITIALIZED` |
| WebAuthn | `WEBAUTHN_RP_ID`, `WEBAUTHN_RP_ORIGIN`, `WEBAUTHN_RP_NAME` |
| Email | `EMAIL_FROM`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME` (or `SMTP_USER`), `SMTP_PASSWORD` (or `SMTP_PASS`), `DEMO_REQUEST_RECIPIENT` |
| SMS | `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` |
| Payments | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CURRENCY` |
| Cloud storage | `GOOGLE_DRIVE_CLIENT_ID/SECRET/REDIRECT_URI`, `ONEDRIVE_CLIENT_ID/SECRET/REDIRECT_URI` |
| Social OAuth | `OAUTH_GOOGLE_*`, `OAUTH_FACEBOOK_*` |
| AI (server-side only) | `GEMINI_API_KEY`, `GOOGLE_API_KEY`, `GOOGLE_API_URL` |
| External GHS DB | `GHS_DB_HOST`, `GHS_DB_PORT`, `GHS_DB_NAME`, `GHS_DB_USER`, `GHS_DB_PASSWORD` |
| Storage & backup | `UPLOAD_DIR`, `MAX_FILE_SIZE`, `LOCAL_STORAGE_QUOTA_BYTES`, `BACKUP_DIRECTORY`, `BACKUP_CRON`, `BACKUP_SCHEDULE`, `BACKUP_RETENTION_DAYS` |
| Rate limits | `RATE_LIMIT_MAX_REQUESTS`, `RATE_LIMIT_WINDOW_MS` |
| Observability | `LOG_DIR`, `LOG_LEVEL`, `MONITORING_ENABLED`, `MONITORING_INTERVAL_MS`, `ANALYTICS_*` |
| TLS | `HTTPS_CERT_PATH`, `HTTPS_KEY_PATH` — **declared but unread**; the code hardcodes `server/certs/{key,cert}.pem` |

**Frontend (`import.meta.env`)**

| Name | Consumer |
|---|---|
| `VITE_API_URL` | `src/services/api.ts:106`, `src/api/patientService.ts:4`, `src/api/services/patientService.ts:5` |
| `VITE_ANALYTICS_ENABLED` | `src/services/analytics.ts:3-4` |
| `VITE_PORT` | build/dev port (Node side, `vite.config.ts`) |

`VITE_BASE_URL` and `VITE_API_BASE_URL` are declared in `.env.example` but **consumed by no code**.

> **Bundling rule.** Only `VITE_`-prefixed variables reach the browser bundle. No secret is currently read that way, and the server-only `GEMINI_API_KEY`/`STRIPE_SECRET_KEY`/DB credentials have no `VITE_` prefix. Introducing e.g. `VITE_GEMINI_API_KEY` would publish the key in the client bundle — do not.

### 8.3 Database pool

`server/src/config/database.ts`: `connectionLimit: 10`, `queueLimit: 0`, `waitForConnections: true`, `enableKeepAlive: true` with `keepAliveInitialDelay: 0`, optional `ssl` when `DB_SSL === 'true'`. **No `timezone` option** (driver local time) and **no `namedPlaceholders`** — all queries use positional `?`.

### 8.4 PWA / service worker

`vite.config.ts` — `registerType: 'prompt'`, `devOptions.enabled: false`, manifest `name: Smart MediCare`, `theme_color #001F3F`, `display: standalone`, icons at 192/512 plus a maskable 512. Workbox precaches `**/*.{js,css,html,ico,png,svg,woff,woff2}` up to 5 MB.

| Runtime rule | Strategy | Purpose |
|---|---|---|
| `/api/patients.*` | **NetworkOnly** | PHI never enters the service-worker cache (operator policy, 2026-09-10) |
| `fonts.googleapis.com` | CacheFirst, 10 entries / 365 d | **Inert** — fonts are self-hosted, no CDN request occurs |
| `fonts.gstatic.com` | CacheFirst, 10 entries / 365 d | **Inert** — same |

Build chunking uses `build.rolldownOptions.output.manualChunks` (Vite 8 / rolldown), splitting ~18 vendor bundles.

### 8.5 Git hygiene

`.gitignore` excludes `.env`, `.env.*` (with `!.env.example`), `server/certs/`, `server/backups/`, `thoughts/`, **`docs/`**, `ai/`, `scripts/`, `e2e/`, `.opencode/`, and `AGENTS.md`/`CONTRIBUTING.md`. Four e2e specs and `scripts/generate-secrets.mjs` are force-added despite the ignore rules.

CI job 3 (**Secret and policy scan**) fails the build if any tracked `.env*` file exists, scans tracked files for credential-shaped assignments, and **fails on any gradient** in `src/**/*.{tsx,ts,css}`.

---

## 9. Getting Started

### 9.1 Prerequisites

- Node.js **24** (CI pins 24; the frontend/backend both build on it)
- MySQL **8.0+**
- npm 10+

### 9.2 Install

```bash
npm install                    # frontend + tooling (eslint lives here)
cd server && npm install       # backend API
```

> `server/package.json` has no `eslint` dependency — the backend lint script resolves from the **root** `node_modules/.bin`, which is why CI installs root deps first.

### 9.3 Configure

```bash
cp .env.example .env.local     # local only; never committed
npm run secrets -- --all       # generates JWT_SECRET, SESSION_SECRET,
                               # ENCRYPTION_KEY (32B) and ENCRYPTION_IV (16B)
```

Fill in at minimum `DB_*`, `JWT_SECRET`, `SESSION_SECRET`, `FRONTEND_URL`, `VITE_API_URL`.

### 9.4 Create the database

The database itself is **not** created by `db:setup`; create it first, then apply schema + seed:

```bash
cd server
npx tsx src/database/create-db.ts          # CREATE DATABASE IF NOT EXISTS (no npm script wraps this)
npm run db:setup                           # schema.sql, then seed.sql
```

Equivalent manual path (this is what CI does, and what `DOCUMENTATION.md` §268 documents):

```bash
mysql -u root -p < server/src/database/schema.sql
mysql -u root -p < server/src/database/seed.sql
```

`schema.sql` is **not** safely re-runnable against a populated database (see the note in §6.1); `seed.sql` is the idempotent reset path.

### 9.5 Run

```bash
npm run dev:all              # frontend :5175 + API :5000, together
# or separately:
npm run dev                  # frontend
cd server && npm run dev     # API (tsx watch)
```

Open <http://localhost:5175>. Note that there is **no dev mock API**: `/api` requests go to `VITE_API_URL`, so the real backend on `:5000` must be running.

### 9.6 Demo accounts

Development-only credentials are seeded for the six roles. They are documented in `DOCUMENTATION.md` §5 and the `demo-accounts/` folder — deliberately not duplicated here. Rotate them before any deployment that is reachable.

Seed design notes worth knowing:

- The super-admin and hospital-admin accounts are seeded **without** `totp_secret`, so both privileged consoles sign in with credentials and enrol 2FA themselves. Seeding a secret would lock a fresh checkout out of both consoles.
- Clinical accounts do carry a demo TOTP secret so the 2FA path is exercisable.
- Seeding is dependency-ordered (roles → permissions → hospitals → departments → users → …) and disables `FOREIGN_KEY_CHECKS` during the truncate step.

### 9.7 Verify the install

```bash
npm run verify                # frontend: lint, type-check, test, build
cd server && npm run verify   # backend: lint, build, test
npx playwright test           # e2e — needs BOTH servers running
```

Playwright reuses an already-running dev server locally (`reuseExistingServer: !CI`), runs **chromium only**, and **does not start the backend** — start `server/` yourself or auth specs fail. Its `globalSetup` aborts unless the served HTML contains the `Smart MediCare` marker, protecting against another process squatting on `:5175`.

---

## 10. Development Guide

### 10.1 Before you finish

Run the full gate set (§1.4). `npm run verify` covers the frontend in one command; the backend has its own. Nothing is committed until lint, types, tests and build are green.

### 10.2 Where things belong

| Change | Location |
|---|---|
| A page | `src/pages/`, registered lazily in `src/App.tsx` |
| A feature component | `src/components/<feature>/` |
| A UI primitive | **Reuse `src/components/ui/`** — do not add a parallel primitive |
| Cross-page state | `src/contexts/` |
| API call | `src/services/api.ts` (`ApiService`) |
| A new endpoint | `server/src/routes/` → `controllers/` → (`services/`) |
| Database change | `server/src/database/schema.sql`, then `seed.sql` |
| Public-facing change | `CHANGELOG.md` (outcomes only — no file paths, schema identifiers or colour literals) |
| Implementation reasoning | `docs/IMPLEMENTATION_LOG.md` (local only) |
| Standing conventions | `ai/memory.md` (local only) |

### 10.3 Design-system rules (enforced)

1. **No gradients.** No `bg-gradient-*`, `linear-gradient`, `radial-gradient`, `conic-gradient`. Enforced by CI.
2. **No arbitrary hex.** Declare a token in `src/index.css` instead of `bg-[#001A33]`.
3. **Dark is the default theme**; every new token needs a light **and** a dark value.
4. **Consume the semantic layer** — `--success` / `--warning` / `--info` / `--destructive` — and use opacity modifiers (`bg-success/10`) for tints rather than adding shade tokens.
5. **Fonts:** `--font-display` (Newsreader) for structural breaks only; `--font-sans` (IBM Plex Sans) for all UI; `--font-mono` (IBM Plex Mono) for aligned clinical data, paired with `tabular-nums`.
6. **Field pattern for hidden labels:** `sr-only` `<Label>` + a decorative leading icon inside a `relative` wrapper + `pl-10` on the control + a self-describing placeholder. (`cn()` is `twMerge`, so `pl-10` overrides the primitive's `px-3`.)
7. `verbatimModuleSyntax` + `strict` are on: use `import type`, and resolve every type error rather than suppressing it.

### 10.4 Security conventions

- Parameterized SQL only (`?` placeholders) — the pool has no named placeholders configured.
- All route modules mount `authenticate`, then `requirePermission(module, action)` with the **exact module string** from the 13-word vocabulary above.
- New secrets go through `getSecret()`, never a literal.
- Sensitive operations (rotating real secrets, live schema changes, TLS/DNS, changing the `/api/patients` `NetworkOnly` policy, rewriting history) require explicit human approval — see `AGENTS.md` §8.

### 10.5 Testing conventions

| Suite | Command | Environment | Notes |
|---|---|---|---|
| Frontend unit | `npm test -- --run` | happy-dom | Coverage thresholds: 90/90/85/90 (lines/functions/branches/statements) |
| Backend unit | `cd server && npm test -- --run` | node | 18 files; only `financialModule.test.ts` touches a real DB, and it self-skips when the DB is absent |
| E2E | `npx playwright test` | chromium | Needs both servers; raises rate limits via injected env |

Root `vitest.config.ts` uses a 20 s test/hook timeout to absorb Radix + happy-dom interaction cost, and `src/setupTests.ts` filters motion's `"The animation was canceled."` teardown noise. `server/src/tests/` is excluded from the backend `tsc` build.

### 10.6 Git workflow

Branch `feat/<name>` or `fix/<name>`; conventional commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`). PRs must pass all three required CI checks: **Frontend gates**, **Backend gates**, **Secret and policy scan**.

---

## 11. Known Issues and Gaps (verified)

These are not part of the ten required sections but were confirmed while generating this wiki and are worth an operator's attention.

### 11.1 `__dirname` is undefined in an ESM package — document storage paths

`server/src/services/storage.service.ts` uses bare `__dirname` at **line 28** (`LocalStorageProvider` upload base) and **line 114** (`getStorageUsage`), with no `fileURLToPath(import.meta.url)` import. `server/package.json` sets `"type": "module"`.

**Evidence** — probe run under the project's own runner, then deleted:

```
$ npx tsx src/__probe_dirname.ts
typeof __dirname = undefined
typeof __filename = undefined
```

Reading an unresolved identifier in an expression (as `path.join(__dirname, …)` does) raises `ReferenceError`, so the affected paths would 500 through `errorHandler`. **The test suite does not catch it**: `server` tests report **17 passed | 1 skipped (86 tests)** including `storageUsage.test.ts`, because Vite's transform injects `__dirname` during Vitest's module processing. By contrast `server/src/index.ts`, `jobs/backup.job.ts` and `database/run-sql.ts` all derive it correctly via `fileURLToPath`.

**Fix:** add `const __dirname = path.dirname(fileURLToPath(import.meta.url))` to `storage.service.ts`, matching the pattern already used elsewhere in the backend.

### 11.2 The clinical AI endpoints have no backend implementation

`src/pages/AiAssistantPage.tsx:191` calls `POST /api/gemini/chat` and `src/components/vitals/AiClinicalInsightsSidebar.tsx:46` calls `POST /api/gemini/insights`. Verified: **no `gemini`/`GEMINI` string occurs anywhere in `server/src`**, and `server/src/index.ts` mounts no such router. Both requests 404 via `notFoundHandler`.

Related: `@google/genai` is declared in the **frontend** dependency list but is **imported by no source file** (the only non-`node_modules` occurrences are `package.json`, `package-lock.json`, and a `vendor-ai` manual-chunk label in `vite.config.ts`). The AI SDK belongs on the server, not the client.

*Mitigating factor:* no API key is exposed to the browser today — `.env.example` defines `GEMINI_API_KEY` with **no `VITE_` prefix**, and no code reads a `VITE_GEMINI*` variable. So this is a missing feature, not a credential leak. Keep it that way.

Also note `AiClinicalInsightsSidebar` posts `patientId` and `patientName` to the AI endpoint — PHI on an AI path is worth an explicit retention decision before that route is implemented.

### 11.3 Voice transcription is browser-only

`VoiceDictationButton.tsx:32-37`, `voice/VoiceNavigationButton.tsx:72-83` and `patients/ClinicalNotesVoiceModal.tsx:89-98` all use the browser Web Speech API (`SpeechRecognition || webkitSpeechRecognition`). No audio is sent to the backend — worth knowing for the PHI threat model, since recognition may be cloud-backed **by the browser**, outside this codebase's control.

### 11.4 Documentation and script drift

| Claim | Reality |
|---|---|
| Dev mode serves a mock API from `src/server/mockApi.ts` mounted in `vite.config.ts` (`AGENTS.md` §1, `README.md:118`, `DOCUMENTATION.md:332`, `playwright.config.ts:35`) | `src/server/` is empty; no `configureServer` and no `server.proxy` |
| `npm run setup` → `bash setup.sh` | **`setup.sh` does not exist** — the script fails |
| Migrations live in `server/migrations/` (`AGENTS.md` §8) | that directory does not exist |
| `HTTPS_CERT_PATH` / `HTTPS_KEY_PATH` configure TLS | unread; the code hardcodes `server/certs/{key,cert}.pem` |
| `VITE_BASE_URL`, `VITE_API_BASE_URL` configure the client | consumed by no code |
| `DEMO_REQUEST_RECIPIENT`, `ADMIN_EMAIL` | not consumed by any current code path |

### 11.5 Test coverage is mocked, and one suite file is a stub

17 of 18 backend test files stub `../config/database.js`, so the suite passes without MySQL. `server/src/tests/superAdmin.test.ts` is a six-line placeholder (`expect(true).toBe(true)`). Frontend `src/services/api.security.test.ts` and `src/tests/pages/PharmacyPage.test.tsx` are excluded from `vitest.config.ts`.

### 11.6 Toast notifications never render

`sonner` is imported in ~38 files as `import { toast } from 'sonner'`, but **no `<Toaster />` is mounted anywhere** in the tree, and there is no alias component. Sonner requires a mounted `<Toaster />`, so every `toast.*` call is currently a no-op and all user-facing success/error feedback is silently dropped.

### 11.7 Smaller items

- **SSE listener leak** — `events/permissions.ts` `removeClient()` is a no-op (acknowledged in its own comment).
- **Unbounded GET cache** — `ApiService.cache` is written but never invalidated or evicted.
- **No 401 refresh** — the client has no refresh/replay path; `AuthContext` force-logs-out instead. `/api/auth/refresh` exists server-side but the client never calls it.
- **Offline writes are never replayed** — stored under `offlinePatients` with no sync routine; the "Sync PWA Offline Data" button is a simulated no-op.
- **HTTP status discarded client-side** — `handleResponse` throws only the server's `error` string, so callers cannot branch on 401 vs 403 vs 404.
- **Two medicine tables** — `medicines` (BIGINT) and `medicines_inventory` (VARCHAR) overlap; batches and prescriptions key off the latter.
- **`BACKUP_CRON` mismatch** — code defaults to `0 3 * * *` but `.env.example` ships `0 2 * * *`.
- **Hardcoded placeholders in `inventory.service.ts`** — quantity `50`, unit price `10`, and `hospital_id = 'your-hospital-id'`.
- **No backup rotation** — `backup.job.ts` copies forever; `BACKUP_RETENTION_DAYS` is declared but unread.
- **AES-256-CBC with a static IV and no auth tag** — deterministic ciphertext and no tamper detection. An AEAD mode (AES-256-GCM) with a per-record random IV would be the upgrade; changing it requires re-encrypting existing `patients`/`staff` values.
- **Recovery codes are plain SHA-256** — no salt and no work factor; the entropy (~30 bits/code) is the sole mitigation, documented in `totp.ts`.
- **JWT verification is unconstrained** — `jwt.verify` sets no `algorithms`, `issuer`, or `audience`, and `authenticate` parses the `Authorization` header with `split(' ')[1]` rather than validating the `Bearer` scheme.
- **PHI in `localStorage`** — `cached_patients`, `offlinePatients`, `health_manager_patient_vitals` (with `patientName`), `clinical_notes_<id>`, `health_manager_prescriptions`, `auditLogs`. The service worker deliberately caches nothing (`NetworkOnly` on `/api/patients`), but `localStorage` is outside that control and readable by any script on the origin.
- **No role gate on app routes** — `ProtectedRoute` checks authentication only; the 16 authenticated routes rely on per-page `hasPermission()` checks, so a new page added without one would be reachable by any signed-in user.

---

*End of WIKI. Regenerate when the route inventory, schema, or middleware order changes — §7.1 (134 endpoints) and §6 (32 tables) are the sections most likely to rot.*