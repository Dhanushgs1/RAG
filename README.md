# RAG Question Answering, Basic Demo

A minimal, fully local Retrieval-Augmented Generation script: it indexes one
text file, retrieves the chunks relevant to a question, and asks a small
instruction-tuned model to answer from that context alone.

Written as a teaching demo. One file, no service, no API key.

## Stack

| Piece         | Choice                                                 |
| ------------- | ------------------------------------------------------ |
| Orchestration | LangChain community loaders, splitters and vectorstores |
| Embeddings    | `sentence-transformers/all-MiniLM-L6-v2`               |
| Vector store  | FAISS, in memory                                       |
| LLM           | `Qwen/Qwen2.5-1.5B-Instruct` via a local transformers pipeline |

Both models are pulled from Hugging Face on first run and executed locally, so
the first run is slow and every run after that is offline.

## Running it

The script was written for a notebook: its first line is a `!pip install`
magic, so run it in Colab or Jupyter rather than with `python`. To run it as a
plain script, delete that line and install the dependencies yourself:

```bash
pip install langchain langchain-community langchain-text-splitters faiss-cpu sentence-transformers transformers huggingface-hub
```

It loads `data/About_Ai.txt`, while the source document ships as `About AI.txt`
in the repository root. Put a copy where the loader expects it:

```bash
mkdir -p data && cp "About AI.txt" data/About_Ai.txt
```

```bash
python RAG_BasicDemo.py
```

## How it works

1. `TextLoader` reads the document.
2. `RecursiveCharacterTextSplitter` cuts it into 300-character chunks with a
   50-character overlap.
3. Each chunk is embedded with MiniLM and stored in FAISS.
4. `rag_chain(question)` retrieves the nearest chunks, joins them into a
   context block, and formats a prompt with one explicit rule: use only the
   context, and answer "I don't know" when it is not there.
5. Qwen generates at `temperature=0.2` with a 256-token cap, and the prompt is
   stripped back off the raw completion before the answer is returned.

## Layout

```
RAG_BasicDemo.py     The whole pipeline
About AI.txt         Source document, a short primer on AI
```
