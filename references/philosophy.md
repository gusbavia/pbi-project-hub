# Reference · The philosophy

Why this system exists, the principles behind it, and how it compounds over time.

## The five problems this solves

### Problem 1 · No repeatable process
Most Power BI consultants reinvent their process for every client. No standard folder structure. No discovery template. No design system workflow. Every engagement starts from scratch, and lessons from the last project don't carry forward.

**Fix**: a practice-level methodology that persists across clients. Reusable templates, standard phases, and a living methodology document that evolves with experience.

### Problem 2 · Design decisions are invisible
You chose those colors for a reason. You structured the data model that way because of a constraint. You rejected an alternative approach after thinking it through. But none of that reasoning is captured — only the output is visible.

**Fix**: decision logs with context, options, and rationale. DAX logs with comments. Design system docs with brand rules. The "why" is preserved alongside the "what".

### Problem 3 · Client knowledge is scattered
Meeting notes in OneNote. Requirements in an email. Design feedback in a Teams message. Credentials in a sticky note. Approval in a Slack DM. When something goes wrong 3 months later, you can't reconstruct the trail.

**Fix**: one vault per practice, one folder per client, everything in one place. Searchable, linked, permanent.

### Problem 4 · Handover is painful
The project is done. The client asks "how do I change a filter?" or "where's the data connection?" and you scramble to reconstruct what you built. Documentation was never created because you were too busy building.

**Fix**: documentation is built during the project, not after. Deployment config, credential reference, monitoring plan, and handover checklist are part of the delivery lifecycle — not an afterthought.

### Problem 5 · Growth doesn't compound
Year 1 consultant and Year 5 consultant use the same ad-hoc approach. Experience lives in your head, not in a system. You can't onboard a junior. You can't show a client your methodology. You can't audit your own decisions.

**Fix**: the vault IS the methodology. It grows with every engagement. Patterns emerge. Templates improve. Discovery questions sharpen. Your methodology becomes a tangible, demonstrable asset.

## The four principles

### 1 · Per-client isolation
Every client gets their own folder with their own design system, credentials, meetings, and decisions. Never mix client data. This is both a governance requirement and a sanity requirement.

### 2 · Lifecycle phases as structure
The 6-phase folder structure (Discovery → Design System → Build → UAT → Production → Meetings) mirrors how real projects flow. You don't need to use every phase for every project, but the structure reminds you what a complete delivery looks like.

### 3 · Capture reasoning, not just outputs
The decision log, DAX log, and discovery notes exist to capture WHY — not just WHAT. When a client asks "why did you choose star schema over flat table?" 6 months later, you have the answer.

### 4 · Documentation during, not after
If documentation is a separate phase at the end, it never happens. In this system, documentation IS the workflow. Meeting notes are documentation. The DAX log is documentation. The design system file is documentation. You're not writing docs — you're writing notes that happen to be docs.

## Why plain markdown matters

The vault is plain text files (`.md`) that any text editor can read:

- **No vendor lock-in** — Obsidian could disappear tomorrow, your notes still work
- **Future-proof** — markdown has been stable for 20 years
- **Searchable with any tool** — grep, ripgrep, your OS search
- **Git-friendly** — version control works naturally (especially with PBIP format)
- **AI-friendly** — easy to feed to LLMs for analysis, summary, or content generation
- **Light** — 500 project notes might be 5MB

This is the opposite of Confluence / Notion / SharePoint wikis. When those tools change pricing or shut down, your data is locked in their format.

## Why Obsidian specifically

1. **Vault model** — a folder IS the database, no import/export
2. **Wiki-links** — best `[[link]]` implementation in any tool
3. **Canvas** — built-in Kanban boards and visual thinking
4. **Dataview** — live dashboards from YAML frontmatter
5. **Local-first** — your data never touches their servers
6. **Cross-platform** — Mac, Windows, Linux, iOS, Android
7. **Free** — for personal and commercial use, forever

If Obsidian disappears, switch to any markdown editor. Your vault works as-is.

## How this complements Power BI tooling

This vault does NOT replace:
- **Power BI Desktop** — you still build reports there
- **Power BI Service** — you still publish and share there
- **Azure DevOps / Git** — you still version control PBIP files there
- **Jira / Monday / Asana** — you still manage client-visible tickets there

The vault IS:
- Your **thinking layer** — where reasoning happens before it becomes code
- Your **documentation layer** — where context is preserved as you build
- Your **methodology layer** — where your practice evolves across clients
- Your **personal CRM** — where stakeholder relationships are tracked

## Compounding effects

### Month 1
- Discovery questions feel structured instead of improvised
- Client meetings have permanent records
- Design decisions have rationale attached

### Month 6
- You have a library of DAX patterns with context
- Your methodology document reflects real lessons, not theory
- New client onboarding takes 30 minutes instead of 2 hours

### Year 2
- The vault is your portfolio — show prospects your methodology
- Junior consultants can follow your system without shadowing you
- Cross-client pattern recognition: "this is the same problem we solved for Contoso"
- You couldn't rebuild this from scratch — it's genuinely irreplaceable

## When this system breaks down

Be honest about limits:

- **Real-time collaboration** — Obsidian isn't Google Docs. For shared editing, use Teams/SharePoint, then drop conclusions into the vault.
- **Client-facing deliverables** — the vault is your working layer, not presentation. Export to slides/PDF for client consumption.
- **Large binary files** — don't put `.pbix` files in the vault. Reference their location instead.
- **Highly structured data** — if you need a database (CRM, time tracking, invoicing), use a database. The vault complements, not replaces.
- **Team-wide PM** — for shared team boards visible to clients, use dedicated PM tools. The vault is YOUR thinking layer.

## Reading list (optional)

- *The Zettelkasten Method* — Sascha Fast (the underlying methodology)
- *Building a Second Brain* — Tiago Forte (knowledge management principles)
- *The Consulting Bible* — Alan Weiss (consulting methodology)
- Microsoft Learn: Power BI deployment pipelines documentation
- SQLBI.com — Marco Russo & Alberto Ferrari (DAX methodology)
