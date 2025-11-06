# 🛡️ AI Phishing Email Detection Workflow

![n8n](https://img.shields.io/badge/Built%20With-n8n-blue)
![OpenAI](https://img.shields.io/badge/AI-OpenAI-green)
![Security](https://img.shields.io/badge/Use-Case-Cybersecurity-red)

## 📌 Overview

This workflow scans incoming emails and classifies them as **legitimate** or **phishing** using:

✅ OpenAI semantic analysis  
✅ Suspicious keyword detection  
✅ Sender domain validation  
✅ Link scanning for unsafe URLs

---

## 🔁 Workflow Preview

### 🔍 Detection Workflow
![Workflow](./Workflow.png)

### ✅ Classification Result
![Result](./Result.png)

---

## 🔧 Nodes Used

| Node | Function |
|------|----------|
| IMAP / Gmail | Read incoming emails |
| Regex | Extract links & suspicious words |
| OpenAI | AI-based phishing classification |
| IF | Block or alert |
| Email / Telegram | Send result notification |

---

## 🛡️ Cybersecurity Use Cases

🔒 Office mailbox filtering  
🔔 Security alerting bot  
🛑 Auto-quarantine dangerous messages

---
