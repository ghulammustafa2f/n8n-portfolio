# 🌐 Website Uptime Monitoring & Alerting System

![n8n](https://img.shields.io/badge/Built%20With-n8n-blue)
![Automation](https://img.shields.io/badge/Use-Case-SRE%2FDevOps-yellow)
![Alerts](https://img.shields.io/badge/Alerts-Telegram%20%7C%20Email-blue)

## 📌 Overview

This workflow checks if a website is online and measures:

✅ HTTP response code  
✅ Server uptime  
✅ Response time (ms)  
✅ Auto-alerts if site is down or slow

---

## 🔁 Workflow Preview

### 🛠️ Workflow
![Workflow](./Workflow.png)

### 🚨 Alert Result
![Result](./Result.png)

---

## 🔧 Nodes Used

| Node | Purpose |
|------|---------|
| HTTP Request | Ping website |
| IF | Check response time & status |
| Telegram / Email | Send alerts |
| Cron | Run check every X minutes |

---

## 🔔 Alerts Example

🟥 **DOWN:** "Website returned 500"  
🟧 **SLOW:** "Response time > 2000ms"  
🟩 **OK:** "Website running normally"

---

## 🌍 Use Cases

✅ Personal website monitoring  
✅ Client website uptime SLA  
✅ SaaS status page alerts  
✅ Hosting / DevOps monitoring

---
