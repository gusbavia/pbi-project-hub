# Reference · Scenarios

Real-world scenarios Power BI consultants encounter. Use these examples when guiding users through their first week with the vault.

## Scenario 1 · "I just had a client kickoff meeting"

1. Open Obsidian
2. `Ctrl + N` → name `2026-04-16-acme-kickoff`
3. Drag into `Clients/Acme/06_Meetings/`
4. `Ctrl + P` → "Templates: Insert template" → discovery
5. Fill the template inline during the call
6. Action items become `- [ ]` checkboxes
7. After the call: update `stakeholder-map.md` and `requirements.md` with key findings

Result: structured discovery record. Stakeholder names, KPIs, data sources, and success criteria captured in one place.

## Scenario 2 · "The client sent brand guidelines"

1. Save the logo to `_Attachments/acme-logo.png`
2. Open `Clients/Acme/02_Design_System/brand-guide.md`
3. Fill in the 7 hex colors, fonts, and logo path
4. Open `Clients/Acme/02_Design_System/theme.json`
5. Update the `dataColors` array with the hex codes
6. In Power BI Desktop: View → Themes → Browse for themes → select `theme.json`
7. All new visuals inherit the brand automatically

Result: every visual on every page is on-brand from the first drag-and-drop.

## Scenario 3 · "I wrote a complex DAX measure and need to document it"

1. Open `Clients/Acme/03_Build/dax-log.md`
2. Add a new section:
   ```
   ### Revenue YoY %
   - Purpose: Year-over-year revenue growth percentage
   - Used on: Executive Summary, Trends page
   - Dependencies: [Total Revenue], Date table

   ```dax
   Revenue YoY % =
   VAR _current = [Total Revenue]
   VAR _previous = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))
   RETURN DIVIDE(_current - _previous, _previous, BLANK())
   ```

   - Rationale: DIVIDE() handles div/zero gracefully. SAMEPERIODLASTYEAR respects fiscal calendar.
   - Edge cases: returns BLANK for first year (no prior year data)
   ```
3. Save

Result: 6 months from now, anyone maintaining this report can understand what the measure does and why.

## Scenario 4 · "I need to make a design decision"

The client wants filters on every page. You think a filter pane is better. Log it.

1. `Ctrl + N` → `2026-04-16-decision-filter-pattern`
2. Drag into `91_Decisions/`
3. Insert template "decision"
4. Fill:
   - **Context**: client wants individual slicers on every page for date, region, product
   - **Options**: (A) individual slicers per page, (B) collapsible filter pane, (C) dedicated filter page with bookmarks
   - **Decision**: Option B — collapsible filter pane
   - **Rationale**: saves 30% of page real estate, consistent UX, easier to maintain. Client agreed after seeing mockup.
   - **Consequences**: requires custom bookmark setup, slight learning curve for users

Result: when the client's new hire asks "why don't we have slicers?" in 3 months, you have the answer.

## Scenario 5 · "UAT feedback is coming in from multiple people"

1. For each piece of feedback: `Ctrl + N` → `2026-04-16-uat-{issue}`
2. Insert template "uat-feedback"
3. Fill: page, expected vs actual, severity, screenshots
4. Drag into `Clients/Acme/04_UAT/`
5. Open `feedback-log.md` — Dataview query auto-aggregates all UAT notes:
   ```dataview
   TABLE severity, status, page, tester
   FROM "Clients/Acme/04_UAT"
   WHERE type = "uat"
   SORT severity DESC
   ```
6. Update `status:` on each item as you fix them (open → in_progress → resolved)

Result: no more hunting through emails. All UAT feedback in one place, filterable by severity, trackable by status.

## Scenario 6 · "I'm starting the build phase"

1. Open `Clients/Acme/03_Build/sprint-board.canvas`
2. You see 4 columns: Backlog → In Progress → Blocked → Done
3. Add cards for each deliverable:
   - "Connect to SQL Server data source"
   - "Build date dimension"
   - "Create star schema relationships"
   - "Build Executive Summary page"
   - "Implement RLS by region"
4. Drag "Connect to SQL Server" to In Progress
5. Start building

Each morning: open the canvas, see what's in flight, drag completed work to Done.

## Scenario 7 · "I need to set up credentials for a new data source"

1. Open `Clients/Acme/05_Production/credentials.md`
2. Add a new section:
   ```
   ## Azure SQL Database
   - Server: {SERVER_NAME}.database.windows.net
   - Database: {DATABASE_NAME}
   - Auth: SQL Authentication
   - Username: {MASKED}
   - Password: {MASKED — stored in 1Password/Azure Key Vault}
   - Port: 1433
   - SSL: Required
   ```
3. Actual credentials go in your password manager — this is just the reference map

Result: you know WHERE every connection points without storing secrets in plaintext.

## Scenario 8 · "The project is done — time to hand over"

1. Open `Clients/Acme/05_Production/handover.md`
2. Work through the checklist:
   - [ ] Workspace access granted
   - [ ] RLS tested
   - [ ] Documentation delivered
   - [ ] Training completed
   - [ ] Sign-off received
3. Open `Clients/Acme/05_Production/deployment.md` — verify refresh schedule, gateway config, alerting
4. Open `Clients/Acme/05_Production/monitoring.md` — document what to watch
5. Update the client's `_MOC.md` — mark all phases as `done`

Result: structured handover. Nothing forgotten. Client has everything they need. You have a permanent record of what was delivered.

## Scenario 9 · "I won a new client"

1. Copy `Clients/Acme/` folder → rename to `Clients/NewClient/`
2. Clear content from each file (keep structure)
3. Update YAML frontmatter: `client: NewClient` on every file
4. Create a new `theme.json` with the new client's colors
5. Add new client to `00_START_HERE.md`
6. Start the discovery phase

Or just ask Claude: *"Add a new client to my Power BI hub"* — answer Q3-Q8 and get a fresh project folder.

## Scenario 10 · "I want to review my practice methodology"

1. Open `_Practice/methodology.md`
2. After each completed project, add a "Lessons learned" section:
   ```
   ### Post-Acme lessons (2026-04)
   - Discovery needs a dedicated "data quality" session — we underestimated cleanup
   - Theme JSON should include conditional formatting colors — we forgot and had to retrofit
   - UAT should start 1 week before the deadline, not 2 days
   ```
3. These lessons compound. By your 5th project, the methodology is battle-tested.

Result: your practice improves systematically, not just from memory.

## Scenario 11 · "A stakeholder changed — I need to update the map"

1. `Ctrl + O` → search "stakeholder-map" → open `Clients/Acme/01_Discovery/stakeholder-map.md`
2. Update:
   ```
   ### Sarah Chen (new CFO)
   - Role: CFO · replaced James Wong
   - Influence: HIGH — final sign-off authority
   - Preference: wants financial detail, not just summary
   - Relationship: met 2026-04-16, positive first impression
   ```
3. Add a log entry: `### 2026-04-16 — CFO change. Sarah replaces James. Reschedule exec demo.`

Result: you're never surprised by org changes. The stakeholder map is your relationship intelligence.

## Scenario 12 · "I need to find something from 3 months ago"

Three ways:
1. **`Ctrl + O`** — if you remember the file name
2. **`Ctrl + Shift + F`** — if you remember any keyword (searches inside all notes)
3. **`Ctrl + G`** → Graph view — if you remember the topic area and want to navigate visually

Bonus: tag-based search → `Ctrl + Shift + F` → type `tag:#client/acme` finds everything for that client.

Everything you captured is searchable forever. This is the compound return on the 2 minutes you spend capturing each meeting.
