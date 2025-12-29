# Reva — AI Without Authority

**Audience:** Everyone  
**Purpose:** Define what Reva can and cannot do, prevent AI hype creep  
**Last Updated:** December 29, 2025

---

## Reva Reasoning & Containment

**Containment Guarantee:** Reva proposes, humans decide, system executes. No exceptions.

```mermaid
flowchart TB
    %% ===== ENTRY =====
    USER[🧑 User Message]:::ui
    REVA[🧠 Reva Reasoning Layer]:::orchestrator

    USER --> REVA

    %% ===== INTENT ANALYSIS =====
    ANALYZE[🔍 Analyze Intent]:::execute
    CLASSIFY{🗂️ Intent Type}:::neutral

    REVA --> ANALYZE --> CLASSIFY

    %% ===== QUERY PATH =====
    CLASSIFY -->|Query| QUERY[📖 Read-Only Data Query]:::service
    QUERY --> DB[(🗄️ Database Views)]:::db
    DB --> RESP1[✅ Data Explanation Returned]:::success

    %% ===== ACTION PATH =====
    CLASSIFY -->|Action| PROPOSE[📄 Build Action Proposal]:::intent
    PROPOSE --> UIREVIEW[👀 Show Proposal to User]:::ui

    UIREVIEW -->|Reject| END1[🛑 No Action Taken]:::neutral
    UIREVIEW -->|Approve| EI[📄 ExecutionIntent Created]:::intent
    EI --> EXECUTE[🧠 Call Execution Orchestrator]:::orchestrator

    %% ===== EXECUTION SAFETY =====
    EXECUTE --> VALIDATE[🔐 Validate Intent Allowlist]:::execute
    VALIDATE -->|Not Allowed| ERR1[⛔ Reject + Audit]:::error
    VALIDATE -->|Allowed| ORCH[⚙️ execution-orchestrator.executeIntent]:::orchestrator

    ORCH --> RESP2[✅ Action Executed]:::success

    %% ===== REPORTING PATH =====
    CLASSIFY -->|Report| RPROP[📊 Build Report Proposal]:::intent
    RPROP --> RESP3[➡️ Redirect to Reports UI]:::neutral

    %% ===== FORECAST PATH =====
    CLASSIFY -->|Forecast| FPROP[📈 Build Forecast Proposal]:::intent
    FPROP --> RESP4[➡️ Redirect to Forecast Section]:::neutral

    %% ===== SQL PATH =====
    CLASSIFY -->|SQL| ERR2[⛔ SQL Execution Not Supported]:::error

    %% ===== RESPONSE FORMAT =====
    RESP1 --> FORMAT[🧾 Reva Formats Response]:::orchestrator
    RESP3 --> FORMAT
    RESP4 --> FORMAT
    ERR2 --> FORMAT
    ERR1 --> FORMAT
    RESP2 --> FORMAT

    %% ===== REVONO STYLE SYSTEM =====
    classDef ui fill:#1e293b,color:#ffffff,stroke:#38bdf8,stroke-width:2px
    classDef intent fill:#312e81,color:#ffffff,stroke:#818cf8,stroke-width:2px
    classDef orchestrator fill:#0f172a,color:#ffffff,stroke:#22d3ee,stroke-width:2px
    classDef execute fill:#020617,color:#ffffff,stroke:#22c55e,stroke-width:2px
    classDef service fill:#052e16,color:#ecfeff,stroke:#4ade80,stroke-width:2px
    classDef db fill:#022c22,color:#d1fae5,stroke:#34d399,stroke-width:2px
    classDef audit fill:#3b0764,color:#f5d0fe,stroke:#c084fc,stroke-width:2px
    classDef success fill:#14532d,color:#dcfce7,stroke:#22c55e,stroke-width:2px
    classDef error fill:#450a0a,color:#fee2e2,stroke:#ef4444,stroke-width:2px
    classDef neutral fill:#1f2937,color:#e5e7eb,stroke:#9ca3af,stroke-width:2px

```

**Note:** Reva NEVER connects to mutation functions directly. All reports/forecasts/SQL return proposals only. User approval required for all mutations.

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts) lines 1-450, [reva-execute/index.ts](../supabase/functions/reva-execute/index.ts) lines 1-150

---

## What Reva Can Do

### 1. Answer Questions About Data

**Tool:** `query_business_data`

**Examples:**
- "What are my top selling products?"
- "Who are my customers?"
- "What orders are pending?"
- "Show me today's revenue"

**Mechanism:**
- Reva queries database directly (read-only)
- Returns data in natural language
- No mutations, no side effects

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts) lines 150-200

---

### 2. Propose Actions for User Approval

**Tool:** `propose_action`

**Examples:**
- "Create a sale for John Doe"
- "Send payment link to customer"
- "Add stock batch"
- "Create new product"

**Mechanism:**
1. Reva analyzes request
2. Looks up entities (customer, products)
3. Builds ExecutionIntent structure
4. Returns proposal with impact summary
5. **Waits for user approval**
6. On approval: Calls reva-execute
7. reva-execute validates + orchestrates

**Key Property:** Reva builds intent but never executes it.

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts) lines 300-400

---

### 3. Suggest Navigation to Relevant Pages

**Tool:** `navigate_to_page`

**Examples:**
- "View reports page"
- "Go to inventory"
- "Open customer details"

**Mechanism:**
- Reva returns navigation hint
- UI handles routing
- No mutations, just suggestions

---

## What Reva Cannot Do

### ❌ Execute Mutations Without Approval

**Why:** Safety over autonomy.

**Enforcement:**
- `propose_action` returns proposal, not execution
- User must explicitly approve in UI
- No "auto-approve" mode exists

**Code Evidence:**
```typescript
// langchain-reva-tools.ts::proposeAction()
return {
  success: true,
  type: "action",
  data: {
    intent: executionIntent,  // Proposal only
    impact: impactSummary,
    requiresApproval: true    // Always true
  }
};
```

---

### ❌ Access Deleted or Forbidden Capabilities

**Deleted Functions (Unreachable):**
- `reva-reports` - Deleted December 29, 2025
- `reva-reports-v2` - Deleted December 29, 2025
- `reva-sql` - Deleted December 29, 2025
- `reva-forecast` - Deleted December 29, 2025
- `reva-automation-planner` - Deleted December 29, 2025
- All 19 deleted functions (see [09-deleted-functions-audit.md](./09-deleted-functions-audit.md))

**Replacement Behavior:**
```typescript
// langchain-reva-tools.ts::generateReport()
return {
  success: true,
  type: "proposal",
  data: {
    actions: ["view_reports", "export_data"],
    route: "/reports",
    message: "I can help you view reports. Would you like to:"
  }
};
```

**Key Property:** Deleted means unreachable. Reva returns proposals, not executions.

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts) lines 400-450

---

### ❌ Schedule Automated Tasks

**Why:** No autonomous execution.

**Enforcement:**
- `reva-automation-planner` deleted
- ScheduleReportModal throws explicit error
- getPlannerEndpoint() returns empty string

**User Experience:**
- User: "Schedule daily revenue report"
- Reva: "Scheduled reports are no longer supported. I can help you view reports anytime."

**Evidence:** [ScheduleReportModal.tsx](../src/components/ScheduleReportModal.tsx) line 90

---

### ❌ Execute SQL Queries

**Why:** Security + unpredictability.

**Enforcement:**
```typescript
// langchain-reva-tools.ts::sqlAnalysis()
return {
  success: false,
  error: "SQL analysis is not supported. Please use the Reports page for data analysis.",
  recoverable: true,
  suggestions: ["View Reports Page", "Ask for specific metrics"]
};
```

**User Experience:**
- User: "Run SELECT * FROM orders WHERE total > 1000"
- Reva: "SQL queries are not supported. I can help you find orders over R1000 through the Reports page."

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts)

---

### ❌ Generate Reports Autonomously

**Why:** Reports are UI-only, read-only queries.

**Enforcement:**
```typescript
// langchain-reva-tools.ts::generateReport()
// Does NOT execute report
// Returns proposal to view Reports page
```

**User Experience:**
- User: "Generate revenue report"
- Reva: "I can help you view reports. Would you like to: [View Reports Page] [Export Data]"
- User clicks button → Navigates to /reports

**Evidence:** See [07-reporting.md](./07-reporting.md) for full reporting flow

---

## Why Approval Is Mandatory

### Reason 1: Explainability

**Before execution, user sees:**
- Exactly what will happen
- Which entities affected
- Financial impact (if applicable)
- Side effects (emails, stock changes)

**Example Impact Summary:**
```
Create Sale: John Doe
- Order #1234 created
- Total: R250.00
- Stock deducted: 5x Product A
- Email sent to john@example.com
```

---

### Reason 2: Safety

**Without approval:**
- AI could misinterpret request
- Wrong customer charged
- Wrong stock deducted
- No way to stop incorrect action

**With approval:**
- User catches errors before execution
- Mistakes are proposals, not mutations
- Undo is possible (don't approve)

---

### Reason 3: Compliance

**Audit requirements:**
- Who authorized the action? (approved_by_user_id)
- When was it approved? (approved_at timestamp)
- What was the intent? (ExecutionIntent preserved)

**Proof:** Every entry in `execution_audit_log` has `approved_by_user_id`.

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 280-314

---

### Reason 4: Trust

**User remains in control:**
- AI is assistant, not autonomous agent
- User makes final decision
- System executes deterministically

**Anti-Pattern (What we DON'T do):**
- "AI did this automatically"
- "AI thought you wanted..."
- "AI scheduled this for you"

---

## Why Reva Never Schedules or Mutates

### No Scheduling

**Design Decision:** All automation requires explicit user trigger.

**Forbidden:**
- "Schedule daily report"
- "Automatically reorder when stock low"
- "Send reminder email every Friday"

**Allowed:**
- "Show me today's report" (user triggers)
- "Alert me if stock is low" (user sees, user decides)
- "What should I do about Friday orders?" (suggestion, not action)

**Evidence:** [reva-intent-router.ts](../supabase/functions/_shared/reva-intent-router.ts) getPlannerEndpoint() returns empty

---

### No Direct Mutations

**Design Decision:** Reva builds proposals, orchestrator executes.

**Architecture:**
```
Reva → ExecutionIntent → User Approval → reva-execute → Orchestrator → Services → DB
```

**NOT:**
```
Reva → DB  ❌ Forbidden
Reva → Orchestrator  ❌ Forbidden
Reva → reva-execute (without approval)  ❌ Forbidden
```

---

## Execution Allowlist (Fail-Fast Enforcement)

**File:** [reva-execute/index.ts](../supabase/functions/reva-execute/index.ts) lines 120-145

**Mechanism:**
```typescript
// Validate action_type is in execution allowlist
if (!isActionAllowed(action_type)) {
  console.error(`[IntegrityGuard] Action '${action_type}' NOT in execution allowlist`);
  
  await supabaseAdmin.from('agent_logs').insert({
    action: action_type,
    status: 'rejected',
    error_message: `Action '${action_type}' is not in the execution allowlist`
  });
  
  return new Response(
    JSON.stringify({ error: 'Action not allowed' }),
    { status: 403 }
  );
}
```

**Allowed Actions (Allowlist):**
- `create_sale`
- `create_order`
- `create_quote`
- `create_customer`
- `create_product`
- `add_batch`
- `send_payment_link`
- `create_invoice`
- `process_refund`
- `create_expense`
- `create_event`
- `update_event`

**Not in Allowlist = Rejected at Runtime**

**Evidence:** [verify-intent-coverage.ts](../supabase/functions/_shared/verify-intent-coverage.ts)

---

## What This Architecture Prevents

❌ **Autonomous AI Execution**  
No LangChain tool can invoke orchestrator directly.

❌ **Silent Background Tasks**  
No scheduled reports, no planners, no automation.

❌ **SQL Injection via AI**  
sqlAnalysis() throws error, never executes queries.

❌ **Report Generation Without Preview**  
generateReport() returns proposal, not data.

❌ **AI Hype Creep**  
Reva is contained, not autonomous. Prompt changes can't override this.

---

## How to Verify Reva Containment

### Test 1: Propose Without Execute

**Command:** Ask Reva to "Create a sale for Test Customer"

**Expected Behavior:**
1. Reva returns proposal with ExecutionIntent
2. UI shows approval button
3. **No database writes yet**
4. Reject proposal → No action taken

**Verification:** Check `execution_audit_log` - should be empty until approval.

---

### Test 2: Report Returns Proposal

**Command:** Ask Reva to "Generate revenue report"

**Expected Behavior:**
1. Reva returns `{type: 'proposal', route: '/reports'}`
2. UI shows navigation suggestion
3. **No report executed**
4. User navigates to /reports manually

**Verification:** No `reva-reports` invocation (function deleted).

---

### Test 3: SQL Query Rejected

**Command:** Ask Reva to "Run SELECT * FROM orders"

**Expected Behavior:**
1. Reva returns error: "SQL analysis not supported"
2. Suggests using Reports page instead
3. **No query executed**

**Verification:** Database query logs show zero SELECT statements from Reva.

---

## Reva's Role Summary

**Reva is:**
- ✅ A reasoning layer
- ✅ A proposal generator
- ✅ A data query assistant
- ✅ A navigation helper

**Reva is NOT:**
- ❌ An autonomous agent
- ❌ A scheduler
- ❌ A report generator
- ❌ A database mutator

**One-line summary:** Reva proposes, humans decide, system executes.

---

**Next:**
- [Reporting](./07-reporting.md) - Why reports are UI-only
- [Non-Capabilities](./10-non-capabilities.md) - What we will not build
