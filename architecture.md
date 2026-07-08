# Architecture & Data Flow

## Overview

```
[Cowork / Claude Agents]
        │
        ▼
[Supabase DB] ◄──── [App Backend / Edge Functions]
        │                        │
        ▼                        ▼
[React Frontend]         [External APIs]
                         ├── Buffer API
                         ├── HubSpot API
                         └── Microsoft Graph API
```

## Supabase Tables

### agent_tasks
Logs every agent run.
```sql
id          uuid primary key
agent_name  text  -- content-agent, seo-agent, etc.
task_type   text  -- blog_post, social_copy, keyword_research, etc.
input_summary text
output_text text
duration_seconds int
created_at  timestamptz
```

### brand_mentions
Individual mentions found by brand-listener-agent.
```sql
id          uuid primary key
source      text  -- reddit, youtube, amazon, etc.
sentiment   text  -- positive, neutral, negative
topic       text  -- quality, shipping, price, etc.
audience    text  -- hobbyists, engineers, etc.
mention_text text
found_at    timestamptz
```

### brand_reports
Full brand health reports from brand-listener-agent.
```sql
id              uuid primary key
report_date     date
overall_sentiment text
mention_count   int
report_markdown text
created_at      timestamptz
```

### seo_reports
Keyword tracking data from seo-agent.
```sql
id          uuid primary key
keyword     text
volume      int
difficulty  int
current_rank int
intent      text  -- commercial, informational, navigational
report_date date
```

### scheduled_posts
Social posts queued via publishing-agent.
```sql
id              uuid primary key
platform        text
content_summary text
scheduled_at    timestamptz
status          text  -- queued, published, failed
buffer_post_id  text
created_at      timestamptz
```

### alerts
System alerts for the notification center.
```sql
id          uuid primary key
alert_type  text  -- brand_alert, performance_warning, opportunity, task_complete, info
headline    text
detail      text
source      text
is_read     boolean default false
created_at  timestamptz
```

### action_steps
Recommended actions from agents.
```sql
id              uuid primary key
title           text
description     text
priority        text  -- high, medium, low
effort          text  -- quick, medium, heavy
status          text  -- todo, in_progress, done
source_agent    text
assigned_to     text
due_date        date
created_at      timestamptz
```

### design_assets
Canva/HyperFrames outputs from designer-agent.
```sql
id              uuid primary key
platform        text
asset_type      text  -- social_graphic, ad_banner, video, email_header
canva_design_id text
export_url      text
dimensions      text
created_at      timestamptz
```

## API Refresh Strategy

| Data Source | Refresh Interval | Method |
|-------------|-----------------|--------|
| Buffer posts | 15 min | Supabase Edge Function (cron) |
| Buffer analytics | 1 hour | Edge Function |
| HubSpot campaigns | 30 min | Edge Function |
| HubSpot email stats | 1 hour | Edge Function |
| Microsoft Graph | On demand | Client-side OAuth |
| Brand mentions | On agent run | Agent webhook → Edge Function |
| SEO data | On agent run | Agent webhook → Edge Function |
