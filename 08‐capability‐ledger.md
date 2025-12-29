# Capability Ledger — What Exists Today

**Audience:** Acquirers, product reviewers  
**Purpose:** Complete inventory of system capabilities (no speculation)  
**Last Updated:** December 29, 2025

---

## Reading This Document

**Format:** Each capability listed with:
- What it does
- How it's implemented
- Through which layer (UI, Reva, Edge Function)
- What guarantees it provides

**NOT included:**
- Future features
- "Could be" functionality
- Planned enhancements
- Deprecated capabilities

**If it's not listed here, it doesn't exist.**

---

## Commerce Capabilities

### Create Sale

**What:** Create order + optional payment link

**Implementation:**
- Edge Function: `create-sale-with-payment-link`
- Execution Service: `order-service`, `inventory-service`, `notification-service`
- Database Tables: `orders`, `order_items`, `stock_movements`, `notification_queue`

**Layer:** UI → reva-execute (optional) → edge function → services

**Guarantees:**
- Atomic order + stock deduction
- FIFO batch allocation
- Payment link via Yoco API
- Email notification queued
- Audit trail in execution_audit_log

**Evidence:** [create-sale-with-payment-link/index.ts](../supabase/functions/create-sale-with-payment-link/index.ts)

---

### Create Quote

**What:** Create customer quote (no order yet)

**Implementation:**
- Edge Function: `reva-execute` with action_type: 'create_quote'
- Execution Service: `order-service` (status='quote')
- Database Tables: `orders`, `order_items`

**Layer:** UI → reva-execute → orchestrator → order-service

**Guarantees:**
- Quote created as order with status='quote'
- No stock deduction yet
- Quote can be converted to order later

---

### Create Invoice

**What:** Generate invoice from order

**Implementation:**
- Execution Service: `invoice-service`
- Database Tables: `invoices`, `invoice_items`

**Layer:** UI → reva-execute → orchestrator → invoice-service

**Guarantees:**
- Linked to order_id
- PDF metadata generated
- Email notification queued

**Evidence:** [invoice-service.ts](../supabase/functions/_shared/execution-services/invoice-service.ts)

---

### Process Payment

**What:** Record payment against order/invoice

**Implementation:**
- Webhook Handlers: `yoco-webhook`, `stripe-webhook`
- Database Tables: `payments`, `financial_transactions`

**Layer:** External webhook → edge function → database write

**Guarantees:**
- Payment linked to order
- Financial transaction recorded
- Customer notified

---

### Process Refund

**What:** Refund order + return stock

**Implementation:**
- Execution Services: `accounting-service`, `inventory-service`
- Database Tables: `financial_transactions`, `stock_movements`

**Layer:** UI → reva-execute → orchestrator → services

**Guarantees:**
- Negative financial transaction
- Positive stock movement (return)
- Audit trail

---

## Inventory Capabilities

### Add Stock Batch

**What:** Create new product batch with quantity, cost, expiry

**Implementation:**
- Edge Function: `reva-execute` with action_type: 'add_batch'
- Database Table: `product_batches`

**Layer:** UI → reva-execute → database write

**Guarantees:**
- FIFO ordering (by expiry then created_at)
- Batch linked to product_id
- Cost per unit tracked

---

### Adjust Inventory

**What:** Manual stock adjustment (gain/loss)

**Implementation:**
- Execution Service: `inventory-service`
- Database Table: `stock_movements`

**Layer:** UI → reva-execute → orchestrator → inventory-service

**Guarantees:**
- Movement recorded with type
- Audit trail
- Stock balance updated

**Evidence:** [inventory-service.ts](../supabase/functions/_shared/execution-services/inventory-service.ts)

---

### View Stock Levels

**What:** See current stock by product and batch

**Implementation:**
- Direct database query from UI
- Tables: `product_batches`, `stock_movements`

**Layer:** UI → Supabase client → read query

**Guarantees:**
- Real-time data
- Read-only
- No mutations

---

## Customer Management

### Create Customer

**What:** Add new customer record

**Implementation:**
- Edge Function: `reva-execute` with action_type: 'create_customer'
- Database Table: `customers`

**Layer:** UI → reva-execute → database write

**Guarantees:**
- UNIQUE(email, tenant_id)
- Tenant isolation via RLS

---

### View Customers

**What:** List all customers with orders/revenue

**Implementation:**
- Direct database query from UI
- Tables: `customers` JOIN `orders`

**Layer:** UI → Supabase client → read query

**Guarantees:**
- Read-only
- Tenant-isolated

---

## Product Management

### Create Product

**What:** Add new product to catalog

**Implementation:**
- Edge Function: `reva-execute` with action_type: 'create_product'
- Database Table: `products`

**Layer:** UI → reva-execute → database write

**Guarantees:**
- Product-only (no offerings, services)
- Linked to categories
- Unit price tracked

---

### View Products

**What:** List all products with stock levels

**Implementation:**
- Direct database query from UI
- Tables: `products` JOIN `product_batches`

**Layer:** UI → Supabase client → read query

**Guarantees:**
- Real-time stock counts
- FIFO batch visibility

---

## Reporting Capabilities

### Revenue Reports

**What:** View revenue by period, product, customer

**Implementation:**
- UI Component: Reports.tsx
- Hook: useReportsData
- Tables: `financial_transactions`, `orders`, `order_items`

**Layer:** UI → direct database reads

**Guarantees:**
- Read-only
- User-triggered
- No AI execution

**Evidence:** [Reports.tsx](../src/pages/Reports.tsx)

---

### Inventory Reports

**What:** View stock levels, movements, low stock alerts

**Implementation:**
- UI Component: Reports.tsx
- Tables: `product_batches`, `stock_movements`

**Layer:** UI → direct database reads

**Guarantees:**
- Real-time data
- FIFO batch visibility

---

### Customer Reports

**What:** View customer purchase history, lifetime value

**Implementation:**
- UI Component: Reports.tsx
- Tables: `customers`, `orders`, `financial_transactions`

**Layer:** UI → direct database reads

**Guarantees:**
- Read-only
- Aggregated data

---

## Reva Capabilities

### Answer Data Questions

**What:** Natural language queries about business data

**Tool:** `query_business_data`

**Examples:**
- "What are my top selling products?"
- "Show me today's revenue"
- "Who are my customers?"

**Implementation:**
- LangChain tool in langchain-reva-tools.ts
- Direct database reads

**Layer:** UI → Reva → database query → formatted response

**Guarantees:**
- Read-only
- No mutations
- Tenant-isolated

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts)

---

### Propose Actions

**What:** Build ExecutionIntent for user approval

**Tool:** `propose_action`

**Examples:**
- "Create sale for John Doe"
- "Add stock batch"
- "Send payment link"

**Implementation:**
- LangChain tool builds intent
- Returns proposal for approval
- On approval: reva-execute → orchestrator

**Layer:** UI → Reva → proposal → user approval → reva-execute

**Guarantees:**
- No execution without approval
- Impact summary shown
- Audit trail on execution

---

### Suggest Navigation

**Tool:** `navigate_to_page`

**Examples:**
- "View reports"
- "Go to inventory"

**Implementation:**
- Returns route string
- UI handles navigation

**Layer:** UI → Reva → navigation hint

---

## Notification Capabilities

### Email Notifications

**What:** Send emails via Resend API

**Triggers:**
- Order confirmation
- Payment link
- Invoice delivery
- Quote delivery

**Implementation:**
- Queue: `notification_queue`
- Worker: `process-notification-queue`
- Provider: Resend

**Layer:** Services → queue insert → worker → Resend API

**Guarantees:**
- Single delivery path
- Retry on failure (manual)
- Status tracking
- Crash-safe

**Evidence:** [process-notification-queue/index.ts](../supabase/functions/process-notification-queue/index.ts)

---

### Push Notifications

**Status:** Placeholder (not yet implemented)

**Future Implementation:**
- Would use same queue architecture
- Would route to Firebase Cloud Messaging

---

### WhatsApp Messages

**What:** Send payment links via Twilio WhatsApp

**Implementation:**
- Twilio API called from create-sale-with-payment-link
- Also queued via notification_queue for audit

**Layer:** Edge function → Twilio API

**Guarantees:**
- Only for payment links (no marketing)
- Requires phone number

**Evidence:** [create-sale-with-payment-link/index.ts](../supabase/functions/create-sale-with-payment-link/index.ts) lines 450-550

---

## Authentication & Authorization

### User Authentication

**Provider:** Supabase Auth

**Methods:**
- Email/password
- Magic link

**Layer:** Supabase Auth → JWT token → RLS policies

---

### Tenant Isolation

**Implementation:**
- RLS policies on all tables
- tenant_id required on all mutations
- JWT token includes tenant_id

**Guarantees:**
- No cross-tenant data access
- Enforced at database level

---

### Role-Based Access

**Roles:**
- Owner (full access)
- Manager (sales + inventory)
- Staff (sales only)

**Implementation:**
- user_roles table
- Checked in edge functions
- UI features gated by role

---

## Payment Integration

### Yoco Checkout

**What:** South African payment processor

**Capabilities:**
- Create checkout link
- Webhook for payment completion
- Refund processing

**Implementation:**
- Yoco API v1
- Webhook handler: `yoco-webhook`

**Layer:** Edge function → Yoco API → webhook callback

---

### Stripe Payments

**Status:** Configured but not actively used

**Capabilities:**
- Payment intent creation
- Webhook handling

**Implementation:**
- Stripe SDK
- Webhook handler: `stripe-webhook`

---

## Market Events

### Create Event

**What:** Track market events (holidays, sales days)

**Implementation:**
- Edge Function: `reva-execute` with action_type: 'create_event'
- Database Table: `market_events`

**Layer:** UI → reva-execute → database write

**Guarantees:**
- Linked to tenant
- Date range tracked

---

### View Events Calendar

**What:** Calendar view of market events

**Implementation:**
- UI Component: EventCalendar.tsx
- Table: `market_events`

**Layer:** UI → direct database reads

---

## Financial Tracking

### Financial Transactions

**What:** Record all money movements

**Types:**
- Sale (positive)
- Refund (negative)
- Expense (negative)

**Implementation:**
- Table: `financial_transactions`
- Written by accounting-service

**Layer:** Orchestrator → accounting-service → database

**Guarantees:**
- Linked to orders/expenses
- Revenue/cost/profit calculated

---

## What Is NOT Included

**This ledger does NOT include:**
- ❌ Future features ("will have")
- ❌ Deprecated capabilities (deleted functions)
- ❌ Planned enhancements
- ❌ "Could be" functionality

**If it's not listed above, it doesn't exist in production.**

---

## How to Verify These Capabilities

**For each capability:**
1. Check implementation file reference
2. Verify database table exists
3. Test in UI or via API
4. Check audit logs for execution

**Question:** "Does the system support X?"

**Answer:** 
- ✅ If listed above: Yes
- ❌ If not listed: No

---

**Next:**
- [Deleted Functions Audit](./09-deleted-functions-audit.md) - What was removed
- [Non-Capabilities](./10-non-capabilities.md) - What we will not build
