# Project Health Report

An n8n workflow that reads a project sheet every Friday, sets each project to Red, Amber, Green, No data or Done with fixed rules, and sends one report by Telegram and email. AI writes the summary and one question for each project owner. It never picks the colour.

**Built with:** n8n, JavaScript, Gemini API, Telegram Bot API, Gmail API, Google Sheets API

[![Watch the 58-second demo](docs/images/cover.png)](docs/demo.mp4)

## The problem

A project can look healthy only because nobody has updated its row. Someone with many projects has to open every row, compare the numbers and remember last week's status. This workflow does that check and says which project needs a call first.

## Who it is for

Project managers and team leads. It helps most if you look after many projects at once.

## How it works

```mermaid
flowchart LR
  T[Friday, 5 PM IST] --> C[Config]
  C --> P[Read Projects]
  P --> H[Read Last Status]
  H --> R[Rules set<br/>the colour]
  R --> Q{Any projects?}
  Q -->|yes| G[Gemini writes<br/>the words]
  G --> K[Code checks<br/>its numbers]
  K --> B[Build Report]
  Q -->|no| B
  B --> TG[Telegram]
  B --> E[Email]
  B --> S[(History tab)]
  TG --> D[Check Delivery]
  E --> D
  S --> D
```

![The n8n workflow after a successful run](docs/images/workflow.png)

## The main design choice

**Old or missing data is never Green.**

In the run on 24 December 2026, the sample project "Car Park Lighting" was on time, had spent 50% of its budget for 50% of the work, and had no critical issues. Its row was 24 days old. The report marked it **No data**, not Green.

## The rules

| Check | Amber | Red |
| --- | --- | --- |
| Finish date | 1 day late | 15 days late |
| Budget spent minus work done | 10 points | 20 points |
| Progress behind plan | 10 points | 20 points |
| Critical issues open | 1 | 3 |
| Finish date has passed and work is not complete | | Always |
| Spending over budget | | Always |

The worst check wins. A row older than 7 days shows No data, unless it is already Red or Done. A project with 100% of the work done and no critical issue shows Done. If two rows share one project name, that project shows No data until each has its own name. Most limits can be changed in **Config**.

## Sample output

From the run on 24 December 2026, with sample projects.

![Report by email](docs/images/email-report.png)

<details>
<summary>The same report on Telegram</summary>

<img src="docs/images/telegram-report.png" alt="Report on Telegram" width="480">

</details>

<details>
<summary>The History tab after the run</summary>

![History tab](docs/images/history.png)

</details>

The demo and screenshots show version 1. The file in this repo is version 1.1, which adds the passed finish date, Done and shared name rules, and a stricter number check. It was tested with stand-in services, not yet with the live accounts. The new template has seven sample projects.

## Problems solved along the way

- **AI can write a wrong number.** Code compares every number in the AI text with that project's data. If a number in the summary does not match, the summary is removed and the report says so. A question with a wrong number is left out.
- **One failed step should not stop the rest.** Telegram, email and the sheet are each tried. A final check then turns the run red and names what failed.
- **Running twice on one day** updates that day's rows instead of adding duplicates.

## Run it yourself

1. Import [`template/project-sheet-template.xlsx`](template/project-sheet-template.xlsx) into a blank Google Sheet. Keep the tab names `Projects` and `History`.
2. In n8n, create a new, **empty** workflow, open the **...** menu, choose **Import from file** and pick [`workflow/project-health-report.json`](workflow/project-health-report.json).
3. In **Config**, set `sheetUrl`, `telegramChatId` and `emailTo`. Change only the values, not the field names.
4. Add your own credentials for Gemini, Telegram, Gmail and Google Sheets.
5. Click **Execute** and check both messages.
6. Click **Publish** so it runs every Friday.

Every node, every failure case and troubleshooting: [docs/WORKFLOW.md](docs/WORKFLOW.md)

The file contains no keys. Never commit a workflow after typing your own chat ID, email or sheet link into it.

## Limits

- A demo with sample projects. No real company has used it.
- The number check catches numbers that are not in the data. It cannot catch a real number used in the wrong place.
- The colour is only as good as the sheet. A wrong but recent number is trusted.
- If n8n runs on your own computer, the computer must be on at 5:00 PM on Friday.

## Next steps

- [ ] Remind the owner on Thursday if a row is old
- [ ] Show how each project's colour changed over several weeks

## Credits

The idea started from a public tutorial. This version has its own workflow file, rules, checks and channels, built with help from Claude.

By [Shivani Whachal](https://shivaniwac.github.io/my-portfolio/)
