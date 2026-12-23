# Alive Hub

**The production operations platform behind [Alive Studio](https://www.alivestudio.in).**

Built by **Gopal ([@hasyaspad](https://x.com/hasyaspad))** to run Alive Studio — physical art cafés in Gurgaon & Delhi plus nationwide e-commerce ([shop.alivestudio.in](https://shop.alivestudio.in)). Alive Hub brings the studio's business intelligence, marketing, customer conversations, accounting, studio operations, supply chain and retail into one place, and exposes them to AI agents through a production MCP server.

> **Note on screenshots:** All screenshots below are from the live production system. Financial figures (₹), revenue, customer names, phone numbers, messages and internal URLs have been masked or blurred.

---

## Screenshots

### Business Intelligence & Weekly Scorecard
![Alive Hub Home with the weekly Scorecard (financial figures masked)](assets/scorecard.png)
*Home dashboard: "Do next" action queue and the weekly Scorecard across Experiences, Celebrations and Products. Financial figures masked.*

### Modules
![Alive Hub module switcher (background blurred)](assets/modules.png)
*The module switcher: Home, BI, Ads, Inbox, Studio, Supply Chain, Retail and Settings. The page behind the menu is blurred.*

### Unified WhatsApp Inbox
![Alive Hub unified WhatsApp inbox (customer names and messages masked)](assets/inbox.png)
*Unified inbox across Customers, Conversations, Campaigns and Leads, with awaiting-reply queues per WhatsApp number. Customer names, phone numbers and messages masked.*

### Supply Chain
![Alive Hub Supply Chain module (costs masked)](assets/supply-chain.png)
*Supply Chain home: purchase orders, stock adjustments, transfers, stock counts, review queue and report card. Cost and value figures masked.*

---

## Architecture Overview

Alive Hub is a full-stack TypeScript web application:

- **Frontend / backend:** Next.js (App Router) with React, written in TypeScript
- **Database:** libSQL / Turso, accessed through Drizzle ORM
- **Hosting:** Vercel
- **Integrations:** Shopify and Wix (orders), Meta Cloud API and linked-device bridges (WhatsApp), ad platforms (marketing performance)
- **Agent interface:** an OAuth 2.0 (PKCE) Model Context Protocol (MCP) server

### 8 Live Modules

| # | Module | What it does |
|---|--------|--------------|
| 1 | **Business Intelligence & Weekly Scorecard** | Weekly, monthly, quarterly and half-year scorecards across business lines, with targets and status flags |
| 2 | **Marketing & Ads** | Ad performance, campaigns and marketing reporting |
| 3 | **Media Room** | Media and creative asset workspace |
| 4 | **Unified WhatsApp Inbox** | One inbox for every Alive Studio WhatsApp number: customers, conversations, campaigns and leads |
| 5 | **Accounting** | Books, payments and reconciliation views |
| 6 | **Studio Ops** | Day-to-day operations of the Gurgaon and Delhi art cafés |
| 7 | **Supply Chain** | Purchase orders, stock, transfers, stock counts and supplier workflows |
| 8 | **Retail** | Retail and e-commerce operations |

---

## 117-Tool Production OAuth 2.0 PKCE MCP Server

Alive Hub ships a production MCP server secured with **OAuth 2.0 Authorization Code flow with PKCE**, exposing **117 tools** that let AI agents read and act on real business data:

| Area | Approx. tools |
|------|---------------|
| Supply chain | ~54 |
| Marketing & ads | ~38 |
| Sales | ~12 |
| Scorecard, growth, retail, decision log & wiki | remaining tools |

It is used daily by **Grok Bot** and multi-agent workflows to answer operational questions, prepare actions and log decisions.

### Agent Safety Rulebook

Agent access is governed by an explicit safety rulebook (`0.md`):

- **Preview before writes** — agents show what they intend to change before changing it
- **Human-in-the-loop confirmation** — external sends and bookings require explicit human approval
- **Idempotent retries** — repeated attempts never create duplicate actions
- **Accounting isolation** — financial records are kept apart from general agent write access

---

## How Grok Powers Alive Hub Today

- **Customer chat classification:** Grok is the first-choice model for classifying customer chats across the unified WhatsApp inbox (Meta Cloud API + linked-device bridges).
- **Celebrations lead triage:** Grok helps triage incoming celebrations leads so the team follows up on the right ones first.
- **Daily operational workflows:** Grok Bot runs daily workflows for order fulfillment, courier checks, decision logging and studio operations, all under the agent safety rulebook above.

---

## Real Production Traction

- **760** e-commerce orders across Shopify & Wix in the last 90 days
- **129** business decisions logged in the decision log
- **8** modules used daily by the team

---

## What's Next with Grok

- Deeper Grok API automation for multi-channel inbox triage
- Supply-chain demand forecasting
- Ad-spend anomaly diagnostics
- Open-sourcing our MCP agent-safety patterns

---

## About

Alive Hub is proprietary software built for Alive Studio. This repository is a public showcase of the platform; the application source code is not included.

**Author:** Gopal ([@hasyaspad](https://x.com/hasyaspad)) · [Alive Studio](https://www.alivestudio.in)
