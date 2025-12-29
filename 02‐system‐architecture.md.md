# System Architecture — Big Picture

**Audience:** Acquirers, senior engineers  
**Purpose:** Understand system boundaries and layer responsibilities  
**Last Updated:** December 29, 2025

---

## System Boundary Diagram

```mermaid
flowchart LR
    %% ===== CORE SYSTEM =====
    UI[🧑 Interface Layer]:::ui
    REVA[🧠 Reva Reasoning Layer]:::orchestrator
    PROP[📄 Proposal & Confirmation]:::intent
    ORCH[🧠 Execution Orchestrator]:::orchestrator
    SERVICES[⚙️ Execution Services]:::service
    DB[(🗄️ Database)]:::db
    AUDIT[(🧾 Audit Log)]:::audit

    UI --> REVA
    REVA --> PROP
    PROP --> ORCH
    ORCH --> SERVICES
    SERVICES --> DB
    ORCH --> AUDIT

    %% ===== SIDE EFFECTS =====
    QUEUE[(📨 Notification Queue)]:::db
    WORKER[⚙️ Delivery Worker]:::orchestrator
    EXTERNAL[🌐 Email / Push / SMS]:::service

    SERVICES --> QUEUE
    QUEUE --> WORKER
    WORKER --> EXTERNAL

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
    classDef neutral fill:#1f2937,color:#e

```

---

## Layer Responsibilities

### Interface Layer (UI)

**Purpose:** User interaction, data display

**What it does:**
- Renders pages and components
- Captures user input
- Displays Reva conversations
- Shows data from read-only queries

**What it does NOT do:**
- Direct database writes
- Business logic
- Autonomous execution
- Notification sending

**Key Property:** UI never bypasses orchestrator for mutations.

---

### Reva Reasoning Layer (AI)

**Purpose:** Natural language understanding, proposal generation

**What it does:**
- Analyzes user messages
- Queries database for information
- Generates ExecutionIntent proposals
- Suggests navigation and UI actions

**What it does NOT do:**
- Execute mutations
- Access deleted functions
- Schedule tasks
- Generate reports autonomously

**Key Property:** Reva is read-only. All mutations require user approval.

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts)

---

### Proposal & Confirmation Layer

**Purpose:** User approval checkpoint

**What it does:**
- Displays proposed actions to user
- Shows impact summary
- Captures explicit approval
- Creates ExecutionIntent on approval

**What it does NOT do:**
- Assume approval
- Execute without confirmation
- Batch actions silently

**Key Property:** Every mutation crosses this boundary explicitly.

---

### Execution Orchestrator

**Purpose:** Constitutional boundary for all mutations

**What it does:**
- Validates ExecutionIntent structure
- Checks idempotency (prevents duplicates)
- Calculates impact summary
- Sequences execution steps
- Emits audit log (success + failure)

**What it does NOT do:**
- Domain logic
- Conditional routing
- Data transformation
- Direct database writes

**Key Property:** Orchestrator is a dumb kernel. No business rules.

**Evidence:** [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) lines 1-23

---

### Execution Services

**Purpose:** Domain-specific database writes

**Available Services:**
- `order-service.ts` - Orders and order items
- `invoice-service.ts` - Invoices and invoice items
- `inventory-service.ts` - Stock movements
- `notification-service.ts` - Queue inserts
- `document-service.ts` - PDF generation metadata
- `accounting-service.ts` - Financial transactions

**What they do:**
- Single table writes with UNIQUE constraints
- Throw on error (triggers orchestrator rollback)
- No branching, no decisions

**What they do NOT do:**
- Validate business rules (orchestrator did that)
- Query for additional data
- Call other services
- Handle errors (they throw)

**Key Property:** Services are crash-safe, idempotent, transactional participants.

**Evidence:** [execution-services/](../supabase/functions/_shared/execution-services/)

---

### Database

**Purpose:** Source of truth for all state

**Tables (Key):**
- `orders`, `order_items` - Sales and commerce
- `invoices`, `invoice_items` - Billing
- `products`, `product_batches` - Inventory
- `customers` - Customer records
- `payments`, `financial_transactions` - Money tracking
- `notification_queue` - Communication requests
- `execution_audit_log` - Immutable execution history

**Key Property:** No offerings, no services, no hybrid constructs.

---

### Notification Queue + Worker

**Purpose:** Single delivery path for all communications

**Flow:**
1. Services insert to `notification_queue`
2. Worker polls queue (cron every 1 minute)
3. Worker sends via appropriate channel
4. Worker updates status (sent/failed)

**What it replaces:**
- All `send-*` functions (deleted)
- Direct email/push invocations
- Synchronous delivery

**Key Property:** No notification bypasses this path.

**Evidence:** [process-notification-queue/index.ts](../supabase/functions/process-notification-queue/index.ts)

---

## Hard Boundaries

### Boundary 1: UI ↔ Reva

**Rule:** UI can query Reva, but Reva never triggers UI actions.

**Enforcement:** Reva returns proposals as data structures, UI decides how to render.

---

### Boundary 2: Reva ↔ Orchestrator

**Rule:** Reva builds ExecutionIntent, but only after user approval.

**Enforcement:** No direct Reva → Orchestrator path exists. Approval layer is mandatory.

---

### Boundary 3: Orchestrator ↔ Services

**Rule:** Orchestrator sequences services, but services own their writes.

**Enforcement:** Services throw on error. Orchestrator handles rollback.

---

### Boundary 4: Services ↔ Database

**Rule:** Services write via INSERT only. No UPDATE for mutations.

**Enforcement:** Idempotency via UNIQUE constraints, not UPDATE logic.

---

## Why Reva Is Read-Only

**Design Decision:** AI proposes, humans decide, system executes.

**Reasons:**
1. **Explainability** - User sees exactly what will happen
2. **Safety** - No autonomous execution surprises
3. **Compliance** - Audit trail shows user approval
4. **Trust** - Users remain in control

**Consequence:** Reva can never trigger mutations directly, even with "high confidence".

---

## Why Orchestrator Is the Only Mutation Authority

**Design Decision:** Single entry point for all state changes.

**Reasons:**
1. **Audit Trail** - Every mutation logged in one place
2. **Idempotency** - Centralized deduplication logic
3. **Transaction Safety** - One coordinator for all services
4. **Replay Capability** - Audit log can regenerate state

**Consequence:** No service, UI component, or edge function can bypass orchestrator.

---

## What This Architecture Prevents

❌ **Autonomous AI Execution**  
No LangChain tool can invoke orchestrator directly.

❌ **Silent Background Tasks**  
No scheduled reports, no planners, no automation.

❌ **Direct Notification Sending**  
All communications via notification queue.

❌ **Conditional Routing**  
Orchestrator doesn't branch on action_type logic.

❌ **Stateful Services**  
Services don't query, they only write.

---

## Architecture Validation

**Question:** How do I verify this architecture holds?

**Answer:** See [Post-Remediation Architecture Audit](../docs/POST_REMEDIATION_ARCHITECTURE_AUDIT.md)

**What to check:**
1. All diagrams have code references
2. All 10 invariants verified as HOLDING
3. Zero active references to deleted functions
4. Every mutation flows through orchestrator

---

**Next Steps:**
- [Commercial Flows](./03-commercial-flows.md) - See money movement in detail
- [Execution Model](./04-execution-model.md) - Understand orchestrator stages
- [Core Principles](./01-core-principles.md) - Review the constitution
