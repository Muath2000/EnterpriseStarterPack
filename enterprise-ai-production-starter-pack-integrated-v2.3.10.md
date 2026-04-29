# Enterprise AI Production Starter Pack — Integrated Edition
> Version: 2.3.10
> Status: Active
> Previous version: 2.3.9
> Changelog: Embedded in §77; no separate changelog artifact generated for this step
> Pattern extraction audit: STARTER-PACK-PATTERN-EXTRACTION-REPORT-V2.3.md
> Integrated sources: CLAUDE.md generalized extraction; PACK.zip generalized SaaS registry/reconciliation controls; SaaS Addendum v2.3.1 billing, flags, observability, and notifications controls; v2.3.2 data-flow/data-map/ERD traceability enhancement; v2.3.3 screen-map/screen-inventory governance enhancement; v2.3.4 AuthN/AuthZ, UI action executability, dead-link, and shadow/ghost API governance enhancement; v2.3.5 traceability spine, build graph completeness, orphan/drift/evidence governance enhancement; v2.3.6 RBAC/ABAC/SoD access-control parity governance enhancement; v2.3.7 tenant isolation/RLS end-to-end assurance and segregated configuration/settings screen governance enhancement; v2.3.8 explicit RBAC + tenant RLS integrated control spine / glue confirmation enhancement; v2.3.9 engineering hardening, manifest, dependency profile, validator, CI, template-instantiation, minimal-reference, and change-impact enhancement; v2.3.10 Gate 30 permission-registry parity tightening

---

## 00. How to Use This Starter Pack

### 00.1 Purpose

This starter pack is a documentation framework for AI-assisted software production. It provides templates, rules, and standards that, when filled out correctly, allow AI agents and engineers to implement a system without inventing product behaviour, architecture decisions, contracts, data models, or security rules.

A system whose documentation passes all gates in this starter pack can be handed to an AI agent with the instruction "read the docs and implement" — and the agent will produce correct, traceable, deployable code.

A system whose documentation does not pass these gates will produce invented, hallucinated, or inconsistent implementations regardless of how capable the AI agent is.

---

### 00.2 How to Fill This Pack

| Step | Action |
|---|---|
| 1 | Pick your architecture mode (§01). Every section has mode-specific guidance. |
| 2 | Fill every mandatory section. Leave nothing as "TBD" — move unknowns to `INPUTS-NEEDED.md`. |
| 3 | Score your documentation against §22 before handing it to an AI agent or starting a sprint. |
| 4 | Review §29 Final Rule. If any question cannot be answered from your docs, do not build. |
| 5 | Record any decision that resolves a conflict between two documents in `DECISION-LOG.md`. |
| 6 | Run §23 Minimum Build-Ready Gate before declaring a feature ready for implementation. |
| 7 | For SaaS or multi-module products, complete the v2.3 registry and reconciliation packs (§§34–47) before coding high-risk areas. |
| 8 | For SaaS products with billing, flags, observability, or notifications, complete §§48–52 and apply the additional NO-GO conditions before implementation. |
| 9 | For any app with persistence, API-backed UI, events, jobs, reports, or integrations, complete §53 and §54 before implementation. |
| 10 | For any product with a frontend, shell route, MFE, dashboard, or user-facing workflow, complete the screen inventory and route map in §55 and apply §56 before implementation. |
| 11 | For any authenticated API, user-facing UI, admin route, workflow action, link, or frontend shell route, complete §57 and apply §58 before implementation. |
| 12 | Before declaring any item build-ready or done, complete the traceability spine in §59 and apply §60. |
| 13 | For any role-based, tenant-scoped, privileged, admin, service-account, or user-facing access decision, complete §61 and apply §62 before implementation. |
| 14 | For any tenant-scoped table, tenant-aware API, job, report, export, non-DB store, or operator path, complete §63 and apply §64 before implementation. |
| 15 | For any configuration/settings/admin/operator screen or setting mutation, complete §65 and apply §66 before implementation. |
| 16 | For any protected action that touches tenant-scoped data, complete the integrated RBAC + tenant RLS control spine in §67 and apply §68 before declaring it build-ready. |
| 17 | Before using this pack to instantiate or assess a starter project, complete §69–§76 and require manifest, dependency, validator, template, minimal-reference, change-impact, and engineering-readiness gates to pass. |

---

### 00.3 Single Source of Truth

One document controls each domain. Conflicts are resolved by the hierarchy in §03.

| Domain | Canonical Location |
|---|---|
| API contracts | `openapi/openapi.yaml` |
| Event contracts | `docs/shared/SHARED-EVENTS.md` |
| Entity ownership | `docs/shared/SHARED-DATA.md` |
| Module/service inventory | `docs/BLUEPRINT.md` |
| Module implementation | `docs/modules/MODULE-<name>-IMPL.md` |
| Screen contracts | `docs/screens/SCR-<number>-<name>.md` |
| Screen inventory and route map | `docs/SCREEN-MAP.md` |
| API authorization matrix | `docs/AUTHZ-MATRIX.md` |
| Role-to-permission matrix | `docs/RBAC-MATRIX.md` |
| Permission registry | `docs/PERMISSION-REGISTRY.md` |
| Access-control parity report | `docs/ACCESS-CONTROL-PARITY.md` |
| UI action and link executability map | `docs/UI-ACTION-MAP.md` |
| API route implementation reconciliation | `docs/API-ROUTE-RECONCILIATION.md` |
| Locked decisions | `DECISION-LOG.md` |
| Open unknowns | `docs/INPUTS-NEEDED.md` |
| Session state | `docs/state/BOT-<date>-<id>-STATE.md` |
| Implementation tasks | `TASKS.md` |
| Validation gates | `VALIDATION.md` |
| CI evidence | `EVIDENCE.md` |
| System invariants | `docs/INVARIANTS.md` |
| End-to-end build graph / traceability spine | `docs/TRACEABILITY-SPINE.md` |
| Language and command rules | `CLAUDE.md` § Language Configuration |
| AI skills catalogue | `.claude/skills/**/SKILL.md` |
| API governance catalog | `docs/API-CATALOG.md` |
| Dependency graph | `docs/DEPENDENCY-MAP.md` |
| Tenant isolation table registry | `docs/RLS-TABLE-REGISTRY.md` |
| Tenant isolation architecture model | `docs/TENANT-ISOLATION-MODEL.md` |
| Database runtime/migration role model | `docs/DB-ROLE-MODEL.md` |
| Tenant context propagation contract | `docs/TENANT-CONTEXT.md` |
| RLS real-DB test matrix | `docs/RLS-TEST-MATRIX.md` |
| Tenant isolation evidence register | `docs/TENANT-ISOLATION-EVIDENCE.md` |
| Integrated RBAC + tenant isolation control spine | `docs/RBAC-RLS-CONTROL-SPINE.md` |
| Integrated RBAC + tenant isolation evidence | `docs/RBAC-RLS-CONTROL-EVIDENCE.md` |
| Non-DB tenant isolation controls | `docs/NON-DB-TENANT-ISOLATION.md` |
| Configuration/settings screen inventory | `docs/SETTINGS-SCREEN-MAP.md` |
| Configuration control matrix | `docs/CONFIGURATION-CONTROL-MATRIX.md` |
| Settings change approval workflow | `docs/SETTINGS-CHANGE-APPROVAL.md` |
| Screen/API reconciliation report | `docs/SCR-RECONCILIATION-REPORT.md` |
| Frontend runtime / MFE map | `docs/MFE-MAP.md` |
| Testing strategy and regression gates | `docs/TESTING-STRATEGY.md` |
| Canonical flow registry | `docs/CANONICAL-FLOWS.md` |
| Bot skill/task map | `docs/BOT-SKILLS-MAP.md` |
| Developer onboarding | `docs/ONBOARDING.md` |
| External automation governance | `docs/INFRA-AUTOMATION.md` |
| Certificate / key / secret rotation | `docs/cert-rotation.md` |
| Incident post-mortem template | `docs/post-mortem-template.md` |
| Settings/admin surface analysis | `docs/SETTINGS-ANALYSIS.md` |
| Data flow architecture | `docs/DATA-FLOW.md` |
| Data lineage and data map | `docs/DATA-MAP.md` |
| Entity relationship diagrams | `docs/ERD.md` |
| Diagram inventory and validation status | `docs/DIAGRAMS.md` |
| API-to-data effects | `docs/API-CATALOG.md` and `docs/DATA-MAP.md` |
| Screen-to-data binding | `docs/screens/SCR-<NNN>.md` and `docs/SCR-RECONCILIATION-REPORT.md` |
| Plan and feature entitlement registry | `docs/BILLING-PLAN.md` |
| Entitlement enforcement contract | `docs/BILLING-ENTITLEMENT.md` |
| Usage metering definitions | `docs/BILLING-METERING.md` |
| Feature flag registry | `docs/FEATURE-FLAGS.md` |
| Observability baseline contract | `docs/OBSERVABILITY.md` |
| Notification type registry | `docs/NOTIFICATION-ARCH.md` |
| Starter-pack manifest and gate catalogue | `starter-pack-manifest.yaml` |
| Starter-stack compatibility profile | `starter-profile.yaml` |
| Stack compatibility matrix | `docs/STACK-MATRIX.md` |
| Dependency profile and lock policy | `docs/DEPENDENCY-PROFILE.md` |
| Change-impact rules | `docs/CHANGE-IMPACT-MATRIX.md` |
| Engineering readiness score | `docs/ENGINEERING-READINESS-SCORE.md` |
| Instantiable template tree | `templates/` |
| Validator scripts | `tools/` |
| Minimal SaaS reference implementation | `examples/minimal-saas/` |
| Starter-pack CI workflow | `.github/workflows/starter-pack-gates.yml` |

---

### 00.4 Architecture Mode Decision

See §01. Declare the architecture mode before filling any other section. Mode affects which packs are applicable and which rules apply.

---

### 00.5 ID Conventions

| ID | Format | Used In | Example |
|---|---|---|---|
| `REQ` | REQ-NNN | Requirements | REQ-001 |
| `AC` | AC-NNN | Acceptance criteria | AC-042 |
| `TC` | TC-NNN | Test cases | TC-007 |
| `F` | F-NNN | Flows | F-015 |
| `DEC` | DEC-NNN | Locked decisions | DEC-028 |
| `ADR` | ADR-NNNN-<slug> | Architecture decision records | ADR-0031-ANALYTICS-DW |
| `SCR` | SCR-NNN | Screen contracts | SCR-003 |
| `RISK` | RISK-NNN | Risk register entries | RISK-007 |
| `INP` | INP-NNN | Inputs needed | INP-014 |
| `EVD` | EVD-NNN | Evidence entries | EVD-003 |
| `ASS` | ASS-NNN | Assumptions in BOT-STATE | ASS-002 |
| `BOT` | BOT-YYYYMMDD-NNN | AI session state files | BOT-20260428-001 |
| `PB` | PB-NNN | Operational playbooks in RUNBOOKS.md | PB-006 |
| `SPINE` | SPINE-NNN | Traceability spine rows | SPINE-001 |
| `ORPHAN` | ORPHAN-NNN | Orphan artifact register | ORPHAN-001 |
| `DRIFT` | DRIFT-NNN | Drift/conflict register | DRIFT-001 |
| `ROLE` | ROLE-NNN | Role catalog entries | ROLE-001 |
| `PERM` | PERM-NNN | Permission registry entries | PERM-001 |
| `ACP` | ACP-NNN | Access-control parity rows/findings | ACP-001 |
| `ATC` | ATC-NNN | Access/tenant-control spine rows | ATC-001 |
| `RLS-EVD` | RLS-EVD-NNN | Tenant RLS/equivalent isolation evidence entries | RLS-EVD-001 |
| `FIX` | FIX-NNN [P0\|P1\|P2] | Version/drift discrepancies to resolve | FIX-001 [P0] |
| `INV` | INV-NNN | System invariants | INV-001 |

---

## 01. Architecture Mode Decision

### 01.1 Modes

| Mode | When | Key Characteristics |
|---|---|---|
| `MICROSERVICES` | Multiple independent deployables required | Per-service DB, network calls between services, independent scaling |
| `MODULAR_MONOLITH` | Single deployable, strong module boundaries | Shared DB with ownership rules, in-process calls, one build unit |
| `EXTRACTION_READY_MONOLITH` | Monolith today, extraction planned | Modular monolith rules + extraction candidate register |
| `SERVERLESS` | Event-driven, function-per-action | No long-running process, stateless by default |

### 01.2 Architecture Mode Fit Matrix

| Criterion | Microservices | Modular Monolith | Extraction-Ready | Serverless |
|---|---|---|---|---|
| Independent scaling per domain | Required | No | No | Yes |
| Independent deployment per domain | Required | No | No | Yes |
| Team per domain (Conway) | Required | Not required | Not required | Optional |
| ACID transactions across domains | Difficult | Easy | Easy | Difficult |
| Strong module boundaries | Optional | Required | Required | Optional |
| Single deployable preferred | No | Yes | Yes | No |
| Event-driven communication | Optional | Optional | Optional | Required |
| Future extraction planned | No | No | Yes | No |

### 01.3 Architecture Decision Gate

Before declaring architecture mode:
- [ ] Mode declared in `BLUEPRINT.md` with rationale
- [ ] Fit matrix assessed and recorded
- [ ] ADR written if a previously agreed mode is being changed
- [ ] Mode-specific sections of this starter pack identified as applicable

### 01.4 ADR Minimum Fields

Every architecture decision requires an ADR with: context, decision, alternatives considered, consequences (benefits + tradeoffs + risks), and revisit trigger. See §25 for full template.

---

## 02. Anti-Vibe Coding Rules

### 02.1 Delivery Rules

These rules apply to all AI agents and human engineers implementing from these docs.

**No mock implementations in production paths**
```
BAD:  async function getItems() { return [{ id: 'mock-1', title: 'Test' }]; }
GOOD: async function getItems() { return itemRepository.findAll(tenantId); }
```

**No placeholders pretending to be complete**
```
BAD:  // TODO: implement validation
GOOD: Move to INPUTS-NEEDED.md with impacted gates listed, or implement now
```

**No dead code**
```
BAD:  // function oldHandler(req) { ... }
GOOD: Delete it. Git history is the archive.
```

**No hidden TODOs — unknown facts go to INPUTS-NEEDED.md**
```
BAD:  // TODO: add tenant isolation check here
GOOD: Either implement the check or add a blocking entry to INPUTS-NEEDED.md
```

**No invented endpoints, fields, schemas, or ownership claims**
```
BAD:  AI adds GET /api/v1/<domain>/summary because it "seems useful"
GOOD: AI stops and flags the gap in INPUTS-NEEDED.md
```

**No contract drift between implementation and specification**
```
BAD:  openapi.yaml says "itemId" but Zod schema and code return "item_id"
GOOD: Code, Zod, and OpenAPI match exactly; update spec first via ADR if wrong
```

**No unrelated changes outside approved scope**
```
BAD:  Agent refactors <ServiceA> while implementing an endpoint in <ServiceB>
GOOD: Agent touches only files listed in BOT-STATE scope_boundary
```

**No inline plan or tier checks — all entitlements go through the billing module public interface**
```
BAD:  if (tenant.plan === 'pro') { allowExport(); }
GOOD: if (await billingModule.hasFeature(tenantId, 'analytics.export_report')) { allowExport(); }
```

**No hardcoded flag values — all feature flags resolve through the flags module public interface**
```
BAD:  const showNewDashboard = true;
GOOD: const showNewDashboard = await flagsModule.isEnabled('analytics.new-dashboard', { tenantId });
```

**No direct notification provider calls outside the notification module**
```
BAD:  await sendgrid.send({ to: user.email, subject: 'Welcome' });
GOOD: await notificationModule.send({ type: 'user.welcome', recipientId: user.id, tenantId });
```

**No unstructured log output in production paths**
```
BAD:  console.log('User logged in:', userId);
GOOD: logger.info({ event: 'user.login', userId, tenantId, traceId: ctx.traceId });
```

**No custom metric names outside the observability registry**
```
BAD:  metrics.increment('myCustomCounter');
GOOD: metrics.increment('saas.auth.session.created.total', { module: 'auth' });
```


**No untraceable implementation**
```text
BAD:  Agent implements an endpoint, screen action, job, event, or permission because it appears useful.
GOOD: Agent implements only items linked to requirement or DEC, acceptance criteria, flow/rule,
      data effect, contract/registry entry, AuthZ row, test case, and evidence row.

Any untraceable code, endpoint, event, UI action, permission, job, or screen is shadow functionality.
It must be removed or formally added to TRACEABILITY-SPINE.md with owner, source of truth,
validation, and evidence.
```


**No unverifiable starter-pack claim**
```text
BAD:  "The starter pack is production-ready" because the Markdown looks complete.
GOOD: The claim is backed by starter-pack-manifest.yaml, gate catalog validation,
      dependency compatibility checks, validators, template instantiation,
      minimal reference build results, and ENGINEERING-READINESS-SCORE.md.

Any readiness claim without executable validation is marketing text, not engineering evidence.
```


### 02.1B AuthN/AuthZ and UI Executability Rules

**No implicit API authentication or authorization**
~~~typescript
BAD:  fastify.post('/api/v1/orders', orderController.create)
GOOD: fastify.post('/api/v1/orders', {
        preHandler: [requireAuth(), requirePermission('order:create'), requireTenantScope()],
        config: { authRequired: true, permission: 'order:create', tenantScope: 'tenant' }
      }, orderController.create)
~~~

**No route may be public by omission**
~~~typescript
BAD:  // No auth metadata means someone must infer whether it is public
GOOD: config: { authRequired: false, publicReason: 'health-check', publicRegisterRef: 'AUTHZ-PUB-001' }
~~~

**No protected endpoint without negative authorization tests**
~~~text
BAD:  Endpoint has only happy-path 200 test
GOOD: Endpoint has 401 no-token, 401 invalid-token, 403 missing-permission, 403/404 cross-tenant, and 2xx authorized tests
~~~

**No UI action without a stable action ID and mapped behaviour**
~~~tsx
BAD:  <Button>Approve</Button>
GOOD: <Button data-action-id="risk.approve" onClick={handleApprove}>Approve</Button>
~~~

**No fake links, dead links, or clickable-looking text**
~~~tsx
BAD:  <a href="#">View</a>
BAD:  <span className="link">Details</span>
GOOD: <Link to="/risks/123" data-action-id="risk.view">View Risk</Link>
~~~

**No shadow or ghost APIs**
~~~text
Shadow API: implemented route not documented in OpenAPI/API-CATALOG/AUTHZ-MATRIX.
Ghost API: documented route not implemented in router source.
Both fail CI.
~~~

### 02.2 Architecture Rules by Mode

| Rule | Microservices | Modular Monolith | Extraction-Ready |
|---|---|---|---|
| No cross-module internal imports | N/A | Required — index.ts only | Required — index.ts only |
| No shared database tables across services | Required | N/A (shared DB, prefixed tables) | Required (module prefix) |
| No in-process calls across service boundaries | N/A | Allowed (preferred for ACID) | Allowed within monolith |
| No direct table access from another module | N/A | Required | Required |
| Circuit breakers for internal calls | Required | Not applicable | Not applicable |
| Event sourcing for inter-service communication | Optional | Not for in-process calls | Not for in-process calls |
| No buildable artifact outside TRACEABILITY-SPINE.md | Required | Required | Required |
| No entitlement checks outside billing module public interface | Required | Required | Required |
| No feature flag resolution outside flags module public interface | Required | Required | Required |
| No notification sends outside notification module public interface | Required | Required | Required |
| No unstructured logs in any production path | Required | Required | Required |
| No plan or tier strings compared directly in application code | Required | Required | Required |
| No hardcoded role checks in business logic or UI action logic | Required | Required | Required |
| No permission used outside PERMISSION-REGISTRY.md | Required | Required | Required |
| Frontend authorization must consume effective capabilities, not recreate RBAC | Required | Required | Required |
| Backend authorization remains mandatory even when UI hides actions | Required | Required | Required |

### 02.3 Missing Facts Rule

An AI agent must never invent answers to fill gaps in the documentation.

```
BAD:  Agent assumes an approval flow because "it seems standard"
GOOD: Agent creates INPUTS-NEEDED.md if absent, then adds:
      "Approval flow unknown — impacts §X state machine and POST /api/v1/<resource>/:id/approve"
```

### 02.4 Stop vs. Self-Resolve Escalation Table

When an AI agent encounters an ambiguous situation, the table below governs whether to stop and escalate or self-resolve.

| Situation | Action | Notes |
|---|---|---|
| Unknown fact that blocks correct implementation | STOP — add to INPUTS-NEEDED.md | Never invent business logic |
| Conflict between two docs of equal authority | STOP — record in DECISION-LOG.md as unresolved, surface to developer | Apply §03 hierarchy first |
| Missing file referenced by a spec | STOP — flag in INPUTS-NEEDED.md, do not create speculatively | |
| Gate fails after implementation | SELF-RESOLVE — fix the failure, re-run all gates | Escalate only if 3 attempts have failed |
| Ambiguous field name or type | SELF-RESOLVE — use the higher-authority doc (§03), record assumption in BOT-STATE | |
| Architecture question answerable from §01/§10 override table | SELF-RESOLVE — apply the mode rule directly | |
| Business logic not in any spec | STOP — never invent. Add to INPUTS-NEEDED.md | |


### 02.6 No Hardcoded Role Checks or Unregistered Permissions

Access control must be permission-centric and registry-backed. Roles grant permissions; code checks permissions and policies. Application code must not hardcode role strings, plan strings, or authorization shortcuts.

```
BAD:  if (user.role === 'admin') approveRisk();
GOOD: requirePermission('risk:approve');
```

```
BAD:  canApprove = user.roles.includes('Approver');
GOOD: canApprove = capabilities.permissions.includes('risk:approve');
```

Rules:
- Every permission used in backend code, frontend code, OpenAPI metadata, AUTHZ-MATRIX, SCREEN-MAP, SCR contracts, UI-ACTION-MAP, tests, or seed data must exist in `docs/PERMISSION-REGISTRY.md`.
- Every role must exist in `docs/RBAC-MATRIX.md` and have an owner.
- Backend authorization is mandatory. Hiding or disabling a frontend action is UX, not security.
- Entitlements, feature flags, tenant status, ABAC, and SoD are separate gates. Passing one does not bypass the others.
- Platform admin override is opt-in only, documented, audited, and linked to a DEC/ADR where high risk.

---

## 03. Spec Authority and Governance Model

### 03.1 Spec Authority Hierarchy

When two documents conflict, this order determines the winner — highest (1) to lowest (10):

| Rank | Document | Notes |
|---:|---|---|
| 1 | `openapi/openapi.yaml` | Winning API contract — routes, methods, schemas, error codes |
| 2 | `docs/shared/SHARED-DATA.md` | Canonical entity ownership, table names, role registry |
| 3 | `docs/shared/SHARED-EVENTS.md` | Canonical topic names, producers, consumers |
| 4 | `docs/shared/SHARED-SERVICES.md` | Canonical service/module specs where applicable |
| 5 | `DECISION-LOG.md` | Locked decisions supersede any prior doc on the same topic |
| 6 | `docs/modules/MODULE-<name>-IMPL.md` | Module implementation spec |
| 7 | `docs/blueprints/<service>-BLUEPRINT.md` | Service blueprint overlays |
| 8 | `docs/screens/SCR-<number>.md` | UI screen contracts (lowest authority for business logic) |
| 9 | `VALIDATION.md` | Gates and scoring — does not override business/contract docs |
| 10 | `docs/state/BOT-<date>-STATE.md` | Session scope — does not override contract or business docs |

**Rule:** If a module doc, blueprint, or screen contract contradicts a higher-authority source, the higher source wins without exception.

### 03.2 Decision Log Rule

Every decision that resolves a conflict between two documents, or establishes a project default, must be recorded in `DECISION-LOG.md` as a `DEC-NNN` entry.

| Field | Required |
|---|---:|
| DEC-NNN | Yes |
| Decision | Yes |
| Rationale | Yes |
| Alternatives rejected | Yes |
| ADR created? | Yes (if architecture-level) |
| Supersedes | Yes (if replacing a prior DEC) |
| Date | Yes |

### 03.3 Conflict Resolution Procedure

When a conflict is found between two documents:

1. **Identify the ranks** of both documents using the §03.1 hierarchy.
2. **Apply the higher-rank document.** The lower-rank document does not win.
3. **Record the conflict** in `DECISION-LOG.md` as `DEC-NNN` even if resolution is obvious — silent reconciliation is prohibited.
4. **Update the lower-rank document** to align with the winning source. Do not leave conflicting content in both files.
5. **If both documents have the same rank** (e.g. two blueprint files): STOP. Surface to the project owner. Do not self-resolve.
6. **If the winning source appears incorrect**: STOP. Record in INPUTS-NEEDED.md. Do not override a higher-authority document on the assumption that it contains an error.

---

## 04. Canonical Paths and Naming

### 04.1 Root Structure

```text
<project-root>/
├── CLAUDE.md (or CLAUDE.md)   ← AI control framework
├── DECISION-LOG.md                  ← all locked decisions (DEC-NNN)
├── TASKS.md                         ← implementation task board
├── VALIDATION.md                    ← gates and scoring
├── EVIDENCE.md                      ← CI and test evidence (EVD-NNN)
├── openapi/
│   └── openapi.yaml                 ← canonical API contract (rank 1)
├── events/
│   └── schema/                      ← per-event JSON schemas
├── docs/
│   ├── BLUEPRINT.md                 ← module/service inventory
│   ├── DATA-MODEL.md                ← entity definitions
│   ├── FLOWS.md                     ← F-NNN flow inventory
│   ├── SECURITY.md                  ← threat model, RBAC/ABAC, compliance
│   ├── SLO.md                       ← availability, latency, error budgets
│   ├── RUNBOOKS.md                  ← PB-NNN operational playbooks
│   ├── RTM.md                       ← requirements traceability matrix
│   ├── INPUTS-NEEDED.md             ← open unknowns and blockers (INP-NNN)
│   ├── INVARIANTS.md                ← system invariants (INV-NNN)
│   ├── API-CATALOG.md               ← endpoint ownership, versioning, rate limits, errors, idempotency
│   ├── DEPENDENCY-MAP.md            ← sync/async dependencies, circular resolution, cascade map
│   ├── RLS-TABLE-REGISTRY.md        ← table-by-table tenant isolation evidence
│   ├── SCR-RECONCILIATION-REPORT.md ← screen/API drift audit
│   ├── MFE-MAP.md                   ← frontend runtime, shell, remotes, capability flags
│   ├── TESTING-STRATEGY.md          ← contract, security, accessibility, regression, chaos tests
│   ├── CANONICAL-FLOWS.md           ← canonical flow ID ownership and aliases
│   ├── BOT-SKILLS-MAP.md            ← task/phase to skill mapping for AI agents
│   ├── ONBOARDING.md                ← day-one developer guide
│   ├── INFRA-AUTOMATION.md          ← external automation governance
│   ├── cert-rotation.md             ← certificate/key/secret rotation runbook
│   ├── post-mortem-template.md      ← incident learning template
│   ├── SETTINGS-ANALYSIS.md         ← admin/settings surface findings
│   ├── shared/                      ← SHARED-DATA.md, SHARED-EVENTS.md
│   ├── modules/ or services/        ← MODULE-<name>-IMPL.md
│   ├── screens/                     ← SCR-NNN-<name>.md
│   ├── blueprints/                  ← <service>-BLUEPRINT.md
│   ├── adr/                         ← ADR-NNNN-<slug>.md
│   ├── evidence/                    ← EVD-NNN artifacts
│   └── state/                       ← BOT-YYYYMMDD-NNN-STATE.md
├── .claude/
│   └── skills/                      ← SKILL.md files agents must read when in scope
└── tests/
```

### 04.2 Naming Rules

| Artifact | Convention | Example |
|---|---|---|
| Source files | kebab-case | `risk-assessment.service.ts` |
| Classes | PascalCase | `RiskAssessmentService` |
| Functions | camelCase | `submitForApproval` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_RETRY_ATTEMPTS` |
| DB tables | snake_case with module prefix | `<module>_<entity>` |
| Event topics | `<project>.<domain>.<entity>.<action>.v<N>` | `app.risk.assessment.submitted.v1` |
| Screen files | `SCR-<NNN>-<kebab-name>.md` | `SCR-003-risk-register.md` |
| Module impl specs | `MODULE-<NAME>-IMPL.md` | `MODULE-M3-IMPL.md` |
| State files | `BOT-<YYYYMMDD>-<NNN>-STATE.md` | `BOT-20260428-001-STATE.md` |

---

## 05. Required Documentation Catalogue

### 05.1 Governance and AI Control Documents

| Document | Required | When | Notes |
|---|---:|---|---|
| `CLAUDE.md` | Yes | Always | AI control framework; see §20 |
| `DECISION-LOG.md` | Yes | Always | All DEC-NNN entries |
| `TASKS.md` | Yes | Always | Task board with status and model tier |
| `VALIDATION.md` | Yes | Always | Gates and scoring |
| `EVIDENCE.md` | Yes | Before production | EVD-NNN entries |
| `docs/INPUTS-NEEDED.md` | Yes | When any unknown exists | INP-NNN entries; create if absent |
| `docs/INVARIANTS.md` | Yes | When system has non-negotiable rules | INV-NNN entries; prevents invariant-breaking changes |
| `docs/TRACEABILITY-SPINE.md` | Yes | Always | Master build graph linking requirements, ACs, flows, data, APIs, events, screens, permissions, tests, and evidence; see §59 |

### 05.2 Product and Architecture Documents

| Document | Required | When |
|---|---:|---|
| `docs/BLUEPRINT.md` | Yes | Always |
| `docs/DATA-MODEL.md` | Yes | Any persistent data |
| `docs/FLOWS.md` | Yes | Any workflow |
| `docs/DATA-FLOW.md` | Yes | Any persistence, API, event, job, screen, report, or integration flow |
| `docs/DATA-MAP.md` | Yes | Any SaaS, multi-tenant, regulated, or API-backed product |
| `docs/ERD.md` | Yes | Any persistent data |
| `docs/DIAGRAMS.md` | Yes | Before build-ready signoff |
| `docs/shared/SHARED-DATA.md` | Yes | Multi-module/service |
| `docs/shared/SHARED-EVENTS.md` | Yes | Any events |
| `docs/shared/SHARED-SERVICES.md` | Conditional | Cross-service specs |
| `docs/ADR-REGISTER.md` | Yes | Any ADR exists |

### 05.3 Contract Documents

| Document | Required | When |
|---|---:|---|
| `openapi/openapi.yaml` | Yes | Any HTTP API |
| `events/schema/` | Yes | Any events |
| `docs/modules/MODULE-<name>-IMPL.md` | Yes | Each module |
| `docs/screens/SCR-<NNN>.md` | Yes | Each screen |

### 05.4 Security and Compliance Documents

| Document | Required | When |
|---|---:|---|
| `docs/SECURITY.md` | Yes | Always |
| `docs/RBAC-MATRIX.md` | Yes | Any role-based, tenant-scoped, admin, privileged, or user-facing product |
| `docs/PERMISSION-REGISTRY.md` | Yes | Any product with permissions, protected APIs, UI actions, service accounts, or admin functions |
| `docs/ACCESS-CONTROL-PARITY.md` | Yes | Any product with API and/or UI authorization |
| `docs/RTM.md` | Yes | Before production |

### 05.5 Operations and Delivery Documents

| Document | Required | When |
|---|---:|---|
| `docs/SLO.md` | Yes | Before production |
| `docs/RUNBOOKS.md` | Yes | Before production |
| `docs/INFRA.md` | Yes | Any deployment |

### 05.6 v2.3 SaaS Registry and Reconciliation Documents

These documents are mandatory for SaaS products with multi-tenancy, multiple modules/services, material frontend workflows, external automation, or production operations. They are optional only for small prototypes that are explicitly marked `NON_PRODUCTION` in `PRODUCT-SCOPE.md`.

| Document | Required | When | Notes |
|---|---:|---|---|
| `docs/API-CATALOG.md` | Yes | Any HTTP API beyond a toy prototype | Human-readable governance companion to `openapi/openapi.yaml`; see §34 |
| `docs/TRACEABILITY-SPINE.md` | Yes | Always | End-to-end build graph and reconciliation control across all buildable artifacts; see §59 |
| `docs/DATA-FLOW.md` | Yes | Any app with persistent data, API-backed actions, events, jobs, reports, or integrations | End-to-end movement of data from entry point to persistence, event, consumer, and UI/report; see §53 |
| `docs/DATA-MAP.md` | Yes | Any SaaS, multi-tenant, regulated, or API-backed product | Source-to-consumer lineage map across entities, APIs, events, screens, reports, classification, and retention; see §53 |
| `docs/ERD.md` | Yes | Any persistent data model | Mermaid ERD plus relationship register and delete/archive behaviour; see §53 |
| `docs/DIAGRAMS.md` | Yes | Before build-ready signoff | Inventory and validation status for ERD, flow, sequence, state, deployment, and integration diagrams; see §53 |
| `docs/DEPENDENCY-MAP.md` | Yes | Any multi-module/service system | Required to prevent hidden coupling and circular dependencies; see §35 |
| `docs/RLS-TABLE-REGISTRY.md` | Yes | Any multi-tenant database | Table-by-table tenant isolation proof; see §36 |
| `docs/TENANT-ISOLATION-MODEL.md` | Yes | Any multi-tenant product | End-to-end tenant isolation architecture across request, API, DB, events, cache, search, files, reports, exports, jobs, and operator access; see §63 |
| `docs/DB-ROLE-MODEL.md` | Yes | Any product using a relational database with tenant-scoped data | Runtime, migration, job, reporting, and break-glass database roles with BYPASSRLS controls; see §63 |
| `docs/TENANT-CONTEXT.md` | Yes | Any tenant-scoped API, job, event consumer, report, or export | Tenant context resolution, propagation, transaction-local setting, and pool-leakage prevention; see §63 |
| `docs/RLS-TEST-MATRIX.md` | Yes | Any product using RLS or RLS-equivalent database isolation | Real database cross-tenant negative tests for SELECT/INSERT/UPDATE/DELETE/list/report/job paths; see §63 |
| `docs/TENANT-ISOLATION-EVIDENCE.md` | Yes | Before production deployment | Evidence register for RLS introspection, DB role checks, tenant context tests, and non-DB isolation checks; see §63 |
| `docs/RBAC-RLS-CONTROL-SPINE.md` | Yes | Any product with both protected actions and tenant-scoped data | Integrated control spine proving Role → Permission → API/UI Action → Tenant Scope → RLS/equivalent isolation → Tests → Evidence; see §67 |
| `docs/RBAC-RLS-CONTROL-EVIDENCE.md` | Yes | Before production deployment of tenant-scoped protected functionality | Evidence register linking access-control tests, RLS introspection, cross-tenant negative tests, settings/privileged-action tests, and evidence IDs; see §67 |
| `docs/NON-DB-TENANT-ISOLATION.md` | Yes | Any product with cache, search, file/blob storage, event bus, logs, analytics, reports, exports, or backups | RLS-equivalent tenant isolation for non-PostgreSQL layers; see §63 |
| `docs/SCREEN-MAP.md` | Yes | Any frontend, shell route, MFE, dashboard, workflow UI, admin surface, or API-backed screen | Master screen inventory, route map, ownership map, action map, and screen-contract index; see §55 |
| `docs/AUTHZ-MATRIX.md` | Yes | Any authenticated API, tenant-scoped operation, privileged action, admin route, service account, or role-based product | Endpoint-by-endpoint AuthN/AuthZ, permission, ABAC, tenant-scope, SoD, audit, and negative-test matrix; see §57 |
| `docs/RBAC-MATRIX.md` | Yes | Any role-based, user-facing, admin, privileged, tenant-scoped, or service-account product | Canonical role catalog and role-to-permission matrix; see §61 |
| `docs/PERMISSION-REGISTRY.md` | Yes | Any product with permission checks in backend, frontend, API metadata, or tests | Master permission catalog with resource/action/scope/risk/ABAC/SoD/audit ownership; see §61 |
| `docs/ACCESS-CONTROL-PARITY.md` | Yes | Any product where APIs and UI actions require authorization | Reconciles permission registry, RBAC matrix, APIs, UI actions, screens, tests, and evidence; see §61 |
| `docs/UI-ACTION-MAP.md` | Yes | Any frontend with buttons, links, forms, menus, exports, bulk actions, widgets, or clickable text | Master UI action/link executability registry mapped to screen, handler, API/route/event, permission, and Playwright evidence; see §57 |
| `docs/API-ROUTE-RECONCILIATION.md` | Yes | Any implemented HTTP API | OpenAPI ↔ API-CATALOG ↔ route source ↔ AUTHZ-MATRIX parity report that prevents shadow and ghost APIs; see §57 |
| `docs/SCR-RECONCILIATION-REPORT.md` | Yes | Any UI with API-backed screens | Repeatable screen/API drift report; see §37 |
| `docs/TESTING-STRATEGY.md` | Yes | Before implementation sprint 1 | Contract/security/accessibility/regression/chaos testing map; see §40 |
| `docs/VIBE-REVIEW-<YYYYMMDD>.md` | Yes | Before AI-assisted coding begins and before major release | Build-readiness audit report; see §38 |
| `docs/MFE-MAP.md` | Conditional | Any Module Federation, MFE, or frontend shell | Frontend runtime governance; see §39 |
| `docs/CANONICAL-FLOWS.md` | Conditional | More than 20 flows, legacy flow IDs, or phased flow additions | Flow ID authority and alias registry; see §41 |
| `docs/BOT-SKILLS-MAP.md` | Conditional | More than one agent/model/session type | Maps tasks to required skills and gates; see §42 |
| `docs/ONBOARDING.md` | Recommended | Any team build | Day-one developer and AI-agent guide; see §43 |
| `docs/INFRA-AUTOMATION.md` | Conditional | n8n, workflow automation, external schedulers, integration bots | Automation boundary and service-account governance; see §44 |
| `docs/cert-rotation.md` | Yes | Production SaaS | Certificate, JWT key, and credential rotation; see §45 |
| `docs/post-mortem-template.md` | Yes | Production SaaS | Incident learning and corrective-action template; see §45 |
| `docs/SETTINGS-ANALYSIS.md` | Conditional | Any admin/settings surface | Business/GRC/UX risk review of settings; see §46 |
| `docs/SETTINGS-SCREEN-MAP.md` | Yes | Any admin, tenant, security, billing, integration, feature flag, notification, data governance, or platform-operator settings surface | Master inventory of configuration screens, routes, owning MFE, permissions, risk tier, approval model, and screen contract; see §65 |
| `docs/CONFIGURATION-CONTROL-MATRIX.md` | Yes | Any configurable SaaS setting that changes tenant, security, access, billing, integration, notification, feature, data, or platform behaviour | Setting-by-setting control matrix mapping risk tier, owner, API, permission, approval, SoD, audit, rollback, tests, and evidence; see §65 |
| `docs/SETTINGS-CHANGE-APPROVAL.md` | Yes | Any T2/T3/T4 setting or any product with admin settings | Maker-checker workflow, approval policy, emergency change rule, rollback rule, and state machine for settings changes; see §65 |
| `docs/SETTINGS-AUDIT-EVIDENCE.md` | Yes | Before production deployment of settings/admin surfaces | Evidence that settings screens, APIs, permissions, approvals, audit logs, RLS/tenant scope, and Playwright tests reconcile; see §65 |
| `docs/BILLING-PLAN.md` | Conditional | Any SaaS product with paid plans, trials, or subscription tiers | Plan registry, feature entitlement matrix, trial and downgrade rules; see §48 |
| `docs/BILLING-ENTITLEMENT.md` | Conditional | Any product with plan-gated features | `hasFeature()` contract, enforcement rules, override policy; see §48 |
| `docs/BILLING-METERING.md` | Conditional | Any usage-based, seat-based, credit-based, or quota-based billing | Metered event definitions, aggregation rules, quota enforcement; see §48 |
| `docs/FEATURE-FLAGS.md` | Conditional | Any product with flags, staged rollouts, experiments, or kill switches | Flag registry, per-tenant overrides, kill-switch protocol; see §49 |
| `docs/OBSERVABILITY.md` | Yes | Before production deployment | Structured log fields, trace propagation, metric naming, alerting baseline; see §50 |
| `docs/NOTIFICATION-ARCH.md` | Conditional | Any product that sends email, SMS, push, or in-app notifications | Notification type registry, provider abstraction, suppression, compliance audit map; see §51 |
| `starter-pack-manifest.yaml` | Yes | Always | Machine-readable index of required documents, gates, validators, architecture modes, templates, and example coverage; see §70 |
| `starter-profile.yaml` | Yes | Always | Machine-readable stack/dependency compatibility profile; see §71 |
| `docs/STACK-MATRIX.md` | Yes | Any generated starter project | Approved stack options, version bands, compatibility constraints, and architecture-mode fit; see §71 |
| `docs/DEPENDENCY-PROFILE.md` | Yes | Any generated starter project | Runtime/package/dependency policy, lockfile expectations, upgrade policy, and incompatible combinations; see §71 |
| `docs/CHANGE-IMPACT-MATRIX.md` | Yes | Always | Defines what other documents/tests/evidence must change when an artifact changes; see §75 |
| `docs/ENGINEERING-READINESS-SCORE.md` | Yes | Before GO / build-ready signoff | Engineering scorecard and gate status summary; see §76 |
| `templates/` | Yes | Any pack used to generate a project | Instantiable file templates extracted from the integrated document; see §73 |
| `tools/` | Yes | Any pack claiming executable gates | Validator scripts that enforce the manifest, gate catalog, references, traceability, API/RBAC/RLS/UI/data/diagram/evidence parity; see §72 |
| `examples/minimal-saas/` | Yes | Before declaring the starter pack proven | Minimal passing SaaS reference app proving the templates, validators, CI, authz, RLS, UI actions, and traceability can work together; see §74 |
| `.github/workflows/starter-pack-gates.yml` | Yes | Any repo using this pack with CI | CI workflow that runs the starter-pack validators and publishes evidence; see §72 |

### 05.7 v2.3 Registry Consistency Rule

If a fact appears in both a registry and a contract, the canonical contract still wins according to §03; however, the registry must be updated in the same change. A passing build-readiness review requires no unresolved drift between:

| Contract / Source | Registry / Report That Must Agree |
|---|---|
| `openapi/openapi.yaml` | `docs/API-CATALOG.md`, `docs/SCR-RECONCILIATION-REPORT.md`, `docs/API-ROUTE-RECONCILIATION.md`, `docs/AUTHZ-MATRIX.md` |
| `docs/shared/SHARED-EVENTS.md` | `docs/DEPENDENCY-MAP.md`, `docs/TESTING-STRATEGY.md` |
| `docs/shared/SHARED-DATA.md` | `docs/RLS-TABLE-REGISTRY.md`, `docs/DATA-MODEL.md` |
| `docs/DATA-MODEL.md` | `docs/ERD.md`, `docs/DATA-MAP.md`, `docs/RLS-TABLE-REGISTRY.md`, `docs/RTM.md` |
| `docs/DATA-FLOW.md` | `docs/FLOWS.md`, `docs/API-CATALOG.md`, `docs/DATA-MAP.md`, `docs/shared/SHARED-EVENTS.md`, `docs/DEPENDENCY-MAP.md` |
| `docs/DATA-MAP.md` | `openapi/openapi.yaml`, `docs/API-CATALOG.md`, `docs/screens/SCR-*.md`, `docs/shared/SHARED-EVENTS.md`, `docs/ERD.md` |
| `docs/ERD.md` | `docs/DATA-MODEL.md`, `docs/shared/SHARED-DATA.md`, migration/schema files |
| `docs/DIAGRAMS.md` | `docs/DATA-FLOW.md`, `docs/ERD.md`, `docs/BLUEPRINT.md`, `docs/DEPENDENCY-MAP.md`, `docs/RUNBOOKS.md` |
| `docs/FLOWS.md` | `docs/CANONICAL-FLOWS.md`, `docs/RTM.md` |
| `docs/SCREEN-MAP.md` | `docs/MFE-MAP.md`, `docs/screens/SCR-*.md`, `docs/SCR-RECONCILIATION-REPORT.md`, `docs/DATA-MAP.md`, `docs/SECURITY.md`, `docs/FEATURE-FLAGS.md` where flags affect route or feature visibility, `docs/UI-ACTION-MAP.md` |
| `docs/AUTHZ-MATRIX.md` | `docs/SECURITY.md`, `docs/API-CATALOG.md`, `docs/API-ROUTE-RECONCILIATION.md`, route metadata in code, endpoint security tests |
| `docs/RBAC-MATRIX.md` | `docs/PERMISSION-REGISTRY.md`, `docs/AUTHZ-MATRIX.md`, identity provider roles/groups, seed data, admin UI, access-control tests |
| `docs/PERMISSION-REGISTRY.md` | `docs/RBAC-MATRIX.md`, `docs/AUTHZ-MATRIX.md`, `docs/UI-ACTION-MAP.md`, route metadata, OpenAPI security extensions, tests |
| `docs/ACCESS-CONTROL-PARITY.md` | `docs/RBAC-MATRIX.md`, `docs/PERMISSION-REGISTRY.md`, `docs/AUTHZ-MATRIX.md`, `docs/SCREEN-MAP.md`, `docs/UI-ACTION-MAP.md`, tests, `EVIDENCE.md` |
| `docs/UI-ACTION-MAP.md` | `docs/SCREEN-MAP.md`, `docs/screens/SCR-*.md`, frontend source, router source, Playwright tests, `docs/AUTHZ-MATRIX.md` for permission-sensitive actions |
| `docs/API-ROUTE-RECONCILIATION.md` | `openapi/openapi.yaml`, route implementation source, `docs/API-CATALOG.md`, `docs/AUTHZ-MATRIX.md`, `docs/SCREEN-MAP.md` |
| `docs/TRACEABILITY-SPINE.md` | `docs/RTM.md`, `docs/FLOWS.md`, `docs/DATA-MAP.md`, `docs/API-CATALOG.md`, `docs/AUTHZ-MATRIX.md`, `docs/SCREEN-MAP.md`, `docs/UI-ACTION-MAP.md`, `docs/TESTING-STRATEGY.md`, `EVIDENCE.md` |
| `docs/RBAC-RLS-CONTROL-SPINE.md` | `docs/TRACEABILITY-SPINE.md`, `docs/PERMISSION-REGISTRY.md`, `docs/RBAC-MATRIX.md`, `docs/ACCESS-CONTROL-PARITY.md`, `docs/AUTHZ-MATRIX.md`, `docs/DATA-MAP.md`, `docs/RLS-TABLE-REGISTRY.md`, `docs/TENANT-CONTEXT.md`, `docs/DB-ROLE-MODEL.md`, `docs/RLS-TEST-MATRIX.md`, `docs/SETTINGS-SCREEN-MAP.md` where settings are involved, and `EVIDENCE.md` |
| `docs/RBAC-RLS-CONTROL-EVIDENCE.md` | `docs/RBAC-RLS-CONTROL-SPINE.md`, `docs/RLS-TEST-MATRIX.md`, `docs/TENANT-ISOLATION-EVIDENCE.md`, `docs/ACCESS-CONTROL-PARITY.md`, `EVIDENCE.md`, CI output |
| `docs/screens/SCR-*.md` | `docs/SCREEN-MAP.md`, `docs/SCR-RECONCILIATION-REPORT.md`, `docs/TESTING-STRATEGY.md` |
| `docs/INFRA.md` | `docs/RUNBOOKS.md`, `docs/cert-rotation.md`, `docs/INFRA-AUTOMATION.md` |
| `docs/BILLING-PLAN.md` | `docs/BILLING-ENTITLEMENT.md`, `docs/FEATURE-FLAGS.md` when flags reference feature keys, `docs/RLS-TABLE-REGISTRY.md` if plans affect data scope |
| `docs/BILLING-METERING.md` | `docs/shared/SHARED-EVENTS.md`, `docs/TESTING-STRATEGY.md`, `docs/API-CATALOG.md` for quota responses |
| `docs/FEATURE-FLAGS.md` | `docs/TESTING-STRATEGY.md`, `docs/MFE-MAP.md` if flags affect frontend composition |
| `docs/NOTIFICATION-ARCH.md` | `docs/shared/SHARED-EVENTS.md` when notifications are event-triggered, `docs/SECURITY.md` for audit and privacy requirements |
| `docs/OBSERVABILITY.md` | `docs/SLO.md`, `docs/RUNBOOKS.md`, `docs/TESTING-STRATEGY.md` |
| `starter-pack-manifest.yaml` | §00.3 source-of-truth table, §05 required document catalogue, §17.1 gate list, §69–§76 engineering hardening sections, `templates/`, `tools/`, CI workflow |
| `starter-profile.yaml` | `docs/STACK-MATRIX.md`, `docs/DEPENDENCY-PROFILE.md`, Dockerfiles, package manager lockfiles, CI runtime setup, example app runtime |
| `docs/STACK-MATRIX.md` | `starter-profile.yaml`, `docs/DEPENDENCY-PROFILE.md`, `docs/INFRA.md`, `examples/minimal-saas/`, CI setup |
| `docs/DEPENDENCY-PROFILE.md` | lockfiles, Dockerfiles, CI versions, generated templates, `examples/minimal-saas/` dependency graph |
| `docs/CHANGE-IMPACT-MATRIX.md` | every source-of-truth document that declares artifacts affected by changes; PR checklist; validator dependency graph |
| `docs/ENGINEERING-READINESS-SCORE.md` | gate results, validator outputs, example build/test results, evidence references |
| `templates/` | integrated starter-pack sections, manifest template list, generated project file tree |
| `tools/` | manifest validator list, §17.1 gate list, CI workflow commands, engineering evidence outputs |
| `examples/minimal-saas/` | templates, dependency profile, validators, CI workflow, traceability/evidence sample rows |

---

## 06. Universal Document Template

Every document in this project follows this base structure:

```markdown
# <DOCUMENT-ID> — <Title>

## Metadata
| Field | Value |
|---|---|
| Document ID | Replace |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Reviewers | Replace |
| Source of Truth Level | Rank from §03.1 |
| Architecture Mode | Applicable modes |
| Last Updated | YYYY-MM-DD |

## Purpose
Replace — one paragraph.

## Required Inputs
- Replace — list what this document depends on.

## <Content Sections>
...

## Acceptance Criteria
- [ ] All mandatory sections filled.
- [ ] All tables have real data or N/A with rationale.
- [ ] All placeholders removed or moved to INPUTS-NEEDED.
- [ ] Traceability links populated.
- [ ] Owner approved.

## Anti-Vibe Checks
- [ ] No invented facts.
- [ ] No conflicting values with higher-authority documents.
- [ ] No missing critical TBD.
```

---

## 07. Product and Scope Pack

### 07.1 Required Files

- `docs/BUSINESS-CONTEXT.md`
- `docs/PRODUCT-SCOPE.md`

### 07.2 `BUSINESS-CONTEXT.md` Template

```markdown
# BUSINESS-CONTEXT.md

## 1. Product Identity
| Field | Value |
|---|---|
| Product Name | Replace |
| Business Domain | Replace |
| Target Market | Replace |
| Primary Users | Replace |
| Business Objective | Replace |

## 2. Key Business Constraints
| Constraint | Type | Impact |
|---|---|---|

## 3. Compliance and Regulatory Scope
| Framework | Applicability | Owner |
|---|---|---|

## 4. Stakeholder Map
| Stakeholder | Interest | Decision Authority |
|---|---|---|

## 5. Acceptance Criteria
- [ ] Product identity defined.
- [ ] Business constraints documented.
- [ ] Compliance scope declared or marked N/A.
```

### 07.3 `PRODUCT-SCOPE.md` Template

```markdown
# PRODUCT-SCOPE.md

## 1. In Scope
| Feature / Capability | Module / Service | Priority | Release |
|---|---|---|---|

## 2. Explicitly Out of Scope
| Feature / Capability | Reason | Decision Ref |
|---|---|---|

## 3. Open Questions (move to INPUTS-NEEDED)
| Question | Impact | Owner |
|---|---|---|

## 4. Acceptance Criteria
- [ ] Every in-scope feature maps to a module/service.
- [ ] Out-of-scope items have rationale.
- [ ] No "TBD" in priority column for features targeted at next sprint.
```

---

## 08. Trust, Ownership, and Team Model

### 08.1 Trust Boundary Table

| Component | Trust Level | Auth Required | Tenant Scoped | Notes |
|---|---|---:|---:|---|

### 08.2 Ownership Model

| Module / Service | Owning Team | On-Call | Escalation |
|---|---|---|---|

### 08.3 RACI

| Decision | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|

### 08.4 Isolation Exception Register

| Exception | Module / Service | Reason | ADR | Expiry |
|---|---|---|---|---|

---

## 09. Domain and Data Model Pack

### 09.1 Entity Inventory

| Entity | Owner Module / Service | Table / Store | Lifecycle | Audit Required | PII |
|---|---|---|---|---:|---:|

Example SaaS core entities to adapt when applicable:

| Entity | Owner Module / Service | Table / Store | Lifecycle | Audit Required | PII |
|---|---|---|---|---:|---:|
| `Plan` | `billing` | `billing_plans` | Active / Deprecated | Yes | No |
| `Subscription` | `billing` | `billing_subscriptions` | Trial / Active / PastDue / Cancelled / Expired | Yes | No |
| `Entitlement` | `billing` | `billing_entitlements` | Active / Revoked / Expired | Yes | No |
| `UsageEvent` | `billing` | `billing_usage_events` | Recorded append-only | Yes | No |
| `FeatureFlag` | `flags` | `flags_registry` | Active / Disabled / Archived | Yes | No |
| `FlagOverride` | `flags` | `flags_overrides` | Active / Expired | Yes | No |
| `NotificationTemplate` | `notifications` | `notif_templates` | Active / Deprecated | Yes | No |
| `NotificationLog` | `notifications` | `notif_log` | Queued / Sent / Failed / Suppressed append-only | Yes | Partial |

### 09.2 Entity Schema Template

```markdown
## Entity: <Name>

| Field | Type | Nullable | Default | PII | Notes |
|---|---|---:|---|---:|---|

### Lifecycle
Initial State → (trigger) → State → (trigger) → Terminal State

### Ownership
| Owner | Table | Created By | Deleted By |
|---|---|---|---|

### Validation Rules
- Replace

### Retention
- Replace

### Audit Events
- Replace
```

### 09.3 Data Ownership Rules

- Every entity has exactly one owning module or service.
- Only the owning module may write to its entity's table.
- Other modules access data only via the owning module's public interface.
- Cross-entity queries that cross module boundaries require either an event projection or an explicit public interface call.

### 09.4 Data Classification

| Classification | Examples | Encryption | Masking | Retention |
|---|---|---:|---:|---|
| Public | Publicly visible metadata | No | No | Indefinite |
| Internal | Non-sensitive business data | At rest | Partial | Per retention policy |
| Confidential | Business-critical data | In transit + at rest | Yes | Per retention policy |
| Restricted / PII | Personal data, credentials | End-to-end | Always | Regulatory minimum |

---

## 10A. Microservices Architecture Pack

### 10A.1 Required Evidence

| Requirement | Required Evidence |
|---|---|
| Service inventory | `docs/BLUEPRINT.md` |
| Service boundaries | Service blueprint files |
| Service ownership | `docs/shared/SHARED-DATA.md` |
| API contracts per service | `openapi/openapi.yaml` (or per-service contract) |
| Event contracts | `docs/shared/SHARED-EVENTS.md` |
| Data ownership | `docs/shared/SHARED-DATA.md` |
| Consistency model per flow | `docs/FLOWS.md` |
| Network policy | `docs/INFRA.md` / network policy files |
| Auth flow between services | `docs/SECURITY.md` |
| Rollback per service | `docs/RUNBOOKS.md` |

### 10A.2 Service Blueprint Template

```markdown
# SERVICE-<name>-BLUEPRINT.md

## 1. Service Summary
| Field | Value |
|---|---|
| Service ID | Replace |
| Service Name | Replace |
| Domain | Replace |
| Owner | Replace |
| Deployable Unit | Replace |
| Port | Replace |
| Criticality | Replace |

## 2. Responsibility
Describe what this service owns and must not own.

## 3. API Contract
See openapi/openapi.yaml #/<service>

## 4. Events Produced
| Event | Topic | Trigger | Schema |
|---|---|---|---|

## 5. Events Consumed
| Event | Topic | Handler | Idempotency |
|---|---|---|---|

## 6. Data Model
See docs/shared/SHARED-DATA.md #<service>

## 7. SLO
See docs/SLO.md #<service>

## 8. Security
See docs/SECURITY.md #<service>

## 9. Dependencies
| Dependency | Type | Criticality | Timeout | Circuit Breaker |
|---|---|---|---|---|
```

---

## 10B. Modular Monolith Pack

### 10B.1 Modular Monolith Rules

- One deployable unit only.
- Shared database allowed only with explicit table-prefix ownership.
- Modules must have explicit boundaries enforced via public interface files.
- Module internals must not be imported directly from other modules.
- Public module interface (`index.ts` or equivalent) is the only allowed cross-module access path.
- Circular module dependencies are prohibited.
- Domain logic must stay inside the owning module.
- Cross-module state mutation must be explicit and testable.
- In-process calls may be used where ACID consistency is required.
- Events may be in-process, persisted outbox, or external depending on runtime needs.

### 10B.2 Required Evidence

| Requirement | Required Evidence |
|---|---|
| Module inventory | `docs/BLUEPRINT.md` |
| Module boundaries | `docs/modules/MODULE-*.md` |
| Module ownership | `docs/shared/SHARED-DATA.md` |
| Public module interfaces | Module implementation specs |
| Table/schema ownership | `docs/shared/SHARED-DATA.md` |
| Transaction boundaries | `docs/FLOWS.md` and module specs |
| Internal events | `docs/shared/SHARED-EVENTS.md` or module specs |
| Background jobs | `docs/BLUEPRINT.md` / `docs/RUNBOOKS.md` |
| Observability by module | `docs/SLO.md` |
| Single deployment rollback | `docs/INFRA.md` / `docs/RUNBOOKS.md` |
| Future extraction plan | `docs/BLUEPRINT.md` / ADR |

### 10B.3 Module Implementation Template

The full MODULE-<name>-IMPL.md template is in §10D. The table-of-contents of required sections is:

1. Module Summary
2. Directory Structure
3. Responsibility
4. Public Interface
5. Forbidden Dependencies
6. Owned Entities
7. State Machines
8. Workflows
9. APIs / Routes
10. Events
11. Transaction Boundaries
12. Tests
13. Definition of Done

---

## 10C. Future Service Extraction Pack

Use this section only when architecture mode is `EXTRACTION_READY_MONOLITH`.

### 10C.1 Extraction Candidate Register

| Candidate | Current Module | Extraction Trigger | Required Contracts | Data Separation Needed | Risk | Decision Status |
|---|---|---|---|---|---|---|

### 10C.2 Extraction Readiness Checklist

- [ ] Module has public interface.
- [ ] Module owns its data.
- [ ] Module has no circular dependencies.
- [ ] Module has API/event contracts.
- [ ] Module has independent tests.
- [ ] Module has SLOs.
- [ ] Module has runbook.
- [ ] Data migration or replication plan exists.
- [ ] Backward compatibility plan exists.
- [ ] ADR approved.

### 10C.3 Extraction ADR Requirements

The ADR must include: why extraction is needed now, why modular monolith is no longer sufficient, service boundary, data ownership, API/event contracts, consistency model, migration plan, rollback plan, operational ownership, cost and risk impact.

---

## 10D. Module Implementation Spec Standard

This section defines the complete standard for a `MODULE-<name>-IMPL.md` file in a Modular Monolith or Extraction-Ready Monolith. It significantly expands the table-form template in §10B.3 with directory structure, public interface, and state machine implementation standards.

### 10D.1 Module Directory Structure

Every module follows this file layout. Deviations require an ADR.

```text
src/modules/<name>/
├── index.ts              ← PUBLIC interface only — types + module init function
├── <name>.routes.ts      ← HTTP route registrations with auth requirements
├── <name>.controller.ts  ← Request handling — no business logic, no DB queries
├── <name>.service.ts     ← Business logic — no framework types, no DB queries
├── <name>.repository.ts  ← Data access — DB queries only, no business logic
├── <name>.schema.ts      ← Table definitions with module prefix (<module>_<entity>)
├── <name>.zod.ts         ← Request/response validation schemas (mirrors openapi.yaml)
├── <name>.events.ts      ← Kafka/event-bus producer + consumer registrations
└── <name>.state-machine.ts  ← State transitions (only for modules with stateful entities)
```

Rules:
- Never import from `src/modules/<other>/` internal files — only from `src/modules/<other>/index.ts`.
- `index.ts` exports only: public types, the module init function, and public interface functions.
- `<name>.service.ts` must not import from `<name>.repository.ts` of another module.
- `<name>.schema.ts` table names must carry the module prefix: `<module>_<entity>`.

### 10D.2 Public Interface Standard

The public interface (`index.ts`) is the only contract other modules may depend on. Document it fully.

```markdown
## Public Interface: <ModuleName>

| Export | Kind | Purpose | Input Type | Output Type | Auth Context Required | Notes |
|---|---|---|---|---|---:|---|
| `<EntityName>` | type | Public entity type | — | — | No | |
| `<EntityStatus>` | type | Entity status union | — | — | No | |
| `init<ModuleName>` | function | Register module routes and handlers | `FastifyInstance` (or app instance) | `void` | No | |
| `get<Entity>` | function | Fetch entity by ID | `{ tenantId, entityId }` | `<EntityName>` | Yes | |
| `list<Entities>` | function | List entities for tenant | `{ tenantId, filters? }` | `<EntityName>[]` | Yes | |
```

Rules:
- Every cross-module call goes through a function exported from `index.ts` — not a direct repository or service call.
- If a new data type is needed by another module, add it to the owning module's `index.ts`, not to `src/shared/`.
- If `src/shared/` is modified: it must contain only types, error classes, and pure utility functions — no business logic.

### 10D.3 State Machine Implementation Standard

For every module that owns stateful entities, the state machine is expressed as three typed exports in `<name>.state-machine.ts`:

```typescript
// 1. Status type — union of all valid states
export type <Entity>Status =
  | 'DRAFT'
  | 'PENDING_<ROLE>'
  | 'APPROVED'
  | 'REJECTED'
  | 'CANCELLED';

// 2. Transition map — valid transitions from each state
export const <ENTITY>_TRANSITIONS: Record<<Entity>Status, <Entity>Status[]> = {
  DRAFT:             ['PENDING_<ROLE>', 'CANCELLED'],
  PENDING_<ROLE>:    ['APPROVED', 'REJECTED'],
  APPROVED:          ['CANCELLED'],
  REJECTED:          ['DRAFT'],
  CANCELLED:         [],
};

// 3. Escalation hours table (conditional — include only if the entity has SLA escalations)
export const <ENTITY>_ESCALATION_HOURS: Partial<Record<<Entity>Status, number>> = {
  PENDING_<ROLE>:    <N>,   // escalate after N hours without action
};
```

Assertion helper usage (must be called before every DB status mutation):
```typescript
assertValidTransition('<Entity>', current.status, targetStatus, <ENTITY>_TRANSITIONS);
// throws InvalidStateTransitionError('<Entity>', fromState, toState) on illegal transition
await db.update(<entity>Table).set({ status: targetStatus }).where(eq(<entity>Table.id, id));
```

State machine acceptance criteria:
- [ ] All states from blueprint §2.7 (or equivalent) implemented.
- [ ] All transitions with guards implemented.
- [ ] `assertValidTransition` called before every DB status mutation.
- [ ] `InvalidStateTransitionError` thrown on illegal transition.
- [ ] Audit log entry on state change where required.
- [ ] Unit test: every valid transition, every invalid transition, every guard.

### 10D.4 Full Module Implementation Template

```markdown
# MODULE-<NAME>-IMPL.md

## 1. Module Summary
| Field | Value |
|---|---|
| Module ID | Replace |
| Module Name | Replace |
| Domain | Replace |
| Owner | Replace |
| Public Interface Path | src/modules/<name>/index.ts |
| Table Prefix / Schema | <module>_ |
| Criticality | HIGH / MEDIUM / LOW |

## 2. Directory Structure
[List as per §10D.1]

## 3. Responsibility
Describe what this module owns and what it must not own.

## 4. Public Interface
| Export | Kind | Purpose | Input | Output | Auth Required | Notes |
|---|---|---|---|---|---:|---|

## 5. Forbidden Dependencies
| Forbidden Dependency | Reason | Approved Alternative |
|---|---|---|

## 6. Owned Entities
| Entity | Table | Create | Read | Update | Delete | Notes |
|---|---|---:|---:|---:|---:|---|

## 7. State Machines
| Entity | States | Initial State | Terminal States | Escalation Hours |
|---|---|---|---|---|

[State machine code as per §10D.3]

## 8. Workflows
| Flow ID | Flow Name | Actor | Trigger | Output | Error Paths |
|---|---|---|---|---|---|

## 9. APIs / Routes
| Method | Path | Purpose | Request Schema | Response Schema | Permission | Audit |
|---|---|---|---|---|---|---:|

## 10. Events
| Event | Produced / Consumed | Trigger / Handler | Payload Schema | Idempotency |
|---|---|---|---|---|

## 11. Transaction Boundaries
Document which operations must be atomic and which are eventual.
| Operation | Boundary | Strategy | Compensation |
|---|---|---|---|

## 12. Tests
| TC ID | Scenario | AC Ref | Flow Ref | Automation Level |
|---|---|---|---|---|

## 13. Definition of Done
- [ ] Module directory structure matches §10D.1.
- [ ] Public interface defined and documented.
- [ ] Owned entities defined with table prefix.
- [ ] State transitions defined as typed code (§10D.3).
- [ ] APIs mapped to OpenAPI.
- [ ] Events mapped to SHARED-EVENTS.
- [ ] Permissions mapped to role registry.
- [ ] Tests mapped to ACs.
- [ ] No internal paths imported from other modules.
```

---

## 11. Flow, Rules, and State Pack

### 11.1 Flow Inventory

| Flow ID | Flow Name | Trigger | Actor | Owning Module / Service | Success Outcome | Criticality |
|---|---|---|---|---|---|---|

### 11.2 Flow Detail Template

```markdown
## Flow: F-<number> — <Flow Name>

### Entry Point
| Field | Value |
|---|---|
| Trigger | API / Event / UI / Job |
| Actor | Replace |
| Auth Context | Replace |
| Input | Replace |

### Steps
| Step | Action | Owner | Input | Transformation | Output | Persistence / Event |
|---:|---|---|---|---|---|---|

### Exit Point
| Result | Description |
|---|---|

### Error Paths
| Error Case | Where | Expected Behavior | User Result | Retryable |
|---|---|---|---|---:|

### State Changes
| Entity | From | Trigger | To | Guard | Audit Required |
|---|---|---|---|---|---:|

### Consistency Model
Choose one: single transaction / local transaction + outbox / eventual consistency / orchestrated saga / choreographed saga / manual compensation

### Acceptance Criteria
- [ ] Flow has actor, trigger, inputs, outputs.
- [ ] Error paths are defined.
- [ ] State changes are explicit.
- [ ] Permissions are defined.
- [ ] Tests reference this flow.
```

### 11.3 Decision Rule Template

```markdown
## Rule: RULE-<number> — <Rule Name>
- Plain-Language Rule:
- Inputs:
- Preconditions:
- Expected Outcome:
- Failure Behavior:
- Edge Cases:
- Examples:
- Owning Module / Service:
- Test Cases:
```

---

## 12. Interface and Contract Pack

### 12.1 API Contract Rules

- `openapi/openapi.yaml` is the canonical external API contract.
- Every endpoint must have method, path, request schema, 2xx response schema, error schemas, auth, permission, rate limit, and idempotency requirement.
- Prose-only response schemas are not build-ready.
- Endpoint referenced by a screen must exist in OpenAPI.
- Endpoint implemented in code must exist in OpenAPI.
- Any contract drift fails the build-readiness gate.

### 12.2 API Registry

| Module / Service | Method | Path | Purpose | Auth | Permission | Request Schema | Response Schema | Errors | Idempotency |
|---|---|---|---|---|---|---|---|---|---|

### 12.2A API-to-Data Effects Matrix

OpenAPI defines the external contract, but it does not prove what the endpoint is allowed to read, write, emit, audit, or test. Every endpoint that reads or mutates application data must appear in this matrix and in `docs/DATA-MAP.md`.

| Method | Path | Command / Query | Reads Entities | Writes Entities | Emits Event | Audit Event | Permission | Idempotency | Contract Test |
|---|---|---|---|---|---|---|---|---|---|

Rules:
- A write endpoint with no declared write entity is not build-ready.
- A write endpoint with no audit decision is not build-ready. `N/A` requires rationale.
- An endpoint that emits an event must reference the event in `docs/shared/SHARED-EVENTS.md`.
- A screen-referenced endpoint must map to a screen data-binding row in `SCR-<NNN>.md`.
- The same endpoint must agree across `openapi/openapi.yaml`, `API-CATALOG.md`, `DATA-MAP.md`, and contract tests.

### 12.3 Event Contract Rules

Events are required when asynchronous behaviour, integration, projections, domain notifications, or external subscriptions exist.

| Event | Producer | Consumer(s) | Topic / Channel | Payload Schema | Envelope | Delivery Semantics | DLQ Policy | CT Ref |
|---|---|---|---|---|---|---|---|---|

### 12.4 Canonical Event Envelope

```json
{
  "eventId": "uuid",
  "eventType": "<project>.<domain>.<entity>.<action>.v<N>",
  "occurredAt": "ISO-8601",
  "producer": "<module-or-service>",
  "tenantId": "<tenant-id-or-null>",
  "correlationId": "<correlation-id>",
  "causationId": "<causation-id-or-null>",
  "payload": {}
}
```

### 12.5 Contract Acceptance Criteria

- [ ] Every API route has request and response schemas.
- [ ] Every event has producer and consumer.
- [ ] Every event has payload schema.
- [ ] Every screen endpoint reference is reconciled.
- [ ] Every contract has test coverage.
- [ ] Versioning policy is explicit.

---

## 13. UI Screen Contract Pack

### 13.1 Screen Contract Rule

No frontend screen, route, widget, button, menu item, bulk action, workflow action, export action, text link, export, or navigation path is build-ready unless it is listed in `docs/SCREEN-MAP.md`, has a screen contract where required, and every executable UI element is registered in `docs/UI-ACTION-MAP.md`. `SCREEN-MAP.md` is the master screen inventory; `UI-ACTION-MAP.md` is the master action/link inventory; `SCR-<NNN>.md` is the detailed contract for each material screen.

### 13.2 Screen Contract Template

```markdown
# SCR-<number>-<screen-name>.md

## 1. Screen Summary
| Field | Value |
|---|---|
| Screen ID | SCR-Replace |
| Screen Name | Replace |
| Route | Replace |
| Owning Module / MFE | Replace |
| Persona / Actor | Replace |
| Business Purpose | Replace |
| Verification Status | PASS / REQUIRES_RECONCILIATION / BLOCKED / N/A |
| SCREEN-MAP Row | Link / ID |

## 2. Data Sources
| Data Object | Source API / Event | Required Fields | Owner | Freshness |
|---|---|---|---|---|

## 3. User Actions
| Action | Trigger | API / Event | Permission | Audit Required | Error Cases |
|---|---|---|---|---:|---|

## 4. UI States
| State | Required Behaviour |
|---|---|
| Loading | Replace |
| Empty (true) | Replace |
| Empty (filtered) | Replace |
| Default | Replace |
| Warning | Replace |
| Error | Replace |
| Success | Replace |
| Permission denied | Replace |

## 5. API Reconciliation
| Referenced Endpoint | Exists in OpenAPI? | Request Schema Exists? | Response Schema Exists? | Status |
|---|---:|---:|---:|---|

## 6. Permissions
| Action | Role / Permission | ABAC Scope | SoD Check | Audit Event |
|---|---|---|---|---|

## 7. Data Binding Map
| UI Element | Data Object | API Endpoint | Entity | Field(s) | Permission | Empty/Error Behaviour |
|---|---|---|---|---|---|---|

## 8. Acceptance Criteria
- [ ] Screen appears in `SCREEN-MAP.md` with route, owning MFE/module, status, and contract link.
- [ ] Every action maps to a real API or event.
- [ ] Every endpoint exists in openapi/openapi.yaml.
- [ ] Every permission-sensitive action maps to RBAC/ABAC rules.
- [ ] Every UI element with data maps to an API endpoint and entity.
- [ ] All eight UI states are defined.
- [ ] No button, link, widget, table, card, chart, or export action is undocumented.
```

### 13.3 Screen Verification Status

| Status | Meaning |
|---|---|
| `PASS` | Screen contract fully reconciled with API, permissions, and UI states. |
| `REQUIRES_RECONCILIATION` | Screen references endpoints or data not yet proven in contracts. |
| `BLOCKED` | Required business or security fact is missing. |
| `N/A` | Screen is not in scope with rationale. |

**Note on the eight UI states:** The UI States table in §13.2 requires eight states: Loading, Empty (true), Empty (filtered), Default, Warning, Error, Success, Permission denied. A screen contract is not PASS if any of these eight states is undocumented. Empty (true) means no data exists at all; Empty (filtered) means data exists but active filters produce no results — these are distinct UX cases.

### 13.4 Screen-to-API Reconciliation Workflow

When a screen has `REQUIRES_RECONCILIATION` status, follow this procedure:

1. **List every endpoint referenced** in the screen's API Reconciliation table (§13.2 section 5).
2. **Check each endpoint** against `openapi/openapi.yaml`. For each, record: exists (Y/N), request schema exists (Y/N), response schema exists (Y/N).
3. **For each missing endpoint or schema:** add an entry to `INPUTS-NEEDED.md` (INP-NNN) or add the contract to OpenAPI.
4. **Update the status column** in the API Reconciliation table for each row.
5. **Update the Verification Status** at the top of the screen contract: only set to `PASS` when all referenced endpoints are confirmed in OpenAPI with complete schemas.
6. **Update the Data Binding Map** so each UI element references an endpoint, entity, required fields, permission, and empty/error behaviour.
7. **Update `DATA-MAP.md`** so the screen appears in the Screen-to-Data Map.

**Convergence checkpoint (CI gate):** Implement a CI test that counts the ratio of documented OpenAPI paths that have a matching route in the implementation. Set a minimum threshold (baseline on first run; raise the threshold as sprints progress). This prevents screen contract debt from accumulating silently.

**Dead-action sweep:** Implement a CI test that verifies zero unhandled interactive elements (buttons, form submissions) in frontend source files. Known exceptions must be explicitly allowlisted in the test configuration.

---

## 14. Security, Privacy, Compliance, and Audit Pack

### 14.1 Required File

- `docs/SECURITY.md`

### 14.2 Security Template

```markdown
# SECURITY.md

## 1. Security Scope
| Component / Module | Internet-Facing | Auth Required | Sensitive Data | Compliance Scope |
|---|---:|---:|---:|---|

## 2. Authentication Model
- User authentication:
- Service authentication:
- Admin authentication:
- MFA:
- Session/token expiry:
- Break-glass:

## 3. Authorization Model
| Role / Permission | Description | Tenant Scope | Sensitive Actions |
|---|---|---|---|

## 4. Route / Action Authorization
| Route / Action | Allowed Roles | ABAC Rule | SoD Rule | Approval Required | Audit Required |
|---|---|---|---|---:|---:|

## 5. Tenant Isolation
| Layer | Control | Evidence |
|---|---|---|
| API | Replace | Replace |
| Database | Replace | Replace |
| Cache | Replace | Replace |
| Events | Replace | Replace |
| Logs | Replace | Replace |

## 6. Threat Model (STRIDE)
| Threat ID | Scenario | Asset | Attack Surface | Likelihood | Impact | Controls | Residual Risk |
|---|---|---|---|---|---|---|---|

## 7. Data Protection
| Data Category | Classification | Encryption | Retention | Masking | Export Allowed |
|---|---|---|---|---|---|

## 8. Audit Logging
| Action | Actor | Target | Outcome | Required Fields | Retention |
|---|---|---|---|---|---|

## 9. Compliance Mapping
| Control / Obligation | Applicability | Implementation Evidence | Owner |
|---|---|---|---|
```

### 14.3 Security Acceptance Criteria

- [ ] Every sensitive action has authorization.
- [ ] Every privileged action is audited.
- [ ] Tenant isolation is defined across API, DB, cache, events, and logs.
- [ ] Threat model covers critical surfaces.
- [ ] Compliance obligations are mapped or marked N/A with rationale.

---

## 15. Reliability, Eventing, and Operations Pack

### 15.1 Required Files

- `docs/SLO.md`
- `docs/RUNBOOKS.md`
- `docs/INVARIANTS.md` (see §15.5 below)

### 15.2 `SLO.md` Template

```markdown
# SLO.md

## 1. Purpose
Define production reliability targets, measurement windows, alert thresholds, and escalation paths.

## 2. Component Scope
| Component / Module / Service | User-Facing | Criticality | Owner |
|---|---:|---|---|

## 3. Availability Targets
| Component | Target Availability | Measurement Window | Exclusion Rules | Owner |
|---|---:|---|---|---|

## 4. Latency Targets
| Route / Operation Class | P95 Target | P99 Target | Measurement Window | Owner |
|---|---:|---:|---|---|

## 5. Error Rate Budget
| Component | Error Budget | Alert Threshold | Escalation |
|---|---:|---:|---|

## 6. Queue / Event / DLQ Targets
| Queue / Topic / Event Class | Consumer Lag Target | DLQ Alert Threshold | Replay SLA | Owner |
|---|---:|---:|---:|---|

## 7. Job Completion Targets
| Job | Frequency | Completion SLA | Failure Alert | Owner |
|---|---:|---:|---|---|

## 8. Alert Routing
| Alert | Severity | Owner | Escalation | Runbook |
|---|---|---|---|---|

## 9. Acceptance Criteria
- [ ] Every production component has an owner.
- [ ] Every critical user-facing route has latency and error targets.
- [ ] Every queue/event pipeline has lag and DLQ thresholds.
- [ ] Every alert has an escalation path.
- [ ] Every SLO links to a runbook.
```

### 15.3 `RUNBOOKS.md` Required Playbooks

| Playbook ID | Playbook | Required When |
|---|---|---|
| PB-001 | Deployment and rollback | Always before production |
| PB-002 | Readiness failure diagnostics | Always before production |
| PB-003 | Database migration rollback | Any persistent datastore |
| PB-004 | Secret/certificate rotation | Any secrets/TLS |
| PB-005 | Frontend/MFE rollback | Shell/MFE/CDN deployment |
| PB-006 | DLQ recovery | Any queue/event/DLQ |
| PB-007 | High-blast-radius configuration failure | Feature flags, settings cascade, entitlement, tenant config |
| PB-008 | Incident and post-mortem | Always before production |
| PB-009 | Tenant/user isolation failure | Any multi-tenant system |
| PB-010 | System invariant violation | Any system with INVARIANTS.md |

### 15.4 DLQ Recovery Template

```markdown
## PB-006 — DLQ Recovery

### Trigger
- DLQ count exceeds threshold:
- Consumer lag exceeds threshold:
- Critical event failed:

### Impact
| Event / Topic | Business Impact | Compliance Impact | Owner |
|---|---|---|---|

### Diagnosis Steps
1. Identify failed event type.
2. Identify tenant/customer scope.
3. Identify error category.
4. Verify producer and consumer versions.
5. Check schema compatibility.
6. Check idempotency state.

### Recovery Options
| Option | When Used | Approval Required | Risk |
|---|---|---:|---|
| Replay | Replace | Yes / No | Replace |
| Manual remediation | Replace | Yes / No | Replace |
| Discard | Replace | Yes | Replace |

### Evidence
- incident ticket:
- replay command:
- affected records:
- post-recovery validation:
```

### 15.5 `INVARIANTS.md` Standard

System invariants are non-negotiable data and behaviour rules that, if violated, cause data corruption, compliance failure, or security breach. They must be documented, communicated to every developer and AI agent, and enforced in code.

```markdown
# INVARIANTS.md

## Purpose
These rules must never be broken by any agent, developer, migration, or background job.
Before touching a module, read the invariants that apply to its entities.

## Invariants
| INV-NNN | What it means | What breaks if violated |
|---|---|---|
| INV-001 | Every query must be scoped to a tenant. | Cross-tenant data leakage. |
| INV-NNN | Audit log rows are append-only. Never deleted or truncated. | Compliance and forensic integrity. |
| INV-NNN | <Entity> immutable fields list | Specify which fields. | Data integrity breach. |
```

Rules:
- Invariant violations are not a self-resolve situation — STOP immediately.
- Add INV-NNN invariants when any entity has fields that must be immutable after creation, rows that must never be deleted, or states that can only be transitioned one way.
- AI agents must read INVARIANTS.md before touching any module.

### 15.6 SaaS Core Invariants

Add these invariants to `docs/INVARIANTS.md` when the related capability exists:

| INV-NNN | What it means | What breaks if violated |
|---|---|---|
| INV-B01 | Feature entitlements must only be resolved by calling `billingModule.hasFeature()`. No code outside billing may read `billing_entitlements` or `billing_plans` directly. | Plan enforcement bypassed; customers access unpaid features. |
| INV-B02 | `billing_usage_events` rows are append-only. No update or delete after insert. | Usage records falsified; billing calculations corrupted. |
| INV-B03 | A tenant must have exactly one active subscription at any moment. | Double-billing; undefined entitlement calculation. |
| INV-F01 | Feature flag resolution must only be performed by calling `flagsModule.isEnabled()`. | Kill switch ineffective; stale override behavior. |
| INV-F02 | A kill-switched flag must take effect within one request cycle. No stale `enabled=true` may be served after disable. | Broken feature cannot be stopped during incident. |
| INV-N01 | All notification sends must go through `notificationModule.send()`. | Provider isolation, suppression, and audit trail bypassed. |
| INV-N02 | `notif_log` rows are append-only. Status updates are represented by new rows/events, not destructive mutation. | Delivery audit trail corrupted. |
| INV-O01 | Every production log event must include `traceId`, `tenantId` or `null`, `event`, and `level`. | Incident diagnosis and cross-tenant correlation fail. |


---

## 16. Runtime, Deployment, and Infrastructure Pack

### 16.1 Required File

- `docs/INFRA.md`

### 16.2 Runtime Contract

For every deployable component:

| Component | Port | Env Vars | Secrets | Health Endpoint | Readiness Endpoint | Metrics Endpoint | Version |
|---|---|---|---|---|---|---|---|

### 16.3 Version Authority and Drift Control

Exactly one file is the declared authority for each runtime or dependency version. All other files must match it. Discrepancies are recorded as `FIX-NNN` entries.

| Runtime / Dependency | Version | Authority File | Verification Command | Discrepancy |
|---|---|---|---|---|
| Replace | Replace | Replace | Replace | FIX-NNN [P0] or none |

**Drift Detection Procedure:**
1. Identify all files that declare the same runtime or dependency version (e.g. `CLAUDE.md`, `ONBOARDING.md`, `Dockerfile`, `package.json`, CI workflow, `INFRA.md`).
2. Confirm all values match. If any differ, record as `FIX-NNN [P0|P1|P2]` in `INPUTS-NEEDED.md`.
3. Severity: P0 = blocks production deployment; P1 = blocks next sprint start; P2 = advisory.
4. Designate one file as the authority (rank by: pinned package file > Dockerfile > CI config > documentation).
5. Update all other files to match the authority file.
6. Close the FIX-NNN entry in `INPUTS-NEEDED.md` once all files are consistent.

**FIX-NNN Entry Template:**
```markdown
## FIX-NNN [P0|P1|P2] — <Runtime/Dependency> Version Discrepancy
- Conflicting files: [list each file and the version it declares]
- Authority file: [which file wins]
- Correct version: [value]
- Fix required by: [sprint/date]
- Owner: [who]
- Status: OPEN / RESOLVED
```

No version discrepancy between documentation, CI, Dockerfiles, lockfiles, and runtime manifests is acceptable at production deployment.

### 16.4 Deployment and Rollback

| Component | Deployment Unit | Rollout Strategy | Rollback Trigger | Rollback Procedure | Owner |
|---|---|---|---|---|---|

### 16.5 Infrastructure Acceptance Criteria

- [ ] All images are pinned.
- [ ] No `latest` tags.
- [ ] Health/readiness endpoints exist.
- [ ] Secrets are not stored in code or frontend bundles.
- [ ] Rollback is documented.
- [ ] Runtime versions are consistent across all authority files.
- [ ] All FIX-NNN discrepancies are resolved before production deployment.

---

## 17. CI/CD, Local Dev, and TypeScript Pack

### 17.1 Quality Gates

Minimum gates:

1. lint
2. type check
3. unit tests
4. integration tests
5. contract tests
6. build
7. security scan
8. OpenAPI drift check
9. event schema validation
10. migration validation
11. bundle/image size checks where applicable
12. smoke tests
13. entitlement enforcement scan — no direct reads of billing plans/entitlements outside billing
14. flag resolution enforcement scan — no direct reads of flag tables outside flags
15. structured log lint — required log fields present in production paths
16. metric name convention check — all metrics registered and naming-compliant
17. notification provider isolation scan — no provider SDK imports outside notifications
18. dead notification template check — all referenced templates/types exist in NOTIFICATION-ARCH.md
19. Mermaid diagram validation — all Mermaid ERD, flowchart, sequence, state, deployment, and integration diagrams compile
20. ERD coverage gate — every persistent entity in DATA-MODEL/SHARED-DATA appears in ERD.md
21. API-to-data coverage gate — every OpenAPI endpoint appears in DATA-MAP.md API-to-Entity matrix
22. Screen-to-data coverage gate — every screen data source maps to API endpoint and entity
23. Event lineage coverage gate — every event maps to producer entity, payload schema, consumer, and projection/update
24. Orphan artifact scan — no orphan endpoint, entity, screen, event, job, permission, or route exists without traceability
25. Screen map coverage gate — every frontend route, shell route, MFE route, admin/settings route, modal, wizard, dashboard, report, and navigation target appears in SCREEN-MAP.md
26. Screen contract index gate — every material SCREEN-MAP row links to an SCR contract, and every SCR contract appears in SCREEN-MAP.md
27. UI action inventory gate — every button, menu item, command, form submit, export, bulk action, workflow action, and clickable text appears in the screen contract or UI-ACTION-MAP.md
28. Route/capability/permission parity gate — route visibility and actions match SECURITY.md, BILLING-ENTITLEMENT.md, FEATURE-FLAGS.md, and MFE-MAP.md
29. Auth metadata coverage gate — every route explicitly declares `authRequired: true|false`; protected routes declare permission/policy/tenant scope; public routes declare public reason
30. Permission registry parity gate — every permission/policy used in code, OpenAPI, API-CATALOG, SCREEN-MAP, SCR contracts, UI-ACTION-MAP, AUTHZ-MATRIX, and SECURITY.md exists in PERMISSION-REGISTRY.md and is reconciled to AUTHZ-MATRIX.md
31. 401/403 endpoint test gate — every protected endpoint has no-token, invalid-token, missing-permission, cross-tenant, and authorized-path tests
32. UI action executability gate — every enabled UI action has action ID, handler, API/event/route/local behaviour, success state, error state, and Playwright evidence
33. Dead link gate — no `href="#"`, empty href, fake clickable text, unresolved internal route, unsafe external link, or clickable disabled future feature exists
34. Shadow/ghost API gate — no implemented-undocumented routes and no documented-unimplemented routes exist across OpenAPI, API-CATALOG, router source, AUTHZ-MATRIX, and API-ROUTE-RECONCILIATION
35. Traceability spine coverage gate — every in-scope requirement, AC, flow, rule, API, event, entity, screen, permission, UI action, job, test, and evidence row appears in TRACEABILITY-SPINE.md
36. Orphan artifact gate — no endpoint, entity, event, screen, route, permission, job, test, UI action, MFE route, or evidence item exists without an upstream requirement/AC/DEC and downstream validation
37. Drift resolution gate — all conflicts between OpenAPI, API-CATALOG, AUTHZ-MATRIX, DATA-MAP, SCREEN-MAP, UI-ACTION-MAP, implementation, tests, and evidence are resolved or explicitly blocked
38. Evidence linkage gate — no build item may be marked done unless it maps to an EVD-NNN entry with command/test/proof reference
39. Permission registry coverage gate — every permission used in code/docs/tests/metadata exists in PERMISSION-REGISTRY.md
40. RBAC matrix parity gate — every permission is assigned to at least one valid role or explicitly marked system-only/reserved with rationale
41. API/AuthZ parity gate — every protected API route maps to exactly one primary permission/policy, ABAC rule, negative tests, and evidence
42. UI/AuthZ parity gate — every permission-sensitive UI action maps to the same permission/policy as its backend API/action
43. Privileged action gate — every high-risk permission has MFA, SoD, audit, approval/step-up rules, negative tests, and evidence
44. No hardcoded role check gate — no direct role-string checks in business logic, route handlers, or frontend action-visibility logic
45. Tenant table classification gate — every table is classified as tenant-scoped, tenant-partitioned, global-reference, system, audit, integration, or approved exception
46. RLS policy coverage gate — every tenant-scoped table has RLS enabled, CRUD policies, WITH CHECK where applicable, and registry evidence
47. FORCE RLS / bypass role gate — runtime roles have no BYPASSRLS, FORCE RLS is assessed per table, and owner/break-glass bypass is controlled
48. Tenant context propagation gate — every request, job, event consumer, report, export, and admin path sets tenant context safely and transaction-locally
49. Cross-tenant negative test gate — real database tests prove Tenant A cannot read/write/insert/update/delete Tenant B data
50. Non-DB isolation gate — cache, search, file/blob storage, event bus, logs, analytics, reports, exports, and backups enforce tenant isolation or documented equivalent controls
51. Tenant isolation evidence gate — RLS introspection, DB role checks, tenant-context tests, cross-tenant negative tests, and non-DB isolation tests are recorded in evidence
52. Settings screen coverage gate — every configuration/settings/admin/operator route appears in SETTINGS-SCREEN-MAP.md, SCREEN-MAP.md, MFE-MAP.md, and the relevant SCR contract
53. Configuration control matrix gate — every configurable setting key maps to owner, risk tier, API, permission, approval model, SoD rule, audit event, rollback rule, test, and evidence
54. Segregated settings approval gate — T2/T3/T4 changes enforce maker-checker, no self-approval, step-up/MFA where required, and emergency-change evidence
55. Settings API/AuthZ/RLS parity gate — every settings API has auth metadata, registered permission, tenant context, RLS/tenant-scope controls, 401/403/cross-tenant tests, and audit tests
56. Settings UI executability gate — every settings button/link/toggle/save/test/rotate/disable action has action ID, handler, API/event mapping, permission, success/error states, and Playwright proof
57. Settings audit and rollback gate — every settings mutation writes append-only audit/history, supports rollback or documented non-reversible rationale, and appears in SETTINGS-AUDIT-EVIDENCE.md
58. Operator-plane segregation gate — platform/operator settings are route-, permission-, identity-, data-, tenant-context-, and audit-segregated from tenant-admin settings
59. Integrated RBAC/RLS spine coverage gate — every protected API route, permission-sensitive UI action, privileged setting, service account, job, report, export, and tenant-scoped store appears in RBAC-RLS-CONTROL-SPINE.md
60. API/UI permission parity gate — frontend actions use the same permission/policy as backend APIs unless DEC-approved divergence exists
61. Tenant context + RLS enforcement gate — tenant context, DB role, RLS policies, FORCE RLS assessment, and pool-leakage controls pass together
62. Cross-tenant negative test gate — real DB and equivalent non-DB tests prove tenant isolation across read/write/list/report/job/search/export paths
63. Privileged settings + tenant isolation control gate — high-risk access/tenant/settings controls enforce maker-checker, SoD, step-up, audit, rollback, and evidence
64. Integrated evidence linkage gate — every ATC row links to current evidence, and no P0/P1 RBAC/RLS orphan or drift remains
65. Manifest completeness gate — starter-pack-manifest.yaml lists all required documents, templates, tools, gate IDs, validators, architecture modes, and example coverage
66. Gate catalog consistency gate — §17.1, VALIDATION.md, starter-pack-manifest.yaml, CI workflow, and validator registry agree on gate IDs, names, order, and required status
67. Required document presence gate — every required artifact declared by condition in starter-pack-manifest.yaml exists, or the condition is explicitly N/A with rationale
68. Internal reference integrity gate — all document references, section references, IDs, template paths, validator paths, and evidence references resolve
69. Dependency profile compatibility gate — starter-profile.yaml, STACK-MATRIX.md, DEPENDENCY-PROFILE.md, lockfiles, Dockerfiles, and CI runtime versions are compatible
70. Validator coverage gate — every mandatory gate has an executable validator or approved manual-evidence exception with owner and expiry
71. Template instantiation gate — templates/ can generate the expected project tree without missing variables, unresolved placeholders, or broken references
72. Minimal SaaS example build gate — examples/minimal-saas builds and passes core tests proving authz, RLS, UI action, traceability, and evidence flow
73. Change-impact coverage gate — every change type in CHANGE-IMPACT-MATRIX.md maps to required document/test/evidence updates and PR checks
74. Engineering readiness score gate — ENGINEERING-READINESS-SCORE.md reaches the required threshold and links current validator, CI, dependency, template, and example evidence

### 17.2 TypeScript Rules

- `strict: true`
- no explicit `any`
- no `@ts-ignore`
- no `@ts-expect-error` except approved test-only cases
- no `@ts-nocheck`
- no double assertion `as unknown as X`
- no non-null assertion outside tests
- all external input validated
- no unsafe assignment/call/member access from unknown values
- schema validation at all input boundaries

### 17.3 CI Evidence

| Gate | Command | Required Result | Evidence Location |
|---|---|---|---|
| Type Check | `<typecheck-cmd>` | 0 errors | EVIDENCE.md |
| Lint | `<lint-cmd>` | 0 errors | EVIDENCE.md |
| Test | `<test-cmd>` | Pass | EVIDENCE.md |
| Build | `<build-cmd>` | Pass | EVIDENCE.md |
| Schema Drift | `<schema-drift-cmd>` | Pass | EVIDENCE.md |

---

## 18. Requirements Traceability Pack

### 18.1 Required File

- `docs/RTM.md`

### 18.2 Traceability Chain

Every implementation-critical item should trace through this chain:

```text
Business Objective
→ Product Requirement
→ Module / Service
→ Workflow
→ State Machine
→ Entity
→ API / Event
→ UI Screen
→ Permission
→ Audit Event
→ Acceptance Criteria
→ Test Case
→ Evidence
```

### 18.3 RTM Template

```markdown
# RTM.md — Requirements Traceability Matrix

## 1. Purpose
Provide traceability from business objective to implementation evidence.

## 2. Traceability Matrix
| Business Objective | REQ ID | Module / Service | Flow ID | Entity | API / Event | Screen | Permission | AC ID | TC ID | Evidence Ref |
|---|---|---|---|---|---|---|---|---|---|---|

## 3. Broken Traceability Register
| Gap ID | Missing Link | Impact | Owner | Target Fix Date |
|---|---|---|---|---|

## 4. Acceptance Criteria
- [ ] Every requirement maps to at least one module/service.
- [ ] Every requirement maps to a flow, API, event, screen, or rule.
- [ ] Every AC maps to at least one test case.
- [ ] Every test case maps to evidence.
- [ ] No critical requirement is left without implementation evidence.
```

---

## 19. Testing, Release, and Done Gates Pack

### 19.1 Required File

- `docs/TESTING-STRATEGY.md`

### 19.2 Test Strategy Matrix

| Test Type | Purpose | Required For | Evidence |
|---|---|---|---|
| Unit | Pure rules and small logic | All modules/services | Test output |
| Integration | DB, HTTP, queues, auth middleware | All components with dependencies | Test output |
| Contract | API/event/UI contracts | All contracts | Contract test report |
| E2E | Critical user flows | User-facing systems | E2E report |
| Security | Auth, tenant breakout, abuse cases | Enterprise/multi-tenant systems | Security test report |
| Performance | Latency, load, consumer lag | Production systems | Performance report |
| Chaos / Resilience | Dependency failure | Critical systems | Chaos report |
| Smoke | Deploy sanity | Every release | Smoke output |

### 19.3 Done Gate

A feature is not done unless:

- [ ] Product scope respected.
- [ ] Requirement mapped to AC.
- [ ] Flow/state behaviour documented.
- [ ] Data ownership documented.
- [ ] API/event/UI contracts aligned.
- [ ] Auth and authorization implemented.
- [ ] Audit logging implemented where required.
- [ ] Tests added and passing.
- [ ] Evidence recorded.
- [ ] SLO/runbook impact considered.
- [ ] No unresolved critical input exists.
- [ ] No contract drift exists.

### 19.4 Per-Task-Type Definition of Done Checklists

Use the checklist below that matches the task type. All items must be checked before marking the task done in the session state file (BOT-STATE).

#### Universal Build Item DoD
```text
[ ] Stable ID assigned.
[ ] Named owner assigned.
[ ] Canonical source-of-truth document identified.
[ ] TRACEABILITY-SPINE.md row exists.
[ ] Upstream requirement, AC, DEC, flow, or rule mapped.
[ ] Downstream data/API/event/job/screen/permission/test impacts mapped where applicable.
[ ] Adjacent registry reconciliation completed: API-CATALOG, AUTHZ-MATRIX, DATA-MAP, SCREEN-MAP, UI-ACTION-MAP, SHARED-EVENTS, ERD as applicable.
[ ] No unresolved ORPHAN or DRIFT item remains for this build item.
[ ] Evidence row exists in EVIDENCE.md after implementation.
[ ] Relevant gates, including gates 35–38, pass.
```

#### Engineering Hardening DoD
```text
[ ] starter-pack-manifest.yaml updated if any required artifact, template, validator, gate, or condition changed.
[ ] starter-profile.yaml / STACK-MATRIX.md / DEPENDENCY-PROFILE.md updated if runtime, framework, package, DB, CI, or deployment assumption changed.
[ ] Validator exists or approved manual-evidence exception recorded for any new mandatory gate.
[ ] templates/ updated if the integrated document adds or changes a required document template.
[ ] examples/minimal-saas/ updated or explicitly unaffected if the change affects generated project behaviour.
[ ] CHANGE-IMPACT-MATRIX.md updated for any new artifact type or change type.
[ ] ENGINEERING-READINESS-SCORE.md recalculated before GO / build-ready signoff.
[ ] Gates 65–74 pass or are explicitly BLOCKED with owner, reason, and next action.
```


#### New Module Scaffold
```
[ ] Module folder created: src/modules/<name>/
[ ] index.ts created — public interface only (types and module init)
[ ] <name>.routes.ts, .controller.ts, .service.ts, .repository.ts created
[ ] <name>.schema.ts created — table definitions with module prefix
[ ] <name>.zod.ts created — Zod/validation schemas mirroring openapi.yaml
[ ] <name>.state-machine.ts created if module owns stateful entities
[ ] Module registered in src/modules/index.ts (or app bootstrap)
[ ] Module tables added to schema aggregator
[ ] Initial migration generated
[ ] Module routes added to openapi/openapi.yaml
[ ] Health/readiness endpoints unaffected (no regressions)
[ ] Module registered in BLUEPRINT.md
[ ] AC references satisfied
[ ] Tier 1 + G-SCHEMA + G-MIGRATION + G-BOUNDARY + G-SECURITY + G-AC pass
```

#### New API Endpoint
```
[ ] Route registered with explicit auth declaration (framework auth hook)
[ ] Validation schema matches openapi.yaml exactly
[ ] Idempotency-Key header required and tested for non-idempotent write operations
[ ] Controller: happy path, validation error, not-found, server error
[ ] Service: business logic only — no framework types, no DB queries
[ ] Repository: data access only — no business logic
[ ] State transition validated before any status field mutation
[ ] Unit tests: happy path + all error paths + state transitions
[ ] Integration test: end-to-end with real data store
[ ] All error codes match openapi.yaml exactly
[ ] Endpoint added to openapi.yaml
[ ] Audit log written if endpoint requires audit (check security spec)
[ ] Traceability comment present: // Implements: AC-NNN, Flow: F-NNN, TC: TC-NNN
[ ] AC references satisfied
[ ] Tier 1 + G-SCHEMA + G-INTEGRATION + G-BOUNDARY + G-AUDIT + G-AC pass
```

#### Event / Message Bus Producer
```
[ ] Event published via outbox in same transaction as business write
[ ] Event schema validated before write
[ ] Idempotency key populated (entity ID or correlation ID)
[ ] Event type and version match SHARED-EVENTS.md
[ ] Topic registered in SHARED-EVENTS.md
[ ] Unit test: successful outbox write; transaction rollback leaves no orphan event
[ ] Tier 1 + G-KAFKA (or G-EVENTS) + G-AC pass
```

#### Event / Message Bus Consumer
```
[ ] Schema validation before processing — schema failure → DLQ immediately
[ ] DLQ on: schema failure, non-retryable error
[ ] Retryable errors re-thrown (broker retries)
[ ] Idempotency check by eventId before any side effect
[ ] Unit test: valid message, schema failure → DLQ, duplicate → skip, retryable → re-throw
[ ] Tier 1 + G-KAFKA (or G-EVENTS) + G-AC pass
```

#### Schema / Migration Change
```
[ ] Migration generated via ORM tooling (never hand-edited)
[ ] Dry-run produces exactly expected diff
[ ] Down migration correct and tested
[ ] TypeScript types regenerated, all imports updated
[ ] PII fields annotated in schema comment
[ ] Entity updated in module spec
[ ] Module table prefix maintained
[ ] Tier 1 + G-MIGRATION + G-COMPLIANCE + G-AC pass
```

#### State Machine Implementation
```
[ ] All states from blueprint/spec implemented in state-machine file
[ ] All transitions with guards implemented
[ ] assertValidTransition called before every status mutation
[ ] InvalidStateTransitionError thrown on illegal transition
[ ] Audit log entry on state change where required
[ ] Unit test: every valid transition, every invalid transition, every guard
[ ] Tier 1 + G-STATE + G-AC pass
```

#### Security Feature
```
[ ] Auth mechanism matches security spec exactly
[ ] All roles and scopes declared on route
[ ] Token validation implemented correctly
[ ] Audit log for all security-relevant actions
[ ] STRIDE mitigations applied
[ ] Zero high/critical findings from security scan
[ ] Tenant isolation verified: auth context scopes all data queries
[ ] Tier 1 + G-SECURITY + G-AUDIT + G-AC pass
```

#### Module Boundary Change
```
[ ] Importing module uses only the target module's index.ts
[ ] No internal file paths imported
[ ] If new data type is needed across modules, added to target module's index.ts
[ ] G-BOUNDARY gate explicitly checked and passes
[ ] If tight coupling is unavoidable, ADR written explaining why
[ ] Tier 1 + G-BOUNDARY + G-AC pass
```

#### MFE Screen / Component
```
[ ] Screen contract SCR-NNN exists and is approved
[ ] Capability/feature flag gate implemented — no hardcoded plan or module logic in shell
[ ] All eight visual states handled: loading, empty (true), empty (filtered), default, warning, error, success, permission-denied
[ ] WCAG 2.2 AA satisfied
[ ] data-testid attributes on all interactive elements
[ ] Unit test: render, interactions, each visual state
[ ] Accessibility test passes
[ ] AC references satisfied
[ ] Tier 1 + G-A11Y + G-AC pass
```

#### Deployment
```
[ ] Blueprint gate ≥ threshold for production (see §31)
[ ] Single Dockerfile builds cleanly (modular monolith = one image)
[ ] Kubernetes/deployment manifests validated (dry-run)
[ ] All secrets sourced from secrets manager — no plaintext in manifests
[ ] API gateway config updated if new API paths added
[ ] Feature flags set correctly for target environment
[ ] Rollback procedure documented and reviewed by on-call
[ ] Monitoring dashboards open with baselines noted pre-deploy
[ ] Post-deploy: health and readiness endpoints GREEN for 15 minutes
[ ] Tier 1 + G-NFR + G-AC pass
```

#### Bug Fix
```
[ ] Root cause documented in code comment
[ ] Regression test added (fails without fix, passes with it)
[ ] Fix is minimal — zero unrelated changes
[ ] All pre-existing tests pass
[ ] INVARIANTS.md consulted if entity state or immutable fields involved
[ ] AC references satisfied
[ ] Tier 1 + G-AC pass
```

#### Billing Feature
```
[ ] Feature entitlement defined in docs/BILLING-ENTITLEMENT.md before code is written
[ ] Feature key added to plan entitlement matrix in docs/BILLING-PLAN.md
[ ] hasFeature() guard wraps every access path — zero inline plan checks
[ ] Usage metering event emitted if feature is metered
[ ] Entitlement enforcement scan (gate 13) passes
[ ] Unit tests cover qualifying plan, non-qualifying plan, past-due, cancelled, and expired subscription behavior
[ ] Upgrade/downgrade flow tested, including immediate revocation where policy requires it
[ ] Audit log written for subscription state changes and manual entitlement grants
[ ] INV-B01, INV-B02, and INV-B03 checked
[ ] Tier 1 + G-SCHEMA + G-SECURITY + G-AUDIT + G-AC pass
```

#### Feature Flag Change
```
[ ] Flag entry added or updated in docs/FEATURE-FLAGS.md before code is written
[ ] Flag key follows §49.3 naming convention
[ ] isEnabled() guard wraps every flag-dependent path — zero hardcoded flag values
[ ] Per-tenant override behavior documented
[ ] Kill switch verified: DISABLED takes effect within one request cycle
[ ] Flag resolution enforcement scan (gate 14) passes
[ ] Unit tests cover global enable, global disable, tenant override, and archived flag behavior
[ ] If flag gates a plan feature, service evaluates both hasFeature() and isEnabled(); neither module calls the other
[ ] INV-F01 and INV-F02 checked
[ ] Tier 1 + G-AC pass
```

#### Observability Instrumentation
```
[ ] Structured log fields match §50.3 mandatory field list
[ ] Trace context propagated across HTTP, event, and job boundaries
[ ] Metric names follow §50.3 naming convention and are registered in OBSERVABILITY.md
[ ] High-cardinality labels, including tenantId, are approved before use
[ ] New alert rules reference RUNBOOKS.md playbooks
[ ] Structured log lint (gate 15) and metric convention check (gate 16) pass
[ ] Unit tests verify required log fields for changed log call sites
[ ] No prohibited PII appears in logs or metric labels
[ ] INV-O01 checked
[ ] Tier 1 + G-AC pass
```

#### Notification Template / Notification Flow
```
[ ] Notification type registered in docs/NOTIFICATION-ARCH.md before template or trigger code is written
[ ] Trigger mapped to API action, domain event, or job
[ ] Provider abstraction used — zero direct provider SDK calls outside notifications
[ ] Suppression, deduplication, consent, unsubscribe, and audit requirements checked
[ ] notif_log row written for every send attempt, including suppressed sends
[ ] Notification provider isolation scan (gate 17) and dead notification template check (gate 18) pass
[ ] Unit tests cover send success, provider failure, duplicate suppression, and recipient suppression
[ ] Integration test covers provider webhook for bounce/unsubscribe when applicable
[ ] INV-N01 and INV-N02 checked
[ ] Tier 1 + G-AUDIT + G-AC pass
```


#### Data Flow / Data Map / ERD Update
```
[ ] DATA-FLOW.md updated for every new or changed cross-boundary flow
[ ] DATA-MAP.md updated for every new or changed entity, endpoint, event, screen, report, job, or integration
[ ] ERD.md updated for every persistent entity or relationship change
[ ] DIAGRAMS.md records diagram type, owner, source file, validation status, and last validation date
[ ] Mermaid diagram validation (gate 19) passes
[ ] ERD coverage gate (gate 20) passes
[ ] API-to-data coverage gate (gate 21) passes
[ ] Event lineage coverage gate (gate 23) passes where events are involved
[ ] Orphan artifact scan (gate 24) passes
[ ] Tier 1 + G-SCHEMA + G-AC pass
```

#### API Endpoint Implementation
```
[ ] Endpoint exists in openapi/openapi.yaml before code is written
[ ] Endpoint exists in API-CATALOG.md with owner, permission, errors, rate limit, and idempotency decision
[ ] Endpoint appears in DATA-MAP.md API-to-Entity Data Effects matrix
[ ] Reads, writes, emitted events, audit event, and contract test are declared
[ ] If used by UI, every screen Data Binding Map references this endpoint
[ ] If endpoint mutates state, state transition and audit behaviour are explicit
[ ] API-to-data coverage gate (gate 21) passes
[ ] Contract test proves request/response and error schemas
[ ] Tier 1 + G-SECURITY + G-AUDIT + G-AC pass
```

#### Screen / Widget / Dashboard Change
```
[ ] SCREEN-MAP.md row exists before UI code is written
[ ] Screen contract exists before UI code is written
[ ] Data Binding Map lists every table, card, chart, widget, button, export, and bulk action
[ ] Every UI element maps to a real API endpoint and entity
[ ] Empty, filtered-empty, loading, success, warning, error, and permission-denied states are defined
[ ] Screen appears in DATA-MAP.md Screen-to-Data Map
[ ] Screen appears in SCR-RECONCILIATION-REPORT.md with PASS or justified BLOCKED status
[ ] Screen-to-data coverage gate (gate 22) passes
[ ] Screen map coverage gate (gate 25) passes
[ ] Screen contract index gate (gate 26) passes
[ ] UI action inventory gate (gate 27) passes
[ ] Route/capability/permission parity gate (gate 28) passes
[ ] Dead-action sweep passes
[ ] Tier 1 + G-AC pass
```


#### Authenticated API / Authorization Change
```
[ ] Endpoint exists in openapi/openapi.yaml before code is written
[ ] Endpoint exists in API-CATALOG.md and AUTHZ-MATRIX.md
[ ] Route implementation declares authRequired true or false explicitly
[ ] Protected endpoint declares permission, ABAC rule, tenant scope, SoD rule where applicable, and audit requirement
[ ] Public endpoint is registered with public reason and abuse/rate-limit controls
[ ] Permission appears in SECURITY.md role/permission registry
[ ] 401 no-token test exists
[ ] 401 invalid-token test exists
[ ] 403 missing-permission test exists
[ ] Cross-tenant test exists with expected 403 or 404 policy
[ ] Positive authorized test exists
[ ] Audit-log test exists if audit=true
[ ] Auth metadata coverage gate (gate 29), permission registry parity gate (gate 30), and 401/403 endpoint test gate (gate 31) pass
[ ] Tier 1 + G-SECURITY + G-AUDIT + G-AC pass
```

#### UI Action / Button / Link Change
```
[ ] UI element appears in UI-ACTION-MAP.md before code is written
[ ] UI element has stable data-action-id or documented route/link target
[ ] Action maps to handler and exactly one declared behaviour type: API, event, route navigation, file download, local-only, or external link
[ ] API-backed action maps to OpenAPI, API-CATALOG, DATA-MAP, AUTHZ-MATRIX, and screen contract
[ ] Permission-sensitive action maps to SECURITY.md and AUTHZ-MATRIX.md
[ ] Disabled state has reason and is not rendered as fake clickable text
[ ] Link target is valid: internal route exists in router/SCREEN-MAP or external domain is allowlisted
[ ] Success, error, permission-denied, loading, and retry behaviour are defined
[ ] Playwright test proves enabled action executes and disabled/unauthorized state behaves correctly
[ ] UI action executability gate (gate 32) and dead link gate (gate 33) pass
[ ] Tier 1 + G-AC pass
```

#### API Route Reconciliation / Shadow-Ghost API Sweep
```
[ ] Every implemented route appears in openapi/openapi.yaml
[ ] Every OpenAPI path has an implementation route or is explicitly marked planned/not-buildable with DEC reference
[ ] Every endpoint appears in API-CATALOG.md
[ ] Every protected endpoint appears in AUTHZ-MATRIX.md
[ ] Every UI-referenced endpoint appears in SCREEN-MAP/SCR contracts and DATA-MAP where data-backed
[ ] Deprecated endpoints have no live frontend or service callers unless an ADR-approved migration window exists
[ ] Startup route metadata guard passes
[ ] API-ROUTE-RECONCILIATION.md records PASS or justified BLOCKED for every route
[ ] Shadow/ghost API gate (gate 34) passes
[ ] Tier 1 + G-SECURITY + G-AC pass
```


---

## 20. AI Execution Manifest

### 20.0 AI Cold-Start Protocol

Every AI session begins with this loop, in this exact order. No step may be skipped.

**Cold Start Loop:**

1. Run `<vcs> status && <vcs> diff` — detect uncommitted work. If uncommitted changes exist, the diff is the truth. Verify gates pass before continuing.
2. Read `docs/state/BOT-<ID>-STATE.md` — find current task and scope.
   - If no BOT-STATE exists: look for a session_status: pending state file (auto-generated by the previous session). Activate it.
   - If multiple pending files exist: pick the one whose dependencies are all DONE.
   - If none exist: STOP. Do not infer tasks. Ask the developer what to implement.
3. Read `DECISION-LOG.md` — load all locked decisions.
4. Read `docs/INPUTS-NEEDED.md` — check for open blockers affecting the current task. Create the file if absent.
5. Run the Completeness Check (§20.2 or CLAUDE.md §5) — stop if any item fails.
6. Implement the current task fully — no mocks, no stubs, no partial work.
7. Run gates: `<typecheck-cmd>` → `<lint-cmd>` → `<test-cmd>` → `<build-cmd>`.
8. If any gate fails: fix it, re-run all gates from step 7.
9. Record gate results in BOT-STATE progress log.
10. Commit with a descriptive message referencing the AC and flow.
11. Mark task complete in BOT-STATE.
12. If more tasks remain in this BOT-STATE scope: go to step 6.
13. If all scope tasks are done: run the Auto-Generation Procedure (§20.4) → commit → STOP.

**Stop conditions:** All tasks in scope are complete (after auto-generating next BOT-STATE), a real blocker exists, or context is degrading (checkpoint and stop — next session resumes automatically from step 1).

**Session Recovery Re-anchor Prompt:**

When an AI session is interrupted and must resume, use this prompt:
```
You are working on <project-name> — a <architecture-mode>.
There is ONE backend application in src/. Modules live in src/modules/.
There are no separate backend services or deployable units.

Before doing anything else, in this exact order:
1. Run <vcs> status && <vcs> diff
   — if uncommitted changes exist, the diff is the truth. Verify gates before continuing.
2. Read docs/state/BOT-<ID>-STATE.md
   — current task, progress, decisions made, scope boundary
   — if BOT-STATE is missing: STOP. Do not infer tasks. Ask the developer what to implement.
3. Read DECISION-LOG.md
   — check all locked decisions (DEC-*) for the current module before writing any code
4. Read docs/INPUTS-NEEDED.md
   — if any OPEN or BLOCKED entry affects your current task: STOP. Do not implement.
   — if the file does not exist: create it (empty template) now
5. Read docs/modules/MODULE-<name>-IMPL.md §<relevant sections>
   — only the section relevant to your current task
6. Read CLAUDE.md §Hard Rules
   — especially the Spec Authority Hierarchy and module boundary rules

Do not re-read all files. Read only those six, then resume.
```

### 20.1 Required File

- `CLAUDE.md` or `CLAUDE.md`

### 20.2 AI Manifest Template

```markdown
# CLAUDE.md

## 1. Project Identity
| Field | Value |
|---|---|
| Product | Replace |
| Architecture Mode | Replace |
| Tech Stack | Replace |
| Runtime Versions | Replace |
| Spec Authority | See §03 of starter pack |

## 2. Required Reading Order (Cold Start)
1. CLAUDE.md
2. DECISION-LOG.md
3. VALIDATION.md
4. docs/INPUTS-NEEDED.md
5. docs/INVARIANTS.md
6. docs/BLUEPRINT.md
7. docs/shared/SHARED-DATA.md
8. openapi/openapi.yaml
9. docs/shared/SHARED-EVENTS.md
10. TASKS.md
11. affected module/service docs
12. state/BOT-<current>-STATE.md

## 3. Hard Rules
Paste the project's non-negotiable delivery rules here, including:
- No mock implementations in production paths.
- No invented endpoints.
- No invented roles.
- No invented states.
- No invented schema fields.
- No hidden TODOs — use INPUTS-NEEDED.md.
- No contract drift.
- No architecture mode violation.
- No cross-module internal imports (modular monolith).

## 4. Stop Conditions
| Condition | Required Action |
|---|---|
| Missing contract | Stop and add INPUTS-NEEDED item |
| Conflicting docs | Stop and add DECISION-LOG item |
| Security ambiguity | Stop and escalate |
| Architecture violation | Stop and request ADR |
| System invariant violated | Stop and escalate immediately |

## 5. Completeness Check
Run at the start of every session. Stop if any item fails.
[ ] BOT-STATE file exists for this session
[ ] BOT-STATE declares session_model
[ ] DECISION-LOG.md reviewed for current module
[ ] INPUTS-NEEDED.md reviewed — no open blockers for current task
[ ] INVARIANTS.md reviewed for entities being modified
[ ] Architecture mode confirmed
[ ] Spec authority hierarchy reviewed

## 6. Session Output Required
- summary of changes
- exact files changed
- tests added/updated
- commands executed
- evidence references
- risks and assumptions
- unresolved inputs
```

### 20.3 BOT State Template

The full YAML-structured BOT-STATE schema. Use `docs/state/BOT-YYYYMMDD-NNN-STATE.md` for each session.

```markdown
# BOT-<YYYYMMDD-NNN>-STATE.md — Session State
> Layer: Session State

---

## Session Identity

session_id:       BOT-<YYYYMMDD-NNN>
session_start:    <ISO-8601>
session_status:   active | paused | complete | blocked | pending
task_assigned:    "<one sentence>"
task_type:        module-scaffold | endpoint | producer | consumer | migration | state-machine | saga | security | boundary-change | frontend | deploy | bugfix | refactor
architecture:     <architecture-mode>
session_model:    <model-tier-A> | <model-tier-B>

---

## Model Boundary Rule

This session MUST be executed by the model declared in `session_model`.
All tasks in `task_assigned` and `scope_boundary` MUST share the same model tier.
When all tasks in this scope are complete, the agent MUST stop.

Do NOT:
- Pick up tasks beyond this scope
- Start tasks assigned to a different model tier
- Assume the next task uses the same model

On completion: commit, write EVIDENCE.md entries, update TASKS.md status, fill the
handoff section, auto-generate the next BOT-STATE file, and STOP.

---

## Scope Boundary

The agent must not touch any file outside this list without human approval.

scope_boundary:
  module:    src/modules/<module-name>/
  files_allowed:
    - src/modules/<module-name>/<file>.ts
    - src/modules/<module-name>/index.ts        # only if public interface changes
    - src/modules/index.ts                      # only if registering a new module
    - drizzle/schema.ts (or equivalent)         # only if new tables being added
    - drizzle/migrations/<NNN>_<desc>.sql       # only if schema changing
    - openapi/openapi.yaml                      # only if routes changing
    - events/schema/<eventType>.v<N>.json       # only if event schema changing
    - tests/unit/<module-name>/*.test.ts
    - tests/integration/<module-name>/*.test.ts
  files_forbidden:
    - "src/modules/<other-module>/**"
    - "src/shared/**"

---

## Blueprint Context

blueprint_sections_in_scope:
  - <service>-BLUEPRINT.md §<N>  # module specifications
  - <service>-BLUEPRINT.md §<N>  # API contracts (if endpoint task)
  - <service>-BLUEPRINT.md §<N>  # eventing model (if event task)
  - <service>-BLUEPRINT.md §<N>  # data model (if schema task)
  - <service>-BLUEPRINT.md §<N>  # state machines (if state mutation)
  - <service>-BLUEPRINT.md §<N>  # security enforcement (always check)

---

## Acceptance Criteria

ac_refs_in_scope:
  - id: AC-<NNN>
    summary: "<one-line description>"
    flow_ref: F-<NNN>
    test_ref: TC-<NNN>
    status: open | satisfied | blocked | out_of_scope_by_decision

All ac_refs_in_scope must be satisfied before task is declared done.

---

## Skills to Load

skills_required:
  # List skill files the agent must read before starting implementation
  # e.g. - .claude/skills/<skill-name>/SKILL.md

---

## Progress Log

# Agent appends a new entry after each meaningful step. Prior entries are not edited.
progress:
  - timestamp: <ISO-8601>
    step: "<what was completed>"
    files_modified: []
    gates_passed: []
    notes: ""

---

## Decisions Made

decisions:
  - id: DEC-<NNN>
    timestamp: <ISO-8601>
    decision: "<what was decided>"
    rationale: "<why>"
    alternatives_rejected: []
    adrs_created: []

---

## Assumptions

assumptions:
  - id: ASS-<NNN>
    assumption: "<what was assumed>"
    risk_if_wrong: "<what breaks>"
    validation_needed: "<how to confirm>"
    status: open | confirmed | invalidated

# Assumption invalidated = escalation trigger. Stop immediately.

---

## Escape Hatches Used

escape_hatches:
  - tag: "@prototype | @flaky | @infra-unavailable | @schema-freeze | @adr-override"
    file_or_test: "<path>"
    reason: "<why>"
    removal_date_or_condition: "<when resolved>"

---

## Inputs Needed (Blockers)

inputs_needed:
  - id: INP-<NNN>
    question: "<what is unknown>"
    impacts_gate: "<which gate this blocks>"
    affects: "<which file or section>"
    status: open | answered

# Agent records here rather than inventing. Open items go to handoff.unresolved.

---

## Handoff

handoff:
  completed_at: <ISO-8601 or null>

  summary: >
    [What was built, what was tested, what gates passed.]

  unresolved:
    - "[AC-NNN: description]"
    - "[INP-NNN: blocking question]"

  next_bot_state: docs/state/BOT-<YYYYMMDD-NNN>-STATE.md
  next_session_model: <model-tier>
  next_tasks: [T-xxx, T-yyy]

  next_session_instructions: >
    [What the next agent should do first. Reference specific files and
     spec sections. No memory beyond this file is assumed.]

  validation_report: |
    ## Validation Report
    Timestamp:    <ISO-8601>
    Agent:        <BOT-ID>
    Architecture: <mode>
    Task type:    <type>
    AC refs:      <list>
    Scope:        <files>

    Tier 1:
    - typecheck   [PASS | FAIL]
    - lint        [PASS | FAIL]
    - build       [PASS | FAIL]
    - unit tests  [PASS: N/N | FAIL]

    Tier 2 (applicable):
    - <gate>      <result>

    DoD: [COMPLETE | INCOMPLETE: list unchecked items]
    Blueprint compliance: [COMPLIANT | DEVIATIONS: list]
    Deviations: [none | list]
    Unresolved: [none | list]
```

### 20.4 Model-Tiered Task Assignment

In AI-assisted projects where different task types require different model capabilities (e.g. architecture/design tasks vs. implementation tasks), declare the required model tier in both the task board and the session state file.

**TASKS.md Model Column:**
Add a `Model` column to the task board. Each task declares which model tier it requires.

```markdown
| Task ID | Description | Status | Dependencies | Model | Notes |
|---|---|---|---|---|---|
| T-001 | Design module state machines | TODO | — | <model-tier-A> | Architecture task |
| T-002 | Implement module scaffold | TODO | T-001 | <model-tier-B> | Implementation task |
```

**Grouping rule:** When generating the next BOT-STATE file (§20.0 step 13), group consecutive same-model tasks:
- Walk the task board in dependency order from the next TODO task.
- Include tasks that share the same model tier AND whose dependencies are all DONE or within this group.
- Stop grouping when: the model tier changes, a dependency is unmet, or scope exceeds 4–5 tasks (to avoid context overflow).

**Auto-Generation Procedure (run on scope completion):**

When all tasks in the current BOT-STATE scope are complete and all gates pass:

1. Read `TASKS.md` — find the next TODO task(s) in dependency order.
2. Read the Model column — determine the model tier for the next task(s).
3. Group consecutive same-model tasks (per rule above).
4. Generate `docs/state/BOT-<YYYYMMDD-NNN>-STATE.md` from the BOT-STATE template (§20.3):
   - Set `session_model` to the model from the Model column.
   - Set `session_status: pending`.
   - Populate `task_assigned`, `scope_boundary`, `blueprint_sections_in_scope`, `ac_refs_in_scope`.
   - Add `── MODEL BOUNDARY ── STOP HERE ──` marker in implementation order.
   - Set `handoff.next_session_instructions` for the session AFTER the one being generated.
5. Record in current BOT-STATE handoff: `next_bot_state`, `next_session_model`, `next_tasks`.
6. Commit all files including the new BOT-STATE.
7. STOP — the next session picks up automatically via cold start (§20.0).

### 20.5 Escape Hatch Register

Escape hatches are named exceptions that permit a task to proceed when a standard gate cannot be fully satisfied. They are not permission to skip quality — they are time-bounded exceptions with mandatory removal conditions.

| Tag | Condition for Use | Required Log Entry | Tier 1 Skip Allowed? |
|---|---|---|---:|
| `@prototype` | Temporary proof-of-concept code | File path + removal date | No |
| `@flaky` | Known intermittently failing test | Test name + issue URL | No |
| `@infra-unavailable` | Test infrastructure unavailable | Tests skipped + reason + restoration date | No |
| `@schema-freeze` | Downstream consumer not yet updated | Tracked in BOT-STATE `inputs_needed` | No |
| `@adr-override` | ADR explicitly permits the deviation | ADR number + clause | No |

Rules:
- No escape hatch may be used to skip a Tier 1 gate (typecheck, lint, build, unit tests).
- Every escape hatch must be tracked in the BOT-STATE `escape_hatches` section.
- Escape hatches without a removal condition are not valid.
- Acceptance criteria are not deferred inside implementation sessions. If an AC is not in scope, mark it `out_of_scope_by_decision` with a DEC reference. If it is in scope but cannot be completed, mark the task `BLOCKED`.

---

## 21. Document Generation Standard

### 21.1 Standard Metadata for Every Document

| Field | Required |
|---|---:|
| Document ID | Yes |
| Version | Yes |
| Status | Yes |
| Owner | Yes |
| Reviewers | Yes |
| Source of Truth level | Yes |
| Architecture mode applicability | Yes |
| Required inputs | Yes |
| Acceptance criteria | Yes |
| Anti-vibe checks | Yes |

### 21.2 Document Template Catalogue

Every document template must define:

| Template Field | Required |
|---|---:|
| Purpose | Yes |
| When required | Yes |
| When optional | Yes |
| Owner | Yes |
| Required inputs | Yes |
| Mandatory sections | Yes |
| Required tables | Yes |
| Required diagrams | Conditional |
| Required examples | Conditional |
| Traceability links | Yes |
| Acceptance criteria | Yes |
| Quality gate | Yes |
| Anti-vibe checks | Yes |
| Common failure modes | Yes |

### 21.3 Template Completion Rule

A generated document is not complete unless:

- All mandatory sections are filled.
- All tables have real data or N/A with rationale.
- All diagrams are present where required.
- All placeholders are removed or moved to INPUTS-NEEDED.
- All traceability links are populated.
- Acceptance criteria are testable.
- Document owner has approved it.

---

## 22. Build-Readiness Scoring Model

### 22.1 Scoring Scale

| Score | Meaning |
|---:|---|
| 0 | Missing |
| 1 | Mentioned but not usable |
| 2 | Partially specified |
| 3 | Build-ready |
| 4 | Build-ready and testable |
| 5 | Build-ready, testable, traceable, and production-controlled |

### 22.2 Build-Readiness Matrix

| Area | Score | Evidence | Gap | Risk | Required Fix |
|---|---:|---|---|---|---|
| Product & Scope | Replace | Replace | Replace | Replace | Replace |
| Domain & Data Model | Replace | Replace | Replace | Replace | Replace |
| Flows & State | Replace | Replace | Replace | Replace | Replace |
| API Contracts | Replace | Replace | Replace | Replace | Replace |
| Event Contracts | Replace | Replace | Replace | Replace | Replace |
| UI Screen Contracts | Replace | Replace | Replace | Replace | Replace |
| Security & Compliance | Replace | Replace | Replace | Replace | Replace |
| Architecture & Isolation | Replace | Replace | Replace | Replace | Replace |
| Observability & SLO | Replace | Replace | Replace | Replace | Replace |
| Runbooks & Operations | Replace | Replace | Replace | Replace | Replace |
| Testing & Done Gates | Replace | Replace | Replace | Replace | Replace |
| RTM & Evidence | Replace | Replace | Replace | Replace | Replace |
| AI Control Framework | Replace | Replace | Replace | Replace | Replace |

### 22.3 Decision Thresholds

| Decision | Condition |
|---|---|
| GO | All critical areas score ≥4 and no blocking inputs remain. |
| CONDITIONAL GO | Critical areas score ≥3, known gaps are tracked with owners and dates, and production deployment is blocked until P0/P1 gaps close. |
| NO-GO | Any critical area scores 0–2, or AI/engineering would need to invent implementation-critical logic. |

---

## 23. Minimum Build-Ready Gate

| Gate | Pass Condition |
|---|---|
| G-01 Module/service ownership | Every module/service has owner and escalation path. |
| G-02 Feature-to-requirement mapping | Every feature maps to a requirement and AC. |
| G-03 Requirement-to-behaviour mapping | Every requirement maps to workflow, API, event, screen, or rule. |
| G-04 Workflow completeness | Every workflow has actor, trigger, input, output, errors, permissions. |
| G-05 Entity completeness | Every entity has owner, fields, lifecycle, validation, retention, audit. |
| G-06 API completeness | Every API has request, response, errors, auth, permissions, idempotency. |
| G-07 UI screen completeness | Every screen has route, data sources, actions, states, permissions. |
| G-08 Security completeness | Every sensitive action has RBAC/ABAC/SoD and audit mapping. |
| G-09 Dashboard completeness | Every dashboard has data source and calculation logic. |
| G-10 Testability | Every AC maps to one or more test cases. |
| G-11 Inputs | Every unknown is approved or moved to INPUTS-NEEDED. |
| G-12 No critical TBD | No implementation-critical item remains TBD. |
| G-13 Version lock | Runtime and dependency versions are pinned and consistent (no FIX-NNN P0 open). |
| G-14 Authority hierarchy | Spec authority hierarchy exists and is agreed. |
| G-15 SLOs | SLO.md exists with targets, owners, and alert thresholds. |
| G-16 CI gates | Typecheck, lint, test, build, contract, and security gates pass. |
| G-17 Evidence | Evidence exists for completed implementation claims. |
| G-18 Architecture mode | Architecture mode is declared and supported by evidence. |
| G-19 Invariants | INVARIANTS.md exists and all INV-NNN entries are reviewed before touching affected modules. |

---

## 24. Evidence and Audit Package Standard

### 24.1 Evidence Types

| Evidence Type | Examples |
|---|---|
| Command output | typecheck, lint, test, build |
| Contract evidence | OpenAPI diff, schema validation |
| Test evidence | unit, integration, contract, E2E |
| Security evidence | SAST, DAST, dependency scan, auth negative tests |
| Runtime evidence | deployment logs, smoke tests, health checks |
| Approval evidence | sign-off records, ADR approval |
| Audit evidence | RTM export, control mapping, screenshots |

### 24.2 Evidence Entry Template

```markdown
## EVD-<number> — <Evidence Title>
- Date:
- Related Task:
- Related Requirement:
- Related AC:
- Related TC:
- Command / Source:
- Result:
- Artifact Path:
- Reviewer:
- Notes:
```

---

## 25. ADR Template

```markdown
# ADR-<number> — <Title>

## Status
Proposed / Accepted / Superseded / Rejected

## Date
Replace.

## Context
Explain the forcing context, constraints, and why the decision is needed now.

## Decision
State the exact decision.

## Architecture Mode Impact
Microservices / Modular Monolith / Extraction-Ready Monolith / All.

## Alternatives Considered
| Option | Description | Why Not Chosen |
|---|---|---|

## Consequences
### Benefits
- Replace

### Tradeoffs
- Replace

### Risks Accepted
- Replace

## Revisit Trigger
State what would cause this decision to be reopened.

## Traceability
| Link Type | Reference |
|---|---|
| Requirement | Replace |
| Module / Service | Replace |
| Flow | Replace |
| Contract | Replace |
```

---

## 26. Inputs Needed Template

```markdown
# INPUTS-NEEDED.md

## Rules
This is the only allowed location for unresolved implementation-critical facts.
AI agents must never invent answers to fill gaps in this file.
All entries use INP-NNN or FIX-NNN identifiers.

## Open Inputs
| Input ID | Question | Blocking? | Impacted Area | Owner | Due Date | Status |
|---|---|---:|---|---|---|---|

## Version Discrepancies (FIX-NNN)
| FIX ID | Severity | Runtime/Dependency | Conflicting Files | Authority File | Correct Version | Owner | Status |
|---|---|---|---|---|---|---|---|

## Closed Inputs
| Input ID | Resolution | Decided By | Date | Evidence |
|---|---|---|---|---|
```

---

## 27. Component Skeletons

### 27.1 Microservice / BFF Skeleton

```text
<component>/
├── .env.example
├── Dockerfile
├── package.json
├── tsconfig.json
├── openapi/
│   └── openapi.yaml
├── events/
│   └── schema/
├── migrations/
├── deploy/
├── docs/
│   ├── SLO.md
│   ├── RUNBOOK.md
│   └── adr/
├── src/
│   ├── delivery/
│   ├── schemas/
│   ├── app/
│   ├── domain/
│   └── infra/
└── tests/
    ├── unit/
    ├── integration/
    ├── contract/
    └── smoke/
```

### 27.2 Modular Monolith Skeleton

```text
<project-root>/
├── CLAUDE.md
├── DECISION-LOG.md
├── TASKS.md
├── VALIDATION.md
├── EVIDENCE.md
├── openapi/
│   └── openapi.yaml
├── events/
│   └── schema/
├── docs/
│   ├── BLUEPRINT.md
│   ├── DATA-MODEL.md
│   ├── FLOWS.md
│   ├── SECURITY.md
│   ├── SLO.md
│   ├── RUNBOOKS.md
│   ├── RTM.md
│   ├── INPUTS-NEEDED.md
│   ├── INVARIANTS.md
│   ├── shared/
│   ├── modules/
│   ├── screens/
│   ├── adr/
│   ├── evidence/
│   └── state/
├── src/
│   ├── modules/
│   │   ├── <module-a>/
│   │   │   ├── index.ts
│   │   │   ├── <module-a>.routes.ts
│   │   │   ├── <module-a>.controller.ts
│   │   │   ├── <module-a>.service.ts
│   │   │   ├── <module-a>.repository.ts
│   │   │   ├── <module-a>.schema.ts
│   │   │   ├── <module-a>.zod.ts
│   │   │   ├── <module-a>.events.ts
│   │   │   └── <module-a>.state-machine.ts
│   │   └── <module-b>/
│   ├── shared/
│   └── platform/
└── tests/
    ├── unit/
    ├── integration/
    ├── contract/
    ├── e2e/
    └── smoke/
```

### 27.3 Shell / MFE Skeleton

```text
<frontend-component>/
├── .env.example
├── package.json
├── tsconfig.json
├── vite.config.ts
├── federation.config.ts
├── contracts/
│   ├── routes.json
│   ├── mfe-manifest.v1.json
│   └── capabilities.v1.json
├── docs/
│   ├── SLO.md
│   ├── RUNBOOK.md
│   └── adr/
├── src/
│   ├── app/
│   ├── contracts/
│   ├── infra/
│   └── types/
└── tests/
    ├── unit/
    ├── integration/
    ├── contract/
    ├── smoke/
    └── e2e/
```

---

## 28. Final GO / CONDITIONAL GO / NO-GO Decision

### 28.1 Decision Template

```markdown
# Final Readiness Decision

## Decision
GO / CONDITIONAL GO / NO-GO

## Summary
Replace.

## Scores
| Area | Score | Notes |
|---|---:|---|

## Blocking Gaps
| Gap ID | Gap | Severity | Owner | Required Fix | Due Date |
|---|---|---|---|---|---|

## Production Deployment Conditions
| Condition | Required Evidence |
|---|---|

## Approval
| Role | Name | Decision | Date |
|---|---|---|---|
```

### 28.2 Decision Rules

- `GO`: Safe to build and deploy within approved scope.
- `CONDITIONAL GO`: Safe to continue implementation, but not safe to deploy until listed P0/P1 gaps are closed.
- `NO-GO`: Unsafe to build because missing documentation would force engineering or AI to invent product behaviour, architecture, contracts, security, data, workflow, or tests.

---

## 29. Final Rule

If an engineer or AI agent cannot answer all of the following from the documents, the feature is not ready to implement:

- who owns this?
- what business requirement does it satisfy?
- where does the truth live?
- what is the data model?
- what is the workflow?
- what are the allowed states and transitions?
- what is the API/event/UI contract?
- what are the permissions?
- what is audited?
- what happens when it fails?
- how is it tested?
- how is it deployed?
- how is it rolled back?
- where is the evidence?
- what invariants must not be violated?

No answer means no build.

---

## 30. Documentation Pattern Extraction Method

This section describes the methodology for upgrading this starter pack when a production repository demonstrates patterns more advanced than the current pack version.

### 30.1 When to Run a Pattern Extraction

Run a pattern extraction when:
- A production repository has been operating under AI-assisted development for ≥3 months.
- The repository's AI control framework (CLAUDE.md or equivalent) contains rules, templates, or standards not reflected in the current starter pack version.
- A starter pack audit reveals gaps between the pack's standards and the repo's practice.
- A new architecture mode or compliance domain has been productionised.

### 30.2 Roles

| Role | Responsibility |
|---|---|
| Documentation Architect | Leads extraction; ensures generalization; owns output quality |
| Engineering Readiness Auditor | Verifies patterns are production-proven, not aspirational |
| Anti–Vibe Coding Reviewer | Ensures no project-specific content enters the pack |

### 30.3 Extraction Steps

**Step 1 — Inventory source files.** List every documentation file in the repository. Prioritise: AI control framework, session state templates, validation gate files, module implementation specs, onboarding guides, runbooks.

**Step 2 — Read each file completely.** Do not skim. Note every pattern that is absent from the current starter pack version.

**Step 3 — Classify each pattern:**
- **Reusable** — the pattern applies to any project of the same architecture mode with appropriate placeholder substitution.
- **Domain-specific** — the pattern is specific to the project's business domain, compliance scope, or team structure. Do not extract.
- **Technology-specific** — the pattern names a specific tool or vendor. Extract the principle; make the tool an example.

**Step 4 — Generalize reusable patterns.** Replace all project-specific values:
- Project names → `<project-name>`
- Module names → `<module-name>`, `<domain>`
- Entity names → `<entity>`
- Service names → `<service>`
- Version numbers → `<version>` (or omit)
- Compliance frameworks → name them as examples only, not requirements
- Team names, role names, email addresses → remove entirely

**Step 5 — Record each extracted pattern** in the pattern extraction report with: pattern ID, name, source file + section, what was extracted, extraction decisions made, where placed in the updated pack, and which architecture modes it applies to.

**Step 6 — Record each rejected pattern** in the extraction report with reason (domain-specific / technology-specific / not production-proven).

**Step 7 — Write the updated starter pack.** Additions only — do not remove or modify existing sections unless a section is superseded. Mark superseded content explicitly.

**Step 8 — Write the changelog.** Every section added or modified has a changelog entry. Breaking changes (if any) are listed separately.

**Step 9 — Quality check.** Review the updated pack against:
- [ ] No project names, team names, or company names in new content.
- [ ] No domain-specific business logic in new content.
- [ ] Every new addition has a source file path + section in the extraction report.
- [ ] All placeholders use consistent syntax (`<placeholder>`).
- [ ] Version number incremented.
- [ ] Changelog entry present.

### 30.4 What Makes a Pattern Reusable

A pattern is reusable if, after placeholder substitution, it can be applied to any project of the same architecture mode without modification to its logic.

Examples of reusable patterns:
- "The AI agent must stop and record in INPUTS-NEEDED.md when a business logic fact is missing from all documentation." — reusable regardless of domain.
- "State machines are expressed as typed exports: status union type, transition map, escalation hours table." — reusable regardless of framework.
- "Every BOT-STATE file declares session_model to enforce model-tier task assignment." — reusable regardless of which AI models are used.

Examples of non-reusable patterns:
- "SAMA/NCA/PDPL compliance mapping." — Saudi-specific regulatory frameworks.
- "Subscription state machine: Trialing → Active → PastDue → Suspended → Cancelled → Churned." — billing domain-specific.
- "40-role RBAC registry (R-001..R-040)." — domain-specific role list.

### 30.5 Naming Extracted Patterns

Assign `PAT-NNN` IDs to extracted patterns in the extraction report. These IDs are scoped to the extraction report, not to the starter pack itself.

---

## 31. Validation Gate Framework with Scored Dimensions

This section provides a numeric scoring and gate framework for assessing documentation readiness before implementation. Adapt dimensions to your project's context.

### 31.1 Scoring Scale

| Score | Meaning |
|---:|---|
| 0 | Missing — document or section does not exist |
| 1 | Mentioned but not usable — prose only, no structure |
| 2 | Partially specified — key fields present but incomplete |
| 3 | Build-ready — sufficient for an AI agent to implement |
| 4 | Build-ready and testable — ACs are testable, test cases mapped |
| 5 | Build-ready, testable, traceable, and production-controlled — evidence exists |

### 31.2 Gate 1 — Blueprint Readiness (before module/service code generation begins)

Score each dimension 0–5. Total = sum of all dimension scores.

| Dimension | Max Score | Description |
|---|---:|---|
| Module/service inventory | 5 | Every module/service is listed with owner, criticality, domain |
| Domain and data model | 5 | Entity list, fields, lifecycle, ownership |
| State machines | 5 | States, transitions, guards, escalation |
| API contracts | 5 | Every endpoint in openapi.yaml with schemas |
| Event contracts | 5 | Every event with producer, consumer, schema |
| Flows and workflows | 5 | F-NNN entries with steps, errors, state changes |
| Security and auth | 5 | RBAC/ABAC model, tenant isolation, audit |
| Compliance mapping | 5 | Obligations mapped or marked N/A |
| Screen contracts | 5 | SCR-NNN entries with reconciliation status |
| Traceability | 5 | RTM.md with requirement → AC → TC chain |
| Architecture decision | 5 | Mode declared, ADRs for key choices |
| AI control framework | 5 | CLAUDE.md with hard rules and stop conditions |
| Inputs/blockers | 5 | INPUTS-NEEDED.md up to date; no critical TBDs |
| Version consistency | 5 | All runtime versions pinned and consistent |
| Observability | 5 | SLO.md with targets and alert thresholds |
| Operations | 5 | RUNBOOKS.md with all required PB-NNN playbooks |
| Invariants | 5 | INVARIANTS.md with INV-NNN entries |
| **Total** | **85** | |

**Thresholds:** ≥60/85 → begin code generation. ≥75/85 → approve for production deployment.

### 31.3 Gate 2 — Sprint Readiness (before each implementation session)

Score each dimension 0–5. Total = sum of all dimension scores.

| Dimension | Max Score | Description |
|---|---:|---|
| Module/service spec completeness | 5 | MODULE-IMPL.md complete for target module |
| API endpoint readiness | 5 | Affected endpoints in openapi.yaml with schemas |
| Event schema readiness | 5 | Affected events in SHARED-EVENTS.md |
| State machine readiness | 5 | Affected state machines fully typed and guarded |
| Screen contract readiness | 5 | Affected SCR-NNN files PASS or known reconciliation plan |
| AC completeness | 5 | All ACs for this sprint have test refs |
| Security review | 5 | Auth, RBAC/ABAC, audit requirements for this sprint confirmed |
| Inputs/blockers clear | 5 | No open INP-NNN entries blocking this sprint |
| Scope boundary declared | 5 | BOT-STATE scope_boundary complete |
| Acceptance gate path clear | 5 | CI gates pass from last session |
| Compliance annotation | 5 | Regulated paths annotated (where applicable) |
| Invariants reviewed | 5 | INVARIANTS.md reviewed for all affected entities |
| **Total** | **60** | |

**Thresholds:** ≥45/60 → begin code generation. ≥54/60 → approve session work for production merge.

### 31.4 Three-Tier CI Gate System

**Tier 1 — Always Blocking (must pass for every task type):**

| Gate | Command | Condition |
|---|---|---|
| Typecheck | `<typecheck-cmd>` | 0 errors |
| Lint | `<lint-cmd>` | 0 errors |
| Build | `<build-cmd>` | Clean build |
| Unit tests | `<test-cmd>` | All pass |
| AC gate (G-AC) | Manual check vs. ac_refs_in_scope | All ACs satisfied |

**Tier 2 — Conditional (apply when task type matches):**

| Gate | Command | When Required |
|---|---|---|
| G-SCHEMA | Schema validation | Any schema file change |
| G-MIGRATION | Migration dry-run | Any ORM schema change |
| G-INTEGRATION | Integration tests | Any endpoint, queue, or DB change |
| G-BUNDLE | Bundle size delta | Any frontend/MFE change |
| G-EVENTS | Event contract test | Any event schema change |
| G-SECURITY | Security scan | Auth, PII, tenant isolation changes |
| G-STATE | State transition check | Any entity state mutation |
| G-SAGA | Saga compensation test | Any saga step |
| G-NFR | NFR threshold check | Performance-critical changes |
| G-AUDIT | Audit log coverage | Auth, entitlement, PII changes |
| G-COMPLIANCE | Compliance annotation | Regulated paths |
| G-BOUNDARY | Module boundary check | Any cross-module import (Modular Monolith only) |
| G-A11Y | Accessibility check | Any UI component or screen |

**Tier 3 — Advisory:**

| Check | When |
|---|---|
| Dead code | Modified files |
| Circular dependencies | New imports |
| Dependency audit | Any dependency change |
| PII coverage | Entity schema changes |
| Error budget | Pre-deploy |

**Note on G-BOUNDARY:** This gate is unique to Modular Monolith and Extraction-Ready Monolith modes. Before any PR is merged that adds cross-module imports, verify the import path goes through `modules/<name>/index.ts` and not an internal file.

### 31.5 Convergence Checkpoints

Implement these as CI tests that enforce documentation–implementation convergence over time:

| Checkpoint | What It Measures | How to Set Threshold |
|---|---|---|
| OpenAPI route parity | % of `openapi.yaml` paths with a matching route implementation | Set baseline on first run; raise threshold each sprint |
| Screen reconciliation ratio | % of SCR-NNN files with PASS status | Set baseline on first run; raise each sprint |
| Dead-action sweep | Zero unhandled interactive UI elements (with explicit allowlist) | Add to allowlist only with a tracking ticket |
| Auth chain integrity | All auth rejection scenarios → correct error codes; valid token → correct context | Should be 100% from first implementation sprint |

---

---

## 32. CLAUDE.md Production Control Extraction Pack

### 32.0 Purpose

This section integrates reusable production controls extracted from a mature `CLAUDE.md` AI-control framework. It strengthens this starter pack for new SaaS builds by converting project-specific rules into generic, architecture-aware templates.

Use this section when creating the project-level `CLAUDE.md`, `BOT-STATE` files, `TASKS.md`, `VALIDATION.md`, and implementation guardrails.

### 32.1 Extraction Decision Matrix

| CLAUDE.md Source Pattern | Include in Starter Pack? | Where It Belongs | Generalization Rule |
|---|---:|---|---|
| Core principle: chat is disposable, repo memory is durable | Yes | §20 and project `CLAUDE.md` | Keep exactly as a principle; replace project names only |
| Cold-start loop with `status && diff` first | Yes | §20.0 | Keep mandatory ordering; replace commands with `<vcs>` placeholders |
| Pending BOT-STATE auto-activation | Yes | §20.3 / §20.4 | Keep as generic continuation mechanism |
| Stop vs self-resolve table | Yes | §02.4 / §20 | Keep generic; add “3 failed attempts” threshold |
| Project identity YAML | Yes | §32.2 | Convert to a reusable SaaS identity block |
| Session integrity rules D8–D14 | Yes | §32.3 | Generalize model tiers and task scope rules |
| Module boundary rules | Yes | §10B / §32.4 | Apply by architecture mode; modular monolith requires public interface only |
| Runtime, idempotency, and fail-closed rules | Yes | §15 / §17 / §32.4 | Make backend-framework-neutral where possible |
| Fastify-specific rules | Conditional | §32.4 | Convert to “backend framework rules”; keep Fastify as example |
| Language configuration block | Yes | §32.5 | Replace exact tool versions with locked-version placeholders |
| Completeness check | Yes | §32.6 | Remove CyberRadar-specific module names; keep gating logic |
| Architecture override matrix | Yes | §32.7 | Keep because AI agents frequently default to microservices |
| RTK command wrapper | Conditional | §33 | Generalize to token-efficient command wrapper; RTK is an example, not a requirement |
| CyberRadar-specific modules, DEC IDs, SAMA/NCA/PDPL domain mapping | No | Not included | Domain-specific; new SaaS apps must define their own modules/compliance scope |

### 32.2 Generic `CLAUDE.md` Project Identity Block

Every new SaaS repository must create a project-specific `CLAUDE.md` using this block. It must be filled with real values before implementation begins.

```yaml
project_identity:
  project_name: <project-name>
  product_name: <product-name>
  purpose: >
    <one paragraph describing the SaaS product, primary users, business objective,
    regulated/non-regulated scope, and what objects the product is the source of truth for>
  architecture_mode: MICROSERVICES | MODULAR_MONOLITH | EXTRACTION_READY_MONOLITH | SERVERLESS
  domain: <enterprise-saas | fintech | govtech | healthtech | marketplace | internal-platform | other>

tech_stack:
  runtime: <runtime-and-locked-version>
  language: <language-and-locked-version>
  backend_framework: <framework-and-locked-version>
  orm_or_data_access: <tool-and-locked-version>
  database: <database-and-locked-version>
  message_bus: <bus-and-locked-version-or-NA>
  cache: <cache-and-locked-version-or-NA>
  frontend: <frontend-framework-and-locked-version>
  ui_system: <design-system-and-locked-version>
  package_manager: <tool-and-locked-version>
  container: <container-runtime>
  orchestration: <kubernetes | docker-compose | serverless-platform | NA>
  cloud_or_hosting: <aws | azure | gcp | private-cloud | on-prem | hybrid>

compliance_scope:
  - <framework-or-regulation-or-NA>

repo_layout: |
  src/                     — application source
  src/modules/             — module folders if modular architecture is used
  src/shared/              — pure utilities, shared types, shared errors only
  src/plugins/             — framework plugins / cross-cutting adapters
  src/infra/               — infrastructure adapters
  openapi/                 — canonical API contract
  events/schema/           — event schemas
  docs/                    — product, architecture, flow, security, runbook docs
  docs/shared/             — shared data, event, service contracts
  docs/modules/            — module implementation specs
  docs/screens/            — screen contracts
  docs/state/              — BOT-STATE files
  .claude/skills/          — skill files agents must read when relevant
  tests/                   — unit, integration, e2e tests

entry_points:
  dev: <command>
  build: <command>
  typecheck: <command>
  lint: <command>
  test: <command>
  integration_test: <command-or-NA>
  e2e_test: <command-or-NA>
  start: <command>
  docker_up: <command-or-NA>
```

Acceptance criteria:
- [ ] All versions are locked; no floating “latest”.
- [ ] Architecture mode matches §01 and `docs/BLUEPRINT.md`.
- [ ] Compliance scope is explicit or marked `N/A` with rationale.
- [ ] Repo layout matches the actual repository.
- [ ] Entry points execute successfully in a clean environment.

### 32.3 Session Integrity Rules

These rules harden §20. They are mandatory for AI-assisted implementation.

| Rule ID | Rule | Failure Mode Prevented |
|---|---|---|
| SESSION-01 | Never write `deferred` as a task/session status. Use `TODO`, `BLOCKED`, `complete`, or `out_of_scope_by_decision` with a DEC reference. | Silent scope loss |
| SESSION-02 | Never skip validation gates after resume, compaction, crash, merge, or branch switch. | Continuing from stale or broken state |
| SESSION-03 | Record every meaningful assumption in BOT-STATE as `ASS-NNN`. | Invisible business logic invention |
| SESSION-04 | Limit each BOT-STATE implementation slice to 3–4 tightly related phases or 4–5 small tasks. | Context overflow and partial implementation |
| SESSION-05 | Do not start a new phase near context/time limits. Checkpoint, update BOT-STATE, and stop cleanly. | Half-written code and unrecoverable sessions |
| SESSION-06 | Diff wins over state file. On resume, repository changes are the source of truth. | False completion claims |
| SESSION-07 | Do not continue beyond `scope_boundary`. Auto-generate the next BOT-STATE and stop. | Cross-task contamination |
| SESSION-08 | All tasks in a BOT-STATE must share the same declared model tier. | Wrong model used for task complexity |

### 32.4 Backend, Runtime, and Boundary Safety Rules

#### 32.4.1 Cross-Boundary Rules

| Rule | Microservices | Modular Monolith | Extraction-Ready Monolith | Serverless |
|---|---|---|---|---|
| Internal access path | HTTP/gRPC/event contract only | Public module interface only | Public module interface until extracted | Function/event contract only |
| Database ownership | One DB/schema per service unless ADR says otherwise | Shared DB allowed; module-prefixed tables; no cross-module writes | Same as modular monolith + extraction register | Managed store per function/domain |
| Shared code | Shared libraries only; no domain logic | `src/shared` only for types, errors, pure utilities | Same as modular monolith | Shared packages only |
| Deployment | Per service | Single deployable | Single deployable until extraction | Per function/group |
| Rollback | Per service + compatibility contract | Whole app rollback + expand/contract migrations | Whole app rollback until extraction | Per function/group |

#### 32.4.2 Runtime Rules

| Rule ID | Rule | Required Evidence |
|---|---|---|
| RUN-01 | Every outbound call has an explicit timeout. | Code scan + integration test |
| RUN-02 | Non-idempotent writes are never retried blindly. | Idempotency policy in OpenAPI + tests |
| RUN-03 | HTTP write endpoints that may be retried require idempotency keys or equivalent dedupe. | OpenAPI headers + repository dedupe test |
| RUN-04 | Event consumers are idempotent using `eventId` or deterministic idempotency key. | Consumer test: duplicate event is ignored |
| RUN-05 | Feature/entitlement checks fail closed. | Unit test: missing entitlement denies access |
| RUN-06 | External input is treated as unknown until schema-validated. | Route/event schema tests |
| RUN-07 | Cross-cutting concerns belong in plugins/middleware/adapters, not business handlers. | Code review + architecture test |
| RUN-08 | Tenant settings/configuration are schema-validated and audited. | Settings schema + audit log test |
| RUN-09 | Automation/workflow tools use public APIs only; no direct DB/module access. | Integration boundary test |
| RUN-10 | Type safety may not be weakened to pass builds. | Forbidden pattern scan |

#### 32.4.3 Backend Framework Rule Template

```markdown
# BACKEND-FRAMEWORK-RULES.md

## 1. Route Declaration
Every route declares auth, authorization, request schema, response schema, error schema, and audit behavior.

## 2. Input Handling
No raw body/header/query usage. All external input is validated and narrowed before use.

## 3. Cross-Cutting Concerns
Authentication, tenant context, request IDs, logging, metrics, and error handling live in framework plugins/middleware.

## 4. Business Logic Boundary
Controllers/handlers orchestrate only. Business logic lives in services/use-cases. Data access lives in repositories/adapters.

## 5. Error Envelope
All errors use the canonical error envelope defined in OpenAPI.
```

### 32.5 Language Configuration and Forbidden Pattern Registry

Each project must define a language configuration block in `CLAUDE.md`. This block converts code-quality preferences into machine-checkable gates.

```yaml
language_config:
  language_id: <typescript | python | java | go | csharp | other>
  typecheck_command: <command-or-NA>
  lint_command: <command-or-NA>
  test_command: <command>
  build_command: <command>
  integration_test_command: <command-or-NA>
  coverage_command: <command-or-NA>
  schema_validate_command: <command-or-NA>
  package_add_command: <command-or-NA>
  package_audit_command: <command-or-NA>

  forbidden_patterns:
    - pattern: "<regex-or-literal>"
      reason: "<why this is forbidden>"
      applies_to: "<production | tests | all>"
      exception_process: "ADR required | DEC required | not allowed"

  naming_conventions:
    files: <kebab-case | snake_case | PascalCase | project-standard>
    classes: <PascalCase | project-standard>
    functions: <camelCase | snake_case | project-standard>
    constants: <SCREAMING_SNAKE_CASE | project-standard>
    db_tables: <snake_case_with_module_prefix | service_schema_table | project-standard>
    topics: "<project>.<domain>.<entity>.<action>.v<N>"

  test_framework: <framework>
  dependency_injection_pattern: <constructor-injection | framework-container | functional-core | other>
```

Minimum forbidden pattern catalogue for TypeScript SaaS projects:

| Pattern | Reason |
|---|---|
| `: any`, `as any`, `as unknown as` | Type escape / type laundering |
| `@ts-ignore`, `@ts-expect-error`, `@ts-nocheck` | Suppressed compiler safety |
| Postfix non-null assertion on identifiers | Hides missing null handling |
| Raw `request.body as` / unchecked headers | External input not validated |
| `console.log` in production paths | Use structured logger |
| `TODO`, `FIXME`, `TEMP` in production paths | Move unknowns to INPUTS-NEEDED or implement now |
| `mock`, `dummy`, `stub` in production paths | Prevent fake implementation from shipping |
| Cross-module internal import patterns | Enforce public interfaces |
| Direct DB access from workflow/automation tools | Enforce public API boundary |
| Hardcoded tenant/compliance/UI configuration where tenant-configurable | Prevent brittle multi-tenant behavior |

### 32.6 Expanded Implementation Completeness Check

Run at the start of every implementation session. Any unchecked item is a hard stop and must be recorded in BOT-STATE `inputs_needed`.

```markdown
[ ] `tech_stack` fields are populated with locked versions.
[ ] `language_config` is populated and commands are executable.
[ ] Compliance scope is explicit or marked N/A with rationale.
[ ] Hard rules have BAD and GOOD examples.
[ ] Spec Authority Hierarchy reviewed for the current task.
[ ] BOT-STATE file exists for this session.
[ ] BOT-STATE declares `session_model` / required agent capability.
[ ] All tasks in BOT-STATE scope match the declared model tier.
[ ] `scope_boundary.files_allowed` and `files_forbidden` are populated.
[ ] `DECISION-LOG.md` reviewed for current module/service/domain.
[ ] `docs/INPUTS-NEEDED.md` reviewed; no open blocker affects this task.
[ ] `docs/INVARIANTS.md` reviewed for entities, states, or immutable fields being changed.
[ ] Architecture mode confirmed against `docs/BLUEPRINT.md`.
[ ] Validation Gate 1 passes before module implementation begins.
[ ] Validation Gate 2 passes before this sprint/session begins.
[ ] Required skills in `.claude/skills/**/SKILL.md` are listed and read.
[ ] Affected OpenAPI paths, event schemas, screen contracts, and tests are identified.
[ ] Sub-task expansion completed for every endpoint, event, state machine, migration, screen action, and permission in scope.
```

### 32.7 Architecture Assumption Override Matrix

This matrix prevents AI agents from defaulting to microservice patterns when the selected architecture mode is different.

| If an AI suggestion assumes... | For `MODULAR_MONOLITH`, override with... | For `EXTRACTION_READY_MONOLITH`, override with... | For `MICROSERVICES`, require... |
|---|---|---|---|
| Separate deployable per module | One application deployable | One application deployable until extraction ADR is approved | Service deployable inventory |
| Separate DB per module | One database with module-owned tables and tenant isolation | Same, plus extraction data-separation plan | Service-owned data store/schema |
| HTTP/gRPC between internal modules | In-process calls through public `index.ts`/interface | Same until extraction | Network contract with timeout, retries, auth |
| Service mesh/mTLS between internal modules | Not applicable inside one process | Not applicable until extraction | mTLS/service mesh or equivalent if required |
| Per-module scaling | Scale the application as a unit | Scale the application as a unit; extraction trigger documented | Per-service scaling policy |
| Per-module rollback | Whole-application rollback + compatible migrations | Whole-application rollback until extraction | Service rollback plan |
| Circuit breaker between internal modules | Not needed for in-process calls | Not needed until extraction | Required for network dependencies |
| Service discovery | Not applicable | Not applicable until extraction | Registry/DNS discovery design |
| Per-module port assignment | One application port behind gateway | One port until extraction | Service port/gateway mapping |
| Kafka/event sourcing for internal synchronous logic | Use direct public interface for ACID logic; events only for async/projections/integrations | Same until extraction | Event contract and consistency model |

### 32.8 Sub-Task Expansion Rule

Before implementing any task larger than a single isolated fix, the agent must expand the task inside BOT-STATE into verifiable sub-tasks.

Required sub-task categories:

| Category | Required When | Example Sub-task |
|---|---|---|
| Contract | API/event/screen changes | Add/validate OpenAPI path and schema |
| Data | Schema or persistence changes | Add migration + repository test |
| State | Entity lifecycle changes | Add transition + invalid transition test |
| Permission | Protected action | Add RBAC/ABAC/SoD check + denial test |
| Audit | Sensitive action | Add audit event + retention mapping |
| Runtime | External call / async consumer | Add timeout/idempotency/DLQ handling |
| UI | Screen action | Wire button/form/table action to real API and all UI states |
| Evidence | Any implementation | Record commands, outputs, and artifacts in EVIDENCE.md |

No task is complete until every expanded sub-task has a test or documented evidence.

### 32.9 Required Skills Loading Protocol

When the repository contains `.claude/skills/**/SKILL.md`, the BOT-STATE must list the relevant skills before implementation.

```yaml
skills_required:
  - path: .claude/skills/<skill-name>/SKILL.md
    reason: <why this skill applies>
    read_status: unread | read
```

Rules:
- Do not load every skill by default; load only skills relevant to the current scope.
- If a skill conflicts with `CLAUDE.md` or the starter pack, the higher-authority project file wins.
- If a skill assumes a different architecture mode, apply §32.7 before using it.
- Record the loaded skills in BOT-STATE progress log.

### 32.10 SaaS Build-Ready Usage Analysis

Use this starter pack to build a new SaaS app only after the following readiness model is satisfied.

| Layer | Required Output | Why It Matters | Build-Ready Failure Mode |
|---|---|---|---|
| Business/Product | BUSINESS-CONTEXT, PRODUCT-SCOPE, personas, feature map | Prevents building technically correct but commercially wrong product | AI invents use cases and priorities |
| Architecture | BLUEPRINT, architecture mode ADR, module/service inventory | Prevents boundary drift | AI creates wrong deployables, DBs, or services |
| Domain/Data | DATA-MODEL, SHARED-DATA, invariants, lifecycle states | Prevents inconsistent entities | Screens/API cannot agree on truth |
| Flow/Rules | FLOWS, decision rules, state machines | Prevents happy-path-only implementation | Dead buttons and missing error paths |
| Contracts | OpenAPI, event schemas, screen contracts | Prevents frontend/backend mismatch | Contract drift and broken UI actions |
| Security/Privacy | SECURITY, permission matrix, audit map, tenant isolation | Prevents unsafe multi-tenant SaaS | Data leakage, over-permissioned actions |
| Reliability/Ops | SLO, RUNBOOKS, INFRA, DLQ policies | Prevents fragile production behavior | No rollback, no replay, no operational owner |
| AI Execution | CLAUDE.md, BOT-STATE, TASKS, VALIDATION, EVIDENCE | Prevents vibe coding | Agent cannot resume, claims unverifiable completion |
| CI/Gates | Typecheck/lint/test/build/contract scans/forbidden scans | Makes rules enforceable | Rules exist only as prose |

Minimum SaaS build sequence:

1. Complete §§00–09 to define product, ownership, and data truth.
2. Select exactly one architecture mode in §01 and apply the corresponding §10 pack.
3. Complete flows/state/contracts in §§11–13 before writing UI or backend code.
4. Complete security/privacy/tenant isolation in §14 before exposing any multi-tenant route.
5. Complete reliability/deployment basics in §§15–17 before declaring production readiness.
6. Complete RTM, tests, and gates in §§18–19.
7. Create project `CLAUDE.md` using §20 and §32.
8. Create `TASKS.md`, first BOT-STATE, `VALIDATION.md`, and `EVIDENCE.md`.
9. Run §22 scoring and §31 gates.
10. Only then start code generation.

Decision rule:

| Result | Meaning | Action |
|---|---|---|
| GO | Product, architecture, contracts, security, tests, and AI execution controls are complete enough | Start implementation in scoped BOT-STATE slices |
| CONDITIONAL GO | Minor non-blocking gaps exist, no security/contract/ownership blockers | Implement only unaffected slices; record blockers |
| NO-GO | Missing ownership, contracts, state machines, permissions, or validation gates | Do not code; complete documentation first |

---

## 33. Token and Context Efficiency Pack

### 33.1 Purpose

AI coding sessions fail when command output floods context. A SaaS starter pack should define how agents run commands, summarize outputs, and preserve evidence without pasting excessive logs into chat or BOT-STATE.

### 33.2 Command Output Policy

| Output Type | Store Full Output? | Store Summary? | Location |
|---|---:|---:|---|
| Typecheck errors | Yes, if failing | Yes | `docs/evidence/` + BOT-STATE summary |
| Lint errors | Yes, if failing | Yes | `docs/evidence/` + BOT-STATE summary |
| Test failures | Yes | Yes | `docs/evidence/` + BOT-STATE summary |
| Successful test run | Optional | Yes | EVIDENCE.md |
| Build logs | Only if failing | Yes | EVIDENCE.md |
| Git diff | No full diff in BOT-STATE | Yes | Git history + BOT-STATE summary |
| Dependency audit | Yes, if high/critical findings | Yes | EVIDENCE.md + RISK register |

### 33.3 Token-Efficient Command Wrapper

Projects may use a command-output summarizer such as RTK, custom scripts, CI annotations, or log filters. The wrapper is optional; the policy is mandatory.

```yaml
token_efficiency:
  command_wrapper: <rtk | custom-script | ci-summary | none>
  required_for:
    - typecheck
    - lint
    - test
    - build
    - git_diff
  full_output_storage: docs/evidence/
  summary_required_in_bot_state: true
  failure_output_must_include:
    - failing file
    - failing test or command
    - error code
    - first actionable stack frame
    - attempted fix count
```

Rules:
- Summaries must not hide failures.
- Full failure evidence must be stored in repository artifacts, not only in chat.
- Agents must not paste huge logs into BOT-STATE; they must link or reference evidence files.
- Token optimization must never replace validation gates.

---

## 34. API Catalog Governance Pack

### 34.1 Purpose

`openapi/openapi.yaml` remains the canonical executable API contract, but production SaaS systems also need a human-readable governance catalog. The API catalog explains why endpoints exist, who owns them, how they are versioned, what rate limits apply, which operations require idempotency, and how clients should handle errors.

This pack must not duplicate OpenAPI schemas by hand. It records governance metadata and reconciles to OpenAPI.

### 34.2 Required File

- `docs/API-CATALOG.md`

### 34.3 API Catalog Template

```markdown
# API-CATALOG.md — Master API Endpoint Catalog and Contract Governance

## Metadata
| Field | Value |
|---|---|
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| OpenAPI Source | openapi/openapi.yaml |
| Last Reconciled | YYYY-MM-DD |

## 1. API Governance

### 1.1 Versioning Policy
| Area | Rule | Breaking Change? | ADR Required? | Notes |
|---|---|---:|---:|---|
| Path versioning | `/api/v<N>/...` | Yes | Yes | Replace |
| Schema field addition | Additive optional fields allowed | No | No | Replace |
| Enum value addition | Client-impacting | Conditional | Conditional | Replace |
| Error code change | Must be backward-compatible | Yes | Yes | Replace |

### 1.2 Rate Limits by Tier / Actor
| Tier / Actor | req/min | req/hr | Burst | Special Limits | Enforcement Layer |
|---|---:|---:|---:|---|---|

### 1.3 Error Code Catalog
| Error Code | HTTP Status | Retryable | Meaning | Client Action | Owner |
|---|---:|---:|---|---|---|
| `VALIDATION_ERROR` | 400 | No | Request failed schema or business validation | Correct request | Platform |
| `UNAUTHENTICATED` | 401 | No | Missing or invalid identity token | Re-authenticate | Platform |
| `FORBIDDEN` | 403 | No | Authenticated but not authorized | Request permission / stop | Platform |
| `NOT_FOUND` | 404 | No | Resource not visible or does not exist | Stop or refresh | Owning module |
| `CONFLICT` | 409 | Conditional | Version/state/idempotency conflict | Refresh/retry safely | Owning module |
| `RATE_LIMITED` | 429 | Yes | Rate limit exceeded | Back off using retry headers | Platform |
| `INTERNAL_ERROR` | 500 | Conditional | Unexpected server failure | Retry only if operation is idempotent | Platform |

### 1.4 Idempotency Standard
| Operation Class | Idempotency-Key Required? | Cache Window | Conflict Behavior | Retry Safe? |
|---|---:|---|---|---:|
| Create resource | Yes | Replace | Same key + same payload returns original result; different payload returns conflict | Yes |
| State transition | Yes | Replace | Duplicate returns current accepted result if same transition | Yes |
| Read operation | No | N/A | N/A | Yes |
| Delete / cancel | Conditional | Replace | Duplicate returns terminal state | Conditional |

## 2. Endpoint Catalog
| Domain | Method | Path | Operation ID | Owner Module / Service | Auth | Permission | Request Schema | Response Schema | Error Codes | Idempotency | Rate Limit Ref | CT Ref |
|---|---|---|---|---|---|---|---|---|---|---:|---|---|

## 3. Health and Platform Endpoints
| Endpoint | Purpose | Auth | Used By | SLO | Notes |
|---|---|---:|---|---|---|
| `/health/live` | Process liveness | No | Kubernetes / LB | Replace | No dependency checks |
| `/health/ready` | Dependency readiness | No / internal only | Kubernetes / LB | Replace | DB/cache/event dependency checks |
| `/metrics` | Metrics scrape | Internal | Prometheus | Replace | Must not expose tenant data |

## 4. OpenAPI Reconciliation
| Check | Result | Evidence | Action |
|---|---|---|---|
| Every OpenAPI path appears in this catalog | PASS / FAIL | Replace | Replace |
| Every catalog path appears in OpenAPI | PASS / FAIL | Replace | Replace |
| Operation IDs are unique | PASS / FAIL | Replace | Replace |
| Every write declares idempotency rule | PASS / FAIL | Replace | Replace |
| Every endpoint declares owner and permission | PASS / FAIL | Replace | Replace |
```

### 34.4 API Catalog Rules

- `openapi/openapi.yaml` wins on path, method, schema, and response shape.
- `docs/API-CATALOG.md` wins on human governance metadata: owner, rate-limit class, client retry behavior, health endpoint classification, and endpoint family grouping.
- Every write endpoint must declare whether idempotency is required.
- Every endpoint used by a screen must have a `CT Ref` contract test reference.
- A route implemented in code but absent from both OpenAPI and API catalog is a blocker, not a convenience endpoint.

### 34.5 API Catalog Acceptance Criteria

- [ ] Every OpenAPI path has exactly one catalog row.
- [ ] Every catalog row has owner, permission, schemas, error codes, rate-limit reference, and contract-test reference.
- [ ] Every non-idempotent operation is explicitly marked and justified.
- [ ] Health endpoints are separated from business endpoints.
- [ ] OpenAPI parity check is automated in CI or recorded in `EVIDENCE.md`.


---

## 35. Dependency and Coupling Map Pack

### 35.1 Purpose

Module/service dependency rules cannot be enforced from scattered prose. A SaaS product needs one dependency graph that shows synchronous calls, event flows, shared service dependencies, circular dependency resolutions, and settings/configuration cascades.

### 35.2 Required File

- `docs/DEPENDENCY-MAP.md`

### 35.3 Dependency Map Template

```markdown
# DEPENDENCY-MAP.md — Inter-Module / Inter-Service Dependency Graph

## Metadata
| Field | Value |
|---|---|
| Version | Replace |
| Architecture Mode | MICROSERVICES / MODULAR_MONOLITH / EXTRACTION_READY_MONOLITH / SERVERLESS |
| Owner | Replace |
| Last Reconciled | YYYY-MM-DD |

## 1. Dependency Rules
- No internal imports across module/service boundaries.
- Public interfaces are the only allowed in-process dependency path in a modular monolith.
- API/event contracts are the only allowed network dependency path in microservices.
- Shared services must not depend on business modules unless explicitly approved by ADR.
- All synchronous calls must declare timeout, retry, circuit-breaker, fallback, and failure behavior.
- Event consumers must be idempotent and have DLQ/replay behavior.

## 2. Full Dependency Graph
| Caller | Callee | Dependency Type | Purpose | Runtime Path | Criticality | Timeout | Retry | Circuit Breaker | ADR |
|---|---|---|---|---|---|---:|---:|---:|---|

## 3. Event-Flow Dependency Matrix
| Event | Producer | Consumer(s) | Flow Ref | State Impact | Idempotency Store | DLQ Policy | Contract Test Ref |
|---|---|---|---|---|---|---|---|

## 4. Synchronous API / Function Call Dependency Map
| Caller | Callee | API / Function | Purpose | Timeout | Retry | Failure Behavior | CT Ref |
|---|---|---|---|---:|---:|---|---|

## 5. Circular Dependency Resolutions
| Apparent Cycle | Resolution Pattern | Evidence | ADR | Residual Risk |
|---|---|---|---|---|

## 6. Shared Service Dependency Summary
| Shared Service | Consumers | Owns Data? | May Call Business Modules? | Boundary Rule |
|---|---|---:|---:|---|

## 7. Settings / Configuration Cascade Dependencies
| Setting Key | Owner | Consumers | Expected Cascade | Preview Required? | Risk | Test Ref |
|---|---|---|---|---:|---|---|
```

### 35.4 Dependency Rules by Architecture Mode

| Rule | Microservices | Modular Monolith | Extraction-Ready Monolith | Serverless |
|---|---|---|---|---|
| Internal imports | Not applicable across services | Only via module `index.ts` | Only via module `index.ts` | Not applicable across functions |
| Sync dependency evidence | API call map | Public interface map | Public interface map + extraction note | Function/API dependency map |
| Async dependency evidence | Event matrix | Internal event/outbox matrix | Internal/external event matrix | Event trigger matrix |
| Circular dependency treatment | Split service / introduce event / facade | Move to shared pure utility or public interface | Resolve before extraction | Split trigger or introduce orchestrator |
| Critical dependency controls | Timeout + circuit breaker + retry policy | Transaction boundary + failure behavior | Both current and target-state controls | Retry/DLQ + idempotency |

### 35.5 Dependency Acceptance Criteria

- [ ] Every cross-boundary call appears in the dependency map.
- [ ] Every dependency has owner, purpose, runtime path, failure behavior, and test reference.
- [ ] Every event dependency maps to `SHARED-EVENTS.md`.
- [ ] Every synchronous dependency has timeout and retry/circuit-breaker policy where applicable.
- [ ] Every settings cascade has a preview rule or explicit N/A rationale.
- [ ] No unresolved circular dependencies remain.


---

## 36. Tenant Isolation and RLS Registry Pack

### 36.1 Purpose

For multi-tenant SaaS, tenant isolation must be proven table-by-table and flow-by-flow. A generic statement in `SECURITY.md` is not enough. This pack requires a registry of every tenant-scoped table, the isolation key, RLS status, exceptions, and automated cross-tenant probe tests.

### 36.2 Required File

- `docs/RLS-TABLE-REGISTRY.md`

### 36.3 RLS Registry Template

```markdown
# RLS-TABLE-REGISTRY.md — Row-Level Security Table Enumeration

## Metadata
| Field | Value |
|---|---|
| Version | Replace |
| Database | Replace |
| Owner | Replace |
| Last Verified | YYYY-MM-DD |

## 1. RLS Policy Standard

Use the project-specific SQL dialect and tenant context mechanism. Example pattern:

~~~sql
ALTER TABLE <table_name> ENABLE ROW LEVEL SECURITY;
ALTER TABLE <table_name> FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON <table_name>
  USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid);
~~~

## 2. Governed Entity Tables
| Module / Service | Table | Tenant Key | RLS Enabled | Forced RLS | Policy Name | Cross-Tenant Probe Test | Exception? | Notes |
|---|---|---|---:|---:|---|---|---:|---|

## 3. Tables Exempt from Tenant RLS
| Table | Reason | Data Classification | Compensating Control | ADR | Owner | Review Date |
|---|---|---|---|---|---|---|

## 4. Special Immutability / Integrity Constraints
| Table | Constraint | Invariant Ref | Enforcement Layer | Test Ref |
|---|---|---|---|---|

## 5. Isolation Test Catalog
| Test ID | Table / Route / Event | Scenario | Expected Result | Automation Level | Evidence |
|---|---|---|---|---|---|

## 6. RLS Application Checklist
- [ ] Every tenant-scoped table has RLS enabled and forced.
- [ ] Every tenant-scoped query sets tenant context before access.
- [ ] Every table exemption has ADR and compensating controls.
- [ ] Cross-tenant read/write probe tests pass.
- [ ] Admin/operator access paths are separately governed and audited.
```

### 36.4 Tenant Isolation Layers

| Layer | Required Evidence |
|---|---|
| API | Tenant context extraction, authorization guard, route tests |
| Database | RLS registry, migrations, cross-tenant probe tests |
| Cache | Tenant-prefixed keys, cache purge policy, no cross-tenant shared values |
| Events | Tenant ID in envelope, consumer validation, DLQ privacy rules |
| Search / Analytics | Tenant-filtered indexes or separate index strategy, query tests |
| Logs / Telemetry | No sensitive payload leakage, tenant-safe correlation IDs |
| Operator Plane | Break-glass, audit, SoD, scoped support access |

### 36.5 RLS Acceptance Criteria

- [ ] No persistent tenant-scoped table is missing from the registry.
- [ ] Every exemption has ADR, owner, review date, and compensating control.
- [ ] Cross-tenant probe tests are part of CI or release gates.
- [ ] Tenant-isolation failures are treated as P0 security blockers.
- [ ] Security documentation and RLS registry agree.


---

## 37. Screen Reconciliation and Drift Report Pack

### 37.1 Purpose

Screen contracts are not enough unless they are reconciled against OpenAPI, permissions, events, and implementation status. This pack turns reconciliation into a repeatable audit artifact.

### 37.2 Required File

- `docs/SCR-RECONCILIATION-REPORT.md`

### 37.3 Reconciliation Report Template

```markdown
# SCR-RECONCILIATION-REPORT.md

## Metadata
| Field | Value |
|---|---|
| Version | Replace |
| Screen Map Source | docs/SCREEN-MAP.md |
| Screen Source | docs/screens/ |
| OpenAPI Source | openapi/openapi.yaml |
| Permission Source | docs/SECURITY.md |
| Reconciled By | Replace |
| Date | YYYY-MM-DD |

## 1. Executive Summary
| Area | Count | Status | Notes |
|---|---:|---|---|
| Screens in SCREEN-MAP | 0 | PASS / FAIL | Replace |
| Screens reviewed | 0 | PASS / FAIL | Replace |
| Screens missing SCR contract | 0 | PASS / FAIL | Replace |
| Screens with no API calls | 0 | PASS / REVIEW | Replace |
| Missing OpenAPI paths | 0 | PASS / FAIL | Replace |
| Method mismatches | 0 | PASS / FAIL | Replace |
| Schema mismatches | 0 | PASS / FAIL | Replace |
| Permission mismatches | 0 | PASS / FAIL | Replace |
| Dead actions | 0 | PASS / FAIL | Replace |

## 2. Scope
| Screen Range | Source Folder | OpenAPI Source | Commit / Version | Date |
|---|---|---|---|---|

## 3. SCREEN-MAP Coverage
| Screen ID | Route | Owning MFE / Module | SCR Contract Exists? | In MFE-MAP? | In DATA-MAP? | Status | Action |
|---|---|---|---:|---:|---:|---|---|

## 4. Screens with No API Calls
| SCR | Reason | Valid? | Action |
|---|---|---:|---|

## 5. Drift Items

### 5.1 HTTP Method Mismatches
| SCR | Screen Documents | Canonical OpenAPI | Required Action | Owner |
|---|---|---|---|---|

### 5.2 Path Prefix Mismatch
| SCR | Screen Path | OpenAPI Path | Required Action | Owner |
|---|---|---|---|---|

### 5.3 Path Name / Parameter / Notation Drift
| SCR | Drift Type | Screen Value | Canonical Value | Required Action |
|---|---|---|---|---|

### 5.4 Permission / Audit Drift
| SCR | Action | Screen Permission | SECURITY.md Permission | Required Action |
|---|---|---|---|---|

## 6. Missing Items
| SCR | Missing API / Schema / Permission | Business Impact | INP Ref | Owner |
|---|---|---|---|---|

## 7. New INPUTS-NEEDED Entries
| INP | Source SCR | Missing Fact | Impacted Gate | Owner |
|---|---|---|---|---|

## 8. SCR-by-SCR Status
| SCR | Screen Name | API Status | Permission Status | UI State Status | Verdict | Notes |
|---|---|---|---|---|---|---|

## 9. Recommended Actions
### Immediate Documentation Fixes
| Action | Owner | Due | Evidence |
|---|---|---|---|

### Contract Updates Needed
| Contract Gap | Required Source Update | ADR Needed? | Owner |
|---|---|---:|---|

### Automation / CI Gates
| Gate | Current Status | Target | Owner |
|---|---|---|---|
```

### 37.4 Dead-Action Sweep Rule

A frontend action is dead if it is visible to a user but lacks one of the following:

- API call, event emission, navigation target, or explicitly documented local-only behavior.
- Permission rule.
- Error behavior.
- Test reference.

Dead actions block implementation readiness. Hiding the action is not a fix unless the product decision is recorded.

### 37.5 Reconciliation Acceptance Criteria

- [ ] Every `SCREEN-MAP.md` row has a reconciliation row.
- [ ] Every screen contract has a reconciliation row.
- [ ] Every visible action maps to API/event/navigation/local behavior.
- [ ] Every endpoint referenced by a screen exists in OpenAPI.
- [ ] Every permission-sensitive action maps to `SECURITY.md`.
- [ ] Every drift item has owner, action, and target date.
- [ ] CI includes OpenAPI route parity and dead-action sweep where frontend exists.


---

## 38. Implementation Readiness Audit Pack

### 38.1 Purpose

A starter pack can still fail if teams declare readiness based on volume instead of coherence. This pack defines a `VIBE-REVIEW` report that classifies blockers before AI-assisted coding begins.

### 38.2 Required File

- `docs/VIBE-REVIEW-<YYYYMMDD>.md`

### 38.3 Finding Severity Model

| Severity | Meaning | Coding Allowed? |
|---|---|---:|
| BLOCKER | Missing/contradictory contract, ownership, permission, state machine, tenant-isolation, or build gate that can cause wrong implementation | No |
| HIGH | Serious gap likely to produce rework, security weakness, or cross-module drift | Only unaffected slices |
| MEDIUM | Important completeness gap with bounded impact | Yes with tracked remediation |
| LOW | Hygiene, clarity, or documentation polish | Yes |

### 38.4 VIBE Review Template

```markdown
# VIBE-REVIEW-<YYYYMMDD>.md — Implementation Readiness Audit

## 1. Executive Verdict
| Field | Value |
|---|---|
| Product / Project | Replace |
| Architecture Mode | Replace |
| Review Date | YYYY-MM-DD |
| Reviewer | Replace |
| Verdict | GO / CONDITIONAL GO / NO-GO |
| Reason | Replace |

## 2. Scope Reviewed
| Source | Version / Commit | Reviewed? | Notes |
|---|---|---:|---|

## 3. Findings Summary
| Severity | Count | Coding Impact |
|---|---:|---|
| BLOCKER | 0 | Replace |
| HIGH | 0 | Replace |
| MEDIUM | 0 | Replace |
| LOW | 0 | Replace |

## 4. Findings Register
| Finding ID | Severity | Area | Description | Impact | Required Fix | Owner | Evidence |
|---|---|---|---|---|---|---|---|

## 5. Build-Readiness Gate Results
| Gate | Score / Result | Pass? | Evidence |
|---|---|---:|---|
| Blueprint gate | Replace | Yes / No | Replace |
| Sprint gate | Replace | Yes / No | Replace |
| Contract parity | Replace | Yes / No | Replace |
| Tenant isolation | Replace | Yes / No | Replace |
| Screen reconciliation | Replace | Yes / No | Replace |
| Testing strategy | Replace | Yes / No | Replace |

## 6. Allowed Implementation Slices
| Slice | Allowed? | Conditions | Blocked Areas |
|---|---:|---|---|

## 7. Remediation Plan
| Fix ID | Priority | Action | Owner | Target Date | Gate Unblocked |
|---|---|---|---|---|---|

## 8. Final Decision
- Verdict:
- Required approvals:
- Next BOT-STATE allowed:
```

### 38.5 Audit Rules

- No-GO if OpenAPI, screen contracts, permissions, or data ownership are materially inconsistent.
- No-GO if multi-tenant isolation is claimed but no table/route/event evidence exists.
- Conditional GO must name the exact slices allowed and exact slices blocked.
- A finding cannot be closed by saying “deferred.” It must be fixed, blocked, explicitly out of scope by DEC, or moved to a later release with owner and risk acceptance.


---

## 39. Frontend Runtime and MFE Governance Pack

### 39.1 Purpose

Frontend architecture creates production risk when shell routing, remote manifests, capability flags, shared UI components, and cross-MFE events are undocumented. This pack is required for Module Federation, micro-frontends, plugin-style frontend modules, or large SPA shells.

### 39.2 Required File

- `docs/MFE-MAP.md`

### 39.3 MFE Map Template

```markdown
# MFE-MAP.md — Frontend Runtime and Module Federation Governance

## Metadata
| Field | Value |
|---|---|
| Frontend Architecture | SPA / MFE / Module Federation / Other |
| Shell App | Replace |
| Owner | Replace |
| Last Updated | YYYY-MM-DD |

## 1. Deployment Topology
| App / Remote | Runtime URL | Build Unit | Owner | Environment | Notes |
|---|---|---|---|---|---|

## 2. Shell Route Composition
| Route | Owning MFE / Module | SCREEN-MAP ID | Screen Contract | Capability Flag | Auth Required | Fallback |
|---|---|---|---|---|---:|---|

## 3. Capability Flag Contract
| Capability | Source API | Used By | Fail Closed? | Default | Notes |
|---|---|---|---:|---|---|

## 4. MFE Remote Entry Points
| MFE | Remote Name | Dev Port | Prod URL | Exposed Module | Health Check | Owner |
|---|---|---:|---|---|---|---|

## 5. Shared UI Library
| Component / Token | Owner | Stability | Used By | Storybook Required? | Accessibility Test? |
|---|---|---|---|---:|---:|

## 6. Cross-MFE Event Bus
| Event | Producer | Consumer(s) | Payload | Purpose | Version | Test Ref |
|---|---|---|---|---|---|---|

## 7. Runtime Manifest
| Environment | Manifest URL | Remote Resolution Rule | Cache Policy | Rollback Rule |
|---|---|---|---|---|

## 8. Frontend Build and Deployment Pipeline
| Build Unit | Trigger | Tests | Artifact | Deployment Target | Rollback |
|---|---|---|---|---|---|

## 9. Settings / Admin Navigation Zones
| Zone | Route Prefix | Persona | Screens | Capability | Notes |
|---|---|---|---|---|---|

## 10. CI Enforcement Rules
- [ ] Shell routes map to `SCREEN-MAP.md` and screen contracts.
- [ ] Remote manifests validate before deployment.
- [ ] Missing capability flags fail closed.
- [ ] Shared UI components have accessibility and interaction tests.
- [ ] Cross-MFE events are versioned and tested.
```

### 39.4 Frontend Runtime Rules

- MFEs call only public API routes, not internal backend module paths.
- Shell renders from capability flags; it must not reimplement entitlement logic.
- Remote loading must have fallback states and rollback plan.
- Shared UI components must not embed business logic.
- Cross-MFE events must use versioned payload contracts.
- Frontend build success is not enough: dead-action sweep, accessibility, route-to-screen mapping, and API parity must pass.


---

## 40. Contract, Security, Accessibility, Regression, and Chaos Testing Pack

### 40.1 Purpose

Testing must be planned as a production control, not an afterthought. This pack strengthens §19 by requiring contract-test pairs, security tests, chaos experiments, UI interaction tests, and CI gate mapping.

### 40.2 Required File

- `docs/TESTING-STRATEGY.md`

### 40.3 Testing Strategy Template

```markdown
# TESTING-STRATEGY.md — Contract Tests, Security Tests, Regression Gates, and Chaos Experiments

## Metadata
| Field | Value |
|---|---|
| Version | Replace |
| Owner | Replace |
| CI Source | Replace |
| Last Updated | YYYY-MM-DD |

## 1. Contract Test Pairs
| CT ID | Contract Source | Endpoint / Event / Screen | Test File | Positive Case | Negative Case | Owner |
|---|---|---|---|---|---|---|

## 2. Security Test Requirements
| Test ID | Control / Risk | Scenario | Expected Result | Automation Level | Evidence |
|---|---|---|---|---|---|
| SEC-AUTH-001 | Route auth | Unauthenticated request to protected route | 401 | Automated | Replace |
| SEC-AUTHZ-001 | Authorization | Authenticated user lacks permission | 403 | Automated | Replace |
| SEC-TENANT-001 | Tenant isolation | Tenant A attempts Tenant B data access | Denied / empty | Automated | Replace |
| SEC-AUDIT-001 | Audit logging | Sensitive action performed | Audit event recorded | Automated | Replace |

## 3. Chaos Experiment Catalog
| Experiment ID | Failure Injected | Target | Blast Radius | Expected Behavior | Rollback / Stop Condition |
|---|---|---|---|---|---|
| CH-DB-001 | DB unavailable | API write path | Dev/stage only | Fails gracefully; no partial write | Restore DB |
| CH-KAFKA-001 | Event broker unavailable | Event producer | Dev/stage only | Outbox queues; no data loss | Restore broker |
| CH-CACHE-001 | Cache unavailable | Read path | Dev/stage only | Fallback to DB or safe error | Restore cache |

## 4. UI / Storybook Interaction Tests
| Component / Screen | Story Required | Interaction Test | Accessibility Test | Dead Action Check |
|---|---:|---:|---:|---:|

## 5. Regression Gates
| Gate | Test File / Command | Blocks Merge? | Evidence Location |
|---|---|---:|---|
| Auth chain | Replace | Yes | EVIDENCE.md |
| OpenAPI route parity | Replace | Yes | EVIDENCE.md |
| Dead-action sweep | Replace | Yes | EVIDENCE.md |
| RLS cross-tenant probes | Replace | Yes | EVIDENCE.md |
| Event idempotency | Replace | Yes | EVIDENCE.md |

## 6. CI Pipeline Flow
| Stage | Command | Required? | Failure Action |
|---|---|---:|---|
| Typecheck | Replace | Yes | Block |
| Lint | Replace | Yes | Block |
| Unit tests | Replace | Yes | Block |
| Contract tests | Replace | Yes | Block |
| Security tests | Replace | Yes | Block |
| Build | Replace | Yes | Block |
| E2E smoke | Replace | Conditional | Block release |
| Chaos | Replace | Conditional | Block production promotion |

## 7. Testing Decision Rules
- Every OpenAPI endpoint has at least one contract test.
- Every event has producer and consumer contract tests.
- Every permission-sensitive action has authz tests.
- Every tenant-scoped table/route has isolation tests.
- Every critical workflow has happy path, error path, and invalid state-transition tests.
- Every frontend action has an interaction test or documented N/A rationale.
```

### 40.4 Testing Acceptance Criteria

- [ ] Contract-test pairs cover every API, event, and critical screen.
- [ ] Security tests cover authentication, authorization, tenant isolation, input validation, audit logging, and secrets handling.
- [ ] Chaos experiments exist for critical dependencies before production deployment.
- [ ] UI actions are covered by interaction tests or dead-action sweep.
- [ ] CI stages are mapped to evidence artifacts.


---

## 41. Canonical Flow Registry Pack

### 41.1 Purpose

When projects grow, flow IDs drift. Teams create duplicate flows, late additions, aliases, or module-local IDs that later collide. This pack creates a registry that controls flow ID assignment and mapping.

### 41.2 Required File

- `docs/CANONICAL-FLOWS.md`

### 41.3 Canonical Flow Registry Template

```markdown
# CANONICAL-FLOWS.md — Flow ID Registry

## Metadata
| Field | Value |
|---|---|
| Version | Replace |
| Owner | Replace |
| Last Updated | YYYY-MM-DD |

## 1. Canonical Flow Count
| Range | Purpose | Count | Notes |
|---|---|---:|---|
| F-001–F-099 | Core product flows | Replace | Replace |
| F-100–F-199 | Admin / platform flows | Replace | Replace |
| F-200–F-299 | Integration / automation flows | Replace | Replace |

## 2. Flow Ownership by Module / Service
| Flow ID | Flow Name | Owner | Source Document | API/Event Refs | Screen Refs | Status |
|---|---|---|---|---|---|---|

## 3. Late-Canonical Flows
| Flow ID | Date Added | Reason Added Late | Impacted Docs | DEC / ADR |
|---|---|---|---|---|

## 4. Legacy / Local Flow Alias Mapping
| Legacy ID | Canonical ID | Reason | Updated In | Notes |
|---|---|---|---|---|

## 5. Flow Retirement Register
| Flow ID | Retired? | Replacement | DEC | Notes |
|---|---:|---|---|---|
```

### 41.4 Flow Registry Rules

- `docs/FLOWS.md` contains full flow detail; `docs/CANONICAL-FLOWS.md` controls ID uniqueness and ownership.
- New flow IDs require checking the registry first.
- Local/module flow IDs must be mapped to canonical IDs before implementation.
- Retired flows are not deleted silently; they are marked retired with replacement or decision reference.


---

## 42. Bot Skills and Agent Work Allocation Pack

### 42.1 Purpose

The project `CLAUDE.md` defines how an agent starts and behaves. `BOT-SKILLS-MAP.md` defines which skills an agent must load for each task, module, phase, or frontend slice. This prevents generic AI sessions from implementing specialized work without reading the right domain rules.

### 42.2 Required File

- `docs/BOT-SKILLS-MAP.md` when the project uses multiple agents, multiple model tiers, or specialist skills.

### 42.3 Bot Skills Map Template

```markdown
# BOT-SKILLS-MAP.md — Bot Skills Assignment

## 1. Core Skills — Every Bot Loads These
| Skill | Path | Required? | Purpose |
|---|---|---:|---|
| core-project-rules | .claude/skills/core/SKILL.md | Yes | Project-wide rules |
| api-contracts | .claude/skills/api/SKILL.md | Yes | OpenAPI and contract parity |
| testing-gates | .claude/skills/testing/SKILL.md | Yes | Typecheck/lint/test/build gates |

## 2. Phase / Task Skill Map
| Phase / Task | Model Tier | Skills Required | Docs Required | Gates Required | Notes |
|---|---|---|---|---|---|

## 3. Module / Service Bot Assignments
| Module / Service | Bot Type | Skills | Scope Boundary | Forbidden Files | Required Evidence |
|---|---|---|---|---|---|

## 4. Frontend Bot Assignments
| MFE / Screen Range | Skills | Required Contracts | Gates | Notes |
|---|---|---|---|---|

## 5. QA / Gates Bot
| Responsibility | Required Inputs | Commands | Output |
|---|---|---|---|

## 6. Skill Retirement / Replacement
| Retired Skill | Replacement | Reason | Effective Date |
|---|---|---|---|
```

### 42.4 Agent Allocation Rules

- Every BOT-STATE must list skills to load.
- A bot must not implement a slice if a required skill file is missing or unreadable.
- Specialist skills are mandatory for security, auth, tenant isolation, frontend runtime, eventing, migrations, and release gates.
- Skill maps must not override canonical specs; they only tell the agent how to perform work safely.


---

## 43. Developer Onboarding and Day-One Pack

### 43.1 Purpose

A build-ready SaaS pack should make a new human engineer or AI agent productive without tribal knowledge. `ONBOARDING.md` explains setup, architecture, invariants, local commands, testing, and how to add new modules safely.

### 43.2 Required File

- `docs/ONBOARDING.md` recommended for every team build; required when more than one engineer/agent will contribute.

### 43.3 Onboarding Template

```markdown
# ONBOARDING.md — Day-One Developer Guide

## 1. Prerequisites
| Tool | Version | Install Notes | Verification Command |
|---|---|---|---|

## 2. Environment Setup
| Step | Command | Expected Result | Troubleshooting |
|---|---|---|---|

## 3. Architecture in 60 Seconds
- Architecture mode:
- Deployment model:
- Data ownership rule:
- API/event contract rule:
- Tenant isolation rule:

## 4. Module / Service Structure Convention
| Path | Purpose | Allowed Dependencies | Notes |
|---|---|---|---|

## 5. Key Invariants Every Developer Must Know
| Invariant | Why It Exists | Where Enforced | Test Ref |
|---|---|---|---|

## 6. Settings / Configuration Consumption Pattern
| Setting Type | Owner | Access Pattern | Audit Required? |
|---|---|---|---:|

## 7. Operator / Admin Access Model
| Persona | Access Path | Approval | Audit | Restrictions |
|---|---|---|---|---|

## 8. Running Tests
| Purpose | Command | Expected Result |
|---|---|---|

## 9. Adding a New Module / Service
1. Add/update blueprint.
2. Add data ownership entries.
3. Add API/event contracts.
4. Add dependency map entries.
5. Add screen contracts if UI exists.
6. Add tests and RTM rows.
7. Update BOT-SKILLS-MAP if specialist work is required.

## 10. Key File Reference
| Need | File |
|---|---|
| API contract | openapi/openapi.yaml |
| Data ownership | docs/shared/SHARED-DATA.md |
| Event ownership | docs/shared/SHARED-EVENTS.md |
| Build gates | VALIDATION.md |
| AI session state | docs/state/BOT-*.md |
```

### 43.4 Onboarding Acceptance Criteria

- [ ] A new contributor can run the system locally using only documented steps.
- [ ] The architecture mode and boundary rules are understandable in under one page.
- [ ] The guide points to canonical specs instead of duplicating them.
- [ ] Adding a new module/service has a documented checklist.


---

## 44. External Automation Governance Pack

### 44.1 Purpose

External automation platforms such as n8n, schedulers, integration bots, or workflow tools can become ungoverned backdoors if they access databases directly or bypass approvals. This pack generalizes the automation boundary pattern.

### 44.2 Required File

- `docs/INFRA-AUTOMATION.md` when external automation exists.

### 44.3 Automation Governance Template

```markdown
# INFRA-AUTOMATION.md — External Automation Governance

## Metadata
| Field | Value |
|---|---|
| Automation Platform(s) | Replace |
| Owner | Replace |
| Last Reviewed | YYYY-MM-DD |

## 1. Purpose and Scope
| Automation Use Case | In Scope? | Notes |
|---|---:|---|

## 2. Deployment Architecture
| Component | Runtime | Network Zone | Data Store | Owner |
|---|---|---|---|---|

## 3. Integration Points
| Direction | Source | Target | Protocol | Auth | Data Classification |
|---|---|---|---|---|---|

## 4. Service Account and RBAC
| Service Account | Roles / Permissions | Token Type | Rotation | Owner | Audit |
|---|---|---|---|---|---|

## 5. Governance Boundary
| Automation May | Automation Must Not |
|---|---|
| Call public APIs through gateway | Access application database directly |
| Create low-risk notifications/tasks within permission | Bypass approval, SoD, tenant isolation, or state machines |
| Trigger approved workflows | Modify policy, roles, entitlements, or operator controls without explicit contract |
| Read allowed data via service-account permissions | Use human admin credentials |

## 6. Workflow Template Registry
| Workflow | Trigger | API Calls | Permission | Failure Behavior | Audit Event | Owner |
|---|---|---|---|---|---|---|

## 7. Gateway / Ingress Rules
| Route | Source | Auth | Rate Limit | Validation | Notes |
|---|---|---|---|---|---|

## 8. Monitoring and Observability
| Signal | Source | Alert Threshold | Runbook |
|---|---|---|---|

## 9. Security Controls
| Control | Requirement | Evidence |
|---|---|---|
| Credential storage | Managed secret store only | Replace |
| Network isolation | Least-access path | Replace |
| Workflow code review | Required for production workflows | Replace |
| Audit logging | Every state-changing API call logged | Replace |
| Replay protection | Idempotency key or event ID required | Replace |

## 10. Validation Checklist
- [ ] No workflow uses direct DB access.
- [ ] Service accounts are least-privilege and rotated.
- [ ] All workflow calls go through public APIs / gateway.
- [ ] Approval and SoD workflows cannot be bypassed.
- [ ] Failures generate observable alerts and are replay-safe.
```

### 44.4 Automation Acceptance Criteria

- [ ] Automation boundaries are documented before implementation.
- [ ] Every workflow has owner, trigger, permissions, and audit behavior.
- [ ] External automation cannot modify state machines without public API contracts.
- [ ] Service account tokens have rotation and revocation procedures.
- [ ] Gateway and rate-limit rules exist for inbound/outbound automation paths.


---

## 45. Operational Maturity Pack

### 45.1 Purpose

Runbooks must cover more than generic outages. Production SaaS needs rotation procedures, incident learning, escalation paths, freshness/lag recovery, DLQ replay, and evidence capture.

### 45.2 Required Files

- `docs/RUNBOOKS.md`
- `docs/cert-rotation.md`
- `docs/post-mortem-template.md`

### 45.3 Certificate / Key / Secret Rotation Template

```markdown
# cert-rotation.md — Certificate, Key, and Secret Rotation Runbook

## Certificate / Key / Secret Inventory and SLA
| Item | Type | Owner | Validity / Rotation Cycle | Alert Threshold | Storage Location |
|---|---|---|---|---|---|

## 1. Public / Tenant-Facing TLS Certificate Rotation
### Pre-Rotation Checklist
- [ ] New certificate includes required SANs.
- [ ] Chain validates to trusted CA.
- [ ] Private key is protected and never committed.
- [ ] Rollback certificate is available.

### Rotation Steps
| Step | Action | Owner | Evidence |
|---:|---|---|---|

### Rollback
| Condition | Action | Owner |
|---|---|---|

## 2. Internal / Operator Certificate Rotation
| Step | Action | Evidence |
|---:|---|---|

## 3. JWT Signing Key Rotation
| Step | Action | Evidence |
|---:|---|---|
| 1 | Publish new key while keeping old key valid | Replace |
| 2 | Issue new tokens with new key | Replace |
| 3 | Monitor validation success | Replace |
| 4 | Retire old key after token TTL window | Replace |

## 4. Connector Credential Rotation
| Connector | Rotation Method | Downtime? | Rollback | Owner |
|---|---|---:|---|---|

## 5. Monitoring and Alerting
| Signal | Alert Threshold | Owner | Runbook |
|---|---|---|---|

## 6. Annual / Periodic CA Review
| CA / Trust Anchor | Review Date | Expiry | Action |
|---|---|---|---|
```

### 45.4 Post-Mortem Template

```markdown
# Post-Mortem Template

## Instructions
Use this for Sev-1/Sev-2 incidents, security incidents, repeated Sev-3 incidents, failed releases, or material customer-impacting events. The objective is learning and correction, not blame.

## 1. Incident Summary [REQUIRED]
| Field | Value |
|---|---|
| Incident ID | Replace |
| Severity | Sev-1 / Sev-2 / Sev-3 |
| Start Time | Replace |
| Detection Time | Replace |
| Resolution Time | Replace |
| Customer Impact | Replace |
| Regulatory Impact | Replace |
| Owner | Replace |

## 2. Timeline [REQUIRED]
| Time | Event | Source / Evidence |
|---|---|---|

## 3. Root Cause Analysis [REQUIRED]
### Immediate Cause
Replace.

### Contributing Factors
Replace.

### Root Cause
Replace.

## 4. Impact Assessment [REQUIRED]
| Impact Area | Details | Evidence |
|---|---|---|

## 5. Regulatory and Customer Notifications [IF APPLICABLE]
| Notification | Required? | Deadline | Sent? | Evidence |
|---|---:|---|---:|---|

## 6. Corrective Actions [REQUIRED]
| Action | Owner | Priority | Due Date | Verification Evidence |
|---|---|---|---|---|

## 7. Lessons Learned [REQUIRED]
### What Went Well
Replace.

### What Could Have Been Better
Replace.

### Runbook / Process Updates
Replace.

## 8. Detection and Monitoring Gaps [IF APPLICABLE]
| Gap | Required Signal | Owner | Target Date |
|---|---|---|---|

## 9. Approval and Distribution
| Role | Name | Approval Date |
|---|---|---|
```

### 45.5 Runbook Maturity Requirements

Every operational playbook must include:

| Requirement | Description |
|---|---|
| Severity and trigger | What alert or event invokes the playbook |
| L1/L2/L3 steps | Clear escalation by time and capability |
| Commands | Exact commands where safe and applicable |
| Expected results | What good output looks like |
| Rollback / stop condition | When to stop and escalate |
| Customer/regulatory impact | When notification assessment starts |
| Evidence capture | Logs, metrics, screenshots, tickets, EVD refs |
| Resolution criteria | How to declare recovery |
| Follow-up | Post-mortem, permanent fix, and owner |

### 45.6 Operational Acceptance Criteria

- [ ] Every SLO alert maps to a runbook.
- [ ] Every critical event/queue/DLQ has replay and recovery instructions.
- [ ] Rotation runbooks exist for TLS certificates, JWT keys, secrets, and connector credentials.
- [ ] Post-mortem template exists and is required for severe/repeated incidents.
- [ ] Evidence is captured in `EVIDENCE.md` or `docs/evidence/`.


---

## 46. Settings and Admin Surface Governance Pack

### 46.1 Purpose

Settings screens often control high-risk behavior: authentication, data retention, workflow approvals, notifications, data residency, API tokens, integrations, and permissions. Treating settings as normal forms is weak. This pack requires business, GRC/security, and UX analysis for admin/settings surfaces.

### 46.2 Required File

- `docs/SETTINGS-ANALYSIS.md` when the product has admin/settings screens.

### 46.3 Settings Analysis Template

```markdown
# SETTINGS-ANALYSIS.md — Admin and Settings Surface Review

## Metadata
| Field | Value |
|---|---|
| Scope | Replace |
| Reviewer Roles | Business Analyst / Security / GRC / UX / Engineering |
| Date | YYYY-MM-DD |
| Source Screens | Replace |

## 1. Settings Inventory
| Setting / Screen | Persona | Risk Tier | Owner | Persistence | Audit Required | Preview Required |
|---|---|---|---|---|---:|---:|

## 2. Business Analysis Findings
| Finding ID | Severity | Screen / Setting | Issue | Business Impact | Recommendation |
|---|---|---|---|---|---|

## 3. Security / GRC Findings
| Finding ID | Severity | Control Area | Issue | Risk | Required Control | Evidence |
|---|---|---|---|---|---|---|

## 4. UI / UX Findings
| Finding ID | Severity | Screen / Pattern | Issue | User Impact | Recommendation |
|---|---|---|---|---|---|

## 5. Settings Change Governance
| Setting | Requires Approval? | SoD Required? | Audit Event | Cascade Preview | Rollback |
|---|---:|---:|---|---:|---|

## 6. Blast-Radius Preview Requirements
| Setting | Impact Areas | Preview Data Required | Blocking Risk? |
|---|---|---|---:|

## 7. Prioritized Resolution Plan
| Fix ID | Priority | Finding(s) | Action | Owner | Target Date | Status |
|---|---|---|---|---|---|---|
```

### 46.4 Settings Governance Rules

- Security-critical settings require audit logging and role/permission checks.
- High-impact settings require cascade preview before save.
- Settings changes that affect approvals, entitlements, data residency, retention, authentication, or audit routing require SoD/four-eye review unless a documented exception exists.
- API tokens and service accounts must support least privilege, expiry, rotation, and recertification.
- Personal settings must not override tenant security policy.
- Every settings screen must show success, failure, pending, and rollback behavior where applicable.

### 46.5 Settings Acceptance Criteria

- [ ] Every admin/settings screen has owner, persona, permission, and audit event.
- [ ] High-risk settings have preview and rollback behavior.
- [ ] Security-critical settings have SoD or documented exception.
- [ ] Settings persistence and consumption patterns are documented.
- [ ] UI reflects async processing and validation outcomes.


---

## 47. v2.3 SaaS Registry and Reconciliation Gate

### 47.1 Purpose

v2.3 adds a registry/reconciliation layer. This gate is not a replacement for §22 or §31; it is an overlay for SaaS products where documentation volume can hide drift.

### 47.2 v2.3 Gate Dimensions

| Dimension | Evidence | Max Score |
|---|---|---:|
| API catalog and OpenAPI parity | `API-CATALOG.md`, OpenAPI route parity evidence | 15 |
| Dependency/coupling map | `DEPENDENCY-MAP.md`, circular dependency evidence | 15 |
| Tenant isolation/RLS registry | `RLS-TABLE-REGISTRY.md`, cross-tenant probe tests | 20 |
| Screen/API/permission reconciliation | `SCR-RECONCILIATION-REPORT.md` | 15 |
| Testing strategy depth | `TESTING-STRATEGY.md`, CT/security/chaos gate map | 15 |
| Frontend runtime governance | `MFE-MAP.md` or N/A with rationale | 10 |
| Operations maturity | RUNBOOKS, rotation, post-mortem templates | 10 |

Total: 100.

### 47.3 v2.3 Gate Thresholds

| Score | Result | Meaning | Action |
|---:|---|---|---|
| 85–100 | GO | Registry and reconciliation controls are strong | AI-assisted implementation may proceed |
| 70–84 | CONDITIONAL GO | Some gaps exist but can be bounded | Implement only unaffected slices; track gaps |
| <70 | NO-GO | Drift/isolation/testing/ops risk too high | Fix documentation and gates before coding |

### 47.4 Automatic NO-GO Conditions

Regardless of score, the result is NO-GO if any of these exist:

- Missing OpenAPI for endpoints needed by in-scope screens.
- Missing data owner for persistent entities.
- Missing tenant-isolation evidence for multi-tenant data.
- Missing permission model for privileged/sensitive actions.
- Unresolved circular dependency in target implementation slice.
- No contract tests for critical write endpoints.
- No rollback or runbook for critical production deployment paths.
- Any production path contains mocks, placeholders, dead code, hidden TODOs, or unapproved stubs.

### 47.5 v2.3 Starter Pack Adoption Sequence

| Step | Action | Output |
|---:|---|---|
| 1 | Keep v2.2 foundation sections §§00–33 | Baseline anti-vibe pack |
| 2 | Add registry documents in §05.6 | Required doc catalogue updated |
| 3 | Populate API, dependency, RLS, screen reconciliation, and testing registries | Drift-control layer |
| 4 | Run VIBE review | GO / CONDITIONAL GO / NO-GO decision |
| 5 | Create BOT-SKILLS-MAP and scoped BOT-STATE files | Agent execution control |
| 6 | Start implementation only for slices that pass gates | Safe build execution |

### 47.6 Final v2.3 Rule

A SaaS starter pack is not production-ready because it has many documents. It is production-ready only when the documents reconcile with each other and produce enforceable gates.

If the API, screen contracts, permissions, data ownership, tenant isolation, dependency map, and tests do not agree, the correct action is not to code faster. The correct action is to stop, reconcile the pack, and then build.

---

## 48. Billing and Plan Architecture Pack

### 48.1 Purpose

The Billing and Plan Architecture Pack governs how pricing plans, feature entitlements, usage metering, and subscription lifecycle are defined, enforced, and audited across the product. No feature access gate, plan check, or billing-related data read may exist outside the contracts defined in this pack.

### 48.2 Required Files

| File | Purpose |
|---|---|
| `docs/BILLING-PLAN.md` | Plan registry and feature entitlement matrix |
| `docs/BILLING-ENTITLEMENT.md` | `hasFeature()` enforcement contract and override policy |
| `docs/BILLING-METERING.md` | Usage event definitions, aggregation rules, quota enforcement |
| `docs/modules/MODULE-BILLING-IMPL.md` | Billing module implementation spec (follows §10D template) |

### 48.3 `BILLING-PLAN.md` Template

```markdown
# BILLING-PLAN.md

## Metadata
| Field | Value |
|---|---|
| Document ID | BILLING-PLAN |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Domain registry; defers to §03 hierarchy for API, data ownership, and events |
| Last Updated | YYYY-MM-DD |

## 1. Plan Registry

| Plan Key | Display Name | Billing Period | Trial Days | Status | Notes |
|---|---|---|---|---|---|
| `free` | Free | N/A | 0 | Active | |
| `pro` | Pro | Monthly / Annual | 14 | Active | |
| `enterprise` | Enterprise | Annual | 30 | Active | Custom pricing |

**Rules:**
- Plan keys are immutable once used in a subscription. Rename requires a new key and migration.
- A deprecated plan remains in the registry with status Deprecated until all subscriptions have migrated.
- No plan key may be deleted while any active or past-due subscription references it.

## 2. Feature Entitlement Matrix

List every product feature that is gated by plan. A feature not in this table is available to all plans without restriction.

| Feature Key | Feature Name | Free | Pro | Enterprise | Notes |
|---|---|---:|---:|---:|---|
| Replace | Replace | ✗ | ✓ | ✓ | |

**Feature key rules:**
- Feature keys are dot-namespaced lower-case identifiers with `snake_case` segments: `<domain>.<feature_key>` (for example, `analytics.export_report`).
- Feature keys are stable identifiers — changing a key requires an ADR and a migration of all call sites.
- Every feature key must appear in `docs/BILLING-ENTITLEMENT.md`.

## 3. Subscription Lifecycle

### 3.1 Subscription States

| State | Meaning | Feature Access |
|---|---|---|
| `TRIAL` | Within trial period | Full plan features |
| `ACTIVE` | Paid, current | Full plan features |
| `PAST_DUE` | Payment failed, grace period active | Configurable per plan — see §3.2 |
| `CANCELLED` | Cancelled, within paid period | Read-only or none — see §3.2 |
| `EXPIRED` | Period elapsed, no renewal | Free tier or locked — see §3.2 |

### 3.2 Grace Period and Access Policy

| State | Grace Period | Feature Access During Grace | Data Access After Expiry |
|---|---|---|---|
| `PAST_DUE` | Replace | Replace | Replace |
| `CANCELLED` | Replace | Replace | Replace |
| `EXPIRED` | Replace | Replace | Replace |

### 4. Upgrade and Downgrade Rules

| Scenario | Proration Policy | Entitlement Effect | Timing |
|---|---|---|---|
| Upgrade (same period) | Replace | Immediate access to new features | Immediate |
| Downgrade (same period) | Replace | Access revoked at period end | End of period |
| Downgrade (immediate) | Replace | Access revoked immediately | Immediate |
| Trial to paid | No proration | No change | Immediate |
| Trial expiry (no conversion) | N/A | Drop to free or lock | Immediate |

## 5. Acceptance Criteria
- [ ] Every plan key is documented with billing period and trial rules.
- [ ] Every gated feature has a feature key in the entitlement matrix.
- [ ] Subscription lifecycle states and access policies are fully defined.
- [ ] Upgrade and downgrade rules specify proration, timing, and access effect.
- [ ] No feature key is TBD — move unknowns to INPUTS-NEEDED.md.

## Anti-Vibe Checks
- [ ] No inline plan string comparisons exist in application code.
- [ ] No feature access logic exists outside the billing module's public interface.
- [ ] No plan key conflicts with higher-authority documents.
```

### 48.4 `BILLING-ENTITLEMENT.md` Template

```markdown
# BILLING-ENTITLEMENT.md

## Metadata
| Field | Value |
|---|---|
| Document ID | BILLING-ENTITLEMENT |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Entitlement registry; defers to BILLING-PLAN.md for plan keys and §03 for higher-authority contracts |
| Last Updated | YYYY-MM-DD |

## 1. Purpose
This document defines the `hasFeature()` enforcement contract — the single point of entitlement resolution in the system. All plan-gated feature checks in all modules must go through this interface.

## 2. hasFeature() Contract

```typescript
// Public interface exported from billing module index.ts
hasFeature(
  tenantId: string,
  featureKey: string,
  context?: { userId?: string }
): Promise<boolean>
```

**Resolution algorithm (in order):**
1. Resolve the tenant's active subscription. If none exists, apply the documented free-tier or locked-access policy.
2. Check `billing_entitlements` for an explicit entitlement record, such as a manual grant or trial extension.
3. Fall back to the plan's entitlement matrix in `billing_plans` (see §48.3 §2).
4. If subscription is `PAST_DUE`, apply the grace-period policy from §48.3 §3.2.
5. If subscription is `CANCELLED` or `EXPIRED`, apply the post-expiry policy from §48.3 §3.2.
6. Return `true` only when access is granted by billing entitlement. Return `false` for unresolved, invalid, expired, or failed resolution.
7. Never call the flags module and never read flag tables from billing. If a feature is both plan-gated and flag-gated, the calling service must evaluate both gates independently: `hasFeature(...) === true` AND `isEnabled(...) === true`.

## 3. Override Policy

| Override Type | Who Can Grant | Mechanism | Expiry | Audit Required |
|---|---|---|---|---:|
| Manual entitlement | Platform admin only | `billing_entitlements` record | Required | Yes |
| Trial extension | Platform admin only | Subscription `trial_ends_at` update | Set date | Yes |

## 4. Call Site Rules

- `hasFeature()` must be called at the service layer, not the controller or repository layer.
- Entitlement decisions are security- and revenue-impacting. Cache only through the billing module, with a documented TTL in this file and mandatory invalidation on subscription, entitlement, or plan change.
- `hasFeature()` must be called with the tenant's active `tenantId` from the authenticated request context — never with a hardcoded or inferred tenant.
- The feature key must be a literal string matching a key in BILLING-PLAN.md §2 — never a computed string.

## 5. Entitlement Cache Policy

| Decision Type | Maximum TTL | Invalidation Trigger | Notes |
|---|---:|---|---|
| Normal active subscription entitlement | Replace | Subscription, plan, entitlement, or tenant change | Keep short enough to revoke access safely. |
| Trial / manual entitlement | Replace | Entitlement expiry or admin update | Must not outlive entitlement expiry. |
| Past-due / cancelled / expired state | 0 or near-zero | Subscription status change | Prefer fail-closed and immediate revocation. |

**Fail-closed rule:** If entitlement resolution or cache refresh fails, return `false`, log a structured error, and emit an alertable metric.

## 6. Acceptance Criteria
- [ ] hasFeature() contract is fully defined with input types and resolution algorithm.
- [ ] Override policy lists who may grant each override type.
- [ ] Call site rules are documented.
- [ ] Every feature key in BILLING-PLAN.md §2 is resolvable via this contract.

## Anti-Vibe Checks
- [ ] No feature key exists in application code that is not in BILLING-PLAN.md.
- [ ] Resolution algorithm handles all subscription states without throwing.
```

### 48.5 `BILLING-METERING.md` Template

```markdown
# BILLING-METERING.md

## Metadata
| Field | Value |
|---|---|
| Document ID | BILLING-METERING |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Last Updated | YYYY-MM-DD |

## 1. Metered Event Registry

Only include this table if the product has usage-based, credit-based, or seat-based billing.

| Event Key | Display Name | Unit | Plans Metered | Aggregation | Quota Reset | Quota Enforcement |
|---|---|---|---|---|---|---|
| Replace | Replace | Replace | Replace | Sum / Max / Last | Monthly / Per-cycle | Hard stop / Soft warn / None |

## 2. Usage Event Schema

Every metered action emits a usage event with exactly-once business semantics. In a modular monolith, write the usage event in the same database transaction as the business write. In microservices, the source service must publish a transactional outbox event and the billing service must consume it idempotently.

```typescript
interface UsageEvent {
  id: string;           // UUID, idempotency key
  tenantId: string;
  eventKey: string;     // from metered event registry
  quantity: number;
  occurredAt: string;   // ISO-8601
  sourceModule: string;
  sourceEntityId: string;
  metadata: Record<string, string>; // non-PII labels only
}
```

## 3. Quota Enforcement Rules

| Enforcement Type | Behaviour | User-Facing Message Required | Audit Required |
|---|---|---:|---:|
| Hard stop | Block action, return 402 or 429 | Yes | Yes |
| Soft warn | Allow action, emit warning in response | Yes | Yes |
| None | Allow action, record only | No | No |

## 4. Acceptance Criteria
- [ ] Every usage-billed action has an event key in the registry.
- [ ] Usage events use the correct architecture-mode pattern: same DB transaction in a modular monolith; transactional outbox plus idempotent billing consumer in microservices.
- [ ] Quota enforcement type is declared for every metered event.
- [ ] Hard stop enforcement returns the correct HTTP status code.
```

### 48.6 Billing Module Directory Structure

The billing module follows §10D.1 with these additional files:

```text
src/modules/billing/
├── index.ts                     ← PUBLIC interface: hasFeature(), getSubscription(), recordUsage()
├── billing.routes.ts            ← Webhook receiver (payment provider), admin override endpoints
├── billing.controller.ts        ← Request handling only
├── billing.service.ts           ← Entitlement resolution, subscription lifecycle logic
├── billing.repository.ts        ← DB queries for plans, subscriptions, entitlements, usage events
├── billing.schema.ts            ← billing_plans, billing_subscriptions, billing_entitlements, billing_usage_events
├── billing.zod.ts               ← Input validation schemas
├── billing.events.ts            ← Domain events: subscription.activated, subscription.cancelled, etc.
├── billing.state-machine.ts     ← Subscription state transitions (TRIAL → ACTIVE → PAST_DUE → etc.)
└── billing.webhook.ts           ← Payment provider webhook handler (idempotent by provider event ID)
```

### 48.7 Billing Subscription State Machine

```typescript
export type SubscriptionStatus =
  | 'TRIAL'
  | 'ACTIVE'
  | 'PAST_DUE'
  | 'CANCELLED'
  | 'EXPIRED';

export const SUBSCRIPTION_TRANSITIONS: Record<SubscriptionStatus, SubscriptionStatus[]> = {
  TRIAL:     ['ACTIVE', 'CANCELLED', 'EXPIRED'],
  ACTIVE:    ['PAST_DUE', 'CANCELLED'],
  PAST_DUE:  ['ACTIVE', 'CANCELLED', 'EXPIRED'],
  CANCELLED: ['ACTIVE'],   // reactivation within grace period only
  EXPIRED:   [],
};

export const SUBSCRIPTION_ESCALATION_HOURS: Partial<Record<SubscriptionStatus, number>> = {
  PAST_DUE: 168,  // 7-day grace period before EXPIRED; configure per plan
};
```

### 48.8 Billing Acceptance Criteria

- [ ] `BILLING-PLAN.md` complete: plan registry, entitlement matrix, lifecycle states, upgrade/downgrade rules.
- [ ] `BILLING-ENTITLEMENT.md` complete: `hasFeature()` contract, resolution algorithm, override policy, call site rules.
- [ ] `BILLING-METERING.md` complete if product is usage-billed: event registry, schema, quota enforcement.
- [ ] Billing module follows §10D directory structure.
- [ ] Subscription state machine covers all states and transitions.
- [ ] Invariants INV-B01, INV-B02, INV-B03 documented in `INVARIANTS.md`.
- [ ] Entitlement enforcement scan (CI gate 13) passes: zero direct reads of billing tables from non-billing modules.
- [ ] Webhook handler is idempotent: duplicate provider events produce no duplicate subscription transitions.
- [ ] Audit log written for every subscription state change and every manual entitlement grant.
- [ ] `BILLING-PLAN.md` registered in `docs/SHARED-DATA.md` entity ownership table.

### 48.9 Anti-Vibe Checks

- [ ] No `tenant.plan === '<planKey>'` comparison anywhere in application code.
- [ ] No billing table accessed from outside `src/modules/billing/`.
- [ ] No mock `hasFeature()` in any production path.
- [ ] No plan string invented by AI agent — all plan keys come from `BILLING-PLAN.md`.

---

## 49. Feature Flag and Kill Switch Pack

### 49.1 Purpose

The Feature Flag and Kill Switch Pack governs how feature flags are defined, resolved, overridden per tenant, and disabled in an emergency. The pack ensures that every flag has a known owner, a documented rollout scope, and a kill switch that takes effect within one request cycle without a service restart.

### 49.2 Required Files

| File | Purpose |
|---|---|
| `docs/FEATURE-FLAGS.md` | Flag registry, rollout policy, kill switch protocol |
| `docs/modules/MODULE-FLAGS-IMPL.md` | Flags module implementation spec (follows §10D template) |

### 49.3 `FEATURE-FLAGS.md` Template

```markdown
# FEATURE-FLAGS.md

## Metadata
| Field | Value |
|---|---|
| Document ID | FEATURE-FLAGS |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Flag registry; does not override BILLING-ENTITLEMENT.md or §03 higher-authority contracts |
| Last Updated | YYYY-MM-DD |

## 1. Flag Registry

| Flag Key | Display Name | Type | Default | Owner | Rollout Scope | Linked Feature Key | Status | Removal Target |
|---|---|---|---|---|---|---|---|---|
| Replace | Replace | Boolean / Percentage / Variant | Replace | Replace | Global / Per-tenant / Per-user | Replace or N/A | Active / Disabled / Archived | Replace or N/A |

**Flag key naming convention:** dot-separated lower-kebab segments: `<domain>.<feature>.<variant?>`.
Examples: `analytics.new-dashboard`, `billing.usage-alerts`, `onboarding.guided-tour-v2`.

**Flag types:**
- `Boolean`: on/off globally or per scope.
- `Percentage`: percentage rollout (0–100). Deterministic per entity ID.
- `Variant`: A/B or multivariate. Each variant is a named string.

## 2. isEnabled() Contract

```typescript
// Public interface exported from flags module index.ts
isEnabled(
  flagKey: string,
  context: {
    tenantId: string;
    userId?: string;
    planKey?: string;   // populated by caller from billing module; flags module does not call billing module
  }
): Promise<boolean | string>  // boolean for Boolean/Percentage flags; variant string for Variant flags
```

**Resolution algorithm (in order):**
1. Load flag definition from `flags_registry`. If flag does not exist or is `DISABLED` globally: return `false`.
2. Check `flags_overrides` for a matching per-tenant override. If present and not expired: apply override value.
3. If flag type is `Percentage`: hash `flagKey + tenantId` to determine bucket. Return `true` if bucket ≤ rollout %.
4. If flag type is `Variant`: return assigned variant for tenant, or default variant.
5. Return global default.
6. Resolution errors must return `false` (for Boolean/Percentage) or `default` variant (for Variant) and log an error event. Never throw.

## 3. Kill Switch Protocol

A kill switch is an emergency flag disable that takes effect without a service restart or deployment.

| Step | Action | Owner | SLA |
|---|---|---|---|
| 1 | Set flag status to `DISABLED` in `flags_registry` via admin API | On-call engineer | < 5 minutes |
| 2 | All in-flight requests that have already resolved the flag complete normally | System | Graceful |
| 3 | All subsequent requests return `false` for the flag | System | Within 1 request cycle |
| 4 | Alert fires if flag was kill-switched (monitor on status change events) | Observability | Auto |
| 5 | Post-mortem entry created referencing the flag key | On-call engineer | Within 24 hours |

**Cache rule:** Flag values may be cached at most for the TTL declared in the flag registry. A flag with `DISABLED` status must invalidate any cache entry on the next resolution cycle — never serve a stale `enabled` value for a `DISABLED` flag (INV-F02).

## 4. Per-Tenant Override Policy

| Override Scope | Who Can Set | Mechanism | Expiry Required | Audit Required |
|---|---|---|---|---:|
| Tenant enable (flag globally disabled) | Platform admin | `flags_overrides` record | Optional | Yes |
| Tenant disable (flag globally enabled) | Platform admin | `flags_overrides` record | Optional | Yes |
| Tenant variant override | Platform admin | `flags_overrides` record | Optional | Yes |

## 5. Flag Lifecycle

| Status | Meaning | Code Behaviour |
|---|---|---|
| `Active` | Flag resolves normally | isEnabled() resolves per algorithm |
| `Disabled` | Kill-switched or paused | isEnabled() returns false / default variant immediately |
| `Archived` | Flag removed; all call sites deleted | Flag key must not appear in application code |

**Archived rule:** A flag may only be set to `Archived` after every call site has been removed and verified by the flag resolution enforcement scan (CI gate 14). An `Archived` flag entry is kept in the registry for 12 months for audit purposes.

## 6. Flags Module Directory Structure

```text
src/modules/flags/
├── index.ts              ← PUBLIC interface: isEnabled(), setOverride() (admin)
├── flags.routes.ts       ← Admin routes: CRUD on flags and overrides
├── flags.controller.ts   ← Request handling only
├── flags.service.ts      ← Flag resolution algorithm, cache invalidation
├── flags.repository.ts   ← DB queries for flags_registry, flags_overrides
├── flags.schema.ts       ← flags_registry, flags_overrides tables
├── flags.zod.ts          ← Validation schemas
└── flags.events.ts       ← flag.disabled, flag.override.set events
```

## 7. Acceptance Criteria
- [ ] Every flag has an entry in the registry with key, type, default, owner, rollout scope, and status.
- [ ] isEnabled() contract is fully defined with resolution algorithm and error behaviour.
- [ ] Kill switch protocol is documented with SLA.
- [ ] Per-tenant override policy defines who may set overrides and audit requirement.
- [ ] Flag lifecycle defines Archived rules and retention period.

## Anti-Vibe Checks
- [ ] No hardcoded flag values in application code.
- [ ] No flag key exists in application code that is not in this registry.
- [ ] No module reads flags_registry or flags_overrides directly — only via flags module public interface.
- [ ] No flag marked Archived has call sites remaining in the codebase.
```

### 49.4 Feature Flag Invariants

See §A6 above: INV-F01 and INV-F02 apply to all projects using this pack.

### 49.5 Acceptance Criteria

- [ ] `FEATURE-FLAGS.md` complete: flag registry, `isEnabled()` contract, kill switch protocol, override policy, lifecycle rules.
- [ ] Flags module follows §10D directory structure.
- [ ] Invariants INV-F01 and INV-F02 documented in `INVARIANTS.md`.
- [ ] Flag resolution enforcement scan (CI gate 14) passes: zero direct reads of flag tables from non-flags modules.
- [ ] Kill switch verified in integration test: flag set to `DISABLED` → `isEnabled()` returns `false` within one request cycle without restart.
- [ ] Cache invalidation tested: no stale `true` served after kill switch.
- [ ] Audit log written for every flag status change and every override set/removed.

### 49.6 Anti-Vibe Checks

- [ ] No flag key invented by AI agent — all keys come from `FEATURE-FLAGS.md`.
- [ ] No percentage rollout logic implemented inline — only via `isEnabled()`.
- [ ] No flags module calling billing module — caller supplies `planKey` in context if needed.

---

## 50. Observability Baseline Pack

### 50.1 Purpose

The Observability Baseline Pack defines the minimum structured logging fields, distributed trace propagation requirements, metric naming convention, and alerting baseline that every production service or module must satisfy before deployment. This pack is the implementation counterpart to `docs/SLO.md` — SLO.md declares the targets; this pack declares how they are measured.

### 50.2 Required Files

| File | Purpose |
|---|---|
| `docs/OBSERVABILITY.md` | Structured log contract, trace propagation, metric naming, alert baseline |

### 50.3 `OBSERVABILITY.md` Template

```markdown
# OBSERVABILITY.md

## Metadata
| Field | Value |
|---|---|
| Document ID | OBSERVABILITY |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Observability implementation registry; SLO targets remain in SLO.md |
| Last Updated | YYYY-MM-DD |

## 1. Structured Log Contract

Every log line emitted in a production path must be structured JSON and must include all mandatory fields. A log line missing a mandatory field fails the structured log lint gate (CI gate 15).

### 1.1 Mandatory Fields

| Field | Type | Description | PII Allowed |
|---|---|---|---:|
| `level` | string | `debug` / `info` / `warn` / `error` / `fatal` | No |
| `event` | string | Dot-separated event name: `<module>.<entity>.<action>` (e.g. `billing.subscription.activated`) | No |
| `traceId` | string | W3C trace-context `traceparent` trace ID segment | No |
| `spanId` | string | W3C trace-context `traceparent` span ID segment | No |
| `tenantId` | string \| null | Tenant identifier; `null` for system-level events | No |
| `timestamp` | string | ISO-8601 UTC | No |
| `service` | string | Module or service name | No |
| `version` | string | Service/deploy version | No |

### 1.2 Optional Standard Fields

| Field | Type | Description | PII Allowed |
|---|---|---|---:|
| `userId` | string | Authenticated user ID (not email or name) | No |
| `requestId` | string | Per-request correlation ID | No |
| `correlationId` | string | Cross-service business correlation ID | No |
| `durationMs` | number | Operation duration in milliseconds | No |
| `statusCode` | number | HTTP status code (for request logs) | No |
| `errorCode` | string | Application error code matching OpenAPI error schema | No |
| `errorMessage` | string | Non-sensitive error description | No |

### 1.3 PII Field Policy

| PII Data Type | Logging Policy | Approved Alternative |
|---|---|---|
| Email address | NEVER log | Log `userId` only |
| Full name | NEVER log | Log `userId` only |
| Phone number | NEVER log | Log last 4 digits if operationally essential with ADR |
| IP address | Log only at ingress gateway level | Not in module logs |
| Payment data | NEVER log | Log `subscriptionId` only |
| Passwords / tokens | NEVER log | Log event only |

## 2. Distributed Trace Propagation

### 2.1 Required Propagation Points

Every cross-boundary call must propagate trace context:

| Boundary Type | Propagation Method | Required Headers / Fields |
|---|---|---|
| Inbound HTTP request | Extract from incoming headers | `traceparent`, `tracestate` (W3C) |
| Outbound HTTP call | Inject into outgoing headers | `traceparent`, `tracestate` |
| Outbound event / message | Inject into event envelope | `traceId`, `spanId` in event envelope (see §12.4) |
| Inbound event / message | Extract from event envelope | `traceId`, `spanId` |
| Background job | Generate new root span | Log `jobId` as correlation attribute |

### 2.2 Span Naming Convention

| Operation Type | Span Name Pattern | Example |
|---|---|---|
| HTTP handler | `HTTP <METHOD> <route_template>` | `HTTP POST /api/v1/subscriptions` |
| DB query | `DB <operation> <table>` | `DB SELECT billing_subscriptions` |
| Event publish | `EVENT publish <topic>` | `EVENT publish app.billing.subscription.activated.v1` |
| Event consume | `EVENT consume <topic>` | `EVENT consume app.billing.subscription.activated.v1` |
| External call | `EXT <service> <operation>` | `EXT stripe create-checkout-session` |
| Background job | `JOB <jobName>` | `JOB billing.usage-aggregation` |

## 3. Metric Naming Convention

### 3.1 Naming Pattern

All metrics follow this pattern:

```
<product>.<module>.<entity>.<action>.<unit>
```

| Segment | Rules | Example |
|---|---|---|
| `<product>` | Lowercase, no hyphens; the product or service name | `saas` |
| `<module>` | Module name as in BLUEPRINT.md | `billing` |
| `<entity>` | Entity name, singular | `subscription` |
| `<action>` | Past-tense verb | `activated`, `cancelled`, `failed` |
| `<unit>` | `total` (counter), `duration_ms` (histogram), `active` (gauge), `ratio` (gauge 0–1) | `total` |

Examples:
- `saas.billing.subscription.activated.total`
- `saas.auth.session.created.total`
- `saas.api.request.duration_ms` (histogram with `route`, `method`, `status_code` labels)
- `saas.billing.subscription.active` (gauge: count of active subscriptions)

### 3.2 Required Labels and Cardinality Control

| Label | Description | Required On |
|---|---|---|
| `module` | Source module name | All metrics |
| `env` | `production` / `staging` / `development` | All metrics |
| `version` | Service version | All metrics |
| `route` | Route template, not raw URL | HTTP request metrics |
| `status_code` | HTTP status family or code | HTTP request metrics |
| `tenantId` | Tenant identifier | Only approved per-tenant quota, billing, or isolation metrics after cardinality review |

**High-cardinality rule:** `tenantId`, `userId`, `email`, `ip`, `requestId`, and raw entity IDs must not be added as general metric labels. Use logs/traces for high-cardinality investigation; use metrics for aggregate signals. Any metric with `tenantId` as a label requires explicit approval in `OBSERVABILITY.md §3.3` with expected cardinality and retention.

### 3.3 Metric Registry

| Metric Name | Type | Labels | Description | SLO Reference |
|---|---|---|---|---|
| `saas.api.request.duration_ms` | Histogram | route, method, status_code, module | HTTP request latency | SLO.md §4 |
| `saas.api.request.error.total` | Counter | route, method, status_code, module | HTTP error count | SLO.md §5 |
| Replace — add per module | Replace | Replace | Replace | Replace |

## 4. Alerting Baseline

Every alert must reference a runbook playbook (PB-NNN) in `RUNBOOKS.md`. An alert without a runbook reference must not be deployed.

| Alert Name | Condition | Severity | Runbook | Owner |
|---|---|---|---|---|
| High API error rate | `saas.api.request.error.total` rate > threshold for 5 min | P1 | PB-002 | Replace |
| P99 latency breach | `saas.api.request.duration_ms` P99 > SLO target for 10 min | P1 | PB-002 | Replace |
| DLQ messages detected | `saas.<module>.dlq.messages.active` > 0 | P1 | PB-006 | Replace |
| Subscription payment failure | `saas.billing.subscription.past_due.total` spike | P2 | Replace | Replace |
| Replace — add per SLO | Replace | Replace | Replace | Replace |

## 5. Telemetry Stack Declaration

Declare the chosen telemetry stack. All modules must use only these approved clients.

| Signal | Library / SDK | Exporter | Collector |
|---|---|---|---|
| Traces | Replace (e.g. OpenTelemetry SDK) | Replace (e.g. OTLP) | Replace (e.g. Jaeger / Tempo) |
| Metrics | Replace (e.g. prom-client) | Replace (e.g. Prometheus scrape) | Replace (e.g. Prometheus / Victoria) |
| Logs | Replace (e.g. pino) | Replace (e.g. stdout JSON → Loki) | Replace (e.g. Loki / Datadog) |

**Rule:** No module may import a telemetry client that is not in this table. All telemetry goes through the approved stack.

## 6. Acceptance Criteria
- [ ] All mandatory structured log fields are defined.
- [ ] PII field policy is complete for all data types handled by the product.
- [ ] Trace propagation is defined for every cross-boundary call type in the product.
- [ ] Metric naming convention is documented with a complete metric registry for all modules.
- [ ] Every alert references a runbook.
- [ ] Telemetry stack is declared and approved.
- [ ] Structured log lint gate (CI gate 15) configured.
- [ ] Metric name convention check gate (CI gate 16) configured.

## Anti-Vibe Checks
- [ ] No PII in log fields.
- [ ] No metric names that do not match the naming convention.
- [ ] No telemetry client used that is not in the approved stack.
- [ ] No alert deployed without a runbook reference.
```

### 50.4 Observability Integration with SLO.md

The relationship between this pack and `docs/SLO.md` is:

| SLO.md declares | OBSERVABILITY.md implements |
|---|---|
| Latency P95 / P99 targets | `saas.api.request.duration_ms` histogram with matching labels |
| Error rate budget | `saas.api.request.error.total` counter |
| Queue consumer lag targets | `saas.<module>.consumer.lag` gauge |
| Job completion SLA | `saas.<module>.job.<name>.duration_ms` histogram |

**Drift rule:** Any SLO metric referenced in `SLO.md` that does not have a corresponding metric entry in `OBSERVABILITY.md §3.3` is a `FIX-NNN [P1]` discrepancy. Resolve before the next sprint.

### 50.5 Acceptance Criteria

- [ ] `OBSERVABILITY.md` complete: log contract, trace propagation, metric registry, alerting baseline, telemetry stack.
- [ ] Invariant INV-O01 documented in `INVARIANTS.md`.
- [ ] Every SLO metric in `SLO.md` has a corresponding metric in `OBSERVABILITY.md §3.3`.
- [ ] Every alert in `OBSERVABILITY.md §4` has a corresponding runbook in `RUNBOOKS.md`.
- [ ] Structured log lint (CI gate 15) and metric naming check (CI gate 16) both pass on current codebase.
- [ ] No PII fields in any log output verified by static analysis or log audit.

---

## 51. Notification and Email Architecture Pack

### 51.1 Purpose

The Notification and Email Architecture Pack governs how all outbound communications — email, SMS, push, and in-app notifications — are defined, triggered, delivered, audited, and suppressed. The pack decouples notification triggers from delivery providers, ensuring that provider changes, compliance requirements, and suppression logic do not require changes in business modules.

### 51.2 Required Files

| File | Purpose |
|---|---|
| `docs/NOTIFICATION-ARCH.md` | Notification type registry, trigger map, provider contract, compliance rules |
| `docs/modules/MODULE-NOTIFICATIONS-IMPL.md` | Notifications module implementation spec (follows §10D template) |

### 51.3 `NOTIFICATION-ARCH.md` Template

```markdown
# NOTIFICATION-ARCH.md

## Metadata
| Field | Value |
|---|---|
| Document ID | NOTIFICATION-ARCH |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Notification registry; defers to §03 higher-authority contracts and SECURITY.md audit obligations |
| Last Updated | YYYY-MM-DD |

## 1. Notification Type Registry

| Notification Key | Display Name | Channel | Trigger | Trigger Type | Template ID | Audit Required | Compliance Rule |
|---|---|---|---|---|---|---:|---|
| `user.welcome` | Welcome Email | Email | User registration complete | Domain event | Replace | Yes | None |
| `user.password-reset` | Password Reset | Email | POST /auth/password-reset | API action | Replace | Yes | Link expiry: 1 hour |
| `billing.payment-failed` | Payment Failed | Email | `billing.subscription.past_due` event | Domain event | Replace | Yes | Retry suppression: 24h |
| Replace | Replace | Email / SMS / Push / In-App | Replace | API action / Domain event / Job | Replace | Replace | Replace |

**Notification key naming convention:** `<domain>.<action>` in `kebab-case`.

**Trigger types:**
- `API action`: notification triggered directly by an HTTP request handler (via service → notification module).
- `Domain event`: notification triggered by consuming a domain event from `SHARED-EVENTS.md`.
- `Job`: notification triggered by a scheduled background job.

## 2. send() Contract

```typescript
// Public interface exported from notifications module index.ts
send(params: {
  type: string;           // notification key from registry
  recipientId: string;    // userId — never raw email or phone
  tenantId: string;
  correlationId?: string; // links notification to originating flow
  data?: Record<string, string | number | boolean>; // non-PII template variables only
}): Promise<{ notifLogId: string; status: 'queued' | 'suppressed' | 'failed' }>
```

**Rules:**
- `send()` never accepts raw email addresses, phone numbers, or PII. It resolves recipient contact details internally using `recipientId`.
- `send()` must always return — it never throws. Failed sends are recorded in `notif_log` with status `Failed`; the returned status is `failed` only when the failure is known synchronously. Asynchronous delivery failures are captured by provider webhooks or retry workers.
- `send()` must check the suppression list before dispatching. A suppressed recipient returns `status: 'suppressed'` and records a `notif_log` entry.
- `send()` is idempotent for the same `(type, recipientId, correlationId)` within the deduplication window declared in §51.4.

## 3. Channel and Provider Declaration

| Channel | Provider | SDK / Library | Fallback Provider | Owner |
|---|---|---|---|---|
| Email | Replace (e.g. SendGrid, Postmark) | Replace | Replace or None | Replace |
| SMS | Replace (e.g. Twilio) | Replace | Replace or None | Replace |
| Push | Replace (e.g. FCM, APNs) | Replace | Replace or None | Replace |
| In-App | Internal (database-backed) | N/A | N/A | Replace |

**Provider abstraction rule:** The notification module owns all provider integrations. No other module imports or references a provider SDK. Provider replacement requires changes only inside `src/modules/notifications/`.

## 4. Delivery and Retry Policy

| Channel | Max Attempts | Retry Backoff | DLQ After | DLQ Runbook |
|---|---|---|---|---|
| Email | Replace | Replace | Replace | PB-006 |
| SMS | Replace | Replace | Replace | PB-006 |
| Push | Replace | Replace | Replace | PB-006 |
| In-App | 1 (synchronous DB write) | N/A | N/A | N/A |

## 5. Deduplication Policy

| Scope | Deduplication Key | Window | Behaviour on Duplicate |
|---|---|---|---|
| Password reset | `(type, recipientId)` | 60 seconds | Suppress, return existing `notifLogId` |
| Welcome email | `(type, recipientId)` | 24 hours | Suppress silently |
| Payment failed | `(type, recipientId, subscriptionId)` | 24 hours | Suppress, log suppression reason |
| Replace | Replace | Replace | Replace |

## 6. Suppression Rules

A recipient must not receive a notification if any of the following apply:

| Suppression Type | Check Mechanism | Compliance Requirement |
|---|---|---|
| Unsubscribed (channel-level) | `notif_suppressions` table | Required — unsubscribe must be honoured immediately |
| Bounced address | `notif_suppressions` table (auto-populated on bounce webhook) | Required — do not retry bounced addresses |
| Account deactivated | Recipient lookup returns `inactive` status | Required |
| Hard opt-out (all channels) | `notif_suppressions` table | Required — applicable privacy, marketing, telecom, and anti-spam laws |
| Retry suppression | Deduplication policy §51.3 §5 | Product policy |

## 7. Compliance and Audit Map

| Notification Type | Unsubscribe Link Required | Consent Record Required | Retention Period | Regulatory Basis |
|---|---|---|---:|---|
| Transactional (password reset, welcome) | Usually no, confirm by jurisdiction | Usually no, confirm by jurisdiction | 90 days or policy-defined | Transactional / service relationship basis |
| Marketing / promotional | Yes | Yes (opt-in or other valid consent basis) | Policy-defined / legal minimum | Applicable privacy, marketing, telecom, and anti-spam laws |
| Billing / legal notices | No | No | 7 years | Legal obligation |
| Replace | Replace | Replace | Replace | Replace |

## 8. notif_log Schema

Every send attempt produces a `notif_log` row (append-only — INV-N02).

```typescript
interface NotifLog {
  id: string;             // UUID
  notificationKey: string;
  channel: string;
  recipientId: string;    // userId — never raw PII
  tenantId: string;
  correlationId: string | null;
  status: 'Queued' | 'Sent' | 'Failed' | 'Suppressed';
  providerMessageId: string | null;   // provider's message reference
  suppressionReason: string | null;
  errorCode: string | null;
  attemptNumber: number;
  createdAt: string;      // ISO-8601 — immutable after insert
}
```

## 9. Notifications Module Directory Structure

```text
src/modules/notifications/
├── index.ts                     ← PUBLIC interface: send()
├── notifications.routes.ts      ← Webhook receivers (provider delivery/bounce/unsubscribe events)
├── notifications.controller.ts  ← Request handling only
├── notifications.service.ts     ← send() orchestration: suppression check, dedup, dispatch, log
├── notifications.repository.ts  ← DB: notif_log, notif_suppressions, notif_templates
├── notifications.schema.ts      ← notif_log, notif_suppressions, notif_templates tables
├── notifications.zod.ts         ← Validation schemas
├── notifications.events.ts      ← Consumes domain events that trigger notifications
├── providers/
│   ├── email.provider.ts        ← Email provider adapter (implements NotificationProvider interface)
│   ├── sms.provider.ts          ← SMS provider adapter
│   └── push.provider.ts         ← Push provider adapter
└── notifications.provider.ts    ← NotificationProvider interface definition
```

**Provider interface rule:** All provider adapters implement a single `NotificationProvider` interface. Swapping providers requires only replacing the adapter file — no changes to `notifications.service.ts`.

## 10. Acceptance Criteria
- [ ] Every outbound notification type is registered in the notification type registry.
- [ ] send() contract is fully defined: input types, suppression behaviour, deduplication, error handling.
- [ ] All providers are declared with SDK, fallback, and owner.
- [ ] Delivery and retry policy is defined for every channel.
- [ ] Deduplication policy is defined for every high-risk notification type.
- [ ] Suppression rules cover all required compliance cases.
- [ ] Compliance and audit map covers all notification types.
- [ ] notif_log schema is documented and append-only (INV-N02).

## Anti-Vibe Checks
- [ ] No notification type exists in application code that is not in this registry.
- [ ] No raw email, phone number, or PII passed to send().
- [ ] No provider SDK imported outside src/modules/notifications/providers/.
- [ ] No AI-invented notification type or template — all types come from this registry.
```

### 51.4 Notification Invariants

See §A6 above: INV-N01 and INV-N02 apply to all projects using this pack.

### 51.5 Acceptance Criteria

- [ ] `NOTIFICATION-ARCH.md` complete: type registry, `send()` contract, channel/provider declaration, delivery/retry policy, dedup policy, suppression rules, compliance map, `notif_log` schema.
- [ ] Notifications module follows §10D directory structure with provider adapter pattern.
- [ ] Invariants INV-N01 and INV-N02 documented in `INVARIANTS.md`.
- [ ] Notification provider isolation scan (CI gate 17) passes: zero provider SDK imports outside notification module.
- [ ] Dead notification template check (CI gate 18) passes.
- [ ] All notification types registered before templates are written.
- [ ] Suppression list checked before every send — verified by integration test.
- [ ] Bounce webhook handler tested: bounce event → `notif_suppressions` record created → subsequent send suppressed.
- [ ] Unsubscribe webhook handler tested: unsubscribe event → `notif_suppressions` record → marketing sends suppressed.
- [ ] Audit log (`notif_log`) written for every send attempt including suppressed sends.

### 51.6 Anti-Vibe Checks

- [ ] No notification key invented by AI agent — all keys come from `NOTIFICATION-ARCH.md`.
- [ ] No `send()` call made without a `recipientId` — raw contact data is never acceptable.
- [ ] No compliance rule (unsubscribe, consent) skipped on the grounds that "it's transactional."

---

## 51.7 Cross-Pack Integration Reference

The following cross-references must be maintained as these four packs interact with each other and with existing base-pack documents.

| Interaction | Rule |
|---|---|
| Billing → Feature Flags | `hasFeature()` caller may pass `planKey` in flag context. Billing module must NOT call flags module. Flags module must NOT call billing module. |
| Feature Flags → Billing | A flag may be linked to a feature key in `BILLING-PLAN.md`. If linked, flag enable/disable does not override plan entitlement — both checks apply independently unless ADR grants override precedence. |
| Notifications → Billing | Billing module calls `notificationModule.send()` for payment-related notifications. Notification module does NOT call billing module. |
| Notifications → Feature Flags | Notification sends may be gated by a feature flag (e.g. `notifications.push-enabled`). Flags module does not call notification module. |
| Observability → All Modules | Every module emits structured logs, traces, and metrics per §50. No module is exempt. Observability is a cross-cutting concern wired at the framework level, not per-module. |
| Billing → Observability | `billing.subscription.activated.total`, `billing.subscription.cancelled.total`, `billing.usage_event.recorded.total` must appear in `OBSERVABILITY.md §3.3`. |
| Notifications → Observability | `saas.notifications.send.total` (by `notificationKey`, `channel`, `status`) must appear in `OBSERVABILITY.md §3.3`. |
| Feature Flags → Observability | `saas.flags.resolution.total` (by `flagKey`, `result`) must appear in `OBSERVABILITY.md §3.3`. |

---

---

## 52. v2.3.1 SaaS Core Control Gate Overlay

### 52.1 Purpose

This gate extends §47 for SaaS products that include billing, plan-gated features, feature flags, notifications, or production observability. It prevents a common false-positive: passing API/data/screen reconciliation while still leaving revenue controls, kill switches, notification compliance, and telemetry unenforced.

### 52.2 Additional Gate Dimensions

Add these dimensions to the §47 scoring model when applicable:

| Dimension | Evidence | Max Score |
|---|---|---:|
| Billing and entitlement control | `BILLING-PLAN.md`, `BILLING-ENTITLEMENT.md`, entitlement scan, subscription tests | 15 |
| Metering and quota control | `BILLING-METERING.md`, usage-event tests, quota tests | 10 |
| Feature flag and kill switch control | `FEATURE-FLAGS.md`, flag scan, kill-switch integration test | 10 |
| Observability baseline | `OBSERVABILITY.md`, structured-log lint, metric registry, trace propagation evidence | 15 |
| Notification governance | `NOTIFICATION-ARCH.md`, provider isolation scan, suppression/dedup tests | 10 |

When these dimensions apply, either expand §47 to 160 points or normalize the total back to 100. Do not silently ignore an applicable dimension.

### 52.3 Additional Automatic NO-GO Conditions

The SaaS pack is NO-GO if any applicable condition exists:

- Any plan-gated access path bypasses `billingModule.hasFeature()`.
- Any billing table is read or written outside the billing module, except approved migrations and read-only analytics exceptions recorded by ADR.
- A feature flag can be kill-switched but stale cache can still serve `true` after disable.
- A notification provider SDK is imported outside the notifications module.
- A notification send can occur without suppression-list and audit-log checks.
- A production log path can emit unstructured logs or logs containing prohibited PII.
- SLO metrics reference names that do not exist in `OBSERVABILITY.md`.
- Usage billing events can be updated or deleted after insertion.

### 52.4 Final v2.3.1 Rule

A SaaS product is not build-ready just because features, screens, and APIs are documented. It is build-ready only when the monetization model, entitlement gates, rollout controls, notification compliance, and telemetry evidence are governed as first-class contracts.

---

## 53. Data Flow, Data Map, ERD, and Diagram Governance Pack

### 53.1 Purpose

This pack converts product documentation from static descriptions into implementable data traceability. It answers the questions that OpenAPI, screen contracts, and entity lists do not answer by themselves:

- Where does each data item enter the system?
- Which module owns it?
- Which endpoint reads or writes it?
- Which screen, report, event, job, or integration consumes it?
- Which fields are classified, masked, encrypted, retained, exported, or audited?
- Which relationships exist between entities, and where are they visible in an ERD?

A system is not build-ready if an AI agent can implement an endpoint, screen, event, or report without knowing its data source, data effect, ownership, and lineage.

### 53.2 Required Files

| File | Required | Purpose |
|---|---:|---|
| `docs/DATA-FLOW.md` | Yes | End-to-end flow of data through UI/API/module/DB/event/job/integration/report boundaries |
| `docs/DATA-MAP.md` | Yes | Source-to-consumer lineage map across entities, endpoints, events, screens, reports, classification, and retention |
| `docs/ERD.md` | Yes | Mermaid ERD plus relationship register and delete/archive behaviour |
| `docs/DIAGRAMS.md` | Yes | Diagram inventory, validation status, owner, and source-of-truth reference |

### 53.3 Relationship to Existing Packs

| Existing Pack | What it defines | What §53 adds |
|---|---|---|
| `DATA-MODEL.md` / §09 | Entities and schemas | Entity-to-consumer lineage and ERD coverage |
| `FLOWS.md` / §11 | Business process steps | Data movement, persistence, transformation, and event effects |
| `openapi/openapi.yaml` / §12 | HTTP request/response contract | Reads/writes/events/audit effects per endpoint |
| `SHARED-EVENTS.md` / §12.3 | Event contract | Producer entity, payload lineage, consumer/projection effects |
| `SCR-*.md` / §13 | UI behaviour and actions | Widget/action-to-API/entity/field binding |
| `RLS-TABLE-REGISTRY.md` / §36 | Tenant isolation per table | Which flows and endpoints rely on each isolated table |
| `DEPENDENCY-MAP.md` / §35 | Module/service dependencies | Data dependency reason and allowed access method |

### 53.4 `DATA-FLOW.md` Template

````markdown
# DATA-FLOW.md

## Metadata
| Field | Value |
|---|---|
| Document ID | DATA-FLOW |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Registry; reconciles with FLOWS.md, API-CATALOG.md, DATA-MAP.md, SHARED-EVENTS.md |
| Last Updated | YYYY-MM-DD |

## 1. Purpose
Define how data enters, moves, transforms, persists, emits events, appears in UI, and is consumed by reports, jobs, or integrations.

## 2. Data Flow Inventory

| Flow ID | Flow Name | Entry Point | Actor/System | Source | Transformation | Persistence | Event Emitted | Consumer | Screen/API | Owner |
|---|---|---|---|---|---|---|---|---|---|---|

## 3. Mermaid Flow Diagram

```mermaid
flowchart LR
  UI[Screen / Client] --> API[API Endpoint]
  API --> SVC[Owning Module Service]
  SVC --> DB[(Owned Table)]
  SVC --> OUTBOX[Outbox Event]
  OUTBOX --> CONSUMER[Consumer Module]
  CONSUMER --> PROJECTION[(Projection / Read Model)]
```

## 4. Flow Detail

| Step | Component | Input | Validation | Transformation | Output | Error Path | Audit/Event |
|---:|---|---|---|---|---|---|---|

## 5. Data Control Points

| Control Point | Control | Evidence | Failure Behaviour |
|---|---|---|---|
| Input validation | Replace | Schema / test ref | Reject / sanitize / block |
| Authorization | Replace | Permission ref | 403 / approval required |
| Tenant isolation | Replace | RLS / tenant predicate | Block / alert |
| Audit logging | Replace | Audit event ref | Write audit / fail closed |
| Event publication | Replace | Outbox/event schema | Retry / DLQ |
| PII handling | Replace | Classification ref | Mask / encrypt / suppress |

## 6. Acceptance Criteria
- [ ] Every critical user action has a data flow.
- [ ] Every API write has persistence and audit behaviour defined.
- [ ] Every emitted event has producer, payload schema, consumer, and DLQ behaviour.
- [ ] Every cross-module flow respects ownership rules.
- [ ] Every PII-bearing flow has classification, masking/export, and retention decisions.
- [ ] Mermaid diagram compiles.
````

### 53.5 `DATA-MAP.md` Template

```markdown
# DATA-MAP.md

## Metadata
| Field | Value |
|---|---|
| Document ID | DATA-MAP |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Registry; reconciles entities, APIs, events, screens, jobs, reports, and data classification |
| Last Updated | YYYY-MM-DD |

## 1. Entity-to-Consumer Map

| Entity | Owner Module | Table/Store | Created By | Updated By | Read By | API Exposure | Event Exposure | Screen/Report Usage | Classification | Retention |
|---|---|---|---|---|---|---|---|---|---|---|

## 2. API-to-Entity Data Effects

| Method | Path | Reads Entities | Writes Entities | Emits Event | Audit Required | Permission | Idempotency | Test Ref |
|---|---|---|---|---|---:|---|---:|---|

## 3. Event-to-Entity Map

| Event | Producer | Trigger Entity | Payload Entities | Consumers | Projection Updated | DLQ Policy |
|---|---|---|---|---|---|---|

## 4. Screen-to-Data Map

| Screen | Widget/Action | API | Entity | Required Fields | Permission | UI State | Error Case |
|---|---|---|---|---|---|---|---|

## 5. Job / Report / Integration Data Map

| Consumer Type | Name | Trigger / Schedule | Reads | Writes | Emits | Owner | Failure Behaviour |
|---|---|---|---|---|---|---|---|

## 6. Classification and Privacy Map

| Entity / Field | Classification | PII | Masking | Encryption | Export Allowed | Retention | Legal / Business Basis |
|---|---|---:|---|---|---:|---|---|

## 7. Acceptance Criteria
- [ ] Every entity appears at least once.
- [ ] Every API endpoint maps to read/write data effects.
- [ ] Every screen data source maps to an API and entity.
- [ ] Every event payload maps to owned source entities.
- [ ] Every report, job, export, and integration maps to source entities.
- [ ] No orphan entity, endpoint, event, screen, job, report, or integration exists.
```

### 53.6 `ERD.md` Template

````markdown
# ERD.md

## Metadata
| Field | Value |
|---|---|
| Document ID | ERD |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Registry; must agree with DATA-MODEL.md, SHARED-DATA.md, and migration/schema files |
| Last Updated | YYYY-MM-DD |

## 1. Mermaid ERD

```mermaid
erDiagram
  TENANT ||--o{ USER : owns
  TENANT ||--o{ SUBSCRIPTION : has
  PLAN ||--o{ SUBSCRIPTION : selected_by
  SUBSCRIPTION ||--o{ ENTITLEMENT : grants
  USER ||--o{ AUDIT_LOG : performs
```

## 2. Entity Relationship Register

| Source Entity | Relationship | Target Entity | Cardinality | Required? | Delete / Archive Behaviour | Owner |
|---|---|---|---|---:|---|---|

## 3. Relationship Rules

- Physical foreign keys must match migration/schema files.
- Logical references without physical FK constraints must be explicitly marked `logical_reference` with rationale.
- Every many-to-many relationship requires a bridge entity.
- Delete behaviour must be `restrict`, `cascade`, `soft_delete`, `archive`, or `anonymize`; unspecified delete behaviour is not build-ready.
- Cross-module relationships must not imply direct cross-module table access unless an ADR explicitly permits a read-only projection or analytics exception.

## 4. ERD Coverage Checklist
- [ ] Every persistent entity in `DATA-MODEL.md` appears in ERD.
- [ ] Every table in migration/schema files appears in ERD or is explicitly marked technical/internal.
- [ ] Every FK or logical reference is represented.
- [ ] Every many-to-many relationship has a bridge entity.
- [ ] Delete/archive/anonymization behaviour is documented.
- [ ] Mermaid syntax validates.
````

### 53.7 `DIAGRAMS.md` Template

```markdown
# DIAGRAMS.md

## Metadata
| Field | Value |
|---|---|
| Document ID | DIAGRAMS |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Last Updated | YYYY-MM-DD |

## 1. Diagram Inventory

| Diagram ID | Diagram Type | Location | Scope | Owner | Source Documents | Validation Status | Last Validated |
|---|---|---|---|---|---|---|---|
| DGM-001 | Mermaid ERD | `docs/ERD.md` | Data model | Replace | DATA-MODEL.md, migrations | PASS / FAIL / BLOCKED | YYYY-MM-DD |
| DGM-002 | Flowchart | `docs/DATA-FLOW.md` | Critical data flow | Replace | FLOWS.md, API-CATALOG.md | PASS / FAIL / BLOCKED | YYYY-MM-DD |
| DGM-003 | Sequence | Replace | Cross-module interaction | Replace | DEPENDENCY-MAP.md | PASS / FAIL / BLOCKED | YYYY-MM-DD |
| DGM-004 | State diagram | Replace | Stateful entity | Replace | MODULE-*-IMPL.md | PASS / FAIL / BLOCKED | YYYY-MM-DD |

## 2. Required Diagram Types

| Diagram Type | Required When | Minimum Coverage |
|---|---|---|
| Mermaid ERD | Any persistent data | All persistent entities and relationships |
| Flowchart | Any critical user journey or integration | Entry → validation → persistence → event → consumer/output |
| Sequence diagram | Any cross-module/service synchronous interaction | Caller, callee, auth, timeout, failure path |
| State diagram | Any stateful entity | All states, valid transitions, illegal transitions |
| Deployment diagram | Any production deployment | Runtime components, trust boundaries, ingress/egress |
| Event lineage diagram | Any asynchronous workflow | Producer, topic, schema, consumer, DLQ/replay path |

## 3. Mermaid Validation Record

| Diagram ID | Command / Tool | Result | Evidence Ref |
|---|---|---|---|

## 4. Acceptance Criteria
- [ ] Required diagram types exist for the product scope.
- [ ] Every Mermaid diagram compiles.
- [ ] Every diagram has an owner and source documents.
- [ ] Diagrams are updated in the same change as affected contracts.
- [ ] `FAIL` or `BLOCKED` diagrams are logged in `INPUTS-NEEDED.md` or `VIBE-REVIEW-<date>.md`.
```

### 53.8 Mermaid Diagram Rules

- Mermaid diagrams are executable specifications, not decorative images.
- Diagram text must live in version-controlled markdown, not only in screenshots or design tools.
- A diagram that contradicts `openapi/openapi.yaml`, `DATA-MODEL.md`, `SHARED-DATA.md`, or migration/schema files is wrong and must be updated.
- Generated image exports are evidence only; the Mermaid source remains authoritative.
- Each diagram must declare the source documents it was derived from in `DIAGRAMS.md`.

### 53.9 Data Flow Acceptance Criteria

- [ ] Every critical user journey has a corresponding data flow.
- [ ] Every write endpoint maps to validation, authorization, persistence, audit, and event behaviour.
- [ ] Every event maps to producer entity, payload entities, consumers, projection/read-model impact, and DLQ policy.
- [ ] Every screen/widget maps to data source, endpoint, entity, and UI state.
- [ ] Every report/export/integration maps to source entities, classification, retention, and permission.
- [ ] Every persistent entity appears in `ERD.md` and `DATA-MAP.md`.
- [ ] Every required Mermaid diagram compiles.

### 53.10 Anti-Vibe Checks

- [ ] No AI-invented table, field, endpoint, event, screen widget, report, export, or integration exists only in prose.
- [ ] No API endpoint is implemented without declared read/write data effects.
- [ ] No screen widget is implemented without a Data Binding Map row.
- [ ] No event is emitted without producer entity, payload schema, consumer, and DLQ rule.
- [ ] No relationship is shown in ERD unless it exists in schema/migration files or is declared as a logical reference with rationale.
- [ ] No diagram is accepted if Mermaid syntax fails.

---

## 54. v2.3.2 Data Traceability Gate Overlay

### 54.1 Purpose

This gate extends §47 and §52. It prevents a second false-positive: a project can appear build-ready because it has requirements, APIs, screens, and SaaS control documents, while still leaving AI agents to invent the actual data movement and relationships.

### 54.2 Additional Gate Dimensions

Add these dimensions to the §47 scoring model when applicable:

| Dimension | Evidence | Max Score |
|---|---|---:|
| Data flow completeness | `DATA-FLOW.md`, critical flow diagrams, control-point tables | 15 |
| Data map / lineage completeness | `DATA-MAP.md`, endpoint/entity/event/screen/report maps | 20 |
| ERD and relationship coverage | `ERD.md`, relationship register, migration/schema comparison | 15 |
| Diagram governance | `DIAGRAMS.md`, Mermaid validation evidence | 10 |
| Orphan artifact control | Orphan endpoint/entity/event/screen/job/report scan | 10 |

When these dimensions apply, either expand §47/§52 scoring or normalize the total back to 100. Do not silently ignore an applicable dimension.

### 54.3 Additional Automatic NO-GO Conditions

The pack is NO-GO if any applicable condition exists:

- Any OpenAPI endpoint lacks an API-to-Entity Data Effects row.
- Any persistent entity in `DATA-MODEL.md` is missing from `ERD.md` or `DATA-MAP.md`.
- Any screen data source lacks a screen-to-data binding row.
- Any emitted event lacks producer entity, payload schema, consumer, and DLQ policy.
- Any report, export, job, or integration reads data without a lineage row.
- Any Mermaid diagram required by scope fails validation.
- Any relationship in ERD contradicts schema/migration files and lacks an ADR.
- Any orphan endpoint, entity, event, screen, job, report, permission, or diagram remains unresolved.

### 54.4 Final v2.3.2 Rule

A SaaS product is not build-ready until the documentation proves not only **what** the product exposes, but also **how data moves, where it is stored, who owns it, who consumes it, how it is protected, and how the relationship model is represented**.

---

## 55. Screen Map and Frontend Screen Inventory Governance Pack

### 55.1 Purpose

The Screen Map pack establishes a single, auditable inventory of every user-facing route, screen, dashboard, wizard, modal, admin surface, and workflow entry point. Screen contracts define detailed behaviour; `SCREEN-MAP.md` defines the complete universe of screens that must be reconciled. Without this map, teams can have excellent individual screen contracts while still missing routes, dead buttons, duplicated screens, orphan MFEs, or undocumented admin surfaces.

### 55.2 Required File

- `docs/SCREEN-MAP.md`

This file is required for any product with a frontend, shell route, MFE, dashboard, admin UI, workflow UI, report page, public website connected to app login, or API-backed screen.

### 55.3 `SCREEN-MAP.md` Template

~~~markdown
# SCREEN-MAP.md — Frontend Screen Inventory, Route Map, and Contract Index

## Metadata
| Field | Value |
|---|---|
| Document ID | SCREEN-MAP |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Frontend Architecture | SPA / MFE / Module Federation / SSR / Hybrid |
| Screen Source | `docs/screens/` |
| MFE Source | `docs/MFE-MAP.md` or N/A |
| Data Map Source | `docs/DATA-MAP.md` |
| Last Reconciled | YYYY-MM-DD |

## 1. Screen Inventory

Every user-facing screen, route, dashboard, modal, wizard step, public landing/login handoff, admin page, settings page, and report/export page must appear here.

| Screen ID | Screen Name | Route / Entry Point | Screen Type | Owning MFE / Module | Persona / Actor | Material? | SCR Contract | Status | Notes |
|---|---|---|---|---|---|---:|---|---|---|
| SCR-001 | Replace | `/replace` | Page / Dashboard / Wizard / Modal / Report / Admin / Public | Replace | Replace | Yes / No | `docs/screens/SCR-001-replace.md` | Draft / Review / PASS / BLOCKED / N/A | Replace |

**Material screen rule:** A screen is material if it reads data, writes data, changes state, performs security-sensitive actions, handles payments/billing, changes tenant/admin settings, sends notifications, exports data, or influences compliance/audit evidence. Material screens require a dedicated `SCR-<NNN>.md` contract.

## 2. Route Map

| Route | Parent Route | Screen ID | Owning MFE / Module | Auth Required | Permission / Role | Capability / Entitlement | Feature Flag | Fallback / Denied Behaviour |
|---|---|---|---|---:|---|---|---|---|

## 3. Navigation and Menu Map

| Navigation Item | Source Screen | Target Screen / Route | Visibility Rule | Permission | Feature Flag | Empty / Disabled Behaviour |
|---|---|---|---|---|---|---|

## 4. Action / Button / Command Inventory

| Screen ID | UI Element / Action | Action Type | API / Event / Navigation / Local | Permission | Audit Required | Confirmation Required | Test Ref |
|---|---|---|---|---|---:|---:|---|

## 5. Screen-to-API/Data Summary

This is a summary index. Detailed field-level mapping remains in each `SCR-<NNN>.md` Data Binding Map and in `DATA-MAP.md`.

| Screen ID | Primary APIs | Primary Entities | Events Produced / Consumed | Reports / Exports | Data Classification | DATA-MAP Row Exists? |
|---|---|---|---|---|---|---:|

## 6. UI State Coverage Summary

| Screen ID | Loading | Empty True | Empty Filtered | Default | Warning | Error | Success | Permission Denied | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|

## 7. Screen Lifecycle and Implementation Status

| Screen ID | Design Status | Contract Status | API Status | Data Status | Permission Status | Test Status | Final Verdict |
|---|---|---|---|---|---|---|---|

## 8. Screen Ownership and Review Cadence

| Screen ID | Product Owner | Engineering Owner | Security Reviewer | Data Owner | Review Frequency | Last Reviewed |
|---|---|---|---|---|---|---|

## 9. Mermaid Route / Navigation Diagram

```mermaid
flowchart TD
  Landing[Public Landing / Login] --> Shell[Authenticated App Shell]
  Shell --> Dashboard[SCR-001 Dashboard]
  Shell --> Settings[SCR-010 Settings]
  Dashboard --> Detail[SCR-002 Detail View]
  Detail --> Workflow[SCR-003 Workflow Action]
```

## 10. Exceptions and N/A Screens

| Screen / Route | Reason N/A | Decision Ref | Review Date |
|---|---|---|---|

## 11. Acceptance Criteria

- [ ] Every frontend route and user-facing entry point is listed.
- [ ] Every material screen links to a `SCR-<NNN>.md` contract.
- [ ] Every route has owner, auth requirement, permission/capability, and fallback behaviour.
- [ ] Every visible action appears in the Action / Button / Command Inventory.
- [ ] Every API-backed screen maps to APIs, entities, data classification, and DATA-MAP rows.
- [ ] Every screen has UI state coverage status.
- [ ] Every MFE route in `MFE-MAP.md` appears here.
- [ ] Mermaid route/navigation diagram compiles.

## Anti-Vibe Checks

- [ ] No screen exists in code/router/MFE manifest that is missing from SCREEN-MAP.
- [ ] No material screen lacks a screen contract.
- [ ] No button, menu item, export, bulk action, or workflow action exists only in UI code.
- [ ] No route is visible without declared auth/permission/capability behaviour.
- [ ] No admin/settings surface is undocumented.
~~~

### 55.4 Relationship to Other Frontend Documents

| Source | Role | Must Agree With |
|---|---|---|
| `SCREEN-MAP.md` | Master inventory of screens/routes/actions | `MFE-MAP.md`, `SCR-*.md`, router source, navigation config |
| `SCR-<NNN>.md` | Detailed contract for one screen | `SCREEN-MAP.md`, `openapi/openapi.yaml`, `DATA-MAP.md`, `SECURITY.md` |
| `SCR-RECONCILIATION-REPORT.md` | Drift report | `SCREEN-MAP.md`, `SCR-*.md`, OpenAPI, permissions |
| `MFE-MAP.md` | Frontend runtime composition | `SCREEN-MAP.md`, capability flags, remote manifest |
| `DATA-MAP.md` | Data lineage and screen-to-data map | `SCREEN-MAP.md`, `SCR-*.md`, API catalog |

### 55.5 Screen Classification Rules

| Screen Type | Requires SCR? | Requires DATA-MAP Row? | Requires Permission Row? | Notes |
|---|---:|---:|---:|---|
| Public marketing page | Conditional | No | No | Requires SCR only if app state, login handoff, tracking, form submission, or data collection exists. |
| Authenticated dashboard | Yes | Yes | Yes | Includes widgets/cards/charts. |
| CRUD/list/detail page | Yes | Yes | Yes | Must include API-to-data and UI state coverage. |
| Workflow/wizard | Yes | Yes | Yes | Must map each step and state transition. |
| Admin/settings page | Yes | Yes | Yes | Must include audit, SoD, and rollback/preview behaviour. |
| Modal/dialog | Conditional | Conditional | Conditional | Requires SCR if it writes data, changes state, or gates a sensitive action. |
| Report/export page | Yes | Yes | Yes | Must include classification, masking, export permission, retention. |

### 55.6 Screen Map Acceptance Criteria

- [ ] `SCREEN-MAP.md` exists and is approved before frontend implementation starts.
- [ ] Every route in router source, `MFE-MAP.md`, and navigation config exists in `SCREEN-MAP.md`.
- [ ] Every material screen has an SCR contract and reconciliation row.
- [ ] Every screen action has declared behaviour and test reference.
- [ ] Every screen data dependency maps to `DATA-MAP.md` and OpenAPI where applicable.
- [ ] Every screen permission/capability/flag agrees with `SECURITY.md`, `BILLING-ENTITLEMENT.md`, and `FEATURE-FLAGS.md` where applicable.
- [ ] Every screen has UI state coverage status.
- [ ] Route/navigation Mermaid diagram compiles.

### 55.7 Anti-Vibe Checks

- [ ] No “hidden” admin/settings/debug route exists outside `SCREEN-MAP.md`.
- [ ] No MFE route exists in a remote manifest without a `SCREEN-MAP.md` row.
- [ ] No frontend action is considered local-only unless documented with rationale and test coverage.
- [ ] No screen is marked `PASS` while its API, data, permission, or UI state status is not `PASS` or justified `N/A`.

---

## 56. v2.3.3 Screen Inventory and Route Traceability Gate Overlay

### 56.1 Purpose

This gate extends §54. v2.3.2 closed the API/data/ERD lineage gap, but screen-level governance still needs a master inventory. v2.3.3 prevents a frontend false-positive where individual screen contracts exist, but the product still has undocumented routes, orphan MFEs, hidden admin pages, dead navigation, or ungoverned actions.

### 56.2 Additional Gate Dimensions

Add these dimensions to the §47/§52/§54 scoring model when a frontend exists:

| Dimension | Evidence | Max Score |
|---|---|---:|
| Screen inventory completeness | `SCREEN-MAP.md`, router scan, navigation config scan | 15 |
| Screen contract index completeness | `SCREEN-MAP.md`, `docs/screens/SCR-*.md`, reconciliation report | 15 |
| Route / MFE parity | `MFE-MAP.md`, router source, remote manifests, `SCREEN-MAP.md` | 15 |
| Action inventory completeness | `SCREEN-MAP.md`, `SCR-*.md`, UI interaction tests | 15 |
| Permission / entitlement / flag parity | `SECURITY.md`, `BILLING-ENTITLEMENT.md`, `FEATURE-FLAGS.md`, `SCREEN-MAP.md` | 15 |

Normalize scoring back to 100 or explicitly declare the expanded score. Do not silently ignore the screen-map overlay for any product with a material frontend.

### 56.3 Additional Automatic NO-GO Conditions

The pack is NO-GO if any applicable condition exists:

- Any application route, shell route, MFE remote route, admin/settings route, dashboard, wizard, report/export screen, or modal with state-changing behaviour is missing from `SCREEN-MAP.md`.
- Any material screen in `SCREEN-MAP.md` lacks a linked `SCR-<NNN>.md` contract.
- Any `SCR-<NNN>.md` exists but is missing from `SCREEN-MAP.md`.
- Any route in `MFE-MAP.md`, router source, navigation config, or remote manifest is missing from `SCREEN-MAP.md`.
- Any visible action lacks declared API/event/navigation/local behaviour and test reference.
- Any route or action has auth/permission/capability/flag behaviour that contradicts `SECURITY.md`, `BILLING-ENTITLEMENT.md`, or `FEATURE-FLAGS.md`.
- Any screen is marked `PASS` while its API, data, permission, UI state, or reconciliation status is not complete.

### 56.4 Final v2.3.3 Rule

A frontend is not build-ready because it has attractive screens or scattered screen contracts. It is build-ready only when the complete screen universe is inventoried, every material screen has a contract, every route/action/data dependency is reconciled, and every frontend entry point can be traced to ownership, permission, API/data behaviour, UI states, and tests.

---

## 57. AuthN/AuthZ and UI Action Executability Governance Pack

### 57.1 Purpose

This pack prevents four high-risk failure modes that commonly survive manual review:

1. APIs that authenticate users but do not enforce the correct authorization policy.
2. APIs implemented in code but missing from the contract, catalog, tests, or screens (`shadow APIs`).
3. APIs documented in OpenAPI but not implemented or not reachable (`ghost APIs`).
4. UI buttons, links, menu items, clickable text, exports, and workflow actions that render but do not execute a real, authorized, tested behaviour (`dead actions` / `dead links`).

The control objective is executable traceability:

```text
OpenAPI
  ↔ API-CATALOG.md
  ↔ AUTHZ-MATRIX.md
  ↔ route implementation metadata
  ↔ API-ROUTE-RECONCILIATION.md
  ↔ SCREEN-MAP.md
  ↔ SCR-<NNN>.md
  ↔ UI-ACTION-MAP.md
  ↔ Playwright / contract / security tests
```

A build is not ready merely because APIs exist and screens render. It is ready only when every endpoint and every interactive UI element can be traced to authentication, authorization, data effects, screen behaviour, and automated proof.

### 57.2 Required Files

| File | Purpose |
|---|---|
| `docs/AUTHZ-MATRIX.md` | Endpoint-by-endpoint authentication, permission, ABAC, tenant-scope, SoD, audit, and negative-test matrix |
| `docs/UI-ACTION-MAP.md` | Master registry of executable frontend actions, links, forms, menus, commands, exports, and clickable text |
| `docs/API-ROUTE-RECONCILIATION.md` | OpenAPI ↔ API-CATALOG ↔ router source ↔ AUTHZ-MATRIX parity report to detect shadow and ghost APIs |
| `docs/SECURITY.md` | Role, permission, ABAC, tenant-scope, SoD, and audit policy source |
| `docs/SCREEN-MAP.md` | Screen and route universe that UI-ACTION-MAP must reconcile with |
| `docs/TESTING-STRATEGY.md` | Contract, security, UI, and regression test coverage map |

### 57.3 Core Definitions

| Term | Definition | Build Result |
|---|---|---|
| AuthN | Verifies identity of caller, user, service account, or system actor | Required for all non-public endpoints |
| AuthZ | Verifies caller is allowed to perform the specific action on the specific tenant/object | Required for all protected endpoints |
| Public endpoint | Endpoint intentionally available without user authentication | Must be explicitly registered with reason, rate limit, and abuse controls |
| Shadow API | Route exists in implementation but not in OpenAPI/API-CATALOG/AUTHZ-MATRIX | CI fail |
| Ghost API | Route exists in OpenAPI/API-CATALOG but no implementation route exists | CI fail unless DEC-approved planned stub, never production |
| Dead button/action | UI element exists but lacks action ID, handler, mapped API/event/route/local behaviour, or test | CI fail |
| Dead link | Link is empty, `#`, unresolved, fake clickable text, or hidden placeholder | CI fail |
| Local-only action | UI-only action that does not call API/event/route, such as expand/collapse | Allowed only if documented and tested |

### 57.4 `AUTHZ-MATRIX.md` Template

~~~markdown
# AUTHZ-MATRIX.md — API Authentication and Authorization Matrix

## Metadata
| Field | Value |
|---|---|
| Document ID | AUTHZ-MATRIX |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Registry — must agree with OpenAPI, API-CATALOG, SECURITY.md, and route metadata |
| Last Updated | YYYY-MM-DD |

## 1. Endpoint Authorization Matrix

| Method | Path | Public? | AuthN Scheme | Permission / Policy | Roles | ABAC Rule | Tenant Scope | SoD Rule | Entitlement / Flag | Audit Required | Rate Limit | Negative Tests | Status |
|---|---|---:|---|---|---|---|---|---|---|---:|---|---|---|
| GET | `/api/v1/health` | Yes | None | N/A | N/A | N/A | N/A | N/A | N/A | No | health-check | N/A | PASS |
| POST | `/api/v1/risks` | No | OIDC JWT | `risk:create` | RiskOwner, TenantAdmin | `tenantId == token.tenantId` | Tenant | N/A | `risk.create` if gated | Yes | write-standard | 401 no-token; 401 invalid; 403 no-permission; cross-tenant | Replace |

## 2. Public Endpoint Register

| Method | Path | Public Reason | Abuse Controls | Rate Limit | Data Exposure | Owner | Review Frequency |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/health` | Health probe | No sensitive data | health-check | None | Platform | Quarterly |

## 3. Permission Registry Binding

| Permission / Policy | Defined In SECURITY.md? | Used By Endpoints | Used By UI Actions | Role Bindings | ABAC Rule | Test Ref |
|---|---:|---|---|---|---|---|
| `risk:create` | Yes | POST `/api/v1/risks` | `risk.create` | RiskOwner, TenantAdmin | tenant-scope | Replace |

## 4. Tenant Scope and ABAC Rules

| Rule ID | Rule | Applies To | Failure Response | Test Ref |
|---|---|---|---|---|
| ABAC-TENANT-001 | Caller tenant must match target resource tenant | All tenant-owned resources | 403 or 404 according to SECURITY.md policy | Replace |

## 5. Standard Negative Authorization Tests

Every protected endpoint must have, at minimum:

| Test Type | Expected Result | Required? |
|---|---|---:|
| No token | 401 | Yes |
| Invalid token | 401 | Yes |
| Expired token | 401 | Yes |
| Valid token, missing permission | 403 | Yes |
| Valid token, wrong tenant | 403 or 404 according to policy | Yes |
| Disabled user / suspended tenant | 403 | Conditional |
| Missing entitlement / disabled feature | 402 / 403 / product-defined blocked response | Conditional |
| SoD violation | 403 | Conditional |
| Authorized user / correct tenant / correct permission | 2xx or expected business error | Yes |

## 6. Service Account and Machine-to-Machine Authorization

| Client / Service Account | Allowed APIs | AuthN Method | Scopes | Token Lifetime | Rotation | Owner | Audit Required |
|---|---|---|---|---|---|---|---:|
| Replace | Replace | OIDC client credentials / mTLS | Replace | Replace | Replace | Replace | Yes |

## 7. Acceptance Criteria

- [ ] Every OpenAPI endpoint appears in the authorization matrix.
- [ ] Every implementation route appears in the authorization matrix or public endpoint register.
- [ ] Every protected endpoint has explicit AuthN scheme, permission/policy, tenant scope, and negative tests.
- [ ] Every public endpoint has explicit public reason, abuse controls, rate limit, and data exposure review.
- [ ] Every permission used here exists in SECURITY.md.
- [ ] Every permission-sensitive UI action in UI-ACTION-MAP.md maps to a permission/policy here.
- [ ] Every audit-required action maps to SECURITY.md audit logging requirements.

## Anti-Vibe Checks

- [ ] No route is public by omission.
- [ ] No protected route lacks permission or policy metadata.
- [ ] No permission is invented in code without SECURITY.md and AUTHZ-MATRIX rows.
- [ ] No cross-tenant access path lacks a test.
~~~

### 57.5 Route Metadata Standard

Every API route must declare authorization metadata in code. The exact implementation may vary by framework, but the metadata must be machine-readable by CI and runtime startup checks.

~~~typescript
fastify.post(
  '/api/v1/risks',
  {
    preHandler: [
      requireAuth(),
      requirePermission('risk:create'),
      requireTenantScope(),
    ],
    config: {
      authRequired: true,
      authScheme: 'oidc-jwt',
      permission: 'risk:create',
      tenantScope: 'tenant',
      audit: true,
      rateLimit: 'write-standard',
      authzMatrixRef: 'AUTHZ-API-001',
    },
  },
  riskController.create,
);
~~~

Public route example:

~~~typescript
fastify.get(
  '/api/v1/health',
  {
    config: {
      authRequired: false,
      publicReason: 'health-check',
      rateLimit: 'health-check',
      authzMatrixRef: 'AUTHZ-PUB-001',
    },
  },
  healthController.read,
);
~~~

Rules:

- `authRequired` must be explicit on every route.
- `authRequired: true` requires permission/policy, tenant-scope decision, and negative tests.
- `authRequired: false` requires public reason, public endpoint register row, rate limit, and data exposure review.
- Platform/admin override must be opt-in and backed by a DEC entry.
- Startup must fail if any registered route lacks required metadata.

### 57.6 Runtime Route Metadata Guard

At application startup, the route registry must be inspected. Startup fails if any route is missing explicit security metadata.

~~~typescript
for (const route of registeredRoutes) {
  if (route.config.authRequired === undefined) {
    throw new Error(`${route.method} ${route.path} missing authRequired`);
  }

  if (route.config.authRequired === true && !route.config.permission && !route.config.policy) {
    throw new Error(`${route.method} ${route.path} protected but has no permission/policy`);
  }

  if (route.config.authRequired === false && !route.config.publicReason) {
    throw new Error(`${route.method} ${route.path} public but has no publicReason`);
  }
}
~~~

This guard is required because static reconciliation can miss dynamic route registration.

### 57.7 `API-ROUTE-RECONCILIATION.md` Template

~~~markdown
# API-ROUTE-RECONCILIATION.md — Shadow/Ghost API Control Report

## Metadata
| Field | Value |
|---|---|
| Document ID | API-ROUTE-RECONCILIATION |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Last Updated | YYYY-MM-DD |

## 1. Source Inputs

| Source | Extraction Method | Last Extracted | Owner |
|---|---|---|---|
| OpenAPI | Parse `openapi/openapi.yaml` | Replace | Replace |
| API catalog | Parse `docs/API-CATALOG.md` | Replace | Replace |
| Router source | Static route scan / runtime route dump | Replace | Replace |
| AUTHZ matrix | Parse `docs/AUTHZ-MATRIX.md` | Replace | Replace |
| Screen references | Parse `SCREEN-MAP.md` and `SCR-*.md` | Replace | Replace |

## 2. Route Parity Matrix

| Method | Path | In OpenAPI | In API-CATALOG | In Router | In AUTHZ-MATRIX | Used By Screen | Auth Metadata | Status | Fix Ref |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| POST | `/api/v1/risks` | Yes | Yes | Yes | Yes | Yes | Yes | PASS | N/A |

## 3. Shadow API Findings

| Finding ID | Method | Path | Found In | Missing From | Risk | Required Fix | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| FIX-API-001 | Replace | Replace | Router | OpenAPI/API-CATALOG/AUTHZ-MATRIX | Unreviewed API exposure | Add contract or remove route | Replace | Open |

## 4. Ghost API Findings

| Finding ID | Method | Path | Declared In | Missing Implementation | Risk | Required Fix | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| FIX-API-002 | Replace | Replace | OpenAPI | Router | Client calls fail | Implement route or remove contract | Replace | Open |

## 5. Deprecated API Usage

| Deprecated Endpoint | Deprecated Since | Replacement | Live Callers | Removal Date | Status |
|---|---|---|---|---|---|

## 6. Acceptance Criteria

- [ ] Every OpenAPI endpoint has matching implementation or DEC-approved non-buildable status.
- [ ] Every implementation route has matching OpenAPI path, API-CATALOG row, and AUTHZ-MATRIX row.
- [ ] Every screen-referenced endpoint exists in OpenAPI and router source.
- [ ] Every route has explicit auth metadata.
- [ ] No deprecated endpoint has live callers unless inside ADR-approved migration window.
- [ ] Shadow/ghost API gate passes.
~~~

### 57.8 `UI-ACTION-MAP.md` Template

~~~markdown
# UI-ACTION-MAP.md — UI Action and Link Executability Registry

## Metadata
| Field | Value |
|---|---|
| Document ID | UI-ACTION-MAP |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Registry — must agree with SCREEN-MAP, SCR contracts, SECURITY.md, OpenAPI, and tests |
| Last Updated | YYYY-MM-DD |

## 1. Action ID Naming Convention

Action IDs use `<domain>.<entity-or-screen>.<verb>` in lowercase kebab or dot notation.

Examples:

- `risk.create`
- `risk.submit`
- `risk.export`
- `settings.user-invite.open`
- `billing.subscription.cancel`

## 2. UI Action Inventory

| Action ID | Screen ID | UI Element | Route / Location | Behaviour Type | Handler | API / Event / Target Route | Permission / Policy | Entitlement / Flag | Success State | Error State | Test Ref | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `risk.create` | SCR-003 | Button: Create Risk | `/risks` | API | `handleCreateRisk` | POST `/api/v1/risks` | `risk:create` | Replace or N/A | Toast + navigate detail | Inline validation / toast | TC-041 | PASS |

Behaviour types:

| Type | Meaning | Required Proof |
|---|---|---|
| API | Calls HTTP API | OpenAPI + API-CATALOG + AUTHZ-MATRIX + Playwright/API test |
| Event | Publishes domain/frontend event | Event contract + handler + test |
| Route | Navigates to internal route | Router route + SCREEN-MAP row + auth/capability rule |
| Download | Calls file/export endpoint | API contract + classification/export permission + test |
| External link | Opens external URL | Allowlisted domain + safe target attributes + test |
| Local-only | UI-only action such as expand/collapse | Local-only rationale + component test |

## 3. Link Registry

| Link ID / Action ID | Screen ID | Text | Link Type | Target | Target Exists? | Permission / Capability | Safe External Handling | Test Ref | Status |
|---|---|---|---|---|---:|---|---|---|---|
| `risk.view` | SCR-003 | View Risk | Internal route | `/risks/:id` | Yes | `risk:read` | N/A | TC-042 | PASS |

## 4. Disabled and Hidden Action Rules

| Action ID | Disabled/Hidden Condition | User-Facing Reason Required | Permission/Entitlement Source | Test Ref |
|---|---|---:|---|---|
| Replace | Replace | Yes | SECURITY.md / BILLING-ENTITLEMENT.md / FEATURE-FLAGS.md | Replace |

Rules:

- Disabled future features must not render as clickable links or active buttons.
- Hidden permission-sensitive actions must still be tested by removing the permission and proving the action is absent or disabled.
- Disabled state must include a reason when the user can see the disabled control.

## 5. Prohibited UI Patterns

| Pattern | Why Prohibited | Required Alternative |
|---|---|---|
| `<a href="#">` | Fake link; creates dead action | Use real route or disabled text with reason |
| `<a href="">` | Empty navigation | Use real route or no anchor |
| Clickable-looking `<span>` | Accessibility and executability failure | Use button/link with action ID |
| Empty `onClick={() => {}}` | Dead button | Implement handler or remove action |
| Button without `data-action-id` | Cannot reconcile or test | Add stable action ID |
| External link without allowlist/safe target | Phishing/tabnabbing risk | Use approved ExternalLink component |

## 6. Playwright / UI Proof Matrix

| Screen ID | Action ID | Test File | Test Case | Authorized Behaviour | Unauthorized Behaviour | Error Behaviour | Status |
|---|---|---|---|---|---|---|---|
| SCR-003 | `risk.create` | `risk.spec.ts` | TC-041 | Creates risk | Button hidden/disabled without permission | Shows validation/API error | PASS |

## 7. Acceptance Criteria

- [ ] Every button, link, menu item, export, form submit, bulk action, workflow command, and clickable text has an action ID or documented link ID.
- [ ] Every action maps to exactly one declared behaviour type.
- [ ] Every API-backed action maps to OpenAPI, API-CATALOG, AUTHZ-MATRIX, DATA-MAP, and screen contract.
- [ ] Every internal link target exists in router source and SCREEN-MAP.
- [ ] Every external link is allowlisted and uses safe external link handling.
- [ ] Every permission-sensitive action has authorized and unauthorized tests.
- [ ] No prohibited UI pattern exists in production UI code.

## Anti-Vibe Checks

- [ ] No dead buttons.
- [ ] No fake links.
- [ ] No clickable text without accessible role and mapped behaviour.
- [ ] No action visible to a user who cannot execute it unless explicitly disabled with reason.
~~~

### 57.9 Frontend Implementation Standard

Interactive UI elements must carry stable identifiers for automated reconciliation.

~~~tsx
<Button
  data-screen-id="SCR-003"
  data-action-id="risk.create"
  onClick={handleCreateRisk}
  disabled={!canCreateRisk}
>
  Create Risk
</Button>

<Link
  data-screen-id="SCR-003"
  data-action-id="risk.view"
  to={`/risks/${risk.id}`}
>
  View Risk
</Link>
~~~

Rules:

- Use `data-screen-id` for screen-level traceability.
- Use `data-action-id` for executable actions and internal navigation links.
- Do not use raw `<a>` for internal routes when the framework provides a router link component.
- Do not render text as clickable unless it uses a semantic link/button role and is registered.
- Every API call from UI must be centralized through an API client that can be scanned for OpenAPI path usage.

### 57.10 Minimum Playwright Proof

Every material screen must include tests for:

| Test | Purpose |
|---|---|
| Authorized screen load | Proves route, data load, and auth context work |
| Unauthorized user | Proves redirect, forbidden, hidden, or disabled behaviour |
| Action ID inventory | Proves visible executable elements have registered IDs |
| Enabled action execution | Proves button/link actually performs mapped behaviour |
| Disabled action reason | Proves disabled controls are not confusing dead UI |
| Link navigation | Proves internal routes and external links resolve safely |
| API path interception | Proves UI calls documented OpenAPI paths only |
| Permission removal | Proves restricted actions disappear or become disabled |
| Error state | Proves failed API/event/download has user-visible recovery path |

### 57.11 API Client Standard for Frontend Calls

Frontend code should not scatter raw URL strings across components. Use a typed API client or endpoint registry so CI can compare frontend API calls to OpenAPI and API-CATALOG.

~~~typescript
// GOOD: endpoint key maps to OpenAPI path and method
api.risks.create({ body });

// BAD: unregistered raw URL inside component
fetch('/api/v1/risks', { method: 'POST', body: JSON.stringify(body) });
~~~

Rules:

- Raw API URL strings inside components are prohibited except in approved test fixtures.
- API client endpoint keys must map to OpenAPI method/path pairs.
- Deprecated endpoint keys must fail if used outside an ADR-approved migration window.

### 57.12 Acceptance Criteria

- [ ] `AUTHZ-MATRIX.md` exists and covers every OpenAPI and implementation route.
- [ ] `API-ROUTE-RECONCILIATION.md` proves no shadow or ghost APIs.
- [ ] `UI-ACTION-MAP.md` covers every executable frontend action and link.
- [ ] Every route declares explicit auth metadata.
- [ ] Every protected endpoint has negative and positive authorization tests.
- [ ] Every public endpoint has public reason, abuse controls, rate limit, and data exposure review.
- [ ] Every permission used in route code, UI code, screen docs, or API docs exists in SECURITY.md.
- [ ] Every enabled UI action executes its mapped behaviour in Playwright or component tests.
- [ ] No fake link, dead link, empty handler, or clickable-looking text exists in production UI.
- [ ] Gates 29–34 pass.

### 57.13 Anti-Vibe Checks

- [ ] No route is considered secure because “the controller checks it later.” Security metadata must be declared at route registration.
- [ ] No endpoint is considered complete without 401/403/cross-tenant tests.
- [ ] No UI action is considered complete because it has `onClick`; it must be registered, mapped, and tested.
- [ ] No text is styled as a link unless it is a real link or action.
- [ ] No route, endpoint, action, or permission exists only in code.

---

## 58. v2.3.4 AuthN/AuthZ, Executability, and Shadow API Gate Overlay

### 58.1 Purpose

This gate extends §§47, 52, 54, and 56. v2.3.3 proved the screen universe; v2.3.4 proves that every screen action and every API route is executable, authorized, reconciled, and tested.

### 58.2 Additional Gate Dimensions

Add these dimensions to the scoring model when authenticated APIs or frontends exist:

| Dimension | Evidence | Max Score |
|---|---|---:|
| Auth metadata coverage | Route source, runtime route dump, AUTHZ-MATRIX | 15 |
| Authorization test coverage | TESTING-STRATEGY, endpoint tests, EVIDENCE.md | 15 |
| Permission registry parity | SECURITY.md, AUTHZ-MATRIX, route source, UI-ACTION-MAP | 15 |
| Shadow/ghost API reconciliation | API-ROUTE-RECONCILIATION, OpenAPI, API-CATALOG, router source | 15 |
| UI action/link executability | UI-ACTION-MAP, SCR contracts, Playwright/component tests | 20 |
| Dead link/action scan | Frontend source scan, route scan, Playwright evidence | 10 |
| Runtime startup guard | App startup route metadata validation evidence | 10 |

Normalize scoring back to 100 or explicitly declare the expanded score. Do not mark a product build-ready if this overlay is applicable and unscored.

### 58.3 Additional Automatic NO-GO Conditions

The pack is NO-GO if any applicable condition exists:

- Any route lacks explicit `authRequired: true|false` metadata.
- Any protected route lacks permission, policy, or tenant-scope decision.
- Any public route lacks public reason, rate limit, abuse controls, and public register row.
- Any protected endpoint lacks 401 no-token, 401 invalid-token, 403 missing-permission, cross-tenant, and authorized-path tests.
- Any permission used in route code, UI code, OpenAPI extension, API-CATALOG, SCREEN-MAP, SCR contract, or UI-ACTION-MAP is missing from SECURITY.md and AUTHZ-MATRIX.
- Any implemented route is missing from OpenAPI/API-CATALOG/AUTHZ-MATRIX.
- Any OpenAPI route has no implementation and is not explicitly marked non-buildable by DEC.
- Any frontend API call targets a path not present in OpenAPI.
- Any button, link, menu item, export, bulk action, form submit, workflow action, or clickable text lacks registered action/link ID and mapped behaviour.
- Any `href="#"`, empty href, fake clickable text, unresolved internal route, unsafe external link, or empty click handler appears in production UI.
- Any startup route metadata guard is absent or failing.

### 58.4 Gate 29 — Auth Metadata Coverage Gate

| Check | Required Result |
|---|---|
| Every route declares `authRequired` | PASS |
| Protected route has permission/policy | PASS |
| Protected route has tenant-scope decision | PASS |
| Public route has public reason and register row | PASS |
| Platform/admin override has DEC reference | PASS or N/A |

### 58.5 Gate 30 — Permission Registry Parity Gate

| Source | Must Match |
|---|---|
| Route metadata permissions | PERMISSION-REGISTRY.md + SECURITY.md + AUTHZ-MATRIX.md |
| OpenAPI security extensions | PERMISSION-REGISTRY.md + SECURITY.md + AUTHZ-MATRIX.md |
| API-CATALOG permissions | PERMISSION-REGISTRY.md + SECURITY.md + AUTHZ-MATRIX.md |
| SCREEN-MAP/SCR permissions | PERMISSION-REGISTRY.md + SECURITY.md + AUTHZ-MATRIX.md |
| UI-ACTION-MAP permissions | PERMISSION-REGISTRY.md + SECURITY.md + AUTHZ-MATRIX.md |
| Tests | Permission names used in tests exist in PERMISSION-REGISTRY.md and map to AUTHZ-MATRIX.md rows |

### 58.6 Gate 31 — 401/403 Endpoint Test Gate

Every protected endpoint must prove:

| Test | Required |
|---|---:|
| no token → 401 | Yes |
| invalid token → 401 | Yes |
| expired token → 401 | Yes |
| valid token, missing permission → 403 | Yes |
| valid token, wrong tenant → 403 or 404 according to SECURITY.md policy | Yes |
| valid token, correct permission/scope → expected result | Yes |
| missing entitlement/disabled feature → expected blocked response | Conditional |
| SoD violation → 403 | Conditional |

### 58.7 Gate 32 — UI Action Executability Gate

| Check | Required Result |
|---|---|
| Every interactive element has `data-action-id`, valid `href/to`, or documented local-only behaviour | PASS |
| Every action ID appears in UI-ACTION-MAP | PASS |
| Every API-backed action maps to OpenAPI/API-CATALOG/AUTHZ-MATRIX/DATA-MAP | PASS |
| Every route navigation maps to router source and SCREEN-MAP | PASS |
| Every disabled action has reason or is hidden | PASS |
| Every enabled material action has Playwright/component proof | PASS |

### 58.8 Gate 33 — Dead Link Gate

Fail on:

- `href="#"`
- `href=""`
- `to="#"`
- clickable `<span>` / `<div>` without semantic role and action registration
- empty `onClick={() => {}}`
- links to missing router paths
- external links outside allowlist or missing safe external handling
- future features rendered as active links

### 58.9 Gate 34 — Shadow/Ghost API Gate

| Mismatch | Result |
|---|---|
| Router route missing from OpenAPI | FAIL |
| Router route missing from API-CATALOG | FAIL |
| Router protected route missing from AUTHZ-MATRIX | FAIL |
| OpenAPI endpoint missing from router | FAIL unless DEC-approved non-buildable/planned and excluded from production |
| API-CATALOG endpoint missing from OpenAPI | FAIL |
| Screen-referenced endpoint missing from OpenAPI/router | FAIL |
| Deprecated endpoint has live caller after removal date | FAIL |

### 58.10 Final v2.3.4 Rule

A SaaS application is not build-ready because APIs exist, screens render, or buttons have click handlers. It is build-ready only when every route is explicitly authenticated or intentionally public, every protected action is authorized and tested, every endpoint reconciles across contract/catalog/code/screen, and every UI action or link is registered, executable, and proven by automated tests.

---

## 59. Traceability Spine and Reconciliation Governance Pack

### 59.1 Purpose

The Traceability Spine and Reconciliation Governance Pack defines the build graph that holds the starter pack together. It prevents documents from becoming disconnected templates by requiring every buildable item to have stable identity, ownership, upstream rationale, downstream implementation mapping, validation, and evidence.

The pack exists because documentation volume alone does not make a SaaS product build-ready. A product is build-ready only when the documents reconcile into a controlled implementation graph that AI agents and engineers can follow without inventing behaviour.

### 59.2 Governing Principle

Every buildable item must have:

1. A stable ID.
2. A named owner.
3. A canonical source-of-truth document.
4. Upstream traceability to requirement, acceptance criteria, flow, rule, or approved decision.
5. Downstream traceability to API, event, entity, job, screen, permission, UI action, test, and evidence where applicable.
6. Reconciliation against adjacent registries.
7. Evidence after implementation.

Any item missing one of these is not build-ready.

### 59.3 Required Traceability Spine

The required implementation spine is:

```text
Business Objective
→ Requirement
→ Acceptance Criteria
→ Flow / Rule / State Machine
→ Entity / Data Model
→ API / Event / Job
→ AuthN/AuthZ / Permission
→ Screen / MFE / UI Action
→ Test Case
→ Evidence
```

A feature is not build-ready if any link in this chain is missing, contradictory, unowned, unverifiable, or not validated by a reconciliation gate.

### 59.4 Required File

| File | Required | Purpose |
|---|---:|---|
| `docs/TRACEABILITY-SPINE.md` | Yes | Master build graph linking requirements, ACs, flows, rules, state machines, entities, APIs, events, jobs, permissions, screens, UI actions, tests, and evidence. |

`TRACEABILITY-SPINE.md` does not replace `RTM.md`. It extends it.

| Document | Role |
|---|---|
| `docs/RTM.md` | Requirement-level traceability. |
| `docs/TRACEABILITY-SPINE.md` | End-to-end build graph across all artifact types. |
| `VALIDATION.md` | Pass/fail gates against the build graph. |
| `EVIDENCE.md` | Proof that implementation and tests passed. |

### 59.5 `TRACEABILITY-SPINE.md` Template

```markdown
# TRACEABILITY-SPINE.md

## Metadata
| Field | Value |
|---|---|
| Document ID | TRACEABILITY-SPINE |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Governance overlay — reconciles sources under §03 hierarchy |
| Last Updated | YYYY-MM-DD |

## 1. Purpose

This document is the master build graph for the system. It links business requirements, acceptance criteria, flows, data, APIs, events, screens, permissions, tests, and evidence.

A feature, module, endpoint, screen, workflow, job, permission, or event is not build-ready unless it appears in this spine with complete upstream and downstream traceability.

---

## 2. Traceability Spine Matrix

| Spine ID | Business Objective | Requirement | AC | Flow / Rule / State Machine | Entity / Data Object | API / Event / Job | Permission / AuthZ | Screen / UI Action | Test Case | Evidence | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| SPINE-001 | Replace | REQ-001 | AC-001 | F-001 / RULE-001 | EntityName | POST /api/v1/example | example:create | SCR-001 / example.submit | TC-001 | EVD-001 | PASS / BLOCKED / DRIFT |

---

## 3. Orphan Artifact Register

An orphan artifact is any entity, endpoint, event, screen, route, permission, job, UI action, test, or evidence item that does not map back to a requirement, AC, or approved decision.

| Orphan ID | Artifact Type | Artifact Name | Found In | Missing Link | Risk | Required Action | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| ORPHAN-001 | Endpoint / Entity / Event / Screen / Permission / Job / Test / UI Action | Replace | Replace | Replace | P0 / P1 / P2 | Remove / Map / Add DEC / Block | Replace | Open / Resolved / Accepted by DEC |

---

## 4. Drift Register

A drift exists when two or more authoritative documents or implementation sources disagree.

| Drift ID | Source A | Source B | Conflict | Higher Authority | Resolution | DEC Ref | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| DRIFT-001 | Replace | Replace | Replace | §03 rank | Align / Create DEC / Block | DEC-NNN | Replace | Open / Resolved / Blocked |

---

## 5. Coverage Summary

| Artifact Type | Total Count | Mapped in Spine | Missing | Coverage % | Required Threshold |
|---|---:|---:|---:|---:|---:|
| Requirements | 0 | 0 | 0 | 0% | 100% |
| Acceptance Criteria | 0 | 0 | 0 | 0% | 100% |
| Flows / Rules / State Machines | 0 | 0 | 0 | 0% | 100% |
| APIs | 0 | 0 | 0 | 0% | 100% |
| Events | 0 | 0 | 0 | 0% | 100% |
| Jobs | 0 | 0 | 0 | 0% | 100% |
| Entities / Data Objects | 0 | 0 | 0 | 0% | 100% |
| Screens / Routes / MFEs | 0 | 0 | 0 | 0% | 100% |
| UI Actions / Links | 0 | 0 | 0 | 0% | 100% |
| Permissions / Policies | 0 | 0 | 0 | 0% | 100% |
| Tests | 0 | 0 | 0 | 0% | 100% |
| Evidence Rows | 0 | 0 | 0 | 0% | 100% |

---

## 6. Build Graph Rules

- Every requirement maps to at least one acceptance criterion or approved out-of-scope decision.
- Every acceptance criterion maps to at least one flow, rule, API, event, job, screen, or testable non-functional requirement.
- Every API maps to data effects, authorization, test, and evidence.
- Every screen maps to route, MFE/module, APIs, UI actions, permissions, tests, and evidence.
- Every UI action maps to handler, API/event/route/local behaviour, permission decision, success state, error state, and test.
- Every event maps to producer, trigger, payload schema, consumer, idempotency rule, DLQ policy, and test.
- Every persistent entity maps to owner, ERD, RLS/tenant isolation where applicable, classification, retention, and data effects.
- Every permission maps to API routes and UI actions.
- Every test maps back to requirement/AC/flow and forward to evidence.
- Every evidence row maps back to the build item it proves.

---

## 7. Acceptance Criteria

- [ ] Every in-scope requirement appears in the spine.
- [ ] Every in-scope AC appears in the spine.
- [ ] Every API endpoint appears in the spine.
- [ ] Every screen, frontend route, and material UI action appears in the spine.
- [ ] Every persistent entity and event appears in the spine.
- [ ] Every permission/policy used by API or UI appears in the spine.
- [ ] No unresolved P0/P1 orphan remains.
- [ ] No unresolved P0/P1 drift remains.
- [ ] Coverage summary reaches required thresholds.
- [ ] Evidence linkage exists for every item marked done.
```

### 59.6 Adjacent Registry Reconciliation

`TRACEABILITY-SPINE.md` must be reconciled with these documents before GO status:

| Spine Column / Concept | Must Reconcile With |
|---|---|
| Requirement / AC | `docs/RTM.md`, `PRODUCT-SCOPE.md`, `TASKS.md` |
| Flow / Rule / State Machine | `docs/FLOWS.md`, `docs/CANONICAL-FLOWS.md`, module implementation specs |
| Entity / Data Object | `docs/DATA-MODEL.md`, `docs/shared/SHARED-DATA.md`, `docs/DATA-MAP.md`, `docs/ERD.md`, `docs/RLS-TABLE-REGISTRY.md` |
| API / Event / Job | `openapi/openapi.yaml`, `docs/API-CATALOG.md`, `docs/shared/SHARED-EVENTS.md`, event schemas, `docs/RUNBOOKS.md` |
| Permission / AuthZ | `docs/SECURITY.md`, `docs/AUTHZ-MATRIX.md`, OpenAPI security, route metadata |
| Screen / UI Action | `docs/SCREEN-MAP.md`, `docs/MFE-MAP.md`, `docs/screens/SCR-*.md`, `docs/UI-ACTION-MAP.md` |
| Test Case | `docs/TESTING-STRATEGY.md`, test files, contract/security/E2E test manifests |
| Evidence | `EVIDENCE.md`, CI logs, BOT-STATE progress logs |

### 59.7 Orphan Rules

An orphan artifact is not automatically wrong. It is wrong if it remains unresolved.

| Orphan Type | Common Cause | Required Resolution |
|---|---|---|
| API exists in code but not docs | Shadow route | Remove route or add OpenAPI/API-CATALOG/AUTHZ/DATA-MAP/SPINE rows |
| OpenAPI endpoint has no implementation | Ghost endpoint | Implement, remove, or mark planned/non-buildable by DEC |
| UI action exists without mapped behaviour | Dead button risk | Add UI-ACTION-MAP/SCR/test mapping or remove action |
| Permission exists but no API/UI uses it | Dead permission | Remove or link to planned DEC-approved work |
| Entity exists without owner/flow/API | Data model drift | Add ownership, flows, ERD/data-map references, or remove |
| Event exists without consumer/test | Integration drift | Add consumer/DLQ/test or remove event |
| Test exists without AC/feature | False coverage | Link to AC/DEC or delete |
| Evidence exists without build item | Misleading proof | Link to SPINE row or remove from release evidence |

### 59.8 Drift Rules

Drift must be resolved by authority, not preference.

| Drift | Resolution Rule |
|---|---|
| OpenAPI vs route source | OpenAPI is contract authority; route source must align unless OpenAPI is corrected via DEC/ADR. |
| API-CATALOG vs AUTHZ-MATRIX | Security/AUTHZ facts must reconcile; protected/public status cannot differ. |
| SCREEN-MAP vs router/MFE source | Missing route or undocumented route fails gate 25/32. |
| DATA-MAP vs implementation | Any implemented read/write not in DATA-MAP is shadow data behaviour. |
| SHARED-DATA vs ERD | Entity ownership and relationships must align; unresolved difference blocks build-ready signoff. |
| RTM vs TRACEABILITY-SPINE | RTM anchors requirements; TRACEABILITY-SPINE must reflect downstream build graph. |

### 59.9 Final Rule for AI Agents

Before implementing any item, an AI agent must be able to answer these questions from repository files:

1. What requirement, AC, flow, rule, or DEC authorizes this item?
2. What source-of-truth document defines it?
3. Who owns it?
4. What data does it read/write?
5. What API/event/job/screen/action/permission does it affect?
6. What tests prove it?
7. What evidence will close it?

If any answer is missing, the agent must not invent the answer. It must add or update `docs/INPUTS-NEEDED.md`, `docs/TRACEABILITY-SPINE.md`, or the relevant registry, then stop or self-resolve according to §02.4.

---

## 60. v2.3.5 Build Graph Completeness Gate Overlay

### 60.1 Purpose

This overlay upgrades the GO/NO-GO model by making the traceability spine a hard build-readiness dependency. It prevents a false-positive where a project has many strong documents, but no proof that the documents connect into an executable, testable, evidence-backed build graph.

### 60.2 Scoring Overlay

Add these checks to the build-readiness score when §59 is applicable.

| Area | Points | Evidence |
|---|---:|---|
| Spine matrix complete for in-scope build items | 20 | `TRACEABILITY-SPINE.md §2` |
| Orphan register complete and P0/P1 resolved | 15 | `TRACEABILITY-SPINE.md §3` |
| Drift register complete and P0/P1 resolved | 15 | `TRACEABILITY-SPINE.md §4` |
| Coverage summary reaches required thresholds | 15 | `TRACEABILITY-SPINE.md §5` |
| Adjacent registries reconciled | 15 | API-CATALOG, AUTHZ-MATRIX, DATA-MAP, SCREEN-MAP, UI-ACTION-MAP, RTM, TESTING-STRATEGY |
| Evidence linkage complete for done items | 10 | `EVIDENCE.md`, CI logs, BOT-STATE logs |
| CI gates 35–38 implemented or explicitly waived by DEC | 10 | `VALIDATION.md`, CI pipeline |
| **Total** | **100** |  |

Normalize scoring back to 100 if combining with §47, §52, §54, §56, or §58 overlays. Do not mark a project build-ready if this overlay is applicable and unscored.

### 60.3 Automatic NO-GO Conditions

The pack is NO-GO if any applicable condition exists:

- `docs/TRACEABILITY-SPINE.md` is missing.
- Any in-scope requirement, AC, API, event, persistent entity, screen, UI action, permission, job, or test is missing from the spine.
- Any P0/P1 orphan artifact remains unresolved.
- Any P0/P1 drift remains unresolved.
- Any item is marked done without an `EVD-NNN` evidence reference.
- Any implemented route, UI action, entity write, event, job, or permission has no upstream requirement/AC/DEC.
- Any OpenAPI/API-CATALOG/AUTHZ-MATRIX/DATA-MAP/SCREEN-MAP/UI-ACTION-MAP inconsistency is known and unresolved.
- Gates 35–38 are absent, failing, or bypassed without DEC approval.

### 60.4 Gate 35 — Traceability Spine Coverage Gate

| Check | Required Result |
|---|---|
| Every in-scope requirement has a spine row | PASS |
| Every AC has at least one downstream implementation/test mapping | PASS |
| Every API endpoint appears in spine | PASS |
| Every event appears in spine | PASS |
| Every persistent entity appears in spine | PASS |
| Every screen/route/MFE entry appears in spine | PASS |
| Every material UI action/link appears in spine | PASS |
| Every permission/policy appears in spine | PASS |
| Every test and evidence row maps to a spine row | PASS |

### 60.5 Gate 36 — Orphan Artifact Gate

| Artifact Type | Required Result |
|---|---|
| Endpoint | No endpoint without upstream requirement/AC/DEC and downstream test/evidence |
| Entity/table | No entity without owner, ERD/data-map reference, and data-flow usage or DEC rationale |
| Event/topic | No event without producer, consumer, payload schema, idempotency/DLQ, and test |
| Screen/route | No screen route without SCREEN-MAP/SCR/UI-ACTION-MAP mapping |
| Permission/policy | No permission without API/UI usage or DEC-approved reserved status |
| Job | No background job without trigger, schedule, owner, runbook, test, and evidence |
| Test | No test without AC/feature mapping |
| Evidence | No evidence without build item mapping |

### 60.6 Gate 37 — Drift Resolution Gate

| Drift Source | Required Result |
|---|---|
| OpenAPI ↔ API-CATALOG ↔ router | No mismatch |
| API-CATALOG ↔ AUTHZ-MATRIX ↔ SECURITY.md | No missing or conflicting auth facts |
| API-CATALOG ↔ DATA-MAP | No endpoint missing read/write/event/audit effects |
| SCREEN-MAP ↔ SCR contracts ↔ UI-ACTION-MAP | No unmapped screens/actions |
| DATA-MODEL ↔ SHARED-DATA ↔ ERD ↔ schema/migrations | No ownership/relationship/table drift |
| SHARED-EVENTS ↔ event schemas ↔ consumers | No orphan or schema-drifted events |
| RTM ↔ TRACEABILITY-SPINE ↔ tests/evidence | No done item without proof |

### 60.7 Gate 38 — Evidence Linkage Gate

| Done Claim | Required Evidence |
|---|---|
| API endpoint done | Unit/integration/contract/security tests, OpenAPI/API-CATALOG/AUTHZ/DATA-MAP reconciliation, EVD row |
| Screen done | SCREEN-MAP/SCR/UI-ACTION-MAP reconciliation, Playwright/component tests, EVD row |
| Event done | Schema validation, producer/consumer tests, DLQ/idempotency tests, EVD row |
| Entity/data model done | Migration/schema validation, ERD/DATA-MAP/RLS registry reconciliation, EVD row |
| Permission/AuthZ done | AUTHZ-MATRIX row, 401/403/cross-tenant tests, EVD row |
| Flow done | Flow test or E2E scenario, state-machine guard tests where applicable, EVD row |

### 60.8 Final v2.3.5 Rule

A SaaS application is not build-ready because it has a large documentation pack. It is build-ready only when every buildable item has a stable ID, owner, source-of-truth location, upstream requirement/decision, downstream implementation mapping, reconciliation status, automated validation, and evidence.

The glue is explicit: `TRACEABILITY-SPINE.md` plus gates 35–38.



---

## 61. RBAC, ABAC, SoD, and Access-Control Parity Governance Pack

### 61.1 Purpose

This pack makes role-based access control and authorization parity explicit across backend APIs, frontend screens, UI actions, service accounts, tenant scope, privileged actions, tests, and evidence.

It prevents these failure modes:

- Backend allows an action the frontend hides.
- Frontend shows a button that the backend rejects because it checks a different permission.
- A permission appears in code but not in the role matrix.
- A role receives broad access through wildcard or inherited permissions without audit.
- Tenant isolation is treated as frontend filtering instead of server-side and data-layer control.
- Entitlement, feature flag, and security permission logic are confused.
- Platform admin bypass becomes implicit instead of explicitly approved.

### 61.2 Required Files

| File | Required | Purpose |
|---|---:|---|
| `docs/RBAC-MATRIX.md` | Yes | Canonical role catalog and role-to-permission matrix. |
| `docs/PERMISSION-REGISTRY.md` | Yes | Master permission catalog with resource, action, scope, risk level, ABAC, SoD, audit, and owner. |
| `docs/ACCESS-CONTROL-PARITY.md` | Yes | Reconciles permissions, roles, API routes, UI actions, screens, tests, and evidence. |
| `docs/AUTHZ-MATRIX.md` | Yes | Endpoint/action-level AuthN/AuthZ matrix from §57. |
| `docs/SECURITY.md` | Yes | Security model, tenant isolation, privileged access, audit, and compliance obligations. |

### 61.3 Access-Control Layering Model

Authorization is a layered decision. Passing one layer does not bypass the others.

| Layer | Question Answered | Canonical Document | Enforcement Location |
|---|---|---|---|
| Authentication | Who are you? | `SECURITY.md` | Identity provider, auth middleware |
| RBAC | What permissions do your roles grant? | `RBAC-MATRIX.md`, `PERMISSION-REGISTRY.md` | Backend policy middleware / service layer |
| ABAC | Are contextual conditions satisfied? | `PERMISSION-REGISTRY.md`, `AUTHZ-MATRIX.md` | Backend policy middleware / service layer |
| SoD | Are you prohibited due to conflict of duty? | `PERMISSION-REGISTRY.md`, `SECURITY.md` | Backend policy middleware / workflow service |
| Tenant Scope | Are you operating only inside an allowed tenant/domain? | `AUTHZ-MATRIX.md`, `RLS-TABLE-REGISTRY.md` | API, DB/RLS, service layer |
| Entitlement | Is the tenant subscribed/entitled to the feature? | `BILLING-ENTITLEMENT.md` | Service layer via billing public interface |
| Feature Flag | Is the feature operationally enabled? | `FEATURE-FLAGS.md` | Service layer / frontend capability rendering |
| Account/Tenant Status | Is the user/tenant allowed to act now? | `SECURITY.md`, `BILLING-PLAN.md` | Auth middleware / service layer |
| Audit | Must the action be recorded? | `SECURITY.md`, `PERMISSION-REGISTRY.md`, `AUTHZ-MATRIX.md` | API/service/audit module |

A sensitive action is allowed only when all applicable layers pass:

```text
Authenticated
AND Permission granted
AND ABAC conditions pass
AND SoD conditions pass
AND Tenant scope passes
AND Entitlement allows feature
AND Feature flag allows feature
AND User/tenant status allows action
AND Audit is emitted where required
```

### 61.4 Non-Negotiable Access-Control Rules

1. **Backend authorization is mandatory.** Frontend RBAC is UX, not security.
2. **Code checks permissions, not roles.** Roles grant permissions; routes and services enforce permissions/policies.
3. **No hardcoded role strings in business logic or UI action logic.** Role strings may appear only in RBAC seed/import code, RBAC tests, and `RBAC-MATRIX.md` tooling.
4. **No unregistered permissions.** Every permission must exist in `PERMISSION-REGISTRY.md` before code, OpenAPI, tests, or UI references it.
5. **Frontend uses effective capabilities from the backend.** The frontend must not recreate RBAC logic from raw role names.
6. **Platform admin override is opt-in.** It must be explicit in `PERMISSION-REGISTRY.md`, `AUTHZ-MATRIX.md`, tests, and DEC/ADR for high-risk actions.
7. **Entitlement is not authorization.** A paid tenant does not bypass RBAC/ABAC/SoD. An authorized user does not bypass plan/feature entitlements.
8. **Tenant isolation is enforced server-side and, where applicable, in the data layer.** UI filtering is never sufficient.
9. **Privileged actions require stronger proof.** MFA, step-up, SoD, approval, audit, and negative tests are mandatory where the permission is marked High/Critical risk.
10. **Every access-control decision must be traceable.** Permission → role → API/UI action → tests → evidence must reconcile.

### 61.5 `RBAC-MATRIX.md` Template

```markdown
# RBAC-MATRIX.md

## Metadata
| Field | Value |
|---|---|
| Document ID | RBAC-MATRIX |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Source of Truth Level | Security registry; reconciles with SECURITY.md and PERMISSION-REGISTRY.md |
| Last Updated | YYYY-MM-DD |

## 1. Role Catalog

| Role ID | Role Key | Role Name | Description | Tenant Scoped | Privileged | Default Role | Assignable By | Owner | Status |
|---|---|---|---|---:|---:|---:|---|---|---|
| ROLE-001 | `tenant_admin` | Tenant Admin | Manages tenant users and configuration | Yes | Yes | No | Platform Admin / Tenant Owner | Security Owner | Active |
| ROLE-002 | `viewer` | Viewer | Read-only access to assigned tenant resources | Yes | No | Yes | Tenant Admin | Product Owner | Active |

## 2. Role-to-Permission Matrix

| Permission | Description | Tenant Admin | Viewer | Approver | Platform Admin | System Service |
|---|---|---:|---:|---:|---:|---:|
| `risk:list` | List risks | ✓ | ✓ | ✓ | ✓ | ✗ |
| `risk:create` | Create risk | ✓ | ✗ | ✗ | ✓ | ✗ |
| `risk:approve` | Approve risk | ✗ | ✗ | ✓ | ✓* | ✗ |

`*` Platform Admin grant must follow override policy and audit requirements in PERMISSION-REGISTRY.md.

## 3. Role Assignment Rules

| Role | Who Can Assign | Approval Required | MFA Required | Audit Event | SoD Restriction |
|---|---|---:|---:|---|---|
| `tenant_admin` | Platform Admin / Tenant Owner | Yes | Yes | `rbac.role.assigned` | Requester cannot assign own privileged role |
| Replace | Replace | Replace | Replace | Replace | Replace |

## 4. High-Risk Role Register

| Role | Risk | Compensating Controls | Review Frequency | Owner |
|---|---|---|---|---|
| `platform_admin` | Cross-tenant privileged administration | MFA, JIT, audit, SoD, approval, session recording if applicable | Monthly | Security Owner |

## 5. Acceptance Criteria

- [ ] Every role has a stable role key and owner.
- [ ] Every role assignment rule defines assigner, approval, MFA, audit, and SoD where applicable.
- [ ] Every permission in PERMISSION-REGISTRY.md appears in the role-to-permission matrix or is marked system-only/reserved.
- [ ] No wildcard permission exists unless approved by ADR and risk accepted.
- [ ] Platform Admin override is explicit, audited, and tested.
```

### 61.6 `PERMISSION-REGISTRY.md` Template

```markdown
# PERMISSION-REGISTRY.md

## Metadata
| Field | Value |
|---|---|
| Document ID | PERMISSION-REGISTRY |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Last Updated | YYYY-MM-DD |

## 1. Permission Catalog

| Permission ID | Permission Key | Resource | Action | Scope | Risk Level | Description | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| PERM-001 | `risk:submit` | Risk | Submit | Tenant | Medium | Submit a risk for approval | Risk Owner | Active |
| PERM-002 | `user:role.assign` | UserRole | Assign | Tenant | Critical | Assign roles to tenant users | Security Owner | Active |

## 2. Permission Enforcement Matrix

| Permission | Used By API Routes | Used By UI Actions | ABAC Rule | SoD Rule | Entitlement / Flag | MFA / Step-Up | Audit Event | Negative Tests | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `risk:submit` | POST `/api/v1/risks/{id}/submit` | `risk.submit` | `tenant_scope` | N/A | Replace or N/A | No | `risk.submitted` | TC-041, TC-042 | EVD-041 |
| `user:role.assign` | POST `/api/v1/users/{id}/roles` | `user.role.assign` | `tenant_scope` | `requester_not_target` | N/A | Yes | `user.role.assigned` | TC-110, TC-111 | EVD-110 |

## 3. ABAC Rule Registry

| ABAC Rule | Description | Inputs | Failure Behaviour | Owner | Tests |
|---|---|---|---|---|---|
| `tenant_scope` | Actor tenant must match target tenant or approved cross-tenant admin context | actor.tenantId, target.tenantId | 403 or 404 per SECURITY.md policy | Security Owner | Replace |
| Replace | Replace | Replace | Replace | Replace | Replace |

## 4. SoD Rule Registry

| SoD Rule | Description | Applies To Permissions | Failure Behaviour | Owner | Tests |
|---|---|---|---|---|---|
| `requester_not_approver` | User who requested an item cannot approve the same item | `risk:approve`, Replace | 403 | Workflow Owner | Replace |
| `requester_not_target` | User cannot grant privileged access to themselves | `user:role.assign` | 403 | Security Owner | Replace |

## 5. Privileged Permission Register

| Permission | Risk Level | Requires MFA | Requires Step-Up | Requires Approval | Requires SoD | Requires Audit | Review Frequency |
|---|---|---:|---:|---:|---:|---:|---|
| `user:role.assign` | Critical | Yes | Yes | Yes | Yes | Yes | Monthly |
| Replace | Replace | Replace | Replace | Replace | Replace | Replace | Replace |

## 6. Reserved / System-Only Permissions

| Permission | Reason | Used By | Human Assignable | Expiry / Review |
|---|---|---|---:|---|
| Replace | Replace | Replace | No | Replace |

## 7. Acceptance Criteria

- [ ] Every permission used anywhere in code/docs/tests/metadata exists in this registry.
- [ ] Every permission has resource, action, scope, risk level, owner, and status.
- [ ] Every permission maps to API route(s), UI action(s), or system-only rationale.
- [ ] Every high-risk permission has MFA/step-up/approval/SoD/audit decisions.
- [ ] Every ABAC and SoD rule has failure behaviour and tests.
- [ ] No active permission is orphaned from RBAC-MATRIX.md unless system-only/reserved.
```

### 61.7 `ACCESS-CONTROL-PARITY.md` Template

```markdown
# ACCESS-CONTROL-PARITY.md

## Metadata
| Field | Value |
|---|---|
| Document ID | ACCESS-CONTROL-PARITY |
| Version | Replace |
| Status | Draft / Review / Approved |
| Owner | Replace |
| Last Updated | YYYY-MM-DD |

## 1. Purpose

This report proves that authorization is consistent across permission registry, RBAC roles, APIs, UI actions, screens, tests, and evidence.

## 2. Access-Control Parity Matrix

| ACP ID | Permission | Role(s) Granted | API Route(s) | UI Action(s) | Screen(s) | ABAC | SoD | Entitlement / Flag | Negative Tests | Evidence | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ACP-001 | `risk:submit` | Risk Owner, Tenant Admin | POST `/api/v1/risks/{id}/submit` | `risk.submit` | SCR-007 | `tenant_scope` | N/A | Replace or N/A | TC-041, TC-042 | EVD-041 | PASS |

## 3. Frontend/Backend Permission Mismatch Register

| Finding ID | UI Permission | Backend Permission | Screen / API | Risk | Required Fix | Owner | Status |
|---|---|---|---|---|---|---|---|
| ACP-FIND-001 | Replace | Replace | Replace | Replace | Replace | Replace | Open |

## 4. Excessive Permission Register

| Finding ID | Role | Permission | Why Excessive | Risk | Required Action | Owner | Status |
|---|---|---|---|---|---|---|---|
| ACP-EXCESS-001 | Replace | Replace | Replace | Replace | Remove / Justify / ADR | Replace | Open |

## 5. Missing Permission Register

| Finding ID | Artifact | Missing Permission | Impact | Required Action | Owner | Status |
|---|---|---|---|---|---|---|
| ACP-MISS-001 | Replace | Replace | Replace | Add registry row / remove artifact / block | Replace | Open |

## 6. Coverage Summary

| Artifact Type | Total | Mapped to Permission | Missing | Coverage % | Required Threshold |
|---|---:|---:|---:|---:|---:|
| Protected API routes | 0 | 0 | 0 | 0% | 100% |
| Permission-sensitive UI actions | 0 | 0 | 0 | 0% | 100% |
| Privileged permissions | 0 | 0 | 0 | 0% | 100% |
| Roles | 0 | 0 | 0 | 0% | 100% |
| Negative auth tests | 0 | 0 | 0 | 0% | 100% |

## 7. Acceptance Criteria

- [ ] Every permission in PERMISSION-REGISTRY.md appears in the parity matrix.
- [ ] Every protected API route maps to one primary permission/policy.
- [ ] Every permission-sensitive UI action maps to the same permission as the backend route/action it invokes.
- [ ] Every role assignment in RBAC-MATRIX.md is represented.
- [ ] Every high-risk permission has negative tests and evidence.
- [ ] No open P0/P1 frontend/backend permission mismatch remains.
- [ ] No open P0/P1 excessive permission remains.
- [ ] No open P0/P1 missing permission remains.
```

### 61.8 API and Route Metadata Requirements

Every protected route must declare access-control metadata that can be extracted by CI and startup guards.

| Metadata | Required | Example |
|---|---:|---|
| `authRequired` | Yes | `true` |
| `permission` or `policy` | Yes for protected routes | `risk:submit` |
| `abac` | Conditional | `tenant_scope` |
| `sod` | Conditional | `requester_not_approver` |
| `tenantScope` | Conditional for multi-tenant products | `tenant` |
| `mfaRequired` | Conditional for privileged actions | `true` |
| `audit` | Yes for sensitive actions | `true` |
| `publicReason` | Yes for public routes | `healthcheck`, `public_marketing` |

Bad:

```typescript
fastify.post('/api/v1/risks/:id/approve', approveRisk);
```

Good:

```typescript
fastify.post(
  '/api/v1/risks/:id/approve',
  {
    preHandler: [requireAuth(), requirePermission('risk:approve'), requireTenantScope()],
    config: {
      authRequired: true,
      permission: 'risk:approve',
      abac: 'tenant_scope',
      sod: 'requester_not_approver',
      audit: true,
    },
  },
  approveRisk,
);
```

### 61.9 Frontend Capability Requirements

Frontend components must consume effective capabilities from the backend. They must not infer access from raw roles or plan strings.

Required capability payload shape:

```typescript
interface EffectiveCapabilities {
  userId: string;
  tenantId: string;
  permissions: string[];
  features: Record<string, boolean>;
  flags: Record<string, boolean | string>;
  deniedReasons?: Record<string, string>;
}
```

Rules:
- UI shows/hides/enables/disables actions based on effective capabilities, not raw role names.
- Any disabled permission-sensitive action must have a user-safe reason or be hidden according to the UX contract.
- The backend must still enforce authorization for every API call.
- UI permission keys must match `PERMISSION-REGISTRY.md`; no UI-only permission strings are allowed without registry entries.

### 61.10 Service Account and Machine Identity Requirements

Service accounts are not exempt from RBAC/AuthZ controls.

| Requirement | Rule |
|---|---|
| Service account registry | Every service account appears in `SECURITY.md` or `PERMISSION-REGISTRY.md` service-account section. |
| Minimum permissions | Service accounts receive only permissions required for documented flows. |
| No human role reuse | Service accounts must not reuse broad human roles unless approved by ADR. |
| Credential rotation | Rotation appears in `cert-rotation.md` or secrets rotation runbook. |
| Audit | Machine actions are logged with service account ID and correlation ID. |
| Tests | Service account positive/negative authorization tests exist for critical flows. |

### 61.11 Access-Control Task Definition of Done

For any new or changed permission, role, API route, UI action, admin page, service account, or privileged workflow:

```markdown
[ ] Permission exists in PERMISSION-REGISTRY.md before code is written.
[ ] Role grants updated in RBAC-MATRIX.md, or permission marked system-only/reserved.
[ ] API route row exists in AUTHZ-MATRIX.md with auth, permission, ABAC, SoD, tenant scope, audit, and negative tests.
[ ] UI action row exists in UI-ACTION-MAP.md if user-facing or admin-facing.
[ ] ACCESS-CONTROL-PARITY.md row proves frontend/backend/role/test/evidence consistency.
[ ] Backend checks permission/policy server-side.
[ ] Frontend uses effective capabilities from backend; no hardcoded role check.
[ ] 401, invalid-token, 403 missing-permission, cross-tenant, SoD failure, and positive-path tests exist where applicable.
[ ] High-risk permission has MFA/step-up/approval/SoD/audit controls where applicable.
[ ] EVIDENCE.md contains validation proof.
[ ] Gates 39–44 pass.
```

### 61.12 Automatic NO-GO Conditions

A project is NO-GO if any applicable condition exists:

- `PERMISSION-REGISTRY.md` is missing while protected APIs or UI actions exist.
- `RBAC-MATRIX.md` is missing while roles exist.
- `ACCESS-CONTROL-PARITY.md` is missing while both UI and APIs use permissions.
- A permission appears in code, OpenAPI, AUTHZ-MATRIX, SCREEN-MAP, SCR, UI-ACTION-MAP, tests, or seed data but not in `PERMISSION-REGISTRY.md`.
- A protected API route has no permission/policy metadata.
- A UI action checks a different permission than the backend API it calls.
- Business logic or frontend action logic checks raw role strings directly.
- A high-risk permission lacks MFA/step-up, SoD, audit, negative tests, or evidence where required.
- Platform Admin override is implicit, undocumented, or untested.
- Tenant isolation is enforced only in the UI.
- Any P0/P1 access-control parity finding remains open.

---

## 62. v2.3.6 RBAC/AuthZ Parity Gate Overlay

### 62.1 Purpose

This overlay upgrades the build-readiness model by requiring provable parity between roles, permissions, API authorization, UI action visibility, tenant scope, tests, and evidence.

### 62.2 Scoring Overlay

| Area | Points | Evidence |
|---|---:|---|
| Permission registry completeness | 20 | `PERMISSION-REGISTRY.md` |
| RBAC role-to-permission matrix completeness | 15 | `RBAC-MATRIX.md` |
| API/AuthZ parity | 20 | `AUTHZ-MATRIX.md`, route metadata, API tests |
| UI/AuthZ parity | 15 | `UI-ACTION-MAP.md`, `SCREEN-MAP.md`, Playwright/component tests |
| Privileged action controls | 15 | MFA/step-up/SoD/audit/approval tests and evidence |
| Access-control parity report | 10 | `ACCESS-CONTROL-PARITY.md` |
| CI gates 39–44 implemented | 5 | `VALIDATION.md`, CI logs |
| **Total** | **100** |  |

Normalize scoring back to 100 if combining with §47, §52, §54, §56, §58, or §60 overlays.

### 62.3 Gate 39 — Permission Registry Coverage Gate

| Check | Required Result |
|---|---|
| Every permission in backend code exists in PERMISSION-REGISTRY.md | PASS |
| Every permission in frontend code exists in PERMISSION-REGISTRY.md | PASS |
| Every permission in OpenAPI/API-CATALOG/AUTHZ-MATRIX exists in PERMISSION-REGISTRY.md | PASS |
| Every permission in SCREEN-MAP/SCR/UI-ACTION-MAP exists in PERMISSION-REGISTRY.md | PASS |
| Every permission in tests/fixtures/seed data exists in PERMISSION-REGISTRY.md | PASS |
| No active permission lacks owner, risk level, resource/action/scope, and status | PASS |

### 62.4 Gate 40 — RBAC Matrix Parity Gate

| Check | Required Result |
|---|---|
| Every permission is assigned to at least one role or marked system-only/reserved | PASS |
| Every role in identity provider/seed data exists in RBAC-MATRIX.md | PASS |
| Every role in RBAC-MATRIX.md exists in identity provider/seed data or migration plan | PASS |
| No wildcard permission exists without ADR and risk acceptance | PASS |
| Every privileged role has review frequency and owner | PASS |
| No default role grants high-risk permissions unless explicitly approved | PASS |

### 62.5 Gate 41 — API/AuthZ Parity Gate

| Check | Required Result |
|---|---|
| Every protected route has auth metadata | PASS |
| Every protected route maps to a permission/policy in PERMISSION-REGISTRY.md | PASS |
| Every protected route appears in AUTHZ-MATRIX.md | PASS |
| Every protected route has 401, invalid-token, 403, cross-tenant, and positive-path tests where applicable | PASS |
| Every route with `audit=true` has an audit assertion test | PASS |
| Every public route has explicit public reason | PASS |

### 62.6 Gate 42 — UI/AuthZ Parity Gate

| Check | Required Result |
|---|---|
| Every permission-sensitive UI action appears in UI-ACTION-MAP.md | PASS |
| Every UI action permission matches the backend API/action permission | PASS |
| Every screen route has required permission/capability mapping in SCREEN-MAP.md | PASS |
| Frontend action logic consumes effective capabilities, not raw roles | PASS |
| Restricted actions are hidden/disabled consistently with screen contract | PASS |
| Playwright/component tests cover allowed, denied, and disabled/hidden states | PASS |

### 62.7 Gate 43 — Privileged Action Gate

| Check | Required Result |
|---|---|
| Every high/critical permission is listed in privileged permission register | PASS |
| MFA/step-up requirement documented and tested where required | PASS |
| SoD rule documented and tested where required | PASS |
| Approval/JIT rule documented and tested where required | PASS |
| Audit event emitted and asserted in tests | PASS |
| Platform admin override explicit and tested | PASS |
| Periodic access review owner/frequency documented | PASS |

### 62.8 Gate 44 — No Hardcoded Role Check Gate

| Forbidden Pattern | Required Result |
|---|---|
| Direct role string checks in business logic | ZERO |
| Direct role string checks in frontend action visibility logic | ZERO |
| Route handlers bypassing permission middleware | ZERO |
| UI components using raw role names instead of effective capabilities | ZERO |
| Plan/entitlement checks used as permission substitutes | ZERO |
| Platform admin bypass without explicit metadata/DEC | ZERO |

Allowed exceptions must be explicitly scoped to identity-provider integration, RBAC import/export tooling, seed/migration code, or RBAC tests, and must be allowlisted with owner and expiry.

### 62.9 Access-Control Evidence Requirements

| Done Claim | Required Evidence |
|---|---|
| Permission added | PERMISSION-REGISTRY row, RBAC-MATRIX mapping/system-only rationale, tests, EVD row |
| Role added/changed | RBAC-MATRIX row, identity provider/seed parity proof, assignment tests, EVD row |
| Protected API added | AUTHZ-MATRIX row, route metadata, 401/403/cross-tenant tests, audit test if required, EVD row |
| UI action added | UI-ACTION-MAP row, permission parity proof, Playwright/component tests, EVD row |
| Privileged action added | MFA/SoD/approval/audit negative tests, EVD row |
| Service account added | Service account registry, least-privilege mapping, rotation rule, tests, EVD row |

### 62.10 Final v2.3.6 Rule

A SaaS product is not access-control ready because it has authentication middleware or hidden UI buttons. It is access-control ready only when roles, permissions, APIs, UI actions, tenant scope, ABAC, SoD, entitlements, feature flags, tests, and evidence reconcile through the access-control parity documents and gates 39–44.

The explicit access-control spine is:

```text
Role
→ Permission
→ API Route / UI Action / Service Account
→ ABAC / SoD / Tenant Scope / Entitlement / Feature Flag
→ Negative + Positive Tests
→ Evidence
```

---

## 63. Tenant Isolation and RLS End-to-End Assurance Pack

### 63.1 Purpose

This pack upgrades tenant isolation from a documented architecture concern into an executable assurance model. A SaaS product is not tenant-isolation ready merely because APIs check `tenantId` or UI routes are hidden. It is tenant-isolation ready only when tenant context, database roles, RLS policies, non-DB isolation controls, negative tests, and evidence prove that one tenant cannot access, mutate, infer, export, or operate on another tenant's data.

The required control chain is:

```text
Authenticated principal
→ tenant context resolved from trusted auth/session/source
→ tenant context propagated to API/service/job/event/report/export path
→ database/session context set safely and transaction-locally
→ runtime DB role has no unsafe RLS bypass
→ RLS or RLS-equivalent policy enforces tenant boundary
→ non-DB stores enforce equivalent tenant boundary
→ cross-tenant negative tests pass
→ evidence is recorded
```

### 63.2 Required Files

| File | Purpose |
|---|---|
| `docs/TENANT-ISOLATION-MODEL.md` | End-to-end tenant isolation architecture and trust boundaries. |
| `docs/RLS-TABLE-REGISTRY.md` | Table-by-table RLS/policy proof and exceptions register. |
| `docs/DB-ROLE-MODEL.md` | Runtime, migration, job, reporting, analytics, and break-glass database roles. |
| `docs/TENANT-CONTEXT.md` | Tenant context source, propagation, transaction-local setting, and pool-leakage controls. |
| `docs/RLS-TEST-MATRIX.md` | Real database cross-tenant positive and negative tests. |
| `docs/NON-DB-TENANT-ISOLATION.md` | Cache, search, blob/file, event, log, analytics, export, and backup tenant isolation controls. |
| `docs/TENANT-ISOLATION-EVIDENCE.md` | Evidence register for introspection results, negative tests, and isolation scans. |

### 63.3 `TENANT-ISOLATION-MODEL.md` Template

```markdown
# TENANT-ISOLATION-MODEL.md

## 1. Tenant Boundary Definition

| Boundary | Tenant Identifier Source | Trusted? | Validation | Owner |
|---|---|---:|---|---|
| HTTP request | Auth token / session claims | Yes / No | Replace | Replace |
| Background job | Job payload / scheduler context | Yes / No | Replace | Replace |
| Event consumer | Event envelope tenantId | Yes / No | Replace | Replace |
| Report/export | Requesting tenant context | Yes / No | Replace | Replace |
| Operator access | Explicit target tenant + approval | Yes / No | Replace | Replace |

## 2. Tenant Isolation Layers

| Layer | Control | Enforcement Point | Evidence |
|---|---|---|---|
| API | AuthN/AuthZ + tenant-scope ABAC | Middleware / service layer | AUTHZ-MATRIX tests |
| Database | RLS / tenant predicate / schema isolation | PostgreSQL policies / DB role | RLS introspection |
| Cache | Tenant-prefixed keys and no cross-tenant wildcard scans | Cache adapter | Cache isolation tests |
| Search | Mandatory tenant filter | Search adapter | Query tests |
| Files/blobs | Tenant-scoped paths + signed URL authz | Storage service | File access tests |
| Events | TenantId in envelope + consumer validation | Event bus + consumer | Event lineage tests |
| Logs | No tenant data leakage; tenantId as metadata only | Logging adapter | Log audit |
| Reports/exports | Tenant-scoped query/export authorization | Report/export service | Export tests |
| Analytics/read models | Tenant partition/filter and no raw cross-tenant reads | Analytics module | Analytics tests |
| Backups/restore | Tenant-aware restore/export procedure | Ops runbook | Drill evidence |

## 3. Isolation Exceptions

| Exception ID | Layer | Reason | Risk | Compensating Control | ADR | Expiry | Owner |
|---|---|---|---|---|---|---|---|
```

### 63.4 Table Classification Standard

Every table must be classified before implementation:

| Classification | Meaning | Tenant Column Required | RLS Required | Example |
|---|---|---:|---:|---|
| `tenant_scoped` | Contains rows owned by one tenant | Yes | Yes | risks, issues, users |
| `tenant_partitioned` | Physically/logically partitioned by tenant | Yes or partition key | Yes / equivalent | tenant analytics |
| `global_reference` | Shared immutable/reference data | No | No, but read-only controls | countries, currencies |
| `system` | Platform/system operational data | Conditional | Conditional | migrations, feature catalog |
| `audit` | Audit data with tenant context | Yes where tenant-specific | Yes / restricted | audit_log |
| `integration` | External/provider metadata | Yes if tenant-specific | Yes | webhooks, api_keys |
| `exception` | Approved non-standard case | Explicit rationale | ADR-defined | rare |

No new table may be merged unless it appears in `RLS-TABLE-REGISTRY.md` with classification and required controls.

### 63.5 Strengthened `RLS-TABLE-REGISTRY.md` Template

```markdown
# RLS-TABLE-REGISTRY.md

## 1. Table RLS Registry

| Table | Owner Module | Classification | Tenant Column | RLS Enabled | FORCE RLS | SELECT Policy | INSERT Policy / WITH CHECK | UPDATE Policy / WITH CHECK | DELETE Policy | Runtime Role | Bypass Allowed | Test Ref | Evidence |
|---|---|---|---|---:|---:|---|---|---|---|---|---:|---|---|
| Replace | Replace | tenant_scoped | tenant_id | Yes | Yes / N/A | Replace | Replace | Replace | Replace | app_runtime | No | TC-RLS-001 | EVD-RLS-001 |

## 2. RLS Exception Register

| Exception ID | Table | Reason | Data Risk | Compensating Control | ADR | Expiry | Owner | Status |
|---|---|---|---|---|---|---|---|---|

## 3. Acceptance Criteria

- [ ] Every table is classified.
- [ ] Every tenant-scoped table has tenant column or approved exception.
- [ ] Every tenant-scoped table has RLS enabled or an approved equivalent isolation pattern.
- [ ] SELECT, INSERT, UPDATE, and DELETE policies are defined where operations exist.
- [ ] INSERT/UPDATE policies include `WITH CHECK` where applicable.
- [ ] FORCE RLS is enabled or explicitly assessed with rationale.
- [ ] Runtime role cannot bypass RLS.
- [ ] Real database negative tests exist and pass.
```

### 63.6 Database Role Model

`DB-ROLE-MODEL.md` must define the role model. The normal application runtime role must not have `BYPASSRLS`.

| DB Role | Purpose | BYPASSRLS Allowed | Login Allowed | Used By | Controls |
|---|---|---:|---:|---|---|
| `app_runtime` | Normal API queries | No | Yes | API/backend | least privilege, RLS enforced |
| `app_job_worker` | Background jobs | No by default | Yes | workers | tenant context required |
| `app_reporting` | Tenant-scoped read-only reports | No | Yes | reporting service | read-only, tenant context required |
| `app_migration` | Migrations | Controlled | CI/CD only | pipeline | separate credentials, audited |
| `app_breakglass` | Emergency access | Exceptional | No/controlled | approved emergency | MFA, approval, session recording, expiry |
| `app_owner` | Object owner | No runtime login | No | schema ownership | not used by app runtime |

Hard rules:

- The application runtime role must never be the table owner for tenant-scoped tables.
- The runtime role must never have `BYPASSRLS`.
- Migration/break-glass roles must be isolated from runtime credentials.
- Any RLS bypass requires ADR, approval, expiry, audit, and evidence.

### 63.7 Tenant Context Propagation Contract

`TENANT-CONTEXT.md` must define the single approved mechanism for tenant context propagation.

For PostgreSQL RLS, the recommended pattern is transaction-local context:

```sql
SET LOCAL app.tenant_id = '<tenant-id>';
```

Canonical policy pattern:

```sql
ALTER TABLE risk_register ENABLE ROW LEVEL SECURITY;
ALTER TABLE risk_register FORCE ROW LEVEL SECURITY;

CREATE POLICY risk_register_tenant_select
ON risk_register
FOR SELECT
USING (tenant_id = current_setting('app.tenant_id', true)::uuid);

CREATE POLICY risk_register_tenant_insert
ON risk_register
FOR INSERT
WITH CHECK (tenant_id = current_setting('app.tenant_id', true)::uuid);

CREATE POLICY risk_register_tenant_update
ON risk_register
FOR UPDATE
USING (tenant_id = current_setting('app.tenant_id', true)::uuid)
WITH CHECK (tenant_id = current_setting('app.tenant_id', true)::uuid);
```

Rules:

- Tenant context must be set transaction-locally, not globally.
- Connection-pool reuse must not leak tenant context.
- No query against tenant-scoped data may run before tenant context is set.
- Jobs and event consumers must establish tenant context explicitly per tenant/work item.
- Reporting/export paths must use tenant context and must not run as bypass roles.
- Operator access must target an explicit tenant and be approved/audited.

### 63.8 RLS Test Matrix

`RLS-TEST-MATRIX.md` must include real database tests, not only mocked repository tests.

| Test ID | Scenario | Expected Result | Layer | Evidence |
|---|---|---|---|---|
| TC-RLS-001 | Tenant A reads own row by ID | Success | DB/API | EVD-RLS-001 |
| TC-RLS-002 | Tenant A reads Tenant B row by ID | No row / 404 / denied | DB/API | EVD-RLS-002 |
| TC-RLS-003 | Tenant A lists records | Only Tenant A rows | DB/API | EVD-RLS-003 |
| TC-RLS-004 | Tenant A updates Tenant B row | 0 rows / denied | DB/API | EVD-RLS-004 |
| TC-RLS-005 | Tenant A inserts row with Tenant B tenant_id | Denied by WITH CHECK | DB | EVD-RLS-005 |
| TC-RLS-006 | Missing tenant context query | Denied / zero rows | DB | EVD-RLS-006 |
| TC-RLS-007 | Job processes Tenant A work item | Tenant A only | Job | EVD-RLS-007 |
| TC-RLS-008 | Report/export for Tenant A | Tenant A only | Report/export | EVD-RLS-008 |
| TC-RLS-009 | Search/cache/file path for Tenant A | Tenant A only | Non-DB | EVD-RLS-009 |
| TC-RLS-010 | Platform/operator targeted access | Explicit tenant + approval + audit | Operator | EVD-RLS-010 |

### 63.9 Non-DB Tenant Isolation

RLS does not protect non-database layers. `NON-DB-TENANT-ISOLATION.md` must define equivalent controls:

| Layer | Required Control | Forbidden Pattern | Test Evidence |
|---|---|---|---|
| Redis/cache | Tenant-prefixed keys; no broad wildcard scans; adapter-enforced tenant key builder | `keys('*')` across tenants | Cache isolation test |
| Search index | Mandatory tenant filter injected by search adapter | UI-supplied tenant filter only | Search isolation test |
| Blob/file storage | Tenant-scoped object path and signed URL authorization | Direct public bucket paths | File isolation test |
| Event bus | TenantId in envelope; producer/consumer validation | Events without tenant context for tenant data | Event consumer test |
| Logs | No tenant data leakage; tenantId only as controlled metadata | PII/business data in logs | Log audit |
| Analytics/read models | Tenant partition/filter; no raw cross-tenant reads except approved analytics pattern | Shared unfiltered aggregate table | Analytics test |
| Reports/exports | Server-side tenant scope; export audit; no client-controlled tenant override | Query param tenant override | Export test |
| Backups/restore | Tenant-aware export/restore runbook; approval and audit | Ad hoc tenant data extraction | Drill evidence |

### 63.10 Tenant Isolation Invariants

Add these to `docs/INVARIANTS.md` where applicable:

| INV-NNN | What it means | What breaks if violated |
|---|---|---|
| INV-T01 | Runtime DB roles must not have `BYPASSRLS`. | RLS can be bypassed by normal application traffic. |
| INV-T02 | Tenant context must be set transaction-locally before tenant-scoped DB access. | Connection-pool leakage or missing context causes data leakage/denial. |
| INV-T03 | Every tenant-scoped table must be registered and have RLS/equivalent controls. | New tables become silent isolation gaps. |
| INV-T04 | INSERT/UPDATE policies must prevent cross-tenant writes using `WITH CHECK` or equivalent. | Users can create/move records into another tenant. |
| INV-T05 | Background jobs, event consumers, reports, and exports must establish explicit tenant context. | Non-request paths bypass tenant isolation. |
| INV-T06 | Non-DB stores must enforce tenant isolation equivalent to DB controls. | Cache/search/files/events leak across tenants. |

### 63.11 Anti-Vibe Checks

- [ ] No tenant-scoped table missing from `RLS-TABLE-REGISTRY.md`.
- [ ] No runtime DB role with `BYPASSRLS`.
- [ ] No tenant context set with session-global `SET` in pooled application code.
- [ ] No repository query against tenant-scoped tables without tenant context.
- [ ] No job/event/report/export path without explicit tenant context.
- [ ] No non-DB store access without tenant filter/key/path enforcement.
- [ ] No RLS claim accepted without introspection evidence and real negative tests.

---

## 64. v2.3.7 Tenant Isolation / RLS Gate Overlay

### 64.1 Purpose

This overlay adds pass/fail assurance for database-enforced and non-DB tenant isolation. It is mandatory for production SaaS and any multi-tenant product.

### 64.2 Scoring Overlay

| Area | Points | Evidence |
|---|---:|---|
| Table classification and registry completeness | 15 | `RLS-TABLE-REGISTRY.md` |
| RLS policy and CRUD coverage | 20 | DB introspection + policy registry |
| DB role and bypass controls | 15 | `DB-ROLE-MODEL.md`, role inspection |
| Tenant context propagation | 15 | `TENANT-CONTEXT.md`, tests |
| Real cross-tenant negative tests | 20 | `RLS-TEST-MATRIX.md`, CI output |
| Non-DB isolation controls | 10 | `NON-DB-TENANT-ISOLATION.md` |
| Evidence and remediation tracking | 5 | `TENANT-ISOLATION-EVIDENCE.md` |
| **Total** | **100** |  |

A project cannot receive GO status if any tenant-scoped table lacks required RLS/equivalent controls, if runtime roles bypass RLS, or if cross-tenant negative tests are missing.

### 64.3 Gate 45 — Tenant Table Classification Gate

| Check | Required Result |
|---|---|
| Every table in migrations/schema appears in table classification inventory | PASS |
| Every tenant-owned table is classified as tenant-scoped/tenant-partitioned/audit/integration or approved exception | PASS |
| Every exception has ADR, owner, risk, compensating control, and expiry | PASS |
| Every global/reference table is read-only or controlled where applicable | PASS |

### 64.4 Gate 46 — RLS Policy Coverage Gate

| Check | Required Result |
|---|---|
| Every tenant-scoped table has RLS enabled or approved equivalent | PASS |
| Every tenant-scoped operation has SELECT/INSERT/UPDATE/DELETE policy where applicable | PASS |
| INSERT/UPDATE policies use `WITH CHECK` where applicable | PASS |
| Policies reference trusted tenant context, not client-provided arbitrary filters | PASS |
| New tables cannot be added without registry row and tests | PASS |

### 64.5 Gate 47 — FORCE RLS / Bypass Role Gate

| Check | Required Result |
|---|---|
| Runtime role has no `BYPASSRLS` | PASS |
| Runtime role is not table owner for tenant-scoped tables | PASS |
| FORCE RLS enabled or assessed with rationale per tenant-scoped table | PASS |
| Migration/break-glass roles are isolated, audited, and not used by runtime | PASS |
| Break-glass access has approval, expiry, MFA, and evidence | PASS |

### 64.6 Gate 48 — Tenant Context Propagation Gate

| Check | Required Result |
|---|---|
| Every API request path sets tenant context before DB access | PASS |
| Tenant context is transaction-local and safe with connection pools | PASS |
| Background jobs and event consumers set tenant context per tenant/work item | PASS |
| Reports/exports set tenant context and cannot override tenant from client input | PASS |
| Missing tenant context fails closed | PASS |

### 64.7 Gate 49 — Cross-Tenant Negative Test Gate

| Test Class | Required Result |
|---|---|
| Tenant A read own row | PASS |
| Tenant A read Tenant B row | Denied / 404 / zero rows |
| Tenant A list records | Tenant A rows only |
| Tenant A update/delete Tenant B row | Denied / zero affected rows |
| Tenant A insert Tenant B tenant_id | Denied by policy |
| Missing tenant context query | Denied / zero rows |
| Job/report/export/search/cache/file path | Tenant-scoped only |

### 64.8 Gate 50 — Non-DB Isolation Gate

| Layer | Required Result |
|---|---|
| Cache keys tenant-scoped and no unsafe wildcard scans | PASS |
| Search queries enforce tenant filters in adapter/service layer | PASS |
| Files/blobs use tenant-scoped path and signed URL authorization | PASS |
| Events carry tenantId and consumers validate it | PASS |
| Logs do not leak tenant business data/PII | PASS |
| Analytics/read models are tenant-filtered or have approved aggregation model | PASS |
| Exports/backups/restores are tenant-authorized and audited | PASS |

### 64.9 Gate 51 — Tenant Isolation Evidence Gate

| Evidence Type | Required Evidence |
|---|---|
| Table classification | Export from schema/migration inventory mapped to registry |
| RLS introspection | `pg_class.relrowsecurity`, `pg_class.relforcerowsecurity`, `pg_policies` output |
| DB roles | Role privileges and BYPASSRLS inspection output |
| Tenant context | Test output showing transaction-local context and pool safety |
| Negative tests | CI output for RLS-TEST-MATRIX scenarios |
| Non-DB isolation | Cache/search/file/event/export/log/analytics tests |
| Exceptions | ADR, expiry, risk acceptance, compensating controls |

---

## 65. Configuration / Settings Screen and Segregated Controls Governance Pack

### 65.1 Purpose

Settings screens are high-risk control surfaces. They change security, tenant isolation, billing, RBAC, feature flags, integrations, notifications, retention, exports, and operational behaviour. Therefore, settings must not be treated as ordinary CRUD screens.

This pack requires a dedicated, segregated settings control model so every configuration screen, setting key, API route, UI action, permission, approval, audit event, rollback path, and evidence item is explicitly governed.

### 65.2 Required Files

| File | Purpose |
|---|---|
| `docs/SETTINGS-SCREEN-MAP.md` | Master inventory of all settings/configuration/admin/operator screens and routes. |
| `docs/CONFIGURATION-CONTROL-MATRIX.md` | Setting-key control matrix with risk tier, owner, permission, approval, SoD, audit, rollback, tests, evidence. |
| `docs/SETTINGS-CHANGE-APPROVAL.md` | Maker-checker workflow and approval state machine for controlled settings. |
| `docs/SETTINGS-AUDIT-EVIDENCE.md` | Evidence register for settings screen/API/action/audit/rollback tests. |
| `docs/screens/SCR-CFG-<NNN>-<name>.md` | Screen contracts for each material settings screen. |

### 65.3 Mandatory Settings Screen Inventory

The following screens must exist or be explicitly marked `N/A` with rationale in `SETTINGS-SCREEN-MAP.md`. Do not delete the category merely because it is not built in release 1; mark release status and owner.

| Screen ID | Route | Screen / Surface | Primary Owner | Minimum Segregated Controls |
|---|---|---|---|---|
| `SCR-CFG-001` | `/settings` | Settings Overview and Control Center | Product / Platform Owner | Read-only summary, risk tier badges, pending approvals, recent changes |
| `SCR-CFG-002` | `/settings/tenant` | Tenant Profile and Organization Settings | Tenant Admin | Tenant-scoped only, audit all changes, approval for legal/name/domain-sensitive fields |
| `SCR-CFG-003` | `/settings/security` | Security and Authentication Settings | Security Admin | MFA/SSO/session/password changes require step-up, approval, audit, rollback plan |
| `SCR-CFG-004` | `/settings/access-control` | RBAC Roles, Permissions, and Assignments | Access Admin + Security Approver | No self-approval, SoD, privileged permission review, evidence required |
| `SCR-CFG-005` | `/settings/billing` | Billing Plans, Entitlements, Quotas, and Overrides | Billing Admin / Finance | Billing overrides require approval, audit, expiry, and entitlement parity |
| `SCR-CFG-006` | `/settings/feature-flags` | Feature Flags, Rollouts, and Kill Switches | Release / Platform Admin | Kill switch path, owner, rollback, no bypass of entitlement/security |
| `SCR-CFG-007` | `/settings/notifications` | Notification Channels, Templates, and Suppression Settings | Communications / Product Owner | Template approval, suppression compliance, provider isolation, audit |
| `SCR-CFG-008` | `/settings/integrations` | Integrations, API Keys, Webhooks, and Service Accounts | Integration Admin + Security Approver | Secret masking, rotation, least privilege, webhook signing, approval for new outbound endpoint |
| `SCR-CFG-009` | `/settings/data-governance` | Data Retention, Privacy, Export, Residency, and Deletion Settings | Data / Privacy Owner | Legal basis, approval, audit, irreversible-action guardrails, tenant isolation proof |
| `SCR-CFG-010` | `/settings/audit` | Audit, Access Review, and Change History | Security / Compliance | Append-only view, export authorization, immutable history, no edit/delete |
| `SCR-CFG-011` | `/operator/settings` | Platform Operator Settings | Platform Operator + Security | Separate operator plane, target tenant explicit, break-glass controls, session audit |

### 65.4 Settings Risk Tier Model

| Tier | Meaning | Approval | Step-up/MFA | Audit | Rollback |
|---|---|---|---|---|---|
| T0 | Read-only display or harmless preference | No | No | Optional | N/A |
| T1 | Low-risk UX preference | No | Conditional | Yes if tenant-wide | Easy rollback |
| T2 | Tenant-wide operational setting | Yes for production | Conditional | Yes | Rollback required |
| T3 | Security, access, integration, billing, retention, export, or notification compliance setting | Maker-checker required | Yes | Yes | Rollback or non-reversible rationale |
| T4 | Critical platform/operator, kill switch, break-glass, data deletion, region/residency, SSO lockout, privileged RBAC | Maker-checker + emergency path | Yes | Yes + evidence | Explicit rollback/contingency required |

### 65.5 `SETTINGS-SCREEN-MAP.md` Template

```markdown
# SETTINGS-SCREEN-MAP.md

## 1. Settings Screen Inventory

| Screen ID | Route | Owning MFE / Module | Screen Contract | Setting Domains | Required Role(s) | Required Permission(s) | Risk Tier(s) | Approval Model | Status |
|---|---|---|---|---|---|---|---|---|---|
| SCR-CFG-003 | /settings/security | admin-mfe / settings | docs/screens/SCR-CFG-003-security-settings.md | auth, mfa, sso, session | Security Admin | settings.security:update | T3/T4 | Maker-checker | PASS |

## 2. Settings Navigation and Segregation

| Source Route | Target Settings Route | Visible To | Capability / Permission | Hidden When | Test Ref |
|---|---|---|---|---|---|

## 3. Acceptance Criteria

- [ ] Every settings route appears in SCREEN-MAP.md and MFE-MAP.md.
- [ ] Every settings screen has SCR contract or explicit N/A rationale.
- [ ] Every settings screen maps to permissions, risk tier, approval model, and tests.
- [ ] Platform/operator settings are segregated from tenant-admin settings.
```

### 65.6 `CONFIGURATION-CONTROL-MATRIX.md` Template

```markdown
# CONFIGURATION-CONTROL-MATRIX.md

## 1. Setting Key Control Matrix

| Setting Key | Domain | Screen ID | API | Owner | Risk Tier | Permission | ABAC/Tenant Scope | SoD Rule | Approval Required | Step-up/MFA | Audit Event | Rollback | Test Ref | Evidence |
|---|---|---|---|---|---|---|---|---|---:|---:|---|---|---|---|
| auth.mfa.required | security | SCR-CFG-003 | PATCH /api/v1/settings/security/mfa | Security Owner | T3 | settings.security:update | tenant_scope | requester_not_approver | Yes | Yes | settings.security.mfa.updated | previous value restore | TC-CFG-001 | EVD-CFG-001 |
| rbac.role.permission | access-control | SCR-CFG-004 | PATCH /api/v1/settings/access-control/roles/{id} | Security Owner | T4 | rbac.permission:update | tenant_scope | no_self_approval | Yes | Yes | settings.rbac.permission.updated | versioned restore | TC-CFG-002 | EVD-CFG-002 |
| billing.entitlement.override | billing | SCR-CFG-005 | POST /api/v1/settings/billing/entitlements | Billing Owner | T3 | billing.entitlement:override | tenant_scope | requester_not_approver | Yes | Yes | settings.billing.entitlement.override.created | expiry/revoke | TC-CFG-003 | EVD-CFG-003 |
| flags.kill_switch | feature-flags | SCR-CFG-006 | POST /api/v1/settings/feature-flags/{key}/disable | Release Owner | T4 | flags.kill_switch:disable | tenant_or_platform_scope | emergency_post_approval | Conditional | Yes | settings.flag.kill_switch.disabled | re-enable with approval | TC-CFG-004 | EVD-CFG-004 |
| integrations.api_key.rotate | integrations | SCR-CFG-008 | POST /api/v1/settings/integrations/api-keys/{id}/rotate | Integration Owner | T3 | integrations.api_key:rotate | tenant_scope | requester_not_approver | Yes | Yes | settings.integration.api_key.rotated | old key grace window | TC-CFG-005 | EVD-CFG-005 |
| data.retention.policy | data-governance | SCR-CFG-009 | PATCH /api/v1/settings/data-governance/retention | Data Owner | T4 | data.retention:update | tenant_scope | legal_approval_required | Yes | Yes | settings.data.retention.updated | policy version rollback | TC-CFG-006 | EVD-CFG-006 |

## 2. Acceptance Criteria

- [ ] Every configurable setting key appears exactly once.
- [ ] Every T2/T3/T4 setting has owner, permission, approval, audit, rollback, tests, and evidence.
- [ ] Every setting API appears in OpenAPI, API-CATALOG, AUTHZ-MATRIX, DATA-MAP, and TRACEABILITY-SPINE.
- [ ] Every settings UI action appears in UI-ACTION-MAP and Playwright tests.
- [ ] Every tenant-scoped settings mutation is protected by RLS/tenant context or equivalent controls.
```

### 65.7 Settings Change Approval Workflow

`SETTINGS-CHANGE-APPROVAL.md` must define the state machine for controlled settings:

```text
DRAFT
→ SUBMITTED_FOR_APPROVAL
→ APPROVED / REJECTED
→ SCHEDULED / READY_TO_APPLY
→ APPLIED
→ VERIFIED
→ ROLLED_BACK / CLOSED
```

Required rules:

- T2/T3/T4 changes require request and approval records.
- T3/T4 changes require maker-checker and no self-approval.
- T3/T4 changes require step-up/MFA before submit/approve/apply where applicable.
- Emergency changes must be time-bound, audited, and post-approved.
- Every settings change writes append-only history before/after values, actor, approver, timestamp, correlationId, tenantId, and reason.
- Rollback must be tested or a non-reversible rationale must be documented.

### 65.8 Settings API and Data Model Requirements

Settings must be mutated only through backend APIs with explicit auth metadata. Direct frontend storage, client-only configuration, or direct DB writes are not acceptable for production settings.

Minimum entities:

| Entity | Purpose | Tenant Scoped | Append-only |
|---|---|---:|---:|
| `SettingDefinition` | Registry of setting keys, domains, risk tiers, schemas | Conditional | No |
| `SettingValue` | Current effective value per tenant/platform scope | Yes where tenant-specific | Versioned |
| `SettingChangeRequest` | Maker-checker workflow record | Yes where tenant-specific | Yes |
| `SettingChangeApproval` | Approval/rejection decisions | Yes where tenant-specific | Yes |
| `SettingAuditLog` | Immutable before/after setting history | Yes where tenant-specific | Yes |

Required APIs must appear in OpenAPI/API-CATALOG/AUTHZ-MATRIX:

| API | Purpose | Required Controls |
|---|---|---|
| `GET /api/v1/settings/effective` | Returns effective settings/capabilities for current tenant/user | Auth, tenant scope, no sensitive secrets |
| `GET /api/v1/settings/domains/{domain}` | Reads settings by domain | Permission + tenant scope |
| `POST /api/v1/settings/change-requests` | Creates controlled change | Permission, validation, risk tier, audit |
| `POST /api/v1/settings/change-requests/{id}/approve` | Approves setting change | Maker-checker, SoD, step-up, audit |
| `POST /api/v1/settings/change-requests/{id}/apply` | Applies approved change | Tenant context, transaction, audit |
| `POST /api/v1/settings/change-requests/{id}/rollback` | Rolls back applied change where possible | Approval/audit depending on tier |

### 65.9 Segregated Control Model

| Control Domain | Primary Role | Approver Role | Hard Segregation Rule |
|---|---|---|---|
| Security/Auth settings | Security Admin | Security Approver | Requester cannot approve; step-up required |
| RBAC/permission settings | Access Admin | Security Approver | No self-approval; no assigning own privileged role |
| Billing/entitlement settings | Billing Admin | Finance/Billing Approver | Override requires expiry and audit |
| Feature flags/kill switches | Release Admin | Platform/Security Approver | Emergency disable allowed; post-approval required |
| Notification templates | Communications Admin | Compliance/Product Approver | Marketing/compliance rules must be checked |
| Integrations/API keys/webhooks | Integration Admin | Security Approver | Secrets masked; rotation/revocation tested |
| Data retention/export/privacy | Data Admin | Legal/Privacy Approver | Irreversible changes require explicit approval |
| Operator/platform settings | Platform Operator | Security/Platform Approver | Separate operator plane and target tenant required |

### 65.10 Configuration / Settings Invariants

Add these to `docs/INVARIANTS.md` where applicable:

| INV-NNN | What it means | What breaks if violated |
|---|---|---|
| INV-CFG01 | Production settings may only be changed through registered settings APIs. | Untracked changes bypass audit/approval. |
| INV-CFG02 | T3/T4 changes require maker-checker and no self-approval. | Privileged settings can be abused silently. |
| INV-CFG03 | Settings change history is append-only and includes before/after values and actor/approver context. | Configuration audit trail becomes unverifiable. |
| INV-CFG04 | Security/RBAC/billing/integration/data-retention settings require step-up/MFA where classified T3/T4. | Stolen sessions can make critical changes. |
| INV-CFG05 | Tenant-admin settings and platform/operator settings must be segregated by route, permission, data scope, and audit. | Tenant admins may reach platform controls or operators may act without target tenant evidence. |
| INV-CFG06 | UI-hidden settings controls are not security; settings APIs enforce all authorization server-side. | Direct API calls bypass UI controls. |

### 65.11 Anti-Vibe Checks

- [ ] No settings screen exists outside SETTINGS-SCREEN-MAP.md and SCREEN-MAP.md.
- [ ] No settings button/toggle/link exists outside UI-ACTION-MAP.md.
- [ ] No settings API exists outside OpenAPI/API-CATALOG/AUTHZ-MATRIX/API-ROUTE-RECONCILIATION.
- [ ] No T2/T3/T4 setting lacks approval, audit, rollback, and evidence.
- [ ] No settings change uses direct DB mutation, client-only state, localStorage, or hidden frontend logic as the enforcement mechanism.
- [ ] No platform/operator setting is exposed through tenant-admin navigation.
- [ ] No setting is added without risk tier, owner, permission, test, and evidence.

---

## 66. v2.3.7 Configuration / Settings Segregated Controls Gate Overlay

### 66.1 Purpose

This overlay makes settings/admin/configuration screens first-class security control surfaces. It prevents undocumented settings pages, weak admin authorization, missing maker-checker approval, direct provider/config changes, dead settings buttons, and unsegregated operator controls.

### 66.2 Scoring Overlay

| Area | Points | Evidence |
|---|---:|---|
| Settings screen inventory and SCR contracts | 15 | `SETTINGS-SCREEN-MAP.md`, `SCREEN-MAP.md`, SCR files |
| Configuration control matrix completeness | 20 | `CONFIGURATION-CONTROL-MATRIX.md` |
| Segregated approval and SoD controls | 20 | `SETTINGS-CHANGE-APPROVAL.md`, tests |
| Settings API/AuthZ/RLS parity | 15 | OpenAPI, AUTHZ-MATRIX, RLS tests |
| UI action executability and Playwright proof | 10 | `UI-ACTION-MAP.md`, Playwright output |
| Audit/history/rollback evidence | 10 | `SETTINGS-AUDIT-EVIDENCE.md` |
| Operator-plane segregation | 10 | route/permission/identity/evidence |
| **Total** | **100** |  |

### 66.3 Gate 52 — Settings Screen Coverage Gate

| Check | Required Result |
|---|---|
| Every settings/admin/operator route appears in SETTINGS-SCREEN-MAP.md | PASS |
| Every settings/admin/operator route appears in SCREEN-MAP.md and MFE-MAP.md | PASS |
| Every material settings screen has SCR-CFG contract or approved N/A rationale | PASS |
| Mandatory screen categories SCR-CFG-001 through SCR-CFG-011 are present or explicitly N/A | PASS |
| Settings overview shows risk tier, approval status, and recent changes where applicable | PASS |

### 66.4 Gate 53 — Configuration Control Matrix Gate

| Check | Required Result |
|---|---|
| Every setting key exists in CONFIGURATION-CONTROL-MATRIX.md | PASS |
| Every T2/T3/T4 setting has owner, permission, approval model, audit event, rollback rule, tests, evidence | PASS |
| Every setting API maps to OpenAPI, API-CATALOG, AUTHZ-MATRIX, DATA-MAP, and TRACEABILITY-SPINE | PASS |
| Every setting UI action maps to UI-ACTION-MAP and Playwright tests | PASS |
| Every sensitive setting has schema validation and safe defaults | PASS |

### 66.5 Gate 54 — Segregated Settings Approval Gate

| Check | Required Result |
|---|---|
| T2/T3/T4 settings enforce maker-checker where required | PASS |
| Requester cannot approve own change | PASS |
| Privileged RBAC changes prevent self-assignment/self-approval | PASS |
| Step-up/MFA required for T3/T4 submit/approve/apply where applicable | PASS |
| Emergency changes are time-bound, audited, and post-approved | PASS |
| Approval tests include approve, reject, self-approval denied, missing-step-up denied, emergency path | PASS |

### 66.6 Gate 55 — Settings API/AuthZ/RLS Parity Gate

| Check | Required Result |
|---|---|
| Every settings API has explicit auth metadata | PASS |
| Every settings API permission exists in PERMISSION-REGISTRY.md and AUTHZ-MATRIX.md | PASS |
| Every settings API has 401/403/cross-tenant tests | PASS |
| Tenant-scoped settings tables have RLS/equivalent controls | PASS |
| Settings APIs use tenant context and cannot accept arbitrary tenant override from client input | PASS |
| Every settings mutation emits audit/history row | PASS |

### 66.7 Gate 56 — Settings UI Executability Gate

| Check | Required Result |
|---|---|
| Every settings button/toggle/save/test/rotate/disable/delete/link has action ID | PASS |
| Every action ID appears in UI-ACTION-MAP.md and screen contract | PASS |
| Every enabled action has handler and API/event/route mapping | PASS |
| Every disabled action has reason and permission/approval explanation | PASS |
| Every settings link resolves to registered route or approved external URL | PASS |
| Playwright tests cover visible/hidden/disabled/enabled/error/success states | PASS |

### 66.8 Gate 57 — Settings Audit and Rollback Gate

| Check | Required Result |
|---|---|
| Every settings mutation writes append-only audit/history | PASS |
| Audit includes before/after value, actor, approver, tenantId/targetTenantId, correlationId, timestamp, reason | PASS |
| Rollback exists or non-reversible rationale is documented | PASS |
| Rollback is tested for reversible T2/T3/T4 settings | PASS |
| SETTINGS-AUDIT-EVIDENCE.md links tests, logs, screenshots, and evidence IDs | PASS |

### 66.9 Gate 58 — Operator-Plane Segregation Gate

| Check | Required Result |
|---|---|
| Operator routes are separate from tenant-admin routes | PASS |
| Operator permissions are separate from tenant permissions | PASS |
| Operator actions require explicit target tenant where tenant data is affected | PASS |
| Break-glass/operator actions require MFA/approval/session audit where applicable | PASS |
| Tenant admins cannot access platform/operator controls | PASS |
| Operator actions appear in ACCESS-CONTROL-PARITY.md, TRACEABILITY-SPINE.md, and evidence | PASS |

### 66.10 Final v2.3.7 Rule

A SaaS product is not tenant-isolation ready until tenant-scoped data is protected across database, non-DB stores, APIs, jobs, reports, exports, and operator paths with real negative tests and evidence.

A SaaS product is not settings-ready until configuration screens are segregated control surfaces with route inventory, permissions, approval workflows, SoD, step-up, audit, rollback, RLS/tenant scope, UI executability, and evidence.

The explicit v2.3.7 control spine is:

```text
Tenant context
→ DB role
→ RLS / non-DB equivalent control
→ API AuthZ / permission
→ Settings screen / UI action
→ Approval / SoD / step-up
→ Audit / rollback
→ Negative tests
→ Evidence
```


---

## 67. Integrated RBAC + Tenant RLS Control Spine Governance Pack

### 67.1 Purpose

This pack makes the RBAC and tenant-isolation glue explicit. RBAC/AuthZ and tenant RLS are not independent controls. A protected action is build-ready only when both are proven together:

1. The actor is authorized to perform the action; and
2. The data affected by the action is constrained to the correct tenant boundary by RLS or an approved equivalent isolation control.

The integrated control chain is:

```text
Authenticated user
→ Effective backend capabilities
→ Permission check
→ ABAC / SoD / tenant-scope check
→ Entitlement / feature flag / account-status check where applicable
→ DB tenant context set transaction-locally
→ Query executes under non-BYPASSRLS runtime role
→ RLS/equivalent isolation enforces tenant boundary
→ API returns tenant-scoped result
→ UI renders only allowed actions
→ Audit / negative tests / evidence recorded
```

### 67.2 Required Files

| File | Purpose |
|---|---|
| `docs/RBAC-RLS-CONTROL-SPINE.md` | Master integrated control spine linking role, permission, API/UI action, tenant scope, RLS/equivalent isolation, tests, and evidence. |
| `docs/RBAC-RLS-CONTROL-EVIDENCE.md` | Evidence register proving the integrated chain through auth tests, RLS introspection, cross-tenant negative tests, settings approval tests, and non-DB isolation checks. |
| `docs/PERMISSION-REGISTRY.md` | Permission catalog: resource, action, scope, risk level, ABAC, SoD, audit, owner. |
| `docs/RBAC-MATRIX.md` | Role catalog and role-to-permission assignments. |
| `docs/ACCESS-CONTROL-PARITY.md` | API/UI/permission/test/evidence reconciliation. |
| `docs/AUTHZ-MATRIX.md` | Endpoint/action-level AuthN/AuthZ, ABAC, tenant scope, SoD, audit, and negative-test matrix. |
| `docs/RLS-TABLE-REGISTRY.md` | Table-by-table RLS or equivalent tenant-isolation proof. |
| `docs/TENANT-CONTEXT.md` | Tenant context resolution and propagation rules. |
| `docs/DB-ROLE-MODEL.md` | DB runtime/migration/job/reporting/break-glass role model and BYPASSRLS controls. |
| `docs/RLS-TEST-MATRIX.md` | Real database cross-tenant negative tests. |
| `docs/TENANT-ISOLATION-EVIDENCE.md` | RLS/tenant-isolation evidence register. |

### 67.3 Non-Negotiable Control Principle

```markdown
RBAC and tenant isolation are not independent controls.

Every protected action must prove both:
1. The actor is authorized to perform the action; and
2. The data affected by the action is constrained to the correct tenant boundary.

A feature, API, screen, job, report, export, workflow, setting, or operator action is not build-ready unless it maps through:
Role → Permission → API/UI Action → Tenant Scope → RLS or equivalent isolation → Test → Evidence.
```

### 67.4 `RBAC-RLS-CONTROL-SPINE.md` Template

```markdown
# RBAC-RLS-CONTROL-SPINE.md

## 1. Purpose

This document proves that access control and tenant isolation are connected end-to-end. It links roles, permissions, APIs, UI actions, tenant scope, RLS/equivalent controls, tests, and evidence.

A protected action is not build-ready unless it appears in this spine with complete control-chain coverage.

---

## 2. Integrated Access/Tenant Control Spine

| ATC ID | Actor / Role | Permission | API / Job / Event / UI Action | Screen / Route | Data Object / Table | Tenant Scope Source | RLS / Equivalent Control | ABAC / SoD | Entitlement / Flag | Negative Tests | Evidence | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ATC-001 | ROLE-002 Risk Approver | risk:approve | POST /api/v1/risks/{id}/approve / risk.approve | SCR-007 /risks/:id | risk_assessments | request.tenantId from verified token | RLS policy risk_assessments_tenant_update with USING + WITH CHECK | requester_not_creator | N/A | TC-041, TC-042, TC-043 | EVD-041, RLS-EVD-014 | PASS |

---

## 3. RBAC-to-RLS Join Matrix

| Permission | Resource / Entity | API Route(s) | UI Action(s) | Table(s) / Store(s) | Tenant Context Required | RLS Policy / Equivalent | Cross-Tenant Test | Evidence |
|---|---|---|---|---|---:|---|---|---|
| risk:approve | RiskAssessment | POST /api/v1/risks/{id}/approve | risk.approve | risk_assessments | Yes | risk_assessments_tenant_update | TC-RLS-014 | RLS-EVD-014 |

---

## 4. Protected Action Classification

| Action | Risk Tier | Privileged | Tenant-Scoped | Changes Data | Requires MFA/Step-Up | Requires Maker-Checker | Requires Audit | Requires RLS/Equivalent |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| risk.approve | T2 | No | Yes | Yes | No | Yes | Yes | Yes |
| user.role.assign | T4 | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

Risk tiers:
- T0: Public/read-only, no tenant data.
- T1: Normal tenant-scoped read/write.
- T2: Approval/state-changing or operationally sensitive.
- T3: Security, billing, integration, data-governance, or notification configuration.
- T4: Platform/operator, break-glass, RBAC, tenant isolation, encryption, or destructive control.

---

## 5. Cross-Layer Drift Register

| DRIFT ID | Control Area | Source A | Source B | Conflict | Impact | Required Resolution | Owner | DEC Ref | Status |
|---|---|---|---|---|---|---|---|---|---|
| DRIFT-001 | Permission parity | UI-ACTION-MAP.md | AUTHZ-MATRIX.md | UI uses risk:submit but API requires risk:approve | Button visible but backend blocks or wrong action allowed | Align UI action to API permission | Security Owner | DEC-___ | OPEN |

---

## 6. Orphan Control Register

| ORPHAN ID | Artifact Type | Artifact | Found In | Missing Control Link | Risk | Required Action | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| ORPHAN-001 | API Route | POST /api/v1/admin/export-all | route source | Missing permission, tenant-scope, RLS/evidence row | Cross-tenant data exposure | Remove or register in all access/tenant controls | API Owner | OPEN |

---

## 7. Coverage Summary

| Control Category | Total | Mapped in ATC Spine | Missing | Coverage % | Required Threshold |
|---|---:|---:|---:|---:|---:|
| Protected API routes | 0 | 0 | 0 | 0% | 100% |
| Permission-sensitive UI actions | 0 | 0 | 0 | 0% | 100% |
| Tenant-scoped tables/stores | 0 | 0 | 0 | 0% | 100% |
| Privileged settings/admin actions | 0 | 0 | 0 | 0% | 100% |
| Service-account actions | 0 | 0 | 0 | 0% | 100% |
| Background jobs touching tenant data | 0 | 0 | 0 | 0% | 100% |
| Exports/reports/search/read models | 0 | 0 | 0 | 0% | 100% |

---

## 8. Acceptance Criteria

- [ ] Every protected API route maps to one permission, tenant-scope rule, RLS/equivalent control, negative test, and evidence item.
- [ ] Every permission-sensitive UI action maps to the same permission as the backend API or has a documented reason for divergence.
- [ ] Every tenant-scoped table/store touched by a protected action maps to `RLS-TABLE-REGISTRY.md` or `NON-DB-TENANT-ISOLATION.md`.
- [ ] Every settings/admin/operator action maps to risk tier, SoD, step-up, audit, rollback, tenant scope, and evidence.
- [ ] Every service-account/job/export/report/search path touching tenant data maps to tenant context and isolation evidence.
- [ ] No P0/P1 cross-layer drift remains unresolved.
- [ ] No protected action is marked `PASS` without evidence.
```

### 67.5 `RBAC-RLS-CONTROL-EVIDENCE.md` Template

```markdown
# RBAC-RLS-CONTROL-EVIDENCE.md

## 1. Purpose

This document records evidence that the integrated access-control and tenant-isolation chain works in implementation, tests, database policies, UI behaviour, and runtime configuration.

---

## 2. Evidence Register

| Evidence ID | ATC ID | Control Tested | Evidence Type | Command / Test / Artifact | Result | Date | Owner |
|---|---|---|---|---|---|---|---|
| RLS-EVD-014 | ATC-001 | Tenant A cannot update Tenant B risk_assessment | Real DB negative test | pnpm test:rls -- risk_assessments | PASS | YYYY-MM-DD | Security Owner |

---

## 3. Required Evidence Types

| Evidence Type | Required For | Example |
|---|---|---|
| 401/403 API tests | Every protected API | no token, invalid token, missing permission, SoD denied |
| Cross-tenant API tests | Every tenant-scoped protected API | Tenant A cannot read/update Tenant B entity |
| RLS introspection | Every tenant-scoped table | relrowsecurity, relforcerowsecurity, pg_policies output |
| DB role check | Runtime and job roles | runtime role has no BYPASSRLS |
| Tenant context test | Requests, jobs, event consumers | tenant context set transaction-locally; no pool leakage |
| UI authorization test | Every permission-sensitive action | action hidden/disabled without capability, enabled with capability |
| Settings segregation test | T2/T3/T4 settings | maker-checker, no self-approval, step-up, rollback |
| Non-DB isolation test | Cache, search, files, events, reports, exports | tenant filters/prefixes/object paths enforced |
| Audit test | Every privileged or tenant-changing action | audit includes actor, tenant, target, before/after, approver, reason |

---

## 4. Acceptance Criteria

- [ ] Every ATC spine row has at least one evidence row.
- [ ] Every P2/T2 or higher action has negative authorization evidence.
- [ ] Every tenant-scoped write has real DB or equivalent isolation evidence.
- [ ] Every privileged setting has approval, SoD, step-up, audit, rollback, and evidence.
- [ ] Evidence links to test output, CI artifact, screenshot, log, or command output.
```

### 67.6 Integrated Control Rules

#### Rule 1 — Backend authorization is mandatory

Frontend hiding is never a security control. Every protected API route must enforce permission, ABAC, SoD, tenant scope, entitlement/flag/account status where applicable, and audit server-side.

#### Rule 2 — UI consumes effective capabilities

Frontend must render actions based on backend-provided effective capabilities, not raw role names or duplicated RBAC logic.

```typescript
// BAD
const canApprove = user.roles.includes('Approver');

// GOOD
const canApprove = capabilities.permissions.includes('risk:approve');
```

#### Rule 3 — Roles grant permissions; code checks permissions

No business logic, route handler, screen, or UI action should hardcode role names except inside identity/administration modules that manage role assignments.

#### Rule 4 — Tenant scope must be enforced twice

Every tenant-scoped action must enforce tenant boundary at:
1. Application layer: AuthZ/ABAC tenant-scope check; and
2. Data layer: RLS or equivalent non-DB isolation control.

One layer does not replace the other.

#### Rule 5 — Runtime DB role must not bypass RLS

The normal application runtime role and normal job-worker role must not have `BYPASSRLS`. Any exception requires ADR, expiry, explicit scope, approval, audit, and compensating tests.

#### Rule 6 — Tenant context must be transaction-local

Tenant context must be set with a transaction-local mechanism such as `SET LOCAL`, not a connection-global or process-global value. Connection pool leakage is a P0 security defect.

#### Rule 7 — Settings/configuration screens are privileged control surfaces

Any setting that changes RBAC, tenant isolation, RLS, billing/entitlements, feature flags, integrations, notifications, data governance, identity, keys, secrets, or platform/operator behaviour must map to the integrated control spine.

### 67.7 Example Integrated Control Chain

```text
ROLE-002 Risk Approver
→ PERM-014 risk:approve
→ AUTHZ-MATRIX: POST /api/v1/risks/{id}/approve requires risk:approve + tenant_scope + requester_not_creator
→ UI-ACTION-MAP: risk.approve on SCR-007 uses same permission
→ DATA-MAP: approve writes risk_assessments.status and audit_log
→ RLS-TABLE-REGISTRY: risk_assessments has RLS SELECT/UPDATE USING + WITH CHECK
→ TENANT-CONTEXT: request tenantId set via SET LOCAL app.tenant_id
→ DB-ROLE-MODEL: app_runtime has no BYPASSRLS
→ RLS-TEST-MATRIX: Tenant A cannot approve Tenant B risk
→ ACCESS-CONTROL-PARITY: role/permission/API/UI/test/evidence PASS
→ RBAC-RLS-CONTROL-SPINE: ATC-001 PASS
→ Evidence: EVD-041 + RLS-EVD-014
```

### 67.8 Anti-Vibe Checks

- [ ] No protected action exists without an ATC spine row.
- [ ] No UI action uses a different permission from the backend API without explicit DEC approval.
- [ ] No API returns tenant-scoped data that is not covered by RLS/equivalent evidence.
- [ ] No service account, job, report, export, or search path touches tenant data without tenant context and isolation evidence.
- [ ] No high-risk settings screen is outside the integrated access/tenant control spine.
- [ ] No runtime role has RLS bypass except an approved, expiring, audited break-glass path.

---

## 68. v2.3.8 RBAC + Tenant RLS Glue Gate Overlay

### 68.1 Purpose

This overlay confirms that the glue remains intact across RBAC, API AuthZ, UI authorization, tenant context, RLS/equivalent isolation, settings controls, tests, and evidence. It prevents teams from passing RBAC gates while failing RLS gates, or passing RLS gates while leaving UI/API authorization drift unresolved.

### 68.2 Final Signoff Rule

```text
RBAC/RLS is not complete unless Gates 35–58 and Gates 59–64 pass together with zero unresolved P0/P1 drift or orphan findings.
```

A product cannot receive GO status when:
- any protected API route lacks permission, tenant-scope rule, or negative tests;
- any tenant-scoped store lacks RLS/equivalent isolation evidence;
- any UI action uses a permission not matching its backend API;
- any runtime DB role can bypass RLS without approved break-glass controls;
- any settings/configuration action that affects access or tenant isolation lacks maker-checker, SoD, step-up, audit, rollback, and evidence;
- any ATC spine row is missing evidence.

### 68.3 Scoring Overlay

| Area | Points | Evidence |
|---|---:|---|
| Integrated ATC spine completeness | 20 | `RBAC-RLS-CONTROL-SPINE.md` |
| API/UI permission parity | 15 | `ACCESS-CONTROL-PARITY.md`, `UI-ACTION-MAP.md`, `AUTHZ-MATRIX.md` |
| Tenant context and RLS/equivalent isolation | 20 | `TENANT-CONTEXT.md`, `RLS-TABLE-REGISTRY.md`, `NON-DB-TENANT-ISOLATION.md` |
| Real negative tests | 15 | 401/403/cross-tenant/SoD/RLS tests |
| DB role and bypass controls | 10 | `DB-ROLE-MODEL.md`, introspection evidence |
| Settings/admin privileged-control coverage | 10 | `SETTINGS-SCREEN-MAP.md`, `CONFIGURATION-CONTROL-MATRIX.md` |
| Evidence linkage | 10 | `RBAC-RLS-CONTROL-EVIDENCE.md`, `EVIDENCE.md` |
| **Total** | **100** |  |

Minimum thresholds:
- Build-ready: **90/100**, with no unresolved P0/P1 finding.
- Production-ready: **100/100**, with all required gates passing and evidence linked.

### 68.4 Gate 59 — Integrated RBAC/RLS Spine Coverage Gate

| Check | Required Result |
|---|---|
| Every protected API route appears in `RBAC-RLS-CONTROL-SPINE.md` | PASS |
| Every permission-sensitive UI action appears in `RBAC-RLS-CONTROL-SPINE.md` | PASS |
| Every tenant-scoped table/store touched by a protected action maps to RLS/equivalent control | PASS |
| Every settings/admin/operator action affecting access or tenant isolation appears in the ATC spine | PASS |
| Every ATC row links to tests and evidence | PASS |
| Coverage summary is 100% for protected routes, UI actions, tenant-scoped stores, privileged settings, service accounts, jobs, exports, and reports | PASS |

### 68.5 Gate 60 — API/UI Permission Parity Gate

| Check | Required Result |
|---|---|
| UI action permission equals backend API permission unless DEC-approved divergence exists | PASS |
| Frontend uses backend effective capabilities, not raw role strings | PASS |
| No permission appears in frontend, backend, OpenAPI metadata, route metadata, or tests unless registered in `PERMISSION-REGISTRY.md` | PASS |
| Every permission maps to at least one role or is explicitly system-only | PASS |
| Every protected API has 401, invalid-token, 403 missing-permission, cross-tenant, and authorized tests | PASS |
| Every permission-sensitive UI action has hidden/disabled/enabled tests | PASS |

### 68.6 Gate 61 — Tenant Context + RLS Enforcement Gate

| Check | Required Result |
|---|---|
| Tenant context is resolved from authenticated context, not client-supplied arbitrary tenant IDs | PASS |
| Tenant context is set transaction-locally for DB access | PASS |
| Runtime DB role and normal job role do not have `BYPASSRLS` | PASS |
| Tenant-scoped tables have RLS enabled and CRUD policies with `USING` and `WITH CHECK` where applicable | PASS |
| FORCE RLS is enabled or exception is documented with rationale and compensating controls | PASS |
| Connection pool leakage tests prove tenant context does not persist across requests | PASS |

### 68.7 Gate 62 — Cross-Tenant Negative Test Gate

| Check | Required Result |
|---|---|
| Tenant A cannot read Tenant B records by ID | PASS |
| Tenant A list endpoints return only Tenant A records | PASS |
| Tenant A cannot update/delete Tenant B records | PASS |
| Tenant A cannot insert/update rows with Tenant B `tenant_id` | PASS |
| Background jobs, event consumers, reports, exports, and search paths cannot leak Tenant B data | PASS |
| Non-DB stores (cache/search/files/events/analytics) have tenant-isolation negative tests or approved equivalent evidence | PASS |

### 68.8 Gate 63 — Privileged Settings + Tenant Isolation Control Gate

| Check | Required Result |
|---|---|
| RBAC, tenant isolation, RLS, identity, security, billing, flags, integration, notification, key/secret, and platform/operator settings are classified in `CONFIGURATION-CONTROL-MATRIX.md` | PASS |
| T2/T3/T4 settings require maker-checker where applicable | PASS |
| Self-approval and self-assignment are blocked | PASS |
| Step-up/MFA is required for high-risk settings submit/approve/apply paths | PASS |
| Every settings mutation writes append-only audit/history with before/after, actor, approver, tenant/targetTenant, reason, timestamp, and correlationId | PASS |
| Rollback exists or non-reversible rationale is approved | PASS |

### 68.9 Gate 64 — Integrated Evidence Linkage Gate

| Check | Required Result |
|---|---|
| Every ATC row has at least one `RBAC-RLS-CONTROL-EVIDENCE.md` row | PASS |
| Evidence links to test output, CI artifact, introspection output, log, screenshot, or command output | PASS |
| `TRACEABILITY-SPINE.md` links the same feature/action to requirement, AC, flow, data, API/event/job, permission, screen/action, test, and evidence | PASS |
| No P0/P1 orphan remains in the ATC orphan register | PASS |
| No P0/P1 drift remains in the ATC drift register | PASS |
| Evidence date/version corresponds to the current implementation, not a stale prior run | PASS |

### 68.10 Final v2.3.8 Rule

The starter pack is not RBAC/RLS-ready until the following spine is complete and evidenced:

```text
Role
→ Permission
→ API Route / UI Action / Service Account / Job / Report / Export / Setting
→ ABAC / SoD / Tenant Scope / Entitlement / Feature Flag / Account Status
→ Tenant Context
→ DB Role
→ RLS or Non-DB Equivalent Isolation
→ Negative + Positive Tests
→ Evidence
```

Passing RBAC without tenant-isolation proof is not acceptable.
Passing RLS without API/UI permission parity is not acceptable.
Passing settings controls without maker-checker, SoD, tenant scope, audit, rollback, and evidence is not acceptable.

A product receives GO only when the integrated RBAC/RLS control spine has 100% coverage, zero unresolved P0/P1 drift/orphan items, and current evidence for every protected tenant-scoped action.

---

## 69. Engineering Hardening and Executability Pack

### 69.1 Purpose

v2.3.9 converts the starter pack from a documentation-only governance framework into an engineering-hardening framework that is machine-verifiable, instantiable, dependency-aware, and CI-enforced.

This section intentionally does **not** add new SaaS business capabilities, RBAC/RLS theory, screen governance, settings governance, compliance frameworks, or feature packs. v2.3.9 strengthens the engineering system that validates the existing pack.

### 69.2 Engineering Freeze Rule

No new required governance document may be added after v2.3.9 unless all of the following are true:

| Requirement | Meaning |
|---|---|
| Source-of-truth row | The artifact appears in §00.3. |
| Required-document row | The artifact appears in §05 with clear applicability conditions. |
| Manifest entry | The artifact appears in `starter-pack-manifest.yaml`. |
| Template file | A template exists under `templates/` if the artifact is generated. |
| Validator | A validator exists under `tools/`, or an approved manual-evidence exception exists. |
| Gate coverage | At least one gate validates presence, consistency, or evidence for the artifact. |
| Change-impact mapping | `CHANGE-IMPACT-MATRIX.md` defines when the artifact must be updated. |

If any of these are missing, the new document is advisory only and must not be treated as a build-readiness requirement.

### 69.3 Required Engineering-Hardening Artifacts

| Artifact | Required | Purpose |
|---|---:|---|
| `starter-pack-manifest.yaml` | Yes | Machine-readable inventory of required docs, gates, validators, templates, examples, modes, and conditions. |
| `starter-profile.yaml` | Yes | Machine-readable stack and dependency profile for generated starter projects. |
| `docs/STACK-MATRIX.md` | Yes | Human-readable approved stack/version compatibility matrix. |
| `docs/DEPENDENCY-PROFILE.md` | Yes | Runtime/package/dependency policy, lockfile expectations, and incompatible combinations. |
| `docs/CHANGE-IMPACT-MATRIX.md` | Yes | Required update map when artifacts change. |
| `docs/ENGINEERING-READINESS-SCORE.md` | Yes | Engineering scorecard and gate-status summary. |
| `templates/` | Yes | Instantiable project/document templates extracted from the integrated pack. |
| `tools/` | Yes | Validator scripts for required docs, gates, references, traceability, API, RBAC, RLS, UI, data, diagrams, and evidence. |
| `examples/minimal-saas/` | Yes | Minimal passing reference implementation proving the pack can be built. |
| `.github/workflows/starter-pack-gates.yml` | Yes | CI workflow that runs validators and captures evidence. |

### 69.4 Engineering Evidence Principle

```text
A starter-pack claim is valid only if it can be verified by manifest, validator, CI, dependency profile, template instantiation, minimal-reference build, or evidence record.
```

Manual review is allowed only as a temporary exception. Every manual exception must include owner, reason, expiry, and target validator.

### 69.5 Acceptance Criteria

- [ ] v2.3.9 does not introduce new business-domain governance beyond engineering hardening.
- [ ] Every required artifact is represented in §00.3, §05.6, and `starter-pack-manifest.yaml`.
- [ ] Gates 59–64 are reflected in the master §17.1 gate list.
- [ ] Gates 65–74 are added with validator/evidence expectations.
- [ ] Engineering readiness is scored before declaring GO.

---

## 70. Starter Pack Manifest and Gate Catalog Pack

### 70.1 Purpose

`starter-pack-manifest.yaml` is the machine-readable control plane for the starter pack. It prevents CI and AI agents from relying on brittle Markdown parsing alone.

The manifest must answer:

```text
What documents are required?
When are they required?
Which gates validate them?
Which validators execute those gates?
Which templates instantiate them?
Which example proves them?
```

### 70.2 `starter-pack-manifest.yaml` Template

```yaml
version: 2.3.10
status: active
pack_name: enterprise-ai-production-starter-pack-integrated

architecture_modes:
  - MICROSERVICES
  - MODULAR_MONOLITH
  - EXTRACTION_READY_MONOLITH
  - SERVERLESS

required_documents:
  - path: docs/TRACEABILITY-SPINE.md
    required_when: always
    source_of_truth_domain: end_to_end_build_graph
    template: templates/docs/TRACEABILITY-SPINE.md
    validators:
      - tools/validate_traceability_spine.py
    gates: [35, 36, 37, 38]

  - path: docs/RBAC-RLS-CONTROL-SPINE.md
    required_when: protected_actions_and_tenant_scoped_data
    source_of_truth_domain: integrated_rbac_rls_spine
    template: templates/docs/RBAC-RLS-CONTROL-SPINE.md
    validators:
      - tools/validate_rbac_rls_spine.py
    gates: [59, 60, 61, 62, 63, 64]

  - path: docs/RLS-TABLE-REGISTRY.md
    required_when: multi_tenant_database
    source_of_truth_domain: tenant_isolation_table_registry
    template: templates/docs/RLS-TABLE-REGISTRY.md
    validators:
      - tools/validate_rls_policies.py
    gates: [45, 46, 47, 49, 51]

gate_catalog:
  - id: 65
    name: Manifest completeness gate
    required: true
    validator: tools/validate_manifest.py
    evidence: docs/ENGINEERING-READINESS-SCORE.md

  - id: 66
    name: Gate catalog consistency gate
    required: true
    validator: tools/validate_gate_catalog.py
    evidence: docs/ENGINEERING-READINESS-SCORE.md

templates:
  root: templates/root
  docs: templates/docs
  github: templates/github
  example: examples/minimal-saas

validators:
  required:
    - tools/validate_required_docs.py
    - tools/validate_gate_catalog.py
    - tools/validate_doc_refs.py
    - tools/validate_traceability_spine.py
    - tools/validate_openapi_catalog.py
    - tools/validate_openapi_router_parity.ts
    - tools/validate_authz_matrix.py
    - tools/validate_permission_registry.py
    - tools/validate_access_control_parity.py
    - tools/validate_ui_action_map.py
    - tools/validate_screen_map.py
    - tools/validate_data_map.py
    - tools/validate_mermaid.mjs
    - tools/validate_rbac_rls_spine.py
    - tools/validate_rls_policies.py
    - tools/validate_evidence_links.py

ci:
  workflow: .github/workflows/starter-pack-gates.yml
  required_jobs:
    - validate-doc-pack
    - validate-contracts
    - validate-access-control
    - validate-tenant-isolation
    - validate-ui-actions
    - validate-example
```

### 70.3 Manifest Rules

| Rule | Requirement |
|---|---|
| One artifact, one manifest row | Every required artifact must have exactly one manifest entry. |
| Conditions are explicit | `required_when` must be a controlled value, not prose. |
| Validators are real paths | Every validator path must exist or be marked `manual_exception` with expiry. |
| Gate IDs are unique | No duplicate gate IDs. |
| Gate names are stable | Renaming a gate requires a DEC entry and changelog note. |
| Templates are resolvable | Every template path must exist when the artifact is generated. |
| Examples are linked | At least one reference example row must demonstrate each critical control class. |

### 70.4 Gate Catalog Consistency

The following sources must agree:

| Source | Must Agree With |
|---|---|
| §17.1 Quality Gates | `starter-pack-manifest.yaml` gate catalog, `VALIDATION.md`, CI workflow |
| §47/52/54/56/58/60/62/64/66/68/76 overlays | §17.1 gate IDs and names |
| CI workflow | manifest validator commands |
| `ENGINEERING-READINESS-SCORE.md` | gate results and evidence links |

### 70.5 Acceptance Criteria

- [ ] Manifest exists and parses as valid YAML.
- [ ] Every required document in §05 appears in the manifest.
- [ ] Every gate in §17.1 appears in the manifest gate catalog.
- [ ] Every gate has either a validator or a manual-evidence exception.
- [ ] CI workflow executes the validators listed in the manifest.

---

## 71. Dependency Profile and Stack Compatibility Pack

### 71.1 Purpose

A starter pack can have perfect documents and still generate a broken app if its runtime, package, framework, database, CI, and testing dependencies are incompatible. This pack defines the required dependency profile and compatibility checks.

### 71.2 `starter-profile.yaml` Template

```yaml
version: 2.3.10
profile_name: default-saas
architecture_mode: MODULAR_MONOLITH

runtime:
  node: ">=22 <25"
  package_manager: "pnpm >=10"
  typescript: ">=5.7 <6.2"

backend:
  framework: fastify
  validation: zod
  openapi: "3.1"
  orm: drizzle
  database: postgresql
  database_version: ">=16 <19"
  rls_required: true

frontend:
  framework: react
  build: vite
  routing: react-router
  query: tanstack-query
  table: tanstack-table
  ui: shadcn-tailwind
  e2e: playwright

eventing:
  enabled: optional
  broker: kafka
  outbox_required_for_writes: true

observability:
  traces: opentelemetry
  logs: structured-json
  metrics: prometheus-compatible

testing:
  unit: vitest
  integration: vitest
  e2e: playwright
  api_contract: openapi-based
  rls_negative: real_database_required
```

### 71.3 `STACK-MATRIX.md` Template

```markdown
# STACK-MATRIX.md

## 1. Approved Stack Profiles

| Profile | Architecture Mode | Backend | Frontend | DB | Eventing | Status | Notes |
|---|---|---|---|---|---|---|---|
| default-saas | MODULAR_MONOLITH | Fastify + TypeScript | React + Vite | PostgreSQL | Optional Kafka/outbox | Approved | Default profile |

## 2. Version Compatibility Matrix

| Component | Approved Version Band | Locked Version | Source | Notes |
|---|---|---|---|---|
| Node.js | >=22 <25 | Replace | package.json / Dockerfile / CI | Must match CI and runtime image |
| TypeScript | >=5.7 <6.2 | Replace | package.json | Strict mode required |
| PostgreSQL | >=16 <19 | Replace | docker-compose / infra | RLS tests required |

## 3. Incompatible Combinations

| Combination | Reason | Resolution |
|---|---|---|
| Next.js SSR shell + runtime MFE route ownership | Routing/runtime conflict risk | Use React/Vite shell or explicit ADR |
```

### 71.4 `DEPENDENCY-PROFILE.md` Template

```markdown
# DEPENDENCY-PROFILE.md

## 1. Dependency Policy

| Area | Rule |
|---|---|
| Lockfile | Required; CI must fail if lockfile is missing or stale. |
| Version pinning | Production Docker images and CI runtimes must be pinned. |
| Runtime agreement | package.json, Dockerfile, CI, and starter-profile.yaml must agree. |
| Upgrade policy | Dependency upgrades require gate run and evidence. |
| Security policy | Critical/high dependency findings require fix or risk acceptance. |

## 2. Runtime Sources That Must Agree

| Source | Must Match |
|---|---|
| `starter-profile.yaml` | package.json engines, Dockerfile, CI setup |
| `package.json` | lockfile, CI install commands |
| Dockerfile | runtime profile, CI build image |
| `.github/workflows/starter-pack-gates.yml` | runtime setup and package manager |
```

### 71.5 Acceptance Criteria

- [ ] `starter-profile.yaml` exists and parses.
- [ ] `STACK-MATRIX.md` lists approved stack profiles and version bands.
- [ ] `DEPENDENCY-PROFILE.md` defines lockfile, runtime, upgrade, and security rules.
- [ ] CI validates version agreement across profile, package manager, Dockerfile, and workflow.
- [ ] Minimal SaaS example uses only approved stack/profile combinations.

---

## 72. Validator and CI Governance Pack

### 72.1 Purpose

The starter pack is not enforceable until its gates are backed by validators and CI. Validators may be implemented in Python, TypeScript, or JavaScript, but they must have consistent inputs, outputs, and exit codes.

### 72.2 Required Validator List

| Validator | Purpose | Core Gates |
|---|---|---|
| `tools/validate_required_docs.py` | Checks required artifacts based on manifest conditions. | 67 |
| `tools/validate_gate_catalog.py` | Checks gate IDs/names/order across §17.1, manifest, validation, and CI. | 66 |
| `tools/validate_doc_refs.py` | Checks internal links, section refs, file refs, and ID refs. | 68 |
| `tools/validate_traceability_spine.py` | Checks build graph coverage and orphan/drift registers. | 35–38 |
| `tools/validate_openapi_catalog.py` | Checks OpenAPI ↔ API-CATALOG coverage. | 8, 21, 34 |
| `tools/validate_openapi_router_parity.ts` | Checks OpenAPI ↔ implemented routes. | 34 |
| `tools/validate_authz_matrix.py` | Checks API auth metadata, permissions, and negative-test refs. | 29–31, 41 |
| `tools/validate_permission_registry.py` | Checks every permission is registered. | 39 |
| `tools/validate_access_control_parity.py` | Checks RBAC/API/UI/test/evidence parity. | 40–43, 60 |
| `tools/validate_ui_action_map.py` | Checks buttons, links, action IDs, handlers, routes, and tests. | 27, 32, 33 |
| `tools/validate_screen_map.py` | Checks screen/route/MFE/contract coverage. | 25–28 |
| `tools/validate_data_map.py` | Checks API/data/event/screen/entity lineage. | 21–24 |
| `tools/validate_mermaid.mjs` | Checks Mermaid diagram syntax. | 19 |
| `tools/validate_rbac_rls_spine.py` | Checks integrated RBAC/RLS control spine. | 59–64 |
| `tools/validate_rls_policies.py` | Checks DB role, RLS, FORCE RLS, CRUD policies, and negative tests. | 45–51, 61–62 |
| `tools/validate_evidence_links.py` | Checks every done item maps to current evidence. | 38, 64, 74 |

### 72.3 Validator Contract

Every validator must:

| Requirement | Rule |
|---|---|
| Exit code | `0` pass, non-zero fail. |
| Output | Human-readable summary plus machine-readable JSON report where practical. |
| Scope | Accept repo root and optional manifest path. |
| Determinism | Same inputs produce same result. |
| Evidence | Write or reference evidence output for CI. |
| No silent skip | If input is missing, fail unless manifest condition marks it N/A. |

Example JSON report:

```json
{
  "validator": "validate_gate_catalog.py",
  "status": "FAIL",
  "findings": [
    {
      "severity": "P0",
      "id": "GATE-DRIFT-001",
      "message": "Gate 59 exists in §68 but not in §17.1",
      "required_action": "Add Gate 59 to the master gate list"
    }
  ]
}
```

### 72.4 CI Workflow Template

```yaml
name: Starter Pack Gates

on:
  pull_request:
  push:

jobs:
  validate-doc-pack:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: "22"
      - name: Validate required docs
        run: python tools/validate_required_docs.py --manifest starter-pack-manifest.yaml
      - name: Validate gate catalog
        run: python tools/validate_gate_catalog.py --manifest starter-pack-manifest.yaml
      - name: Validate internal references
        run: python tools/validate_doc_refs.py
      - name: Validate traceability spine
        run: python tools/validate_traceability_spine.py
      - name: Validate OpenAPI/router parity
        run: pnpm tools:validate-openapi-router
      - name: Validate AuthZ/RBAC
        run: python tools/validate_authz_matrix.py
      - name: Validate RBAC/RLS spine
        run: python tools/validate_rbac_rls_spine.py
      - name: Validate RLS policies
        run: python tools/validate_rls_policies.py
      - name: Validate UI actions
        run: python tools/validate_ui_action_map.py
      - name: Validate Mermaid diagrams
        run: pnpm tools:validate-mermaid
      - name: Validate minimal example
        run: pnpm --dir examples/minimal-saas ci:all
```

### 72.5 Manual Evidence Exception

Manual evidence is allowed only when:

| Field | Required |
|---|---:|
| Gate ID | Yes |
| Reason validator cannot exist yet | Yes |
| Owner | Yes |
| Expiry date | Yes |
| Compensating evidence | Yes |
| Target validator path | Yes |

Manual exceptions must expire. Permanent manual gates are not acceptable for GO status.

### 72.6 Acceptance Criteria

- [ ] Every required validator is listed in the manifest.
- [ ] Every mandatory gate has a validator or expiring manual exception.
- [ ] CI workflow runs validators in deterministic order.
- [ ] Validator failures block merge.
- [ ] Validator outputs are referenced in `ENGINEERING-READINESS-SCORE.md` and `EVIDENCE.md` where applicable.

---

## 73. Template Instantiation Pack

### 73.1 Purpose

The integrated Markdown file is the canonical reference, but it is not the correct medium for generating a real project. `templates/` converts the pack into instantiable files.

### 73.2 Required Template Tree

```text
templates/
├── root/
│   ├── CLAUDE.md
│   ├── DECISION-LOG.md
│   ├── TASKS.md
│   ├── VALIDATION.md
│   ├── EVIDENCE.md
│   ├── starter-pack-manifest.yaml
│   └── starter-profile.yaml
├── docs/
│   ├── BUSINESS-CONTEXT.md
│   ├── PRODUCT-SCOPE.md
│   ├── BLUEPRINT.md
│   ├── DATA-MODEL.md
│   ├── DATA-FLOW.md
│   ├── DATA-MAP.md
│   ├── ERD.md
│   ├── DIAGRAMS.md
│   ├── TRACEABILITY-SPINE.md
│   ├── API-CATALOG.md
│   ├── AUTHZ-MATRIX.md
│   ├── RBAC-MATRIX.md
│   ├── PERMISSION-REGISTRY.md
│   ├── ACCESS-CONTROL-PARITY.md
│   ├── RLS-TABLE-REGISTRY.md
│   ├── TENANT-CONTEXT.md
│   ├── DB-ROLE-MODEL.md
│   ├── RLS-TEST-MATRIX.md
│   ├── RBAC-RLS-CONTROL-SPINE.md
│   ├── SCREEN-MAP.md
│   ├── UI-ACTION-MAP.md
│   ├── CHANGE-IMPACT-MATRIX.md
│   ├── STACK-MATRIX.md
│   ├── DEPENDENCY-PROFILE.md
│   └── ENGINEERING-READINESS-SCORE.md
├── openapi/
│   └── openapi.yaml
├── github/
│   └── workflows/starter-pack-gates.yml
└── tools/
    └── README.md
```

### 73.3 Template Metadata Header

Every template file must include a metadata block:

```yaml
---
template_id: DOC-TRACEABILITY-SPINE
source_section: "§59"
required_when: always
owner: architecture-governance
placeholders_allowed: false
validator: tools/validate_traceability_spine.py
---
```

### 73.4 Placeholder Rules

| Placeholder Type | Rule |
|---|---|
| Required build fact | Must be filled before build-ready signoff. |
| Unknown fact | Move to `INPUTS-NEEDED.md`; do not leave as TBD. |
| Example-only row | Must be marked `EXAMPLE` and removed or replaced before GO. |
| Optional section | May be marked N/A only with rationale and owner. |

### 73.5 Instantiation Acceptance Criteria

- [ ] Template tree exists and matches manifest paths.
- [ ] All required templates have metadata headers.
- [ ] Template variables are documented.
- [ ] Instantiation produces no unresolved required placeholders.
- [ ] Generated files pass required-document, reference, and gate-catalog validators.

---

## 74. Minimal SaaS Reference Implementation Pack

### 74.1 Purpose

A starter pack is not proven until a minimal reference app demonstrates that the templates, validators, CI workflow, stack profile, authz model, RLS model, UI action model, and traceability/evidence loop can pass together.

### 74.2 Required Example Scope

`examples/minimal-saas/` must remain small. It is proof of integration, not a full product.

| Area | Minimum Requirement |
|---|---|
| Modules | tenant, users, settings, audit, foundation/auth |
| API | At least one protected tenant-scoped endpoint and one public health endpoint |
| DB | At least one tenant-scoped table with RLS and one global reference table |
| RBAC | At least two roles and three permissions |
| UI | At least one screen, one protected button, one link, one settings action |
| RLS tests | Tenant A cannot read/list/update/insert Tenant B data |
| AuthZ tests | no-token, invalid-token, missing-permission, cross-tenant, authorized |
| UI tests | button action ID, handler, API call, success/error, hidden/disabled permission states |
| Traceability | At least one complete spine row from requirement to evidence |
| Evidence | Validator and test output linked to `EVIDENCE.md` |

### 74.3 Minimal Reference File Expectations

```text
examples/minimal-saas/
├── package.json
├── pnpm-lock.yaml
├── docker-compose.yml
├── openapi/openapi.yaml
├── src/
│   ├── modules/tenant/
│   ├── modules/users/
│   ├── modules/settings/
│   └── modules/audit/
├── tests/
│   ├── authz/
│   ├── rls/
│   └── e2e/
├── docs/
│   ├── TRACEABILITY-SPINE.md
│   ├── RBAC-MATRIX.md
│   ├── PERMISSION-REGISTRY.md
│   ├── AUTHZ-MATRIX.md
│   ├── RLS-TABLE-REGISTRY.md
│   ├── SCREEN-MAP.md
│   ├── UI-ACTION-MAP.md
│   └── EVIDENCE.md
└── README.md
```

### 74.4 Reference App Anti-Vibe Rules

- No mocks in production paths.
- No fake authz; tests must exercise real authorization middleware.
- No fake RLS; tests must run against a real PostgreSQL database.
- No dead UI actions; Playwright must click/verify enabled actions and verify hidden/disabled unauthorized actions.
- No undocumented routes; OpenAPI/router parity must pass.
- No hardcoded role checks; code checks permissions/capabilities.

### 74.5 Acceptance Criteria

- [ ] Minimal reference app installs using approved dependency profile.
- [ ] Minimal reference app builds.
- [ ] Minimal reference app passes unit, integration, API, RLS, and Playwright tests.
- [ ] Starter-pack validators pass against the example.
- [ ] Evidence is current and linked in `ENGINEERING-READINESS-SCORE.md`.

---

## 75. Change Impact and Drift Prevention Pack

### 75.1 Purpose

Most starter-pack failures happen when one artifact changes and its dependent documents, tests, validators, or evidence are not updated. `CHANGE-IMPACT-MATRIX.md` defines the mandatory update set for common changes.

### 75.2 `CHANGE-IMPACT-MATRIX.md` Template

```markdown
# CHANGE-IMPACT-MATRIX.md

## 1. Change Impact Matrix

| Change Type | Must Update | Required Validators | Evidence |
|---|---|---|---|
| New API endpoint | OpenAPI, API-CATALOG, AUTHZ-MATRIX, DATA-MAP, API-ROUTE-RECONCILIATION, TRACEABILITY-SPINE, tests | openapi, router parity, authz, data map, evidence | EVD-NNN |
| New screen | SCREEN-MAP, SCR file, UI-ACTION-MAP, MFE-MAP, DATA-MAP, TRACEABILITY-SPINE, Playwright tests | screen map, UI action, data map | EVD-NNN |
| New permission | PERMISSION-REGISTRY, RBAC-MATRIX, AUTHZ-MATRIX, ACCESS-CONTROL-PARITY, tests | permission registry, RBAC parity, authz | EVD-NNN |
| New tenant table | DATA-MODEL, DATA-MAP, ERD, RLS-TABLE-REGISTRY, RLS tests, tenant isolation evidence | data map, mermaid, RLS policies | RLS-EVD-NNN |
| New setting | SETTINGS-SCREEN-MAP, CONFIGURATION-CONTROL-MATRIX, AUTHZ-MATRIX, audit, rollback, SoD tests | settings gates, authz, UI action | EVD-NNN |
| New event | SHARED-EVENTS, event schema, DATA-MAP, DEPENDENCY-MAP, DLQ policy, tests | event schema, dependency map, event lineage | EVD-NNN |
| New validator | starter-pack-manifest.yaml, tools registry, CI workflow, ENGINEERING-READINESS-SCORE.md | manifest, gate catalog, CI | EVD-NNN |
| Dependency upgrade | starter-profile.yaml, STACK-MATRIX, DEPENDENCY-PROFILE, lockfile, Dockerfile, CI | dependency compatibility, build, tests | EVD-NNN |
```

## 2. PR Change Checklist

- [ ] Change type identified.
- [ ] Required documents updated.
- [ ] Required validators run.
- [ ] Evidence captured.
- [ ] No orphan/drift finding remains.
- [ ] ENGINEERING-READINESS-SCORE.md updated if gate status changed.
```

### 75.3 Change Impact Rules

| Rule | Requirement |
|---|---|
| No isolated artifact changes | A change to API/screen/entity/permission/event/setting/dependency must update dependent artifacts. |
| Validator-first for recurring drift | If the same drift appears twice, create or strengthen a validator. |
| AI agents must consult matrix | BOT-STATE scope must list change-impact documents in scope. |
| Evidence required | No change-impact closure without validator/test output or approved manual evidence. |

### 75.4 Acceptance Criteria

- [ ] Matrix covers API, screen, permission, tenant table, setting, event, validator, and dependency changes.
- [ ] PR checklist references the matrix.
- [ ] CI or review workflow enforces relevant update sets.
- [ ] BOT-STATE template requires change-impact scope declaration.

---

## 76. v2.3.9 Engineering Readiness Gate Overlay

### 76.1 Purpose

This overlay determines whether the starter pack is safe to use as an engineering starter, not merely a documentation framework.

### 76.2 Gates 65–74

| Gate # | Gate | Required Result |
|---:|---|---|
| 65 | Manifest completeness gate | `starter-pack-manifest.yaml` lists all required documents, gates, validators, templates, profiles, CI jobs, and examples. |
| 66 | Gate catalog consistency gate | §17.1, manifest, VALIDATION.md, overlays, and CI workflow have no missing, duplicate, or conflicting gate IDs. |
| 67 | Required document presence gate | Required artifacts exist based on manifest applicability conditions, or are explicitly N/A with rationale. |
| 68 | Internal reference integrity gate | File references, section references, IDs, evidence refs, validator paths, and template paths resolve. |
| 69 | Dependency profile compatibility gate | Runtime, package, DB, Docker, lockfile, and CI versions match the approved profile. |
| 70 | Validator coverage gate | Every mandatory gate has executable validator coverage or expiring manual-evidence exception. |
| 71 | Template instantiation gate | Templates can instantiate a project with no unresolved required placeholders or broken references. |
| 72 | Minimal SaaS example build gate | `examples/minimal-saas/` installs, builds, tests, and passes starter validators. |
| 73 | Change-impact coverage gate | Change-impact rules cover common artifact changes and PR/BOT workflows enforce them. |
| 74 | Engineering readiness score gate | `ENGINEERING-READINESS-SCORE.md` reaches required threshold and links current evidence. |

### 76.3 Engineering Readiness Scorecard

| Category | Weight | Evidence |
|---|---:|---|
| Required document completeness | 10 | `validate_required_docs.py` |
| Manifest alignment | 10 | `starter-pack-manifest.yaml`, `validate_manifest.py` |
| Gate catalog consistency | 10 | `validate_gate_catalog.py` |
| Validator coverage | 15 | tools registry and CI output |
| OpenAPI/router/API catalog parity | 10 | OpenAPI/router/API validators |
| RBAC/AuthZ parity | 10 | RBAC/AuthZ validators |
| Tenant RLS proof | 10 | RLS validators and real DB tests |
| UI action executability | 10 | UI action validator and Playwright |
| Traceability/evidence linkage | 10 | traceability/evidence validators |
| Minimal example passes | 5 | `examples/minimal-saas` CI output |
| **Total** | **100** |  |

### 76.4 Verdict Thresholds

| Score | Verdict | Meaning |
|---:|---|---|
| 90–100 | GO | Safe to use as an engineering starter, assuming all P0/P1 findings closed. |
| 80–89 | CONDITIONAL GO | Usable for controlled pilot or documentation assessment; engineering hardening gaps remain. |
| 70–79 | LIMITED PILOT | Use only with senior engineering supervision; do not hand to autonomous agents. |
| <70 | NO-GO | Not safe as starter kit. Fix gaps first. |

### 76.5 Non-Negotiable GO Conditions

A project cannot receive GO if any of the following are true:

- Gate 66 fails because gate IDs are inconsistent.
- Gate 70 fails because mandatory gates have no validator or manual exception.
- Gate 72 fails because the minimal SaaS example cannot build/test.
- Any P0/P1 orphan or drift remains unresolved.
- RBAC/RLS gates 59–64 are not reflected in the master gate list and engineering score.
- Dependency profile conflicts with CI, Dockerfile, lockfile, or example app.

### 76.6 Final v2.3.9 Rule

```text
v2.3.9 is successful only when the starter pack is:

machine-readable through starter-pack-manifest.yaml,
dependency-aware through starter-profile.yaml and dependency profiles,
instantiable through templates/,
validated through tools/,
CI-enforced through starter-pack-gates.yml,
proven through examples/minimal-saas/,
and scored through ENGINEERING-READINESS-SCORE.md.
```

The integrated document remains the canonical narrative. The manifest, templates, validators, CI workflow, and minimal reference implementation are the engineering controls that make it safe to build from.



---

## 77. v2.3.10 Permission Registry Parity Tightening

### 77.1 Purpose

v2.3.10 is a narrow corrective release. It does not add new governance domains, new SaaS feature packs, or new required document families. It tightens Gate 30 so that permission parity explicitly uses `PERMISSION-REGISTRY.md` as the canonical permission catalogue and reconciles it with `SECURITY.md` and `AUTHZ-MATRIX.md`.

### 77.2 Corrected Gate 30 Rule

Gate 30 must be interpreted as:

```text
Every permission or policy used in code, OpenAPI, API-CATALOG, SCREEN-MAP, SCR contracts, UI-ACTION-MAP, AUTHZ-MATRIX, and SECURITY.md must exist in PERMISSION-REGISTRY.md and be reconciled to AUTHZ-MATRIX.md.
```

This removes ambiguity between the older `SECURITY.md` role/permission registry wording and the later first-class `PERMISSION-REGISTRY.md` introduced by the RBAC/AuthZ governance layer.

### 77.3 Enforcement Expectations

| Check | Required Result |
|---|---|
| Permission used in backend route metadata | Exists in `PERMISSION-REGISTRY.md` and maps to an `AUTHZ-MATRIX.md` row |
| Permission used in OpenAPI security metadata | Exists in `PERMISSION-REGISTRY.md` and maps to `SECURITY.md` / `AUTHZ-MATRIX.md` |
| Permission used in `API-CATALOG.md` | Exists in `PERMISSION-REGISTRY.md` and maps to protected route metadata |
| Permission used in `SCREEN-MAP.md`, SCR contracts, or `UI-ACTION-MAP.md` | Exists in `PERMISSION-REGISTRY.md` and maps to backend API/action permissions |
| Permission used in tests | Exists in `PERMISSION-REGISTRY.md` and has positive/negative test coverage |
| Permission listed in `RBAC-MATRIX.md` | Exists in `PERMISSION-REGISTRY.md` and is assigned to a valid role or marked system-only/reserved with rationale |

### 77.4 Anti-Drift Rule

`SECURITY.md` may summarize roles and authorization principles, but it must not become a competing permission catalogue. The canonical permission catalogue is `PERMISSION-REGISTRY.md`. Any permission appearing in `SECURITY.md`, `AUTHZ-MATRIX.md`, OpenAPI metadata, API route metadata, UI action metadata, tests, or documentation that does not exist in `PERMISSION-REGISTRY.md` is a drift finding.

### 77.5 Acceptance Criteria

- [ ] Master §17.1 Gate 30 wording explicitly references `PERMISSION-REGISTRY.md`.
- [ ] §58.5 Gate 30 table reconciles permissions against `PERMISSION-REGISTRY.md`, `SECURITY.md`, and `AUTHZ-MATRIX.md`.
- [ ] Gate 39 remains the broader permission-registry coverage gate.
- [ ] No additional governance domain was introduced in v2.3.10.
- [ ] No new required artifact was introduced in v2.3.10.

*End of v2.3.10 targeted tightening.*
