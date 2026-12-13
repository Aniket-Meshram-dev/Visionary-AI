# 5-Minute Interview Prep Cheatsheet — Visionary.ai

---

## 1. 30-Second Elevator Pitch

> "I built **Visionary.ai**, a full-stack AI creative and career SaaS platform built with **React 19, Vite, Express 5, Supabase Auth/Postgres, and Cloudinary**. It unifies real-time SSE streaming content generation (articles, multi-source web/YouTube/PDF summarizers with Mermaid mindmaps, polyglot code synthesis), 4K AI image generation & photo cleanup, and an ATS Resume Studio with Gemini OCR fallback — complete with multi-provider AI fallbacks, SSRF/IDOR security hardening, an Admin telemetry console, and dual-currency Stripe (USD) + Razorpay (INR) billing."

---

## 2. 2-Minute Architecture Walkthrough (Whiteboard Script)

1. **Frontend Edge (`client/`):** React 19 + Vite SPA deployed on Cloudflare Pages with lazy-loaded routes (`React.lazy`), PWA service worker (`/sw.js`), and a silent `/health` warm-up ping on mount to eliminate Render free-tier cold-start lag.
2. **Auth & Quota State:** Supabase Auth issues JWTs verified server-side via `supabaseAdmin.auth.getUser(token)`. Plan (`free` vs `premium`) and `free_usage` (10-credit cap) live in `user_metadata` for zero-join auth checks.
3. **Streaming & Resilience (`aiController.js`):** Long-form tools use `POST` SSE streams (`text/event-stream`, `X-Accel-Buffering: no`) paired with a `20ms` client-side pacing buffer (`streamService.js`) and `AbortController` cleanup. Upstream calls cascade across 6+ Groq models with automatic `413` payload truncation, `429` backoff, and Pollinations failover.
4. **Multimodal & Ingestion Pipelines:** Web URLs pass strict SSRF IP/DNS validation (`validateUrlForSSRF`) before Cheerio scraping; scanned PDFs fall back from `pdf-parse` to Gemini Multimodal OCR; generated/edited images persist permanently on Cloudinary CDN.
5. **Payments & Admin:** Stripe (USD) and Razorpay (INR) use both client return verification and raw-body cryptographic webhooks (`constructEvent` / `timingSafeEqual` HMAC-SHA256). The single-admin dashboard calculates MRR and estimated token/image gross margin telemetry.

---

## 3. Top 15 Likely Interview Questions & Grounded Answers

### System Design & Architecture
1. **Q: Why did you choose Server-Sent Events (SSE) over WebSockets for AI streaming?**
   - **A:** AI text streaming is strictly unidirectional (server → client). SSE works over standard HTTP `POST` (letting us pass JSON payloads and `Authorization: Bearer` headers directly without WebSocket upgrade state) and supports instant cancellation via `AbortController` hooked to `req.on('close')`.
2. **Q: How do you handle streaming bursts or proxy buffering in production?**
   - **A:** On the server, we set `Cache-Control: no-cache, no-transform` and `X-Accel-Buffering: no` plus `res.flushHeaders?.()`. On the client (`streamService.js`), we buffer incoming chunks into `targetText` and drip characters onto UI state every `20ms` (~50fps) with adaptive step sizes, plus recover gracefully if the socket drops after `>50` characters.
3. **Q: How does your AI Gateway prevent hard failures on free-tier rate limits or token overflows?**
   - **A:** `runChatCompletion` and `runChatStreaming` iterate through `FALLBACK_MODELS` (`groq/compound` → `compound-mini` → `gpt-oss-120b/20b` → `qwen3.8/3.6`). On `413`/TPM errors, `truncateMessagesForTokenLimit` keeps the head and tail (`3,500` chars) and caps `max_tokens` to `500` and retries. On `429`, it backs off `2s`. If all Groq models fail, it fails over to Pollinations Text API.
4. **Q: Why does `creationService.js` write to both local JSON and Supabase Postgres?**
   - **A:** It was designed so local/demo environments work immediately even before `supabase-schema.sql` is executed, while syncing to Postgres when ready. *Honest trade-off:* On ephemeral PaaS containers (Render), local JSON resets on redeploy and `resumeService.js` reads only from `resumes.json`—so the next production step is retiring the JSON fallback and adding a Postgres `resumes` table.
5. **Q: How would you scale this architecture from 1,000 to 100,000 concurrent users?**
   - **A:** (1) Move `rateLimitMap` from in-memory `Map` to Redis (`INCR` + `EXPIRE`), (2) move `free_usage` credits out of Supabase `user_metadata` into a Postgres table with atomic `UPDATE ... WHERE credits < 10` to eliminate read-modify-write race conditions, (3) replace LLM-simulated `/execute-code` with isolated Piston/Firecracker sandboxes, and (4) add circuit breakers around degraded AI models.

### Backend & Payments
6. **Q: Why verify payment webhooks using `req.rawBody` instead of `req.body`?**
   - **A:** Cryptographic signatures (`stripe-signature` and `x-razorpay-signature`) are computed over the exact raw byte payload sent by the gateway. Re-serializing parsed `req.body` can alter key order or whitespace and break verification—so `server.js` captures `req.rawBody` inside `express.json({ verify })`.
7. **Q: How do you prevent timing attacks on Razorpay webhook verification?**
   - **A:** In `paymentController.js`, after computing the HMAC-SHA256 hex digest, we compare buffers using `crypto.timingSafeEqual(signatureBuffer, expectedBuffer)` (after checking equal byte lengths) instead of `===`.
8. **Q: What happens if a user closes the browser right after paying on Stripe/Razorpay?**
   - **A:** We support dual verification: synchronous redirect/handler verification (`/verify-payment`) for instant UI feedback *plus* asynchronous webhooks (`/stripe/webhook`, `/razorpay/webhook`) as the durable fallback.

### Security
9. **Q: How did you protect the URL summarizer against SSRF (Server-Side Request Forgery)?**
   - **A:** `validateUrlForSSRF()` restricts schemes to `http:`/`https:`, rejects `localhost`/`127.0.0.1`/`0.0.0.0`/`[::1]`, blocks private/link-local/cloud metadata CIDRs (`10.x`, `172.16-31.x`, `192.168.x`, `169.254.x`, IPv6 `fe80::`/`fc00::`), and resolves the hostname via `dns.promises.lookup()` to verify the resolved IP isn't private either. *(Bonus awareness: disabling HTTP redirects or checking `beforeRedirect` closes redirect-based SSRF too.)*
10. **Q: How do you prevent IDOR (Insecure Direct Object Reference) vulnerabilities?**
    - **A:** `deleteCreation()` checks `item.user_id === userId` (returning `403` unless `isAdmin`) and also filters `.eq('user_id', userIdStr)` at the Supabase query layer; `resumeService.js` scopes `getResumeById` and `deleteResumeById` by `user_id`; and `verifyStripePayment` checks `session.client_reference_id === req.userId`.
11. **Q: How are file uploads secured?**
    - **A:** `configs/multer.js` restricts uploads to `1` file per request, `10MB` max (`5MB` on `resume-review`), and an explicit extension allowlist (`pdf|txt|md|csv|json|jpg|jpeg|png|webp|gif`), and controllers unlink temp files in `try/finally` blocks.

### Database & AI Engineering
12. **Q: Why is `likes` stored as `TEXT[]` on `creations` instead of a separate `likes` table, and what is the trade-off?**
    - **A:** Storing `TEXT[]` avoids joins when rendering the Community Feed and keeps the schema to a single table (`supabase-schema.sql`). The trade-off is lack of like timestamps and non-atomic concurrent updates—for high-traffic social feeds, a normalized `creation_likes(creation_id, user_id)` join table is cleaner.
13. **Q: How do you handle scanned or Canva/Figma-exported PDF resumes where `pdf-parse` returns empty text?**
    - **A:** `extractTextFromPdf()` (`pdfExtractorService.js`) tries instant in-memory `pdf-parse` first; if extracted text is `< 30` chars, it base64-encodes the PDF and cascades through 6 Google Gemini Multimodal models to perform faithful OCR extraction.
14. **Q: How do you prevent AI hallucinations in the Resume Builder?**
    - **A:** First, `smart-followup` interviews the user with 2–3 probing questions to surface real metrics; second, prompts in `synthesizeResume` and `autoFixAuditResume` explicitly forbid fabricating companies, degrees, or numbers and instruct using qualitative impact statements unless metrics exist.
15. **Q: What security/architecture improvements would you prioritize next if taking this to enterprise production?**
    - **A:** (1) Remove the hardcoded `POLLINATIONS_API_KEY` fallback in `aiController.js` and enforce strict CORS origin rejection in `server.js`, (2) fail closed on missing webhook secrets in production, (3) externalize `ADMIN_EMAILS` from `adminAuth.js` instead of hardcoding `admin@gmail.com`, and (4) replace `user_metadata.free_usage` + local JSON files with transactional Postgres tables and Redis rate limiting.
