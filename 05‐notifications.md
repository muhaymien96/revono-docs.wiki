# Notifications — All Side Effects Live Here

**Audience:** Engineers, ops  
**Purpose:** Prove that all communications flow through notification_queue  
**Last Updated:** December 29, 2025

---

## Notification Delivery Architecture

**Single Path Guarantee:** All emails, push notifications, SMS, and webhooks flow through this architecture. No exceptions.

```mermaid
flowchart TB
    ANY[📣 Any App / Service]:::service
    INSERT[📝 Insert Notification Record]:::service

    ANY --> INSERT
    INSERT --> NQ[(notification_queue)]:::db

    CRON[⏱️ Scheduled Worker]:::orchestrator
    CRON --> WORKER[⚙️ process-notification-queue]:::orchestrator

    WORKER --> FETCH[📥 Fetch Pending Notifications]:::execute
    FETCH -->|None| END[😴 No Work]:::neutral
    FETCH --> PROC[🔄 Process Notification]:::execute

    PROC --> CH{📡 Channel}:::neutral
    CH -->|Email| EMAIL[✉️ Email Provider]:::service
    CH -->|Push| PUSH[📲 Push Provider]:::service
    CH -->|Webhook| WEB[🌐 Webhook Call]:::service

    EMAIL --> RES{✅ Success?}:::neutral
    PUSH --> RES
    WEB --> RES

    RES -->|Yes| OK[✔️ Mark Sent]:::success
    RES -->|No| FAIL[⚠️ Mark Failed]:::error

    OK --> NQ
    FAIL --> NQ

    %% Styles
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

**Note:** All send-* functions DELETED. Single delivery path enforced. Dumb worker, no business logic.

**Evidence:** [process-notification-queue/index.ts](../supabase/functions/process-notification-queue/index.ts) lines 1-206

---

## Why send-* Functions Are Forbidden

**DELETED Functions:**
- `send-notification` - Deleted December 29, 2025
- `send-push-notification` - Deleted December 29, 2025
- `send-quote` - Deleted December 29, 2025
- `send-payment-link` - Deleted December 29, 2025

**Why they were removed:**
1. **Race Conditions** - Direct sending bypassed queue, no ordering guarantees
2. **No Retry Logic** - Failed sends were lost
3. **No Audit Trail** - No record of what was sent when
4. **Multiple Paths** - Different services used different methods
5. **Violates Single Responsibility** - Services shouldn't know about delivery

**Replacement:** All notification requests now go to `notification_queue` table. Worker polls and delivers.

**Evidence:** [DELETED_FUNCTIONS_REMEDIATION_COMPLETE.md](../docs/DELETED_FUNCTIONS_REMEDIATION_COMPLETE.md) Phase 1

---

## notification_queue Schema

**Table:** `notification_queue`

**Columns:**
```sql
CREATE TABLE notification_queue (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  intent_id UUID,  -- Links to execution_audit_log
  
  -- Delivery details
  channel TEXT NOT NULL,  -- 'email', 'push', 'sms', 'webhook', 'whatsapp'
  recipient TEXT NOT NULL,  -- Email, phone, device token, or webhook URL
  
  -- Content
  type TEXT NOT NULL,  -- 'order_confirmation', 'payment_link', 'invoice', etc.
  subject TEXT,
  content TEXT,
  payload JSONB,  -- Additional data for templating
  
  -- Metadata
  priority TEXT DEFAULT 'normal',  -- 'high', 'normal', 'low'
  scheduled_for TIMESTAMPTZ DEFAULT NOW(),
  
  -- Status tracking
  status TEXT NOT NULL DEFAULT 'pending',  -- 'pending', 'sent', 'failed'
  sent_at TIMESTAMPTZ,
  error TEXT,
  retry_count INTEGER DEFAULT 0,
  
  -- Audit
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_notification_queue_status ON notification_queue(status, scheduled_for);
CREATE INDEX idx_notification_queue_tenant ON notification_queue(tenant_id);
CREATE INDEX idx_notification_queue_intent ON notification_queue(intent_id);

-- Constraints
-- UNIQUE(intent_id, channel, recipient) prevents duplicate notifications
ALTER TABLE notification_queue 
ADD CONSTRAINT unique_intent_channel_recipient 
UNIQUE (intent_id, channel, recipient);
```

**Key Properties:**
1. **Idempotent** - UNIQUE constraint prevents duplicate inserts
2. **Auditable** - Tracks status, sent_at, error
3. **Retryable** - status='failed' stays in queue
4. **Prioritizable** - priority field for urgent notifications

---

## Worker Responsibilities

**File:** [process-notification-queue/index.ts](../supabase/functions/process-notification-queue/index.ts)

**Trigger:** Cron every 1 minute

**Job:**
1. Fetch pending notifications (limit 100)
2. Process each independently
3. Route by channel
4. Send via appropriate provider
5. Update status (sent/failed)
6. Return summary

**Architectural Role (from code comments):**
```typescript
/**
 * NOTIFICATION QUEUE WORKER
 * 
 * Constitutional Role: Dumb delivery worker (no business logic).
 * 
 * This worker polls notification_queue for pending items and sends them.
 * It doesn't decide WHAT to send or WHEN — it just delivers what's queued.
 * 
 * PROPERTIES (Proven):
 * 1. Crash-safe: Each notification processed independently
 * 2. Retry-safe: Failed notifications stay in queue
 * 3. Idempotent: Status updates prevent duplicate delivery
 * 4. Dumb: No business logic, just routing + sending
 * 
 * Target Size: ~200 lines (enforced via review)
 */
```

**Evidence:** Lines 1-27

---

## Channel Routing

### Email (via Resend)

**Function:** `sendEmailNotification()`

**Process:**
1. Fetch tenant branding (logo, sender email, colors)
2. Render email template with payload data
3. Wrap in branded HTML template
4. Send via Resend API
5. Return success/error

**Provider:** Resend  
**Environment Variable:** `RESEND_API_KEY`

**Evidence:** Lines 150-180

---

### Push Notifications

**Function:** `sendPushNotification()`

**Status:** Placeholder (not yet implemented)

**Will eventually:**
1. Validate device token
2. Send via Firebase Cloud Messaging or similar
3. Update notification status

**Evidence:** Lines 185-195

---

### Webhooks

**Function:** `sendWebhookNotification()`

**Process:**
1. Parse recipient as URL
2. POST payload to URL
3. Check response status
4. Update notification status

**Use Case:** Integration with external systems (Zapier, n8n, custom services)

**Evidence:** Lines 200-206

---

## Retry + Failure Semantics

### On Success:

**Update:**
```sql
UPDATE notification_queue
SET status = 'sent', sent_at = NOW()
WHERE id = $1
```

**Result:** Notification marked as delivered, removed from pending queue.

---

### On Failure:

**Update:**
```sql
UPDATE notification_queue
SET status = 'failed', error = $2
WHERE id = $1
```

**Result:** Notification remains in queue with error message.

**Retry Strategy:**
- Failed notifications stay in queue
- Manual retry: Change status back to 'pending'
- Automated retry: Could add retry_count logic (not yet implemented)

---

### On Worker Crash:

**Behavior:** 
- Notifications remain status='pending'
- Next cron run picks them up again
- No data loss

**Proof:** Each notification processed independently, status updated after successful send.

**Evidence:** Lines 100-140

---

## How to Queue a Notification

**From execution service:**
```typescript
// notification-service.ts
export async function execute(intent: ExecutionIntent, tx: SupabaseClient) {
  const notification = {
    tenant_id: intent.tenant_id,
    intent_id: intent.intent_id,
    channel: 'email',
    recipient: 'customer@example.com',
    type: 'order_confirmation',
    subject: 'Your order is confirmed',
    content: 'Order #123 confirmed',
    payload: {
      order_id: '123',
      total: 250.00,
      // ... other data
    },
    priority: 'normal',
    status: 'pending'
  };
  
  const { error } = await tx.from('notification_queue').insert(notification);
  if (error) throw new Error(`Notification service failed: ${error.message}`);
}
```

**Evidence:** [notification-service.ts](../supabase/functions/_shared/execution-services/notification-service.ts) lines 50-100

---

**From edge function (e.g., create-sale-with-payment-link):**
```typescript
// After creating order + payment link
const { error: queueError } = await supabase
  .from('notification_queue')
  .insert({
    tenant_id,
    channel: 'email',
    recipient: customerEmail,
    type: 'payment_link',
    subject: 'Payment link for your order',
    payload: {
      payment_url: checkout.url,
      amount: totalAmount,
      order_number: orderNumber
    },
    status: 'pending'
  });
```

**Evidence:** [create-sale-with-payment-link/index.ts](../supabase/functions/create-sale-with-payment-link/index.ts) lines 300-350

---

## What This Architecture Prevents

❌ **Direct Delivery Bypassing Queue**  
All send-* functions deleted. Only path is via queue.

❌ **Lost Notifications**  
Queue is persistent. Worker crash doesn't lose data.

❌ **Duplicate Sends**  
UNIQUE(intent_id, channel, recipient) prevents duplicates.

❌ **Unordered Delivery**  
Queue processes in scheduled_for order (oldest first).

❌ **Silent Failures**  
All failures logged with error message in notification_queue.

---

## How to Verify Single Path Guarantee

**Query to find direct invocations:**
```bash
# Should return zero results
grep -r "functions.invoke('send-" supabase/functions/
grep -r "functions.invoke('send-" src/
```

**Expected:** No matches (all deleted or replaced with queue inserts)

**Evidence:** [Post-Remediation Architecture Audit](../docs/POST_REMEDIATION_ARCHITECTURE_AUDIT.md) Part 1, rows 1-4

---

## Operational Monitoring

**Key Metrics to Track:**

1. **Queue Depth**
   ```sql
   SELECT COUNT(*) FROM notification_queue WHERE status = 'pending';
   ```

2. **Failure Rate**
   ```sql
   SELECT COUNT(*) FROM notification_queue WHERE status = 'failed';
   ```

3. **Average Delivery Time**
   ```sql
   SELECT AVG(sent_at - created_at) 
   FROM notification_queue 
   WHERE status = 'sent';
   ```

4. **Stuck Notifications**
   ```sql
   SELECT * FROM notification_queue
   WHERE status = 'pending' 
   AND created_at < NOW() - INTERVAL '1 hour';
   ```

---

## Future Enhancements

**Possible additions (not yet implemented):**
- Retry logic with exponential backoff
- Rate limiting per tenant
- Delivery schedules (e.g., "send at 9 AM")
- Batch processing for bulk sends
- Template management UI

**All enhancements must:**
- Preserve single path guarantee
- Maintain idempotency
- Keep worker dumb (no business logic)

---

**Next:**
- [Reva](./06-reva.md) - AI containment and proposal-only architecture
- [Execution Model](./04-execution-model.md) - How notifications fit into mutations
