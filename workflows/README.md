# Real Estate Automation — n8n Workflows

Import-ready n8n workflows for an Indian real estate marketer. They capture leads, send a WhatsApp message fast, save everything to Google Sheets / HubSpot, and keep follow-ups and site-visit reminders from slipping.

**Business WhatsApp display number (for your customers to recognise, not a credential):** +91 86077 45499

> No real API keys, tokens, or phone-number IDs are in these files. Every secret is a placeholder you replace in n8n after import — see “Placeholders to replace” below. Never paste a real token into a file you share or commit to Git.

---

## Files

| File | Workflow |
|---|---|
| `meta-lead-to-whatsapp-crm.json` | Meta Lead Ads → WhatsApp welcome → HubSpot → Google Sheets |
| `website-enquiry-to-whatsapp-sheets.json` | Website form → WhatsApp → Google Sheets (+ optional Telegram alert) |
| `site-visit-booking-reminders.json` | Booking confirmed → WhatsApp reminders 1 day before + visit morning |
| `daily-lead-followup-digest.json` | Daily 9 AM → read Sheets → build digest → WhatsApp to the marketer |

All workflows are exported **inactive**. Import, set credentials, test, then activate.

---

## 1. meta-lead-to-whatsapp-crm.json

**What it does**
Webhook receives a Meta Lead Ads lead → a Set node maps `full_name`, `phone`, `email`, `project` → sends a WhatsApp welcome **template** message → creates a HubSpot contact → appends a row to Google Sheets.

**Trigger:** Webhook (POST) — path `meta-lead-ads`. Point your Meta Lead Ads integration / lead-sync tool at the n8n Production URL for this webhook after activation. Meta Lead Ads does not POST directly to an arbitrary webhook out of the box in all setups — in practice most teams use Meta's Lead Ads webhook via a Meta App subscription, or a bridge (e.g. the lead-sync tool you already use) that forwards the lead JSON to this URL.

**Expected input (example):**
```json
{ "full_name": "Test Lead", "phone_number": "919999999999", "email": "test@example.com", "project": "Project Name", "campaign_name": "Campaign Name" }
```

**Credentials / accounts needed:** Meta App + WhatsApp Business Account (WABA), HubSpot, Google account.

---

## 2. website-enquiry-to-whatsapp-sheets.json

**What it does**
Webhook receives a website form enquiry → IF checks a phone number is present → sends a WhatsApp project-enquiry **template** message → appends the enquiry to Google Sheets → sends an optional Telegram alert to you. If no phone is present, a Code node flags it `No phone - manual follow-up required` instead of failing silently.

**Trigger:** Webhook (POST) — path `website-enquiry`. Submit your website form to the n8n Production URL, or forward form submissions to it.

**Expected input (example):**
```json
{ "name": "Test Visitor", "phone": "919999999999", "email": "test@example.com", "project": "Project Name", "message": "Interested in 3BHK" }
```

**Credentials / accounts needed:** Meta App + WABA, Google account, Telegram bot (optional — delete/disable that node if you don't want it).

---

## 3. site-visit-booking-reminders.json

**What it does**
Webhook receives a confirmed booking with a visit datetime → a Set node computes the reminder times → Wait until 1 day before the visit → WhatsApp reminder → Wait until 9:00 AM on visit day → WhatsApp reminder → Set marks `reminder_status = Both reminders sent`.

**Trigger:** Webhook (POST) — path `site-visit-booking`. Call it from your booking form / CRM / calendar tool when a visit is confirmed.

**Expected input (example):**
```json
{ "name": "Test Lead", "phone": "919999999999", "project": "Project Name", "visit_datetime": "2026-12-20T11:00:00+05:30" }
```

**Important:** A workflow execution stays waiting in n8n between booking and visit. Keep n8n running, and don't restart / re-deploy in a way that discards waiting executions. Very far-ahead bookings mean long-lived executions — test the Wait behaviour on your n8n setup.

**Credentials / accounts needed:** Meta App + WABA.

---

## 4. daily-lead-followup-digest.json

**What it does**
Schedule Trigger fires daily at 9:00 AM (Asia/Kolkata) → reads the Leads sheet → a Code node filters leads where `follow_up_date` is today or overdue and status is not Closed/Converted/Lost, and builds a plain-text digest → sends the digest on WhatsApp to the marketer.

**Trigger:** Schedule Trigger — cron `0 9 * * *`, timezone set to `Asia/Kolkata` in workflow settings.

**Sheet columns the Code node expects:** `full_name`, `phone`, `project`, `status`, `follow_up_date` (YYYY-MM-DD). Rename the fields in the Code node if your sheet uses different headers.

**Credentials / accounts needed:** Meta App + WABA, Google account.

**Note on the digest send:** It uses a free-form `text` WhatsApp message. WhatsApp only allows free-form text inside the 24-hour customer service window. If the marketer hasn't messaged the business number in the last 24 hours, this send can fail — the reliable fix is to switch that node to an approved **template** message carrying the digest as a template parameter (template text limits apply), or send the digest via Telegram/email instead. This is flagged honestly rather than hidden.

---

## Credentials / accounts needed (overall)

- **Meta App + WhatsApp Business Account (WABA):** a Meta developer app, a WhatsApp Business Account, a registered business phone number, a permanent / long-lived access token with `whatsapp_business_messaging` permission, and your WABA **Phone Number ID** (this is an ID from Meta Business settings — it is *not* the display phone number).
- **HubSpot:** a HubSpot account; create/select the HubSpot credential in n8n (OAuth or private-app token, per your n8n version) — workflow (a) only.
- **Google account:** Google Sheets OAuth credential in n8n, and a Sheet you own with the tabs/columns below.
- **Telegram bot (optional):** a bot from BotFather + your chat ID — workflow (b) alert only. Delete that node if unused.

## Placeholders to replace

Search each JSON / the imported workflow for `REPLACE_WITH`:

| Placeholder | Replace with |
|---|---|
| `REPLACE_WITH_WABA_PHONE_NUMBER_ID` | Your WABA Phone Number ID from Meta Business / WhatsApp Manager (not the display number) |
| `REPLACE_WITH_META_WHATSAPP_ACCESS_TOKEN` | Your Meta WhatsApp access token — better: store it in an n8n Header Auth credential instead of hard-coding it in the node |
| `REPLACE_WITH_APPROVED_WELCOME_TEMPLATE_NAME` | Name of your approved welcome template (workflow a) |
| `REPLACE_WITH_APPROVED_PROJECT_ENQUIRY_TEMPLATE_NAME` | Name of your approved project-enquiry template (workflow b) |
| `REPLACE_WITH_APPROVED_SITE_VISIT_REMINDER_TEMPLATE_NAME` | Name of your approved site-visit reminder template (workflow c) |
| `REPLACE_WITH_GOOGLE_SHEET_ID` | The ID from your Google Sheet URL |
| `REPLACE_WITH_GOOGLE_CREDENTIAL_ID` / `REPLACE_WITH_HUBSPOT_CREDENTIAL_ID` | Normally you don't edit these in JSON — after import, open the node and select your real n8n credential from the dropdown |
| `REPLACE_WITH_TELEGRAM_BOT_TOKEN`, `REPLACE_WITH_TELEGRAM_CHAT_ID` | Your Telegram bot token and chat ID (workflow b, optional) |
| `REPLACE_WITH_MARKETER_WHATSAPP_NUMBER_INTERNATIONAL_FORMAT_NO_PLUS` | The marketer's own WhatsApp number in international format without `+` or spaces, e.g. `91XXXXXXXXXX` (workflow d). This is a *recipient* variable, not a credential — fill it in n8n, don't publish the filled file |

Also check sheet tab names: workflow (a) uses tab `Leads`, workflow (b) uses `Website Enquiries`, workflow (d) reads `Leads`. Create those tabs and header rows before the first run, or rename them in the nodes.

Suggested Sheet headers:
- **Leads:** `full_name, phone, email, project, source, received_at, status, follow_up_date`
- **Website Enquiries:** `name, phone, email, project, message, source, received_at, status`

## Import steps

1. Open n8n → **Workflows → Import from File** (or `⋯` menu → Import from file) and select one JSON file. Repeat for all four.
2. Open each imported workflow. Nodes showing credential warnings are expected — select/create your Google and HubSpot credentials in those nodes.
3. Find every HTTP Request (WhatsApp) node and replace the placeholders above. Prefer moving the access token into an n8n **Header Auth credential** (`Authorization: Bearer <token>`).
4. Create your WhatsApp message templates in Meta Business Manager and wait for approval (see below). Put the exact approved template names into the nodes, and make sure the number/order of `{{1}}`, `{{2}}`… parameters in the template matches the parameters array in the node.
5. Use the **Test / Listen for test event** webhook URL first and send a test payload (examples above). Check the execution, the Sheet row, and the HubSpot contact.
6. When a test passes end-to-end, toggle the workflow **Active** and switch your form / lead source to the **Production** webhook URL.

## Honest notes — read before going live

- **Template messages must be approved first.** Business-initiated WhatsApp messages outside the 24-hour window must use a template approved in Meta Business Manager / WhatsApp Manager. Unapproved or mismatched templates will be rejected by the API. Approval can take minutes to hours, and Meta can reject templates for policy/marketing reasons.
- **Test with your own number before going live.** Send every workflow to your own phone first, check formatting, links, and project names, and confirm the Sheet/HubSpot records look right. Only then point real lead traffic at it.
- **Phone format:** WhatsApp expects numbers in international format without `+`, spaces, or a leading 0 — e.g. `919999999999`. If your forms collect `09999…` or `+91 99999…`, normalise the number in the Set/Code node before the WhatsApp node, or sends will fail.
- **24-hour window:** Free-form text (workflow d) only works inside the 24-hour customer service window; template messages work outside it. See the note on workflow (d).
- **Costs:** WhatsApp Business Platform charges per conversation/template category (marketing/utility rates differ and change). Check Meta's current India pricing before scaling volume.
- **Consent & compliance:** Only message people who enquired / opted in. Keep an opt-out path, honour stop requests, and follow Meta's WhatsApp Business Policy and India's DPDP Act for storing lead data in Sheets/HubSpot.
- **No secrets in files:** These JSONs contain placeholders only. Keep your real tokens in n8n credentials, and never share an exported workflow after you've typed real tokens into node parameters — re-exporting would include them.
- **Node versions:** These files use generic, widely available node types (`webhook`, `httpRequest`, `if`, `set`, `googleSheets`, `hubspot`, `code`, `scheduleTrigger`, `wait`). If your n8n version renames a field on import, open the flagged node, re-select the operation/credential, and save — the flow logic stays the same.


---

**Related:** n8n aur general marketing automation ke aur patterns ke liye dekho — [automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers) — the complete automation knowledge hub for marketers: ad publishing, dashboards, AI agents, voice agents.
