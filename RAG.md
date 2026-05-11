# ETL, Text-to-SQL, and All Data Engineering in Data Orchestration

---

## 1. Is ETL Happening? Yes — But It's a Modern AI-Native ETL

There is no traditional ETL pipeline (no Airflow, no Spark, no dbt, no data warehouse). Instead, the system implements a **document-to-queryable-data pipeline** that is functionally equivalent to ETL but triggered on-demand per file upload. Here is the mapping:

| Traditional ETL | What Data Orchestration Does |
|---|---|
| **Extract** | OCR (Azure Document Intelligence), pandas CSV/Excel parsing, python-docx Word parsing |
| **Transform** | Text cleaning (`cleaner.py`), chunking, embedding generation, structured data normalization |
| **Load** | Azure Blob Storage (raw + text + JSON), Azure Table Storage (metadata), Azure AI Search (vector index) |

The pipeline runs **synchronously per upload** — not in batch. Every file upload triggers the full E→T→L sequence.

---

## 2. The ETL Pipeline — Step by Step

### Extract Phase

```
Raw file bytes (PDF / CSV / Excel / Word / Image / TXT)
        │
        ▼
extractor.py → extract_with_structured(file_bytes, filename)

PDF   → Azure Document Intelligence (prebuilt-read model)
        → OCR: extracts text from scanned + native PDFs
        → Returns: plain text string

CSV   → cleaner.read_csv_clean(file_bytes)
        → detect_header_row() — scans first 20 rows, picks row with most string values
        → pd.read_csv(header=header_idx)
        → Returns: text + {columns, rows} structured dict

Excel → cleaner.read_excel_clean(file_bytes, sheet_name)
        → Same header detection per sheet
        → Multi-sheet: all sheets merged with _sheet column
        → Returns: text + {columns, rows, sheets} structured dict

Word  → python-docx → paragraph text extraction
Image → Azure Document Intelligence OCR → text (may be empty)
TXT   → UTF-8 decode
```

### Transform Phase

```
Extracted text
        │
        ▼
cleaner.py — Data Quality Transforms:
  1. detect_header_row()     — finds real header (not metadata rows)
  2. _clean_columns()        — strip whitespace, drop "Unnamed" cols, drop all-null cols
  3. _clean_rows()           — drop all-null rows
  4. _clean_values()         — strip whitespace from all string cells
  5. _validate()             — ensure ≥2 columns, ≥1 row
  6. _coerce_numeric()       — convert string columns to numeric where ≥50% values convert
  7. _sanitize_rows()        — convert Timestamp/date/NaT/NaN to JSON-safe values

        │
        ▼
openai_service.py — AI Transforms:
  generate_summary(text)     → GPT → 3-4 line summary
  generate_tags(text)        → GPT → up to 10 key phrases
  generate_embedding(text)   → text-embedding-3-small → [1536 floats]

        │
        ▼
chunking_service.py — Text Chunking:
  chunk_text(text, doc_id, filename)
  → sentence-boundary split (regex: (?<=[.!?])\s+)
  → 1200 token chunks (~4800 chars)
  → 100 token overlap (~400 chars)
  → For each chunk: generate_embedding() → [1536 floats]
```

### Load Phase

```
Transformed data
        │
        ├─ Azure Blob Storage ("documents"/"images")
        │    → raw file: {uuid}_{filename}
        │
        ├─ Azure Blob Storage ("metadata")
        │    → {doc_id}/text.txt          (extracted text)
        │    → {doc_id}/structured_data.json  (CSV/Excel rows as JSON)
        │
        ├─ Azure Table Storage ("documentsmetadata")
        │    → metadata entity: filename, blob_url, text_url, sd_url,
        │                       summary, tags, status, uploaded_by
        │
        └─ Azure AI Search ("documents-index-v2")
             → Per chunk: { id, doc_id, filename, content, summary,
                            embedding[1536], blob_url, uploaded_by }
             → HNSW vector index built automatically
```

---

## 3. Is It Text-to-SQL? No — It's Text-to-Pandas (LLM Query Planner)

**There is no SQL database. There are no SQL queries generated against a database.**

What actually happens is a **Text-to-Pandas** pattern — the LLM generates a structured JSON execution plan, and pandas executes it against an in-memory DataFrame. The system generates a **SQL-like script for transparency** (shown in the response), but this script is never executed against any database.

### How It Works

```
User: "Show total sales by region as a bar chart"
        │
        ▼
STEP 1 — Retrieve structured data from Table Storage
  TableService.get_structured_data("sales.csv")
  → { columns: ["Region","Sales","Date"], rows: [{...}, ...] }

        │
        ▼
STEP 2 — Convert to pandas DataFrame
  structured_to_df(sd) → pd.DataFrame (in-memory, no DB)

        │
        ▼
STEP 3 — LLM generates JSON execution plan (generate_plan)
  Prompt: "Given columns [Region, Sales, Date], produce JSON plan for: Show total sales by region"
  GPT → temperature=0, max_tokens=400
  Returns:
  {
    "operation":    "groupby",
    "select":       ["Region"],
    "group_by":     ["Region"],
    "aggregations": [{"type": "sum", "column": "Sales"}],
    "filters":      [],
    "order_by":     {"column": "Sales", "ascending": false},
    "limit":        null,
    "chart":        {"type": "bar", "x_col": "Region", "y_cols": ["Sales"]}
  }

        │
        ▼
STEP 4 — pandas executes the plan (execute_plan)
  df.groupby("Region")["Sales"].sum().reset_index()
  → { type:"chart", labels:["North","South"], values:[5000,3000] }

        │
        ▼
STEP 5 — SQL-like script generated for transparency (_build_script)
  "SELECT Region, SUM(Sales) AS Sales FROM data GROUP BY Region ORDER BY Sales DESC"
  → This is DISPLAY ONLY — never executed against any database
```

### Supported Operations

| Operation | pandas equivalent | Example query |
|---|---|---|
| `filter` | `df[df[col] == val]` | "Show only North region" |
| `count` | `df[col].count()` | "How many students?" |
| `groupby` | `df.groupby(col).agg()` | "Total sales by region" |
| `aggregate` | `df[col].sum/avg/min/max()` | "Average salary" |
| `list/select` | `df[[cols]].drop_duplicates()` | "List all departments" |
| `derived_columns` | `pd.Series` with conditions | "Paid vs Unpaid" |
| `pivot` | `df.pivot_table()` | "Sales by region vs year" |
| `order_by` | `df.sort_values()` | "Top 10 by revenue" |

### Supported Aggregations

`count`, `sum`, `avg`, `min`, `max`, `nunique`

### Supported Filter Operators

`=`, `!=`, `>`, `<`, `>=`, `<=`, `contains`, `isnull`, `notnull`

---

## 4. Data Cleaning Pipeline (`cleaner.py`)

This is a production-grade, **schema-agnostic** data cleaning module — no hardcoded column names, works on any CSV or Excel file.

### Header Detection Algorithm

```python
def detect_header_row(df_raw, scan_rows=20):
    # Score each of the first 20 rows by counting non-null string values
    # Row with highest score = header row
    # Handles files where row 0 is a title/metadata row, not the actual header
    score = sum(isinstance(x, str) and len(x.strip()) > 0 for x in row)
```

**Why this matters:** Many real-world Excel files have title rows, merged cells, or metadata before the actual data header. This algorithm automatically finds the real header.

### Cleaning Steps

```
1. detect_header_row()    → find real header (not row 0 blindly)
2. pd.read_csv/excel()    → reload with correct header
3. _clean_columns()       → strip whitespace, drop "Unnamed:X" cols, drop all-null cols
4. _clean_rows()          → drop all-null rows
5. _clean_values()        → strip whitespace from all string cells
6. _validate()            → ≥2 columns, ≥1 row
7. _coerce_numeric()      → string→numeric where ≥50% values convert (in structured_to_df)
8. _sanitize_rows()       → Timestamp/NaT/NaN → JSON-safe (None/ISO string)
```

---

## 5. AnalyticsService — Multi-Document Data Extraction

**File:** `services/analytics_service.py`

This is an additional analytics layer that extracts structured data **from unstructured text** (PDFs, Word docs) when the user asks analytical questions. This is the closest thing to a true ETL-on-query pattern.

```
User: "Compare tax revenue across states from 2018 to 2022"
        │
        ▼
AnalyticsService.extract_structured_data(query, documents)
  LLM prompt: "Extract ALL numerical/tabular data relevant to the question"
  temperature=0, max_tokens=1500
  Returns: [{"year":2018,"state":"Bihar","value":6239}, ...]
  (LLM extracts structured rows from unstructured PDF text)

        │
        ▼
AnalyticsService.generate_chart_config(data, query)
  Pivot: group by x_key (year), spread series_key (state) as columns
  → [{year:2018, Bihar:6239, Maharashtra:425389}, ...]
  chart_config = {type:"line", xKey:"year", series:["Bihar","Maharashtra"]}

  Also generates SQL-like script for transparency:
  "SELECT year, state, value FROM documents
   WHERE state IN ('Bihar', 'Maharashtra')
   ORDER BY year, state;"

        │
        ▼
AnalyticsService.generate_explanation(query, data)
  GPT → 2-3 sentence summary of the extracted data
```

**Key insight:** This extracts structured data from **unstructured documents** (PDFs) on-the-fly — no pre-processing needed. The LLM acts as a dynamic schema extractor.

---

## 6. Vector Embeddings as a Data Layer

The embedding pipeline creates a **semantic data layer** on top of all documents:

```
Every chunk of every document → [1536-dimensional float vector]
Stored in:
  - Azure AI Search (HNSW index) — for fast approximate nearest neighbor search
  - Azure Table Storage (chunk_embeddings) — for backup/reprocessing

At query time:
  Query text → [1536 floats] → cosine similarity against all stored vectors
  → Returns semantically similar chunks (not just keyword matches)
```

This is essentially a **vector database** built on Azure AI Search — a modern data store purpose-built for semantic similarity search.

---

## 7. Data Storage Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    DATA STORAGE LAYERS                          │
└─────────────────────────────────────────────────────────────────┘

Azure Blob Storage
├── Container: documents        → raw files (PDF, CSV, Word, TXT)
├── Container: images           → image files (JPG, PNG)
├── Container: metadata         → extracted text + structured JSON
│     {doc_id}/text.txt
│     {doc_id}/structured_data.json
└── Container: chat-history     → {userId}/{sessionId}.json

Azure Table Storage
├── Table: documentsmetadata    → document metadata + status
│     PartitionKey = "documents"
│     RowKey       = UUID (doc_id)
│     Fields: filename, blob_url, text_url, sd_url, summary,
│             tags, status, schema_version, uploaded_by, temp
└── Table: ChatMessages         → chat history
      PartitionKey = userId
      RowKey       = ISO timestamp + counter
      Fields: message, role, sessionId, createdAt

Azure AI Search
└── Index: documents-index-v2   → vector + keyword search index
      Fields: id (chunk_id), doc_id, filename, chunk_index,
              content, summary, embedding[1536], blob_url, uploaded_by
      Algorithm: HNSW (Hierarchical Navigable Small World)
      Search: BM25 + vector + semantic reranking
```

---

## 8. Schema Versioning

```python
# table_service.py
SCHEMA_VERSION = 3   # v3 = dynamic header detection + clean column names

# Any stored record with schema_version < 3 is flagged for reprocessing
# POST /reprocess endpoint re-extracts + re-indexes stale documents
```

This is a data engineering pattern — schema evolution with version tracking and backfill capability.

---

## 9. What Would Attract a Data Team

Here is what is genuinely interesting from a data engineering perspective:

**1. Schema-agnostic ETL** — `cleaner.py` handles any CSV/Excel without hardcoded column names. Header detection, type coercion, null handling all automatic.

**2. LLM as a query planner (Text-to-Pandas)** — `query_engine.py` uses GPT to generate structured JSON execution plans against pandas DataFrames. No SQL database needed. Works on any dataset shape.

**3. LLM as a schema extractor** — `analytics_service.py` extracts structured rows from unstructured PDF text on-the-fly. Turns "The revenue in Bihar was ₹6,239 crore in 2018" into `{"year":2018,"state":"Bihar","value":6239}`.

**4. Hybrid search index** — Azure AI Search with HNSW vectors + BM25 + semantic reranking. A modern alternative to Elasticsearch for document retrieval.

**5. HyDE retrieval** — Hypothetical Document Embedding improves recall by embedding a generated answer instead of the raw question. A research-grade technique from the 2022 paper "Precise Zero-Shot Dense Retrieval without Relevance Labels."

**6. Multi-document structured data merge** — `_merge_structured_data()` merges DataFrames from multiple documents with a `_source` column, enabling cross-document aggregations.

**7. Contextual compression** — LLM-based passage extraction before generation. Reduces context window usage and improves answer precision.

**8. Dual storage for chat** — Table Storage for fast session listing + Blob Storage for full message content. Handles the 32KB Table row limit gracefully.

**9. Schema versioning + reprocessing** — `SCHEMA_VERSION = 3` with a `/reprocess` endpoint to re-extract and re-index stale documents when the extraction logic changes.

**10. Pivot + derived columns** — `execute_plan()` supports `derived_columns` (categorical splits like "Paid vs Unpaid") and `pivot` (A vs B comparisons) — data transformation operations typically done in dbt or pandas pipelines.

---

## 10. What Is NOT Present (Honest Assessment)

| Missing | What it would add |
|---|---|
| No batch ETL / scheduled pipeline | Airflow/Prefect for periodic re-ingestion |
| No data warehouse | Synapse/BigQuery for historical analytics at scale |
| No dbt | SQL transformation layer for business metrics |
| No streaming | Event-driven ingestion (Kafka/Event Hubs) |
| No data lineage | Tracking which source produced which insight |
| No data catalog | Searchable metadata registry |
| No SQL database | All structured data lives in Table Storage + in-memory pandas |
| No distributed compute | Single Azure Function — no Spark/Databricks |

The system is a **document intelligence platform**, not a data warehouse or analytics platform. The data engineering is sophisticated for its purpose (document ingestion + semantic search + on-demand analytics), but it is not designed for large-scale batch processing or BI workloads.
