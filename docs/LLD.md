# Low-Level Design (LLD) — Visionary.ai

---

## 1. Backend Layered Architecture (`server/`)

The Express 5 backend follows a clean 4-layer request pipeline:

```
HTTP Request
  └─► server.js (Security Headers, CORS, 15MB JSON + rawBody capture)
        └─► routes/*.js (Router + Rate Limiter + Multer + Auth/AdminAuth)
              └─► controllers/*.js (Validation, Plan/Quota Gate, Orchestration, Response)
                    └─► services/*.js & External SDKs (Persistence, PDF OCR, AI/Media/Payment APIs)
```

### Module Responsibility Map

| Layer | File | Key Exports & Responsibilities |
|---|---|---|
| **Bootstrap** | `server/server.js` | Disables `x-powered-by`, sets `trust proxy = 1`, attaches security headers, configures CORS, captures `req.rawBody` for payment webhooks, mounts `/api/ai`, `/api/user`, `/api/payment`, `/api/admin`, `/health`, 404 & global error handler. |
| **Config** | `server/configs/supabase.js` | Initializes `supabaseAdmin` using `SUPABASE_SERVICE_ROLE_KEY` (auto-refresh & session persistence disabled for stateless server use; patches global `WebSocket` via `ws`). |
| | `server/configs/db.js` | Re-exports `supabaseAdmin` as `db`. |
| | `server/configs/cloudinary.js` | Configures `cloudinary.v2` credentials. |
| | `server/configs/multer.js` | `upload` middleware: `diskStorage`, `10MB` file limit, `files: 1`, regex extension allowlist (`pdf|txt|md|markdown|csv|json|jpg|jpeg|png|webp|gif`). |
| **Middlewares** | `server/middlewares/auth.js` | `auth` (strict Bearer verification), `optionalAuth` (non-blocking guest support), `incrementUsage()`, `updateUserPlan()`. Attaches `req.userId`, `req.user`, `req.plan`, `req.free_usage`, and Clerk-compatible `req.auth()`. |
| | `server/middlewares/adminAuth.js` | `adminAuth`: verifies Bearer JWT and restricts access strictly to `admin@gmail.com` (HTTP `403` otherwise). |
| | `server/middlewares/rateLimiter.js` | `createRateLimiter()` sliding-window `Map` store + `setInterval(...).unref()` GC. Exports `aiRateLimiter` (`120 / 15m`) and `adminRateLimiter` (`60 / 5m`). |
| **Controllers** | `server/controllers/aiController.js` | 18 handlers: text/code/summary sync & SSE streaming, outline, cover art, repurpose, inline copilot, SSRF-safe web/YouTube ingestion, Mermaid mindmap, grounded summary Q&A, TTS proxy, document text extraction, prompt enhancement, image generation, Cloudinary BG/object removal, ATS resume review, bullet optimizer, cover letter, and code execution simulator. |
| | `server/controllers/resumeBuilderController.js` | 10 handlers: resume parsing (`PDF`/`DOCX`/`TXT`), JD analysis, smart interview follow-ups, honest resume synthesis, section improvement, CRUD (`list`, `details`, `save`, `delete`), and one-click `autoFixAuditResume`. |
| | `server/controllers/userController.js` | 10 handlers: creations fetch/like/delete, public share lookup, profile get/update (with Cloudinary avatar crop), preferences update, `upgradePlan` (admin/VIP promo), and `getPlatformStats`. |
| | `server/controllers/paymentController.js` | 7 handlers: gateway config, Stripe session create/verify/webhook, Razorpay order create/verify/webhook. |
| | `server/controllers/adminController.js` | 7 handlers: admin status, KPI overview (MRR, token & image cost telemetry, system health), user search/pagination, manual plan/credit override, creation moderation & deletion. |
| **Services** | `server/services/creationService.js` | Hybrid CRUD for `creations` (`server/data/creations.json` + `supabaseAdmin.from('creations')`) with ownership enforcement in `deleteCreation()`. |
| | `server/services/resumeService.js` | CRUD for `resumes` (`server/data/resumes.json` + best-effort `supabaseAdmin.from('resumes').upsert()`). |
| | `server/services/pdfExtractorService.js` | `extractTextFromPdf()`: fast `pdf-parse` extraction with automatic fallback to 6 Gemini Multimodal models if text `< 30` chars. |

---

## 2. Frontend Architecture (`client/src/`)

- **Entry & Routing (`main.jsx`, `App.jsx`):**
  - Configures `axios.defaults.baseURL = VITE_BASE_URL` (fallback `http://localhost:3000`).
  - Registers PWA service worker (`/sw.js`).
  - Uses `React.lazy` + `<Suspense>` across 15+ route views under `/`, `/share/:id`, `/admin`, and nested `/ai/*` (`Layout.jsx` shell).
  - Global helpers mounted at root: `<Toaster />`, `<AuthModal />`, `<CommandPalette />`.
- **State & Auth (`context/AuthContext.jsx`):**
  - Wraps Supabase JS SDK (`onAuthStateChange`, `getSession`, `signInWithPassword`, `signUp`, `signInWithOAuth`, `signOut`).
  - Exposes backward-compatible hooks (`useAuth`, `useUser`, `useClerk`, `<Protect plan="premium">`) so components migrated from Clerk work seamlessly with Supabase `user_metadata`.
- **API & Streaming Clients (`services/api.js`, `services/streamService.js`):**
  - `apiClient` / `apiRequest`: standardized Axios wrapper with Bearer header injection and `react-hot-toast` error surfacing.
  - `streamAiCompletion()`: native `fetch` `ReadableStream` SSE reader paired with a `20ms` character-pacing interval and `AbortSignal` support.
- **Client-Side Document Utilities (`utils/`):**
  - `pdfFormatter.js`, `resumePdfFormatter.js`, `seoAnalyzer.js` + `docx` library for client-side A4 PDF print formatting and `.docx` export.

---

## 3. Critical Sequence Diagrams

### 3.1 Authenticated AI Request, Quota Check & SSE Streaming

```mermaid
sequenceDiagram
    actor User
    participant UI as "React Page + streamService.js"
    participant RL as "aiRateLimiter"
    participant Auth as "auth Middleware"
    participant Ctrl as "aiController (streamArticle)"
    participant LLM as "Groq / Pollinations"
    participant DB as "creationService + Supabase"

    User->>UI: Click Generate (prompt, outline)
    UI->>RL: POST /api/ai/stream-article (Bearer JWT)
    RL-->>UI: 429 if > 120 req/15m
    RL->>Auth: next()
    Auth->>DB: supabaseAdmin.auth.getUser(token)
    Auth-->>UI: 401 if invalid/missing
    Auth->>Ctrl: Attach req.userId, req.plan, req.free_usage
    alt plan != "premium" AND free_usage >= 10
        Ctrl-->>UI: 403 "Limit reached. Upgrade to continue."
    else Quota Available
        Ctrl-->>UI: 200 OK (text/event-stream headers flushed)
        Ctrl->>LLM: runChatStreaming(messages, AbortSignal)
        loop Token Chunks
            LLM-->>Ctrl: delta.content
            Ctrl-->>UI: data: {"chunk":"..."}\n\n
            UI-->>User: 20ms smooth char drip
        end
        Ctrl-->>UI: data: [DONE]\n\n
        Ctrl->>DB: safeSaveCreation() + incrementUsage()
    end
```

### 3.2 Dual Payment Checkout & Webhook Plan Upgrade

```mermaid
sequenceDiagram
    actor User
    participant PlanUI as "Plan.jsx / Layout.jsx"
    participant PayCtrl as "paymentController"
    participant GW as "Stripe / Razorpay"
    participant SB as "Supabase Auth Admin"

    alt Currency = USD (Stripe)
        User->>PlanUI: Select USD + Click Upgrade
        PlanUI->>PayCtrl: POST /api/payment/stripe/create-session
        PayCtrl->>GW: checkout.sessions.create (client_reference_id=userId)
        GW-->>PlanUI: Redirect to session.url
        GW->>PlanUI: Redirect back to /ai?payment=success&session_id=...
        PlanUI->>PayCtrl: POST /api/payment/stripe/verify-payment
        PayCtrl->>GW: sessions.retrieve(sessionId)
        PayCtrl->>SB: updateUserPlan(userId, "premium")
        GW--)PayCtrl: Async POST /api/payment/stripe/webhook (stripe-signature)
        PayCtrl->>PayCtrl: constructEvent(req.rawBody, sig, secret)
        PayCtrl->>SB: updateUserPlan(userId, "premium")
    else Currency = INR (Razorpay)
        User->>PlanUI: Select INR + Click Upgrade
        PlanUI->>PayCtrl: POST /api/payment/razorpay/create-order
        PayCtrl->>GW: orders.create (notes.userId)
        PayCtrl-->>PlanUI: order + keyId
        PlanUI->>GW: Open Razorpay Checkout Modal
        GW-->>PlanUI: razorpay_order_id, payment_id, signature
        PlanUI->>PayCtrl: POST /api/payment/razorpay/verify-payment
        PayCtrl->>PayCtrl: HMAC-SHA256(order_id|payment_id) == signature
        PayCtrl->>SB: updateUserPlan(userId, "premium")
        GW--)PayCtrl: Async POST /api/payment/razorpay/webhook (x-razorpay-signature)
        PayCtrl->>PayCtrl: timingSafeEqual(HMAC(rawBody), sig)
        PayCtrl->>SB: updateUserPlan(userId, "premium")
    end
```

### 3.3 Image Upload, Synthesis / Cleanup & Cloudinary CDN Persistence

```mermaid
sequenceDiagram
    actor User
    participant UI as "GenerateImages / PhotoCleanup"
    participant Multer as "configs/multer.js"
    participant Ctrl as "aiController"
    participant Poll as "Pollinations Gateway"
    participant Cloud as "Cloudinary CDN"
    participant Store as "creationService"

    User->>UI: Submit prompt (+ optional file) or cleanup photo
    UI->>Ctrl: POST multipart/form-data (via Multer 10MB filter)
    Multer-->>Ctrl: req.file (temp disk path)
    alt Image Studio (/generate-image)
        opt Reference Image Attached
            Ctrl->>Cloud: Upload ref image (folder: quickai_references)
            Ctrl->>Ctrl: Unlink temp file
        end
        Ctrl->>Ctrl: enrichImagePrompt(prompt, style) via Groq
        Ctrl->>Poll: GET gen.pollinations.ai (4 auth models) -> fallback image.pollinations.ai
        Poll-->>Ctrl: Binary image buffer
        Ctrl->>Cloud: Upload Base64 (folder: quickai_creations, auto:best)
    else Background or Object Removal
        Ctrl->>Cloud: Upload image with background_removal OR gen_remove:prompt_X
        Ctrl->>Ctrl: Unlink temp file
    end
    Cloud-->>Ctrl: secure_url
    Ctrl->>Store: safeSaveCreation(type="image", content=secure_url)
    Ctrl-->>UI: 200 { success: true, content: secure_url }
```

### 3.4 LLM Error Handling & Multi-Model Fallback Path

```mermaid
sequenceDiagram
    participant Ctrl as "Controller"
    participant Helper as "runChatCompletion / runChatStreaming"
    participant Groq as "Groq FALLBACK_MODELS[i]"
    participant Poll as "Pollinations Text API"

    Ctrl->>Helper: messages, temperature, max_tokens
    loop For each model in FALLBACK_MODELS (2 attempts/model)
        Helper->>Groq: chat.completions.create
        alt Success
            Groq-->>Helper: completion / stream
            Helper-->>Ctrl: Return response
        else 413 / Token Limit Exceeded
            Helper->>Helper: truncateMessagesForTokenLimit(3500) + cap max_tokens=500
        else 429 Rate Limit (Attempt 0)
            Helper->>Helper: Sleep 2000ms and retry
        else Other Error
            Helper->>Helper: Break to next model
        end
    end
    Helper->>Poll: POST https://text.pollinations.ai/
    Poll-->>Helper: Plain text completion (word-streamed if SSE)
    Helper-->>Ctrl: Return fallback completion
```

---

## 4. Design Patterns & Error-Handling Conventions

### Design Patterns Used
- **Chain of Responsibility (Middleware Pipeline):** `aiRateLimiter` → `upload.single()` → `auth`/`optionalAuth`/`adminAuth` → Controller.
- **Adapter / Compatibility Facade:** `req.auth()` in `server/middlewares/auth.js` and `useUser`/`useClerk`/`<Protect>` in `AuthContext.jsx` preserve a clean drop-in interface over Supabase Auth.
- **Provider Gateway & Fallback Strategy:** `runChatCompletion`, `runChatStreaming`, `extractTextFromPdf`, and `generateImage` encapsulate multi-model/multi-vendor fallbacks behind single controller calls.
- **Lazy Singleton Initialization:** `getStripe()` and `getRazorpay()` in `paymentController.js` defer SDK instantiation so missing optional billing keys never crash server boot.

### Error Response & Status Code Conventions
- **Global JSON Contract:** `{ success: false, message: "..." }` (with optional `retryAfterSeconds` on `429`).
- **Standard HTTP Codes:**
  - `400`: Validation error (missing prompt/fields, SSRF blocked URL, unsupported file, bad webhook signature).
  - `401`: Missing, malformed, or expired Supabase Bearer token.
  - `403`: Non-admin accessing `/api/admin/*`, user ID mismatch on creation deletion/payment, or quota exceeded on SSE endpoints.
  - `404`: Missing creation/resume record or unknown Express route.
  - `429`: Sliding-window rate limit exceeded (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` headers set).
  - `500` / `503`: Unhandled upstream/server errors or unconfigured payment gateway (`503`).
- **Known Implementation Quirk:** Several legacy synchronous handlers in `aiController.js` (e.g., `generateArticle`, `generateImage`, `resumeReview`) and `userController.js` (`getUserCreations`) return HTTP `200` with `{ success: false, message: "..." }` on quota/validation errors instead of `403`/`400`, whereas SSE endpoints and `resumeBuilderController.js` return explicit `4xx`/`5xx` HTTP status codes.
