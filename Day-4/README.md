# Agentic AI – Day 4: Tool-Calling Agent with Google Sheets

**Notebook:** `agenticAI_DAY4.ipynb`
**Case study:** Sweet Crumbs Home Bakery order agent

## What this notebook does
Builds a real **agent** that decides when to call tools. It can check prices, check opening hours, and save confirmed orders into a Google Sheet.

## Concepts covered
- Defining tools with the `@tool` decorator (clear docstrings act as instructions for the model)
- **Pydantic** schema (`Order`) with `Literal`, `Field` and validation (`ge=1`) before saving data
- Creating an agent with `create_agent(model, tools, system_prompt)`
- Agent memory by passing the full message list back each turn
- Reading the agent's reasoning trace (human message, tool call, tool result, final answer) with `pretty_print()`
- Writing to **Google Sheets** with `gspread` and Colab authentication

## Tools
| Tool | Purpose |
|------|---------|
| `get_price(item, qty)` | Returns the total price from the menu |
| `is_open(day)` | Returns the opening hours for a weekday |
| `log_order(name, item, qty, date, eggless)` | Validates the order and appends a row to the Orders sheet |

## Requirements
- Google Colab with a Google account (used to create the sheet)
- Free [Groq API key](https://console.groq.com) saved as Colab Secret `GROQ_API_KEY`
- Packages: `langchain`, `langchain-groq`, `gspread` (installed in the first cell)

## How to run in Google Colab
1. Upload the notebook and add `GROQ_API_KEY` in Secrets (Notebook access on).
2. Run the first cell. A Google sign-in popup appears; allow access so the notebook can create a spreadsheet.
3. The cell creates a sheet named **Sweet Crumbs Orders** and prints its link.
4. Run the tools cell, then the agent cell, then the trace cell.

## Example conversation
```
You:  Are you open on Sunday? How much are 2 chocolate cakes?
Bot:  Yes, open Sunday 10 am to 6 pm. Two chocolate cakes cost Rs 1,300...

You:  I'm Ravi. Please book 2 eggless chocolate cakes for 24 Dec.
Bot:  All set! 2 eggless chocolate cakes for Ravi on 24 Dec. Total Rs 1,300.
```
After the second message, open your Google Sheet and confirm a new row was added.

## Notes
- `gc.create("Sweet Crumbs Orders")` creates a **new** sheet every time the first cell runs. On later runs, replace it with `gc.open("Sweet Crumbs Orders")` and remove the header `append_row` line.
- The saved notebook output contains a link to the sheet. Clear outputs (Edit -> Clear all outputs) before publishing the notebook publicly.
- This notebook uses `openai/gpt-oss-20b`. If you see rate-limit errors, wait a minute and retry.
