# Google Antigravity Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-anthonyjohn17-181717?logo=github)](https://github.com/anthonyjohn17)

**A monorepo for AI-assisted development with Google Antigravity, Gemini, and universal agent skills** — agent personas, slash-command workflows, and a large library of portable `SKILL.md` playbooks for Cursor, Claude Code, Copilot, and other coding agents.

Maintained by [John Anthony](https://github.com/anthonyjohn17) as a portfolio and daily-driver workspace. Earlier upstream metadata in child projects has been normalized to this repository.

---

## What’s in this repository

| Path | Role |
| --- | --- |
| **[`AGENT_FLOW.md`](AGENT_FLOW.md)** | Architecture and routing narrative for multi-agent workflows (read this for the “how it thinks” model). |
| **[`antigravity-skills-catalog/`](antigravity-skills-catalog/)** | **Antigravity Awesome Skills** — 1,200+ curated skills, validation tooling, npm installer CLI, data exports, and a **Vite + React** web app to browse the catalog. See its [README](antigravity-skills-catalog/README.md). |
| **[`antigravity-skills-dev/`](antigravity-skills-dev/)** | Development / experimentation copy of the skills tree and tools (same ergonomics, isolated for iteration). |
| **[`antigravity-skills-personal/`](antigravity-skills-personal/)** | Slimmer personal selection of skills and scripts for private or focused workflows. |
| **[`CHANGELOG.md`](CHANGELOG.md)** | Version history for the root **Antigravity Kit** templates package. |

Each subdirectory is a coherent project: its own `package.json`, scripts, and documentation. Clone once at the root; work in the folder that matches your goal.

---

## Highlights

- **Agent templates**: Specialist agents (frontend, backend, security, QA, PM-style reasoning), coordinated through conventions documented in `AGENT_FLOW.md`.
- **Slash workflows**: Command-style procedures such as `/plan`, `/debug`, `/create`, `/deploy` (paths and commands are laid out in `AGENT_FLOW.md` and child docs).
- **Universal skills**: Markdown skills compatible with Antigravity, Gemini CLI paths, Cursor `@skill` usage, Claude Code, and other SKILL.md-capable tools.
- **Catalog web UI**: React app under `antigravity-skills-catalog/apps/web-app` for searching and exploring skills (see that README for `npm run app:dev`).
- **Installer CLI**: From `antigravity-skills-catalog`, `npx` / local scripts install skills into standard per-tool directories (Antigravity global, Cursor, Claude, etc.). The CLI clones **`https://github.com/anthonyjohn17/google-antigravity-kit`** and resolves skills under `antigravity-skills-catalog/` automatically in this monorepo layout.

---

## Quick start

### 1. Clone

```bash
git clone https://github.com/anthonyjohn17/google-antigravity-kit.git
cd google-antigravity-kit
```

### 2. Use the skills catalog (typical path)

```bash
cd antigravity-skills-catalog
npm install
npm run build
```

Install skills into your environment (example: Antigravity default path — adjust flags per [docs](antigravity-skills-catalog/docs/users/getting-started.md)):

```bash
npx antigravity-awesome-skills
```

### 3. Browse the catalog locally (optional)

```bash
cd antigravity-skills-catalog
npm run app:dev
```

Follow `antigravity-skills-catalog/apps/web-app/.env.example` if you need Supabase or refresh tokens for full features.

### 4. Agent templates and flows

Read **[`AGENT_FLOW.md`](AGENT_FLOW.md)** at the repository root. Copy or symlink agent definitions into your product’s workspace following the paths your editor expects (many flows use workspace `.agent/` conventions; keep them **out** of `.gitignore` if your IDE indexes them — see notes in the older sections of this README’s history).

---

## Authoring and validation

Inside `antigravity-skills-catalog` (or `dev` / `personal`):

- `npm run validate` — skill structure checks  
- `npm run index` — regenerate indexes  
- `npm run build` — chain validation + index for that package  

Full contributor expectations and security notes live under `antigravity-skills-catalog/docs/` and **[`CONTRIBUTING.md`](antigravity-skills-catalog/CONTRIBUTING.md)**.

---

## GitHub hygiene

- **Issues / discussions**: Use [Issues](https://github.com/anthonyjohn17/google-antigravity-kit/issues) on this repo when something applies to the combined kit.
- **Per-package docs**: Large guides and translations live under `antigravity-skills-catalog/docs/` (English, Vietnamese, Chinese, and more).
- **Actions (CI / Pages / npm)**: Workflow files under `antigravity-skills-catalog/.github/workflows/` are written for when that tree was a **standalone** repository. GitHub only loads workflows from the **repository root** `.github/workflows/`. After you push this monorepo, either move or re-create those workflows at the root (set `defaults.run.working-directory` to `antigravity-skills-catalog` and fix any paths), or publish the catalog from a dedicated branch/subtree. The existing root workflow [`deploy.yml`](.github/workflows/deploy.yml) targets a separate Docker/CapRover setup (`web/Dockerfile`); adjust or remove it if you do not use that stack.
- **License**: Root and catalog are **MIT** unless a nested `LICENSE` states otherwise (some vendored skills retain their original licenses).

---

## Credits and lineage

This repository aggregates and extends work from the broader **Antigravity / agent-skills** community. Skill sources, upstream links, and third-party licenses remain documented in `antigravity-skills-catalog/docs/sources/` and individual skill folders. The **Antigravity Kit** agent template layer and **Awesome Skills** catalog are maintained here under a single GitHub namespace for clarity and portfolio use.

---

## License

MIT © [John Anthony](https://github.com/anthonyjohn17) — see [`LICENSE`](LICENSE).

---

<p align="center">
  <a href="https://github.com/anthonyjohn17">
    <img src="https://img.shields.io/badge/Profile-anthonyjohn17-181717?logo=github" alt="GitHub profile" />
  </a>
</p>
