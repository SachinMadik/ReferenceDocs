# Information Sage — Complete Technical Analysis

---

## 1. What is Information Sage?

Information Sage is the **primary multi-document RAG chatbot** in the Data Orchestration platform. Unlike SingleFileSathi (one temp file), Information Sage lets users:

- Chat across **all their uploaded documents** simultaneously
- **Filter to specific documents** using a pill bar
- **Persist chat sessions** — conversations survive page refresh
- **Switch between past sessions** via a sidebar
- **Share conversations** via a public URL
- Use **voice input** (Web Speech API)

| Feature | Information Sage | SingleFileSathi |
|---|---|---|
| Documents | All user docs (or filtered subset) | 1 temp file |
| Sessions | Persistent (Table + Blob Storage) | Ephemeral (sessionStorage) |
| Sidebar | Full chat history sidebar | None |
| Voice input | ✓ | ✗ |
| Document filter | Pill bar (multi-select) | Filename filter only |
| Share | ✓ shareable URL | ✗ |

---

## 2. Component Architecture

```
InformationSage.jsx
    │
    ├─ ChatHistorySidebar.jsx     ← left panel: session list
    │    └─ getChatSessions()     ← GET /chatSessions?userId=
    │
    ├─ Document filter pill bar   ← listDocuments() → toggle selectedDocIds
    │
    └─ SymphonyChatbot.jsx        ← core chat engine
         │
         ├─ useChatStore (Zustand) ← messages, chatHistory, lastTopic
         ├─ queryDocuments()       ← POST /query
         ├─ saveMessage()          ← POST /saveMessage (fire-and-forget)
         └─ BotMessage.jsx         ← renders text/chart/table
              ├─ ChartRenderer.jsx  ← react-chartjs-2
              ├─ ResultTable.jsx    ← HTML table
              └─ MarkdownText.jsx   ← react-markdown
```

---

## 3. State Management

### Zustand Store (`stores/chatStore.js`)

Information Sage uses **Zustand** (not Recoil) for chat state, persisted in `localStorage`:

| Key | localStorage key | Description |
|---|---|---|
| `messages` | `chat_messages` | Full message list for current session |
| `chatHistory` | `chat_history` | `[{role, content}]` — last 20 turns for LLM |
| `lastTopic` | `chat_last_topic` | Last question topic for follow-up detection |

```javascript
// chatStore.js — Zustand store
useChatStore = create((set, get) => ({
  messages:    load("chat_messages", []),
  chatHistory: load("chat_history", []),
  lastTopic:   localStorage.getItem("chat_last_topic") || "",

  addMessage:     (msg)     → append to messages + save to localStorage
  setChatHistory: (history) → save last 20 turns to localStorage
  setLastTopic:   (topic)   → save for follow-up detection
  clearMessages:  ()        → remove all 3 localStorage keys
}))
```

### Session Management (`InformationSage.jsx`)

```javascript
// Active session persisted in localStorage["info_sage_active_session"]
const [activeSessionId] = useState(() => {
  const stored = localStorage.getItem("info_sage_active_session")
  if (stored) return stored          // restore on page refresh
  const newId = crypto.randomUUID()
  localStorage.setItem("info_sage_active_session", newId)
  return newId
})
```

---

## 4. Document Filter (Pill Bar)

```javascript
// InformationSage.jsx
listDocuments(userEmail)  // GET /documents?uploaded_by=user@email.com
  → setAvailableDocs(docs)

// User clicks a pill → toggleDoc(id)
toggleDoc(id) → selectedDocIds = [...prev, id] or prev.filter(d => d !== id)

// Passed to SymphonyChatbot as docIds prop
activeDocIds = selectedDocIds.length > 0 ? selectedDocIds : null
```

When `docIds` is set, every query is filtered to only those documents. When `null`, all user documents are searched.

---

## 5. Query Flow — handleSendMessage()

**File:** `SymphonyChatbot.jsx` → `handleSendMessage(e)`

```
User types question → presses Enter or Send
        │
        ▼
1. text = inputValue.trim()
        │
        ▼
2. addMessage({ sender:"user", text })  → Zustand store + localStorage
   saveMessage(userId, sessionId, text, "user")  → POST /saveMessage (fire-and-forget)
        │
        ▼
3. Follow-up detection:
   FOLLOWUP_TRIGGERS = ["explain in detail", "more details", "expand",
                        "elaborate", "tell me more", "give more",
                        "describe in detail", "explain more",
                        "what does that mean", "can you explain",
                        "explain this", "explain that"]

   isFollowUp = FOLLOWUP_TRIGGERS.some(t => text.toLowerCase().includes(t))
   resolvedQuery = isFollowUp && lastTopic
     ? `${lastTopic} — ${text}`    ← appends topic context
     : text
        │
        ▼
4. updatedHistory = [...chatHistory, { role:"user", content:resolvedQuery }]
        │
        ▼
5. queryDocuments(resolvedQuery, filenameFilter, updatedHistory, docIds)
   POST /query {
     q:           resolvedQuery,
     filename:    filenameFilter,   // "" for InformationSage
     history:     updatedHistory,   // last 20 turns
     intent:      "chart"|"auto",   // detectChartIntent()
     uploaded_by: userEmail,
     doc_ids:     docIds            // null or [uuid1, uuid2, ...]
   }
        │
        ▼
6. normalizeResponse(raw)  → unwrap nested JSON if answer contains JSON string
        │
        ▼
7. setLastTopic(data.title || text)  → for follow-up detection
        │
        ▼
8. setChatHistory([...updatedHistory, {role:"assistant", content}].slice(-20))
        │
        ▼
9. saveMessage(userId, sessionId, storedContent, "assistant")
   storedContent = type !== "text"
     ? JSON.stringify(data without sources/script)   // chart/table stored as JSON
     : assistantContent                               // plain text
   → POST /saveMessage (fire-and-forget)
   → onMessageSaved() → triggers sidebar refresh
        │
        ▼
10. addMessage({ sender:"bot", text:data.answer, rawData:data, originalQuery })
```

---

## 6. How RAG Works in Information Sage

The query goes through the full RAG pipeline in `rag_pipeline.py`. The key difference from SingleFileSathi is:

- **No `filename_filter`** — searches across all user documents
- **`doc_ids`** — optional list of UUIDs to restrict search (from pill bar)
- **Multi-doc guarantee** — when multiple docs selected, ensures ≥2 chunks per doc

### RAG Pipeline Call

```python
run_rag_pipeline(
  query           = "What are the key findings?",
  filename_filter = "",              # no filename filter
  uploaded_by     = "user@email.com",
  top_k           = 7,
  use_hyde        = True,
  use_compression = True,
  doc_ids         = ["uuid1","uuid2"] or None,
  history         = last 6 turns
)
```

### Step 1 — HyDE + Multi-Query Retrieval

```python
generate_query_variants(query)
# GPT → temperature=0.3, max_tokens=150
# Returns: [original, variant, hyde_passage]

# For each variant:
generate_embedding(variant)  # text-embedding-3-small → [1536 floats]

vector_search(
  embedding   = [1536 floats],
  query_text  = variant,
  top         = 7,
  uploaded_by = "user@email.com",
  doc_ids     = ["uuid1","uuid2"]   # OData: search.in(doc_id, 'uuid1,uuid2', ',')
)
```

**OData filter when doc_ids provided:**
```
uploaded_by eq 'user@email.com' AND search.in(doc_id, 'uuid1,uuid2', ',')
```

**OData filter when no doc_ids (search all user docs):**
```
uploaded_by eq 'user@email.com'
```

### Step 2 — Hybrid Search (3 Algorithms)

```
BM25 (keyword)  +  HNSW vector  +  Semantic reranking
        │
        ▼
VectorizedQuery:
  vector              = [1536 floats]
  k_nearest_neighbors = 42  (top * 6 — over-fetch before reranking)
  fields              = "embedding"

search_text = query_text  (BM25)
query_type  = "semantic"  (cross-encoder reranking)

MIN_SCORE = 0.01 → discard below threshold
Merge 3 variants × 7 = up to 21 → deduplicate → top 7
```

### Step 3 — Multi-Doc Guarantee

When `doc_ids` has more than 1 document:

```python
# Guarantee ≥2 chunks per selected document
per_doc = {}
for chunk in merged:
    per_doc.setdefault(chunk["doc_id"], []).append(chunk)

guaranteed = []
for doc_id in doc_ids:
    guaranteed.extend(per_doc.get(doc_id, [])[:2])  # top 2 per doc

# Fill remaining slots with highest-scoring chunks
# Return up to top_k + len(doc_ids) chunks
```

This ensures cross-document queries ("compare report A and report B") always have context from every selected document.

### Step 4 — Structured Data Collection & Merge

```python
# For each unique doc in retrieved chunks:
sd = TableService.get_structured_data(filename, doc_id=doc_id)
score = _sd_relevance_score(sd, filename)  # column name vs query word matching

# If multiple docs have relevant structured data:
_merge_structured_data(docs)
  → pd.concat([df1, df2, df3], ignore_index=True)
  → adds "_source" column = filename
  → merged {rows, columns, _merged:True, _sources:[...]}
```

### Step 5 — Intent Classification

```python
classify_intent(query, has_structured_data)

# Prose triggers (always → RAG):
"summarize", "summary", "explain", "describe", "what is",
"who is", "tell me about", "overview", "introduction", "background"

# Structured keywords (→ query engine if has_sd):
"sum", "total", "average", "count", "max", "min", "how many",
"breakdown", "group by", "per", "distribution", "compare",
"top", "bottom", "highest", "lowest", "filter", "list all"

# Chart keywords (→ structured engine):
"chart", "graph", "plot", "visualize", "bar chart", "line chart", "pie chart"
```

### Step 6A — Structured Path (CSV/Excel)

```python
structured_to_df(merged_sd)  # → pandas DataFrame
generate_plan(query, columns)  # GPT → JSON plan, temp=0, max_tokens=400
execute_plan(df, plan)
  # → filters, groupby, aggregations, pivot, order_by
  # → { type:"chart|table", rows, chart_config }
promote_to_chart(result, query)  # if chart intent
```

### Step 6B — Prose Path (PDF/Word/TXT)

```python
# Contextual compression (skip if query ≤ 8 words or ≤ 3 chunks)
compress_chunks(query, chunks)
# GPT extracts only relevant sentences per chunk
# temperature=0, max_tokens=1500

# Grounded generation
grounded_generate(query, compressed_chunks, format, history[-6:])
# System: "Answer ONLY using provided context. No hallucination."
# temperature=0, max_tokens=2500
# → { type:"text|table|chart", answer }
```

---

## 7. Chat History Persistence

Every message is saved to **two places** simultaneously:

### Azure Table Storage (`ChatMessages` table)

```
PartitionKey = userId (email)
RowKey       = ISO timestamp + monotonic counter (e.g. "20240509T123456789012000001Z")
               → guarantees strict ordering even within same microsecond
Fields:
  message   = message content (plain text or JSON string for charts/tables)
  role      = "user" | "assistant"
  sessionId = UUID
  createdAt = ISO 8601 timestamp
```

### Azure Blob Storage (`chat-history` container)

```
Blob path: {userId}/{sessionId}.json
Content:
{
  "userId":    "user@email.com",
  "sessionId": "uuid",
  "messages":  [
    { "role": "user",      "content": "What is revenue?",  "timestamp": "..." },
    { "role": "assistant", "content": "{\"type\":\"text\",\"answer\":\"...\"}", "timestamp": "..." }
  ]
}
```

**Why dual storage?**
- Table Storage: fast session listing (`getChatSessions()` queries by PartitionKey)
- Blob Storage: full message content (avoids 32KB Table row limit for large chart/table JSON)

### Saving Chart/Table Responses

```javascript
// SymphonyChatbot.jsx
const storedContent = (data.type && data.type !== "text")
  ? JSON.stringify((({ sources, script, ...rest }) => rest)(data))
  // strips "sources" and "script" fields to stay under 32KB Table limit
  : assistantContent
```

### Restoring Sessions

```javascript
// InformationSage.jsx → handleSelectChat()
getChatSession(userId, sessionId)  // GET /chatSession/{id}?userId=
  → data.messages.map(m => {
      const rawData = m.role === "assistant" ? tryParseJSON(m.content) : null
      const isRich  = rawData && rawData.type && rawData.type !== "text"
      return {
        sender:       m.role === "user" ? "user" : "bot",
        text:         isRich ? rawData.answer : m.content,
        rawData:      isRich ? rawData : null,   // restores chart/table
        originalQuery: isRich ? rawData.query : undefined,
      }
    })
```

Charts and tables are fully restored from the stored JSON — the user sees the same chart they saw originally.

---

## 8. Voice Input

```javascript
// SymphonyChatbot.jsx
const SR = window.SpeechRecognition || window.webkitSpeechRecognition
const r = new SR()
r.lang           = "en-US"
r.interimResults = false
r.maxAlternatives = 1

r.onresult = (e) => setNewMessage(e.results[0][0].transcript)
// Transcript populates the input box → user can edit before sending
```

Voice input is only shown if `"webkitSpeechRecognition" in window` — gracefully hidden on unsupported browsers.

---

## 9. Multiple Response Types & Rendering

### BotMessage.jsx — Response Resolution Chain

```javascript
// 1. Try to parse JSON from msg.text (legacy format)
const parsed = tryParseJSON(msg.text)
if (parsed) resolvedMsg = { text: parsed.answer, rawData: parsed }

// 2. Unwrap double-nested JSON in answer field
if (data.answer is JSON string) data = JSON.parse(data.answer)

// 3. Route by type:
type="error"  → error message + suggestions + available_columns
type="chart"  → ChartRenderer (react-chartjs-2)
type="table"  → ResultTable (or tableToChart() if chart query)
type="text"   → StreamedText → TypewriterText → MarkdownText
```

### Smart Conversions in BotMessage

**tableToChart()** — converts table to chart when user asked for chart:
```javascript
const labelCol  = columns.find(c => isNaN(Number(firstRow[c])))
const valueCol  = valueCols[0]
labels = rows.map(r => String(r[labelCol]))
values = rows.map(r => Number(r[valueCol]))
```

**parseChartFromText()** — extracts chart from text answer:
```javascript
// Detects: "North: 5000" or "North (5000)"
const inlinePattern = /^(.+?)[\s]*[:\-–]\s*(\d+(?:\.\d+)?)\s*(%|items?)?$/i
// If ≥2 pairs found → renders as chart
```

**EXPLAIN_RE override** — if user asks to "explain" a chart, shows text instead:
```javascript
const EXPLAIN_RE = /\b(explain|describe|what (is|does|are)|tell me (about|more)|summarize)\b/i
if (data.type === "chart" && EXPLAIN_RE.test(originalQuery)) → show text answer
```

---

## 10. Accuracy & Scoring

### Relevance Score Components

| Component | Algorithm | Description |
|---|---|---|
| BM25 | TF-IDF keyword matching | Exact keyword frequency in chunks |
| HNSW vector | Cosine similarity | Semantic closeness of embeddings |
| Semantic reranker | Cross-encoder model | Azure AI Search reranks top results |

`MIN_SCORE = 0.01` — anything below discarded.

Score shown in LLM context:
```
[Source 1: report.pdf | relevance: 0.87]
[Source 2: analysis.pdf | relevance: 0.54]
```

### Accuracy Factors

| Factor | How it improves accuracy |
|---|---|
| HyDE | Hypothetical answer embedding retrieves semantically closer chunks |
| 3 query variants | Different phrasings catch different relevant chunks |
| Multi-doc guarantee | Cross-doc queries always have context from every selected doc |
| Contextual compression | Removes noise → LLM sees only the most relevant sentences |
| temperature=0 | Deterministic — no hallucination, same answer every time |
| Strict system prompt | "Answer ONLY using context" — no external knowledge |
| 30-min cache | Identical queries return cached result instantly |
| Chunk overlap 100 tokens | Prevents answers cut off at chunk boundaries |

### When "No Information Found" is Returned

1. `vector_search()` returns 0 chunks above `MIN_SCORE = 0.01`
2. Chunks retrieved but compression removes all relevant content
3. LLM determines context doesn't contain the answer (strict system prompt)

---

## 11. Chat Session Sidebar

**File:** `ChatHistorySidebar.jsx`

```javascript
getChatSessions(userId)  // GET /chatSessions?userId=
  → Table Storage query: PartitionKey eq 'userId'
  → Groups by sessionId
  → Title = first user message (≤60 chars)
  → Sorted newest first by updatedAt

// Session list rendered as clickable items
// Each item has: title, timestamp, 3-dot menu (Share, Delete)

handleSelectChat(session)
  → clearMessages()  (Zustand)
  → localStorage["info_sage_active_session"] = session.sessionId
  → getChatSession(userId, sessionId)  → restore messages with rawData
```

---

## 12. Libraries Used

### Frontend

| Library | Purpose |
|---|---|
| `react` 18 | Component framework |
| `zustand` | State management (messages, history, lastTopic) |
| `react-chartjs-2` | Chart rendering |
| `chart.js` | Chart.js core (Bar, Line, Pie, Arc, Point elements) |
| `react-markdown` | Markdown rendering in text answers |
| `Web Speech API` | Voice input (browser built-in) |
| `localStorage` | Session ID, messages, history, lastTopic persistence |

### Backend

| Library | Version | Purpose |
|---|---|---|
| `openai` | 1.51.0 | GPT (query variants, compression, generation) + embeddings |
| `azure-search-documents` | 11.6.0 | BM25 + HNSW + semantic search |
| `azure-data-tables` | 12.5.0 | Chat messages table, structured data fetch |
| `azure-storage-blob` | 12.23.1 | Chat session JSON blobs |
| `pandas` | 2.2.3 | DataFrame for CSV/Excel query engine |
| `numpy` | 2.2.6 | Numeric type handling |
| `azure-functions` | 1.19.0 | HTTP runtime |
| `azure-core` | 1.32.0 | Azure SDK base |

---

## 13. Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INFORMATION SAGE — COMPLETE FLOW                         │
└─────────────────────────────────────────────────────────────────────────────┘

  BROWSER (InformationSage.jsx)
  ┌──────────────────────────────────────────────────────────────┐
  │  localStorage["info_sage_active_session"] = sessionId        │
  │                                                              │
  │  ChatHistorySidebar                                          │
  │    getChatSessions() → GET /chatSessions?userId=             │
  │    handleSelectChat() → getChatSession() → restore messages  │
  │    handleNewChat() → new UUID, clearMessages()               │
  │                                                              │
  │  Document filter pill bar                                    │
  │    listDocuments(userEmail) → available docs                 │
  │    toggleDoc(id) → selectedDocIds                            │
  │    activeDocIds = selectedDocIds || null                     │
  │                                                              │
  │  SymphonyChatbot (Zustand: messages, chatHistory, lastTopic) │
  │    handleSendMessage()                                       │
  │      Follow-up detection → resolvedQuery                     │
  │      queryDocuments(resolvedQuery, "", history, docIds)      │
  │      → POST /query { q, history, uploaded_by, doc_ids }      │
  │      saveMessage(userId, sessionId, text, "user")            │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  AZURE FUNCTION APP (function_app.py → query())
  ┌──────────────────────────────────────────────────────────────┐
  │  run_rag_pipeline(                                           │
  │    query           = resolvedQuery,                          │
  │    filename_filter = "",          ← no file filter           │
  │    uploaded_by     = "user@email",                           │
  │    top_k           = 7,                                      │
  │    use_hyde        = True,                                   │
  │    use_compression = True,                                   │
  │    doc_ids         = ["uuid1","uuid2"] or None,              │
  │    history         = last 6 turns (800 chars each)           │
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
  │       filter: uploaded_by eq X                               │
  │       [AND search.in(doc_id, 'id1,id2', ',')])               │
  │       → BM25 + HNSW + semantic rerank                        │
  │     Merge → deduplicate → top 7                              │
  │     Multi-doc: guarantee ≥2 chunks per doc_id                │
  │                                                              │
  │  ④ Collect structured data from matched docs                 │
  │     _sd_relevance_score() per doc                            │
  │     If multiple → _merge_structured_data() + _source col     │
  │                                                              │
  │  ⑤ classify_intent(q, has_sd)                                │
  │     → "prose" | "structured" | "hybrid"                      │
  │                                                              │
  │  ┌─ STRUCTURED ──────────────────────────────────────────┐   │
  │  │  structured_to_df() → pandas DataFrame                │   │
  │  │  generate_plan(q, columns)  [GPT, temp=0, 400 tok]    │   │
  │  │  execute_plan(df, plan)                                │   │
  │  │  → { type:"chart|table", rows, chart_config }          │   │
  │  └───────────────────────────────────────────────────────┘   │
  │                                                              │
  │  ┌─ PROSE ───────────────────────────────────────────────┐   │
  │  │  compress_chunks()  [GPT, temp=0, 1500 tok]           │   │
  │  │  grounded_generate()  [GPT, temp=0, max_tokens=2500]  │   │
  │  │  → { type:"text|table|chart", answer }                 │   │
  │  └───────────────────────────────────────────────────────┘   │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  BROWSER — Response + Persistence
  ┌──────────────────────────────────────────────────────────────┐
  │  normalizeResponse() → unwrap nested JSON                    │
  │  BotMessage renders: text/chart/table/error                  │
  │  Zustand: addMessage(), setChatHistory().slice(-20)          │
  │  saveMessage(userId, sessionId, storedContent, "assistant")  │
  │    → POST /saveMessage                                       │
  │    → Table Storage (ChatMessages) + Blob ({userId}/{sid}.json)│
  │  onMessageSaved() → sidebar refresh                          │
  └──────────────────────────────────────────────────────────────┘
```
