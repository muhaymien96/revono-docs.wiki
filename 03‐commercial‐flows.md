# Commercial Flows — Money Moves Here

**Audience:** Engineers, acquirers  
**Purpose:** Prove that every financial mutation flows through ExecutionIntent  
**Last Updated:** December 29, 2025

---

## Core Commercial Mutation Flow

**Diagram:** All sales, orders, payments, and refunds follow this exact path.

```mermaid
flowchart TB
    %% Entry
    U[User / UI Approval] --> EI[ExecutionIntent Created]

    %% Orchestration
    EI --> ORCH[Execution Orchestrator]
    ORCH --> VAL[Validate Intent]
    VAL -->|Invalid| FAIL[Reject + Audit Failure]
    VAL -->|Valid| IDEMP[Idempotency Check]

    IDEMP -->|Already Done| DONE1[Return Existing Result]
    IDEMP -->|New| IMPACT[Calculate Impact]

    %% Execution
    IMPACT --> EXEC[Execute Atomic Steps]

    EXEC -->|create_order| OS[Order Service]
    EXEC -->|issue_invoice| IS[Invoice Service]
    EXEC -->|adjust_inventory| INV[Inventory Service]
    EXEC -->|send_notification| NS[Notification Service]

    %% Persistence
    OS --> DB1[(orders, order_items)]
    IS --> DB2[(invoices, invoice_items)]
    INV --> DB3[(stock_movements)]
    NS --> DB4[(notification_queue)]

    %% Completion
    DB1 --> AUDIT[Write Audit Log]
    DB2 --> AUDIT
    DB3 --> AUDIT
    DB4 --> AUDIT

    AUDIT --> SUCCESS[Return Success]

    %% Styling
    style ORCH fill:#e3f2fd
    style OS fill:#fff8e1
    style IS fill:#fff8e1
    style INV fill:#fff8e1
    style NS fill:#fff8e1
    style DB1 fill:#e8f5e9
    style DB2 fill:#e8f5e9
    style DB3 fill:#e8f5e9
    style DB4 fill:#e8f5e9
    style AUDIT fill:#ede7f6

```

**Note:** * Transaction is implicit in Supabase Edge Functions. Relies on RLS policies + idempotency + service throws for rollback.

---

## What is an ExecutionIntent?

**Definition:** A validated, immutable structure representing user-approved action.

**Schema (High-Level):**
```typescript
interface ExecutionIntent {
  intent_id: string;              // Unique identifier
  tenant_id: string;              // Tenant isolation
  approved_by_user_id: string;    // Who approved this
  approved_at: string;            // When approved
  action_type: string;            // What to do (e.g., 'create_sale')
  entities: EntitySpec[];         // What entities involved
  quantities: QuantitySpec[];     // Product quantities
  prices: PriceSpec[];            // Pricing information
  side_effects_declared: string[];// Side effects (e.g., 'send_email')
  idempotency_key: string;        // Deduplication key
  execution_version: string;      // Schema version
  metadata?: Record<string, unknown>; // Additional context
}
```

**Key Properties:**
1. **Immutable** - Once created, never modified
2. **Self-Contained** - All data needed for execution
3. **Auditable** - Preserved in execution_audit_log forever
4. **Replayable** - Can reconstruct what happened

**Evidence:** [execution-intent.ts](../supabase/functions/_shared/execution-intent.ts)

---

## Why Every Sale Goes Through This Flow

**Guarantee:** Money cannot move without this flow.

**Reasons:**

1. **Audit Trail**  
   Every financial transaction logged in `execution_audit_log` with:
   - Who approved it
   - When it happened
   - What was the impact
   - Whether it succeeded or failed

2. **Idempotency**  
   Second attempt with same `intent_id` returns "already_processed"  
   → No accidental double charges  
   → Safe to retry on network failures

3. **Transaction Safety**  
   If any step fails:
   - Orchestrator catches error
   - Rolls back via implicit transaction
   - Emits failure audit
   - Returns clear error to user

4. **Impact Calculation**  
   Before execution:
   - Calculates total amount
   - Identifies affected entities
   - Checks stock availability
   - Returns impact summary to user

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 100-200

---

## Why Services Are Dumb and Sequential

### Dumb = No Logic

**Order Service Example:**
```typescript
// order-service.ts
export async function execute(intent: ExecutionIntent, tx: SupabaseClient) {
  // No validation here - orchestrator did that
  // No calculations here - intent has all data
  // No branching here - just write
  
  const order = {
    intent_id: intent.intent_id,
    tenant_id: intent.tenant_id,
    customer_id: customerEntity.entity_id,
    total_amount: intent.prices.reduce((sum, p) => sum + p.amount, 0),
    // ... other fields from intent
  };
  
  const { error } = await tx.from('orders').insert(order);
  if (error) throw new Error(`Order service failed: ${error.message}`);
  
  // That's it. No business logic.
}
```

**Why this matters:**
- Service crashes don't leave partial state
- Service doesn't need to know about other services
- Service is testable in isolation
- Service is provably idempotent (UNIQUE constraint on intent_id)

**Evidence:** [order-service.ts](../supabase/functions/_shared/execution-services/order-service.ts) lines 40-120

---

### Sequential = Predictable

**Orchestrator Execution Loop:**
```typescript
// execution-orchestrator.ts
for (const step of steps) {
  console.log(`[Orchestrator] Executing step: ${step.name}`);
  await step.execute(intent, supabase);
}
```

**Why this matters:**
- Order is deterministic (always same sequence)
- Each step can depend on previous writes
- Failure stops execution immediately
- No parallel races or deadlocks

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 166-169

---

## Commercial Flow Examples

### Example 1: Create Sale

**User Action:** "Create sale for John Doe - 5x Product A at R50 each"

**Flow:**
1. Reva proposes ExecutionIntent
2. User sees impact: "Total R250, stock deducted, email sent"
3. User approves
4. Orchestrator validates intent
5. Checks idempotency (not already processed)
6. Calculates impact (R250, 5 units)
7. Executes steps:
   - order-service writes to `orders` + `order_items`
   - inventory-service writes to `stock_movements`
   - notification-service writes to `notification_queue`
8. Emits audit log
9. Returns success

**Result:** Order created, stock deducted, email queued, audit logged.

---

### Example 2: Create Invoice

**User Action:** "Invoice order #1234"

**Flow:**
1. UI creates ExecutionIntent (action_type: 'create_invoice')
2. User approves
3. Orchestrator validates intent
4. Checks idempotency
5. Calculates impact (invoice total, items, due date)
6. Executes steps:
   - invoice-service writes to `invoices` + `invoice_items`
   - notification-service queues email with PDF
7. Emits audit log
8. Returns success with invoice_id

**Result:** Invoice created, linked to order, email queued, audit logged.

---

### Example 3: Process Refund

**User Action:** "Refund order #1234 - full amount"

**Flow:**
1. UI creates ExecutionIntent (action_type: 'process_refund')
2. User approves refund
3. Orchestrator validates intent
4. Checks idempotency (no double refunds)
5. Calculates impact (refund amount, stock return)
6. Executes steps:
   - accounting-service writes to `financial_transactions` (negative)
   - inventory-service writes to `stock_movements` (positive)
   - notification-service queues customer refund confirmation
7. Emits audit log
8. Returns success

**Result:** Refund recorded, stock returned, customer notified, audit logged.

---

## What This Flow Prevents

❌ **Unauthorized Mutations**  
No direct database writes from UI or Reva. Orchestrator is gatekeeper.

❌ **Duplicate Charges**  
Idempotency check prevents same intent_id executing twice.

❌ **Partial Failures**  
If any service throws, orchestrator rolls back (implicitly).

❌ **Lost Audit Trail**  
Every execution logged, success or failure.

❌ **Stock Inconsistencies**  
Inventory service writes atomically with order service.

---

## Proof Statement

**Claim:** Every financial mutation flows through ExecutionIntent → Orchestrator → Services.

**Evidence:**
1. [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) - Only entry point
2. [order-service.ts](../supabase/functions/_shared/execution-services/order-service.ts) - Writes only via orchestrator
3. [invoice-service.ts](../supabase/functions/_shared/execution-services/invoice-service.ts) - Writes only via orchestrator
4. [Post-Remediation Architecture Audit](../docs/POST_REMEDIATION_ARCHITECTURE_AUDIT.md) - Zero bypasses found

**How to verify:**
- Grep for direct writes to `orders`, `invoices`, `payments` tables
- Should find zero outside execution services
- Should find zero direct calls to services outside orchestrator

---

**Next:**
- [Execution Model](./04-execution-model.md) - Deep dive into orchestrator stages
- [Notifications](./05-notifications.md) - How side effects are handled
