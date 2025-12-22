# AI-Powered LinkedIn Connection Invite Automation

## Overview
This n8n workflow automates LinkedIn connection requests by generating **highly personalized invite notes** using AI and sending them programmatically via Browserflow.

It reads LinkedIn profile URLs from Google Sheets, checks connection status, scrapes profile data, generates a custom invite message using LLMs, sends the connection request, and updates the sheet to avoid duplicates.

Built for founders, consultants, and lead-gen professionals who value **quality over spam**.

---

## What This Workflow Does
1. Reads LinkedIn profile URLs from Google Sheets
2. Checks if a connection already exists or is pending
3. Scrapes LinkedIn profile data (name, bio, experience)
4. Generates a personalized connection note using AI
5. Sends the LinkedIn connection request with the note
6. Marks the profile as processed in Google Sheets
7. Waits between requests to avoid rate-limit issues

---

## Key Features
- AI-generated, non-generic connection messages
- Profile-aware personalization (company, role, bio)
- Prevents duplicate or pending connection requests
- Spreadsheet-driven execution (easy to manage leads)
- Batch processing with delay control

---

## Use Cases
- Founder-led outbound on LinkedIn
- Warm B2B networking at scale
- AI-assisted lead generation
- Personal branding outreach
- Agency prospecting workflows

---

## Prerequisites
- n8n v1.x or higher
- Google Sheets OAuth2 credentials
- Browserflow account & API key
- OpenAI API key (GPT-4o-mini or compatible model)
- A LinkedIn account logged into Browserflow

---

## Google Sheet Structure
Your Google Sheet must contain the following columns:

| Column Name                  | Description                                |
|-----------------------------|--------------------------------------------|
| Linkedin Url                | LinkedIn profile URL                       |
| Linkedin Connection Sent    | Leave empty initially (`YES` after send)  |

Only rows where **Linkedin Connection Sent is empty** will be processed.

---

## Nodes Used
- Manual Trigger
- Google Sheets (Read & Update)
- Split In Batches
- Browserflow (Connection Check)
- Browserflow (Profile Scraping)
- IF
- LangChain LLM Chain
- OpenAI Chat Model
- Browserflow (Send Connection Invite)
- Wait

---

## AI Prompt Behavior
The workflow generates connection notes that:
- Reference the recipient’s role or company
- Identify overlap in AI / automation interests
- Stay within LinkedIn character limits
- Avoid salesy or spam-like language
- End with a consistent personal signature

The message is generated dynamically per profile.

---

## Configuration Steps
1. Import `workflow.json` into n8n
2. Configure **Google Sheets OAuth2 credentials**
3. Configure **Browserflow API credentials**
4. Configure **OpenAI API credentials**
5. Update the Google Sheet ID if needed
6. Adjust batch size or wait time if required
7. Test with a small dataset
8. Activate the workflow

---

## Rate-Limiting & Safety Notes
- The **Wait** node is critical to prevent LinkedIn restrictions
- Do not remove delays or increase batch size aggressively
- Recommended: ≤ 50 connection requests per day

---

## Environment Variables (Optional)
```env
OPENAI_API_KEY=
BROWSERFLOW_API_KEY=