# IT Service Delivery & SLA Performance Dashboard with AI Insights

A Power BI dashboard on top of a Google Sheets data layer, with an n8n workflow that uses rule checks and an LLM (Groq) to draft a plain-language weekly explanation of why SLA performance moved.

> **Data note:** this is a personal project built on **synthetic data** (3,841 sample service desk tickets over 12 weeks, 14 Sep to 30 Nov 2026). The figures below demonstrate the design. They are not real service performance, and no business impact has been measured.

## Power BI Dashboard 

![PowerBI Dashboard](PowerBI_Dashboard.png)


## Demo video - n8n workflow and Dashboard 


https://github.com/user-attachments/assets/7c2f076e-296d-4835-b12f-4c07bacb37aa







---

## Business case

### The problem
A standard SLA report says a target was missed. It does not say why. A service desk lead then has to work out, usually by hand before the weekly review, whether the miss came from a volume spike, a single vendor or platform, or a staffing gap. Each cause needs a different action.

### What this project does
It puts ticket volume, vendor breaches and agent capacity side by side, and drafts a short weekly explanation for each week that looks unusual. The rule that triggered each explanation, and the numbers behind it, are stored next to the text so a reviewer can check the claim quickly.

### Who it is for and the decisions it supports

| User | Decision supported |
|---|---|
| Service desk lead | Where to focus the weekly review, and whether to add cover |
| Delivery or vendor manager | Whether a vendor incident needs escalation (for example one platform causing most breaches in a week) |
| Workforce planner | Whether leave and attrition are putting SLA at risk |

### Benefits the design aims for (not measured)
- Faster root-cause analysis, because the likely cause is visible on one page.
- A consistent, reviewable weekly summary instead of a manual write-up.
- Different causes separated, so the right action is taken.
- Controls built in: rules run before the AI, the triggering rule is logged, and a person reviews each narrative before it is shared.

### How impact would be measured in a real deployment
- Time spent preparing the weekly review, before and after.
- Time from a breach spike to a documented action.
- SLA compliance trend after the interventions the insights led to.
- How often reviewers edit or reject the AI-drafted narratives.

---

## What the dashboard shows (synthetic data)

| Headline | Value |
|---|---|
| Tickets | 3,841 |
| SLA compliance | 89.6% (placeholder target: 95%) |
| Breaches | 398 |
| Average CSAT | 4.03 |

Three similar-looking SLA dips had three different causes:

| Week | SLA | Cause shown by the data |
|---|---|---|
| 19 Oct | 87.1% | Volume spike (425 tickets, 38% above the prior week) |
| 9 Nov | 82.9% | Vendor concentration (Zoom caused 76% of the week's breaches) |
| 16 and 23 Nov | 82.1% and 83.1% | Capacity gap (17 and 16 available agents against a typical 22) |

---

## How it works
![n8n Workflow SLA Weekly Insight](n8n_Workflow_SLA_Weekly_Insight.png)

```
Google Sheets (Tickets, Capacity)
        |  formulas roll up to one row per week
Weekly_Summary
        |  n8n reads the weekly rows (Monday 8 AM schedule, or manual run)
Build Prompts (Code node): tests the rules, prepares one prompt per flagged week
        |
Groq (HTTP request): writes a 2 to 3 sentence explanation
        |
AI_Insights (Google Sheets): narrative + time + Rule_Fired
        |
Power BI: KPI cards, three charts, Strategic Insights table

```

### The rules (run before the AI, not by the AI)

| Rule | Fires when |
|---|---|
| SLA dip | SLA compliance below 90% |
| Volume spike | Tickets 30% or more above the prior week |
| Vendor concentration | One platform causes 50% or more of the week's breaches |
| Capacity gap | Available agents at or below 85% of the typical week |

The thresholds are examples chosen to fit this dataset. A real team would set them from its own standards.

### Guardrails on the AI step
- The model sees only weekly metrics and the rules that fired, never raw tickets.
- The prompt tells it to name the cause as volume, vendor or capacity from the numbers given, or to say it is unclear.
- Only the final answer is stored. The `Rule_Fired` column is the audit trail.
- A person reviews each narrative before it is shared (a working practice, not yet enforced by the system).

---

## Repository contents
..

```
├── README.md
├── .gitattributes
├── ITSM_SLA_Dashboard.pbix
├── PowerBI_Dashboard.png
├── DAX_formulas.pdf
├── SLA_Weekly_Insight.json
├── Tickets_sample.csv                  (Synthetic)
└── n8n_workflow_SLA_Weekly_Insight.png

```

## Data model and key DAX

Tables: `Tickets`, `Capacity`, `weekly_Summary`, `AI_Insights`, plus `DimDate` and `DimWeek` (one row per Monday, used to filter the weekly tables together) and a `_Measures` table.

Total Tickets = COUNTROWS(Tickets)

SLA Met = CALCULATE(COUNTROWS(Tickets), Tickets[SLA_Met] = "Yes")

SLA Compliance % = DIVIDE([SLA Met], [Total Tickets])

Breaches = [Total Tickets] - [SLA Met]

Capacity Utilisation % = DIVIDE([Tickets per Agent], [Ticket Norm per Agent])
```

Week_Start on Tickets is built in Power Query with `Date.StartOfWeek([Created_Date], Day.Monday)`.

---

## Data quality and validation

- SLA was recomputed from the raw response and resolution times and compared with the stored flag (no differences).
- The original Week_Start column was one week out on 3,190 of 3,841 rows. It was rebuilt from Created_Date, and weekly counts were reconciled to the 3,841 total.
- A formula error in the P1/P2 compliance column was found by recomputing it from the raw data, before the AI step read it.
- The five AI narratives were read against their `Rule_Fired` text and the weekly numbers.

---

## Setup (to reproduce)

1. **Google Sheet:** create tabs `Tickets`, `Capacity`, `Weekly_Summary`, `AI_Insights` (headers: `Week_Start`, `Narrative`, `Generated_At`, `Rule_Fired`) and `Config`. Load `data/Tickets_sample.csv` into `Tickets`.
2. **Publish for Power BI:** File > Share > Publish to web, one CSV link per tab. This makes the data public to anyone with the link, so use synthetic data only.
3. **n8n:** import `n8n/sla_weekly_insight.json` (Workflows > Import from file). Then set:
   - A Google Sheets OAuth2 credential, and select your own document in each Sheets node.
   - A Header Auth credential for Groq: name `Authorization`, value `Bearer <your Groq API key>`.
   - The model name in the Build Prompts node, if Groq has retired the one in the file.
4. **Power BI:** open the `.pbix`, then Transform data > Data source settings, and change each web link to your own published CSV link. Click Refresh.
5. Run the n8n workflow manually, wait a few minutes for the published links to update, then refresh Power BI.

The ServiceNow ticket-loading branch in `docs/workflow_diagram.png` is a production design and is **not** included in the exported workflow.

---

## Security notes
- Never commit API keys. The exported n8n file should contain credential names only, but open it in a text editor and search for `gsk_` and `Bearer` before uploading.
- The `.pbix` stores the web links to the published sheet. They point at synthetic data only.
- Publish to web is for demos. Real ticket data needs authenticated access, for example a gateway, a database or SharePoint.

## Limitations and next steps
- Data is synthetic, and new weekly rows are added by hand.
- Thresholds, the 95% SLA target and the 15 tickets-per-agent norm are placeholders.
- The vendor rule uses a share threshold only, so a very small week could trigger it by chance. A minimum breach count would fix that.
- Power BI Desktop has no automatic refresh without a Power BI Service account.
- Next: a live ticket feed with an upsert and a data-quality check, an approval column so only reviewed narratives reach the dashboard, and a config tab for thresholds.

## Tech stack
Google Sheets, Power BI (DAX, Power Query), n8n, Groq (LLM API).

## License
[Choose a license, for example MIT, or state "All rights reserved".]
