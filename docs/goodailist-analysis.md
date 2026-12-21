# Top Open-Source AI Repos: Analysis for Vitalik

> Research compiled from goodailist.com's curated repo list and supplementary sources
> (Dec 2026). Note: goodailist.com was not directly accessible from the research
> environment; this analysis cross-references multiple ranking sites, GitHub trending
> data, and curated lists to reconstruct and expand upon the repos typically featured
> on that site.

---

## 1. Tools to Integrate NOW

These deliver immediate value given your current stack (Claude Code, Ghostty, tmux,
Playwright, YNAB, Screenpipe, macOS M-series).

---

### 1.1 career-ops

- **GitHub:** https://github.com/career-ops-hq/career-ops
- **Stars:** ~90k (Dec 2026)
- **License:** MIT

**What it does:** An AI-powered job search agent that runs inside your AI coding CLI
(Claude Code, Codex, OpenCode). It scrapes job boards, scores postings 1–5 against
your CV, drafts ATS-friendly resumes and cover letters, and preps interview questions.
Critically, it *never sends or submits anything* — you press Submit. All data stays
local.

**Why for you:** This is CareerOS's missing engine. Instead of building job scraping
and scoring from scratch, career-ops gives you a production-grade pipeline that
already runs in Claude Code. You can wrap it into CareerOS as the job-discovery
layer and focus your effort on the unique parts: interview tracking, networking
CRM, application state machine.

**Integration effort:** Drop-in (runs in Claude Code already)

**Concerns:** AGPL-3.0 — check if the license changed from early reports of MIT.
Heavy Claude API usage for scoring if you have many postings. The "never submits"
philosophy matches your human-in-the-loop preference perfectly.

---

### 1.2 Firecrawl

- **GitHub:** https://github.com/mendableai/firecrawl
- **Stars:** ~127k (Dec 2026)
- **License:** AGPL-3.0 (self-hostable)

**What it does:** Turns any URL into clean, structured Markdown, HTML, or extracted
data ready for LLMs. Handles JavaScript-rendered pages, sitemaps, and batch crawling.
Self-hostable with Docker.

**Why for you:** Direct building block for Hawker (marketplace scraping needs clean,
structured data from listing pages) and CareerOS (job board scraping). Firecrawl's
structured extraction with schema definitions means you define what a "listing" or
"job posting" looks like and get clean JSON back. Replaces brittle CSS selector
scraping. Also useful for any Claude Code MCP workflow that needs web data.

**Integration effort:** Weekend project (Docker self-host, then API calls)

**Concerns:** AGPL-3.0 means your consuming code may need to be open-source if you
distribute it. Self-hosting requires a server. The hosted API has generous free tier
but costs scale with volume.

---

### 1.3 Browser-Use

- **GitHub:** https://github.com/browser-use/browser-use
- **Stars:** ~78k (Dec 2026)
- **License:** MIT

**What it does:** Python framework that lets AI agents control a real browser via
natural language. Built on Playwright. You describe tasks ("go to eBay, search for
X, extract the top 5 listings with prices") and the agent navigates, clicks, scrolls,
and extracts autonomously.

**Why for you:** You already use Playwright. Browser-Use adds an AI layer on top,
perfect for Hawker's marketplace automation where pages have anti-bot measures or
complex JS-rendered content that plain HTTP scraping can't handle. Can also automate
job application form-filling for CareerOS (with human approval before submit).

**Integration effort:** Weekend project (Python, sits on your existing Playwright)

**Concerns:** Autonomous browsing can be unpredictable — always human-in-the-loop
for anything that submits. Rate limiting and anti-bot detection still apply. CPU-heavy
for running headless Chrome.

---

### 1.4 n8n

- **GitHub:** https://github.com/n8n-io/n8n
- **Stars:** ~199k (Dec 2026)
- **License:** Sustainable Use License (fair-code, free for personal use)

**What it does:** Visual workflow automation platform with 400+ integrations. Think
Zapier but self-hosted and free. Has native AI agent nodes for building LLM-powered
automations, RAG pipelines, and tool-calling workflows.

**Why for you:** The glue layer for everything. Connect your tools without writing
custom integration code: YNAB webhooks → notifications, Linear updates → Slack/email,
marketplace alerts → Telegram, job board monitoring → CareerOS pipeline. The AI
agent node can call Claude for classification/scoring. Self-hosted means your data
stays local.

**Integration effort:** Weekend project (Docker, then visual workflow building)

**Concerns:** Fair-code license means free for personal use but requires a license
for commercial distribution. Can be a resource hog on a Mac Mini if running many
workflows. The visual builder is powerful but can become spaghetti at scale.

---

### 1.5 Ollama

- **GitHub:** https://github.com/ollama/ollama
- **Stars:** ~191k (Dec 2026)
- **License:** MIT

**What it does:** Run LLMs locally on your Mac with one command. Supports Llama,
Mistral, Gemma, Phi, and many others. Native Apple Silicon optimization. Simple
API compatible with OpenAI format.

**Why for you:** Local-first AI that respects your privacy philosophy. Use it for
tasks where you don't want data leaving your machine: ADHD pattern analysis in
focuspipe, marketplace listing classification in Hawker, resume screening in
CareerOS. Saves Claude API costs for routine classification tasks. Many of the
other tools in this list (Khoj, Laya, Screenpipe) use Ollama as their local backend.

**Integration effort:** Drop-in (`brew install ollama`, then `ollama run llama3.2`)

**Concerns:** Quality gap vs Claude for complex reasoning. M-series Macs handle
7B–13B models well; 70B+ models are slow even on M4 Max. Storage: each model is
4–8GB.

---

### 1.6 Laya

- **GitHub:** https://github.com/layahq/laya (verify exact URL)
- **Stars:** Small (~6 stars as of mid-2026, likely grown since)
- **License:** Check repo

**What it does:** Local-first notification command center for Slack, Gmail, GitHub,
Jira and more. Uses local LLMs (Ollama/LM Studio) or cloud models (Claude, GPT via
LiteLLM) to triage, summarize, and surface actionable notifications. Turns
notification chaos into approved actions.

**Why for you:** ADHD + notification overload is a killer combo. Laya aggregates
across your tools (Linear, GitHub, email) and uses AI to surface what actually
matters. Pairs with focuspipe's monitoring — focuspipe watches your attention,
Laya watches your notifications. Local-first architecture matches your privacy needs.

**Integration effort:** Weekend project

**Concerns:** Very early-stage project. May need contribution to stabilize. But the
architecture is right for your needs.

---

### 1.7 Khoj

- **GitHub:** https://github.com/khoj-ai/khoj
- **Stars:** ~25k+ (Dec 2026)
- **License:** AGPL-3.0

**What it does:** Self-hosted AI assistant that indexes your personal files — Obsidian
vaults, PDFs, org-mode files, notes — and makes them searchable via natural language.
Runs locally with Ollama or connects to cloud models. Has a web UI, Obsidian plugin,
and Emacs integration.

**Why for you:** Your "second brain" that actually works passively. Drop your project
notes, research, job search materials, and financial docs into Khoj and query them
naturally. The Obsidian plugin means you can keep your existing note workflow. For
someone with ADHD, being able to ask "what was that thing I was researching last
Tuesday about marketplace APIs?" is transformative.

**Integration effort:** Weekend project (Docker Compose, ~30 min setup)

**Concerns:** AGPL-3.0 license. Indexing large vaults takes time. Quality depends
heavily on the model you use (Ollama models are weaker than Claude for nuanced
retrieval).

---

## 2. Tools Worth Watching

Not ready for integration yet, but promising for your specific use cases.

---

### 2.1 Screenpipe (continued evaluation)

- **GitHub:** https://github.com/mediar-ai/screenpipe
- **Stars:** ~16k+ (Dec 2026)
- **License:** Disputed (MIT vs source-available, check LICENSE file)

**What it does:** 24/7 screen and audio recording with AI-powered search. Captures
screenshots on meaningful events (app switches, clicks, typing pauses) rather than
constantly. Local SQLite storage. MCP server available.

**Why for you:** You're already evaluating it. The MCP server integration with Claude
Code is the killer feature — your AI assistant knows what you've been doing. For
focuspipe, Screenpipe's event data could feed your ADHD monitoring: detect
context-switching frequency, time-on-task, distraction patterns. The "captures on
events" approach is more privacy-friendly than constant recording.

**Status:** Watch — license ambiguity needs resolution before deep integration.
Security researchers found exposed instances in early 2026, so self-hosting config
matters.

**Integration effort:** Significant (MCP integration exists, but building focuspipe
analytics on top of its data needs custom work)

---

### 2.2 ADHD Focus Mate

- **GitHub:** https://github.com/skainguyen1412/adhd-focus-mate
- **Stars:** Small
- **License:** MIT

**What it does:** macOS menu bar app that uses AI to monitor your screen and detect
when you lose focus. Unlike timers, it understands *what* you're looking at and
gently nudges you back to your stated task.

**Why for you:** Direct competitor/inspiration for focuspipe. Study what it does
well (screen understanding, gentle nudges) and what it misses (no long-term pattern
analysis, no passive monitoring). The "Flow State" detection approach could be
something focuspipe adopts or improves on. Currently uses Gemini; local model
support is in progress.

**Status:** Watch — single-developer project, early stage. Better as inspiration
for focuspipe than as a dependency.

---

### 2.3 Stagehand

- **GitHub:** https://github.com/browserbase/stagehand
- **Stars:** ~21k (Dec 2026)
- **License:** MIT

**What it does:** AI browser automation SDK that wraps Playwright with three simple
APIs: `act()` (do something), `extract()` (get data), and `observe()` (understand
the page). Supports Claude's computer use and OpenAI's models. TypeScript and Python.

**Why for you:** A more controlled alternative to Browser-Use. Where Browser-Use is
fully autonomous, Stagehand lets you mix precise Playwright code with AI-powered
steps. Better for Hawker where you need reliability — use Playwright for the known
parts (login, navigation) and AI for the variable parts (parsing different listing
formats).

**Status:** Watch — maturing rapidly, but Browser-Use has more community momentum.
Evaluate both for Hawker before committing.

---

### 2.4 OpenHands (formerly OpenDevin)

- **GitHub:** https://github.com/All-Hands-AI/OpenHands
- **Stars:** ~91k (Dec 2026)
- **License:** MIT

**What it does:** AI-powered software development agent. Give it a GitHub issue and
it writes code, runs tests, and submits PRs. Full development environment with
sandboxed code execution.

**Why for you:** When you're deep in focuspipe/Hawker/CareerOS development, OpenHands
can handle routine implementation tasks while you focus on architecture. Think of it
as a more autonomous version of Claude Code for specific, well-defined tasks. Could
run in the background on your Mac Mini while you work on the MacBook.

**Status:** Watch — powerful but still evolving. Claude Code is more reliable for
your current workflow, but OpenHands is better for fire-and-forget tasks.

---

### 2.5 Actual Budget

- **GitHub:** https://github.com/actualbudget/actual
- **Stars:** ~28k (Dec 2026)
- **License:** MIT

**What it does:** Local-first personal finance app with envelope budgeting (like
YNAB). Works offline, syncs across devices, fully self-hostable. Has a rule engine
and API.

**Why for you:** If YNAB's cloud dependency or pricing ever bothers you, Actual is
the local-first alternative. Its API could integrate with your financial automation
workflows. The rule engine can auto-categorize transactions — useful for ADHD
(reducing manual categorization friction).

**Status:** Watch — only worth switching if YNAB becomes a pain point. The migration
effort is real.

---

### 2.6 Hermes Agent

- **GitHub:** https://github.com/NousResearch/hermes-agent (verify URL)
- **Stars:** Growing rapidly
- **License:** Check repo

**What it does:** Self-improving, local-first general AI agent from Nous Research.
Designed for personal automation, task completion, and continuous learning from your
interactions.

**Why for you:** A local-first agent that learns your patterns over time. For someone
with ADHD, having an agent that understands your recurring tasks and can automate
them without cloud dependency is appealing. Early stage but Nous Research has strong
AI research credentials.

**Status:** Watch — too early for production use, but the self-improving local-first
angle is exactly right for your philosophy.

---

## 3. Building Blocks for Your Projects

Repos that focuspipe, Hawker, or CareerOS could directly build on.

---

### 3.1 For focuspipe (ADHD Monitoring)

| Repo | Use Case | URL |
|------|----------|-----|
| **Screenpipe** | Screen activity data feed — events, screenshots, app usage | https://github.com/mediar-ai/screenpipe |
| **Ollama** | Local inference for attention pattern classification | https://github.com/ollama/ollama |
| **Super Productivity** | Study its ADHD-friendly task management UX patterns | https://github.com/johannesjo/super-productivity |
| **ADHD Focus Mate** | Study its flow-state detection approach | https://github.com/skainguyen1412/adhd-focus-mate |
| **Oculus Vigilis** | Webcam-based attention tracking (optional hardware sensor) | Search GitHub for exact URL |

**Architecture suggestion:** Screenpipe captures events → Ollama classifies attention
state → focuspipe aggregates patterns → gentle nudges via system notifications.
The pipeline stays 100% local.

---

### 3.2 For Hawker (Marketplace Bot)

| Repo | Use Case | URL |
|------|----------|-----|
| **Firecrawl** | Clean, structured extraction from marketplace listing pages | https://github.com/mendableai/firecrawl |
| **Browser-Use** | AI-driven browser automation for complex marketplace UIs | https://github.com/browser-use/browser-use |
| **Stagehand** | Hybrid Playwright + AI for reliable marketplace navigation | https://github.com/browserbase/stagehand |
| **AI Marketplace Monitor** | Reference impl for Facebook Marketplace monitoring | https://github.com/BoPeng/ai-marketplace-monitor |
| **Apify MCP Server** | Access 1000s of pre-built scrapers via MCP | https://github.com/apify/apify-mcp-server |

**Architecture suggestion:** Firecrawl or Browser-Use for data extraction →
Claude/Ollama for deal scoring and classification → n8n for notification routing →
Telegram/email alerts. AI Marketplace Monitor is worth studying as a reference
implementation — it already does the Facebook Marketplace monitoring flow you need.

---

### 3.3 For CareerOS (Job Search)

| Repo | Use Case | URL |
|------|----------|-----|
| **career-ops** | Core job discovery, scoring, and material drafting engine | https://github.com/career-ops-hq/career-ops |
| **Career-Agents** | Multi-agent career system with ATS tools and MCP server | https://github.com/karthikrshet/Career-Agents |
| **Firecrawl** | Job board scraping with structured extraction | https://github.com/mendableai/firecrawl |
| **Khoj** | Personal knowledge base for interview prep and research | https://github.com/khoj-ai/khoj |

**Architecture suggestion:** career-ops as the discovery engine → CareerOS wraps it
with your application state machine, networking CRM, and interview tracker. Khoj
indexes your prep materials for quick recall. Firecrawl handles boards that
career-ops doesn't cover natively.

---

## 4. Grant Inspiration

Repos that suggest grant-worthy project ideas in adjacent spaces.

---

### 4.1 ADHD-Aware AI Operating System

**Inspired by:** Screenpipe + focuspipe + Super Productivity

**Idea:** A unified, local-first "ADHD OS" that combines passive attention monitoring
(focuspipe), adaptive task management (learns when you're most productive and
surfaces tasks accordingly), and gentle intervention (nudges, not nags). No
existing project does all three well. The grant angle: ADHD affects ~5% of adults
globally, and current tools require the discipline that ADHD makes hardest.

**Grant targets:** Mozilla Builders, Sovereign Tech Fund, NLnet Foundation, NSF SBIR

---

### 4.2 Privacy-First Personal AI Agent Hub

**Inspired by:** OpenClaw + Ollama + Laya + Khoj

**Idea:** A unified local-first platform that connects your personal AI (Ollama/Claude)
to all your tools (email, calendar, messaging, finance, task management) with a
single privacy-preserving data layer. Unlike OpenClaw (which focuses on chat
interfaces), this focuses on *autonomous background agents* that work for you
silently. The hub manages agent permissions, data access, and audit logs.

**Grant targets:** EU NGI (Next Generation Internet), Prototype Fund (Germany-based,
fits your Frankfurt location)

---

### 4.3 AI-Powered Marketplace Fairness Tool

**Inspired by:** Hawker + AI Marketplace Monitor

**Idea:** An open-source tool that levels the playing field for individual sellers
on platforms like eBay, Facebook Marketplace, and Kleinanzeigen. Uses AI to
optimize pricing, detect scams, monitor competition, and automate listing
management — capabilities currently only available to large commercial sellers.
The grant angle: economic empowerment and consumer protection.

**Grant targets:** Prototype Fund, Mozilla Builders, Shuttleworth Foundation

---

### 4.4 Neurodivergent-Friendly Career Navigation Platform

**Inspired by:** CareerOS + career-ops + Career-Agents

**Idea:** Job search tools assume neurotypical executive function. Build a career
platform specifically designed for neurodivergent job seekers: breaks overwhelming
job searches into tiny steps, automates the parts that cause the most friction
(cover letters, follow-ups, tracking), provides accountability without shame, and
adapts to energy levels. Open source, privacy-first.

**Grant targets:** Luminate, Ford Foundation (Future of Work), Ashoka

---

## 5. Skip List

Popular repos that are NOT relevant to your setup.

| Repo | Stars | Why Skip |
|------|-------|----------|
| **Dify** | ~150k | Cloud-first LLM app platform. You already have Claude Code + MCP, which covers the same ground with more flexibility. Overkill for a solo dev. |
| **LangChain** | ~148k | Framework overhead doesn't justify itself when you're building focused tools, not general-purpose LLM apps. Claude Code's native tool calling is cleaner. |
| **Open WebUI** | ~150k+ | Self-hosted ChatGPT alternative. You already use Claude Code as your primary interface. Only relevant if you wanted a web chat UI, which you don't. |
| **AutoGen (Microsoft)** | ~40k+ | Multi-agent conversation framework. Too enterprise-oriented and heavyweight for solo projects. CrewAI or direct agent code is simpler. |
| **CrewAI** | ~60k | Multi-agent orchestration framework. Appealing in theory, but for your projects (focuspipe, Hawker, CareerOS), direct single-agent flows with Claude Code are simpler and more debuggable. |
| **Cline** | ~70k | AI coding assistant for VS Code. You use Claude Code in the terminal with Ghostty + tmux. Cline is the VS Code equivalent — redundant for your workflow. |
| **Continue** | ~30k+ | Same as Cline — IDE-based AI coding. You're already in the terminal. |
| **llama.cpp** | ~80k+ | Low-level LLM inference engine. Ollama wraps it with a much better UX. Use Ollama instead of touching llama.cpp directly unless you need custom quantization. |
| **Tabby** | ~25k+ | Self-hosted AI coding assistant for teams. You're solo. Claude Code is better for individual use. |
| **OpenClaw** | ~350k+ | Massive star count, but it's a chat interface for existing AI models. You already talk to Claude via Claude Code. OpenClaw adds a chat layer you don't need, and it had security issues with exposed instances in early 2026. |
| **vLLM** | ~50k+ | High-performance LLM serving for production. Way overkill for personal use. Ollama is the right tool at your scale. |
| **LiteLLM** | ~20k+ | Proxy that unifies LLM API calls. Useful if you use multiple providers, but you're primarily on Claude. Only worth it if you start heavily using Ollama + Claude together. |
| **Aider** | ~30k+ | Terminal AI coding. Very good, but you're already on Claude Code which does the same thing with deeper Claude integration. |

---

## Priority Action Plan

### This Week
1. **Install Ollama** — `brew install ollama && ollama run llama3.2` — instant local AI for classification tasks
2. **Try career-ops** — It runs in Claude Code already. Test it against your CV and see the quality of matches
3. **Set up n8n** — Docker on Mac Mini. Start with one workflow: Linear → email digest

### This Month
4. **Evaluate Firecrawl** — Self-host and test against 3 marketplace sites Hawker needs
5. **Test Browser-Use** — Build a proof-of-concept marketplace scraper for one platform
6. **Deploy Khoj** — Index your existing notes and project docs

### This Quarter
7. **Integrate Screenpipe → focuspipe** — Build the attention monitoring pipeline
8. **Build Hawker MVP** using Firecrawl + Browser-Use + n8n
9. **Wire career-ops into CareerOS** — Add your state machine and tracking on top

---

## Sources

- [AI Repo Stars Snapshot Dec 2026](https://dev.to/sayitsimplestudio/ai-repo-stars-snapshot-top-15-open-source-ai-repositories-dec-19-2026-5goo)
- [Top 20 AI GitHub Repositories 2026 Mid-Year](https://www.dataaihub.co/research/top-ai-github-repositories-2026)
- [Trending Open Source AI Projects Oct 2026](https://www.glukhov.org/developer-tools/comparisons/trending-open-source-ai-projects/)
- [Best Open-Source AI Agents 2026](https://dev.to/sonotommy/10-best-open-source-ai-agents-for-2026-2l6p)
- [Open-Source Local AI Agents for Private Workflows](https://www.itechguides.com/best-open-source-and-local-ai-agents-for-private-workflows-november-guide/)
- [Career-Ops GitHub](https://github.com/career-ops-hq/career-ops)
- [AI Marketplace Monitor GitHub](https://github.com/BoPeng/ai-marketplace-monitor)
- [Best MCP Servers 2026](https://mcp.so/blog/best-mcp-servers)
- [Awesome MCP Servers Ranked](https://dev.to/nishilbhave/awesome-mcp-servers-65-ranked-by-whats-maintained-2026-17l0)
- [Firecrawl on SourceForge](https://sourceforge.net/articles/?p=25224)
- [Khoj Review 2026](https://dev.to/jovan_chan_9500711396d4e6/khoj-review-2026-your-self-hosted-ai-second-brain-28mi)
- [Screenpipe Docs](https://mintlify.com/screenpipe/screenpipe/introduction)
- [Browser-Use vs Stagehand](https://www.glukhov.org/developer-tools/comparisons/trending-open-source-ai-projects/)

---

*Analysis compiled Dec 21, 2026. Star counts are approximate and sourced from
multiple ranking sites — verify on GitHub for current numbers.*
