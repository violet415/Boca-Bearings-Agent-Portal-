# Agent Ops — how the marketing agents run

Each agent is one **seat** on Boca's Ninety Accountability Chart, under MARKETING (Violet Landaverde).
Each seat has a **folder** here, and a **scheduled task** in Claude does the work every weekday.

```
agents/<seat>/PLAYBOOK.md   what the agent does each day (edit this to change its job)
agents/<seat>/seat.json     Ninety seat id, KPIs, Ninety measurable ids, schedule
data/runs/<seat>/<date>.json  one log file per run (written by the agent)
data/agent-runs.json        index of recent runs, read by the Command Center "Agent Ops" page
```

| Seat | Folder | Runs (ET, Mon–Fri) |
|---|---|---|
| Brand Listener Agent | `agents/brand-listener` | 6:13 AM |
| SEO Coordinator | `agents/seo-coordinator` | 6:41 AM |
| Content Creation & Publication | `agents/content-creation-publication` | 7:07 AM |
| Daily digest email to Violet | sent by Content Creation & Publication at the end of its run | ~7:15 AM |

## Run contract (every agent, every run)

1. **Read** `agents/<seat>/PLAYBOOK.md` and `agents/<seat>/seat.json` from this repo, plus this file.
2. **Do the day's work** in the playbook. Draft and report only. An agent never publishes, posts, edits a live page, or saves to HubSpot or Buffer. The only email allowed is the one daily digest to violet@bocabearings.com, which Content Creation & Publication sends. Violet approves everything else first.
3. **Write the run log** to `data/runs/<seat>/<YYYY-MM-DD>.json` (shape below) and add a summary entry to the top of `data/agent-runs.json` (keep the newest 300 entries). Commit with message `run: <seat> <YYYY-MM-DD> <status>` and push to `main`. If the push is rejected, `git pull --rebase` and push again (other agents push the same morning).
4. **Score Ninety.** Week-to-date totals cover this Monday through today, from this week's log files for the seat. Write each one to its measurable in `seat.json` with the Ninety connector's `put_scorecard_scores_v1`. Use the Wednesday of the current week as the period date (Ninety's weeks run Mon–Sun, and a mid-week date avoids landing in the wrong week). Add a short note, e.g. "Thu: 2 new mentions (Reddit, YouTube)". Exception: a KPI whose `weekly` text in `seat.json` says it is a snapshot gets today's measured value for the week, not a sum of daily logs.
5. If any step fails, still write the log with `"status": "partial"` or `"failed"` and the reason in `errors`. Never guess a number. Use `null` for anything not measured.

**Privacy:** this repo is public. Logs hold counts, one-line headlines, and links to public pages only. No draft copy, no customer or contact names, no emails, and no HubSpot record details. Full drafts and details go in Violet's daily digest email.

## Run log shape — `data/runs/<seat>/<date>.json`

```json
{
  "seat": "brand-listener",
  "seatName": "Brand Listener Agent",
  "date": "2026-12-14",
  "ranAt": "2026-12-14T11:13:40Z",
  "status": "ok",
  "headline": "4 new Boca mentions, all neutral/positive; VXB launched a ceramic promo.",
  "kpis": { "days_run": 1, "mentions_tracked": 4, "negative_mentions": 0 },
  "weekToDate": { "days_run": 1, "mentions_tracked": 4, "negative_mentions": 0 },
  "needsViolet": ["Reply-worthy Reddit thread on 608 noise"],
  "items": [
    { "type": "mention", "title": "r/rccars thread recommends Boca ceramics", "url": "https://...", "sentiment": "positive" }
  ],
  "sources": ["WebSearch", "reddit.com", "youtube.com"],
  "errors": [],
  "ninetySynced": true
}
```

`kpis` = today's values. `weekToDate` = what was written to Ninety.

## Index entry — `data/agent-runs.json`

```json
{ "updatedAt": "<ISO>", "runs": [
  { "seat": "...", "seatName": "...", "date": "...", "ranAt": "...", "status": "...",
    "headline": "...", "kpis": {}, "weekToDate": {}, "needsVioletCount": 0,
    "ninetySynced": true, "file": "data/runs/<seat>/<date>.json" }
]}
```
