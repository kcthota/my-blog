---
title: "How I Built My Own Personal AI Assistant"
date: "2026-12-28"
summary: "The architecture, features, and background agents I set up to automate daily life and boost my productivity"
---

I use coding agents like Antigravity and Claude every day, and they have completely changed how I build software. After missing a dentist appointment and constantly forgetting to take my supplements, I wanted to build a personal AI agent that could truly help me with my daily chores, reminders, and tasks. I had previously built a few separate iterations of personal and trading agents, and this project consolidates everything into one system.

Across those iterations, I quickly realized that a personal agent is a fundamentally different problem from a coding agent. Coding agents operate in a structured world: git repositories, markdown specs, tests, and clearly defined architecture diagrams. Personal life has none of that neat structure. It's full of ever-changing context, shifting personal dynamics, real-life events, and things with hard expiry dates - whether that's a bill due date, a credit card perk about to expire, a trip coming up, or a habit I'm trying to keep alive. For a personal agent to be genuinely valuable, it has to understand me over time.

I didn't want an assistant that just makes restaurant reservations or connects to Google Calendar. I wanted a real sidekick: one unified assistant I completely own that builds and retains my personal context, works quietly in the background, is accessible via messaging, and enforces strict guardrails before taking real-world actions.

Here is how I designed its architecture, the features I built into it, and the background agents that help me every day.

### The Architecture

The system is designed to be lightweight enough to run 24/7 on a single small server while still supporting real background automation.

```text
┌──────────────────────────────────────────────────────────┐
│                  Channels (Input / Output)               │
│     Telegram  ·  Email  ·  Web App (PWA)  ·  Webhooks    │
└────────────────────────────┬─────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────┐
│             API Server  +  24/7 Background Worker        │
│   · Reminders & Habit Engine   · Scheduled Subagents     │
│   · Vector Memory & Docs       · Live Dashboards         │
│   · Approval Gates & Security  · Token Usage Tracking    │
└────────────────────────────┬─────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────┐
│                   Agent Brain (Goose)                    │
│     Per-agent model selection with automatic fallback    │
└────────────────────────────┬─────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────┐
│                      External Tools                      │
│   Monarch · Robinhood · DoorDash CLI · Google Calendar   │
└──────────────────────────────────────────────────────────┘
```

Four pieces make the whole thing work together:

**Multiple Channels:** Instead of forcing myself into one app, I can message the assistant from Telegram (including voice notes, photos, and PDFs), forward threads to its dedicated email inbox, or open an installable mobile web app.

![Channels](/images/personal-assistant/channels.jpg?vmw=800)

**A 24/7 Background Worker:** Alongside the main API server, a persistent worker handles scheduled checks, reminder delivery, escalations, and background agent runs-so things happen even when I'm not chatting.

**Flexible Agent Brain:** Each task or background agent can use the right model for the job-a fast, low-cost model for routine checks and a stronger reasoning model for weekly reviews or complex agentic tasks. I have been using Gemini 4 Hydrogen and Gemini Neon in the recent times.

**External Tools:** Using the Model Context Protocol (MCP) and trusted CLIs, the assistant connects to external services like Robinhood for brokerage, Monarch for expense tracking, and DoorDash CLI for placing food delivery orders, with support for OAuth.

### Key Features

#### Proactive Reminders & Habit Tracking

Reminders arrive right in Telegram with one-tap Done and Skip buttons. Important tasks can escalate if ignored, a quick snooze silences non-urgent nudges for the day, and recurring routines track habit streaks automatically.

Reminders can also be conditional: for example, a morning weather check only messages me if rain is actually in the forecast, and stays silent on clear days.

![Channels](/images/personal-assistant/rain.jpg?vmw=600)

#### Long-Term Memory & Knowledge Search

The assistant remembers my preferences, goals, and ongoing context across conversations using vector search. I can also upload documents, notes, or itineraries into a personal knowledge base so it can search and reference them whenever needed.

Each background agent also gets its own isolated memory so it remembers what it already alerted me about and never repeats the same notification twice.

#### Built-In Life-Ops Skills

Beyond chat, I added structured tools for everyday logistics: tracking appointments, recurring bills, memory, and credit card benefits and expiration dates. All this functionality is accessible as stdio MCP tools backed by the same serving application and persistence.

![MCP](/images/personal-assistant/mcp.jpg?vmw=800)

#### Guardrails & Human-in-the-Loop Approvals

To safely connect real tools, I built strict boundaries in from the start:

**Per-agent tool isolation:** Sensitive connections (like financial tools) are locked to the specific agent that needs them, so general chat or inbound emails can never access them.

**Untrusted-input quarantine:** Facts extracted from external emails or web pages are held for my review before entering long-term memory, and external messages can't silently create new background agents.

**Approval cards:** Any consequential action-like submitting an order or executing a trade-pauses for an explicit Approve/Reject tap.

**Budget visibility:** Daily token usage and monthly budgets are tracked automatically so 24/7 background runs never create surprise bills.

![AI Usage](/images/personal-assistant/usage.jpg?vmw=800)

#### Subagents & Trading Agents

The biggest productivity unlock comes from small, focused subagents that run on a schedule. These subagents can access configured MCP servers and built-in tools to automate tasks. Here is a screenshot of a few subagents I have running:

![Subagents](/images/personal-assistant/subagents.jpg?vmw=800)

They proactively send me daily news in the morning, review my daily transactions against the last 30 days to alert me about anything unusual or large, remind me about upcoming bills, and track the credit cards I hold to alert me about expiring benefits-along with a few other use cases.

Trading agents are a separate class of subagents: they are isolated to specific allowlisted MCP servers and have additional constraints around market hours and holidays. I exclusively use the Robinhood MCP for agentic trades.

![Trading](/images/personal-assistant/tradingagents.jpg?vmw=800)

### How It Actually Helps

I have been using this personal agent service for the last few months now, and it truly has been a productivity boost. Here is where it makes the biggest day-to-day difference:

#### Routines, Home & Family

- **Nag-mode habit reminders:** It reminds me to take my multivitamins and supplements, pinging me every 30 minutes on Telegram until I confirm. Often, I see a reminder and still forget because I'm caught up in whatever I'm doing.
- **Tasks vs. appointments:** It understands the difference between a task and an appointment and sends the right kind of reminder automatically.
- **Household & family logistics:** It keeps track of recurring upkeep (replacing air filters, seasonal gutter cleaning, plant pruning, car washes), upcoming doctor and dentist appointments, and the kids' volleyball schedules.

#### Finances & Perks

- **Automatic transaction alerts:** I don't have to manually check transactions across all my accounts; unusual ones get flagged automatically.
- **Expiring credit card benefits:** Across my and my wife's cards, benefits expire on monthly, quarterly, half-yearly, and yearly cycles. The assistant tracks them and flags each one before it expires.
- **Agentic Trading:** Automated agentic trading based on my selected strategies.

#### Frictionless Context & Inbox

- **Dedicated email inbox:** Rather than handing over access to my personal inbox, I simply forward bills and emails to the assistant's own email address so it can track them and set up reminders automatically.
- **Durable personal memory:** Based on my interactions, it stores durable, searchable memories that are automatically available in every agentic run to improve context over time.

### The Cost

The service itself is very cheap to run: it is deployed on an `e2-micro` instance that costs less than $10 a month, and the data is written to a SQLite file backed up to GCS daily. The AI usage itself is around $30 a month, with a large portion of that coming from trading agents that run hourly. Overall, the whole setup costs me under $40 a month.