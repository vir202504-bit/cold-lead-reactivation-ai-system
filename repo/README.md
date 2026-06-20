# 🔁 Cold Lead Reactivation System

**An autonomous AI voice + WhatsApp pipeline that wakes up dead CRM leads, books site visits, and updates everything — without a human touching it.**

Built with [n8n](https://n8n.io/), [Bolna AI](https://bolna.ai/) (voice), [Unipile](https://unipile.com/) (WhatsApp), Zoho CRM, Google Sheets, and Groq.

[![n8n](https://img.shields.io/badge/built%20with-n8n-EA4B71?logo=n8n&logoColor=white)](https://n8n.io/)
[![Status](https://img.shields.io/badge/status-live%20%26%20running%20daily-2EA44F)]()
[![Industry](https://img.shields.io/badge/industry-real%20estate%20%2F%20sales-blue)]()

> 📄 This repo is a **case-study / architecture showcase** of a production automation built for a real estate client. The live n8n workflow itself is proprietary and not included — what you'll find here is the system design, logic, results, and reasoning behind it.

---

## 📌 The Problem

Real estate businesses generate hundreds of leads a month — and most of them go cold.

- Thousands of leads sit in the CRM with zero follow-up, after money was already spent acquiring them
- Sales teams are too busy chasing hot leads to ever revisit old ones
- Missed calls go unanswered, WhatsApp messages never go out, and leads quietly move to a competitor
- Nobody has visibility into what was actually tried, or what happened

A single converted lead can be worth lakhs of rupees in commission. Most businesses are sitting on **500–5,000 cold leads** doing absolutely nothing for them.

## 💡 The Solution

Every morning at **8:00 AM**, this system:

1. Pulls every lead from Zoho CRM that's gone quiet for months
2. Calls each one with a natural-sounding **AI voice agent** (Bolna), which re-introduces the property and tries to book a site visit
3. Falls back to an instant **WhatsApp message** (Unipile) if the call is missed, the lead isn't ready, or they're busy
4. Captures and replies to any WhatsApp responses automatically using an AI agent (Groq)
5. Writes every outcome back into Zoho CRM and a Google Sheets log
6. Refreshes a **live dashboard** so the team can see exactly what happened — no chasing anyone for updates

No human action required to run it. A human only gets involved once a lead is actually ready to visit.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A["⏰ Daily Trigger — 8:00 AM"] --> B["📥 Pull Cold Leads from Zoho CRM"]
    B --> C["🧹 Smart Filter — dedupe / exclude converted & recently contacted"]
    C --> D["📝 Log Lead in Google Sheets"]
    D --> E["📞 AI Voice Call via Bolna"]

    E --> F1["✅ Visit Booked"]
    E --> F2["🤔 Interested, Not Ready"]
    E --> F3["📵 Missed Call"]
    E --> F4["🔁 Busy — Queue Retry"]

    F1 --> G1["💬 WhatsApp Confirmation"]
    F2 --> G2["💬 WhatsApp Property Details"]
    F3 --> G3["💬 WhatsApp Outreach (under 60s)"]
    F4 --> E

    G1 --> H["↩️ Capture WhatsApp Replies"]
    G2 --> H
    G3 --> H
    H --> I["🤖 AI Agent Responds (Groq)"]

    I --> J["☁️ Update Zoho CRM Status"]
    G1 --> J
    F1 --> J
    J --> K["📊 Live Dashboard Refresh"]
```

The build is organized into **four n8n sub-workflows**, each with a single responsibility:

| Sub-workflow | Responsibility |
|---|---|
| **Main Workflow** | Daily trigger → pulls & filters cold leads from Zoho CRM → kicks off calling loop |
| **Voice Agent Sub-workflow** | Places the Bolna AI call, polls call status, routes outcome (booked / not ready / missed / busy), triggers the right WhatsApp message |
| **Lead Reply Capture** | Listens for inbound WhatsApp replies, runs sentiment analysis, generates an AI response, logs the conversation |
| **Dashboard Update** | Aggregates results from Google Sheets and pushes live metrics to the dashboard |

<p align="center">
  <img src="assets/workflow-canvas.png" alt="n8n workflow canvas showing the four sub-workflows" width="850">
  <br><em>n8n canvas — the four sub-workflows that make up the system</em>
</p>

---

## 📊 Live Results (Real Run)

From a single day's run across **201 total leads processed**:

| Metric | Result |
|---|---|
| ✅ Successful Calls | **124** |
| ⏳ Pending Calls | **45** |
| ❌ Failed Calls | **32** |
| 🏠 Site Visits Booked | **18** |
| 💬 WhatsApp Messages Sent | **86** |
| **Overall Success Rate** | **51.7%** |

> Over half the cold list reactivated in a single run, with zero manual effort.

<p align="center">
  <img src="assets/dashboard-preview.png" alt="Live performance dashboard" width="850">
  <br><em>Live dashboard — calls, visits, WhatsApp activity, and conversion, updated in real time</em>
</p>

---

## 📈 Before vs After

| Metric | Before | After |
|---|---|---|
| Cold leads contacted per day | 0–5 (manual, inconsistent) | 200+ (automatic, every day at 8 AM) |
| Time spent on cold outreach | 3–5 hrs/salesperson/day | 0 hours — fully automated |
| Speed of response to a missed call | Hours or never | Under 60 seconds via WhatsApp |
| Site visits booked from cold leads | Rare, team-effort dependent | Consistent — 18 from 201 in one run |
| CRM data accuracy | Outdated, rarely updated | Auto-updated after every call outcome |
| Manager visibility | None — had to ask the team | Real-time dashboard, always current |
| Lead replies handled | Manual, often missed | AI responds instantly, logged automatically |

---

## 🧰 Tech Stack

| Tool | Role in the System |
|---|---|
| **n8n** | Orchestration engine — connects every tool, handles routing, retries, and branching logic |
| **Zoho CRM** | Source of cold leads; outcomes written back after every call |
| **Bolna AI** | Places and manages the natural-sounding AI voice calls |
| **Unipile** | Sends and receives WhatsApp messages on the business number |
| **Google Sheets** | Master log of every lead, call outcome, and timestamp |
| **Groq (LLM)** | Powers the AI agent that handles WhatsApp replies intelligently |
| **Custom Dashboard** | Real-time view of calls, visits, WhatsApp activity, and conversion rate |

---

## 🔄 Step-by-Step Flow

| Step | What Happens |
|---|---|
| 1. Daily Trigger | Runs automatically every morning at 8:00 AM — no manual action |
| 2. Pull Cold Leads | Queries Zoho CRM for leads inactive for months |
| 3. Smart Filter | Excludes already-converted, duplicate, or recently-contacted leads |
| 4. Log in Google Sheets | Every lead entering the system is recorded — name, phone, status |
| 5. AI Voice Call | Bolna AI calls the lead, re-introduces the property, qualifies interest |
| 6a. Visit Booked | Booked immediately; WhatsApp confirmation sent automatically |
| 6b. Interested, Not Ready | Property details sent via WhatsApp to keep the conversation warm |
| 6c. Missed Call | WhatsApp outreach sent within seconds, even without a live conversation |
| 6d. Busy | Lead is queued for an automatic retry |
| 7. WhatsApp Replies Captured | Any reply is captured, run through the AI agent, and responded to |
| 8. CRM Updated | Every outcome is written back into Zoho CRM |
| 9. Dashboard Updated | Live metrics refresh in real time |

---

## 🎯 Who This Is Built For

- Real estate, ed-tech, financial services — anywhere leads enquire and then go quiet
- 500+ leads sitting untouched in a CRM for 60+ days
- Teams using Zoho CRM (or any CRM with an API) who want it wired into outreach
- Sales teams spending hours manually calling cold leads instead of working hot ones
- Anyone who wants pipeline growth without hiring more salespeople

---

## ❓ FAQ

**Does it sound like a robot calling?**
No — the AI voice agent sounds natural and human-like. Leads frequently don't realize they're speaking with an AI.

**What if a lead says they're not interested?**
The outcome is logged, the CRM status is updated, and the lead is excluded from future runs.

**What if a lead replies on WhatsApp at midnight?**
Handled 24/7 — the AI replies automatically and logs the conversation for the team to review.

**Can the voice script be customized?**
Yes — script, brand voice, and sales process are tailored per client before going live.

**How long does setup take?**
Typically 3–5 business days from kickoff call to fully live.

**Does this only work for real estate?**
No — any business with a lead list and a follow-up problem (education, finance, insurance, etc.) can use this pattern.

---

## 📁 Repo Structure

```
.
├── README.md                 → you are here
├── docs/
│   └── CASE_STUDY.md          → full written case study
└── assets/
    ├── dashboard-preview.png  → live dashboard screenshot
    └── workflow-canvas.png    → n8n architecture screenshot
```

---

## 📬 About / Contact

Built by **VIRSpace AI** — automation systems for real estate, sales, and lead-generation businesses.

- 🌐 [virspaceai.com](https://virspaceai.com/)
- 📧 viraj.bhapkar@virspaceai.com
- 📱 +91 99871 42405

> This repository documents a real, production system built for a paying client. Implementation details (credentials, raw workflow export, CRM/sheet identifiers) have been withheld to protect client confidentiality and the underlying IP. Get in touch for a live walkthrough or to discuss a similar build for your business.
