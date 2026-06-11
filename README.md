# Power BI Project Hub

[![Version](https://img.shields.io/badge/version-1.0.0-201d15.svg)](#) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE) [![Agent Skill](https://img.shields.io/badge/agent-skill-d97757.svg)](./SKILL.md) [![Obsidian](https://img.shields.io/badge/Obsidian-vault-7C3AED.svg)](#)


**A complete project delivery system for Power BI consultants — from client discovery to production sign-off — built by Claude AI and managed in Obsidian.**

A Claude Skill that asks 8 questions about your practice and your first project, then generates a complete Obsidian vault with folders, templates, dashboards, design system scaffolding, technical reference, sprint board, and a discovery framework — so you never start a Power BI engagement from scratch again.

## What it does

Answer 8 questions. Get a production-grade project management vault:

| Output | Description |
|--------|-------------|
| Practice-level config | Your reusable setup: methodology, templates, defaults |
| Per-client project folder | Discovery → Design System → Build → UAT → Prod |
| Design system template | 7 hex colors · fonts · logo · brand rules per client |
| Technical reference | Credentials (masked) · URLs · SharePoint paths · connection strings |
| DAX + HTML visual guide | Correct HTML structure for rendering in Power BI · CSS patterns · UDF examples |
| Discovery framework | 20+ first-meeting questions that a senior consultant asks |
| Sprint board (Canvas) | Backlog → In Progress → Blocked → Done · draggable |
| Meeting + decision templates | Capture every stakeholder conversation + decision with rationale |
| Project dashboard | Live Dataview queries: status · % complete · budget vs actuals · deadlines |

All in plain markdown. Open in Obsidian (free). Yours forever. No subscription. No lock-in.

## Who it's for

- **Solo Power BI consultants** — delivering client projects without an agency's infrastructure
- **Small agencies** (2-10 people) — need a shared methodology without paying for a full PM tool
- **In-house BI teams** — managing multiple reports/dashboards across business units
- **Freelancers starting out** — want to look professional from day 1
- **Senior consultants** — already experienced but lack a repeatable system

## Features

- **End-to-end project lifecycle**: briefing → discovery → wireframe → design system → build → UAT → prod → handover
- **Per-client isolation**: each client gets their own folder with brand, credentials, meetings, decisions, assets
- **Design system per client**: 7 hex colors · primary/secondary/accent · fonts · logo path · JSON theme reference
- **Credential vault**: masked template for sensitive data (server · database · SP client ID · HTTP path · SharePoint URL)
- **DAX HTML visual reference**: correct `<div>` structure · inline CSS rules · responsive patterns · conditional formatting in HTML
- **Discovery question framework**: 20+ questions covering business context · user personas · data lifecycle · KPIs · governance · sign-off
- **Sprint board as Canvas**: visual Kanban board (backlog / in progress / blocked / done) draggable in Obsidian
- **Standup template**: daily/weekly standup capture with blockers + progress
- **Live dashboards via Dataview**: auto-updating project status, deadline tracking, budget burn
- **First-steps guide**: configure PBIX/PBIP/PBIT · define file location · workspace setup · deployment flow

## Installation

### Claude.ai

1. Download this folder as a ZIP
2. Go to **Claude.ai** > **Settings** > **Capabilities** > **Skills**
3. Click **Upload skill** and select the ZIP
4. Ask Claude: *"Set up my Power BI project hub"*

### Claude Code

1. Clone or download to your Claude Code skills directory
2. Run `/pbi-project-hub` in your session
3. Answer the 8 questions and get your vault

## How it works

1. **Answer 8 questions** — practice type, first project, data stack, design system, deployment, governance
2. **Pick delivery mode** — all-at-once or step-by-step (5 phases)
3. **Vault generated** — practice-level + per-client + templates + reference
4. **Setup guide** — Obsidian install, plugin setup, daily workflow
5. **Open vault in Obsidian** — start your project immediately

Total time: **20 minutes** start to finish.

## Requirements

- Claude.ai or Claude Code (free tier sufficient)
- Obsidian (free, all platforms — [obsidian.md](https://obsidian.md))
- Power BI Desktop (for the actual report building)
- A folder on your computer
- **Optional companion**: [pbi-theme](https://github.com/gusbavia/pbi-theme) skill for production theme generation

## Companion skill · pbi-theme

This skill pairs with **[pbi-theme](https://github.com/gusbavia/pbi-theme)** — a production-grade Power BI theme generator. When you reach the *Design System* phase (Q5), if you provide brand colors, project-hub hands off to `pbi-theme` to generate:

- Full 5,800-line Power BI theme JSON (importable)
- Branded SVG canvas background with your client's logo
- A4 design system PDF (shareable with client)
- CSS design tokens (for HTML visuals in Power BI)
- DAX HTML visual examples using your brand palette

Outputs land directly in `Clients/{name}/02_Design_System/`. Install both skills for the complete workflow.

**If you don't have colors yet**, project-hub creates a `_PENDING.md` placeholder with discovery questions — come back to run `pbi-theme` manually once the info arrives. No blocking.

## License

MIT License — see [LICENSE](LICENSE) for details.

Copyright (c) 2026 Gus Bavia

## Author

**Gus Bavia** — Power BI World Champion 2026

- LinkedIn: [gusbavia](https://linkedin.com/in/gusbavia)

---

*Built from real-world delivery experience across enterprise Power BI engagements.*
