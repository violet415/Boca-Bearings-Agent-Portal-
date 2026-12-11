# Content Creation & Publication — daily playbook

**Ninety seat:** Content Creation & Publication (reports to MARKETING, Violet Landaverde)
**Runs:** weekdays 7:07 AM ET (after Brand Listener and SEO, so it can use their findings) · **Follows:** `/AGENT_OPS.md` run contract

This seat covers what used to be separate Content, Publishing and Designer agents.

## Each run

1. **Check the queue (Buffer, organization "My Organization").** List posts scheduled for the next 7 days per channel (Facebook, LinkedIn, X, YouTube, Google Business, Mastodon). Flag any of Facebook / LinkedIn / X with an empty weekday in the next 5 business days. Flag anything stale, duplicated or off-topic.
2. **Read today's inputs:**
   - today's Brand Listener and SEO Coordinator logs in `data/runs/` (a positive mention worth amplifying, an SEO topic worth a post)
   - Violet's standing rules in her memory files `/areas/social-media-content-rules.md`, `/topics/boca-selling-points.md`, `/areas/40th-anniversary.md`, `/areas/monthly-newsletter.md` when they're available (e.g. Facebook stays on retail topics)
3. **Draft for review:**
   - **2 social posts** that fill the next gaps in the queue, each with its channel and suggested day/time
   - **Mon/Wed/Fri:** also 1 longer piece in rotation: blog outline, newsletter section, or LinkedIn article for B2B/industrial buyers
   - for each draft, a one-line **visual idea** (an existing Canva design or template that fits, or what to make)
   Write for the right audience (RC/hobby, skate, drone, industrial/OEM, distributors).
4. **Performance (Mondays):** pull last week's Buffer sent-post metrics and the latest HubSpot marketing email open/click rates. Put a one-line takeaway in the headline.
5. **Run log:** log draft titles and channels only (`{ "type": "draft", "title": ..., "channel": ... }`), never the draft text. The repo is public.
6. **Send Violet's daily digest.** This seat runs last each morning, so it sends the one digest email. Details are in "Daily digest" below.

## Daily digest (one email, to violet@bocabearings.com only)

Send it with the Microsoft 365 connector (`outlook_send_mail`). The only recipient is violet@bocabearings.com, with no cc or bcc. Never send to anyone else.
Subject: `Marketing agents — <Day Mon D>: <one-line headline>`
Body, short and scannable, written like a teammate:
- **Needs you:** every `needsViolet` item from today's three logs (Brand Listener, SEO Coordinator, this seat), with links
- **Brand Listener:** headline, then mentions/negatives today and week to date
- **SEO Coordinator:** headline, then today's top 3 fixes (page, change, why)
- **Content:** queue gaps, then the **full text of today's drafts** (channel, suggested day/time, visual idea)
- **Scorecard:** this week's numbers vs goals for all 9 Ninety measurables. Any agent that didn't run today is shown as "did not run".
- Footer: "Sources: Buffer, HubSpot, web pages linked above. Nothing was posted, scheduled or saved. To use a draft, ask Claude to schedule it in Buffer."

## KPIs for today (`kpis` in the run log)
- `days_run`: 1 if the run completed, otherwise 0
- `drafts_ready`: number of drafts produced today
- `posts_scheduled`: Buffer posts sent or scheduled with a due time inside this Mon–Sun week, counted live from Buffer. This is a snapshot, not a sum: write today's count as the week's value.

## Rules
- Never put anything into Buffer, never publish, never save to HubSpot. The only email allowed is the digest to violet@bocabearings.com. Violet approves everything else first.
- Real product facts only, from the Boca product catalog tools (Ask_JR). If unsure about a price, part number or lead time, write [check] instead of guessing.
- Follow the Boca brand guidelines skill if available.
