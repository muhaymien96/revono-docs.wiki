# Overview — What This System Is

**Audience:** Anyone new (including acquirers)  
**Last Updated:** December 29, 2025

---

## What Revono Is

Revono is a **product-only commerce platform** for small businesses.

It handles:
- Orders and sales
- Inventory with FIFO batch tracking
- Invoicing and payments
- Customer records
- Financial transactions
- Market events

It does **not** handle:
- Services or appointments
- Subscriptions
- Multi-currency
- Multi-warehouse
- Offerings or hybrid product/service constructs

---

## What Reva Is

Reva is an **AI assistant** that helps users interact with the system.

Reva **can**:
- Answer questions about data (sales, stock, customers)
- Propose actions for user approval
- Suggest navigation to relevant pages

Reva **cannot**:
- Execute mutations without approval
- Schedule automated tasks
- Make autonomous decisions
- Access deleted or forbidden capabilities

---

## What This System Explicitly Does Not Do

**No Autonomous Execution**
- All mutations require user approval
- No background automation
- No AI-triggered workflows

**No AI-Executed Reporting**
- Reports are UI-only, read-only queries
- No scheduled reports
- No AI-generated analytics beyond proposals

**No Direct Notification Sending**
- All communications via notification queue
- No direct email/SMS/push invocations
- Single delivery path enforced

**No Voice Features**
- Speech-to-text disabled
- Text-to-speech disabled
- Chat interface only

---

## High-Level Mental Model

```
User Request
    ↓
Reva Analyzes (read-only)
    ↓
Proposal Generated
    ↓
User Approves
    ↓
ExecutionIntent Created
    ↓
Orchestrator Validates & Executes
    ↓
Audit Log Written
    ↓
User Notified
```

**Key Property:** Every mutation flows through this path. No shortcuts exist.

---

## System Status (December 2025)

- **Production-Ready:** Yes
- **Architectural Invariants:** All holding
- **Deleted Functions:** 19 (all unreachable)
- **Active References to Deleted Functions:** 0
- **Due Diligence Status:** Defensible

---

## How to Navigate This Wiki

- [Core Principles](./01-core-principles.md) - The constitution
- [System Architecture](./02-system-architecture.md) - Big picture
- [Commercial Flows](./03-commercial-flows.md) - Money movements
- [Execution Model](./04-execution-model.md) - How mutations work
- [Notifications](./05-notifications.md) - Side effects
- [Reva](./06-reva.md) - AI containment
- [Reporting](./07-reporting.md) - Analytics boundaries
- [Capability Ledger](./08-capability-ledger.md) - What exists today
- [Deleted Functions Audit](./09-deleted-functions-audit.md) - Forensic proof
- [Non-Capabilities](./10-non-capabilities.md) - What we will not build

---

**Principle:** If it's not documented here, it either doesn't exist or shouldn't exist.