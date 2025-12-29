# Reporting — What Reporting Is (and Isn't)

**Audience:** Users, acquirers  
**Purpose:** Define reporting boundaries, prevent AI-executed analytics  
**Last Updated:** December 29, 2025

---

## Reporting Flow (Post-Removal, UI-Only)

**Architecture:** All reports are UI-only, read-only database queries. No AI execution.

```mermaid
graph TD
    A[User Wants Report] --> B{How Requested?}
    
    B -->|Via UI Directly| UI1[Navigate to /reports]
    B -->|Via Reva Chat| REVA1[Ask Reva: generate report]
    
    REVA1 --> REVA2[langchain-reva-tools.ts::generateReport]
    REVA2 --> REVA3[Return Proposal type=proposal]
    REVA3 --> REVA4[Reva Shows: View Reports Page, Export Data]
    REVA4 --> UI1
    
    UI1 --> UI2[Reports.tsx Loads]
    UI2 --> UI3[useReportsData Hook]
    UI3 --> DB1[(Direct DB Queries)]
    DB1 --> UI4[Render Charts/Tables]
    
    A --> C{Scheduled Report?}
    C -->|Yes| SCHED1[ScheduleReportModal Opens]
    SCHED1 --> SCHED2[Throw Error: Feature Removed]
    SCHED2 --> E1[Show Error Message]
    
    A --> F{Forecast Request?}
    F -->|Via Reva| FORE1[langchain-reva-tools.ts::generateForecast]
    FORE1 --> FORE2[Return Proposal: Redirect to /reports?section=forecasts]
    FORE2 --> FORE3[Forecasts.tsx Loads]
    FORE3 --> FORE4[Query Disabled enabled=false]
    FORE4 --> E2[Show: Feature Temporarily Unavailable]
    
    A --> G{n8n Workflow?}
    G -->|Daily Digest| N8N1[n8n-workflows/3-daily-digest.json]
    N8N1 --> N8N2[DEPRECATED Notice in Endpoints]
    N8N2 --> E3[No Execution]
    
    style REVA2 fill:#fff3cd
    style FORE1 fill:#fff3cd
    style SCHED2 fill:#f8d7da
    style FORE4 fill:#f8d7da
    style N8N2 fill:#f8d7da
    style UI3 fill:#d4edda
    style DB1 fill:#d4edda
```

**Note:** All reva-reports* functions DELETED. Reports are UI-only, read-only queries. No AI-executed reports, no scheduled reports.

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts), [Forecasts.tsx](../src/pages/Forecasts.tsx) line 83

---

## Reporting Is UI-Only

### What This Means

**Reports are:**
- ✅ Direct database queries from React components
- ✅ Rendered in browser (charts, tables)
- ✅ Read-only (SELECT statements only)
- ✅ User-triggered (navigate to /reports)

**Reports are NOT:**
- ❌ AI-generated
- ❌ Scheduled or automated
- ❌ PDF files created on server
- ❌ Emailed automatically

---

### How Reports Work

**File:** [Reports.tsx](../src/pages/Reports.tsx)

**Flow:**
1. User navigates to /reports page
2. Component loads useReportsData hook
3. Hook runs Supabase queries:
   ```typescript
   const { data: revenue } = await supabase
     .from('financial_transactions')
     .select('amount, transaction_at')
     .eq('tenant_id', tenantId)
     .gte('transaction_at', startDate)
     .lte('transaction_at', endDate);
   ```
4. Data returned to component
5. Component renders charts/tables

**Key Property:** No edge function involved. Direct database read.

**Evidence:** [Reports.tsx](../src/pages/Reports.tsx), [useReportsData.ts](../src/hooks/useReportsData.ts)

---

## No AI-Executed Reports

### Deleted Functions

**DELETED:**
- `reva-reports` - Deleted December 29, 2025
- `reva-reports-v2` - Deleted December 29, 2025

**Why deleted:**
1. **Violates UI-only principle** - Reports should be visible, not generated
2. **No preview surface** - AI-executed reports had no approval step
3. **Unpredictable** - AI could generate different reports for same request
4. **Unnecessary** - UI can render reports instantly

**Evidence:** [DELETED_FUNCTIONS_AUDIT.md](../docs/DELETED_FUNCTIONS_AUDIT.md) rows 10-11

---

### Replacement Behavior

**When user asks Reva to "generate report":**

```typescript
// langchain-reva-tools.ts::generateReport()
export async function generateReport(params: any): Promise<ToolResult> {
  return {
    success: true,
    type: "proposal",
    data: {
      actions: ["view_reports", "export_data"],
      route: "/reports",
      message: "I can help you view reports. Would you like to:"
    }
  };
}
```

**User Experience:**
1. User: "Generate revenue report"
2. Reva: "I can help you view reports. Would you like to: [View Reports Page] [Export Data]"
3. User clicks "View Reports Page"
4. Navigates to /reports
5. Sees live data rendered in UI

**Key Property:** Reva returns proposal, not report. User navigates manually.

**Evidence:** [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts)

---

## No Scheduled Reports

### Why Scheduling Is Removed

**Design Decision:** All automation requires explicit user trigger.

**Reasons:**
1. **Violates no-autonomy principle**
2. **Unclear responsibility** - Who approved this scheduled report?
3. **Maintenance burden** - Scheduled tasks require monitoring
4. **User confusion** - "Why did I get this email?"

---

### Deleted Function

**DELETED:** `reva-scheduled-reports` - Deleted December 29, 2025

**Evidence:** [DELETED_FUNCTIONS_AUDIT.md](../docs/DELETED_FUNCTIONS_AUDIT.md) row 19

---

### UI Enforcement

**File:** [ScheduleReportModal.tsx](../src/components/ScheduleReportModal.tsx) line 90

**Code:**
```typescript
// Throw explicit error when user tries to schedule
throw new Error(
  'Scheduled reports are no longer supported. This feature was removed to maintain system integrity. Please view reports manually from the Reports page.'
);
```

**User Experience:**
1. User clicks "Schedule Report" button
2. Modal opens
3. Error shown: "Scheduled reports are no longer supported..."
4. User understands: Must view reports manually

**Key Property:** Feature is explicitly blocked, not quietly disabled.

---

## No Forecasts (For Now)

### Deleted Function

**DELETED:** `reva-forecast` - Deleted December 29, 2025

**Why deleted:**
- Forecasting logic was unreliable
- No validation of forecast accuracy
- Could mislead users with bad predictions

---

### Current State

**File:** [Forecasts.tsx](../src/pages/Forecasts.tsx) line 83

**Code:**
```typescript
const { data, isLoading } = useQuery({
  queryKey: ['forecasts', tenant_id],
  queryFn: fetchForecasts,
  enabled: false,  // Disabled - forecast function deleted
});

// Show deprecation message
if (!enabled) {
  return <div>Forecasting feature temporarily unavailable...</div>;
}
```

**User Experience:**
1. User navigates to /reports?section=forecasts
2. Page loads but shows message: "Forecasting feature temporarily unavailable"
3. Query never executes

**Evidence:** [Forecasts.tsx](../src/pages/Forecasts.tsx) line 83

---

### Reva Behavior

**When user asks for forecast:**

```typescript
// langchain-reva-tools.ts::generateForecast()
export async function generateForecast(params: any): Promise<ToolResult> {
  return {
    success: true,
    type: "proposal",
    data: {
      route: "/reports?section=forecasts",
      message: "Forecasting is currently unavailable. I can show you historical data instead."
    }
  };
}
```

**Key Property:** Reva redirects to (disabled) forecasts page, doesn't execute forecast.

---

## Deprecated n8n Workflows

### Daily Digest Workflow

**File:** [n8n-workflows/3-daily-digest.json](../n8n-workflows/3-daily-digest.json)

**Status:** DEPRECATED

**Original Purpose:**
- Scheduled daily email with sales summary
- Revenue, orders, top products

**Why deprecated:**
- Relied on `reva-reports` function (deleted)
- Violated no-autonomous-execution principle
- Users didn't find daily emails useful

**Current State:**
- Workflow file preserved for reference
- Endpoints marked as DEPRECATED
- Not actively running

**Evidence:** [3-daily-digest.json](../n8n-workflows/3-daily-digest.json)

---

## What Reporting Is (Summary)

**Reporting is:**
- ✅ UI components querying database
- ✅ Read-only SELECT statements
- ✅ User-triggered navigation
- ✅ Live data rendered in browser

**Reporting is NOT:**
- ❌ AI-generated analytics
- ❌ Scheduled emails
- ❌ PDF generation on server
- ❌ Forecast predictions (for now)

---

## Why This Is Intentional

### Reason 1: Visibility

**UI-only reports are visible.**

User sees:
- What data is included
- How it's calculated
- Time range applied
- Filters in effect

**AI-executed reports are black boxes.**

User doesn't see:
- What query was run
- What data was included
- How calculations work

---

### Reason 2: Control

**UI-only reports are user-controlled.**

User decides:
- When to view report
- What time range to query
- Which filters to apply

**Scheduled reports are autonomous.**

System decides:
- When to generate
- What data to include
- Who to send to

---

### Reason 3: Predictability

**UI-only reports are deterministic.**

Same inputs → Same outputs

**AI-generated reports are unpredictable.**

Same prompt → Different reports (LLM variation)

---

### Reason 4: Performance

**UI-only reports are instant.**

- Query runs in <100ms
- Charts render immediately
- No wait time

**AI-executed reports are slow.**

- LLM invocation: 1-3 seconds
- Query execution: varies
- Email delivery: async

---

## How to Add a New Report

**Step 1:** Create database query in useReportsData hook

```typescript
// src/hooks/useReportsData.ts
export function useRevenueByProduct(tenantId: string) {
  return useQuery({
    queryKey: ['revenue-by-product', tenantId],
    queryFn: async () => {
      const { data } = await supabase
        .from('order_items')
        .select('product_id, product_name, quantity, unit_price')
        .eq('tenant_id', tenantId);
      return data;
    }
  });
}
```

**Step 2:** Create UI component

```typescript
// src/components/reports/RevenueByProduct.tsx
export function RevenueByProduct() {
  const { data } = useRevenueByProduct(tenantId);
  
  return (
    <BarChart data={data} xKey="product_name" yKey="revenue" />
  );
}
```

**Step 3:** Add to Reports page

```typescript
// src/pages/Reports.tsx
<Tab label="Revenue by Product">
  <RevenueByProduct />
</Tab>
```

**That's it. No edge function needed.**

---

## What to Tell Users Who Want Scheduled Reports

**User Request:** "Can you schedule a daily revenue report?"

**Response:**
> "Scheduled reports are not supported to maintain system integrity. Instead:
> - Visit the Reports page anytime to see live data
> - Export data as CSV for external analysis
> - Bookmark /reports for quick access
> 
> This ensures you always see the most current data."

**Do NOT:**
- Promise to add scheduling later
- Suggest workarounds (email integrations, etc.)
- Imply it's a "missing feature"

**This is intentional by design.**

---

**Next:**
- [Capability Ledger](./08-capability-ledger.md) - What exists today
- [Non-Capabilities](./10-non-capabilities.md) - What we will not build
