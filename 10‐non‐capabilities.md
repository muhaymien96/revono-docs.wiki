# Non-Capabilities — What We Will Not Build

**Audience:** Future you, future engineers  
**Purpose:** Prevent regressions disguised as "features"  
**Last Updated:** December 29, 2025

---

## Reading This Document

**This file is critical.**

It explicitly lists capabilities we will NOT build, along with:
- Why each is excluded
- What invariant it violates
- What to tell users who request it

**If someone suggests adding these capabilities, point them here.**

---

## Autonomous Planners

### What They Are

AI systems that:
- Schedule tasks automatically
- Trigger actions based on conditions
- Execute workflows without user approval
- Make decisions on user's behalf

### Examples of What We Will NOT Build

❌ **Automatic Stock Reordering**  
"AI automatically orders more inventory when stock is low"

❌ **Scheduled Marketing Campaigns**  
"AI sends promotional emails every Monday"

❌ **Autonomous Price Adjustments**  
"AI changes prices based on demand"

❌ **Auto-Generated Reports**  
"AI creates and emails daily revenue report"

---

### Why They're Excluded

**Invariant Violated:** No Autonomous Execution (Invariant #8)

**Reasons:**
1. **Accountability** - Who approved this action? Unclear.
2. **Explainability** - Why did this happen? AI decided.
3. **Safety** - Wrong customer charged? Too late to stop.
4. **Trust** - Users lose control over their business.

**User Expectation:** "I should approve every mutation."

---

### What to Tell Users

**User Request:** "Can you automatically reorder stock when it's low?"

**Response:**
> "Automatic reordering is not supported to maintain system integrity. Instead:
> - Set up low stock alerts (we notify you)
> - View inventory report to see what needs ordering
> - Create orders manually or via Reva (with approval)
> 
> This ensures you always know exactly what's happening in your business."

**Do NOT:**
- Suggest scheduling features
- Imply it's coming soon
- Propose workarounds

---

### Evidence

**Deleted Functions:**
- `reva-automation-planner` (Deleted December 29, 2025)
- `reva-lifecycle-planner` (Deleted December 29, 2025)
- `reva-inventory-planner` (Deleted December 29, 2025)
- `reva-customer-ops-graph` (Deleted December 29, 2025)
- `reva-insight-action-graph` (Deleted December 29, 2025)

**Enforcement:**
- [reva-intent-router.ts](../supabase/functions/_shared/reva-intent-router.ts) - getPlannerEndpoint() returns empty

---

## AI-Triggered Execution

### What It Is

Any flow where AI initiates a mutation without human in the loop.

### Examples of What We Will NOT Build

❌ **Reva Auto-Executes Actions**  
"High confidence threshold → skip approval"

❌ **AI Suggests & Executes**  
"AI creates sale and executes in one step"

❌ **Background AI Workers**  
"AI processes queue of tasks autonomously"

---

### Why It's Excluded

**Invariant Violated:** Proposal-Only Reva (Invariant #5)

**Reasons:**
1. **No Confidence Threshold** - Even 99% confidence can be wrong
2. **User Expectations** - Users expect to approve actions
3. **Audit Trail** - approved_by_user_id must be real user
4. **Architecture** - Reva → Proposal → Approval → Execute (no shortcuts)

---

### What to Tell Users

**User Request:** "Can Reva just create the sale without asking?"

**Response:**
> "All actions require your approval to ensure accuracy and maintain control. 
> Reva will propose the action with all details visible, then you approve with one click.
> 
> This takes 2 seconds and prevents costly mistakes."

---

### Evidence

**Architecture:**
- [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts) - propose_action() returns proposal only
- [reva-execute/index.ts](../supabase/functions/reva-execute/index.ts) - Validates action_type against allowlist
- [execution-orchestrator.ts](../supabase/functions/_shared/execution-orchestrator.ts) - Requires approved_by_user_id

---

## Scheduled Reports

### What They Are

Reports that:
- Generate automatically on schedule
- Email to users without trigger
- Run in background without user knowledge

### Examples of What We Will NOT Build

❌ **Daily Revenue Email**  
"Send revenue report every morning at 9 AM"

❌ **Weekly Inventory Summary**  
"Email stock levels every Monday"

❌ **Monthly Customer Report**  
"Generate and email customer insights monthly"

---

### Why They're Excluded

**Invariant Violated:** No Autonomous Execution (Invariant #8), UI-Only Reporting

**Reasons:**
1. **Unclear Responsibility** - Who requested this report?
2. **Maintenance Burden** - Scheduled tasks require monitoring
3. **User Confusion** - "Why am I getting this email?"
4. **Stale Data** - Scheduled report may be outdated when received
5. **UI-Only Principle** - Reports should be visible, not generated

---

### What to Tell Users

**User Request:** "Can you schedule a daily revenue report?"

**Response:**
> "Scheduled reports are not supported to maintain system integrity. Instead:
> - Visit the Reports page anytime to see live data (always current)
> - Export data as CSV for external analysis
> - Bookmark /reports for quick access
> - Set a calendar reminder if you want to check daily
> 
> This ensures you always see the most current data, not stale snapshots."

---

### Evidence

**Deleted Functions:**
- `reva-scheduled-reports` (Deleted December 29, 2025)
- `reva-reports` (Deleted December 29, 2025) - AI-executed reports
- `reva-reports-v2` (Deleted December 29, 2025)

**Enforcement:**
- [ScheduleReportModal.tsx](../src/components/ScheduleReportModal.tsx) line 90 - Throws explicit error
- [n8n-workflows/3-daily-digest.json](../n8n-workflows/3-daily-digest.json) - Deprecated

---

## AI-Executed Reports

### What They Are

Reports where:
- AI generates report based on natural language
- Report created without preview
- Data analysis happens server-side

### Examples of What We Will NOT Build

❌ **"Generate Revenue Report"**  
AI creates report, user downloads file

❌ **"Analyze Top Customers"**  
AI runs analysis, returns insights document

❌ **"Forecast Revenue"**  
AI generates prediction report

---

### Why They're Excluded

**Invariant Violated:** UI-Only Reporting

**Reasons:**
1. **No Preview Surface** - User doesn't see what report includes
2. **Unpredictable** - Same prompt → different reports
3. **Black Box** - User doesn't understand calculations
4. **Slow** - LLM invocation adds 1-3 seconds
5. **UI is Instant** - Direct queries render in <100ms

---

### What to Tell Users

**User Request:** "Can Reva generate a revenue report?"

**Response:**
> "Reva can help you navigate to the Reports page where you'll see live revenue data.
> This is better than a generated report because:
> - Data is always current (not a snapshot)
> - You can adjust time ranges and filters interactively
> - Charts update instantly as you explore
> - You understand exactly what you're seeing
> 
> Would you like to [View Reports Page]?"

---

### Evidence

**Deleted Functions:**
- `reva-reports` (Deleted December 29, 2025)
- `reva-reports-v2` (Deleted December 29, 2025)

**Replacement:**
- [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts) - generateReport() returns {type: 'proposal'}
- [Reports.tsx](../src/pages/Reports.tsx) - UI-only queries

---

## SQL Query Execution

### What It Is

Allowing AI or users to:
- Write arbitrary SQL queries
- Execute SELECT statements via AI
- Perform data analysis via SQL

### Examples of What We Will NOT Build

❌ **"Run SELECT * FROM orders"**  
User provides SQL, system executes

❌ **AI-Generated Queries**  
"Find all customers who bought more than R1000" → AI writes SQL

❌ **SQL Console**  
Text box for entering raw SQL

---

### Why It's Excluded

**Reasons:**
1. **Security Risk** - SQL injection, even with parameterization
2. **Unpredictable** - AI-generated SQL may be wrong
3. **Performance** - Unoptimized queries can lock database
4. **User Confusion** - Most users don't know SQL
5. **UI Covers Use Cases** - Reports page provides same insights

---

### What to Tell Users

**User Request:** "Can I run a SQL query to find orders over R1000?"

**Response:**
> "SQL queries are not supported for security and performance reasons. Instead:
> - Use the Reports page to filter orders by amount
> - Ask Reva 'Show me orders over R1000' (uses safe queries)
> - Export data as CSV for analysis in Excel/Sheets
> 
> This gives you the same insights without SQL knowledge required."

---

### Evidence

**Deleted Function:**
- `reva-sql` (Deleted December 29, 2025)

**Enforcement:**
- [langchain-reva-tools.ts](../supabase/functions/_shared/langchain-reva-tools.ts) - sqlAnalysis() throws error

---

## Voice Features (For Now)

### What They Are

Speech-to-text (STT) and text-to-speech (TTS) for Reva interaction.

### Why They're Excluded (Temporarily)

**Reasons:**
1. **Deleted Functions** - reva-stt, reva-tts deleted December 29, 2025
2. **Cost** - Voice APIs are expensive per-call
3. **Accuracy** - Speech recognition errors in commerce context
4. **Complexity** - Additional infrastructure to maintain

**Note:** This is NOT a permanent architectural exclusion. Could be re-implemented with client-side Web Speech API.

---

### What to Tell Users

**User Request:** "Can I talk to Reva?"

**Response:**
> "Voice features are currently unavailable. You can interact with Reva via text chat.
> We've disabled voice to focus on core commerce functionality first."

---

### Evidence

**Deleted Functions:**
- `reva-stt` (Deleted December 29, 2025)
- `reva-tts` (Deleted December 29, 2025)

**Enforcement:**
- [RevaAssistant.tsx](../src/components/ai/RevaAssistant.tsx) - STT returns early with toast, TTS no-op

---

## Offering/Service Models

### What They Are

Business models beyond product-only:
- Services (appointments, consulting)
- Subscriptions (recurring payments)
- Hybrid product+service offerings

### Examples of What We Will NOT Build

❌ **Service Booking**  
"Book haircut appointment"

❌ **Subscription Management**  
"Subscribe to monthly delivery"

❌ **Hybrid Offerings**  
"Product + installation service"

---

### Why They're Excluded

**Invariant Violated:** Product-Only Model (Invariant #1)

**Reasons:**
1. **Complexity** - Services require scheduling, availability, staff
2. **Different Pricing** - Hourly rates vs unit prices
3. **Fulfillment** - Physical delivery vs service delivery
4. **Inventory** - Services don't have stock
5. **Architecture** - Entire system designed for products

**This is a foundational constraint, not a temporary limitation.**

---

### What to Tell Users

**User Request:** "Can I sell haircut appointments?"

**Response:**
> "Revono is designed for product-based businesses only.
> We don't support service bookings, appointments, or subscriptions.
> 
> If you sell both products and services, you can use Revono for the product side."

---

### Evidence

**Architecture:**
- All execution services reference `products` table only
- No `offerings` or `services` tables in schema
- [order-service.ts](../supabase/functions/_shared/execution-services/order-service.ts) - product_id required

---

## Direct Notification Sending

### What It Is

Any code that sends email/push/SMS without going through notification_queue.

### Examples of What We Will NOT Build

❌ **Direct Resend API Calls**  
`await resend.emails.send(...)` from services

❌ **Edge Function → Email**  
Webhook handler sends email inline

❌ **Background Job → Push**  
Cron sends push notification directly

---

### Why It's Excluded

**Invariant Violated:** Single Delivery Path (Invariant #4)

**Reasons:**
1. **Race Conditions** - Multiple delivery paths = ordering issues
2. **No Retry** - Direct send fails → lost forever
3. **No Audit** - No record of what was sent
4. **Crash-Unsafe** - Failure leaves system in bad state

---

### What to Tell Developers

**Developer:** "Can I just call Resend API directly? Faster."

**Response:**
> "No. All notifications must go through notification_queue.
> 
> Why:
> - Queue provides retry on failure
> - Queue provides audit trail
> - Queue enforces single delivery path
> - Worker handles all external API calls
> 
> Pattern:
> ```typescript
> await supabase.from('notification_queue').insert({
>   tenant_id, channel, recipient, type, content, status: 'pending'
> });
> ```
> 
> Worker will pick it up within 1 minute."

---

### Evidence

**Deleted Functions:**
- `send-notification` (Deleted December 29, 2025)
- `send-push-notification` (Deleted December 29, 2025)
- `send-quote` (Deleted December 29, 2025)
- `send-payment-link` (Deleted December 29, 2025)

**Enforcement:**
- All send-* functions deleted
- Worker polls notification_queue
- [process-notification-queue/index.ts](../supabase/functions/process-notification-queue/index.ts)

---

## "Helpful" Shortcuts

### What They Are

Well-intentioned code changes that bypass architecture for convenience.

### Examples of What We Will NOT Allow

❌ **Skip Approval for "Obvious" Actions**  
"This sale is clearly correct, just execute it"

❌ **Direct Database Writes from UI**  
"Just one INSERT, won't hurt"

❌ **Conditional Logic in Orchestrator**  
"If action_type === 'create_sale', do special thing"

❌ **Service Branching**  
"If customer is VIP, send extra email"

---

### Why They're Excluded

**Reason:** Every shortcut erodes architectural guarantees.

**Consequences:**
- Audit trail incomplete
- Idempotency breaks
- Transaction safety compromised
- "One-off" becomes pattern

---

### What to Tell Developers

**Developer:** "Can I just add this one special case?"

**Response:**
> "No. Even 'obvious' shortcuts violate invariants.
> 
> If you need different behavior:
> 1. Define new action_type
> 2. Create ExecutionIntent structure
> 3. Add execution service (dumb writes only)
> 4. Update allowlist
> 5. Test idempotency
> 
> This takes 30 minutes and preserves system integrity."

---

## How to Use This Document

### When Someone Suggests a Feature

**Step 1:** Check if it's listed above

**Step 2:** If listed:
- Explain why it's excluded
- Reference the invariant violated
- Provide alternative solution

**Step 3:** If NOT listed but violates invariants:
- Add to this document
- Explain exclusion reasoning
- Update for future reference

---

### When to Override These Exclusions

**Never.**

**If business requirements change fundamentally:**
- Revisit architectural invariants
- Document why invariant must change
- Redesign affected systems
- Update all documentation

**Do NOT:**
- Make "temporary" exceptions
- Add workarounds
- Promise it's "just for this one case"

---

## Summary

**These exclusions are not negotiable:**
- ❌ Autonomous planners
- ❌ AI-triggered execution
- ❌ Scheduled reports
- ❌ AI-executed reports
- ❌ SQL query execution
- ❌ Offering/service models
- ❌ Direct notification sending
- ❌ "Helpful" shortcuts

**For each:**
- Know why it's excluded
- Know what invariant it violates
- Know what to tell users/developers

**When in doubt:** Prefer omission over violation.

---

**Related:**
- [Core Principles](./01-core-principles.md) - The 10 invariants
- [System Architecture](./02-system-architecture.md) - How guarantees are enforced
- [Reva](./06-reva.md) - Why AI has no authority
- [Reporting](./07-reporting.md) - Why reports are UI-only

**Remember:** Every "no" protects the system's integrity.
