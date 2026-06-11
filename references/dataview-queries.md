# Reference · Dataview query library

Copy-paste these into any note. Each becomes a live table that updates automatically. All queries assume the vault structure from SKILL.md.

## Project status queries

### All items in progress (across all clients)
```dataview
TABLE status, client, phase, owner
FROM "Clients"
WHERE status = "in_progress"
SORT client ASC, phase ASC
```

### Everything blocked (needs attention)
```dataview
TABLE status, client, phase, owner
FROM ""
WHERE status = "blocked"
SORT updated DESC
```

### Items in review (awaiting sign-off)
```dataview
TABLE status, client, owner
FROM ""
WHERE status = "review"
SORT updated ASC
```

### Status counts (mini KPIs)
```dataview
TABLE WITHOUT ID
  status as "Status",
  length(rows) as "Count"
FROM "Clients"
WHERE status
GROUP BY status
SORT status ASC
```

## Client-specific queries

### Everything for a specific client
```dataview
TABLE status, phase, type
FROM "Clients/ClientName"
SORT phase ASC, status ASC
```

### Client meetings (most recent first)
```dataview
TABLE participants, topic, date
FROM "Clients/ClientName"
WHERE type = "meeting"
SORT date DESC
LIMIT 10
```

### Client decisions
```dataview
TABLE status, owner, date
FROM "Clients/ClientName"
WHERE type = "decision"
SORT date DESC
```

### Client UAT feedback
```dataview
TABLE severity, status, page, tester
FROM "Clients/ClientName/04_UAT"
WHERE type = "uat"
SORT severity DESC, date DESC
```

## Time-based queries

### Notes touched this week
```dataview
TABLE WITHOUT ID
  file.link as "Note",
  file.mtime as "Updated"
FROM ""
WHERE file.mtime > date(today) - dur(7 days)
SORT file.mtime DESC
LIMIT 15
```

### Deadlines in next 30 days
```dataview
TABLE status, client, owner, end as "Deadline"
FROM ""
WHERE end != null
  AND end < date(today) + dur(30 days)
  AND status != "done"
SORT end ASC
```

### Overdue items
```dataview
TABLE status, client, owner, end as "Was due"
FROM ""
WHERE end != null
  AND end < date(today)
  AND status != "done"
SORT end ASC
```

## Phase-based queries

### Discovery items across all clients
```dataview
TABLE status, client FROM ""
WHERE phase = "discovery"
SORT client ASC
```

### Build items across all clients
```dataview
TABLE status, client, owner FROM ""
WHERE phase = "build"
  AND status != "done"
SORT status ASC
```

### UAT items needing resolution
```dataview
TABLE severity, client, page FROM ""
WHERE type = "uat" AND status = "open"
SORT severity DESC
```

## Meeting + decision queries

### Recent meetings (all clients)
```dataview
TABLE client, participants, topic
FROM ""
WHERE type = "meeting"
SORT date DESC
LIMIT 10
```

### Recent decisions (all clients)
```dataview
TABLE client, status, owner
FROM "91_Decisions"
WHERE type = "decision"
SORT date DESC
LIMIT 10
```

### Decisions by client
```dataview
TABLE status, date
FROM "91_Decisions"
WHERE type = "decision" AND client = "ClientName"
SORT date DESC
```

## Tag-based queries

### Everything tagged high priority
```dataview
TABLE status, client FROM #priority/high
WHERE status != "done"
```

### All DAX-related items
```dataview
LIST FROM #type/dax
```

### All RLS-related items
```dataview
LIST FROM #type/rls
```

## Tasks plugin queries

(Requires Tasks plugin — use `tasks` instead of `dataview` as language)

### All open tasks across vault
```tasks
not done
sort by due
limit 30
```

### Tasks due this week
```tasks
not done
due before in 7 days
```

### Tasks for a specific client
```tasks
not done
path includes Clients/ClientName
sort by due
```

### Blocked tasks
```tasks
not done
description includes #status/blocked
```

## Dashboard composite queries

### Project health summary (for 00_DASHBOARD)

Use these together to create a complete project dashboard:

**Active projects:**
```dataview
TABLE WITHOUT ID
  client as "Client",
  length(rows.file.link) as "Notes",
  min(rows.end) as "Next Deadline"
FROM "Clients"
WHERE status != "done"
GROUP BY client
```

**This week's activity:**
```dataview
TABLE WITHOUT ID
  file.link as "Note",
  type as "Type",
  client as "Client"
FROM ""
WHERE file.mtime > date(today) - dur(7 days)
  AND type != null
SORT file.mtime DESC
LIMIT 10
```

**Completion tracker:**
```dataview
TABLE WITHOUT ID
  status as "Status",
  length(rows) as "Count",
  round(length(rows) / 1 * 100, 0) as "% of Total"
FROM "Clients"
WHERE status
GROUP BY status
```

## Advanced queries

### Custom column with calculated field
```dataview
TABLE
  status,
  client,
  end as "Deadline",
  (end - date(today)).day as "Days left"
FROM ""
WHERE end != null AND status != "done"
SORT (end - date(today)).day ASC
```

### Files by type across vault
```dataview
TABLE WITHOUT ID
  type as "Type",
  length(rows) as "Count"
FROM ""
WHERE type
GROUP BY type
SORT length(rows) DESC
```

## Common gotchas

- Field names are case-sensitive: `status` ≠ `Status`
- Dates must be `YYYY-MM-DD` format in frontmatter
- `FROM ""` means "the entire vault"
- `FROM "Clients/Acme"` means "only that folder and subfolders"
- `FROM #tag` means "notes with that tag"
- Combine with `OR` / `AND`: `FROM "Clients/Acme" OR "Clients/Contoso"`
- `WHERE` filters rows, `SORT` orders, `LIMIT` caps count
- If a table is empty, no notes match the query yet — not an error
