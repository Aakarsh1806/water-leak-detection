# Twilio WhatsApp Leak Alerts

The backend queues one WhatsApp Content Template message when a new confirmed
leak incident is created. Later telemetry samples merge into that incident and
do not send duplicates. Delivery runs in a background worker; Twilio errors are
logged and never stop telemetry ingestion or leak detection.

## Security first

Never paste or commit an auth token. If a token appears in chat, a screenshot,
or Git history, rotate it immediately in the Twilio Console. The application
reads credentials from environment variables and `.env` is ignored by Git.

## Setup

1. Copy `.env.example` to `.env`.
2. Configure the Twilio WhatsApp Sandbox or an approved WhatsApp sender.
   Sandbox recipients must join the sandbox before Twilio can message them.
3. Create/approve a Content Template such as:

   ```text
   ⚠️ {{1}}
   {{2}}
   Please inspect the pipeline and verify in the field.
   ```

   `{{1}}` is the concise incident title and `{{2}}` contains the rate,
   confidence, and detection time. Copy the template's `HX...` SID.
4. Put the rotated account SID/token, sender, recipient, and Content SID in `.env`.
5. Set `TWILIO_WHATSAPP_ENABLED=true` and restart the Python API.

```dotenv
TWILIO_WHATSAPP_ENABLED="true"
TWILIO_ACCOUNT_SID="ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
TWILIO_AUTH_TOKEN="replace-with-rotated-token"
TWILIO_WHATSAPP_FROM="whatsapp:+14155238886"
TWILIO_WHATSAPP_TO="whatsapp:+91XXXXXXXXXX"
TWILIO_CONTENT_SID="HXxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
TWILIO_CONTENT_VARIABLE_1="LEAK DETECTED — {zone}"
TWILIO_CONTENT_VARIABLE_2="Rate: {leak_rate} L/min | Confidence: {confidence_tier} ({likelihood}%) | {event_time}"
TWILIO_NOTIFY_MOCK="true"
```

Both mock and live incidents notify when enabled. Each incident sends only one
message, even though it may contain many detected samples. Deduplication is
process-local; a durable outbox is the next step if guaranteed delivery across
restarts is required.

Template variables support `{alert_id}`, `{zone}`, `{event_time}`, `{likelihood}`,
`{confidence_tier}`, `{leak_rate}`, and `{methods}`. To reproduce Twilio's literal quick-start payload, configure
variable 1 as `12/1` and variable 2 as `3pm`; dynamic leak values are more useful
for real alerts.

The Twilio form contains `From`, `To`, `ContentSid`, and `ContentVariables` as
`{"1":"<clear leak title>","2":"<rate, confidence, time>"}`. Tests mock the transport and never
contact Twilio:

```bash
python -m pytest tests/test_whatsapp_notifier.py
```
