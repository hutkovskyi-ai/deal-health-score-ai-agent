# 🩺 Deal Health Score — AI Agent for Zoho CRM

An n8n AI agent that reviews every open deal in Zoho CRM once a week. It reads the deal's calls, notes and tasks, gives the deal a health score from 1 to 10, and alerts the team in Telegram about deals at risk.

## Problem

In a busy pipeline, stalled deals are noticed too late. Managers do not have time to re-read every deal's history, so lost deals often had warning signs weeks before.

## Solution

```mermaid
flowchart LR
    S[Schedule<br/>every Monday 10:00] --> Z[Zoho CRM<br/>all deals]
    Z --> L[Loop over deals]
    L --> F{Problem stage?}
    F -- yes --> SW[Sub-workflow:<br/>calls + tasks + notes]
    SW --> A[AI Agent<br/>Deal Health Score]
    A --> G[Google Sheets<br/>upsert by Deal ID]
    G --> X{Score}
    X -- 1–4 --> C[🔴 Telegram: critical]
    X -- 5–7 --> M[🟡 Telegram: needs attention]
    X -- 8–10 --> N[🟢 no alert]
```

| File | Purpose |
|---|---|
| `deal-health-alerts.json` | Main weekly flow: deals → AI scoring → Google Sheets log → Telegram alerts |
| `deal-health-subworkflow.json` | Sub-workflow called for each deal: fetches Calls, Tasks and Notes from the Zoho API and prepares a compact context for the AI |

## Scoring scale

| Score | Status | Action |
|---|---|---|
| 8–10 | 🟢 Healthy | no alert |
| 5–7 | 🟡 Needs attention | alert to the manager |
| 1–4 | 🔴 Critical | urgent alert |

## Technical highlights

- **Sub-workflow architecture**: data collection is separated from AI reasoning, which keeps the main flow readable and reusable
- **Structured Output Parser with a JSON schema**: the agent always returns a valid score, reason and recommendation
- **Upsert into Google Sheets by Deal ID**: one row per deal, no duplicates
- **Loop over items** with filtering on problem stages, so the LLM does not run on deals that do not need it

## Tech stack

n8n · Zoho CRM API v8 · OpenAI (gpt-5-mini) AI Agent · Google Sheets · Telegram Bot

## How to use

1. Import both JSON files into n8n
2. In the main workflow, open **Execute Workflow** and select the imported sub-workflow
3. Create credentials: Zoho CRM OAuth2, OpenAI, Google Sheets, Telegram
4. Set your Google Sheet ID and Telegram chat IDs

> All API keys, IDs and personal data in this export have been replaced with placeholders (`YOUR_VALUE`, `YOUR_ID`).

---

Built by [Hryhorii Hutkovskyi](https://github.com/hutkovskyi-ai) · AI Automation Specialist
