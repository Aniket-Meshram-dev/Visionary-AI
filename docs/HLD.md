# High-Level Design (HLD) — Visionary.ai

> **Architecture Style:** Decoupled SPA/PWA + REST/SSE API Monolith with Multi-Provider AI Gateway, Hybrid Persistence, and Dual Payment Webhooks.

---

## 1. System Architecture Diagram

```mermaid
flowchart TD
    User["User Browser / PWA (React 19 + Vite)"]
    Pages["Cloudflare Pages (Static Edge + SPA Rewrites)"]
    SupabaseAuth["Supabase Auth (JWT + user_metadata: plan, free_usage)"]
    RenderAPI["Render Web Service (Node 20 + Express 5 API)"]

    RateLimit["Sliding-Window Rate Limiter (In-Memory Map)"]
    AuthMW["Auth / AdminAuth Middleware (JWT Verification)"]

    Groq["Groq LPU API (OpenAI SDK Compatible)"]
    PollinationsText["Pollinations Text Fallback API"]
    GeminiOCR["Google Gemini Multimodal API (Scanned PDF OCR)"]
    PollinationsImg["Pollinations Image Gateway (Z-Image-Turbo / FLUX.1)"]
    Cloudinary["Cloudinary CDN (Storage + BG Removal + Gen-Remove)"]
    TTS["Google Translate TTS Stream"]
    WebYouTube["External Web / YouTube Transcripts"]

    SupabaseDB["Supabase PostgreSQL (public.creations + RLS)"]
    LocalFS["Local JSON Store (server/data/creations.json, resumes.json)"]
    Stripe["Stripe Checkout + Webhooks (USD)"]
    Razorpay["Razorpay Orders + Webhooks (INR)"]

    User -->|"HTTPS Static Assets"| Pages
    User -->|"Sign In / OAuth / Refresh"| SupabaseAuth
    User -->|"REST JSON / SSE / Multipart + Bearer JWT"| RenderAPI

    RenderAPI --> RateLimit --> AuthMW
    AuthMW -->|"Verify Token"| SupabaseAuth

    RenderAPI -->|"Primary LLM + SSE"| Groq
    Groq -.->|"413/429/Error Fallback"| PollinationsText
    RenderAPI -->|"Fallback PDF OCR"| GeminiOCR
    RenderAPI -->|"Image Synthesis"| PollinationsImg
    PollinationsImg -->|"Base64 Upload"| Cloudinary
    RenderAPI -->|"Audio Stream Proxy"| TTS
    RenderAPI -->|"SSRF-Checked Scrape"| WebYouTube

    RenderAPI -->|"Primary Query & Upsert"| SupabaseDB
    RenderAPI -->|"Local Dual-Write / Fallback"| LocalFS

    User -->|"USD / INR Checkout"| Stripe
    User -->|"INR Checkout"| Razorpay
    Stripe -->|"Webhook (stripe-signature)"| RenderAPI
    Razorpay -->|"Webhook (x-razorpay-signature)"| RenderAPI
```

---

## 2. Core Data & Request Flows

### 2.1 Real-Time AI Generation & SSE Streaming Flow
1. Client calls `streamAiCompletion()` (`client/src/services/streamService.js`) with a `POST` request to `/api/ai/stream-article`, `/api/ai/stream-summary`, or `/api/ai/stream-quick-code` passing `Authorization: Bearer <supabase_jwt>` and an `AbortController` signal.
2. Express runs `aiRateLimiter` (`120 req / 15 min` per `userId` or IP) and `auth` (verifies token via `supabaseAdmin.auth.getUser(token)`).
3. Controller checks quota: if `plan !== 'premium' && free_usage >= 10`, returns HTTP `403`.
4. Server flushes SSE headers (`Content-Type: text/event-stream; charset=utf-8`, `Cache-Control: no-cache, no-transform`, `X-Accel-Buffering: no`) and hooks `req.on('close')` to abort upstream LLM streaming if the user navigates away or clicks Stop.
5. `runChatStreaming()` streams token deltas as `data: {"chunk":"..."}\n\n` and ends with `data: [DONE]\n\n`.
6. Client's `streamService.js` decouples network arrival from UI rendering using a `20ms` (~50fps) adaptive interpolation loop (`step` scales from `1` to `Math.ceil(remaining / 35)`), preventing choppy bursts and gracefully recovering if the socket drops after >50 chars.
7. After stream completion, the server asynchronously persists the creation (`safeSaveCreation`) and increments `user_metadata.free_usage` if `plan !== 'premium'`.

### 2.2 Multi-Provider AI Fallback & Resilience Strategy
Implemented in `server/controllers/aiController.js` (`runChatCompletion`, `runChatStreaming`) and `server/services/pdfExtractorService.js`:
- **LLM Model Cascade (`FALLBACK_MODELS`):**
  1. `process.env.GROQ_MODEL` (default `groq/compound`)
  2. `groq/compound` → `groq/compound-mini` → `openai/gpt-oss-120b` → `openai/gpt-oss-20b` → `qwen/qwen3.8-27b` → `qwen/qwen3.6-27b`
- **Self-Healing Error Recovery (per model, up to 2 attempts):**
  - **413 / TPM / ITPM Overflow:** Automatically truncates message bodies to `3,500` chars (head + tail preservation via `truncateMessagesForTokenLimit`) and caps `max_tokens` to `500`, then retries immediately.
  - **429 Rate Limit:** Waits `2,000ms` before retrying once; if still limited, advances to the next model in `FALLBACK_MODELS`.
  - **Zero-Quota Last Resort:** Invokes `fetchPollinationsCompletion()` (`https://text.pollinations.ai/`) and simulates word-by-word SSE chunks (`12ms` interval) if streaming.
- **Image Model Cascade (`generateImage` & `generateArticleCoverImage`):**
  - Authenticated Pollinations (`https://gen.pollinations.ai/image/...`) tries: `NamanSoni78/Z-Image-Turbo` → `MarcosFRG/phoenix-1.0` → `black-forest-labs/flux.1-schnell` → `NamanSoni78/Imagine-4` (`35s` timeout).
  - If all fail or return `< 2000` bytes, falls back to unauthenticated `image.pollinations.ai` (`30s` timeout) before uploading Base64 output to Cloudinary CDN (`folder: 'quickai_creations'`, `quality: 'auto:best'`, `fetch_format: 'auto'`).
- **PDF Extraction Cascade (`extractTextFromPdf`):**
  - First runs in-memory `pdf-parse`. If extracted text is `< 30` characters (e.g., scanned/Canva/Figma vector PDFs), falls back to Google Gemini Multimodal API across `gemini-3.6-flash` → `gemini-3.5-flash` → `gemini-3.7-flash` → `gemini-flash-latest` → `gemini-2.5-flash-lite` → `gemini-2.5-pro`.

### 2.3 File, URL & YouTube Ingestion Pipeline
- **File Uploads:** `multer.diskStorage` (`server/configs/multer.js`) enforces a `10MB` limit, `files: 1`, and extension allowlist (`pdf|txt|md|markdown|csv|json|jpg|jpeg|png|webp|gif`). Controllers unlink temp files in `try/finally` blocks immediately after reading or uploading to Cloudinary.
- **Web URL & YouTube Ingestion (`extractSourceContent`):**
  - YouTube URLs are matched by regex (`extractYouTubeVideoId`) and fetched via `youtube-transcript`, capped at `25,000` chars.
  - Standard HTTP/HTTPS URLs pass `validateUrlForSSRF()` (protocol check, literal private/loopback IP regex, and `dns.promises.lookup()` IP validation) before `cheerio` strips boilerplate (`nav`, `footer`, `script`, `ads`, etc.) and extracts semantic article text (`20,000` char cap).

### 2.4 Dual Payment Gateway & Webhook Verification Flow
- **USD (Stripe):** `POST /api/payment/stripe/create-session` creates a one-time Checkout Session (`$19` monthly / `$180` annual) embedding `client_reference_id: userId` and `metadata.userId`. Plan upgrade happens via both synchronous return verification (`POST /api/payment/stripe/verify-payment`) and asynchronous `POST /api/payment/stripe/webhook` (`checkout.session.completed`, `payment_intent.succeeded` verified via `stripe.webhooks.constructEvent(req.rawBody, sig, endpointSecret)`).
- **INR (Razorpay):** `POST /api/payment/razorpay/create-order` creates an INR order (`149900` paise / `1499900` paise) with `notes.userId`. Client completes checkout modal and sends signature to `POST /api/payment/razorpay/verify-payment` (HMAC-SHA256 on `order_id|payment_id`), backed up by `POST /api/payment/razorpay/webhook` (`payment.captured`, `order.paid`, verified using `crypto.timingSafeEqual`).

---

## 3. Architecture Decision Records (ADRs) & Trade-Offs

| Decision Area | Chosen Approach | Alternatives Considered | Why Chosen | Known Limitations & Scale Path (100k+ Users) |
|---|---|---|---|---|
| **Auth & Plan State** | Supabase Auth JWT + storing `plan` and `free_usage` inside `user.user_metadata` | Custom JWT + dedicated `users` / `subscriptions` SQL table | Zero extra DB table/join needed on every authenticated request; instant compatibility with frontend Supabase session | `free_usage` increment is non-atomic (read-modify-write via `updateUserById`) and vulnerable to race conditions under concurrent requests. **At scale:** Move credits/subscriptions to a Postgres table with atomic `UPDATE ... SET credits = credits - 1` or Redis Lua counters. |
| **Streaming Protocol** | HTTP `fetch` + Server-Sent Events (SSE) over `POST` | WebSockets (`ws` / Socket.io), Short Polling | Unidirectional LLM token streaming fits HTTP SSE naturally; works over standard HTTP proxies and supports `POST` JSON bodies + Bearer headers without WebSocket upgrade state | Connections are tied to a single Node process while open; Render free tier timeouts/buffering require `X-Accel-Buffering: no`. **At scale:** Offload long jobs to workers + Redis Pub/Sub or edge streaming. |
| **Persistence Strategy** | Hybrid Dual-Write: Local JSON (`server/data/*.json`) + Supabase `creations` table | Supabase Postgres only, MongoDB | Guarantees local dev / demo works even before SQL schema setup, while syncing to Supabase Postgres when provisioned | Render free tier ephemeral filesystem resets local JSON files on redeploy/restart; `resumeService.js` reads only from `resumes.json`, and `toggleLike`/`deleteCreation` look up `creations.json` first. **At scale:** Remove local JSON store completely and make PostgreSQL the sole source of truth. |
| **Rate Limiting** | In-memory sliding-window `Map` (`rateLimiter.js`) with 10-min cleanup timer | `express-rate-limit` + Redis | Zero external dependencies, O(1) lookup, keyed by `usr_<userId>` or `ip_<clientIp>` | State is per-Node-process and lost on restart; won't coordinate across multiple horizontally scaled instances. **At scale:** Replace `Map` with Redis (`INCR` + `EXPIRE` or token bucket). |
| **AI Inference Gateway** | OpenAI SDK pointed at Groq LPU + sequential model fallback + Pollinations fallback | Single OpenAI/Anthropic provider | Groq provides ultra-fast token velocity at low cost; automatic `413`/`429` self-healing prevents user-facing failures | Sequential retries increase tail latency when primary models are down. **At scale:** Add circuit breakers (per-model health scores in Redis) so degraded models are skipped immediately. |
| **Code Execution Simulator** | LLM-simulated execution & diagnostics (`POST /api/ai/execute-code`) | Piston API / Docker / Firecracker MicroVM | Zero infrastructure cost or RCE container escape risk on free-tier hosting | Cannot run real stateful I/O, exact floating-point edge cases, or real timing benchmarks. **At scale:** Route to isolated sandbox containers (e.g., Judge0, Piston, or Firecracker microVMs). |
| **Frontend Deployment** | Static Vite SPA on Cloudflare Pages + Render Node API (`client/vercel.json` also present) | Next.js SSR monolith | Edge-cached static bundle (`React.lazy` code-splitting), zero server rendering load, simple CORS-based API split | Client-side `/share/:id` relies on SPA rendering (less ideal for dynamic social scraper crawlers without edge OG injection). **At scale:** Add Cloudflare Worker edge OG tag injection for `/share/:id`. |

---

## 4. Caching, Media & Deployment Topology

```mermaid
flowchart LR
    Client["Client Browser (PWA Service Worker /sw.js)"]
    CF["Cloudflare Pages (Static Assets + SPA Routing)"]
    Render["Render Free Web Service (server/server.js, Node 20.18.0)"]
    Cloud["Cloudinary CDN (auto:best, fetch_format:auto)"]
    SB["Supabase Cloud (Auth + Managed Postgres)"]

    Client -->|"Static HTML/JS/CSS"| CF
    Client -->|"Wake-up /health + /api/*"| Render
    Client -->|"Direct Image/Avatar Load"| Cloud
    Render -->|"Admin Auth + SQL"| SB
    Render -->|"Image Upload / Transforms"| Cloud
```

- **Deployment Configuration:**
  - **Backend (`render.yaml`):** `rootDir: server`, `buildCommand: npm install`, `startCommand: npm start`, `healthCheckPath: /health`, Node `20.18.0`, `app.set('trust proxy', 1)` for accurate `req.ip` behind Render/Cloudflare proxies. (`server/vercel.json` also supports Vercel serverless deployment.)
  - **Frontend (`client/`):** Vite 7 build (`npm run build` → `client/dist`), SPA fallback rewrite via `client/vercel.json` / Cloudflare Pages, dev proxy `/api -> http://localhost:3000` in `client/vite.config.js`, and silent `/health` warm-up ping on `App.jsx` mount to mitigate Render cold starts.
  - **TTS Caching:** `GET/POST /api/ai/tts-stream` sets `Cache-Control: public, max-age=86400` so repeated audio briefings can be cached by browser/CDN.
