# 24/7 Bilingual WhatsApp AI Receptionist (n8n + Gemini + Google Workspace)

An automated WhatsApp AI receptionist built with **n8n**, **Google Gemini**, **Google Sheets**, and **Google Calendar**. Designed for clinics and service businesses to answer treatment/pricing inquiries in **English, Hindi, and Hinglish**, capture leads into a live KPI tracker, and book conflict-free appointments 24/7.

![Workflow Architecture](architecture.png)

## How It Works

1. **Webhook & Status Filtering (`Webhook` + `If` Gate):** Receives incoming WhatsApp Cloud API events and immediately drops delivery/read status receipts (~18ms) so only real user text messages trigger the LLM.
2. **Context-Aware AI Agent (`Google Gemini` + `Simple Memory`):** Maintains per-user conversation state keyed to the sender's WhatsApp ID (`wa_id`), mirrors the user's language (English/Hindi/Hinglish), and enforces strict clinic pricing/timing guardrails.
3. **Isolated Tool Calling (5 Dedicated Tools):**
   - `Get_Pricing` — Reads live treatment prices and durations from Google Sheets.
   - `Get_FAQs` — Answers clinic hours, location, and policy questions.
   - `Save_Lead` — Upserts caller details (`Interested` → `Scheduled`) into a live patient tracker and KPI dashboard.
   - `Check_Availability` — Queries Google Calendar in real time to prevent double-bookings.
   - `Book_Appointment` — Creates confirmed calendar events with patient details.
4. **Automated Dispatch (`HTTP Request`):** Sends the formatted confirmation or response back to the patient on WhatsApp.

![Live KPI Dashboard](dashboard.png)

## Setup & Import

1. Spin up n8n locally via Docker (`docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`) or n8n Cloud.
2. Open n8n → **Workflows → Import from File** and select `whatsapp-ai-receptionist.json`.
3. Connect your own credentials for:
   - **Google AI Studio (Gemini API)**
   - **Google Sheets & Google Calendar OAuth2**
   - **WhatsApp Cloud API / Provider Bearer Token**
4. Replace the placeholder Sheet ID and Calendar ID inside the five tool nodes, then toggle the workflow to **Active**.
