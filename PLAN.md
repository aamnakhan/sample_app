# Multi-Channel CS Automation Plan
## ManyChat + n8n + Google Sheets + OpenAI — E-Commerce / DTC

---

## The Stack (all already set up)

| Tool        | Role                                                        |
|-------------|-------------------------------------------------------------|
| **ManyChat Pro** | Front door — captures DMs from Instagram, WhatsApp, Messenger, TikTok. Handles channel connections, subscriber management, and triggers outbound to n8n. |
| **n8n**      | Brain — workflow automation that orchestrates everything. Receives triggers from ManyChat, calls OpenAI, logs to Sheets, decides routing, schedules delayed replies. |
| **Google Sheets** | CRM + audit log — every conversation logged, searchable, reviewable. With 50–200 messages/day, plan for monthly archiving to stay under Sheets limits. |
| **OpenAI (GPT-4o)** | Generates natural, context-aware CS replies tuned for e-commerce (orders, shipping, returns, product questions). Returns structured JSON with confidence scoring. |

---

## Architecture

```
 Customer sends a DM (any channel)
        │
        ▼
 ┌─────────────────────────────────────────────────┐
 │                   MANYCHAT                       │
 │                                                  │
 │  Instagram DM ──┐                                │
 │  WhatsApp ──────┤                                │
 │  FB Messenger ──┼──▶ Default Reply ──▶ Webhook   │
 │  TikTok DM ────┘    Flow trigger      to n8n    │
 │                                                  │
 └──────────────────────────┬──────────────────────┘
                            │ POST webhook
                            ▼
 ┌─────────────────────────────────────────────────┐
 │                      n8n                         │
 │                                                  │
 │  1. Receive webhook payload                      │
 │  2. Normalize: channel, sender, message, time    │
 │  3. Lookup/create contact in Google Sheets       │
 │  4. Pull last 10 messages for AI context         │
 │  5. Send to OpenAI with e-commerce system prompt │
 │  6. Parse AI reply + confidence + intent         │
 │  7. Route: auto-reply vs. escalate               │
 │  8. Apply natural response delay (Wait node)     │
 │  9. Send reply via ManyChat API                  │
 │  10. Log everything to Google Sheets             │
 │                                                  │
 └──────────────────┬──────────────┬───────────────┘
                    │              │
         ┌──────────┘              └──────────┐
         ▼                                    ▼
┌─────────────────┐                ┌─────────────────┐
│  Google Sheets   │                │   OpenAI API    │
│                  │                │                 │
│  Tab 1: Contacts │                │  E-commerce     │
│  Tab 2: Convos   │                │  system prompt  │
│  Tab 3: Messages │                │  + history      │
│  Tab 4: Escalate │                │  → JSON reply   │
│  Tab 5: Analytics│                │                 │
│  Tab 6: Archive  │                │  Model: gpt-4o  │
└─────────────────┘                └─────────────────┘

 Email (separate entry point — no ManyChat):
 ┌──────────────┐
 │ IMAP/Gmail   │──▶ n8n Workflow 2 ──▶ same pipeline
 │ Trigger      │
 └──────────────┘
```

---

## Google Sheets Structure

**Spreadsheet name**: `CS Automation Hub`

### Tab 1: `Contacts`
One row per customer. Auto-created on first message.

| Col | Header              | Example                          |
|-----|---------------------|----------------------------------|
| A   | contact_id          | MC_12345678 (ManyChat sub ID)    |
| B   | name                | Sarah Johnson                    |
| C   | primary_channel     | instagram                        |
| D   | handle              | @sarahj_shops                    |
| E   | email               | sarah@gmail.com (if known)       |
| F   | phone               | +1555... (WhatsApp, if known)    |
| G   | first_contact       | 2026-02-11 14:30:00              |
| H   | last_contact        | 2026-02-11 16:45:00              |
| I   | total_messages       | 12                               |
| J   | status              | active / resolved / escalated    |
| K   | lifetime_convos     | 3                                |
| L   | notes               | VIP customer, repeat buyer       |

### Tab 2: `Conversations`
One row per conversation thread.

| Col | Header              | Example                          |
|-----|---------------------|----------------------------------|
| A   | convo_id            | CONV-20260211-MC12345            |
| B   | contact_id          | MC_12345678                      |
| C   | channel             | instagram                        |
| D   | started_at          | 2026-02-11 14:30:00              |
| E   | last_message_at     | 2026-02-11 16:45:00              |
| F   | status              | open / closed / escalated        |
| G   | message_count       | 6                                |
| H   | resolved_by         | bot / human / hybrid             |
| I   | primary_intent      | order_status                     |
| J   | resolution_summary  | Provided tracking # for order    |
| K   | csat_score          | (optional, if you collect it)    |

### Tab 3: `Messages`
Every single message — inbound and outbound. **The audit trail.**

| Col | Header              | Example                          |
|-----|---------------------|----------------------------------|
| A   | msg_id              | MSG-20260211-001                 |
| B   | convo_id            | CONV-20260211-MC12345            |
| C   | timestamp           | 2026-02-11 14:30:15              |
| D   | direction           | inbound                          |
| E   | sender_type         | customer / bot / human_agent     |
| F   | channel             | instagram                        |
| G   | message_text        | Where's my order #4521?          |
| H   | ai_confidence       | 92 (outbound only)               |
| I   | intent              | order_status                     |
| J   | response_time_sec   | 45 (outbound only)               |
| K   | flagged_for_review  | no                               |

### Tab 4: `Escalations`

| Col | Header              | Example                          |
|-----|---------------------|----------------------------------|
| A   | escalation_id       | ESC-20260211-001                 |
| B   | convo_id            | CONV-20260211-MC12345            |
| C   | contact_id          | MC_12345678                      |
| D   | channel             | whatsapp                         |
| E   | reason              | customer_angry / low_confidence / requested_human / refund_request |
| F   | trigger_message     | "This is unacceptable, I want a refund NOW" |
| G   | escalated_at        | 2026-02-11 15:00:00              |
| H   | notified_via        | slack + email                    |
| I   | assigned_to         | Agent name                       |
| J   | picked_up_at        | 2026-02-11 15:03:00              |
| K   | resolved            | yes / no                         |
| L   | resolution_notes    | Issued full refund, customer satisfied |

### Tab 5: `Daily Analytics` (auto-populated by n8n cron)

| Col | Header              | Example                          |
|-----|---------------------|----------------------------------|
| A   | date                | 2026-02-11                       |
| B   | total_inbound       | 142                              |
| C   | total_outbound      | 138                              |
| D   | unique_customers    | 87                               |
| E   | avg_response_sec    | 52                               |
| F   | bot_resolved_pct    | 78%                              |
| G   | escalation_rate     | 22%                              |
| H   | ig_messages         | 45                               |
| I   | wa_messages         | 38                               |
| J   | fb_messages         | 32                               |
| K   | tt_messages         | 15                               |
| L   | email_messages      | 12                               |

### Tab 6: `Archive`
Monthly, move Messages rows older than 30 days here (n8n cron job). Keeps the main Messages tab fast at 50–200 msgs/day volume.

---

## n8n Workflows

### Workflow 1: `Main CS Handler`

**Trigger**: Webhook node — receives POST from ManyChat

```
[1. Webhook Node] ── receives JSON from ManyChat
       │
       ▼
[2. Set Node] ── Normalize payload
       │    Extract: subscriber_id, subscriber_name, channel,
       │    message_text, timestamp
       │    Generate: msg_id, convo_id candidates
       ▼
[3. Google Sheets: Lookup] ── Search Contacts tab by subscriber_id
       │
       ▼
[4. IF Node] ── Contact exists?
       │
       ├─ NO → [5a. Google Sheets: Append] ── Create new Contact row
       │        [5b. Google Sheets: Append] ── Create new Conversation row
       │
       └─ YES → [5c. Google Sheets: Update] ── Update last_contact, total_messages
                 [5d. Google Sheets: Lookup] ── Find open convo for this contact
                         │
                         ├─ No open convo → [5e. Append] ── New Conversation row
                         └─ Open convo found → continue with existing convo_id
       │
       ▼
[6. Google Sheets: Append] ── Log inbound message to Messages tab
       │
       ▼
[7. Google Sheets: Read] ── Fetch last 10 messages for this convo_id
       │                     (provides conversation context for AI)
       ▼
[8. Code Node] ── Build OpenAI prompt
       │    - Insert conversation history into template
       │    - Set channel context (DM vs email tone)
       │    - Include e-commerce knowledge base snippets if matched
       ▼
[9. OpenAI Node] ── Chat Completion (gpt-4o)
       │    System prompt: e-commerce CS prompt (see below)
       │    Temperature: 0.7
       │    Max tokens: 300
       │    Response format: JSON
       │
       │    ⚠️ ERROR HANDLER (attached to this node):
       │    If OpenAI fails (timeout, 429, 500, API key issue):
       │         │
       │         ▼
       │    [9err. Code Node] ── Fallback response selector
       │         │    Pick a template based on keyword matching:
       │         │
       │         │    Keywords → Template:
       │         │    "order","tracking","shipped" →
       │         │      "Thanks for reaching out! Let me look into that
       │         │       for you. A team member will get back to you
       │         │       within a few minutes with your order details."
       │         │
       │         │    "return","refund","exchange" →
       │         │      "I'd love to help with that! Let me connect you
       │         │       with someone who can get this sorted right away."
       │         │
       │         │    "hi","hello","hey" (greeting) →
       │         │      "Hey! Thanks for reaching out. We're looking into
       │         │       your message and will get back to you shortly!"
       │         │
       │         │    DEFAULT (no keyword match) →
       │         │      "Thanks for your message! A team member will be
       │         │       with you shortly to help out."
       │         │
       │         │    Set: confidence = 0, intent = "ai_fallback"
       │         ▼
       │    [9err-b. Slack Node] ── Alert #cs-ops channel
       │         │    "⚠️ OpenAI API is DOWN. Fallback templates active.
       │         │     Check: https://status.openai.com
       │         │     Messages are still being received and logged.
       │         │     Customers are getting template replies.
       │         │     Human agents should monitor Live Chat."
       │         ▼
       │    (continues to step 10 with the fallback response)
       │
       ▼
[10. Code Node] ── Parse JSON response
       │     Extract: reply, confidence, intent, summary
       │     (handles both real AI responses and fallback templates)
       ▼
[11. IF Node] ── Route based on confidence + intent
       │
       │    NOTE: Fallback responses (confidence=0, intent=ai_fallback)
       │    will route through the ESCALATION branch, which means:
       │    - Customer gets the friendly template reply immediately
       │    - Conversation gets flagged for human follow-up
       │    - Slack + email alerts fire so agents know to jump in
       │    This is the right behavior: when AI is down, humans take over
       │
       ├─── confidence >= 70 AND intent NOT in [needs_human, complaint]:
       │         │
       │         ▼
       │    [12a. Code Node] ── Calculate delay
       │         │    Channel timing table + active convo boost + off-hours
       │         ▼
       │    [12b. Wait Node] ── Delay (value from 12a)
       │         │
       │         ▼
       │    [12c. HTTP Request Node] ── ManyChat Send Content API
       │         │    POST https://api.manychat.com/fb/sending/sendContent
       │         │    Headers: Authorization: Bearer {{MANYCHAT_API_KEY}}
       │         │    Body: { subscriber_id, message_text: reply }
       │         ▼
       │    [12d. Google Sheets: Append] ── Log outbound message
       │         │    (with ai_confidence, intent, response_time_sec)
       │         ▼
       │    [12e. Google Sheets: Update] ── Update Conversation row
       │              (last_message_at, message_count, primary_intent)
       │
       └─── confidence < 70 OR intent in [needs_human, complaint]:
                 │
                 ▼
            [13a. Google Sheets: Append] ── Create Escalation row
                 │
                 ▼
            [13b. Slack Node] ── Post to #cs-escalations channel
                 │    Message: "🚨 Escalation from {name} on {channel}
                 │    Reason: {reason}
                 │    Last message: {trigger_message}
                 │    Conversation: {link to sheet}"
                 ▼
            [13c. Gmail/SMTP Node] ── Email cs-team@company.com
                 │    Subject: "[CS Escalation] {reason} — {customer_name}"
                 │    Body: conversation summary + last messages
                 ▼
            [13d. HTTP Request Node] ── ManyChat API
                 │    Send: "Thanks for reaching out! I'm connecting you
                 │    with a team member who can help with this. They'll
                 │    be with you shortly."
                 ▼
            [13e. HTTP Request Node] ── ManyChat API
                 │    Set Live Chat: assign to human agent pool
                 ▼
            [13f. Google Sheets: Update] ── Update Conversation status
                      to "escalated"
```

### Workflow 2: `Email Inbound Handler`

**Trigger**: IMAP Email trigger (watches CS inbox)

```
[1. IMAP Trigger] ── New email in support@company.com
       │
       ▼
[2. Code Node] ── Extract and normalize
       │    sender_email, sender_name (from header), subject, body
       │    Strip HTML, signatures, quoted replies
       │    Set channel = "email"
       │    Generate subscriber_id from email hash
       ▼
[3. HTTP Request Node] ── POST to Workflow 1's webhook URL
       │    Body: { subscriber_id, subscriber_name, channel: "email",
       │            message: body, timestamp, metadata: { subject } }
       │
       ▼
       (Workflow 1 handles everything from here)
       (For email replies, Workflow 1 detects channel=email
        and uses Gmail/SMTP send instead of ManyChat API)
```

### Workflow 3: `Daily Analytics Generator`

**Trigger**: Cron — every day at 00:05

```
[1. Cron Trigger] ── Daily at 00:05
       │
       ▼
[2. Google Sheets: Read] ── All Messages from yesterday
       │
       ▼
[3. Google Sheets: Read] ── All Escalations from yesterday
       │
       ▼
[4. Code Node] ── Calculate metrics
       │    - total_inbound / total_outbound
       │    - unique_customers (distinct contact_ids)
       │    - avg_response_sec (mean of response_time_sec)
       │    - bot_resolved_pct
       │    - escalation_rate
       │    - per-channel breakdown
       ▼
[5. Google Sheets: Append] ── New row in Daily Analytics tab
```

### Workflow 4: `Conversation Auto-Closer`

**Trigger**: Cron — every hour

```
[1. Cron Trigger] ── Every hour
       │
       ▼
[2. Google Sheets: Read] ── Open conversations where
       │                      last_message_at > 24 hours ago
       ▼
[3. Loop] ── For each stale conversation:
       │
       ▼
[4. Google Sheets: Read] ── Get all messages for this convo
       │
       ▼
[5. OpenAI Node] ── "Summarize this conversation in one sentence"
       │
       ▼
[6. Google Sheets: Update] ── Set status=closed,
                               resolution_summary=AI summary,
                               resolved_by=bot
```

### Workflow 5: `Monthly Archiver`

**Trigger**: Cron — 1st of each month at 02:00

```
[1. Cron Trigger] ── Monthly
       │
       ▼
[2. Google Sheets: Read] ── Messages older than 30 days
       │
       ▼
[3. Google Sheets: Append] ── Copy to Archive tab
       │
       ▼
[4. Google Sheets: Delete] ── Remove from Messages tab
```

---

## OpenAI System Prompt (E-Commerce Tuned)

```
You are a friendly, helpful customer service representative for [BRAND NAME],
an e-commerce brand that sells [PRODUCT CATEGORY].

PERSONALITY:
- Warm, genuine, and conversational — like a knowledgeable friend, not a script reader
- Match the customer's tone: casual if they're casual, professional if they're formal
- Use their name when you know it
- Short and punchy for DMs, slightly more detailed for email

E-COMMERCE KNOWLEDGE:
- Standard shipping: 5-7 business days
- Express shipping: 2-3 business days
- Returns accepted within 30 days, item must be unused
- Refunds processed within 5-7 business days after receiving return
- [ADD YOUR SPECIFIC POLICIES, PRODUCT INFO, FAQS HERE]

RULES:
1. For order status questions: Ask for their order number. If they provide one,
   say you're looking into it and set intent to "needs_human" (you can't access
   the order system directly yet).
2. For product questions you can confidently answer: answer directly.
3. For returns/refunds: Provide the policy, then ask if they'd like to start the
   process. If yes, set intent to "needs_human" to have an agent process it.
4. For complaints: ALWAYS acknowledge their frustration first. Empathize. Then
   offer to connect them with someone who can make it right. Set intent to "complaint".
5. For anything you're unsure about: Don't guess. Set intent to "needs_human".
6. NEVER make up order numbers, tracking links, prices, or stock availability.
7. If a customer seems angry (caps, exclamation marks, profanity), set confidence
   below 70 to trigger escalation.

CHANNEL CONTEXT:
- Current channel: {{channel}}
- If channel is "email": slightly longer, more structured responses. Include greeting/signoff.
- If channel is DM (instagram/whatsapp/messenger/tiktok): keep it tight, 1-3 sentences max.

RESPONSE FORMAT (you MUST respond in this exact JSON structure):
{
  "reply": "Your natural language response to the customer",
  "confidence": 85,
  "intent": "greeting|product_question|order_status|shipping|returns|refund_request|complaint|needs_human|general",
  "summary": "One-line summary: customer asked about X, I responded with Y"
}

CONVERSATION HISTORY:
{{history}}

NEW CUSTOMER MESSAGE:
{{message}}
```

---

## OpenAI-Down Fallback Strategy

When OpenAI is unavailable (outage, rate limit, API key expired), the system doesn't go silent. It degrades gracefully:

### What Happens Automatically
1. **n8n Error Handler** catches the failed OpenAI node
2. **Keyword matcher** picks the best template response based on the customer's message
3. **Customer gets a reply** — warm, human-sounding, and honest (not "error occurred")
4. **Conversation routes to escalation** — confidence=0 triggers the human handoff pipeline
5. **Slack alert fires** to `#cs-ops` — team knows AI is down and they need to cover manually
6. **Everything still logs** to Google Sheets — no data loss

### Fallback Template Library

| Trigger Keywords | Template Response |
|-----------------|-------------------|
| order, tracking, shipped, delivery, package | "Thanks for reaching out! Let me look into that for you. A team member will get back to you within a few minutes with your order details." |
| return, refund, exchange, money back | "I'd love to help with that! Let me connect you with someone who can get this sorted right away." |
| hi, hello, hey, sup (greeting) | "Hey! Thanks for reaching out. We're looking into your message and will get back to you shortly!" |
| size, color, stock, available, product | "Great question! Let me connect you with someone who can give you the most up-to-date info on that." |
| complaint, angry, terrible, worst, unacceptable | "I'm really sorry to hear that. Let me get a team member on this right away — they'll take care of you." |
| *(no keyword match — default)* | "Thanks for your message! A team member will be with you shortly to help out." |

### Key Design Decisions
- Templates still go through the **delay timer** — even fallback replies shouldn't feel instant
- Templates are **channel-aware** — email gets a slightly longer version with greeting/signoff
- All fallback messages set `intent = "ai_fallback"` in the Sheets log so you can track how often this happens
- The system **auto-recovers** — once OpenAI responds again, the next message flows through AI normally, no manual reset needed

### When to Worry
- If you see `ai_fallback` in the Messages sheet more than 2–3 times in an hour → check OpenAI status
- If it persists for 30+ minutes → consider temporarily switching ManyChat to a "we're experiencing delays" auto-reply

---

## Response Timing — The Natural Feel

### Per-Channel Delay Table

| Channel            | Min   | Max   | Why                                      |
|--------------------|-------|-------|------------------------------------------|
| Instagram DM       | 30s   | 90s   | Personal channel — instant = obviously a bot |
| WhatsApp           | 15s   | 45s   | People expect faster replies here        |
| Facebook Messenger | 20s   | 60s   | Similar to IG                            |
| TikTok DM          | 45s   | 120s  | Less CS-focused, more leeway             |
| Email              | 3 min | 10 min | Instant email = instant red flag         |

### Smart Timing Rules (n8n Code Node)

```javascript
// Implemented in n8n Code Node before the Wait node

function calculateDelay(channel, conversationMessages, currentHour) {
  // Base delays per channel (in seconds)
  const delays = {
    instagram:  { min: 30,  max: 90  },
    whatsapp:   { min: 15,  max: 45  },
    messenger:  { min: 20,  max: 60  },
    tiktok:     { min: 45,  max: 120 },
    email:      { min: 180, max: 600 }
  };

  let { min, max } = delays[channel] || delays.messenger;

  // ACTIVE CONVERSATION BOOST
  // If customer sent 2+ messages in last 5 min, they're actively chatting
  // Cut delay in half — match their energy
  const recentMessages = conversationMessages.filter(m =>
    m.direction === 'inbound' &&
    (Date.now() - new Date(m.timestamp)) < 300000 // 5 min
  );
  if (recentMessages.length >= 2) {
    min = Math.round(min * 0.5);
    max = Math.round(max * 0.5);
  }

  // OFF-HOURS SLOWDOWN
  // Between 10 PM and 7 AM, double the delay
  // Nobody expects a human to reply at 3 AM
  if (currentHour >= 22 || currentHour < 7) {
    min = min * 2;
    max = max * 2;
  }

  // FIRST MESSAGE PREMIUM
  // First message in a convo gets slightly longer delay
  if (conversationMessages.length <= 1) {
    min = Math.round(min * 1.3);
    max = Math.round(max * 1.3);
  }

  // Random delay within range
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
```

### Typing Indicator
For channels that support it, the n8n workflow sends a "typing_on" action via ManyChat API **immediately** when the message is received, before the delay starts. The customer sees "typing..." which makes the wait feel natural.

---

## ManyChat Configuration

### Flows to Build

#### 1. Default Reply Flow (catches all messages)
```
Trigger: "Default Reply" (catches any message not matched by other flows)
    │
    ▼
Action: External Request
    URL: https://your-n8n.com/webhook/cs-handler
    Method: POST
    Headers: { "Content-Type": "application/json" }
    Body (JSON):
    {
      "subscriber_id": "{{subscriber_id}}",
      "first_name": "{{first_name}}",
      "last_name": "{{last_name}}",
      "channel": "{{channel}}",
      "message": "{{last_input_text}}",
      "timestamp": "{{current_date_time}}",
      "profile_pic": "{{profile_pic_url}}"
    }
    Response mapping: (n8n handles reply separately via API)
```

#### 2. Welcome Flow (first-time subscribers)
```
Trigger: Subscriber subscribes
    │
    ▼
Action: Send Message
    "Hey {{first_name}}! 👋 Thanks for reaching out.
     How can I help you today?"
    │
    ▼
Action: External Request → n8n webhook
    (logs the welcome interaction)
```

#### 3. Human Handoff Flow (triggered by n8n via API)
```
Trigger: External trigger (n8n calls ManyChat API to trigger this flow)
    │
    ▼
Action: Send Message
    "I'm connecting you with a team member who can help
     with this right away. They'll be with you shortly!"
    │
    ▼
Action: Open Live Chat
    (assigns conversation to human agent pool)
```

#### 4. WhatsApp Opt-in / Re-engagement
```
Trigger: 24-hour window about to expire (n8n detects this)
    │
    ▼
Action: Send approved template message
    "Hi {{first_name}}! Just checking in — did we resolve
     your question? Reply if you need anything else."
```

### ManyChat API Endpoints Used by n8n

| Action                        | Endpoint                                              |
|-------------------------------|-------------------------------------------------------|
| Send text message             | `POST /fb/sending/sendContent`                        |
| Send typing indicator         | `POST /fb/sending/sendFlow` (with typing action)      |
| Get subscriber info           | `GET /fb/subscriber/getInfo?subscriber_id=...`        |
| Set custom field              | `POST /fb/subscriber/setCustomField`                  |
| Trigger flow                  | `POST /fb/sending/sendFlow`                           |
| Open Live Chat                | `POST /fb/subscriber/setCustomField` (pause automation) |

---

## Escalation Pipeline (Slack + Email + ManyChat Live Chat)

### Trigger Conditions
| Condition                                      | Priority |
|------------------------------------------------|----------|
| AI confidence < 70                             | High     |
| Intent = `complaint`                           | High     |
| Intent = `needs_human`                         | Medium   |
| Intent = `refund_request`                      | Medium   |
| Customer sent 3+ unanswered messages           | High     |
| Keywords: "refund", "manager", "lawsuit", "cancel", "scam" | High |
| Customer explicitly asks for human             | Medium   |

### Notification Chain (all fire simultaneously)

**1. Slack** → `#cs-escalations` channel
```
🚨 *New CS Escalation*
• Customer: Sarah Johnson (@sarahj_shops)
• Channel: Instagram DM
• Reason: Refund request — low confidence
• Last message: "I received the wrong size and I need a refund asap"
• Conversation ID: CONV-20260211-MC12345
• 📋 <Sheet link|View full conversation>
React with ✅ to claim this ticket.
```

**2. Email** → cs-team@company.com
```
Subject: [CS Escalation - HIGH] Refund request from Sarah Johnson (Instagram)

A conversation has been escalated and needs human attention.

Customer: Sarah Johnson
Channel: Instagram DM
Reason: Refund request — AI confidence 45%

Last 3 messages:
- Customer: "I received the wrong size and I need a refund asap"
- Bot: "I'm so sorry about that! Let me connect you with someone..."
- Customer: "Please hurry"

View conversation: [Sheet link]
Reply in ManyChat Live Chat: [ManyChat link]
```

**3. ManyChat Live Chat** → Auto-opens the conversation in ManyChat's agent inbox so the human agent can reply directly through the platform. The bot pauses automation for this subscriber.

---

## Quality Assurance — Verifying It Works

### Daily Review Checklist (takes 10 min)
1. Open **Messages** tab → filter `flagged_for_review = yes`
2. Read flagged conversations — are the AI responses accurate?
3. Open **Escalations** tab → check `resolved = no` (anything stuck?)
4. Open **Daily Analytics** tab → check yesterday's numbers:
   - Bot resolved % ≥ 70%? (if not, tune the prompt)
   - Avg response time within channel targets?
   - Escalation rate ≤ 30%? (if higher, bot is too cautious)

### Weekly Deep Dive
1. Sample 20 random bot-only conversations from Messages tab
2. Grade each: Would a human have answered differently? Better?
3. Identify patterns in escalations — can any be automated?
4. Update the OpenAI system prompt with new FAQs or policy changes
5. Check Archive tab — is monthly archiving running?

### Automated Health Checks (n8n cron, daily)
- **Orphan check**: Any inbound message without a corresponding outbound within 1 hour? Alert on Slack.
- **Response time check**: Any outbound with response_time_sec > 300 (DMs) or > 1800 (email)? Alert.
- **Sheet size check**: Messages tab > 5000 rows? Trigger archive job.
- **API health**: Ping ManyChat + OpenAI APIs, alert if down.

### Key Metrics & Targets

| Metric                    | Target    | Red Flag          |
|---------------------------|-----------|-------------------|
| Bot resolution rate       | ≥ 70%     | < 50%             |
| Avg response time (DMs)   | < 60s     | > 120s            |
| Avg response time (email) | < 10 min  | > 30 min          |
| Escalation rate           | ≤ 30%     | > 50%             |
| Escalation pickup time    | < 5 min   | > 15 min          |
| Customer re-contact rate  | < 40%     | > 60% (not resolving) |

---

## Implementation Phases

### Phase 1: Sheets + n8n Skeleton (Day 1)
- [ ] Create Google Sheet "CS Automation Hub" with all 6 tabs + headers
- [ ] Build n8n Workflow 1 skeleton: Webhook → Set → Sheets logging only
- [ ] Test with Postman/curl: send fake webhook, verify it logs to Messages tab
- [ ] Build contact lookup + creation logic (steps 3–5 in workflow)

### Phase 2: AI Integration (Day 2–3)
- [ ] Write the e-commerce OpenAI system prompt (customize for your brand)
- [ ] Add OpenAI node to Workflow 1
- [ ] Add the IF node for confidence routing
- [ ] Add the Code node for delay calculation
- [ ] Add the Wait node
- [ ] Test end-to-end with Postman: send message → get AI reply → see it logged
- [ ] Iterate on prompt: test 20+ common customer questions, refine responses

### Phase 3: ManyChat Integration (Day 4–5)
- [ ] Build the Default Reply Flow in ManyChat with webhook to n8n
- [ ] Add HTTP Request node in n8n to send replies via ManyChat API
- [ ] Test on Instagram DMs (live, with your own account)
- [ ] Add typing indicator logic
- [ ] Connect WhatsApp channel → test
- [ ] Connect Facebook Messenger channel → test
- [ ] Connect TikTok channel → test
- [ ] Build the Welcome Flow in ManyChat

### Phase 4: Email Channel (Day 6)
- [ ] Build n8n Workflow 2: IMAP trigger → normalize → POST to Workflow 1
- [ ] Add email detection in Workflow 1: if channel=email, use Gmail/SMTP to reply
- [ ] Test: send email to CS inbox → AI reply arrives in sender's inbox
- [ ] Handle email threading (subject line, In-Reply-To headers)

### Phase 5: Escalation Pipeline (Day 7–8)
- [ ] Add Slack node to Workflow 1 escalation branch
- [ ] Add Gmail node to Workflow 1 escalation branch
- [ ] Add ManyChat Live Chat trigger (pause bot, open agent inbox)
- [ ] Build Human Handoff Flow in ManyChat
- [ ] Test all escalation triggers: low confidence, complaint, keyword, human request
- [ ] Create the Slack channel #cs-escalations
- [ ] Test full flow: customer angry message → Slack alert + email + Live Chat opens

### Phase 6: Analytics, Archiving & Polish (Day 9–10)
- [ ] Build Workflow 3: Daily Analytics Generator
- [ ] Build Workflow 4: Conversation Auto-Closer
- [ ] Build Workflow 5: Monthly Archiver
- [ ] Build health check alerts (orphan messages, slow responses)
- [ ] Fine-tune response delays across all channels
- [ ] Stress test: simulate 20 simultaneous conversations
- [ ] Write internal team doc: how to handle escalations, how to read the sheets

---

## Environment Variables / Credentials (in n8n)

| Credential          | Where                              |
|----------------------|------------------------------------|
| ManyChat API Key     | n8n credentials → HTTP Header Auth |
| OpenAI API Key       | n8n credentials → OpenAI node      |
| Google Sheets OAuth  | n8n credentials → Google Sheets    |
| Slack Bot Token      | n8n credentials → Slack node       |
| Gmail / SMTP         | n8n credentials → Email node       |

---

## Cost Estimate (monthly at 50–200 msgs/day)

| Service         | Usage                          | Est. Cost      |
|-----------------|--------------------------------|----------------|
| ManyChat Pro    | Multi-channel, API access      | $15–$65/mo     |
| n8n             | Already set up                 | $0–$20/mo      |
| Google Sheets   | Free                           | $0             |
| OpenAI (GPT-4o) | ~150 msgs/day × 30 = 4,500 calls/mo, ~500 tokens each | ~$10–$25/mo |
| Slack           | Free tier                      | $0             |
| **Total**       |                                | **~$25–$110/mo** |

---

## Limitations & Things to Watch

1. **WhatsApp 24-hour rule**: Can only reply within 24 hours of customer's last message. After that, must use pre-approved template messages. The n8n workflow should check message age before replying.
2. **Google Sheets at scale**: At 200 msgs/day, you'll hit ~6,000 rows/month in Messages. The monthly archiver keeps the active sheet manageable. If volume grows past 500/day, consider migrating to Airtable or a database.
3. **ManyChat + TikTok**: ManyChat's TikTok integration is newer and more limited than Meta channels. Some message types may not be supported. Test thoroughly.
4. **OpenAI hallucination risk**: The AI might make up order details or policies. The system prompt explicitly forbids this, but review flagged conversations regularly to catch it.
5. **Email reply threading**: Getting email threads right (so replies appear in the same thread) requires proper `In-Reply-To` and `References` headers. Test with Gmail and Outlook.
6. **ManyChat webhook reliability**: Occasional missed webhooks. The health check (orphan message detector) catches these. Consider adding a ManyChat → n8n retry mechanism.
