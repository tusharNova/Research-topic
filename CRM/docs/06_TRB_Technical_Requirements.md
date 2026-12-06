# Technical Requirements Blueprint (TRB): Multi-Tenant SaaS CRM

**Companion to:** [02_Full_BRD.md](file:///home/tush/reseacher/CRM/docs/02_Full_BRD.md) & `TRB_Technical_Blueprint` sheet in [CRM_Project_Milestones.xlsx](file:///home/tush/reseacher/CRM/CRM_Project_Milestones.xlsx)

---

## 1. System Architecture Stack
- **Backend Framework:** Python 3.12 + Django 5.x + Django REST Framework (DRF) + `drf-spectacular` (OpenAPI 3)
- **Web Frontend:** Django Templates + HTMX + Alpine.js + SortableJS (Kanban) + Chart.js (Dashboards)
- **Database:** PostgreSQL 16 (Row-Level Security `RLS`, `JSONB`, `GIN` indexes, `UUID` primary keys)
- **Async / Queue:** Redis 7 + Celery 5 + Celery Beat (scheduled reminders, campaign syncs, bulk imports)
- **Security:** JWT (`SimpleJWT`) + Tenant API Keys + AES/Fernet field/token encryption + HMAC webhook signatures

---

## 2. Technical Requirements Matrix (`TR-01` – `TR-13`)

| TR ID | Linked BRD | Django App | Core Tables & Indexes | Technical Implementation Spec |
| :--- | :--- | :--- | :--- | :--- |
| **TR-01** | `FR-01` | `apps/tenancy` | `Organization`, `Branch`, `PlanEntitlements` | UUID PKs, `entitlements` JSONB (`max_users`, `max_modules`, `features`), middleware checking `org.is_active` and plan quotas |
| **TR-02** | `NFR-01` | `apps/tenancy` | `TenantModel` abstract base + Postgres RLS policies | Request middleware & `@tenant_task(org_id)` Celery decorator run `SET LOCAL app.current_org_id = '<uuid>'` inside `transaction.atomic()` |
| **TR-03** | `FR-02` | `apps/tenancy` | `User`, `Role`, `RolePermission`, `FieldPermission`, `AuditLog` | Scope evaluator (`OWN`/`TEAM`/`BRANCH`/`ALL`), DRF + Django form field masking, append-only `AuditLog` signal/service hook |
| **TR-04** | `FR-03` | `apps/metadata` | `ModuleDefinition`, `FieldDefinition`, `RelationDefinition`, `LayoutDefinition` | Dynamic Pydantic/Django schema compiler validating `JSONB` payloads; Fernet encryption for `is_sensitive_encrypted=True` fields |
| **TR-05** | `FR-04` | `apps/crm_core` | `Contact`, `Account`, `PipelineItem`, `DynamicRecord`, `RecordRelation`, `TimelineEvent` | Composite `(org_id, module_id, stage_id, -created_at)` B-tree + `GIN(data)` index; unique `(org_id, external_lead_id)` deduplication; frozen `original_attribution` JSONB |
| **TR-06** | `FR-05` | `apps/blueprint` | `Stage`, `BlueprintTransition` | State-machine validator checking `allowed_roles`, `required_fields`, and `required_attachments` atomically before updating `stage_id` |
| **TR-07** | `FR-06` | `apps/blueprint` | `WorkflowRule`, `WebhookSubscription`, `WebhookDeliveryLog` | Domain event dispatcher -> Celery tasks with exponential retry + `X-CRM-Signature` HMAC-SHA256 header |
| **TR-08** | `FR-07` | `apps/omnichannel` | `Activity`, `EmailTemplate`, `WhatsAppTemplate` | Provider-agnostic `BaseEmailProvider` & `BaseWhatsAppProvider` (BYOK per org) writing every outbound/inbound touchpoint to `TimelineEvent` |
| **TR-09** | `FR-08` | `apps/billing` | `QuoteEstimate`, `QuoteLineItem`, `InstallmentSchedule`, `Payment` | Line-item calculator (BOQ/Course/Treatment), WeasyPrint/ReportLab PDF generator, Celery Beat daily due-date reminder job |
| **TR-10** | `FR-09` | `apps/verticals` | `VerticalPackRegistry` (`healthcare.json`, `education.json`, `construction.json`, `b2b_sales.json`) | Idempotent transactional seeder installing modules, fields, relations, Blueprints, roles & dashboard widgets at signup |
| **TR-11** | `FR-10` | `apps/imports` | `ImportJob`, `ImportErrorRow` | Streaming `openpyxl` chunked Celery task + dry-run validator + `import_zappcodecrm` legacy ETL command |
| **TR-12** | `FR-11`, `FR-12` | `apps/web`, `apps/api/v1` | Shared `services/` layer | Zero business logic in views/templates; HTMX views and DRF ViewSets both invoke identical `services/` functions; Swagger at `/api/v1/docs/` |
| **TR-13** | `FR-13` | `apps/plugins` | `PluginDefinition`, `TenantPluginConnection`, `PluginFieldMapping`, `AdCampaignMetric` | Encrypted OAuth/API tokens, signed webhook receivers (`/hooks/plugins/{org_slug}/{plugin_key}/`), dynamic payload-to-JSONB field mapper, Celery Beat ad spend/CPL sync |

---

## 3. Plug-and-Play Inbound Lead Pipeline (`TR-13` Flow)
1. External Source (`Meta Lead Ads` / `Google Lead Form` / `Website Embed Form` / `IndiaMART` / `Justdial`) POSTs to `/hooks/plugins/{org_slug}/{plugin_key}/`.
2. Signature/Verify-Token checked against encrypted `TenantPluginConnection`.
3. `PluginFieldMapper` translates incoming payload keys into `Contact` + `PipelineItem` + sector `DynamicRecord` (`JSONB`) fields.
4. `DeduplicationService` checks `external_lead_id` and normalized `mobile`/`email` within `org_id`.
5. `AttributionService` freezes `original_source`, `original_campaign`, `utm_*`.
6. `AssignmentService` assigns owner (Round-Robin / Branch) and `WorkflowDispatcher` queues welcome WhatsApp/Email + notification.
