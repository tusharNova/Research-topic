# Key Challenges & Risk Mitigations

Building a Zoho-like multi-industry SaaS CRM is significantly harder than building a single-client CRUD app. Here are the **8 biggest challenges** your team will face—and how to solve each one up front.

---

## 1. Scope Creep & "Client Custom Hack" Syndrome *(Critical — What Broke `zappcodecrm`)*
- **The Challenge:** When a paying client (say, a specific hospital or builder) asks for a weird custom screen, the boss or developer says *"just add one column and one template quickly."* Six months later, you have `Hospital` hardcoded into `User`, a 1,700-line `Lead` model, and duplicated views.
- **Mitigation:** Enforce a strict **"Platform Rule"**: *Every client request must be solved via Metadata (Custom Module/Field), Blueprint Rule, or Vertical Pack JSON.* If a feature truly needs code, it must be generalized into a reusable platform capability—never named after one client.

---

## 2. Querying, Sorting & Reporting on Dynamic `JSONB` Fields
- **The Challenge:** Fixed SQL columns are easy to sort, filter, and aggregate (`GROUP BY`). When custom fields live inside `DynamicRecord.data` (`JSONB`), careless queries cause full table scans, wrong numeric/date sorting (sorting `"100"` before `"20"` as strings), and slow dashboards.
- **Mitigation:**
  - Create PostgreSQL **GIN indexes** on `DynamicRecord.data` + composite B-tree indexes on `(org_id, module_id, stage_id, created_at)`.
  - Cast typed `JSONB` extractions in Django ORM (`Cast(KeyTextTransform(...), FloatField())`) based on `FieldDefinition.field_type`.
  - Materialize key summary counters or use PostgreSQL expression indexes for frequently filtered fields.

---

## 3. PostgreSQL Row-Level Security (RLS) + Django ORM & Celery Pitfalls
- **The Challenge:** RLS is powerful, but:
  1. Django migrations & `django-admin` need a bypass or superuser role.
  2. Celery background workers do **not** go through HTTP request middleware—if a task forgets to set `app.current_org_id`, RLS blocks queries or fails silently.
  3. Connection pooling (`PgBouncer` / `CONN_MAX_AGE`) can leak session variables across requests if you use `SET` instead of `SET LOCAL` inside a transaction.
- **Mitigation:**
  - Always use `SET LOCAL app.current_org_id = ...` inside `transaction.atomic()` blocks.
  - Build a mandatory `@tenant_task(org_id)` Celery decorator/base task that sets tenant context automatically before executing any job.
  - Write automated `pytest` assertions testing both HTTP and Celery tenant isolation.

---

## 4. Blueprint Changes Mid-Flight (Live Data vs Edited Pipelines)
- **The Challenge:** An org already has 5,000 leads in `"Demo Booked"` and `"Fee Quoted"`. Then the admin deletes `"Demo Booked"` or adds a new mandatory field on `"Enrolled"`. Existing records can break or get stuck.
- **Mitigation:**
  - Never hard-delete a `Stage` that still holds records—require archiving or bulk-migrating records to another stage first.
  - Evaluate `required_fields` **at transition execution time**, not retroactively on old records sitting peacefully in later stages.

---

## 5. HTMX Complexity for Rich Zoho-Style UI (Kanban & Dynamic Builders)
- **The Challenge:** Standard Django + HTMX is fast and clean for forms, tables, modals, and timelines—but building a **drag-and-drop Kanban board** or a **Zoho Canvas visual layout editor** purely in HTML partials can get clunky.
- **Mitigation:**
  - Use HTMX + Alpine.js + lightweight SortableJS for Phase 1 Kanban and dynamic form/studio builders (keeps stack simple and fast).
  - Reserve heavy client-side React islands only for Phase 3's visual Canvas drag-and-drop designer if needed, backed by the same DRF APIs.

---

## 6. Sensitive Data Encryption vs Searchability (Healthcare / Finance)
- **The Challenge:** If a hospital marks `diagnosis` or `medical_history` as `is_sensitive_encrypted=True` (HIPAA/DPDP style), you **cannot** run `ILIKE '%diabetes%'` SQL searches on encrypted ciphertext.
- **Mitigation:**
  - Separate **searchable identifiers** (Name, Phone—hashed/indexed or standard protected) from **encrypted clinical/sensitive blobs** (`diagnosis`, `notes`, `aadhaar/ssn`).
  - Only allow sensitive fields to be decrypted on explicit authorized detail views with an automatic `AuditLog` entry.

---

## 7. Omnichannel & Third-Party Integration Friction (WhatsApp, Telephony, Ads)
- **The Challenge:** Clients expect "WhatsApp & Calling built in," not realizing Meta WhatsApp Business API requires template pre-approvals, per-conversation fees, and webhook verification; Indian SMS requires DLT registration; and cloud telephony (Exotel/Knowlarity/Twilio) bills per minute.
- **Mitigation:**
  - Design clean **Tenant BYOK (Bring Your Own Key)** adapters in Phase 1 so each customer plugs in their own WhatsApp/SMTP/Telephony account—your company doesn't eat telecom liability or get banned if one tenant spams.

---

## 8. Legacy Migration Data Quality (`zappcodecrm`)
- **The Challenge:** As seen in `zappcodecrm/README.md` (`816 ambiguous values`), real client Excel sheets and legacy DBs have duplicate phone numbers, inconsistent course/doctor names, and unmapped stage strings.
- **Mitigation:**
  - Build a non-destructive `import_zappcodecrm` dry-run mode that outputs an `unmapped_report.csv` before committing, preserves `original_attribution`, and logs provenance (`legacy_id`) on imported records.
