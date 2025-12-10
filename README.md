# AI Job Interview Email Auto-Responder (n8n + Gmail + Gemini 2.5 Flash)

> **Short pitch:**  
> An event-driven AI workflow that reads incoming job/interview emails, generates a professional reply using Google Gemini 2.5 Flash, and saves it as a Gmail draft – with keyword filtering, daily usage limits, and human-in-the-loop control.

---

## 🌟 Why this project exists

When you are actively interviewing, your inbox fills with recruiter emails:
interview invites, follow-ups, offers, rejections. Manually writing thoughtful replies is
time-consuming and easy to get wrong under pressure.

This workflow turns Gmail + n8n + Gemini into a **personal AI assistant** that:

- Watches your inbox for **job / interview / HR emails**
- Generates a **polite, tailored reply** with Gemini 2.5 Flash
- Saves the reply as a **Gmail draft** (you stay in control)
- Enforces a **hard limit of 3 AI calls per day** to protect API credits

It’s designed as a **production-style automation**, not just a toy demo.

---

## ✨ Key features

- **Event-driven Gmail Trigger**  
  New messages in your inbox automatically trigger the workflow.

- **Smart job-email filter**  
  Only emails whose snippet or sender matches keywords like  
  `interview`, `job`, `application`, `offer`, `hr@`, `careers@` are processed.

- **Daily rate limiting (3/day)**  
  A JavaScript Code node uses n8n’s static workflow data to cap AI calls at 3 per day,
  preventing accidental credit burn on the LLM.

- **Gemini 2.5 Flash integration**  
  Uses the `models/gemini-2.5-flash:generateContent` endpoint to generate concise,
  professional replies from the original email snippet.

- **Human-in-the-loop via Gmail Drafts**  
  The workflow never sends emails directly – it creates a **draft** you can review and edit.

- **Configurable and extensible**  
  Easy to extend with:
  - multi-language replies (EN/DE)
  - resume-aware prompts
  - Slack / Telegram notifications
  - Gmail labels (“Interview”, “Offer”, etc.)

---

## 🧱 Architecture overview

High-level flow:

```text
Gmail Trigger (new message)
        ↓
IF (job / interview keyword filter)
        ↓ (true)
Code (JavaScript) – daily limit (max 3 AI calls/day)
        ↓
HTTP Request → Google Gemini 2.5 Flash (generateContent)
        ↓
Gmail – Create Draft (AI reply saved as draft)