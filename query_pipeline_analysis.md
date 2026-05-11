# Data Orchestration — Query Pipeline: Complete Technical Analysis

---

## 1. Query Pipeline — High-Level Overview

When a user types a question, the system routes it through a multi-stage RAG (Retrieval-Augmented Generation) pipeline. The pipeline has two major branches depending on whether the document contains **structured data** (CSV/Excel) or **unstructured text** (PDF/Word/TXT).

```
User types question
        │
        ▼
[FRONTEND] SymphonyChatbot / SingleFileSathi / InformationSage
        │   detectChartIntent() → sets intent flag
        │   queryDocuments(q, filename, history, docIds)
        │   POST /query  { q, filename, history, doc_ids, uploaded_by, intent }
        │
        ▼
[APIM] Validates Ocp-Apim-Subscription-Key
        │
        ▼
[BACKEND] function_app.py → query()
        │   Parse: q, filename_filter, doc_ids, history, uploaded_by
        │   Extract identity: JWT Bearer → fallback to body.uploaded_by
        │
        ▼
[RAG PIPELINE] rag_pipeline.py → run_rag_pipeline()
        │
        ├─ Step 1: multi_query_retrieve()  [HyDE + 3 variants]
        │
        ├─ Step 2: Collect structured data from matched docs
        │
        ├─ Step 3: classify_intent()  → "structured" | "prose" | "hybrid"
        │
        ├─── STRUCTURED ──► query_engine.py  [LLM plan + pandas]
        │
        └─── PROSE/HYBRID ──► compress_chunks() → grounded_generate()
                │
                ▼
        Response: { type, answer, [labels/values/columns/rows] }
```

---

## 2. Frontend Query Flow

### Files Involved

| File | Function | Purpose |
|---|---|---|
| `config/AzureApi.js` | `queryDocuments()` | Sends POST /query with all params |
| `config/AzureApi.js` | `detectChartIntent()` | Client-side keyword scan for chart intent |
| `Pages/SymphonyChatbot.jsx` | `handleSend()` | Core chat engine, manages history |
| `Pages/InformationSage.jsx` | — | Multi-doc RAG chat with session persistence |
| `Pages/SingleFileSathi.jsx` | — | Single temp-file chat |
| `Data-Orch-Components/ChatComponents/BotMessage.jsx` | `normalizeResponse()` | Renders text/chart/table |
| `Data-Orch-Components/ChatComponents/ChartRenderer.jsx` | — | Bar/Line/Pie via react-chartjs-2 |
| `Data-Orch-Components/ChatComponents/ResultTable.jsx` | — | Tabular data display |
| `stores/chatStore.js` | Recoil atoms | `messages`, `chatHistory`, `lastTopic` |

### queryDocuments() — What Gets Sent

```js
POST /query
Content-Type: application/json
Ocp-Apim-Subscription-Key: <key>

{
  "q":          "user question",
  "filename":   "specific_file.pdf",   // SingleFileSathi only
  "history":    [                       // last 20 turns from Recoil chatHistory
    { "role": "user",      "content": "previous question" },
    { "role": "assistant", "content": "previous answer" }
  ],
  "intent":     "chart" | "auto",       // detectChartIntent() sets "chart" if keywords found
  "uploaded_by": "user@email.com",      // from localStorage["userEmail"]
  "doc_ids":    ["uuid1", "uuid2"]      // InformationSage document filter (optional)
}
```

### Client-Side Chart Intent Detection

```js
// AzureApi.js — detectChartIntent()
const CHART_KEYWORDS = ["plot", "chart", "graph", "trend", "visualize",
                        "bar chart", "line chart", "pie chart", "histogram"]
// If any keyword found → intent = "chart" sent to backend
```

### History Management

- Recoil `chatHistory` atom stores last **20 turns** (user + assistant pairs)
- Sent with every query for multi-turn context
- Backend uses last **6 turns** (3 user + 3 assistant) to stay within token budget
- Each history turn truncated to **800 chars** before sending to LLM

---

## 3. Backend Query Endpoint

**File:** `function_app.py`  
**Decorator:** `@app.route(route="query", methods=["GET", "POST"])`  
**Function:** `query(req)`

### Request Parsing

| Field | Source | Description |
|---|---|---|
| `q` | body or query param | The user's question |
| `filename` | body | Filter to a specific file (SingleFileSathi) |
| `doc_ids` | body | List of doc UUIDs to search within (InformationSage) |
| `history` | body | Conversation history array |
| `uploaded_by` | JWT → body fallback | User email for per-user isolation |

### Response Downgrade Logic

```python
# If query has no explicit chart keyword, downgrade chart → table
_explicit_chart = any(k in user_query.lower() for k in
    {"chart", "graph", "plot", "visualize", "bar chart", "line chart", "pie chart"})
if resp_type == "chart" and not _explicit_chart and rows:
    resp_type = "table"
```

---

## 4. RAG Pipeline — Step by Step

**File:** `services/rag_pipeline.py`  
**Entry point:** `run_rag_pipeline(query, filename_filter, uploaded_by, top_k=7, use_hyde=True, use_compression=True, doc_ids, history)`

---

### Step 1 — Multi-Query Retrieval with HyDE

**Function:** `multi_query_retrieve()`

This is the most important retrieval step. Instead of searching with just the raw question, the system generates multiple query variants to maximize recall.

```
User query: "What is the total revenue by region?"
        │
        ▼
generate_query_variants(query)  [GPT call, temperature=0.3, max_tokens=150]
        │
        Returns:
        ├─ original:  "What is the total revenue by region?"
        ├─ variant:   "Show revenue breakdown per geographic area"
        └─ hyde:      "The total revenue by region shows North: $5M, South: $3M..."
                      (hypothetical answer — embeds better than a question)
        │
        ▼
For EACH variant:
  generate_embedding(variant)  → [1536 floats]  [text-embedding-3-small]
        │
        ▼
  vector_search(embedding, query_text, top=7, filter=uploaded_by+doc_ids)
        │
        ▼
Merge all results → deduplicate by chunk_id → keep highest score per chunk
        │
        ▼
Multi-doc guarantee: if doc_ids has >1 doc → ensure ≥2 chunks per doc
        │
        ▼
Return top 7 chunks (or top_k + len(doc_ids) for multi-doc)
```

**Why HyDE?** A hypothetical answer is semantically closer to the document chunks (which are also answers/statements) than a question is. This significantly improves recall for vague or short queries.

---

### Step 2 — Vector Search (Azure AI Search)

**File:** `services/search_service.py`  
**Function:** `vector_search()`

```
Hybrid search = BM25 keyword + HNSW vector in one request

VectorizedQuery:
  vector              = [1536 floats]
  k_nearest_neighbors = top * 6  (over-fetch before reranking)
  fields              = "embedding"

search_kwargs:
  search_text    = query_text          (BM25 full-text)
  vector_queries = [VectorizedQuery]   (HNSW vector)
  query_type     = "semantic"          (semantic reranking — Basic tier+)
  top            = top * 6

OData filter (per-user isolation):
  uploaded_by eq 'user@email.com'
  AND search.in(doc_id, 'id1,id2,id3', ',')   ← when doc_ids provided

Returns: list of chunks with fields:
  id, doc_id, filename, chunk_index, content, summary, blob_url, @search.score
```

**Fallback chain:**
1. Semantic reranking (Basic tier) → if fails → hybrid without semantic → if fails → empty
2. If `uploaded_by` filter returns nothing → retry without it (backfill case) but keep `doc_ids` filter

**Minimum score filter:** `MIN_SCORE = 0.01` — chunks below this are discarded.

---

### Step 3 — Structured Data Collection

After retrieval, the pipeline checks if any matched documents have structured data (CSV/Excel):

```python
# For each unique doc in retrieved chunks:
sd = TableService.get_structured_data(filename, session_id, doc_id)

# Relevance scoring — checks if query words match column names:
score += 3  if query word matches a column name
score += 5  if query word matches the filename
score += 1  if aggregation keywords present AND columns exist

# If score > 0 → include in structured data pool
```

**Multi-doc merge:** If multiple docs have relevant structured data, they are merged into one DataFrame with a `_source` column added to track which row came from which file.

---

### Step 4 — Intent Classification

**File:** `services/rag_pipeline.py`  
**Function:** `classify_intent(query, has_structured_data)`

| Intent | Condition | Route |
|---|---|---|
| `"prose"` | Prose triggers: "summarize", "explain", "what is", "who is", "tell me about" | Always → RAG |
| `"prose"` | No structured data available | → RAG |
| `"structured"` | Chart keywords OR aggregation keywords + has structured data | → Query Engine |
| `"hybrid"` | Table keywords ("compare", "list", "show all") | → Query Engine first, fallback RAG |

**Prose triggers (always bypass structured engine):**
`summarize, summary, explain, describe, what is, who is, tell me about, overview, introduction, background`

**Structured keywords (route to query engine):**
`sum, total, average, avg, mean, count, max, min, how many, breakdown, group by, per, distribution, compare, top, bottom, highest, lowest, filter, list all, show all`

---

### Step 5A — Structured Path (CSV/Excel queries)

**File:** `services/query_engine.py`

```
Query: "Show total sales by region as a bar chart"
        │
        ▼
generate_plan(query, columns)
  LLM prompt: "Given columns [Region, Sales, Date, ...], produce JSON plan"
  temperature=0, max_tokens=400
  Returns:
  {
    "operation": "groupby",
    "select": ["Region"],
    "group_by": ["Region"],
    "aggregations": [{"type": "sum", "column": "Sales"}],
    "filters": [],
    "order_by": {"column": "Sales", "ascending": false},
    "limit": null,
    "chart": {
      "type": "bar",
      "x_col": "Region",
      "y_cols": ["Sales"]
    }
  }
        │
        ▼
execute_plan(df, plan)
  1. Apply filters (=, !=, >, <, >=, <=, contains, isnull, notnull)
  2. Apply derived_columns (categorical splits e.g. "Paid vs Unpaid")
  3. Apply pivot (A vs B comparisons)
  4. Apply groupby + aggregations (sum/avg/count/min/max/nunique)
  5. Apply order_by + limit
  6. Build chart_config with xKey, series, dualAxis detection
  Returns: { type, answer, columns, rows, chart_config, script }
        │
        ▼
promote_to_chart(result, query)
  If chart intent detected AND result is a table AND has numeric columns
  → converts table result to chart format
```

**structured_to_df():** Converts stored `{columns, rows}` or `{sheets: {...}}` dict into a pandas DataFrame. Coerces string columns to numeric where ≥50% of values convert successfully.

---

### Step 5B — Prose Path (PDF/Word/TXT queries)

#### Contextual Compression

**Function:** `compress_chunks(query, chunks)`

```
For each retrieved chunk:
  LLM prompt: "Extract ONLY sentences relevant to: {query}"
  temperature=0, max_tokens=1500
  Returns: { "extracts": ["relevant passage 1", "relevant passage 2", ...] }

Skipped if:
  - query ≤ 8 words (short queries — risk of stripping relevant content)
  - ≤ 3 chunks retrieved

Result: chunks with text replaced by compressed relevant passages
```

**Why compression?** Reduces LLM context window usage and improves answer precision by removing irrelevant sentences from each chunk before passing to the answer generator.

#### Grounded Generation

**Function:** `grounded_generate(query, chunks, response_format, history)`

```
System prompt (strict grounding):
  "Answer ONLY using the provided document context.
   If context does not contain the answer, say:
   'No relevant information found in this document.'
   Do not fabricate data, names, or statistics."

Context built as:
  [Source 1: filename.pdf | relevance: 0.87]
  Document summary: <AI-generated summary>
  Relevant excerpt: <compressed chunk text>
  ---
  [Source 2: filename.pdf | relevance: 0.72]
  <compressed chunk text>

Messages sent to LLM:
  1. system: _SYSTEM_PROMPT
  2. history[-6:] (last 3 user + 3 assistant turns, each truncated to 800 chars)
  3. user: context + question + format instructions

LLM call:
  model:       gpt-4.1-mini  (AZURE_OPENAI_DEPLOYMENT_NAME)
  temperature: 0.0           (deterministic, no hallucination)
  max_tokens:  2500          (answer length cap)

Response format instructions:
  text  → { "type": "text",  "answer": "..." }
  table → { "type": "table", "columns": [...], "rows": [...], "answer": "..." }
  chart → { "type": "chart", "chart_type": "bar|line|pie", "labels": [...], "values": [...], "answer": "..." }
```

---

## 5. Token Usage Breakdown

| Operation | Model | Max Tokens | Temperature |
|---|---|---|---|
| `generate_query_variants()` | gpt-4.1-mini | 150 | 0.3 |
| `compress_chunks()` | gpt-4.1-mini | 1500 | 0.0 |
| `generate_plan()` | gpt-4.1-mini | 400 | 0.0 |
| `grounded_generate()` | gpt-4.1-mini | **2500** | 0.0 |
| `generate_embedding()` | text-embedding-3-small | 8191 input tokens | — |

**Answer length:** `max_tokens=2500` for the final answer. At ~4 chars/token this is approximately **10,000 characters / ~1,800 words** maximum per response.

**Context window budget per query:**
- System prompt: ~200 tokens
- History (6 turns × 800 chars): ~1,200 tokens
- Context (7 chunks × ~1,200 tokens each): ~8,400 tokens
- Question + format instructions: ~300 tokens
- **Total input: ~10,100 tokens**
- **Output: up to 2,500 tokens**

---

## 6. Embedding Flow

```
Text input (query or chunk)
        │
        ▼
generate_embedding(text)  [openai_service.py]
        │
        ├─ Truncate to text[:8000]  (8191 token limit of text-embedding-3-small)
        │
        ├─ MD5 hash → check in-memory _embedding_cache dict
        │   Cache hit → return cached [1536 floats] immediately
        │
        ├─ Cache miss → AzureOpenAI.embeddings.create(
        │     model = "text-embedding-3-small",
        │     input = truncated_text
        │   )
        │
        ├─ Store in _embedding_cache[md5_key]
        │
        └─ Return [1536 floats]

Embeddings generated per query:
  - 1 per query variant (2-3 variants with HyDE)
  - Total: 2-3 embedding API calls per query
  (chunks were already embedded at upload time)
```

**Model:** `text-embedding-3-small` — 1536 dimensions, 8191 token input limit  
**Similarity:** Cosine similarity (computed by Azure AI Search HNSW algorithm)

---

## 7. Scenario Walkthroughs

### 7.1 — Unstructured Document Query (PDF/Word)

```
User: "What are the key findings of the report?"

1. generate_query_variants() → ["What are the key findings?",
                                 "What are the main conclusions?",
                                 "The key findings of the report include..."]
2. generate_embedding() × 3 → 3 × [1536 floats]
3. vector_search() × 3 → merge → 7 unique chunks
4. get_structured_data() → None (PDF has no structured data)
5. classify_intent("what are the key findings", has_sd=False) → "prose"
6. compress_chunks() → extract relevant sentences per chunk
7. grounded_generate(format="text", max_tokens=2500)
   → { "type": "text", "answer": "The key findings are: 1. ... 2. ..." }
```

### 7.2 — Structured Data Query (CSV/Excel)

```
User: "Show total sales by region as a bar chart"

1. generate_query_variants() → 3 variants
2. vector_search() × 3 → 7 chunks
3. get_structured_data("sales.csv") → { columns: [Region, Sales, Date], rows: [...] }
4. _sd_relevance_score() → score=9 (Region+Sales match query words)
5. classify_intent("total sales by region chart", has_sd=True) → "structured"
6. structured_to_df() → pandas DataFrame (50 rows × 3 cols)
7. generate_plan(query, ["Region","Sales","Date"])
   → { operation:"groupby", group_by:["Region"],
       aggregations:[{type:"sum", column:"Sales"}],
       chart:{type:"bar", x_col:"Region", y_cols:["Sales"]} }
8. execute_plan(df, plan)
   → df.groupby("Region")["Sales"].sum()
   → { type:"chart", chart_config:{xKey:"Region", series:[...]}, rows:[...] }
9. promote_to_chart() if needed
   → { type:"chart", labels:["North","South","East"], values:[5000,3000,4200] }
```

### 7.3 — Multi-Document Query (InformationSage with doc_ids)

```
User selects 3 documents in InformationSage pill bar
doc_ids = ["uuid1", "uuid2", "uuid3"]

User: "Compare the revenue figures across all three reports"

1. vector_search() with filter: search.in(doc_id, 'uuid1,uuid2,uuid3', ',')
2. multi_query_retrieve() guarantees ≥2 chunks per doc_id
   → returns up to 7 + 3 = 10 chunks (top_k + len(doc_ids))
3. If all 3 docs have structured data → _merge_structured_data()
   → adds _source column: "report1.csv", "report2.csv", "report3.csv"
   → merged DataFrame with all rows
4. classify_intent() → "structured" or "prose"
5. If structured: generate_plan() sees _source column
   → can group by _source to compare across files
6. If prose: grounded_generate() receives chunks from all 3 docs
   → context includes [Source 1: report1.pdf], [Source 2: report2.pdf], etc.
```

### 7.4 — No Documents Selected (InformationSage, no filter)

```
doc_ids = null, filename_filter = ""

vector_search filter = "uploaded_by eq 'user@email.com'"
→ searches ALL documents belonging to this user
→ returns top 7 most relevant chunks across all user's documents
→ answer may draw from multiple documents
→ source attribution shown in context: [Source 1: doc1.pdf], [Source 2: doc2.pdf]
```

### 7.5 — Follow-up / Multi-turn Query

```
Turn 1: "What is the company's revenue?"
Turn 2: "Tell me more about that"

SymphonyChatbot detects follow-up keywords:
  ["explain in detail", "tell me more", "elaborate", "expand on"]
  → resolves to: lastTopic (from Recoil atom) + " " + query
  → sends: "company revenue tell me more about that"

History sent: last 6 turns (truncated to 800 chars each)
Backend: messages = [system] + history[-6:] + [user: context + question]
```

---

## 8. Caching

```python
# In-memory pipeline cache (rag_pipeline.py)
_pipeline_cache: dict[str, tuple[dict, float]] = {}
_MAX_CACHE_SIZE = 300
_CACHE_TTL_SECS = 1800  # 30 minutes

# Cache key = MD5 of:
query + "|" + filename_filter + "|" + uploaded_by + "|" + session_id + "|" + sorted(doc_ids)

# Cache hit → return immediately (no API calls)
# Cache miss → run full pipeline → store result
# Eviction: LRU — oldest 30 entries removed when size > 300
```

---

## 9. Azure Resources Used in Query

| Azure Resource | SDK | Used For |
|---|---|---|
| Azure AI Search | `azure-search-documents==11.6.0` | Hybrid BM25 + HNSW vector search, semantic reranking |
| Azure OpenAI (GPT) | `openai==1.51.0` | Query variants, compression, plan generation, answer generation |
| Azure OpenAI (Embeddings) | `openai==1.51.0` | text-embedding-3-small → query vectors |
| Azure Table Storage | `azure-data-tables==12.5.0` | Fetch structured data (CSV/Excel rows) |
| Azure Blob Storage | `azure-storage-blob==12.23.1` | Fetch text blobs if needed |
| Azure API Management | HTTP | Subscription key auth, rate limiting |
| Azure Functions v2 | `azure-functions==1.19.0` | Serverless Python runtime |

---

## 10. Python Libraries Used in Query

| Library | Version | Purpose |
|---|---|---|
| `openai` | 1.51.0 | AzureOpenAI client — GPT + embeddings |
| `azure-search-documents` | 11.6.0 | Vector + hybrid search |
| `azure-data-tables` | 12.5.0 | Fetch structured data from Table Storage |
| `azure-storage-blob` | 12.23.1 | Fetch text blobs |
| `pandas` | 2.2.3 | DataFrame operations in query engine |
| `numpy` | 2.2.6 | Numeric type handling |
| `azure-functions` | 1.19.0 | HTTP request/response |
| `azure-core` | 1.32.0 | Azure SDK base |

---

## 11. Complete Query Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          QUERY PIPELINE FLOW                                │
└─────────────────────────────────────────────────────────────────────────────┘

  BROWSER
  ┌──────────────────────────────────────────────────────────────┐
  │  SymphonyChatbot / InformationSage / SingleFileSathi         │
  │    detectChartIntent(q) → intent = "chart" | "auto"          │
  │    history = last 20 turns (Recoil chatHistory atom)         │
  │    queryDocuments(q, filename, history, docIds)              │
  │      POST /query  { q, filename, history, doc_ids,           │
  │                     uploaded_by, intent }                    │
  │      Header: Ocp-Apim-Subscription-Key                       │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  AZURE API MANAGEMENT
  ┌──────────────────────────────────────────────────────────────┐
  │  Validates subscription key → routes to Function App         │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  AZURE FUNCTION APP  (function_app.py → query())
  ┌──────────────────────────────────────────────────────────────┐
  │  Parse: q, filename_filter, doc_ids, history, uploaded_by    │
  │  Identity: JWT Bearer → fallback body.uploaded_by            │
  │  → run_rag_pipeline(...)                                     │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  RAG PIPELINE  (rag_pipeline.py → run_rag_pipeline())
  ┌──────────────────────────────────────────────────────────────┐
  │                                                              │
  │  ① Cache check (MD5 key, 30min TTL)                          │
  │     Hit → return immediately                                 │
  │                                                              │
  │  ② multi_query_retrieve()                                    │
  │     generate_query_variants(q)  [GPT, temp=0.3, 150 tok]    │
  │       → [original, variant, hyde_passage]                    │
  │     For each variant:                                        │
  │       generate_embedding(variant)  [text-embed-3-small]      │
  │         → [1536 floats]                                      │
  │       vector_search(embedding, text, top=7)                  │
  │         → Azure AI Search (BM25 + HNSW + semantic rerank)    │
  │         filter: uploaded_by + doc_ids                        │
  │     Merge → deduplicate → top 7 chunks                       │
  │     Multi-doc: guarantee ≥2 chunks per doc_id                │
  │                                                              │
  │  ③ Collect structured data                                   │
  │     For each unique doc in chunks:                           │
  │       TableService.get_structured_data(filename, doc_id)     │
  │       _sd_relevance_score() → score vs query words           │
  │     If multiple docs → _merge_structured_data()              │
  │       → merged DataFrame with _source column                 │
  │                                                              │
  │  ④ classify_intent(query, has_structured_data)               │
  │     prose triggers → "prose"                                 │
  │     no structured data → "prose"                             │
  │     chart/agg keywords + has_sd → "structured"               │
  │     table keywords → "hybrid"                                │
  │                                                              │
  │  ┌─ STRUCTURED ──────────────────────────────────────────┐   │
  │  │  query_engine.py                                      │   │
  │  │  structured_to_df(sd) → pandas DataFrame              │   │
  │  │  generate_plan(q, columns)  [GPT, temp=0, 400 tok]    │   │
  │  │    → { operation, group_by, aggregations,             │   │
  │  │        filters, order_by, chart }                     │   │
  │  │  execute_plan(df, plan)                               │   │
  │  │    → apply filters, groupby, agg, pivot               │   │
  │  │    → { type, answer, columns, rows, chart_config }    │   │
  │  │  promote_to_chart() if chart intent                   │   │
  │  └───────────────────────────────────────────────────────┘   │
  │                                                              │
  │  ┌─ PROSE / HYBRID ──────────────────────────────────────┐   │
  │  │  compress_chunks(q, chunks)  [GPT, temp=0, 1500 tok]  │   │
  │  │    Skip if q ≤ 8 words or ≤ 3 chunks                  │   │
  │  │    → extract only relevant sentences per chunk         │   │
  │  │                                                        │   │
  │  │  grounded_generate(q, chunks, format, history)         │   │
  │  │    system: strict grounding prompt                     │   │
  │  │    history: last 6 turns (800 chars each)              │   │
  │  │    context: chunks with source attribution             │   │
  │  │    GPT: temp=0, max_tokens=2500                        │   │
  │  │    → { type:"text|table|chart", answer, ... }          │   │
  │  └───────────────────────────────────────────────────────┘   │
  │                                                              │
  │  ⑤ Cache result → return HTTP 200                            │
  └──────────────────────────────────────────────────────────────┘
                            │
                            ▼
  BROWSER
  ┌──────────────────────────────────────────────────────────────┐
  │  normalizeResponse() → unwrap JSON strings in answer field   │
  │  BotMessage renders:                                         │
  │    type="text"  → MarkdownText (react-markdown)              │
  │    type="table" → ResultTable                                │
  │    type="chart" → ChartRenderer (react-chartjs-2)            │
  │  saveMessage() → POST /saveMessage → Table + Blob Storage    │
  └──────────────────────────────────────────────────────────────┘
```

---

## 12. Key Design Decisions

| Decision | Rationale |
|---|---|
| HyDE (Hypothetical Document Embedding) | Hypothetical answers are semantically closer to document chunks than questions — improves recall significantly for vague queries |
| Multi-query retrieval (3 variants) | Different phrasings retrieve different relevant chunks — union gives better coverage |
| Contextual compression before generation | Reduces LLM context window usage, removes noise, improves answer precision |
| temperature=0 for all generation | Deterministic, grounded answers — no hallucination |
| max_tokens=2500 for answers | ~1,800 words maximum — comprehensive but not unbounded |
| Structured engine for CSV/Excel | LLM-generated pandas plans are more accurate than RAG for aggregation/counting/charting |
| Per-user filter (uploaded_by) on all searches | Document isolation without a separate auth layer |
| 30-minute pipeline cache | Avoids redundant API calls for repeated identical queries |
| Semantic reranking (Azure AI Search) | Reorders BM25+vector results by semantic relevance — better top-K quality |
| Guarantee ≥2 chunks per doc in multi-doc | Ensures cross-doc queries always have context from every selected document |
