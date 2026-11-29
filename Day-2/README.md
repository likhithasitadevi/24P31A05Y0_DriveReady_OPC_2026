# Agentic AI – Day 2: Python Foundations for Agents + the OpenAI SDK on Groq

**Notebook:** `agenticAI_DAY_2.ipynb`
**Case study:** Sweet Crumbs Home Bakery assistant

## What this notebook does
Builds the Python skills needed for agent work (dictionaries, JSON, functions, decorators, error handling) and ends with a working multi-turn terminal chatbot that remembers recent conversation.

## Concepts covered
- Using the **OpenAI Python SDK with Groq** by changing `base_url` to `https://api.groq.com/openai/v1`
- `system` vs `user` roles in `messages`
- `temperature` for focused answers and reading `response.usage` (token counts)
- Dictionaries (`MENU`, `order`), `.get()` for safe lookups
- `json.dumps` / `json.loads`
- Functions with type hints and docstrings (`get_price`)
- **Decorators** (`@log_call`) with `functools.wraps`
- Error handling for `RateLimitError` and `APIConnectionError`
- **Short-term memory** by keeping a `history` list and sending only the last `MAX_TURNS` messages

## Notebook flow
1. Install `openai` and create a client pointed at Groq
2. Send a first request ("tell me a joke")
3. Write a structured system prompt (ROLE, FACTS, RULES, FORMAT) and inspect token usage
4. Practise dict, JSON and function basics using the bakery menu
5. Combine everything into a chat loop. Type `bye`, `exit` or `quit` to stop.

## Requirements
- Google Colab
- Free [Groq API key](https://console.groq.com) saved as a Colab Secret named `GROQ_API_KEY`
- Packages: `openai` (installed in the first cell)

## How to run in Google Colab
1. Upload the notebook to Colab.
2. Add `GROQ_API_KEY` in the Secrets panel and enable Notebook access.
3. Run the cells in order. In the last chat cell, type messages in the input box that appears below the cell.

## Try these in the chat loop
- `Hi, I'm Ravi. I want 2 plum cakes.`
- `What's my name?` (tests memory)
- `Do you deliver to my area?` (should answer "I'll check with the owner.")

## Notes
- The `get_price` function and `@log_call` decorator are defined in the notebook for practice; the chat loop itself calls the model only. Tool calling is added in Day 4.
- The final `history` cell is empty in the saved notebook; run it after chatting to inspect the stored messages.
