# VyaparSetu — Codebase Analysis Report

**Date:** 2026-12-01
**Scope:** The whole repository (`E:/VparSetu` git root → `paytm-vyaparsetu/` backend, frontend, docs, deploy) plus the whitepaper `VyaparSetu_Product_and_Technical_Report.pdf`.
**Commit analysed:** `20d1c7d` (branch `main`, clean working tree)

---

## 0. How this report was produced (and its limits)

**What I did**
- Read every source file in `backend/` (API, services, repositories, workers, AI clients, migrations, tests, scripts) and `project/src/` (all pages, components, services, contexts), plus every file in `docs/`, the README and the PDF whitepaper.
- Ran static checks: `tsc --noEmit` (frontend), `eslint .` (frontend), `vite build` (frontend), `pytest --collect-only` (backend).
- Ran only the backend tests that don't touch the database (23 tests).
- Wrote an offline verification script (no DB writes, no network) that reproduced 11 suspected bugs. Results are in Appendix A.

**What I did NOT do**
- I did **not** run the backend server end-to-end or click through the UI against it.
- I did **not** run the DB-backed tests. There is no test database. `tests/` connects to the `DATABASE_URL` in `backend/.env`, which points at the live Supabase instance (`aws-0-ap-south-1.pooler.supabase.com`), and those tests insert rows. I didn't want to write to your cloud DB without asking.
- I did not measure latency, so the "<1.5 s" / "sub-second" claims are neither confirmed nor refuted here.
- Note: `extraction/tests/test_extraction.py` turned out to call the **live Groq API** (it isn't mocked). Running it made 3 small LLM calls on your key.

Severity labels used below:
- **Broken:** verified to crash or give the wrong result.
- **High:** data correctness or security problem that would matter in real use.
- **Medium:** wrong behaviour in edge cases, misleading UI, or a scalability trap.
- **Low:** code quality, dead code, cosmetic.

---

## 1. Executive summary

VyaparSetu is a **working hackathon-stage prototype**. The three core pipelines are implemented and wired from React → FastAPI → PostgreSQL:

1. **Voice credit (Khata):** Sarvam STT → Groq LLM extraction → confidence gate → atomic ledger + outbox write → Sarvam TTS.
2. **Challan digitisation:** Pillow → Google Vision OCR → Groq LLM (text-only) → review → DB write with rate-spike audit → simulated payout.
3. **Conversational Q&A ("Munimji"):** a Groq tool-calling agent over 7 deterministic SQL tools, with Sarvam TTS for the spoken answer.

The backend code is reasonably structured: routes → services → repositories, a central error envelope, and an outbox table with an in-process worker. Schema migrations are consistent with the ORM models at head.

It is **not production-ready**, and several things are broken or misrepresented:

- **Authentication is mocked end-to-end.** The session token is literally `mock_tok_<merchant_id>`, any password logs in, and most endpoints take `merchant_id` from the request body or query string. Anyone who can reach the API can read or modify any merchant's data, including recording payments through an unauthenticated webhook.
- **The HITL "medium confidence" flow exists only in the backend.** The React UI never calls `/voice/confirm-credit`, and it shows **"Credit Recorded"** even when nothing was written (`NEEDS_CONFIRMATION` or `FAILED_RETRY`).
- **Q&A answers are cached for 24 h by question text**, so "Suresh ka kitna baaki hai?" keeps returning the old balance after new entries.
- **Four verified crash bugs** produce HTTP 500s:
  - references to non-existent `ErrorCode` members (2 places);
  - a removed `cognee_dataset` column still used in `/internal/alerts/system-error`;
  - `get_customer_transactions` always fails when no date range is given.
- **Three verified logic bugs:**
  - `LAST_MONTH` spans two months;
  - PDF uploads are accepted by the UI but crash the backend;
  - a FAILED payout is shown as success on the Challans page.
- **The "vision" model never sees the image.** Challan extraction is a text-only LLM over OCR output, and the audit table records the wrong model name.
- **`groq` is missing from `requirements.txt`.** A fresh install fails on import.
- **Deployment artefacts are empty.** All Dockerfiles, `nginx.conf` and deploy scripts are 0 bytes, and `docker-compose.yml` only starts Postgres.
- **Docs and whitepaper are out of sync with the code** in several concrete ways (Section 8).

None of these are hard to fix. Section 10 gives a prioritised list.

---

## 2. Where the project is right now (state assessment)

### 2.1 Timeline reconstructed from git history

| Date (2026) | Milestone |
|---|---|
| Sep 18 | Initial schema (10 tables), Alembic, FastAPI skeleton |
| Sep 19 | n8n webhooks + Cognee graph RAG wired; Render/Vercel deploy fixes |
| Sep 28–29 | **Cognee removed** ("removed cognee entirely"); v2 architecture doc |
| Sep 30 | Grounded Q&A via SQL tools; multi-turn agent loop |
| Oct 3 | Challan pipeline fixes; "ACID prop" in voice pipeline |
| Oct 5 | **n8n removed** (native workers); HITL token flow; per-merchant language; migrations |
| Oct 6 | Migration to Supabase cloud DB; spoken Q&A answers in UI |
| Nov 24 | Whitepaper PDF added (repo root) |

### 2.2 Feature status matrix

Statuses are based on code reading plus the checks in Appendix A. "Wired" means the frontend calls the backend and the backend path exists; I did not live-test those paths.

| Feature | Backend | Frontend | Status |
|---|---|---|---|
| Merchant signup | ✅ `POST /merchants` | ✅ AuthModal | Wired. Password is collected but never stored. |
| Merchant login | ⚠️ any password accepted | ✅ | **Mock auth** |
| Voice credit, high confidence (≥0.75) | ✅ atomic write + TTS | ✅ VoiceRecorder | Wired |
| Voice credit, medium confidence (HITL) | ✅ JWT token + `/confirm-credit` | ❌ not implemented | **Broken UX**: the UI shows "Credit Recorded" |
| Voice credit, low confidence / failure | ✅ returns `FAILED_RETRY` | ❌ shown as success | **Broken UX** |
| Manual payment recording | ✅ `/ledger/record-payment` | ✅ Customers modal | Wired. Backend 500s on amount ≤ 0, but the UI guards against it. |
| Customer list / balances | ✅ `/query/customers` | ✅ | Wired (N+1 queries) |
| Transactions list | ✅ `/query/recent-transactions` | ✅ | Wired |
| Dashboard KPIs | ✅ `/query/daily-summary` | ⚠️ | Mislabelled metrics (see §7, M-6) |
| Challan extract | ⚠️ text-only LLM | ✅ | Wired. PDF crashes it. |
| Challan confirm + rate-spike alerts | ✅ | ⚠️ no error handling | Wired |
| Challan "Edit Details" | ❌ | ❌ button has no handler | **Not implemented** |
| Vendor payout | ⚠️ simulated UTR, fixed ₹5,200 "balance" | ⚠️ | **Simulated**. Challans page shows a FAILED payout as success. |
| Settlements history / retry | ✅ | ✅ | Wired (this page handles FAILED correctly) |
| Q&A text | ✅ agent + 7 tools | ✅ Insights | Wired. Stale cache; two tool bugs. |
| Q&A voice (STT → answer → TTS) | ✅ | ✅ | Wired. TTS is always Hindi. |
| Alerts list | ✅ `/alerts` (Bearer) | ✅ | Wired |
| Mark alert read | ⚠️ 500 if alert missing | ❌ `apiClient.patch` doesn't exist | **Broken** |
| WhatsApp payment links / alerts | ⚠️ log lines only | — | **Mocked** (no provider integration) |
| Outbox worker | ✅ in-process loop every 15 s | — | Works for a single process. Failures are never retried (see H-6). |
| Settings / profile save | ❌ | ⚠️ button shows "Profile Updated" | **Not implemented** (UI-only) |
| Automation page | — | static cards, mentions n8n | **Static / outdated** |
| "Recent Discoveries" insights | — | hard-coded numbers | **Static** |
| Header search box | — | input with no handler | **Not implemented** |
| Docker / nginx deployment | ❌ all files 0 bytes | — | **Missing** |
| Mock Paytm gateway (`mock_services/`) | exists | — | **Unused** by the backend (only by its own test) |

---

## 3. Architecture (as actually built)

### 3.1 Component diagram

```mermaid
flowchart LR
    subgraph Browser["React 18 + Vite SPA (project/)"]
        UI[Pages: Dashboard, Customers, Transactions,<br/>Challans, Settlements, Insights, Notifications]
        LS[(localStorage<br/>merchantId + mock token)]
        UI --- LS
    end

    subgraph API["FastAPI app (backend/main.py) — single process"]
        MW[Request-ID middleware + CORS]
        R1[/merchants/]
        R2[/voice/]
        R3[/query/]
        R4[/challan/]
        R5[/ledger/ & /payments/]
        R6[/alerts/]
        R7[/internal/ — X-Internal-Token/]
        SVC[services/*<br/>voice, challan, ledger, query, payment, alert]
        REPO[db/repositories/*]
        QA[core/llm_client.py<br/>tool-calling agent<br/>+ services/qa_tools.py]
        W[workers/outbox_worker.py<br/>asyncio loop, 15s]
        PW[workers/payout_worker.py<br/>simulated UTR]
    end

    subgraph Ext["External services"]
        SARVAM[Sarvam AI<br/>STT saaras:v3 / TTS bulbul:v3]
        GROQ[Groq<br/>openai/gpt-oss-120b<br/>qwen/qwen3.8-27b]
        GV[Google Cloud Vision<br/>DOCUMENT_TEXT_DETECTION]
    end

    PG[(Supabase PostgreSQL<br/>+ pg_trgm)]

    UI -- fetch JSON / multipart --> MW
    MW --> R1 & R2 & R3 & R4 & R5 & R6 & R7
    R1 & R2 & R4 & R5 & R6 & R7 --> SVC
    R3 --> QA
    SVC --> REPO --> PG
    QA --> PG
    R3 --> PG
    SVC --> SARVAM
    SVC --> GROQ
    SVC --> GV
    QA --> GROQ
    W --> PG
    R4 --> PW --> PG
```

### 3.2 Actual tech stack (versus what the docs say)

| Layer | Actually in code | Docs / whitepaper say |
|---|---|---|
| Voice extraction LLM | Groq `openai/gpt-oss-120b` (`extraction/client.py:42`) | "Groq Llama 3" / "Llama-3.1-8B" |
| Q&A LLM | Groq `openai/gpt-oss-120b`, up to 4 tool steps (`core/llm_client.py:51-57`) | "Single-hop", "Llama 3" |
| Challan LLM | Groq `qwen/qwen3.8-27b`, **text only**, image not sent (`vision/client.py:28-37`) | "Groq Vision" |
| Challan escalation (GPT-4o) | Code present but **commented out** (`vision/client.py:157-165`) | Tiered routing |
| STT / TTS | Sarvam `saaras:v3` (codemix) / `bulbul:v3`, speaker `ritu`, **always `hi-IN` for TTS** | Multilingual |
| DB | Supabase Postgres, sync SQLAlchemy 2.0, Alembic | ✅ matches |
| Background jobs | In-process `asyncio` outbox loop + FastAPI `BackgroundTasks` | ✅ matches (n8n removed) |
| Auth | `mock_tok_<merchant_id>` bearer, no verification | "multi-tenant isolation" |
| Deployment | `docker-compose.yml` = Postgres only; Dockerfiles/nginx empty | "Containerized production build" |

### 3.3 Backend layering

```
backend/
├── main.py              FastAPI app, lifespan (pg_trgm + outbox loop), CORS, routers
├── config.py            pydantic-settings; exits the process if required keys are missing
├── api/deps.py          get_db, request-id middleware, get_current_merchant (mock), verify_internal_token
├── api/routes/          merchants, voice, query, challan, ledger, payments, alerts, internal
├── services/            business logic (voice_service, challan_service, ledger_service,
│                         query_service, qa_tools, payment_service, alert_service)
├── db/                  models.py (12 tables), session.py, repositories/, migrations/ (4 revisions)
├── workers/             outbox_worker (loop), payout_worker (simulated), notification_worker (log-only)
├── sarvam/ extraction/ vision/   thin clients for external AI APIs
├── core/                ids, enums, errors, logging, llm_client (QA agent), auth (mock)
└── memory/              Cognee compatibility stubs (no-ops)
```

Empty modules: `api/routes/health.py`, `services/merchant_service.py`, `db/repositories/alerts_repo.py`, `ollama_engine_source.py`.

---

## 4. Data model

```mermaid
erDiagram
    merchants ||--o{ customers : has
    merchants ||--o{ distributors : has
    merchants ||--o{ ledger_transactions : has
    merchants ||--o{ invoices : has
    merchants ||--o{ outbox_events : emits
    merchants ||--o{ alerts : receives
    merchants ||--o{ insight_cache : caches
    merchants ||--o{ settlement_daily_rollups : has
    customers ||--o{ ledger_transactions : "CREDIT_ADDED / CREDIT_PAID"
    distributors ||--o{ invoices : bills
    invoices ||--o{ invoice_line_items : contains
    invoices ||--o{ invoice_packaging_adjustments : tracks
    invoices ||--o{ invoice_extraction_audit : audited_by
```

- **Balance model:** a customer's due is `SUM(CREDIT_ADDED) − SUM(CREDIT_PAID)`, computed on read. No balance column is stored, which is good because it can't drift.
- **IDs:** `prefix_` + 6 hex chars (`core/ids.py:8`), i.e. 16.7 M values per prefix. See M-8.
- **Identity resolution on write:** exact match on `lower(name)` (`customers_repo.py:7-14`). Trigram fuzzy matching is used **only on the Q&A read path** (`qa_tools.py:133-136`).
- **`settlement_daily_rollups`:** written only by the seed scripts. No runtime code populates it, so the Q&A tool `get_daily_operational_balance` returns zeros for real merchants.
- **Migrations:** the four Alembic revisions are linear and match `models.py` at head (`987590233a42` drops `cognee_dataset`).

---

## 5. API surface

| Endpoint | Auth | Used by UI | Notes |
|---|---|---|---|
| `POST /api/v1/merchants` | none | ✅ | Returns `mock_tok_<id>` |
| `POST /api/v1/merchants/login` | none | ✅ | **Any password works** |
| `GET /api/v1/merchants/{id}` | none | ✅ | Exposes the phone number of any merchant ID |
| `POST /api/v1/voice/log-credit-from-audio` | none (merchant_id in form) | ✅ | Main voice path |
| `POST /api/v1/voice/confirm-credit` | token (JWT) | ❌ | HITL confirm, never called by the UI |
| `POST /api/v1/voice/log-credit` | none | ❌ | Accepts **client-supplied confidence**, which bypasses the gate |
| `POST /api/v1/voice/transcribe` | none | ✅ (Insights) | |
| `POST /api/v1/query/ask` | none (merchant_id in body) | ✅ | Q&A agent |
| `GET /api/v1/query/customers`, `recent-transactions`, `daily-summary`, `settlements` | none (merchant_id in query) | ✅ | |
| `GET /api/v1/query/customer-due/{id}` | none | ❌ | Not scoped to a merchant |
| `POST /api/v1/challan/extract`, `confirm`, `settle` | none | ✅ | `settle` has no ownership check |
| `POST /api/v1/ledger/record-payment` | Bearer (mock) | ✅ | |
| `POST /api/v1/payments/mock-webhook` | **none** | ❌ | Records CREDIT_PAID for any merchant/customer |
| `GET /api/v1/alerts`, `PATCH /alerts/{id}/read` | Bearer (mock) | ✅ / ❌ | |
| `/api/v1/internal/*` | `X-Internal-Token` | ❌ | Legacy n8n callback surface |
| `GET\|POST /internal/memory/sync` | none | ❌ | Dummy, harmless |

---

## 6. Key flows (as implemented)

### 6.1 Voice credit with confidence gate

```mermaid
sequenceDiagram
    participant UI as VoiceRecorder.tsx
    participant API as /voice/log-credit-from-audio
    participant STT as Sarvam STT
    participant LLM as Groq extraction
    participant DB as Postgres
    participant TTS as Sarvam TTS

    UI->>API: multipart(merchant_id, audio.webm)
    API->>DB: load merchant (preferred_language)
    alt audio < 1000 bytes
        API-->>UI: {outcome: FAILED_RETRY}
    end
    API->>STT: transcribe(lang = override or preferred)
    API->>LLM: extract {customer_name, amount, items, confidence}
    alt missing name / amount<=0 / confidence < 0.40
        API-->>UI: {outcome: FAILED_RETRY}
    else 0.40 <= confidence < 0.75
        API-->>UI: {outcome: NEEDS_CONFIRMATION, confirmation_token (JWT, 5 min)}
        Note over UI: ❌ UI ignores outcome and shows "Credit Recorded"
    else confidence >= 0.75
        API->>DB: customer get_or_create + ledger txn + outbox event (one commit)
        API->>TTS: "<name> ji ke khate mein <amt> rupaye jod diye gaye hain." (hi-IN)
        API-->>UI: {outcome: CONFIRMED, new_balance, audio_b64}
    end
```

- The write path is atomic: one `commit()` covers the customer, the transaction and the outbox row, and errors roll back. It does **not** use savepoints, despite the README wording.
- `/voice/confirm-credit` replays the same write path from the JWT payload. The token is **not single-use** (H-5).

### 6.2 Challan: extract → confirm → settle

```mermaid
sequenceDiagram
    participant UI as Challans.tsx
    participant EX as /challan/extract
    participant GV as Google Vision OCR
    participant LLM as Groq (text-only)
    participant CF as /challan/confirm
    participant ST as /challan/settle
    participant DB as Postgres

    UI->>EX: image (or PDF → crash)
    EX->>EX: Pillow: EXIF rotate, contrast 1.5, resize ≤1600px
    EX->>GV: DOCUMENT_TEXT_DETECTION (errors swallowed → empty text)
    EX->>LLM: prompt + OCR text (image NOT sent)
    EX-->>UI: ChallanExtractionResult + raw tracking fields (no DB write)
    UI->>CF: same JSON back (no edit step)
    CF->>DB: distributor resolve/create, invoice, line items, packaging, audit
    CF->>DB: per-SKU last price → RATE_SPIKE alerts; INVOICE_CREATED outbox
    CF-->>UI: invoice_id, rate_alerts, settlement{5200 − paid_total}
    UI->>ST: invoice_id
    ST->>DB: amount > 10,000 → FAILED + alert / > available → 400 / else is_paid, fake UTR
    ST-->>UI: payout_status (Challans page ignores it)
```

### 6.3 Q&A agent ("Munimji")

```mermaid
flowchart TD
    Q[POST /query/ask {merchant_id, question}] --> H[sha256 of lowercased question]
    H --> C{insight_cache hit<br/>and not stale? TTL 24h}
    C -- yes --> RET[return cached answer + cached audio]
    C -- no --> A[Groq gpt-oss-120b with 7 tools, up to 4 steps]
    A -->|tool calls| T[qa_tools: customer due, customer txns, SKU price trend,<br/>supplier payout, supplier invoice, daily balance, all suppliers]
    T --> PG[(Postgres)]
    T --> A
    A --> CL[strip ₹, *, #, '- ']
    CL --> TTS[Sarvam TTS hi-IN, ≤480 chars]
    TTS --> SAVE[save answer + audio to insight_cache]
    SAVE --> RET2[return]
```

### 6.4 Outbox worker

- Started in the FastAPI lifespan, polling every 15 s. Each pass runs one DB session in a thread and processes up to 25 `PENDING` rows.
- `CREDIT_ADDED` → `send_whatsapp_payment_link` (logs a fake `paytm.me` link). Other event types are logged and marked `SYNCED`.
- Payout events are written directly as `SYNCED` by `payout_worker`.

---

## 7. Findings

### 7.1 Broken (verified)

| # | Issue | Location | Evidence / impact |
|---|---|---|---|
| **B-1** | `ErrorCode.NOT_FOUND` doesn't exist | `api/routes/alerts.py:35` | `AttributeError: NOT_FOUND` (Appendix A). Marking a non-existent or foreign alert read returns a 500 instead of a 404. |
| **B-2** | `ErrorCode.VALIDATION_ERROR` doesn't exist | `services/ledger_service.py:18` | `AttributeError`. `record-payment` and `mock-webhook` with amount ≤ 0 return a 500 instead of a 400. |
| **B-3** | `Merchant(cognee_dataset=…)` after the column was dropped | `api/routes/internal.py:281-287` | `TypeError: 'cognee_dataset' is an invalid keyword argument`. `/internal/alerts/system-error` 500s whenever the SYSTEM merchant doesn't exist yet. The same mistake breaks 7 test files and 3 scripts (§9). |
| **B-4** | `get_customer_transactions` crashes when `date_range` is omitted (it's optional in the schema) | `services/qa_tools.py:294, 317` | `args.date_range.value` on `None` → `AttributeError`, caught and returned as `INTERNAL_QUERY_ERROR`. "Suresh ki saari entries dikhao" fails unless the LLM happens to pass a range. When omitted, the query is also silently limited to TODAY. |
| **B-5** | `LAST_MONTH` covers two months | `services/qa_tools.py:52-63` | For 2026-12-15 the range is `2026-10-01 → 2026-12-01` (Oct + Nov). Totals for "last month" are inflated. |
| **B-6** | "Mark as Read" calls a method that doesn't exist | `project/src/pages/Notifications.tsx:37` | `apiClient` only has `get`/`post`. `tsc` error TS2339; at runtime a TypeError is caught and logged, so the button silently does nothing. |
| **B-7** | Voice UI shows "Credit Recorded" for every outcome | `project/src/components/features/VoiceRecorder.tsx:65-80` | `if (res.data)` is always true for the success envelope. `FAILED_RETRY` and `NEEDS_CONFIRMATION` render as recorded ("New balance: ₹undefined"). **The merchant believes a credit was saved when it wasn't.** The HITL confirm call is never made. |
| **B-8** | PDF upload accepted but crashes | `Challans.tsx:104` (`accept="image/*,.pdf"`) → `vision/preprocessor.py:18` | `UnidentifiedImageError`. This isn't an `AppException`, so it becomes a plain-text 500, and the frontend then fails on `response.json()`. |
| **B-9** | Challans page shows a FAILED payout as paid | `Challans.tsx:67-77` | Invoices over ₹10,000 return `payout_status: FAILED` inside a success envelope; `handlePayout` ignores it and shows "settlement initiated". (`Settlements.tsx` handles this correctly.) |
| **B-10** | `groq` package missing from requirements | `backend/requirements.txt`, root `requirements.txt` | `core/llm_client.py:5` and `extraction/client.py:4` import `groq`. It's installed in your venv (1.7.0), but a clean `pip install -r requirements.txt` gives `ModuleNotFoundError` at startup. |
| **B-11** | `.env.example` files fail startup | `backend/.env.example`, root `.env.example` | Neither contains `VOICE_CONFIRMATION_SECRET` (and the root one also lacks `GROQ_API_KEY`), both of which `config.py` requires; it calls `sys.exit(1)`. Both still list obsolete n8n/Cognee keys. |

### 7.2 High

| # | Issue | Location | Impact |
|---|---|---|---|
| **H-1** | **No real authentication / tenant isolation** | `api/deps.py:26-41`, `core/auth.py`, `merchants.py:68-85` | The token is `mock_tok_<merchant_id>` and the server just strips the prefix, so `Bearer mer_xyz` also works. Login accepts any password, and passwords aren't stored. Most routes ignore the header and trust `merchant_id` from the body or query. Anyone who can reach the API can read or modify any merchant's ledger, invoices and Q&A. This matters as soon as the backend is publicly reachable; CORS lists a Vercel origin, but CORS doesn't stop non-browser clients. |
| **H-2** | Unauthenticated payment write | `api/routes/payments.py:19-33` | `POST /payments/mock-webhook` records `CREDIT_PAID` for any merchant/customer pair with no signature or token. That's enough to zero out customer dues. |
| **H-3** | Q&A cache returns stale balances for 24 h | `services/query_service.py:16-31`, `insight_cache_repo.py:30` | The cache key is the question text only, with a 24 h TTL. After a new credit or payment, the same question returns the old number (and the old audio). Nothing invalidates it on ledger writes. For a balance product, this is the most visible correctness issue. |
| **H-4** | Challan "vision" stage never sees the image | `vision/client.py:28-37, 127` | The payload is only the prompt plus OCR text; `b64_image` is unused. Handwriting/format classification (`HANDWRITTEN_SCRAP`) is inferred from text alone, which `docs/phase_5_step_2_summary.md` already calls the "Blind LLM" issue. `model_used` is hard-coded to `"groq/llama-3.2-vision"`, so `invoice_extraction_audit` records the wrong model (actual: `qwen/qwen3.8-27b`). If Google Vision fails, the error is only logged (`ocr_grounding.py:67-70`) and the LLM gets an empty document. |
| **H-5** | HITL confirmation token is replayable | `services/voice_service.py:77-157` | The JWT has no nonce/jti and isn't marked as used. Calling `/confirm-credit` twice within 5 minutes writes two ledger entries. It's latent today because the UI never calls it, but it will bite as soon as the one-tap card is built. |
| **H-6** | Outbox marks failed notifications as delivered | `workers/notification_worker.py:24-26`, `outbox_worker.py:28, 43` | `send_whatsapp_payment_link` catches every exception and returns `{"status":"FAILED"}`. The worker ignores the return value and marks the event `SYNCED`, so the retry/`attempt_count` logic never triggers for real failures. Also, status `PROCESSING` is never set, so the stuck-event recovery (`outbox_worker.py:66-73`) is dead code. |
| **H-7** | Blocking I/O inside `async def` routes | `voice.py:43-57`, `challan.py:11-39`, `query.py:23-35` → `query_service.py:45`, `core/llm_client.py:94` | Sync `httpx` calls (Sarvam up to 30 s, Vision 45 s, Groq 90 s) and sync SQLAlchemy run directly on the event loop. One slow challan extraction freezes every other request on that worker. Making these plain `def` routes (FastAPI threadpool) or using `asyncio.to_thread` fixes it. |

### 7.3 Medium

| # | Issue | Location | Impact |
|---|---|---|---|
| M-1 | TTS is always Hindi | `sarvam/tts.py:37`; callers `voice_service.py:164, 312`, `query_service.py:45` | Merchants with `preferred_language = ta/bn/mr…` get Hindi audio. STT honours the language; TTS doesn't. |
| M-2 | Retry guidance is English text with no audio | `voice_service.py:220-246` | The whitepaper claims "localized spoken retry guidance"; the code returns `"Please repeat your entry."` with no TTS. |
| M-3 | `/voice/log-credit` bypasses the confidence gate | `api/routes/voice.py:25-40` | The client supplies `confidence` and the write is unconditional. Unused by the UI; it should be removed or protected. |
| M-4 | Challan confirm has no error handling or double-submit guard | `Challans.tsx:61-65` | No try/catch (unhandled rejection, no message) and the button isn't disabled, so a double click creates duplicate invoices. The backend has no idempotency key or duplicate-challan check either. |
| M-5 | Payout model is a demo constant | `challan_service.py:18-33`, `payout_worker.py:51-80` | "Available balance" = fixed ₹5,200 − **all-time** paid invoices. Once ₹5,200 has ever been paid out, every payout fails forever. The "Daily payout ceiling of 10,000" is actually a per-invoice cap. There's no row lock, so concurrent settles of the same invoice can both pass the `is_paid` check. `mock_services/mock_paytm` exists but isn't called. |
| M-6 | Dashboard KPIs are mislabelled | `Dashboard.tsx:27-37` | "Outstanding dues" = *today's* credits − *today's* payments, not total outstanding. "Transactions today" = length of the last-5 list (max 5). "Pending settlements" is hard-coded to 0. "Today" is the browser's **UTC** date, so IST users before 05:30 see yesterday. |
| M-7 | Timezone handling | `qa_tools.py:25-69`, `query.py:89` | Naive `datetime`s from server-local `date.today()` are compared against `timestamptz`; `func.date(created_at)` uses the DB session TZ (UTC on Supabase). "Today/yesterday" boundaries are off by 5.5 h for IST. |
| M-8 | Short random IDs will collide | `core/ids.py:8` | 6 hex chars gives 16.7 M values. In one table (e.g. `ledger_transactions`, shared by all merchants), the chance that some collision has happened is ~3 % at 1,000 rows and ~53 % at 5,000 rows. A collision is an `IntegrityError`, which surfaces as a 500. Using `uuid4().hex` or ≥12 chars removes it. |
| M-9 | Write-path customer dedup is exact-match only | `customers_repo.py:5-29` | "Suresh" and "Suresh Kumar" (or a slightly different transliteration) become two customers with split balances. Fuzzy matching only exists in Q&A. |
| M-10 | Missing merchant scoping on some reads/actions | `query.py:60-82` (`customer-due`), `challan_service.py:148-154` (`settle`) | Look up or settle by ID alone, for any merchant. (Overlaps with H-1.) |
| M-11 | Outbox isn't safe with multiple workers | `outbox_worker.py:76-78` | No `FOR UPDATE SKIP LOCKED`. With `uvicorn --workers N` or several instances, events get processed (and notifications "sent") multiple times. |
| M-12 | Hard-coded "insights" presented as real | `Insights.tsx:96-115` | "Amul pricing has increased 7.8%", "Outstanding credit +12%" are static strings, not computed. They're misleading in a demo or review. |
| M-13 | Vision response not defensively validated | `vision/client.py:140-171` | If the LLM returns `null` for `overall_confidence`/`total_payable` or omits a required field, comparisons or `ChallanExtractionResult(**…)` raise, giving an unenveloped 500. |

### 7.4 Low / code quality

- **L-1** QA answer cleanup `.replace("- ", "")` mangles text: `"500 - 200 = 300"` becomes `"500 200 = 300"` (`core/llm_client.py:70-76`).
- **L-2** N+1 queries: `/query/customers` runs 3 queries per customer, `/recent-transactions` runs 1 per row, and `get_all_suppliers_payment_overview` runs 1 per distributor. Fine at demo scale.
- **L-3** `status_filter` in `get_all_suppliers_payment_overview` is accepted but ignored (`qa_tools.py:567`).
- **L-4** ILIKE patterns aren't escaped (`%`/`_` in names) (`qa_tools.py:122, 161, 218`).
- **L-5** TTS audio (base64, often 100 KB+) is stored in `insight_cache.result` JSONB.
- **L-6** `VOICE_CONFIRMATION_SECRET` in your `.env` is 30 bytes; PyJWT warns that HS256 keys should be ≥ 32 bytes.
- **L-7** `payout_callback` with `FAILED` resets `is_paid=False` even on an already-paid invoice (`internal.py:182-184`).
- **L-8** The `SYSTEM_ERROR` alert renderer reads `details.workflow_name`/`error_message`, but the backend writes `workflow`/`error` (`Notifications.tsx:78-79` vs `internal.py:297-301`).
- **L-9** `apiClient.post` assumes every error body is JSON. Plain-text 500s become a confusing "Unexpected token" message (`apiClient.ts:42`).
- **L-10** Settings "Save Changes" only flips a UI flag; the address is hard-coded (`Settings.tsx:16, 32-36`).
- **L-11** `Settlements.tsx:45-46` reports every retry error as "insufficient balance".
- **L-12** The extracted `grayscale_bytes` is computed and never used (`vision/preprocessor.py:71-76`).
- **L-13** The logger is forced to DEBUG and full request/response payloads are logged (`core/logging.py:23`, many routes), including transcripts, phone numbers and whole challans. Fine for a demo, noisy and privacy-sensitive in prod.

---

## 8. Docs & whitepaper vs. code

The whitepaper (`VyaparSetu_Product_and_Technical_Report.pdf`) and the README describe several things that don't match the current code:

| Claim | Where | Reality in code |
|---|---|---|
| "Groq (Llama 3)" for extraction / Q&A | PDF §2, README | `openai/gpt-oss-120b` (extraction, Q&A), `qwen/qwen3.8-27b` (challan) |
| Medium confidence → "One-Tap Card on React UI" | PDF §2, §3.2 | Backend issues a token, but **no UI exists**; the UI says "Credit Recorded" (B-7) |
| Low confidence → "localized spoken retry guidance" | PDF §3.2 | English string, no audio (M-2) |
| "In-house number-to-Hindi-words converter (₹3,340 → teen hazaar…)" | PDF §3.1 | Removed in commit `decb9d5`; `format_inr_text` returns digits (`"3340"`) |
| "pg_trgm matches 'Suresh', 'Suresh ji', 'Sureshbhai' to the same customer" | PDF §3.1 | Only on the Q&A read path. The write path is exact-match (M-9); honorific stripping depends on the LLM prompt. |
| "Single-hop tool execution instead of multi-turn loops" | PDF §3.3 | The agent loop runs up to 4 tool steps plus a synthesis call (`llm_client.py:51-127`) |
| "Groq Vision structured extraction" | PDF §3.4, README | Text-only LLM over OCR; the image isn't sent (H-4) |
| "Zero dropped customer alerts" | PDF §2 | Notifications are log lines, and failures are marked SYNCED (H-6) |
| "Validated nested SQLAlchemy savepoints" / README "SQL savepoints" | PDF §6, README | Savepoints appear only in test fixtures; app code uses a single commit/rollback. That is atomic, but it isn't savepoints. |
| "Zero-network pytest… under 3 seconds… 15+ scenarios" | PDF §6 | Most tests need the live DB, 7 files are broken by `cognee_dataset`, and `test_extraction.py` calls live Groq and fails (§9) |
| "Containerized production build (FastAPI, Vite+Nginx, Postgres)" | PDF §6 | All Dockerfiles, `nginx.conf` and deploy scripts are **0 bytes**; compose runs Postgres only |
| "Multi-tenant isolation" | PDF §2 | Mock auth, `merchant_id` trusted from the client (H-1) |
| Intent router; Category-A queries "bypass the LLM completely" | `docs/vyaparsetu_architecture_v2.md` | Every question goes through the LLM agent |
| "Automation powered by n8n", Low-Balance alert, Error monitoring | `Automation.tsx` | n8n removed; `LOW_BALANCE` alerts are never created; static cards |

**Stale docs.** These describe removed systems (Cognee, n8n, `cognee_dataset`) as current: `vyaparsetu-master-schema.md`, `vyaparsetu-v2-architecture.md`, `phase_7a_completion_report.md`, `phase-6-e2e-working.md`, `END_TO_END_INTEGRATION_SUMMARY.md`, `PHASE_3C_SUMMARY.md`, `DATABASE_SEED_AND_RESET_GUIDE.md`, `SETUP_GUIDE.md` (n8n env block). `vyaparsetu_architecture_v2.md` is the closest to current but still names Llama-3.1-8B and an intent router that doesn't exist.

**Accurate docs.** `phase_5_step_2_summary.md` honestly documents the text-only ("blind LLM") challan limitation.

---

## 9. Tests, tooling and build health

| Check | Result |
|---|---|
| `tsc --noEmit -p tsconfig.app.json` | ❌ **3 errors**: `apiClient.patch` missing (Notifications.tsx:37); `failure_reason` / `payout_reference` not on the settle return type (Settlements.tsx:39, 41) |
| `eslint .` | ❌ **46 problems (40 errors, 6 warnings)**: mostly `no-explicit-any`, unused imports, missing hook deps |
| `vite build` | ✅ builds (444 KB JS, 138 KB gzip). Vite doesn't typecheck, so the TS errors above don't block the build. |
| `pytest --collect-only` | ✅ 69 tests collected |
| DB-free tests I ran (config, voice transcribe, vision, sarvam, extraction) | **21 passed, 2 failed**. The 2 failures are in `extraction/tests/test_extraction.py`: they call **live Groq** and assert outdated outputs (`"dahi"`, `"Suresh"`) while the current prompt translates items (`"curd"`) and lowercases names. |
| DB-backed tests | **Not run** (they write to the live Supabase DB). At least 7 files will fail at fixture setup with `TypeError` from `Merchant(cognee_dataset=…)`: `test_alert_dispatch`, `test_internal_outbox`, `test_merchant_onboarding_swap`, `test_payment_dispatch`, `test_reconciliation`, `test_record_payment`, `test_vendor_payout_swap`. |
| `conftest.py` | Empty. There's no shared fixture and no isolated test DB. |
| Scripts | `scripts/seed_sample.py`, `scripts/test_voice_e2e.py`, `scripts/test_challan_formal_e2e.py` still pass `cognee_dataset`, so they're broken. `scripts/seed_demo.py` (the one the README uses) handles this correctly. |
| Dependencies | `groq` missing (B-10). The root `requirements.txt` still pins `cognee==1.5.4`. Both files carry many unused heavy deps (`litellm`, `lancedb`, `fastapi-users`, `redis`, `instructor`, …). Frontend has an unused `@supabase/supabase-js`. |

---

## 10. Dead code and leftovers

- **Backend root:**
  - one-off scripts: `diagnostic.py`, `diagnostic2.py`, `verify_3b.py`, `verify_3c.py`, `get_test_data.py`, `test_qa.py`, `seed_data.py` (hard-coded `mer_e249b2`);
  - `ollama_engine_source.py` (empty).
- **Empty modules:** `api/routes/health.py`, `services/merchant_service.py`, `db/repositories/alerts_repo.py`.
- **Cognee stubs:** `memory/__init__.py`, plus `/internal/memory/sync` routes (twice: in the router and at root in `main.py`).
- **Legacy n8n callback surface** in `api/routes/internal.py` (outbox pending/stuck/callback, payout callback, provision-dataset).
- **Frontend dead code:**
  - `src/data/store.ts`, `src/data/merchants.ts`;
  - `src/services/voiceService.ts`, which is also wrong: it uses field `audio_file` (backend expects `audio`) and omits `extracted`;
  - the `Merchant.cognee_dataset` type.
- **`mock_services/mock_paytm`:** used only by its own test.
- **Empty deployment files:** `deploy/*` (6 files) and `docker-compose.override.yml` are empty.

---

## 11. Recommended fix order

**P0: correctness and trust (small changes)**
1. **VoiceRecorder:** branch on `res.data.outcome`. Show retry for `FAILED_RETRY`; show a confirm/discard card for `NEEDS_CONFIRMATION` that calls `/voice/confirm-credit` (B-7). Make the token single-use, e.g. a `jti` stored in a small table or on the outbox event (H-5).
2. **Q&A cache:** drop it for balance-type tools, or invalidate per merchant on every ledger/invoice write, or cut the TTL to seconds (H-3).
3. Fix the crashes: `ErrorCode.NOT_FOUND` / `VALIDATION_ERROR` (add the members) (B-1, B-2); remove `cognee_dataset` from `internal.py` (B-3); fix `date_range=None` and `LAST_MONTH` (B-4, B-5).
4. Add `apiClient.patch` (B-6). Handle `payout_status: FAILED` in `Challans.tsx` (B-9). Wrap `handleConfirm` in try/catch and disable the button while it runs (M-4).
5. Add `groq` to both `requirements.txt` files and fix both `.env.example` files (B-10, B-11).

**P1: security before any public deployment**

6. Real auth: hash passwords at signup; issue a signed JWT; derive `merchant_id` from the token in **every** route and ignore the client-supplied value (H-1, M-10).
7. Delete or protect `/payments/mock-webhook` and `/voice/log-credit` (H-2, M-3).

**P2: robustness**

8. Convert the blocking `async def` routes to `def`, or use `asyncio.to_thread` (H-7).
9. Outbox: honour the notification result, set `PROCESSING` + `FOR UPDATE SKIP LOCKED`, and keep retries meaningful (H-6, M-11).
10. Either send the image to a real vision model or stop calling it "vision"; record the actual `model_used`; surface OCR failure as an error (H-4). Reject or convert PDFs (B-8).
11. Longer IDs (M-8). Pass the merchant's language to TTS (M-1). Use IST-aware date boundaries (M-6, M-7).

**P3: hygiene**

12. Fix the 3 `tsc` errors; add `tsc --noEmit` to `npm run build`; clean up the ESLint errors.
13. Repair the tests: remove `cognee_dataset`; add a local/ephemeral Postgres for tests (`docker-compose.yml` already has one); mock Groq in `test_extraction.py`.
14. Remove the dead code and stale docs listed in §10 and §8, and update the README and whitepaper claims to match the code (or the code to match them).
15. Fill in or delete the empty `deploy/` files.

---

## Appendix A: Offline verification output

The script used `MagicMock` DB sessions, made no network calls and no DB writes, and ran from `backend/` with the project venv (Python 3.11.8):

```
[RAISES] ErrorCode.NOT_FOUND (alerts.py:35)
        -> AttributeError: NOT_FOUND
[RAISES] ErrorCode.VALIDATION_ERROR (ledger_service.py:18)
        -> AttributeError: VALIDATION_ERROR
[RAISES] Merchant(cognee_dataset=...)
        -> TypeError: 'cognee_dataset' is an invalid keyword argument for Merchant
[OK] LAST_MONTH range for ref 2026-12-15
        -> ('2026-10-01', '2026-12-01')
[OK] LAST_MONTH range for ref 2026-03-10
        -> ('2026-01-01', '2026-03-01')
[RAISES] tool_get_customer_transactions(date_range=None)
        -> AttributeError: 'NoneType' object has no attribute 'value'
[OK] execute_tool_call get_customer_transactions (no date_range)
        -> {'status': 'error', 'code': 'INTERNAL_QUERY_ERROR', 'message': 'Unable to retrieve the requested information.'}
[OK] Groq 'vision' payload contains image?
        -> {'model': 'qwen/qwen3.8-27b', 'content_type': 'str', 'image_in_payload': False}
[RAISES] preprocess_challan_image(PDF bytes)
        -> UnidentifiedImageError: cannot identify image file
[OK] QA cleanup of '5 - 3 items' style text
        -> Kul 500 200 = 300 rupaye baaki
[OK] Same HITL token decodes twice (replay possible)
        -> ('mer_1', 'mer_1')
[OK] synthesize_speech default language
        -> (text: str, target_language_code: str = 'hi-IN', speaker: str = 'ritu', request_id: str = 'N/A') -> bytes
[OK] format_inr_text samples
        -> ['100', '1000', '15,000', '1,00,000', '150.50']
[OK] get_current_merchant('Bearer mer_anyone')
        -> mer_anyone
```

## Appendix B: Things that are done well

- Clean layering (routes → services → repositories) and a consistent `{success, data, error}` envelope.
- Balances are derived from the ledger (`SUM` on read) rather than stored, so they can't drift.
- The voice write path (customer + txn + outbox) is in one transaction with rollback on error.
- The confidence-tier design (reject / confirm / auto-commit) is sound; only the frontend half and token single-use are missing.
- The Q&A tools are deterministic SQL with typed (Pydantic, `extra="forbid"`) arguments, and ambiguity/not-found are returned explicitly to the LLM instead of guessed.
- `config.py` fails fast on missing keys.
- The `.env` file was never committed to git history (checked).
- Alembic migrations are linear and match the models.
- The rate-spike audit and the extraction-audit table are good foundations for HITL review.
