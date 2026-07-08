# Agent Definitions

This document describes each Boca Bearings marketing agent, what data it produces, and how the app should display and store its outputs.

## content-agent
**Color**: Magenta | **Role**: Content creation

**Inputs**: Topic, product, audience, content type
**Outputs**: Blog post (markdown), social captions, email body, product description
**App Storage**: `agent_tasks` table — task_type="content", output_text, word_count, platform
**Dashboard Signal**: Last content piece title + timestamp

## seo-agent
**Color**: Blue | **Role**: Search optimization

**Inputs**: Page URL, keyword, product category
**Outputs**: Keyword table (keyword, volume, difficulty, intent), page audit checklist, revised meta tags, content brief
**App Storage**: `seo_reports` table — keyword, volume, difficulty, rank, date
**Dashboard Signal**: Top keyword opportunity + estimated monthly volume

## publishing-agent
**Color**: Green | **Role**: Content distribution

**Inputs**: Approved content, target platform(s), scheduling preference
**Outputs**: Scheduled post confirmation (Buffer post ID, publish time), HubSpot campaign ID
**App Storage**: `scheduled_posts` table — platform, content_summary, scheduled_at, status, buffer_post_id
**Dashboard Signal**: Posts scheduled this week count

## vendor-agent
**Color**: Yellow | **Role**: Third-party channel management

**Inputs**: Platform (Amazon/Google/Meta/PR), product, campaign goal
**Outputs**: Amazon listing copy (title, bullets, backend keywords), Google Ads RSA (headlines, descriptions), Meta ad creative (text, concept), press release
**App Storage**: `vendor_outputs` table — platform, asset_type, content, product_skus
**Dashboard Signal**: Last platform updated + asset type

## brand-listener-agent
**Color**: Cyan | **Role**: Brand monitoring

**Inputs**: Brand name, competitor names, channels to monitor, time period
**Outputs**: Brand health report (sentiment %, mention volume, top themes, competitor comparison, action table)
**App Storage**:
  - `brand_mentions` table — source, sentiment, topic, audience, volume_estimate, date
  - `brand_reports` table — report_date, overall_sentiment, mention_count, report_markdown
**Dashboard Signal**: Mention count last 24h + sentiment indicator

## designer-agent
**Color**: Magenta (secondary) | **Role**: Visual asset creation

**Inputs**: Platform, dimensions, purpose, copy/products to feature
**Outputs**: Canva design link, exported asset URL, HyperFrames video file
**App Storage**: `design_assets` table — platform, dimensions, canva_design_id, export_url, asset_type
**Dashboard Signal**: Last design created + platform
