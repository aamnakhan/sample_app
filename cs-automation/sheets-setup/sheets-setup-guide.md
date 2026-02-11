# Google Sheets Setup — CS Automation Hub

## Quick Setup

1. Create a new Google Spreadsheet named **"CS Automation Hub"**
2. Create 6 tabs (sheets) with the exact names below
3. Paste the header rows into row 1 of each tab
4. Share the sheet with the Google account you'll connect to n8n

---

## Tab 1: `Contacts`

Paste into row 1 (A1 through L1):

```
contact_id | name | primary_channel | handle | email | phone | first_contact | last_contact | total_messages | status | lifetime_convos | notes
```

**Column formats:**
- A (contact_id): Plain text
- G (first_contact): Date time
- H (last_contact): Date time
- I (total_messages): Number
- J (status): Plain text — values: `active`, `resolved`, `escalated`
- K (lifetime_convos): Number

---

## Tab 2: `Conversations`

Paste into row 1 (A1 through K1):

```
convo_id | contact_id | channel | started_at | last_message_at | status | message_count | resolved_by | primary_intent | resolution_summary | csat_score
```

**Column formats:**
- D (started_at): Date time
- E (last_message_at): Date time
- F (status): Plain text — values: `open`, `closed`, `escalated`
- G (message_count): Number
- H (resolved_by): Plain text — values: `bot`, `human`, `hybrid`
- K (csat_score): Number (1-5)

---

## Tab 3: `Messages`

Paste into row 1 (A1 through K1):

```
msg_id | convo_id | timestamp | direction | sender_type | channel | message_text | ai_confidence | intent | response_time_sec | flagged_for_review
```

**Column formats:**
- C (timestamp): Date time
- D (direction): Plain text — values: `inbound`, `outbound`
- E (sender_type): Plain text — values: `customer`, `bot`, `human_agent`
- H (ai_confidence): Number (0-100)
- J (response_time_sec): Number
- K (flagged_for_review): Plain text — values: `yes`, `no`

---

## Tab 4: `Escalations`

Paste into row 1 (A1 through L1):

```
escalation_id | convo_id | contact_id | channel | reason | trigger_message | escalated_at | notified_via | assigned_to | picked_up_at | resolved | resolution_notes
```

**Column formats:**
- G (escalated_at): Date time
- J (picked_up_at): Date time
- K (resolved): Plain text — values: `yes`, `no`

---

## Tab 5: `Daily Analytics`

Paste into row 1 (A1 through L1):

```
date | total_inbound | total_outbound | unique_customers | avg_response_sec | bot_resolved_pct | escalation_rate | ig_messages | wa_messages | fb_messages | tt_messages | email_messages
```

**Column formats:**
- A (date): Date
- B-D: Number
- E (avg_response_sec): Number
- F (bot_resolved_pct): Percent
- G (escalation_rate): Percent
- H-L: Number

---

## Tab 6: `Archive`

Same headers as Tab 3 (Messages):

```
msg_id | convo_id | timestamp | direction | sender_type | channel | message_text | ai_confidence | intent | response_time_sec | flagged_for_review
```

This tab receives old messages (>30 days) from the Messages tab via the monthly archiver workflow.

---

## After Setup

1. Note your **Spreadsheet ID** (from the URL: `docs.google.com/spreadsheets/d/{THIS_PART}/edit`)
2. In n8n, set up Google Sheets credentials (OAuth2)
3. Test the connection by reading from the Contacts tab

## Conditional Formatting (optional but helpful)

### Messages tab:
- `ai_confidence` < 70 → red background
- `flagged_for_review` = "yes" → yellow background
- `sender_type` = "bot" → light blue background
- `direction` = "inbound" → light green background

### Escalations tab:
- `resolved` = "no" → red background
- `resolved` = "yes" → green background

### Conversations tab:
- `status` = "escalated" → red background
- `status` = "open" → yellow background
- `status` = "closed" → green background
