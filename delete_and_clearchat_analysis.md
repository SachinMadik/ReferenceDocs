# Data Orchestration — Delete & Clear Chat: Complete Technical Analysis

---

## 1. Deleting a File (Document Delete)

### What triggers it
User clicks the **Delete** button on a document card (ContentManager → Cards view) or in the TabulatorFile table. The button calls `deleteDocument(id)` from `AzureApi.js`.

### Frontend Flow

```
User clicks Delete on a document card
        │
        ▼
deleteDocument(documentId)  [AzureApi.js]
  DELETE {VITE_AZURE_API_URL}/document/{documentId}
  Header: Ocp-Apim-Subscription-Key
        │
        ▼
  HTTP 200 → remove card from UI state
  HTTP 404 → treat as already deleted (no error thrown)
  HTTP 5xx → throw error
```

### Backend Flow — `DELETE /document/{id}`

**File:** `function_app.py` → `delete_document_endpoint(req)`
**Service:** `services/delete_service.py` → `delete_document(record_id)`

The backend performs a **cascade delete** — it removes the document from every Azure resource it was stored in, in a strict order:

```
DELETE /document/{record_id}
        │
        ▼
STEP 1 — Read metadata from Table Storage
  TableServiceClient.get_entity(PartitionKey="documents", RowKey=record_id)
  Reads: blob_url, text_url, structured_data_url, filename
  If not found → 404 returned immediately
        │
        ▼
STEP 2 — Delete raw file blob (Azure Blob Storage)
  BlobClient.from_blob_url(blob_url).delete_blob(delete_snapshots="include")
  Container: "documents" (PDFs, CSVs, Word) or "images" (JPG, PNG)
  If already gone → treated as success (idempotent)
        │
        ▼
STEP 3a — Delete extracted text blob (Azure Blob Storage)
  URL from text_url field → delete metadata/{record_id}/text.txt
  Fallback: if text_url missing → try path metadata/{record_id}/text.txt directly
        │
        ▼
STEP 3b — Delete structured data blob (Azure Blob Storage)
  URL from structured_data_url → delete metadata/{record_id}/structured_data.json
  Fallback: try path metadata/{record_id}/structured_data.json directly
        │
        ▼
STEP 4 — Delete from Azure AI Search index
  POST {AZURE_SEARCH_ENDPOINT}/indexes/documents-index-v2/docs/index
  Body: { "value": [{ "@search.action": "delete", "id": record_id }] }
  Removes ALL chunks indexed for this document
  HTTP 200/207 → success | HTTP 404 → already gone
        │
        ▼
STEP 5 — Delete Table Storage entity  ← ALWAYS LAST
  table.delete_entity(PartitionKey="documents", RowKey=record_id)
  This is the source of truth — only deleted after everything else
        │
        ▼
Return: { id, status:"deleted", details:{blob_deleted, search_deleted, ...} }
```

### Why this order matters

Table Storage is deleted **last** because it holds the `blob_url`, `text_url`, and `structured_data_url`. If the Table entity were deleted first and then a blob deletion failed, there would be no way to find and clean up the orphaned blobs. By reading metadata first and deleting Table last, every step has the information it needs.

### Fault Tolerance

Each step is isolated in its own try/except. A failure in blob deletion does **not** stop the search or table deletion. Failures are collected in `result.errors[]` and returned in the response. `result.success = True` as long as the Table entity is deleted (primary source of truth).

### What gets deleted

| Resource | What's removed |
|---|---|
| Azure Blob Storage (`documents`/`images`) | The original uploaded file |
| Azure Blob Storage (`metadata`) | `{record_id}/text.txt` — extracted text |
| Azure Blob Storage (`metadata`) | `{record_id}/structured_data.json` — CSV/Excel rows |
| Azure AI Search | All indexed chunks for this document (`doc_id = record_id`) |
| Azure Table Storage (`documentsmetadata`) | The metadata entity (RowKey = record_id) |

---

## 2. Clear Chat History — Two Different Scenarios

There are **two completely different "clear" actions** in the system. They do different things.

---

### Scenario A — SingleFileSathi "Clear Chat" button

**File:** `Pages/SingleFileSathi.jsx` → `clearChat()`

This clears the **temporary file upload** and the **chat session** for the Files Knowledge Bot.

```
User clicks "Clear Chat" in SingleFileSathi
        │
        ▼
clearChat()  [SingleFileSathi.jsx]
        │
        ├─ 1. cleanupSession(sessionId)  [AzureApi.js]
        │       POST /cleanup-session  { session_id: sessionId }
        │       Header: Ocp-Apim-Subscription-Key
        │
        ├─ 2. Generate new sessionId = crypto.randomUUID()
        │
        ├─ 3. sessionStorage.removeItem(sfsKey)  ← clears persisted state
        │
        ├─ 4. Reset all React state:
        │       messages     → [WELCOME_MSG]
        │       fileReady    → false
        │       fileName     → ""
        │       tempDocId    → null
        │       uploadProgress → 0
        │       history      → []
        │       input        → ""
        │       editingIndex → null
        │
        └─ 5. UI resets to initial "upload a file" state
```

**Backend — POST /cleanup-session** (`function_app.py` → `cleanup_session(req)`)

```
POST /cleanup-session  { session_id: "abc-123" }
        │
        ▼
STEP 1 — Delete all temp blobs in "documents" container
  container.list_blobs(name_starts_with="temp/abc-123/")
  For each blob → container.delete_blob(blob.name)
        │
        ▼
STEP 2 — Delete all temp blobs in "images" container
  Same prefix scan: "temp/abc-123/"
  For each blob → delete
        │
        ▼
STEP 3 — Delete Table Storage entities with session_id = "abc-123"
  table_svc.list_documents() → filter where doc["session_id"] == session_id
  For each matching entity → delete_service.delete_document(doc["id"])
  (This runs the full cascade delete per entity)
        │
        ▼
Return: { deleted_blobs: N, deleted_entities: M, errors: [] }
```

**What gets deleted:**

| Resource | What's removed |
|---|---|
| Azure Blob Storage (`documents`) | All blobs under `temp/{session_id}/` |
| Azure Blob Storage (`images`) | All blobs under `temp/{session_id}/` |
| Azure Table Storage | All entities where `session_id` matches |
| Azure AI Search | Chunks for each temp entity (via cascade delete) |

---

### Scenario B — InformationSage "Delete Chat Session" (trash icon in sidebar)

**File:** `Data-Orch-Components/ChatComponents/ChatHistorySidebar.jsx` → `confirmDelete()`

This deletes a **persistent chat session** (conversation history) from the sidebar.

```
User clicks trash icon on a session in ChatHistorySidebar
        │
        ▼
handleDelete(sessionId)
  → setDeleteModal(sessionId)  ← shows confirmation modal
        │
User clicks "Delete" in modal
        │
        ▼
confirmDelete()
  │
  ├─ 1. deleteChat(userId, sessionId)  [AzureApi.js]
  │       DELETE /chatSession/{sessionId}?userId={userId}
  │       Header: Ocp-Apim-Subscription-Key
  │
  ├─ 2. setSessions(prev => prev.filter(s => s.sessionId !== sessionId))
  │       ← removes session from sidebar list immediately
  │
  └─ 3. if activeSession === sessionId → onNewChat()
          ← starts a fresh empty chat
```

**Backend — DELETE /chatSession/{sessionId}** (`function_app.py` → `delete_chat_session_endpoint`)

```
DELETE /chatSession/{sessionId}?userId={userId}
        │
        ▼
delete_chat_session(user_id, session_id)  [chat_storage_service.py]
        │
        ├─ STEP 1 — Delete all Table Storage rows for this session
        │   table.query_entities(
        │     "PartitionKey eq '{userId}' and sessionId eq '{sessionId}'"
        │   )
        │   For each entity → table.delete_entity(PartitionKey, RowKey)
        │   (Each row = one chat message turn)
        │
        └─ STEP 2 — Delete the Blob Storage file for this session
            container.get_blob_client(
              "{userId}/{sessionId}.json"   ← full conversation JSON
            ).delete_blob()
            If not found → silently ignored (idempotent)
        │
        ▼
Return: { status: "deleted" }
```

**What gets deleted:**

| Resource | What's removed |
|---|---|
| Azure Table Storage (chat table) | All message rows where `PartitionKey=userId AND sessionId=sessionId` |
| Azure Blob Storage (chat container) | `{userId}/{sessionId}.json` — full conversation blob |

**Note:** This does NOT delete any uploaded documents. It only deletes the conversation history. The documents the user chatted about remain intact.

---

## 3. Summary — All Delete Operations

| Action | Triggered By | Endpoint | What's Deleted |
|---|---|---|---|
| Delete document | Cards/Table delete button | `DELETE /document/{id}` | File blob + text blob + structured_data blob + AI Search chunks + Table entity |
| Clear SingleFileSathi | "Clear Chat" button in SFS | `POST /cleanup-session` | All temp blobs for session + temp Table entities + their Search chunks |
| Delete chat session | Trash icon in InformationSage sidebar | `DELETE /chatSession/{id}` | Chat Table rows + chat Blob JSON — documents untouched |

---

## 4. Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    DELETE OPERATIONS                            │
└─────────────────────────────────────────────────────────────────┘

  ── A. DELETE DOCUMENT ──────────────────────────────────────────

  User clicks Delete on document card
    │
    ▼
  deleteDocument(id)  [AzureApi.js]
  DELETE /document/{id}
    │
    ▼
  delete_document(record_id)  [delete_service.py]
    │
    ├─ 1. Read Table entity → get blob_url, text_url, sd_url
    ├─ 2. Delete file blob  → documents/images container
    ├─ 3. Delete text blob  → metadata/{id}/text.txt
    ├─ 4. Delete sd blob    → metadata/{id}/structured_data.json
    ├─ 5. Delete AI Search  → POST /indexes/docs/index @search.action=delete
    └─ 6. Delete Table row  ← LAST (source of truth)
    │
    ▼
  { status:"deleted", details:{...} }
  UI removes card from list


  ── B. CLEAR SINGLEFILESATHI CHAT ───────────────────────────────

  User clicks "Clear Chat"
    │
    ▼
  cleanupSession(sessionId)  [AzureApi.js]
  POST /cleanup-session  { session_id }
    │
    ▼
  cleanup_session()  [function_app.py]
    │
    ├─ List blobs: documents/temp/{sessionId}/* → delete each
    ├─ List blobs: images/temp/{sessionId}/*    → delete each
    └─ Find Table entities where session_id matches
         → delete_document(entity.id) for each  [cascade]
    │
    ▼
  Frontend resets:
    new sessionId, clear sessionStorage,
    reset messages/fileReady/fileName/history


  ── C. DELETE CHAT SESSION (InformationSage) ────────────────────

  User clicks trash icon → confirmation modal → confirms
    │
    ▼
  deleteChat(userId, sessionId)  [AzureApi.js]
  DELETE /chatSession/{sessionId}?userId={userId}
    │
    ▼
  delete_chat_session(userId, sessionId)  [chat_storage_service.py]
    │
    ├─ Delete Table rows: PartitionKey=userId AND sessionId=sessionId
    └─ Delete Blob: {userId}/{sessionId}.json
    │
    ▼
  Frontend:
    remove session from sidebar list
    if was active → start new chat
```
