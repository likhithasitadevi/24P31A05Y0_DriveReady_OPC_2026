# Drive Ready – AI Agents | One Person Company (OPC) 2026

**Roll Number:** 24P31A05Y0  
**Name:** Likhitha  
**Program:** Drive Ready – AI Agents | One Person Company (OPC) Initiative  
**Branch / Year:** Computer Science Engineering, III Year

---

## About This Repository

This repository contains my daily practical tasks for the **Drive Ready – AI Agents** training program. The program prepares students to build and manage a **One Person Company (OPC)** using AI agents. Each day's folder holds the task notebook and a `README.md` that explains the task and how it was implemented.

Throughout the program I am working on a single case study, **Sweet Crumbs Home Bakery**. I start with a simple chatbot and extend it, step by step, into an agent that uses tools, remembers conversations, answers from documents, and follows workflows.

---

## Tech Stack

| Area | Tools |
|------|-------|
| Language | Python |
| LLM provider | Groq (`openai/gpt-oss-120b`, `openai/gpt-oss-20b`) |
| Frameworks | LangChain, LangGraph |
| Retrieval (RAG) | Sentence-Transformers, FAISS, PyMuPDF, Tesseract OCR |
| Data and tools | Pydantic, Google Sheets (gspread), Wikipedia API |
| Environment | Google Colab |

---

## Repository Structure

```
24P31A05Y0_DriveReady_OPC_2026/
├── Day-1/    First LLM call with LangChain + Groq
├── Day-2/    Python foundations and the OpenAI SDK on Groq
├── Day-3/    Prompt templates, chains, memory and testing
├── Day-4/    Tool-calling agent with Google Sheets
├── Day-5/    Memory and RAG (question answering over a PDF)
├── Day-6/    LangGraph chatbot with tools
└── README.md
```

---

## Daily Progress

| Day | Task | Key Concepts | Folder |
|-----|------|--------------|--------|
| 1 | First LLM call with LangChain + Groq | System prompts, `ChatGroq`, API keys with Colab Secrets, prompt-injection check | [Day-1](Day-1/) |
| 2 | Python foundations and the OpenAI SDK on Groq | Dictionaries, JSON, functions, decorators, error handling, chat history | [Day-2](Day-2/) |
| 3 | Prompt templates, chains, memory and testing | `ChatPromptTemplate`, LCEL chains, conversation memory, CSV-based prompt tests | [Day-3](Day-3/) |
| 4 | Tool-calling agent with Google Sheets | `@tool`, Pydantic validation, `create_agent`, writing orders to Google Sheets | [Day-4](Day-4/) |
| 5 | Memory and RAG | Embeddings, chunking, FAISS vector search, grounded answers from a PDF | [Day-5](Day-5/) |
| 6 | LangGraph chatbot with tools | State, nodes, conditional edges, tool loop, Wikipedia tool | [Day-6](Day-6/) |

Further days will be added to this table as the program continues.

---

## Skills Developed

- Writing structured system prompts with role, facts, rules and output format
- Calling LLMs through the OpenAI SDK and LangChain
- Building chains and keeping conversation memory
- Designing tools and validating their inputs with Pydantic
- Building agents that decide when to use tools
- Implementing a full RAG pipeline (extract, chunk, embed, index, retrieve, answer)
- Modelling agent workflows as graphs with LangGraph
- Testing prompts with simple automated checks

---

## How to Run the Notebooks

1. Open [Google Colab](https://colab.research.google.com) and choose **File → Upload notebook**.
2. Upload the notebook from the day's folder.
3. Create a free API key at [console.groq.com](https://console.groq.com).
4. In Colab, open the **Secrets** panel (key icon), add a secret named `GROQ_API_KEY`, and turn on **Notebook access**.
5. Run the cells from top to bottom.

Some days need extra setup, which is described in that day's `README.md`:

- **Day 3:** needs a `test.csv` file with `question` and `must_include` columns.
- **Day 4:** asks you to sign in to Google so the notebook can create a spreadsheet.
- **Day 5:** asks you to upload a PDF (`The_Little_Lantern.pdf` is included in the folder).

> API keys are never stored in this repository. Notebooks read them from Colab Secrets or ask for them at run time.

---

## Contact

**GitHub:** [likhithasitadevi](https://github.com/likhithasitadevi)

---

*Learn. Build. Implement. Grow.*
