# Reference · Discovery question framework

20+ questions a senior Power BI consultant asks in the first 1-3 meetings. Organised by category. Not all questions apply to every engagement — pick the ones that fit.

## How to use this

1. Before your first client meeting, scan the categories below
2. Pick 8-12 questions relevant to the engagement
3. Use the **discovery template** (`_templates/discovery.md`) to capture answers live
4. After the meeting, update `01_Discovery/requirements.md` and `01_Discovery/stakeholder-map.md`

Don't read these like a script. Weave them into conversation. The goal is understanding, not interrogation.

---

## Category 1 · Business context

**Q1 · "What does your business do, and where does this report fit in the bigger picture?"**
Why: establishes whether this is a strategic dashboard or an operational tool. Changes everything about design and KPI selection.

**Q2 · "What decision will this report help you make that you can't make today?"**
Why: forces the stakeholder to articulate the gap. If they can't, the project scope is unclear.

**Q3 · "Who will look at this report, and how often?"**
Why: daily ops users need different design than monthly exec reviewers. Determines refresh frequency, interactivity level, and visual density.

**Q4 · "What are you using today? (Excel · another BI tool · nothing · gut feeling)"**
Why: migration projects have different constraints than greenfield. Also reveals what the client considers "good enough" as a benchmark.

**Q5 · "What's the business event or deadline driving this project?"**
Why: urgency shapes scope. "Board meeting in 3 weeks" vs "sometime this quarter" produce very different delivery plans.

---

## Category 2 · Users + personas

**Q6 · "Walk me through a typical day for the person who'll use this report."**
Why: reveals the consumption context. Are they on mobile? In a warehouse? In back-to-back meetings? This shapes layout, visual density, and interactivity.

**Q7 · "How technically comfortable is your audience with data? (1 = 'just show me the number' · 5 = 'I want to slice and drill')"**
Why: determines interactivity level. Level 1 users get curated KPIs. Level 5 users get slicers, drill-through, and bookmarks.

**Q8 · "Who else in the organisation will want access eventually?"**
Why: Row-Level Security planning. Workspace governance. Capacity planning. Better to design for this upfront than retrofit.

**Q9 · "Is there an executive sponsor? Who signs off on the final deliverable?"**
Why: identifies the actual decision-maker vs the person you're talking to. Avoid the "my boss doesn't like it" surprise at UAT.

---

## Category 3 · Data landscape

**Q10 · "Where does the data live today? (database · SharePoint · Excel · API · ERP · CRM)"**
Why: determines connection mode, refresh strategy, and data transformation complexity.

**Q11 · "How often does the data change? (real-time · daily · weekly · monthly · ad-hoc)"**
Why: drives Import vs DirectQuery decision, refresh schedule, and whether incremental refresh is needed.

**Q12 · "How much data are we talking about? (rows, tables, time range)"**
Why: performance planning. 100K rows vs 100M rows produce radically different architecture decisions.

**Q13 · "Who owns the data? Is there a DBA or data team I should coordinate with?"**
Why: access provisioning. Credential management. Change management when you need a new view or column.

**Q14 · "Is the data clean, or will we need transformation? Any known quality issues?"**
Why: scope calibration. "The data is ready" almost never means the data is ready. But this question surfaces the known gaps early.

**Q15 · "Are there any data sources that require VPN, firewall rules, or special access?"**
Why: gateway requirements. On-premises data gateway setup. Cloud-to-on-prem connectivity. These are the delays that kill timelines.

---

## Category 4 · KPIs + metrics

**Q16 · "What are the 3-5 numbers that matter most to this audience?"**
Why: the hero metrics. These go on page 1, above the fold, large and unmissable.

**Q17 · "How do you define [metric]? Is the definition documented anywhere?"**
Why: "revenue" means different things to sales, finance, and ops. Pin down the calculation before building it.

**Q18 · "What comparisons matter? (vs last year · vs target · vs budget · vs benchmark)"**
Why: determines whether you need time intelligence DAX, target tables, or benchmark datasets.

**Q19 · "Are there any metrics you track today that you know are wrong or misleading?"**
Why: reveals landmines. If the current Excel report double-counts returns, the client will expect the Power BI version to match (or will panic when numbers differ).

---

## Category 5 · Governance + compliance

**Q20 · "Who should NOT see this data?"**
Why: Row-Level Security requirements. Sensitivity labels. Workspace access controls. This question surfaces security needs faster than "do you need RLS?"

**Q21 · "Is there any regulatory requirement around this data? (GDPR · HIPAA · SOX · internal policy)"**
Why: data residency, retention, audit trail, and sensitivity classification requirements.

**Q22 · "Do you have an existing Power BI workspace? Who manages it?"**
Why: determines whether you're working in an established tenant with governance or setting up from scratch.

**Q23 · "How will users access the report? (Power BI Service · Teams · embedded in an app · SharePoint · email subscription)"**
Why: distribution method affects licensing (Pro vs Premium), embedding requirements, and design (responsive vs fixed).

---

## Category 6 · Success criteria + handover

**Q24 · "How will we know this project is successful? What does 'done' look like?"**
Why: the acceptance criteria question. Pin it down before you start building.

**Q25 · "After I deliver, who maintains the report? Do they know Power BI?"**
Why: determines documentation depth, training needs, and whether you design for maintainability or performance.

**Q26 · "What happens when the data model needs to change? (new column, new source, new metric)"**
Why: change management. If you'll be gone post-delivery, the system needs to be self-documenting.

**Q27 · "Budget and timeline — what are we working with?"**
Why: scope vs reality. A $5K budget and a $50K scope need an honest conversation, not a heroic attempt.

---

## Usage tips

- **First meeting**: focus on Categories 1-2 (context + users). Don't dive into data architecture until you understand the business problem.
- **Second meeting**: Categories 3-4 (data + KPIs). Bring a technical person from the client side if possible.
- **Third meeting (if needed)**: Categories 5-6 (governance + success). This is where scope locks down.
- **Solo consultant shortcut**: if you only get one meeting, prioritise Q2, Q3, Q10, Q16, Q24. These five give you 80% of what you need to start.

After discovery, summarise findings in `01_Discovery/requirements.md` and get written confirmation before moving to design.
