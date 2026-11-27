# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment
- **OS**: Ubuntu 24.04 LXC container on Proxmox
- **Working directory**: /project
- **Timezone**: America/New_York
- **User**: root

## Available Tools
- **Languages**: Node.js 22 LTS, Python 3.12, Go (latest), Rust (latest)
- **Package managers**: npm, pip (use --break-system-packages), cargo, go install
- **Docker**: Docker Engine + Compose plugin, running and ready
- **Containers**: Watchtower (auto-updates), Code Server (port 8443)
- **Search tools**: ripgrep (rg), fd-find (fdfind), fzf
- **Databases**: PostgreSQL client (psql), Redis client (redis-cli), SQLite3

## Permissions
All tools are pre-approved — no permission prompts. Bash, Read, Write, Edit, WebFetch, WebSearch, Task, and MCP tools all run without confirmation.

## Agent Teams
Agent teams are enabled. You can spawn parallel teammates for complex tasks:
- Use agent teams for work that benefits from parallel exploration
- Use subagents (Task tool) for quick focused work that reports back
- tmux is installed for split-pane team visualization

## Remote Control
Remote control is enabled for all sessions. Every interactive session is automatically controllable
from claude.ai/code or the Claude mobile app. Use /remote-control or press spacebar to show QR code.

## Docker Usage
Watchtower is already running and will auto-update any containers with `restart: unless-stopped`.
All Docker containers in this LXC need `security_opt: [apparmor=unconfined]`.

Each project in `/project/src/` has its own `docker-compose.yml` co-located inside the project directory. New standalone services should place their compose file in `/docker/<service-name>/docker-compose.yml`.

## Conventions
- Prefer creating files over printing long code blocks
- Use git for version control on all projects in /project/src/
- When installing Python packages, use: pip install --break-system-packages <package>
- Extended thinking is always on — use it for complex architectural decisions
- All Next.js projects use **Next.js 16** — APIs differ from training data. Use `context7` MCP tool or read `node_modules/next/dist/docs/` before writing Next.js-specific code.

## Installed Plugins
- **frontend-design**: Production-grade UI with distinctive aesthetics (auto-activates on frontend tasks)
- **code-review**: Multi-agent PR review with confidence scoring
- **commit-commands**: Git commit, push, and PR workflows (/commit, /push, /pr)
- **github**: GitHub MCP — issues, PRs, repos
- **playwright**: Browser automation and UI testing
- **context7**: Live, version-specific library docs lookup (reduces API hallucinations)
- **webapp-testing**: Playwright-based browser testing for UI verification and debugging
- **telegram**: Telegram bot integration
- **superpowers** (v5.1.0): Development workflow framework — brainstorm → plan → implement with TDD. **Skills-only, no slash commands** (the old `/superpowers:write-plan`-style commands were removed). Invoke via the **Skill tool** by skill name; they also auto-trigger via the plugin's session-start hook (`using-superpowers` bootstrap).
  - `brainstorming` — refine ideas before coding (NOT `/superpowers:brainstorm`)
  - `writing-plans` — create implementation plans (NOT `write-plan`)
  - `executing-plans` / `subagent-driven-development` — execute plans task-by-task (NOT `execute-plan`)
  - Auto-activating skills: `test-driven-development`, `systematic-debugging`, `verification-before-completion`
  - **Enablement note:** superpowers must be enabled in the settings scope that applies to your cwd. Sessions rooted in a nested `src/<project>` repo (no own `.claude/`) resolve plugins from `~/.claude/settings.json` only — so it must be enabled there, not just in `/project/.claude/settings.json`.
- **claude-code-setup**: Claude Code configuration helpers
- **auth0**: Auth0 integration patterns
- **cloudflare**: Cloudflare Workers, Pages, and bindings
- **vercel**: Vercel deployment, env vars, and AI SDK
- **skill-creator**: Create and improve Claude Code skills
- **ui-ux-pro-max**: UI/UX design intelligence (styles, palettes, font pairings, chart types)

All plugins are `@claude-plugins-official` except **ui-ux-pro-max**, which comes from a third-party marketplace (`nextlevelbuilder/ui-ux-pro-max-skill`). That marketplace is registered under `extraKnownMarketplaces` in `.claude/settings.json` and must exist before the plugin can be (re)installed.

---

## Dotfiles Repo Structure

This repo (`khantee8/claude-dotfiles`) is the source of truth for this machine's Claude Code config.

```
.claude/
  settings.json        ← all Claude settings (plugins, env, permissions, theme)
  settings.local.json  ← machine-local overrides, NOT committed
  skills -> ../.agents/skills  ← symlink to custom skills directory

.agents/skills/        ← custom agent skills (tracked in skills-lock.json)
  base-deployment/     ← NaNote Finance deploy workflow
  brainstorming/       ← idea refinement with visual companion
  cybersecurity-analyst/
  finance-expert/
  owasp-security-check/
  security-review/
  stock-analysis/

agents/skills/         ← find-skills only (tracked in agents/.skill-lock.json)
  find-skills/

docs/superpowers/      ← design specs and implementation plans
  specs/               ← feature design documents
  plans/               ← step-by-step implementation plans

skills-lock.json       ← registry for .agents/skills installs
setup.sh               ← restore script for new machines
```

**Key constraint**: `.claude/skills` is a symlink to `../.agents/skills`. Do not change this to point to `agents/skills` — it only contains `find-skills`.

## Updating the Dotfiles

After changing Claude Code settings on this machine:

```bash
cd /project
git add .claude/settings.json
git commit -m "update settings"
git push origin main
```

After installing a new agent skill:

```bash
git add skills-lock.json .agents/skills/
git commit -m "add <skill-name> skill"
git push origin main
```

## Restoring on a New Machine

```bash
git clone https://github.com/khantee8/claude-dotfiles.git
cd claude-dotfiles
chmod +x setup.sh
./setup.sh
```

`setup.sh` copies `.claude/settings.json` to `~/.claude/settings.json`, installs custom skills to `~/.claude/skills/`, and reinstalls plugins via the `claude` CLI. Requires Claude Code and Node.js.

---

## Profile Assets

`/project/Profile/` holds the user's professional assets — not part of any project's build:
- `Saksit-CV-2026-EN.pdf` / `Saksit-CV-2026-TH.pdf` — current CVs (English & Thai)
- `Profile1.JPG` / `Profile2.JPG` — profile photos

These are the source files for the portfolio site's avatar. The CVs are private: since portfolio v0.9.2 they are not on the site or in its repo — never copy them into `public/`.

---

## Projects in /project/src/

> **2026-11-27 security round:** every deployed project moved to **Next.js 16.4.6** (critical RCE advisories in image optimization, `use cache` and `next/og`) and was patch-released: portfolio v0.9.4, plan v1.0.2, finance v0.1.1, company v1.14.4, thai-funds-mcp v0.2.1, exam v1.4.8, cyber v1.3.2, kb v0.2.1, date v1.3.2, tools v0.2.4. `npm audit --omit=dev` is clean everywhere except plan (`image-size` via `pptxgenjs`, no compatible fix; pptxgenjs does not load it). `npm audit fix` crashes on some of these repos (`edgesOut` npm bug) — use targeted `npm update <pkg>` instead. thai-funds-mcp overrides `@modelcontextprotocol/sdk` to `^1.32.2` (mcp-handler 1.1.0 pins 1.26.0) and is on zod 4. Watchtower needs `DOCKER_API_VERSION: "1.40"` in `/docker/watchtower/docker-compose.yml` (its client defaults to API 1.25, which Docker 29 rejects). cyber's `intel-refresh` GitHub workflow was re-enabled after GitHub disabled it for inactivity.

> **`src/` is gitignored in this dotfiles repo.** Each project is an independent `khantee8/` git repo nested under `src/`. Commits and pushes from `/project` only ever touch the dotfiles config — to commit project code, `cd` into the project directory first and work in its own repo.

All projects deploy to Vercel Hobby (auto-deploy from `main`). Each `*.nanoteofficial.me` project has a subdomain CNAME in Namecheap pointing to Vercel.

### nanoteofficial.me — Portfolio Site

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Tailwind v4
**Live**: https://nanoteofficial.me

```bash
cd /project/src/nanoteofficial.me
npm run dev        # http://localhost:3000
npm run build
npm run lint
npx tsc --noEmit
```

Multi-subdomain portfolio site — `proxy.ts` rewrites `<sub>.nanoteofficial.me` → `/<sub>` (finance, kb, art are preview shells; `/cyber` redirects to the real deployment since v0.8.1). v1.3 adds a "Company" section between About and Experience with a live iframe of `company.nanoteofficial.me`. **v0.3.0 (2026-07-22): the `/plan` workspace was extracted out** to its own repo/project (see `plan.nanoteofficial.me` below) — this repo is now static-only (no auth/db/Anthropic) and keeps a permanent `next.config.ts` redirect `/plan/:path*` → `https://plan.nanoteofficial.me/:path*`. Current **v0.9.4 (2026-11-27, dependency security patch)**; the Tools map reached its present shape in v0.8.3 (2026-09-25): the Tools section is a connection map of the shipped systems with in-place drill-in (v0.6–v0.7). v0.8.0 added `cyber` as a full node with its own drill-in graph, introduced a fourth `planned` maturity tier so `art` can appear dashed and non-clickable without an invented architecture, and flipped the `cyber` roadmap card from `In design` to `Live` pointing at the real deployment. v0.8.1 (2026-09-24) retired the `/cyber` preview shell: `/cyber` and `/cyber/:path*` are permanent redirects to https://cyber.nanoteofficial.me (like `/plan`), and the Tools map models cyber's background intel refresh. v0.8.2 (2026-09-25) models cyber GRC as customer- and assessment-scoped; v0.8.3 adds the visit-triggered intel refresh edge. See `src/nanoteofficial.me/CLAUDE.md` for full architecture (subdomain routing, i18n, theming, component conventions).

---

### plan.nanoteofficial.me — Project-Management Workspace + AI Slides

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Tailwind v4, Auth.js v5 (Resend magic-link), Neon Postgres + Drizzle, Anthropic SDK, pptxgenjs
**Live**: https://plan.nanoteofficial.me

```bash
cd /project/src/plan.nanoteofficial.me
npm run dev        # http://localhost:3000
npm run build
npm run lint
npx tsc --noEmit   # no test runner — tsc + lint + build are the gate (build must pass with DATABASE_URL unset)
```

Extracted from the portfolio on 2026-07-22 (own `khantee8/plan.nanoteofficial.me` repo + Vercel project + fresh Neon DB; data migrated over). Private, invite-only (`ALLOWED_EMAILS` + invite rows). Root-path URLs (`/`, `/signin`, `/admin`, `/[projectId]`, `/[projectId]/slides`); auth gate is `src/app/(app)/layout.tsx` — **no middleware/proxy**. i18n split: `lib/lang.ts` (cookie) vs `lib/i18n.ts` (dictionary). Includes the AI Slide add-on (`lib/slides/*` + `components/slides/*`). Migrations: `DATABASE_URL="…" npx drizzle-kit push`. See `src/plan.nanoteofficial.me/CLAUDE.md`.

---

### finance.nanoteofficial.me — AI Finance Advisor

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Tailwind v4, Auth0 v4
**Live**: https://finance.nanoteofficial.me

```bash
cd /project/src/finance.nanoteofficial.me
npm run dev        # http://localhost:3001
npm run build
npx tsc --noEmit   # verification step — no test runner configured
```

Auth0-gated SPA with role-based views (advisor, client, admin). `proxy.ts` enforces auth. Role is read from the ID token directly (`@auth0/nextjs-auth0` v4 strips custom namespace claims from `session.user`). `AppShell` → `Shell` is the single stateful container; screens receive props and manage local state only. See `src/finance.nanoteofficial.me/CLAUDE.md` for full architecture (auth gate, SPA pattern, view routing).

---

### company.nanoteofficial.me — AI Company Simulator

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Tailwind v4, HTML5 Canvas, Vitest
**Live**: https://company.nanoteofficial.me

```bash
cd /project/src/company.nanoteofficial.me
npm run dev        # http://localhost:3000
npm run build
npm run lint
npm test           # vitest
npx tsc --noEmit
```

Pixel-art two-floor isometric office with 6 AI department agents (CEOX, FinX, CyberX, M&SX, AIX, OperX — chibi-shonen manga sprites since v1.12). **1.14.4** is current (2026-11-27 security patch; v1.14.3 added the `AGENTS_PAUSED` credit guard; v1.14.0 added a `/plan` slide module by mistake; v1.14.1 reverted it — the feature lives in `plan.nanoteofficial.me`). v1.12 = real, **web-researched + cited** Claude agents running as **async Anthropic Message Batches** (50% token pricing, no serverless-timeout ceiling: submit + in-request self-poll + a 10-min GitHub Actions `/api/cron/poll` backstop), a v1.11 **frontend/backend role seam** (FinX/CyberX/M&SX/AIX auto-publish to the KB through a quality gate + instant Library sync; CEOX/OperX are internal-only with strategy boards and a self-heal watchdog sweep), a raised executive **2nd-floor mezzanine** (CEOX + FinX), a public glassmorphism `/dashboard` + per-agent `/dashboard/[dept]`, a private `/admin` orchestrator console, a bilingual **TH/EN** UI, a bilingual `/doc` operator guide, a published-only `/api/kb` + `/api/kb/graph` knowledge API, mixed-cadence Vercel Cron, Upstash Redis state, and a two-way Telegram bot.

**Architecture layers**:
- **Isometric engine** (`src/lib/iso/`) — vanilla HTML5 Canvas renderer, no game library; `room.ts` `drawMezzanine()` renders the raised 2nd floor
- **Agent system** (`src/lib/agents/`) — dept modules split into `prepare`/`finalize` halves (v1.12), `asyncRun.ts` batch lifecycle (submit/self-poll/collect, pause_turn continuations, staleness kill, atomic claims), `runner.ts` (`buildContext` + shared `persistRunResult` post-LLM pipeline), `roles.ts` (loads Thai role specs from `.agents/*.md`) → `personas.ts`, `watchdog.ts` (OperX self-heal sweep), `kbGate.ts` (quality-gated auto-publish), `kbGraph.ts`; artifacts carry `'api'`/`'web'` provenance and `'web'` is never uncited
- **Integrations** (`src/lib/`) — `claude.ts` (Anthropic SDK: streaming + Message Batches, `webSearch` + MCP-connector hybrid), `redis.ts` (Upstash: agent state, addressable KB, pending batch runs), `telegram.ts` (bot API), `dashboard.ts` (read aggregator), `librarySync.ts` (instant KB→Library push), `sources/` (CISA KEV, Hacker News, Dev.to, GitHub, Vercel), `i18n/` (TH/EN seam), `doc.ts` (operator guide loader)
- **API routes** — `/api/cron/run?dept=` + `?sweep=1` (CRON_SECRET, mixed per-agent cadence), `/api/cron/poll` (batch-collection backstop, GH Actions every 10 min), `/api/dashboard`, `/api/admin/*` (session-cookie-gated run + KB CRUD + agent toggle + synclog), `/api/kb` + `/api/kb/graph` (published-only), `/api/agents`, `/api/feed`, `/api/telegram` (webhook), `/api/webhooks/vercel` (deploy alerts)
- **Components** — NavBar (responsive, LangToggle), OfficeCanvas, DepartmentSidebar, TerminalFeed, TopBar, OfficeApp, ExecDashboard, AgentDetail, `admin/` console (AdminConsole + panels + CommandPalette), `charts/` (hand-rolled SVG incl. MatrixBoard), `doc/` (guide renderer), Markdown (safe renderer, no `dangerouslySetInnerHTML`)

See `src/company.nanoteofficial.me/CLAUDE.md` for full architecture and env var list.

---

### thai-funds-mcp — Thai SEC Fund Data MCP Server

**Stack**: Next.js 16 (App Router), React 19, TypeScript, `mcp-handler`, Vitest
**Live**: https://thaifundmcp.nanoteofficial.me/api/mcp

```bash
cd /project/src/thai-funds-mcp
npm run dev        # next dev — MCP at http://localhost:3000/api/mcp
npm run build
npm test           # vitest
npx tsc --noEmit
```

Standalone **remote MCP server** (own `khantee8/thai-funds-mcp` repo + Vercel project) that is the data backend for **company**'s Finance agent (v1.6 — Finance calls it via the Anthropic MCP connector). The entire server is one file (`app/api/mcp/route.ts`): `createMcpHandler` registers **7 tools**, wrapped in `withMcpAuth` bearer auth (`MCP_AUTH_TOKEN`, **fails closed** if unset). Tools: `list_thai_funds`, `thai_fund_nav`, `thai_fund_fees`, `thai_fund_risk`, `thai_fund_asset_allocation` (Thai SEC v2 Open Data API), `market_index` (**Yahoo Finance** — stooq is datacenter-blocked), `fx_rate` (Frankfurter). Every tool returns a `sourceUrl` (+ `asOf` where applicable) so consumers can cite the data. Adapters live in `src/sources/` (pure `shape*`/`select*` units, fixture-tested; `fetch*` swallows errors → `null`/`[]`). **Env**: `SEC_API_KEY` (SEC Open Data subscription key) + `MCP_AUTH_TOKEN` (= company's `THAI_FUNDS_MCP_TOKEN`). SEC API quirks (cursor pagination, no readable fund names/returns, `proj_id` keying) are documented in the repo's `sec-endpoints.md`. See `src/thai-funds-mcp/CLAUDE.md`.

---

### exam.nanoteofficial.me — IT Certification Exam Practice

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Tailwind v4, Auth.js v5 (Resend magic-link), Neon Postgres + Drizzle, Vitest
**Repo**: `khantee8/exam.nanoteofficial.me` (**private** — holds licensed question content)

```bash
cd /project/src/exam.nanoteofficial.me
npm run dev              # http://localhost:3000
npm run build            # must pass with DATABASE_URL unset
npm run lint && npx tsc --noEmit && npm test
npm run validate:content # invariant checks over bank.md, no DB needed
DATABASE_URL="…" npm run seed
DATABASE_URL="…" npm run seed:sql | psql "$DATABASE_URL"   # when Neon's HTTP endpoint is unreachable
```

Private, invite-only exam trainer, **live at https://exam.nanoteofficial.me (v1.4.8)**. v1 subject: **PECB ISO/IEC 27001 Lead Implementer** (285 questions, 38 scenarios), architecture multi-subject from day one. Three modes: **study** (reveal the answer without guessing — for a first pass through the bank), **practice** (instant feedback + written explanation) and **exam simulation** (dark "exam hall" UI, timer, flag-for-review, resume, auto-submit). Access = request → admin approval → magic link; the gate is `src/app/(app)/layout.tsx`, **no middleware**.

v1.3 adds a **question-number range** for study and practice (work through 51–120 rather than a random draw) and **verified answers**: on 46 of the 285 questions the community vote disagrees with the source bank's marked answer (38 unanimously), so all 46 were checked against ISO/IEC 27001:2022, 27002, 27005 and 19011 — the review **overrode** the marking on 17 and **confirmed** it on 29, each with English and Thai reasoning shown in the runner and results. Grading follows `verifiedKey`; `correctKey` keeps the source marking so the disagreement stays visible, and `src/lib/exam/answerKey.ts` is the one place the two are resolved.

v1.2 adds a **mode-first session setup** (mode, then question count, question order, choice order and pool source), **sequential order** for a first read-through, a **letter-safe choice shuffle**, **bookmarks**, and a **retry-wrong** pool. The choice shuffle was impossible through v1.1: 120 explanations named an option by its letter, so reordering choices pointed those references at the wrong text. Bank **v1.2.0** rewrote all 120 (English and Thai) to name options by what they say; `src/lib/content/letters.ts` derives `questions.lettersInExplanation` at seed time and the shuffle skips any question still flagged — Q35 and Q242, which each offer a literal "Both A and B" choice. A study **reveal** writes a `session_answer` row with NULL `givenKey`/`isCorrect`, so it counts as coverage, not score, and stays out of the retry-wrong pool.

v1.1 adds **bilingual explanations** (all 285 translated to Thai, global TH/EN cookie toggle, English always one tap away), **dark mode** (OS default + manual override, applied pre-paint), a **Shield Keeper mascot** (never in the exam runner), motion gated on `prefers-reduced-motion`, a responsive pass at 390/768/1280, and **delete-a-result**. Neon was provisioned via `vercel integration add neon`; `nanoteofficial.me` runs on **Vercel nameservers**, so subdomains need no Namecheap record.

Content pipeline: gitignored `sources/*.pdf` → per-range `content/<subject>/extract/*.md` → master `content/<subject>/bank.md` (versioned, the source of truth) → `questions-only.md` (no answer key) → seeded into Postgres. `src/lib/content/parse.ts` parses a strict grammar and throws on malformation rather than silently dropping a question. See `src/exam.nanoteofficial.me/CLAUDE.md` for the grammar, the eager-vs-lazy DB client rule (the Auth.js adapter needs an eager instance), and the known marked-answer-vs-community-vote quirk in the source bank.

---

### cyber.nanoteofficial.me — NaNote Cyber (Threat Intel + GRC)

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Tailwind v4, Auth.js v5 (Resend magic-link), Neon Postgres + Drizzle, Vitest, d3-geo + world-atlas
**Repo**: `khantee8/cyber.nanoteofficial.me` (public) · **Live**: https://cyber.nanoteofficial.me (v1.3.2, 2026-11-27)

```bash
cd /project/src/cyber.nanoteofficial.me
npm run dev              # http://localhost:3000
npm run build            # must pass with DATABASE_URL unset
npm run lint && npx tsc --noEmit && npm test
npm run intel:snapshot   # refresh the committed Threat Intel fallback from the live feeds
npm run csf:import       # regenerate the CSF 2.0 catalogue from NIST CPRT (network, manual)
npm run -s seed:demo -- --customer "BankX" [--folder "FY2026"] [--year 2026] | psql "$DATABASE_URL_UNPOOLED"   # BankX demo into an existing customer
```

Cybersecurity platform, module by module. **Threat Intel** (`/intel`, public, also the landing-page HUD and map band) aggregates free key-less feeds — CISA KEV joined with FIRST EPSS, ransomware.live victims, abuse.ch Feodo C2, SANS ISC infocon/top ports, THN + BleepingComputer RSS — refreshed **in the background**: since v1.3.1 a **visit** starts it — once the newest data is 30 min old, the page schedules the refresh with `after()` (post-response) and an atomic claim on the `intel_refresh` row lets exactly one run per 30 min (no visitors → no Neon compute). GitHub Actions `7,37 * * * *` (throttled by GitHub to every 2–6 h in practice) + a daily Vercel cron remain backstops calling `/api/cron/intel` (Bearer `CRON_SECRET`, fails closed). The refresh stores the last good copy per source in Neon table `intel_source` (KEV downloaded only when CISA changes it, via ETag/If-Modified-Since) and invalidates tag `intel`; pages and `/api/intel` read one cached snapshot and **never call upstream**; each panel shows its real data age (≥ 60 min → stale); committed `fallback.json` is used only without a DB. Cadence must never be faster than 30 min (Neon free tier). GitHub disables scheduled workflows after 60 days without repo activity — re-enable in the Actions tab; the world map is inline SVG from `world-atlas` (zero browser requests) and `/api/intel` exposes the snapshot (edge-cached `s-maxage=300`, so it can lag a refresh by up to ~15 min). **GRC** (`/grc`, invite-only, **v1.3.0**) is multi-customer: `/grc` lists customers (archive, no delete) → `/grc/c/[customerId]` has a free folder tree (≤ 8 levels, cycle-checked) and many assessments per framework (fiscal year, period, status; each starts blank or **copied from a previous one** — CSF fieldwork fields reset) → `/grc/a/[assessmentId]/iso|csf/…` are the framework workspaces; `/grc/c/[customerId]/compare?a=&b=` compares two assessments of the same framework year over year; risk register and methodology are per customer. Old `/grc/iso27001/*` and `/grc/nist-csf-2/*` 308 to `/grc`. The production migration (`scripts/migrate-v1.3.sql`, one locked transaction with count assertions) turned the single organisation into customer BankX → folder FY2026 → two assessments; pre-migration dump in `/project/backups/`. **Access: every approved user sees and edits every customer** — approving an account grants access to all customer data (no per-customer ACL, by design). **ISO 27001:2022** workspace is a persisted ISMS workspace: all 93 Annex A controls (titles public, summaries in our own words, 27002 attribute tags) with status/owner/justification/evidence links, gap assessment by theme, a 5×5 risk register with treatment + residual scoring and keyword-suggested control links, and a Statement of Applicability whose CSV export returns 409 until every exclusion is justified. **NIST CSF 2.0** workspace (v1.1.0) is an Organisational Profile: Current/Target on a 0–10 scale (0.5 steps, 5 = minimum acceptable, 8+ = excessive — the csf_profile method) for all 106 subcategories, per-Function ratings, Tiers, radar + gap heatmap + ranked gaps, fieldwork fields (testing status, Examine/Interview/Test, observation date), NIST's 363 Implementation Examples, CSV export, and an ISO 27001 cross-reference via NIST's official informative reference (97/106 mapped) that suggests Current scores and can prefill them. English catalogue text is NIST's (public domain, regenerated by `npm run csf:import`); Thai is ours. The risk register is **shared** between ISO and CSF (`risk.linkedControlIds` + `linkedCsfIds`). Modelled on MIT-licensed `CPAtoCybersecurity/csf_profile` and `rocklambros/nist-csf-2-mcp-server` (no code copied). v1.1.0 also closed a pre-existing gap: CSV exports, server actions and page loaders now require an **approved** account (`getApprovedViewer`), not just a session — invoking a server action never renders the `(app)` layout. `src/lib/grc/frameworks.ts` is the seam for CRAF next. **AI Red Teaming** and **Training / Consulting** are "in design" pages. Auth mirrors `exam` (gate = `src/app/(app)/layout.tsx`, no middleware; `getDb()` rule). Neon was provisioned via `vercel integration add neon` (own project); the domain is bound explicitly and overrides the portfolio's `*.nanoteofficial.me` wildcard. Local DB testing uses a Postgres container behind a Neon-protocol proxy (`NEON_LOCAL_PROXY`) — recipe in `src/cyber.nanoteofficial.me/CLAUDE.md`. Design specs: `docs/superpowers/specs/2026-09-08-cyber-nanoteofficial-v1-design.md` (assumptions in §15) `docs/superpowers/specs/2026-09-23-nist-csf-2-design.md` (CSF 2.0) and `docs/superpowers/specs/2026-09-24-grc-customers-assessments-design.md` (v1.3 customers/folders/assessments; B2 framework builder + CRAF is next).

---

### kb.nanoteofficial.me — NaNote Library

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Neon Postgres (`@neondatabase/serverless` 0.10.x — no `sql.query()`), Vercel Cron
**Repo**: `khantee8/kb.nanoteofficial.me` (public) · **Live**: https://kb.nanoteofficial.me (v0.2.1, 2026-11-27)

```bash
cd /project/src/kb.nanoteofficial.me
npm run dev
npm run build
npm run db:migrate     # applies the 7-table schema + tsvector trigger
```

Login-gated reader and executive dashboard over the **company** knowledge base: a daily cron pulls published briefs from `company.nanoteofficial.me/api/kb` into Postgres and the UI reads Postgres only (zero LLM calls, free tier). v0.2.0 added a reader TOC with scroll-spy, saved filter views, drag-drop collection assignment and a sync-history timeline. v0.2.1 shipped the long-pending `src/lib/sync.ts` change (no `?limit=200`, so every published entry syncs). See `src/kb.nanoteofficial.me/CLAUDE.md`.

---

### date.nanoteofficial.me — Meal / Date Invitation

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Tailwind v4, Auth.js v5 (Resend magic-link), Neon Postgres + Drizzle, `motion`, Vitest, Playwright
**Repo**: `khantee8/date.nanoteofficial.me` (**private**, personal) · **Live**: https://date.nanoteofficial.me (v1.3.2, 2026-11-27)

```bash
cd /project/src/date.nanoteofficial.me
npm run dev        # http://localhost:3100
npm run lint && npx tsc --noEmit && npm test && npm run build
npm run e2e        # needs the local DB containers date-pg + date-neon-proxy
```

Single-purpose Thai invitation page for one person: `/` asks "ไปกินข้าวกันมั้ย?" (or the date headline when the objective is `date`) with an original mascot and a No button that cannot be caught (it gives up after 7 taps on touch devices; a quiet "maybe" link appears after 3), `/plan` collects date, time, food mood (หมาล่า first), restaurant, car, alcohol, pace and an optional email, `/done/[id]` is a ticket with a QR code, save-as-image and an `.ics` with two alerts (the Google Calendar button was removed in v1.0). `/admin` (magic link, `ALLOWED_EMAILS` only) lists submissions and a per-visitor timeline, with edit, delete and bulk delete (v1.0; server actions that each re-check the session); the owner is emailed on submit and on "maybe". **The copy never names the sender, and only the `date` objective wording may say "date"** (a test enforces it); all fixed wording is in `src/lib/copy.ts`, question wording in the `src/lib/form.ts` defaults. v1.0 also hardened the public write paths (all-visitor caps on events and outgoing mail, sign-in link throttle, cross-origin beacon drop, control-character stripping) and moved to Next.js 16.3.8 for a critical `next/og` advisory. v1.0.1 adds a **maintenance switch** in `/admin` (the `(site)` route group renders a maintenance page; tickets and admin stay up; new `setting` table) and a **TH/EN toggle** (Thai default, `lang` cookie, `th`/`en` objects with identical keys in `copy.ts`). **v1.1.0 (2026-10-12, merged via PR #1 from a cloud session)** adds an **objective switch** in `/admin` (`meal` or `date`; headline, questions, ticket, calendar title, mail subject and image filename follow it), a **question designer** (questions are data in `src/lib/form.ts`: ten widget kinds, bilingual, per objective; `date`/`time`/`place` stay typed columns, generic answers are stored as bilingual snapshots in `submission.answers`), a date flow built from her interests (cycling at Suvarnabhumi, cafe, park, movie, BACC, library, day trip; a `dayOff` activity warns about leave), editable maintenance-page words, an original **puppy mascot** (no SVG filters), one settings query per request (`React.cache`) and lazy-loaded confetti/canvas. Schema: `drizzle/0001_v1_1.sql` is additive (`car`/`alcohol`/`pace` nullable, `objective` + `answers` added) and was applied to Neon by hand on 2026-10-12 with `scripts/migrate-prod-v1.1.sh` (psql `\copy` backup in `/project/backups/`, then the SQL in one transaction; the local `pg_dump` 16 cannot dump Neon's Postgres 18). The deploy had gone out ~1 h before the migration, so `/admin` and `/done/[id]` 500/404ed in between — future schema releases: migrate first, then merge. **v1.2.0 (2026-10-12)** adds **famous picks** on the "where" step: `src/lib/picks.ts` holds a hand-checked snapshot of ~90 places (MICHELIN Guide Thailand Bangkok stars/Bib Gourmand/selected, LINE MAN Wongnai Users' Choice 2025/2026 winners, plus plainly labelled Bangkok favourites for the activity pools), dealt three at a time with a Shuffle that never repeats within a hand; pill buttons with icon badges (`StickerButton`, `src/components/ui/icons.tsx`; the idle bob is on the badge, never the button box, or Playwright and assistive tools see it as never stable); and mascot moods (`think`/`spin`/`sparkle` via `StepProps.mood`, idle ear flops and head tilt). The v1.1 e2e flow tests had skipped the food-mood step and could not pass against the defaults; fixed in v1.2. **v1.3.0 (2026-10-12)** replaces the floating doodles with a **storybook scenery** behind every invitation page (`src/components/ui/Scenery.tsx`: sun, clouds, hills, cottage, tree, meadow, and the two of them with the poodle in front; three vignettes on one 45 s CSS loop: walking, the flower, sitting at sunset; reduced motion holds the flower still; one inline SVG, no filters, no requests; three quiet nature tokens `--sage`/`--moss`/`--sky` added), turns the mascot into a **poodle** (page SVG and the canvas twin in `ticketImage.ts`), and shows the release in a corner **version chip** (`VersionTag`, from `package.json`). All art is original; a studio mood may inspire, its characters never appear. Not on the tools map or the portfolio (personal). See `src/date.nanoteofficial.me/CLAUDE.md`.

---

### tools.nanoteofficial.me — Architecture Map

**Stack**: Next.js 16 (App Router), React 19, TypeScript, Vitest
**Repo**: `khantee8/tools.nanoteofficial.me` (**private** — `src/data/systems.private.ts` holds env-var names, routes, schedules and gate locations) · **Live**: https://tools.nanoteofficial.me (v0.2.4, tagged)

```bash
cd /project/src/tools.nanoteofficial.me
npm run dev
npm run build && npm test
```

The authoritative model of how the `khantee8` systems connect: an overview map at `/` and a per-system architecture page at `/[slug]`, plus generated FigJam boards. The portfolio's public Tools map duplicates a public-safe subset, so **a change to any system's connections must be made in both repos**. As of **v0.2.0 (2026-09-08)** both repos model eight systems: seven built plus `art`, the single `planned` entry, which carries an empty graph on purpose (`model.test.ts` fails the build if a planned system grows nodes, or a node-less system is marked anything else). The README's stale "not deployed" claim was corrected in the same release.

---

### personal-investment-project — Portfolio Analyzer

**Stack**: Node.js + Express, vanilla HTML/CSS/JS frontend, no build step

```bash
cd /project/src/personal-investment-project
npm run dev    # node --watch server.js — http://localhost:3000
npm start      # production

# Docker
docker compose up -d   # http://localhost:3030 → container :3000
```

No tests. No TypeScript. Single-file server (`server.js`) + static frontend (`public/`). `detectAndParse()` auto-detects XLSX format and dispatches to `parsePersonalStatement()` or `parsePortfolioData()`. `fetchFromUrl()` handles Google Sheets/Drive URLs.
