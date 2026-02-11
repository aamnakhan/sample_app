# n8n Workflow Setup Guide

## How to Import These Workflows

1. Open your n8n instance
2. Go to **Workflows** → **Add Workflow** → click the **...** menu → **Import from File**
3. Select the JSON file for the workflow you want to import
4. The workflow will appear with all nodes pre-configured

## After Importing — What to Configure

### Workflow 1: Main CS Handler

You need to replace these placeholder values:

| Placeholder | Where to Find It | Used In |
|------------|-------------------|---------|
| `YOUR_SPREADSHEET_ID_HERE` | Google Sheets URL: `docs.google.com/spreadsheets/d/{THIS}/edit` | All Google Sheets nodes |
| `YOUR_GOOGLE_CREDENTIAL_ID` | n8n Credentials → Google Sheets OAuth2 → copy the ID | All Google Sheets nodes |
| `YOUR_OPENAI_CREDENTIAL_ID` | n8n Credentials → OpenAI → copy the ID | OpenAI node |
| `YOUR_SLACK_CREDENTIAL_ID` | n8n Credentials → Slack → copy the ID | Both Slack nodes |
| `YOUR_GMAIL_CREDENTIAL_ID` | n8n Credentials → Gmail OAuth2 → copy the ID | Gmail escalation node |
| `YOUR_MANYCHAT_CREDENTIAL_ID` | n8n Credentials → HTTP Header Auth (ManyChat) → copy the ID | Both ManyChat HTTP nodes |

### Setting Up Credentials in n8n

**Google Sheets (OAuth2):**
1. Credentials → New → Google Sheets OAuth2
2. Follow the Google Cloud Console setup to get Client ID + Secret
3. Set scopes to include `https://www.googleapis.com/auth/spreadsheets`
4. Complete OAuth flow

**OpenAI:**
1. Credentials → New → OpenAI
2. Paste your API key from `platform.openai.com/api-keys`

**ManyChat (HTTP Header Auth):**
1. Credentials → New → HTTP Header Auth
2. Name: `Authorization`
3. Value: `Bearer YOUR_MANYCHAT_API_KEY`
4. Get your API key from ManyChat → Settings → API

**Slack:**
1. Credentials → New → Slack API
2. Create a Slack App at `api.slack.com/apps`
3. Add `chat:write` scope
4. Install to workspace, copy Bot Token

**Gmail (OAuth2):**
1. Credentials → New → Gmail OAuth2
2. Follow Google Cloud Console setup
3. Complete OAuth flow

### Workflow 2: Email Inbound Handler

| Placeholder | What to Set |
|------------|-------------|
| `YOUR_IMAP_CREDENTIAL_ID` | n8n Credentials → IMAP → your CS email account |
| Webhook URL in HTTP node | Set to your Workflow 1's webhook URL (shown when you activate Workflow 1) |

**IMAP Credential:**
1. Credentials → New → IMAP
2. Host: `imap.gmail.com` (for Gmail) or your email provider
3. Port: `993`
4. User: `support@yourcompany.com`
5. Password: App-specific password (not your main password)
6. SSL: Yes

## Activation Order

1. First activate **Workflow 1** (Main CS Handler) — note the webhook URL it generates
2. Update Workflow 2's HTTP node with that webhook URL
3. Activate **Workflow 2** (Email Inbound Handler)
4. Test by sending a DM from your test Instagram account
5. Check Google Sheets — you should see rows in Contacts, Conversations, and Messages

## Testing Checklist

- [ ] Send test DM on Instagram → check Sheets for new rows
- [ ] Send test WhatsApp message → check Sheets
- [ ] Send test Facebook message → check Sheets
- [ ] Send test TikTok DM → check Sheets
- [ ] Send test email to CS inbox → check Sheets
- [ ] Send angry message → verify escalation fires (Slack + email)
- [ ] Disable OpenAI credential temporarily → verify fallback templates work
- [ ] Check response timing — are delays within expected ranges?

## Troubleshooting

**Webhook not receiving data:**
- Is the workflow active? (toggle in top-right)
- Is your n8n instance publicly accessible via HTTPS?
- Check ManyChat flow — is the External Request action pointing to the correct URL?

**Google Sheets errors:**
- Verify spreadsheet ID is correct
- Verify tab names match exactly (case-sensitive)
- Check OAuth token hasn't expired

**OpenAI errors:**
- Check API key is valid
- Check you have GPT-4o access
- Check rate limits on your OpenAI account

**ManyChat not sending replies:**
- Verify API key is correct
- Verify subscriber_id format matches what ManyChat expects
- Check ManyChat API rate limits (25 requests per second)
