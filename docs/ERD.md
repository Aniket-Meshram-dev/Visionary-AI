# Entity-Relationship & Database Schema Design (ERD) — Visionary.ai

> **Database Engine:** PostgreSQL (via Supabase Managed Postgres) + Supabase Auth (`auth.users`) + Local JSON Fallback Stores (`server/data/creations.json`, `server/data/resumes.json`).

---

## 1. Entity-Relationship Diagram (Mermaid)

```mermaid
erDiagram
    AUTH_USERS ||--o{ CREATIONS : "creates (user_id)"
    AUTH_USERS ||--o{ RESUMES : "authors (user_id)"
    AUTH_USERS ||--o{ CREATION_LIKES : "likes (user_id in likes[])"

    AUTH_USERS {
        uuid id PK
        text email
        jsonb user_metadata "plan, free_usage, full_name, headline, bio, avatar_url, preferences"
        timestamptz created_at
        timestamptz last_sign_in_at
    }

    CREATIONS {
        uuid id PK "gen_random_uuid()"
        text user_id FK "auth.uid()::text"
        text prompt
        text content "Markdown, code, JSON resume, or Cloudinary URL"
        text type "article | summary | quick-code | image | resume-review | resume-builder"
        boolean publish "default false"
        text_array likes "default '{}'"
        timestamptz created_at "default now()"
    }

    RESUMES {
        uuid id PK "crypto.randomUUID()"
        text user_id FK
        text title
        text target_role
        text target_company
        text job_description
        jsonb jd_analysis
        jsonb resume_data
        integer ats_score "default 85"
        jsonb ats_breakdown
        text template_id "default tech_modern"
        boolean is_one_page "default true"
        timestamptz created_at
        timestamptz updated_at
    }
```

> **Schema Grounding Note:** `supabase-schema.sql` explicitly defines `public.creations`. The `resumes` entity is persisted in `server/data/resumes.json` and upserted to `supabaseAdmin.from('resumes')` (`server/services/resumeService.js`) if created in Postgres. `AUTH_USERS` is managed by Supabase Auth (`auth.users`) rather than a custom `public.users` table.

---

## 2. Table & Store Dictionary

### 2.1 `public.creations` (Defined in `supabase-schema.sql` + Mirrored in `server/data/creations.json`)

| Column | Postgres Type | Constraints / Default | Purpose |
|---|---|---|---|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | Unique identifier used in `/share/:id` and deletion endpoints |
| `user_id` | `TEXT` | `NOT NULL` | Supabase Auth user UUID serialized as text |
| `prompt` | `TEXT` | `NOT NULL` | Original user prompt or action title (e.g., `ATS Resume Audit for ...`) |
| `content` | `TEXT` | `NOT NULL` | Generated Markdown, code block, JSON string (`resume-builder`), or Cloudinary `secure_url` |
| `type` | `TEXT` | `NOT NULL` | Discriminator: `'article'`, `'summary'`, `'quick-code'`, `'image'`, `'resume-review'`, `'resume-builder'` |
| `publish` | `BOOLEAN` | `DEFAULT FALSE` | Controls visibility on public Community Feed (`/api/user/get-published-creations`) |
| `likes` | `TEXT[]` | `DEFAULT '{}'` | Array of `user_id` strings who liked the creation |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Creation timestamp used for descending feed/history sorting |

*(Note: `generateImage` in `aiController.js` also passes an optional `reference_image` property to `saveCreation()`, which is persisted in `creations.json` when present, though `saveCreation()` currently constructs a fixed 8-field object without forwarding `reference_image` to Postgres.)*

#### Indexes on `public.creations`
1. `idx_creations_user_id` on `(user_id)` — accelerates dashboard & history lookups (`GET /api/user/get-user-creations`).
2. `idx_creations_publish` on `(publish)` — accelerates Community Feed filter (`WHERE publish = true`).
3. `idx_creations_created_at` on `(created_at DESC)` — avoids full sort scans for chronological feeds.
4. `idx_creations_type` on `(type)` — supports tool-type filtering in admin moderation (`GET /api/admin/creations`).

#### Row Level Security (RLS) Policies (`public.creations`)
- **Public Read:** `FOR SELECT USING (publish = true)` — guests and users can view published community items.
- **Owner Read:** `FOR SELECT USING (auth.uid()::text = user_id)` — private creations readable only by owner.
- **Owner Insert:** `FOR INSERT WITH CHECK (auth.uid()::text = user_id)`.
- **Owner Update:** `FOR UPDATE USING (auth.uid()::text = user_id) WITH CHECK (auth.uid()::text = user_id)`.
- **Owner Delete:** `FOR DELETE USING (auth.uid()::text = user_id)`.
- **Backend Bypass:** Server uses `SUPABASE_SERVICE_ROLE_KEY`, which bypasses RLS and enforces authorization in application code (`deleteCreation()`, `auth`, `adminAuth`).

### 2.2 `auth.users.user_metadata` (Supabase Auth Managed JSONB)

Used as the user profile, quota, and subscription state store (`auth.js`, `userController.js`, `adminController.js`):

| Metadata Key | Type | Default | Mutated By |
|---|---|---|---|
| `plan` | `'free' \| 'premium'` | `'free'` | `updateUserPlan()` (Stripe/Razorpay verification & webhooks, VIP promo, Admin override) |
| `free_usage` | `number` | `0` | `incrementUsage()` after non-premium AI generations; Admin override |
| `full_name` / `name` | `string` | Email prefix | Sign-up, `POST /api/user/update-profile` |
| `headline` | `string` | `''` | `POST /api/user/update-profile` |
| `bio` | `string` | `''` | `POST /api/user/update-profile` |
| `avatar_url` | `string` | Dicebear SVG fallback | `POST /api/user/update-profile` (Cloudinary `user_avatars` upload) |
| `preferences` | `object` | `{ defaultTone, defaultLanguage, defaultAspect, autoSave }` | `POST /api/user/update-profile`, `POST /api/user/update-preferences` |

### 2.3 Resume Records (`server/services/resumeService.js` → `server/data/resumes.json` + optional `resumes` table)

Stores structured ATS resumes: `id`, `user_id`, `title`, `target_role`, `target_company`, `job_description`, `jd_analysis` (JSON), `resume_data` (JSON), `ats_score` (number), `ats_breakdown` (JSON), `template_id`, `is_one_page` (boolean), `created_at`, `updated_at`.

---

## 3. Data Lifecycle & Scaling Considerations

1. **Write Path (`saveCreation`):** Generates UUID (`crypto.randomUUID()`), prepends to `server/data/creations.json`, and attempts `supabaseAdmin.from('creations').insert([newCreation])`.
2. **Read Path (`getUserCreations`, `getPublishedCreations`, `getCreationById`):** Queries Supabase first; if Supabase returns an empty array or errors, falls back to `server/data/creations.json`.
3. **Like & Publish Path (`toggleLikeCreation`, `togglePublishCreation`):** Currently reads/mutates `server/data/creations.json` to compute the next `likes` array or `publish` boolean, then updates Supabase by `id`.
4. **Known Scaling Bottlenecks (Interview Talking Points):**
   - **`TEXT[]` for `likes`:** Simple for small/medium feeds without a join table, but doesn't store like timestamps and requires rewriting the full array on toggle; concurrent likes can overwrite each other without `array_append`/`array_remove` SQL atomicity. At scale, replace with a normalized `creation_likes(creation_id, user_id, created_at)` junction table with composite PK `(creation_id, user_id)`.
   - **`user_id` stored as `TEXT` instead of `UUID` FK:** Chosen for compatibility with legacy string IDs (e.g., Clerk migration), preventing a native Postgres `FOREIGN KEY REFERENCES auth.users(id)` cascade constraint.
   - **Admin & Stats Queries:** `getAllUsers` and `getAdminOverview` call `supabaseAdmin.auth.admin.listUsers({ perPage: 1000 })`, and `getPlatformStats()` reads `creations.json` directly—at 10k+ users, move metrics to SQL aggregate queries or materialized views.
   - **Ephemeral Disk on PaaS:** Because `resumeService.js` reads exclusively from `resumes.json` and `creationService` mutates `creations.json` on toggle, `resumes` should be formalized as a Supabase Postgres table (`supabase-schema.sql`) and local JSON fallback retired for stateless multi-instance production.
