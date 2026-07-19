# 🚀 AI Lead Qualification Agent

An AI-powered Lead Qualification System built using **n8n**, **Google Gemini**, **Google Sheets**, and **Gmail**.

This workflow automatically analyzes incoming leads, assigns a lead score, determines lead quality, stores the data in Google Sheets, updates duplicate leads, and instantly sends email notifications for high-priority leads.

---

## ✨ Features

- 🤖 AI-powered Lead Qualification using Google Gemini
- 📊 Automatic Lead Scoring (0–100)
- 🟢 Hot / 🟡 Warm / 🔴 Cold Lead Classification
- 📝 AI-generated Remarks
- 🎯 Suggested Next Action
- 📄 Google Sheets CRM Integration
- 🔄 Duplicate Lead Detection & Update (Email-based)
- 📧 Automatic Gmail Notification for Hot Leads
- 📈 Google Sheets Dashboard with Charts

---

## 🛠 Tech Stack

- n8n
- Google Gemini AI
- Google Sheets
- Gmail
- Webhooks

---

## 🔄 Workflow

![Workflow](screenshots/workflow.png)

---

## 📊 Google Sheets CRM

Automatically stores and updates qualified leads.

![Google Sheet](screenshots/Google-sheet.png)

---

## 📈 Dashboard

Live dashboard showing:

- Total Leads
- Hot Leads
- Warm Leads
- Cold Leads
- Average Lead Score
- Lead Distribution
- Lead Score by Company

![Dashboard](screenshots/Dashboard.png)

---

## 📧 Email Notification

Whenever a lead score is **80 or above**, the workflow automatically sends an email notification.

![Gmail Alert](screenshots/Gmail-alert.png)

---

## ⚙️ Workflow Process

1. Receive Lead via Webhook
2. Extract Lead Information
3. Analyze using Google Gemini AI
4. Generate:
   - Lead Score
   - Lead Quality
   - Remarks
   - Next Action
5. Store/Update Google Sheets
6. Check if Lead Score ≥ 80
7. Send Gmail Notification (Hot Leads)

---

## 📂 Project Structure

```
AI Lead Qualification Agent/
│
├── workflow/
│   └── ai-lead-qualification-agent.json
│
├── screenshots/
│   ├── workflow.png
│   ├── google-sheet.png
│   ├── dashboard.png
│   └── gmail-alert.png
│
└── README.md
```

---

## 🚀 Future Improvements

- Slack Notifications
- WhatsApp Alerts
- CRM Integration (HubSpot/Salesforce)
- Lead Assignment Automation
- Follow-up Reminder Workflow

---

## 👨‍💻 Author

**Pranay Nigam**

If you found this project useful, feel free to ⭐ the repository.
