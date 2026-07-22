# Personal RAG Agent

A retrieval-augmented Q&A chatbot that answers questions about me by retrieving facts directly from my resume, instead of relying on generic or hallucinated LLM knowledge. Built as a hands-on demonstration of the core RAG pattern — document ingestion, vector embedding, semantic retrieval, and grounded generation.

---

## The Problem

Ask a general-purpose LLM "What is Pranay's GPA?" and it either says it doesn't know, or worse, guesses. LLMs have no access to private, personal, or non-public documents unless that information is explicitly retrieved and given to them at query time.

## The Solution

This system ingests a source document (my resume), converts it into searchable vector embeddings, and stores it in a vector database. When a question comes in through a chat interface, the AI agent retrieves the most relevant chunks from that document and answers strictly based on what it finds — grounded, accurate, and traceable back to the source.

---

## Architecture

Two workflows, built in [n8n](https://n8n.io):

### Workflow 1 — Upload Documents (`RAG - Upload Documents`)

Watches a Google Drive folder and automatically ingests any new file dropped into it.

```
Google Drive Trigger (fileCreated)
   → Download file
   → Extract from File (PDF)
   → Pinecone Vector Store (Insert)
        ├─ Recursive Character Text Splitter
        ├─ Default Data Loader
        └─ Embeddings: Cohere
```

Unlike a manual-trigger ingestion pipeline, this one is event-driven — drop a new PDF into the watched Drive folder and it's automatically chunked, embedded, and indexed with no manual execution needed.

### Workflow 2 — Chat Agent (`RAG - Chat Agent`)

A conversational agent that answers questions using only retrieved, grounded information.

```
Chat Trigger (When chat message received)
   → AI Agent (Groq Chat Model)
        ├─ Memory: Simple Memory (multi-turn conversation context)
        └─ Tool: Pinecone Vector Store (Retrieve)
             └─ Embeddings: Cohere (same model as Workflow 1)
```

---

## A Real Bug I Hit — and Fixed

Early testing exposed a common RAG failure mode: **the agent had no system prompt**, so it retrieved relevant chunks correctly but didn't *filter* them to what was actually asked.

**Example:** Asking *"What certifications did he complete in the cloud field?"* returned the entire certifications list (Data Structures, Cybersecurity, Networking, etc.) instead of just the one relevant answer (AWS Academy Cloud Foundations) — because the retrieved chunk contained all five certifications together, and nothing told the agent to filter down.

**Fix:** added an explicit system prompt (see [`docs/system-prompt.md`](docs/system-prompt.md)) instructing the agent to extract only what was asked, avoid dumping full retrieved chunks, and say "I don't know" rather than guess when information isn't found. Confirmed working — see the before/after retrieval behavior in [`screenshots/chat-example-certifications-question.png`](screenshots/chat-example-certifications-question.png), where the same question now returns only the cloud-specific certification.

This is a good example of a retrieval system working correctly (the right data was found) while the reasoning/generation step still needed explicit grounding instructions — retrieval accuracy and answer accuracy are separate failure points in RAG systems.

---

## Tech Stack

| Component | Tool |
|---|---|
| Orchestration | [n8n](https://n8n.io) (Cloud) |
| Vector database | [Pinecone](https://pinecone.io) (dense index, AWS us-east-1) |
| LLM (agent reasoning) | Groq |
| Embeddings | Cohere |
| Memory | n8n Simple Memory (multi-turn session context) |
| Source document | Resume (PDF), watched via Google Drive |
| Chat interface | n8n built-in chat trigger |

---

## System Prompt

Full prompt in [`docs/system-prompt.md`](docs/system-prompt.md). Key behavior it enforces:
- Always retrieve before answering
- Answer only what was asked — extract, don't dump
- Say "I don't know" instead of guessing when information isn't in the retrieved content
- Speak about the subject in third person, keep answers concise

---

## Demo

**Workflow 1 — Document ingestion, triggered by a new file in Google Drive:**

![Workflow 1](screenshots/workflow-1-upload-documents.png)

**Source document, watched Drive folder:**

![Google Drive Source](screenshots/google-drive-source-document.png)

**Pinecone index after ingestion — chunks stored and searchable:**

![Pinecone Index](screenshots/pinecone-index-browser.png)

**Workflow 2 — Chat agent architecture:**

![Workflow 2](screenshots/workflow-2-chat-agent.png)

**Live query — grounded, accurate retrieval:**

![GPA Question](screenshots/chat-example-gpa-question.png)

**Live query — filtered, relevant-only answer (post system-prompt fix):**

![Certifications Question](screenshots/chat-example-certifications-question.png)

---

## What I'd Improve Next

- **Source citations** — currently answers don't indicate which part of the document they came from; adding chunk-level citations would make answers auditable
- **Confidence handling** — no explicit fallback when retrieval similarity is low; the agent should flag low-confidence matches rather than answering as if certain
- **Multi-document support** — currently ingests one resume; extending to multiple documents would need namespace/metadata filtering in Pinecone to avoid cross-document contamination
- **Evaluation set** — no systematic test suite yet; a fixed set of question/expected-answer pairs would catch regressions like the one described above before they reach a live demo

---

## Repo Structure

```
personal-rag-agent/
├── README.md
├── workflows/
│   ├── workflow-1-upload-documents.json
│   └── workflow-2-chat-agent.json
├── screenshots/
│   ├── workflow-1-upload-documents.png
│   ├── google-drive-source-document.png
│   ├── pinecone-index-browser.png
│   ├── workflow-2-chat-agent.png
│   ├── chat-example-gpa-question.png
│   └── chat-example-certifications-question.png
└── docs/
    └── system-prompt.md
```

---

## Author

**Ravula Pranay** — [GitHub](https://github.com/RavulaPranay) · [LinkedIn](http://www.linkedin.com/in/pranay-ravula-03131a270)
