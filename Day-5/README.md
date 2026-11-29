# Agentic AI – Day 5: Memory and RAG (Ask Questions About a PDF)

**Notebook:** `agenticAI_DAY5.ipynb`
**Sample document:** `The_Little_Lantern.pdf`

## What this notebook does
Builds a **Retrieval-Augmented Generation (RAG)** system. It reads a PDF, splits it into chunks, converts the chunks into embeddings, stores them in a FAISS vector index, and answers questions using only the retrieved text, via the Groq LLM.

## RAG pipeline
```
PDF -> extract text (OCR fallback) -> chunk -> embed -> FAISS index
                                                          |
Question -> embed -> similarity search -> top-3 chunks -> LLM -> grounded answer
```

## Concepts covered
- **Embeddings** with `sentence-transformers` (`all-MiniLM-L6-v2` gives 384 dimensions; `all-mpnet-base-v2` gives 768)
- Text extraction with **PyMuPDF**, with **Tesseract OCR** fallback for scanned pages
- **Chunking** with overlap (500 characters, 100 overlap)
- **Vector search** with FAISS (`IndexFlatIP` on normalised vectors, which equals cosine similarity)
- Grounded prompting: "answer only from the context, otherwise say the answer is not available"

## Notebook flow
1. Install `pymupdf`, `sentence-transformers`, `faiss-cpu`, `groq`, `pytesseract`, `pillow` and Tesseract
2. Compare two embedding models and print their vector shapes
3. Upload the PDF and extract its text
4. Split the text into chunks
5. Embed the chunks and build the FAISS index
6. Enter the Groq API key (hidden input) and define `retrieve_context()` and `ask_pdf()` (model `openai/gpt-oss-20b`)
7. Interactive question loop (type `exit` to stop)

## Requirements
- Google Colab
- Free [Groq API key](https://console.groq.com) (typed in when prompted; nothing is stored)
- A PDF to query, such as `The_Little_Lantern.pdf` (included in this repo)

## How to run in Google Colab
1. Upload the notebook to Colab.
2. Run the cells in order.
3. When the upload cell runs, click **Choose files** and select `The_Little_Lantern.pdf`.
4. Paste your Groq key when prompted. The text stays hidden as you type.
5. Ask questions in the final cell.

## Try these questions
- Why did Arjun's grandmother light the lantern every evening?
- What happened on the stormy night?
- What did Arjun do after the traveler left?
- What is the traveler's name? (should answer that it is not available in the PDF)

## Notes
- The sample PDF is small (about 1,300 characters), so it produces only 4 chunks.
- Greetings like "hello" return "The answer is not available in the PDF" because the bot is restricted to the document.
- The runtime resets when Colab disconnects, so you must re-upload the PDF and re-enter the key.
