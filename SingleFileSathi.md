# Files Knowledge Bot (SingleFileSathi) — Complete Technical Analysis

---

## 1. What is Files Knowledge Bot?

Files Knowledge Bot (component: `SingleFileSathi.jsx`) is a **single-file, ephemeral RAG chatbot**. The user uploads one file, asks questions about it, and the system answers using only that file's content. When the session ends or the user clicks "Clear", all data is deleted.

It is fundamentally different from InformationSage:

| Feature | Files Knowledge Bot (SingleFileSathi) | InformationSage |
|---|---|---|
| Documents | 1 file per session | Multiple persistent documents |
| Storage | Temporary (deleted on clear) | Permanent |
| Sessions | Ephemeral (sessionStorage) | Persistent (Table + Blob) |
| History | In-memory + sessionStorage | Table Storage + Blob Storage |
| Indexing | Full RAG pipeline (OCR + embed + index) | Same |

---

## 2. End-to-End Flow

```
User opens Files Knowledge Bot
        │
        ▼
[1] State restored from sessionStorage["sfs_state_{email}"]
    (survives tab switches — sessionId, fileReady, fileName, messages, history)
        │
        ▼
[2] User selects/drops a file
    pickFile(f) → validateFileType(f)
        │
        ▼
[3] uploadDocument(file, "", "", onProgress, { temp:"true", session_id })
    POST /upload  (multipart/form-data)
    → Full upload pipeline runs (OCR + embedding + AI Search indexing)
    → Blob stored at: temp/{sessionId}/{uuid}_{filename}
    → Table entity created with temp=true
    → Returns: { id, filename, blob_url }
    → tempDocId saved to sessionStorage
        │
        ▼
[4] fileReady = true → input box enabled
        │
        ▼
[5] User types question → sendPrompt()
    queryDocuments(text, fileName, history)
    POST /query  { q, filename: fileName, history, uploaded_by, intent }
        │
        ▼
[6] Backend: run_rag_pipeline(query, filename_filter=fileName, ...)
    → Full RAG pipeline (HyDE + vector search + compression + generation)
        │
        ▼
[7] Response → normalizeResponse() → BotMessage renders result
    → history updated → saved to sessionStorage
```

---

## 3. Frontend — SingleFileSathi.jsx

### State Management

All state is persisted in `sessionStorage["sfs_state_{userEmail}"]` so it survives tab switches:

| State | Type | Persisted | Description |
|---|---|---|---|
| `sessionId` | string | ✓ | UUID — identifies the temp upload session |
| `messages` | array | ✓ | Full chat message list |
| `history` | array | ✓ | `[{role, content}]` pairs for LLM context |
| `fileReady` | bool | ✓ | True after successful upload |
| `fileName` | string | ✓ | Filename used as search filter |
| `tempDocId` | string | ✓ | Document ID returned by upload |
| `input` | string | ✗ | Current text in input box |
| `editingIndex` | int | ✗ | Index of message being edited |
| `thinking` | bool | ✗ | Shows "Thinking…" spinner |
| `uploading` | bool | ✗ | Shows upload progress bar |

### Key Functions

**`pickFile(f)`** — triggered when user selects a file:
```
1. validateFileType(f) → check extension
2. setUploading(true), setUploadProgress(0)
3. uploadDocument(f, "", "", onProgress, { temp:"true", session_id })
4. On success → setTempDocId(result.id), setFileReady(true)
5. On failure → show error message in chat
```

**`sendPrompt()`** — triggered on Send or Enter:
```
1. Get text from input, check fileReady
2. If editingIndex !== null → slice messages to editingIndex (drop everything after)
3. Add user message to messages array
4. Build updatedHistory = [...history, {role:"user", content:text}]
5. queryDocuments(text, fileName, updatedHistory)
   → POST /query { q, filename:fileName, history, uploaded_by }
6. normalizeResponse(raw) → unwrap nested JSON if present
7. Add bot message with rawData
8. Update history with assistant response
9. Save everything to sessionStorage
```

**`handleEditClick(idx, text)`** — edit a previous message:
```
1. setEditingIndex(idx)
2. setInput(text) → pre-populate input with original message
3. On Send → messages.slice(0, idx) → drops original + all subsequent messages
4. Re-queries with edited text → fresh answer replaces everything after edit point
```

**`normalizeResponse(data)`** — unwraps nested JSON:
```javascript
// Backend sometimes returns: { answer: '{"type":"chart","labels":[...]}' }
// normalizeResponse extracts the inner JSON object
if (typeof data.answer === "string") {
  const inner = JSON.parse(data.answer.slice(data.answer.indexOf("{")))
  if (inner.type !== "text" || inner.rows || inner.labels) return inner
}
```

---

## 4. How RAG Works in Files Knowledge Bot

The query goes through the **exact same RAG pipeline** as InformationSage, but with one key difference: `filename_filter = fileName` is passed, which restricts all vector searches to only chunks from the uploaded file.

### The RAG Pipeline for SingleFileSathi

```
POST /query { q:"What is the revenue?", filename:"report.pdf", history:[...] }
        │
        ▼
run_rag_pipeline(
  query           = "What is the revenue?",
  filename_filter = "report.pdf",      ← ONLY this file's chunks
  uploaded_by     = "user@email.com",
  top_k           = 7,
  use_hyde        = True,
  use_compression = True,
  doc_ids         = None,
  history         = [last 20 turns]
)
```

### Step 1 — HyDE + Multi-Query Retrieval

```python
generate_query_variants("What is the revenue?")
# GPT call → temperature=0.3, max_tokens=150
# Returns:
[
  "What is the revenue?",                           # original
  "How much money did the company earn?",            # variant
  "The total revenue for the period was $X million"  # HyDE hypothetical answer
]

# For each variant:
generate_embedding(variant)  # text-embedding-3-small → [1536 floats]
vector_search(
  embedding       = [1536 floats],
  query_text      = variant,
  top             = 7,
  filename_filter = "report.pdf",   # ← restricts to this file only
  uploaded_by     = "user@email.com"
)
```

**Azure AI Search OData filter applied:**
```
uploaded_by eq 'user@email.com' AND filename eq 'report.pdf'
```

This means even if the user has 100 other documents, only chunks from `report.pdf` are searched.

### Step 2 — Hybrid Search Algorithm

```
For each query variant:
  VectorizedQuery:
    vector              = [1536 floats]          ← HNSW approximate nearest neighbor
    k_nearest_neighbors = 42  (top * 6)          ← over-fetch before reranking
    fields              = "embedding"

  Combined with:
    search_text = query_text                     ← BM25 keyword search
    query_type  = "semantic"                     ← semantic reranking (if Basic tier)

  Returns chunks with @search.score
  MIN_SCORE = 0.01 → discard below threshold

Merge 3 × 7 = up to 21 results → deduplicate by chunk_id → keep highest score
→ Final: top 7 unique chunks
```

**Three algorithms working together:**
1. **BM25** (Best Match 25) — keyword frequency-based text search
2. **HNSW** (Hierarchical Navigable Small World) — approximate nearest neighbor vector search
3. **Semantic reranking** — Azure AI Search reorders results by semantic relevance

### Step 3 — Structured Data Check

```python
# Check if the uploaded file is CSV/Excel
sd = TableService.get_structured_data("report.pdf", session_id=session_id)

# Relevance scoring:
score += 3  if query word matches a column name
score += 5  if query word matches filename
score += 1  if aggregation keywords present

# If score > 0 → route to query engine (pandas)
# If score = 0 → route to prose RAG
```

### Step 4 — Intent Classification

```python
classify_intent("What is the revenue?", has_structured_data=False)
# → "prose"  (no structured data in PDF)

classify_intent("Show total sales by region", has_structured_data=True)
# → "structured"  (CSV/Excel with matching columns)
```

### Step 5A — Structured Path (CSV/Excel)

```python
# generate_plan() — LLM produces JSON execution plan
plan = generate_plan("Show total sales by region", ["Region", "Sales", "Date"])
# → { operation:"groupby", group_by:["Region"],
#     aggregations:[{type:"sum", column:"Sales"}],
#     chart:{type:"bar", x_col:"Region", y_cols:["Sales"]} }

# execute_plan() — pandas executes the plan
df.groupby("Region")["Sales"].sum()
# → { type:"chart", labels:["North","South"], values:[5000,3000] }
```

### Step 5B — Prose Path (PDF/Word/TXT)

```python
# Contextual compression (skipped if query ≤ 8 words or ≤ 3 chunks)
compress_chunks(query, chunks)
# LLM extracts only relevant sentences per chunk
# temperature=0, max_tokens=1500

# Grounded generation
grounded_generate(query, compressed_chunks, format="text", history=history[-6:])
# System prompt: "Answer ONLY using provided context. No hallucination."
# temperature=0, max_tokens=2500
# → { type:"text", answer:"The revenue was $5M in Q3..." }
```

---

## 5. How Answers Are Generated

### System Prompt (strict grounding)

```
You are a helpful, precise AI assistant for document question-answering.

CORE RULES:
1. Answer ONLY using the provided document context. Do not use external knowledge.
2. If the context does not contain the answer, say:
   "No relevant information found in this document."
3. Be specific and factual. Include exact figures, names, and dates from the context.
4. Do not fabricate data, names, or statistics not present in the context.

RESPONSE QUALITY:
- Be comprehensive but concise
- Use numbered lists for multi-part answers
- Use bullet points for enumerations
- Bold key terms or figures using **term** syntax
```

### Context Construction

```
[Source 1: report.pdf | relevance: 0.87]
Document summary: This report covers Q3 2024 financial results...

Relevant excerpt:
The total revenue for Q3 2024 was $5.2 million, representing a 12% increase...

---

[Source 2: report.pdf | relevance: 0.71]
Operating expenses were $3.1 million, with marketing accounting for 40%...
```

### LLM Call Parameters

| Parameter | Value | Effect |
|---|---|---|
| `model` | `gpt-4.1-mini` | Fast, cost-effective GPT model |
| `temperature` | `0.0` | Fully deterministic — same question = same answer |
| `max_tokens` | `2500` | ~1,800 words maximum answer length |
| History | last 6 turns (800 chars each) | Multi-turn context awareness |

---

## 6. Multiple Response Types

The backend returns one of three response types. The frontend (`BotMessage.jsx`) renders each differently:

### Type 1 — Text Response

```json
{ "type": "text", "answer": "The revenue was **$5.2M** in Q3 2024..." }
```

**Rendered by:** `StreamedText` → `TypewriterText` (word-by-word animation) → `MarkdownText` (react-markdown)

Features:
- Typewriter animation on first render (word-by-word)
- Full markdown rendering after animation completes
- Bold, lists, headers all supported
- `finishedMessages` Set tracks which messages have completed animation (survives tab switches)

### Type 2 — Table Response

```json
{
  "type": "table",
  "columns": ["Region", "Sales", "Growth"],
  "rows": [{"Region":"North","Sales":5000,"Growth":"12%"}],
  "answer": "Sales breakdown by region"
}
```

**Rendered by:** `ResultTable` component — scrollable HTML table with styled headers

**Smart conversion:** If user asked for a chart but backend returned a table, `BotMessage.jsx` calls `tableToChart()` to convert it client-side:
```javascript
// tableToChart() — finds label column + numeric column → builds chart data
const labelCol  = columns.find(c => isNaN(Number(firstRow[c])))
const valueCol  = valueCols[0]
const labels    = rows.map(r => String(r[labelCol]))
const values    = rows.map(r => Number(r[valueCol]))
```

### Type 3 — Chart Response

```json
{
  "type": "chart",
  "chart_type": "bar",
  "labels": ["North", "South", "East"],
  "values": [5000, 3000, 4200],
  "answer": "Revenue by region"
}
```

**Rendered by:** `ChartRenderer` → `react-chartjs-2` (Bar / Line / Pie)

**Smart text-to-chart parsing:** If backend returns text with numeric patterns, `BotMessage.jsx` tries `parseChartFromText()`:
```javascript
// Detects patterns like:
// "North: 5000"  or  "North (5000)"
const inlinePattern = /^(.+?)[\s]*[:\-–]\s*(\d+(?:\.\d+)?)\s*(%|items?)?$/i
// If ≥2 label:value pairs found → renders as chart
```

---

## 7. Accuracy & Scoring

### Relevance Scores

Every retrieved chunk has a `@search.score` from Azure AI Search. This is a **hybrid score** combining:

- **BM25 score** — keyword match frequency (TF-IDF based)
- **Vector cosine similarity** — semantic closeness between query embedding and chunk embedding
- **Semantic reranker score** — Azure's cross-encoder reranking model (Basic tier+)

`MIN_SCORE = 0.01` — chunks below this threshold are discarded entirely.

The score is shown in the context sent to the LLM:
```
[Source 1: report.pdf | relevance: 0.87]   ← high relevance
[Source 2: report.pdf | relevance: 0.23]   ← lower relevance
```

### What Determines Accuracy

| Factor | Impact |
|---|---|
| **HyDE** | Hypothetical answer embedding retrieves semantically closer chunks than raw question |
| **3 query variants** | Different phrasings catch chunks that one phrasing would miss |
| **Contextual compression** | Removes irrelevant sentences → LLM sees only the most relevant content |
| **temperature=0** | Deterministic — no random variation in answers |
| **Strict system prompt** | Forces grounding — LLM cannot hallucinate beyond the context |
| **Chunk overlap (100 tokens)** | Prevents answers being cut off at chunk boundaries |
| **Chunk size (1200 tokens)** | Large enough to contain complete thoughts/paragraphs |

### When the Bot Says "No Information Found"

The system returns `"No relevant information found in this document."` when:
1. `vector_search()` returns 0 chunks (nothing above `MIN_SCORE = 0.01`)
2. All chunks are retrieved but none contain relevant content after compression
3. The LLM determines the context doesn't answer the question (strict system prompt)

### Caching

```python
# 30-minute in-memory cache keyed by MD5 of:
# query + filename_filter + uploaded_by + session_id
# Cache hit → return immediately, no API calls
_CACHE_TTL_SECS = 1800
_MAX_CACHE_SIZE = 300
```

---

## 8. Edit Message Feature

This is a unique feature of SingleFileSathi — users can edit any previous question:

```
Messages: [welcome] [user: "What is revenue?"] [bot: "Revenue is $5M"] [user: "What is profit?"] [bot: "Profit is $2M"]

User clicks edit on "What is revenue?"
→ editingIndex = 1
→ input = "What is revenue?"

User changes to "What is the total revenue for Q3?"
→ sendPrompt()
→ messages.slice(0, 1) → drops everything from index 1 onwards
→ New messages: [welcome] [user: "What is the total revenue for Q3?"]
→ Re-queries → new bot response appended
→ Final: [welcome] [user: "What is the total revenue for Q3?"] [bot: "Q3 revenue was $5.2M"]
```

The history array is also rebuilt from scratch — the old question and answer are removed from the LLM context.

---

## 9. Libraries Used

### Frontend (do-frontend)

| Library | Purpose |
|---|---|
| `react` 18 | Component framework |
| `react-chartjs-2` | Chart rendering (Bar/Line/Pie) |
| `chart.js` | Chart.js core |
| `react-markdown` | Markdown rendering in answers |
| `sessionStorage` (browser API) | State persistence across tab switches |
| `crypto.randomUUID()` (browser API) | Session ID generation |

### Backend (backend_project)

| Library | Version | Purpose |
|---|---|---|
| `openai` | 1.51.0 | AzureOpenAI — GPT + embeddings |
| `azure-search-documents` | 11.6.0 | HNSW vector + BM25 + semantic search |
| `azure-data-tables` | 12.5.0 | Structured data fetch, temp entity management |
| `azure-storage-blob` | 12.23.1 | Temp blob storage |
| `azure-ai-formrecognizer` | 3.3.3 | OCR for PDF/image files |
| `pandas` | 2.2.3 | DataFrame for CSV/Excel query engine |
| `numpy` | 2.2.6 | Numeric type handling |
| `python-docx` | 1.1.2 | Word document extraction |
| `PyPDF2` | 3.0.1 | PDF text extraction fallback |
| `pdfplumber` | 0.11.4 | PDF text extraction fallback 2 |
| `Pillow` | 10.4.0 | Image metadata |
| `azure-functions` | 1.19.0 | HTTP runtime |

---

## 10. Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FILES KNOWLEDGE BOT — COMPLETE FLOW                      │
└─────────────────────────────────────────────────────────────────────────────┘

  BROWSER (SingleFileSathi.jsx)
  ┌──────────────────────────────────────────────────────────────┐
  │  State: sessionStorage["sfs_state_{email}"]                  │
  │    sessionId, messages, history, fileReady, fileName         │
  │                                                              │
  │  [1] User selects file                                       │
  │      pickFile(f) → validateFileType(f)                       │
  │      uploadDocument(f, "", "", onProgress,                   │
  │        { temp:"true", session_id })                          │
  │      → POST /upload (full pipeline)                          │
  │      → tempDocId saved, fileReady=true                       │
  │                                                              │
  │  [2] User types question → sendPrompt()                      │
  │      queryDocuments(text, fileName, history)                 │
  │      → POST /query { q, filename:fileName, history,          │
  │                       uploaded_by, intent }                  │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  AZURE FUNCTION APP (function_app.py → query())
  ┌──────────────────────────────────────────────────────────────┐
  │  run_rag_pipeline(                                           │
  │    query           = "user question",                        │
  │    filename_filter = "report.pdf",   ← single file filter   │
  │    uploaded_by     = "user@email",                           │
  │    top_k           = 7,                                      │
  │    use_hyde        = True,                                   │
  │    use_compression = True,                                   │
  │    history         = last 6 turns                            │
  │  )                                                           │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  RAG PIPELINE (rag_pipeline.py)
  ┌──────────────────────────────────────────────────────────────┐
  │  ① Cache check (MD5, 30min TTL)                              │
  │                                                              │
  │  ② generate_query_variants(q)  [GPT, temp=0.3, 150 tok]     │
  │     → [original, variant, hyde_passage]                      │
  │                                                              │
  │  ③ For each variant:                                         │
  │     generate_embedding()  [text-embedding-3-small, 1536d]    │
  │     vector_search(embedding, text, top=7,                    │
  │       filter: "uploaded_by eq X AND filename eq report.pdf") │
  │       → BM25 + HNSW + semantic rerank                        │
  │     Merge → deduplicate → top 7 chunks                       │
  │                                                              │
  │  ④ get_structured_data("report.pdf")                         │
  │     → None (PDF) or {columns, rows} (CSV/Excel)              │
  │                                                              │
  │  ⑤ classify_intent(q, has_sd)                                │
  │     → "prose" | "structured" | "hybrid"                      │
  │                                                              │
  │  ┌─ STRUCTURED (CSV/Excel) ──────────────────────────────┐   │
  │  │  structured_to_df() → pandas DataFrame                │   │
  │  │  generate_plan(q, columns)  [GPT, temp=0, 400 tok]    │   │
  │  │  execute_plan(df, plan)  → groupby/filter/agg/pivot    │   │
  │  │  → { type:"chart|table", rows, chart_config }          │   │
  │  └───────────────────────────────────────────────────────┘   │
  │                                                              │
  │  ┌─ PROSE (PDF/Word/TXT) ────────────────────────────────┐   │
  │  │  compress_chunks(q, chunks)  [GPT, temp=0, 1500 tok]  │   │
  │  │  grounded_generate(q, chunks, format, history)         │   │
  │  │    system: strict grounding, no hallucination          │   │
  │  │    history: last 6 turns (800 chars each)              │   │
  │  │    GPT: temp=0, max_tokens=2500                        │   │
  │  │    → { type:"text|table|chart", answer }               │   │
  │  └───────────────────────────────────────────────────────┘   │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  BROWSER — Response Rendering (BotMessage.jsx)
  ┌──────────────────────────────────────────────────────────────┐
  │  normalizeResponse() → unwrap nested JSON                    │
  │  tryParseJSON() → extract structured data from answer string │
  │                                                              │
  │  type="text"  → StreamedText → TypewriterText → MarkdownText │
  │  type="table" → ResultTable (or tableToChart if chart query) │
  │  type="chart" → ChartRenderer (react-chartjs-2)              │
  │  type="error" → error message + suggestions                  │
  │                                                              │
  │  parseChartFromText() — fallback: extract chart from text    │
  │    if answer contains "Label: 123" patterns → render chart   │
  └──────────────────────────────────────────────────────────────┘
```
