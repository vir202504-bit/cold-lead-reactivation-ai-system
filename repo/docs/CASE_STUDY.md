# Case Study: Cold Lead Reactivation System

**Client:** Real estate sales organization
**Industry:** Real Estate / Property Sales
**Built by:** VIRSpace AI
**Status:** Live & running daily

---

## At a Glance

This automation wakes up every morning at 8 AM, scans the CRM for leads that have gone cold, and tries to win them back through real voice calls and WhatsApp messages — without any human involvement.

| Field | Details |
|---|---|
| Industry / Sector | Real Estate Property Sales |
| Business Function | Lead Re-engagement & Site Visit Booking |
| Tools Used | n8n, Zoho CRM, Bolna AI (Voice), WhatsApp (Unipile), Google Sheets, Groq AI |
| Runs Automatically | Every day at 8:00 AM — no human action needed |
| Time to Go Live | 3–5 business days after onboarding |
| Dashboard | Live performance tracking — calls, visits, WhatsApp, replies |

---

## The Problem

Real estate businesses generate hundreds — sometimes thousands — of leads every month. Most go cold:

- Thousands of leads sit in the CRM with zero follow-up, money already spent acquiring them now wasted
- Sales teams are too busy with hot leads to manually revisit old ones — cold leads get permanently abandoned
- There's no consistent re-engagement process — it depends entirely on individual effort, which is unpredictable
- Missed calls go unanswered, WhatsApp messages never go out — leads quietly lose interest and move to a competitor
- No visibility into what's happening — nobody knows how many leads were contacted, what was said, or what came of it

A single converted lead can be worth lakhs of rupees in commission. Most businesses are sitting on 500 to 5,000 cold leads, doing nothing with them. This system turns that ignored list into active pipeline, automatically.

---

## How It Works — Step by Step

| Step | What Happens |
|---|---|
| 1 — Daily Trigger (8:00 AM) | The automation starts on its own every morning. Nobody presses anything. |
| 2 — Pull Cold Leads from Zoho CRM | Connects to the CRM and pulls all leads inactive for months. |
| 3 — Smart Filter | Filters out leads that don't qualify (already converted, duplicate, or recently contacted) — only genuinely cold leads get called. |
| 4 — Log in Google Sheets | Every lead entering the system is recorded — name, phone, status — so nothing is lost. |
| 5 — AI Voice Call via Bolna | Each lead is called by a Bolna AI voice agent that speaks naturally, reintroduces the property, qualifies interest, and asks to book a site visit. |
| 6A — Lead Books a Visit | Booked immediately; a WhatsApp confirmation is sent automatically. |
| 6B — Lead Not Ready | Property details are sent on WhatsApp instantly to keep the conversation warm. |
| 6C — Missed Call | A WhatsApp message goes out within seconds, so outreach still happens even without a live conversation. |
| 6D — Busy / Retry | The lead is queued for an automatic retry later. |
| 7 — WhatsApp Replies Captured | Any reply is instantly captured, sent to the AI agent, responded to, and logged. |
| 8 — Zoho CRM Updated | Every outcome — booked, interested, not interested, no answer — is written back into the CRM. |
| 9 — Live Dashboard Updated | Updates in real time: successful calls, pending calls, failed calls, site visits booked, WhatsApp sent, and replies received. |

> "Think of it as a tireless sales assistant that calls every cold lead, every single day, handles the conversation, and only hands it over to a human when the lead is ready to visit." — **VIRSpace AI**

---

## What It Produces

| Output | What It Means | Where It Goes |
|---|---|---|
| Booked Site Visit | A cold lead confirmed they want to visit the property | CRM + WhatsApp confirmation to lead |
| WhatsApp — Property Details | Lead interested but not ready to book; receives full property info | Directly to lead's WhatsApp |
| WhatsApp — Missed Call Outreach | Lead didn't pick up; still receives an outreach message | Directly to lead's WhatsApp |
| AI-Replied WhatsApp Response | Lead replied; AI answered and logged it | WhatsApp thread + Sheets log |
| Google Sheets Log | Every lead contacted, outcome, timestamp, next action | Master tracker |
| CRM Status Update | Lead status reflects latest call outcome | Visible to the sales team |
| Live Dashboard Refresh | All metrics updated: calls, visits, WhatsApp, replies | Real-time dashboard |

---

## Live Performance — A Real Run

From a single run, **201 total leads processed**:

| Successful Calls | Pending Calls | Failed Calls | Site Visits Booked | WhatsApp Sent |
|---|---|---|---|---|
| 124 | 45 | 32 | 18 | 86 |

**Overall Success Rate: 51.7%**

Out of 201 total leads processed, 18 booked a site visit and 86 engaged via WhatsApp — over half the cold list reactivated in a single run, with zero manual effort.

---

## Before vs After

| Metric | Before This Automation | After This Automation |
|---|---|---|
| Cold leads contacted per day | 0–5 (manual, inconsistent) | 200+ (automatic, every day at 8 AM) |
| Time spent on cold outreach | 3–5 hours per salesperson/day | 0 hours — fully automated |
| Speed of response to a missed call | Hours, or never | Under 60 seconds via WhatsApp |
| Site visits booked from cold leads | Rare — depends on team effort | Consistent — 18 from 201 in one run |
| CRM data accuracy | Outdated, rarely updated | Auto-updated after every call outcome |
| Manager visibility | None — had to ask the team for updates | Real-time dashboard, always current |
| Lead replies handled | Manually, often missed | AI responds instantly, logged automatically |

---

## Who This Is Best For

- Real estate, ed-tech, financial services — or any business where leads enquire and then go quiet
- 500+ leads sitting in the CRM that haven't been contacted in 60+ days
- Already using Zoho CRM (or any CRM with an API) and want it connected to outreach
- A sales team spending time manually calling cold leads instead of focusing on hot, ready buyers
- Wanting to grow pipeline without hiring more salespeople
- Needing full visibility into outreach — who was called, what happened, what's next

---

## Common Questions

| Question | Answer |
|---|---|
| Does it sound like a robot calling? | No. The voice agent sounds natural and human-like, not a pre-recorded robocall — leads often don't realize they're talking to an AI. |
| What if a lead says they're not interested? | The agent logs the outcome, updates the CRM status, and the lead is excluded from future runs. No one gets harassed. |
| What tools are needed? | A CRM, a WhatsApp Business account, Google Sheets, and access to n8n. |
| What if a lead replies on WhatsApp at midnight? | Handled 24/7 — the AI replies automatically and logs the conversation for the team to review in the morning. |
| Can the voice agent's script be customized? | Yes — written for the specific property, brand voice, and sales process before going live. |
| How long does setup take? | Typically 3–5 business days from the first call to fully live and running. |
| Does this only work for real estate? | No — any business with a lead list and a follow-up problem (education, finance, insurance, etc.) can use it. |

---

## Tools Behind the System

| Tool | What It Does in This System |
|---|---|
| n8n (Automation Platform) | The central brain — connects all tools, runs the logic, handles retries and routing |
| Zoho CRM | Source of cold leads — all lead data is pulled from and written back to the CRM |
| Bolna AI (Voice Agent) | Makes the actual phone calls and handles the conversation with the lead |
| Unipile (WhatsApp) | Sends and receives WhatsApp messages on the business number |
| Google Sheets | Master log of every lead contacted, outcome, and timestamp |
| Groq AI (Language Model) | Powers the AI agent that handles WhatsApp replies intelligently |
| Live Dashboard | Shows all metrics in real time |

---

## Engagement Process

| Step | What Happens |
|---|---|
| 1. Free Discovery Call (30 min) | Review CRM, lead volume, and current follow-up process to confirm fit |
| 2. Custom Proposal | Clear proposal — what gets built, timeline, and cost |
| 3. Build & Configure | Full system setup — CRM connection, voice agent script, WhatsApp, dashboard |
| 4. Testing & Approval | Test batch of 10–20 leads, reviewed before going fully live |
| 5. Go Live + Support | System runs daily at 8 AM, monitored and supported for 30 days |

---

## Contact

**Want this system for your business?**

- 🌐 [virspaceai.com](https://virspaceai.com/)
- 📧 viraj.bhapkar@virspaceai.com
- 📱 +91 99871 42405 / +91 96183 39674

*Confidential — prepared by VIRSpace AI.*
