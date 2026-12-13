# Security & Access Control Architecture — Visionary.ai

---

## 1. Authentication & Session Flow

```mermaid
flowchart LR
    Client["React SPA (Supabase JS SDK)"]
    SB["Supabase Auth"]
    AuthMW["server/middlewares/auth.js"]
    AdminMW["server/middlewares/adminAuth.js"]
    Route["Protected Express Handler"]

    Client -->|"Email/Password or OAuth"| SB
    SB -->|"JWT access_token + refresh"| Client
    Client -->|"Authorization: Bearer JWT"| AuthMW
    AuthMW -->|"supabaseAdmin.auth.getUser(token)"| SB
    SB -->|"Verified user + user_metadata"| AuthMW
    AuthMW -->|"401 if invalid/missing"| Client
    AuthMW -->|"req.userId, req.plan, req.free_usage"| Route

    Client -->|"Admin Request + Bearer JWT"| AdminMW
    AdminMW -->|"Verify JWT + email == admin@gmail.com"| Route
    AdminMW -->|"403 if non-admin"| Client
```

- **Stateless Server Verification (`server/configs/supabase.js`):** Backend initializes `supabaseAdmin` with `autoRefreshToken: false` and `persistSession: false`, verifying every incoming Bearer token server-side via `supabaseAdmin.auth.getUser(token)`.
- **Guest vs. Authenticated Endpoints (`optionalAuth` vs `auth`):**
  - Core credit-consuming endpoints (`/api/ai/stream-*`, `/api/ai/generate-*`, `/api/ai/remove-*`, `/api/ai/resume-review`, `/api/user/delete-creation/:id`, `/api/payment/*`) require strict `auth`.
  - Helper/preview endpoints (`/api/ai/generate-outline`, `repurpose-article`, `copilot-rewrite`, `extract-source-content`, `generate-summary-mindmap`, `chat-summary`, `tts-stream`, and several `/api/ai/resume-builder/*` helpers) use `optionalAuth`.

---

## 2. Authorization, Admin Gating & IDOR Protection

| Control | Implementation | Location |
|---|---|---|
| **Single-Admin RBAC** | Verifies valid JWT AND exact match `user.email.toLowerCase() === 'admin@gmail.com'`; logs unauthorized attempts (`[SECURITY] Unauthorized Admin attempt`). | `server/middlewares/adminAuth.js`, `client/src/components/AdminRoute.jsx` |
| **IDOR Prevention (Creations)** | `deleteCreation(creationId, userId, isAdmin)` rejects requests where `!isAdmin && item.user_id !== userId` with HTTP `403`, and applies `.eq('user_id', userIdStr)` on Supabase delete. | `server/services/creationService.js` |
| **IDOR Prevention (Resumes)** | `getResumeById(id, userId)` and `deleteResumeById(id, userId)` filter records by both `id` and `user_id`. | `server/services/resumeService.js` |
| **Payment Session Ownership** | `verifyStripePayment` checks `targetUserId === req.userId`, returning HTTP `403` on mismatch. | `server/controllers/paymentController.js` |
| **Plan Upgrade Gate** | `upgradePlan` rejects `plan: 'premium'` unless caller is `admin@gmail.com` or provides exact `process.env.VIP_PROMO_CODE` (HTTP `403`). | `server/controllers/userController.js` |
| **Row Level Security (RLS)** | Postgres RLS policies restrict `SELECT`/`INSERT`/`UPDATE`/`DELETE` on `public.creations` to `auth.uid()::text = user_id` or `publish = true` for public reads. | `supabase-schema.sql` |

---

## 3. Input Validation, SSRF, File Uploads & HTTP Hardening

### 3.1 SSRF Defense (`validateUrlForSSRF` in `server/controllers/aiController.js`)
Before scraping external URLs in `POST /api/ai/extract-source-content`:
1. Enforces `http:` or `https:` protocol only (blocks `file://`, `ftp://`, etc.).
2. Blocks literal loopback/unspecified hostnames (`localhost`, `127.0.0.1`, `0.0.0.0`, `[::1]`).
3. Blocks private/reserved/metadata CIDR ranges via `isPrivateOrReservedIP()`: `0.0.0.0/8`, `127.0.0.0/8`, `10.0.0.0/8`, `169.254.0.0/16` (cloud IMDS), `192.168.0.0/16`, `172.16.0.0/12`, `100.64.0.0/10`, IPv6 `::1`, `::`, `fe80::`, `fc00::`, `fd00::`.
4. Performs `dns.promises.lookup(hostname)` and re-validates the resolved IP against `isPrivateOrReservedIP()` to mitigate DNS-based private resolution.

### 3.2 File Upload Controls (`server/configs/multer.js`)
- Extension allowlist: `pdf`, `txt`, `md`, `markdown`, `csv`, `json`, `jpg`, `jpeg`, `png`, `webp`, `gif`.
- Hard limits: `10MB` max file size (`5MB` enforced in `resumeReview`), `files: 1` per request.
- Immediate temp-file cleanup (`fs.unlinkSync`) in `try/finally` and error handlers across all upload controllers.

### 3.3 HTTP Security Headers & Rate Limiting (`server/server.js`, `server/middlewares/rateLimiter.js`)
- `app.disable('x-powered-by')` prevents Express version fingerprinting.
- `app.set('trust proxy', 1)` ensures `req.ip` reflects real client IPs behind Render/Cloudflare.
- Sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `X-XSS-Protection: 1; mode=block`, `Referrer-Policy: strict-origin-when-cross-origin`.
- Sliding-window rate limiters: `120 req / 15 min` (`/api/ai/*`) and `60 req / 5 min` (`/api/admin/*`) with standard `X-RateLimit-*` headers and HTTP `429`.

### 3.4 Payment Webhook Cryptography (`server/controllers/paymentController.js`)
- Captures raw body buffer via `express.json({ verify: (req, res, buf) => { req.rawBody = buf; } })` in `server.js`.
- **Stripe:** `stripe.webhooks.constructEvent(req.rawBody, sig, endpointSecret)`.
- **Razorpay:** `crypto.createHmac('sha256', webhookSecret).update(rawPayload).digest('hex')` compared with `crypto.timingSafeEqual()` to prevent timing side-channel attacks.

---

## 4. Identified Security Gaps & Hardening Recommendations

> **Note:** The items below are concrete security observations found during codebase inspection and are explicitly labeled as **recommendations** (not implemented changes):

1. **[HIGH] Hardcoded Fallback API Key in Source (`server/controllers/aiController.js`):** `fetchPollinationsCompletion()` contains a hardcoded fallback string literal if `POLLINATIONS_API_KEY` is unset. **Recommendation:** Remove the fallback literal, require `process.env.POLLINATIONS_API_KEY`, and rotate the exposed key.
2. **[HIGH] Permissive CORS Fallback (`server/server.js`):** Line 51 executes `return callback(null, true)` even when `origin` does not match `ALLOWED_ORIGINS`. **Recommendation:** Reject disallowed origins (`callback(new Error('Not allowed by CORS'))`) when `ALLOWED_ORIGINS` is configured in production.
3. **[MEDIUM] Webhook Fail-Open When Secrets Unset (`server/controllers/paymentController.js`):** If `STRIPE_WEBHOOK_SECRET` or `RAZORPAY_WEBHOOK_SECRET` is missing, both webhook handlers log a warning and process unverified payloads (`req.body`). **Recommendation:** Return HTTP `503`/`500` in `NODE_ENV === 'production'` if webhook secrets are not configured.
4. **[MEDIUM] `optionalAuth` on Expensive AI Endpoints (`server/routes/aiRoutes.js`):** Routes like `/generate-outline`, `/generate-article-cover`, `/repurpose-article`, `/resume-builder/synthesize`, and `/resume-builder/auto-fix-audit` allow unauthenticated callers (gated only by IP rate limiting). **Recommendation:** Require `auth` for LLM/image synthesis endpoints to prevent anonymous quota abuse.
5. **[MEDIUM] Hardcoded Admin Email vs. Env Var (`server/middlewares/adminAuth.js`, `server/controllers/userController.js`, `client/src/context/AuthContext.jsx`):** `admin@gmail.com` is hardcoded in code instead of reading `process.env.ADMIN_EMAILS`. **Recommendation:** Parse `process.env.ADMIN_EMAILS` on the server and derive client UI visibility from `/api/admin/status`.
6. **[LOW] DNS Rebinding & Redirect SSRF (`server/controllers/aiController.js`):** `extractSourceContent` runs `axios.get(..., { maxRedirects: 5 })` after `validateUrlForSSRF()`, so an HTTP 302 redirect to `127.0.0.1` or `169.254.169.254` would bypass the initial DNS check. **Recommendation:** Set `maxRedirects: 0` or validate redirect targets via Axios `beforeRedirect`.
7. **[LOW] `toggleLikeCreation` / `togglePublishCreation` Read Only Local Store (`server/services/creationService.js`):** `toggleLikeCreation` does not verify `creationId` exists in Supabase if missing from `creations.json`, and `togglePublishCreation` does not enforce ownership inside the service function itself (currently only called by `adminController`). **Recommendation:** Add explicit `user_id` ownership check if ever exposed to non-admin routes.
