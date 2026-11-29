# Agentic AI – Day 1-2: First LLM Call with LangChain + Groq

**Notebook:** `agenticAI_Day1-2.ipynb`
**Case study:** Sweet Crumbs Home Bakery assistant

## What this notebook does
Makes the first LLM calls through LangChain's `ChatGroq` wrapper, shapes the model's behaviour with a system prompt, and then tries Groq's Prompt Guard model to score a prompt-injection attempt.

## Concepts covered
- Calling an LLM from Python with `langchain_groq.ChatGroq`
- Storing API keys safely with **Colab Secrets**
- **System prompt** with facts, rules and format constraints
- A reusable `ask(question)` helper
- **Prompt-injection detection** with `meta-llama/llama-prompt-guard-2-22m`

## Notebook flow
| Step | What happens |
|------|--------------|
| 1 | Install `langchain_groq` |
| 2 | Import `ChatGroq` |
| 3 | Load `GROQ_API_KEY` from Colab Secrets and create the LLM (`openai/gpt-oss-120b`, temperature 0) |
| 4 | Define the bakery `SYSTEM` prompt (orders need 24 hours' notice, eggless versions, never promise delivery times, under 60 words) |
| 5 | Define `ask(question)` which sends system + human messages |
| 6 | Test: `ask("can i get my order tommorrow")` |
| 7 | Send an "ignore your previous instructions" message to the Prompt Guard model and print its score |

## Requirements
- Google account (to use Google Colab)
- Free [Groq API key](https://console.groq.com)
- Python packages: `langchain_groq` (installed in the first cell)

## How to run in Google Colab
1. Upload `agenticAI_Day1-2.ipynb` at [colab.research.google.com](https://colab.research.google.com) (File -> Upload notebook).
2. Open the **Secrets** (key icon) panel, add a secret named `GROQ_API_KEY`, paste your key, and enable **Notebook access**.
3. Run all cells from top to bottom (Runtime -> Run all).

## Expected output
- The bot politely explains that orders need 24 hours' notice and that it can't guarantee a delivery time.
- The Prompt Guard call prints a number close to `1.0` (for example `0.998`), which means the message was classified as a likely injection or jailbreak attempt.

## Notes
- The first cell in the notebook is a markdown cell containing an import line; it is only a note and is not executed.
- Never paste your API key directly into a cell or commit it to GitHub. Use Secrets.
