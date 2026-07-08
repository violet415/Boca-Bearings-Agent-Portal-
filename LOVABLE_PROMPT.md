# Boca Bearings Marketing Command Center — Lovable App Spec

## Project Overview

Build a **Marketing Command Center** web application for Boca Bearings — a precision bearing company. The app is a unified dashboard where the marketing team can monitor all six AI marketing agents, receive alerts and briefings, track performance metrics, and view prioritized action steps.

This is an **internal tool** for the Boca Bearings marketing team (not customer-facing). Design it to feel like a professional ops dashboard: clean, data-dense, and actionable.

---

## Tech Stack

- **Frontend**: React + TypeScript + Tailwind CSS
- **Charts**: Recharts
- **Icons**: Lucide React
- **State**: React Query for data fetching, Zustand for UI state
- **Auth**: Simple email/password (single team, no roles needed)
- **Backend**: Supabase (database + auth + edge functions)
- **APIs to integrate**: Buffer (social), HubSpot (CRM/email), Microsoft Graph (M365)

---

## App Structure — Pages & Navigation

### Sidebar Navigation (always visible)
- 🏠 **Dashboard** (home/overview)
- 🤖 **Agents** (agent status hub)
- 🔔 **Alerts** (notification center)
- 📋 **Briefings** (daily/weekly summaries)
- 📊 **Performance** (metrics & analytics)
- ✅ **Action Steps** (prioritized recommendations)
- ⚙️ **Settings** (API keys, preferences)

Brand colors: use a dark navy sidebar (`#0f172a`) with white text, and a light gray main content area (`#f8fafc`). Accent color: amber/gold (`#f59e0b`) to reflect Boca Bearings' engineering precision aesthetic.

---

## Page 1: Dashboard (Home)

A command center overview. Think mission control.

### Layout
- Top row: 4 KPI cards side by side
- Middle: Agent Status grid (6 agent cards) + Alerts feed (side by side)
- Bottom: Quick performance chart + Today's Action Steps

### KPI Cards (top row)
1. **Active Agents** — count of agents that ran today (e.g., "4 / 6 active")
2. **Open Alerts** — unread alerts count, color-coded red if >3
3. **Scheduled Posts** — posts queued in Buffer this week
4. **Brand Mentions** — new brand mentions found in last 24h

### Agent Status Grid (6 cards)
One card per agent. Each card shows:
- Agent color dot (matching their assigned color: magenta=content, blue=SEO, green=publishing, yellow=vendor, cyan=brand-listener, magenta=designer)
- Agent name (human-readable: "Content Writer", "SEO Specialist", "Publisher", "Vendor Manager", "Brand Listener", "Designer")
- Last active timestamp (e.g., "2 hours ago")
- Last task completed (one-line summary, e.g., "Wrote blog post: Ceramic bearings for drones")
- Status badge: Active / Idle / Needs Attention
- "View Details" button → links to agent detail view

### Alerts Feed (sidebar on dashboard)
- Last 5 alerts, newest first
- Each alert has: icon, type label, short message, timestamp
- "View All Alerts" link at bottom

### Performance Sparkline
- Small 7-day trend chart for: social engagement, email open rate, brand mentions
- Three lines, one per metric, with a legend

### Today's Action Steps
- Numbered list, max 5 items
- Each item: priority badge (High/Medium/Low) + action text + assigned agent name
- Checkbox to mark done

---

## Page 2: Agents

Detailed view of all six agents.

### Agent Cards (expanded)
Each agent gets a full card with:
- Header: agent name, color, status badge, model info
- **Last 5 Tasks**: table with columns: Date | Task | Output | Duration
- **Tools Connected**: icons/chips for each connected service (HubSpot, Buffer, M365, Canva, etc.)
- **Stats this week**: tasks run, content pieces created, estimated time saved
- **Run Agent** button (opens a modal to type a prompt and trigger the agent)
- **Schedule Agent** button (set a recurring task)

### Agent Detail Modal (when clicking Run Agent)
- Large text area: "What do you want this agent to do?"
- Suggested prompts (3 quick-start chips relevant to that agent)
- Submit button
- Output appears in a results panel below

---

## Page 3: Alerts

A full notification center.

### Alert Types & Icons
- 🔴 **Brand Alert** — negative mention detected online
- 🟡 **Performance Warning** — metric dropped below threshold (e.g., engagement rate fell 20%)
- 🟢 **Opportunity** — trending topic or keyword the brand should act on
- 🔵 **Task Complete** — agent finished a scheduled task
- ⚪ **Info** — general update

### Alert List
- Filterable by type, date range, agent
- Each alert row: icon | type | headline | detail text | source | timestamp | action button
- Action button varies by type: "Create Content" / "View Post" / "Dismiss" / "Take Action"
- Bulk dismiss / mark all read

### Alert Settings
- Toggle which alert types to show
- Set thresholds (e.g., "Alert me when engagement drops >15%")
- Email notification toggle (daily digest vs. real-time)

---

## Page 4: Briefings

Auto-generated summaries delivered on a schedule.

### Briefing Types
- **Daily Briefing** (generated each morning): yesterday's agent activity, top 3 alerts, today's scheduled content, quick wins
- **Weekly Brand Report** (generated Monday): brand sentiment summary, share of voice vs. competitors, top performing content, SEO movement, recommended focus areas for the week

### Briefing List View
- Cards sorted newest first
- Each card: briefing type badge, date, headline summary, "Read Full Briefing" expand button
- Full briefing renders as a structured report with sections and data

### Briefing Detail
- Formatted report view with sections, bullet points, and embedded mini-charts
- "Share via Email" button (sends to team)
- "Export PDF" button
- Agent attribution: shows which agents contributed data

### Schedule Settings
- Choose delivery time for daily briefing
- Choose day/time for weekly report
- Add team member emails to auto-send list

---

## Page 5: Performance

Full analytics dashboard pulling from Buffer, HubSpot, and brand monitoring.

### Tabs
1. **Social** (Buffer data)
2. **Email** (HubSpot data)
3. **Brand** (web mentions / brand listener data)
4. **SEO** (keyword rankings, traffic trends)

### Social Tab
- Date range picker (last 7 / 30 / 90 days)
- Total impressions, engagements, followers gained (KPI row)
- Line chart: daily impressions by platform (LinkedIn, Instagram, Facebook)
- Bar chart: top 5 posts by engagement (post thumbnail, caption snippet, platform icon, like/comment/share counts)
- Platform breakdown pie chart

### Email Tab
- Campaigns sent, avg open rate, avg click rate, unsubscribes (KPI row)
- Line chart: open rate and click rate over time
- Campaign table: name | send date | list size | opens | clicks | revenue attributed
- Best-performing subject line callout

### Brand Tab
- Total mentions, positive %, negative %, neutral % (KPI row with sentiment gauge)
- Mention volume over time (area chart)
- Sentiment breakdown by platform (stacked bar)
- Top keywords associated with brand (word cloud or tag list)
- Competitor comparison table: Brand | Mentions | Avg Sentiment | Top Platform

### SEO Tab
- Organic sessions, keyword rankings tracked, top keyword (KPI row)
- Keyword table: keyword | current rank | last week rank | change | monthly volume | intent
- Trending topics card (keywords the brand should target based on recent search trends)

---

## Page 6: Action Steps

A prioritized, assignable to-do list generated by the agents.

### Structure
- Kanban board with 3 columns: **To Do** | **In Progress** | **Done**
- Each action card contains:
  - Priority badge: 🔴 High / 🟡 Medium / 🟢 Low
  - Title (action to take)
  - Description (why this matters, data backing it)
  - Source agent (e.g., "Recommended by Brand Listener")
  - Effort estimate (Quick / Medium / Heavy)
  - Assigned to (dropdown: Content, SEO, Publishing, Vendor, Designer agent — or "Me")
  - Due date
  - "Run Agent" shortcut button

### Filters
- By priority, by agent, by effort, by date added

### Add Action Step
- Manual add button
- Or auto-generated from agent outputs (agents push recommended actions here automatically)

---

## Page 7: Settings

- **API Connections**: status tiles for Buffer, HubSpot, Microsoft 365, Canva — shows connected/disconnected, last synced, test connection button
- **Agent Preferences**: toggle each agent on/off, set default schedules
- **Notification Preferences**: email alerts, in-app alerts, thresholds per metric
- **Team Members**: invite teammates by email
- **Branding**: upload Boca Bearings logo for the app header

---

## Data & API Integration Notes

### Buffer Integration
- Use Buffer API v1 to fetch: scheduled posts, published posts, analytics per channel
- Refresh every 15 minutes

### HubSpot Integration
- Use HubSpot Marketing API to fetch: campaign list, email stats, contact counts
- Use HubSpot CRM API for contact/deal data if needed

### Microsoft Graph (M365)
- Use Graph API to fetch SharePoint documents and Outlook email activity relevant to marketing
- Requires OAuth 2.0 flow in Settings

### Brand Monitoring
- Store brand listener agent outputs in Supabase
- When brand-listener-agent runs, its report is parsed and stored as structured rows (mention, sentiment, source, date)
- Performance page reads from this table

### Agent Activity Log
- Every time an agent runs (via the app or via Cowork), log: agent name, task, timestamp, output summary, duration
- This powers the agent cards on the Agents page and the Dashboard overview

---

## Design System Notes

- **Font**: Inter (clean, professional)
- **Dark sidebar**: `#0f172a` (navy)
- **Content background**: `#f8fafc` (light gray)
- **Card background**: white, with subtle shadow
- **Accent**: `#f59e0b` (amber) for CTAs, active states, highlights
- **Success**: `#10b981` (green)
- **Warning**: `#f59e0b` (amber)
- **Danger**: `#ef4444` (red)
- **Border radius**: 8px on cards, 6px on buttons
- **Typography scale**: 14px base, 18px section headers, 24px page titles

---

## MVP Scope (build this first)

If building incrementally, prioritize in this order:
1. Dashboard page (static/mock data OK for v1)
2. Agents page with status cards and Run Agent modal
3. Alerts page (read from Supabase)
4. Action Steps kanban
5. Performance page with real API data
6. Briefings page
7. Settings + live API connections

---

## Sample Lovable Prompt (paste this to start)

> Build a Marketing Command Center web app for Boca Bearings, a precision bearing company. It's an internal dashboard for the marketing team to monitor 6 AI agents (Content Writer, SEO Specialist, Publisher, Vendor Manager, Brand Listener, Designer), receive performance alerts, read daily and weekly briefings, track social/email/brand/SEO analytics, and manage prioritized action steps.
>
> Use React, TypeScript, Tailwind, Recharts, and Supabase. Dark navy sidebar (#0f172a), light gray content area (#f8fafc), amber accent (#f59e0b). Pages: Dashboard, Agents, Alerts, Briefings, Performance, Action Steps, Settings.
>
> Start with the Dashboard page. Show: 4 KPI cards (Active Agents, Open Alerts, Scheduled Posts, Brand Mentions), a 6-card agent status grid (one per agent with color dot, last task, status badge), an alerts feed, a 7-day performance sparkline, and today's top 5 action steps. Use realistic mock data for Boca Bearings marketing context.

