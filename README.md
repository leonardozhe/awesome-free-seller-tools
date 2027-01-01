# Awesome Free Seller Tools

**English** | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md)

Free tools for indie sellers and cross-border ecommerce operators: verified free tiers, hard limits, concrete workflow notes, and the pitfalls that show up when you run a small store.

Curated by [IndieSellerStack](https://indiesellerstack.com). This list focuses on tools that can cover a storefront or landing page, funnels and email, print-on-demand, market data, analytics, and search work at a $0 software budget. "Free" here means a $0 software tier, not $0 total cost—domains, hosting, shipping, payment fees, ads, and overages are still real money. Useful whether you run Shopify, WooCommerce, or a static storefront.

## How to read this list

- Every free-tier limit below was checked against the vendor's official pricing or limits documentation on **2026-12-26** (date stamped per entry). Vendors change quotas; recheck before you commit.
- **Hands-on status is explicit.** "Early testing" means a free account was opened but an end-to-end workflow was not finished. "Untested by us" means limits come from official documentation only—no hands-on claim. No ratings, income estimates, or invented volume figures.
- `†` marks an affiliate link; the single-line disclosure is in small print at the bottom.

## Contents

- [Automation & Ops](#automation--ops)
- [Storefront, Funnels & Email](#storefront-funnels--email)
- [Print-on-Demand](#print-on-demand)
- [Product & Market Data](#product--market-data)
- [Analytics & Search Performance](#analytics--search-performance)
- [SEO & Keyword Research](#seo--keyword-research)
- [Free Infrastructure & Back-Office](#free-infrastructure--back-office)
- [Contributing](#contributing)
- [License](#license)

## Automation & Ops

### Make †

**What it does:** Visual no-code automation across 3,500+ apps. Typical seller flows: new order → Google Sheets, abandoned checkout → email, form submission → CRM/notification.

**Free tier & hard limits (checked 2026-12-26):** $0: 1,000 credits/month (1 standard module operation = 1 credit; some AI modules cost more), max 2 active scenarios, 15-minute minimum interval between scheduled runs, 5-minute max scenario run time, 5 MB max file size, 512 MB data transfer, 7-day execution log retention, no Make API access. Official [pricing](https://www.make.com/en/pricing) · [credits guide](https://help.make.com/credits-and-operations).

**Fits / skip:** Fits 1–2 simple scheduled or trigger-based flows at low volume. Skip if you need sub-15-minute polling, more than 2 active scenarios, API access, or heavy loops on free—self-hosted n8n or a paid tier fits better.

**Workflow note:** Start with one trigger (new order, or scheduled "search rows"), add a Router right after it to drop records missing an SKU or shipping country, then append clean rows to Google Sheets. Keep one scenario per job and map fields explicitly.

**Pitfall:** Credits are billed per module run, not per scenario: a 6-module flow running every 15 minutes is 576 module runs/day, so 1,000 credits last under 2 days. The 15-minute minimum interval also rules out time-critical order alerts on free.

**Hands-on:** Early testing — free account opened Dec 2026; end-to-end seller workflows still in progress ([early findings](https://indiesellerstack.com/reviews/make/)).

**Links:** [Official pricing](https://www.make.com/en/pricing) · [Credits guide](https://help.make.com/credits-and-operations) · [Affiliate shortlink](https://go.indiesellerstack.com/make?src=github)†

### n8n (self-hosted, non-affiliate)

**What it does:** Self-hosted workflow automation with visual nodes, code nodes, webhooks, cron triggers, and HTTP/database integrations.

**Free tier & hard limits (checked 2026-12-26):** Free Community Edition, self-hosted, with no vendor execution quota—you pay for the server and your maintenance time. The Sustainable Use License allows free use for internal business, personal, or non-commercial use; reselling or hosting n8n for others as a service is not allowed. Community Edition omits SSO, environments, external secrets, external binary storage, log streaming, multi-main mode, team projects, and Git version control (queue mode is included). Official [pricing](https://n8n.io/pricing/) · [license](https://docs.n8n.io/sustainable-use-license/) · [Community features](https://docs.n8n.io/deploy/host-n8n/community-edition-features).

**Fits / skip:** Fits technical sellers who need more than 2 workflows, one-minute schedules, or custom HTTP logic and can maintain a VPS. Skip if you want a managed service, need SSO/team sharing, or cannot own upgrades, backups, and webhook security.

**Workflow note:** Run n8n behind an HTTPS reverse proxy, persist to Postgres (or SQLite for small setups), back up the encryption key and workflow exports, and keep credentials in n8n's credential store instead of hardcoded headers. Use error workflows and retry settings on every webhook/cron trigger.

**Pitfall:** "Free" shifts cost to ops: upgrades, backups, TLS, and alerting are yours. The license forbids offering n8n as a hosted service, and missing Community features (SSO, external secrets, log streaming) become blockers as soon as a team or compliance review joins.

**Hands-on:** Untested by us — official pricing, license, and docs verified 2026-12-26.

**Links:** [Official pricing](https://n8n.io/pricing/) · [Community features](https://docs.n8n.io/deploy/host-n8n/community-edition-features) · [License](https://docs.n8n.io/sustainable-use-license/)

## Storefront, Funnels & Email

### Systeme.io †

**What it does:** All-in-one funnel builder with landing pages, email campaigns, automation rules, checkout, blog, and courses.

**Free tier & hard limits (checked 2026-12-26):** $0 forever, no credit card: up to 2,000 contacts, 3 sales funnels, 1 automation rule, 1 email campaign, 1 custom domain, 1 blog, 1 course, 1 affiliate program, 500 students, unlimited emails sent, 0% platform transaction fees. Official [pricing](https://systeme.io/pricing). Startup is $17/month for 5,000 contacts, 10 funnels, and 5 courses.

**Fits / skip:** Fits a solo seller validating one lead-magnet or product funnel with a simple follow-up sequence. Skip if you need multiple live automation rules or email campaigns, more than 3 funnels, or more than 2,000 contacts without upgrading.

**Workflow note:** Keep one funnel for the lead magnet and one automation rule that tags the contact and sends the delivery email. Add your custom domain, complete the domain/DNS verification, and send a seed test before importing a list.

**Pitfall:** The limits are hard caps, not soft warnings: 1 automation rule, 1 email campaign, 1 custom domain, 3 funnels. "Unlimited emails" is a sending limit, not an inbox guarantee—unauthenticated domains and dirty lists still hurt deliverability.

**Hands-on:** Early testing — free account opened Dec 2026; funnel/email sequence still in progress ([early findings](https://indiesellerstack.com/reviews/systeme-io/)).

**Links:** [Official pricing](https://systeme.io/pricing) · [Affiliate shortlink](https://go.indiesellerstack.com/systeme-io?src=github)†

### Astro + Cloudflare Pages (non-affiliate)

**What it does:** Static-first site generator (Astro) plus Git-driven static hosting (Cloudflare Pages) for landing pages, blogs, docs, and catalog/SEO pages.

**Free tier & hard limits (checked 2026-12-26):** Astro is MIT-licensed and free ([license](https://github.com/withastro/astro/blob/main/LICENSE)). Cloudflare Pages Free: unlimited sites, seats, static requests, and bandwidth; 500 builds/month per account (1 concurrent build, 20-minute timeout), 20,000 files per site, 25 MiB max file size, 100 custom domains per project. Static asset requests are free and unlimited; Pages Functions count against Workers Free (100,000 requests/day, 10 ms CPU). Official [limits](https://developers.cloudflare.com/pages/platform/limits/) · [Functions pricing](https://developers.cloudflare.com/pages/functions/pricing/).

**Fits / skip:** Fits technical sellers who want fast static SEO pages and Git-based deploys. Skip if you need a visual point-and-click editor, a site with more than 20,000 files, or individual assets over 25 MiB (move large media to R2 or an image host).

**Workflow note:** Connect the repo with build command `npm run build` and output directory `dist`; set the custom domain; use `_headers` for static caching; batch content commits to stay under 500 builds/month; keep images under 25 MiB.

**Pitfall:** 500 builds/month and one concurrent build are account-wide, so "build on every push" burns the quota fast. Static requests are unlimited, but Pages Functions are bound by Workers Free's 100k/day and 10 ms CPU limits.

**Hands-on:** Untested by us — official docs and license verified 2026-12-26.

**Links:** [Astro license](https://github.com/withastro/astro/blob/main/LICENSE) · [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) · [Pages Functions pricing](https://developers.cloudflare.com/pages/functions/pricing/)

## Print-on-Demand

### Printful †

**What it does:** Print-on-demand production and fulfillment with store integrations, a Design Maker, and a mockup generator.

**Free tier & hard limits (checked 2026-12-26):** $0/month, no monthly fee to create products or connect a store; you pay per order for product base cost and fulfillment/shipping. The free plan includes 635 custom products, in-house production with automatic quality checks, unlimited stores, 10 Quick Stores, free Design Maker and Mockup Generator, and 20+ ecommerce platform/marketplace integrations. Growth is $24.99/month and becomes free at $12K/year in sales, with up to 33% off product pricing. Official [pricing](https://www.printful.com/pricing).

**Fits / skip:** Fits sellers testing POD without inventory or a monthly platform fee, with a small catalog. Skip if you need lower unit pricing at volume without a plan, or if your main market requires a sample-verified print/shipping setup first.

**Workflow note:** Compute margin per SKU before publishing: retail price − base product cost − shipping to the destination − payment processing − taxes. Connect one store first, sync variants, and use the free Mockup Generator for listing images.

**Pitfall:** The account is free; orders are not. Base cost plus shipping can erase margin on low-ticket items, and the free plan does not include Growth product discounts. "Unlimited stores" is separate from the 10 Quick Stores cap—order a sample before scaling.

**Hands-on:** Early testing — free account opened Dec 2026; sample order and true landed margin still in progress ([early findings](https://indiesellerstack.com/reviews/printful/)).

**Links:** [Official pricing](https://www.printful.com/pricing) · [Affiliate shortlink](https://go.indiesellerstack.com/printful?src=github)†

## Product & Market Data

### Monid †

**What it does:** Usage-based data API layer for AI agents (MCP, Skill, CLI, or REST) with endpoints for social data (Reddit, TikTok, YouTube), people/LinkedIn search, and other data sources.

**Free tier & hard limits (checked 2026-12-26):** New accounts start with $1 in free credit. Free Social API: 50 calls/hour, 200 calls/day across Reddit/TikTok/YouTube (resets 00:00 UTC). Free People API: 30 free calls/day per endpoint, up to 600 people; failed calls are not charged. There is a 300 calls/day ceiling across all free tools. Paid endpoints are pay-as-you-go per call or per result—no subscription or enterprise contract. Official [pricing docs](https://docs.monid.ai/guide/pricing.html) · [Free Social API](https://monid.ai/lp/free-social-api) · [Free People API](https://monid.ai/lp/free-people-api).

**Fits / skip:** Fits developers and AI-agent workflows doing lightweight social research, review scraping, or lead-list building on a small budget. Skip if you need a dashboard, a flat unlimited monthly plan, or predictable high-volume scraping.

**Workflow note:** Use `monid discover` and `monid inspect` to read each endpoint's price before running it; start with the `/free/...` endpoints, cap items per call, and store the API key in an environment variable. Log the actual `cost` returned in each run response so your budget does not drift.

**Pitfall:** "No subscription" is not "free": the $1 credit drains as paid endpoints run, and pricing differs by endpoint (per-call vs per-result). Free calls stop at the hourly/daily caps, and an agent retry loop can spend the credit unattended.

**Hands-on:** Untested by us — official pricing and free-endpoint pages verified 2026-12-26.

**Links:** [Pricing docs](https://docs.monid.ai/guide/pricing.html) · [Free Social API](https://monid.ai/lp/free-social-api) · [Free People API](https://monid.ai/lp/free-people-api) · [Affiliate shortlink](https://go.indiesellerstack.com/monid?src=github)†

## Analytics & Search Performance

### Microsoft Clarity (non-affiliate)

**What it does:** Free heatmaps, session recordings, and dashboard metrics; the Data Export API pulls aggregated live insights into your own scripts.

**Free tier & hard limits (checked 2026-12-26):** Free forever with no traffic limits on the product. Data Export API: 10 requests per project per day; data is limited to the previous 1–3 days (last 24/48/72 hours); at most 3 dimensions per request; 1,000 rows per response with no pagination; UTC timestamps; 429 responses when the daily limit is exceeded. Official [Clarity](https://clarity.microsoft.com/) · [Data Export API docs](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api).

**Fits / skip:** Fits quick funnel/UX checks and a small daily metrics snapshot. Skip if you need historical backfill, high-frequency monitoring, or per-session row exports through the API.

**Workflow note:** Schedule one narrow pull at a fixed UTC time per day, store the JSON in Google Sheets or a database, and keep only the dimensions you will actually chart (max 3). Use the dashboard for older data and deep-dive recordings.

**Pitfall:** We hit the 1–3 day window in practice: miss a daily pull or need last month's numbers, and the API cannot retrieve them. The 10-calls/day cap and 1,000-row limit without pagination force narrow, scheduled queries—retry loops just burn your quota.

**Hands-on:** Live use — the 1–3 day API limitation is a pitfall from our own runs.

**Links:** [Clarity](https://clarity.microsoft.com/) · [Data Export API docs](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)

### Google Analytics 4 (non-affiliate)

**What it does:** Free web/app analytics with event and ecommerce reporting, plus the Data API and BigQuery export.

**Free tier & hard limits (checked 2026-12-26):** Standard GA4 is free. Data API v1 (standard property): 200,000 core tokens/property/day, 40,000 tokens/property/hour, 14,000 tokens/project/property/hour, 10 concurrent requests; daily quotas reset at midnight PST. Data retention: 2 or 14 months for user-level and event data (large/XL properties are limited to 2 months). Collection limits: 25 event parameters per event, 25 user properties, 50 event-scoped custom dimensions and 50 custom metrics, 10 item-scoped custom dimensions, 30 key events. Explore sampling: 10M events per query; unsampled explorations are not available on standard. BigQuery daily export: 1M events/day; streaming export: unlimited (BigQuery storage/query billed separately). Official [Analytics](https://marketingplatform.google.com/about/analytics/) · [feature limits](https://support.google.com/analytics/answer/11202874?hl=en) · [Data API quotas](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas) · [retention](https://support.google.com/analytics/answer/7667196?hl=en).

**Fits / skip:** Fits stores that need a $0 analytics baseline with ecommerce events and Google Ads/Search Console links. Skip if you need more than 14 months of user-level retention, unsampled huge explorations, or long-term raw event storage inside GA itself.

**Workflow note:** Define a small event taxonomy (purchase, view_item, add_to_cart, begin_checkout) with `value`, `currency`, and `items`; stay under 25 event parameters; verify in DebugView. Add BigQuery export if you need data beyond 14 months.

**Pitfall:** Standard retention stops at 14 months and Explore is capped at 10M events per query, with unsampled explorations unavailable. The 200k/day token quota goes faster on wide date ranges and high-cardinality filters—cache or pre-aggregate recurring reports.

**Hands-on:** Untested by us — official docs and limits verified 2026-12-26.

**Links:** [Analytics](https://marketingplatform.google.com/about/analytics/) · [Feature limits](https://support.google.com/analytics/answer/11202874?hl=en) · [Data API quotas](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas)

### Google Search Console (non-affiliate)

**What it does:** Google Search performance data (queries, pages, countries, devices), indexing reports, sitemaps, and URL inspection.

**Free tier & hard limits (checked 2026-12-26):** Free. Search Analytics API: 1,200 QPM per site and per user; project-wide 30,000,000 QPD and 40,000 QPM. URL Inspection API: 2,000 QPD and 600 QPM per site; project 10,000,000 QPD and 15,000 QPM. Other resources: 20 QPS / 200 QPM per user, 100,000,000 QPD per project. Data retention is 16 months; load-quota overruns require waiting 15 minutes or simplifying queries. Official [performance report](https://support.google.com/webmasters/answer/7576553?hl=en) · [API limits](https://developers.google.com/webmaster-tools/limits) · [16-month note](https://support.google.com/analytics/answer/10737381?hl=en).

**Fits / skip:** Fits every store with a public site—it is the only first-party source for the Google queries and pages that actually earned impressions. Skip it for search-volume research or real-time alerting; it shows your own query data, not market volumes.

**Workflow note:** Verify a Domain property with a DNS TXT record, submit the sitemap, and export Search Analytics in daily batches to Sheets/BigQuery using the date, query, page, country, and device dimensions you need. Keep query+page pulls narrow to avoid load quota.

**Pitfall:** 16 months of history is shorter than most sellers assume—export daily snapshots if you want longer history. Wide `query` + `page` pulls over many days can trip load quota, and all data is delayed rather than live.

**Hands-on:** Untested by us — official docs and API limits verified 2026-12-26.

**Links:** [Performance report guide](https://support.google.com/webmasters/answer/7576553?hl=en) · [API limits](https://developers.google.com/webmaster-tools/limits)

## SEO & Keyword Research

### Google Keyword Planner (non-affiliate)

**What it does:** Keyword ideas, monthly search-volume estimates, and bid/competition forecasts inside Google Ads.

**Free tier & hard limits (checked 2026-12-26):** No-cost tool built into Google Ads. Requires Google Ads account setup and billing information; no active campaign or ad spend is required. Accounts without active spend typically see broad search-volume ranges; running a campaign unlocks more detailed monthly estimates. Forecasts refresh daily based on the last 7–10 days, adjusted for seasonality. Official [Keyword Planner page](https://business.google.com/us/ad-tools/keyword-planner/) · [help guide](https://support.google.com/google-ads/answer/7337243?hl=en).

**Fits / skip:** Fits early demand checks, listing ideas, and blog keyword brainstorming. Skip if you need exact niche volumes, bulk programmatic access, or seasonal forecasting from a no-spend account.

**Workflow note:** Enter 2–3 seed terms plus your product page URL, filter to the target country/language, and note promising long-tails. Cross-check directional volume with Google Trends and your own Search Console impressions before writing pages.

**Pitfall:** Without active spend, volumes are broad bands—useful for direction, not revenue math. Account setup asks for billing info even though no spend is required, and forecasts based on the last 7–10 days can mislead on seasonal products.

**Hands-on:** Untested by us — official Google Ads pages verified 2026-12-26.

**Links:** [Keyword Planner](https://business.google.com/us/ad-tools/keyword-planner/) · [How to use Keyword Planner](https://support.google.com/google-ads/answer/7337243?hl=en)

### Google Trends (non-affiliate)

**What it does:** Relative search interest over time, by region, with related and rising queries.

**Free tier & hard limits (checked 2026-12-26):** Free web UI. Compare up to 8 groups of terms at once and up to 50 terms per group. Values are a normalized 0–100 index based on a sample of Google searches—not absolute search volumes. There is no generally available public API for the free UI; plan on manual CSV exports. Official [Trends help](https://support.google.com/trends/answer/4365533?hl=en) · [compare help](https://support.google.com/trends/answer/4359550?hl=en).

**Fits / skip:** Fits seasonality checks and comparing two or three product terms across markets. Skip if you need exact search volumes or automated reporting without building your own exporter.

**Workflow note:** Compare your head term against one substitute and one category term over a 5-year window in the target country; open "Rising" queries for content ideas; export CSV monthly and combine with Keyword Planner ranges.

**Pitfall:** The 0–100 index is relative to the chosen terms, location, and time window, so "100" in one comparison is not "100" in another. Different filters cannot be compared naively, and low-volume terms may show "not enough data".

**Hands-on:** Untested by us — official Trends help verified 2026-12-26.

**Links:** [Trends FAQ](https://support.google.com/trends/answer/4365533?hl=en) · [Compare terms](https://support.google.com/trends/answer/4359550?hl=en)

### Ahrefs Webmaster Tools (non-affiliate)

**What it does:** Free site audit, Site Explorer, and Web Analytics for websites you verify as an owner.

**Free tier & hard limits (checked 2026-12-26):** Free for an unlimited number of verified websites: Site Audit 5,000 crawl credits/month per verified project (only 200-status HTML pages consume credits); Site Explorer shows up to 1,000 backlinks and 1,000 keywords at once; Web Analytics up to 1M events per project; AI Content Helper 1 free doc/month. Official [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools).

**Fits / skip:** Fits technical SEO checks and backlink monitoring for your own sites. Skip if you need competitor research at scale, full backlink exports, or more than 1,000 rows at a time.

**Workflow note:** Verify the site once, run Site Audit monthly, export the high-impact issues (broken links, missing meta, redirect chains), and keep the fix list in GitHub Issues or Obsidian. Use Site Explorer on your verified site to find pages with backlinks but weak traffic.

**Pitfall:** 5,000 crawl credits/month only cover 200-status HTML pages, so large sites need section-by-section auditing over several months. Site Explorer caps visibility at 1,000 backlinks/keywords at once—not a full data export.

**Hands-on:** Untested by us — official page verified 2026-12-26.

**Links:** [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools)

### Ahrefs Free Keyword Generator (non-affiliate)

**What it does:** Free keyword idea generator for Google, Bing, YouTube, and Amazon with monthly volume estimates.

**Free tier & hard limits (checked 2026-12-26):** Free web tool; the official page advertises "100+ keyword ideas" per query, with local and global monthly search-volume estimates and SEO metrics. Supports Google, Bing, YouTube, and Amazon plus location selection. No free API for this tool; the page does not publish a daily query cap. Official [Free Keyword Generator](https://ahrefs.com/keyword-generator).

**Fits / skip:** Fits quick keyword expansion for product pages, blog posts, and Amazon/YouTube titles. Skip if you need exhaustive keyword databases, rank tracking, or automated pulls.

**Workflow note:** Run 3–5 seed terms with the target location selected, note relevant long-tails, then cross-check volume and intent against Keyword Planner ranges and Search Console impressions before committing content.

**Pitfall:** 100+ ideas is a top slice, not the full keyword universe, and third-party volume estimates won't match Google Keyword Planner or your Search Console data. Don't build a content plan from one tool's numbers alone.

**Hands-on:** Untested by us — official page verified 2026-12-26.

**Links:** [Free Keyword Generator](https://ahrefs.com/keyword-generator)

## Free Infrastructure & Back-Office

### Cloudflare — DNS, CDN, SSL, DDoS (non-affiliate)

**What it does:** DNS hosting, CDN caching, Universal SSL, unmetered DDoS protection, and a free managed ruleset for your domains.

**Free tier & hard limits (checked 2026-12-26):** $0 plan: fast DNS, CDN, Universal SSL, unmetered DDoS protection, and a free managed ruleset. Cloudflare positions Free for personal or hobby projects that aren't business-critical; lossless image optimization is not included on Free. Official [plans](https://www.cloudflare.com/plans/).

**Fits / skip:** Fits any small store that wants DNS/CDN/SSL without a monthly fee. Skip if you need a contractual SLA for business-critical traffic or built-in image optimization on the free tier.

**Workflow note:** Delegate nameservers to Cloudflare, proxy the store's A/CNAME record, set SSL/TLS to Full (strict) once the origin certificate is valid, enable the free managed ruleset, and verify responses with `curl -I` (`cf-cache-status`). Exclude cart, checkout, and account paths from HTML caching.

**Pitfall:** Free is positioned for non-business-critical projects. Aggressive HTML caching can serve stale prices or stock, so keep dynamic paths uncached and purge after catalog changes; moving DNS to Cloudflare also means your records live there—document them for rollback.

**Hands-on:** Untested by us — official plans page verified 2026-12-26.

**Links:** [Cloudflare plans](https://www.cloudflare.com/plans/)

### Cloudflare Workers (non-affiliate)

**What it does:** Edge functions for redirects, auth checks, webhook transforms, and small APIs.

**Free tier & hard limits (checked 2026-12-26):** Workers Free: 100,000 requests/day across all Worker scripts (UTC+0), 10 ms CPU time per request, 128 MB memory, 50 subrequests/request, 6 simultaneous outgoing connections, 64 environment variables (5 KB), 100 Workers, 5 Cron Triggers, 20,000 static asset files per Worker version, 25 MiB per asset. KV Free: 100,000 reads/day, 1,000 writes/deletes/lists/day, 1 GB storage. Official [limits](https://developers.cloudflare.com/workers/platform/limits/) · [pricing](https://www.cloudflare.com/plans/developer-platform/).

**Fits / skip:** Fits lightweight edge redirects, small webhook receivers, auth gates, and daily cron jobs. Skip for CPU-heavy work (image/PDF generation, large parsing), more than 100k requests/day, or anything needing durable job queues on free.

**Workflow note:** Test locally with `wrangler dev`, store secrets via `wrangler secret put` (never in plain vars), use Cron Triggers for daily jobs, and cache responses with the Cache API to stay under 100k/day. Watch CPU time—10 ms is tight for large JSON, regex, or signature work.

**Pitfall:** 10 ms CPU/request is a hard ceiling, and 100k requests/day is account-wide across every Worker script. The 50 subrequests and 6 simultaneous connections limit fan-out; KV's 1,000 writes/day makes it a cache, not an order database.

**Hands-on:** Untested by us — official limits and pricing verified 2026-12-26.

**Links:** [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) · [Workers pricing](https://www.cloudflare.com/plans/developer-platform/)

### Cloudflare Email Routing (non-affiliate)

**What it does:** Routes incoming email on your domain to verified destination inboxes or to a Worker for parsing.

**Free tier & hard limits (checked 2026-12-26):** Free on Workers Free and Paid: forward incoming mail to destination addresses or process it with Workers. On Workers Free, the Email Sending beta only sends to verified destination addresses in your account; sending to any other recipient requires Workers Paid. Official [Email Routing docs](https://developers.cloudflare.com/email-routing/).

**Fits / skip:** Fits support@/orders@ forwarding, inbound parsing, and internal alerts. Skip it for customer-facing transactional email (order confirmations, login resets) on Workers Free—use a dedicated email service provider.

**Workflow note:** Add the domain to Cloudflare, enable Email Routing, add and verify a destination address, then create a custom address rule. For inbound parsing to a Worker, verify SPF/DKIM/DMARC in DNS and send a test from an external mailbox.

**Pitfall:** It is a forwarder/inbound processor, not a mailbox or bulk sender. The Workers Free Email Sending restriction (verified destinations only) catches teams who try to send order confirmations through it.

**Hands-on:** Untested by us — official docs verified 2026-12-26.

**Links:** [Email Routing docs](https://developers.cloudflare.com/email-routing/)

### GitHub (non-affiliate)

**What it does:** Git repository hosting, Issues/Projects, Dependabot, and Actions CI/CD.

**Free tier & hard limits (checked 2026-12-26):** $0: unlimited public and private repositories, Dependabot security and version updates, 2,000 CI/CD minutes/month (free for public repositories), 500 MB Packages storage, Issues and Projects, community support. Official [pricing](https://github.com/pricing).

**Fits / skip:** Fits storefront code, documentation, issue tracking, and small CI pipelines. Skip if you need SSO, enterprise compliance, or heavy private-repo CI beyond 2,000 minutes/month on Free.

**Workflow note:** Keep one repo per storefront, protect the default branch, run lint/build on pull requests, and deploy only from merged `main`. Add `.env*` to `.gitignore`, enable Dependabot, and rotate any key that ever touches a public repo's history.

**Pitfall:** 2,000 Actions minutes/month applies to private repos (public repos are free), so moving private store code public to save minutes is a data leak. The 500 MB Packages storage is account-wide and fills up quickly with large artifacts.

**Hands-on:** Untested by us — official pricing verified 2026-12-26.

**Links:** [GitHub pricing](https://github.com/pricing)

### Obsidian (non-affiliate)

**What it does:** Local-first Markdown notes and knowledge base for SOPs, supplier notes, product research, and drafts.

**Free tier & hard limits (checked 2026-12-26):** Free without limits; no sign-up required. Optional paid add-ons: Sync from $4/user/month billed annually ($5 monthly), Publish from $8/site/month billed annually ($10 monthly), Commercial license $50/user/year (the official FAQ says it is not required, encouraged for organizations), Catalyst $25 one-time. Official [pricing](https://obsidian.md/pricing).

**Fits / skip:** Fits personal SOP wikis, supplier/product research, and content drafts that should live on disk. Skip if you need built-in real-time multi-user collaboration or centralized admin without adding paid Sync or self-hosted Git.

**Workflow note:** Use one vault with `Products/`, `Suppliers/`, `SOPs/`, `Drafts/` folders and a daily-note template; keep the vault in Git (or Syncthing) for versioned backup; never store credentials or API keys in plain Markdown.

**Pitfall:** Free excludes cross-device sync and web publishing—those are paid add-ons. Syncing via iCloud/Dropbox can create conflict files; pick one sync path (Obsidian Sync or Git) and keep `.obsidian/workspace*.json` out of version control.

**Hands-on:** Untested by us — official pricing verified 2026-12-26.

**Links:** [Obsidian pricing](https://obsidian.md/pricing)

### Bitwarden (non-affiliate)

**What it does:** Open-source credentials manager with browser, mobile, and desktop apps.

**Free tier & hard limits (checked 2026-12-26):** Always free: unlimited devices and unlimited saved logins, browser/mobile/desktop apps, credential generator, encrypted export, passkey management, free sharing with one other user, and Bitwarden Send. Every account includes open-source security, zero-knowledge encryption, two-step login, and phishing protection. Teams is $4/user/month billed annually for shared organization features. Official [pricing](https://bitwarden.com/pricing/).

**Fits / skip:** Fits a solo seller or two-person team storing store, supplier, and domain logins. Skip if you need multiple shared collections, central admin, SSO, or event logs—on Free, sharing is limited to one other user.

**Workflow note:** Enable 2FA on the Bitwarden account itself, store recovery codes offline, organize items into `Stores/`, `Suppliers/`, and `Domains/` folders, and use Bitwarden Send for one-off credential handoffs to contractors. Keep API keys in environment variables where possible.

**Pitfall:** Free sharing stops at one other user; team roles, SSO, and event logs need a paid plan. A credentials manager only protects what you put in it—don't reuse the master passphrase, and keep offline recovery codes in case you lose access.

**Hands-on:** Untested by us — official pricing verified 2026-12-26.

**Links:** [Bitwarden pricing](https://bitwarden.com/pricing/)

### TareLedger (non-affiliate)

**What it does:** Browser-local EU packaging EPR weight calculator (DE LUCID 8 material fractions, FR CITEO UVC counts, and missing-weight SKU audit) for Shopify, WooCommerce, and Amazon EU order CSVs—no server upload and no store plugin install required.

**Free tier & hard limits (checked 2027-01-02):** Free local pre-check requires no account or login: upload or test a sample order CSV entirely in the browser to preview DE LUCID 8-fraction weight totals, FR CITEO UVC counts, EU-27 threshold flags, and missing-weight SKUs. Paid tier is an optional one-time $29 buyout (no subscription, 14-day mismatch refund) for full EU EPR export files and the 24-language EU PPWR Annex VIII declaration template pack. Open-source MIT CLI and 97/129/EC datasets are also published on GitHub. Official [tool page](https://tareledger.crisplo.com/free-eu-packaging-check).

**Fits / skip:** Fits indie and cross-border EU sellers on Shopify, WooCommerce, or Amazon EU preparing annual DE LUCID / FR CITEO packaging quantities from exported order CSVs. Skip if you need legal advice or an authorized representative to register or file directly with official LUCID/CITEO portals—TareLedger is a deterministic calculator and formatter only.

**Workflow note:** Export your annual orders CSV from Shopify, WooCommerce, or Amazon EU, drop it into the local browser pre-check (verifiable in DevTools Network tab—zero file upload), fill in missing SKU packaging tare weights, and verify the DE LUCID 8-fraction kg totals before manually entering your figures into the official ZSVR LUCID or CITEO portal.

**Pitfall:** Multi-line Shopify `orders_export.csv` files leave `Shipping Country` blank on line 2+ of multi-item orders—if you aggregate in Excel without forward-filling the order's country, DE/FR packaging totals will undercount. Also remember that a LUCID registration number does not replace a paid dual-system license.

**Hands-on:** Maintained by the contributor (transparent disclosure) — free tier and $29 one-time buyout verified 2027-01-02.

**Links:** [TareLedger Free EU Packaging Check](https://tareledger.crisplo.com/free-eu-packaging-check) · [MIT Open-Source CLI & Datasets](https://github.com/ww1049282751/eu-packaging-epr-toolkit)

## Contributing

Suggestions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request—every entry needs an official source URL, a `checked YYYY-MM-DD` date, exact limits, a concrete workflow note, a pitfall, and an honest hands-on status.

Keep the list low-ad and mostly non-affiliate. No paid placements, no commission-rate details, no raw affiliate URLs, no invented volumes or ratings.

## License

List text is released under the [MIT License](LICENSE). Product names, logos, and linked pages belong to their respective owners.

<sub>† Affiliate links: four entries marked † use `go.indiesellerstack.com` shortlinks with `src=github`; we may earn a commission at no extra cost to you. Most tools in this list are non-affiliate. <a href="https://indiesellerstack.com/disclosure/">Full disclosure</a>.</sub>
