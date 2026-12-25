# Synter skills for Amp

Adds Synter's MCP server and 144 verified marketing and paid media skills to Amp.

## Install

```bash
amp skill add https://github.com/Synter-Media-AI/synter-amp-skill
```

Or copy `skills/synter/` (and any skills you want) into your project's `.agents/skills/` directory, then ask Amp about your ads. Amp opens a browser sign-in the first time.

Prefer always-on MCP? `amp mcp add synter https://mcp.synterai.com`
Need it in orbs or Amp web too? `amp mcp remote --personal add Synter https://mcp.synterai.com --auth oauth`

Hosted server: 30+ ad platforms. Free diagnostic preview reads (`10/day`, `30/week`), Solo `$20/mo` (includes `$100/mo` paced usage at `$12/day`, `$35/week`), or Seatless API/MCP/SDK Credit Packs (`$25-$5,000`, up to `2.3x`, unlimited seats). 0% of ad spend.
Toolchain Workflow Loop bootstrapper: `npx -y @synterai/mcp-server@latest init --yes`
Local npm package: see https://github.com/Synter-Media-AI/mcp-server

## Skills (144)

| Skill | Description |
| --- | --- |
| [ab-testing](skills/ab-testing) | When the user wants to plan, run, or read A/B tests, or asks a judgement call on one: is the result real, can we stop, w |
| [ad-creative](skills/ad-creative) | When the user wants to write or judge ad creative, or asks which ad, hook, or angle to run or kill: headlines, primary t |
| [ad-spy](skills/ad-spy) | Pull competitor ads across Meta, Google, and LinkedIn via Synter Public Ad Library, cluster winning hooks and angles, an |
| [ads](skills/ads) | When the user wants to plan, run, or fix paid ads on Google, Meta, and LinkedIn, or asks a judgement call on them: are a |
| [agency-playbooks](skills/agency-playbooks) | Executes 16 paid media audit, hygiene, attribution, and multi-tab media planning playbooks across Google, Meta, LinkedIn |
| [agent-log-sentinel](skills/agent-log-sentinel) | Audits hourly agent tool execution logs, heals stalled or deprecated skill schedules, and resets recovered circuit break |
| [ai-marketing-agent](skills/ai-marketing-agent) | Configure a recurring Synter operator that monitors paid spend, flags anomalies, proposes negative keywords and creative |
| [ai-search](skills/ai-search) | Measure brand citations across ChatGPT, Perplexity, Gemini, and Claude, audit crawler readiness, discover prompt gaps, a |
| [ai-seo](skills/ai-seo) | When the user wants to get cited and recommended in AI answers (ChatGPT, Perplexity, AI Overviews), or asks why AI cites |
| [ai-seo-tool](skills/ai-seo-tool) | Combine Google Search Console query performance with LLM visibility data to surface high-intent ranking opportunities an |
| [ai-story-shorts](skills/ai-story-shorts) | Transform true customer stories, founder lessons, and campaign turnarounds into 9:16 storyboarded video shorts using Syn |
| [ai-video-editor](skills/ai-video-editor) | Turn long-form recordings, webinars, and founder walkthroughs into captioned, aspect-ratio-ready ad and social clips via |
| [amazon-ads-mcp](skills/amazon-ads-mcp) | Creates, audits, and optimizes Amazon Ads PPC across Sponsored Products, Brands, and Display campaigns, bids, and v3 rep |
| [amazon-dsp-mcp](skills/amazon-dsp-mcp) | Manages Amazon DSP programmatic orders, line items, domain targeting, and asynchronous campaign, inventory, and audience |
| [analytics](skills/analytics) | When the user wants to set up or audit analytics, or asks whether a metric or number is calculated right, what to track, |
| [analytics-dashboard](skills/analytics-dashboard) | Unify ad spend from 43+ platforms with GA4, PostHog, Mixpanel, and CRM pipeline revenue into verified multi-channel repo |
| [applovin-ads-mcp](skills/applovin-ads-mcp) | Lists authorized AppLovin Axon and AppDiscovery advertiser campaigns and pulls 45-day daily or cohort performance report |
| [aso](skills/aso) | When the user wants to audit or optimize an App Store or Google Play listing, or asks which title, keywords, or screensh |
| [attribution](skills/attribution) | When the user wants to work out which marketing drives revenue, or asks whether a channel is really working, which numbe |
| [audience-targeting](skills/audience-targeting) | Creates, analyzes, and optimizes Google Ads audiences - including custom search intent, affinity, RLSA remarketing, and  |
| [auditing-performance-max](skills/auditing-performance-max) | Audits Google Performance Max channel mix, search term brand cannibalization, asset groups, conversion quality, and lead |
| [autonomous-paid-media-operator](skills/autonomous-paid-media-operator) | Execute closed-loop paid-media optimization via Synter MCP with ledger locks, funnel-truth gating, preflight, and readba |
| [bid-optimization](skills/bid-optimization) | Analyze conversion data to recommend Google Ads CPC, device, daypart, and audience bid modifiers plus Meta and DV360 lev |
| [budget-pacing](skills/budget-pacing) | Reconciles planned campaign budgets from BigQuery synter_pacing_plan or Google Sheets against live spend to flag over or |
| [building-campaign-dashboards](skills/building-campaign-dashboards) | Builds and arranges live Campaign IDE dashboards with reconciled KPI cards, funnels, experiment views, and creative or p |
| [canvas-landing-pages](skills/canvas-landing-pages) | Build and publish brand-grounded landing pages on Canvas. |
| [canvas-motion-hyperframes](skills/canvas-motion-hyperframes) | Render deterministic HTML/GSAP motion ads on Canvas. |
| [canvas-static-ads](skills/canvas-static-ads) | Design, score, and revise static and carousel ads on Canvas. |
| [churn-prevention](skills/churn-prevention) | When the user wants to reduce churn, or asks why customers cancel, whether to offer a discount or pause: cancellation fl |
| [cm360-mcp](skills/cm360-mcp) | Pulls Campaign Manager 360 ad-serving, Active View viewability, invalid traffic, and Floodlight attribution reports via  |
| [co-marketing](skills/co-marketing) | When the user wants co-marketing partners or joint campaigns, or asks whether a partner fits, a size mismatch matters, o |
| [cold-email](skills/cold-email) | When the user wants to write or run B2B cold outbound, or asks whether an opener, reason to reach out, or email works or |
| [community-marketing](skills/community-marketing) | When the user wants to build or grow an online community, or asks whether a community is worth it, where to host it, or  |
| [competitor-profiling](skills/competitor-profiling) | When the user wants to research competitors into dated profiles, or asks what a rival charges, claims, or is doing, or w |
| [competitors](skills/competitors) | When the user wants to create or audit comparison and alternative pages ('X vs Y', 'X alternative', 'best X alternatives |
| [content-strategy](skills/content-strategy) | When the user wants to plan content, or asks which topic or piece to prioritize, what to write about, or why posts bring |
| [conversion-tracking](skills/conversion-tracking) | Configure, verify, and troubleshoot conversion pixels, GTM/GA4 tags, and primary conversion goals across Google, Meta, L |
| [conversion-tracking-framework](skills/conversion-tracking-framework) | When the user wants to set up, audit, or fix conversion tracking to Google Ads, Meta, GA4, LinkedIn, and TikTok, or asks |
| [copy-editing](skills/copy-editing) | When the user wants to edit, tighten, proofread, or refresh existing copy, or asks whether to keep, cut, or change a lin |
| [copywriting](skills/copywriting) | When the user wants to write or rewrite page copy (homepage, landing, pricing, feature), or asks which headline, promise |
| [creative-fatigue-detector](skills/creative-fatigue-detector) | Detect ad creative fatigue early using CTR velocity, frequency caps, 3s video hook drops, and CPM inflation to trigger m |
| [creative-qa-publish](skills/creative-qa-publish) | Stage-2 Rubric v1 QA, compliance, and ad upload on Canvas. |
| [creative-storyboard-canvas](skills/creative-storyboard-canvas) | Stage-1 visual storyboarding on Canvas for ads, video, and pages. |
| [criteo-ads-mcp](skills/criteo-ads-mcp) | Pull and persist Criteo Commerce Media campaign performance reports via Synter MCP using the pinned 2026-01 API and cata |
| [cro](skills/cro) | When the user wants more conversions from a page or form, or asks why a page isn't converting, what to change first, or  |
| [customer-research](skills/customer-research) | When the user wants to run or synthesize customer research, or asks what customer quotes, reviews, or feedback really me |
| [demandbase-mcp](skills/demandbase-mcp) | List Demandbase ABM campaigns and export asynchronous campaign, account, and creative performance reports through Synter |
| [designing-conversion-signals](skills/designing-conversion-signals) | Design conversion signal ladders from click IDs through CRM qualification, pipeline, and cash revenue to train ad-platfo |
| [diagnosing-marketing-funnels](skills/diagnosing-marketing-funnels) | Locate the earliest material break in a paid-growth funnel by comparing stage forecasts, actuals, and extended conversio |
| [directory-submissions](skills/directory-submissions) | When the user wants to list a product in startup, SaaS, AI, MCP, and review directories, or asks which directories are w |
| [dv360-mcp](skills/dv360-mcp) | Create, inspect, and update Display & Video 360 campaigns, insertion orders, line items, and DBM reports via DV360 API v |
| [dv360-reach-frequency-planner](skills/dv360-reach-frequency-planner) | Plan DV360 programmatic CTV, OTT, online video, and display reach, IO-level frequency caps, cross-publisher deduplicatio |
| [dv360-sdf-bulk-ops](skills/dv360-sdf-bulk-ops) | Prepare, validate, and audit DV360 Structured Data Files (SDF v7) for high-volume batch line-item, IO, budget, and targe |
| [emails](skills/emails) | When the user wants to create or improve automated email sequences, or asks what to send, when, or whether an email or f |
| [enrich-linkedin-engagers](skills/enrich-linkedin-engagers) | Turn LinkedIn post engagement and company interactions into ICP-scored, enriched buyer records ready for Prospector outr |
| [enrichment-tables](skills/enrichment-tables) | Take a list of company domains or lead identifiers, resolve entities, append firmographics, tech stack, and verified wor |
| [events](skills/events) | When the user wants to plan, run, sponsor, or speak at events, or asks whether an event or booth is worth the money: web |
| [forecasting-paid-growth](skills/forecasting-paid-growth) | Model multi-stage paid growth forecasts and pacing scenarios from auction demand and spend through cohort lag, pipeline, |
| [free-ad-audit](skills/free-ad-audit) | Read-only cross-platform ad audit guide for wasted spend, ROAS, pacing, tracking truth, creative fatigue, and structure  |
| [free-tools](skills/free-tools) | When the user wants to plan or build a free tool as marketing, or asks whether a tool idea is worth building or which on |
| [freewheel-mcp](skills/freewheel-mcp) | Pull and persist FreeWheel Buyer Cloud CTV performance reports via Synter MCP and audit Video Completion Rate and pod is |
| [google-ads](skills/google-ads) | Run GAQL readouts on live Google Ads campaigns to surface wasted search terms, negative keyword candidates, budget reall |
| [google-ads-mcp](skills/google-ads-mcp) | Query, create, and optimize Google Ads campaigns, keywords, audiences, budgets, and custom conversion goals via Synter G |
| [google-wasted-spend-finder](skills/google-wasted-spend-finder) | Scan Google Ads search terms and low-Quality-Score keywords via GAQL to isolate zero-conversion spend leaks and propose  |
| [governing-growth-agents](skills/governing-growth-agents) | Establish durable project context, narrow agent roles, evaluation fixtures, audit logs, and approval gates for growth au |
| [growth-play-objectives](skills/growth-play-objectives) | Map growth-play template campaign types to exact platform --objective, --delivery-goal-group, and --channel CLI enums be |
| [image](skills/image) | When the user wants to create, generate, edit, or optimize marketing images, or asks which approach to take (generate, d |
| [impact-mcp](skills/impact-mcp) | Query read-only affiliate marketing data from impact.com including active programs, conversion actions by state or date, |
| [influencer-marketing](skills/influencer-marketing) | When the user wants creator, influencer, or ambassador partnerships, or asks which creators fit, what to pay, which righ |
| [instacart-ads-mcp](skills/instacart-ads-mcp) | Pull Instacart Ads Manager performance reports over custom date windows and apply Sponsored Products auction and competi |
| [instagram-reels-optimizer](skills/instagram-reels-optimizer) | Optimize 9:16 vertical video ads for Instagram Reels and Stories using 3-second visual hooks, UI safe zones, captions, a |
| [launch](skills/launch) | When the user wants to plan a product or feature launch, or asks whether it's ready, when to announce, or how to get not |
| [lead-magnets](skills/lead-magnets) | When the user wants to plan or improve a lead magnet, or asks what to give away for emails or how much to ask in return  |
| [lead-qualification-qa-gate](skills/lead-qualification-qa-gate) | Audit raw CRM lead records across UTM attribution, corporate identity, hard form-submit events, and budget qualification |
| [learn](skills/learn) | Capture reusable corrections and guardrails into Synter MCP workspace SOPs via load_skill, add_skill, and publish_skill  |
| [link-building](skills/link-building) | When the user wants backlinks and mentions that lift rankings and AI citations, or asks how to get sites to link, whethe |
| [linkedin-ads-mcp](skills/linkedin-ads-mcp) | Create, update, validate, and report on LinkedIn Ads Campaign Groups, Campaigns, Creatives, Lead Gen Forms, Matched Audi |
| [marketing-council](skills/marketing-council) | When the user wants several expert takes on a marketing decision, or asks what a famous marketer would say about it: a s |
| [marketing-ideas](skills/marketing-ideas) | When the user wants marketing ideas or growth tactics for a software product, or asks what to try to get attention or th |
| [marketing-loops](skills/marketing-loops) | When the user wants a recurring marketing job an AI agent runs on a cadence or trigger, or asks what a weekly or daily a |
| [marketing-plan](skills/marketing-plan) | When the user wants a full marketing or go-to-market plan for a client, an advised company, or their own product, or ask |
| [marketing-psychology](skills/marketing-psychology) | When the user wants to apply psychology to marketing, or asks why buyers behave or value things as they do, or whether a |
| [mcp-install-attribution-bridge](skills/mcp-install-attribution-bridge) | Bridge paid ad clicks (twclid, gclid, fbclid, UTMs) through mcp_config_copied to activated MCP installs and CPAI attribu |
| [meta-ads-mcp](skills/meta-ads-mcp) | Create, update, diagnose, and report on Meta (Facebook and Instagram) campaigns, ad sets, PAC creatives, audiences, and  |
| [meta-ads-placement-audit](skills/meta-ads-placement-audit) | Audit Meta Ads delivery across publisher platforms and positions to detect CPM spikes, Audience Network waste, and 9:16  |
| [meta-draft-campaign-builder](skills/meta-draft-campaign-builder) | Build complete Meta campaign, ad set, and ad hierarchies strictly in PAUSED state by merging Google Sheets templates wit |
| [microsoft-ads-mcp](skills/microsoft-ads-mcp) | Manage Microsoft Advertising (Bing) search and display campaigns, ad groups, customer list audiences, negative keywords, |
| [mixpanel-mcp](skills/mixpanel-mcp) | Run read-only Mixpanel product analytics queries via Synter MCP to list projects, inspect event taxonomies, and segment  |
| [offers](skills/offers) | When the user wants to design or improve the offer itself, or asks why it isn't selling or how to add urgency honestly:  |
| [onboarding](skills/onboarding) | When the user wants better onboarding and activation, or asks why new users don't stick or what the first session should |
| [openai-ads-mcp](skills/openai-ads-mcp) | Manages OpenAI Ads campaigns, ad groups, creative uploads, conversion events, impression or click billing configs, oCPC  |
| [operating-paid-growth](skills/operating-paid-growth) | Orchestrates end-to-end paid growth audits from account enumeration and signal validation through funnel diagnosis, fore |
| [organic-publishing-mcp](skills/organic-publishing-mcp) | Drafts, validates, approves, schedules, and publishes organic social posts across LinkedIn, Facebook Pages, Reddit, and  |
| [outbound](skills/outbound) | Launch domain-warm, signal-grounded outbound campaigns in Synter Prospector with verified leads, inbox health checks, an |
| [paywalls](skills/paywalls) | When the user wants to create or improve in-app paywalls and upgrade moments, or asks when or how hard to ask free users |
| [pinterest-ads-mcp](skills/pinterest-ads-mcp) | Manages Pinterest Ads campaigns, ad groups, promoted Pin ads, campaign budgets, competitor keyword isolation, and 30-day |
| [popups](skills/popups) | When the user wants to create or improve popups, modals, slide-ins, sticky bars, and banners, or asks whether one will h |
| [post-engagers](skills/post-engagers) | Capture buyers engaging on social posts, score ICP fit and company buying signals, and draft personalized context-rich f |
| [post-to-video](skills/post-to-video) | Convert high-performing text posts and founder insights into animated Remotion motion-graphic videos sized for X, Linked |
| [posthog-mcp](skills/posthog-mcp) | Queries connected customer PostHog projects in read-only mode to list projects, inspect custom or PostHog event definiti |
| [pricing](skills/pricing) | When the user wants to set pricing and packaging, or asks what to charge, whether to raise prices, or how to move existi |
| [product-marketing](skills/product-marketing) | When the user wants to create or update the product marketing context doc (brand context (`get_brand_guidelines` / `bran |
| [programmatic-seo](skills/programmatic-seo) | When the user wants SEO pages at scale from templates and data, or asks whether a page set will rank or look thin: locat |
| [prospecting](skills/prospecting) | When the user wants to find and qualify prospects for outbound, or asks who to target first, which signal to prioritize, |
| [public-relations](skills/public-relations) | When the user wants press and media coverage, or asks what to say to a reporter, whether a story is newsworthy, or how t |
| [reddit-ads-mcp](skills/reddit-ads-mcp) | Creates, audits, and optimizes Reddit Ads API v3 campaigns, ad groups, promoted posts, custom audiences, Reddit Pixel, a |
| [referrals](skills/referrals) | When the user wants referral and affiliate programs or word of mouth, or asks what to reward, how much to pay, or which  |
| [reverse-engineer-marketing](skills/reverse-engineer-marketing) | When the user wants to know how another company grew and what to copy, or asks what a competitor did and when: a dated l |
| [revops](skills/revops) | When the user wants to design revenue operations, or asks when a lead is ready for sales or why sales and marketing disa |
| [rsa-headline-diversity-audit](skills/rsa-headline-diversity-audit) | Audits Google Responsive Search Ads via GAQL for headline over-pinning, copy redundancy, missing CTA or benefit coverage |
| [running-growth-experiments](skills/running-growth-experiments) | Designs and evaluates controlled growth experiments with falsifiable hypotheses, holdouts, MDE sample sizing, lag maturi |
| [sa360-mcp](skills/sa360-mcp) | Inventories and verifies Search Ads 360 campaign reporting states in read-only mode across Google Ads and external engin |
| [sales-enablement](skills/sales-enablement) | When the user wants sales collateral, or asks what to give a champion or rep, or how to answer an objection or make the  |
| [schema](skills/schema) | When the user wants to add, fix, or validate schema markup (JSON-LD), or asks which type fits a page or whether some mar |
| [seo](skills/seo) | Turn Search Console keyword opportunities and LLM citation gaps into structured, fact-checked SEO articles and JSON-LD s |
| [seo-audit](skills/seo-audit) | When the user wants to audit or diagnose SEO, or asks why traffic dropped, a page won't rank, or whether a setup like ca |
| [sequential-video-retargeting](skills/sequential-video-retargeting) | Operate sequential TOF video conquest to BOF conversion retargeting across X, Meta, YouTube, TikTok, and LinkedIn via Sy |
| [signup](skills/signup) | When the user wants better signup, registration, and trial start flows, or asks which fields or steps to cut or whether  |
| [site-architecture](skills/site-architecture) | When the user wants to plan or restructure a website, or asks which pages they need or where something belongs: hierarch |
| [sms](skills/sms) | When the user wants SMS, MMS, or WhatsApp marketing, or asks whether texting is worth it or a message is allowed: abando |
| [snapchat-ads-mcp](skills/snapchat-ads-mcp) | Manages Snapchat Ads campaigns, cascading ad squad statuses, 9:16 media uploads, creatives, Snap Pixels, test events, an |
| [social](skills/social) | When the user wants organic social content for LinkedIn, X, Instagram, TikTok, or Facebook, or asks what to post, which  |
| [spotify-ads-mcp](skills/spotify-ads-mcp) | Create, target, pace, and report on Spotify Ads v3 audio, video, and podcast campaigns, ad sets, and creative assets via |
| [stackadapt-ads-mcp](skills/stackadapt-ads-mcp) | Manage StackAdapt programmatic campaigns, pixels, ABM audiences, and reports. |
| [static-ads](skills/static-ads) | Audit brand guidelines and competitor creatives, propose 5 distinct visual ad concepts, and generate production-ready 1: |
| [streaming-tv-video-ads](skills/streaming-tv-video-ads) | Direct and anti-slop QA for CTV and multi-channel video ads. |
| [synter](skills/synter) | Use when the user asks about ad performance, campaign reports, budgets, or approved changes on Google, Meta, LinkedIn, T |
| [synter-ad-design](skills/synter-ad-design) | Draft, render, score, and iteratively revise multi-size raster ad creatives against Synter Rubric v1 nine-criterion visu |
| [synter-audience-signals-mcp](skills/synter-audience-signals-mcp) | Query B2B audience schemas, search behavioral traits, resolve or enrich entity identifiers, and run approval-gated CSV e |
| [taboola-ads-mcp](skills/taboola-ads-mcp) | Inspect Taboola Backstage accounts, list campaigns and items, pull breakdown reports, create paused native campaigns, an |
| [tam-map](skills/tam-map) | Build a live Total Addressable Market (TAM) map from any website, score Fit x Heat from buying signals (funding, hiring, |
| [target-roundel-mcp](skills/target-roundel-mcp) | Pull Target Roundel advertiser performance reports via Synter MCP and apply guest-relevance and competitor flight isolat |
| [tesseract-motion](skills/tesseract-motion) | Generate crisp, deterministic HTML/Remotion motion graphics for product launches, feature tours, and paid social video h |
| [thumbnail-flash-test](skills/thumbnail-flash-test) | Run a blind 1-second thumbnail comprehension gate, 168px mobile read, and safe-zone QA. |
| [thumbnail-studio](skills/thumbnail-studio) | Design brand-exact 16:9 YouTube, livestream, and ad thumbnails that pass the 1s test. |
| [tiktok-ads-mcp](skills/tiktok-ads-mcp) | Create, update, validate, and report on TikTok standard, Smart+, Search, Spark, and Shop campaigns, ad groups, assets, p |
| [trade-desk-mcp](skills/trade-desk-mcp) | Manage The Trade Desk partners, advertisers, Kokai campaigns, ad groups, budgets, and delta-synced programmatic performa |
| [ugc-studio](skills/ugc-studio) | Test 3-5 spoken hooks across identical body proof points to find winning thumb-stop rates without blowing production bud |
| [ugc-video](skills/ugc-video) | Convert a founder or customer script into a tight, natural 9:16 video ad storyboard with clean captions and B-roll pacin |
| [unified-conversion-sync](skills/unified-conversion-sync) | Map, hash, deduplicate, and upload server-side and offline conversion events across Google, Meta, X, Reddit, and TikTok  |
| [utm-builder](skills/utm-builder) | Generate, append, validate, and audit canonical UTM parameters and ValueTrack URL suffixes across paid search, paid soci |
| [video](skills/video) | When the user wants to create video with AI tools or code, or asks which approach to use (screen recording, AI avatar, g |
| [walmart-connect-mcp](skills/walmart-connect-mcp) | Validate signed Walmart Connect workspace access, pull snapshot performance reports, and run approval-gated pause, enabl |
| [x-ads-mcp](skills/x-ads-mcp) | Create, target, validate, and optimize X Ads v12 campaigns, line items, website cards, promoted posts, and twclid CAPI t |

More: https://synterai.com/amp?utm_source=amp-skill
