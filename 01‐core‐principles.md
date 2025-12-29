# Core Principles — Non-Negotiables

**Audience:** Engineers, reviewers, acquirers  
**Purpose:** The constitution. These invariants are never violated.  
**Last Updated:** December 29, 2025

---

## Foundational Philosophy

### Safety Over Autonomy

The system prioritizes **user control** over AI convenience.
- No action executes without explicit approval
- No background automation without user knowledge
- No "helpful" shortcuts that bypass verification

### Determinism Over Cleverness

The system prioritizes **predictability** over AI magic.
- Every mutation follows the same path
- No conditional routing based on AI decisions
- No dynamic workflow generation

### Explainability Over Speed

The system prioritizes **transparency** over performance.
- Every action has an audit trail
- Every proposal shows its reasoning
- Every failure is logged with context

### Architecture Over Prompts

The system prioritizes **structural guarantees** over prompt engineering.
- Code enforces invariants, not prompts
- Guardrails are compile-time, not runtime
- Violations are impossible, not discouraged

---

## The 10 Architectural Invariants

**Status:** All 10 invariants verified as HOLDING (see [Deleted Functions Audit](./09-deleted-functions-audit.md))

### 1. Product-Only Model

**Statement:** No offerings, services, or hybrid constructs.

**Why:** Simplicity. Clear boundaries. No ambiguity in pricing or fulfillment.

**Enforcement:**
- Database schema has `products` table only
- No `offerings` or `services` tables
- All execution services reference `products` exclusively

**Evidence:** [order-service.ts](../supabase/functions/_shared/execution-services/order-service.ts), [invoice-service.ts](../supabase/functions/_shared/execution-services/invoice-service.ts)

---

### 2. ExecutionIntent Contract

**Statement:** All mutations via validated intent structure.

**Why:** Single entry point for all state changes. Audit trail. Replay capability.

**Enforcement:**
- `execution-orchestrator.ts` validates every intent
- `reva-execute` validates action_type against allowlist
- No direct database writes from UI or Reva

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 70-85, [reva-execute/index.ts](../supabase/functions/reva-execute/index.ts) lines 120-145

---

### 3. Dumb Services

**Statement:** No branching, no logic, crash-safe writes.

**Why:** Services are transaction participants, not decision makers. Orchestrator owns the flow.

**Enforcement:**
- Each service has single insert operation
- UNIQUE constraints provide idempotency
- Services throw on error (orchestrator handles rollback)

**Evidence:** [order-service.ts](../supabase/functions/_shared/execution-services/order-service.ts) lines 90-120, [invoice-service.ts](../supabase/functions/_shared/execution-services/invoice-service.ts) lines 95-115

---

### 4. Single Delivery Path

**Statement:** All notifications via notification_queue.

**Why:** One path eliminates race conditions, guarantees ordering, enables retry logic.

**Enforcement:**
- All send-* functions deleted
- Every notification goes to `notification_queue` table
- Worker polls queue, no direct invocations

**Evidence:** [process-notification-queue/index.ts](../supabase/functions/process-notification-queue/index.ts), [create-sale-with-payment-link/index.ts](../supabase/functions/create-sale-with-payment-link/index.ts) lines 300-350

---

### 5. Proposal-Only Reva

**Statement:** AI never executes mutations directly.

**Why:** AI generates proposals. Humans decide. System executes.

**Enforcement:**
- `langchain-reva-tools.ts` returns `{type: 'proposal'}` for all actions
- generateReport/generateForecast return proposals, not data
- sqlAnalysis throws error

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts) lines 300-400

---

### 6. Immutable Audit Trail

**Statement:** execution_audit_log captures all intents.

**Why:** Compliance. Debugging. Replay. Forensics.

**Enforcement:**
- `emitAuditLog()` called on success and failure
- Audit entries are INSERT-only (never UPDATE/DELETE)
- Intent structure preserved forever

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 280-314

---

### 7. Idempotent Execution

**Statement:** UNIQUE constraints prevent duplicate work.

**Why:** Network retries, user double-clicks, crashed workers must be safe.

**Enforcement:**
- `isAlreadyProcessed()` checks before execution
- Every service has UNIQUE(intent_id, ...) constraint
- Second execution returns "already_processed"

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 100-115

---

### 8. No Autonomous Planners

**Statement:** All automation requires user approval.

**Why:** No silent execution. No background surprises.

**Enforcement:**
- `getPlannerEndpoint()` returns empty strings
- ScheduleReportModal throws explicit error
- All planner functions deleted

**Evidence:** [reva-intent-router.ts](../supabase/functions/_shared/reva-intent-router.ts), [ScheduleReportModal.tsx](../src/components/ScheduleReportModal.tsx) line 90

---

### 9. No Deleted Functions Callable

**Statement:** Zero runtime references.

**Why:** Deleted means unreachable.

**Enforcement:**
- 19 functions deleted from config.toml
- All active references removed or disabled
- 5 references remain in block comments only (documentation)

**Evidence:** [Post-Remediation Architecture Audit](../docs/POST_REMEDIATION_ARCHITECTURE_AUDIT.md), commit 291d330

---

### 10. Constitutional Boundary

**Statement:** Orchestrator has no domain logic.

**Why:** Separation of concerns. Orchestrator coordinates, services execute.

**Enforcement:**
- No business rules in `executeIntent()`
- No conditional routing in orchestrator
- All domain logic lives in execution services

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 1-23 (role definition)

---

## How to Verify These Principles

1. Read the [Post-Remediation Architecture Audit](../docs/POST_REMEDIATION_ARCHITECTURE_AUDIT.md)
2. Inspect the Mermaid diagrams in subsequent wiki pages
3. Verify code references cited in evidence
4. Run the deleted functions audit script (see [09-deleted-functions-audit.md](./09-deleted-functions-audit.md))

---

## What Happens If You Violate These

**Short answer:** The system becomes undefensible.

**Longer answer:**
- Audit trail breaks
- Idempotency fails
- Retry safety disappears
- Debugging becomes impossible
- Acquirer due diligence fails

**These principles are not suggestions.**

---

**Next:** [System Architecture](./02-system-architecture.md) - See how these principles manifest in code.
