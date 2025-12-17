# Gmail AI Classifier & Auto-Labeler

## Overview
This workflow automatically classifies incoming unread Gmail messages using an AI text classifier and applies appropriate Gmail labels based on the email content. It also extracts the sender’s name to enable personalized downstream processing.

The workflow is designed to reduce inbox clutter and streamline email triage for automation consultants, freelancers, and small teams.

---

## What This Workflow Does
1. Listens for new **unread Gmail messages**
2. Extracts the sender’s name (if available)
3. Classifies the email content into predefined categories using AI
4. Automatically applies Gmail labels based on the classification

---

## Classification Categories
The workflow classifies emails into the following categories:

- **Project Collab**  
  Emails related to project collaboration or client automation requirements

- **Queries**  
  General automation or service-related queries

- **Consultation**  
  Requests for consultation calls from new or existing clients

- **Miscellaneous**  
  Emails that do not match any of the above categories

Each category maps to a specific Gmail label.

---

## Use Cases
- Automated inbox organization
- Lead and consultation request identification
- Client email triage for automation agencies
- Reducing manual email labeling effort

---

## Prerequisites
- n8n v1.x or higher
- Gmail account with OAuth2 access
- Google Gemini (PaLM) API key
- Pre-created Gmail labels corresponding to each category

---

## Nodes Used
- Gmail Trigger
- Information Extractor (LangChain)
- Google Gemini Chat Model
- IF
- Set
- Merge
- Text Classifier (LangChain)
- Gmail (Add Labels)

---

## Configuration Steps
1. Import `workflow.json` into n8n
2. Configure **Gmail OAuth2 credentials**
3. Configure **Google Gemini (PaLM) API credentials**
4. Update Gmail **Label IDs** in the following nodes:
   - Add label to message
   - Add label to message1
   - Add label to message2
   - Add label to message3
5. Ensure Gmail labels already exist in your Gmail account
6. Activate the workflow

---

## Gmail Label Mapping
| Category        | Gmail Label (Example) |
|-----------------|-----------------------|
| Project Collab  | Custom Label ID       |
| Queries         | Custom Label ID       |
| Consultation    | Custom Label ID       |
| Miscellaneous   | CATEGORY_SOCIAL       |

> ⚠️ Label IDs are Gmail-specific. Replace them with your own label IDs.

---

## Environment Variables (Optional)
```env
GOOGLE_GEMINI_API_KEY=