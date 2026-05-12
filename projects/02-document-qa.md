# Project 2 — Document Q&A Bot

> **Difficulty: ⭐⭐ Intermediate · Time: 4–8 hours · Code required: Yes (Python)**
> Previous: [← Personal Assistant](./01-personal-assistant.md) · Next: [Code Review Helper →](./03-code-reviewer.md)

---

## 🎯 What you'll build

A small program that lets you ask questions about your own PDFs and get answers grounded in those documents — with citations back to the source pages.

This is the canonical "RAG" (Retrieval-Augmented Generation) project. It's the foundation of every "chat with your docs" product you've seen.

```mermaid
flowchart LR
    PDF[📄 Your PDFs] --> Chunks[Split into chunks]
    Chunks --> Embed[Embed each chunk<br/>as a vector]
    Embed --> Store[(Vector store)]

    Question[❓ Your question] --> EmbedQ[Embed question]
    EmbedQ --> Search[Find similar chunks]
    Store --> Search
    Search --> Context[Top 5 chunks]
    Context --> LLM[LLM with chunks<br/>as context]
    Question --> LLM
    LLM --> Answer[💬 Grounded answer<br/>+ citations]

    style PDF fill:#dbeafe
    style Answer fill:#dcfce7
    style Store fill:#fef3c7
    style LLM fill:#ede9fe
```

---

## Why this project matters

If you can build this, you understand the pattern behind:
- "Chat with PDF" products
- Internal company knowledge bases
- Customer support bots over docs
- Legal research tools
- Most "AI for X" products that aren't just thin wrappers around a chatbot

It's also one of the most useful tools you can build for yourself.

---

## Prerequisites

- **Python basics.** If you can read and modify simple Python scripts, you're set.
- **An API key.** Free credits available at [console.anthropic.com](https://console.anthropic.com) or [platform.openai.com](https://platform.openai.com).
- **A few PDFs.** Your reading list, course notes, manuals, papers — anything you'd want to query.

---

## The architecture

```mermaid
flowchart TB
    subgraph Ingest["📥 Ingestion (one-time per doc)"]
        I1[Load PDF] --> I2[Extract text]
        I2 --> I3[Split into ~500-word chunks]
        I3 --> I4[Generate embedding per chunk]
        I4 --> I5[Store in vector DB]
    end

    subgraph Query["💬 Query (every question)"]
        Q1[User question] --> Q2[Embed question]
        Q2 --> Q3[Find top-5 similar chunks]
        Q3 --> Q4[Build prompt with chunks + question]
        Q4 --> Q5[LLM generates answer]
        Q5 --> Q6[Return answer + citations]
    end

    I5 -.feeds.-> Q3

    style Ingest fill:#dbeafe,stroke:#1e40af
    style Query fill:#dcfce7,stroke:#166534
```

---

## Step 1 — Set up your environment

```bash
mkdir doc-qa && cd doc-qa
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

pip install anthropic pypdf chromadb sentence-transformers
```

You'll also need an API key:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

---

## Step 2 — Ingest your PDFs

Create `ingest.py`:

```python
import os
from pypdf import PdfReader
import chromadb
from sentence_transformers import SentenceTransformer

# Setup
client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection("docs")
embedder = SentenceTransformer("all-MiniLM-L6-v2")

def chunk_text(text, chunk_size=500, overlap=50):
    """Split text into overlapping chunks of ~chunk_size words."""
    words = text.split()
    chunks = []
    i = 0
    while i < len(words):
        chunk = " ".join(words[i : i + chunk_size])
        chunks.append(chunk)
        i += chunk_size - overlap
    return chunks

def ingest_pdf(path):
    reader = PdfReader(path)
    filename = os.path.basename(path)
    all_chunks = []
    metadata = []
    for page_num, page in enumerate(reader.pages, start=1):
        text = page.extract_text() or ""
        if not text.strip():
            continue
        for chunk in chunk_text(text):
            all_chunks.append(chunk)
            metadata.append({"source": filename, "page": page_num})

    if not all_chunks:
        return 0

    embeddings = embedder.encode(all_chunks).tolist()
    ids = [f"{filename}-{i}" for i in range(len(all_chunks))]
    collection.add(
        ids=ids,
        embeddings=embeddings,
        documents=all_chunks,
        metadatas=metadata,
    )
    return len(all_chunks)

if __name__ == "__main__":
    import sys
    for pdf_path in sys.argv[1:]:
        n = ingest_pdf(pdf_path)
        print(f"Ingested {n} chunks from {pdf_path}")
```

Run it on your PDFs:

```bash
python ingest.py papers/paper1.pdf papers/paper2.pdf
```

---

## Step 3 — Build the query script

Create `ask.py`:

```python
import sys
import chromadb
from sentence_transformers import SentenceTransformer
from anthropic import Anthropic

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_collection("docs")
embedder = SentenceTransformer("all-MiniLM-L6-v2")
anth = Anthropic()

def ask(question, top_k=5):
    # 1. Embed the question
    q_embedding = embedder.encode([question])[0].tolist()

    # 2. Retrieve most similar chunks
    results = collection.query(query_embeddings=[q_embedding], n_results=top_k)

    chunks = results["documents"][0]
    metas = results["metadatas"][0]

    # 3. Build the prompt — note we use XML tags (Claude-friendly)
    context_block = "\n\n".join(
        f"<chunk source='{m['source']}' page='{m['page']}'>\n{c}\n</chunk>"
        for c, m in zip(chunks, metas)
    )

    prompt = f"""You are a careful research assistant. Answer the user's question
using ONLY the provided document excerpts. Cite the source and page for every claim
using the format [source.pdf p.X]. If the excerpts don't contain the answer, say so —
do not fabricate.

<excerpts>
{context_block}
</excerpts>

Question: {question}

Answer:"""

    response = anth.messages.create(
        model="claude-opus-4-7",
        max_tokens=1000,
        messages=[{"role": "user", "content": prompt}]
    )
    return response.content[0].text

if __name__ == "__main__":
    question = " ".join(sys.argv[1:])
    if not question:
        question = input("Question: ")
    print(ask(question))
```

Try it:

```bash
python ask.py "What did the authors conclude about transfer learning?"
```

---

## What you've actually built

You've implemented all the core pieces of a real RAG system:

1. **Document loading** (`pypdf`)
2. **Chunking** with overlap (so context isn't sliced mid-sentence)
3. **Embedding** with a small open model (`sentence-transformers`)
4. **Vector storage and similarity search** (`chromadb`)
5. **Prompt construction** with retrieved context
6. **Grounded generation** with citation instructions

That's the entire architecture of products that sell for thousands per seat.

---

## ✅ Success criteria

- [ ] You can ingest a PDF and query it
- [ ] Answers cite the source PDF and page number
- [ ] When the answer isn't in the documents, the bot says so instead of fabricating
- [ ] You've tested with at least 5 questions across 2+ documents

---

## 🚀 Stretch goals (in order of payoff)

### 1. Add a simple chat UI
Use [Streamlit](https://streamlit.io/) (`pip install streamlit`). 30 lines of code gets you a real chat interface in your browser.

### 2. Smarter chunking
Word-based chunking is crude. Try splitting on paragraph or section boundaries. For technical docs, preserve code blocks intact.

### 3. Hybrid search
Combine semantic search with keyword search (BM25). Often dramatically better for technical content with specific terminology.

### 4. Rerank the retrieved chunks
After retrieving top-20, use a small reranker model (e.g., `cohere rerank` or `cross-encoder/ms-marco`) to pick the best 5. Big quality jump for moderate cost.

### 5. Stream the response
The Anthropic SDK supports streaming. Show output as it generates — feels much more responsive.

### 6. Handle multi-modal PDFs
Many PDFs have important content in images and tables. Look into PDF extraction libraries like `unstructured` or visual document parsers like `LlamaParse`.

---

## Common pitfalls

❌ **"My bot makes things up."** → Tighten the prompt: "If the answer isn't in the excerpts, respond exactly 'I don't have that information.'"

❌ **"Wrong citations."** → Make sure your chunk metadata is correct, and that your prompt format forces the model to cite specifically.

❌ **"Slow ingestion."** → That's normal for the first run. Embedding takes time. Subsequent queries are fast.

❌ **"Some PDFs return empty text."** → They're probably scanned images. You'll need OCR — try the [`unstructured`](https://docs.unstructured.io/) library or convert to text first.

---

## What you'll have learned

By the end of this project you understand:
- How embeddings work in practice
- Why chunking strategy matters
- How retrieval failures cascade into answer failures
- The full anatomy of a RAG system
- The gap between "demo" and "actually reliable" RAG

This is one of the highest-payoff projects you can build right now. Real companies pay real money for this exact thing.

---

<table>
<tr>
<td align="left"><a href="./01-personal-assistant.md">← Project 1: Personal Assistant</a></td>
<td align="right"><a href="./03-code-reviewer.md">Next Project: Code Review Helper →</a></td>
</tr>
</table>
