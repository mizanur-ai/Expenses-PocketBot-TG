<p align="center"><img src="banner.png" alt="PocketBot: Telegram Expense Tracker" width="100%"></p>

# PocketBot: Telegram Expense Tracker

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)

Send your expenses to a Telegram bot as a normal message. PocketBot saves them in Google Sheets and replies with the total.

[বাংলায় পড়ুন](#bangla)

## Who it is for

Anyone who gives up on expense apps after a week. There is no new app to open: you write a message, and your own Google Sheet keeps the record.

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

---

<h2 id="bangla">বাংলায়</h2>

**কী কাজের জন্য:** খরচের হিসাব রাখার অ্যাপ অনেকে কয়েকদিন পরেই ছেড়ে দেন। PocketBot-এ নতুন কোনো অ্যাপ লাগে না। Telegram-এ মেসেজ লিখলেই খরচ নিজের Google Sheet-এ জমা হয়।

**কীভাবে কাজ করে:**

1. বটকে লেখো, যেমন `Lunch 120` বা `Rice 50 tk 1kg, tea 10`।
2. বট মেসেজ থেকে জিনিসের নাম, টাকা আর পরিমাণ আলাদা করে।
3. প্রতিটা খরচ Google Sheet-এ আলাদা সারিতে জমা হয়।
4. বট মোট হিসাব বাংলায় জানিয়ে দেয়।

**জেনে রাখো:** মোট হিসাবে sheet-এর সব খরচ ধরা হয়, শুধু আজকের নয়। একদম শেষের খরচটা কখনো পরের মেসেজে গিয়ে যোগ হতে পারে।

**চালাতে লাগবে:** n8n, একটা Telegram bot আর Google Sheets। ধাপগুলো উপরের [Setup](#setup) অংশে আছে।

---

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh · [mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)

If this project helps you, a ⭐ helps others find it. কাজে লাগলে একটা ⭐ দিতে পারো।
