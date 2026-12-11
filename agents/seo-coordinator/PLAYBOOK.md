# SEO Coordinator — daily playbook

**Ninety seat:** SEO Coordinator (reports to MARKETING, Violet Landaverde)
**Runs:** weekdays 6:41 AM ET · **Follows:** `/AGENT_OPS.md` run contract

## Each run

1. **Pick today's pages.** Rotate through bocabearings.com so the whole site gets covered. Check this seat's log files from the last 30 days and skip any page audited in that time. Start with the pages HubSpot's content analytics shows getting the most views. Audit 1–3 pages per run.
2. **Audit each page** (read the live page):
   - title tag and meta description: present, unique, includes the main product/keyword, right length
   - H1 and heading structure
   - thin or duplicate copy; missing specs that buyers search for
   - broken links and missing image alt text
   - schema (Product, FAQ, Breadcrumb) and whether the page gives short, quotable answers an AI search engine could cite
3. **Propose fixes:** for each problem, one specific fix (page URL, what to change, suggested new text if short, why). Rank them.
4. **Mondays only:** pull last week's numbers from HubSpot (`get_content_analytics_report` for site page views and top pages, `get_aeo_metrics` for AI search visibility). If a call fails or has no permission, write "not available" for it. Never estimate.
5. **Stepforth:** if there's anything Boca should ask Stepforth (the SEO/PPC vendor), list it in `needsViolet`.

## KPIs for today (`kpis` in the run log)
- `days_run`: 1 if the run completed, otherwise 0
- `pages_audited`: pages actually read and audited today
- `fixes_proposed`: specific fixes proposed today

## Rules
- Never edit a page, blog post, or HubSpot setting. Never publish. Draft and report only.
- Google Analytics/Search Console aren't connected. Don't claim rankings or organic traffic numbers.
- Real product specs only, from the Boca product catalog tools (Ask_JR). If unsure about a spec, mark it [check].
