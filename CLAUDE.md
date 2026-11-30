# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment
- **OS**: Ubuntu 24.04 LXC container on Proxmox
- **Working directory**: /project
- **Timezone**: America/New_York
- **User**: root

## Docker Usage
Watchtower is already running and will auto-update any containers with `restart: unless-stopped`.
All Docker containers in this LXC need `security_opt: [apparmor=unconfined]`.

Each project in `/project/src/` has its own `docker-compose.yml` co-located inside the project directory. New standalone services should place their compose file in `/docker/<service-name>/docker-compose.yml`.

## Conventions
- Prefer creating files over printing long code blocks
- Use git for version control on all projects in /project/src/
- When installing Python packages, use: pip install --break-system-packages <package>
- All Next.js projects use **Next.js 16** — APIs differ from training data. Read `node_modules/next/dist/docs/` before writing Next.js-specific code.

## Plugins
- **superpowers** is skills-only, no slash commands (the old `/superpowers:write-plan`-style commands were removed). Invoke via the **Skill tool** by skill name.
  - **Enablement note:** superpowers must be enabled in the settings scope that applies to your cwd. Sessions rooted in a nested `src/<project>` repo (no own `.claude/`) resolve plugins from `~/.claude/settings.json` only — so it must be enabled there, not just in `/project/.claude/settings.json`.
- All plugins are `@claude-plugins-official` except **ui-ux-pro-max**, which comes from a third-party marketplace (`nextlevelbuilder/ui-ux-pro-max-skill`). That marketplace is registered under `extraKnownMarketplaces` in `.claude/settings.json` and must exist before the plugin can be (re)installed.

## Dotfiles Repo

This repo (`khantee8/claude-dotfiles`) is the source of truth for this machine's Claude Code config. Restore and update steps are in `README.md` and `setup.sh`.

**Key constraint**: `.claude/skills` is a symlink to `../.agents/skills`. Do not change this to point to `agents/skills` — it only contains `find-skills`.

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

**Per-project detail (stack, commands, release history, architecture) is in `/project/docs/projects.md`** — read the relevant section before working on a project from outside its own directory. Each project's own `CLAUDE.md` loads automatically when you work inside it.

| Project (`src/…`) | What it is | Live |
|---|---|---|
| `nanoteofficial.me` | Portfolio site, static, multi-subdomain | https://nanoteofficial.me |
| `plan.nanoteofficial.me` | Private project-management workspace + AI slides | https://plan.nanoteofficial.me |
| `finance.nanoteofficial.me` | Auth0-gated AI finance advisor | https://finance.nanoteofficial.me |
| `company.nanoteofficial.me` | AI company simulator, six Claude agents | https://company.nanoteofficial.me |
| `thai-funds-mcp` | Remote MCP server, data backend for company's Finance agent | https://thaifundmcp.nanoteofficial.me/api/mcp |
| `exam.nanoteofficial.me` | Private exam trainer (**private repo**, licensed content) | https://exam.nanoteofficial.me |
| `cyber.nanoteofficial.me` | Threat intel + GRC | https://cyber.nanoteofficial.me |
| `kb.nanoteofficial.me` | Reader over the company knowledge base | https://kb.nanoteofficial.me |
| `date.nanoteofficial.me` | Personal invitation page (**private repo**, not on the tools map or portfolio) | https://date.nanoteofficial.me |
| `tools.nanoteofficial.me` | Architecture map (**private repo**; no `CLAUDE.md` of its own, see `docs/projects.md`) | https://tools.nanoteofficial.me |
| `personal-investment-project` | Express portfolio analyzer, no build step | local only |

**A change to any system's connections must be made in both `tools.nanoteofficial.me` and the portfolio's public Tools map.**
