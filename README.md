# PolicyQA

A personal project to learn **Retrieval-Augmented Generation (RAG)** — a Q&A system that answers questions about insurance policy documents by retrieving the actual relevant text first, then generating an answer grounded in that text, instead of relying on an AI model's memory alone.

## Why this exists

A general-purpose AI model doesn't know anything about *your* specific documents — it can only answer from what it was trained on, and it has no way to know what's actually written in a particular insurance policy PDF. PolicyQA fixes this with RAG: your documents are chunked, embedded, and stored in a vector database; when a question comes in, the most relevant chunks are retrieved and handed to the AI model alongside the question, so the answer is grounded in the real document text — not a guess.

## How it works — the full pipeline

```
Insurance Policy PDFs
   │
   ▼
[1] Chunking — split documents into small, overlapping text pieces
   │
   ▼
[2] Embedding — convert each chunk into a numeric vector (via Gemini's embedding model)
   │
   ▼
[3] Storage — store those vectors in ChromaDB for fast semantic search
   │
   ▼
        User asks a question
                │
                ▼
[4] Retrieval — embed the question, find the most similar stored chunks
   │
   ▼
[5] Generation — LangChain builds a prompt combining the question + retrieved
    chunks, sends it to Gemini, and returns a grounded answer
   │
   ▼
[6] (LangGraph) — a small multi-step graph decides, e.g., whether a query needs
    retrieval at all, or is a simple follow-up, before generating a response
```

## Features

**Implemented:**
- ✅ Express server skeleton (ES Modules)
- ✅ Gemini API connectivity confirmed (`src/scripts/testGemini.js`)

**Planned:**
- 🔜 PDF loading and chunking of sample insurance policy documents
- 🔜 Embedding generation and storage in ChromaDB
- 🔜 LangChain retrieve-and-generate pipeline
- 🔜 LangGraph multi-step query flow (e.g. routing between "needs retrieval" vs. direct answer)
- 🔜 Prompt engineering to keep answers grounded in retrieved context (and avoid hallucination)
- 🔜 React interface to submit queries and view answers
- 🔜 Dockerized backend + ChromaDB for a consistent local dev setup

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js (ES Modules) |
| Framework | Express |
| AI model | Gemini API (`@google/generative-ai`) |
| RAG orchestration | LangChain.js |
| Multi-step flow | LangGraph.js |
| Vector database | ChromaDB |
| Frontend | React *(planned)* |
| Containerization | Docker *(planned)* |

## Project structure

```
PolicyQA/
├── src/
│   ├── config/
│   │   └── gemini.js            # Gemini client setup
│   ├── data/
│   │   └── policies/            # sample insurance policy PDFs
│   ├── ingestion/
│   │   ├── loadDocuments.js     # loads + splits PDFs into chunks
│   │   └── embedAndStore.js     # generates embeddings, stores in ChromaDB
│   ├── chains/
│   │   └── ragChain.js          # LangChain retrieve-and-generate pipeline
│   ├── graph/
│   │   └── queryGraph.js        # LangGraph multi-step query flow
│   ├── controllers/
│   │   └── query.controller.js  # handles incoming questions
│   ├── routes/
│   │   └── query.routes.js
│   ├── scripts/
│   │   └── testGemini.js        # standalone Gemini connectivity test
│   └── server.js                # app entry point
├── client/                       # React frontend (planned)
├── Dockerfile                    # planned
├── docker-compose.yml             # app + ChromaDB service (planned)
├── .env
└── package.json
```

## Getting started

### Prerequisites
- Node.js v18+
- A free Gemini API key ([aistudio.google.com/apikey](https://aistudio.google.com/apikey))

### Installation

```bash
git clone https://github.com/yourusername/PolicyQA.git
cd PolicyQA
npm install
```

### Environment variables

Create a `.env` file in the project root:
```
PORT=6000
GEMINI_API_KEY=your_gemini_api_key
```

### Run the server

```bash
npm run dev
```
Server starts on `http://localhost:6000`.

### Test Gemini connectivity

```bash
npm run test:gemini
```
Should print a short AI-generated response, confirming your API key works.

## API reference

### `GET /health`
Health check. No auth required.

*(More endpoints — like `POST /ask` for submitting a question — will be added as the RAG pipeline is built out.)*

## License

ISC
