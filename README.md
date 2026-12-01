# QA Audit Toolkit

**Free, open-source Quality Assurance templates for BPO and contact-centre teams.**

Running quality in a contact centre means auditing calls and chats, scoring them fairly, agreeing on scores across auditors, finding root causes and coaching agents. Most teams rebuild these tools from scratch. This toolkit gives you ready-made, editable templates so you can start in minutes.

## What's inside
| File | What it's for |
|---|---|
| [templates/call-audit-form.csv](templates/call-audit-form.csv) | A weighted call/chat audit form with fatal and non-fatal parameters |
| [templates/calibration-sheet.csv](templates/calibration-sheet.csv) | Compare scores from several auditors on the same call and track variance |
| [templates/rca-5-why.md](templates/rca-5-why.md) | A simple root-cause analysis (5 Whys + DMAIC) template |
| [templates/coaching-log.csv](templates/coaching-log.csv) | Track agent coaching, actions and follow-up dates |

## How to use
1. Download the file you need (click the file, then the download button).
2. Open it in Excel or Google Sheets.
3. Rename the parameters and weights to match your process.

## Quality basics used here
- **Fatal parameter**: a critical error (e.g. wrong information, compliance breach). If failed, the audit score becomes 0.
- **Non-fatal parameter**: scored normally and adds to the total.
- **Calibration variance**: the gap between an auditor's score and the agreed (master) score. Lower is better; many teams aim for within ±5%.

## Important
These templates contain **sample data only**. Never upload real customer, agent or client data to a public repository.

## Roadmap
- [ ] Excel version with automatic score formulas
- [ ] Simple KPI dashboard (Quality score, FCR, CSAT/NPS, AHT)
- [ ] AI prompt pack for call summaries and audit comments

## Contributing
Ideas, fixes and new templates are welcome. Open an issue or a pull request.

## License
[MIT](LICENSE). Free to use, change and share.
