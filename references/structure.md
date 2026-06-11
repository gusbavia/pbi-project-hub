# Reference · Folder + file conventions

The naming and structure rules the skill follows. Use to maintain consistency as the vault grows across clients.

## Folder naming

- **`00_*`** prefix for top-level hub files — sort to top of file explorer
- **`_lowercase/`** for system folders (`_templates`, `_Attachments`, `_Practice`)
- **`Clients/{ClientName}/`** for per-client project folders — PascalCase client name
- **`NN_PhaseName/`** inside client folders (01 through 06, ordered by lifecycle)
- **`9N_*`** for working areas (Journal · Decisions · Resources)
- **No spaces** in folder names — use `PascalCase` or `kebab-case`
- **No special characters** — keeps cross-platform sync clean

## File naming

- **kebab-case.md** for topic notes: `data-model.md`, `brand-guide.md`
- **YYYY-MM-DD-topic.md** for dated entries: `2026-04-16-acme-kickoff.md`
- **`_MOC.md`** inside each folder = "Map of Content" — index for that folder
- **Match the title** in YAML to the filename (Obsidian uses both)
- **theme.json** for Power BI theme files (valid JSON, not markdown)
- **.canvas** for Obsidian canvas files (sprint boards, visual maps)

## Vault root structure

```
00_START_HERE.md
00_DASHBOARD.md
00_FOCUS.md
00_HOW_THIS_WORKS.md
_templates/
_Attachments/
_Practice/
Clients/
90_Journal/
91_Decisions/
92_Resources/
```

## Client folder structure (per client)

```
Clients/{ClientName}/
   ├── _MOC.md
   ├── 01_Discovery/
   ├── 02_Design_System/
   ├── 03_Build/
   ├── 04_UAT/
   ├── 05_Production/
   └── 06_Meetings/
```

Each phase folder contains a `_MOC.md` + phase-specific files.

## YAML frontmatter standard

Every note starts with:

```yaml
---
title: Note Title
type: note          # note · meeting · decision · discovery · standup · uat · review · dashboard · moc · handover
status: not_started # not_started · in_progress · blocked · review · done
client:             # client name (omit for practice-level notes)
phase:              # discovery · design · build · uat · production
tags: []
created: 2026-04-16
updated: 2026-04-16
---
```

Optional fields based on type:
- `owner:` — who is responsible
- `start:` `end:` — for tasks with deadlines (use `YYYY-MM-DD`)
- `participants:` — for meetings (list)
- `decision:` `rationale:` — for decisions
- `priority:` — high · medium · low
- `related:` — list of `[[wiki-links]]` to related notes

## Status vocabulary

```
not_started  → identified but no action yet
in_progress  → actively being worked
blocked      → can't progress, needs unblocking (client feedback, data access, etc.)
review       → work done, awaiting review or sign-off
done         → complete and accepted
```

Use only these 5. Don't invent more — Dataview queries depend on consistency. The `review` status is specific to Power BI delivery where client sign-off gates are common.

## Tag conventions

Use slash-delimited hierarchical tags:

- `#client/acme` · `#client/contoso`
- `#phase/discovery` · `#phase/design` · `#phase/build` · `#phase/uat` · `#phase/production`
- `#priority/high` · `#priority/medium` · `#priority/low`
- `#status/blocked`
- `#type/dax` · `#type/datamodel` · `#type/visual` · `#type/rls`
- `#scope/dashboard` · `#scope/dataset` · `#scope/embedded`
- `#owner/me` · `#owner/client`

Hierarchical tags let you query at any level: `#phase/*` returns all phases; `#phase/build` returns only build items.

## Wiki-links

- `[[note-name]]` — link by filename (no .md needed)
- `[[note-name|Display text]]` — display custom text
- `[[note-name#Heading]]` — link to a specific heading
- Cross-client linking works: `[[Clients/Acme/01_Discovery/requirements]]`

Bidirectional: linking from note A to note B automatically gives note B a backlink to note A.

## MOCs (Map of Content)

A `_MOC.md` inside each folder serves as that area's index. Pattern:

```markdown
---
title: {Phase} · MOC
type: moc
client: {client-name}
tags: [moc, {phase}]
updated: 2026-04-16
---

# {Phase} · Map of Content

> 1-line description of this phase.

## Files in this phase

| Note | Status | Notes |
|---|---|---|
| [[requirements]] | in_progress | |
| [[stakeholder-map]] | not_started | |

## Related phases
- [[../02_Design_System/_MOC]]
```

For folders with <3 notes, skip the table and just bullet-list.

## Hub files at vault root

| File | Purpose |
|---|---|
| `00_START_HERE.md` | Master index · MOC of MOCs · vault home page |
| `00_DASHBOARD.md` | Live Dataview tables · status across all clients and phases |
| `00_FOCUS.md` | Daily driver · current sprint · blockers · quick capture |
| `00_HOW_THIS_WORKS.md` | User guide · system documentation customised to user |

Bookmark these 4 files (`Ctrl + Shift + B`) for 1-click access.

## Working folders (always include)

| Folder | Purpose |
|---|---|
| `90_Journal/` | Daily notes · personal reflections · stream of consciousness |
| `91_Decisions/` | Append-only decision log · YYYY-MM-DD-decision-title.md |
| `92_Resources/` | Saved articles · DAX references · blog posts · external links |
| `_templates/` | 7 reusable templates |
| `_Attachments/` | Screenshots · mockups · exports · client assets |
| `_Practice/` | Reusable methodology · pricing · tools stack |

## Anti-patterns to avoid

- Spaces in filenames (sync issues across platforms)
- Inventing new statuses beyond the 5 defined
- Storing actual passwords in `credentials.md` (use `{MASKED}` placeholders)
- Multiple `_MOC` files in the same folder
- Mixing client data across client folders (per-client isolation is sacred)
- Putting Power BI `.pbix` files in the vault (they're binary, not markdown)
- Editing the same file from 2 devices simultaneously
