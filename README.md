# 📄 Invoice Automation with n8n

Typing invoice details into a sheet by hand is boring and mistakes happen easily.
This workflow does it for you. It reads invoice emails from Gmail, saves the details in Google Sheets and sends updates on Telegram.

## ✨ Features

- 📬 Checks Gmail for invoice and payment emails
- 📎 Reads invoices sent as a PDF or written inside the email
- 🤖 Uses AI (GPT-4o mini) to pick out the details
- 📊 Adds a new row, or updates the row with the same invoice ID
- 📲 Sends a Telegram alert for each invoice
- 🌙 Sends a daily summary at a certain time
## 🔁 How it works

**When an invoice email arrives**

```mermaid
flowchart LR
  A[Gmail Trigger] --> B[Filter] --> C[Get Message] --> D{PDF attached?}
  D -- Yes --> E[Extract from PDF] --> F[AI Agent]
  D -- No --> F
  F --> G[Google Sheets] --> H[Telegram Alert]
```

**Every night**

```mermaid
flowchart LR
  A[Schedule Trigger] --> B[Get Rows] --> C[Today's Invoices] --> D[Summarize] --> E[Telegram Summary]
```

## 🧰 Requirements

- n8n
- Gmail and Google Sheets accounts
- OpenAI API key
- Telegram bot token and chat ID

## 📋 Sheet columns

Add these headers in the first row:

`invoice id`, `invoice date`, `client name`, `client email`, `phone`, `address`, `total amount`, `payment status`, `total paid`

## 🚀 Setup

1. Import the workflow JSON file into n8n.
2. Connect your Gmail, Google Sheets, OpenAI and Telegram accounts.
3. Select your sheet in both Google Sheets nodes.
4. Add your chat ID in both Telegram nodes.
5. Set the workflow timezone (I use Asia/Dhaka).
6. Test with one PDF invoice and one text invoice, then publish.

## 💡 Good to know

- Scanned or image invoices are not supported.
- The PDF should be the first attachment.
- A non-invoice email with "payment" in the subject may create a wrong row.
- AI can make mistakes, so check important amounts.

## 🙋 About

Built by **Tusher Kumar Biswas** while learning n8n automation.
If you find it useful, give it a ⭐

## 🖼️ Workflow

![Invoice automation workflow](workflow.png)



## 🎬 Demo Video

[![Watch the demo](thumbnail.png)](https://youtu.be/c1Jwmyk0WZc)

▶️ [Watch on YouTube](https://youtu.be/c1Jwmyk0WZc)
