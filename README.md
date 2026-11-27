<h1 align="center">n8n Workflow Automation: Purchase Summary and Daily Email Report</h1>

<p align="center"><b>Reads order data from Google Sheets, builds a purchase summary with a small JavaScript step or an AI model, and emails it to your manager through Gmail.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Workflow-EA4B71?style=flat-square&logo=n8n&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-Code_Nodes-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/Google_Sheets-Source-34A853?style=flat-square&logo=googlesheets&logoColor=white">
  <img src="https://img.shields.io/badge/Gmail-Delivery-D14836?style=flat-square&logo=gmail&logoColor=white">
  <img src="https://img.shields.io/badge/Google_Gemini-AI_Summary-8E75B2?style=flat-square&logo=googlegemini&logoColor=white">
  <img src="https://img.shields.io/badge/Status-Complete-success?style=flat-square">
</p>

<p align="center">
  <img src="cover.png" alt="n8n workflow: Google Sheets Trigger, Code, Basic LLM Chain with Gemini, Markdown and Gmail" width="100%">
</p>

## Overview

An n8n workflow that reads order data from Google Sheets, turns it into a purchase summary with a small JavaScript step (or an AI model), and sends it to a manager through Gmail. It does the same job as the Python automation with far less code: n8n reduces the dependency on coding, and when a step does need code you can write it in JavaScript or let the built-in AI write it from a prompt. Built to let a user:

- Get total purchase amount by order status without writing a script from scratch
- Send **one** formatted email instead of one email per row
- Optionally let an AI model write the summary from a prompt

```
Workflow 1 (JavaScript):  Google Sheets Trigger ─► Code ─► Code ─► Gmail
Workflow 2 (AI summary):  Google Sheets Trigger ─► Code ─► Basic LLM Chain (Gemini) ─► Markdown ─► Gmail
```

*Need the raw file cleaned first? See the companion project, `README_Python_Automation.md`. Its `cleaned_orders.csv` is the ideal input for this workflow.*

## Table of Contents

1. [Key Features](#key-features)
2. [The Two Workflows](#the-two-workflows)
3. [Tech Stack](#tech-stack)
4. [Installation & Setup](#installation--setup)
5. [Usage](#usage)
6. [Example Output](#example-output)
7. [Troubleshooting](#troubleshooting)
8. [Notes](#notes)
9. [Repository Structure](#repository-structure)
10. [Roadmap](#roadmap)

## Key Features

| File / feature | Description | Output |
|---|---|---|
| `n8n_amount_by_status.js` | Total purchase amount and order count per order status | One item per status |
| `n8n_email_summary.js` | Merges the status rows into one ready-to-send text | One item with `email_summary` |
| `n8n_single_table.js` | Merges the status rows into one formatted table with a Total row | One item with `html`, `markdown`, `text`, `rows` |
| `n8n_purchase_vs_orders.js` | Total purchase amount against total orders, overall and per customer | A summary item plus one item per customer |
| AI summary | Basic LLM Chain with a Google Gemini model writes a 4–5 line report with insights and recommended steps | Text, converted to HTML |

Each step shows its output as a table, so you can see what happens at every stage.

## The Two Workflows

Both workflows start from the same Google Sheets Trigger (event **Row added**), which loaded 987 order rows as items.

**Workflow 1 — JavaScript summary**

<p align="center">
  <img src="workflow_javascript.png" alt="Workflow 1: Google Sheets Trigger, two Code nodes, Gmail" width="100%">
</p>

| Node | Role |
|---|---|
| Google Sheets Trigger | Event `rowAdded`: loads the order rows |
| Code in JavaScript | `n8n_amount_by_status.js`: total purchase amount per status |
| Code in JavaScript1 | `n8n_email_summary.js` or `n8n_single_table.js`: merges the rows into one message |
| Send a message | Gmail: sends the email |

**Workflow 2 — AI-written summary**

<p align="center">
  <img src="cover.png" alt="Workflow 2: Google Sheets Trigger, Code, Basic LLM Chain with Gemini, Markdown, Gmail" width="100%">
</p>

| Node | Role |
|---|---|
| Google Sheets Trigger | Event `rowAdded`: 987 items |
| Code in JavaScript | Packs all 987 rows into **1 item** so the AI sees the whole table |
| Basic LLM Chain | Sends the data and your prompt to the model |
| Google Gemini Chat Model | The AI model connected to the chain |
| Markdown | Mode **Markdown to HTML**: formats the AI text for email |
| Send a message | Gmail: sends the formatted summary |

## Tech Stack

```
n8n
├── Google Sheets Trigger → Fires on "Row added"; one item per order row
├── Code (JavaScript)     → Totals by status, merging rows, formatting the email
├── Basic LLM Chain       → Optional AI-written summary
├── Google Gemini Chat Model → The AI model behind the chain (OpenRouter also works)
├── Markdown              → Converts AI text to HTML (or HTML to markdown)
└── Gmail                 → Sends the message
```

**Requirements:** an [n8n](https://n8n.io) account (free trial) · a Google Sheet with the order data · a Gmail account

*Use the cleaned file from the Python automation as the sheet data (import `cleaned_orders.csv` into a sheet). The Code nodes expect `order_id`, `status`, `customer_name`, `quantity`, `unit_price`, `discount` and `net_amount`. If `net_amount` is missing they calculate it from quantity, price and discount.*

## Installation & Setup

1. Sign in at [n8n.io](https://n8n.io), click **Start automating**, then **+ → New workflow**.
2. **First node, Google Sheets Trigger:** choose the event **Row added**, then your document and sheet, and click **Fetch test event** to load the rows. Each row becomes one item.
3. **Second node, Code in JavaScript:** click **+**, search *Code*, set Mode to **Run Once for All Items**, paste `n8n_amount_by_status.js` and click **Execute step**. The output shows each status with its total purchase amount.
4. **Third node, Gmail → Send a message:** click **+**, sign in, fill in **To**, **Subject** and **Message**, then **Execute step**.

If you drag fields straight from the status table into Gmail, it sends one email per row (4 statuses means 4 emails). To send one email, add a Code node between the second and third nodes that merges the rows.

## Usage

**Send one email**

Place one of these Code nodes (Mode: Run Once for All Items) between the status node and Gmail:

| Code node | Gmail setting |
|---|---|
| `n8n_email_summary.js` | Email Type **Text**, Message `{{ $json.email_summary }}` |
| `n8n_single_table.js` | Email Type **HTML**, Message `{{ $json.html }}` |

**Settings at the top of each file**

- `CURRENCY` and `LOCALE` set the symbol and number style (`en-US` or `en-IN`).
- `ORDER` sets the order of status lines in `n8n_email_summary.js`.
- `EXCLUDE_FROM_TOTAL = ['cancelled', 'returned']` makes Total Sales count real sales only.
- `EXCLUDE_STATUSES = []` in `n8n_purchase_vs_orders.js` counts every order (cancelled and returned are excluded by default).

**Optional: AI-written summary**

Instead of fixed code, an AI model reads the data and writes the summary. You don't need an external AI tool; you write a prompt.

1. Add **Basic LLM Chain**. Under **Model**, add **Google Gemini Chat Model** and create a credential with an API key from Google AI Studio. (**OpenRouter Chat Model** works the same way: one API key from [openrouter.ai](https://openrouter.ai) lets you choose between many models, including Anthropic's Claude.)
2. Pack all rows into **one** item first, otherwise every value becomes a separate placeholder. Add a Code node before the chain:

```javascript
// Run Once for All Items: all rows -> one JSON string
return [{ json: { data: JSON.stringify($input.all().map(i => i.json)) } }];
```

3. Set **Source for Prompt** to **Define below**. In **Prompt (User Message)**, drag the `data` field in, then write the instruction after it, for example:
   > This is in JSON format. Convert it to a table and inspect it, clean it if needed, then analyse it. Write a summary report of 4–5 lines and mention insights and recommended steps as bullet points. Only text in the output.
4. Keep the instruction in the message part. If you spread it over several fields, the values are treated as separate placeholders. Click **Execute step**.
5. Add a **Markdown** node: **Markdown to HTML** for AI text going into an HTML email, or **HTML to Markdown** if you start from HTML. Drag the `text` field from the left and execute.
6. Add **Gmail → Send a message**, fill in **To** and **Subject**, drag the result into **Message** and execute.

**Final workflow**

```
Workflow 1:  Google Sheets Trigger ─► Code (totals by status) ─► Code (format email) ─► Gmail
Workflow 2:  Google Sheets Trigger ─► Code (pack rows into 1 item) ─► Basic LLM Chain + Gemini ─► Markdown to HTML ─► Gmail
```

**Run it**

- On demand: open the workflow and click **Execute workflow** whenever you need the report.
- Automatically: with the **Row added** trigger, activate the workflow and it runs when new rows appear in the sheet.
- At a fixed time (for example 9:00 each morning): swap the trigger for a **Schedule Trigger** followed by a Google Sheets **Get row(s)** node, then activate the workflow.

*Test with **To** set to your own address before using your manager's.*

## Example Output

Results from the included sample orders (987 orders). `n8n_email_summary.js` sends:

```
Order Purchase Summary:
------------------------
• Delivered: $67,281.25
• Shipped: $78,391.00
• Pending: $74,297.25
• Returned: $55,320.50
• Cancelled: $78,279.00
------------------------
Total Sales: $353,569.00
```

- **Shipped orders are the largest status at $78,391.00 (22.2%)**, with Cancelled close behind at $78,279.00 (22.1%).
- **Cancelled and returned orders account for $133,599.50, or 37.8% of the total** — the share that is excluded when Total Sales counts real sales only (the total then becomes $219,969.50).
- **`n8n_single_table.js` adds an Orders column and a % of Amount column** (Pending: 219 orders, 21.0% of the amount), with a bold Total row of 987 orders, as in the image below.
<p align="center">
  <img src="example_table.png" alt="Purchase amount by order status — formatted table" width="60%">
</p>

- **`n8n_purchase_vs_orders.js` gives one summary item** (605 orders, 219,969.50 total, 363.59 average per order), then one item per customer with their orders, amount and share of the totals.

## Troubleshooting

| Problem | Fix |
|---|---|
| Gmail sends several emails, one per row | Add a Code node that merges the rows (see Usage) |
| Code node shows `No output data` | Run the previous node first, then click **Execute step** |
| Totals are all 0 | Column names don't match. Check `status` and `net_amount` (or `quantity` and `unit_price`) |
| `$0.00` or `NaN` | The sheet still has raw values such as `$1,200`. Use the cleaned file from the Python automation |
| The AI treats each value as a separate item | Pack all rows into one item first and write the prompt in the message part |
| HTML shows as raw tags | Set Gmail **Email Type** to **HTML** |
| Gmail sign-in expired | Open the Gmail node and reconnect the credential |
| The workflow does not start | The Google Sheets Trigger checks the sheet for new rows: activate the workflow, then add a row |
| Gemini or OpenRouter errors | Check the API key in the credential and that the model name is valid |

## Notes

- Never paste API keys or passwords into prompts or Code nodes. Store them in n8n credentials.
- The JavaScript nodes calculate from the data in the sheet, so the quality of the report depends on how clean that data is.

## Repository Structure

```
n8n-workflow
├── n8n_amount_by_status.js      ← Total purchase amount per order status
├── n8n_email_summary.js         ← One text field for the email body
├── n8n_single_table.js          ← One formatted table (HTML / markdown / text)
├── n8n_purchase_vs_orders.js    ← Purchase amount vs total orders, per customer
├── cover.png                    ← Workflow 2 screenshot (AI summary)
├── workflow_javascript.png      ← Workflow 1 screenshot (JavaScript summary)
├── example_table.png            ← Formatted table preview
└── README.md
```

## Roadmap

- [ ] Export the workflow as JSON and add it to the repository
- [ ] Add a Schedule Trigger so the email goes out at a fixed time every morning
- [ ] Add alerts when a KPI crosses a threshold

---

## About Me

**Anmol Agarwal**
Business Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anmol-agarwal123/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Anmolagarwal19)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:agarwalanmol799@gmail.com)

*If this project was useful, a star on the repo is appreciated — feel free to reach out for feedback, questions, or opportunities.*
