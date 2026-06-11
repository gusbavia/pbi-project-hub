# Reference · Templates

The 7 templates the skill always generates. Customise after install.

## `_templates/note.md` · generic note

```markdown
---
title: <% tp.file.title %>
type: note
status: not_started
client:
tags: []
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.file.title %>

## Context
_Why does this note exist?_

## Content
_The substance._

## Open questions
- [ ]

## Links
-
```

## `_templates/meeting.md` · client meetings, stakeholder calls

```markdown
---
title: <% tp.date.now("YYYY-MM-DD") %> · {subject}
type: meeting
client:
participants: []
topic:
related: []
tags: [meeting]
date: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.date.now("YYYY-MM-DD") %> · {subject}

## Purpose
_One sentence._

## Pre-read / preparation
-

## Discussion
_Key points raised, in order._

## Decisions
- [ ] _What was agreed_

## Action items
- [ ] Me:
- [ ] Client:

## Follow-ups
-

## Raw notes
_Free-form below._
```

## `_templates/decision.md` · decision log entry

```markdown
---
title: <% tp.date.now("YYYY-MM-DD") %> · {decision}
type: decision
status: proposed
client:
owner:
stakeholders: []
related: []
tags: [decision]
date: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.date.now("YYYY-MM-DD") %> · {decision}

## Context
_What situation prompted this decision?_

## Options considered
1. **Option A** —
2. **Option B** —
3. **Option C** —

## Decision
_What was chosen. Be specific._

## Rationale
_Why this option over the others._

## Consequences
- _What changes_
- _What risks we accept_
- _What we give up_

## Review
- Date:
- Trigger to revisit:
```

## `_templates/discovery.md` · discovery session capture

```markdown
---
title: <% tp.date.now("YYYY-MM-DD") %> · Discovery · {client}
type: discovery
client:
participants: []
session_number: 1
tags: [discovery, meeting]
date: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.date.now("YYYY-MM-DD") %> · Discovery · {client}

## Business context
_What does the business do? Where does this project fit?_

## The problem
_What decision can't they make today? What's the gap?_

## Users + personas
- Primary user:
- Secondary users:
- Technical comfort (1-5):

## Data landscape
- Sources:
- Volume:
- Refresh frequency:
- Known quality issues:

## KPIs + metrics
1.
2.
3.

## Success criteria
_How will we know this is done?_

## Constraints
- Budget:
- Timeline:
- Compliance:

## Action items
- [ ] Me:
- [ ] Client:

## Open questions
-
```

## `_templates/standup.md` · daily / weekly standup

```markdown
---
title: <% tp.date.now("YYYY-MM-DD") %> · Standup
type: standup
client:
tags: [standup]
date: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.date.now("YYYY-MM-DD") %> · Standup

## Done since last standup
-

## Doing today
-

## Blocked
-

## Notes
-
```

## `_templates/uat-feedback.md` · UAT testing feedback

```markdown
---
title: <% tp.date.now("YYYY-MM-DD") %> · UAT Feedback · {client}
type: uat
client:
tester:
page:
severity: medium  # low · medium · high · critical
status: open      # open · in_progress · resolved · wont_fix
tags: [uat, feedback]
date: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.date.now("YYYY-MM-DD") %> · UAT Feedback

## Page / visual
_Which report page and visual is this about?_

## Expected behaviour
_What should happen?_

## Actual behaviour
_What actually happens?_

## Steps to reproduce
1.
2.
3.

## Screenshot
_Paste in _Attachments/ and link: ![[screenshot.png]]_

## Resolution
_How was this resolved? (fill after fix)_
```

## `_templates/handover.md` · client handover checklist

```markdown
---
title: Handover · {client}
type: handover
client:
status: not_started
owner:
tags: [handover, production]
date: <% tp.date.now("YYYY-MM-DD") %>
---

# Handover · {client}

## Report overview
- Report name:
- Workspace:
- Dataset:
- Pages: (list)

## Access
- [ ] Workspace access granted to client team
- [ ] Row-level security configured and tested
- [ ] Service principal / gateway configured

## Documentation delivered
- [ ] User guide (how to use the report)
- [ ] Data dictionary (what each field means)
- [ ] Refresh schedule documented
- [ ] Known limitations documented

## Training
- [ ] Walkthrough session completed
- [ ] Recording shared
- [ ] Q&A session completed

## Support
- Support period: {dates}
- Contact method:
- SLA:

## Sign-off
- [ ] Client accepted the deliverable
- Signed by:
- Date:

## Post-handover notes
_Anything that came up after handover._
```
