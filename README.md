# WhatsApp Automation

Sanitized n8n workflow for a CABCASH WhatsApp AI support chatbot.

## What It Does

- Receives WhatsApp messages through Twilio webhook/trigger nodes.
- Normalizes Twilio payloads into consistent fields such as body, sender, receiver, media count, message SID, and WhatsApp user ID.
- Deduplicates webhook events using n8n static workflow data so repeated Twilio deliveries do not trigger duplicate responses.
- Routes text, image, audio, and video messages through separate AI handling paths.
- Uses Google Gemini for image analysis, audio transcription/analysis, and video analysis.
- Uses Google Docs and a vector-store style knowledge source so answers are based on approved CABCASH documents.
- Fetches recent conversation history to preserve context between messages from the same user.
- Produces structured AI outputs such as reply, summary, intent, confidence, handover flag, and handover reason.
- Sends WhatsApp-safe replies through Twilio and routes unsupported or low-confidence cases to human handover.

## Files

- `workflows/whatsapp-chatbot-safe-version.n8n.json` - sanitized n8n workflow export.
- `docs/cv-description.md` - CV-ready project description.

## Setup Notes

This repository intentionally does not contain live credentials, API keys, phone numbers, Google Docs IDs, or private endpoints.

Before importing/running the workflow:

1. Import `workflows/whatsapp-chatbot-safe-version.n8n.json` into n8n.
2. Reconnect Twilio, Google Gemini, Google Docs, and any HTTP/API credentials inside n8n.
3. Replace placeholders such as `YOUR_TWILIO_WHATSAPP_NUMBER`, `YOUR_GOOGLE_DOC_ID`, and `https://your-domain.example/api/messages`.
4. Configure your Twilio webhook URL to point at the n8n webhook endpoint.
5. Test with a private WhatsApp sandbox before enabling production traffic.

## Security

The committed workflow is a public-safe template. Keep real API keys, webhook secrets, document IDs, and customer phone numbers in n8n credentials or environment variables only.
