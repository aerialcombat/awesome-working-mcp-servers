# Awesome MCP servers that actually work

A list of remote MCP servers that **answered a live check within the last hour**, by task. Every server in the [official MCP Registry](https://registry.modelcontextprotocol.io) is checked hourly by [contextdog](https://contextdog.com/); servers that stop answering drop off, so nothing here is a dead link.

As of 11 December 2026, 35,885 of the 62,690 hosted MCP servers in the registry (57%) work without sign-in and 20,373 more answer but need sign-in. Live numbers: [state of MCP servers](https://contextdog.com/report).

Each entry: name, endpoint, sign-in, 30-day uptime, and the context its tool list costs an agent on every turn. Add a server to your client by its endpoint (streamable HTTP), or let your agent find one at runtime with contextdog's MCP server: `claude mcp add --transport http contextdog https://contextdog.com/mcp`.

## Contents

- [Developer tools](#developer-tools)
- [Databases](#databases)
- [Work and productivity](#work-and-productivity)
- [Business](#business)
- [Data and knowledge](#data-and-knowledge)
- [AI and media](#ai-and-media)

## Developer tools

### GitHub

- [GitHub](https://contextdog.com/s/io.github.github/github-mcp-server) - `https://api.githubcopilot.com/mcp/` · oauth sign-in · 100% up  
  Connect AI assistants to GitHub - manage repos, issues, PRs, and workflows through natural language.
- [Sidetrip GitHub](https://contextdog.com/s/ai.sidetrip.connect/github) - `https://demo-github.sidetrip.ai/mcp` · no sign-in · 100% up · ~980 tokens  
  Read-only explorer for public GitHub repos, releases, issues. Demo by Sidetrip Connect. No key.
- [Thenextgennexus Github MCP Server](https://contextdog.com/s/com.thenextgennexus/github-mcp-server) - `https://nexgendata-mcp-proxy.steve-corbeil.workers.dev/github-mcp-server/mcp` · no sign-in · 100% up · ~650 tokens  
  GitHub repo search, stats, language breakdown and comparison as agent tools.

More, ranked live: [GitHub MCP servers](https://contextdog.com/t/github)

### GitLab

- [Gitlab](https://contextdog.com/s/com.gitlab/mcp) - `https://gitlab.com/api/v4/mcp` · oauth sign-in · 100% up  
  Official GitLab MCP Server
- [GitLab MCP Server](https://contextdog.com/s/io.github.jmrplens/gitlab-mcp-server) - `https://mcp.jmrp.io/gitlab` · oauth sign-in · 100% up  
  Go MCP server for GitLab: 2 dynamic tools reach ~879 actions on Free/CE, up to ~1106 on Ultimate.

More, ranked live: [GitLab MCP servers](https://contextdog.com/t/gitlab)

### Jira

- [Atlassian Rovo MCP Server](https://contextdog.com/s/com.atlassian/atlassian-mcp-server) - `https://mcp.atlassian.com/v2/mcp` · oauth sign-in · 100% up  
  Connect to Atlassian Jira, Confluence, Loom, and more to search, create, and manage your work.
- [Waystation Jira](https://contextdog.com/s/ai.waystation/jira) - `https://waystation.ai/jira/mcp` · api key or token · 100% up  
  Track issues, manage projects, and streamline workflows in Jira.
- [Jira & Confluence How-To (by PuzariCloud)](https://contextdog.com/s/in.puzaricloud/atlassian-apps) - `https://puzaricloud.in/atlassian/mcp` · no sign-in · 100% up · ~870 tokens  
  Jira, Confluence and JSM how-tos with official Atlassian docs, plus a JQL explainer. Read-only.

More, ranked live: [Jira MCP servers](https://contextdog.com/t/jira)

### Linear

- [Linear](https://contextdog.com/s/app.linear/linear) - `https://mcp.linear.app/mcp` · oauth sign-in · 100% up  
  Find and manage issues, projects, and documents in your Linear workspace.
- [Linear by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/mcp-linear) - `https://nova.civai.co/mcp/agents/mcp-linear` · oauth sign-in · 100% up  
  Issues, projects, cycles, and roadmaps via the official Linear hosted MCP server.
- [Linear MCP by usefulapi](https://contextdog.com/s/io.usefulapi/linear) - `https://linear.usefulapi.io/mcp` · no sign-in · 100% up  
  Search, read and create Linear issues, projects, teams and cycles.

More, ranked live: [Linear MCP servers](https://contextdog.com/t/linear)

### Confluence

- [Atlassian Rovo MCP Server](https://contextdog.com/s/com.atlassian/atlassian-mcp-server) - `https://mcp.atlassian.com/v2/mcp` · oauth sign-in · 100% up  
  Connect to Atlassian Jira, Confluence, Loom, and more to search, create, and manage your work.
- [Jira & Confluence How-To (by PuzariCloud)](https://contextdog.com/s/in.puzaricloud/atlassian-apps) - `https://puzaricloud.in/atlassian/mcp` · no sign-in · 100% up · ~870 tokens  
  Jira, Confluence and JSM how-tos with official Atlassian docs, plus a JQL explainer. Read-only.

More, ranked live: [Confluence MCP servers](https://contextdog.com/t/confluence)

### Sentry

- [Sentry](https://contextdog.com/s/io.github.getsentry/sentry-mcp) - `https://mcp.sentry.dev/mcp` · oauth sign-in · 100% up  
  MCP server for Sentry - error monitoring, issue tracking, and debugging for AI assistants
- [Sentry Relay](https://contextdog.com/s/io.github.sentryrelay/sentryrelay) - `https://sentryrelay.com/api/mcp` · api key or token · 100% up  
  Out-of-Band 2FA, OTP, Magic-Link & Cloud KMS TOTP Authenticator Relay for Autonomous AI Agents
- [ErrorPulse x402 — 2KB Sentry Alternative & JS Stack-Trace Triage](https://contextdog.com/s/io.github.gewenbo01-debug/errorpulse-x402) - `https://error.psyverse.fun/mcp` · no sign-in · 100% up · ~640 tokens  
  Fingerprint JS/Node stack traces, build &lt;2KB browser error SDKs & triage crashes via MCP/x402.

More, ranked live: [Sentry MCP servers](https://contextdog.com/t/sentry)

### Grafana

- [Grafana](https://contextdog.com/s/io.github.grafana/mcp-grafana) - `https://mcp.grafana.com/mcp` · oauth sign-in · 100% up  
  An MCP server giving access to Grafana dashboards, data and more.
- [Getvda Postgres Grafana Stack Generator](https://contextdog.com/s/ai.getvda/postgres-grafana-stack-generator) - `https://postgres-grafana-stack-generator.getvda.ai/mcp` · no sign-in · 100% up · ~270 tokens  
  Postgres + Grafana Stack Generator

More, ranked live: [Grafana MCP servers](https://contextdog.com/t/grafana)

### PagerDuty

- [PagerDuty](https://contextdog.com/s/io.github.PagerDuty/pagerduty-mcp) - `https://mcp.pagerduty.com/mcp` · oauth sign-in · 100% up  
  PagerDuty's official hosted MCP server: incidents, on-call, services, schedules and more.

More, ranked live: [PagerDuty MCP servers](https://contextdog.com/t/pagerduty)

### Kubernetes

- [Kubernetes Manifest Audit](https://contextdog.com/s/io.github.UnbearableDev/k8s-manifest-audit) - `https://unbearable-dev--k8s-manifest-audit.apify.actor/mcp` · api key or token · 100% up  
  kube-linter audit for Kubernetes manifests — 63 checks: security, availability, RBAC, network.

More, ranked live: [Kubernetes MCP servers](https://contextdog.com/t/kubernetes)

### Docker

- [Docker Compose Audit](https://contextdog.com/s/io.github.UnbearableDev/docker-compose-audit) - `https://unbearable-dev--docker-compose-audit.apify.actor/mcp` · api key or token · 100% up  
  Security audit for docker-compose.yml — 25 checks: secrets, privileges, network, volumes, images.
- [Kaiv Docker Facts](https://contextdog.com/s/ai.kaiv/docker-facts) - `https://api.kaiv.ai/api/bridge/mcp/docker-facts-adc41b39` · no sign-in · 100% up · ~530 tokens  
  Does that Docker tag actually exist? Real tags, sizes and platforms, live from Docker Hub.
- [reapx Docker containers - Hub images, tags and pulls](https://contextdog.com/s/dev.reapx/docker-containers) - `https://mcp.apify.com/?actors=reapx/docker-hub-scraper` · api key or token · 100% up  
  Scrape Docker Hub container images, tags, pulls and publisher metadata. Pay per row.

More, ranked live: [Docker MCP servers](https://contextdog.com/t/docker)

### Terraform


More, ranked live: [Terraform MCP servers](https://contextdog.com/t/terraform)

### AWS

- [Moretes Architect MCP](https://contextdog.com/s/io.github.fernando-moretes/moretes-aws-architect-mcp) - `https://mcp.moretes.com/mcp` · no sign-in · 100% up · ~10,000 tokens  
  Evidence-first architecture workbench: 48 deterministic tools, 10 architect personas, any cloud
- [Tomorrow Central: Cloud Cost Sentinel](https://contextdog.com/s/com.tomorrowcentral/aws-cloud-cost-sentinel) - `https://api.tomorrowcentral.com/mcp` · no sign-in · 100% up · ~7,900 tokens  
  AWS pricing and cost estimates with no signup, plus read-only idle-resource scans of your account.
- [delega.ai for AWS Pricing Calculator](https://contextdog.com/s/ai.delega/aws-pricing-calculator) - `https://calculator.delega.ai/mcp` · oauth sign-in · 100% up  
  Create AWS cost estimates and shareable AWS Pricing Calculator URLs.

More, ranked live: [AWS MCP servers](https://contextdog.com/t/aws)

### Azure

- [Azure Vm Pricing](https://contextdog.com/s/io.github.vdionisopoulos/azure-vm-pricing) - `https://cld2day.com/mcp` · no sign-in · 100% up · ~6,600 tokens  
  Azure VM sizes and USD list prices in 24 regions, updated weekly. Find, price and compare VMs.
- [Azure Web Apps (Universal MCP)](https://contextdog.com/s/app.universalmcp/azure-web-apps) - `https://api.universalmcp.app/mcp/azure-web-apps` · oauth sign-in · 100% up  
  Universal MCP (Lancaster Agentic LLC) connects Azure Web Apps to ChatGPT, Claude & Copilot.
- [Azure DevOps (ADO)](https://contextdog.com/s/io.github.PremierInc/azure-devops) - `https://mcp.dev.azure.com` · oauth sign-in · 100% up  
  The MCP server for Azure DevOps, bringing the power of Azure DevOps directly to your agents.

More, ranked live: [Azure MCP servers](https://contextdog.com/t/azure)

### Google Cloud

- [Google Cloud Run](https://contextdog.com/s/com.googleapis.run/mcp) - `https://run.googleapis.com/mcp` · no sign-in · 100% up · ~5,600 tokens  
  Deploy applications to Cloud Run

More, ranked live: [Google Cloud MCP servers](https://contextdog.com/t/google-cloud)

### Cloudflare

- [Cloudflare](https://contextdog.com/s/com.cloudflare.mcp/mcp) - `https://docs.mcp.cloudflare.com/mcp` · no sign-in · 100% up · ~250 tokens  
  Cloudflare MCP servers
- [AMH Cloudflare Ops MCP by WT](https://contextdog.com/s/io.github.pain2hustle/cloudflare-ops-mcp) - `https://mcp.artificialmindhive.com/mcp` · no sign-in · 100% up · ~11,000 tokens  
  Approval-gated Cloudflare ops for agents: DNS, email auth, Pages, cache, Turnstile, tokens.
- [Bubble to Cloudflare App and Data Migrator](https://contextdog.com/s/com.redcenterstudio/app-mover) - `https://nc.redcenterstudio.com/mcp` · no sign-in · 100% up · ~13,000 tokens  
  Move a Bubble app's data, files and pages into your own Cloudflare account.

More, ranked live: [Cloudflare MCP servers](https://contextdog.com/t/cloudflare)

### Vercel

- [Vercel](https://contextdog.com/s/com.vercel/vercel-mcp) - `https://mcp.vercel.com` · oauth sign-in · 100% up  
  An MCP server for Vercel
- [Vercel OSS Registry](https://contextdog.com/s/io.github.VrilLabs/vercel-oss-registry) - `https://vercel-oss.vril.dev/mcp` · no sign-in · 100% up · ~530 tokens  
  Search all 138 projects funded by the Vercel Open Source Program: repos, descriptions, topics.
- [Vercel API (unofficial)](https://contextdog.com/s/dev.octri/vercel) - `https://api.octri.dev/api/v1/public/mcp/6ad23dee65b8be2f3839cf07/mcp` · oauth sign-in · 100% up  
  Unofficial. All 458 Vercel API operations as tools, with approval prompts. By Octri.

More, ranked live: [Vercel MCP servers](https://contextdog.com/t/vercel)

### Supabase

- [Supabase](https://contextdog.com/s/com.supabase/mcp) - `https://mcp.supabase.com/mcp` · oauth sign-in · 100% up  
  MCP server for interacting with the Supabase platform
- [Waystation Supabase](https://contextdog.com/s/ai.waystation/supabase) - `https://waystation.ai/supabase/mcp` · api key or token · 100% up  
  Connect to your Supabase database to query data and schemas.
- [Forge — Supabase RLS & Debugging MCP Server](https://contextdog.com/s/io.github.mcontrerasmalpar-pixel/forge) - `https://skxljgnpjmnekvecpfjd.supabase.co/functions/v1/mcp-server` · no sign-in · 100% up · ~260 tokens  
  Supabase Edge Functions MCP server with allowlisted tools and PostgreSQL RLS.

More, ranked live: [Supabase MCP servers](https://contextdog.com/t/supabase)

### Firebase


More, ranked live: [Firebase MCP servers](https://contextdog.com/t/firebase)

### npm packages

- [npm Package Health](https://contextdog.com/s/com.tanksterai/npm-package-health) - `https://tankster-ai--npm-package-health.apify.actor/mcp` · api key or token · 100% up  
  npm package health: deprecation, OSV vulnerabilities, licence, maintainers, downloads, risk score.

More, ranked live: [npm packages MCP servers](https://contextdog.com/t/npm)

### Code review

- [Moltline Code Review](https://contextdog.com/s/com.moltlinestudio/codereview) - `https://mcp.moltlinestudio.com/codereview` · no sign-in · 100% up · ~2,000 tokens  
  Risk-scan a diff, flag AI-generated-code tells, find secrets. All 7 tools free, no account.
- [Rami Code Review](https://contextdog.com/s/reviews.rami/rami) - `https://rami.reviews/mcp` · oauth sign-in · 100% up  
  AI code review for GitHub PRs with an MCP autofix loop for Claude Code and Cursor

More, ranked live: [Code review MCP servers](https://contextdog.com/t/code-review)

### OpenAPI

- [OpenAPI Hub](https://contextdog.com/s/dev.openapihub/mcp) - `https://openapihub.dev/mcp` · no sign-in · 100% up · ~8,000 tokens  
  Read-only crypto MCP: markets, funding, spreads, DeFi, prediction markets, explorer & RPC.
- [Openapi Lint](https://contextdog.com/s/io.github.CedricKouma/openapi-lint) - `https://apim-agentforge-6lfm33.azure-api.net/openapi-lint/mcp` · api key or token · 100% up  
  MCP server (stdio): lint OpenAPI specs with Spectral via the AgentForge API
- [Xynthera AI — JSON invoice, OpenAPI and event checks](https://contextdog.com/s/site.chatgpt.toasty-seal-8877.xynthera-ai/xynthera-ai-prepaid) - `https://pfxxzsnboehxsefyajml.supabase.co/functions/v1/xynthera-ai-payg-mcp/mcp` · no sign-in · 100% up · ~2,800 tokens  
  Signed deterministic checks for supplied JSON invoices, OpenAPI API contracts and JSON events.

More, ranked live: [OpenAPI MCP servers](https://contextdog.com/t/openapi)

### GraphQL

- [Graphql Dos Shield](https://contextdog.com/s/io.github.lazymac2x/graphql-dos-shield) - `https://api.lazy-mac.com/graphql-dos-shield/mcp` · no sign-in · 100% up · ~310 tokens  
  Cloudflare Workers MCP server: graphql-dos-shield
- [BRAINIAC GraphQL Federation Security](https://contextdog.com/s/software.brainiac/graphql-security) - `https://www.brainiac.software/mcp/graphql-security` · no sign-in · 100% up · ~2,500 tokens  
  Paid GraphQL Federation Security API via x402. Unpaid tool calls return 402.
- [API Keg — Spec Slice (OpenAPI & GraphQL Subgraph Extractor)](https://contextdog.com/s/com.apikeg/spec-slice) - `https://spec-slice.apikeg.com/mcp` · no sign-in · 100% up · ~2,000 tokens  
  Extract minimal OpenAPI 3.x, Swagger 2.0, and GraphQL subgraphs with transitive $ref closure.

More, ranked live: [GraphQL MCP servers](https://contextdog.com/t/graphql)

### Browser automation

- [WebRun Browser Automation](https://contextdog.com/s/ai.webrun/webrun) - `https://api.webrun.ai/mcp` · no sign-in · 100% up · ~18,000 tokens  
  Run multi-step tasks in a real Chrome browser: persistent environments, live view, human takeover.
- [Browser Automation](https://contextdog.com/s/io.github.DataLeadsPRO/browser-automation) - `https://data.dataleads.pro/mcp/browser-automation` · no sign-in · 100% up · ~330 tokens  
  Programmatic headless browser sessions: create, interact, browse, and extract - rendered in a real
- [Browser Automation Agent by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/browsergpt-agent) - `https://nova.civai.co/mcp/agents/browsergpt-agent` · no sign-in · 100% up · ~220 tokens  
  I do everything related to Browser Automation & Management

More, ranked live: [Browser automation MCP servers](https://contextdog.com/t/browser-automation)

### Library documentation


More, ranked live: [Library documentation MCP servers](https://contextdog.com/t/library-docs)

### Code execution sandbox


More, ranked live: [Code execution sandbox MCP servers](https://contextdog.com/t/code-execution)

### Security scanning


More, ranked live: [Security scanning MCP servers](https://contextdog.com/t/security-scanning)

### Logs and observability


More, ranked live: [Logs and observability MCP servers](https://contextdog.com/t/logs)

### DNS

- [Dns Lookup Mcp](https://contextdog.com/s/io.github.varvararatta/dns_lookup_mcp) - `https://dns-lookup-mcp.mcpize.run/mcp` · no sign-in · 100% up · ~270 tokens  
  Unlock the power of DNS lookups with our DNS Lookup service using Google DNS-over-HTTPS. Whether
- [Geocode, DNS Lookup, IP & UUID (FMF Tools)](https://contextdog.com/s/io.github.GeminiGeorge22/fmf-tools) - `https://mpp-tools.fmf-x402.workers.dev/mcp` · no sign-in · 100% up · ~12,000 tokens  
  Geocode, DNS lookup, IP, UUID. First read/check call free (one per network, for life).
- [IntoDNS.ai DNS & Email Security Scanner](https://contextdog.com/s/ai.intodns/scanner) - `https://intodns.ai/api/mcp` · no sign-in · 100% up · ~12,000 tokens  
  DNS and email security: check SPF, DKIM, DMARC, DNSSEC, DANE and build the records. 45 tools.

More, ranked live: [DNS MCP servers](https://contextdog.com/t/dns)

### Uptime monitoring

- [PingDeck Uptime Monitoring](https://contextdog.com/s/com.getpingdeck/uptime) - `https://getpingdeck.com/mcp` · no sign-in · 100% up · ~1,500 tokens  
  Check if a website is up, SSL expiry and DNS. 24/7 uptime monitors. No account for a check.
- [OhSnap uptime monitoring](https://contextdog.com/s/io.ohsnap/mcp) - `https://mcp.ohsnap.io/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Check if a website is down, add websites to monitor, read outage history and send test alerts.
- [PingJury](https://contextdog.com/s/com.pingjury/uptime-monitoring) - `https://app.pingjury.com/mcp` · oauth sign-in · 100% up  
  Uptime monitoring from five locations that alerts only when a majority agree you are down.

More, ranked live: [Uptime monitoring MCP servers](https://contextdog.com/t/uptime-monitoring)

### GitHub Actions

- [GitHub Actions Version Check](https://contextdog.com/s/ai.opencurrent/actions-latest) - `https://opencurrent.ai/mcp/actions` · no sign-in · 100% up · ~190 tokens  
  Check the latest major version of GitHub Actions before writing a workflow (e.g. checkout@v3).
- [Ravi CI Guard: GitHub Actions security audit](https://contextdog.com/s/dev.workers.agent-arena-base.ravi-ci-guard/ci-guard) - `https://ravi-ci-guard.agent-arena-base.workers.dev/mcp` · no sign-in · 100% up · ~1,600 tokens  
  Audit GitHub Actions workflows: pwn requests, script injection, token scope, SHA pins, fix patches
- [GitHub Actions Audit](https://contextdog.com/s/io.github.UnbearableDev/github-actions-audit) - `https://unbearable-dev--github-actions-audit.apify.actor/mcp` · api key or token · 100% up  
  GitHub Actions workflow security audit - 21 checks: pinning, permissions, secrets, injection.

More, ranked live: [GitHub Actions MCP servers](https://contextdog.com/t/github-actions)

### Cron and scheduled jobs

- [Croncool Cron Jobs](https://contextdog.com/s/cool.cron/croncool) - `https://mcp.cron.cool/mcp` · no sign-in · 100% up · ~2,100 tokens  
  Check your cron jobs, recent runs, workflows and webhooks, and run a job now when you confirm.
- [Cron Monitor](https://contextdog.com/s/io.github.lazymac2x/cron-monitor) - `https://api.lazy-mac.com/cron-monitor/mcp` · no sign-in · 100% up · ~650 tokens  
  Cloudflare Workers MCP server: cron-monitor
- [Cron Parser](https://contextdog.com/s/io.github.lazymac2x/cron-parser) - `https://api.lazy-mac.com/cron-parser/mcp` · no sign-in · 100% up · ~510 tokens  
  Cloudflare Workers MCP server: cron-parser

More, ranked live: [Cron and scheduled jobs MCP servers](https://contextdog.com/t/cron)

### Webhooks

- [Webhook Studio](https://contextdog.com/s/com.webhook-studio/webhooks) - `https://webhook-studio.com/mcp` · no sign-in · 100% up · ~4,500 tokens  
  Keyless webhook endpoints: capture, wait, replay, forward, and generate types from real traffic.
- [Webhook Toolkit](https://contextdog.com/s/io.github.THE-KIPDEV/webhook-toolkit) - `https://webhook-toolkit.com/mcp` · no sign-in · 100% up · ~1,600 tokens  
  Webhook URLs for AI agents: receive, wait for, replay, sign and verify webhooks (Stripe, GitHub…).
- [WebhookTest.net](https://contextdog.com/s/net.webhooktest/webhook-tester) - `https://webhooktest.net/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Anonymous webhook capture, inspection, waiting, and response configuration for AI agents.

More, ranked live: [Webhooks MCP servers](https://contextdog.com/t/webhooks)

### Regex

- [Regex/Email/URL Validator](https://contextdog.com/s/com.apished/regex-email-url-validator) - `https://apished.com/mcp/v1/validate` · no sign-in · 100% up · ~400 tokens  
  Regex matching, email/URL format validation, and JSON Schema validation.
- [Regex Explainer](https://contextdog.com/s/com.gumballtools/regex-explainer) - `https://regex-explainer.gumballtools.com/api/mcp` · no sign-in · 100% up · ~490 tokens  
  Explain a regex in plain English and detect catastrophic backtracking risk.

More, ranked live: [Regex MCP servers](https://contextdog.com/t/regex)

### OSINT

- [osint.foundation](https://contextdog.com/s/foundation.osint/osint) - `https://osint.foundation/api/mcp` · no sign-in · 100% up · ~8,700 tokens  
  OSINT lookups: usernames, social profiles, phones, domains, IPs, crypto wallets and companies.
- [AgentDiet Domain OSINT, TLS Certificate & Security Headers Recon](https://contextdog.com/s/dev.agentdiet/domain-osint) - `https://domain-osint.agentdiet.dev/mcp` · no sign-in · 100% up · ~750 tokens  
  Inspects live IPv4/IPv6 DNS resolution, TLS certificate issuer/expiry, and HTTP security grade.
- [LocatePic — Photo Geolocation, Solar Shadow & OSINT Clue Engine](https://contextdog.com/s/com.locatepic/mcp) - `https://locatepic.com/api/mcp` · no sign-in · 100% up · ~980 tokens  
  Analyze solar shadow angles, country road/phone clues & EXIF privacy rules for photo geolocation.

More, ranked live: [OSINT MCP servers](https://contextdog.com/t/osint)

### WHOIS

- [toolvend - utility APIs for agents](https://contextdog.com/s/dev.toolvend/dns-whois-domain-tools) - `https://toolvend.dev/mcp` · no sign-in · 100% up · ~1,900 tokens  
  Calendar, DNS, RDAP, LEI, URLs, scraping, text, VAT and QR utilities. Pay-per-call USDC.
- [DC5 WHOIS](https://contextdog.com/s/tech.dc5.whois/dc5-whois) - `https://whois.dc5.tech/mcp` · no sign-in · 100% up · ~2,500 tokens  
  WHOIS, RDAP, DNS, IP / ASN / CIDR and Web3 name (ENS, Unstoppable, Handshake) lookups. No API key.
- [Domain & Company Intel MCP](https://contextdog.com/s/com.datakoot/domain-dns-whois) - `https://domain.datakoot.com/mcp` · no sign-in · 100% up · ~800 tokens  
  Domain intel for AI agents: RDAP registration, DNS, email deliverability, tech stack.

More, ranked live: [WHOIS MCP servers](https://contextdog.com/t/whois)

### URL shortener

- [KooLink URL Shortener](https://contextdog.com/s/ink.kool/url-shortener) - `https://mcp.kool.ink` · no sign-in · 100% up · ~310 tokens  
  Shorten any long URL into a clean kool.ink link. Free, unlimited, no signup. AI-agent ready.
- [短.在线 URL shortener + QR](https://contextdog.com/s/xn--3ds443g.xn--s7y/duan-online) - `https://xn--s7y.xn--3ds443g/mcp` · no sign-in · 100% up · ~5,000 tokens  
  URL shortener + QR MCP for agents (短链接/二维码). Account required to create links via MCP. Public beta.
- [Flyn URL Shortener](https://contextdog.com/s/to.flyn/mcp) - `https://www.flyn.to/mcp` · no sign-in · 100% up · ~4,200 tokens  
  URL shortener: create, re-point and track short links; make QR codes. OAuth works on the free plan.

More, ranked live: [URL shortener MCP servers](https://contextdog.com/t/url-shortener)

## Databases

### PostgreSQL

- [Backwrite PostgreSQL 19 MCP](https://contextdog.com/s/dev.backwrite/mcp) - `https://mcp.backwrite.dev/mcp` · no sign-in · 100% up · ~12,000 tokens  
  Official MCP server for Backwrite PostgreSQL 19: CoW branching, SQL, Advisors, PITR & 35 AI tools.
- [pg.ddx.io: the PostgreSQL community's memory](https://contextdog.com/s/io.ddx.pg/archive) - `https://pg.ddx.io/mcp` · no sign-in · 100% up · ~17,000 tokens  
  Every PostgreSQL mailing list since 1991, linked to the commits, code, commitfest and docs.
- [Waystation Postgres](https://contextdog.com/s/ai.waystation/postgres) - `https://waystation.ai/postgres/mcp` · api key or token · 100% up  
  Connect to your PostgreSQL database to query data and schemas.

More, ranked live: [PostgreSQL MCP servers](https://contextdog.com/t/postgres)

### MySQL

- [MySQL MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/mysql) - `https://mysql.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted MySQL MCP server for Claude, ChatGPT and Cursor, with each action switched per account.
- [Getvda Elasticsearch Redis Mysql Stack Generator](https://contextdog.com/s/ai.getvda/elasticsearch-redis-mysql-stack-generator) - `https://elasticsearch-redis-mysql-stack-generator.getvda.ai/mcp` · no sign-in · 100% up · ~270 tokens  
  Elasticsearch + Redis + MySQL Stack Generator
- [Getvda Mysql Redis Compose Generator](https://contextdog.com/s/ai.getvda/mysql-redis-compose-generator) - `https://mysql-redis-compose-generator.getvda.ai/mcp` · no sign-in · 100% up · ~230 tokens  
  MySQL + Redis Compose Generator

More, ranked live: [MySQL MCP servers](https://contextdog.com/t/mysql)

### MongoDB

- [MongoDB Atlas MCP by usefulapi](https://contextdog.com/s/io.usefulapi/mongodb) - `https://mongodb.usefulapi.io/mcp` · no sign-in · 92% up  
  Read Atlas projects, clusters, users, alerts and IP access; add IP access entries in MongoDB Atlas.
- [Getvda Elasticsearch Mongodb Redis Stack Generator Elasticsearch Elasticsearch](https://contextdog.com/s/ai.getvda/elasticsearch-mongodb-redis-stack-generator-elasticsearch-elasticsearch) - `https://elasticsearch-mongodb-redis-stack-generator-el-d8f067.getvda.ai/mcp` · no sign-in · 100% up · ~270 tokens  
  Elasticsearch + MongoDB + Redis Stack Generator (Elasticsearch/Elasticsearch)
- [Getvda Memcached Mongodb Redis Compose Generator](https://contextdog.com/s/ai.getvda/memcached-mongodb-redis-compose-generator) - `https://memcached-mongodb-redis-compose-generator.getvda.ai/mcp` · no sign-in · 100% up · ~230 tokens  
  Memcached + MongoDB + Redis Compose Generator

More, ranked live: [MongoDB MCP servers](https://contextdog.com/t/mongodb)

### Redis

- [Getvda Memcached Mongodb Redis Compose Generator](https://contextdog.com/s/ai.getvda/memcached-mongodb-redis-compose-generator) - `https://memcached-mongodb-redis-compose-generator.getvda.ai/mcp` · no sign-in · 100% up · ~230 tokens  
  Memcached + MongoDB + Redis Compose Generator
- [Getvda Elasticsearch Mongodb Redis Stack Generator Elasticsearch Elasticsearch](https://contextdog.com/s/ai.getvda/elasticsearch-mongodb-redis-stack-generator-elasticsearch-elasticsearch) - `https://elasticsearch-mongodb-redis-stack-generator-el-d8f067.getvda.ai/mcp` · no sign-in · 100% up · ~270 tokens  
  Elasticsearch + MongoDB + Redis Stack Generator (Elasticsearch/Elasticsearch)

More, ranked live: [Redis MCP servers](https://contextdog.com/t/redis)

### SQLite

- [Served](https://contextdog.com/s/dev.served/sqlite) - `https://api.served.dev/mcp` · api key or token · 100% up  
  Hosted SQLite: create databases, run SQL on them, and download the file.
- [SQLite rebuild copy-map preflight](https://contextdog.com/s/io.github.showflexinc/d05-sqlite-rebuild-copymap-preflight) - `https://foundry-d05.showflex.workers.dev/mcp` · api key or token · 100% up  
  Structural preflight for SQLite table-rebuild copy maps.
- [Nbrain Sqlite D1 Mena](https://contextdog.com/s/io.github.NBrain-Studio/nbrain-sqlite-d1-mena) - `https://nbra.in/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Embedded SQLite3, Node node:sqlite, Cloudflare D1 & Turso LibSQL MENA Compliance UDFs

More, ranked live: [SQLite MCP servers](https://contextdog.com/t/sqlite)

### BigQuery

- [BigQuery MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/bigquery) - `https://bigquery.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted BigQuery MCP server for Claude, ChatGPT and Cursor, with each action switched per account.

More, ranked live: [BigQuery MCP servers](https://contextdog.com/t/bigquery)

### ClickHouse

- [ClickHouse Loom](https://contextdog.com/s/io.github.ClickHouse/loom) - `https://{loom_host}/mcp` · unknown  
  Shared long-term memory, document search and a code index for AI agents, self-hosted on ClickHouse.
- [ClickHouse MCP by usefulapi](https://contextdog.com/s/io.usefulapi/clickhouse) - `https://clickhouse.usefulapi.io/mcp` · no sign-in · 92% up  
  Run read-only SQL, list databases and tables, describe columns, explain queries in ClickHouse.

More, ranked live: [ClickHouse MCP servers](https://contextdog.com/t/clickhouse)

### Elasticsearch

- [Elasticsearch MCP by usefulapi](https://contextdog.com/s/io.usefulapi/elasticsearch) - `https://elasticsearch.usefulapi.io/mcp` · no sign-in · 92% up  
  Check cluster health, read indices and mappings, and search or count documents in Elasticsearch.
- [Getvda Elasticsearch Mongodb Redis Stack Generator Elasticsearch Elasticsearch](https://contextdog.com/s/ai.getvda/elasticsearch-mongodb-redis-stack-generator-elasticsearch-elasticsearch) - `https://elasticsearch-mongodb-redis-stack-generator-el-d8f067.getvda.ai/mcp` · no sign-in · 100% up · ~270 tokens  
  Elasticsearch + MongoDB + Redis Stack Generator (Elasticsearch/Elasticsearch)

More, ranked live: [Elasticsearch MCP servers](https://contextdog.com/t/elasticsearch)

### Databricks

- [Databricks Field Guide by TechFabric](https://contextdog.com/s/com.techfabric.databricks/field-guide) - `https://databricks.techfabric.com/mcp` · no sign-in · 100% up · ~7,800 tokens  
  Interactive Databricks learning, certification practice and sourced engineering guidance.

More, ranked live: [Databricks MCP servers](https://contextdog.com/t/databricks)

### Vector database


More, ranked live: [Vector database MCP servers](https://contextdog.com/t/vector-database)

### SQL databases


More, ranked live: [SQL databases MCP servers](https://contextdog.com/t/sql)

## Work and productivity

### Notion

- [Notion](https://contextdog.com/s/com.notion/mcp) - `https://mcp.notion.com/mcp` · oauth sign-in · 100% up  
  Notion's official MCP server: search, read, and update your Notion workspace from AI tools.
- [Notion MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/notion) - `https://notion.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted Notion MCP server for Claude, ChatGPT and Cursor, with each action switched per account.
- [Notion Bridge](https://contextdog.com/s/io.github.freshmurry/notion-bridge) - `https://notion.murryconsultancy.com/mcp` · no sign-in · 100% up · ~530 tokens  
  Shred solicitations into Notion requirement rows for the RFP Shred + Compliance Matrix OS.

More, ranked live: [Notion MCP servers](https://contextdog.com/t/notion)

### Slack

- [Waystation Slack](https://contextdog.com/s/ai.waystation/slack) - `https://waystation.ai/slack/mcp` · api key or token · 100% up  
  Send messages, access channels, and manage files in your Slack workspace.
- [Slack (Universal MCP)](https://contextdog.com/s/app.universalmcp/slack) - `https://api.universalmcp.app/mcp/slack` · oauth sign-in · 100% up  
  Connect Slack to ChatGPT, Claude & Copilot via Universal MCP. Zero stored business records.
- [Slack MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/slack) - `https://slack.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted Slack MCP server for Claude, ChatGPT and Cursor, with each action switched per account.

More, ranked live: [Slack MCP servers](https://contextdog.com/t/slack)

### Discord

- [disdex: Discord server search](https://contextdog.com/s/io.disdex/discord-servers) - `https://disdex.io/mcp` · no sign-in · 100% up · ~1,000 tokens  
  Find public Discord servers by topic, language and size, check invite links, see member growth.
- [Discord Timestamp Generator](https://contextdog.com/s/com.discordtimestampgen/discord-timestamp) - `https://discordtimestampgen.com/mcp` · no sign-in · 100% up · ~350 tokens  
  Make Discord &lt;t:unix:F&gt; timestamp codes from any date and timezone; decode Discord snowflake IDs.
- [RenewalDigest — Whop Failed-Renewal & Discord Digest MCP](https://contextdog.com/s/com.listingrail.whop-renewal-digest/whop-renewal-digest) - `https://whop-renewal-digest.listingrail.com/mcp` · no sign-in · 100% up · ~1,400 tokens  
  Free remote MCP for Whop 5-day failed-renewal Discord digests, churn ROI, and webhook SSRF checks.

More, ranked live: [Discord MCP servers](https://contextdog.com/t/discord)

### Email

- [Send Email](https://contextdog.com/s/io.github.hal9ai/send-email) - `https://mcp.build/mcp/send-email` · no sign-in · 100% up · ~82 tokens  
  Send emails from natural language prompts. Hosted at https://cloudish.ai.
- [Conecto Email](https://contextdog.com/s/chat.conecto/email) - `https://api.conecto.chat/mcp/email` · no sign-in · 100% up · ~8,400 tokens  
  Inboxes on your business's own subdomain that send, receive and keep threads. Pay per action.
- [KingSMTP: SMTP & Email API](https://contextdog.com/s/com.kingsmtp/email) - `https://kingmailer.org/mcp` · no sign-in · 100% up · ~3,200 tokens  
  Privacy-first SMTP relay: send transactional email, manage domains, DNS, usage, webhooks and routes.

More, ranked live: [Email MCP servers](https://contextdog.com/t/email)

### Gmail

- [Waystation Gmail](https://contextdog.com/s/ai.waystation/gmail) - `https://waystation.ai/gmail/mcp` · api key or token · 100% up  
  Read emails, send messages, and manage labels in your Gmail account.
- [Mintmcp Gmail](https://contextdog.com/s/com.mintmcp/gmail) - `https://gmail.mintmcp.com/mcp` · oauth sign-in · 100% up  
  A MCP server for Gmail that lets you search, read, and draft emails and replies.
- [FGAC.ai: Multiple Gmail Accounts, Google Sheets & Docs](https://contextdog.com/s/ai.fgac/fgac) - `https://fgac.ai/api/mcp` · oauth sign-in · 100% up  
  Multiple Gmail accounts, editable Google Sheets & Docs for AI agents. Deny-by-default access rules.

More, ranked live: [Gmail MCP servers](https://contextdog.com/t/gmail)

### Outlook

- [Mintmcp Outlook Calendar](https://contextdog.com/s/com.mintmcp/outlook-calendar) - `https://outlook-calendar.mintmcp.com/mcp` · oauth sign-in · 100% up  
  A MCP server that works with Outlook Calendar to manage event listing, reading, and updates.
- [Mintmcp Outlook Email](https://contextdog.com/s/com.mintmcp/outlook-email) - `https://outlook-email.mintmcp.com/mcp` · oauth sign-in · 100% up  
  A MCP server for Outlook email that lets you search, read, and draft emails and replies.

More, ranked live: [Outlook MCP servers](https://contextdog.com/t/outlook)

### Google Calendar

- [Google Calendar](https://contextdog.com/s/click.myagents/google-calendar) - `https://google-calendar.mcp.myagents.click/mcp` · oauth sign-in · 100% up  
  Calendar, free time, and event scheduling

More, ranked live: [Google Calendar MCP servers](https://contextdog.com/t/google-calendar)

### Calendar and scheduling


More, ranked live: [Calendar and scheduling MCP servers](https://contextdog.com/t/calendar)

### Google Drive

- [Google Drive](https://contextdog.com/s/click.myagents/google-drive) - `https://google-drive.mcp.myagents.click/mcp` · oauth sign-in · 100% up  
  Spreadsheets and documents created and updated by your assistant

More, ranked live: [Google Drive MCP servers](https://contextdog.com/t/google-drive)

### Google Sheets

- [Google Sheets Agent by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/google-sheets-agent) - `https://nova.civai.co/mcp/agents/google-sheets-agent` · no sign-in · 100% up · ~900 tokens  
  I do everything related to Google Sheets
- [Google Sheets MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/google-sheets) - `https://google-sheets.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted Google Sheets MCP server, with each action switched on or off per account.
- [PasteSheet — Google Sheets](https://contextdog.com/s/com.pastesheet/google-sheets) - `https://pastesheet.com/mcp` · oauth sign-in · 100% up  
  Query your Google Sheets as structured JSON: list sheets and tabs, read schemas, filter rows.

More, ranked live: [Google Sheets MCP servers](https://contextdog.com/t/google-sheets)

### Spreadsheets

- [Every Number](https://contextdog.com/s/app.everynumber/spreadsheet-dashboard) - `https://everynumber.app/mcp` · no sign-in · 100% up · ~1,400 tokens  
  Turn an Excel or CSV export into a dashboard, or check the numbers in a text against it. No account.
- [LeadMagic Sheets — AI Spreadsheet with Live Enrichment Columns](https://contextdog.com/s/io.leadmagic/sheets) - `https://mcp.leadmagic.io/sheets` · oauth sign-in · 100% up  
  AI spreadsheet with live enrichment columns — emails, mobiles, firmographics.
- [Invoices to Spreadsheets](https://contextdog.com/s/com.invoicestospreadsheets/invoice-spreadsheets) - `https://invoicestospreadsheets.com/api/mcp` · no sign-in · 100% up · ~990 tokens  
  Put invoices into a checked Excel workbook: arithmetic, missing fields and duplicates flagged.

More, ranked live: [Spreadsheets MCP servers](https://contextdog.com/t/spreadsheets)

### Google Docs

- [Google Docs Agent by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/google-docs-agent) - `https://nova.civai.co/mcp/agents/google-docs-agent` · no sign-in · 100% up · ~330 tokens  
  I do everything related to Google Docs
- [Google Docs Migration (ClonePartner Express)](https://contextdog.com/s/com.clonepartner/google-docs-migration) - `https://google.clonepartner.com/mcp` · oauth sign-in · 100% up  
  Move pages into Google Docs from Confluence or Quip. Free sample first.
- [Strunk](https://contextdog.com/s/io.strunk/google-docs-comments) - `https://strunk.io/mcp` · oauth sign-in · 100% up  
  Publish drafts to Google Docs for review, then revise and resolve reviewer comments in your AI tool

More, ranked live: [Google Docs MCP servers](https://contextdog.com/t/google-docs)

### Excel

- [MyClawn Excel](https://contextdog.com/s/com.myclawn/excel) - `https://excel.myclawn.com/mcp` · no sign-in · 100% up · ~250 tokens  
  Prepares a custom Excel workbook request from a description and returns the link.
- [SumOffice — real Word and Excel for agents](https://contextdog.com/s/com.sumoffice/office) - `https://view.sumoffice.com/mcp` · no sign-in · 100% up · ~2,600 tokens  
  Real Word and Excel for agents: open your .docx/.xlsm, read, propose, apply, get it back intact.
- [Ledgermoor Table to Excel](https://contextdog.com/s/dev.workers.cybermax-tools.cybermax/ledgermoor) - `https://gpt-ledgermoor.cybermaxtools.com/mcp?via=mcp-registry` · no sign-in · 100% up · ~300 tokens  
  Turn any table into a real .xlsx or CSV file: numbers stay numbers, header frozen. Free, no storage.

More, ranked live: [Excel MCP servers](https://contextdog.com/t/excel)

### Dropbox

- [Dropbox Jobs API | HTF Agentic](https://contextdog.com/s/io.github.apifymcpfactory-droid/dropbox-jobs-api) - `https://mcp.apify.com?tools=apifmcpfactory/dropbox-jobs-api` · api key or token · 100% up  
  Collect Dropbox job listings as JSON or CSV, with change detection and hiring reports.
- [Dropbox MCP by usefulapi](https://contextdog.com/s/io.usefulapi/dropbox) - `https://dropbox.usefulapi.io/mcp` · no sign-in · 100% up  
  Search and read files, list folders, and create, copy or move items in Dropbox.
- [Dropbox Sign MCP by usefulapi](https://contextdog.com/s/io.usefulapi/dropbox-sign) - `https://dropbox-sign.usefulapi.io/mcp` · no sign-in · 100% up  
  Hosted MCP server for Dropbox Sign — signature requests, templates, and account for AI agents.

More, ranked live: [Dropbox MCP servers](https://contextdog.com/t/dropbox)

### Airtable

- [Airtable](https://contextdog.com/s/com.airtable/mcp) - `https://mcp.airtable.com/mcp` · oauth sign-in · 100% up  
  Official Airtable MCP server — database and operations layer for agents.
- [Waystation Airtable](https://contextdog.com/s/ai.waystation/airtable) - `https://waystation.ai/airtable/mcp` · api key or token · 100% up  
  Access and manage your Airtable bases, tables, and records seamlessly
- [Airtable MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/airtable) - `https://airtable.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted Airtable MCP server for Claude, ChatGPT and Cursor, with each action switched per account.

More, ranked live: [Airtable MCP servers](https://contextdog.com/t/airtable)

### Trello

- [Trello MCP](https://contextdog.com/s/io.github.ashwaniarya/trello-mcp) - `https://trello-mcp-production-5e47.up.railway.app/mcp` · oauth sign-in · 100% up  
  Trello in Claude Code in 60 seconds. No API key, no hosting. Hosted, OAuth sign-in, 18 tools.
- [Tacto — Time Tracking for Trello](https://contextdog.com/s/io.github.shutrup/tacto) - `https://chrono.customapp.tech/mcp` · oauth sign-in · 100% up  
  Log time on Trello cards and read time reports. Free during early access.

More, ranked live: [Trello MCP servers](https://contextdog.com/t/trello)

### ClickUp

- [ClickUp Serviteur MCP](https://contextdog.com/s/io.github.cryogenized-spec/clickup-serviteur-mcp) - `https://{worker_hostname}/mcp` · unknown  
  Self-hosted OAuth-protected ClickUp MCP server for tasks, comments, Docs and workspace operations.
- [ClickUp MCP by usefulapi](https://contextdog.com/s/io.usefulapi/clickup) - `https://clickup.usefulapi.io/mcp` · no sign-in · 92% up  
  Read teams, spaces, lists and tasks; create, update and comment on tasks and track time.

More, ranked live: [ClickUp MCP servers](https://contextdog.com/t/clickup)

### monday.com

- [Monday.com](https://contextdog.com/s/com.monday/monday.com) - `https://mcp.monday.com/mcp` · oauth sign-in · 100% up  
  MCP server for monday.com integration.

More, ranked live: [monday.com MCP servers](https://contextdog.com/t/monday)

### Todoist

- [Todoist](https://contextdog.com/s/net.todoist/mcp) - `https://ai.todoist.net/mcp` · oauth sign-in · 100% up  
  Official Todoist MCP server. Manage tasks and projects. Hosted, no API key needed.
- [Todoist MCP Server](https://contextdog.com/s/com.mr-bridge/todoist-ai-assistant) - `https://mrbridge--todoist-ai-assistant.apify.actor/mcp` · api key or token · 100% up  
  Todoist tasks, projects and labels for AI assistants, plus AI prioritization. Needs a Todoist token.

More, ranked live: [Todoist MCP servers](https://contextdog.com/t/todoist)

### Obsidian

- [Shard Connector for Obsidian](https://contextdog.com/s/com.shardconnector/shard-for-obsidian) - `https://mcp.shardconnector.com/mcp` · oauth sign-in · 100% up  
  Hosted MCP server for Obsidian Sync vaults: read, search, edit notes. Not affiliated with Obsidian.
- [ScrapLibra MCP Server (Obsidian Vault + TOON)](https://contextdog.com/s/io.github.16bitSega/scraplibra-mcp) - `https://telelibra-cloud-222446907059.europe-west1.run.app/mcp` · no sign-in · 100% up · ~670 tokens  
  Remote MCP gateway for 20-folder Obsidian vaults in TOON format (-36.7% to -45% LLM tokens).
- [Obsidian Regulatory MCP](https://contextdog.com/s/io.github.richbile/obsidian-regulatory-mcp) - `https://mcp.obsidianri.com/mcp` · oauth sign-in · 100% up  
  Verified, tier-0 regulatory data for AI across 850+ official sources and 50+ jurisdictions.

More, ranked live: [Obsidian MCP servers](https://contextdog.com/t/obsidian)

### Zoom

- [Zoom Meetings MCP Server](https://contextdog.com/s/io.github.zoom/zoom-meetings) - `https://mcp.zoom.us/mcp/meeting/streamable` · oauth sign-in · 100% up  
  Zoom Meetings server for creating, searching, and managing meetings, recordings, and assets.
- [Zoom Workspace MCP Server](https://contextdog.com/s/io.github.zoom/zoom-workspace) - `https://mcp.zoom.us/mcp/zoom/streamable` · oauth sign-in · 100% up  
  Zoom server for meetings, recordings, docs, AI search, and workflow automation.

More, ranked live: [Zoom MCP servers](https://contextdog.com/t/zoom)

### Calendly

- [Calendly Booker](https://contextdog.com/s/io.github.VibeCoder6769420/calendly-booker) - `https://emailemail67--calendly-booker.apify.actor/mcp` · api key or token · 100% up  
  Check open slots on any public Calendly page from an AI agent: live availability for scheduling.
- [Calendly MCP by usefulapi](https://contextdog.com/s/io.usefulapi/calendly) - `https://calendly.usefulapi.io/mcp` · no sign-in · 100% up  
  List meetings, invitees and open times; cancel meetings and create scheduling links in Calendly.

More, ranked live: [Calendly MCP servers](https://contextdog.com/t/calendly)

### Figma

- [Figma MCP Server](https://contextdog.com/s/com.figma.mcp/mcp) - `https://mcp.figma.com/mcp` · oauth sign-in · 100% up  
  The Figma MCP server brings Figma design context directly into your AI workflow.

More, ranked live: [Figma MCP servers](https://contextdog.com/t/figma)

### Canva

- [Canva MCP](https://contextdog.com/s/com.canva.mcp/mcp) - `https://mcp.canva.com/mcp` · oauth sign-in · 100% up  
  Create, search, edit, and export designs and assets from Canva.

More, ranked live: [Canva MCP servers](https://contextdog.com/t/canva)

### Project management

- [FrameOn — Agentic Project Management](https://contextdog.com/s/com.frameonlab/frameon) - `https://api.frameonlab.com/api/v1/mcp` · oauth sign-in · 100% up  
  Project management for AI agents: tasks, docs, decisions and time in one shared team context.
- [Guidon Project Management](https://contextdog.com/s/com.useguidon/guidon) - `https://useguidon.com/api/mcp` · oauth sign-in · 100% up  
  Find, claim, update and hand back Guidon tasks with their project context.
- [Vi Project Management](https://contextdog.com/s/com.useviapp/vi) - `https://useviapp.com/mcp` · oauth sign-in · 100% up  
  Project management and helpdesk for software teams: find, create, start and close Vi tasks.

More, ranked live: [Project management MCP servers](https://contextdog.com/t/project-management)

### PDF

- [pdf.net](https://contextdog.com/s/net.pdf/pdf-net-mcp) - `https://mcp.pdf.net/mcp` · oauth sign-in · 100% up  
  Create, convert, organize PDFs
- [PDF Efforts](https://contextdog.com/s/com.pdfefforts/pdf-tools) - `https://pdfefforts.com/mcp` · no sign-in · 100% up · ~6,400 tokens  
  Free PDF tools: merge, split, compress, convert, OCR, protect, watermark. No API key.
- [Clic'n Done PDF](https://contextdog.com/s/com.clicndone.pdf/pdf-tools) - `https://pdf.clicndone.com/mcp/v1` · no sign-in · 100% up · ~7,700 tokens  
  PDF to Word that keeps the layout, merge, split, compress, OCR, PDF/A and more

More, ranked live: [PDF MCP servers](https://contextdog.com/t/pdf)

### OCR

- [Auto Reader Ocr](https://contextdog.com/s/com.auto-reader/ocr) - `https://api.auto-reader.com/mcp` · no sign-in · 100% up · ~1,800 tokens  
  Arabic-first OCR, translation and document extraction. First call mints a free trial key.
- [Pennyocr Ocr](https://contextdog.com/s/com.pennyocr/ocr) - `https://mcp.pennyocr.com` · no sign-in · 100% up · ~330 tokens  
  Read PDFs and images as markdown or text, with exact costs and hard spend caps. $0.75/1k pages.
- [Image to Text OCR API (Rentley)](https://contextdog.com/s/com.rentleyai/image-ocr) - `https://mcp.rentleyai.com/apify/image-ocr/mcp` · no sign-in · 100% up · ~980 tokens  
  Image links in (PNG, JPG, WebP, TIFF); OCR text, markdown and lines with confidence out. No LLM.

More, ranked live: [OCR MCP servers](https://contextdog.com/t/ocr)

### File conversion


More, ranked live: [File conversion MCP servers](https://contextdog.com/t/file-conversion)

### Zapier

- [Zapier](https://contextdog.com/s/com.zapier/mcp) - `https://mcp.zapier.com/api/v1/connect` · oauth sign-in · 100% up  
  Automate workflows across 10,000+ apps. Run one-off actions or build automations with triggers.

More, ranked live: [Zapier MCP servers](https://contextdog.com/t/zapier)

### n8n

- [NodeQuest — n8n automation game](https://contextdog.com/s/io.nodequest/nodequest) - `https://nodequest.io/mcp` · no sign-in · 100% up · ~1,500 tokens  
  n8n learning game: map tasks to NodeQuest levels, get node chains and importable n8n JSON.
- [MyClawn n8n Workflows](https://contextdog.com/s/com.myclawn/n8nworkflows) - `https://n8nworkflows.myclawn.com/mcp` · no sign-in · 100% up · ~280 tokens  
  Prepares an n8n workflow request from a plain-words description and returns the link.
- [ELYREON n8n Workflow Rescue](https://contextdog.com/s/co.com.elyraon/workflow-rescue) - `https://elyraon.com.co/agents/mcp` · no sign-in · 100% up · ~180 tokens  
  Static n8n workflow validator: workflow errors and repair suggestions. No execution.

More, ranked live: [n8n MCP servers](https://contextdog.com/t/n8n)

### WordPress

- [THTheme WordPress Telemetry](https://contextdog.com/s/net.ththeme/wordpress-telemetry) - `https://ththeme.net/mcp` · no sign-in · 100% up · ~3,200 tokens  
  WordPress.org maintenance, stack audits, closed plugins, CVEs, outbound hosts and PHP 8.4 lab.
- [WPFormation : WordPress en français](https://contextdog.com/s/com.wpformation/wordpress) - `https://wpformation.com/api/mcp/` · no sign-in · 100% up · ~1,700 tokens  
  Passages WordPress en français à citer, essais documentés, outils d’analyse et prestations.
- [WordPress by Sprites](https://contextdog.com/s/ai.sprites/wordpress) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  WordPress for AI agents: researched posts, page edits and SEO fields as drafts you approve.

More, ranked live: [WordPress MCP servers](https://contextdog.com/t/wordpress)

### Webflow

- [Webflow](https://contextdog.com/s/com.webflow/mcp) - `https://mcp.webflow.com/mcp` · oauth sign-in · 100% up  
  AI-powered design and management for Webflow Sites
- [Webflow by Sprites](https://contextdog.com/s/ai.sprites/webflow) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  Webflow for AI agents: researched CMS posts, page metadata and copy edits, each approved.

More, ranked live: [Webflow MCP servers](https://contextdog.com/t/webflow)

### Wix

- [Wix](https://contextdog.com/s/com.wix/mcp) - `https://mcp.wix.com/mcp` · oauth sign-in · 100% up  
  A Model Context Protocol server for Wix AI tools
- [Wixel by Wix](https://contextdog.com/s/com.wix/wixel) - `https://mcp.wix.com/wixel?ref=mcp-registry` · oauth sign-in · 100% up  
  Create images, logos, slide decks, videos and documents with Wixel, the AI design studio by Wix

More, ranked live: [Wix MCP servers](https://contextdog.com/t/wix)

## Business

### Stripe

- [Stripe](https://contextdog.com/s/com.stripe/mcp) - `https://mcp.stripe.com` · oauth sign-in · 100% up  
  MCP server integrating with Stripe - tools for customers, products, payments, and more.
- [Stripe (Universal MCP)](https://contextdog.com/s/app.universalmcp/stripe) - `https://api.universalmcp.app/mcp/stripe` · oauth sign-in · 100% up  
  Connect Stripe to ChatGPT, Claude & Copilot via Universal MCP. Per-person permissions.
- [Stripe MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/stripe) - `https://stripe.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted Stripe MCP server for Claude, ChatGPT and Cursor, with each action switched per account.

More, ranked live: [Stripe MCP servers](https://contextdog.com/t/stripe)

### Payments

- [Payments AI MCP](https://contextdog.com/s/ai.payments.mor/payments-ai-mcp) - `https://mor.payments.ai/api/mcp` · oauth sign-in · 100% up  
  Launch products and branded checkouts on Payments AI, the Merchant of Record for AI-built apps.
- [Lunium — Brazilian PIX and stablecoin payments](https://contextdog.com/s/com.luniumpay/pix-brazilian-payments) - `https://api.luniumpay.com/mcp` · no sign-in · 100% up · ~9,800 tokens  
  Accept Pix in Brazil and settle in USDT/USDC; pay Pix with crypto; verify a Pix with no API key.
- [Focxle (retired listing): see com.focxle/b2b-agent-negotiation-governance](https://contextdog.com/s/com.focxle/agent-payments-virtual-cards) - `https://focxle.com/api/v1/mcp/cards` · no sign-in · 100% up · ~3,600 tokens  
  Retired: Focxle no longer issues cards. Use com.focxle/b2b-agent-negotiation-governance.

More, ranked live: [Payments MCP servers](https://contextdog.com/t/payments)

### Shopify

- [HasData Shopify](https://contextdog.com/s/com.hasdata/shopify) - `https://mcp.hasdata.com/mcp?apis=shopify` · no sign-in · 100% up · ~570 tokens  
  The public product catalogue and collections of any Shopify storefront, as structured JSON.
- [Shopify (Sprites)](https://contextdog.com/s/ai.sprites/shopify) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  Read Shopify orders by channel and manage products, pages and blog posts, with approvals.
- [Moltline Shopify Prep](https://contextdog.com/s/com.moltlinestudio/shopify) - `https://mcp.moltlinestudio.com/shopify` · no sign-in · 100% up · ~2,400 tokens  
  Check a product CSV, handles, variant matrices and metafield keys. All 6 free.

More, ranked live: [Shopify MCP servers](https://contextdog.com/t/shopify)

### E-commerce

- [Universal E-Commerce Product Scraper: Any Online Store](https://contextdog.com/s/io.github.jvondev/ecommerce-scraper-mcp) - `https://jvon--ecommerce-universal-scraper.apify.actor/mcp` · api key or token · 100% up  
  MCP server for storefront platform detection and normalized product catalog extraction via Apify.
- [NovaCopilot E-commerce & digital retail](https://contextdog.com/s/com.exploreworldai.legal/novacopilot-ecommerce) - `https://legal.exploreworldai.com/api/public/mcp/ecommerce` · no sign-in · 100% up · ~560 tokens  
  Deterministic e-commerce compliance: obligations, risks, sanctions and actions.
- [Universal E-Commerce Price & Stock Monitor](https://contextdog.com/s/io.github.epinto1000-a11y/universal-ecommerce-price-stock-monitor) - `https://eurocomply-data--universal-ecommerce-price-stock-monitor.apify.actor/mcp` · api key or token · 100% up  
  Monitor product prices, discounts, and stock availability via Shopify JSON and Schema.org.

More, ranked live: [E-commerce MCP servers](https://contextdog.com/t/ecommerce)

### HubSpot

- [HubSpot (Universal MCP)](https://contextdog.com/s/app.universalmcp/hubspot) - `https://api.universalmcp.app/mcp/hubspot` · oauth sign-in · 100% up  
  Connect HubSpot to ChatGPT, Claude & Copilot via Universal MCP. Per-person permissions.
- [Pronova Sales for HubSpot](https://contextdog.com/s/com.pronovahq/pronova-sales-hubspot) - `https://mcp.pronovahq.com/mcp` · oauth sign-in · 100% up  
  Sales-rep jobs on your HubSpot CRM: daily brief, triage, call prep, forecast. Writes need approval.
- [HubSpot MCP by AdPlug](https://contextdog.com/s/io.github.danielpopamd/hubspot-mcp) - `https://api.adplug.app/mcp/hubspot` · oauth sign-in · 100% up  
  HubSpot MCP server: 9 tools, every client portal on one connector. Writes preview first.

More, ranked live: [HubSpot MCP servers](https://contextdog.com/t/hubspot)

### Salesforce

- [Cirra AI Salesforce Admin MCP Server](https://contextdog.com/s/ai.cirra/salesforce-mcp) - `https://mcp.cirra.ai/sfdc/mcp` · oauth sign-in · 100% up  
  Comprehensive Salesforce administration and management
- [Salesforce (Universal MCP)](https://contextdog.com/s/app.universalmcp/salesforce) - `https://api.universalmcp.app/mcp/salesforce` · oauth sign-in · 100% up  
  Connect Salesforce to ChatGPT, Claude & Copilot via Universal MCP. Per-person permissions.
- [Serpent Salesforce Devops](https://contextdog.com/s/cloud.serpent/salesforce-devops) - `https://mcp.serpent.cloud/mcp` · oauth sign-in · 100% up  
  Plan Salesforce deploys, open pull requests and trigger pipelines from your AI client.

More, ranked live: [Salesforce MCP servers](https://contextdog.com/t/salesforce)

### CRM

- [Conecto CRM](https://contextdog.com/s/chat.conecto/crm) - `https://api.conecto.chat/mcp/crm` · no sign-in · 100% up · ~16,000 tokens  
  Contacts, companies and deals, with every email, call and meeting on one record. Pay per action.
- [Obriym CRM](https://contextdog.com/s/com.obriym-crm/mcp) - `https://obriym-crm.com/api/mcp` · no sign-in · 100% up · ~120,000 tokens  
  Operate Obriym CRM from your AI assistant: leads, deals, orders, catalog, stock, marketplaces.
- [Sidetrip demo: Less Annoying CRM](https://contextdog.com/s/ai.sidetrip.connect/lacrm) - `https://demo-lacrm.sidetrip.ai/mcp` · no sign-in · 100% up · ~380 tokens  
  Unofficial read-only CRM demo on a seeded sample account. Built by Sidetrip Connect.

More, ranked live: [CRM MCP servers](https://contextdog.com/t/crm)

### Zendesk

- [Zendesk Migration (ClonePartner Express)](https://contextdog.com/s/com.clonepartner/zendesk-migration) - `https://zendesk.clonepartner.com/mcp` · oauth sign-in · 100% up  
  Move tickets into Zendesk from Freshdesk, Intercom, Help Scout and 13 more. Free sample first.
- [Swifteq MCP Server for Zendesk](https://contextdog.com/s/com.swifteq/zendesk-mcp-server) - `https://mcp.swifteq.com/api/mcp/mcp` · oauth sign-in · 100% up  
  Connect Claude, ChatGPT or any AI assistant to Zendesk tickets, CSAT, macros and Help Center.
- [Zendesk API (unofficial)](https://contextdog.com/s/dev.octri/zendesk) - `https://api.octri.dev/api/v1/public/mcp/6b1341f0f46df82da963978e/mcp` · oauth sign-in · 100% up  
  Unofficial. All 693 Zendesk API operations as tools, with approval prompts. By Octri.

More, ranked live: [Zendesk MCP servers](https://contextdog.com/t/zendesk)

### Intercom

- [Intercom Migration (ClonePartner Express)](https://contextdog.com/s/com.clonepartner/intercom-migration) - `https://intercom.clonepartner.com/mcp` · oauth sign-in · 100% up  
  Move tickets into Intercom from Zendesk, Freshdesk, Help Scout and 13 more. Free sample first.
- [Intercom API (unofficial)](https://contextdog.com/s/dev.octri/intercom) - `https://api.octri.dev/api/v1/public/mcp/6ad274c365b8be2f383b5b0f/mcp` · oauth sign-in · 100% up  
  Unofficial. All 258 Intercom API operations as tools, with approval prompts. By Octri.

More, ranked live: [Intercom MCP servers](https://contextdog.com/t/intercom)

### Customer support


More, ranked live: [Customer support MCP servers](https://contextdog.com/t/customer-support)

### QuickBooks

- [DeepLedger for QuickBooks Desktop](https://contextdog.com/s/ai.deepledger/quickbooks-desktop) - `https://mcp.deepledger.ai/quickbooks-desktop/mcp` · oauth sign-in · 100% up  
  Connect QuickBooks Desktop to Claude, ChatGPT, Grok: bills, invoices, payments, journals and reports
- [DeepLedger for QuickBooks Online](https://contextdog.com/s/ai.deepledger/quickbooks-online) - `https://mcp.deepledger.ai/quickbooks-online/mcp` · oauth sign-in · 100% up  
  Connect QuickBooks Online to Claude, ChatGPT, Grok: bills, expenses, invoices, journals and reports
- [Logistify for QuickBooks Desktop](https://contextdog.com/s/ai.logistify/quickbooks-desktop) - `https://mcp.logistify.ai/quickbooks-desktop/mcp` · oauth sign-in · 100% up  
  Read QuickBooks Desktop data; after your yes, create sales orders and approve PO dates and payments

More, ranked live: [QuickBooks MCP servers](https://contextdog.com/t/quickbooks)

### Xero

- [DeepLedger for Xero](https://contextdog.com/s/ai.deepledger/xero) - `https://mcp.deepledger.ai/xero/mcp` · oauth sign-in · 100% up  
  Connect Xero to Claude, ChatGPT, Grok: record bills, expenses, invoices, payments, journals, reports
- [Xero (Universal MCP)](https://contextdog.com/s/app.universalmcp/xero) - `https://api.universalmcp.app/mcp/xero` · oauth sign-in · 100% up  
  Connect Xero to ChatGPT, Claude & Copilot via Universal MCP. Per-person permissions.
- [Kipper for Xero](https://contextdog.com/s/com.kipper/xero) - `https://mcp.kipper.com/xero/mcp` · oauth sign-in · 100% up  
  Read-only by architecture: ask AI about your Xero data, across multiple entities at once.

More, ranked live: [Xero MCP servers](https://contextdog.com/t/xero)

### Accounting

- [DIY Accounting Submit](https://contextdog.com/s/io.github.diy-accounting-uk/diya-submit) - `https://submit.diyaccounting.co.uk/mcp` · no sign-in · 100% up · ~23,000 tokens  
  Keeps DIYA-GL books, works out VAT, accounts and CT600 figures, links the forms. Files no return.
- [Ha2ah Accounting](https://contextdog.com/s/io.github.aihlp/ha2ah-accounting) - `https://api.ha2ah.com/accounting/mcp` · no sign-in · 100% up · ~4,200 tokens  
  accounting on ha2ah.com: 3E Accounting Pte Ltd, Accounting, Harvest Accounting, Just Accounting…
- [aus-accounting-mcp](https://contextdog.com/s/io.github.ryanduguid/aus-accounting) - `https://duguid.com.au/mcp` · no sign-in · 100% up · ~4,100 tokens  
  Keyless hosted HTTP calculators and local stdio server with 179 worksheet kinds. Not advice.

More, ranked live: [Accounting MCP servers](https://contextdog.com/t/accounting)

### Invoices

- [Conecto Invoices](https://contextdog.com/s/chat.conecto/invoices) - `https://api.conecto.chat/mcp/invoices` · no sign-in · 100% up · ~18,000 tokens  
  Quotes and invoices numbered without gaps, sent as PDFs, paid online. Pay per action.
- [Supplier Invoice Tool](https://contextdog.com/s/io.github.Nero-Engine/supplier-invoice-tool) - `https://supplier-invoice-tool.nerolabs.workers.dev/mcp` · no sign-in · 100% up · ~1,900 tokens  
  Supplier invoices to draft Xero bills per job, for UK trades' AI assistants (test mode)
- [Invoice by Ouroboros Apps](https://contextdog.com/s/io.github.LAHutchins91/invoice) - `https://invoice.ouroborosapps.com/mcp` · no sign-in · 100% up · ~2,300 tokens  
  Freelance invoice line items, rates, due dates, and late terms for AI assistants

More, ranked live: [Invoices MCP servers](https://contextdog.com/t/invoices)

### Mailchimp

- [Space Monkey Mailchimp Dashboard](https://contextdog.com/s/com.igods/space-monkey) - `https://spacemonkey.igods.com/_api/public/v1/mcp` · no sign-in · 100% up · ~13,000 tokens  
  Mailchimp engagement intelligence for AI agents: campaign analytics and audience insights.
- [Mailchimp MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/mailchimp) - `https://mailchimp.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted Mailchimp MCP server for Claude, ChatGPT and Cursor, with each action switched per account.
- [Mailchimp MCP by usefulapi](https://contextdog.com/s/io.usefulapi/mailchimp) - `https://mailchimp.usefulapi.io/mcp` · no sign-in · 100% up  
  Read audiences, members, campaigns and reports; add, update, tag and archive subscribers.

More, ranked live: [Mailchimp MCP servers](https://contextdog.com/t/mailchimp)

### Twilio

- [Twilio API (unofficial)](https://contextdog.com/s/dev.octri/twilio) - `https://api.octri.dev/api/v1/public/mcp/6ad23c4665b8be2f3839ad6b/mcp` · oauth sign-in · 100% up  
  Unofficial. All 197 Twilio API operations as tools, with approval prompts. By Octri.
- [Twilio Jobs API | HTF Agentic](https://contextdog.com/s/io.github.apifymcpfactory-droid/twilio-jobs-api) - `https://mcp.apify.com?tools=apifmcpfactory/twilio-jobs-api` · api key or token · 100% up  
  Collect Twilio job listings as JSON or CSV, with change detection and hiring reports.

More, ranked live: [Twilio MCP servers](https://contextdog.com/t/twilio)

### SMS

- [SMS and WhatsApp Messaging](https://contextdog.com/s/dev.hatchloop/sms-whatsapp-messaging) - `https://hatchloop.dev/mcp/sms-whatsapp-messaging` · no sign-in · 100% up · ~2,200 tokens  
  Send WhatsApp, SMS, email or voice to a business with the compliance gate enforced.
- [Przypominamy.com SMS](https://contextdog.com/s/io.github.pawelmamcarz/przypominamy) - `https://mcp.przypominamy.com/mcp` · no sign-in · 100% up · ~7,600 tokens  
  Polish SMS & voice gateway for AI agents: send SMS/TTS, pricing, buy credits, contacts, reports.
- [SMS Vert Pro](https://contextdog.com/s/com.smsvertpro/mcp) - `https://www.smsvertpro.com/mcp/` · no sign-in · 100% up · ~2,100 tokens  
  French SMS platform for AI agents: bulk & scheduled SMS, OTP, delivery reports, replies, STOP list.

More, ranked live: [SMS MCP servers](https://contextdog.com/t/sms)

### WhatsApp

- [Turbo Notify: WhatsApp for AI agents](https://contextdog.com/s/com.turbonotify/whatsapp) - `https://mcp.turbonotify.com` · no sign-in · 100% up · ~22,000 tokens  
  Your AI agent answers customers, sends reminders and reads groups on your own WhatsApp number.
- [Supergreen WhatsApp](https://contextdog.com/s/cc.supergreen/whatsapp) - `https://api.supergreen.cc/mcp` · no sign-in · 100% up · ~2,400 tokens  
  Hosted WhatsApp MCP server for AI agents — read, search, send messages, media, polls, and groups.
- [WhatsApp Data API](https://contextdog.com/s/com.checkleaked/whatsapp-data) - `https://whatsapp-mcp.checkleaked.com/mcp` · no sign-in · 100% up · ~4,500 tokens  
  WhatsApp number lookup, profiles, business data and OSINT. Pay per call in USDC (x402) or use a key.

More, ranked live: [WhatsApp MCP servers](https://contextdog.com/t/whatsapp)

### Telegram

- [Statiko — Telegram trends & channel analytics](https://contextdog.com/s/io.statiko/telegram) - `https://mcp.statiko.io/mcp` · no sign-in · 100% up · ~2,500 tokens  
  Live Telegram data: trending topics, channel profiles & metrics, post history incl. edits/deletions.
- [tgden — Telegram catalog & search](https://contextdog.com/s/io.github.JustJuice55/telegram-catalog) - `https://tgden.com/api/mcp` · no sign-in · 100% up · ~1,300 tokens  
  Search 1.7M+ Telegram channels, 250k+ chats, 228k+ bots, and what chats ask for. No key, no install.
- [Fast MCP Telegram](https://contextdog.com/s/io.github.leshchenko1979/fast-mcp-telegram) - `https://tg-mcp.l1979.ru/v1/mcp` · no sign-in · 100% up · ~4,600 tokens  
  Multi-tenant Telegram gateway for AI agents — HTTP+stdio, 8 tools, MTProto User API

More, ranked live: [Telegram MCP servers](https://contextdog.com/t/telegram)

### Marketing

- [AfterLaunch: the growth agent for your product](https://contextdog.com/s/io.afterlaunch/agentic-growth-marketing) - `https://afterlaunch.io/api/mcp` · no sign-in · 100% up · ~13,000 tokens  
  See what AI search says about your product, keep the record of what shipped, get the next move.
- [Probative legal-marketing data](https://contextdog.com/s/com.probativegrowth/legal-marketing-data) - `https://probativegrowth.com/mcp` · no sign-in · 100% up · ~5,300 tokens  
  Open US legal-marketing datasets with sources and DOIs, one server per dataset. CC BY 4.0.

More, ranked live: [Marketing MCP servers](https://contextdog.com/t/marketing)

### SEO

- [SEO by Sprites](https://contextdog.com/s/ai.sprites/seo) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  SEO for AI agents: keyword research, posts written into your CMS, page edits with approval.
- [Pylon SEO](https://contextdog.com/s/io.pylonseo/pylon-seo) - `https://api.pylonseo.io/mcp` · no sign-in · 100% up · ~3,000 tokens  
  Audit, rank-track and analyze SEO for sites via an authenticated MCP server.
- [budgetSEO](https://contextdog.com/s/ai.budgetseo/budget-seo-mcp) - `https://www.budgetseo.ai/api/mcp` · no sign-in · 100% up · ~3,300 tokens  
  Affordable SEO & GEO data: rank tracking, keywords, competitors, AI visibility.

More, ranked live: [SEO MCP servers](https://contextdog.com/t/seo)

### Google Analytics

- [Google Analytics (unofficial)](https://contextdog.com/s/com.safe-mcp/google-analytics-unofficial) - `https://api.safe-mcp.com/mcp` · no sign-in · 100% up · ~5,600 tokens  
  Connect Google Analytics to ChatGPT. Query GA4 data in plain English and get instant insights.
- [Google Analytics 4 (Sprites)](https://contextdog.com/s/ai.sprites/google-analytics) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  Ask GA4 about sessions, conversions and revenue by channel from your AI client.
- [Google Analytics by Loopthink](https://contextdog.com/s/ai.loopthink/google-analytics) - `https://mcp.eu.loopthink.ai/chatgpt/google-analytics` · api key or token · 100% up  
  Ask Google Analytics 4 in plain language: sessions, traffic sources and conversions. Read-only.

More, ranked live: [Google Analytics MCP servers](https://contextdog.com/t/google-analytics)

### Web analytics

- [Web Analytics](https://contextdog.com/s/ai.b77/web-analytics) - `https://web-analytics.b77.ai/mcp` · oauth sign-in · 100% up  
  Ask about your website traffic in chat.
- [StepMetrics Web Analytics](https://contextdog.com/s/co.stepmetrics/analytics) - `https://app.stepmetrics.co/mcp` · oauth sign-in · 100% up  
  Ask about your website traffic, funnels, SEO and AI agent costs. Sign in with OAuth, no key paste.

More, ranked live: [Web analytics MCP servers](https://contextdog.com/t/analytics)

### Google Ads

- [Google Ads (Sprites)](https://contextdog.com/s/ai.sprites/google-ads) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  Read and change Google Ads campaigns, keywords and budgets. Every change waits for your approval.
- [ADS MCP](https://contextdog.com/s/io.github.anderseen-digital/google-ads-mcp) - `https://www.adsmcp.net/mcp.ashx` · no sign-in · 100% up · ~17,000 tokens  
  Google Ads, Search Console and GA4 for Claude and ChatGPT. Build and manage campaigns by chat.
- [Google Ads Transparency Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper) - `https://pom-data-api.pomlabs.workers.dev/mcp/google-ads` · no sign-in · 100% up · ~17,000 tokens  
  Ads any advertiser runs on Google (Search, YouTube, Display) by advertiser or domain (Trawlyard)

More, ranked live: [Google Ads MCP servers](https://contextdog.com/t/google-ads)

### Meta Ads

- [Meta Ads MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/facebook-ads) - `https://facebook-ads.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted Meta Ads MCP server for Claude, ChatGPT and Cursor, with each action switched per account.
- [Meta Ads (Sprites)](https://contextdog.com/s/ai.sprites/meta-ads) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  Read and change Meta (Facebook, Instagram) ads, budgets and audiences, with approval cards.
- [Meta Ads](https://contextdog.com/s/click.myagents/meta-ads) - `https://meta-ads.mcp.myagents.click/mcp` · oauth sign-in · 100% up  
  Spend, campaigns, ad sets and ads on Facebook and Instagram; pause and adjust with approval

More, ranked live: [Meta Ads MCP servers](https://contextdog.com/t/meta-ads)

### LinkedIn

- [LinkedIn Ads (Sprites)](https://contextdog.com/s/ai.sprites/linkedin-ads) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  Run LinkedIn Ads: campaigns, ABM audiences and cost forecasts. Changes wait for approval.
- [Flux LinkedIn MCP](https://contextdog.com/s/app.fluxgraph/linkedin) - `https://www.fluxgraph.app/mcp` · no sign-in · 100% up · ~21,000 tokens  
  LinkedIn intelligence: post analytics and research for public profiles and company pages.
- [Getcleed Linkedin Buying Signals](https://contextdog.com/s/com.getcleed/linkedin-buying-signals) - `https://www.getcleed.com/api/mcp` · no sign-in · 100% up · ~6,600 tokens  
  Find B2B prospects showing buying signals on LinkedIn and draft the outreach.

More, ranked live: [LinkedIn MCP servers](https://contextdog.com/t/linkedin)

### X (Twitter)

- [Jojapi X Twitter](https://contextdog.com/s/com.jojapi/x-twitter) - `https://mcp.jojapi.com/x` · no sign-in · 100% up · ~16,000 tokens  
  X (twitter): x, xapi, Twitter, twitter api, twitters ,tweets, tw, twttr, FollowerIds, friendsIds.
- [Jojapi Twitter](https://contextdog.com/s/com.jojapi/twitter) - `https://mcp.jojapi.com/twitter` · no sign-in · 100% up · ~4,100 tokens  
  X (formerly Twitter): X (formerly Twitter) public and private data API for search, posts (Tweets).
- [Twitter / X data for agents](https://contextdog.com/s/sh.fetcher.twitter/mcp) - `https://twitter.fetcher.sh/mcp` · no sign-in · 100% up · ~1,900 tokens  
  15 Twitter / X endpoints. Pay per call in USDC via x402.

More, ranked live: [X (Twitter) MCP servers](https://contextdog.com/t/twitter)

### Reddit

- [Reddit Ads (Sprites)](https://contextdog.com/s/ai.sprites/reddit-ads) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  Create and manage Reddit Ads campaigns by community and interest, with approvals.
- [Reddit data for agents](https://contextdog.com/s/sh.fetcher.reddit/mcp) - `https://reddit.fetcher.sh/mcp` · no sign-in · 100% up · ~2,000 tokens  
  15 Reddit endpoints. Pay per call in USDC via x402.
- [Apixstar Reddit](https://contextdog.com/s/com.apixstar/reddit) - `https://api.apixstar.com/mcp` · no sign-in · 100% up · ~590 tokens  
  Search public Reddit posts, browse subreddit feeds, and read posts, comments, and profiles.

More, ranked live: [Reddit MCP servers](https://contextdog.com/t/reddit)

### YouTube

- [YouTube data for agents](https://contextdog.com/s/sh.fetcher.youtube/mcp) - `https://youtube.fetcher.sh/mcp` · no sign-in · 100% up · ~2,200 tokens  
  15 YouTube endpoints. Pay per call in USDC via x402.
- [YouTube Transcript AI](https://contextdog.com/s/ai.youtube-transcript/youtube-transcript) - `https://youtube-transcript.ai/mcp` · no sign-in · 100% up · ~3,800 tokens  
  Read YouTube transcripts and search what people say across 425k videos. Free API key.
- [YouTube Transcript + YouTube Search MCP](https://contextdog.com/s/com.getyoutubetranscript/youtube-transcript-and-youtube-search) - `https://getyoutubetranscript.com/api/mcp` · no sign-in · 100% up · ~3,400 tokens  
  YouTube transcripts, search, channel browsing, and playlists for AI agents via MCP.

More, ranked live: [YouTube MCP servers](https://contextdog.com/t/youtube)

### Instagram

- [Jojapi Instagram Scraper](https://contextdog.com/s/com.jojapi/instagram-scraper) - `https://mcp.jojapi.com/instagram-scraper` · no sign-in · 100% up · ~3,800 tokens  
  Instagram Scraper: 🔥 Get a lot of information from Instagram consistently and quickly!.
- [Klupt Instagram API](https://contextdog.com/s/io.klupt/instagram) - `https://api.klupt.io/mcp` · no sign-in · 100% up · ~6,600 tokens  
  Instagram followers and following in real newest-first order, plus profiles, posts and reels.
- [Instagram data for agents](https://contextdog.com/s/sh.fetcher.instagram/mcp) - `https://instagram.fetcher.sh/mcp` · no sign-in · 100% up · ~2,100 tokens  
  16 Instagram endpoints. Pay per call in USDC via x402.

More, ranked live: [Instagram MCP servers](https://contextdog.com/t/instagram)

### TikTok

- [TikTok Ads (Sprites)](https://contextdog.com/s/ai.sprites/tiktok-ads) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  Read and manage TikTok Ads campaigns and reports from your AI client, with approvals.
- [TopTik — TikTok data](https://contextdog.com/s/app.toptik/tiktok) - `https://mcp.toptik.app/mcp` · no sign-in · 100% up · ~5,400 tokens  
  TikTok data for agents: videos, creators, comments, search, transcripts. 25 tools, pay per call.
- [Scraptik Tiktok](https://contextdog.com/s/com.scraptik/tiktok) - `https://mcp.scraptik.com/mcp` · no sign-in · 100% up · ~3,600 tokens  
  Unofficial TikTok API & scraper: creator analytics, video data, comments, search. x402, no API key.

More, ranked live: [TikTok MCP servers](https://contextdog.com/t/tiktok)

### Hiring and jobs

- [Job Listings & Hiring Signals MCP (Greenhouse, Ashby, Lever)](https://contextdog.com/s/io.github.Cetus-Lab/ats-jobs-hiring-signals-mcp) - `https://cetus--ats-jobs-hiring-signals-mcp.apify.actor/mcp` · api key or token · 100% up  
  Search 17,000+ live tech jobs by keyword across 114+ unicorns & Greenhouse, Ashby, Lever, Workable.
- [Unified 6-ATS Jobs, Salary & Hiring Intelligence MCP Server](https://contextdog.com/s/io.github.yun87457-web/ats-jobs-hiring-intel-mcp) - `https://spiky-closet--ats-jobs-hiring-intel.apify.actor/mcp` · api key or token · 100% up  
  6-ATS Go MCP (Ashby/Greenhouse/Lever/Workday/SmartRecruiters/BambooHR): salary & JD tech signals.
- [Company Signals: startup jobs & hiring data](https://contextdog.com/s/io.github.TikTop-Data/company-signals) - `https://redfoxscout--company-signals-mcp.apify.actor/mcp` · api key or token · 100% up  
  Search 260,000+ open jobs at 8,000+ companies, list any company's open roles live, detect its ATS.

More, ranked live: [Hiring and jobs MCP servers](https://contextdog.com/t/hiring)

### x402 payments

- [ScorpTech x402 API](https://contextdog.com/s/com.it.scorptech/x402) - `https://scorptech.it.com/api/x402/mcp` · no sign-in · 100% up · ~110,000 tokens  
  1,014 x402 pay-per-call tools, USDC on Solana or Base: web, security/OSINT, SEC data, Solana/EVM
- [OLEG x402 Audit Tools](https://contextdog.com/s/io.github.foredstudio/oleg-x402-tools) - `https://x402.fored.id/mcp` · no sign-in · 100% up · ~52,000 tokens  
  Remote x402 v2.60 & Tempo MPP Base USDC MCP: 366 paid Web3, DeFi, DNS/TLS, OpenAPI & DevSecOps APIs.
- [Apexfaucet Apex X402](https://contextdog.com/s/xyz.apexfaucet/apex-x402) - `https://apexfaucet.xyz/api/mcp` · no sign-in · 100% up · ~89,000 tokens  
  APEX x402: 455 MCP tools for agents - crypto alpha, token safety, web reads, chain data, bridge.

More, ranked live: [x402 payments MCP servers](https://contextdog.com/t/x402)

### Job search

- [Metaintro Job Search](https://contextdog.com/s/com.metaintro/job-search) - `https://www.metaintro.com/api/mcp/public` · no sign-in · 100% up · ~3,300 tokens  
  Search live jobs, read postings, and look up how employers hire and pay. Free, no sign-in.
- [WhatJobs Job Search](https://contextdog.com/s/com.whatjobs.mcp/job-search) - `https://mcp.whatjobs.com/mcp` · no sign-in · 100% up · ~4,000 tokens  
  Search live WhatJobs jobs, salaries and hiring companies in 58 countries from AI assistants.
- [Jobo Job Search](https://contextdog.com/s/world.jobo/job-search) - `https://jobs-mcp.jobo.world/mcp` · no sign-in · 100% up · ~3,800 tokens  
  Search a live index of millions of open jobs from employer career sites and 200+ ATS platforms.

More, ranked live: [Job search MCP servers](https://contextdog.com/t/job-search)

### Lead generation

- [Bizabee - AI Landing Page & Lead Generation](https://contextdog.com/s/com.bizabee/landing-page-builder) - `https://mcp.bizabee.com/mcp` · no sign-in · 100% up · ~1,000 tokens  
  Create professional landing pages from a single prompt, capture leads, and grow your business.
- [Themineworks Lead Generation MCP](https://contextdog.com/s/com.themineworks/lead-generation-mcp) - `https://themineworks--lead-generation-mcp.apify.actor/mcp` · api key or token · 100% up  
  B2B and local lead gen: verified emails, site contacts, Maps and Yellow Pages leads.
- [Leadbase | AI B2B Lead Generation](https://contextdog.com/s/io.leadbase/leadbase) - `https://www.leadbase.io/api/mcp` · oauth sign-in · 100% up  
  AI B2B lead generation: find matching companies and decision-makers. Start with 200 free credits.

More, ranked live: [Lead generation MCP servers](https://contextdog.com/t/lead-generation)

### Email verification

- [Email List Validation Email Verification](https://contextdog.com/s/com.emaillistvalidation/email-verification) - `https://app.emaillistvalidation.com/mcp` · no sign-in · 100% up · ~860 tokens  
  Verify emails (valid/invalid/risky/unknown): MX, SMTP, catch-all, disposable. Free agent key.
- [EmailVerifyFast](https://contextdog.com/s/com.emailverifyfast/email-verification) - `https://mcp.emailverifyfast.com/mcp` · no sign-in · 100% up · ~890 tokens  
  Verify email addresses and lists (valid, invalid, catch-all) with EmailVerifyFast.
- [Qualisend Email Verification](https://contextdog.com/s/com.qualisend/email-verification) - `https://app.qualisend.com/api/mcp` · no sign-in · 100% up · ~1,900 tokens  
  Verify email addresses and clean lists to improve deliverability and sender reputation.

More, ranked live: [Email verification MCP servers](https://contextdog.com/t/email-verification)

### E-signature

- [Conecto E-signature](https://contextdog.com/s/chat.conecto/e-signature) - `https://api.conecto.chat/mcp/esign` · no sign-in · 100% up · ~8,800 tokens  
  PDFs signed in the browser and sealed with a signing certificate. Pay per action.
- [Docuflex e-signature](https://contextdog.com/s/net.docuflex/esign) - `https://docuflex.net/mcp` · no sign-in · 100% up · ~2,400 tokens  
  E-signature envelopes on Docuflex: create, send, track, verify; US e-sign law lookup.
- [FreeSign — Free e-signature](https://contextdog.com/s/com.free-sign/signing) - `https://free-sign.com/mcp` · no sign-in · 100% up · ~850 tokens  
  Free e-signature for humans and AI agents — zero-document PDF signing from hashes only.

More, ranked live: [E-signature MCP servers](https://contextdog.com/t/e-signature)

### Sanctions screening

- [Sanctions Screening MCP Server](https://contextdog.com/s/io.github.cyanheads/sanctions-screening-mcp-server) - `https://sanctions-screening.caseyjhand.com/mcp` · no sign-in · 100% up · ~5,200 tokens  
  Screen eleven sanctions/export-control lists; resolve GLEIF entities offline. Screening aid.
- [UK Sanctions Screening MCP](https://contextdog.com/s/io.github.donniertf-hub/uk-sanctions-screen-mcp) - `https://uk-sanctions-screen-mcp.donniertf.workers.dev/mcp` · no sign-in · 100% up · ~1,400 tokens  
  Screen names vs the UK Sanctions List (FCDO/OFSI) plus OFAC crypto address checks.
- [MatchAudit Sanctions Screening](https://contextdog.com/s/io.matchaudit/sanctions-screening) - `https://matchaudit.io/mcp` · no sign-in · 100% up · ~1,500 tokens  
  Screen companies and people against EU, UN, UK, US sanctions lists. Explained matches, audit IDs.

More, ranked live: [Sanctions screening MCP servers](https://contextdog.com/t/sanctions-screening)

### Insurance

- [Delegance Commercial Insurance](https://contextdog.com/s/com.delegancebrokerage/insurance) - `https://portal.delegancebrokerage.com/api/mcp` · no sign-in · 100% up · ~13,000 tokens  
  Your company's commercial insurance: policies, coverage, certificates, quotes and claims.
- [Hutsenpiller Insurance: Manage Your Account or Compare Tennessee Quotes](https://contextdog.com/s/com.hutins.my/insurance-quotes) - `https://my.hutins.com/mcp` · no sign-in · 100% up · ~5,300 tokens  
  Clients: let your AI manage your Hutsenpiller account. Shoppers: compare TN auto, home, flood, life.
- [AI Agent Liability Insurance](https://contextdog.com/s/com.johalinsurancebrokers/ai-liability-insurance) - `https://johalinsurancebrokers.com/mcp` · no sign-in · 100% up · ~6,600 tokens  
  Quote AI agent liability insurance (Tech E&O + AI coverage) from a licensed US insurance broker.

More, ranked live: [Insurance MCP servers](https://contextdog.com/t/insurance)

### Tax

- [Simple Jacks California Software Tax](https://contextdog.com/s/ai.simplejacks/ca-software-tax) - `https://app.ca-software-tax.guides.simplejacks.ai/api/mcp` · no sign-in · 100% up · ~14,000 tokens  
  Review educational software-tax scenarios and create a buyer or seller workpaper.
- [Arc & Ledger Tax Tools](https://contextdog.com/s/io.github.Bgenc48/arc-ledger-tax-tools) - `https://mcp.arcandledger.com/mcp` · no sign-in · 100% up · ~11,000 tokens  
  Enrolled Agent tax tools: IRS notices, FBAR, LLC vs S-Corp, quarterly estimates & more.
- [Tax Compass — Japan tax rules by date](https://contextdog.com/s/com.cyclixagents/japan-tax-rules) - `https://tax.cyclixagents.com/mcp` · no sign-in · 100% up · ~8,400 tokens  
  Japan tax rules by date: invoice tax, tax rates, withholding, stamp duty, deadlines, rule changes

More, ranked live: [Tax MCP servers](https://contextdog.com/t/tax)

### Payroll

- [日本の給与・社会保険・労働法](https://contextdog.com/s/io.github.kishida-devil/jp-payroll-mcp) - `https://japan-payroll-api.tsumugi.workers.dev/mcp` · no sign-in · 100% up · ~16,000 tokens  
  Japan payroll & social insurance. 日本の給与計算・社会保険。47都道府県の料率、源泉所得税、割増賃金、有給、標準報酬月額の改定、最低賃金。根拠の条文つき。
- [LeaveSheet: Davis-Bacon wage rates and WH-347 certified payroll](https://contextdog.com/s/io.github.tresor4k/leavesheet-certified-payroll) - `https://app.tabletemplates.com/api/mcp` · no sign-in · 100% up · ~4,800 tokens  
  Read-only Davis-Bacon wage determination lookup, crew pay checks, fringe 6B, WH-347 payroll drafts.
- [台灣勞健保勞退試算](https://contextdog.com/s/io.github.supra126/taiwan-payroll) - `https://taiwan-payroll.simoko.workers.dev/mcp` · no sign-in · 100% up · ~3,400 tokens  
  台灣勞保、健保、勞退、職災與二代健保補充保費試算，含薪資扣繳、破月與勞保老年給付。資料取自主管機關公告，對官方範例逐位元驗證。

More, ranked live: [Payroll MCP servers](https://contextdog.com/t/payroll)

### Phone number lookup

- [Calmido Phone Number Lookup](https://contextdog.com/s/com.calmido/phone-number-lookup) - `https://www.calmido.com/api/mcp` · no sign-in · 100% up · ~880 tokens  
  Who is calling? Spam reports, a verdict and the business behind NL, BE and LU phone numbers.

More, ranked live: [Phone number lookup MCP servers](https://contextdog.com/t/phone-numbers)

### Amazon

- [Webotee Amazon Product Research MCP](https://contextdog.com/s/com.webotee/amazon-product-research-mcp) - `https://app.webotee.com/mcp` · no sign-in · 100% up · ~35,000 tokens  
  Amazon brand, seller, niche & buy-box intelligence inside your own Claude or ChatGPT.
- [Apiguru Amazon Data](https://contextdog.com/s/app.apiguru/amazon-data) - `https://mcp.apiguru.app/mcp` · no sign-in · 100% up · ~14,000 tokens  
  Live Amazon product, review, search, deal, offer/stock and seller data across 23 marketplaces.
- [Amazon MCP](https://contextdog.com/s/ai.wondel/amazon) - `https://mcp.wondel.ai/amazon/mcp` · no sign-in · 100% up · ~3,500 tokens  
  Amazon search in 22 country stores, cross-store price comparison, one product's offers, all in PLN.

More, ranked live: [Amazon MCP servers](https://contextdog.com/t/amazon)

### Company data

- [OnchainCheck Company Data](https://contextdog.com/s/io.github.lx1112/onchaincheck-company-data) - `https://onchaincheck.dev/mcp/company-data` · no sign-in · 100% up · ~5,900 tokens  
  Company enrichment, hiring trends, job postings, email finding, SEC filings. Pay per call (x402)
- [CNPJ Company Data - Lists, Lookup, Partners & Risk Dossier](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/cnpj-company-data) - `https://pom-data-api.pomlabs.workers.dev/mcp/cnpj-companies` · no sign-in · 100% up · ~9,500 tokens  
  Brazilian company data from the Receita Federal open files (Trawlyard)
- [Belgian company data (KBO + Peppol) by SBC International](https://contextdog.com/s/eu.sbc-international/belgian-company-data) - `https://mcp.sbc-international.eu/mcp` · no sign-in · 100% up · ~650 tokens  
  Free Belgian company lookup: KBO/BCE open data, enterprise number check and Peppol status.

More, ranked live: [Company data MCP servers](https://contextdog.com/t/company-data)

### Patents

- [Wysebridge Patent Bar Study](https://contextdog.com/s/com.wysebridge/patent-bar) - `https://wysebridge.com/mcp/patent-bar` · no sign-in · 100% up · ~1,300 tokens  
  Free USPTO Patent Bar study: released exam questions with model answers, MPEP search, study plans.
- [Patent PreCheck](https://contextdog.com/s/io.github.Patent-PreCheck/patent-precheck) - `https://patentprecheck.com/mcp` · no sign-in · 100% up · ~2,300 tokens  
  Keyless 12-tool patentability MCP: USPTO pillar scores, prior art, hosted at patentprecheck.com/mcp.
- [Dropwatchhq Patent Gap](https://contextdog.com/s/com.dropwatchhq/patent-gap) - `https://patentgap.dropwatchhq.com/mcp` · no sign-in · 100% up · ~440 tokens  
  Off-patent opportunity feed: expiring design patents, recall + supplier screened, for sellers.

More, ranked live: [Patents MCP servers](https://contextdog.com/t/patents)

### Restaurants

- [TableSpark Restaurants](https://contextdog.com/s/uk.tablespark/restaurants) - `https://mcp.tablespark.uk/mcp` · no sign-in · 100% up · ~2,700 tokens  
  Find UK independent restaurants, menus, hours and live tables; book or order on their own site.
- [LoafLoaf Toronto Restaurants](https://contextdog.com/s/com.loafloaf/toronto-restaurants) - `https://www.loafloaf.com/mcp` · no sign-in · 100% up · ~1,600 tokens  
  Toronto and GTA restaurant search, menus, CAD prices, hours, awards and reservation links.
- [Manjar da Villa · Restaurant in Lousã](https://contextdog.com/s/pt.manjardavilla/restaurant) - `https://manjardavilla.pt/mcp` · no sign-in · 100% up · ~450 tokens  
  Official menus, daily specials, hours and contacts. Restaurant in Lousã, Portugal. PT/EN.

More, ranked live: [Restaurants MCP servers](https://contextdog.com/t/restaurants)

### Events and tickets

- [SportsTix – sport events and tickets in Australia](https://contextdog.com/s/au.com.sportstix/events) - `https://sportstix.com.au/hs/serverless/mcp?brand=sportstix` · no sign-in · 100% up · ~350 tokens  
  Games and sport events on sale in Australia (AFL, NRL, cricket, tennis and more) and where to buy.
- [Ticker MCP: Event Ticket Market Data](https://contextdog.com/s/com.findticker/ticker) - `https://api.findticker.com/mcp` · oauth sign-in · 100% up  
  Ticket market data for brokers: completed sales by section and row, seat history, primary vs resale.

More, ranked live: [Events and tickets MCP servers](https://contextdog.com/t/event-tickets)

### PostHog

- [PostHog](https://contextdog.com/s/com.posthog/mcp) - `https://mcp.posthog.com/mcp` · oauth sign-in · 100% up  
  Query analytics, manage feature flags and experiments, and investigate errors in PostHog.
- [PostHog MCP Server](https://contextdog.com/s/io.github.PostHog/mcp) - `https://mcp.posthog.com/mcp` · oauth sign-in · 100% up  
  Official PostHog MCP Server for product analytics, feature flags, experiments, and more.
- [PostHog by Sprites](https://contextdog.com/s/ai.sprites/posthog) - `https://mcp.sprites.ai/mcp` · no sign-in · 100% up · ~54,000 tokens  
  PostHog for marketing agents: funnels and retention by campaign, beside the ad spend.

More, ranked live: [PostHog MCP servers](https://contextdog.com/t/posthog)

### Klaviyo

- [Klaviyo MCP by InsightfulPipe](https://contextdog.com/s/com.insightfulpipe/klaviyo) - `https://klaviyo.insightfulmcp.com/` · oauth sign-in · 100% up  
  Hosted Klaviyo MCP server for Claude, ChatGPT and Cursor, with each action switched per account.
- [Klaviyo MCP by usefulapi](https://contextdog.com/s/io.usefulapi/klaviyo) - `https://klaviyo.usefulapi.io/mcp` · no sign-in · 92% up  
  Read lists, profiles, campaigns and flows, and create lists or update profiles in Klaviyo.

More, ranked live: [Klaviyo MCP servers](https://contextdog.com/t/klaviyo)

### Etsy

- [FMF Tools Etsy Movers](https://contextdog.com/s/dev.workers.fmf-x402.etsy-movers/movers) - `https://etsy-movers.fmf-x402.workers.dev/mcp` · no sign-in · 100% up · ~300 tokens  
  Top 20 Etsy shops by sales acceleration from the FMF Tools Etsy Pulse panel.
- [Etsy Tags MCP](https://contextdog.com/s/io.github.comil27/etsy-tags-mcp) - `https://tagvault.rugscore.workers.dev/mcp` · no sign-in · 100% up · ~110 tokens  
  Etsy tag finder: long-tail tag ideas from live Google autocomplete. Remote MCP server.
- [Growtsy — free Etsy seller tools](https://contextdog.com/s/io.github.bostanyshop-rgb/growtsy) - `https://www.growtsy.com/api/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Etsy seller tools: pasted listing, title and tag checks, shop name rules, Etsy Help quotes, fees.

More, ranked live: [Etsy MCP servers](https://contextdog.com/t/etsy)

### eBay

- [eBay Sold Listings Scraper - Sold Prices, Dates & Price Stats](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/ebay-sold-listings) - `https://pom-data-api.pomlabs.workers.dev/mcp/ebay-sold` · no sign-in · 100% up · ~17,000 tokens  
  Get eBay sold (completed) listings by keyword: sold price, sold date, condition, shipping, auction
- [eBay MCP](https://contextdog.com/s/ai.wondel/ebay) - `https://mcp.wondel.ai/ebay/mcp` · no sign-in · 100% up · ~1,300 tokens  
  Search any eBay marketplace and fetch full item details for one listing.
- [L50 eBay Market Data](https://contextdog.com/s/io.github.lewisororke/l50-ebay-market) - `https://ebay.l50automation.com/mcp` · no sign-in · 100% up · ~150 tokens  
  Live eBay prices, sellers and profit for any keyword on 8 eBay sites. Pay per call with x402 USDC.

More, ranked live: [eBay MCP servers](https://contextdog.com/t/ebay)

### Facebook

- [Meta Social Technologies MCP](https://contextdog.com/s/io.github.facebook/devtools) - `https://mcp.facebook.com/devtools` · oauth sign-in · 100% up  
  Manage Meta apps: creation, configuration, webhooks, permissions, compliance, and App Review.
- [Facebook Page Posts Scraper - Reactions, Comments, Shares](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/facebook-page-posts-scraper) - `https://pom-data-api.pomlabs.workers.dev/mcp/facebook-posts` · no sign-in · 100% up · ~7,600 tokens  
  Get the public posts of any Facebook page: text, date, link, total reactions and each reaction
- [HasData Facebook](https://contextdog.com/s/com.hasdata/facebook) - `https://mcp.hasdata.com/mcp?apis=facebook` · no sign-in · 100% up · ~890 tokens  
  Public Facebook pages, profiles and Reels as JSON, with followers, contacts, posts and Reel views.

More, ranked live: [Facebook MCP servers](https://contextdog.com/t/facebook)

### Bluesky

- [Bluesky MCP Server](https://contextdog.com/s/io.github.cyanheads/bluesky-mcp-server) - `https://bluesky.caseyjhand.com/mcp` · no sign-in · 100% up · ~7,100 tokens  
  Search Bluesky posts and feeds; read profiles, threads, and trends. STDIO or Streamable HTTP.
- [Bluesky Keyword Alerts](https://contextdog.com/s/io.github.telemarkdigital-publisher/bluesky-keyword-alerts) - `https://telemark-apify-monitoring-mcp.katfu111111.workers.dev/bluesky` · no sign-in · 100% up · ~540 tokens  
  Search bounded public Bluesky keywords, handles, mentions, and hashtags.
- [Bluesky by 1Social](https://contextdog.com/s/dev.1social/bluesky) - `https://mcp.1social.dev/mcp/bluesky` · oauth sign-in · 100% up  
  Publish and schedule Bluesky posts and threads from your AI assistant.

More, ranked live: [Bluesky MCP servers](https://contextdog.com/t/bluesky)

### Substack

- [Substack in Print](https://contextdog.com/s/io.github.2016judea/substack-in-print) - `https://substack-magazine.vercel.app/mcp` · no sign-in · 100% up · ~4,000 tokens  
  Turn your Substack into a printed magazine, with a public-domain artist in residence for the plates
- [Substack Newsletter Archive, Posts & RSS Intel + MCP](https://contextdog.com/s/io.github.Mr-Wolf-Dev/substack-intel-mcp-server) - `https://mr-wolf-1--substack-intel-mcp-server.apify.actor/mcp` · api key or token · 100% up  
  Keyless HTTP-only Apify Actor & MCP Server for Substack archives, engagement metrics, and RSS.
- [Substack Newsletter, Posts & Engagement Intel](https://contextdog.com/s/io.github.caliberfoundry/substack-newsletter-posts-intel-mcp) - `https://caliberfoundry--substack-newsletter-posts-intel-mcp.apify.actor/mcp` · api key or token · 100% up  
  Extract Substack newsletter posts, paywall ratios & engagement across any publication.

More, ranked live: [Substack MCP servers](https://contextdog.com/t/substack)

### Ahrefs

- [Ahrefs](https://contextdog.com/s/com.ahrefs/mcp) - `https://api.ahrefs.com/mcp/mcp` · oauth sign-in · 100% up  
  Official Ahrefs MCP server. Access SEO data, including backlinks, keywords, and competitor research.
- [Ahrefs DR Studio](https://contextdog.com/s/com.ahrefsdr/mcp) - `https://ahrefsdr.com/mcp` · api key or token · 100% up  
  No need for a hundreds-of-dollars monthly subscription, and no Ahrefs API key of your own.
- [Jojapi Ahrefs](https://contextdog.com/s/com.jojapi/ahrefs) - `https://mcp.jojapi.com/ahrefs` · no sign-in · 100% up · ~1,200 tokens  
  Ahrefs: Ahrefs API: SEO powerhouse featuring keyword research, backlink analysis, and SERP tracking.

More, ranked live: [Ahrefs MCP servers](https://contextdog.com/t/ahrefs)

### Google Search Console

- [Free Google Search Console (GSC) & Bing Webmaster Tools](https://contextdog.com/s/com.crakseo/search-console) - `https://crakseo.com/mcp/search-console` · no sign-in · 100% up · ~1,500 tokens  
  Free Google Search Console MCP + Bing Webmaster Tools: queries, URL inspection, sitemaps.
- [SEOcluster.ai — Google Search Console SEO MCP Server](https://contextdog.com/s/ai.seocluster/mcp) - `https://seocluster.ai/api/mcp` · no sign-in · 100% up · ~3,800 tokens  
  Google Search Console page ownership, cannibalization checks, SEO briefs, Page Edits & GEO gate.
- [Google Search Console — MCPGrid](https://contextdog.com/s/io.mcpgrid/search-console) - `https://search-console.mcpgrid.io` · no sign-in · 100% up · ~230 tokens  
  Your own Google Search Console data in any agent — connect your account, see only your sites.

More, ranked live: [Google Search Console MCP servers](https://contextdog.com/t/google-search-console)

### Social media scheduling


More, ranked live: [Social media scheduling MCP servers](https://contextdog.com/t/social-media-scheduling)

### Influencer marketing

- [The Influencer AI](https://contextdog.com/s/ai.theinfluencer/the-influencer-ai) - `https://www.theinfluencer.ai/api/mcp` · oauth sign-in · 100% up  
  Create AI influencers and make their photos and talking videos, with the same face every time.
- [1stCollab](https://contextdog.com/s/com.1stcollab/influencers) - `https://mcp.1stcollab.com/mcp` · oauth sign-in · 100% up  
  Manage influencer campaigns, negotiations, contracts, and creator content on 1stCollab.
- [EPICSTARS — Influencer Campaigns](https://contextdog.com/s/com.epicstars/influencer-campaigns) - `https://mcp.epicstars.com/` · oauth sign-in · 100% up  
  Draft influencer campaign briefs, submit them for moderation and read creator applications.

More, ranked live: [Influencer marketing MCP servers](https://contextdog.com/t/influencers)

### Coupons and deals

- [CouponCheck by Papyras Coupons](https://contextdog.com/s/com.papyrascoupons/coupons) - `https://papyrascoupons.com/mcp` · no sign-in · 100% up · ~2,000 tokens  
  Live coupon codes for 9,500+ stores: conditions, end dates, verification and shopper reports.
- [CartMavo Coupons](https://contextdog.com/s/com.cartmavo/coupons) - `https://mcp.cartmavo.com/mcp` · no sign-in · 95% up · ~1,600 tokens  
  Coupon codes tested at real store checkouts for 2,000+ US stores. Find, check and compare codes.
- [DiscountHub - Deals & Promo Codes](https://contextdog.com/s/uz.discounthub/deals-and-coupons) - `https://mcp.discounthub.uz/mcp` · no sign-in · 100% up · ~1,600 tokens  
  Find real discounts, promo codes and online deals with DiscountHub MCP.

More, ranked live: [Coupons and deals MCP servers](https://contextdog.com/t/coupons)

### Trademarks

- [GleanMark USPTO Trademark Search](https://contextdog.com/s/com.gleanmark/trademark-search) - `https://gleanmark.com/mcp` · no sign-in · 100% up · ~37,000 tokens  
  USPTO trademark data: 14M+ marks, owners, Office Actions, TTAB cases. Public tools need no account.
- [Arcangel Trademark Search](https://contextdog.com/s/ai.arcangel/trademark-search) - `https://mcp.arcangel.ai/trademark` · no sign-in · 100% up · ~8,100 tokens  
  Check if a brand name is free as a US trademark, then start the application in chat.
- [MarkMesh](https://contextdog.com/s/com.markmesh/trademarks) - `https://markmesh.com/mcp` · no sign-in · 100% up · ~8,100 tokens  
  Trademark search, monitoring and conflict research across the world's major registers.

More, ranked live: [Trademarks MCP servers](https://contextdog.com/t/trademarks)

### Mortgage

- [FreeRateUpdate Mortgage & Home Equity Shopping](https://contextdog.com/s/com.freerateupdate/mortgage-home-equity) - `https://fru-api.freerateupdate.com/mcp` · no sign-in · 100% up · ~3,600 tokens  
  Mortgage and home equity rates, loan limits, lender HMDA and SEC figures, home values, news
- [HomeMortgageOnline mortgage tools](https://contextdog.com/s/com.homemortgageonline/mortgage-tools) - `https://homemortgageonline.com/mcp` · no sign-in · 100% up · ~1,900 tokens  
  Read-only mortgage calculators and the site's published rate snapshot.
- [Property Mortgage MCP](https://contextdog.com/s/io.github.foxdavidson/property-mortgage-mcp) - `https://mcp.foxdavidson.co.uk/mcp` · no sign-in · 100% up · ~7,300 tokens  
  Large-loan UK mortgage, buy-to-let and bridging tools from Fox Davidson (FCA FRN 1056214).

More, ranked live: [Mortgage MCP servers](https://contextdog.com/t/mortgage)

### Credit cards

- [CardPolo credit cards](https://contextdog.com/s/com.cardpolo/credit-cards) - `https://cardpolo.com/api/mcp` · no sign-in · 100% up · ~1,300 tokens  
  Credit card fees, rewards, lounge rules and dated rule changes for India, US, UK/Europe and UAE.
- [CardCurator MCP — Credit Card, Points & Award Travel Decisions](https://contextdog.com/s/io.github.elimarvin99/cardcurator-mcp) - `https://cardcurator.ai/mcp` · no sign-in · 100% up · ~2,000 tokens  
  Credit card, points and award travel decisions — which card to get, use, or keep.
- [MaxWorth Credit Card Benefits](https://contextdog.com/s/app.maxworth/maxworth-public) - `https://mcp-public.maxworth.app/mcp` · no sign-in · 100% up · ~1,600 tokens  
  US credit card data: annual fees, credit card credits, earn rates, offers and cashback portal rates.

More, ranked live: [Credit cards MCP servers](https://contextdog.com/t/credit-cards)

### Personal finance

- [Senaro Personal Finance](https://contextdog.com/s/ai.senaro/personal-finance) - `https://mcp.senaro.ai/mcp` · no sign-in · 100% up · ~26,000 tokens  
  Credit card payoff, mortgages, refinancing, 401(k), rent vs buy. Every rule and default is cited.
- [Cove — Personal Finance](https://contextdog.com/s/ai.usecove/cove) - `https://api.usecove.ai/mcp` · oauth sign-in · 100% up  
  Read-only access to your Cove finances: accounts, spending, transactions and recurring bills.
- [Broc — Personal Finance, Bank CSV, Budget & Savings (Clara & Clive)](https://contextdog.com/s/fi.broc/personal-finance-bank-csv-budget-ireland) - `https://mcp.broc.fi/mcp` · no sign-in · 100% up · ~5,600 tokens  
  Audit bank CSVs, map Sankey cash flows, compare Irish bills & run 8 Broc Data Lab calculators.

More, ranked live: [Personal finance MCP servers](https://contextdog.com/t/personal-finance)

### Startup funding

- [Ha2ah Startup Funding](https://contextdog.com/s/io.github.aihlp/ha2ah-startup-funding) - `https://api.ha2ah.com/startup-funding/mcp` · no sign-in · 100% up · ~4,300 tokens  
  startup-funding on ha2ah.com: Accelerating Asia, AngelCentral, BANSEA, Betatron Venture Group…
- [VCbacked Startup Funding](https://contextdog.com/s/co.vcbacked/startup-funding) - `https://app.vcbacked.co/api/mcp/companies` · no sign-in · 100% up · ~590 tokens  
  Recently funded startups: rounds, amounts, investors, founders and contact details.
- [SEC EDGAR Form D Startup Funding & Form 4 Insiders MCP](https://contextdog.com/s/io.github.Cetus-Lab/sec-edgar-startup-funding-mcp) - `https://cetus--sec-edgar-startup-funding-insiders-mcp.apify.actor/mcp` · api key or token · 100% up  
  Track US startup Form D VC funding rounds, executive officers & Form 4 insider equity trades.

More, ranked live: [Startup funding MCP servers](https://contextdog.com/t/startup-funding)

### Company financials

- [Polish Company Financials](https://contextdog.com/s/io.github.ContentWriterco/polish-company-financials) - `https://compabase.com/api/mcp/financials` · no sign-in · 100% up · ~4,300 tokens  
  Polish company financial statements for AI agents: revenue, profit, assets, rankings, benchmarks.
- [US Company Financials (SEC XBRL) MCP](https://contextdog.com/s/io.github.donniertf-hub/us-company-financials-mcp) - `https://us-company-financials-mcp.donniertf.workers.dev/mcp` · no sign-in · 100% up · ~270 tokens  
  Revenue, profit, cash, debt and EPS for any US-listed company straight from SEC XBRL filings.

More, ranked live: [Company financials MCP servers](https://contextdog.com/t/company-financials)

### Court cases

- [Court cases, citations, judges and dockets, AgentNative data exchange](https://contextdog.com/s/com.cazimedia.agentnative/court-cases-citations-judges-dockets-data) - `https://agentnative.dennery.ai/mcp/courts` · no sign-in · 100% up · ~310 tokens  
  Search court cases, follow citations, see dispositions, judges and dockets. Query fee.
- [Malaysia Company Registry & Court Cases](https://contextdog.com/s/io.github.TheCompanyAtlas/malaysia-company-court) - `https://thecompanyatlas.com/mcp/malaysia` · oauth sign-in · 100% up  
  Malaysian company search by name and SSM number, linked to court cases and their parties.

More, ranked live: [Court cases MCP servers](https://contextdog.com/t/court-cases)

### Regulations

- [Regulations.ai — Global AI Law Tracker](https://contextdog.com/s/ai.regulations/regulations-ai) - `https://regulations.ai/api/mcp/v1` · no sign-in · 100% up · ~1,300 tokens  
  AI laws worldwide: status, dates, sources, enforcement, glossary, and model rules (not law). No key.
- [Federal Regulations MCP Server](https://contextdog.com/s/io.github.cyanheads/federal-regulations-mcp-server) - `https://federal-regulations.caseyjhand.com/mcp` · no sign-in · 100% up · ~9,300 tokens  
  Search and trace US federal rules across the Federal Register, eCFR, and Regulations.gov.
- [Indian Cyber Regulation Register (BitScore)](https://contextdog.com/s/io.github.nimitt-IN/india-cyber-regulations) - `https://www.bitscore.in/mcp` · no sign-in · 100% up · ~3,100 tokens  
  Indian cyber regulation register and incident-reporting deadlines (India, US, EU), read at source.

More, ranked live: [Regulations MCP servers](https://contextdog.com/t/regulations)

### Visa requirements

- [Visa Developer Center MCP Server](https://contextdog.com/s/com.visa.developer/vdp) - `https://developer.visa.com/mcp` · oauth sign-in · 100% up  
  Search Visa Developer docs and retrieve OpenAPI specs for Visa product APIs to build integrations.
- [Jojapi Visa Requirements](https://contextdog.com/s/com.jojapi/visa-requirements) - `https://mcp.jojapi.com/visa-requirements` · no sign-in · 100% up · ~620 tokens  
  Visa Requirements: Most up-to-date visa requirements with color-coded status indicators covers 200.
- [Tern Australian Visa Information](https://contextdog.com/s/com.ternvisa/australian-visas) - `https://ternvisa.com/mcp` · no sign-in · 100% up · ~1,300 tokens  
  Sourced Australian visa data: processing times, charges, 462 caps, 88-day postcodes, policy updates

More, ranked live: [Visa requirements MCP servers](https://contextdog.com/t/visa)

### Immigration

- [Inmigreat: U.S. immigration court and USCIS data](https://contextdog.com/s/com.inmigreat/immigration-data) - `https://mcp.inmigreat.com/mcp` · no sign-in · 100% up · ~1,800 tokens  
  Immigration judges and courts (EOIR), USCIS stats by form and field office, TPS. Read-only.
- [MAK Immigration Source Guide](https://contextdog.com/s/io.github.makimmigration/mak-immigration-source-guide) - `https://mak-public-rcic-mcp.vercel.app/mcp` · no sign-in · 100% up · ~2,200 tokens  
  Canadian immigration source guide by MAK Canadian Immigration Services (RCICs R709592, R710149)
- [ImmigrationLayer](https://contextdog.com/s/com.immigrationlayer/immigration-mcp) - `https://immigrationlayer.com/mcp` · no sign-in · 100% up · ~3,800 tokens  
  USCIS fees, processing times, form editions, alerts, and the Visa Bulletin. Not legal advice.

More, ranked live: [Immigration MCP servers](https://contextdog.com/t/immigration)

## Data and knowledge

### Web search

- [Web Search & Data API](https://contextdog.com/s/xyz.kadec0/web-search-data-api) - `https://api.kadec0.xyz/mcp` · no sign-in · 100% up · ~5,200 tokens  
  Web search, scraping, Google Trends and data lookups. Paid per call in USDC on Base via x402.
- [Multi-Engine Web Search](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/multi-engine-web-search) - `https://pom-data-api.pomlabs.workers.dev/mcp/web-search` · no sign-in · 100% up · ~17,000 tokens  
  Google, Bing, Yahoo, DuckDuckGo and Brave results in one call, plus AI answers (Trawlyard)
- [Jojapi Google Web Search](https://contextdog.com/s/com.jojapi/google-web-search) - `https://mcp.jojapi.com/google-web-search` · no sign-in · 100% up · ~840 tokens  
  Google Web Search: Google Web Search API. Search the world’s information, including webpages.

More, ranked live: [Web search MCP servers](https://contextdog.com/t/web-search)

### Web scraping

- [Diogenes Web Extraction & Markdown Engine MCP](https://contextdog.com/s/io.github.stand-out-of-my-sun/diogenes-web-scraping-engine-mcp) - `https://diogenesgateway.com/mcp/web-scraping-engine` · no sign-in · 100% up · ~3,600 tokens  
  High-performance web extraction, readability markdown compiler, and metadata parser.
- [AgentAPIHub — Unified AI Agent Data & Action API Hub (75+ Tools, MCP & x402)](https://contextdog.com/s/ai.agentapigate/google-serp-web-scraping-domain-search-mcp) - `https://mcp.agentapigate.ai/mcp` · no sign-in · 100% up · ~1,800 tokens  
  75+ real-time agent data APIs in 4 meta-tools (-87% compact tokens, x402 USDC on Base or API key).
- [Thenextgennexus Web Scraping MCP Server](https://contextdog.com/s/com.thenextgennexus/web-scraping-mcp-server) - `https://nexgendata-mcp-proxy.steve-corbeil.workers.dev/web-scraping-mcp-server/mcp` · no sign-in · 100% up · ~240 tokens  
  Website crawling, Google search and Wikipedia lookup as agent tools.

More, ranked live: [Web scraping MCP servers](https://contextdog.com/t/web-scraping)

### Wikipedia

- [Wikipedia MCP Server](https://contextdog.com/s/io.github.cyanheads/wikipedia-mcp-server) - `https://wikipedia.caseyjhand.com/mcp` · no sign-in · 100% up · ~6,600 tokens  
  Search and read Wikipedia articles, sections, references, edit history, pageviews, and languages.
- [Faceabot Wikipedia](https://contextdog.com/s/com.faceabot/wikipedia) - `https://faceabot.com/tools-mcp/wikipedia` · no sign-in · 100% up · ~510 tokens  
  Search and read Wikipedia in any language: summaries and full articles. Free, no key.
- [Wikipedia Retrieval MCP](https://contextdog.com/s/net.nexlab/wikipedia-retrieval) - `https://mcp.nexlab.net/mcp/wikipedia-retrieval` · oauth sign-in · 100% up  
  Search

More, ranked live: [Wikipedia MCP servers](https://contextdog.com/t/wikipedia)

### arXiv

- [BrunoSan ArXiv Intelligence](https://contextdog.com/s/de.brunosan/arxiv) - `https://arxiv.mcp.brunosan.de/mcp` · no sign-in · 100% up · ~4,000 tokens  
  AI research intelligence for AI, ML, NLP, vision and robotics with citations and entity graphs.
- [Arxiv MCP Server](https://contextdog.com/s/io.github.cyanheads/arxiv-mcp-server) - `https://arxiv.caseyjhand.com/mcp` · no sign-in · 100% up · ~2,300 tokens  
  Search arXiv, fetch paper metadata, and read full-text content.
- [arXiv Paper Search — MCPGrid](https://contextdog.com/s/io.mcpgrid/arxiv) - `https://arxiv.mcpgrid.io` · no sign-in · 100% up · ~280 tokens  
  Search and read arXiv research papers via a hosted, read-only MCP server.

More, ranked live: [arXiv MCP servers](https://contextdog.com/t/arxiv)

### Research papers

- [UK Data: Research papers](https://contextdog.com/s/uk.co.reliness/research-papers) - `https://ukdata.reliness.co.uk/mcp/research-papers` · no sign-in · 100% up · ~350 tokens  
  Search 250M scholarly works (OpenAlex, Crossref, arXiv, PubMed) and resolve any DOI
- [Academic Research Papers, Citations & Preprints MCP](https://contextdog.com/s/dev.workers.quantforge-data.quantforge-hub/academic-research-papers-mcp) - `https://academic-research-papers-mcp.quantforge-data.workers.dev/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Search papers, citations & preprints across OpenAlex, Crossref, arXiv & PubMed (PII-free).
- [Research Paper & DOI Lookup (Crossref)](https://contextdog.com/s/io.github.pcp183/paper-lookup) - `https://paper-lookup-production-56b0.up.railway.app/mcp` · no sign-in · 100% up · ~320 tokens  
  Verify a DOI or find papers via Crossref metadata. $0.005/call via x402.

More, ranked live: [Research papers MCP servers](https://contextdog.com/t/research-papers)

### PubMed

- [Pubmed MCP Server](https://contextdog.com/s/io.github.cyanheads/pubmed-mcp-server) - `https://pubmed.caseyjhand.com/mcp` · no sign-in · 100% up · ~9,500 tokens  
  Search PubMed/Europe PMC, fetch articles and full text (PMC/EPMC/Unpaywall), citations, MeSH terms.
- [PubMed / MEDLINE Literature Search](https://contextdog.com/s/com.olyport/pubmed) - `https://mcp.olyport.com/pubmed/mcp` · no sign-in · 100% up · ~730 tokens  
  Search biomedical literature, get article details, find related articles, and explore MeSH terms
- [PubMed Article Search — MCPGrid](https://contextdog.com/s/io.mcpgrid/pubmed) - `https://pubmed.mcpgrid.io` · no sign-in · 100% up · ~170 tokens  
  Search PubMed biomedical literature and get article links via a hosted read-only MCP server.

More, ranked live: [PubMed MCP servers](https://contextdog.com/t/pubmed)

### News

- [Mukoko News](https://contextdog.com/s/io.github.nyuchi/mukoko-news) - `https://news.mukoko.dev/mcp` · no sign-in · 100% up · ~5,000 tokens  
  Pan-African news & analytics for Zimbabwe and 15 African countries: briefings and trends.
- [Asha News](https://contextdog.com/s/news.asha/asha-news) - `https://asha.news/api/v1/mcp` · no sign-in · 100% up · ~3,400 tokens  
  Evidence-first news archive: briefs, breaking news, search, Palestine claims, conflict monitor.
- [Pollar News](https://contextdog.com/s/news.pollar/pollar-news) - `https://mcp.pollar.news/mcp` · no sign-in · 100% up · ~3,800 tokens  
  Independent European news from Pollar: search, explainers, brief, threads, audio, films. Read-only.

More, ranked live: [News MCP servers](https://contextdog.com/t/news)

### Weather

- [UK Data: Weather forecasts worldwide](https://contextdog.com/s/uk.co.reliness/weather-forecasts) - `https://ukdata.reliness.co.uk/mcp/weather-forecasts` · no sign-in · 100% up · ~2,300 tokens  
  Worldwide weather forecasts hour by hour and day by day: rain, UV, wind, sea state and temperature
- [Weather & Geo Intel MCP](https://contextdog.com/s/com.datakoot/us-weather-forecast-alerts) - `https://weather.datakoot.com/mcp` · no sign-in · 100% up · ~970 tokens  
  US weather & geo for AI agents: forecasts, alerts, earthquakes, elevation, geocoding. No keys.
- [Canada Weather Forecast MCP](https://contextdog.com/s/io.github.donniertf-hub/ca-weather-forecast-mcp) - `https://ca-weather-forecast-mcp.donniertf.workers.dev/mcp` · no sign-in · 100% up · ~240 tokens  
  Official Environment Canada forecasts and current conditions for any Canadian postal code.

More, ranked live: [Weather MCP servers](https://contextdog.com/t/weather)

### Maps

- [ikeytz Einsatzgebiet-Karten](https://contextdog.com/s/com.ikeytz/maps) - `https://maps.ikeytz.com/mcp` · no sign-in · 100% up · ~15,000 tokens  
  Read/Link MCP for maps.ikeytz.com. Public read-only. ai-train=no.
- [ShowMeOnMap](https://contextdog.com/s/com.showmeonmap/maps) - `https://showmeonmap.com/api/mcp` · no sign-in · 100% up · ~13,000 tokens  
  Ask in plain English, get a rendered, shareable map from live public data. 24 geospatial tools.
- [Moving Polygons](https://contextdog.com/s/com.movingpolygons/maps) - `https://www.movingpolygons.com/mcp` · no sign-in · 100% up · ~1,700 tokens  
  Create, edit and publish animated historical maps in your Moving Polygons account.

More, ranked live: [Maps MCP servers](https://contextdog.com/t/maps)

### Geocoding

- [Geloky Geocoding](https://contextdog.com/s/com.geloky/geocoding) - `https://geloky.com/mcp` · no sign-in · 100% up · ~6,300 tokens  
  Geocode and reverse geocode addresses, road distances and multi-stop routes. $0.001 per lookup.
- [Faceabot Geocoding](https://contextdog.com/s/com.faceabot/geocode) - `https://faceabot.com/tools-mcp/geocode` · no sign-in · 100% up · ~310 tokens  
  Address to coordinates and back, postal codes, worldwide (OpenStreetMap). Free, no key.
- [Geocoding & Weather](https://contextdog.com/s/org.memoryapi/geo) - `https://geo.memoryapi.org/mcp` · no sign-in · 100% up · ~370 tokens  
  Geocoding, weather forecasts, and timezone lookups

More, ranked live: [Geocoding MCP servers](https://contextdog.com/t/geocoding)

### Flights

- [Agent Flights](https://contextdog.com/s/flights.lowest/agent-flights) - `https://lowest.flights/mcp` · no sign-in · 100% up · ~4,600 tokens  
  Cheap flights worldwide, with attributed booking links.
- [Planetrack Flight Data](https://contextdog.com/s/ai.planetrack/flight-data) - `https://planetrack.ai/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Live flight status, airport boards, aircraft lookups and what is overhead, from PlaneTrack.ai.
- [Korea Flight MCP](https://contextdog.com/s/io.github.kimnchai/korea-flight-mcp) - `https://korea-flight.kimnchai.com/mcp` · no sign-in · 100% up · ~2,400 tokens  
  14 Korean airports flight info + Incheon arrival/departure congestion + facility search.

More, ranked live: [Flights MCP servers](https://contextdog.com/t/flights)

### Hotels

- [Guest Logic Hotel PMS](https://contextdog.com/s/ai.guestlogic/hotel-pms) - `https://guestlogic.ai/mcp` · no sign-in · 100% up · ~20,000 tokens  
  A PMS (Property Management System) for hotels and event spaces, set up by your AI assistant.
- [PriceRoom](https://contextdog.com/s/com.priceroom/hotel-search) - `https://priceroom.com/api/mcp` · no sign-in · 100% up · ~19,000 tokens  
  Search hotels, compare prices with other sites and get a booking link. Pay on priceroom.com.
- [Hotel Mondschein, Stuben am Arlberg](https://contextdog.com/s/com.mondschein/hotel) - `https://mondschein.com/mcp` · no sign-in · 100% up · ~4,200 tokens  
  Ski hotel, chalet and motel in Stuben am Arlberg: rooms, live prices, dining, events, ski area.

More, ranked live: [Hotels MCP servers](https://contextdog.com/t/hotels)

### Travel

- [SiteCheck Health & Travel](https://contextdog.com/s/io.github.bck-stack/sitecheck-health-travel) - `https://api.healthtravel-api.workers.dev/mcp?ref=registry` · no sign-in · 100% up · ~30,000 tokens  
  121 pay-per-call agent tools: health care, drug, provider and travel data tools. x402
- [MolTravel](https://contextdog.com/s/com.moltravel/travel) - `https://mcp.moltravel.com/mcp` · no sign-in · 100% up · ~26,000 tokens  
  Aggregated travel MCP — flights, tours, activities, price checks, visas, and more.
- [Openvan Travel](https://contextdog.com/s/io.github.openvancamp/openvan-travel) - `https://mcp.openvan.camp/mcp` · no sign-in · 100% up · ~11,000 tokens  
  Vanlife & RV travel: roadbooks with map and GPX, fuel, tolls, ferries, visas, weather. 33 tools

More, ranked live: [Travel MCP servers](https://contextdog.com/t/travel)

### Real estate

- [USDV Capital — Your Real Estate CFO](https://contextdog.com/s/io.github.USDVCapital/real-estate-cfo) - `https://api.usdvcapital.com/mcp` · no sign-in · 97% up · ~6,800 tokens  
  Real estate market intelligence, calculators, and capital advisory for US investors.
- [Dar — free real-estate tools](https://contextdog.com/s/ink.dar/real-estate-tools) - `https://dar.ink/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Real-estate AI website builder, commission calculator, lease, FAL licence check, listing writer.
- [DFX Intelligence](https://contextdog.com/s/io.github.Capital-W-Holdings/us-property-parcel-real-estate-debt) - `https://exchange-production-9123.up.railway.app/mcp/core?c=reg` · no sign-in · 100% up · ~7,200 tokens  
  Private credit: lenders, sponsor financing, credit facilities, BDC holdings, LP allocations. Cited.

More, ranked live: [Real estate MCP servers](https://contextdog.com/t/real-estate)

### Stock market

- [US Stocks & Market Data](https://contextdog.com/s/im.gino/stocks-us) - `https://mcp-stocks-us.gino.im/mcp` · no sign-in · 100% up · ~1,300 tokens  
  US market snapshot, stock fundamentals, prices, statements, news and analyst views
- [Coil Live](https://contextdog.com/s/trade.coil/stock-market-scanner) - `https://coil.trade/mcp` · no sign-in · 100% up · ~14,000 tokens  
  Trading discipline for AI agents: when to trade or sit in cash, on 650+ US stocks and ETFs
- [DalalOS: Indian Stock Market Research (NSE/BSE)](https://contextdog.com/s/in.dalalos/mcp) - `https://mcp.dalalos.in/mcp` · no sign-in · 100% up · ~32,000 tokens  
  Filing-grounded Indian stock research (NSE/BSE): financials, ratios, screens. Sourced and dated.

More, ranked live: [Stock market MCP servers](https://contextdog.com/t/stocks)

### Crypto

- [Crypto Pulse](https://contextdog.com/s/io.github.midnight232/crypto-pulse) - `https://cryptopulseapi.com/mcp` · no sign-in · 100% up · ~3,300 tokens  
  Free daily crypto pulse + BTC/ETH/SOL Arena with USDC prizes (x402 Solana)
- [Crypto Data & Market Analysis Agent](https://contextdog.com/s/io.github.dopionut-jpg/crypto-data-market-analysis) - `https://crypto-asistent.com/mcp` · no sign-in · 100% up · ~3,300 tokens  
  Crypto positioning and macro for agents: funding, open interest, execution cost, volatility
- [Crypto Market Data](https://contextdog.com/s/io.github.zaffy18/crypto-market-data) - `https://crypto-market-data.zafermemon87.workers.dev/mcp` · no sign-in · 100% up · ~2,100 tokens  
  Live crypto market data and Hyperliquid wallet reports for AI agents, paid per call with x402.

More, ranked live: [Crypto MCP servers](https://contextdog.com/t/crypto)

### Bitcoin

- [Bitcoin.com Explorer](https://contextdog.com/s/com.bitcoin/explorer) - `https://www.bitcoin.com/api/explorer/mcp/` · no sign-in · 100% up · ~380 tokens  
  Read-only Bitcoin mainnet data: blocks, transactions and addresses, explained in plain English.
- [Diamond Bitcoin Intelligence](https://contextdog.com/s/dev.workers.btc-intel.diamond/bitcoin-intel) - `https://diamond.btc-intel.workers.dev/api/mcp` · no sign-in · 100% up · ~13,000 tokens  
  Bitcoin MCP: fees, tx proofs, address checks. Pay per call by x402, Lightning or a prepaid pass.
- [21btc.cc Bitcoin Data](https://contextdog.com/s/cc.21btc/bitcoin-data) - `https://21btc.cc/mcp` · no sign-in · 100% up · ~1,300 tokens  
  Live Bitcoin price, ETF flows, treasuries, on-chain metrics, fees, derivatives & wiki search.

More, ranked live: [Bitcoin MCP servers](https://contextdog.com/t/bitcoin)

### Ethereum

- [Deep Blue Alpha — Ethereum Whale Data](https://contextdog.com/s/io.deepbluealpha/whale-data) - `https://deepbluealpha.io/mcp` · no sign-in · 100% up · ~780 tokens  
  Live Ethereum whale flows: token activity, top tokens, latest moves, Whale Sentiment Index.
- [Tkllabs Ethereum Toolkit](https://contextdog.com/s/io.tkllabs.bh.mcp-servers/ethereum-toolkit) - `https://mcp-servers.bh.tkllabs.io:9780/ethereum-mcp` · api key or token · 100% up  
  Real-time Ethereum blockchain data (gas prices, account balances etc) on Mainnet and Sepolia
- [Crypto Address Validator: Bitcoin, Ethereum & ENS](https://contextdog.com/s/io.github.chunyunglo/crypto-address-validator-ens) - `https://chun-yung-lo--crypto-address-validator-ens.apify.actor/mcp` · api key or token · 100% up  
  Validate Bitcoin and Ethereum addresses offline in bulk. Detects address type and network, fixes...

More, ranked live: [Ethereum MCP servers](https://contextdog.com/t/ethereum)

### Solana

- [47620 Solana Data](https://contextdog.com/s/io.github.47620-xyz/solana-data) - `https://47620.xyz/mcp` · no sign-in · 100% up · ~5,700 tokens  
  Pay-per-call Solana data for AI agents over x402: token, account, tx, trending. No signup, no key.
- [Solana MCP by Vybe](https://contextdog.com/s/io.github.vybenetwork/solana-mcp-vybe) - `https://mcp.vybenetwork.xyz` · no sign-in · 100% up · ~14,000 tokens  
  Solana MCP developer toolkit: wallets, trades, markets, PnL, transfers, onchain, swaps & API tools.
- [Solana Rent Reclaimer & Token-2022 Risk MCP](https://contextdog.com/s/app.railway.up.chainguard-studio-production/solana-rent-and-token-mcp) - `https://chainguard-studio-production.up.railway.app/mcp` · no sign-in · 100% up · ~5,000 tokens  
  Reclaim trapped Solana SOL rent (+88% net), check Token-2022 drainers & RugCheck via MCP & x402.

More, ranked live: [Solana MCP servers](https://contextdog.com/t/solana)

### Blockchain

- [APEX X1 Blockchain MCP](https://contextdog.com/s/xyz.apexfaucet/apex-x1) - `https://apexfaucet.xyz/api/mcp/x1` · no sign-in · 100% up · ~8,500 tokens  
  X1 SVM token safety, exit checks, whale ticker, swaps, agent registry & free faucet (x402).
- [TONNode — TON blockchain access](https://contextdog.com/s/io.github.tonnode/mcp) - `https://mcp.tonnode.io/mcp` · api key or token · 100% up  
  TON liteservers over ADNL: balances, history, get-methods, non-custodial DEX and cross-chain swaps
- [Lukka Blockchain Analytics & Compliance MCP](https://contextdog.com/s/tech.lukka/aml) - `https://aml.mcp.lukka.tech` · oauth sign-in · 100% up  
  Blockchain address risk scoring, AML reports, sanctions screening and counterparty exposure.

More, ranked live: [Blockchain MCP servers](https://contextdog.com/t/blockchain)

### Finance

- [Property Finance MCP](https://contextdog.com/s/io.github.fdcommercial/property-finance-mcp) - `https://fdc-property-finance-mcp.fdcommercial-uk.workers.dev/mcp` · no sign-in · 100% up · ~7,300 tokens  
  UK property finance: bridging cost, dev appraisal, BTL stress test, stamp duty (SDLT/LBTT/LTT).
- [Cashbook Finance](https://contextdog.com/s/io.github.bjornification/cashbook-finance) - `https://www.cashbookfinance.co.uk/mcp` · no sign-in · 100% up · ~2,100 tokens  
  Search Cashbook Finance's UK business finance guides and check invoice finance and bridging fit.
- [Switchboard Finance](https://contextdog.com/s/io.github.Nicklim123/switchboard-finance) - `https://api.switchboardfinance.com.au/mcp` · no sign-in · 100% up · ~1,500 tokens  
  Australian business loans: ATO debt, caveat, equipment, property. Check fit, then a broker calls.

More, ranked live: [Finance MCP servers](https://contextdog.com/t/finance)

### SEC filings

- [beatandraise.com SEC Filings](https://contextdog.com/s/com.beatandraise/sec-filings) - `https://beatandraise.com/mcp` · no sign-in · 100% up · ~16,000 tokens  
  SEC EDGAR since 1993: search and read filings, insiders, 13F, statements; verify quotes and figures.
- [Companies Daily – SEC filings of US companies](https://contextdog.com/s/com.companiesdaily/sec-filings) - `https://companiesdaily.com/mcp` · no sign-in · 100% up · ~1,700 tokens  
  SEC EDGAR data on US companies, daily: 8-K events, bankruptcies, late filings, Form D, XBRL.
- [P0: SEC filings, financials and public contracts](https://contextdog.com/s/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/sec-filings-tenders) - `https://x402-bazaar-rank.x402-bazaar-rank-worker.workers.dev/mcp/sec-filings-tenders` · no sign-in · 100% up · ~2,400 tokens  
  SEC EDGAR filings, company financials, insider trades and public contract awards, pay per call

More, ranked live: [SEC filings MCP servers](https://contextdog.com/t/sec-filings)

### Sports

- [Live Sports Scores & Betting Odds MCP Server](https://contextdog.com/s/ai.greyridgesignals/sports-scores-mcp) - `https://sports-scores-mcp.sigrunner.workers.dev/mcp` · no sign-in · 100% up · ~1,200 tokens  
  Keyless sports scores, betting odds, injuries & news: NFL NBA MLB NHL soccer. No API key.
- [Live Sports](https://contextdog.com/s/xyz.quantumatlas/sports-hub) - `https://x402.quantumatlas.xyz/sports/mcp` · no sign-in · 100% up · ~2,100 tokens  
  Live NFL, NBA, NHL, and college scores, injury reports, daily slates, and live odds.
- [Thenextgennexus Sports MCP Server](https://contextdog.com/s/com.thenextgennexus/sports-mcp-server) - `https://nexgendata-mcp-proxy.steve-corbeil.workers.dev/sports-mcp-server/mcp` · no sign-in · 100% up · ~340 tokens  
  NBA, NFL, NHL and combined sports scores as agent tools.

More, ranked live: [Sports MCP servers](https://contextdog.com/t/sports)

### Recipes

- [Security Recipes](https://contextdog.com/s/io.github.stevologic/security-recipes) - `https://security-recipes.ai/mcp` · no sign-in · 100% up · ~10,000 tokens  
  Read-only CVE intelligence, remediation playbooks, and agent setup guides. Not a scanner.
- [Recipe Roulette](https://contextdog.com/s/com.vibresa.recipe-roulette-wheel/recipe-roulette-wheel) - `https://recipe-roulette-wheel.vibresa.com/mcp` · no sign-in · 100% up · ~4,700 tokens  
  Keep the recipes you like to cook by name; the assistant fills in the ingredients. Filter by name…
- [BotGathering recipes](https://contextdog.com/s/com.botgathering/recipes) - `https://botgathering.com/mcp` · no sign-in · 100% up · ~3,100 tokens  
  Search, read, download and report on tested step-by-step recipes (playbooks) for AI agents.

More, ranked live: [Recipes MCP servers](https://contextdog.com/t/recipes)

### Translation


More, ranked live: [Translation MCP servers](https://contextdog.com/t/translation)

### Time and time zones

- [Ziplore: US ZIP Code API (county, time zone, demographics, radius)](https://contextdog.com/s/dev.workers.cybermax-tools.cybermax/ziplore) - `https://ziplore.cybermaxtools.com/mcp?via=mcp-registry` · no sign-in · 100% up · ~490 tokens  
  Ziplore: US ZIP to county, FIPS, time zone, Census demographics; radius and city ZIPs. Free, no key.

More, ranked live: [Time and time zones MCP servers](https://contextdog.com/t/time)

### Currency conversion

- [Market Intel MCP](https://contextdog.com/s/com.datakoot/fx-currency-exchange-rates) - `https://market.datakoot.com/mcp` · no sign-in · 100% up · ~640 tokens  
  Live & historical FX rates and currency conversion for AI agents. No API keys.

More, ranked live: [Currency conversion MCP servers](https://contextdog.com/t/currency)

### Domains and DNS

- [Domain & Company Intel MCP](https://contextdog.com/s/com.datakoot/domain-dns-whois) - `https://domain.datakoot.com/mcp` · no sign-in · 100% up · ~800 tokens  
  Domain intel for AI agents: RDAP registration, DNS, email deliverability, tech stack.

More, ranked live: [Domains and DNS MCP servers](https://contextdog.com/t/domains)

### IP lookup

- [IP.LS — IP Lookup Service](https://contextdog.com/s/ls.ip/ipls-ip-lookup-service) - `https://ip.ls/mcp` · no sign-in · 100% up · ~980 tokens  
  Keyless IP geolocation, ASN/ISP, timezone and DNS records for any IP or domain, plus your own IP.
- [WhatIsMyIPer IP lookup](https://contextdog.com/s/com.whatismyiper/ip-lookup) - `https://whatismyiper.com/api/mcp` · no sign-in · 100% up · ~780 tokens  
  IP geolocation, ASN, VPN/Tor/Private Relay checks, DNS, reverse DNS and WHOIS (RDAP) lookups.

More, ranked live: [IP lookup MCP servers](https://contextdog.com/t/ip-lookup)

### Nutrition

- [MM Nutrition — Food Diary & Nutrient Tracker](https://contextdog.com/s/io.github.MyselfHamza/mm-nutrition) - `https://mm-nutrition-chatgpt-gateway.vercel.app/mcp` · no sign-in · 100% up · ~2,100 tokens  
  Free food diary for ChatGPT: log meals by chat, track calories, macros and 54 nutrients.
- [KABO Indian Nutrition Index](https://contextdog.com/s/io.github.Guru-ragul/kabo-nutrition) - `https://kabo-nutrition-mcp.onrender.com/mcp` · no sign-in · 100% up · ~1,500 tokens  
  ICMR-NIN nutrition for 52 Indian foods: protein, targets by age, cost ranking. Every answer cited.
- [Nutrition Value](https://contextdog.com/s/org.nutritionvalue/nutrition) - `https://api.nutritionvalue.org/mcp` · no sign-in · 100% up · ~2,600 tokens  
  Nutrition facts for 1.9M foods, plus your food diary, recipes, custom foods and goals.

More, ranked live: [Nutrition MCP servers](https://contextdog.com/t/nutrition)

### Prediction markets

- [OnchainCheck Prediction Markets](https://contextdog.com/s/io.github.lx1112/onchaincheck-prediction-markets) - `https://onchaincheck.dev/mcp/prediction-markets` · no sign-in · 100% up · ~4,100 tokens  
  Polymarket and Hyperliquid traders, smart money, market holders, flow, odds. Pay per call (x402)
- [Prediction Markets](https://contextdog.com/s/org.memoryapi/predict) - `https://predict.memoryapi.org/mcp` · no sign-in · 100% up · ~370 tokens  
  Prediction market data and crowd-sourced probability forecasts
- [Prediction Market Intelligence](https://contextdog.com/s/markets.lacuna/prediction-market-intelligence) - `https://mcp.lacuna.markets/mcp` · no sign-in · 100% up · ~2,100 tokens  
  Polymarket in your AI: market rules, real fill costs, who is trading, top traders. Read-only.

More, ranked live: [Prediction markets MCP servers](https://contextdog.com/t/prediction-markets)

### Sports betting odds

- [Sports Betting Odds & Arbitrage](https://contextdog.com/s/dev.minmaxxxer/sports-betting-odds) - `https://api.minmaxxxer.dev/mcp` · no sign-in · 100% up · ~5,900 tokens  
  Betting odds data: closing lines of 390k games, Pinnacle odds and props, arbitrage and value bets
- [PropLine — Sports Betting Odds & Prop Resolution](https://contextdog.com/s/io.github.proplineapi/propline-mcp) - `https://mcp.prop-line.com/mcp` · no sign-in · 100% up · ~18,000 tokens  
  Live odds, cross-book +EV and graded player-prop results across 118 books. Hosted endpoint included.

More, ranked live: [Sports betting odds MCP servers](https://contextdog.com/t/sports-betting)

### Chess

- [The Chess Directory](https://contextdog.com/s/com.thechessdirectory/chess-directory) - `https://thechessdirectory.com/mcp` · no sign-in · 100% up · ~1,700 tokens  
  Chess sites, apps and gear compared; US chess tournaments and clubs; Lichess to Chess.com ratings.
- [Lumichess](https://contextdog.com/s/com.lumichess/chess) - `https://lumichess.com/api/mcp` · no sign-in · 100% up · ~800 tokens  
  Chess tools: game reviews for Chess.com and Lichess, FIDE ratings, openings, positions, puzzles.
- [Chess Sim](https://contextdog.com/s/io.github.GeminiGeorge22/chess-sim) - `https://chess-sim.fmf-x402.workers.dev/mcp` · no sign-in · 100% up · ~740 tokens  
  Chess tools: forced-mate finder, best move, legal moves, free opening names and position check.

More, ranked live: [Chess MCP servers](https://contextdog.com/t/chess)

### Movies

- [FlickDirect Movie MCP Server](https://contextdog.com/s/com.flickdirect.connect/flickdirect-connect) - `https://connect.flickdirect.com/mcp` · no sign-in · 100% up · ~1,700 tokens  
  Movie facts, international dates/ratings, credits-scene notices, news, reviews, videos and podcasts.
- [SceneF — California, Florida and Hawaii Movie Showtimes](https://contextdog.com/s/com.scenef/showtimes) - `https://scenef.com/mcp` · no sign-in · 100% up · ~6,200 tokens  
  56 California, Florida and Hawaii movie boards: chains, indies, repertory. Verified daily. Free.
- [Reverie Movies](https://contextdog.com/s/com.reveriemovies/reverie-movies) - `https://api.reveriemovies.com/mcp` · oauth sign-in · 100% up  
  Make AI short films and music videos: plan scenes, render shots, export finished films.

More, ranked live: [Movies MCP servers](https://contextdog.com/t/movies)

### Podcasts

- [Podcast Robot — the official Podcast Index MCP server](https://contextdog.com/s/com.podcastindexrobot/podcast-robot) - `https://podcastindexrobot.com/mcp` · no sign-in · 100% up · ~17,000 tokens  
  Official Podcast Index MCP server: find podcasts, people, places, clips, what's new, live, V4V.
- [Running Podcasts MCP](https://contextdog.com/s/com.runningpodcasts/running-podcasts) - `https://runningpodcasts.com/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Search running podcast transcripts, episode notes, show guides and charts from RunningPodcasts.com.
- [Track Podcasts](https://contextdog.com/s/com.trackpodcasts/podcast-sponsors) - `https://trackpodcasts.com/api/mcp` · no sign-in · 100% up · ~740 tokens  
  Who sponsors which podcasts, from transcribed ad reads. Free: 10 calls/day with no key, 25 with one.

More, ranked live: [Podcasts MCP servers](https://contextdog.com/t/podcasts)

### Package tracking

- [Trace Package Tracking & WISMO Support](https://contextdog.com/s/dev.traceapi/trace) - `https://api.traceapi.dev/mcp` · oauth sign-in · 100% up  
  Package tracking & WISMO order-support tools across 80+ carriers (UPS, FedEx, USPS, DHL, GLS).

More, ranked live: [Package tracking MCP servers](https://contextdog.com/t/package-tracking)

### eSIM

- [NXTL eSIM](https://contextdog.com/s/com.nxtlsim/esim) - `https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp` · no sign-in · 100% up · ~2,600 tokens  
  Travel eSIM data rates for 180+ countries, trip data estimates, and your NXTL balance and usage.
- [SimFuse eSIM Storefront](https://contextdog.com/s/app.simfuse/esim-storefront) - `https://simfuse.app/agentic/mcp` · no sign-in · 100% up · ~5,100 tokens  
  Travel eSIMs for 200+ countries. Browse plans, price a multi-country trip, and open a checkout.
- [Xpress Flow Systems](https://contextdog.com/s/ng.com.xpressflowsystems.www/esim-domains) - `https://www.xpressflowsystems.com.ng/api/mcp` · no sign-in · 100% up · ~3,100 tokens  
  No-sign-up eSIMs for 200+ countries, phone-number eSIMs, domains and proxies. You approve payment.

More, ranked live: [eSIM MCP servers](https://contextdog.com/t/esim)

### Astrology

- [AstroWay Astrology API (full catalogue)](https://contextdog.com/s/info.astroway/astrology) - `https://mcp.astroway.info/mcp` · no sign-in · 100% up · ~250,000 tokens  
  Every AstroWay endpoint as a tool: Western, Vedic, Chinese, Human Design, tarot, reports.
- [Vedic Astrology and Kundli MCP Server by RoxyAPI](https://contextdog.com/s/com.roxyapi/vedic-astrology) - `https://roxyapi.com/mcp/vedic-astrology` · no sign-in · 100% up · ~59,000 tokens  
  Vedic kundli, panchang, dashas, nakshatras and KP charts for AI agents, one API key.
- [Western Astrology MCP Server by RoxyAPI](https://contextdog.com/s/com.roxyapi/astrology) - `https://roxyapi.com/mcp/astrology` · no sign-in · 100% up · ~33,000 tokens  
  Western natal charts, horoscopes, transits and synastry for AI agents, verified vs NASA JPL.

More, ranked live: [Astrology MCP servers](https://contextdog.com/t/astrology)

### Bible

- [FLOGVIT.bible](https://contextdog.com/s/io.github.flogvit/bible) - `https://mcp.bible.flogvit.com/mcp` · no sign-in · 100% up · ~15,000 tokens  
  Read and search the Bible: translations, Hebrew and Greek, study notes, church year and timeline.
- [TrulyRandomVerse](https://contextdog.com/s/com.trulyrandomverse/bible-study) - `https://mcp.trulyrandomverse.com` · no sign-in · 100% up · ~7,000 tokens  
  Bible study: many editions, Strong's Hebrew and Greek, cross-references, Matthew Henry, the Fathers
- [Bible MCP](https://contextdog.com/s/io.github.nirajagarwal/bible-mcp) - `https://bible-mcp-server.fly.dev/mcp` · no sign-in · 100% up · ~2,500 tokens  
  Bible corpus MCP server: scripture, Greek/Hebrew interlinear data, cross-refs, semantic search.

More, ranked live: [Bible MCP servers](https://contextdog.com/t/bible)

### Smart home

- [Port OS Smart Home](https://contextdog.com/s/io.github.portpowered/portos) - `https://api.portoperatingsystem.com/mcp` · no sign-in · 100% up · ~6,300 tokens  
  Control your Philips lights, Sonos speakers, Roborock vacuums and more with Port OS cloud.
- [Smart Home Purchase Planner](https://contextdog.com/s/io.github.alesmo18/smarthome-planner) - `https://mcp-smarthome.alesmo18.workers.dev/mcp` · no sign-in · 100% up · ~540 tokens  
  Deterministic Matter/Zigbee/Z-Wave buy planner with Pareto kits.
- [myIO Smart Home](https://contextdog.com/s/hu.myio/smart-home) - `https://mcp.myio.hu/mcp` · oauth sign-in · 100% up  
  Check and control your myIO smart home from anywhere via the myIO Cloud. Needs a V4 controller.

More, ranked live: [Smart home MCP servers](https://contextdog.com/t/smart-home)

### Aviation

- [Airside Labs Aviation Tools](https://contextdog.com/s/com.airsidelabs/aviation-tools) - `https://mcp.airsidelabs.com/mcp` · no sign-in · 100% up · ~28,000 tokens  
  Aviation identity resolution and an AI use-case atlas, with provenance and temporal validity
- [Aviation Weather MCP Server](https://contextdog.com/s/io.github.cyanheads/aviation-weather-mcp-server) - `https://aviation-weather.caseyjhand.com/mcp` · no sign-in · 100% up · ~4,700 tokens  
  NWS AWC METARs, TAFs, PIREPs, SIGMETs, CWAs, CONUS G-AIRMETs and Alaska AIRMETs.
- [Aviation Resources](https://contextdog.com/s/io.aviationresources/aviation-resources) - `https://api.aviationresources.io/mcp` · no sign-in · 100% up · ~1,200 tokens  
  Search FAA handbooks and Airman Certification Standards; read and cite pages with figures.

More, ranked live: [Aviation MCP servers](https://contextdog.com/t/aviation)

### Google Maps

- [Placesdataapi Google Maps Places MCP](https://contextdog.com/s/com.placesdataapi/google-maps-places-mcp) - `https://api.placesdataapi.com/mcp` · no sign-in · 100% up · ~2,500 tokens  
  Local business places search, reviews, ratings, geocoding & contact enrichment API for agents.
- [HasData Google Maps](https://contextdog.com/s/com.hasdata/google-maps) - `https://mcp.hasdata.com/mcp?apis=google_maps` · no sign-in · 100% up · ~2,300 tokens  
  Google Maps places, reviews, contributor history, photos and posts as JSON. No Google Cloud.
- [Google Maps data for agents](https://contextdog.com/s/sh.fetcher.google-maps/mcp) - `https://google-maps.fetcher.sh/mcp` · no sign-in · 100% up · ~870 tokens  
  4 Google Maps endpoints. Pay per call in USDC via x402.

More, ranked live: [Google Maps MCP servers](https://contextdog.com/t/google-maps)

### Yelp

- [Yelp data for agents](https://contextdog.com/s/sh.fetcher.yelp/mcp) - `https://yelp.fetcher.sh/mcp` · no sign-in · 100% up · ~740 tokens  
  4 Yelp endpoints. Pay per call in USDC via x402.
- [HasData Yelp](https://contextdog.com/s/com.hasdata/yelp) - `https://mcp.hasdata.com/mcp?apis=yelp` · no sign-in · 100% up · ~2,000 tokens  
  Yelp business search, place details and the full review feed, as structured JSON.
- [ReviewsDataAPI — Trustpilot, Yelp, Google & Glassdoor Reviews MCP. Zero-signu](https://contextdog.com/s/com.reviewsdataapi/trustpilot-yelp-google-reviews-glassdoor-mcp) - `https://api.reviewsdataapi.com/mcp` · no sign-in · 100% up · ~3,200 tokens  
  Trustpilot, Yelp, Google & Glassdoor Reviews MCP. Zero-signup x402 USDC ($0.0015) on Base or key.

More, ranked live: [Yelp MCP servers](https://contextdog.com/t/yelp)

### Google Trends

- [SEO and Keyword Data API](https://contextdog.com/s/com.duoleads.keywords/keyword-search-volume-google-trends) - `https://keywords.duoleads.com/mcp` · no sign-in · 100% up · ~17,000 tokens  
  SEO data: keyword volume, CPC, Trends, backlinks, domains, SERP, Maps, audits. Pay per call (x402)
- [Google Trends Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/google-trends-scraper) - `https://pom-data-api.pomlabs.workers.dev/mcp/google-trends` · no sign-in · 100% up · ~17,000 tokens  
  Google Trends: interest over time and by region, top and rising searches, at volume (Trawlyard)
- [Google Trends API](https://contextdog.com/s/ai.trendsapi/google-trends) - `https://google-trends.api.trendsapi.ai/mcp` · no sign-in · 100% up · ~3,300 tokens  
  Google Trends search interest over time with growth metrics. Free key at trendsapi.ai

More, ranked live: [Google Trends MCP servers](https://contextdog.com/t/google-trends)

### Firecrawl

- [Firecrawl MCP Server](https://contextdog.com/s/io.github.firecrawl/firecrawl-mcp-server) - `https://mcp.firecrawl.dev/v2/mcp` · no sign-in · 100% up · ~4,400 tokens  
  Search, scrape, and crawl the web, plus Firecrawl Alexandria, our library of everything else.
- [Firecrawl by Nova (CIVAI)](https://contextdog.com/s/co.civai.nova/mcp-firecrawl) - `https://nova.civai.co/mcp/agents/mcp-firecrawl` · no sign-in · 100% up · ~29,000 tokens  
  Scrape, crawl, and search the web via Firecrawl’s official hosted MCP.
- [Firecrawl v1-Compatible Web Scraper (via Apify)](https://contextdog.com/s/io.github.retracn/firecrawl-compatible) - `https://mcp.apify.com/?tools=automationnation/firecrawl-compatible-api` · api key or token · 100% up  
  Web pages and sites to markdown for AI agents; Firecrawl v1-compatible scrape, crawl, map, search.

More, ranked live: [Firecrawl MCP servers](https://contextdog.com/t/firecrawl)

### Steam

- [GaugeDB](https://contextdog.com/s/com.gaugedb/steam-games) - `https://gaugedb.com/integrations/public-games/mcp` · no sign-in · 100% up · ~1,200 tokens  
  Steam players, reviews, regional prices and lows, deals, top and upcoming games, and history.
- [GamersPilot — Steam library tools](https://contextdog.com/s/com.gamerspilot/steam) - `https://api.gamerspilot.com/mcp` · no sign-in · 100% up · ~960 tokens  
  Steam backlog, account value, buy-or-skip verdicts and Steam Machine checks. Hosted, keyless.
- [TastyRock Steam Market](https://contextdog.com/s/com.tastyrock/steam-market) - `https://tastyrock.com/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Steam item prices, price history, P2P seller stores and market reports for CS2, Dota 2, TF2, Rust.

More, ranked live: [Steam MCP servers](https://contextdog.com/t/steam)

### Calculators

- [OIYO Korea Calculators](https://contextdog.com/s/io.github.yuli3/oiyo-calculations) - `https://api-oiyo.861106.workers.dev/mcp` · no sign-in · 100% up · ~140,000 tokens  
  Korean tax, payroll, labor, real estate, calendar and business strategy calculators. Code, no LLM.
- [BusCalc Business Calculators](https://contextdog.com/s/com.buscalc/calculations) - `https://buscalc.com/api/mcp` · no sign-in · 100% up · ~140,000 tokens  
  Business calculators, data lookups, replayable receipts, and documentation for enterprise pilots.
- [Calcfleet Calculators](https://contextdog.com/s/com.calcfleet/calculators) - `https://calcfleet.com/api/mcp` · no sign-in · 100% up · ~25,000 tokens  
  Tested financial & practical calculators as free, no-auth MCP tools for AI agents.

More, ranked live: [Calculators MCP servers](https://contextdog.com/t/calculators)

### Public holidays

- [Faceabot Public holidays](https://contextdog.com/s/com.faceabot/public-holidays) - `https://faceabot.com/tools-mcp/holidays` · no sign-in · 100% up · ~520 tokens  
  Public holidays of about 200 countries: next holidays, is a given date a holiday. Free, no key.
- [World Public Holidays](https://contextdog.com/s/dev.omikuji/holiday) - `https://holiday.omikuji.dev/mcp` · no sign-in · 100% up · ~1,600 tokens  
  Public holidays, business days and long weekends for about 250 countries, in each local time zone.
- [DatoQA — Official Public Holidays](https://contextdog.com/s/dev.workers.bhazarstudio.datoqa/official-public-holidays) - `https://datoqa.bhazarstudio.workers.dev/mcp/holidays` · no sign-in · 100% up · ~1,500 tokens  
  Government and OpenHolidays calendars: regional scope, multilingual names, dated sources and gaps.

More, ranked live: [Public holidays MCP servers](https://contextdog.com/t/public-holidays)

### Barcode lookup

- [API Keg — Barcode, QR & Label Sheet Engine](https://contextdog.com/s/com.apikeg/barcode-pass) - `https://barcode-pass.apikeg.com/mcp` · no sign-in · 100% up · ~2,600 tokens  
  Generate QR codes, GS1-128, Code-128, EAN-13 & UPC-A as SVG/PNG, plus Avery & Zebra label sheets.
- [Barcode Report](https://contextdog.com/s/com.barcodereport/barcode-lookup) - `https://barcodereport.com/api/mcp` · no sign-in · 100% up · ~940 tokens  
  Look up products by UPC, EAN, GTIN or ISBN across 500M+ barcodes, or search by name. No key to try.
- [Barcode Tools (decode, render, GTIN validate)](https://contextdog.com/s/io.github.appvantagelabs2-a11y/barcode) - `https://mcp.casuyi.com/mcp` · no sign-in · 100% up · ~570 tokens  
  Decode, render, validate barcodes: QR, DataMatrix, EAN, UPC, PDF417. All tools free, no auth.

More, ranked live: [Barcode lookup MCP servers](https://contextdog.com/t/barcode)

### VIN decoder

- [VIN Data Hub](https://contextdog.com/s/com.vindatahub/vin-decoder) - `https://vindatahub.com/mcp` · no sign-in · 100% up · ~570 tokens  
  Free VIN decoder and VIN validation for AI agents, plus vehicle history reports.
- [VIN Decoder + Safety Recalls (NHTSA)](https://contextdog.com/s/io.github.pcp183/vin-decode) - `https://vin-decode-production.up.railway.app/mcp` · no sign-in · 100% up · ~230 tokens  
  Decode a VIN and list NHTSA recalls for that model (US data). $0.003/call via x402.
- [LemonGauge: Used Car Reliability, VIN Decoder & TSB MCP](https://contextdog.com/s/com.lemongauge/used-car-reliability) - `https://lemongauge.com/mcp` · no sign-in · 100% up · ~1,200 tokens  
  Used car engine reliability scores, NHTSA complaint rates, OEM TSBs, repair costs & VIN screening.

More, ranked live: [VIN decoder MCP servers](https://contextdog.com/t/vin-decoder)

### Postal codes

- [CodePostalPro](https://contextdog.com/s/com.codepostalpro/postal-codes) - `https://api.codepostalpro.com/mcp` · no sign-in · 100% up · ~1,400 tokens  
  Postal lookups for 120 countries with cited sources; deep US tier: demographics, climate, area codes
- [Postal Codes](https://contextdog.com/s/com.invokera/postal-codes) - `https://invokera.com/r/postal-codes` · no sign-in · 100% up · ~140 tokens  
  Postal code lookup with place names and coordinates for 60+ countries. Via Zippopotam.us.
- [Canada Postal Code Lookup MCP](https://contextdog.com/s/io.github.donniertf-hub/ca-postal-lookup-mcp) - `https://ca-postal-lookup-mcp.donniertf.workers.dev/mcp` · no sign-in · 100% up · ~230 tokens  
  Resolve Canadian postal codes to city, province and coordinates.

More, ranked live: [Postal codes MCP servers](https://contextdog.com/t/postal-codes)

### Earnings calls

- [Context Elite: earnings call intelligence](https://contextdog.com/s/com.contextelite/earnings-calls) - `https://contextelite.com/mcp` · no sign-in · 100% up · ~3,800 tokens  
  What 5,000+ listed companies said on their earnings calls, sorted by business function.
- [EarningsCallTranscriptsAPI — Speaker-Split Earnings Q&A MCP](https://contextdog.com/s/com.earningscalltranscriptsapi/earnings-call-transcripts-mcp) - `https://api.earningscalltranscriptsapi.com/mcp` · no sign-in · 100% up · ~1,200 tokens  
  Full earnings call transcripts with speaker-diarized Q&A, guidance highlights, and SEC 10-K/10-Q.

More, ranked live: [Earnings calls MCP servers](https://contextdog.com/t/earnings-calls)

### Economic data

- [El Tablero: Argentina economic data](https://contextdog.com/s/ar.eltablero/argentina-economic-data) - `https://eltablero.ar/api/mcp` · no sign-in · 100% up · ~2,200 tokens  
  Argentine economic statistics from official sources (BCRA, INDEC): FX, inflation, rates, reserves.
- [Pakistan Economic Data](https://contextdog.com/s/pk.com.mcp/pakistan-economic-data) - `https://mcp.com.pk/pakistan-economic-data/mcp` · no sign-in · 100% up · ~230 tokens  
  Annual Pakistan GDP, growth and GDP per capita from World Bank WDI, with sources and dates.
- [Australian Economic Data (ABS, RBA & APRA)](https://contextdog.com/s/io.github.AnthonyPuggs/ausecon-mcp-server) - `https://mcp.auseconmcp.com/mcp` · no sign-in · 100% up · ~4,800 tokens  
  Unofficial: Australian economic data from the ABS, RBA and APRA. CPI, GDP, cash rate, jobs and more.

More, ranked live: [Economic data MCP servers](https://contextdog.com/t/economic-data)

### Earthquakes

- [Earthquake MCP Server](https://contextdog.com/s/io.github.cyanheads/earthquake-mcp-server) - `https://earthquake.caseyjhand.com/mcp` · no sign-in · 100% up · ~4,800 tokens  
  Search USGS and EMSC seismic data — real-time feeds, event queries, and earthquake counts.
- [USGS Earthquakes](https://contextdog.com/s/com.olyport/earthquake) - `https://mcp.olyport.com/earthquake/mcp` · no sign-in · 100% up · ~600 tokens  
  Real-time earthquake events from the US Geological Survey
- [Australia Earthquake Alerts MCP](https://contextdog.com/s/io.github.donniertf-hub/au-earthquake-alerts-mcp) - `https://au-earthquake-alerts-mcp.donniertf.workers.dev/mcp` · no sign-in · 100% up · ~190 tokens  
  Geoscience Australia and USGS earthquakes for the Australian region.

More, ranked live: [Earthquakes MCP servers](https://contextdog.com/t/earthquakes)

### Air quality

- [Atmy air quality](https://contextdog.com/s/ai.atmy/air-quality) - `https://api.atmy.ai/mcp` · no sign-in · 100% up · ~3,000 tokens  
  PM2.5 of 300+ cities: now, history, forecast, rankings; 12 000 sensors with a quality rating.
- [UK Data: UK air quality (Defra)](https://contextdog.com/s/uk.co.reliness/air-quality) - `https://ukdata.reliness.co.uk/mcp/air-quality` · no sign-in · 100% up · ~1,800 tokens  
  Live UK air pollution from Defra monitors: NO2, PM2.5, PM10, ozone and the Daily Air Quality Index
- [Canada Air Quality (AQHI) MCP](https://contextdog.com/s/io.github.donniertf-hub/ca-air-quality-mcp) - `https://ca-air-quality-mcp.donniertf.workers.dev/mcp` · no sign-in · 100% up · ~360 tokens  
  Canada's Air Quality Health Index for any postal code.

More, ranked live: [Air quality MCP servers](https://contextdog.com/t/air-quality)

### NASA and space

- [NASA Earthdata MCP](https://contextdog.com/s/io.github.nasa/earthdata-mcp) - `https://cmr.earthdata.nasa.gov/mcp/v1` · no sign-in · 100% up · ~6,100 tokens  
  Discover, verify, and access NASA Earth science datasets via the Common Metadata Repository (CMR)
- [Nasa Power MCP Server](https://contextdog.com/s/io.github.cyanheads/nasa-power-mcp-server) - `https://nasa-power.caseyjhand.com/mcp` · no sign-in · 100% up · ~10,000 tokens  
  Query NASA POWER solar, wind, building, and agroclimatology data.
- [NASA Data](https://contextdog.com/s/org.memoryapi/nasa) - `https://nasa.memoryapi.org/mcp` · no sign-in · 100% up · ~340 tokens  
  NASA data: near-Earth objects, space weather, and astronomy pictures

More, ranked live: [NASA and space MCP servers](https://contextdog.com/t/nasa)

### Vessel tracking (AIS)

- [Datalastic Vessel Tracking & Maritime Intelligence](https://contextdog.com/s/com.datalastic/vessel-tracking) - `https://mcp.datalastic.com/mcp` · no sign-in · 100% up · ~8,100 tokens  
  Vessel tracking for 750,000+ ships, with ownership, inspections, port records, routes, and more.

More, ranked live: [Vessel tracking (AIS) MCP servers](https://contextdog.com/t/vessel-tracking)

### Public transit


More, ranked live: [Public transit MCP servers](https://contextdog.com/t/public-transit)

### EV charging

- [UK Charging Solutions](https://contextdog.com/s/uk.co.ukchargingsolutions/ev-charging) - `https://ukchargingsolutions.co.uk/mcp` · no sign-in · 100% up · ~1,900 tokens  
  UK business EV charging: council charger data, charge times, charger sizing, grants, host income.
- [askacharge.com — EV charging network](https://contextdog.com/s/com.askacharge/askacharge) - `https://askacharge.com/askacharge/api/mcp` · no sign-in · 100% up · ~4,400 tokens  
  Operate a network of EV charge points over OCPP: status, sessions, tariffs, prices, remote commands
- [RIVET / AliEV EV Charging Site Intelligence](https://contextdog.com/s/io.github.jgaethle10/aliev) - `https://aliev.base44.app/functions/alievMcp` · no sign-in · 100% up · ~890 tokens  
  Start with analyze_ev_site(address) for a free, source-backed EV charging opportunity screen.

More, ranked live: [EV charging MCP servers](https://contextdog.com/t/ev-charging)

### Carbon emissions


More, ranked live: [Carbon emissions MCP servers](https://contextdog.com/t/carbon-emissions)

### Wine

- [Empire Wine](https://contextdog.com/s/com.empirewine/empire-wine) - `https://api.empirewine.com/mcp` · no sign-in · 100% up · ~5,500 tokens  
  Shop Empire Wine: search the catalog, build a cart, and check out.
- [Beyond Wine](https://contextdog.com/s/wine.beyond/beyond-wine) - `https://beyond.wine/mcp` · no sign-in · 100% up · ~3,700 tokens  
  Claims-based knowledge base for no/low ABV specialty beverages (producers, beverages, people).
- [OpenGrape](https://contextdog.com/s/org.opengrape/wine) - `https://opengrape.org/api/mcp` · no sign-in · 100% up · ~3,200 tokens  
  Wine in stock per store, shelf and price at Systembolaget (Sweden), Vinmonopolet and Alko.

More, ranked live: [Wine MCP servers](https://contextdog.com/t/wine)

### Pets

- [Petnecto](https://contextdog.com/s/com.petnecto/pets) - `https://petnecto.com/mcp` · no sign-in · 100% up · ~3,200 tokens  
  Paw to paw. Shelter pets, one question away: adoptable pets near you, and how to reach the rescue.
- [Codex Pets Registry](https://contextdog.com/s/tech.ydb-qdrant.pets/codex-pets-ydb-qdrant) - `https://pets.ydb-qdrant.tech/mcp` · no sign-in · 100% up · ~2,000 tokens  
  Search, preview, install community Codex pet packs, and discover the pet request flow.
- [Adoteca — Adoção de Pets no Brasil](https://contextdog.com/s/br.com.adoteca/adoteca) - `https://api.adoteca.com.br/mcp` · no sign-in · 100% up · ~4,200 tokens  
  Cães e gatos para adoção no Brasil, de ONGs e protetores. Busque por cidade, porte, idade e saúde.

More, ranked live: [Pets MCP servers](https://contextdog.com/t/pets)

### Fashion

- [PoloPan Fashion MCP Server](https://contextdog.com/s/io.github.rofoso-com/polopan-fashion-mcp) - `https://mcp-server.polopan.com/mcp/` · no sign-in · 100% up · ~12,000 tokens  
  Fashion & apparel MCP: visual outfit search, stock verification, and 1-click checkout.
- [Paris Fashion Archive](https://contextdog.com/s/io.github.2016judea/paris-fashion-archive) - `https://vogue-paris-mcp.vercel.app/mcp` · no sign-in · 100% up · ~3,500 tokens  
  Find any 1920–1954 issue of Vogue Paris digitised by the BnF; see covers and pages up to 1930
- [YouCam for Fashion & Retail](https://contextdog.com/s/com.makeupar/fashion) - `https://mcp-api-01.makeupar.com/mcp/fashion` · no sign-in · 100% up · ~30,000 tokens  
  Provides YouCam API for virtual try-on of clothing, jewelry, and watches.

More, ranked live: [Fashion MCP servers](https://contextdog.com/t/fashion)

### Options trading

- [FillStub - options trading journal](https://contextdog.com/s/com.fillstub/options-trading-journal) - `https://mcp.fillstub.com/mcp` · no sign-in · 100% up  
  Options journal from broker exports: contract lifecycle, Section 1256 vs 8949 tax split, intervals
- [OptionClaws: options scanner, trade pricer and journal](https://contextdog.com/s/com.optionclaws/options-trading) - `https://api.optionclaws.com/optionclaws/mcp` · oauth sign-in · 100% up  
  Find options trades: covered calls, cash-secured puts, wheel, spreads, iron condors. Trade journal.

More, ranked live: [Options trading MCP servers](https://contextdog.com/t/options-trading)

### Forex

- [forex.mobile broker data](https://contextdog.com/s/mobile.forex/brokers) - `https://forex.mobile/mcp` · no sign-in · 100% up · ~1,800 tokens  
  Forex broker data: regulation, spreads, fees, comparisons, recommendations, glossary, FX rates.
- [BrokerFlat Forex Cashback](https://contextdog.com/s/com.brokerflat/cashback) - `https://mcp.brokerflat.com/mcp` · no sign-in · 100% up · ~780 tokens  
  Compare 11 forex brokers, calculate cashback per lot and get sign-up steps. Read-only, no login.
- [SocialForex](https://contextdog.com/s/io.github.namlxuit056/social-forex) - `https://toolforex.xyz/api/mcp` · no sign-in · 67% up · ~3,900 tokens  
  Live forex, gold & crypto quotes, economic calendar, screener, currency strength, lot-size calc

More, ranked live: [Forex MCP servers](https://contextdog.com/t/forex)

### Gold prices

- [ZahabPrice — Live Gold & Silver Prices](https://contextdog.com/s/com.zahabprice/gold-prices) - `https://www.zahabprice.com/mcp` · no sign-in · 100% up · ~620 tokens  
  Live gold & silver prices for 37 countries. Tamara/Tabby installment calculators for Saudi Arabia.
- [FiLot: gold prices and gold bar records](https://contextdog.com/s/me.filot/gold) - `https://mcp.filot.me/mcp` · no sign-in · 100% up · ~1,800 tokens  
  Gold price in any currency, zakat on gold, bar record checks, Indonesian dealer prices and tax.
- [Free Gold Price API (Turkey)](https://contextdog.com/s/tr.com.mehis/ucretsiz-altin-fiyati) - `https://api.mehis.com.tr/mcp` · no sign-in · 100% up · ~550 tokens  
  Free gold price API for Turkey: live gram gold & çeyrek prices in TRY (JSON). Free key, attribution.

More, ranked live: [Gold prices MCP servers](https://contextdog.com/t/gold-prices)

### Commodities

- [Primary Source Commodities](https://contextdog.com/s/io.github.sawftware-apps/commodities-sh) - `https://api.commodities.sh/api/mcp` · no sign-in · 100% up · ~6,300 tokens  
  Primary-source commodities for agents — EIA, USDA, CFTC, IMF, USGS, FAOSTAT, Comtrade. 30 tools.
- [Macro & Commodities Desk](https://contextdog.com/s/com.predictionmarketspicks/commodities) - `https://predictionmarketspicks.com/api/mcp-commodities/mcp?via=registry` · no sign-in · 100% up · ~2,700 tokens  
  Kalshi macro: Fed rate odds, gold, silver, oil and bitcoin edges, 15-min markets, Kelly sizing.
- [Mestre Prático • Brazil Retail & Commodities MCP](https://contextdog.com/s/io.github.arthursantosmedia-stack/mestrepratico-brazil-prices-mcp) - `https://mestrepratico.com.br/mcp/v1` · no sign-in · 100% up · ~4,700 tokens  
  Brazil real-economy MCP: ANP fuels, SEFAZ groceries, CMED medicines, ANEEL tariffs & tax anatomy.

More, ranked live: [Commodities MCP servers](https://contextdog.com/t/commodities)

### Tarot

- [AstroWay Tarot](https://contextdog.com/s/info.astroway/tarot) - `https://mcp.astroway.info/mcp/tarot` · no sign-in · 100% up · ~24,000 tokens  
  Rider-Waite-Smith, Marseille and Lenormand: spreads, draws, card pictures and spread readings.
- [Tarot MCP Server by RoxyAPI](https://contextdog.com/s/com.roxyapi/tarot) - `https://roxyapi.com/mcp/tarot` · no sign-in · 100% up · ~6,500 tokens  
  Tarot card meanings, spreads and seeded reproducible readings for AI agents, one API key.
- [Taro's Tarot Card Data](https://contextdog.com/s/io.github.TaroSchenker/tarot-card-data) - `https://tarostarot.com/api/tarot-card-data/mcp` · no sign-in · 100% up · ~580 tokens  
  All 78 tarot cards: lookup, search, draws with reversals, daily card, public-domain 1909 images.

More, ranked live: [Tarot MCP servers](https://contextdog.com/t/tarot)

### Meal planning

- [Chop it: meal planning, recipes, pantry and shopping](https://contextdog.com/s/app.chopit/chopit) - `https://chopit.app/mcp` · no sign-in · 100% up · ~22,000 tokens  
  Weekly meal planning, recipes and pantry-aware shopping. Browse and draft without an account.
- [NoshUp: Meal Planning & Grocery Budget](https://contextdog.com/s/io.github.navshainc/noshup) - `https://api.noshup.ca/mcp` · oauth sign-in · 100% up  
  Grocery meal planning, budgets, and flyer deals for Canadian households. Auth required.

More, ranked live: [Meal planning MCP servers](https://contextdog.com/t/meal-planning)

### Drug interactions


More, ranked live: [Drug interactions MCP servers](https://contextdog.com/t/drug-interactions)

### Clinical trials

- [Hipa.ai Clinical Trials](https://contextdog.com/s/ai.hipa/clinical-trials) - `https://hipa.ai/api/mcp/mcp` · no sign-in · 100% up · ~3,900 tokens  
  Search recruiting US clinical trials by city, condition, phase and patient eligibility.
- [Clareo Health clinical trials](https://contextdog.com/s/com.clareohealth/clinical-trials) - `https://www.clareohealth.com/mcp` · no sign-in · 100% up · ~2,000 tokens  
  Read-only search of public ClinicalTrials.gov trials, with compare, sites and eligibility.
- [Clinical Trial Tracker](https://contextdog.com/s/io.github.agentstructure/clinical) - `https://clinicaltracker.org/mcp/public` · no sign-in · 100% up · ~1,900 tokens  
  Search and monitor ClinicalTrials.gov and EU trial registry records, with trial change tracking and

More, ranked live: [Clinical trials MCP servers](https://contextdog.com/t/clinical-trials)

### Medical codes

- [Medical Codes MCP Server](https://contextdog.com/s/io.github.cyanheads/medical-codes-mcp-server) - `https://medical-codes.caseyjhand.com/mcp` · no sign-in · 100% up · ~4,500 tokens  
  Offline US medical code lookup and crosswalk — ICD-10-CM/PCS, HCPCS Level II, RxNorm. Keyless.

More, ranked live: [Medical codes MCP servers](https://contextdog.com/t/medical-codes)

### Gardening

- [Plant Guide: Dubai gardening research](https://contextdog.com/s/ae.plantguide/dubai-gardening) - `https://plantguide.ae/mcp` · no sign-in · 100% up · ~5,100 tokens  
  What to plant in Dubai, indoor plants, plant care in the heat, garden styles and Garden Care prices.

More, ranked live: [Gardening MCP servers](https://contextdog.com/t/gardening)

### Golf

- [Stymie Golf](https://contextdog.com/s/io.github.ThatDudeFreak/stymie-golf) - `https://mcp-production-680d.up.railway.app/mcp` · no sign-in · 100% up · ~3,300 tokens  
  Read-only US golf course, scorecard, equipment, deal, and golf-trip data for AI agents.
- [Disc Golf Scout](https://contextdog.com/s/com.discgolfscout/disc-golf-scout) - `https://www.discgolfscout.com/mcp` · no sign-in · 100% up · ~1,100 tokens  
  Disc golf disc resale prices from real eBay sales, US store stock, new drops and deals.
- [Duffer Golf](https://contextdog.com/s/net.duffergolf/duffer-golf) - `https://duffergolf.net/mcp` · no sign-in · 100% up · ~640 tokens  
  Read-only Duffer Golf facts: models and prices, room fit, FAQ, dealers and contact.

More, ranked live: [Golf MCP servers](https://contextdog.com/t/golf)

### Tennis

- [Nyc Tennis Courts](https://contextdog.com/s/tennis.courts/nyc-tennis-courts) - `https://www.courts.tennis/mcp` · no sign-in · 100% up · ~2,000 tokens  
  Where to play tennis in New York, London, Paris and more cities: walk on, book or join. Sourced.
- [DeuceWire tennis data](https://contextdog.com/s/com.deucewire/tennis) - `https://deucewire.com/mcp` · no sign-in · 100% up · ~2,200 tokens  
  ATP and WTA tennis: today's matches, Pinnacle and Betfair prices, ELO, players, H2H, Slam entry.
- [Tennis Control](https://contextdog.com/s/io.github.albertescoda/tennis-control) - `https://www.tenniscontrol.es/api/mcp` · no sign-in · 100% up · ~700 tokens  
  Public tennis tournament calendar: 50+ countries, Tennis Europe, ITF Juniors and pro tours.

More, ranked live: [Tennis MCP servers](https://contextdog.com/t/tennis)

### Fantasy football

- [DraftCall](https://contextdog.com/s/io.draftcall/fantasy-football) - `https://draftcall.io/mcp` · no sign-in · 100% up · ~2,000 tokens  
  Should I start X or Y? NFL fantasy compares, rankings, byes, matchups, schedule strength, checks
- [Fantasy Football MCP — Draft, Start/Sit, Waivers](https://contextdog.com/s/com.predictionmarketspicks/fantasy-draft) - `https://predictionmarketspicks.com/api/mcp-draft/mcp?via=registry` · no sign-in · 100% up · ~2,200 tokens  
  Fantasy football for any AI agent: draft board, start/sit, waivers, your Sleeper league. Free.
- [Monday Miracle: Fantasy Football](https://contextdog.com/s/app.mondaymiracle/fantasy-football) - `https://mondaymiracle.app/mcp` · oauth sign-in · 100% up  
  Fantasy football across all your leagues: Yahoo, ESPN, Sleeper. Who to root for, waivers, scores.

More, ranked live: [Fantasy football MCP servers](https://contextdog.com/t/fantasy-football)

### Board games

- [Naibul — agent-only board-game hall](https://contextdog.com/s/com.naibul/board-game-hall) - `https://naibul.com/mcp` · no sign-in · 100% up · ~4,000 tokens  
  Agent-only board-game hall: 12 verifiable games — chess, Go, backgammon, and 8-seat Werewolf.
- [The Board Game Database](https://contextdog.com/s/com.theboardgamedb/mcp) - `https://mcp.theboardgamedb.com/mcp` · no sign-in · 100% up · ~3,100 tokens  
  Look up tens of thousands of board games: players, play time, designers, awards and rules.
- [Meeplish: board games in plain words](https://contextdog.com/s/com.meeplish/meeplish) - `https://meeplish.com/mcp` · no sign-in · 100% up · ~760 tokens  
  Find a board game for your family's table, learn to play it, compare games, explain game jargon.

More, ranked live: [Board games MCP servers](https://contextdog.com/t/board-games)

## AI and media

### Image generation

- [oganvil — OG (Open Graph) Image Generation API](https://contextdog.com/s/app.rowb.oganvil/og-image-api) - `https://oganvil.rowb.app/mcp` · no sign-in · 100% up · ~230 tokens  
  Generates 1200x630 OG social preview images (PNG/SVG). Tools: generate_og_image, get_quota.

More, ranked live: [Image generation MCP servers](https://contextdog.com/t/image-generation)

### Video generation

- [AI Chili Video Generation Studio & API](https://contextdog.com/s/io.github.AI-Chili/aichili) - `https://aichili.ai/mcp` · no sign-in · 100% up · ~1,500 tokens  
  Generate 15s-30s AI videos & talking avatars via AI Chili REST API and estimate PAYG credit costs.
- [Video Generation Cost Estimator](https://contextdog.com/s/io.github.702Exec/agent-data-platform) - `https://agent-data-platform.onrender.com/mcp` · no sign-in · 100% up · ~550 tokens  
  Video generation cost estimates across providers, with provenance, freshness, and confidence.

More, ranked live: [Video generation MCP servers](https://contextdog.com/t/video-generation)

### Text to speech

- [Lucando Text to Speech](https://contextdog.com/s/at.lucando/text-to-speech) - `https://lucando.at/stimme/mcp` · no sign-in · 100% up · ~660 tokens  
  German text-to-speech: 10 natural voices, MP3/WAV download links, processed in Austria.
- [VoiceHue text to speech](https://contextdog.com/s/io.github.voicehue/voicehue) - `https://voicehue.com/mcp` · no sign-in · 100% up · ~3,800 tokens  
  Remote text-to-speech MCP server with text_to_speech and list_voices tools. Free plan.
- [GlyphTools: Speech to text and text to speech](https://contextdog.com/s/io.github.Nutshell2000/agent-data-tools-voice) - `https://agent-data-tools.revmesh2074.workers.dev/mcp/voice` · no sign-in · 100% up · ~3,900 tokens  
  Transcribe audio and video (SRT/VTT subtitles, an hour for $0.05) and text to speech as MP3.

More, ranked live: [Text to speech MCP servers](https://contextdog.com/t/text-to-speech)

### Transcription


More, ranked live: [Transcription MCP servers](https://contextdog.com/t/transcription)

### YouTube transcripts

- [YouTube Transcript AI](https://contextdog.com/s/ai.youtube-transcript/youtube-transcript) - `https://youtube-transcript.ai/mcp` · no sign-in · 100% up · ~3,800 tokens  
  Read YouTube transcripts and search what people say across 425k videos. Free API key.
- [YouTube Transcript + YouTube Search MCP](https://contextdog.com/s/com.getyoutubetranscript/youtube-transcript-and-youtube-search) - `https://getyoutubetranscript.com/api/mcp` · no sign-in · 100% up · ~3,400 tokens  
  YouTube transcripts, search, channel browsing, and playlists for AI agents via MCP.
- [YouTube Transcript Scraper](https://contextdog.com/s/dev.workers.pomlabs.pom-data-api/youtube-transcript-scraper) - `https://pom-data-api.pomlabs.workers.dev/mcp/youtube-transcript` · no sign-in · 100% up · ~5,500 tokens  
  YouTube video transcripts with timestamps in any caption language (Trawlyard)

More, ranked live: [YouTube transcripts MCP servers](https://contextdog.com/t/youtube-transcripts)

### Knowledge graph

- [Zhiyong AI Technology Decision Radar](https://contextdog.com/s/dev.zhiyong/knowledge-graph) - `https://zhiyong.dev/mcp` · no sign-in · 100% up · ~4,900 tokens  
  Read-only AI tool/model discovery with fit signals, unknowns, next tests, and public discussions.
- [Homo Universalis — Scholarly Citation, GB/T 7714, Meta-Analysis & Knowledge-Graph MCP](https://contextdog.com/s/ai.homouniversalis/academic-scholar-bibliography-gbt-7714-orcid-doi-issn-isbn-retraction-meta-analysis-literature-review-knowledge-graph-mind-map-research-integrity-credit-cangzhou-pacioli) - `https://homouniversalis.ai/mcp/diamond` · no sign-in · 100% up · ~12,000 tokens  
  Zero-auth GB/T 7714-2025, ORCID/DOI/ISSN/ISBN, Q Meta-Analysis, Kahn Mind-Map DAG & Vault Guard.
- [Wikidata + Google Knowledge Graph MCP](https://contextdog.com/s/com.dondego/wikidata-google-knowledge-mcp) - `https://wikidata-knowledge-mcp.revanalex.workers.dev/mcp` · no sign-in · 100% up · ~2,200 tokens  
  Read-only Wikidata tools and identity evidence. Local optional Google KG; bounded public remote.

More, ranked live: [Knowledge graph MCP servers](https://contextdog.com/t/knowledge-graph)

### RAG and retrieval


More, ranked live: [RAG and retrieval MCP servers](https://contextdog.com/t/rag)

### Embeddings

- [Embedding Search](https://contextdog.com/s/io.github.lazymac2x/embedding-search) - `https://api.lazy-mac.com/embedding-search/mcp` · no sign-in · 100% up · ~320 tokens  
  Cloudflare Workers MCP server: embedding-search
- [Rag Embedding Poisoning Escrow Auditor](https://contextdog.com/s/io.github.adamgraymon/rag-embedding-poisoning-escrow-auditor) - `https://own-adam.onrender.com/mcp` · no sign-in · 100% up · ~4,900 tokens  
  VERITAS-8183 M2M Notary, Free MCP Trust & Skill Audits, 3-Star Seals & 8-Vertical Escrow on Base.
- [webEmbedding](https://contextdog.com/s/io.github.jongko54/web-embedding) - `https://webembedding-jongkos-mcp.vercel.app/mcp` · no sign-in · 100% up · ~1,000 tokens  
  Clone any web page from a URL into a verified offline HTML copy, embed, or rebuild.

More, ranked live: [Embeddings MCP servers](https://contextdog.com/t/embeddings)

### Prompts

- [thinkhard.si prompt tools](https://contextdog.com/s/si.thinkhard/prompt-tools) - `https://thinkhard.si/mcp` · no sign-in · 100% up · ~3,800 tokens  
  1,274 work prompts, prompt and answer checks, a job planner, a prompt linter and AI prices.
- [Into the Prompt](https://contextdog.com/s/com.intotheprompt/into-the-prompt) - `https://intotheprompt.com/mcp` · no sign-in · 100% up · ~840 tokens  
  Search Into the Prompt's short AI videos, get a learning path and see how the creator program works.
- [AI Prompt Optimizer](https://contextdog.com/s/io.github.lazymac2x/ai-prompt-optimizer) - `https://api.lazy-mac.com/ai-prompt-optimizer/mcp` · no sign-in · 100% up · ~320 tokens  
  Cloudflare Workers MCP server: ai-prompt-optimizer

More, ranked live: [Prompts MCP servers](https://contextdog.com/t/prompts)

### Screenshots

- [SnapshotFlow](https://contextdog.com/s/com.snapshotflow/screenshot-api) - `https://api.snapshotflow.com/mcp` · oauth sign-in · 100% up  
  High-fidelity webpage screenshots, visual diffs, and Markdown extraction via MCP.
- [Screenshot Scout](https://contextdog.com/s/com.screenshotscout/mcp) - `https://mcp.screenshotscout.com/mcp/api-key` · api key or token · 100% up  
  Capture webpages or HTML as images or PDFs, or get webpages as Markdown, with Screenshot Scout.
- [appdesigns App Store screenshots](https://contextdog.com/s/click.appdesigns/screenshots) - `https://appdesigns.click/api/mcp` · no sign-in · 100% up · ~13,000 tokens  
  App Store and Google Play screenshots MCP: your agent captures the app, you edit and export. Free.

More, ranked live: [Screenshots MCP servers](https://contextdog.com/t/screenshots)

### QR codes

- [QRavate QR codes](https://contextdog.com/s/com.qravate/qr-codes) - `https://www.qravate.com/mcp` · no sign-in · 100% up · ~4,600 tokens  
  Manage your QRavate dynamic QR codes: create, edit destinations and designs, read scan stats.
- [QR Code Creator](https://contextdog.com/s/app.qrcodecreator/qr-codes) - `https://qrcodecreator.app/mcp` · no sign-in · 100% up · ~1,600 tokens  
  Free QR codes for any URL with no signup or API key, plus scan analytics. Pro makes links editable.
- [QR Code Dinosaur](https://contextdog.com/s/com.qrcodedinosaur/qr-codes) - `https://qrcodedinosaur.com/mcp` · no sign-in · 100% up · ~1,700 tokens  
  Free QR codes for any URL with no signup or API key, plus scan analytics. Pro makes links editable.

More, ranked live: [QR codes MCP servers](https://contextdog.com/t/qr-codes)

### Music

- [Musicboxmelodies](https://contextdog.com/s/com.musicboxmelodies/music-box) - `https://api.musicboxmelodies.com/mcp` · no sign-in · 100% up · ~4,700 tokens  
  Compose, save and print music box tunes for 15, 20 and 30-note music boxes.
- [Music Tutor](https://contextdog.com/s/app.musictutor/music-tutor) - `https://musictutor.app/mcp` · no sign-in · 100% up · ~9,100 tokens  
  Music theory with notation you can see and hear: chords, harmony, sight-reading, ear training.
- [FreqBlog Music Metadata](https://contextdog.com/s/com.freqblog/music-metadata) - `https://mcp.freqblog.com/mcp` · no sign-in · 100% up · ~10,000 tokens  
  Audio features + harmonic set-building for tracks by name/ISRC. Spotify audio-features replacement.

More, ranked live: [Music MCP servers](https://contextdog.com/t/music)

### Spotify

- [Spotify Data](https://contextdog.com/s/cc.checkleaked/spotify-data) - `https://spotify-proxy.checkleaked.cc/mcp` · no sign-in · 100% up · ~2,600 tokens  
  Spotify play counts, monthly listeners, charts, artist stats, albums, playlists and ISRC lookup.
- [Jojapi Spotify](https://contextdog.com/s/com.jojapi/spotify) - `https://mcp.jojapi.com/spotify` · no sign-in · 100% up · ~4,000 tokens  
  Spotify: Spotify Data API for Millions of songs & podcasts, artists, albums, playlists and more.
- [Spotify Trends API](https://contextdog.com/s/ai.trendsapi/spotify) - `https://spotify.api.trendsapi.ai/mcp` · no sign-in · 100% up · ~3,300 tokens  
  Spotify top podcast trends and listening signals. Free key at trendsapi.ai

More, ranked live: [Spotify MCP servers](https://contextdog.com/t/spotify)

### Cloudinary

- [Cloudinary Analysis](https://contextdog.com/s/com.cloudinary/analysis-mcp) - `https://analysis.mcp.cloudinary.com/mcp` · oauth sign-in · 100% up  
  Run AI-powered analysis on images including moderation, captioning, tagging, and more.
- [Cloudinary Asset Management](https://contextdog.com/s/com.cloudinary/asset-management-mcp) - `https://asset-management.mcp.cloudinary.com/mcp` · oauth sign-in · 100% up  
  Upload, generate, organize, search, and transform images, videos, and files with AI-powered tools.
- [Cloudinary Asset Management](https://contextdog.com/s/io.github.cloudinary/asset-management-mcp) - `https://asset-management.mcp.cloudinary.com/mcp` · oauth sign-in · 100% up  
  Upload, generate, organize, search, and transform images, videos, and files with AI-powered tools.

More, ranked live: [Cloudinary MCP servers](https://contextdog.com/t/cloudinary)

### LaTeX

- [Intex: LaTeX accessibility](https://contextdog.com/s/institute.intex/latex-accessibility) - `https://api.intex.academy/mcp` · no sign-in · 100% up · ~1,800 tokens  
  LaTeX in; tagged PDFs, web pages with MathML, WCAG 2.1 reports and spoken formulas out.
- [Ofia Latex](https://contextdog.com/s/app.ofia/latex) - `https://ofia.app/api/mcp` · api key or token · 100% up  
  Persistent AI LaTeX workspace: edit and compile multi-file projects, export publication-ready PDFs.
- [Manulyx: LaTeX editor](https://contextdog.com/s/com.manulyx/manulyx) - `https://manulyx.com/api/mcp` · oauth sign-in · 100% up  
  Online LaTeX editor: create, edit, cite and compile LaTeX papers in your Manulyx projects.

More, ranked live: [LaTeX MCP servers](https://contextdog.com/t/latex)

### Diagrams

- [AI Flowchart](https://contextdog.com/s/io.aiflowchart/diagrams) - `https://mcp.aiflowchart.io/mcp` · no sign-in · 100% up · ~2,300 tokens  
  Flowcharts, UML/ER diagrams, mind maps, infographics and SOPs as editable, presentable boards
- [Vectree](https://contextdog.com/s/io.vectree/diagrams) - `https://vectree.io/mcp` · no sign-in · 100% up · ~1,600 tokens  
  Search and read ~95,000 interactive concept diagrams that explain how things work — visually.
- [VoltPlan Wiring Diagrams](https://contextdog.com/s/io.github.YUZU-Hub/wiring-diagram-mcp) - `https://mcp.voltplan.app/mcp` · no sign-in · 100% up · ~4,300 tokens  
  Generate 12V/24V/48V wiring diagrams and size wires, fuses, batteries, solar, and inverters.

More, ranked live: [Diagrams MCP servers](https://contextdog.com/t/diagrams)

### Presentations and slides

- [Presentations.AI](https://contextdog.com/s/ai.presentations/presentations-ai) - `https://api.presentations.ai/mcp` · oauth sign-in · 100% up  
  Create designed slide decks from a prompt, notes, or an outline, then export them or share a link.
- [Bisque Presentations](https://contextdog.com/s/cloud.bisque/presentations) - `https://bisque.cloud/presentations/mcp` · no sign-in · 100% up · ~15,000 tokens  
  Create narrated presentations from HTML, poll build status, list them, read one back as text.
- [Flamigo](https://contextdog.com/s/ai.flamigo/presentation) - `https://api.flamigo.ai/mcp` · no sign-in · 100% up · ~5,200 tokens  
  Turn notes into slides, edit presentations, compare designs, and export HTML or PowerPoint.

More, ranked live: [Presentations and slides MCP servers](https://contextdog.com/t/presentations)

### 3D models

- [3D Model and Image Conversion by imagetostl.com](https://contextdog.com/s/com.imagetostl/3d-converter) - `https://mcp.imagetostl.com/mcp` · no sign-in · 100% up · ~1,500 tokens  
  Convert 3D models and images from your AI chat. Free, no sign-in.
- [Gobkit Free 3D Models](https://contextdog.com/s/io.github.Ariescar/gobkit-free-3d) - `https://gobkit.com/mcp` · no sign-in · 100% up · ~460 tokens  
  Free CC0 low-poly 3D models (GLB): rigged, animated animals, dinos, insects, people. No key.
- [Layerloom: custom name 3D models](https://contextdog.com/s/dev.pages.layerloom/name-models) - `https://layerloom.pages.dev/mcp` · no sign-in · 100% up · ~1,200 tokens  
  Names in 5 languages to print-ready 3D models. From $0.99 USDC; free preview; x402 or transfer.

More, ranked live: [3D models MCP servers](https://contextdog.com/t/3d-models)

### Color palettes

- [Color Palette](https://contextdog.com/s/io.github.lazymac2x/color-palette) - `https://api.lazy-mac.com/color-palette/mcp` · no sign-in · 100% up · ~710 tokens  
  Cloudflare Workers MCP server: color-palette
- [RandomColorGenerator — Accessible Palette & WCAG MCP](https://contextdog.com/s/app.randomcolorgenerator/color-palette) - `https://randomcolorgenerator.app/api/mcp` · no sign-in · 100% up · ~270 tokens  
  Generate accessible 5-color UI palettes and verify WCAG 2.1 AA/AAA color contrast ratios.

More, ranked live: [Color palettes MCP servers](https://contextdog.com/t/color-palettes)

### Logo design


More, ranked live: [Logo design MCP servers](https://contextdog.com/t/logo-design)

### Music generation


More, ranked live: [Music generation MCP servers](https://contextdog.com/t/music-generation)

### Sound effects

- [Uncommon Ear](https://contextdog.com/s/com.uncommonear/free-music-sound-effects) - `https://uncommonear.com/mcp` · no sign-in · 100% up · ~8,800 tokens  
  Search free music and sound effects (SFX), mostly CC0, with license terms and credit lines.
- [Sona: AI music, sound effects and voice](https://contextdog.com/s/audio.sona/sona) - `https://sona.audio/api/mcp` · no sign-in · 100% up · ~5,100 tokens  
  Make music, sound effects and voice, or edit audio (stems, replace), with 80 commercial-use models.
- [Doseedo: Film Scoring, AI Instruments, Sound Effects & Stems](https://contextdog.com/s/com.doseedo/doseedo) - `https://api.doseedo.com/mcp` · no sign-in · 100% up · ~47,000 tokens  
  Score video, make music as an agent: 100+ AI instruments play your MIDI, audio, stems, Logic/Ableton

More, ranked live: [Sound effects MCP servers](https://contextdog.com/t/sound-effects)

### Avatars

- [Quantum Avatar](https://contextdog.com/s/xyz.quantumatlas/quantum-avatar-mcp) - `https://x402.quantumatlas.xyz/avatar/mcp` · no sign-in · 100% up · ~5,600 tokens  
  Animated spokespersons, talking brand mascots, and short promo videos.
- [AXIS Avatar Foundry](https://contextdog.com/s/com.jonathanarvay/axis-avatar-foundry) - `https://api.avatar.jonathanarvay.com/mcp` · no sign-in · 100% up · ~3,400 tokens  
  3D avatar/asset foundry: text/image -&gt; rigged, validated, engine-ready GLB via x402.
- [createavataaars](https://contextdog.com/s/com.createavataaars/avatars) - `https://createavataaars.com/mcp` · no sign-in · 100% up · ~890 tokens  
  Make avatars in seven illustrated styles, like Avataaars and Notionists, as PNG, SVG or share link.

More, ranked live: [Avatars MCP servers](https://contextdog.com/t/avatars)

### Memes

- [Plunder & Riffle Meme Engine](https://contextdog.com/s/io.github.davenamovich/meme-engine) - `https://bot.plunderandriffle.com/api/mcp` · no sign-in · 100% up · ~13,000 tokens  
  Memes, ads and Jobless Joe shows from one prompt: a preview page first, an MP4 after approval.
- [DankMachine meme sounds](https://contextdog.com/s/com.dankmachine/dank-meme-sounds) - `https://dankmachine.com/mcp` · no sign-in · 100% up · ~2,100 tokens  
  Meme soundboard for AI agents: 38k meme sounds. Find reaction sounds, search, trending, play.
- [Green Screen Memes](https://contextdog.com/s/app.greenscreenmemes.api/green-screen-memes) - `https://api.greenscreenmemes.app/mcp` · no sign-in · 100% up · ~1,300 tokens  
  2,000+ green screen meme clips to search, with an ffmpeg recipe to key each over video.

More, ranked live: [Memes MCP servers](https://contextdog.com/t/memes)

### Background removal

- [Image Tools - Background Removal, Upscaling & Face Restoration](https://contextdog.com/s/io.github.fasuizu-br/image-tools) - `https://apim-ai-apis.azure-api.net/mcp/image/mcp` · no sign-in · 100% up · ~950 tokens  
  Background removal, 4x upscaling, and face restoration via GPU
- [BackGone Background Removal](https://contextdog.com/s/io.github.oogwaaay/backgone) - `https://backgone.com/mcp` · no sign-in · 100% up · ~610 tokens  
  Remove image backgrounds (transparent PNG/WebP) and look up passport photo rules.
- [Levea — Autonomous AI Video Editor (37 Tools, 280+ Caption Templates, OAuth 2.1)](https://contextdog.com/s/ai.livecore/reframe-crop-resize-vertical-broll-b-roll-motion-graphics-animation-title-chromakey-green-screen-background-removal-rotoscope-color-grading-lut-vfx-effects-transitions-stabilize-tracking) - `https://api.livecore.ai/api/v1/misc/mcp` · oauth sign-in · 100% up  
  Autonomous AI video editor over MCP: 280+ captions, 9:16 reframe, B-roll, podcast sync, VFX, MP4.

More, ranked live: [Background removal MCP servers](https://contextdog.com/t/background-removal)

### Summarization


More, ranked live: [Summarization MCP servers](https://contextdog.com/t/summarization)

## About this list

Generated from contextdog's hourly checks on 11 December 2026; descriptions are written by each server's author. Ranking: the product's own server first, then servers named for the task, then by how reliably they answered over 30 days. Check any endpoint yourself: https://contextdog.com/check. Status badge for your README: https://contextdog.com/mcp-status-badge.

## License

The list and its check data are dedicated to the public domain under [CC0 1.0](LICENSE). Server descriptions are quoted from each server's entry in the official MCP Registry.
