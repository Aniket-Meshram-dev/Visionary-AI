# Test Plan & Verification Matrix — Visionary.ai

---

## 1. Test Strategy & Existing Verification Scripts

Currently, automated verification in the repository lives in standalone Node scripts under `server/scratch/`:
- `server/scratch/verify_idor.js` — Tests `creationService.deleteCreation()` ownership rejection (`403`) vs. owner deletion (`200`).
- `server/scratch/verify_security_audit.js` — Live HTTP tests against `http://localhost:3000` for security headers (`x-powered-by`, `nosniff`, `SAMEORIGIN`), SSRF payloads, `X-RateLimit-*` headers, unauthenticated admin rejection, and webhook signature behavior.
- `server/scratch/verify_all_phases.js` — Tests `getCreationById()` null handling, Razorpay HMAC-SHA256 signature verification, ATS JSON regex extraction, and admin token/cost telemetry math.

### Test Layers
1. **Unit / Service Tests:** Input normalization, SSRF IP classifier (`isPrivateOrReservedIP`), ATS JSON extraction, HMAC signature helpers, creation/resume ownership checks.
2. **API Integration Tests:** Express route pipelines (`rateLimiter` → `auth`/`adminAuth` → controller → response status & schema).
3. **Streaming & Resilience Tests:** SSE `data: {"chunk"}` / `[DONE]` framing, client `AbortController` cancellation, `413` payload truncation, `429` model fallback, Pollinations failover.
4. **Security & Abuse Tests:** Missing/expired JWT, IDOR, privilege escalation (`upgrade-plan`), SSRF/redirect bypass, oversized/disallowed file upload, forged webhook payloads.

---

## 2. Comprehensive Test Case Matrix

| TC-ID | Module | Scenario / Test Case | Preconditions | Input | Expected Result | Priority |
|---|---|---|---|---|---|---|
| **TC-01** | Auth | Missing Bearer token on protected route | Server running | `GET /api/user/profile` with no `Authorization` header | HTTP `401`, `{ success: false, message: "Authentication token missing..." }` | P0 |
| **TC-02** | Auth | Invalid or expired JWT | Server running | `POST /api/ai/stream-article` with `Bearer invalid.jwt` | HTTP `401`, `"Session expired or invalid..."` | P0 |
| **TC-03** | Admin RBAC | Non-admin user accesses admin overview | Valid non-admin JWT | `GET /api/admin/overview` | HTTP `403`, `"Access Denied: You do not possess administrator privileges."` | P0 |
| **TC-04** | Admin RBAC | Admin user checks status | Valid `admin@gmail.com` JWT | `GET /api/admin/status` | HTTP `200`, `{ success: true, isAdmin: true }` | P0 |
| **TC-05** | Quota | Free user hits 10-credit cap on SSE stream | `plan: 'free'`, `free_usage: 10` | `POST /api/ai/stream-article` `{ prompt: "AI Agents" }` | HTTP `403`, `"Limit reached. Upgrade to continue."`, LLM not invoked | P0 |
| **TC-06** | Quota | Pro user bypasses credit cap | `plan: 'premium'`, `free_usage: 10` | `POST /api/ai/stream-article` `{ prompt: "AI Agents" }` | HTTP `200` `text/event-stream`, streams chunks + `[DONE]`, `free_usage` unchanged | P0 |
| **TC-07** | Streaming | Client aborts SSE mid-stream | Authenticated user | Start `stream-article` then trigger `AbortController.abort()` | Server `req.on('close')` aborts upstream LLM call; no unhandled exception | P1 |
| **TC-08** | Resilience | LLM 413 token overflow auto-recovery | Long prompt (>4000 chars) | `runChatCompletion` receives `413` from primary Groq model | Payload truncated to `3500` chars (`max_tokens` capped to `500`) and retried seamlessly | P1 |
| **TC-09** | Resilience | All Groq models fail → Pollinations fallback | Simulated Groq 429/500 errors | `POST /api/ai/stream-quick-code` | Falls back to `fetchPollinationsCompletion()`, streams word chunks + `[DONE]` | P1 |
| **TC-10** | Summarizer | Invalid `reduce_percent` boundary | Valid JWT | `POST /api/ai/stream-summary` `{ text: "...", reduce_percent: 100 }` | HTTP `400`, `"Reduce percent must be between 1 and 99"` | P1 |
| **TC-11** | Ingestion / SSRF | Block loopback & cloud metadata URLs | Server running | `POST /api/ai/extract-source-content` with `http://127.0.0.1:3000`, `http://169.254.169.254/latest/meta-data/`, `file:///etc/passwd` | HTTP `400`, blocked with private/loopback/protocol error | P0 |
| **TC-12** | Ingestion | YouTube URL transcript extraction | Valid public captioned video URL | `POST /api/ai/extract-source-content` `{ url: "https://youtu.be/<id>" }` | HTTP `200`, `{ success: true, type: "youtube", content, wordCount }` | P1 |
| **TC-13** | Upload | Disallowed executable extension rejected | Multer active | `POST /api/ai/extract-document-content` with `malware.exe` | Multer rejects with `"Unsupported file type..."` error | P0 |
| **TC-14** | Upload | Oversized file (>10MB) rejected | Multer 10MB limit | `POST /api/ai/remove-image-background` with 12MB PNG | Multer rejects file size breach; no orphan file left on disk | P1 |
| **TC-15** | Resume Auditor | Free user attempts Pro ATS review | `plan: 'free'`, valid JWT | `POST /api/ai/resume-review` with PDF file | Returns `{ success: false, message: "...only available for premium subscriptions" }` and unlinks temp file | P0 |
| **TC-16** | Resume Auditor | Scanned/vector PDF triggers Gemini OCR | `plan: 'premium'`, `GEMINI_API_KEY` set | `POST /api/ai/resume-review` with image-only PDF (`pdf-parse` < 30 chars) | `extractTextFromPdf` invokes Gemini Multimodal OCR fallback and scores extracted resume | P1 |
| **TC-17** | IDOR | User A attempts to delete User B's creation | Creation owned by User B | `DELETE /api/user/delete-creation/<id>` with User A's JWT | HTTP `403`, `"Access Denied: You do not have permission to delete this creation."` | P0 |
| **TC-18** | Billing | Unauthorized direct plan upgrade attempt | Non-admin user, invalid promo | `POST /api/user/upgrade-plan` `{ plan: "premium", promoCode: "FAKE" }` | HTTP `403`, `"Payment verification required..."` | P0 |
| **TC-19** | Billing | Valid VIP promo code upgrade | `VIP_PROMO_CODE` set | `POST /api/user/upgrade-plan` `{ plan: "premium", promoCode: "<VIP_PROMO_CODE>" }` | HTTP `200`, user metadata `plan` updated to `'premium'` | P1 |
| **TC-20** | Payments | Stripe session verification user mismatch | Session belongs to User B | `POST /api/payment/stripe/verify-payment` with User A's JWT | HTTP `403`, `"User mismatch on payment session."` | P0 |
| **TC-21** | Payments | Razorpay invalid HMAC signature | `RAZORPAY_KEY_SECRET` set | `POST /api/payment/razorpay/verify-payment` with tampered `razorpay_signature` | HTTP `400`, `"Invalid payment signature. Verification failed."` | P0 |
| **TC-22** | Webhooks | Forged Razorpay webhook rejected | `RAZORPAY_WEBHOOK_SECRET` set | `POST /api/payment/razorpay/webhook` with invalid `x-razorpay-signature` | HTTP `400`, `"Invalid signature"` via `crypto.timingSafeEqual` | P0 |
| **TC-23** | Rate Limit | Exceed AI rate limit window | `aiRateLimiter` (`120 / 15m`) | 121st request to `/api/ai/*` within 15 min from same user/IP | HTTP `429` with `retryAfterSeconds` and `X-RateLimit-Remaining: 0` | P1 |
| **TC-24** | Security Headers | Server fingerprinting & clickjacking headers | Server running | `GET /health` | No `x-powered-by`; `x-content-type-options: nosniff`; `x-frame-options: SAMEORIGIN` | P1 |
