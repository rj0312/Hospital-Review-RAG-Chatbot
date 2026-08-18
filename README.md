# Hospital Review RAG Chatbot

A Retrieval-Augmented Generation chatbot that answers questions about patient experience at a hospital, grounded entirely in real patient reviews — no hallucinated claims outside the retrieved context.

## Overview

| | |
|---|---|
| **LLM** | Google Gemini (`gemini-flash-latest` / `gemini-2.5-flash`) |
| **Embeddings** | `gemini-embedding-001` |
| **Vector store** | Chroma |
| **Stack** | `langchain`, `langchain-google-genai`, `langchain-chroma`, `langchain-community` |
| **Data** | Hospital patient reviews (CSV) |

## How it works

1. **Load** — patient reviews loaded from CSV via `CSVLoader`.
2. **Embed & index** — reviews embedded with Gemini embeddings and stored in a persistent Chroma vector DB.
3. **Retrieve** — top-k relevant reviews fetched for a given question.
4. **Generate** — Gemini chat model answers strictly from retrieved review context via a LangChain prompt chain (`RunnablePassthrough` → prompt → LLM → `StrOutputParser`).
5. **Guardrail** — prompt explicitly instructs the model not to fabricate information outside the provided reviews.

## Repository Structure

```
.
├── rag_notebook.ipynb   # End-to-end RAG pipeline (Colab-ready)
├── requirements.txt
└── README.md
```

## Usage

1. Open `rag_notebook.ipynb` in Google Colab.
2. Add your `GOOGLE_API_KEY` to Colab's Secrets (`userdata`) — needed for both the chat model and embeddings.
3. Provide your hospital reviews CSV when prompted.
4. Run cells top to bottom to build the Chroma index and start querying.

## Requirements

See [`requirements.txt`](./requirements.txt). Core libraries:

```
langchain
langchain-core
langchain-community
langchain-google-genai
langchain-chroma
pandas
numpy
```

## License

MIT
