# QA Audit Toolkit

**Free, open-source Quality Assurance templates for BPO and contact-centre teams.**

Running quality in a contact centre means auditing calls and chats, scoring them fairly, agreeing on scores across auditors, finding root causes and coaching agents. Most teams rebuild these tools from scratch. This toolkit gives you ready-made, editable templates so you can start in minutes.

## What's inside
| File | What it's for |
|---|---|
| [templates/qa-audit-scorecard.xlsx](templates/qa-audit-scorecard.xlsx) | **Excel scorecard with automatic scoring**: Y / N / NA dropdowns, fatal-error logic, grades and a self-updating summary (average score, fatal rate, % meeting target, parameter-wise failure %) |
| [templates/kpi-dashboard.xlsx](templates/kpi-dashboard.xlsx) | **Excel KPI dashboard**: Quality score, FCR, CSAT, NPS and AHT against targets, with month and team filters, a monthly trend, a team comparison and a built-in data check |
| [templates/repeat-call-analysis-toolkit.xlsx](templates/repeat-call-analysis-toolkit.xlsx) | **Excel repeat-call analysis toolkit**: flags repeats automatically (same customer + same reason within a set window), splits them by driver (Advisor / Process / Technology / Customer), with a dashboard of repeat % by reason, LOB, advisor and week, plus a 5-Why RCA sheet and an action tracker |
| [templates/dsat-detractor-analysis.xlsx](templates/dsat-detractor-analysis.xlsx) | **Excel DSAT / Detractor analysis**: tag each unhappy survey to one reason, see controllable vs non-controllable, check the call against the comment, and get a dashboard (NPS, CSAT, top 5 root causes, TL and OM view, weekly trend) plus a coaching list of agent-controllable cases |
| [templates/detractor-callback-tracker.xlsx](templates/detractor-callback-tracker.xlsx) | **Excel Detractor callback tracker (closing the loop)**: log every Detractor, the callback time, whether the customer was reached and the outcome; flags Open and Overdue cases, and a dashboard shows callback rate, % called within your time target, % reached, % recovered, plus TL and OM views and top reasons |
| [templates/call-audit-form.csv](templates/call-audit-form.csv) | A weighted call/chat audit form with fatal and non-fatal parameters |
| [templates/calibration-sheet.csv](templates/calibration-sheet.csv) | Compare scores from several auditors on the same call and track variance |
| [templates/rca-5-why.md](templates/rca-5-why.md) | A simple root-cause analysis (5 Whys + DMAIC) template |
| [templates/coaching-log.csv](templates/coaching-log.csv) | Track agent coaching, actions and follow-up dates |

## How to use
1. Download the file you need (click the file, then the download button).
2. Open it in Excel or Google Sheets.
3. Rename the parameters and weights to match your process.

### Using the Excel scorecard
- **Parameters** tab: set parameter names, Fatal / Non-fatal, and weights (non-fatal weights should total 100).
- **Audit Log** tab: one row per audit. Choose Y, N or NA for each parameter.
- **Summary** tab: updates by itself. Change the target and excellent thresholds to your own.
- Score = weight earned ÷ weight applicable (NA is left out). Any fatal "N" makes the score 0.

### Using the KPI dashboard
- **Settings** tab: set your targets (Quality, FCR, CSAT, NPS, AHT), team names and report months.
- **KPI Log** tab: one row per team per week (or per day). Yellow cells are inputs; grey cells calculate by themselves. Delete the sample rows first.
- **Dashboard** tab: pick a month and a team. KPI tiles turn green (on target) or red (below target).
- The **Check** column flags impossible rows, for example more resolved contacts than contacts handled.
- Averages are weighted: a week with more audits or contacts counts more. AHT is better when lower.

## Quality basics used here
- **Fatal parameter**: a critical error (e.g. wrong information, compliance breach). If failed, the audit score becomes 0.
- **Non-fatal parameter**: scored normally and adds to the total.
- **Calibration variance**: the gap between an auditor's score and the agreed (master) score. Lower is better; many teams aim for within ±5%.
- **FCR (First Contact Resolution)**: share of contacts solved the first time, with no repeat contact.
- **CSAT**: share of survey responses rated 4 or 5 out of 5.
- **NPS (Net Promoter Score)**: % promoters (9–10) minus % detractors (0–6), from -100 to +100.
- **AHT (Average Handle Time)**: talk + hold + after-call work per contact.

## Important
These templates contain **sample data only**. Never upload real customer, agent or client data to a public repository.

### Using the repeat-call analysis toolkit
- **Settings** tab: set the repeat window (default 7 days) and your repeat % target.
- **Call Log** tab: paste one row per call (date and time, masked customer ID, LOB, call reason, advisor, TL, resolved Y/N). The Is Repeat? column fills itself.
- Tag a **Repeat driver** for every repeat. Rows still needing a tag show "Tag driver".
- **Dashboard** tab: updates by itself. Change the yellow call-reason, LOB and advisor names to match your data.
- Use **5-Why RCA** on your top 3 repeat reasons, then log fixes in **Action Tracker** with the before and after repeat %.

### Using the DSAT / Detractor analysis template
- **Lists** tab: set your reasons (each linked to one driver: Agent behaviour, Process / policy, Product, Technology), LOBs, TL, OM and agent names.
- **Survey Log** tab: delete the sample rows and paste one row per survey (NPS 0-10 or CSAT 1-5). For each Detractor / DSAT pick a Reason; the driver and "Controllable?" fill themselves.
- Listen to the negative calls and pick a verdict. The **Check** column flags rows to fix, for example "Tag reason" or "Re-check tag" when the call and the tag disagree.
- **Dashboard** tab: pick a month and LOB. Untagged surveys are left out of driver and controllable percentages, and calls not listened to are left out of listening percentages.
- **Coaching List** tab: only the cases the agent could have changed, grouped by agent. Mark "Coached?" = Y on Survey Log when done.

### Using the Detractor callback tracker
- **Settings** tab: set your callback time target (default 48 hours), the report "as of" date, and your LOB, reason, TL and OM names.
- **Callback Log** tab: delete the sample rows and paste one row per Detractor (yellow columns). Add the callback date-time, Reached? (Y/N) and the Outcome when the call is made. Grey columns fill themselves.
- **Status** shows Open (not called yet, still within target), Overdue (past target), Not reached, Tag outcome or Closed. The **Check** column flags rows to fix.
- **Dashboard** tab: updates by itself. "% recovered" counts only customers you actually reached; callbacks still pending are left out of "% within target".

## Roadmap
- [x] Excel version with automatic score formulas
- [x] Simple KPI dashboard (Quality score, FCR, CSAT/NPS, AHT)
- [x] Repeat-call analysis toolkit (repeat flag, driver split, RCA, action tracker)
- [x] DSAT / Detractor analysis (driver tagging, controllable vs non-controllable, coaching list)
- [x] Detractor callback tracker (closing the loop: callback time, reach, outcome, TL / OM view)
- [ ] AI prompt pack for call summaries and audit comments
- [ ] Six Sigma for BPO: a beginner's guide with worked contact-centre examples

## Contributing
Ideas, fixes and new templates are welcome. Open an issue or a pull request.

## License
[MIT](LICENSE). Free to use, change and share.
