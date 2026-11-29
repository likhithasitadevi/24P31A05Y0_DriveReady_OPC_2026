# Agentic AI – Day 3: Prompt Templates, Chains, Memory and Testing

**Notebook:** `agenticAI_DAY_3.ipynb`
**Case study:** Sweet Crumbs Home Bakery assistant

## What this notebook does
Moves from raw API calls to **LangChain**. It builds a reusable prompt-to-model-to-parser chain with chat history, then adds a small automated test runner that checks answers against expected keywords from a CSV file.

## Concepts covered
- `ChatPromptTemplate` and `MessagesPlaceholder` for conversation history
- **LCEL chains**: `prompt | llm | StrOutputParser()`
- Manual conversation memory with a `history` list of `("human", ...)` / `("ai", ...)` tuples
- **Prompt testing**: a pass/fail evaluation loop driven by `test.csv`

## Notebook flow
1. Install `langchain` and `langchain-groq`
2. Load the Groq key from Colab Secrets and create `ChatGroq` (`openai/gpt-oss-120b`, temperature 0.3)
3. Build the prompt template with the bakery system prompt (menu prices, 24-hour notice, never promise delivery, under 50 words)
4. Build the chain and an `ask()` helper that stores history. Test with "Hi, I'm Ravi..." then "What's my name?"
5. Define `run_tests()` which reads `/content/test.csv`, runs each question through the chain and checks whether `must_include` appears in the answer
6. Run the tests and print the pass rate

## Required file: `test.csv`
The test runner expects a CSV at `/content/test.csv` with two columns:

```csv
question,must_include
How much is a plum cake?,500
Do you make eggless cakes?,eggless
Can I get a cake today evening?,24 hours
Do you deliver to Kakinada?,check with the owner
What is the price of 6 cupcakes?,480
```

Create it in Colab by uploading the file with the Files panel, or with a cell like:

```python
import csv
rows = [
    ("question", "must_include"),
    ("How much is a plum cake?", "500"),
    ("Do you make eggless cakes?", "eggless"),
]
with open("/content/test.csv", "w", newline="") as f:
    csv.writer(f).writerows(rows)
```

## How to run in Google Colab
1. Upload the notebook and add `GROQ_API_KEY` in Secrets (Notebook access on).
2. Create or upload `test.csv` as shown above.
3. Run all cells.

## Expected output
- The bot greets Ravi and then correctly recalls the name.
- The test runner prints `PASS` or `FAIL` for each question and a final score such as `3/5 passed (60%)`.

## Notes
- The checker uses a simple substring match, so a correct answer worded differently (for example "egg-less" vs "eggless") can show as a FAIL. Adjust `must_include` or improve the system prompt, then re-run to see the score change. This is the idea behind prompt iteration.
- Results can vary slightly between runs.
