# Agentic AI – Day 6: Workflows and LangGraph Chatbot with Tools

**Notebook:** `agenticAI_DAY6.ipynb`

## What this notebook does
Builds a **LangGraph** chatbot as a graph of nodes. The LLM (Groq) decides whether to answer directly or call a **Wikipedia tool**, then uses the tool result to write its final answer.

## Graph design
```
START -> chatbot --(tool needed?)--> tools -> chatbot -> END
                  \--(no tool)------------------------> END
```

## Concepts covered
- LangGraph **State** (`TypedDict` with `add_messages` reducer)
- **Nodes**: `chatbot` (LLM call) and `tools` (`ToolNode`)
- **Conditional edges** with `tools_condition`, and the loop from `tools` back to `chatbot`
- Binding tools to a model with `llm.bind_tools(...)`
- Wikipedia lookup with `WikipediaQueryRun`
- Visualising the graph with `draw_mermaid_png()`
- Streaming events with `graph.stream(..., stream_mode="values")`

## Notebook flow
1. Install `langgraph`, `langsmith`, `langchain`, `langchain_groq`, `langchain_community`, `wikipedia`
2. Create the Wikipedia tool and test it ("who is virat kohli")
3. Define the graph state
4. Load the Groq key from Colab Secrets and bind the tool to `openai/gpt-oss-120b`
5. Build and compile the graph
6. Display the graph diagram
7. Chat without a tool ("Hi there! My name is Likhitha")
8. Chat with a tool ("what is RLHF?"), where Wikipedia is called

## Requirements
- Google Colab
- Free [Groq API key](https://console.groq.com) saved as Colab Secret `GROQ_API_KEY`

## How to run in Google Colab
1. Upload the notebook to Colab.
2. Add `GROQ_API_KEY` in the Secrets panel and enable Notebook access.
3. Run all cells in order.

## Expected output
- Greeting: a direct reply with no tool call.
- "what is RLHF?": the message trace shows Human message, AI tool call (Wikipedia), Tool message, then the final AI answer.

## Notes
- This graph has no checkpointer, so every `stream` call starts a fresh conversation and the bot will not remember your name between calls.
- A pip dependency warning about `requests` may appear after installation; it is harmless for this notebook.
- `langchain-community` shows a deprecation warning, but the Wikipedia tool still works.
