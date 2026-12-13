# Product Requirements Document (PRD) — Visionary.ai

> **Status:** Shipped (v1.0.0) · **Platform:** Full-Stack Web & PWA (`React 19 + Vite` / `Express 5 + Node.js 20`)

---

## 1. Executive Summary & Problem Statement

Modern content creators, software engineers, and job seekers rely on fragmented subscriptions across separate platforms for long-form writing, document/video summarization, code synthesis, AI image generation, photo editing, and ATS resume tailoring.

**Visionary.ai** consolidates these generative text, multimodal visual, and career-engineering workflows into a single full-stack SaaS platform backed by low-latency inference (`Groq LPU` with `Pollinations` fallback), `Supabase` authentication/PostgreSQL storage, `Cloudinary` media processing, and dual-currency billing (`Stripe` in USD, `Razorpay` in INR).

---

## 2. Target User Personas

| Persona | Primary Needs | Key Visionary.ai Modules |
|---|---|---|
| **Content Creator / Blogger** | Fast SEO-ready articles, structured outlines, 16:9 cover art, social repurposing | `WriteArticle`, `GenerateImages`, `PhotoCleanup` |
| **Software Engineer / Student** | Clean algorithm/code generation with Big-O annotations, quick sandbox simulation, doc summarization | `QuickCode`, `SummarizeArticle`, `VisualMindmapViewer` |
| **Job Seeker (Tech / Product)** | ATS score benchmarking, scanned PDF OCR parsing, Google XYZ bullet rewriting, tailored 1-page resumes | `ReviewResume`, `ResumeBuilder`, `SmartPdfExportModal` |
| **Platform Administrator** | MRR visibility, AI token/image cost telemetry, user plan overrides, community moderation | `AdminDashboard` (`/admin`, `/ai/admin`) |

---

## 3. Complete Feature Inventory (Mapped to Implementation)

| # | Capability | Frontend Route / Page | Backend Endpoints | Persistence / Providers |
|---|---|---|---|---|
| 1 | **Real-Time Article Writer** | `/ai/write-article` (`WriteArticle.jsx`) | `POST /api/ai/generate-outline`, `POST /api/ai/stream-article`, `POST /api/ai/generate-article`, `POST /api/ai/generate-article-cover`, `POST /api/ai/repurpose-article`, `POST /api/ai/copilot-rewrite` | Groq / Pollinations, Cloudinary, `creations` (`type: 'article'`, `'image'`) |
| 2 | **Multi-Source Summarizer & Mindmap** | `/ai/summarize-article` (`SummarizeArticle.jsx`) | `POST /api/ai/extract-source-content`, `POST /api/ai/extract-document-content`, `POST /api/ai/stream-summary`, `POST /api/ai/summarize-article`, `POST /api/ai/generate-summary-mindmap`, `POST /api/ai/chat-summary`, `GET/POST /api/ai/tts-stream` | Cheerio, `youtube-transcript`, `pdf-parse`, Mermaid.js, Google Translate TTS, `creations` (`type: 'summary'`) |
| 3 | **Polyglot QuickCode & Sandbox** | `/ai/quick-code` (`QuickCode.jsx`) | `POST /api/ai/stream-quick-code`, `POST /api/ai/generate-quick-code`, `POST /api/ai/execute-code` | Groq / Pollinations, `creations` (`type: 'quick-code'`) |
| 4 | **4K Image Generation Studio** | `/ai/generate-images` (`GenerateImages.jsx`) | `POST /api/ai/enhance-image-prompt`, `POST /api/ai/generate-image` | Groq prompt enrichment, Pollinations Gateway, Cloudinary CDN, `creations` (`type: 'image'`) |
| 5 | **Photo Cleanup & Inpainting** | `/ai/photo-cleanup`, `/ai/remove-background`, `/ai/remove-object` (`PhotoCleanup.jsx`) | `POST /api/ai/remove-image-background`, `POST /api/ai/remove-image-object` | Multer (10MB), Cloudinary `background_removal` & `gen_remove`, `creations` (`type: 'image'`) |
| 6 | **ATS Resume Auditor** *(Pro)* | `/ai/review-resume` (`ReviewResume.jsx`) | `POST /api/ai/resume-review`, `POST /api/ai/optimize-resume-bullet`, `POST /api/ai/generate-cover-letter` | `pdf-parse`, `mammoth`, Gemini Multimodal OCR fallback, `creations` (`type: 'resume-review'`, `'article'`) |
| 7 | **AI Resume Builder Studio** | `/ai/resume-builder` (`ResumeBuilder.jsx`) | `POST /api/ai/resume-builder/parse`, `analyze-jd`, `smart-followup`, `synthesize`, `improve-section`, `save`, `auto-fix-audit`, `GET list`, `GET /:id`, `DELETE /:id` | `server/data/resumes.json` + optional Supabase `resumes` upsert, `creations` (`type: 'resume-builder'`), `docx` export |
| 8 | **Community Feed & Deep Share** | `/ai/community` (`Community.jsx`), `/share/:id` (`PublicShare.jsx`) | `GET /api/user/get-published-creations`, `GET /api/user/get-creation/:id`, `POST /api/user/toggle-like-creation` | Supabase `creations` (`publish = true`, `likes`) + `creations.json` |
| 9 | **Dual-Currency Billing** | `Plan.jsx` (`/#pro-plan`), `Layout.jsx` | `GET /api/payment/config`, `POST /api/payment/stripe/*`, `POST /api/payment/razorpay/*`, `POST /api/user/upgrade-plan` | Stripe (USD), Razorpay (INR), VIP Promo Code, Supabase `user_metadata.plan` |
| 10 | **Admin Control Center** | `/admin`, `/ai/admin` (`AdminDashboard.jsx`) | `GET /api/admin/status`, `overview`, `users`, `creations`, `POST update-user-plan`, `toggle-publish`, `DELETE delete-creation/:creationId` | `adminAuth` (`admin@gmail.com`), Supabase Auth Admin API, `creationService` |

---

## 4. Monetization & Plan Tier Matrix

Derived from `client/src/configs/pricing.js`, `server/middlewares/auth.js`, `server/controllers/aiController.js`, and `server/controllers/paymentController.js`:

| Feature / Limit | Starter Free (`plan: "free"`) | Pro Unlimited (`plan: "premium"`) |
|---|---|---|
| **Pricing (USD via Stripe)** | \$0 (Forever Free) | \$19/month or \$180/year (\$15/mo) |
| **Pricing (INR via Razorpay)** | ₹0 (Forever Free) | ₹1,499/month or ₹14,999/year (₹1,249/mo) |
| **Promo / VIP Bypass** | — | `VIP_PROMO_CODE` via `POST /api/user/upgrade-plan` |
| **Generation Quota** | **10 one-time credits** (`user_metadata.free_usage < 10`) | **Unlimited** (`free_usage` not incremented) |
| **Article Writer, Summarizer, QuickCode** | Included (counts toward 10-credit cap) | Unlimited |
| **Image Studio, Background/Object Removal** | Backend enforces `free_usage < 10` on `/api/ai/generate-image`, `/remove-image-background`, `/remove-image-object` | Unlimited *(UI positions visual studio & resume tools as Pro tier via `<Protect plan="premium">`; see alignment note below)* |
| **ATS Resume Review, Bullet Optimizer, Cover Letter** | Blocked (`plan !== 'premium'` check in controller) | Included (up to 5MB resume upload) |
| **Helper Endpoints (`optionalAuth`)** | Accessible without credit deduction (outline, mindmap, chat-summary, extractors, TTS, resume-builder helpers) | Accessible |

> **Codebase Alignment Note:** In `pricing.js`, Image Studio and Photo Cleanup are listed as Pro features, and frontend components can gate them via `<Protect plan="premium">`, while the backend routes (`generateImage`, `removeImageBackground`, `removeImageObject`) currently gate on `free_usage >= 10` rather than `plan !== 'premium'`. Meanwhile `resumeReview`, `optimizeResumeBullet`, and `generateCoverLetter` strictly require `plan === 'premium'`.

---

## 5. Functional & Non-Functional Requirements

### Functional Requirements
- **FR-1 Streaming UX:** Long-form generation (articles, summaries, code) MUST stream incrementally over HTTP SSE (`text/event-stream`) with client-side abort support (`AbortController`).
- **FR-2 Zero Hard-Fail AI Resilience:** Primary LLM failures (`413` token overflow, `429` rate limits, upstream timeouts) MUST automatically truncate payloads, back off, cycle across `FALLBACK_MODELS`, and fail over to Pollinations text API.
- **FR-3 Scanned PDF Resilience:** Resume extraction MUST support native text PDFs (`pdf-parse`), DOCX (`mammoth`), plain text, and scanned/vector PDFs via Gemini Multimodal OCR fallback (`extractTextFromPdf`).
- **FR-4 Multi-Currency Verification:** Both Stripe Checkout Sessions (redirect + webhook) and Razorpay Orders (HMAC-SHA256 client verification + webhook) MUST atomically upgrade `user_metadata.plan` to `'premium'`.
- **FR-5 Ownership & Security:** Users MUST only be able to list/delete their own creations and resumes (`IDOR` protection), and URL scraping MUST reject private/loopback/metadata IPs (`SSRF` protection).

### Non-Functional Requirements
- **Latency:** Target Time-to-First-Token (TTFT) < 1s via Groq LPU streaming; client smooths token bursts at ~50fps (`20ms` interval in `streamService.js`).
- **Payload & Upload Bounds:** JSON body limit `15mb` (`server.js`); Multer single-file upload limit `10MB` (`configs/multer.js`), tightened to `5MB` for `resume-review`.
- **Rate Limiting:** Sliding-window in-memory limiter (`rateLimiter.js`): `120 req / 15 min` on `/api/ai/*` and `60 req / 5 min` on `/api/admin/*`.
- **Resilience / Availability:** Render free-tier cold-start mitigation via silent `/health` wake-up ping in `App.jsx` on initial mount; hybrid local JSON + Supabase persistence so creations never fail if DB schema isn't provisioned yet.
- **Installability:** Progressive Web App (PWA) enabled via service worker registration in `client/src/main.jsx` and web manifest assets.

---

## 6. Out-of-Scope & Future Roadmap (Not Yet Shipped)

1. **Automated Unit/E2E CI Suite:** Currently verification lives in standalone Node scripts under `server/scratch/verify_*.js`; formal Jest/Vitest/Playwright CI workflows are not yet configured.
2. **Real OS Sandboxed Code Execution:** `POST /api/ai/execute-code` currently simulates compiler/runtime execution via LLM rather than running untrusted code inside isolated Docker/Firecracker containers.
3. **Recurring Subscription Lifecycle Sync:** Stripe runs in `mode: 'payment'` (one-time checkout) rather than recurring `subscription` invoices with automatic downgrade webhooks (`customer.subscription.deleted`).
4. **Redis-Backed Distributed Rate Limiting & Persistence:** Moving `rateLimitMap` and `server/data/*.json` out of single-instance memory/disk for horizontal multi-replica scaling.
