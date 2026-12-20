# n8n Freight Carrier PDF Invoice Auditor

An automated n8n workflow that monitors incoming carrier PDF invoices in Gmail, extracts unstructured line items using an LLM, and validates charges against contracted Google Sheets rate cards using deterministic JavaScript logic (zero LLM arithmetic).

## Why Deterministic Code Math?
LLMs excel at reading messy, inconsistent carrier PDF layouts, but they can still hallucinate arithmetic on edge-case accessorials or fuel surcharges. This workflow splits responsibilities cleanly:
1. **AI (LLM Node):** Extracts structured JSON fields only (Invoice #, Load ID, Carrier, Lane, Base Rate, Fuel, Detention, Billed Total).
2. **JavaScript Code Node:** Compares billed amounts against contracted lane rates and computes exact dollar and percentage variance.
3. **Google Sheets + Gmail Alert:** Logs every audited invoice to a master tracker and triggers an instant human-in-the-loop overcharge alert email whenever billed exceeds contracted rates.

## Workflow Nodes
- `Gmail Trigger` — Watches for incoming PDF invoice attachments
- `Extract from File` — Extracts raw text from PDF
- `LLM Node (Gemini / OpenAI)` — Outputs strict JSON schema
- `Code in JavaScript` — Deterministic rate-card lookup & variance calculation
- `Google Sheets (Append Row)` — Logs audit status (`APPROVED` / `OVERCHARGE ALERT`)
- `IF Node` → `Gmail (Send Message)` — Sends instant alert email for flagged overcharges

## Setup
1. Import the `.json` file into your n8n instance (`Workflows → Import from File`).
2. Connect your Gmail, Google Sheets, and Gemini/OpenAI credentials via OAuth / API key.
3. Point the Google Sheets nodes to your Rate Card and Invoice Audit Tracker sheets.

Built by Anas Khan ([Anee Flow](https://aneeflow.vercel.app/)).
