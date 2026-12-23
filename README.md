# PocketBot: Telegram Expense Tracker

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)

Send your expenses to a Telegram bot as a normal message. PocketBot saves them in Google Sheets and replies with the total.

## Example

| You send | Saved as |
|---|---|
| `Lunch 120` | Lunch, 120 |
| `Rice 50 tk 1kg, tea 10` | Rice, 50, 1kg and tea, 10 |

One message can hold several expenses, separated by commas or new lines. `tk` and `৳` are both understood.

## How it works

```mermaid
flowchart LR
  A[Telegram message] --> B[Read items, amounts, quantities]
  B --> C[(Append to Google Sheets)]
  B --> D[Read the sheet]
  D --> E[Add up the total]
  E --> F[Telegram summary in Bangla]
```

## Setup

1. In n8n, open **Workflows → Import from File** and choose [`workflow.json`](workflow.json).
2. Create a bot with [@BotFather](https://t.me/BotFather) and add its token as a Telegram credential.
3. Connect Google Sheets and select a sheet with the columns `Date `, `Description `, `Amount` and `Quantity` (the first two end with a space in this workflow).
4. Activate the workflow and send your bot a message.

## Good to know

- The total covers every row in the sheet, not only today's.
- The row is saved and the sheet is read at the same time, so the newest expense can be missing from the total until the next message.
- Anyone who finds the bot can write to it. Add a chat ID check if you use it for real.

## Author

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh
[mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)
