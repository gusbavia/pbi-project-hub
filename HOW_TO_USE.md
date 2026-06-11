# How to use your Power BI Project Hub

> Complete user guide for Power BI consultants. Read once after generating your vault. Bookmark for reference.

---

## What you have now

After Claude generated your vault, you have a folder of `.md` (markdown) files on your computer. Each file is a plain text file you can open in any editor. The magic happens when you open the folder in **Obsidian** — a free app that turns this folder into a connected project management system.

You should have:

- **4 hub files** at the top: `00_START_HERE` · `00_DASHBOARD` · `00_FOCUS` · `00_HOW_THIS_WORKS`
- **`_Practice/`** — your reusable methodology, pricing, and tools config
- **`Clients/{name}/`** — per-client project folder with 6 lifecycle phases
- **`_templates/`** — 7 reusable templates (meeting, decision, discovery, standup, UAT, handover, note)
- **`90_Journal/`** for daily notes
- **`91_Decisions/`** for an append-only decision log
- **`92_Resources/`** for saved articles and references
- A `.canvas` sprint board inside your client's build folder

---

## 1 · Install Obsidian

1. Go to [obsidian.md](https://obsidian.md) — download the version for your OS
2. Install · open
3. On welcome screen, choose **"Open folder as vault"**
4. Navigate to your vault folder, click "Select folder"
5. When asked about plugins, click **"Trust author and enable plugins"**

---

## 2 · Configure (10 min, do once)

### Settings → Files & Links

| Setting | Value |
|---|---|
| Default location for new attachments | "In the folder specified below" |
| Attachment folder path | `_Attachments` |
| New link format | Shortest path when possible |
| Use [[Wikilinks]] | ON |
| Automatically update internal links | ON |
| Show all file types | ON |

### Settings → Core plugins (turn ON)

- Daily notes
- Templates
- Canvas
- Backlinks
- Graph view
- Outgoing links
- Outline
- Tag pane
- Quick switcher
- Bookmarks
- File recovery

### Settings → Templates

- Template folder location: `_templates`

### Settings → Daily notes

- Date format: `YYYY-MM-DD`
- New file location: `90_Journal`
- Template file location: `_templates/note`

### Settings → Community plugins

1. Click "Turn on community plugins" (warning is normal — accept)
2. Browse community plugins, install + enable these 3:

| Plugin | Why |
|---|---|
| **Dataview** | Required for dashboards. Reads YAML frontmatter, generates live tables |
| **Tasks** | Aggregates all `- [ ]` checkboxes from any note into one view |
| **Templater** | Smarter templates with date / title auto-fill |

3. After install, configure Templater:
   - Template folder location: `_templates`
   - Trigger Templater on new file creation: ON

---

## 3 · The 8 keyboard shortcuts you'll use 90% of the time

| Shortcut | What it does |
|---|---|
| `Ctrl + O` | **Quick switcher** — find any note by name. Your main navigation. |
| `Ctrl + N` | New note |
| `Ctrl + E` | Toggle Edit / Preview mode |
| `Ctrl + P` | Command palette — any action by name |
| `Ctrl + G` | Graph view — visual map of your project knowledge |
| `Ctrl + Shift + F` | Search inside all note content |
| `Ctrl + L` | Toggle checkbox `- [ ]` ↔ `- [x]` |
| `Ctrl + B` / `Ctrl + I` | **Bold** / *Italic* |

Learn these first. Everything else is bonus.

---

## 4 · Your project lifecycle

The vault follows a 6-phase delivery lifecycle per client:

```
01_Discovery → 02_Design_System → 03_Build → 04_UAT → 05_Production → 06_Meetings
```

### Phase 1 · Discovery
Your first 1-3 meetings with the client. Capture:
- Who the stakeholders are and what they influence
- What data exists and where it lives
- What they want vs what they need (often different)
- Business context, KPIs, governance constraints

Use the **discovery template** for structured capture. Use the **meeting template** for free-form calls.

### Phase 2 · Design System
Before you open Power BI Desktop:
- Lock down brand colors (7 hex codes minimum)
- Choose fonts (title + body)
- Get the logo
- Generate `theme.json` and load it into Power BI
- Sketch wireframes for each page

This prevents the "design by committee" death spiral. You present one branded direction, not three grey-background options.

### Phase 3 · Build
The active development phase:
- **data-model.md** — document every table, relationship, and calculated column
- **dax-log.md** — every non-trivial DAX measure with rationale (future-you will thank present-you)
- **pages.md** — inventory of every report page + status
- **sprint-board.canvas** — drag tasks between columns as you work

### Phase 4 · UAT
Structured user acceptance testing:
- **test-plan.md** — what to test, who tests, acceptance criteria
- **feedback-log.md** — centralised feedback (no more hunting through emails)
- **sign-off.md** — formal record that the client accepted the deliverable

### Phase 5 · Production
Everything needed to run and maintain the report:
- Deployment config (workspace, pipeline, refresh schedule)
- Credentials (masked — never store plaintext passwords)
- Monitoring plan (alerts, capacity, refresh failures)
- Handover document for the client

### Phase 6 · Meetings
All meeting notes for this client go here. Chronological. Searchable forever.

---

## 5 · Daily workflow · 10 minutes per day

### Morning (3 min)
1. Open Obsidian
2. `Ctrl + O` → type "focus" → opens `00_FOCUS`
3. Check your sprint status — what's in progress? what's blocked?
4. Add today's priority at the top

### When something happens

| Situation | What to do |
|---|---|
| Client call | `Ctrl + N` → `YYYY-MM-DD-{client}-{topic}` → drag into `Clients/{name}/06_Meetings/` → insert `meeting` template |
| Discovery session | Same flow → insert `discovery` template |
| Design decision made | `Ctrl + N` → into `91_Decisions/` → insert `decision` template |
| DAX measure created | Open `dax-log.md` → append measure name + DAX + rationale |
| UAT feedback received | Open `feedback-log.md` → append or `Ctrl + N` → insert `uat-feedback` template |
| Sprint task moved | Open `sprint-board.canvas` → drag card to new column |
| Random idea | Open `00_FOCUS` → add to "Quick capture" section |

### Friday wrap (10 min)
1. Open `00_DASHBOARD` — see project status across all clients
2. Update statuses on any items that changed
3. Review `91_Decisions/` — anything unresolved?
4. Roll over uncompleted tasks from `00_FOCUS`
5. One sentence to self: biggest learning this week

---

## 6 · The 4 hub files explained

### `00_START_HERE.md` · the index
Your home page. Lists every folder + what's inside. Open this when you forget where something is.

### `00_DASHBOARD.md` · the live dashboard
Tables that update automatically based on `status:` in your notes' frontmatter. Shows in-progress · blocked · recent meetings · recent decisions · project completion. If a table is empty, no notes match that filter yet.

### `00_FOCUS.md` · daily driver
What you open every morning. Current sprint priorities · blockers · quick capture · weekly checklist.

### `00_HOW_THIS_WORKS.md` · your personal manual
Customised explanation of YOUR vault structure. Reference if you forget the system.

---

## 7 · Working with the sprint board

The `.canvas` file is a visual Kanban board built into Obsidian.

1. Open `sprint-board.canvas`
2. You see 4 columns: **Backlog** → **In Progress** → **Blocked** → **Done**
3. Each card is a task
4. **Drag cards** between columns as work progresses
5. **Double-click** a card to add notes, links, or detail
6. **Right-click** to add new cards, change colors, or delete
7. **Link cards to notes** by typing `[[note-name]]` inside a card

Update the board at the start and end of each day. It becomes your standup visual.

---

## 8 · The design system workflow

### Before you open Power BI Desktop

1. Open `Clients/{name}/02_Design_System/brand-guide.md`
2. Confirm you have: 7 hex colors, primary font, body font, logo path
3. Open `theme.json` — verify the `dataColors` array matches
4. In Power BI Desktop: **View → Themes → Browse for themes** → select `theme.json`
5. All new visuals inherit the client's brand automatically

### The 7-color system

| Slot | Purpose | Example |
|---|---|---|
| Color 1 | Primary brand / first data series | `#1A73E8` |
| Color 2 | Secondary brand / second series | `#34A853` |
| Color 3 | Accent / highlights | `#FBBC04` |
| Color 4-7 | Extended palette for charts | varies |

Rule: never use more than 7 colors in a single visual. If you need more, your visual needs redesigning.

---

## 9 · Credential management

The `credentials.md` file uses `{MASKED}` placeholders:

```markdown
## SQL Server
- Server: {SERVER_NAME}
- Database: {DATABASE_NAME}
- Auth: {SQL_AUTH | WINDOWS_AUTH}
- Username: {MASKED}
- Password: {MASKED}

## Power BI Service
- Workspace: {WORKSPACE_NAME}
- Dataset ID: {DATASET_ID}
- Gateway: {GATEWAY_NAME}
```

**Rules:**
- NEVER store actual passwords in the vault
- Use this as a reference map — actual credentials go in a password manager
- If you need to share the vault, this file has no sensitive data
- Update connection strings here when they change — it's your lookup table

---

## 10 · Adding a new client

When you win a new project:

1. Copy the entire `Clients/{existing-client}/` folder
2. Rename to `Clients/{new-client}/`
3. Clear the content of each file (keep the templates/structure)
4. Update YAML frontmatter: `client: {new-client}` on every file
5. Create a new `theme.json` with the new client's colors
6. Add new client to `00_START_HERE.md` index

Or just ask Claude again: *"Add a new client to my Power BI hub"* — and answer the project-specific questions (Q3-Q8).

---

## 11 · Backups + sync

Your vault is a folder of plain text files:

- **Backup**: OneDrive / Google Drive / Dropbox / any folder sync tool
- **Sync between devices**: put the vault in a cloud folder. Close Obsidian on one device before opening on another.
- **Version control**: if you're comfortable with git, the vault is perfectly git-friendly (especially if you use PBIP format for your Power BI files too)

**Rule**: never edit the same file from 2 devices at once. Conflicts get messy.

---

## 12 · Common questions

**"My dashboard tables are empty"**
No notes match the query yet. Open any note → add `status: in_progress` to its frontmatter → table fills.

**"How do I track multiple clients?"**
Each client gets their own folder under `Clients/`. The `00_DASHBOARD` aggregates across all clients.

**"Can my team use this too?"**
Yes — put the vault in a shared OneDrive/SharePoint folder. Agree on naming conventions. Use the `owner:` frontmatter field to track who's responsible for what.

**"How does this relate to my Power BI files?"**
The vault is your documentation and project management layer. Your `.pbix` / `.pbip` files live wherever you normally put them (local, SharePoint, git). Reference their location in `05_Production/deployment.md`.

**"I use Azure DevOps / Jira / Monday for project management"**
This vault complements, not replaces. Use your PM tool for tickets visible to the client. Use the vault for your thinking layer — discovery notes, design rationale, DAX documentation, decision log.

**"How do I export the design system to a client presentation?"**
Copy `brand-guide.md` content into a slide deck, or ask Claude to build a presentation layer from your vault content.

---

## 13 · When to come back to Claude

The vault is yours forever. Come back when:

- You want to add a new client project
- You want to evolve your methodology based on lessons learned
- You have months of notes and want them analysed for patterns
- You want to build a client-facing report from your vault data
- You want to create training materials from your delivery framework

Otherwise, just use the vault. The system works whether or not Claude is in the loop.

---

## 14 · One sentence summary

> A folder of markdown files becomes your Power BI delivery system. Open it in Obsidian. Capture everything. Connect it with `[[links]]`. Never start a project from scratch again.

That's it.
