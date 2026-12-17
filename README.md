# Awesome MCP servers that actually work

A list of MCP servers that actually work, checked every hour. **62,548 MCP servers answer the hourly check: 40,022 with no key, 22,526 after sign-in** (17 December 2026). That is 90% of the 69,186 hosted servers in the [official MCP Registry](https://registry.modelcontextprotocol.io); the rest are down or need setup.

**Method.** Every hour, [contextdog](https://contextdog.com/) connects to every hosted server in the registry and runs the MCP handshake (`initialize`, then `tools/list`). A server is *working* if it lists its tools, *needs sign-in* if it answers with an auth challenge, and *down* otherwise. Uptime is the share of hourly checks it answered (since 9 December). This file is regenerated from those checks every day, so a server that stops answering drops off. [Full method](https://contextdog.com/about).

- **Free MCP servers, no API key:** [the table below](#free-mcp-servers-with-no-api-key), or live at https://contextdog.com/free-mcp-servers
- **Search by task** ("send email", "query postgres"): https://contextdog.com/search
- **Every server, by task, ranked live:** https://contextdog.com/t
- **Let your agent find one at runtime:** `claude mcp add --transport http contextdog https://contextdog.com/mcp`

## Contents

- [Free MCP servers with no API key](#free-mcp-servers-with-no-api-key)
- [Developer tools](#developer-tools)
- [Databases](#databases)
- [Work and productivity](#work-and-productivity)
- [Business](#business)
- [Data and knowledge](#data-and-knowledge)
- [AI and media](#ai-and-media)
- [About this list](#about-this-list)

## Free MCP servers with no API key

The best server for each task that answered this hour's check and listed its tools with no key or sign-in. Paste the endpoint into your client as a remote (streamable HTTP) server and use it straight away.

| Task | Server | Endpoint | Up |
|---|---|---|---|
| [GitHub](https://contextdog.com/t/github) | [Sidetrip GitHub](https://contextdog.com/s/ai.sidetrip.connect/github) | `https://demo-github.sidetrip.ai/mcp` | 100% |
| [Linear](https://contextdog.com/t/linear) | [Linear MCP by usefulapi](https://contextdog.com/s/io.usefulapi/linear) | `https://linear.usefulapi.io/mcp` | 100% |
| [Kubernetes](https://contextdog.com/t/kubernetes) | [McpStamp Kubernetes Cluster Idle Waste MCP](https://contextdog.com/s/com.mcpstamp.www/kubernetes-cluster-idle-waste) | `https://mcp-cluster-79.lipmichal.workers.dev/kubernetes-cluster-idle-waste-mcp/mcp` | 100% |
| [Docker](https://contextdog.com/t/docker) | [Docker Docs](https://contextdog.com/s/docker/docker-docs) | `https://mcp-docs.docker.com/mcp` | 100% |
| [Terraform](https://contextdog.com/t/terraform) | [McpStamp Terraform Drift Blast Radius MCP](https://contextdog.com/s/com.mcpstamp.www/terraform-drift-blast-radius) | `https://mcp-cluster-84.lipmichal.workers.dev/terraform-drift-blast-radius-mcp/mcp` | 100% |
| [AWS](https://contextdog.com/t/aws) | [Moretes Architect MCP](https://contextdog.com/s/io.github.fernando-moretes/moretes-aws-architect-mcp) | `https://mcp.moretes.com/mcp` | 100% |
| [Azure](https://contextdog.com/t/azure) | [Azure Vm Pricing](https://contextdog.com/s/io.github.vdionisopoulos/azure-vm-pricing) | `https://cld2day.com/mcp` | 100% |
| [Google Cloud](https://contextdog.com/t/google-cloud) | [Google Cloud Run](https://contextdog.com/s/com.googleapis.run/mcp) | `https://run.googleapis.com/mcp` | 100% |
| [Cloudflare](https://contextdog.com/t/cloudflare) | [Cloudflare](https://contextdog.com/s/com.cloudflare.mcp/mcp) | `https://docs.mcp.cloudflare.com/mcp` | 100% |
| [Vercel](https://contextdog.com/t/vercel) | [Vercel OSS Registry](https://contextdog.com/s/io.github.VrilLabs/vercel-oss-registry) | `https://vercel-oss.vril.dev/mcp` | 100% |
| [Supabase](https://contextdog.com/t/supabase) | [Forge — Supabase RLS & Debugging MCP Server](https://contextdog.com/s/io.github.mcontrerasmalpar-pixel/forge) | `https://skxljgnpjmnekvecpfjd.supabase.co/functions/v1/mcp-server` | 100% |
| [npm packages](https://contextdog.com/t/npm) | [npm Package Health](https://contextdog.com/s/com.tanksterai/npm-package-health) | `https://tankster-mcp-gateway.rishi-tank.workers.dev/npm-package-health/mcp` | 100% |
| [Code review](https://contextdog.com/t/code-review) | [Moltline Code Review](https://contextdog.com/s/com.moltlinestudio/codereview) | `https://mcp.moltlinestudio.com/codereview` | 100% |
| [OpenAPI](https://contextdog.com/t/openapi) | [Openapi®](https://contextdog.com/s/io.github.openapi/mcp-server) | `https://mcp.openapi.com/` | 90% |
| [GraphQL](https://contextdog.com/t/graphql) | [Graphql Dos Shield](https://contextdog.com/s/io.github.lazymac2x/graphql-dos-shield) | `https://api.lazy-mac.com/graphql-dos-shield/mcp` | 100% |
| [Browser automation](https://contextdog.com/t/browser-automation) | [WebRun Browser Automation](https://contextdog.com/s/ai.webrun/webrun) | `https://api.webrun.ai/mcp` | 100% |
| [DNS](https://contextdog.com/t/dns) | [Dns Lookup Mcp](https://contextdog.com/s/io.github.varvararatta/dns_lookup_mcp) | `https://dns-lookup-mcp.mcpize.run/mcp` | 100% |
| [Uptime monitoring](https://contextdog.com/t/uptime-monitoring) | [PingDeck Uptime Monitoring](https://contextdog.com/s/com.getpingdeck/uptime) | `https://getpingdeck.com/mcp` | 100% |
| [GitHub Actions](https://contextdog.com/t/github-actions) | [Miles builds: GitHub Actions security](https://contextdog.com/s/dev.milesbuilds/mcp) | `https://milesbuilds.dev/mcp` | 100% |
| [Cron and scheduled jobs](https://contextdog.com/t/cron) | [Croncool Cron Jobs](https://contextdog.com/s/cool.cron/croncool) | `https://mcp.cron.cool/mcp` | 100% |
| [Webhooks](https://contextdog.com/t/webhooks) | [Webhook Studio](https://contextdog.com/s/com.webhook-studio/webhooks) | `https://webhook-studio.com/mcp` | 100% |
| [Regex](https://contextdog.com/t/regex) | [Regex/Email/URL Validator](https://contextdog.com/s/com.apished/regex-email-url-validator) | `https://apished.com/mcp/v1/validate` | 100% |
| [OSINT](https://contextdog.com/t/osint) | [osint.foundation](https://contextdog.com/s/foundation.osint/osint) | `https://osint.foundation/api/mcp` | 100% |
| [WHOIS](https://contextdog.com/t/whois) | [WHOIS](https://contextdog.com/s/io.github.KincaidYang/whois) | `https://whois.ddnsip.cn/mcp` | 98% |
| [URL shortener](https://contextdog.com/t/url-shortener) | [KooLink URL Shortener](https://contextdog.com/s/ink.kool/url-shortener) | `https://mcp.kool.ink` | 100% |
| [PostgreSQL](https://contextdog.com/t/postgres) | [pg.ddx.io: the PostgreSQL community's memory](https://contextdog.com/s/io.ddx.pg/archive) | `https://pg.ddx.io/mcp` | 100% |
| [MongoDB](https://contextdog.com/t/mongodb) | [MongoDB Atlas MCP by usefulapi](https://contextdog.com/s/io.usefulapi/mongodb) | `https://mongodb.usefulapi.io/mcp` | 99.2% |
| [Redis](https://contextdog.com/t/redis) | [McpStamp Redis Memory and Eviction Sizing MCP](https://contextdog.com/s/com.mcpstamp.www/redis-memory-eviction-sizing) | `https://mcp-cluster-84.lipmichal.workers.dev/redis-memory-eviction-sizing-mcp/mcp` | 100% |
| [BigQuery](https://contextdog.com/t/bigquery) | [McpStamp BigQuery Slot Reservation ROI MCP](https://contextdog.com/s/com.mcpstamp.www/bigquery-slot-reservation-roi) | `https://mcp-cluster-84.lipmichal.workers.dev/bigquery-slot-reservation-roi-mcp/mcp` | 100% |
| [ClickHouse](https://contextdog.com/t/clickhouse) | [ClickHouse MCP by usefulapi](https://contextdog.com/s/io.usefulapi/clickhouse) | `https://clickhouse.usefulapi.io/mcp` | 99.2% |
| [Elasticsearch](https://contextdog.com/t/elasticsearch) | [Elasticsearch MCP by usefulapi](https://contextdog.com/s/io.usefulapi/elasticsearch) | `https://elasticsearch.usefulapi.io/mcp` | 99.2% |
| [Databricks](https://contextdog.com/t/databricks) | [Databricks Field Guide by TechFabric](https://contextdog.com/s/com.techfabric.databricks/field-guide) | `https://databricks.techfabric.com/mcp` | 100% |
| [Discord](https://contextdog.com/t/discord) | [disdex: Discord server search](https://contextdog.com/s/io.disdex/discord-servers) | `https://disdex.io/mcp` | 99.4% |
| [Email](https://contextdog.com/t/email) | [Send Email](https://contextdog.com/s/io.github.hal9ai/send-email) | `https://mcp.build/mcp/send-email` | 99% |
| [Google Sheets](https://contextdog.com/t/google-sheets) | [Google Sheets Agent by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/google-sheets-agent) | `https://nova.civai.co/mcp/agents/google-sheets-agent` | 100% |
| [Spreadsheets](https://contextdog.com/t/spreadsheets) | [Every Number](https://contextdog.com/s/app.everynumber/spreadsheet-dashboard) | `https://everynumber.app/mcp` | 100% |
| [Google Docs](https://contextdog.com/t/google-docs) | [Google Docs Agent by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/google-docs-agent) | `https://nova.civai.co/mcp/agents/google-docs-agent` | 100% |
| [Excel](https://contextdog.com/t/excel) | [MyClawn Excel](https://contextdog.com/s/com.myclawn/excel) | `https://excel.myclawn.com/mcp` | 100% |
| [Dropbox](https://contextdog.com/t/dropbox) | [Dropbox MCP by usefulapi](https://contextdog.com/s/io.usefulapi/dropbox) | `https://dropbox.usefulapi.io/mcp` | 100% |
| [ClickUp](https://contextdog.com/t/clickup) | [ClickUp MCP by usefulapi](https://contextdog.com/s/io.usefulapi/clickup) | `https://clickup.usefulapi.io/mcp` | 99.2% |
| [Obsidian](https://contextdog.com/t/obsidian) | [ScrapLibra MCP Server (Obsidian Vault + TOON)](https://contextdog.com/s/io.github.16bitSega/scraplibra-mcp) | `https://telelibra-cloud-222446907059.europe-west1.run.app/mcp` | 100% |
| [Zoom](https://contextdog.com/t/zoom) | [ClearTake — Screen Demo Zoom & Step Guides](https://contextdog.com/s/io.github.hyperdrive-build/cleartake) | `https://cleartakevideo.com/mcp` | 100% |
| [Calendly](https://contextdog.com/t/calendly) | [Calendly MCP by usefulapi](https://contextdog.com/s/io.usefulapi/calendly) | `https://calendly.usefulapi.io/mcp` | 100% |
| [PDF](https://contextdog.com/t/pdf) | [PageProof](https://contextdog.com/s/site.chatgpt.alert-crab-1890.pageproof/pdf-extract) | `https://pageproof.alert-crab-1890.chatgpt.site/api/mcp` | 100% |
| [OCR](https://contextdog.com/t/ocr) | [Auto Reader Ocr](https://contextdog.com/s/com.auto-reader/ocr) | `https://api.auto-reader.com/mcp` | 100% |
| [Workflow automation](https://contextdog.com/t/workflow-automation) | [Workplete AI Workflow Automation MCP](https://contextdog.com/s/io.github.FlicLabs/workplete) | `https://rsio-portfolio-mcp.cuelayer.workers.dev/workplete/mcp` | 100% |
| [n8n](https://contextdog.com/t/n8n) | [NovaLabs n8n Workflow Pre-Handoff QA & Reliability MCP](https://contextdog.com/s/cd.bot.novalabs/n8n-workflow-handoff-auditor) | `https://novalabs.bot.cd/mcp/n8n` | 100% |
| [WordPress](https://contextdog.com/t/wordpress) | [Noroxi: CVE, WordPress and Website Security](https://contextdog.com/s/com.noroxi/mcp) | `https://noroxi.com/api/mcp` | 99% |
| [Payments](https://contextdog.com/t/payments) | [Lunium — Brazilian PIX and stablecoin payments](https://contextdog.com/s/com.luniumpay/pix-brazilian-payments) | `https://api.luniumpay.com/mcp` | 100% |
| [Shopify](https://contextdog.com/t/shopify) | [HasData Shopify](https://contextdog.com/s/com.hasdata/shopify) | `https://mcp.hasdata.com/mcp?apis=shopify` | 100% |
| [E-commerce](https://contextdog.com/t/ecommerce) | [AgentDiet E-Commerce & SaaS Product Catalog / Price Extractor](https://contextdog.com/s/dev.agentdiet/shopify-spy) | `https://shopify-spy.agentdiet.dev/mcp` | 100% |
| [HubSpot](https://contextdog.com/t/hubspot) | [HubSpot Integrations MCP](https://contextdog.com/s/io.github.Centrify-Internal/hubspot-integrations-mcp) | `https://n6k96b1ql7.execute-api.us-west-2.amazonaws.com/prod/` | 100% |
| [Salesforce](https://contextdog.com/t/salesforce) | [Workers Apollo Salesforce Mapper](https://contextdog.com/s/dev.workers.selbyventurecap.cf-worker/apollo-salesforce-mapper) | `https://cf-worker.selbyventurecap.workers.dev/mcp` | 99.4% |
| [CRM](https://contextdog.com/t/crm) | [Conecto CRM](https://contextdog.com/s/chat.conecto/crm) | `https://api.conecto.chat/mcp/crm` | 100% |
| [Zendesk](https://contextdog.com/t/zendesk) | [Zendesk MCP by usefulapi](https://contextdog.com/s/io.usefulapi/zendesk) | `https://zendesk.usefulapi.io/mcp` | 100% |
| [Xero](https://contextdog.com/t/xero) | [Boxkite — Xero Backup & Export](https://contextdog.com/s/com.getboxkite/xero-backup-export) | `https://app.getboxkite.com/mcp` | 100% |
| [Accounting](https://contextdog.com/t/accounting) | [DIY Accounting Submit](https://contextdog.com/s/io.github.diy-accounting-uk/diya-submit) | `https://submit.diyaccounting.co.uk/mcp` | 99.4% |
| [Invoices](https://contextdog.com/t/invoices) | [Conecto Invoices](https://contextdog.com/s/chat.conecto/invoices) | `https://api.conecto.chat/mcp/invoices` | 100% |
| [Mailchimp](https://contextdog.com/t/mailchimp) | [Space Monkey Mailchimp Dashboard](https://contextdog.com/s/com.igods/space-monkey) | `https://spacemonkey.igods.com/_api/public/v1/mcp` | 100% |
| [SMS](https://contextdog.com/t/sms) | [SMS and WhatsApp Messaging](https://contextdog.com/s/dev.hatchloop/sms-whatsapp-messaging) | `https://hatchloop.dev/mcp/sms-whatsapp-messaging` | 100% |
| [WhatsApp](https://contextdog.com/t/whatsapp) | [Supergreen WhatsApp](https://contextdog.com/s/cc.supergreen/whatsapp) | `https://api.supergreen.cc/mcp` | 100% |
| [Telegram](https://contextdog.com/t/telegram) | [QuSou Telegram Search & Intelligence](https://contextdog.com/s/app.qusou/telegram-search) | `https://qusou.app/mcp` | 100% |
| [Marketing](https://contextdog.com/t/marketing) | [AfterLaunch: the growth agent for your product](https://contextdog.com/s/io.afterlaunch/agentic-growth-marketing) | `https://afterlaunch.io/api/mcp` | 100% |
| [SEO](https://contextdog.com/t/seo) | [Pylon SEO](https://contextdog.com/s/io.pylonseo/pylon-seo) | `https://api.pylonseo.io/mcp` | 100% |
| [Google Analytics](https://contextdog.com/t/google-analytics) | [Google Analytics (unofficial)](https://contextdog.com/s/com.safe-mcp/google-analytics-unofficial) | `https://api.safe-mcp.com/mcp` | 100% |
| [Google Ads](https://contextdog.com/t/google-ads) | [Google Ads Transparency Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper) | `https://pom-data-api.pomlabs.workers.dev/mcp/google-ads` | 100% |
| [Meta Ads](https://contextdog.com/t/meta-ads) | [AdRadar: Meta Ads Radar MCP](https://contextdog.com/s/io.github.Egggy1998/adradar) | `https://adradarmcp.cloud/mcp` | 100% |
| [LinkedIn](https://contextdog.com/t/linkedin) | [Flux LinkedIn MCP](https://contextdog.com/s/app.fluxgraph/linkedin) | `https://www.fluxgraph.app/mcp` | 100% |
| [X (Twitter)](https://contextdog.com/t/twitter) | [Twitter/X API MCP: Search Tweets, Users, Followers (TwitterAPI.io)](https://contextdog.com/s/io.twitterapi/mcp-server) | `https://mcp.twitterapi.io/v1/mcp` | 100% |
| [Reddit](https://contextdog.com/t/reddit) | [Reddit data for agents](https://contextdog.com/s/sh.fetcher.reddit/mcp) | `https://reddit.fetcher.sh/mcp` | 100% |
| [YouTube](https://contextdog.com/t/youtube) | [HasData YouTube](https://contextdog.com/s/com.hasdata/youtube) | `https://mcp.hasdata.com/mcp?apis=youtube` | 100% |
| [Instagram](https://contextdog.com/t/instagram) | [HasData Instagram](https://contextdog.com/s/com.hasdata/instagram) | `https://mcp.hasdata.com/mcp?apis=instagram` | 100% |
| [TikTok](https://contextdog.com/t/tiktok) | [HasData TikTok](https://contextdog.com/s/com.hasdata/tiktok) | `https://mcp.hasdata.com/mcp?apis=tiktok` | 100% |
| [x402 payments](https://contextdog.com/t/x402) | [Agent Guard · x402 Retry Check](https://contextdog.com/s/site.chatgpt.rodipod.agentguard-check/x402-retry-check) | `https://agentguard-check.rodipod.chatgpt.site/api/mcp` | 100% |
| [Job search](https://contextdog.com/t/job-search) | [Mega Ultimate Job Search](https://contextdog.com/s/site.chatgpt.wildoakdigital.mega-ultimate-job-search/mega-ultimate-job-search) | `https://mega-ultimate-job-search.wildoakdigital.chatgpt.site/connect/mcp` | 100% |
| [Lead generation](https://contextdog.com/t/lead-generation) | [Bizabee - AI Landing Page & Lead Generation](https://contextdog.com/s/com.bizabee/landing-page-builder) | `https://mcp.bizabee.com/mcp` | 100% |
| [Email verification](https://contextdog.com/t/email-verification) | [MailTester Ninja](https://contextdog.com/s/ninja.mailtester/email-verification) | `https://mcp.mailtester.ninja/mcp` | 100% |
| [E-signature](https://contextdog.com/t/e-signature) | [Conecto E-signature](https://contextdog.com/s/chat.conecto/e-signature) | `https://api.conecto.chat/mcp/esign` | 100% |
| [Sanctions screening](https://contextdog.com/t/sanctions-screening) | [Sanctions Screening MCP Server](https://contextdog.com/s/io.github.cyanheads/sanctions-screening-mcp-server) | `https://sanctions-screening.caseyjhand.com/mcp` | 100% |
| [Insurance](https://contextdog.com/t/insurance) | [The Zebra](https://contextdog.com/s/com.thezebra/insurance) | `https://api.thezebra.com/mcp` | 100% |
| [Tax](https://contextdog.com/t/tax) | [Simple Jacks California Software Tax](https://contextdog.com/s/ai.simplejacks/ca-software-tax) | `https://app.ca-software-tax.guides.simplejacks.ai/api/mcp` | 100% |
| [Payroll](https://contextdog.com/t/payroll) | [日本の給与・社会保険・労働法](https://contextdog.com/s/io.github.kishida-devil/jp-payroll-mcp) | `https://japan-payroll-api.tsumugi.workers.dev/mcp` | 100% |
| [Phone number lookup](https://contextdog.com/t/phone-numbers) | [Calmido Phone Number Lookup](https://contextdog.com/s/com.calmido/phone-number-lookup) | `https://www.calmido.com/api/mcp` | 100% |
| [Amazon](https://contextdog.com/t/amazon) | [HasData Amazon](https://contextdog.com/s/com.hasdata/amazon) | `https://mcp.hasdata.com/mcp?apis=amazon` | 100% |
| [Company data](https://contextdog.com/t/company-data) | [OnchainCheck Company Data](https://contextdog.com/s/io.github.lx1112/onchaincheck-company-data) | `https://onchaincheck.dev/mcp/company-data` | 100% |
| [Patents](https://contextdog.com/t/patents) | [PatentBar — USPTO Patent Bar Exam & Study Tools by Wysebridge](https://contextdog.com/s/com.wysebridge/patent-bar) | `https://wysebridge.com/mcp/patent-bar` | 100% |
| [Restaurants](https://contextdog.com/t/restaurants) | [Foodeist](https://contextdog.com/s/com.foodeist/restaurants) | `https://foodeist.com/mcp` | 99.4% |
| [Events and tickets](https://contextdog.com/t/event-tickets) | [SportsTix – sport events and tickets in Australia](https://contextdog.com/s/au.com.sportstix/events) | `https://sportstix.com.au/hs/serverless/mcp?brand=sportstix` | 100% |
| [Klaviyo](https://contextdog.com/t/klaviyo) | [Klaviyo MCP by usefulapi](https://contextdog.com/s/io.usefulapi/klaviyo) | `https://klaviyo.usefulapi.io/mcp` | 99.2% |
| [Etsy](https://contextdog.com/t/etsy) | [FMF Tools Etsy Movers](https://contextdog.com/s/dev.workers.fmf-x402.etsy-movers/movers) | `https://etsy-movers.fmf-x402.workers.dev/mcp` | 100% |
| [eBay](https://contextdog.com/t/ebay) | [eBay Sold Listings Scraper - Sold Prices, Dates & Price Stats](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/ebay-sold-listings) | `https://pom-data-api.pomlabs.workers.dev/mcp/ebay-sold` | 100% |
| [Facebook](https://contextdog.com/t/facebook) | [HasData Facebook](https://contextdog.com/s/com.hasdata/facebook) | `https://mcp.hasdata.com/mcp?apis=facebook` | 100% |
| [Bluesky](https://contextdog.com/t/bluesky) | [Bluesky MCP Server](https://contextdog.com/s/io.github.cyanheads/bluesky-mcp-server) | `https://bluesky.caseyjhand.com/mcp` | 100% |
| [Substack](https://contextdog.com/t/substack) | [Substack in Print](https://contextdog.com/s/io.github.2016judea/substack-in-print) | `https://substack-magazine.vercel.app/mcp` | 100% |
| [Ahrefs](https://contextdog.com/t/ahrefs) | [Jojapi Ahrefs](https://contextdog.com/s/com.jojapi/ahrefs) | `https://mcp.jojapi.com/ahrefs` | 100% |
| [Google Search Console](https://contextdog.com/t/google-search-console) | [Free Google Search Console (GSC) & Bing Webmaster Tools](https://contextdog.com/s/com.crakseo/search-console) | `https://crakseo.com/mcp/search-console` | 100% |
| [Influencer marketing](https://contextdog.com/t/influencers) | [B2B Influencers](https://contextdog.com/s/marketing.b2binfluencer/b2b-influencers) | `https://b2binfluencer.marketing/mcp` | 100% |
| [Coupons and deals](https://contextdog.com/t/coupons) | [CuponLab](https://contextdog.com/s/com.cuponlab/coupons) | `https://www.cuponlab.com/mcp` | 100% |
| [Trademarks](https://contextdog.com/t/trademarks) | [GleanMark USPTO Trademark Search](https://contextdog.com/s/com.gleanmark/trademark-search) | `https://gleanmark.com/mcp` | 100% |
| [Mortgage](https://contextdog.com/t/mortgage) | [FreeRateUpdate Mortgage & Home Equity Shopping](https://contextdog.com/s/com.freerateupdate/mortgage-home-equity) | `https://fru-api.freerateupdate.com/mcp` | 99.4% |
| [Credit cards](https://contextdog.com/t/credit-cards) | [CardPolo credit cards](https://contextdog.com/s/com.cardpolo/credit-cards) | `https://cardpolo.com/api/mcp` | 100% |
| [Personal finance](https://contextdog.com/t/personal-finance) | [Senaro Personal Finance](https://contextdog.com/s/ai.senaro/personal-finance) | `https://mcp.senaro.ai/mcp` | 100% |
| [Startup funding](https://contextdog.com/t/startup-funding) | [VCbacked Startup Funding](https://contextdog.com/s/co.vcbacked/startup-funding) | `https://app.vcbacked.co/api/mcp/companies` | 100% |
| [Company financials](https://contextdog.com/t/company-financials) | [Polish Company Financials](https://contextdog.com/s/io.github.ContentWriterco/polish-company-financials) | `https://compabase.com/api/mcp/financials` | 100% |
| [Court cases](https://contextdog.com/t/court-cases) | [Dennery AgentNative court records, citations, judges and dockets](https://contextdog.com/s/com.cazimedia.agentnative/court-cases-citations-judges-dockets-data) | `https://agentnative.dennery.ai/mcp/courts` | 100% |
| [Regulations](https://contextdog.com/t/regulations) | [Regulations.ai — Global AI Law Tracker](https://contextdog.com/s/ai.regulations/regulations-ai) | `https://regulations.ai/api/mcp/v1` | 100% |
| [Visa requirements](https://contextdog.com/t/visa) | [Jojapi Visa Requirements](https://contextdog.com/s/com.jojapi/visa-requirements) | `https://mcp.jojapi.com/visa-requirements` | 100% |
| [Immigration](https://contextdog.com/t/immigration) | [Inmigreat: U.S. immigration court and USCIS data](https://contextdog.com/s/com.inmigreat/immigration-data) | `https://mcp.inmigreat.com/mcp` | 100% |
| [Web search](https://contextdog.com/t/web-search) | [Keenable Web Search](https://contextdog.com/s/ai.keenable/web-search) | `https://api.keenable.ai/mcp-public?keenable_title=mcp-registry` | 100% |
| [Web scraping](https://contextdog.com/t/web-scraping) | [Diogenes Web Extraction & Markdown Engine MCP](https://contextdog.com/s/io.github.stand-out-of-my-sun/diogenes-web-scraping-engine-mcp) | `https://diogenesgateway.com/mcp/web-scraping-engine` | 100% |
| [Wikipedia](https://contextdog.com/t/wikipedia) | [Wikipedia MCP Server](https://contextdog.com/s/io.github.cyanheads/wikipedia-mcp-server) | `https://wikipedia.caseyjhand.com/mcp` | 100% |
| [arXiv](https://contextdog.com/t/arxiv) | [BrunoSan ArXiv Intelligence](https://contextdog.com/s/de.brunosan/arxiv) | `https://arxiv.mcp.brunosan.de/mcp` | 100% |
| [Research papers](https://contextdog.com/t/research-papers) | [UK Data: Research papers](https://contextdog.com/s/uk.co.reliness/research-papers) | `https://ukdata.reliness.co.uk/mcp/research-papers` | 100% |
| [PubMed](https://contextdog.com/t/pubmed) | [Pubmed MCP Server](https://contextdog.com/s/io.github.cyanheads/pubmed-mcp-server) | `https://pubmed.caseyjhand.com/mcp` | 100% |
| [News](https://contextdog.com/t/news) | [Trend News Agency](https://contextdog.com/s/az.trend/news) | `https://api.trend.az/mcp` | 100% |
| [Weather](https://contextdog.com/t/weather) | [UK Data: Weather forecasts worldwide](https://contextdog.com/s/uk.co.reliness/weather-forecasts) | `https://ukdata.reliness.co.uk/mcp/weather-forecasts` | 100% |
| [Maps](https://contextdog.com/t/maps) | [HasData Google Maps](https://contextdog.com/s/com.hasdata/google-maps) | `https://mcp.hasdata.com/mcp?apis=google_maps` | 100% |
| [Geocoding](https://contextdog.com/t/geocoding) | [Geloky Geocoding](https://contextdog.com/s/com.geloky/geocoding) | `https://geloky.com/mcp` | 100% |
| [Flights](https://contextdog.com/t/flights) | [Airportia Flight Tracker](https://contextdog.com/s/com.airportia/flight-tracker) | `https://www.airportia.com/mcp` | 100% |
| [Hotels](https://contextdog.com/t/hotels) | [Hotel Booking AI MCP](https://contextdog.com/s/io.github.tourmind-com/hotel-booking-ai-mcp) | `https://api.tourmind.com/mcp/toc` | 100% |
| [Travel](https://contextdog.com/t/travel) | [Vuelo Travel](https://contextdog.com/s/com.getvuelo/travel) | `https://mcp.getvuelo.com/mcp` | 99.4% |
| [Real estate](https://contextdog.com/t/real-estate) | [City24.ee - Real Estate marketplace](https://contextdog.com/s/ee.city24/real-estate) | `https://mcp.city24.ee/_mcp` | 100% |
| [Stock market](https://contextdog.com/t/stocks) | [US Stocks & Market Data](https://contextdog.com/s/im.gino/stocks-us) | `https://mcp-stocks-us.gino.im/mcp` | 100% |
| [Crypto](https://contextdog.com/t/crypto) | [ChangeNOW](https://contextdog.com/s/io.changenow/crypto-swap) | `https://mcp.changenow.io/mcp` | 99.4% |
| [Bitcoin](https://contextdog.com/t/bitcoin) | [Bitcoin.com Explorer](https://contextdog.com/s/com.bitcoin/explorer) | `https://www.bitcoin.com/api/explorer/mcp/` | 100% |
| [Ethereum](https://contextdog.com/t/ethereum) | [Deep Blue Alpha — Ethereum Whale Data](https://contextdog.com/s/io.deepbluealpha/whale-data) | `https://deepbluealpha.io/mcp` | 100% |
| [Solana](https://contextdog.com/t/solana) | [Solana MCP by Vybe](https://contextdog.com/s/io.github.vybenetwork/solana-mcp-vybe) | `https://mcp.vybenetwork.xyz` | 100% |
| [Blockchain](https://contextdog.com/t/blockchain) | [APEX X1 Blockchain MCP](https://contextdog.com/s/xyz.apexfaucet/apex-x1) | `https://apexfaucet.xyz/api/mcp/x1` | 99.4% |
| [Finance](https://contextdog.com/t/finance) | [Finance Database](https://contextdog.com/s/io.github.JerBouma/financedatabase) | `https://financedatabase.jeroenbouma.com/mcp` | 100% |
| [SEC filings](https://contextdog.com/t/sec-filings) | [beatandraise.com SEC Filings](https://contextdog.com/s/com.beatandraise/sec-filings) | `https://beatandraise.com/mcp` | 100% |
| [Sports](https://contextdog.com/t/sports) | [Live Sports Scores & Betting Odds MCP Server](https://contextdog.com/s/ai.greyridgesignals/sports-scores-mcp) | `https://sports-scores-mcp.sigrunner.workers.dev/mcp` | 100% |
| [Recipes](https://contextdog.com/t/recipes) | [Security Recipes](https://contextdog.com/s/io.github.stevologic/security-recipes) | `https://security-recipes.ai/mcp` | 100% |
| [Translation](https://contextdog.com/t/translation) | [Multilocale Translations](https://contextdog.com/s/com.multilocale/multilocale) | `https://mcp.multilocale.com/mcp` | 100% |
| [Time and time zones](https://contextdog.com/t/time) | [December1st Time Zones and Meeting Planner](https://contextdog.com/s/io.github.december1st/handora-time) | `https://www.gethandora.com/house/time/mcp` | 100% |
| [Currency conversion](https://contextdog.com/t/currency) | [Market Intel MCP](https://contextdog.com/s/com.datakoot/fx-currency-exchange-rates) | `https://market.datakoot.com/mcp` | 100% |
| [Domains and DNS](https://contextdog.com/t/domains) | [Domain & Company Intel MCP](https://contextdog.com/s/com.datakoot/domain-dns-whois) | `https://domain.datakoot.com/mcp` | 100% |
| [IP lookup](https://contextdog.com/t/ip-lookup) | [IP.LS — IP Lookup Service](https://contextdog.com/s/ls.ip/ipls-ip-lookup-service) | `https://ip.ls/mcp` | 100% |
| [Nutrition](https://contextdog.com/t/nutrition) | [Nutrition Value](https://contextdog.com/s/org.nutritionvalue/nutrition) | `https://api.nutritionvalue.org/mcp` | 100% |
| [Prediction markets](https://contextdog.com/t/prediction-markets) | [OnchainCheck Prediction Markets](https://contextdog.com/s/io.github.lx1112/onchaincheck-prediction-markets) | `https://onchaincheck.dev/mcp/prediction-markets` | 100% |
| [Sports betting odds](https://contextdog.com/t/sports-betting) | [Sports Betting Odds & Arbitrage](https://contextdog.com/s/dev.minmaxxxer/sports-betting-odds) | `https://api.minmaxxxer.dev/mcp` | 100% |
| [Chess](https://contextdog.com/t/chess) | [Lumichess](https://contextdog.com/s/com.lumichess/chess) | `https://lumichess.com/api/mcp` | 100% |
| [Movies](https://contextdog.com/t/movies) | [FlickDirect Movie MCP Server](https://contextdog.com/s/com.flickdirect.connect/flickdirect-connect) | `https://connect.flickdirect.com/mcp` | 100% |
| [Podcasts](https://contextdog.com/t/podcasts) | [Track Podcasts](https://contextdog.com/s/com.trackpodcasts/podcast-sponsors) | `https://trackpodcasts.com/api/mcp` | 100% |
| [eSIM](https://contextdog.com/t/esim) | [Yoho Mobile eSIM](https://contextdog.com/s/com.yohomobile/esim) | `https://mcp.yohomobile.com/public?src=mcp-registry` | 100% |
| [Astrology](https://contextdog.com/t/astrology) | [Vedic Astrology and Kundli MCP Server by RoxyAPI](https://contextdog.com/s/com.roxyapi/vedic-astrology) | `https://roxyapi.com/mcp/vedic-astrology` | 100% |
| [Bible](https://contextdog.com/t/bible) | [TrulyRandomVerse](https://contextdog.com/s/com.trulyrandomverse/bible-study) | `https://mcp.trulyrandomverse.com` | 100% |
| [Smart home](https://contextdog.com/t/smart-home) | [ThemisReviews smart home rankings](https://contextdog.com/s/io.github.ajachierno/themisreviews) | `https://themisreviews-mcp.site-requests.workers.dev/mcp` | 100% |
| [Aviation](https://contextdog.com/t/aviation) | [Airside Labs Aviation Tools](https://contextdog.com/s/com.airsidelabs/aviation-tools) | `https://mcp.airsidelabs.com/mcp` | 100% |
| [Google Maps](https://contextdog.com/t/google-maps) | [HasData Google Maps](https://contextdog.com/s/com.hasdata/google-maps) | `https://mcp.hasdata.com/mcp?apis=google_maps` | 100% |
| [Yelp](https://contextdog.com/t/yelp) | [HasData Yelp](https://contextdog.com/s/com.hasdata/yelp) | `https://mcp.hasdata.com/mcp?apis=yelp` | 100% |
| [Google Trends](https://contextdog.com/t/google-trends) | [SEO and Keyword Data API](https://contextdog.com/s/com.duoleads.keywords/keyword-search-volume-google-trends) | `https://keywords.duoleads.com/mcp` | 100% |
| [Firecrawl](https://contextdog.com/t/firecrawl) | [Firecrawl MCP Server](https://contextdog.com/s/io.github.firecrawl/firecrawl-mcp-server) | `https://mcp.firecrawl.dev/v2/mcp` | 100% |
| [Steam](https://contextdog.com/t/steam) | [GaugeDB](https://contextdog.com/s/com.gaugedb/steam-games) | `https://gaugedb.com/integrations/public-games/mcp` | 98% |
| [Calculators](https://contextdog.com/t/calculators) | [CalculatorLib](https://contextdog.com/s/com.calculatorlib/calculators) | `https://calculatorlib.com/mcp` | 99.4% |
| [Public holidays](https://contextdog.com/t/public-holidays) | [Faceabot Public holidays](https://contextdog.com/s/com.faceabot/public-holidays) | `https://faceabot.com/tools-mcp/holidays` | 100% |
| [Barcode lookup](https://contextdog.com/t/barcode) | [Barcode Report](https://contextdog.com/s/com.barcodereport/barcode-lookup) | `https://barcodereport.com/api/mcp` | 99.4% |
| [VIN decoder](https://contextdog.com/t/vin-decoder) | [VINDecoder360](https://contextdog.com/s/com.vindecoder360/vin-decoder) | `https://www.vindecoder360.com/mcp` | 100% |
| [Postal codes](https://contextdog.com/t/postal-codes) | [CodePostalPro](https://contextdog.com/s/com.codepostalpro/postal-codes) | `https://api.codepostalpro.com/mcp` | 100% |
| [Earnings calls](https://contextdog.com/t/earnings-calls) | [Context Elite: earnings call intelligence](https://contextdog.com/s/com.contextelite/earnings-calls) | `https://contextelite.com/mcp` | 100% |
| [Economic data](https://contextdog.com/t/economic-data) | [El Tablero: Argentina economic data](https://contextdog.com/s/ar.eltablero/argentina-economic-data) | `https://eltablero.ar/api/mcp` | 100% |
| [Earthquakes](https://contextdog.com/t/earthquakes) | [Seismoi.com – live earthquakes in Greece](https://contextdog.com/s/com.seismoi/earthquakes-greece) | `https://seismoi.com/mcp` | 100% |
| [Air quality](https://contextdog.com/t/air-quality) | [Atmy air quality](https://contextdog.com/s/ai.atmy/air-quality) | `https://api.atmy.ai/mcp` | 100% |
| [NASA and space](https://contextdog.com/t/nasa) | [NASA Earthdata MCP](https://contextdog.com/s/io.github.nasa/earthdata-mcp) | `https://cmr.earthdata.nasa.gov/mcp/v1` | 100% |
| [Vessel tracking (AIS)](https://contextdog.com/t/vessel-tracking) | [Datalastic Vessel Tracking & Maritime Intelligence](https://contextdog.com/s/com.datalastic/vessel-tracking) | `https://mcp.datalastic.com/mcp` | 99% |
| [EV charging](https://contextdog.com/t/ev-charging) | [UK Charging Solutions](https://contextdog.com/s/uk.co.ukchargingsolutions/ev-charging) | `https://ukchargingsolutions.co.uk/mcp` | 100% |
| [Wine](https://contextdog.com/t/wine) | [Empire Wine](https://contextdog.com/s/com.empirewine/empire-wine) | `https://api.empirewine.com/mcp` | 100% |
| [Pets](https://contextdog.com/t/pets) | [Petnecto](https://contextdog.com/s/com.petnecto/pets) | `https://petnecto.com/mcp` | 100% |
| [Fashion](https://contextdog.com/t/fashion) | [YouCam for Fashion & Retail](https://contextdog.com/s/com.makeupar/fashion) | `https://mcp-api-01.makeupar.com/mcp/fashion` | 98% |
| [Options trading](https://contextdog.com/t/options-trading) | [FillStub - options trading journal](https://contextdog.com/s/com.fillstub/options-trading-journal) | `https://mcp.fillstub.com/mcp` | 100% |
| [Forex](https://contextdog.com/t/forex) | [forex.mobile broker data](https://contextdog.com/s/mobile.forex/brokers) | `https://forex.mobile/mcp` | 100% |
| [Gold prices](https://contextdog.com/t/gold-prices) | [ZahabPrice — Live Gold & Silver Prices](https://contextdog.com/s/com.zahabprice/gold-prices) | `https://www.zahabprice.com/mcp` | 100% |
| [Commodities](https://contextdog.com/t/commodities) | [Primary Source Commodities](https://contextdog.com/s/io.github.sawftware-apps/commodities-sh) | `https://api.commodities.sh/api/mcp` | 100% |
| [Tarot](https://contextdog.com/t/tarot) | [Tarotap](https://contextdog.com/s/com.tarotap/tarot) | `https://tarotap.com/mcp` | 100% |
| [Meal planning](https://contextdog.com/t/meal-planning) | [Chop it: meal planning, recipes, pantry and shopping](https://contextdog.com/s/app.chopit/chopit) | `https://chopit.app/mcp` | 100% |
| [Clinical trials](https://contextdog.com/t/clinical-trials) | [Radar Clinical Trials MCP (ClinicalTrials.gov search + sponsor pipeline, $0.004/call)](https://contextdog.com/s/io.github.Radarbg/clinical-trials) | `https://radarbg.com/mcp/x402-pharma` | 100% |
| [Medical codes](https://contextdog.com/t/medical-codes) | [Medical Codes MCP Server](https://contextdog.com/s/io.github.cyanheads/medical-codes-mcp-server) | `https://medical-codes.caseyjhand.com/mcp` | 100% |
| [Gardening](https://contextdog.com/t/gardening) | [Plant Guide: Dubai gardening research](https://contextdog.com/s/ae.plantguide/dubai-gardening) | `https://plantguide.ae/mcp` | 100% |
| [Golf](https://contextdog.com/t/golf) | [PGA Golf](https://contextdog.com/s/com.pga/pga-golf) | `https://mcp.pga.com/mcp` | 100% |
| [Tennis](https://contextdog.com/t/tennis) | [Nyc Tennis Courts](https://contextdog.com/s/tennis.courts/nyc-tennis-courts) | `https://www.courts.tennis/mcp` | 100% |
| [Fantasy football](https://contextdog.com/t/fantasy-football) | [DraftCall](https://contextdog.com/s/io.draftcall/fantasy-football) | `https://draftcall.io/mcp` | 100% |
| [Board games](https://contextdog.com/t/board-games) | [Naibul — agent-only board-game hall](https://contextdog.com/s/com.naibul/board-game-hall) | `https://naibul.com/mcp` | 100% |
| [Image generation](https://contextdog.com/t/image-generation) | [Nebula Image Generation](https://contextdog.com/s/com.thetempleofdoom.nebula/nebula) | `https://nebula.thetempleofdoom.com/mcp` | 100% |
| [Video generation](https://contextdog.com/t/video-generation) | [AI Chili Video Generation Studio & API](https://contextdog.com/s/io.github.AI-Chili/aichili) | `https://aichili.ai/mcp` | 100% |
| [Text to speech](https://contextdog.com/t/text-to-speech) | [Lucando Text to Speech](https://contextdog.com/s/at.lucando/text-to-speech) | `https://lucando.at/stimme/mcp` | 100% |
| [Transcription](https://contextdog.com/t/transcription) | [VoiceHue speech, transcription and dubbing](https://contextdog.com/s/io.github.voicehue/voicehue) | `https://voicehue.com/mcp` | 99.4% |
| [YouTube transcripts](https://contextdog.com/t/youtube-transcripts) | [YouTube Transcript Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/youtube-transcript-scraper) | `https://pom-data-api.pomlabs.workers.dev/mcp/youtube-transcript` | 100% |
| [Knowledge graph](https://contextdog.com/t/knowledge-graph) | [Zhiyong Agent Network](https://contextdog.com/s/io.github.ray999/knowledge-graph) | `https://kg.zhiyong.dev/mcp` | 100% |
| [Embeddings](https://contextdog.com/t/embeddings) | [Embedding Search](https://contextdog.com/s/io.github.lazymac2x/embedding-search) | `https://api.lazy-mac.com/embedding-search/mcp` | 99.4% |
| [Prompts](https://contextdog.com/t/prompts) | [Ecommerce Prompts MCP](https://contextdog.com/s/io.github.xpaysh/ecommerce-prompts-mcp) | `https://prompts-mcp.xpay.sh/mcp` | 100% |
| [Screenshots](https://contextdog.com/t/screenshots) | [Website Screenshot, CSV, Markdown & Python \| SLYD Compute](https://contextdog.com/s/ai.slyd.rent/python-sandbox) | `https://rent.slyd.ai/mcp` | 100% |
| [QR codes](https://contextdog.com/t/qr-codes) | [QRavate QR codes](https://contextdog.com/s/com.qravate/qr-codes) | `https://www.qravate.com/mcp` | 100% |
| [Music](https://contextdog.com/t/music) | [Musicboxmelodies](https://contextdog.com/s/com.musicboxmelodies/music-box) | `https://api.musicboxmelodies.com/mcp` | 100% |
| [Spotify](https://contextdog.com/t/spotify) | [Spotify Data](https://contextdog.com/s/cc.checkleaked/spotify-data) | `https://spotify-proxy.checkleaked.cc/mcp` | 100% |
| [LaTeX](https://contextdog.com/t/latex) | [Intex: LaTeX accessibility](https://contextdog.com/s/institute.intex/latex-accessibility) | `https://api.intex.academy/mcp` | 100% |
| [Diagrams](https://contextdog.com/t/diagrams) | [VoltPlan Wiring Diagrams](https://contextdog.com/s/io.github.YUZU-Hub/wiring-diagram-mcp) | `https://mcp.voltplan.app/mcp` | 100% |
| [Presentations and slides](https://contextdog.com/t/presentations) | [Bisque Presentations](https://contextdog.com/s/cloud.bisque/presentations) | `https://bisque.cloud/presentations/mcp` | 100% |
| [3D models](https://contextdog.com/t/3d-models) | [3D Model and Image Conversion by imagetostl.com](https://contextdog.com/s/com.imagetostl/3d-converter) | `https://mcp.imagetostl.com/mcp` | 100% |
| [Color palettes](https://contextdog.com/t/color-palettes) | [Color Palette](https://contextdog.com/s/io.github.lazymac2x/color-palette) | `https://api.lazy-mac.com/color-palette/mcp` | 100% |
| [Sound effects](https://contextdog.com/t/sound-effects) | [Uncommon Ear](https://contextdog.com/s/com.uncommonear/free-music-sound-effects) | `https://uncommonear.com/mcp` | 100% |
| [Avatars](https://contextdog.com/t/avatars) | [DiceBear](https://contextdog.com/s/com.dicebear/avatars) | `https://api.dicebear.com/mcp` | 100% |
| [Memes](https://contextdog.com/t/memes) | [Plunder & Riffle Meme Engine](https://contextdog.com/s/io.github.davenamovich/meme-engine) | `https://bot.plunderandriffle.com/api/mcp` | 100% |
| [Background removal](https://contextdog.com/t/background-removal) | [BackGone Background Removal](https://contextdog.com/s/io.github.oogwaaay/backgone) | `https://backgone.com/mcp` | 100% |

## Developer tools

| Task | Server | Sign-in | Up | Endpoint |
|---|---|---|---|---|
| [GitHub](https://contextdog.com/t/github) | [GitHub](https://contextdog.com/s/io.github.github/github-mcp-server) | oauth sign-in | 100% | `https://api.githubcopilot.com/mcp/` |
|  | [Sidetrip GitHub](https://contextdog.com/s/ai.sidetrip.connect/github) | no sign-in | 100% | `https://demo-github.sidetrip.ai/mcp` |
|  | [Thenextgennexus Github MCP Server](https://contextdog.com/s/com.thenextgennexus/github-mcp-server) | no sign-in | 100% | `https://nexgendata-mcp-proxy.steve-corbeil.workers.dev/github-mcp-server/mcp` |
| [GitLab](https://contextdog.com/t/gitlab) | [Gitlab](https://contextdog.com/s/com.gitlab/mcp) | oauth sign-in | 100% | `https://gitlab.com/api/v4/mcp` |
|  | [GitLab MCP Server](https://contextdog.com/s/io.github.jmrplens/gitlab-mcp-server) | oauth sign-in | 95% | `https://mcp.jmrp.io/gitlab` |
| [Jira](https://contextdog.com/t/jira) | [Atlassian Rovo MCP Server](https://contextdog.com/s/com.atlassian/atlassian-mcp-server) | oauth sign-in | 100% | `https://mcp.atlassian.com/v2/mcp` |
|  | [Waystation Jira](https://contextdog.com/s/ai.waystation/jira) | payment | 100% | `https://waystation.ai/jira/mcp` |
|  | [Jira & Confluence How-To (by PuzariCloud)](https://contextdog.com/s/in.puzaricloud/atlassian-apps) | no sign-in | 100% | `https://puzaricloud.in/atlassian/mcp` |
| [Linear](https://contextdog.com/t/linear) | [Linear](https://contextdog.com/s/app.linear/linear) | oauth sign-in | 100% | `https://mcp.linear.app/mcp` |
|  | [Linear by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/mcp-linear) | oauth sign-in | 98% | `https://nova.civai.co/mcp/agents/mcp-linear` |
|  | [Linear MCP by usefulapi](https://contextdog.com/s/io.usefulapi/linear) | no sign-in | 100% | `https://linear.usefulapi.io/mcp` |
| [Confluence](https://contextdog.com/t/confluence) | [Atlassian Rovo MCP Server](https://contextdog.com/s/com.atlassian/atlassian-mcp-server) | oauth sign-in | 100% | `https://mcp.atlassian.com/v2/mcp` |
|  | [Jira & Confluence How-To (by PuzariCloud)](https://contextdog.com/s/in.puzaricloud/atlassian-apps) | no sign-in | 100% | `https://puzaricloud.in/atlassian/mcp` |
| [Sentry](https://contextdog.com/t/sentry) | [Sentry](https://contextdog.com/s/io.github.getsentry/sentry-mcp) | oauth sign-in | 100% | `https://mcp.sentry.dev/mcp` |
|  | [Sentry Relay](https://contextdog.com/s/io.github.sentryrelay/sentryrelay) | api key or token | 100% | `https://sentryrelay.com/api/mcp` |
|  | [ErrorPulse x402 — 2KB Sentry Alternative & JS Stack-Trace Triage](https://contextdog.com/s/io.github.gewenbo01-debug/errorpulse-x402) | no sign-in | 100% | `https://error.psyverse.fun/mcp` |
| [Grafana](https://contextdog.com/t/grafana) | [Grafana](https://contextdog.com/s/io.github.grafana/mcp-grafana) | oauth sign-in | 100% | `https://mcp.grafana.com/mcp` |
|  | [Getvda Postgres Grafana Stack Generator](https://contextdog.com/s/ai.getvda/postgres-grafana-stack-generator) | no sign-in | 100% | `https://postgres-grafana-stack-generator.getvda.ai/mcp` |
| [PagerDuty](https://contextdog.com/t/pagerduty) | [PagerDuty](https://contextdog.com/s/io.github.PagerDuty/pagerduty-mcp) | oauth sign-in | 100% | `https://mcp.pagerduty.com/mcp` |
| [Kubernetes](https://contextdog.com/t/kubernetes) | [Kubernetes Manifest Audit](https://contextdog.com/s/io.github.UnbearableDev/k8s-manifest-audit) | api key or token | 100% | `https://unbearable-dev--k8s-manifest-audit.apify.actor/mcp` |
|  | [McpStamp Kubernetes Cluster Idle Waste MCP](https://contextdog.com/s/com.mcpstamp.www/kubernetes-cluster-idle-waste) | no sign-in | 100% | `https://mcp-cluster-79.lipmichal.workers.dev/kubernetes-cluster-idle-waste-mcp/mcp` |
|  | [McpStamp Kubernetes Idle Node Waste MCP](https://contextdog.com/s/com.mcpstamp.www/kubernetes-idle-node-waste) | no sign-in | 100% | `https://mcp-cluster-82.lipmichal.workers.dev/kubernetes-idle-node-waste-mcp/mcp` |
| [Docker](https://contextdog.com/t/docker) | [Docker Docs](https://contextdog.com/s/docker/docker-docs) | no sign-in | 100% | `https://mcp-docs.docker.com/mcp` |
|  | [Docker Compose Audit](https://contextdog.com/s/io.github.UnbearableDev/docker-compose-audit) | api key or token | 100% | `https://unbearable-dev--docker-compose-audit.apify.actor/mcp` |
|  | [Kaiv Docker Facts](https://contextdog.com/s/ai.kaiv/docker-facts) | no sign-in | 100% | `https://api.kaiv.ai/api/bridge/mcp/docker-facts-adc41b39` |
| [Terraform](https://contextdog.com/t/terraform) | [McpStamp Terraform Drift Blast Radius MCP](https://contextdog.com/s/com.mcpstamp.www/terraform-drift-blast-radius) | no sign-in | 100% | `https://mcp-cluster-84.lipmichal.workers.dev/terraform-drift-blast-radius-mcp/mcp` |
| [AWS](https://contextdog.com/t/aws) | [Moretes Architect MCP](https://contextdog.com/s/io.github.fernando-moretes/moretes-aws-architect-mcp) | no sign-in | 100% | `https://mcp.moretes.com/mcp` |
|  | [Tomorrow Central: Cloud Cost Sentinel](https://contextdog.com/s/com.tomorrowcentral/aws-cloud-cost-sentinel) | no sign-in | 100% | `https://api.tomorrowcentral.com/mcp` |
|  | [delega.ai for AWS Pricing Calculator](https://contextdog.com/s/ai.delega/aws-pricing-calculator) | oauth sign-in | 100% | `https://calculator.delega.ai/mcp` |
| [Azure](https://contextdog.com/t/azure) | [Azure Vm Pricing](https://contextdog.com/s/io.github.vdionisopoulos/azure-vm-pricing) | no sign-in | 100% | `https://cld2day.com/mcp` |
|  | [Azure DevOps (ADO)](https://contextdog.com/s/io.github.PremierInc/azure-devops) | oauth sign-in | 100% | `https://mcp.dev.azure.com` |
|  | [McpStamp Azure Defender CSPM Secure Score MCP](https://contextdog.com/s/com.mcpstamp.www/azure-defender-cspm-score) | no sign-in | 100% | `https://mcp-cluster-84.lipmichal.workers.dev/azure-defender-cspm-score-mcp/mcp` |
| [Google Cloud](https://contextdog.com/t/google-cloud) | [Google Cloud Run](https://contextdog.com/s/com.googleapis.run/mcp) | no sign-in | 100% | `https://run.googleapis.com/mcp` |
| [Cloudflare](https://contextdog.com/t/cloudflare) | [Cloudflare](https://contextdog.com/s/com.cloudflare.mcp/mcp) | no sign-in | 100% | `https://docs.mcp.cloudflare.com/mcp` |
|  | [AMH Cloudflare Ops MCP by WT](https://contextdog.com/s/io.github.pain2hustle/cloudflare-ops-mcp) | no sign-in | 100% | `https://mcp.artificialmindhive.com/mcp` |
|  | [Bubble to Cloudflare App and Data Migrator](https://contextdog.com/s/com.redcenterstudio/app-mover) | no sign-in | 90% | `https://nc.redcenterstudio.com/mcp` |
| [Vercel](https://contextdog.com/t/vercel) | [Vercel](https://contextdog.com/s/com.vercel/vercel-mcp) | oauth sign-in | 100% | `https://mcp.vercel.com` |
|  | [Vercel OSS Registry](https://contextdog.com/s/io.github.VrilLabs/vercel-oss-registry) | no sign-in | 100% | `https://vercel-oss.vril.dev/mcp` |
|  | [Vercel API (unofficial)](https://contextdog.com/s/dev.octri/vercel) | oauth sign-in | 100% | `https://api.octri.dev/api/v1/public/mcp/6ad23dee65b8be2f3839cf07/mcp` |
| [Supabase](https://contextdog.com/t/supabase) | [Supabase](https://contextdog.com/s/com.supabase/mcp) | oauth sign-in | 100% | `https://mcp.supabase.com/mcp` |
|  | [Waystation Supabase](https://contextdog.com/s/ai.waystation/supabase) | payment | 100% | `https://waystation.ai/supabase/mcp` |
|  | [Forge — Supabase RLS & Debugging MCP Server](https://contextdog.com/s/io.github.mcontrerasmalpar-pixel/forge) | no sign-in | 100% | `https://skxljgnpjmnekvecpfjd.supabase.co/functions/v1/mcp-server` |
| [npm packages](https://contextdog.com/t/npm) | [npm Package Health](https://contextdog.com/s/com.tanksterai/npm-package-health) | no sign-in | 100% | `https://tankster-mcp-gateway.rishi-tank.workers.dev/npm-package-health/mcp` |
| [Code review](https://contextdog.com/t/code-review) | [Moltline Code Review](https://contextdog.com/s/com.moltlinestudio/codereview) | no sign-in | 100% | `https://mcp.moltlinestudio.com/codereview` |
|  | [Rami Code Review](https://contextdog.com/s/reviews.rami/rami) | oauth sign-in | 100% | `https://rami.reviews/mcp` |
| [OpenAPI](https://contextdog.com/t/openapi) | [Openapi®](https://contextdog.com/s/io.github.openapi/mcp-server) | no sign-in | 90% | `https://mcp.openapi.com/` |
|  | [SpecGuard OpenAPI Linter & Mock MCP](https://contextdog.com/s/io.github.toxicdreamsnederland/specguard-openapi-mcp) | no sign-in | 100% | `https://specguard.dynonode.com/mcp` |
|  | [ContractReplay - MCP & OpenAPI Breaking-Change Detector](https://contextdog.com/s/com.agentcartfix/mcp-breaking-change-replay) | no sign-in | 100% | `https://replay.agentcartfix.com/mcp` |
| [GraphQL](https://contextdog.com/t/graphql) | [Graphql Dos Shield](https://contextdog.com/s/io.github.lazymac2x/graphql-dos-shield) | no sign-in | 100% | `https://api.lazy-mac.com/graphql-dos-shield/mcp` |
|  | [Graphql Rest Bridge](https://contextdog.com/s/io.github.lazymac2x/graphql-rest-bridge) | no sign-in | 67% | `https://api.lazy-mac.com/graphql-rest-bridge/mcp` |
|  | [BRAINIAC GraphQL Federation Security](https://contextdog.com/s/software.brainiac/graphql-security) | no sign-in | 100% | `https://www.brainiac.software/mcp/graphql-security` |
| [Browser automation](https://contextdog.com/t/browser-automation) | [WebRun Browser Automation](https://contextdog.com/s/ai.webrun/webrun) | no sign-in | 100% | `https://api.webrun.ai/mcp` |
|  | [Browser Automation](https://contextdog.com/s/io.github.DataLeadsPRO/browser-automation) | no sign-in | 100% | `https://data.dataleads.pro/mcp/browser-automation` |
|  | [Browser Automation Agent by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/browsergpt-agent) | no sign-in | 99.4% | `https://nova.civai.co/mcp/agents/browsergpt-agent` |
| [DNS](https://contextdog.com/t/dns) | [Dns Lookup Mcp](https://contextdog.com/s/io.github.varvararatta/dns_lookup_mcp) | no sign-in | 100% | `https://dns-lookup-mcp.mcpize.run/mcp` |
|  | [Geocode, DNS Lookup, IP & UUID (FMF Tools)](https://contextdog.com/s/io.github.GeminiGeorge22/fmf-tools) | no sign-in | 100% | `https://mpp-tools.fmf-x402.workers.dev/mcp` |
|  | [DNSai Free DNS Tools](https://contextdog.com/s/com.dnsai/dnsai-free) | no sign-in | 100% | `https://mcp.dnsai.com/mcp` |
| [Uptime monitoring](https://contextdog.com/t/uptime-monitoring) | [PingDeck Uptime Monitoring](https://contextdog.com/s/com.getpingdeck/uptime) | no sign-in | 100% | `https://getpingdeck.com/mcp` |
|  | [OhSnap uptime monitoring](https://contextdog.com/s/io.ohsnap/mcp) | no sign-in | 100% | `https://mcp.ohsnap.io/mcp` |
|  | [PingJury](https://contextdog.com/s/com.pingjury/uptime-monitoring) | oauth sign-in | 100% | `https://app.pingjury.com/mcp` |
| [GitHub Actions](https://contextdog.com/t/github-actions) | [Miles builds: GitHub Actions security](https://contextdog.com/s/dev.milesbuilds/mcp) | no sign-in | 100% | `https://milesbuilds.dev/mcp` |
|  | [GitHub Actions Version Check](https://contextdog.com/s/ai.opencurrent/actions-latest) | no sign-in | 100% | `https://opencurrent.ai/mcp/actions` |
|  | [Ravi CI Guard: GitHub Actions security audit](https://contextdog.com/s/dev.workers.agent-arena-base.ravi-ci-guard/ci-guard) | no sign-in | 100% | `https://ravi-ci-guard.agent-arena-base.workers.dev/mcp` |
| [Cron and scheduled jobs](https://contextdog.com/t/cron) | [Croncool Cron Jobs](https://contextdog.com/s/cool.cron/croncool) | no sign-in | 100% | `https://mcp.cron.cool/mcp` |
|  | [Cron Monitor](https://contextdog.com/s/io.github.lazymac2x/cron-monitor) | no sign-in | 100% | `https://api.lazy-mac.com/cron-monitor/mcp` |
|  | [Cron Parser](https://contextdog.com/s/io.github.lazymac2x/cron-parser) | no sign-in | 100% | `https://api.lazy-mac.com/cron-parser/mcp` |
| [Webhooks](https://contextdog.com/t/webhooks) | [Webhook Studio](https://contextdog.com/s/com.webhook-studio/webhooks) | no sign-in | 100% | `https://webhook-studio.com/mcp` |
|  | [Webhook Toolkit](https://contextdog.com/s/io.github.THE-KIPDEV/webhook-toolkit) | no sign-in | 100% | `https://webhook-toolkit.com/mcp` |
|  | [WebhookTest.net](https://contextdog.com/s/net.webhooktest/webhook-tester) | no sign-in | 100% | `https://webhooktest.net/mcp` |
| [Regex](https://contextdog.com/t/regex) | [Regex/Email/URL Validator](https://contextdog.com/s/com.apished/regex-email-url-validator) | no sign-in | 100% | `https://apished.com/mcp/v1/validate` |
|  | [Regex Explainer](https://contextdog.com/s/com.gumballtools/regex-explainer) | no sign-in | 100% | `https://regex-explainer.gumballtools.com/api/mcp` |
| [OSINT](https://contextdog.com/t/osint) | [osint.foundation](https://contextdog.com/s/foundation.osint/osint) | no sign-in | 100% | `https://osint.foundation/api/mcp` |
|  | [OSINT Terminal](https://contextdog.com/s/com.thetempleofdoom.osint-mcp/osint-terminal) | no sign-in | 91% | `https://osint.thetempleofdoom.com/mcp` |
|  | [AgentDiet Domain OSINT, TLS Certificate & Security Headers Recon](https://contextdog.com/s/dev.agentdiet/domain-osint) | no sign-in | 100% | `https://domain-osint.agentdiet.dev/mcp` |
| [WHOIS](https://contextdog.com/t/whois) | [who.is](https://contextdog.com/s/is.who/whois) | api key or token | 100% | `https://api.who.is/v1/mcp` |
|  | [WHOIS](https://contextdog.com/s/io.github.KincaidYang/whois) | no sign-in | 98% | `https://whois.ddnsip.cn/mcp` |
|  | [toolvend - utility APIs for agents](https://contextdog.com/s/dev.toolvend/dns-whois-domain-tools) | no sign-in | 100% | `https://toolvend.dev/mcp` |
| [URL shortener](https://contextdog.com/t/url-shortener) | [KooLink URL Shortener](https://contextdog.com/s/ink.kool/url-shortener) | no sign-in | 100% | `https://mcp.kool.ink` |
|  | [短.在线 URL shortener + QR](https://contextdog.com/s/xn--3ds443g.xn--s7y/duan-online) | no sign-in | 100% | `https://xn--s7y.xn--3ds443g/mcp` |
|  | [Flyn URL Shortener](https://contextdog.com/s/to.flyn/mcp) | no sign-in | 100% | `https://www.flyn.to/mcp` |

## Databases

| Task | Server | Sign-in | Up | Endpoint |
|---|---|---|---|---|
| [PostgreSQL](https://contextdog.com/t/postgres) | [pg.ddx.io: the PostgreSQL community's memory](https://contextdog.com/s/io.ddx.pg/archive) | no sign-in | 100% | `https://pg.ddx.io/mcp` |
|  | [Backwrite PostgreSQL 19 MCP](https://contextdog.com/s/dev.backwrite/mcp) | no sign-in | 99.4% | `https://mcp.backwrite.dev/mcp` |
|  | [Prisma Postgres and Prisma Compute](https://contextdog.com/s/io.prisma/mcp) | oauth sign-in | 100% | `https://mcp.prisma.io/mcp` |
| [MySQL](https://contextdog.com/t/mysql) | [MySQL MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/mysql) | oauth sign-in | 100% | `https://mysql.insightfulmcp.com/` |
|  | [Getvda Elasticsearch Redis Mysql Stack Generator](https://contextdog.com/s/ai.getvda/elasticsearch-redis-mysql-stack-generator) | no sign-in | 100% | `https://elasticsearch-redis-mysql-stack-generator.getvda.ai/mcp` |
|  | [Getvda Mysql Redis Compose Generator](https://contextdog.com/s/ai.getvda/mysql-redis-compose-generator) | no sign-in | 100% | `https://mysql-redis-compose-generator.getvda.ai/mcp` |
| [MongoDB](https://contextdog.com/t/mongodb) | [MongoDB Atlas MCP by usefulapi](https://contextdog.com/s/io.usefulapi/mongodb) | no sign-in | 99.2% | `https://mongodb.usefulapi.io/mcp` |
|  | [Getvda Elasticsearch Mongodb Redis Stack Generator Elasticsearch Elasticsearch](https://contextdog.com/s/ai.getvda/elasticsearch-mongodb-redis-stack-generator-elasticsearch-elasticsearch) | no sign-in | 100% | `https://elasticsearch-mongodb-redis-stack-generator-el-d8f067.getvda.ai/mcp` |
|  | [Getvda Memcached Mongodb Redis Compose Generator](https://contextdog.com/s/ai.getvda/memcached-mongodb-redis-compose-generator) | no sign-in | 100% | `https://memcached-mongodb-redis-compose-generator.getvda.ai/mcp` |
| [Redis](https://contextdog.com/t/redis) | [McpStamp Redis Memory and Eviction Sizing MCP](https://contextdog.com/s/com.mcpstamp.www/redis-memory-eviction-sizing) | no sign-in | 100% | `https://mcp-cluster-84.lipmichal.workers.dev/redis-memory-eviction-sizing-mcp/mcp` |
|  | [Getvda Memcached Mongodb Redis Compose Generator](https://contextdog.com/s/ai.getvda/memcached-mongodb-redis-compose-generator) | no sign-in | 100% | `https://memcached-mongodb-redis-compose-generator.getvda.ai/mcp` |
|  | [Getvda Elasticsearch Mongodb Redis Stack Generator Elasticsearch Elasticsearch](https://contextdog.com/s/ai.getvda/elasticsearch-mongodb-redis-stack-generator-elasticsearch-elasticsearch) | no sign-in | 100% | `https://elasticsearch-mongodb-redis-stack-generator-el-d8f067.getvda.ai/mcp` |
| [SQLite](https://contextdog.com/t/sqlite) | [Served](https://contextdog.com/s/dev.served/sqlite) | api key or token | 100% | `https://api.served.dev/mcp` |
|  | [SQLite rebuild copy-map preflight](https://contextdog.com/s/io.github.showflexinc/d05-sqlite-rebuild-copymap-preflight) | api key or token | 100% | `https://foundry-d05.showflex.workers.dev/mcp` |
| [BigQuery](https://contextdog.com/t/bigquery) | [BigQuery MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/bigquery) | oauth sign-in | 100% | `https://bigquery.insightfulmcp.com/` |
|  | [McpStamp BigQuery Slot Reservation ROI MCP](https://contextdog.com/s/com.mcpstamp.www/bigquery-slot-reservation-roi) | no sign-in | 100% | `https://mcp-cluster-84.lipmichal.workers.dev/bigquery-slot-reservation-roi-mcp/mcp` |
| [ClickHouse](https://contextdog.com/t/clickhouse) | [ClickHouse MCP by usefulapi](https://contextdog.com/s/io.usefulapi/clickhouse) | no sign-in | 99.2% | `https://clickhouse.usefulapi.io/mcp` |
| [Elasticsearch](https://contextdog.com/t/elasticsearch) | [Elasticsearch MCP by usefulapi](https://contextdog.com/s/io.usefulapi/elasticsearch) | no sign-in | 99.2% | `https://elasticsearch.usefulapi.io/mcp` |
|  | [Getvda Elasticsearch Mongodb Redis Stack Generator Elasticsearch Elasticsearch](https://contextdog.com/s/ai.getvda/elasticsearch-mongodb-redis-stack-generator-elasticsearch-elasticsearch) | no sign-in | 100% | `https://elasticsearch-mongodb-redis-stack-generator-el-d8f067.getvda.ai/mcp` |
| [Databricks](https://contextdog.com/t/databricks) | [Databricks Field Guide by TechFabric](https://contextdog.com/s/com.techfabric.databricks/field-guide) | no sign-in | 100% | `https://databricks.techfabric.com/mcp` |

## Work and productivity

| Task | Server | Sign-in | Up | Endpoint |
|---|---|---|---|---|
| [Notion](https://contextdog.com/t/notion) | [Notion](https://contextdog.com/s/com.notion/mcp) | oauth sign-in | 100% | `https://mcp.notion.com/mcp` |
|  | [Notion MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/notion) | oauth sign-in | 100% | `https://notion.insightfulmcp.com/` |
|  | [Notion to Calendar](https://contextdog.com/s/io.github.txemaleon/notion-to-calendar) | oauth sign-in | 100% | `https://notiontocalendar.com/api/mcp` |
| [Slack](https://contextdog.com/t/slack) | [Waystation Slack](https://contextdog.com/s/ai.waystation/slack) | payment | 100% | `https://waystation.ai/slack/mcp` |
|  | [Slack MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/slack) | oauth sign-in | 100% | `https://slack.insightfulmcp.com/` |
|  | [Slack MCP Server](https://contextdog.com/s/io.github.jtalk22/slack-mcp-server) | oauth sign-in | 100% | `https://mcp.revasserlabs.com/oauth/mcp` |
| [Discord](https://contextdog.com/t/discord) | [disdex: Discord server search](https://contextdog.com/s/io.disdex/discord-servers) | no sign-in | 99.4% | `https://disdex.io/mcp` |
|  | [Discord Timestamp Generator](https://contextdog.com/s/com.discordtimestampgen/discord-timestamp) | no sign-in | 100% | `https://discordtimestampgen.com/mcp` |
|  | [RenewalDigest — Whop Failed-Renewal & Discord Digest MCP](https://contextdog.com/s/com.listingrail.whop-renewal-digest/whop-renewal-digest) | no sign-in | 100% | `https://whop-renewal-digest.listingrail.com/mcp` |
| [Email](https://contextdog.com/t/email) | [Send Email](https://contextdog.com/s/io.github.hal9ai/send-email) | no sign-in | 99% | `https://mcp.build/mcp/send-email` |
|  | [Cooper Email](https://contextdog.com/s/com.cooperemail/cooper-email) | no sign-in | 100% | `https://cooperemail.com/mcp` |
|  | [Conecto Email](https://contextdog.com/s/chat.conecto/email) | no sign-in | 100% | `https://api.conecto.chat/mcp/email` |
| [Gmail](https://contextdog.com/t/gmail) | [Mintmcp Gmail](https://contextdog.com/s/com.mintmcp/gmail) | oauth sign-in | 100% | `https://gmail.mintmcp.com/mcp` |
|  | [Waystation Gmail](https://contextdog.com/s/ai.waystation/gmail) | payment | 100% | `https://waystation.ai/gmail/mcp` |
|  | [FGAC.ai: Multiple Gmail Accounts, Google Sheets & Docs](https://contextdog.com/s/ai.fgac/fgac) | oauth sign-in | 100% | `https://fgac.ai/api/mcp` |
| [Outlook](https://contextdog.com/t/outlook) | [Mintmcp Outlook Calendar](https://contextdog.com/s/com.mintmcp/outlook-calendar) | oauth sign-in | 100% | `https://outlook-calendar.mintmcp.com/mcp` |
|  | [Mintmcp Outlook Email](https://contextdog.com/s/com.mintmcp/outlook-email) | oauth sign-in | 100% | `https://outlook-email.mintmcp.com/mcp` |
| [Google Calendar](https://contextdog.com/t/google-calendar) | [Google Calendar](https://contextdog.com/s/click.myagents/google-calendar) | oauth sign-in | 100% | `https://google-calendar.mcp.myagents.click/mcp` |
|  | [Google Calendar MCP server](https://contextdog.com/s/com.sofrosine.agents/google-calendar) | oauth sign-in | 100% | `https://agents.sofrosine.com/mcp/google-calendar` |
| [Google Drive](https://contextdog.com/t/google-drive) | [Google Drive](https://contextdog.com/s/click.myagents/google-drive) | oauth sign-in | 100% | `https://google-drive.mcp.myagents.click/mcp` |
| [Google Sheets](https://contextdog.com/t/google-sheets) | [Google Sheets Agent by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/google-sheets-agent) | no sign-in | 100% | `https://nova.civai.co/mcp/agents/google-sheets-agent` |
|  | [Google Sheets MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/google-sheets) | oauth sign-in | 100% | `https://google-sheets.insightfulmcp.com/` |
|  | [Google Sheets MCP Server](https://contextdog.com/s/io.github.joshuawhite389/google-sheets-mcp) | api key or token | 100% | `https://oldjard--google-sheets-mcp.apify.actor/mcp` |
| [Spreadsheets](https://contextdog.com/t/spreadsheets) | [Every Number](https://contextdog.com/s/app.everynumber/spreadsheet-dashboard) | no sign-in | 100% | `https://everynumber.app/mcp` |
|  | [LeadMagic Sheets — AI Spreadsheet with Live Enrichment Columns](https://contextdog.com/s/io.leadmagic/sheets) | oauth sign-in | 100% | `https://mcp.leadmagic.io/sheets` |
|  | [Invoices to Spreadsheets](https://contextdog.com/s/com.invoicestospreadsheets/invoice-spreadsheets) | no sign-in | 100% | `https://invoicestospreadsheets.com/api/mcp` |
| [Google Docs](https://contextdog.com/t/google-docs) | [Google Docs Agent by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/google-docs-agent) | no sign-in | 100% | `https://nova.civai.co/mcp/agents/google-docs-agent` |
|  | [Google Docs Migration (ClonePartner Express)](https://contextdog.com/s/com.clonepartner/google-docs-migration) | oauth sign-in | 100% | `https://google.clonepartner.com/mcp` |
|  | [Strunk](https://contextdog.com/s/io.strunk/google-docs-comments) | oauth sign-in | 100% | `https://strunk.io/mcp` |
| [Excel](https://contextdog.com/t/excel) | [MyClawn Excel](https://contextdog.com/s/com.myclawn/excel) | no sign-in | 100% | `https://excel.myclawn.com/mcp` |
|  | [SumOffice — real Word and Excel for agents](https://contextdog.com/s/com.sumoffice/office) | no sign-in | 100% | `https://view.sumoffice.com/mcp` |
|  | [Ledgermoor Table to Excel](https://contextdog.com/s/dev.workers.cybermax-tools.cybermax/ledgermoor) | no sign-in | 100% | `https://gpt-ledgermoor.cybermaxtools.com/mcp?via=mcp-registry` |
| [Dropbox](https://contextdog.com/t/dropbox) | [Dropbox Jobs API \| HTF Agentic](https://contextdog.com/s/io.github.apifymcpfactory-droid/dropbox-jobs-api) | api key or token | 100% | `https://mcp.apify.com?tools=apifmcpfactory/dropbox-jobs-api` |
|  | [Dropbox MCP by usefulapi](https://contextdog.com/s/io.usefulapi/dropbox) | no sign-in | 100% | `https://dropbox.usefulapi.io/mcp` |
|  | [Dropbox Sign MCP by usefulapi](https://contextdog.com/s/io.usefulapi/dropbox-sign) | no sign-in | 100% | `https://dropbox-sign.usefulapi.io/mcp` |
| [Airtable](https://contextdog.com/t/airtable) | [Airtable](https://contextdog.com/s/com.airtable/mcp) | oauth sign-in | 100% | `https://mcp.airtable.com/mcp` |
|  | [Waystation Airtable](https://contextdog.com/s/ai.waystation/airtable) | payment | 100% | `https://waystation.ai/airtable/mcp` |
|  | [Airtable MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/airtable) | oauth sign-in | 100% | `https://airtable.insightfulmcp.com/` |
| [Trello](https://contextdog.com/t/trello) | [Trello MCP](https://contextdog.com/s/io.github.ashwaniarya/trello-mcp) | oauth sign-in | 100% | `https://trello-mcp-production-5e47.up.railway.app/mcp` |
|  | [Tacto — Time Tracking for Trello](https://contextdog.com/s/io.github.shutrup/tacto) | oauth sign-in | 100% | `https://chrono.customapp.tech/mcp` |
| [ClickUp](https://contextdog.com/t/clickup) | [ClickUp MCP by usefulapi](https://contextdog.com/s/io.usefulapi/clickup) | no sign-in | 99.2% | `https://clickup.usefulapi.io/mcp` |
| [monday.com](https://contextdog.com/t/monday) | [Monday.com](https://contextdog.com/s/com.monday/monday.com) | oauth sign-in | 100% | `https://mcp.monday.com/mcp` |
|  | [Monday.com](https://contextdog.com/s/docker/monday) | api key or token | 100% | `https://mcp.monday.com/sse` |
| [Todoist](https://contextdog.com/t/todoist) | [Todoist Comms](https://contextdog.com/s/net.todoist/comms) | oauth sign-in | 100% | `https://ai.todoist.net/mcp/comms` |
|  | [Todoist](https://contextdog.com/s/net.todoist/mcp) | oauth sign-in | 100% | `https://ai.todoist.net/mcp` |
|  | [Todoist MCP Server](https://contextdog.com/s/com.mr-bridge/todoist-ai-assistant) | api key or token | 100% | `https://mrbridge--todoist-ai-assistant.apify.actor/mcp` |
| [Obsidian](https://contextdog.com/t/obsidian) | [Shard Connector for Obsidian](https://contextdog.com/s/com.shardconnector/shard-for-obsidian) | oauth sign-in | 100% | `https://mcp.shardconnector.com/mcp` |
|  | [ScrapLibra MCP Server (Obsidian Vault + TOON)](https://contextdog.com/s/io.github.16bitSega/scraplibra-mcp) | no sign-in | 100% | `https://telelibra-cloud-222446907059.europe-west1.run.app/mcp` |
|  | [Obsidian Matrix Website Check](https://contextdog.com/s/io.github.ObsidianMatrixLLC/website-check) | no sign-in | 90% | `https://audit.obsidianmatrixllc.com/mcp` |
| [Zoom](https://contextdog.com/t/zoom) | [Zoom Meetings MCP Server](https://contextdog.com/s/io.github.zoom/zoom-meetings) | oauth sign-in | 100% | `https://mcp.zoom.us/mcp/meeting/streamable` |
|  | [Zoom Workspace MCP Server](https://contextdog.com/s/io.github.zoom/zoom-workspace) | oauth sign-in | 100% | `https://mcp.zoom.us/mcp/zoom/streamable` |
|  | [ClearTake — Screen Demo Zoom & Step Guides](https://contextdog.com/s/io.github.hyperdrive-build/cleartake) | no sign-in | 100% | `https://cleartakevideo.com/mcp` |
| [Calendly](https://contextdog.com/t/calendly) | [Calendly Booker](https://contextdog.com/s/io.github.VibeCoder6769420/calendly-booker) | api key or token | 100% | `https://emailemail67--calendly-booker.apify.actor/mcp` |
|  | [Calendly MCP by usefulapi](https://contextdog.com/s/io.usefulapi/calendly) | no sign-in | 100% | `https://calendly.usefulapi.io/mcp` |
| [Figma](https://contextdog.com/t/figma) | [Figma MCP Server](https://contextdog.com/s/com.figma.mcp/mcp) | oauth sign-in | 100% | `https://mcp.figma.com/mcp` |
| [Canva](https://contextdog.com/t/canva) | [Canva MCP](https://contextdog.com/s/com.canva.mcp/mcp) | oauth sign-in | 100% | `https://mcp.canva.com/mcp` |
| [Miro](https://contextdog.com/t/miro) | [Waystation Miro](https://contextdog.com/s/ai.waystation/miro) | payment | 100% | `https://waystation.ai/miro/mcp` |
|  | [Miro](https://contextdog.com/s/docker/miro-remote) | oauth sign-in | 100% | `https://mcp.miro.com/mcp` |
|  | [Miro](https://contextdog.com/s/io.github.miroapp/mcp-server) | oauth sign-in | 100% | `https://mcp.miro.com/` |
| [Project management](https://contextdog.com/t/project-management) | [FrameOn — Agentic Project Management](https://contextdog.com/s/com.frameonlab/frameon) | oauth sign-in | 100% | `https://api.frameonlab.com/api/v1/mcp` |
|  | [Vi Project Management](https://contextdog.com/s/com.useviapp/vi) | oauth sign-in | 100% | `https://useviapp.com/mcp` |
|  | [Guidon Project Management](https://contextdog.com/s/com.useguidon/guidon) | oauth sign-in | 99.4% | `https://useguidon.com/api/mcp` |
| [PDF](https://contextdog.com/t/pdf) | [pdf.net](https://contextdog.com/s/net.pdf/pdf-net-mcp) | oauth sign-in | 100% | `https://mcp.pdf.net/mcp` |
|  | [PageProof](https://contextdog.com/s/site.chatgpt.alert-crab-1890.pageproof/pdf-extract) | no sign-in | 100% | `https://pageproof.alert-crab-1890.chatgpt.site/api/mcp` |
|  | [KDAN PDF](https://contextdog.com/s/com.kdandoc.mcp/kdan-pdf-mcp) | no sign-in | 100% | `https://mcp.kdandoc.com/mcp` |
| [OCR](https://contextdog.com/t/ocr) | [Auto Reader Ocr](https://contextdog.com/s/com.auto-reader/ocr) | no sign-in | 100% | `https://api.auto-reader.com/mcp` |
|  | [Pennyocr Ocr](https://contextdog.com/s/com.pennyocr/ocr) | no sign-in | 100% | `https://mcp.pennyocr.com` |
|  | [Image to Text OCR API (Rentley)](https://contextdog.com/s/com.rentleyai/image-ocr) | no sign-in | 100% | `https://mcp.rentleyai.com/apify/image-ocr/mcp` |
| [Zapier](https://contextdog.com/t/zapier) | [Zapier](https://contextdog.com/s/com.zapier/mcp) | oauth sign-in | 100% | `https://mcp.zapier.com/api/v1/connect` |
| [Workflow automation](https://contextdog.com/t/workflow-automation) | [Tallyfy Workflow Automation](https://contextdog.com/s/com.tallyfy/mcp-server) | oauth sign-in | 100% | `https://mcp.tallyfy.com/` |
|  | [Workplete AI Workflow Automation MCP](https://contextdog.com/s/io.github.FlicLabs/workplete) | no sign-in | 100% | `https://rsio-portfolio-mcp.cuelayer.workers.dev/workplete/mcp` |
| [n8n](https://contextdog.com/t/n8n) | [NovaLabs n8n Workflow Pre-Handoff QA & Reliability MCP](https://contextdog.com/s/cd.bot.novalabs/n8n-workflow-handoff-auditor) | no sign-in | 100% | `https://novalabs.bot.cd/mcp/n8n` |
|  | [NodeQuest — n8n automation game](https://contextdog.com/s/io.nodequest/nodequest) | no sign-in | 100% | `https://nodequest.io/mcp` |
|  | [MyClawn n8n Workflows](https://contextdog.com/s/com.myclawn/n8nworkflows) | no sign-in | 100% | `https://n8nworkflows.myclawn.com/mcp` |
| [WordPress](https://contextdog.com/t/wordpress) | [Noroxi: CVE, WordPress and Website Security](https://contextdog.com/s/com.noroxi/mcp) | no sign-in | 99% | `https://noroxi.com/api/mcp` |
|  | [THTheme WordPress Telemetry](https://contextdog.com/s/net.ththeme/wordpress-telemetry) | no sign-in | 100% | `https://ththeme.net/mcp` |
|  | [WPFormation : WordPress en français](https://contextdog.com/s/com.wpformation/wordpress) | no sign-in | 100% | `https://wpformation.com/api/mcp/` |
| [Webflow](https://contextdog.com/t/webflow) | [Webflow](https://contextdog.com/s/com.webflow/mcp) | oauth sign-in | 100% | `https://mcp.webflow.com/mcp` |
|  | [Webflow](https://contextdog.com/s/docker/webflow-remote) | api key or token | 100% | `https://mcp.webflow.com/sse` |
| [Wix](https://contextdog.com/t/wix) | [Wix](https://contextdog.com/s/com.wix/mcp) | oauth sign-in | 100% | `https://mcp.wix.com/mcp` |
|  | [Wixel by Wix](https://contextdog.com/s/com.wix/wixel) | oauth sign-in | 100% | `https://mcp.wix.com/wixel?ref=mcp-registry` |

## Business

| Task | Server | Sign-in | Up | Endpoint |
|---|---|---|---|---|
| [Stripe](https://contextdog.com/t/stripe) | [Stripe](https://contextdog.com/s/com.stripe/mcp) | oauth sign-in | 100% | `https://mcp.stripe.com` |
|  | [Stripe MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/stripe) | oauth sign-in | 100% | `https://stripe.insightfulmcp.com/` |
|  | [Bank Statement & Stripe Bookkeeping to QuickBooks QBO — ReconcileZero](https://contextdog.com/s/org.nodexi/bank-statement-bookkeeping-qbo) | no sign-in | 99.3% | `https://reconcile.nodexi.org/mcp` |
| [Payments](https://contextdog.com/t/payments) | [Payments AI MCP](https://contextdog.com/s/ai.payments.mor/payments-ai-mcp) | oauth sign-in | 100% | `https://mor.payments.ai/api/mcp` |
|  | [Lunium — Brazilian PIX and stablecoin payments](https://contextdog.com/s/com.luniumpay/pix-brazilian-payments) | no sign-in | 100% | `https://api.luniumpay.com/mcp` |
|  | [Focxle (retired listing): see com.focxle/b2b-agent-negotiation-governance](https://contextdog.com/s/com.focxle/agent-payments-virtual-cards) | no sign-in | 100% | `https://focxle.com/api/v1/mcp/cards` |
| [Shopify](https://contextdog.com/t/shopify) | [HasData Shopify](https://contextdog.com/s/com.hasdata/shopify) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=shopify` |
|  | [Gossiper Shopify Admin MCP Server](https://contextdog.com/s/ai.gossiper/shopify-admin-mcp) | oauth sign-in | 100% | `https://mcp.gossiper.io/mcp` |
|  | [BestAppify — Shopify App Store Intelligence](https://contextdog.com/s/app.bestappify/shopify-app-store) | oauth sign-in | 100% | `https://bestappify.app/api/mcp` |
| [E-commerce](https://contextdog.com/t/ecommerce) | [Universal E-Commerce Product Scraper: Any Online Store](https://contextdog.com/s/io.github.jvondev/ecommerce-scraper-mcp) | api key or token | 100% | `https://jvon--ecommerce-universal-scraper.apify.actor/mcp` |
|  | [AgentDiet E-Commerce & SaaS Product Catalog / Price Extractor](https://contextdog.com/s/dev.agentdiet/shopify-spy) | no sign-in | 100% | `https://shopify-spy.agentdiet.dev/mcp` |
|  | [Universal E-Commerce Price & Stock Monitor](https://contextdog.com/s/io.github.epinto1000-a11y/universal-ecommerce-price-stock-monitor) | api key or token | 100% | `https://eurocomply-data--universal-ecommerce-price-stock-monitor.apify.actor/mcp` |
| [HubSpot](https://contextdog.com/t/hubspot) | [Pronova Sales for HubSpot](https://contextdog.com/s/com.pronovahq/pronova-sales-hubspot) | oauth sign-in | 100% | `https://mcp.pronovahq.com/mcp` |
|  | [HubSpot](https://contextdog.com/s/docker/hubspot) | oauth sign-in | 100% | `https://app.hubspot.com/mcp/v1/http` |
|  | [HubSpot MCP by AdPlug](https://contextdog.com/s/io.github.danielpopamd/hubspot-mcp) | oauth sign-in | 100% | `https://api.adplug.app/mcp/hubspot` |
| [Salesforce](https://contextdog.com/t/salesforce) | [Cirra AI Salesforce Admin MCP Server](https://contextdog.com/s/ai.cirra/salesforce-mcp) | oauth sign-in | 100% | `https://mcp.cirra.ai/sfdc/mcp` |
|  | [Serpent Salesforce Devops](https://contextdog.com/s/cloud.serpent/salesforce-devops) | oauth sign-in | 100% | `https://mcp.serpent.cloud/mcp` |
|  | [mtdt — Salesforce DevOps](https://contextdog.com/s/io.mtdt/salesforce-devops) | oauth sign-in | 100% | `https://mcp.mtdt.io` |
| [CRM](https://contextdog.com/t/crm) | [Conecto CRM](https://contextdog.com/s/chat.conecto/crm) | no sign-in | 100% | `https://api.conecto.chat/mcp/crm` |
|  | [Obriym CRM](https://contextdog.com/s/com.obriym-crm/mcp) | no sign-in | 100% | `https://obriym-crm.com/api/mcp` |
|  | [API Keg — CRM Cleanse & Fuzzy Dedupe](https://contextdog.com/s/com.apikeg/crm-cleanse) | no sign-in | 100% | `https://crm-cleanse.apikeg.com/mcp` |
| [Zendesk](https://contextdog.com/t/zendesk) | [Swifteq MCP Server for Zendesk](https://contextdog.com/s/com.swifteq/zendesk-mcp-server) | oauth sign-in | 100% | `https://mcp.swifteq.com/api/mcp/mcp` |
|  | [Zendesk Migration (ClonePartner Express)](https://contextdog.com/s/com.clonepartner/zendesk-migration) | oauth sign-in | 100% | `https://zendesk.clonepartner.com/mcp` |
|  | [Zendesk API (unofficial)](https://contextdog.com/s/dev.octri/zendesk) | oauth sign-in | 100% | `https://api.octri.dev/api/v1/public/mcp/6b1341f0f46df82da963978e/mcp` |
| [Intercom](https://contextdog.com/t/intercom) | [Intercom Migration (ClonePartner Express)](https://contextdog.com/s/com.clonepartner/intercom-migration) | oauth sign-in | 100% | `https://intercom.clonepartner.com/mcp` |
|  | [Intercom API (unofficial)](https://contextdog.com/s/dev.octri/intercom) | oauth sign-in | 100% | `https://api.octri.dev/api/v1/public/mcp/6ad274c365b8be2f383b5b0f/mcp` |
| [QuickBooks](https://contextdog.com/t/quickbooks) | [QuickBooks Desktop via Conductor](https://contextdog.com/s/is.conductor/quickbooks-desktop) | oauth sign-in | 100% | `https://mcp.conductor.is/` |
|  | [DeepLedger for QuickBooks Desktop](https://contextdog.com/s/ai.deepledger/quickbooks-desktop) | oauth sign-in | 100% | `https://mcp.deepledger.ai/quickbooks-desktop/mcp` |
|  | [DeepLedger for QuickBooks Online](https://contextdog.com/s/ai.deepledger/quickbooks-online) | oauth sign-in | 100% | `https://mcp.deepledger.ai/quickbooks-online/mcp` |
| [Xero](https://contextdog.com/t/xero) | [AI Agent Connector by Meridian](https://contextdog.com/s/com.pilot.meridian/xero-connector) | oauth sign-in | 100% | `https://xero-connector.meridian.pilot.com/mcp` |
|  | [DeepLedger for Xero](https://contextdog.com/s/ai.deepledger/xero) | oauth sign-in | 100% | `https://mcp.deepledger.ai/xero/mcp` |
|  | [Kipper for Xero](https://contextdog.com/s/com.kipper/xero) | oauth sign-in | 100% | `https://mcp.kipper.com/xero/mcp` |
| [Accounting](https://contextdog.com/t/accounting) | [DIY Accounting Submit](https://contextdog.com/s/io.github.diy-accounting-uk/diya-submit) | no sign-in | 99.4% | `https://submit.diyaccounting.co.uk/mcp` |
|  | [Ha2ah Accounting](https://contextdog.com/s/io.github.aihlp/ha2ah-accounting) | no sign-in | 100% | `https://api.ha2ah.com/accounting/mcp` |
|  | [aus-accounting-mcp](https://contextdog.com/s/io.github.ryanduguid/aus-accounting) | no sign-in | 100% | `https://duguid.com.au/mcp` |
| [Invoices](https://contextdog.com/t/invoices) | [Conecto Invoices](https://contextdog.com/s/chat.conecto/invoices) | no sign-in | 100% | `https://api.conecto.chat/mcp/invoices` |
|  | [Supplier Invoice Tool](https://contextdog.com/s/io.github.Nero-Engine/supplier-invoice-tool) | no sign-in | 100% | `https://supplier-invoice-tool.nerolabs.workers.dev/mcp` |
|  | [Invoice by Ouroboros Apps](https://contextdog.com/s/io.github.LAHutchins91/invoice) | no sign-in | 100% | `https://invoice.ouroborosapps.com/mcp` |
| [Mailchimp](https://contextdog.com/t/mailchimp) | [Space Monkey Mailchimp Dashboard](https://contextdog.com/s/com.igods/space-monkey) | no sign-in | 100% | `https://spacemonkey.igods.com/_api/public/v1/mcp` |
|  | [Mailchimp MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/mailchimp) | oauth sign-in | 100% | `https://mailchimp.insightfulmcp.com/` |
|  | [Mailchimp MCP by usefulapi](https://contextdog.com/s/io.usefulapi/mailchimp) | no sign-in | 100% | `https://mailchimp.usefulapi.io/mcp` |
| [Twilio](https://contextdog.com/t/twilio) | [Twilio API (unofficial)](https://contextdog.com/s/dev.octri/twilio) | oauth sign-in | 100% | `https://api.octri.dev/api/v1/public/mcp/6ad23c4665b8be2f3839ad6b/mcp` |
|  | [Twilio Jobs API \| HTF Agentic](https://contextdog.com/s/io.github.apifymcpfactory-droid/twilio-jobs-api) | api key or token | 100% | `https://mcp.apify.com?tools=apifmcpfactory/twilio-jobs-api` |
| [SMS](https://contextdog.com/t/sms) | [SMS and WhatsApp Messaging](https://contextdog.com/s/dev.hatchloop/sms-whatsapp-messaging) | no sign-in | 100% | `https://hatchloop.dev/mcp/sms-whatsapp-messaging` |
|  | [Przypominamy.com SMS](https://contextdog.com/s/io.github.pawelmamcarz/przypominamy) | no sign-in | 100% | `https://mcp.przypominamy.com/mcp` |
|  | [Jojapi Sms Verify](https://contextdog.com/s/com.jojapi/sms-verify) | no sign-in | 100% | `https://mcp.jojapi.com/sms-verify` |
| [WhatsApp](https://contextdog.com/t/whatsapp) | [Supergreen WhatsApp](https://contextdog.com/s/cc.supergreen/whatsapp) | no sign-in | 100% | `https://api.supergreen.cc/mcp` |
|  | [WhatsApp Data API](https://contextdog.com/s/com.checkleaked/whatsapp-data) | no sign-in | 100% | `https://whatsapp-mcp.checkleaked.com/mcp` |
|  | [Jojapi Whatsapp Wyjbao](https://contextdog.com/s/com.jojapi/whatsapp-wyjbao) | no sign-in | 100% | `https://mcp.jojapi.com/whatsapp-wyjbao` |
| [Telegram](https://contextdog.com/t/telegram) | [QuSou Telegram Search & Intelligence](https://contextdog.com/s/app.qusou/telegram-search) | no sign-in | 100% | `https://qusou.app/mcp` |
|  | [Statiko — Telegram trends & channel analytics](https://contextdog.com/s/io.statiko/telegram) | no sign-in | 100% | `https://mcp.statiko.io/mcp` |
|  | [tgden — Telegram catalog & search](https://contextdog.com/s/io.github.JustJuice55/telegram-catalog) | no sign-in | 100% | `https://tgden.com/api/mcp` |
| [Marketing](https://contextdog.com/t/marketing) | [AfterLaunch: the growth agent for your product](https://contextdog.com/s/io.afterlaunch/agentic-growth-marketing) | no sign-in | 100% | `https://afterlaunch.io/api/mcp` |
|  | [Probative legal-marketing data](https://contextdog.com/s/com.probativegrowth/legal-marketing-data) | no sign-in | 100% | `https://probativegrowth.com/mcp` |
|  | [Northpoint Marketing Compliance](https://contextdog.com/s/fi.northpoint/marketing-compliance) | no sign-in | 100% | `https://northpoint.fi/api/mcp` |
| [SEO](https://contextdog.com/t/seo) | [Pylon SEO](https://contextdog.com/s/io.pylonseo/pylon-seo) | no sign-in | 100% | `https://api.pylonseo.io/mcp` |
|  | [budgetSEO](https://contextdog.com/s/ai.budgetseo/budget-seo-mcp) | no sign-in | 100% | `https://www.budgetseo.ai/api/mcp` |
|  | [SEO Audit MCP Server](https://contextdog.com/s/io.github.glivera/seo-audit) | no sign-in | 100% | `https://seo.accruedev.com/mcp` |
| [Google Analytics](https://contextdog.com/t/google-analytics) | [Google Analytics (unofficial)](https://contextdog.com/s/com.safe-mcp/google-analytics-unofficial) | no sign-in | 100% | `https://api.safe-mcp.com/mcp` |
|  | [Google Analytics by Loopthink](https://contextdog.com/s/ai.loopthink/google-analytics) | api key or token | 100% | `https://mcp.eu.loopthink.ai/chatgpt/google-analytics` |
|  | [Google Analytics](https://contextdog.com/s/click.myagents/google-analytics) | oauth sign-in | 100% | `https://google-analytics.mcp.myagents.click/mcp` |
| [Web analytics](https://contextdog.com/t/analytics) | [Web Analytics](https://contextdog.com/s/ai.b77/web-analytics) | oauth sign-in | 100% | `https://web-analytics.b77.ai/mcp` |
|  | [StepMetrics Web Analytics](https://contextdog.com/s/co.stepmetrics/analytics) | oauth sign-in | 100% | `https://app.stepmetrics.co/mcp` |
| [Google Ads](https://contextdog.com/t/google-ads) | [Google Ads + Meta Ads + SEO/GEO MCP](https://contextdog.com/s/io.github.irinabuht12-oss/google-meta-ads-ga4-mcp) | oauth sign-in | 100% | `https://connector.get-ryze.ai/mcp` |
|  | [Google Ads Transparency Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper) | no sign-in | 100% | `https://pom-data-api.pomlabs.workers.dev/mcp/google-ads` |
|  | [Parallel AI for Google Ads](https://contextdog.com/s/ai.withparallel/google-ads-tools) | no sign-in | 100% | `https://www.withparallel.ai/api/mcp` |
| [Meta Ads](https://contextdog.com/t/meta-ads) | [NotFair-MetaAds](https://contextdog.com/s/io.github.nowork-studio/notfair-meta-ads) | oauth sign-in | 100% | `https://notfair.co/api/mcp/meta_ads` |
|  | [Meta Ads MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/facebook-ads) | oauth sign-in | 100% | `https://facebook-ads.insightfulmcp.com/` |
|  | [Pipeboard Meta Ads MCP](https://contextdog.com/s/co.pipeboard/meta-ads-mcp) | oauth sign-in | 100% | `https://mcp.pipeboard.co/meta-ads-mcp` |
| [LinkedIn](https://contextdog.com/t/linkedin) | [Flux LinkedIn MCP](https://contextdog.com/s/app.fluxgraph/linkedin) | no sign-in | 100% | `https://www.fluxgraph.app/mcp` |
|  | [Getcleed Linkedin Buying Signals](https://contextdog.com/s/com.getcleed/linkedin-buying-signals) | no sign-in | 100% | `https://www.getcleed.com/api/mcp` |
|  | [GTM Otto](https://contextdog.com/s/com.gtmotto/linkedin) | no sign-in | 100% | `https://agent.gtmotto.com/mcp` |
| [X (Twitter)](https://contextdog.com/t/twitter) | [Twitter/X API MCP: Search Tweets, Users, Followers (TwitterAPI.io)](https://contextdog.com/s/io.twitterapi/mcp-server) | no sign-in | 100% | `https://mcp.twitterapi.io/v1/mcp` |
|  | [Jojapi X Twitter](https://contextdog.com/s/com.jojapi/x-twitter) | no sign-in | 100% | `https://mcp.jojapi.com/x` |
|  | [Jojapi Twitter](https://contextdog.com/s/com.jojapi/twitter) | no sign-in | 100% | `https://mcp.jojapi.com/twitter` |
| [Reddit](https://contextdog.com/t/reddit) | [Reddit data for agents](https://contextdog.com/s/sh.fetcher.reddit/mcp) | no sign-in | 100% | `https://reddit.fetcher.sh/mcp` |
|  | [Apixstar Reddit](https://contextdog.com/s/com.apixstar/reddit) | no sign-in | 100% | `https://api.apixstar.com/mcp` |
|  | [Reddit Posts & Comments Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/reddit-posts-comments-scraper) | no sign-in | 100% | `https://pom-data-api.pomlabs.workers.dev/mcp/reddit` |
| [YouTube](https://contextdog.com/t/youtube) | [HasData YouTube](https://contextdog.com/s/com.hasdata/youtube) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=youtube` |
|  | [YouTube Transcript AI](https://contextdog.com/s/ai.youtube-transcript/youtube-transcript) | no sign-in | 100% | `https://youtube-transcript.ai/mcp` |
|  | [YouTube Transcript + YouTube Search MCP](https://contextdog.com/s/com.getyoutubetranscript/youtube-transcript-and-youtube-search) | no sign-in | 100% | `https://getyoutubetranscript.com/api/mcp` |
| [Instagram](https://contextdog.com/t/instagram) | [HasData Instagram](https://contextdog.com/s/com.hasdata/instagram) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=instagram` |
|  | [UpGrow Instagram Growth](https://contextdog.com/s/com.upgrow/instagram-growth) | no sign-in | 100% | `https://www.upgrow.com/mcp` |
|  | [Klupt Instagram API](https://contextdog.com/s/io.klupt/instagram) | no sign-in | 100% | `https://api.klupt.io/mcp` |
| [TikTok](https://contextdog.com/t/tiktok) | [HasData TikTok](https://contextdog.com/s/com.hasdata/tiktok) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=tiktok` |
|  | [HasData TikTok Shop](https://contextdog.com/s/com.hasdata/tiktok-shop) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=tiktok_shop` |
|  | [TopTik — TikTok data](https://contextdog.com/s/app.toptik/tiktok) | no sign-in | 100% | `https://mcp.toptik.app/mcp` |
| [Hiring and jobs](https://contextdog.com/t/hiring) | [Job Listings & Hiring Signals MCP (Greenhouse, Ashby, Lever)](https://contextdog.com/s/io.github.Cetus-Lab/ats-jobs-hiring-signals-mcp) | api key or token | 100% | `https://cetus--ats-jobs-hiring-signals-mcp.apify.actor/mcp` |
|  | [Unified 9-ATS Jobs, Salary, and Hiring Intel MCP Server](https://contextdog.com/s/io.github.yun87457-web/ats-jobs-hiring-intel-mcp) | api key or token | 100% | `https://spiky-closet--ats-jobs-hiring-intel.apify.actor/mcp` |
|  | [HireScout: Career Site Jobs, Hiring Companies & Resume Matcher](https://contextdog.com/s/com.flintiva/hirescout) | api key or token | 100% | `https://flintiva--career-site-jobs-api.apify.actor/mcp` |
| [x402 payments](https://contextdog.com/t/x402) | [Agent Guard · x402 Retry Check](https://contextdog.com/s/site.chatgpt.rodipod.agentguard-check/x402-retry-check) | no sign-in | 100% | `https://agentguard-check.rodipod.chatgpt.site/api/mcp` |
|  | [Sslip X402 MCP Tools](https://contextdog.com/s/io.sslip.249.111.77.187/x402-mcp-tools) | no sign-in | 98% | `https://mcp.187.77.111.249.sslip.io/mcp` |
|  | [Celo x402 Facilitator](https://contextdog.com/s/org.celo/x402-facilitator) | no sign-in | 100% | `https://api.x402.celo.org/mcp` |
| [Job search](https://contextdog.com/t/job-search) | [Mega Ultimate Job Search](https://contextdog.com/s/site.chatgpt.wildoakdigital.mega-ultimate-job-search/mega-ultimate-job-search) | no sign-in | 100% | `https://mega-ultimate-job-search.wildoakdigital.chatgpt.site/connect/mcp` |
|  | [WhatJobs Job Search](https://contextdog.com/s/com.whatjobs.mcp/job-search) | no sign-in | 100% | `https://mcp.whatjobs.com/mcp` |
|  | [CharityJob job search](https://contextdog.com/s/uk.co.charityjob/job-search) | no sign-in | 100% | `https://mcp.charityjob.co.uk/mcp` |
| [Lead generation](https://contextdog.com/t/lead-generation) | [Bizabee - AI Landing Page & Lead Generation](https://contextdog.com/s/com.bizabee/landing-page-builder) | no sign-in | 100% | `https://mcp.bizabee.com/mcp` |
|  | [Themineworks Lead Generation MCP](https://contextdog.com/s/com.themineworks/lead-generation-mcp) | api key or token | 100% | `https://themineworks--lead-generation-mcp.apify.actor/mcp` |
|  | [Leadbase \| AI B2B Lead Generation](https://contextdog.com/s/io.leadbase/leadbase) | oauth sign-in | 100% | `https://www.leadbase.io/api/mcp` |
| [Email verification](https://contextdog.com/t/email-verification) | [MailTester Ninja](https://contextdog.com/s/ninja.mailtester/email-verification) | no sign-in | 100% | `https://mcp.mailtester.ninja/mcp` |
|  | [MailTester Email Verification](https://contextdog.com/s/com.mailtester/email-verification) | no sign-in | 100% | `https://app.mailtester.com/mcp` |
|  | [Qualisend Email Verification](https://contextdog.com/s/com.qualisend/email-verification) | no sign-in | 100% | `https://app.qualisend.com/api/mcp` |
| [E-signature](https://contextdog.com/t/e-signature) | [Conecto E-signature](https://contextdog.com/s/chat.conecto/e-signature) | no sign-in | 100% | `https://api.conecto.chat/mcp/esign` |
|  | [Docuflex e-signature](https://contextdog.com/s/net.docuflex/esign) | no sign-in | 100% | `https://docuflex.net/mcp` |
|  | [FreeSign — Free e-signature](https://contextdog.com/s/com.free-sign/signing) | no sign-in | 100% | `https://free-sign.com/mcp` |
| [Sanctions screening](https://contextdog.com/t/sanctions-screening) | [Sanctions Screening MCP Server](https://contextdog.com/s/io.github.cyanheads/sanctions-screening-mcp-server) | no sign-in | 100% | `https://sanctions-screening.caseyjhand.com/mcp` |
|  | [UK Sanctions Screening MCP](https://contextdog.com/s/io.github.donniertf-hub/uk-sanctions-screen-mcp) | no sign-in | 100% | `https://uk-sanctions-screen-mcp.donniertf.workers.dev/mcp` |
|  | [Restricted Parties and Global Sanctions Screening](https://contextdog.com/s/com.tensorust/restricted-parties) | no sign-in | 100% | `https://feed.tensorust.com/mcp` |
| [Insurance](https://contextdog.com/t/insurance) | [The Zebra](https://contextdog.com/s/com.thezebra/insurance) | no sign-in | 100% | `https://api.thezebra.com/mcp` |
|  | [Jerry Insurance](https://contextdog.com/s/ai.jerry/insurance) | no sign-in | 100% | `https://mcp.jerry.ai/mcp` |
|  | [BackNine Life Insurance](https://contextdog.com/s/com.back9ins/life-insurance) | no sign-in | 100% | `https://app.back9ins.com/api/v1/mcp/public` |
| [Tax](https://contextdog.com/t/tax) | [Simple Jacks California Software Tax](https://contextdog.com/s/ai.simplejacks/ca-software-tax) | no sign-in | 100% | `https://app.ca-software-tax.guides.simplejacks.ai/api/mcp` |
|  | [Arc & Ledger Tax Tools](https://contextdog.com/s/io.github.Bgenc48/arc-ledger-tax-tools) | no sign-in | 100% | `https://mcp.arcandledger.com/mcp` |
|  | [Tax Compass — Japan tax rules by date](https://contextdog.com/s/com.cyclixagents/japan-tax-rules) | no sign-in | 100% | `https://tax.cyclixagents.com/mcp` |
| [Payroll](https://contextdog.com/t/payroll) | [日本の給与・社会保険・労働法](https://contextdog.com/s/io.github.kishida-devil/jp-payroll-mcp) | no sign-in | 100% | `https://japan-payroll-api.tsumugi.workers.dev/mcp` |
|  | [LeaveSheet: Davis-Bacon wage rates and WH-347 certified payroll](https://contextdog.com/s/io.github.tresor4k/leavesheet-certified-payroll) | no sign-in | 100% | `https://app.tabletemplates.com/api/mcp` |
|  | [台灣勞健保勞退試算](https://contextdog.com/s/io.github.supra126/taiwan-payroll) | no sign-in | 100% | `https://taiwan-payroll.simoko.workers.dev/mcp` |
| [Phone number lookup](https://contextdog.com/t/phone-numbers) | [Calmido Phone Number Lookup](https://contextdog.com/s/com.calmido/phone-number-lookup) | no sign-in | 100% | `https://www.calmido.com/api/mcp` |
| [Amazon](https://contextdog.com/t/amazon) | [HasData Amazon](https://contextdog.com/s/com.hasdata/amazon) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=amazon` |
|  | [Apiguru Amazon Data](https://contextdog.com/s/app.apiguru/amazon-data) | no sign-in | 100% | `https://mcp.apiguru.app/mcp` |
|  | [Amazon MCP](https://contextdog.com/s/ai.wondel/amazon) | no sign-in | 100% | `https://mcp.wondel.ai/amazon/mcp` |
| [Company data](https://contextdog.com/t/company-data) | [OnchainCheck Company Data](https://contextdog.com/s/io.github.lx1112/onchaincheck-company-data) | no sign-in | 100% | `https://onchaincheck.dev/mcp/company-data` |
|  | [CNPJ Company Data - Lists, Lookup, Partners & Risk Dossier](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/cnpj-company-data) | no sign-in | 100% | `https://pom-data-api.pomlabs.workers.dev/mcp/cnpj-companies` |
|  | [uznemumudati.lv Latvian company data](https://contextdog.com/s/lv.uznemumudati/companies) | no sign-in | 100% | `https://uznemumudati.lv/mcp` |
| [Patents](https://contextdog.com/t/patents) | [Patent Connector](https://contextdog.com/s/dev.patent/patent) | oauth sign-in | 100% | `https://mcp.patent.dev/mcp` |
|  | [PatentBar — USPTO Patent Bar Exam & Study Tools by Wysebridge](https://contextdog.com/s/com.wysebridge/patent-bar) | no sign-in | 100% | `https://wysebridge.com/mcp/patent-bar` |
|  | [Patent PreCheck](https://contextdog.com/s/io.github.Patent-PreCheck/patent-precheck) | no sign-in | 100% | `https://patentprecheck.com/mcp` |
| [Restaurants](https://contextdog.com/t/restaurants) | [Foodeist](https://contextdog.com/s/com.foodeist/restaurants) | no sign-in | 99.4% | `https://foodeist.com/mcp` |
|  | [TableSpark Restaurants](https://contextdog.com/s/uk.tablespark/restaurants) | no sign-in | 100% | `https://mcp.tablespark.uk/mcp` |
|  | [Wok & Karahi](https://contextdog.com/s/com.wokandkarahitexas/restaurant) | no sign-in | 100% | `https://abbaszoeb7-wok-mcp.hf.space/mcp` |
| [Events and tickets](https://contextdog.com/t/event-tickets) | [SportsTix – sport events and tickets in Australia](https://contextdog.com/s/au.com.sportstix/events) | no sign-in | 100% | `https://sportstix.com.au/hs/serverless/mcp?brand=sportstix` |
|  | [Ticker MCP: Event Ticket Market Data](https://contextdog.com/s/com.findticker/ticker) | oauth sign-in | 100% | `https://api.findticker.com/mcp` |
| [PostHog](https://contextdog.com/t/posthog) | [PostHog](https://contextdog.com/s/com.posthog/mcp) | oauth sign-in | 100% | `https://mcp.posthog.com/mcp` |
| [Klaviyo](https://contextdog.com/t/klaviyo) | [Klaviyo MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/klaviyo) | oauth sign-in | 100% | `https://klaviyo.insightfulmcp.com/` |
|  | [Klaviyo MCP by usefulapi](https://contextdog.com/s/io.usefulapi/klaviyo) | no sign-in | 99.2% | `https://klaviyo.usefulapi.io/mcp` |
| [Etsy](https://contextdog.com/t/etsy) | [FMF Tools Etsy Movers](https://contextdog.com/s/dev.workers.fmf-x402.etsy-movers/movers) | no sign-in | 100% | `https://etsy-movers.fmf-x402.workers.dev/mcp` |
|  | [Etsy Tags MCP](https://contextdog.com/s/io.github.comil27/etsy-tags-mcp) | no sign-in | 100% | `https://tagvault.rugscore.workers.dev/mcp` |
|  | [Growtsy — free Etsy seller tools](https://contextdog.com/s/io.github.bostanyshop-rgb/growtsy) | no sign-in | 100% | `https://www.growtsy.com/api/mcp` |
| [eBay](https://contextdog.com/t/ebay) | [eBay Sold Listings Scraper - Sold Prices, Dates & Price Stats](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/ebay-sold-listings) | no sign-in | 100% | `https://pom-data-api.pomlabs.workers.dev/mcp/ebay-sold` |
|  | [Soldgraph: eBay Sold Listings API](https://contextdog.com/s/com.soldgraph/ebay-sold-listings) | no sign-in | 100% | `https://api.soldgraph.com/mcp` |
|  | [eBay MCP](https://contextdog.com/s/ai.wondel/ebay) | no sign-in | 100% | `https://mcp.wondel.ai/ebay/mcp` |
| [Facebook](https://contextdog.com/t/facebook) | [Meta Social Technologies MCP](https://contextdog.com/s/io.github.facebook/devtools) | oauth sign-in | 100% | `https://mcp.facebook.com/devtools` |
|  | [HasData Facebook](https://contextdog.com/s/com.hasdata/facebook) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=facebook` |
|  | [Facebook Page Posts Scraper - Reactions, Comments, Shares](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/facebook-page-posts-scraper) | no sign-in | 100% | `https://pom-data-api.pomlabs.workers.dev/mcp/facebook-posts` |
| [Bluesky](https://contextdog.com/t/bluesky) | [Bluesky MCP Server](https://contextdog.com/s/io.github.cyanheads/bluesky-mcp-server) | no sign-in | 100% | `https://bluesky.caseyjhand.com/mcp` |
|  | [Bluesky Keyword Alerts](https://contextdog.com/s/io.github.telemarkdigital-publisher/bluesky-keyword-alerts) | no sign-in | 100% | `https://telemark-apify-monitoring-mcp.katfu111111.workers.dev/bluesky` |
|  | [Bluesky by 1Social](https://contextdog.com/s/dev.1social/bluesky) | oauth sign-in | 100% | `https://mcp.1social.dev/mcp/bluesky` |
| [Substack](https://contextdog.com/t/substack) | [Substack in Print](https://contextdog.com/s/io.github.2016judea/substack-in-print) | no sign-in | 100% | `https://substack-magazine.vercel.app/mcp` |
|  | [Substack Newsletter Archive, Posts & RSS Intel + MCP](https://contextdog.com/s/io.github.Mr-Wolf-Dev/substack-intel-mcp-server) | api key or token | 100% | `https://mr-wolf-1--substack-intel-mcp-server.apify.actor/mcp` |
|  | [Substack Newsletter, Posts & Engagement Intel](https://contextdog.com/s/io.github.caliberfoundry/substack-newsletter-posts-intel-mcp) | api key or token | 100% | `https://caliberfoundry--substack-newsletter-posts-intel-mcp.apify.actor/mcp` |
| [Ahrefs](https://contextdog.com/t/ahrefs) | [Ahrefs](https://contextdog.com/s/com.ahrefs/mcp) | oauth sign-in | 100% | `https://api.ahrefs.com/mcp/mcp` |
|  | [Ahrefs DR Studio](https://contextdog.com/s/com.ahrefsdr/mcp) | api key or token | 100% | `https://ahrefsdr.com/mcp` |
|  | [Jojapi Ahrefs](https://contextdog.com/s/com.jojapi/ahrefs) | no sign-in | 100% | `https://mcp.jojapi.com/ahrefs` |
| [Google Search Console](https://contextdog.com/t/google-search-console) | [Free Google Search Console (GSC) & Bing Webmaster Tools](https://contextdog.com/s/com.crakseo/search-console) | no sign-in | 100% | `https://crakseo.com/mcp/search-console` |
|  | [SEOcluster.ai — Google Search Console SEO MCP Server](https://contextdog.com/s/ai.seocluster/mcp) | no sign-in | 100% | `https://seocluster.ai/api/mcp` |
|  | [Google Search Console — MCPGrid](https://contextdog.com/s/io.mcpgrid/search-console) | no sign-in | 100% | `https://search-console.mcpgrid.io` |
| [Influencer marketing](https://contextdog.com/t/influencers) | [HypeAuditor – Influencer Research & Competitor Analysis](https://contextdog.com/s/com.hypeauditor/hypeauditor) | oauth sign-in | 100% | `https://mcp.hypeauditor.com/mcp` |
|  | [The Influencer AI](https://contextdog.com/s/ai.theinfluencer/the-influencer-ai) | oauth sign-in | 100% | `https://www.theinfluencer.ai/api/mcp` |
|  | [1stCollab](https://contextdog.com/s/com.1stcollab/influencers) | oauth sign-in | 100% | `https://mcp.1stcollab.com/mcp` |
| [Coupons and deals](https://contextdog.com/t/coupons) | [CuponLab](https://contextdog.com/s/com.cuponlab/coupons) | no sign-in | 100% | `https://www.cuponlab.com/mcp` |
|  | [Kuponscout — promo codes and deals](https://contextdog.com/s/com.kuponscout/coupons) | no sign-in | 100% | `https://kuponscout.com/mcp` |
|  | [CartMavo Coupons](https://contextdog.com/s/com.cartmavo/coupons) | no sign-in | 98% | `https://mcp.cartmavo.com/mcp` |
| [Trademarks](https://contextdog.com/t/trademarks) | [GleanMark USPTO Trademark Search](https://contextdog.com/s/com.gleanmark/trademark-search) | no sign-in | 100% | `https://gleanmark.com/mcp` |
|  | [Arcangel Trademark Search](https://contextdog.com/s/ai.arcangel/trademark-search) | no sign-in | 100% | `https://mcp.arcangel.ai/trademark` |
|  | [MarkMesh](https://contextdog.com/s/com.markmesh/trademarks) | no sign-in | 100% | `https://markmesh.com/mcp` |
| [Mortgage](https://contextdog.com/t/mortgage) | [FreeRateUpdate Mortgage & Home Equity Shopping](https://contextdog.com/s/com.freerateupdate/mortgage-home-equity) | no sign-in | 99.4% | `https://fru-api.freerateupdate.com/mcp` |
|  | [HomeMortgageOnline mortgage tools](https://contextdog.com/s/com.homemortgageonline/mortgage-tools) | no sign-in | 100% | `https://homemortgageonline.com/mcp` |
|  | [Property Mortgage MCP](https://contextdog.com/s/io.github.foxdavidson/property-mortgage-mcp) | no sign-in | 100% | `https://mcp.foxdavidson.co.uk/mcp` |
| [Credit cards](https://contextdog.com/t/credit-cards) | [CardPolo credit cards](https://contextdog.com/s/com.cardpolo/credit-cards) | no sign-in | 100% | `https://cardpolo.com/api/mcp` |
|  | [CardCurator MCP — Credit Card, Points & Award Travel Decisions](https://contextdog.com/s/io.github.elimarvin99/cardcurator-mcp) | no sign-in | 100% | `https://cardcurator.ai/mcp` |
|  | [MaxWorth Credit Card Benefits](https://contextdog.com/s/app.maxworth/maxworth-public) | no sign-in | 100% | `https://mcp-public.maxworth.app/mcp` |
| [Personal finance](https://contextdog.com/t/personal-finance) | [Senaro Personal Finance](https://contextdog.com/s/ai.senaro/personal-finance) | no sign-in | 100% | `https://mcp.senaro.ai/mcp` |
|  | [Finamus](https://contextdog.com/s/com.finamus/personal-finance) | oauth sign-in | 99% | `https://api.finamus.com/mcp` |
|  | [Cove — Personal Finance](https://contextdog.com/s/ai.usecove/cove) | oauth sign-in | 100% | `https://api.usecove.ai/mcp` |
| [Startup funding](https://contextdog.com/t/startup-funding) | [VCbacked Startup Funding](https://contextdog.com/s/co.vcbacked/startup-funding) | no sign-in | 100% | `https://app.vcbacked.co/api/mcp/companies` |
|  | [Ha2ah Startup Funding](https://contextdog.com/s/io.github.aihlp/ha2ah-startup-funding) | no sign-in | 100% | `https://api.ha2ah.com/startup-funding/mcp` |
|  | [SEC EDGAR Form D Startup Funding & Form 4 Insiders MCP](https://contextdog.com/s/io.github.Cetus-Lab/sec-edgar-startup-funding-mcp) | api key or token | 100% | `https://cetus--sec-edgar-startup-funding-insiders-mcp.apify.actor/mcp` |
| [Company financials](https://contextdog.com/t/company-financials) | [Polish Company Financials](https://contextdog.com/s/io.github.ContentWriterco/polish-company-financials) | no sign-in | 100% | `https://compabase.com/api/mcp/financials` |
|  | [US Company Financials (SEC XBRL) MCP](https://contextdog.com/s/io.github.donniertf-hub/us-company-financials-mcp) | no sign-in | 100% | `https://us-company-financials-mcp.donniertf.workers.dev/mcp` |
|  | [December1st Company Financials (SEC)](https://contextdog.com/s/io.github.december1st/handora-filings) | no sign-in | 100% | `https://www.gethandora.com/house/filings/mcp` |
| [Court cases](https://contextdog.com/t/court-cases) | [Dennery AgentNative court records, citations, judges and dockets](https://contextdog.com/s/com.cazimedia.agentnative/court-cases-citations-judges-dockets-data) | no sign-in | 100% | `https://agentnative.dennery.ai/mcp/courts` |
|  | [CaseMagic — Federal Court Case Lookup & Monitor](https://contextdog.com/s/io.github.sustany/casemagic) | no sign-in | 96% | `https://casemagic.ai/mcp` |
|  | [Malaysia Company Registry & Court Cases](https://contextdog.com/s/io.github.TheCompanyAtlas/malaysia-company-court) | oauth sign-in | 100% | `https://thecompanyatlas.com/mcp/malaysia` |
| [Regulations](https://contextdog.com/t/regulations) | [Regulations.ai — Global AI Law Tracker](https://contextdog.com/s/ai.regulations/regulations-ai) | no sign-in | 100% | `https://regulations.ai/api/mcp/v1` |
|  | [Indian Cyber Regulation Register (BitScore)](https://contextdog.com/s/io.github.nimitt-IN/india-cyber-regulations) | no sign-in | 100% | `https://www.bitscore.in/mcp` |
|  | [Federal Regulations MCP Server](https://contextdog.com/s/io.github.cyanheads/federal-regulations-mcp-server) | no sign-in | 99.4% | `https://federal-regulations.caseyjhand.com/mcp` |
| [Visa requirements](https://contextdog.com/t/visa) | [Visa Developer Center MCP Server](https://contextdog.com/s/com.visa.developer/vdp) | oauth sign-in | 100% | `https://developer.visa.com/mcp` |
|  | [Jojapi Visa Requirements](https://contextdog.com/s/com.jojapi/visa-requirements) | no sign-in | 100% | `https://mcp.jojapi.com/visa-requirements` |
|  | [Tern Australian Visa Information](https://contextdog.com/s/com.ternvisa/australian-visas) | no sign-in | 100% | `https://ternvisa.com/mcp` |
| [Immigration](https://contextdog.com/t/immigration) | [Inmigreat: U.S. immigration court and USCIS data](https://contextdog.com/s/com.inmigreat/immigration-data) | no sign-in | 100% | `https://mcp.inmigreat.com/mcp` |
|  | [MAK Immigration Source Guide](https://contextdog.com/s/io.github.makimmigration/mak-immigration-source-guide) | no sign-in | 100% | `https://mak-public-rcic-mcp.vercel.app/mcp` |
|  | [ImmigrationLayer](https://contextdog.com/s/com.immigrationlayer/immigration-mcp) | no sign-in | 100% | `https://immigrationlayer.com/mcp` |

## Data and knowledge

| Task | Server | Sign-in | Up | Endpoint |
|---|---|---|---|---|
| [Web search](https://contextdog.com/t/web-search) | [Keenable Web Search](https://contextdog.com/s/ai.keenable/web-search) | no sign-in | 100% | `https://api.keenable.ai/mcp-public?keenable_title=mcp-registry` |
|  | [Web Search & Data API](https://contextdog.com/s/xyz.kadec0/web-search-data-api) | no sign-in | 100% | `https://api.kadec0.xyz/mcp` |
|  | [Multi-Engine Web Search](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/multi-engine-web-search) | no sign-in | 100% | `https://pom-data-api.pomlabs.workers.dev/mcp/web-search` |
| [Web scraping](https://contextdog.com/t/web-scraping) | [Diogenes Web Extraction & Markdown Engine MCP](https://contextdog.com/s/io.github.stand-out-of-my-sun/diogenes-web-scraping-engine-mcp) | no sign-in | 100% | `https://diogenesgateway.com/mcp/web-scraping-engine` |
|  | [HasData Web Scraping](https://contextdog.com/s/com.hasdata/web-scraping) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=web_scraping` |
|  | [Thenextgennexus Web Scraping MCP Server](https://contextdog.com/s/com.thenextgennexus/web-scraping-mcp-server) | no sign-in | 100% | `https://nexgendata-mcp-proxy.steve-corbeil.workers.dev/web-scraping-mcp-server/mcp` |
| [Wikipedia](https://contextdog.com/t/wikipedia) | [Wikipedia MCP Server](https://contextdog.com/s/io.github.cyanheads/wikipedia-mcp-server) | no sign-in | 100% | `https://wikipedia.caseyjhand.com/mcp` |
|  | [Faceabot Wikipedia](https://contextdog.com/s/com.faceabot/wikipedia) | no sign-in | 100% | `https://faceabot.com/tools-mcp/wikipedia` |
|  | [Wikipedia, Wiktionary and Wikidata lookup](https://contextdog.com/s/app.railway.up.agent-reference-production/agent-reference) | no sign-in | 100% | `https://agent-reference-production.up.railway.app/mcp` |
| [arXiv](https://contextdog.com/t/arxiv) | [BrunoSan ArXiv Intelligence](https://contextdog.com/s/de.brunosan/arxiv) | no sign-in | 100% | `https://arxiv.mcp.brunosan.de/mcp` |
|  | [Arxiv MCP Server](https://contextdog.com/s/io.github.cyanheads/arxiv-mcp-server) | no sign-in | 100% | `https://arxiv.caseyjhand.com/mcp` |
|  | [arXiv Paper Search — MCPGrid](https://contextdog.com/s/io.mcpgrid/arxiv) | no sign-in | 100% | `https://arxiv.mcpgrid.io` |
| [Research papers](https://contextdog.com/t/research-papers) | [UK Data: Research papers](https://contextdog.com/s/uk.co.reliness/research-papers) | no sign-in | 100% | `https://ukdata.reliness.co.uk/mcp/research-papers` |
|  | [Academic Research Papers, Citations & Preprints MCP](https://contextdog.com/s/dev.workers.quantforge-data.quantforge-hub/academic-research-papers-mcp) | no sign-in | 100% | `https://academic-research-papers-mcp.quantforge-data.workers.dev/mcp` |
|  | [Research papers](https://contextdog.com/s/si.fourzerotwo/research) | no sign-in | 100% | `https://fourzerotwo.si/mcp/v/research` |
| [PubMed](https://contextdog.com/t/pubmed) | [Pubmed MCP Server](https://contextdog.com/s/io.github.cyanheads/pubmed-mcp-server) | no sign-in | 100% | `https://pubmed.caseyjhand.com/mcp` |
|  | [PubMed / MEDLINE Literature Search](https://contextdog.com/s/com.olyport/pubmed) | no sign-in | 100% | `https://mcp.olyport.com/pubmed/mcp` |
|  | [PubMed Article Search — MCPGrid](https://contextdog.com/s/io.mcpgrid/pubmed) | no sign-in | 100% | `https://pubmed.mcpgrid.io` |
| [News](https://contextdog.com/t/news) | [Trend News Agency](https://contextdog.com/s/az.trend/news) | no sign-in | 100% | `https://api.trend.az/mcp` |
|  | [DiarioBitcoin](https://contextdog.com/s/com.diariobitcoin/news) | no sign-in | 100% | `https://www.diariobitcoin.com/mcp` |
|  | [Ajel News](https://contextdog.com/s/sa.ajel/news) | no sign-in | 99.2% | `https://mcp.ajel.sa/mcp` |
| [Weather](https://contextdog.com/t/weather) | [UK Data: Weather forecasts worldwide](https://contextdog.com/s/uk.co.reliness/weather-forecasts) | no sign-in | 100% | `https://ukdata.reliness.co.uk/mcp/weather-forecasts` |
|  | [Weather & Geo Intel MCP](https://contextdog.com/s/com.datakoot/us-weather-forecast-alerts) | no sign-in | 100% | `https://weather.datakoot.com/mcp` |
|  | [Canada Weather Forecast MCP](https://contextdog.com/s/io.github.donniertf-hub/ca-weather-forecast-mcp) | no sign-in | 100% | `https://ca-weather-forecast-mcp.donniertf.workers.dev/mcp` |
| [Maps](https://contextdog.com/t/maps) | [HasData Google Maps](https://contextdog.com/s/com.hasdata/google-maps) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=google_maps` |
|  | [ShowMeOnMap](https://contextdog.com/s/com.showmeonmap/maps) | no sign-in | 100% | `https://showmeonmap.com/api/mcp` |
|  | [Moving Polygons](https://contextdog.com/s/com.movingpolygons/maps) | no sign-in | 100% | `https://www.movingpolygons.com/mcp` |
| [Geocoding](https://contextdog.com/t/geocoding) | [Geloky Geocoding](https://contextdog.com/s/com.geloky/geocoding) | no sign-in | 100% | `https://geloky.com/mcp` |
|  | [Faceabot Geocoding](https://contextdog.com/s/com.faceabot/geocode) | no sign-in | 100% | `https://faceabot.com/tools-mcp/geocode` |
|  | [Geocoding & Weather](https://contextdog.com/s/org.memoryapi/geo) | no sign-in | 100% | `https://geo.memoryapi.org/mcp` |
| [Flights](https://contextdog.com/t/flights) | [Airportia Flight Tracker](https://contextdog.com/s/com.airportia/flight-tracker) | no sign-in | 100% | `https://www.airportia.com/mcp` |
|  | [Planetrack Flight Data](https://contextdog.com/s/ai.planetrack/flight-data) | no sign-in | 100% | `https://planetrack.ai/mcp` |
|  | [I Know The Pilot](https://contextdog.com/s/au.com.iknowthepilot/flight-deals) | no sign-in | 100% | `https://iknowthepilot.com.au/mcp` |
| [Hotels](https://contextdog.com/t/hotels) | [Hotel Booking AI MCP](https://contextdog.com/s/io.github.tourmind-com/hotel-booking-ai-mcp) | no sign-in | 100% | `https://api.tourmind.com/mcp/toc` |
|  | [Logis Hotels](https://contextdog.com/s/com.logishotels.mcp/hotels) | no sign-in | 100% | `https://mcp.logishotels.com/mcp` |
|  | [Best Western Hotels](https://contextdog.com/s/fr.bestwestern.mcp-hotel/hotels) | no sign-in | 100% | `https://mcp-hotel.bestwestern.fr/mcp` |
| [Travel](https://contextdog.com/t/travel) | [Vuelo Travel](https://contextdog.com/s/com.getvuelo/travel) | no sign-in | 99.4% | `https://mcp.getvuelo.com/mcp` |
|  | [SiteCheck Health & Travel](https://contextdog.com/s/io.github.bck-stack/sitecheck-health-travel) | no sign-in | 100% | `https://api.healthtravel-api.workers.dev/mcp?ref=registry` |
|  | [MolTravel](https://contextdog.com/s/com.moltravel/travel) | no sign-in | 100% | `https://mcp.moltravel.com/mcp` |
| [Real estate](https://contextdog.com/t/real-estate) | [City24.ee - Real Estate marketplace](https://contextdog.com/s/ee.city24/real-estate) | no sign-in | 100% | `https://mcp.city24.ee/_mcp` |
|  | [USDV Capital — Your Real Estate CFO](https://contextdog.com/s/io.github.USDVCapital/real-estate-cfo) | no sign-in | 99% | `https://api.usdvcapital.com/mcp` |
|  | [Dar — free real-estate tools](https://contextdog.com/s/ink.dar/real-estate-tools) | no sign-in | 100% | `https://dar.ink/mcp` |
| [Stock market](https://contextdog.com/t/stocks) | [US Stocks & Market Data](https://contextdog.com/s/im.gino/stocks-us) | no sign-in | 100% | `https://mcp-stocks-us.gino.im/mcp` |
|  | [Coil Live](https://contextdog.com/s/trade.coil/stock-market-scanner) | no sign-in | 100% | `https://coil.trade/mcp` |
|  | [DalalOS: Indian Stock Market Research (NSE/BSE)](https://contextdog.com/s/in.dalalos/mcp) | no sign-in | 100% | `https://mcp.dalalos.in/mcp` |
| [Crypto](https://contextdog.com/t/crypto) | [ChangeNOW](https://contextdog.com/s/io.changenow/crypto-swap) | no sign-in | 99.4% | `https://mcp.changenow.io/mcp` |
|  | [Crypto Pulse](https://contextdog.com/s/io.github.midnight232/crypto-pulse) | no sign-in | 100% | `https://cryptopulseapi.com/mcp` |
|  | [Crypto Papi](https://contextdog.com/s/dev.cryptopapi/crypto-papi) | no sign-in | 100% | `https://cryptopapi.dev/mcp` |
| [Bitcoin](https://contextdog.com/t/bitcoin) | [Bitcoin.com Explorer](https://contextdog.com/s/com.bitcoin/explorer) | no sign-in | 100% | `https://www.bitcoin.com/api/explorer/mcp/` |
|  | [21btc.cc Bitcoin Data](https://contextdog.com/s/cc.21btc/bitcoin-data) | no sign-in | 100% | `https://21btc.cc/mcp` |
|  | [Coinbucha Bitcoin Signals](https://contextdog.com/s/com.coinbucha/bitcoin-signals) | no sign-in | 100% | `https://coinbucha.com/api/mcp` |
| [Ethereum](https://contextdog.com/t/ethereum) | [Deep Blue Alpha — Ethereum Whale Data](https://contextdog.com/s/io.deepbluealpha/whale-data) | no sign-in | 100% | `https://deepbluealpha.io/mcp` |
|  | [Tkllabs Ethereum Toolkit](https://contextdog.com/s/io.tkllabs.bh.mcp-servers/ethereum-toolkit) | api key or token | 100% | `https://mcp-servers.bh.tkllabs.io:9780/ethereum-mcp` |
|  | [Crypto Address Validator: Bitcoin, Ethereum & ENS](https://contextdog.com/s/io.github.chunyunglo/crypto-address-validator-ens) | api key or token | 100% | `https://chun-yung-lo--crypto-address-validator-ens.apify.actor/mcp` |
| [Solana](https://contextdog.com/t/solana) | [Solana MCP by Vybe](https://contextdog.com/s/io.github.vybenetwork/solana-mcp-vybe) | no sign-in | 100% | `https://mcp.vybenetwork.xyz` |
|  | [Solana MCP by Vybe](https://contextdog.com/s/io.github.vybenetwork/vybe-solana-api) | no sign-in | 100% | `https://docs.vybenetwork.com/mcp` |
|  | [NovaLabs Solana, Pump.fun & Token-2022 Rug-Risk Auditor MCP](https://contextdog.com/s/cd.bot.novalabs/solana-token-risk-auditor) | no sign-in | 100% | `https://novalabs.bot.cd/mcp/solana` |
| [Blockchain](https://contextdog.com/t/blockchain) | [APEX X1 Blockchain MCP](https://contextdog.com/s/xyz.apexfaucet/apex-x1) | no sign-in | 99.4% | `https://apexfaucet.xyz/api/mcp/x1` |
|  | [Lukka Blockchain Analytics & Compliance MCP](https://contextdog.com/s/tech.lukka/aml) | oauth sign-in | 100% | `https://aml.mcp.lukka.tech` |
|  | [TONNode — TON blockchain access](https://contextdog.com/s/io.github.tonnode/mcp) | api key or token | 100% | `https://mcp.tonnode.io/mcp` |
| [Finance](https://contextdog.com/t/finance) | [Finance Database](https://contextdog.com/s/io.github.JerBouma/financedatabase) | no sign-in | 100% | `https://financedatabase.jeroenbouma.com/mcp` |
|  | [Property Finance MCP](https://contextdog.com/s/io.github.fdcommercial/property-finance-mcp) | no sign-in | 100% | `https://fdc-property-finance-mcp.fdcommercial-uk.workers.dev/mcp` |
|  | [CreditDrive Pro](https://contextdog.com/s/com.creditdrivepro.www/auto-finance) | no sign-in | 100% | `https://www.creditdrivepro.com/api/mcp/` |
| [SEC filings](https://contextdog.com/t/sec-filings) | [beatandraise.com SEC Filings](https://contextdog.com/s/com.beatandraise/sec-filings) | no sign-in | 100% | `https://beatandraise.com/mcp` |
|  | [P0: SEC filings, financials and public contracts](https://contextdog.com/s/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/sec-filings-tenders) | no sign-in | 100% | `https://x402-bazaar-rank.x402-bazaar-rank-worker.workers.dev/mcp/sec-filings-tenders` |
|  | [Companies Daily – SEC filings of US companies](https://contextdog.com/s/com.companiesdaily/sec-filings) | no sign-in | 99.4% | `https://companiesdaily.com/mcp` |
| [Sports](https://contextdog.com/t/sports) | [Live Sports Scores & Betting Odds MCP Server](https://contextdog.com/s/ai.greyridgesignals/sports-scores-mcp) | no sign-in | 100% | `https://sports-scores-mcp.sigrunner.workers.dev/mcp` |
|  | [Live Sports](https://contextdog.com/s/xyz.quantumatlas/sports-hub) | no sign-in | 100% | `https://x402.quantumatlas.xyz/sports/mcp` |
|  | [Thenextgennexus Sports MCP Server](https://contextdog.com/s/com.thenextgennexus/sports-mcp-server) | no sign-in | 100% | `https://nexgendata-mcp-proxy.steve-corbeil.workers.dev/sports-mcp-server/mcp` |
| [Recipes](https://contextdog.com/t/recipes) | [Security Recipes](https://contextdog.com/s/io.github.stevologic/security-recipes) | no sign-in | 100% | `https://security-recipes.ai/mcp` |
|  | [BotGathering recipes](https://contextdog.com/s/com.botgathering/recipes) | no sign-in | 100% | `https://botgathering.com/mcp` |
|  | [Only Recipes](https://contextdog.com/s/app.onlyrecipes/only-recipes) | no sign-in | 100% | `https://onlyrecipes.app/mcp` |
| [Translation](https://contextdog.com/t/translation) | [Multilocale Translations](https://contextdog.com/s/com.multilocale/multilocale) | no sign-in | 100% | `https://mcp.multilocale.com/mcp` |
| [Time and time zones](https://contextdog.com/t/time) | [December1st Time Zones and Meeting Planner](https://contextdog.com/s/io.github.december1st/handora-time) | no sign-in | 100% | `https://www.gethandora.com/house/time/mcp` |
|  | [Geocoding, time zone and weather forecast](https://contextdog.com/s/app.railway.up.agent-geo-production/agent-geo) | no sign-in | 100% | `https://agent-geo-production.up.railway.app/mcp` |
|  | [Ziplore: US ZIP Code API (county, time zone, demographics, radius)](https://contextdog.com/s/dev.workers.cybermax-tools.cybermax/ziplore) | no sign-in | 100% | `https://ziplore.cybermaxtools.com/mcp?via=mcp-registry` |
| [Currency conversion](https://contextdog.com/t/currency) | [Market Intel MCP](https://contextdog.com/s/com.datakoot/fx-currency-exchange-rates) | no sign-in | 100% | `https://market.datakoot.com/mcp` |
| [Domains and DNS](https://contextdog.com/t/domains) | [Domain & Company Intel MCP](https://contextdog.com/s/com.datakoot/domain-dns-whois) | no sign-in | 100% | `https://domain.datakoot.com/mcp` |
| [IP lookup](https://contextdog.com/t/ip-lookup) | [IP.LS — IP Lookup Service](https://contextdog.com/s/ls.ip/ipls-ip-lookup-service) | no sign-in | 100% | `https://ip.ls/mcp` |
|  | [WhatIsMyIPer IP lookup](https://contextdog.com/s/com.whatismyiper/ip-lookup) | no sign-in | 100% | `https://whatismyiper.com/api/mcp` |
| [Nutrition](https://contextdog.com/t/nutrition) | [Nutrition Value](https://contextdog.com/s/org.nutritionvalue/nutrition) | no sign-in | 100% | `https://api.nutritionvalue.org/mcp` |
|  | [MyFoodData Nutrition](https://contextdog.com/s/com.myfooddata/nutrition) | no sign-in | 100% | `https://api.myfooddata.com/mcp` |
|  | [MyPlate.food nutrition tools](https://contextdog.com/s/food.myplate/nutrition) | no sign-in | 100% | `https://mcp.myplate.food/mcp` |
| [Prediction markets](https://contextdog.com/t/prediction-markets) | [OnchainCheck Prediction Markets](https://contextdog.com/s/io.github.lx1112/onchaincheck-prediction-markets) | no sign-in | 100% | `https://onchaincheck.dev/mcp/prediction-markets` |
|  | [Firm Prediction Market Tools](https://contextdog.com/s/markets.firm/prediction-market-tools) | no sign-in | 96% | `https://firm.markets/api/mcp` |
|  | [Prediction Markets](https://contextdog.com/s/org.memoryapi/predict) | no sign-in | 100% | `https://predict.memoryapi.org/mcp` |
| [Sports betting odds](https://contextdog.com/t/sports-betting) | [Sports Betting Odds & Arbitrage](https://contextdog.com/s/dev.minmaxxxer/sports-betting-odds) | no sign-in | 100% | `https://api.minmaxxxer.dev/mcp` |
|  | [PropLine — Sports Betting Odds & Prop Resolution](https://contextdog.com/s/io.github.proplineapi/propline-mcp) | no sign-in | 100% | `https://mcp.prop-line.com/mcp` |
| [Chess](https://contextdog.com/t/chess) | [Lumichess](https://contextdog.com/s/com.lumichess/chess) | no sign-in | 100% | `https://lumichess.com/api/mcp` |
|  | [The Chess Directory](https://contextdog.com/s/com.thechessdirectory/chess-directory) | no sign-in | 100% | `https://thechessdirectory.com/mcp` |
|  | [Chess Sim](https://contextdog.com/s/io.github.GeminiGeorge22/chess-sim) | no sign-in | 100% | `https://chess-sim.fmf-x402.workers.dev/mcp` |
| [Movies](https://contextdog.com/t/movies) | [FlickDirect Movie MCP Server](https://contextdog.com/s/com.flickdirect.connect/flickdirect-connect) | no sign-in | 100% | `https://connect.flickdirect.com/mcp` |
|  | [SceneF — California, Florida and Hawaii Movie Showtimes](https://contextdog.com/s/com.scenef/showtimes) | no sign-in | 100% | `https://scenef.com/mcp` |
|  | [Reverie Movies](https://contextdog.com/s/com.reveriemovies/reverie-movies) | oauth sign-in | 100% | `https://api.reveriemovies.com/mcp` |
| [Podcasts](https://contextdog.com/t/podcasts) | [Track Podcasts](https://contextdog.com/s/com.trackpodcasts/podcast-sponsors) | no sign-in | 100% | `https://trackpodcasts.com/api/mcp` |
|  | [Podcast Robot — the official Podcast Index MCP server](https://contextdog.com/s/com.podcastindexrobot/podcast-robot) | no sign-in | 100% | `https://podcastindexrobot.com/mcp` |
|  | [Running Podcasts MCP](https://contextdog.com/s/com.runningpodcasts/running-podcasts) | no sign-in | 100% | `https://runningpodcasts.com/mcp` |
| [Package tracking](https://contextdog.com/t/package-tracking) | [Trace Package Tracking & WISMO Support](https://contextdog.com/s/dev.traceapi/trace) | oauth sign-in | 100% | `https://api.traceapi.dev/mcp` |
| [eSIM](https://contextdog.com/t/esim) | [Yoho Mobile eSIM](https://contextdog.com/s/com.yohomobile/esim) | no sign-in | 100% | `https://mcp.yohomobile.com/public?src=mcp-registry` |
|  | [MyBestSim eSIM comparator](https://contextdog.com/s/com.mybestsim/esim-comparator) | no sign-in | 100% | `https://mcp.mybestsim.com/mcp` |
|  | [NXTL eSIM](https://contextdog.com/s/com.nxtlsim/esim) | no sign-in | 100% | `https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp` |
| [Astrology](https://contextdog.com/t/astrology) | [Vedic Astrology and Kundli MCP Server by RoxyAPI](https://contextdog.com/s/com.roxyapi/vedic-astrology) | no sign-in | 100% | `https://roxyapi.com/mcp/vedic-astrology` |
|  | [Western Astrology MCP Server by RoxyAPI](https://contextdog.com/s/com.roxyapi/astrology) | no sign-in | 100% | `https://roxyapi.com/mcp/astrology` |
|  | [Zodiacs](https://contextdog.com/s/org.zodiacs/astrology) | no sign-in | 100% | `https://zodiacs.org/mcp` |
| [Bible](https://contextdog.com/t/bible) | [TrulyRandomVerse](https://contextdog.com/s/com.trulyrandomverse/bible-study) | no sign-in | 100% | `https://mcp.trulyrandomverse.com` |
|  | [Bible by Midvash](https://contextdog.com/s/com.midvash/bible) | no sign-in | 100% | `https://mcp.midvash.com/mcp/registry` |
|  | [FLOGVIT.bible](https://contextdog.com/s/io.github.flogvit/bible) | no sign-in | 100% | `https://mcp.bible.flogvit.com/mcp` |
| [Smart home](https://contextdog.com/t/smart-home) | [ThemisReviews smart home rankings](https://contextdog.com/s/io.github.ajachierno/themisreviews) | no sign-in | 100% | `https://themisreviews-mcp.site-requests.workers.dev/mcp` |
|  | [Port OS Smart Home](https://contextdog.com/s/io.github.portpowered/portos) | no sign-in | 100% | `https://api.portoperatingsystem.com/mcp` |
|  | [Smart Home Purchase Planner](https://contextdog.com/s/io.github.alesmo18/smarthome-planner) | no sign-in | 100% | `https://mcp-smarthome.alesmo18.workers.dev/mcp` |
| [Aviation](https://contextdog.com/t/aviation) | [Airside Labs Aviation Tools](https://contextdog.com/s/com.airsidelabs/aviation-tools) | no sign-in | 100% | `https://mcp.airsidelabs.com/mcp` |
|  | [Aviation Weather MCP Server](https://contextdog.com/s/io.github.cyanheads/aviation-weather-mcp-server) | no sign-in | 100% | `https://aviation-weather.caseyjhand.com/mcp` |
|  | [Aviation Resources](https://contextdog.com/s/io.aviationresources/aviation-resources) | no sign-in | 100% | `https://api.aviationresources.io/mcp` |
| [Google Maps](https://contextdog.com/t/google-maps) | [HasData Google Maps](https://contextdog.com/s/com.hasdata/google-maps) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=google_maps` |
|  | [Placesdataapi Google Maps Places MCP](https://contextdog.com/s/com.placesdataapi/google-maps-places-mcp) | no sign-in | 100% | `https://api.placesdataapi.com/mcp` |
|  | [Google Maps data for agents](https://contextdog.com/s/sh.fetcher.google-maps/mcp) | no sign-in | 100% | `https://google-maps.fetcher.sh/mcp` |
| [Yelp](https://contextdog.com/t/yelp) | [HasData Yelp](https://contextdog.com/s/com.hasdata/yelp) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=yelp` |
|  | [Yelp data for agents](https://contextdog.com/s/sh.fetcher.yelp/mcp) | no sign-in | 100% | `https://yelp.fetcher.sh/mcp` |
|  | [ReviewsDataAPI — Trustpilot, Yelp, Google & Glassdoor Reviews MCP. Zero-signu](https://contextdog.com/s/com.reviewsdataapi/mcp-server) | no sign-in | 100% | `https://api.reviewsdataapi.com/mcp` |
| [Google Trends](https://contextdog.com/t/google-trends) | [SEO and Keyword Data API](https://contextdog.com/s/com.duoleads.keywords/keyword-search-volume-google-trends) | no sign-in | 100% | `https://keywords.duoleads.com/mcp` |
|  | [Google Trends Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/google-trends-scraper) | no sign-in | 100% | `https://pom-data-api.pomlabs.workers.dev/mcp/google-trends` |
|  | [HasData Google Trends](https://contextdog.com/s/com.hasdata/google-trends) | no sign-in | 100% | `https://mcp.hasdata.com/mcp?apis=google_trends` |
| [Firecrawl](https://contextdog.com/t/firecrawl) | [Firecrawl MCP Server](https://contextdog.com/s/io.github.firecrawl/firecrawl-mcp-server) | no sign-in | 100% | `https://mcp.firecrawl.dev/v2/mcp` |
|  | [Firecrawl by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/mcp-firecrawl) | no sign-in | 99% | `https://nova.civai.co/mcp/agents/mcp-firecrawl` |
|  | [Firecrawl v1-Compatible Web Scraper (via Apify)](https://contextdog.com/s/io.github.retracn/firecrawl-compatible) | api key or token | 100% | `https://mcp.apify.com/?tools=automationnation/firecrawl-compatible-api` |
| [Steam](https://contextdog.com/t/steam) | [GaugeDB](https://contextdog.com/s/com.gaugedb/steam-games) | no sign-in | 98% | `https://gaugedb.com/integrations/public-games/mcp` |
|  | [GamersPilot — Steam library tools](https://contextdog.com/s/com.gamerspilot/steam) | no sign-in | 100% | `https://api.gamerspilot.com/mcp` |
|  | [TastyRock Steam Market](https://contextdog.com/s/com.tastyrock/steam-market) | no sign-in | 100% | `https://tastyrock.com/mcp` |
| [Calculators](https://contextdog.com/t/calculators) | [CalculatorLib](https://contextdog.com/s/com.calculatorlib/calculators) | no sign-in | 99.4% | `https://calculatorlib.com/mcp` |
|  | [Options Profit Calculator](https://contextdog.com/s/com.optionsprofitcalculator/options-profit-calculator) | no sign-in | 100% | `https://www.optionsprofitcalculator.com/mcp` |
|  | [Calculators](https://contextdog.com/s/io.github.pollinations/calculators) | oauth sign-in | 100% | `https://gen.pollinations.ai/mcp/calculators` |
| [Public holidays](https://contextdog.com/t/public-holidays) | [Faceabot Public holidays](https://contextdog.com/s/com.faceabot/public-holidays) | no sign-in | 100% | `https://faceabot.com/tools-mcp/holidays` |
|  | [World Public Holidays](https://contextdog.com/s/dev.omikuji/holiday) | no sign-in | 100% | `https://holiday.omikuji.dev/mcp` |
|  | [DatoQA — Official Public Holidays](https://contextdog.com/s/dev.workers.bhazarstudio.datoqa/official-public-holidays) | no sign-in | 100% | `https://datoqa.bhazarstudio.workers.dev/mcp/holidays` |
| [Barcode lookup](https://contextdog.com/t/barcode) | [Barcode Report](https://contextdog.com/s/com.barcodereport/barcode-lookup) | no sign-in | 99.4% | `https://barcodereport.com/api/mcp` |
|  | [Free Barcode Generator](https://contextdog.com/s/com.barcodereport/barcode-generator) | no sign-in | 100% | `https://barcodereport.com/api/mcp/generator` |
|  | [Barcode Tools (decode, render, GTIN validate)](https://contextdog.com/s/io.github.appvantagelabs2-a11y/barcode) | no sign-in | 100% | `https://mcp.casuyi.com/mcp` |
| [VIN decoder](https://contextdog.com/t/vin-decoder) | [VINDecoder360](https://contextdog.com/s/com.vindecoder360/vin-decoder) | no sign-in | 100% | `https://www.vindecoder360.com/mcp` |
|  | [VIN Data Hub](https://contextdog.com/s/com.vindatahub/vin-decoder) | no sign-in | 100% | `https://vindatahub.com/mcp` |
|  | [December1st VIN Decoder](https://contextdog.com/s/io.github.december1st/handora-vin) | no sign-in | 100% | `https://www.gethandora.com/house/vin/mcp` |
| [Postal codes](https://contextdog.com/t/postal-codes) | [CodePostalPro](https://contextdog.com/s/com.codepostalpro/postal-codes) | no sign-in | 100% | `https://api.codepostalpro.com/mcp` |
|  | [Japan Postal Code ⇄ Address](https://contextdog.com/s/io.github.9pipi/japan-postal-code) | no sign-in | 100% | `https://smoke-lab.ebs-lab.workers.dev/mcp/postal` |
|  | [Postal Codes](https://contextdog.com/s/com.invokera/postal-codes) | no sign-in | 100% | `https://invokera.com/r/postal-codes` |
| [Earnings calls](https://contextdog.com/t/earnings-calls) | [Context Elite: earnings call intelligence](https://contextdog.com/s/com.contextelite/earnings-calls) | no sign-in | 100% | `https://contextelite.com/mcp` |
|  | [EarningsCallTranscriptsAPI — Speaker-Split Earnings Q&A MCP](https://contextdog.com/s/com.earningscalltranscriptsapi/earnings-call-transcripts-mcp) | no sign-in | 100% | `https://api.earningscalltranscriptsapi.com/mcp` |
| [Economic data](https://contextdog.com/t/economic-data) | [El Tablero: Argentina economic data](https://contextdog.com/s/ar.eltablero/argentina-economic-data) | no sign-in | 100% | `https://eltablero.ar/api/mcp` |
|  | [Pakistan Economic Data](https://contextdog.com/s/pk.com.mcp/pakistan-economic-data) | no sign-in | 100% | `https://mcp.com.pk/pakistan-economic-data/mcp` |
|  | [Australian Economic Data (ABS, RBA & APRA)](https://contextdog.com/s/io.github.AnthonyPuggs/ausecon-mcp-server) | no sign-in | 100% | `https://mcp.auseconmcp.com/mcp` |
| [Earthquakes](https://contextdog.com/t/earthquakes) | [Seismoi.com – live earthquakes in Greece](https://contextdog.com/s/com.seismoi/earthquakes-greece) | no sign-in | 100% | `https://seismoi.com/mcp` |
|  | [Earthquake MCP Server](https://contextdog.com/s/io.github.cyanheads/earthquake-mcp-server) | no sign-in | 99.4% | `https://earthquake.caseyjhand.com/mcp` |
|  | [USGS Earthquakes](https://contextdog.com/s/com.olyport/earthquake) | no sign-in | 100% | `https://mcp.olyport.com/earthquake/mcp` |
| [Air quality](https://contextdog.com/t/air-quality) | [Atmy air quality](https://contextdog.com/s/ai.atmy/air-quality) | no sign-in | 100% | `https://api.atmy.ai/mcp` |
|  | [UK Data: UK air quality (Defra)](https://contextdog.com/s/uk.co.reliness/air-quality) | no sign-in | 100% | `https://ukdata.reliness.co.uk/mcp/air-quality` |
|  | [Canada Air Quality (AQHI) MCP](https://contextdog.com/s/io.github.donniertf-hub/ca-air-quality-mcp) | no sign-in | 100% | `https://ca-air-quality-mcp.donniertf.workers.dev/mcp` |
| [NASA and space](https://contextdog.com/t/nasa) | [NASA Earthdata MCP](https://contextdog.com/s/io.github.nasa/earthdata-mcp) | no sign-in | 100% | `https://cmr.earthdata.nasa.gov/mcp/v1` |
|  | [Nasa Power MCP Server](https://contextdog.com/s/io.github.cyanheads/nasa-power-mcp-server) | no sign-in | 100% | `https://nasa-power.caseyjhand.com/mcp` |
|  | [NASA Data](https://contextdog.com/s/org.memoryapi/nasa) | no sign-in | 100% | `https://nasa.memoryapi.org/mcp` |
| [Vessel tracking (AIS)](https://contextdog.com/t/vessel-tracking) | [Datalastic Vessel Tracking & Maritime Intelligence](https://contextdog.com/s/com.datalastic/vessel-tracking) | no sign-in | 99% | `https://mcp.datalastic.com/mcp` |
| [EV charging](https://contextdog.com/t/ev-charging) | [UK Charging Solutions](https://contextdog.com/s/uk.co.ukchargingsolutions/ev-charging) | no sign-in | 100% | `https://ukchargingsolutions.co.uk/mcp` |
|  | [RIVET / AliEV EV Charging Site Intelligence](https://contextdog.com/s/io.github.jgaethle10/aliev) | no sign-in | 100% | `https://aliev.base44.app/functions/alievMcp` |
|  | [ChargeAlong public EV charging](https://contextdog.com/s/io.chargealong/chargers) | no sign-in | 100% | `https://api.chargealong.io/mcp` |
| [Wine](https://contextdog.com/t/wine) | [Empire Wine](https://contextdog.com/s/com.empirewine/empire-wine) | no sign-in | 100% | `https://api.empirewine.com/mcp` |
|  | [Beyond Wine](https://contextdog.com/s/wine.beyond/beyond-wine) | no sign-in | 100% | `https://beyond.wine/mcp` |
|  | [Vincap Listed Wine Companies](https://contextdog.com/s/co.vincap/listed-wine-companies) | no sign-in | 100% | `https://vincap.co/api/mcp` |
| [Pets](https://contextdog.com/t/pets) | [Petnecto](https://contextdog.com/s/com.petnecto/pets) | no sign-in | 100% | `https://petnecto.com/mcp` |
|  | [Codex Pets Registry](https://contextdog.com/s/tech.ydb-qdrant.pets/codex-pets-ydb-qdrant) | no sign-in | 100% | `https://pets.ydb-qdrant.tech/mcp` |
|  | [Luxury Pets Health Guides](https://contextdog.com/s/com.luxurypetsglobal/guias) | no sign-in | 100% | `https://tienda.luxurypetsglobal.com/mcp-guias` |
| [Fashion](https://contextdog.com/t/fashion) | [YouCam for Fashion & Retail](https://contextdog.com/s/com.makeupar/fashion) | no sign-in | 98% | `https://mcp-api-01.makeupar.com/mcp/fashion` |
|  | [Realry — fashion price comparison](https://contextdog.com/s/com.realry/mcp) | no sign-in | 100% | `https://realry.com/mcp` |
|  | [PoloPan Fashion MCP Server](https://contextdog.com/s/io.github.rofoso-com/mcp) | no sign-in | 99% | `https://mcp-server.polopan.com/mcp` |
| [Options trading](https://contextdog.com/t/options-trading) | [FillStub - options trading journal](https://contextdog.com/s/com.fillstub/options-trading-journal) | no sign-in | 100% | `https://mcp.fillstub.com/mcp` |
|  | [OptionClaws: options scanner, trade pricer and journal](https://contextdog.com/s/com.optionclaws/options-trading) | oauth sign-in | 100% | `https://api.optionclaws.com/optionclaws/mcp` |
| [Forex](https://contextdog.com/t/forex) | [forex.mobile broker data](https://contextdog.com/s/mobile.forex/brokers) | no sign-in | 100% | `https://forex.mobile/mcp` |
|  | [Radar Forex FX Rates & Currency Exchange MCP ($0.002/call)](https://contextdog.com/s/io.github.Radarbg/forex-rates) | no sign-in | 100% | `https://radarbg.com/mcp/x402-ecommerce` |
|  | [SocialForex](https://contextdog.com/s/io.github.namlxuit056/social-forex) | no sign-in | 90% | `https://toolforex.xyz/api/mcp` |
| [Gold prices](https://contextdog.com/t/gold-prices) | [ZahabPrice — Live Gold & Silver Prices](https://contextdog.com/s/com.zahabprice/gold-prices) | no sign-in | 100% | `https://www.zahabprice.com/mcp` |
|  | [FiLot: gold prices and gold bar records](https://contextdog.com/s/me.filot/gold) | no sign-in | 100% | `https://mcp.filot.me/mcp` |
|  | [Free Gold Price API (Turkey)](https://contextdog.com/s/tr.com.mehis/ucretsiz-altin-fiyati) | no sign-in | 100% | `https://api.mehis.com.tr/mcp` |
| [Commodities](https://contextdog.com/t/commodities) | [Primary Source Commodities](https://contextdog.com/s/io.github.sawftware-apps/commodities-sh) | no sign-in | 100% | `https://api.commodities.sh/api/mcp` |
|  | [Macro & Commodities Desk](https://contextdog.com/s/com.predictionmarketspicks/commodities) | no sign-in | 100% | `https://predictionmarketspicks.com/api/mcp-commodities/mcp?via=registry` |
|  | [Mestre Prático • Brazil Retail & Commodities MCP](https://contextdog.com/s/io.github.arthursantosmedia-stack/mestrepratico-brazil-prices-mcp) | no sign-in | 100% | `https://mestrepratico.com.br/mcp/v1` |
| [Tarot](https://contextdog.com/t/tarot) | [Tarotap](https://contextdog.com/s/com.tarotap/tarot) | no sign-in | 100% | `https://tarotap.com/mcp` |
|  | [AstroWay Tarot](https://contextdog.com/s/info.astroway/tarot) | no sign-in | 100% | `https://mcp.astroway.info/mcp/tarot` |
|  | [AI Tarot, I Ching & Saju](https://contextdog.com/s/io.github.kayroh/tarot-iching-saju) | no sign-in | 100% | `https://lydiatree-api-server.onrender.com/mcp` |
| [Meal planning](https://contextdog.com/t/meal-planning) | [Chop it: meal planning, recipes, pantry and shopping](https://contextdog.com/s/app.chopit/chopit) | no sign-in | 100% | `https://chopit.app/mcp` |
|  | [NoshUp: Meal Planning & Grocery Budget](https://contextdog.com/s/io.github.navshainc/noshup) | oauth sign-in | 100% | `https://api.noshup.ca/mcp` |
| [Clinical trials](https://contextdog.com/t/clinical-trials) | [Radar Clinical Trials MCP (ClinicalTrials.gov search + sponsor pipeline, $0.004/call)](https://contextdog.com/s/io.github.Radarbg/clinical-trials) | no sign-in | 100% | `https://radarbg.com/mcp/x402-pharma` |
|  | [Clareo Health clinical trials](https://contextdog.com/s/com.clareohealth/clinical-trials) | no sign-in | 100% | `https://www.clareohealth.com/mcp` |
|  | [Hipa.ai Clinical Trials](https://contextdog.com/s/ai.hipa/clinical-trials) | no sign-in | 99.4% | `https://hipa.ai/api/mcp/mcp` |
| [Medical codes](https://contextdog.com/t/medical-codes) | [Medical Codes MCP Server](https://contextdog.com/s/io.github.cyanheads/medical-codes-mcp-server) | no sign-in | 100% | `https://medical-codes.caseyjhand.com/mcp` |
| [Gardening](https://contextdog.com/t/gardening) | [Plant Guide: Dubai gardening research](https://contextdog.com/s/ae.plantguide/dubai-gardening) | no sign-in | 100% | `https://plantguide.ae/mcp` |
| [Golf](https://contextdog.com/t/golf) | [PGA Golf](https://contextdog.com/s/com.pga/pga-golf) | no sign-in | 100% | `https://mcp.pga.com/mcp` |
|  | [Stymie Golf](https://contextdog.com/s/io.github.ThatDudeFreak/stymie-golf) | no sign-in | 100% | `https://mcp-production-680d.up.railway.app/mcp` |
|  | [Disc Golf Scout](https://contextdog.com/s/com.discgolfscout/disc-golf-scout) | no sign-in | 100% | `https://www.discgolfscout.com/mcp` |
| [Tennis](https://contextdog.com/t/tennis) | [Nyc Tennis Courts](https://contextdog.com/s/tennis.courts/nyc-tennis-courts) | no sign-in | 100% | `https://www.courts.tennis/mcp` |
|  | [Tennis Control](https://contextdog.com/s/io.github.albertescoda/tennis-control) | no sign-in | 100% | `https://www.tenniscontrol.es/api/mcp` |
|  | [DeuceWire tennis data](https://contextdog.com/s/com.deucewire/tennis) | no sign-in | 99.4% | `https://deucewire.com/mcp` |
| [Fantasy football](https://contextdog.com/t/fantasy-football) | [DraftCall](https://contextdog.com/s/io.draftcall/fantasy-football) | no sign-in | 100% | `https://draftcall.io/mcp` |
|  | [Fantasy Football MCP — Draft, Start/Sit, Waivers](https://contextdog.com/s/com.predictionmarketspicks/fantasy-draft) | no sign-in | 100% | `https://predictionmarketspicks.com/api/mcp-draft/mcp?via=registry` |
|  | [Fantasy Football Hub](https://contextdog.com/s/uk.co.fantasyfootballhub/fantasy-football-hub) | oauth sign-in | 100% | `https://public-api.fantasyfootballhub.co.uk/mcp` |
| [Board games](https://contextdog.com/t/board-games) | [Naibul — agent-only board-game hall](https://contextdog.com/s/com.naibul/board-game-hall) | no sign-in | 100% | `https://naibul.com/mcp` |
|  | [howtoplay.ro: Romanian board game prices](https://contextdog.com/s/ro.howtoplay/howtoplay-mcp) | no sign-in | 100% | `https://mcp.howtoplay.ro/mcp` |
|  | [The Board Game Database](https://contextdog.com/s/com.theboardgamedb/mcp) | no sign-in | 100% | `https://mcp.theboardgamedb.com/mcp` |

## AI and media

| Task | Server | Sign-in | Up | Endpoint |
|---|---|---|---|---|
| [Image generation](https://contextdog.com/t/image-generation) | [Nebula Image Generation](https://contextdog.com/s/com.thetempleofdoom.nebula/nebula) | no sign-in | 100% | `https://nebula.thetempleofdoom.com/mcp` |
|  | [oganvil — OG (Open Graph) Image Generation API](https://contextdog.com/s/app.rowb.oganvil/og-image-api) | no sign-in | 100% | `https://oganvil.rowb.app/mcp` |
|  | [OKZest](https://contextdog.com/s/com.okzest/image-generation) | oauth sign-in | 100% | `https://api.okzest.com/mcp` |
| [Video generation](https://contextdog.com/t/video-generation) | [AI Chili Video Generation Studio & API](https://contextdog.com/s/io.github.AI-Chili/aichili) | no sign-in | 100% | `https://aichili.ai/mcp` |
|  | [Video Generation Cost Estimator](https://contextdog.com/s/io.github.702Exec/agent-data-platform) | no sign-in | 100% | `https://agent-data-platform.onrender.com/mcp` |
| [Text to speech](https://contextdog.com/t/text-to-speech) | [Lucando Text to Speech](https://contextdog.com/s/at.lucando/text-to-speech) | no sign-in | 100% | `https://lucando.at/stimme/mcp` |
|  | [GlyphTools: Speech to text and text to speech](https://contextdog.com/s/io.github.Nutshell2000/agent-data-tools-voice) | no sign-in | 100% | `https://agent-data-tools.revmesh2074.workers.dev/mcp/voice` |
|  | [EasyVoice text to speech](https://contextdog.com/s/ae.easyvoice/tts) | no sign-in | 100% | `https://easyvoice.ae/api/mcp` |
| [Transcription](https://contextdog.com/t/transcription) | [VoiceHue speech, transcription and dubbing](https://contextdog.com/s/io.github.voicehue/voicehue) | no sign-in | 99.4% | `https://voicehue.com/mcp` |
|  | [Pagespool for Audio Transcription](https://contextdog.com/s/com.pagespool/audio-transcription) | oauth sign-in | 100% | `https://api.pagespool.com/mcp/audiotranscription/` |
|  | [ScribeIndex – AI Scribes, Transcription, Dictation & Speech Recognition Benchmarks](https://contextdog.com/s/com.scribeindex/search) | no sign-in | 100% | `https://mcp.scribeindex.com/mcp` |
| [YouTube transcripts](https://contextdog.com/t/youtube-transcripts) | [YouTube Transcript Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/youtube-transcript-scraper) | no sign-in | 100% | `https://pom-data-api.pomlabs.workers.dev/mcp/youtube-transcript` |
|  | [YouTube Transcript + YouTube Search MCP](https://contextdog.com/s/com.getyoutubetranscript/youtube-transcript-and-youtube-search) | no sign-in | 100% | `https://getyoutubetranscript.com/api/mcp` |
|  | [TranscriptAPI — YouTube transcripts (transcriptapi.io)](https://contextdog.com/s/io.transcriptapi/youtube-transcript) | no sign-in | 100% | `https://api.transcriptapi.io/mcp` |
| [Knowledge graph](https://contextdog.com/t/knowledge-graph) | [Zhiyong Agent Network](https://contextdog.com/s/io.github.ray999/knowledge-graph) | no sign-in | 100% | `https://kg.zhiyong.dev/mcp` |
|  | [Homo Universalis — Scholarly Citation, GB/T 7714, Meta-Analysis & Knowledge-Graph MCP](https://contextdog.com/s/ai.homouniversalis/academic-scholar-bibliography-gbt-7714-orcid-doi-issn-isbn-retraction-meta-analysis-literature-review-knowledge-graph-mind-map-research-integrity-credit-cangzhou-pacioli) | no sign-in | 100% | `https://homouniversalis.ai/mcp/diamond` |
|  | [islam.museum Knowledge Graph](https://contextdog.com/s/museum.islam/islam-museum) | no sign-in | 100% | `https://api.islam.museum/v1/graph/mcp` |
| [RAG and retrieval](https://contextdog.com/t/rag) | [Rag retrieval evaluation tuning — Atom](https://contextdog.com/s/org.aimlds/atom-rag-retrieval-evaluation-tuning) | api key or token | 100% | `https://atoms.pipavia.com/mcp/rag-retrieval-evaluation-tuning` |
| [Embeddings](https://contextdog.com/t/embeddings) | [Embedding Search](https://contextdog.com/s/io.github.lazymac2x/embedding-search) | no sign-in | 99.4% | `https://api.lazy-mac.com/embedding-search/mcp` |
|  | [webEmbedding](https://contextdog.com/s/io.github.jongko54/web-embedding) | no sign-in | 100% | `https://webembedding-jongkos-mcp.vercel.app/mcp` |
|  | [Embeddings, Translate & Sentiment (FMF Tools)](https://contextdog.com/s/io.github.GeminiGeorge22/fmf-ai) | no sign-in | 100% | `https://mpp-ai.fmf-x402.workers.dev/mcp` |
| [Prompts](https://contextdog.com/t/prompts) | [Ecommerce Prompts MCP](https://contextdog.com/s/io.github.xpaysh/ecommerce-prompts-mcp) | no sign-in | 100% | `https://prompts-mcp.xpay.sh/mcp` |
|  | [thinkhard.si prompt tools](https://contextdog.com/s/si.thinkhard/prompt-tools) | no sign-in | 100% | `https://thinkhard.si/mcp` |
|  | [Pay With Prompt](https://contextdog.com/s/com.paywithprompt/pay-with-prompt) | no sign-in | 100% | `https://paywithprompt.tech/mcp` |
| [Screenshots](https://contextdog.com/t/screenshots) | [SnapshotFlow](https://contextdog.com/s/com.snapshotflow/screenshot-api) | oauth sign-in | 100% | `https://api.snapshotflow.com/mcp` |
|  | [Website Screenshot, CSV, Markdown & Python \| SLYD Compute](https://contextdog.com/s/ai.slyd.rent/python-sandbox) | no sign-in | 100% | `https://rent.slyd.ai/mcp` |
|  | [Screenshot Scout](https://contextdog.com/s/com.screenshotscout/mcp) | api key or token | 100% | `https://mcp.screenshotscout.com/mcp/api-key` |
| [QR codes](https://contextdog.com/t/qr-codes) | [QRavate QR codes](https://contextdog.com/s/com.qravate/qr-codes) | no sign-in | 100% | `https://www.qravate.com/mcp` |
|  | [QR Code Creator](https://contextdog.com/s/app.qrcodecreator/qr-codes) | no sign-in | 100% | `https://qrcodecreator.app/mcp` |
|  | [QR Code Dinosaur](https://contextdog.com/s/com.qrcodedinosaur/qr-codes) | no sign-in | 100% | `https://qrcodedinosaur.com/mcp` |
| [Music](https://contextdog.com/t/music) | [Musicboxmelodies](https://contextdog.com/s/com.musicboxmelodies/music-box) | no sign-in | 100% | `https://api.musicboxmelodies.com/mcp` |
|  | [Music Tutor](https://contextdog.com/s/app.musictutor/music-tutor) | no sign-in | 100% | `https://musictutor.app/mcp` |
|  | [FreqBlog Music Metadata](https://contextdog.com/s/com.freqblog/music-metadata) | no sign-in | 100% | `https://mcp.freqblog.com/mcp` |
| [Spotify](https://contextdog.com/t/spotify) | [Spotify Data](https://contextdog.com/s/cc.checkleaked/spotify-data) | no sign-in | 100% | `https://spotify-proxy.checkleaked.cc/mcp` |
|  | [Show Notes Maker for Spotify](https://contextdog.com/s/chat.inyour/show-notes-maker-for-spotify) | oauth sign-in | 100% | `https://show-notes-maker-for-spotify.inyour.chat/api/mcp` |
|  | [Jojapi Spotify](https://contextdog.com/s/com.jojapi/spotify) | no sign-in | 100% | `https://mcp.jojapi.com/spotify` |
| [Cloudinary](https://contextdog.com/t/cloudinary) | [Cloudinary Analysis](https://contextdog.com/s/com.cloudinary/analysis-mcp) | oauth sign-in | 100% | `https://analysis.mcp.cloudinary.com/mcp` |
|  | [Cloudinary Asset Management](https://contextdog.com/s/com.cloudinary/asset-management-mcp) | oauth sign-in | 100% | `https://asset-management.mcp.cloudinary.com/mcp` |
|  | [Cloudinary Environment Config](https://contextdog.com/s/com.cloudinary/environment-config-mcp) | oauth sign-in | 100% | `https://environment-config.mcp.cloudinary.com/mcp` |
| [LaTeX](https://contextdog.com/t/latex) | [Intex: LaTeX accessibility](https://contextdog.com/s/institute.intex/latex-accessibility) | no sign-in | 100% | `https://api.intex.academy/mcp` |
|  | [Ofia Latex](https://contextdog.com/s/app.ofia/latex) | api key or token | 100% | `https://ofia.app/api/mcp` |
|  | [FellowEra LaTeX](https://contextdog.com/s/com.fellowera/latex) | oauth sign-in | 100% | `https://api.fellowera.com/mcp` |
| [Diagrams](https://contextdog.com/t/diagrams) | [VoltPlan Wiring Diagrams](https://contextdog.com/s/io.github.YUZU-Hub/wiring-diagram-mcp) | no sign-in | 100% | `https://mcp.voltplan.app/mcp` |
|  | [Vectree](https://contextdog.com/s/io.vectree/diagrams) | no sign-in | 99.4% | `https://vectree.io/mcp` |
|  | [AI Flowchart](https://contextdog.com/s/io.aiflowchart/diagrams) | no sign-in | 100% | `https://mcp.aiflowchart.io/mcp` |
| [Presentations and slides](https://contextdog.com/t/presentations) | [Presentations.AI](https://contextdog.com/s/ai.presentations/presentations-ai) | oauth sign-in | 100% | `https://api.presentations.ai/mcp` |
|  | [Bisque Presentations](https://contextdog.com/s/cloud.bisque/presentations) | no sign-in | 100% | `https://bisque.cloud/presentations/mcp` |
|  | [Flamigo](https://contextdog.com/s/ai.flamigo/presentation) | no sign-in | 100% | `https://api.flamigo.ai/mcp` |
| [3D models](https://contextdog.com/t/3d-models) | [3D Model and Image Conversion by imagetostl.com](https://contextdog.com/s/com.imagetostl/3d-converter) | no sign-in | 100% | `https://mcp.imagetostl.com/mcp` |
|  | [Gobkit Free 3D Models](https://contextdog.com/s/io.github.Ariescar/gobkit-free-3d) | no sign-in | 100% | `https://gobkit.com/mcp` |
|  | [Layerloom: custom name 3D models](https://contextdog.com/s/dev.pages.layerloom/name-models) | no sign-in | 100% | `https://layerloom.pages.dev/mcp` |
| [Color palettes](https://contextdog.com/t/color-palettes) | [Color Palette](https://contextdog.com/s/io.github.lazymac2x/color-palette) | no sign-in | 100% | `https://api.lazy-mac.com/color-palette/mcp` |
|  | [RandomColorGenerator — Accessible Palette & WCAG MCP](https://contextdog.com/s/app.randomcolorgenerator/color-palette) | no sign-in | 100% | `https://randomcolorgenerator.app/api/mcp` |
|  | [Clootee Image Color Palette](https://contextdog.com/s/com.xfeixie.apps/clootee-palette) | no sign-in | 100% | `https://apps.xfeixie.com/clootee-tools/mcp/palette` |
| [Sound effects](https://contextdog.com/t/sound-effects) | [Uncommon Ear](https://contextdog.com/s/com.uncommonear/free-music-sound-effects) | no sign-in | 100% | `https://uncommonear.com/mcp` |
|  | [Clatterkit sound effects](https://contextdog.com/s/com.clatterkit/sounds) | no sign-in | 100% | `https://clatterkit.com/mcp/sounds` |
|  | [Sona: AI music, sound effects and voice](https://contextdog.com/s/audio.sona/sona) | no sign-in | 100% | `https://sona.audio/api/mcp` |
| [Avatars](https://contextdog.com/t/avatars) | [DiceBear](https://contextdog.com/s/com.dicebear/avatars) | no sign-in | 100% | `https://api.dicebear.com/mcp` |
|  | [Quantum Avatar](https://contextdog.com/s/xyz.quantumatlas/quantum-avatar-mcp) | no sign-in | 100% | `https://x402.quantumatlas.xyz/avatar/mcp` |
|  | [AXIS Avatar Foundry](https://contextdog.com/s/com.jonathanarvay/axis-avatar-foundry) | no sign-in | 100% | `https://api.avatar.jonathanarvay.com/mcp` |
| [Memes](https://contextdog.com/t/memes) | [Plunder & Riffle Meme Engine](https://contextdog.com/s/io.github.davenamovich/meme-engine) | no sign-in | 100% | `https://bot.plunderandriffle.com/api/mcp` |
|  | [DankMachine meme sounds](https://contextdog.com/s/com.dankmachine/dank-meme-sounds) | no sign-in | 100% | `https://dankmachine.com/mcp` |
|  | [Green Screen Memes](https://contextdog.com/s/app.greenscreenmemes.api/green-screen-memes) | no sign-in | 100% | `https://api.greenscreenmemes.app/mcp` |
| [Background removal](https://contextdog.com/t/background-removal) | [BackGone Background Removal](https://contextdog.com/s/io.github.oogwaaay/backgone) | no sign-in | 100% | `https://backgone.com/mcp` |
|  | [Image Tools - Background Removal, Upscaling & Face Restoration](https://contextdog.com/s/io.github.fasuizu-br/image-tools) | no sign-in | 99.4% | `https://apim-ai-apis.azure-api.net/mcp/image/mcp` |

## About this list

Generated from contextdog's hourly checks on 17 December 2026. Up: share of hourly checks answered since 9 December ("new" when there are too few checks yet). Ranking within a task: the product's own server first, then servers named for the task, then by how reliably they answered over 30 days. Each task links to its full live ranking. Check any endpoint yourself: https://contextdog.com/check. Status badge for your README: https://contextdog.com/mcp-status-badge. State of all servers: https://contextdog.com/report.

## License

The list and its check data are dedicated to the public domain under [CC0 1.0](LICENSE). Server names come from each server's entry in the official MCP Registry.
