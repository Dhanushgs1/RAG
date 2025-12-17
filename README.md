# RAG Question Answering System

This project is a simple **Retrieval-Augmented Generation (RAG)** application.  
It answers questions using **only the content from a text file**.

---

## Technologies Used
- Python  
- LangChain  
- FAISS  
- Hugging Face Transformers  
- Sentence Transformers  

---

## How It Works
1. Load a text file  
2. Split the text into small chunks  
3. Convert chunks into embeddings  
4. Store embeddings in FAISS  
5. Retrieve relevant text for a question  
6. Generate answer using an LLM  

---

## Models
- Embeddings: `all-MiniLM-L6-v2`  
- LLM: `Qwen/Qwen2.5-1.5B-Instruct`

---

## Example
```python
response = rag_chain("What is Karthik's Show?")
print(response)
