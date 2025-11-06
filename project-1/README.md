# 📰 Daily News AI Summary Automation

![n8n](https://img.shields.io/badge/Built%20With-n8n-blue)
![OpenAI](https://img.shields.io/badge/AI-OpenAI-green)
![Status-Working](https://img.shields.io/badge/Status-Live-brightgreen)

## 📌 Overview

This n8n workflow automatically:

✅ Fetches the latest news from an RSS source  
✅ Summarizes each article using **OpenAI GPT**  
✅ Creates a clean HTML email template  
✅ Sends the summary report every morning

A perfect example of replacing **manual research** with **fully automated AI reporting**.

---

## 🔁 Workflow Preview

### 🧠 Workflow
![Workflow](./Workflow.png)

### 📩 Result Email
![Result](./Result.png)

---

## 🔧 Nodes & Integrations Used

| Node | Purpose |
|-------|---------|
| RSS Feed | Fetch trending news |
| OpenAI | Summarize articles |
| Function | Format text & HTML |
| Email / SMTP | Send daily report |

---

## ▶️ Try It Yourself

1. Import `DailyNewsAISummary.json` into n8n
2. Add your **RSS source URL**
3. Add your **OpenAI API key**
4. Update SMTP settings
5. Run or schedule with Cron

---

## 📌 Real-World Use Cases

✅ Automated daily newsletter  
✅ CEO / Team morning briefing  
✅ AI-powered content curation  
✅ Social media research automation

---
