# CABCASH WhatsApp AI Support Chatbot

**Tech:** n8n, Twilio WhatsApp API, Google Gemini, Google Docs, Vector Store, Webhooks, JavaScript, HTTP APIs

Built a multi-modal WhatsApp AI support chatbot for CABCASH that handles customer messages, understands text/media inputs, answers from approved knowledge sources, and routes complex cases to human support.

- Built a Twilio WhatsApp webhook flow that normalizes incoming messages, extracts sender details, message IDs, media count, message type, and WhatsApp user IDs.
- Added persistent deduplication using n8n workflow static data to prevent duplicate Twilio webhook events from being processed multiple times.
- Designed separate AI handling paths for text, image, audio, and video messages using Google Gemini for image analysis, audio transcription, audio analysis, and video analysis.
- Connected AI agents to Google Docs and a vector-store knowledge source so CABCASH answers are based on approved business documents instead of generic model knowledge.
- Added conversation memory by fetching previous WhatsApp message history and building user-specific context before generating a reply.
- Implemented structured AI outputs including reply text, intent, confidence, summary, handover flag, and handover reason.
- Built human handover logic for unsupported questions, low-confidence replies, unclear requests, or direct requests to speak with a real person.
- Added WhatsApp-safe response formatting, including message length control, plain text cleanup, bullet formatting, and fallback parsing when AI output is not valid JSON.
