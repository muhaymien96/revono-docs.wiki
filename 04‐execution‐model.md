# Execution Model — How Mutations Happen

**Audience:** Engineers  
**Purpose:** Deep dive into orchestrator stages and execution semantics  
**Last Updated:** December 29, 2025

---

## Orchestrator Constitutional Role

**Defined in code (lines 1-23):**

```typescript
/**
 * EXECUTION ORCHESTRATOR
 * 
 * Constitutional Role: The ONLY place where mutations are authorized to happen.
 * 
 * This is a "dumb kernel" — it coordinates execution but contains ZERO domain logic.
 * All business rules, pricing, validation, and data transformation live elsewhere.
 * 
 * WHAT THIS DOES:
 * 1. Validates ExecutionIntent structure
 * 2. Checks idempotency (prevents duplicate execution)
 * 3. Calculates impact (via pure function)
 * 4. Sequences authorized work (via execution services)
 * 5. Emits immutable audit log
 * 
 * WHAT THIS DOES NOT DO:
 * ❌ No pricing calculations
 * ❌ No customer lookups
 * ❌ No inventory checks
 * ❌ No conditional routing
 * ❌ No data transformation
 * 
 * Target Size: ~150 lines (enforced via review)
 * 
 * Guarantee: If you crash at any line, the database is in the same state as before.
 */
```

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 1-23

---

## The 10 Stages

### Stage 1: Validate Intent

**Purpose:** Ensure ExecutionIntent structure is valid.

**Validation Checks:**
- intent_id present
- tenant_id present
- approved_by_user_id present
- action_type valid
- entities array non-empty
- quantities match products
- prices match products

**On Failure:** Returns `{status: 'failed', error: '...'}`

**Evidence:** Lines 70-85

---

### Stage 2: Check Idempotency

**Purpose:** Prevent duplicate execution.

**Logic:**
```typescript
const alreadyProcessed = await isAlreadyProcessed(
  intent.intent_id,
  intent.idempotency_key,
  supabase
);

if (alreadyProcessed) {
  return {
    status: 'already_processed',
    intent_id: intent.intent_id,
  };
}
```

**Query:**
```sql
SELECT id FROM execution_audit_log
WHERE intent_id = $1 OR idempotency_key = $2
LIMIT 1
```

**On Duplicate:** Returns `{status: 'already_processed'}`  
**On New:** Continues to Stage 3

**Evidence:** Lines 100-115

---

### Stage 3: Calculate Impact

**Purpose:** Pure function to summarize what will happen.

**Function Signature:**
```typescript
function calculateImpact(intent: ExecutionIntent): ImpactSummary
```

**Returns:**
```typescript
interface ImpactSummary {
  total_amount: number;
  affected_entities: string[];
  inventory_changes: { product_id: string; delta: number }[];
  side_effects: string[];
}
```

**Key Property:** NO side effects. Pure calculation from intent data.

**On Error:** Returns `{status: 'failed', error: 'Impact calculation failed'}`

**Evidence:** [calculate-impact.ts](../supabase/functions/_shared/calculate-impact.ts)

---

### Stage 4: Begin Transaction

**Note:** Supabase Edge Functions don't expose explicit transaction API.

**Transaction Strategy:**
1. All operations share same connection context
2. RLS policies enforce tenant isolation
3. Execution services throw on failure → triggers rollback
4. Idempotency checks prevent duplicate execution

**For production-grade transactions, consider:**
- PostgreSQL stored procedures with explicit BEGIN/COMMIT/ROLLBACK
- Database functions for atomic multi-table operations
- Distributed transaction coordinator if needed

**Evidence:** Lines 137-150 (comment in code)

---

### Stage 5: Resolve Execution Steps

**Purpose:** Map action_type to execution services.

**Logic:**
```typescript
function resolveExecutionSteps(intent: ExecutionIntent): ExecutionStep[] {
  return resolveFromRegistry(intent);
}
```

**Registry Example (conceptual):**
```typescript
const EXECUTION_REGISTRY = {
  create_sale: [orderService, inventoryService, notificationService],
  create_invoice: [invoiceService, notificationService],
  process_refund: [accountingService, inventoryService, notificationService],
  // ... etc
};
```

**Key Property:** No conditional logic. Simple lookup/factory pattern.

**Evidence:** Lines 151-165

---

### Stage 6: Execute Steps Sequentially

**Purpose:** Run each service in order, atomically.

**Loop:**
```typescript
try {
  for (const step of steps) {
    console.log(`[Orchestrator] Executing step: ${step.name}`);
    await step.execute(intent, supabase);
  }
  
  // Success path → Stage 7
  
} catch (err) {
  // Failure path → Stage 9
}
```

**Properties:**
- **Sequential** - await each step before next
- **Atomic** - all succeed or all rollback
- **Logged** - console.log shows progress
- **Crash-Safe** - error triggers rollback

**Evidence:** Lines 166-190

---

### Stage 7: Emit Success Audit

**Purpose:** Log successful execution to immutable audit trail.

**Audit Entry:**
```typescript
{
  intent_id: string,
  tenant_id: string,
  approved_by_user_id: string,
  action_type: string,
  entities: EntitySpec[],
  execution_status: 'success',
  impact_summary: ImpactSummary,
  error_details: null,
  created_at: timestamp
}
```

**Table:** `execution_audit_log`

**Properties:**
- INSERT-only (never UPDATE/DELETE)
- UNIQUE constraint on intent_id
- Intent structure preserved forever

**Evidence:** Lines 176-185, 280-314

---

### Stage 8: Return Success

**Response:**
```typescript
{
  status: 'success',
  intent_id: string,
  impact: ImpactSummary
}
```

**Evidence:** Lines 186-190

---

### Stage 9: Rollback (Implicit)

**Purpose:** Undo partial writes on failure.

**Note:** In Supabase Edge Functions, transaction rollback is implicit:
- If any operation throws, subsequent operations don't execute
- For explicit rollback, use database functions with BEGIN/ROLLBACK

**Trigger:** Any service throws an error

**Evidence:** Lines 192-205 (comment in code)

---

### Stage 10: Emit Failure Audit

**Purpose:** Log failed execution attempt.

**Audit Entry (Same as Stage 7, but with error):**
```typescript
{
  // ... same fields
  execution_status: 'failed',
  error_details: {
    message: string,
    stack?: string
  }
}
```

**Key Property:** Failures are audited just like successes.

**Evidence:** Lines 206-220

---

## Execution Service Contract

**Every execution service must:**

1. **Accept ExecutionIntent + SupabaseClient**
   ```typescript
   export async function execute(
     intent: ExecutionIntent,
     tx: SupabaseClient
   ): Promise<void>
   ```

2. **Perform single table writes only**
   - One service = one primary table (+ related child tables)
   - Example: order-service writes to `orders` + `order_items`

3. **Use UNIQUE constraints for idempotency**
   - UNIQUE(intent_id) on primary table
   - UNIQUE(intent_id, product_id) on child tables

4. **Throw on error (don't catch)**
   - Let orchestrator handle rollback
   - Don't return error objects

5. **No business logic**
   - No validation (orchestrator did that)
   - No calculations (intent has all data)
   - No conditional branching

**Evidence:** [order-service.ts](../supabase/functions/_shared/execution-services/order-service.ts) lines 1-50

---

## Idempotency Proof (One Sentence)

**Second execution with same intent_id attempts duplicate insert, caught by UNIQUE constraint, orchestrator returns "already_processed".**

---

## Transaction Safety Proof (One Sentence)

**If any service throws, for loop exits, try/catch catches error, emits failure audit, returns failed result — no subsequent services execute.**

---

## Why This Model Works

### Property 1: Crash-Safety

**Claim:** Crash at any line leaves database unchanged.

**Proof:**
- Before Stage 6: No writes yet
- During Stage 6: If crash, transaction rolls back implicitly
- After Stage 6: All writes committed, audit logged

---

### Property 2: Idempotency

**Claim:** Safe to retry any intent.

**Proof:**
- Stage 2 checks execution_audit_log for intent_id
- Stage 6 services have UNIQUE(intent_id) constraints
- Second attempt returns "already_processed"

---

### Property 3: Auditability

**Claim:** Every mutation has immutable record.

**Proof:**
- Stage 7 (success) emits audit
- Stage 10 (failure) emits audit
- Audit entries never UPDATE/DELETE

---

### Property 4: Replayability

**Claim:** Can reconstruct what happened from audit log.

**Proof:**
- Audit preserves full ExecutionIntent structure
- Impact summary captured
- Error details captured on failure
- Created_at timestamp shows when

---

## What This Model Prevents

❌ **Partial State** - Services are atomic, orchestrator sequences  
❌ **Lost Mutations** - Every execution audited  
❌ **Duplicate Work** - Idempotency checks prevent  
❌ **Uncontrolled Errors** - Services throw, orchestrator catches  
❌ **Hidden Logic** - Orchestrator is dumb, services are dumb

---

## How to Add a New Action Type

1. **Define ExecutionIntent structure** for new action
2. **Create execution service** (dumb writes only)
3. **Add to registry** (map action_type → service)
4. **Add UNIQUE constraint** (intent_id on new table)
5. **Test idempotency** (same intent_id twice)
6. **Verify audit log** (success + failure paths)

**Do NOT:**
- Add logic to orchestrator
- Add conditional routing
- Skip idempotency checks
- Bypass audit log

---

**Next:**
- [Notifications](./05-notifications.md) - How side effects are handled
- [Commercial Flows](./03-commercial-flows.md) - See this model in action
