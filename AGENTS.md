---
description: Always-on guidelines for the walle repository (public repo privacy warnings and Cloudflare free-tier defaults).
---

# AGENTS.md

Welcome to `walle` — a home for random projects, curiosity-driven experiments, and fun stuff.

## Privacy & Public Repository Rule (Always On)

This repository is **fully public**. Everything committed or written here is visible to anyone on the internet (and remains in git history).

- **Warn about personal information (PII):** If the user shares personal information or sensitive details in chat—or if code, configs, sample data, screenshots, logs, or docs are about to include them—**immediately warn the user** before writing or committing it.
  - Examples include: real names, email addresses, phone numbers, home or physical addresses, precise locations, dates of birth, ID/passport numbers, financial details, private links, workplace/school details they may not want public, or personal photos/files.
- **No secrets or credentials:** Never commit API keys, tokens, passwords, session cookies, webhook URLs, `.env`, or `.dev.vars` files.
  - Use safe placeholder values and example templates (e.g., `.env.example`, `.dev.vars.example`) instead.
  - For Cloudflare deployments, store secrets via Cloudflare / Wrangler secrets (`wrangler secret put`), not in source files or `wrangler.toml`/`wrangler.jsonc`.
- **Sanitize before committing:** When suggesting or preparing commits, double-check staged diffs for accidental PII or secrets. If anything sensitive slipped into a tracked file, flag it right away.

## Default Stack

Unless a specific project requests otherwise, default to **Cloudflare's free tier**:

- **Hosting:** Cloudflare Pages or Cloudflare Workers.
- **Database:** Cloudflare D1 (free-tier SQLite database at the edge).
  - Use other Cloudflare free-tier primitives (e.g., KV, R2, Durable Objects) only when a project genuinely needs them, and keep usage within free-tier limits.
- Avoid paid-only services or features unless explicitly asked and confirmed.

## Project Organization

- Keep each project self-contained in its own top-level directory named `walle-XXX-<slug>/` (with its entry point at `index.html` and a brief `README.md` explaining what it does and how to run/deploy it).
- Register every new project as a card in the `PROJECTS` array inside the root `index.html` (the parent gallery page) and add it to the root `README.md` table.
- Keep the parent `index.html` simple and uncategorized while there are 10 or fewer projects; once the repo grows past 10 projects, add category grouping/filtering using each entry's `category` field.
- Keep setups lightweight and easy to revisit later—these are fun experiments, not over-engineered frameworks.
- Keep local artifacts out of git (e.g., `node_modules/`, build outputs, `.wrangler/`, `.env`, `.dev.vars`).
