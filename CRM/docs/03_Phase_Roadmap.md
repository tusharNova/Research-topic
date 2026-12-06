# Phase-by-Phase Execution Roadmap

This roadmap turns the BRD ([02_Full_BRD.md](file:///home/tush/reseacher/CRM/docs/02_Full_BRD.md)) into concrete delivery phases.

---

## Phase 0: Alignment, Stakeholder Sign-Off & Environment Setup *(Week 1)*
- **What We Do:**
  - Conduct stakeholder/company alignment meeting using [05_Company_Meeting_Guide.md](file:///home/tush/reseacher/CRM/docs/05_Company_Meeting_Guide.md).
  - Freeze Phase 1 vertical pack schemas (Healthcare, Education, Construction, B2B) and SaaS plan tiers.
  - Provision Git repository, CI/CD (`pytest` + linter), `docker-compose` (PostgreSQL 16, Redis 7, Django, Celery).
- **Exit Criteria:** Signed-off BRD, running local/dev Docker stack, initial repo skeleton.

---

## Phase 1A: Multi-Tenancy, RLS, RBAC & Metadata Core *(Weeks 2–4)*
- **What We Do:**
  - Build `apps/tenancy`: `Organization`, `Branch`, `User`, `Role`, `RolePermission`, `FieldPermission`, `PlanEntitlements`, `AuditLog`.
  - Implement automatic Tenant Context Middleware + `TenantModel` base + PostgreSQL Row-Level Security (`RLS`) migrations.
  - Build `apps/metadata`: `ModuleDefinition`, `FieldDefinition`, `RelationDefinition`, `LayoutDefinition`, field validation engine, and AES/Fernet sensitive-field encryption helper.
  - Build `apps/crm_core`: `Contact`, `Account`, `PipelineItem` (with immutable attribution & deduplication), `DynamicRecord` (`JSONB` + GIN index), `RecordRelation`, `TimelineEvent`.
- **Exit Criteria:** Automated RLS isolation test suite passing (Org A cannot access Org B via ORM, API, or raw SQL); runtime custom module/field CRUD verified.

---

## Phase 1B: Blueprint Engine, Automation & Schema-Driven Web UI *(Weeks 5–7)*
- **What We Do:**
  - Build `apps/blueprint`: `Stage` (explicit categories `OPEN/IN_PROGRESS/WON/LOST`), `BlueprintTransition` (mandatory fields, required attachments, role gates), `WorkflowRule`, and Celery async action runner + signed outbound `Webhook` dispatcher.
  - Build `apps/web` + `templates/` (Django + HTMX):
    - Dynamic List/Table view with saved filters & search
    - Kanban Pipeline view respecting Blueprint transition gates
    - Unified Record Detail page (dynamic fields + Related Lists + Chronological Timeline)
    - Admin Studio UI (create modules, fields, roles, stages, and Blueprint transitions without code).
- **Exit Criteria:** End-to-end dynamic UI renders any custom module without writing module-specific HTML; invalid Blueprint transitions blocked consistently.

---

## Phase 1C: Vertical Packs, Plug-and-Play Plugins, Billing, Imports & REST API v1 *(Weeks 8–11)*
- **What We Do:**
  - Build `apps/verticals`: 1-click JSON Vertical Packs (`healthcare.json`, `education.json`, `construction.json`, `b2b_sales.json`) + Tenant Onboarding Wizard.
  - Build `apps/plugins` **(Plug-and-Play 3rd-Party Integration Store)**:
    - Universal `PluginDefinition`, encrypted `TenantPluginConnection`, and `PluginFieldMapping` (maps incoming ad/web fields to *any* sector's custom fields + auto-assignment rules).
    - **Meta Lead Ads Plugin:** Multi-page/ad-account connection, real-time Leadgen webhook, and daily `AdCampaignMetric` spend/CPL ROI sync.
    - **Google Lead Forms & Universal Webhook Plugins:** Google Ads Lead Form webhook, copy-paste Embeddable Website Form snippet, and generic JSON Webhook mapper (WordPress, IndiaMART, Justdial, 99acres, Practo).
  - Build `apps/omnichannel`: `Activity`/`FollowUp` boards (Today/Upcoming/Overdue) + BYOK `EmailProvider` (SMTP/SendGrid) & `WhatsAppProvider` (Meta Cloud API) + Razorpay/Stripe payment link triggers.
  - Build `apps/billing`: `QuoteEstimate` (line-item BOQs/treatment estimates/course fees), `InstallmentSchedule`, `Payment` tracking, PDF quote/receipt generator, due-date Celery reminders.
  - Build `apps/imports`: Async Celery Excel/CSV import wizard + filtered `.xlsx` export + `import_zappcodecrm` migration command.
  - Build `apps/api/v1`: Full DRF REST API + JWT/API-Key auth + OpenAPI/Swagger docs calling the exact same `services/` layer as `apps/web`.
- **Exit Criteria:** 4 distinct vertical tenants running cleanly in one DB; Meta Ads, Google Ads & Website Form plugins capture leads live into custom sector fields; Swagger API parity with Web actions; legacy `zappcodecrm` test dump migrated cleanly.

---

## Phase 1D: Hardening, Security Audit & Commercial Launch *(Weeks 12–13)*
- **What We Do:**
  - Performance load testing (100k+ records per tenant, `JSONB` query profiling, N+1 query elimination).
  - Security & RBAC audit (field-level masking checks, sensitive field export blocks, encrypted plugin token checks, RLS penetration tests).
  - Production deployment (Nginx, Gunicorn, HTTPS, managed PostgreSQL/Redis, automated backups, monitoring).
  - Onboard 1 pilot client per initial vertical (Hospital, Coaching Class, Construction) + verify live Meta/Google lead capture in production.
- **Exit Criteria:** Commercially launch-ready v1 SaaS live with monitoring, backups, plug-and-play ad connectors, and pilot sign-off.

---

## Phase 2: External Portals, Mobile App & Live Telephony *(Weeks 14–21)*
- **What We Do:**
  - **External Self-Service Portals:** Separate portal auth & scoped views for Patients (reports/appointments), Students/Parents (timetables/fees), and Construction Clients/Contractors (milestone approvals/BOQs).
  - **Cross-Platform Mobile App (Flutter or React Native):** Consumes `/api/v1/`, featuring offline-first local cache/sync, GPS check-in for construction site visits & field reps, camera/document upload, and push notifications.
  - **Live Omnichannel:** Two-way WhatsApp Business inbox, cloud telephony/IVR click-to-call + call recording webhooks, and IMAP/Gmail two-way email sync.

---

## Phase 3: Visual Canvas Studio, Marketplace & AI *(Weeks 21+)*
- **What We Do:**
  - **Visual Canvas & Blueprint Drag-and-Drop Builder:** Zoho Canvas-style visual record card designer.
  - **SaaS Automated Billing & Marketplace:** Self-serve Razorpay/Stripe subscription upgrades + webhook/widget plugin system for third-party extensions.
  - **AI Assistant (Zia-like):** Predictive lead scoring, next-best-action suggestions, and automated call/timeline summarization.
