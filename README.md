# Boca Bearings Marketing Command Center

An internal marketing ops dashboard for the Boca Bearings team — built with Lovable.

## What This App Does

Provides a unified view of all seven Boca Bearings AI marketing agents, their activity, and the data they generate:

| Agent | Role |
|-------|------|
| Content Writer | Blog posts, social copy, emails |
| SEO Specialist | Keyword research, page audits, AI search |
| Publisher | Buffer scheduling, HubSpot email campaigns |
| Vendor Manager | Amazon listings, Google/Meta ads, PR |
| Brand Listener | Social monitoring, sentiment, competitor tracking |
| Designer | Canva graphics, video/motion assets |
| PPC Specialist | Google Ads & Bing Ads analysis, optimization, reporting |

## Agent Ops (Dec 2026)

The marketing agents now match the three AI seats under MARKETING on the Ninety Accountability Chart. Each seat has a folder in `agents/` with its daily playbook. Every weekday it runs as a scheduled Claude task, logs to `data/runs/`, and writes its week-to-date score to Ninety (Marketing scorecard → "AI Agents" group). See **[AGENT_OPS.md](AGENT_OPS.md)**.

The older agent definitions (Content, SEO, Publisher, Vendor, Brand Listener, Designer, PPC) are in `agents/_archive/` for reference.

## Pages

- **Dashboard** — KPI overview, agent status, alerts feed, action steps
- **Agents** — Task history, tool connections, run/schedule agents
- **Alerts** — Brand alerts, performance warnings, opportunities
- **Briefings** — Daily and weekly AI-generated reports
- **Performance** — Social, email, brand, SEO, and PPC analytics
- **Action Steps** — Prioritized kanban board of recommended moves
- **Settings** — API connections, team, notification preferences

## Tech Stack

- React + TypeScript + Tailwind CSS
- Recharts (charts)
- Supabase (database + auth)
- Buffer API (social analytics)
- HubSpot API (email/CRM)
- Microsoft Graph API (M365)
- Google Ads API / Bing Ads API (PPC)

## Getting Started

1. Clone this repo
2. Open [Lovable](https://lovable.dev) and import this repository
3. Follow the prompts in `LOVABLE_PROMPT.md` to bootstrap the app
4. Connect your API keys in the Settings page once the app is running

## Contact

Violet — violet@bocabearings.com
