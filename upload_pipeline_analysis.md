# Data Orchestration — Upload Pipeline: Complete Technical Analysis

---

## 1. System Overview

Data Orchestration is a multi-tenant AI-powered document intelligence platform. Users authenticate via **demos-cloudthat** (Auth0), which passes identity to **do-frontend** (React SPA) via URL param. The frontend calls a **Python Azure Functions backend** through **Azure API Management (APIM)**.

---

## 2. Upload Pipeline — 9 Stages End-to-End

```
User selects file
      │
      ▼
[STAGE 1] Frontend Validation (DocumentUpload.jsx)
      │
      ▼
[STAGE 2] XHR POST /upload with progress (AzureApi.js)
      │
      ▼
[STAGE 3] Backend: Request + file type + size validation (function_app.py)
      │
      ├─── temp=true + image? ──► FAST PATH → BlobService.upload() → TableService.insert+mark_completed() → 201
      │
      ▼
[STAGE 4] BlobService.upload() → Azure Blob Storage
      │
      ▼
[STAGE 5] TableService.insert_entity(status="processing") → Azure Table Storage
      │
      ▼
[STAGE 6] extract_with_structured(file_bytes, filename) → extractor.py
      │   PDF   → Azure Document Intelligence OCR
      │   CSV   → pandas → text + structured_data {columns, rows}
      │   Excel → pandas + openpyxl → text + structured_data (multi-sheet)
      │   Word  → python-docx → paragraph text
      │   Image → Azure Document Intelligence OCR
      │   TXT   → raw UTF-8 decode
      │
      ▼
[STAGE 7] OpenAI Enrichment (openai_service.py)
      │   generate_summary(text)    → GPT → 3-4 line summary
      │   generate_tags(text)       → GPT → up to 10 key phrases
      │   merge user tags + AI tags (deduplicated)
      │   generate_embedding(text)  → text-embedding-3-small → [1536 floats]
      │
      ▼
[STAGE 8] Metadata Persistence
      │   BlobService.upload_text(doc_id, text)           → metadata/{doc_id}/text.txt
      │   BlobService.upload_structured_data(doc_id, sd)  → metadata/{doc_id}/structured_data.json
      │   TableService.update_ai_fields(summary, tags, text_url, sd_url) → status="completed"
      │
      ▼
[STAGE 9] Chunking + Search Indexing (chunking_service.py + search_service.py)
          chunk_text(text, doc_id, filename) → list of chunks (1200 tokens, 100 overlap)
          For each chunk:
            generate_embedding(chunk.text) → [1536 floats]
            index_document(doc_id, filename, content, embedding, ...) → Azure AI Search
            store_chunk_embedding(chunk_id, doc_id, embedding) → Table Storage
          
          → HTTP 201 { id, filename, blob_url, message }
```

---

## 3. Frontend Upload Flow

### Files & Components

| Component | File | Purpose |
|---|---|---|
| `DocumentUpload` | `UploadComponent/Document/DocumentUpload.jsx` | PDF, CSV, Excel, Word, TXT uploads |
| `ImageUpload` | `UploadComponent/Image/ImageUpload.jsx` | JPG, PNG, GIF, WebP, SVG uploads |
| `VideoUpload` | `UploadComponent/Video/VideoUpload.jsx` | MP4, AVI, MOV uploads |
| `ProgressBar` | `UploadComponent/ProgressBar.jsx` | Real-time upload % display |
| `uploadDocument()` | `config/AzureApi.js` | XHR POST with progress callback |
| `useUserEmail()` | `utils/useUserEmail.js` | Reads email from localStorage |
| `validateFileType()` | `utils/fileValidation.js` | Client-side extension check |

### DocumentUpload.jsx — Step by Step

1. User drops/selects file via `<input type="file">` or drag-and-drop
2. `handleMultipleFile()` — iterates files, checks extension against `documentextention[]`
3. `handleselectedchange()` — calls `validateFileType(file)` for client-side validation
4. User enters optional description + manual tags (Enter key adds tag chips)
5. Submit → `getUpload()` called
6. `getUpload()` calls `uploadDocument(file, description, tags, onProgress, {uploaded_by: userEmail})`
7. `ProgressBar` updates via `xhr.upload.onprogress` callback
8. HTTP 201 → success modal, fields cleared, `onUploadComplete()` called
9. HTTP 4xx/5xx → error shown inline

### AzureApi.js — uploadDocument()

```js
// Uses XHR (not fetch) when onProgress is provided — enables real-time progress

const formData = new FormData()
formData.append("file", file)
formData.append("filename", file.name)
formData.append("description", description)
formData.append("tags", tags)
formData.append("uploaded_by", userEmail)   // from localStorage
// For temp uploads:
formData.append("temp", "true")
formData.append("session_id", sessionId)

// Headers:
"Ocp-Apim-Subscription-Key": VITE_APIM_SUBSCRIPTION_KEY

// Endpoint: POST {VITE_AZURE_API_URL}/upload
// Success:  201 → { id, filename, blob_url, message }
// Errors:   400 (bad file), 409 (duplicate), 413 (too large), 422 (no text), 500
```

---

## 4. Backend — POST /upload (function_app.py)

**Decorator:** `@app.route(route="upload", methods=["POST"])`  
**Timeout:** 10 minutes (host.json)  
**Auth:** JWT Bearer (HS256) → fallback to `uploaded_by` form field

### 4.1 Allowed File Types

| Category | Extensions | MIME Types |
|---|---|---|
| Images | jpg, jpeg, png, gif, svg, webp | image/jpeg, image/png, image/gif, image/svg+xml, image/webp |
| PDF | pdf | application/pdf |
| Data | csv | text/csv, application/csv, text/plain |
| Excel | xls, xlsx | application/vnd.ms-excel, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet |
| Word | doc, docx | application/msword, application/vnd.openxmlformats-officedocument.wordprocessingml.document |
| Text | txt | text/plain |

### 4.2 Fast Path (Temp Images)

When `temp=true` AND extension is `jpg/jpeg/png/gif/webp`:
- Skips OCR, embedding, AI Search indexing entirely
- Blob stored at `temp/{session_id}/{uuid}_{filename}`
- Table record created and immediately marked `completed`
- Used by SingleFileSathi and ChatInfoSage for vision analysis

---

## 5. Service Files — Detailed Breakdown

### 5.1 BlobService (`services/blob_service.py`)

**Library:** `azure-storage-blob==12.23.1`  
**Client:** `BlobServiceClient.from_connection_string(AZURE_STORAGE_CONNECTION_STRING)`

| Container | Contents | Blob Path |
|---|---|---|
| `documents` | All non-image files | `{uuid}_{filename}` |
| `images` | JPG, JPEG, PNG files | `{uuid}_{filename}` |
| `metadata` | Extracted text + structured JSON | `{doc_id}/text.txt`, `{doc_id}/structured_data.json` |

**Methods called during upload:**

| Method | Purpose |
|---|---|
| `upload(filename, data, content_type, blob_name)` | Uploads raw bytes, routes images to `images` container |
| `upload_text(doc_id, text)` | Stores extracted text as UTF-8 blob |
| `upload_structured_data(doc_id, data)` | Stores structured JSON blob |
| `generate_sas_url(blob_url, expiry_hours=1)` | Generates time-limited SAS URL for download |

---

### 5.2 TableService (`services/table_service.py`)

**Library:** `azure-data-tables==12.5.0`  
**Table:** `documentsmetadata`  
**PartitionKey:** `"documents"` (fixed)  
**RowKey:** UUID (= document ID)

**Entity schema:**

| Field | Type | Description |
|---|---|---|
| `RowKey` | str | UUID — document ID |
| `filename` | str | Original filename |
| `blob_url` | str | File URL in Blob Storage |
| `description` | str | User description (max 500 chars) |
| `tags` | str | Merged user + AI tags (max 500 chars) |
| `summary` | str | AI summary inline (max 2000 chars) |
| `text_url` | str | URL → metadata/{id}/text.txt |
| `structured_data_url` | str | URL → metadata/{id}/structured_data.json |
| `status` | str | `"processing"` → `"completed"` |
| `schema_version` | int | Currently 3 |
| `created_at` | str | ISO 8601 timestamp |
| `temp` | bool | True for ephemeral uploads |
| `session_id` | str | Session ID for temp uploads |
| `uploaded_by` | str | User email — per-user isolation |

**Methods called during upload:**

| Method | When | Purpose |
|---|---|---|
| `insert_entity()` | After blob upload | Creates record, status=`"processing"` |
| `mark_completed()` | Fast path only | Immediately sets status=`"completed"` |
| `find_by_filename()` | Before upload | Duplicate check → 409 if exists |
| `update_ai_fields()` | After AI enrichment | Stores summary, tags, URLs, status=`"completed"` |
| `store_chunk_embedding()` | Per chunk | Stores chunk_id + doc_id + embedding |

---

### 5.3 Extractor (`services/extractor.py`)

**Public API:** `extract_with_structured(file_bytes, filename) → (text, structured_data | None)`

| File Type | Library | Method | Output |
|---|---|---|---|
| PDF | `azure-ai-formrecognizer==3.3.3` (primary), `PyPDF2==3.0.1` (fallback), `pdfplumber==0.11.4` (fallback) | `_extract_pdf_text()` → `_ocr()` | Plain text |
| CSV | `pandas==2.2.3` + `cleaner.read_csv_clean()` | `_csv_to_text_and_struct()` | text + `{columns, rows}` |
| Excel | `pandas==2.2.3` + `openpyxl==3.1.5` | `_excel_to_text_and_struct()` | text + `{columns, rows, sheets}` |
| Word (.docx) | `python-docx==1.1.2` | `_docx_to_text()` | Plain text (paragraphs) |
| Image | `azure-ai-formrecognizer==3.3.3` + `Pillow==10.4.0` | `_ocr()` | OCR text (may be empty) |
| TXT | built-in | `_txt_to_text()` | Raw UTF-8 |

**PDF extraction waterfall:**
1. Azure Document Intelligence (`prebuilt-read` model) — handles scanned/image PDFs
2. PyPDF2 — fast native text layer
3. pdfplumber — robust fallback
4. If all fail and text < 50 chars → returns whatever was extracted

**Minimum text rule:** If extracted text < 10 chars for non-image files → HTTP 422 returned. Images with no OCR text fall back to `"Image file: {filename}"`.

---

### 5.4 ChunkingService (`services/chunking_service.py`)

**Algorithm:** Sentence-boundary splitting with overlap

| Parameter | Value | Chars |
|---|---|---|
| Chunk size | 1200 tokens | ~4800 chars |
| Overlap | 100 tokens | ~400 chars |
| Split on | `(?<=[.!?])\s+` (sentence boundaries) | — |

**Output per chunk:**
```python
{
    "chunk_id":       "{doc_id}_chunk_{idx}",
    "doc_id":         doc_id,
    "filename":       filename,
    "chunk_index":    idx,
    "text":           "...",
    "token_estimate": len(text) // 4
}
```

---

### 5.5 OpenAIService (`services/openai_service.py`)

**Library:** `openai==1.51.0`  
**Client:** `AzureOpenAI(api_key, api_version, azure_endpoint)`  
**Chat model:** `gpt-4.1-mini` (env: `AZURE_OPENAI_DEPLOYMENT_NAME`)  
**Embedding model:** `text-embedding-3-small` (env: `AZURE_OPENAI_EMBEDDING_DEPLOYMENT`)  
**API version:** `2025-01-01-preview`

| Function | Model | Prompt | Output |
|---|---|---|---|
| `generate_summary(text)` | gpt-4.1-mini | "Summarize in 3-4 concise lines" | str (max 150 tokens) |
| `generate_tags(text)` | gpt-4.1-mini | "Extract up to 10 key topics, comma-separated" | str |
| `generate_embedding(text)` | text-embedding-3-small | text[:8000] | list[float] — 1536 dims |

**Caching:** `generate_embedding()` uses an in-memory MD5-keyed dict to avoid duplicate API calls for identical text within the same function invocation.

---

### 5.6 SearchService (`services/search_service.py`)

**Library:** `azure-search-documents==11.6.0`  
**Index:** `documents-index-v2`  
**Algorithm:** HNSW (Hierarchical Navigable Small World) vector search

**Index schema:**

| Field | Type | Purpose |
|---|---|---|
| `id` | String (key) | Chunk ID |
| `doc_id` | String (filterable) | Parent document ID |
| `filename` | String (searchable, filterable) | Filename for BM25 |
| `chunk_index` | Int32 | Chunk position |
| `content` | String (searchable) | Chunk text for BM25 + semantic |
| `summary` | String (searchable) | Document summary |
| `embedding` | Collection(Single) — 1536 dims | Vector for HNSW search |
| `blob_url` | String | File URL |
| `uploaded_by` | String (filterable) | Per-user isolation filter |

**`index_document()` call during upload:**
```python
index_document(
    doc_id      = record_id,
    filename    = filename,
    content     = chunk["text"],
    summary     = summary,
    tags        = tags_list,
    blob_url    = blob_url,
    embedding   = chunk_embedding,   # [1536 floats]
    chunk_index = chunk["chunk_index"],
    chunk_id    = chunk["chunk_id"],
    uploaded_by = uploaded_by,
)
```

---

### 5.7 Config (`services/config.py`)

```python
require_env(var)      # raises EnvironmentError if missing
get_env(var, default) # returns default if missing
```

All services import from here — no scattered `os.environ` calls.

---

## 6. Azure Resources Used in Upload

| Azure Resource | SDK / Library | Used For |
|---|---|---|
| Azure Blob Storage | `azure-storage-blob==12.23.1` | Store raw files + extracted text + structured JSON |
| Azure Table Storage | `azure-data-tables==12.5.0` | Document metadata, chunk embeddings |
| Azure Document Intelligence | `azure-ai-formrecognizer==3.3.3` | OCR for PDF and images (`prebuilt-read` model) |
| Azure OpenAI (GPT) | `openai==1.51.0` | Summary generation, tag extraction |
| Azure OpenAI (Embeddings) | `openai==1.51.0` | text-embedding-3-small → 1536-dim vectors |
| Azure AI Search | `azure-search-documents==11.6.0` | HNSW vector index for RAG retrieval |
| Azure API Management | HTTP header auth | Subscription key validation, rate limiting |
| Azure Functions v2 | `azure-functions==1.19.0` | Serverless Python runtime |

---

## 7. Python Libraries — Complete List

| Library | Version | Purpose |
|---|---|---|
| `azure-functions` | 1.19.0 | Azure Functions runtime |
| `azure-storage-blob` | 12.23.1 | Blob Storage SDK |
| `azure-data-tables` | 12.5.0 | Table Storage SDK |
| `azure-ai-formrecognizer` | 3.3.3 | Document Intelligence OCR |
| `azure-search-documents` | 11.6.0 | AI Search SDK |
| `azure-core` | 1.32.0 | Azure SDK core |
| `openai` | 1.51.0 | Azure OpenAI (GPT + embeddings) |
| `pandas` | 2.2.3 | CSV/Excel parsing, DataFrame operations |
| `numpy` | 2.2.6 | Numeric types (NaN handling) |
| `openpyxl` | 3.1.5 | Excel file reading |
| `python-docx` | 1.1.2 | Word document text extraction |
| `Pillow` | 10.4.0 | Image metadata extraction |
| `PyPDF2` | 3.0.1 | PDF text layer extraction (fallback) |
| `pdfplumber` | 0.11.4 | PDF text extraction (fallback 2) |
| `PyJWT` | 2.8.0 | JWT decode for auth header |
| `bcrypt` | 4.1.3 | Password hashing (register/login) |
| `requests` | 2.31.0 | HTTP calls (image search) |
| `httpx` | 0.27.2 | Async HTTP |
| `pydantic` | 2.9.2 | Data validation |

---

## 8. Environment Variables Required

| Variable | Used By | Purpose |
|---|---|---|
| `AZURE_STORAGE_CONNECTION_STRING` | BlobService, TableService | Connect to Storage Account |
| `AZURE_OPENAI_API_KEY` | OpenAIService | Authenticate to Azure OpenAI |
| `AZURE_OPENAI_ENDPOINT` | OpenAIService | Azure OpenAI endpoint URL |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | OpenAIService | GPT model deployment (default: gpt-4.1-mini) |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT` | OpenAIService | Embedding model (default: text-embedding-3-small) |
| `DOC_INTELLIGENCE_ENDPOINT` | Extractor | Azure Document Intelligence endpoint |
| `DOC_INTELLIGENCE_KEY` | Extractor | Azure Document Intelligence key |
| `AZURE_SEARCH_ENDPOINT` | SearchService | Azure AI Search endpoint |
| `AZURE_SEARCH_KEY` | SearchService | Azure AI Search admin key |
| `MAX_UPLOAD_MB` | function_app.py | Max file size (default: 50) |
| `JWT_SECRET` | function_app.py | JWT signing secret |

---

## 9. ASCII Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         UPLOAD PIPELINE FLOW                                │
└─────────────────────────────────────────────────────────────────────────────┘

  BROWSER (do-frontend)
  ┌──────────────────────────────────────────────────────┐
  │  ContentManager.jsx / SingleFileSathi.jsx            │
  │    └─ DocumentUpload.jsx                             │
  │         ├─ validateFileType()  [fileValidation.js]   │
  │         ├─ useUserEmail()      [localStorage email]  │
  │         └─ uploadDocument()   [AzureApi.js]          │
  │              └─ XHR POST /upload                     │
  │                   FormData: file, filename,          │
  │                   description, tags, uploaded_by,    │
  │                   [temp, session_id]                 │
  │                   Header: Ocp-Apim-Subscription-Key  │
  └──────────────────────────────────────────────────────┘
                          │
                          ▼
  AZURE API MANAGEMENT (APIM)
  ┌──────────────────────────────────────────────────────┐
  │  Validates Ocp-Apim-Subscription-Key                 │
  │  Routes to Function App backend                      │
  └──────────────────────────────────────────────────────┘
                          │
                          ▼
  AZURE FUNCTION APP (function_app.py)
  ┌──────────────────────────────────────────────────────┐
  │  upload() — POST /upload                             │
  │                                                      │
  │  1. Parse request (file, form fields)                │
  │  2. Extract identity (JWT → form fallback)           │
  │  3. Validate: extension + MIME + size (≤50MB)        │
  │  4. Duplicate check → 409 if exists                  │
  │                                                      │
  │  ┌─ temp=true + image? ──────────────────────────┐   │
  │  │  FAST PATH:                                   │   │
  │  │  BlobService.upload(temp/{sid}/{uuid}_file)   │   │
  │  │  TableService.insert_entity(temp=True)        │   │
  │  │  TableService.mark_completed()                │   │
  │  │  → 201                                        │   │
  │  └───────────────────────────────────────────────┘   │
  │                                                      │
  │  FULL PATH:                                          │
  │  ┌────────────────────────────────────────────────┐  │
  │  │ BlobService.upload()                           │  │
  │  │   → Azure Blob Storage (documents/images)      │  │
  │  │                                                │  │
  │  │ TableService.insert_entity(status=processing)  │  │
  │  │   → Azure Table Storage (documentsmetadata)    │  │
  │  │                                                │  │
  │  │ extract_with_structured(bytes, filename)       │  │
  │  │   PDF   → Document Intelligence OCR            │  │
  │  │   CSV   → pandas → text + {columns,rows}       │  │
  │  │   Excel → pandas+openpyxl → text + struct      │  │
  │  │   Word  → python-docx → paragraphs             │  │
  │  │   Image → Document Intelligence OCR            │  │
  │  │   TXT   → UTF-8 decode                         │  │
  │  │                                                │  │
  │  │ generate_summary(text)  → GPT → summary        │  │
  │  │ generate_tags(text)     → GPT → tags           │  │
  │  │ merge user_tags + ai_tags (deduplicated)        │  │
  │  │ generate_embedding(text) → text-embed-3-small  │  │
  │  │   → [1536 floats]                              │  │
  │  │                                                │  │
  │  │ BlobService.upload_text(doc_id, text)          │  │
  │  │   → metadata/{doc_id}/text.txt                 │  │
  │  │ BlobService.upload_structured_data(doc_id, sd) │  │
  │  │   → metadata/{doc_id}/structured_data.json     │  │
  │  │ TableService.update_ai_fields(...)             │  │
  │  │   → status = "completed"                       │  │
  │  │                                                │  │
  │  │ chunk_text(text, doc_id, filename)             │  │
  │  │   → N chunks (1200 tokens, 100 overlap)        │  │
  │  │                                                │  │
  │  │ FOR EACH CHUNK:                                │  │
  │  │   generate_embedding(chunk.text) → [1536]      │  │
  │  │   index_document(...)                          │  │
  │  │     → Azure AI Search (HNSW vector index)      │  │
  │  │   store_chunk_embedding(chunk_id, doc_id, emb) │  │
  │  │     → Azure Table Storage                      │  │
  │  └────────────────────────────────────────────────┘  │
  │                                                      │
  │  → 201 { id, filename, blob_url, message }           │
  └──────────────────────────────────────────────────────┘
                          │
                          ▼
  BROWSER — ProgressBar reaches 100%, success modal shown
```

---

## 10. Key Design Decisions

| Decision | Rationale |
|---|---|
| XHR instead of fetch for upload | `xhr.upload.onprogress` enables real-time progress — fetch has no equivalent |
| Dual storage (Blob + Table) for text | Table Storage has 32KB row limit; large text goes to Blob, URL stored in Table |
| PDF extraction waterfall (DI → PyPDF2 → pdfplumber) | Handles both scanned (image) PDFs and native text-layer PDFs |
| Fast path for temp images | Vision analysis reads blob directly — OCR/embedding are wasteful for ephemeral files |
| Duplicate check before upload | Prevents re-indexing same file, avoids wasted OpenAI API calls |
| Sentence-boundary chunking with overlap | Preserves semantic context at chunk boundaries; overlap prevents answer truncation |
| In-memory embedding cache (MD5 key) | Avoids duplicate API calls when same text appears in multiple chunks |
| uploaded_by filter on all queries | Per-user document isolation without a separate auth layer |
| HNSW algorithm in AI Search | Approximate nearest-neighbor — fast vector search at scale |
| temperature=0 for tags/summary | Deterministic, consistent metadata generation |
