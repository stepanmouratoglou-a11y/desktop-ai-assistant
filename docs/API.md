# Local AI RAG Desktop — REST API Specification

The application embeds a lightweight **Javalin 6** HTTP server running locally on `http://localhost:8080`. It exposes the full local RAG pipeline, document ingestion engine, and Ollama runtime health checks to external scripts, browser frontends, or CLI tools.

* **Base URL:** `http://localhost:8080`
* **Content-Type:** `application/json` (except multipart uploads and SSE streams)
* **Timestamps:** ISO-8601 UTC strings (e.g., `2026-11-26T14:30:00Z`)

---

## Endpoints Overview

| Method | Path | Description | Request Body | Success Status |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Check API server and Ollama daemon health | *None* | `200 OK` |
| `GET` | `/api/models` | List locally installed Ollama models | *None* | `200 OK` |
| `POST` | `/api/chat` | Synchronous RAG or direct LLM chat query | `ChatRequest` | `200 OK` |
| `POST` | `/api/chat/stream` | Streaming RAG/LLM response via SSE | `ChatRequest` | `200 OK` *(text/event-stream)* |
| `POST` | `/api/ingest` | Ingest a document via JSON file path or multipart upload | `IngestRequest` or `multipart/form-data` | `201 Created` |
| `GET` | `/api/documents` | List all indexed documents in the vector store | *None* | `200 OK` |
| `DELETE` | `/api/documents/{name}` | Remove an indexed document and its vectors | *None* | `204 No Content` |

---

## 1. System & Runtime Endpoints

### `GET /api/health`
Verifies whether the embedded Javalin server is running and whether the local Ollama daemon (`http://localhost:11434`) is reachable.

#### Response (`200 OK`) — `HealthResponse`
```json
{
  "status": "UP",
  "ollamaConnected": true
}
```
* `status` (`string`): `"UP"` (API and Ollama ready), `"DEGRADED"` (API alive, Ollama unreachable), or `"DOWN"`.
* `ollamaConnected` (`boolean`): `true` if Ollama responded to `/api/tags`.

---

### `GET /api/models`
Queries the local Ollama daemon and returns all pulled models available for inference.

#### Response (`200 OK`) — `ModelsResponse`
```json
{
  "models": [
    "llama3.2",
    "nomic-embed-text"
  ]
}
```
* `models` (`string[]`): Array of installed model identifiers. Returns `[]` if none are installed or Ollama is offline.

---

## 2. Chat & RAG Endpoints

### `POST /api/chat`
Executes a synchronous query against the RAG pipeline (or directly against Ollama when `useRag` is `false`).

#### Request Body — `ChatRequest`
```json
{
  "message": "How does cosine similarity rank retrieved document chunks?",
  "model": "llama3.2",
  "useRag": true,
  "history": [
    {
      "role": "user",
      "content": "What embedding model are we using?"
    },
    {
      "role": "assistant",
      "content": "We are using nomic-embed-text via Ollama."
    }
  ]
}
```
| Field | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `message` | `string` | **Yes** | — | Non-blank user prompt. |
| `model` | `string` | No | `"llama3.2"` | Installed Ollama chat model name. |
| `useRag` | `boolean` | No | `true` | Enables vector retrieval grounding. |
| `history` | `HistoryItem[]` | No | `[]` | Prior conversation turns (`role`: `"USER"`, `"ASSISTANT"`, or `"SYSTEM"`). |

#### Response (`200 OK`) — `ChatResponse`
```json
{
  "answer": "Cosine similarity measures the angle between your query vector and each stored chunk vector, returning scores from 0.0 to 1.0...",
  "sources": [
    {
      "fileName": "rag_architecture.pdf",
      "relevanceScore": 0.87,
      "snippet": "Vector search ranks candidate segments using cosine similarity..."
    }
  ],
  "latencyMs": 1420
}
```

---

### `POST /api/chat/stream`
Streams generated tokens in real time over **Server-Sent Events (`text/event-stream`)** using the same `ChatRequest` payload as `POST /api/chat`.

#### Request Body — `ChatRequest`
```json
{
  "message": "Summarize the key points in architecture.pdf",
  "model": "llama3.2",
  "useRag": true
}
```

#### SSE Event Stream (`200 OK`)
The server emits named SSE events as generation progresses:

1. **`sources` event** *(emitted once before tokens begin when `useRag` is `true`)*:
   ```text
   event: sources
   data: [{"fileName":"architecture.pdf","relevanceScore":0.84,"snippet":"The 3-layer design separates..."}]
   ```
2. **`token` events** *(emitted continuously as Ollama streams text chunks)*:
   ```text
   event: token
   data: The
   
   event: token
   data:  architecture
   ```
3. **`done` event** *(signals stream completion)*:
   ```text
   event: done
   data: [DONE]
   ```

---

## 3. Document & Vector Store Endpoints

### `POST /api/ingest`
Parses, chunks, embeds (via `nomic-embed-text`), and persists a document (`.pdf`, `.txt`, `.md`) into the local vector store. Supports two input modes:

#### Option A: JSON File Path (`application/json`) — `IngestRequest`
```json
{
  "filePath": "/Users/dev/documents/lecture_notes.pdf"
}
```

#### Option B: Multipart File Upload (`multipart/form-data`)
* Form field name: `file` (binary file upload).

#### Response (`201 Created`) — `IngestResponse`
```json
{
  "fileName": "lecture_notes.pdf",
  "chunksIndexed": 14,
  "durationMs": 830
}
```

---

### `GET /api/documents`
Returns metadata for all documents currently stored in the local vector index.

#### Response (`200 OK`) — `DocumentsResponse`
```json
{
  "documents": [
    {
      "fileName": "lecture_notes.pdf",
      "chunkCount": 14,
      "indexedAt": "2026-11-26T14:30:00Z"
    }
  ],
  "totalCount": 1
}
```

---

### `DELETE /api/documents/{name}`
Removes all embedded vector chunks associated with `{name}` from the vector store and updates disk persistence.

#### Path Parameters
* `name` (`string`): URL-encoded file name (e.g., `lecture_notes.pdf`).

#### Response
* `204 No Content` on successful deletion.
* `404 Not Found` if no indexed document matches `{name}`.

---

## 4. Error Handling

All validation, missing-resource, and runtime errors return a standardized `ErrorResponse` JSON object with an appropriate HTTP status code (`400`, `404`, `500`, `503`).

### Error Schema — `ErrorResponse`
```json
{
  "error": "Message must not be null or blank",
  "status": 400,
  "timestamp": "2026-11-26T14:35:12Z"
}
```

| HTTP Status | Trigger Condition |
| :--- | :--- |
| `400 Bad Request` | Missing/blank `message` or `filePath`, invalid JSON syntax, or unsupported file extension. |
| `404 Not Found` | Target file path does not exist on disk or document name is not found in the vector store. |
| `500 Internal Server Error` | Unexpected parsing, embedding, or serialization failure. |
| `503 Service Unavailable` | Local Ollama daemon is offline or required model is not pulled. |

---

## 5. Quick `curl` Examples

```bash
# 1. Check server & Ollama health
curl -s http://localhost:8080/api/health

# 2. Ingest a local document by path
curl -s -X POST http://localhost:8080/api/ingest \
  -H "Content-Type: application/json" \
  -d '{"filePath": "./sample.pdf"}'

# 3. Ask a RAG-grounded question
curl -s -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What is the main topic of sample.pdf?", "useRag": true}'

# 4. Stream tokens via SSE
curl -N -X POST http://localhost:8080/api/chat/stream \
  -H "Content-Type: application/json" \
  -d '{"message": "Give me a 3-bullet summary.", "useRag": true}'
```