# Workflow, end to end

## Summary

| Item | Value |
| --- | --- |
| Starts | Every Friday at 5:00 PM, Asia/Kolkata |
| AI | Gemini 3.5 Flash-Lite, one request for all projects |
| Sends | One Telegram report and one email |
| Stores | One row per project per run day in the `History` tab |

## Node by node

| # | Node | What it does |
| --- | --- | --- |
| 1 | Weekly Trigger Friday 5 PM | Starts the run with the rule `0 17 * * 5` |
| 2 | Config | Holds the sheet link, chat ID, email and the limits |
| 3 | Read Projects | Reads one row per project |
| 4 | Read Last Status | Reads the `History` tab |
| 5 | Calculate Status | Applies the rules and compares with the last report |
| 6 | Any Projects? | Skips the AI when there is nothing to report |
| 7 | Write Summaries with Gemini | Writes a summary and one question per project |
| 8 | Check AI Text | Removes a summary or question that contains a number not in the data |
| 9 | Build Report | Puts the worst project first and builds the Telegram text and the email |
| 10 | Format for Telegram | Splits long reports to stay under Telegram's limit |
| 11 | Telegram Report | Sends the short version |
| 12 | Email Report | Sends the version with the AI summary |
| 13 | Rows for History | Makes one row per project |
| 14 | Save Status History | Adds the rows, or updates them on a same-day rerun |
| 15 | Collect Results | Waits for Telegram, email and the sheet |
| 16 | Check Delivery | Turns the run red and names the problem if a step failed |

## The Projects tab

| Column | Example |
| --- | --- |
| Planned End, Forecast End, Last Updated | `2027-02-24` |
| Budget, Spent | `5000000` |
| Planned % Complete, Actual % Complete | `45`, not `0.45` |
| Critical Issues | `3` |
| Project, Owner, Notes | Text. Notes are sent to the AI |

A missing or unreadable value shows No data and names the column.

## What happens when something fails

| Failure | What still happens | Run |
| --- | --- | --- |
| Gemini fails | The report goes out with colours and reasons, without AI text | Red |
| AI writes a number not in the data | That summary or question is removed | Green |
| Telegram fails | Email is sent and history is saved | Red |
| Gmail fails | Telegram is sent and history is saved | Red |
| Projects tab cannot be read | The other steps are still tried | Red |

These cases were tested with stand-in services, not with the live accounts.

## Troubleshooting

| Message | Fix |
| --- | --- |
| `chat not found` | Open your bot in Telegram and press **Start**, then check the chat ID |
| `Invalid email address` | Keep the Config field name `emailTo`. Change only its value |
| `Unable to sign without access token` | Open the Google Sheets credential and sign in again |
| `this project name is used in 2 rows` | Give each project its own name |
| Every project says "First report" | The `History` tab has no rows from an earlier day |

## Security and privacy

- The workflow file holds no keys, chat ID, email or sheet link.
- Project names, status, reasons, facts and notes go to Gemini. Owner names are sent only if you write them in the notes.
