# Vaaani — External Accounts & Secrets Setup

Work this checklist top to bottom. Tiers are ordered by **when you actually need each service** in the 14-week sprint plan. Don't pre-provision everything on day 1 — sign up just-in-time per tier so credentials don't expire or rate-limit before launch.

Every secret listed here lands in **Doppler** (project: `vaaani`, configs: `dev`, `staging`, `prd`). The repo never ships with an `.env` file; `pnpm dev` pulls secrets via `doppler run`.

> Founder email of record everywhere: **amlantripathy124@gmail.com**. Use a unique strong password per service and store in a password manager (1Password recommended).

---

## Legend

- 🟥 **Blocker** — Sprint cannot start without this.
- 🟧 **Important** — Sprint can scaffold without it, but feature is gated.
- 🟨 **Defer-ok** — Can be created the week the feature lands.

## Tier-by-tier order of operations

| Tier | When | Services |
|------|------|----------|
| 0 | Before Sprint 1 | GitHub, Doppler, Vercel, Neon, Upstash, Clerk, Inngest, Anthropic, OpenAI, Sentry, PostHog, Better Stack, Fly.io |
| 1 | Sprint 2 (Media Kit) | Meta Developer + Instagram Graph |
| 2 | Sprint 4 (Outreach) | Google Cloud (Gmail), Microsoft Entra (Outlook), LinkedIn Developer |
| 3 | Sprint 5 (Conversations) | Meta Messenger webhooks (extension of Tier 1) |
| 4 | Sprint 6 (Calendar) | Google Calendar (extension of Tier 2), Microsoft Calendar, OneSignal |
| 5 | Sprint 7 (Money + Contracts) | Razorpay, Cashfree, DocuSign or PandaDoc, Stripe (planned) |
| 6 | Optional | ElevenLabs (voice), Replicate (Flux) |

---

# Tier 0 — Foundation (before Sprint 1)

## 0.1 🟥 GitHub

1. Confirm org/user `30Am` exists at https://github.com/30Am (sign in / create).
2. Create private repo **`Vaaani`** (no template, no license yet; we'll add MIT later if needed).
3. Add SSH key from this Mac: `ssh-keygen -t ed25519 -C "amlantripathy124@gmail.com"` then paste `~/.ssh/id_ed25519.pub` at https://github.com/settings/keys.
4. Install `gh` CLI (`brew install gh`), then `gh auth login`.
5. Branch protection on `main`: settings → branches → require PR + 1 review + green CI. (Set after first push so the rule has something to protect.)

**Secrets to capture:** none yet — `gh auth` stores its own token.

## 0.2 🟥 Doppler — secrets vault

1. Sign up at https://doppler.com (free tier is fine for solo founder).
2. Create project **`vaaani`** with three configs: `dev`, `stg`, `prd`.
3. Install CLI: `brew install dopplerhq/cli/doppler` then `doppler login`.
4. In the repo root later: `doppler setup -p vaaani -c dev`.
5. Create a Doppler service token for CI (Doppler dashboard → Access → Service Tokens). Save it as a **GitHub Actions secret** named `DOPPLER_TOKEN_STG` and `DOPPLER_TOKEN_PRD`.

**Doppler is the single source of truth.** Every secret below lives there, not in `.env`.

## 0.3 🟥 Vercel — frontend hosting

1. Sign up at https://vercel.com with GitHub.
2. Install team free plan; create team **`vaaani`**.
3. Install CLI: `brew install vercel-cli`, then `vercel login`.
4. *Do not link the project yet* — link it after `apps/web` exists in Sprint 1 (`vercel link` from within `apps/web/`).

**Doppler keys:** `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` (org + project IDs are generated after first `vercel link`).

## 0.4 🟥 Neon — Postgres + pgvector

1. Sign up at https://neon.tech (free tier supports pgvector).
2. Create project **`vaaani`**, region **AWS Asia Pacific (Mumbai)** (`ap-south-1`).
3. Enable pgvector: in SQL editor run `CREATE EXTENSION IF NOT EXISTS vector;`.
4. Create branches: `main` (prod), `staging`, `dev`.
5. Copy three connection strings (pooled + direct for each branch).

**Doppler keys per config:**
- `DATABASE_URL` — pooled connection string (used by Drizzle at runtime)
- `DATABASE_URL_DIRECT` — direct (non-pooled) string (used by migrations)

**Gotcha:** Neon connection strings include `sslmode=require` — keep it. Drizzle migrations need the direct URL, not the pooled one.

## 0.5 🟥 Upstash — Redis (rate limiter + queue cache)

1. Sign up at https://upstash.com.
2. Create Redis database **`vaaani-dev`**, region **AWS ap-south-1 (Mumbai)**, eviction `noeviction`, TLS on.
3. Repeat for `vaaani-stg` and `vaaani-prd`.

**Doppler keys per config:**
- `UPSTASH_REDIS_REST_URL`
- `UPSTASH_REDIS_REST_TOKEN`

**Why two creds:** the rate limiter (`packages/limiter`) uses Upstash's REST client so it works from edge functions; the worker can fall back to the standard `redis://` URL if needed (also surfaced in the dashboard).

## 0.6 🟥 Clerk — auth (email + Google + Instagram OAuth)

1. Sign up at https://clerk.com.
2. Create application **`Vaaani`** with environments `Development`, `Staging`, `Production`.
3. Enable strategies: **Email + password**, **Google**, **Instagram**. (Instagram OAuth here is for sign-in *only* — the Instagram Graph permissions for media kits flow through Meta Developer in Tier 1; do not confuse them.)
4. Set redirect/allowed origins to `http://localhost:3000` and (later) `https://vaaani.ai`.
5. For Instagram OAuth Clerk needs a Meta app ID/secret — you'll fill that in after Tier 1.

**Doppler keys per config:**
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
- `CLERK_SECRET_KEY`
- `CLERK_WEBHOOK_SIGNING_SECRET` (for user.created → row in `users` table)

## 0.7 🟥 Inngest — durable background jobs

1. Sign up at https://inngest.com.
2. Create environment **`vaaani`** with dev/branch/prod.
3. Generate signing key + event key per env.

**Doppler keys per config:**
- `INNGEST_EVENT_KEY`
- `INNGEST_SIGNING_KEY`

**Note:** Inngest Cloud auto-syncs functions from the `main` branch on push — we register the URL `https://api.vaaani.ai/api/inngest` (or `apps/api`'s preview URL) in the Inngest dashboard once the API service is up.

## 0.8 🟥 Anthropic — Claude Sonnet 4.6 + Haiku 4.5

1. Sign up at https://console.anthropic.com.
2. Add payment method, set spend limit ($200/mo to start).
3. Create two API keys: `vaaani-dev`, `vaaani-prd`.
4. Model IDs to use: `claude-sonnet-4-6` (primary reasoning), `claude-haiku-4-5-20251001` (high-volume tagging).

**Doppler keys per config:**
- `ANTHROPIC_API_KEY`

## 0.9 🟥 OpenAI — embeddings + GPT-5 fallback

1. Sign up at https://platform.openai.com.
2. Add payment, set $100/mo cap.
3. Create API key `vaaani-{env}`.
4. Models: `text-embedding-3-large` (3072 dims, must match `vector(3072)` in `brands.niche_embedding`), `gpt-5` (creative fallback).

**Doppler keys per config:**
- `OPENAI_API_KEY`

## 0.10 🟧 Sentry — error tracking

1. Sign up at https://sentry.io (Team plan, free tier okay through demo).
2. Create org **`vaaani`**, two projects: `vaaani-web` (Next.js) and `vaaani-api` (Node).
3. Generate auth token for sourcemap uploads.

**Doppler keys per config:**
- `NEXT_PUBLIC_SENTRY_DSN_WEB`
- `SENTRY_DSN_API`
- `SENTRY_AUTH_TOKEN` (sourcemap upload; not in client bundle)
- `SENTRY_ORG=vaaani`
- `SENTRY_PROJECT_WEB=vaaani-web`
- `SENTRY_PROJECT_API=vaaani-api`

## 0.11 🟧 PostHog — product analytics

1. Sign up at https://posthog.com (EU cloud preferred for India GDPR-adjacent posture; pick the region you'll keep).
2. Create project **`vaaani`**.
3. Define initial events list in the UI: `signup_completed`, `media_kit_generated`, `outbound_sent`, `brand_reply_received`, `meeting_booked`, `deal_closed`.

**Doppler keys per config:**
- `NEXT_PUBLIC_POSTHOG_KEY`
- `NEXT_PUBLIC_POSTHOG_HOST` (e.g. `https://eu.i.posthog.com`)

## 0.12 🟧 Better Stack — logs + uptime

1. Sign up at https://betterstack.com (Logtail + Uptime, free tier).
2. Create **5 uptime checks**: api, web, webhooks-meta, webhooks-gmail, webhooks-linkedin (use placeholder URLs for now; update once deployed).
3. Create a Logtail source per service: `vaaani-web`, `vaaani-api`, `vaaani-worker`, `vaaani-webhooks`, `vaaani-agent`.
4. Slack integration: connect to your founder Slack workspace for alerts.

**Doppler keys per config:**
- `LOGTAIL_SOURCE_TOKEN_WEB`
- `LOGTAIL_SOURCE_TOKEN_API`
- `LOGTAIL_SOURCE_TOKEN_WORKER`
- `LOGTAIL_SOURCE_TOKEN_WEBHOOKS`
- `LOGTAIL_SOURCE_TOKEN_AGENT`

## 0.13 🟧 Fly.io — backend hosting (api, webhooks, agent, billing, worker fallback)

1. Sign up at https://fly.io (verify with card, $5 monthly credit on Hobby plan).
2. `brew install flyctl` then `flyctl auth login`.
3. Create org **`vaaani`** (or use personal).
4. *Do not create apps yet* — `flyctl launch` runs per-service in Sprint 1 inside each `apps/*/fly.toml`.
5. Primary region **`bom`** (Mumbai); secondary **`iad`** (US East) for the api service per the architecture diagram (Section 4.1).

**GitHub Actions secret:** `FLY_API_TOKEN` (from `flyctl auth token`).

---

# Tier 1 — Sprint 2 (Media Kit V0.1)

## 1.1 🟥 Meta Developer — Instagram Graph API

> Meta is the longest-pole regulatory step. **Start the app-review process the day Sprint 2 begins** — approval can take 1–3 weeks for `instagram_manage_insights`.

1. Sign in at https://developers.facebook.com with your Meta business account (link the Vaaani Facebook page first if you haven't; you need a Page connected to receive Messenger webhooks in Sprint 5).
2. Create app: type **Business**, name **Vaaani**, contact email **amlantripathy124@gmail.com**.
3. Add products: **Instagram Graph API**, **Messenger API for Instagram**, **Webhooks**.
4. Request permissions (in Development Mode first, App Review later):
   - `instagram_business_basic`
   - `instagram_manage_insights`
   - `instagram_manage_messages` *(Sprint 5)*
   - `pages_messaging` *(Sprint 5)*
5. Configure OAuth redirect: `https://<your-clerk-instance>/v1/oauth_callback` and `http://localhost:3000/api/auth/callback/instagram`.
6. Generate App Secret and Verify Token for webhooks (store both).
7. App Review submission: prepare a 60-sec screencast showing creator signing in → media kit generated → public URL.

**Doppler keys per config:**
- `META_APP_ID`
- `META_APP_SECRET` *(used by `verifyMetaSignature` in `apps/webhooks/src/meta.ts`)*
- `META_WEBHOOK_VERIFY_TOKEN` *(random string you choose; Meta echoes it back on subscription)*
- `INSTAGRAM_GRAPH_API_VERSION=v22.0`

**Gotcha:** the test Instagram account you use during Development Mode must be a **Professional account (Business or Creator)** and have the blue tick *or* be added as a tester explicitly. Plain consumer accounts won't return `is_verified` correctly.

---

# Tier 2 — Sprint 4 (Outreach Engine)

## 2.1 🟥 Google Cloud — Gmail API

1. https://console.cloud.google.com → create project **`vaaani-outreach`**.
2. Enable APIs: **Gmail API**, **Google Calendar API** *(used in Sprint 6)*, **Cloud Pub/Sub** *(for Gmail push notifications)*.
3. OAuth consent screen: External, app name **Vaaani**, scopes `gmail.send`, `gmail.readonly`, `calendar.events`, `calendar.readonly`. Add test users until verification clears.
4. Create OAuth 2.0 Client ID (Web application). Redirect URIs: `http://localhost:3000/api/oauth/google/callback` and `https://vaaani.ai/api/oauth/google/callback`.
5. Gmail Pub/Sub: create topic `gmail-push`, subscription `gmail-push-sub`, grant `gmail-api-push@system.gserviceaccount.com` publisher role.

**Doppler keys per config:**
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `GOOGLE_PUBSUB_TOPIC=projects/vaaani-outreach/topics/gmail-push`
- `GOOGLE_PUBSUB_SUBSCRIPTION=projects/vaaani-outreach/subscriptions/gmail-push-sub`

**Verification:** Google requires brand verification + a security review for `gmail.send` outside test users. Submit the moment Sprint 4 starts — review takes 4–6 weeks. Build against test users in the meantime.

## 2.2 🟥 Microsoft Entra — Outlook (Microsoft Graph)

1. https://entra.microsoft.com → register an app **Vaaani**.
2. Supported account type: **Accounts in any organizational directory and personal Microsoft accounts**.
3. Add permissions (Delegated): `Mail.Send`, `Mail.Read`, `Calendars.ReadWrite`, `offline_access`.
4. Redirect URI: `http://localhost:3000/api/oauth/microsoft/callback` and prod equivalent.
5. Generate a client secret (expires 24mo; renewal goes in Doppler).

**Doppler keys per config:**
- `MICROSOFT_CLIENT_ID`
- `MICROSOFT_CLIENT_SECRET`
- `MICROSOFT_TENANT_ID=common` *(for personal + work accounts)*

**Webhooks:** Microsoft Graph subscriptions require a public HTTPS endpoint to validate. Plan a Fly.io tunnel or ngrok for local development.

## 2.3 🟥 LinkedIn Developer

1. https://developer.linkedin.com → create app **Vaaani**.
2. Associate with a Vaaani company page (create at https://linkedin.com/company if needed; you need ≥1 admin).
3. Request products:
   - **Sign In with LinkedIn using OpenID Connect** — auto-approved
   - **Marketing Developer Platform** — manual review, 1–4 weeks
   - **Sales Navigator API** — optional, if/when InMail volume requires it
4. Redirect URIs: `http://localhost:3000/api/oauth/linkedin/callback`, prod equivalent.

**Doppler keys per config:**
- `LINKEDIN_CLIENT_ID`
- `LINKEDIN_CLIENT_SECRET`

**Constraint:** Vaaani sends max 20 LinkedIn connection requests/week per creator. InMail requires the creator's own Premium/Sales Nav plan — we never pay for it. Document this in onboarding copy so creators aren't surprised.

---

# Tier 3 — Sprint 5 (Conversations)

Already covered by Tier 1 — just toggle on the Messenger API for Instagram product in the Meta app and subscribe to webhook fields:
- `messages`
- `message_postbacks`
- `messaging_referrals`

Webhook callback URL: `https://webhooks.vaaani.ai/meta` (Fly.io app deployed in Sprint 5). Verify token reuses `META_WEBHOOK_VERIFY_TOKEN` from Tier 1.

---

# Tier 4 — Sprint 6 (Calendar + Push)

## 4.1 🟨 Google Calendar / Microsoft Calendar

Already enabled in Tier 2.1 and 2.2. No new keys.

## 4.2 🟧 OneSignal — push notifications (web + PWA)

1. Sign up at https://onesignal.com.
2. Create app **Vaaani**, platform: **Web Push** + **iOS PWA** (Apple's Web Push starting iOS 16.4).
3. Configure Safari + Chrome web push, upload icon assets.

**Doppler keys per config:**
- `NEXT_PUBLIC_ONESIGNAL_APP_ID`
- `ONESIGNAL_REST_API_KEY`

---

# Tier 5 — Sprint 7 (Money + Contracts)

## 5.1 🟥 Razorpay — creator subscription billing

1. Sign up at https://razorpay.com (India entity required; KYC needs PAN, GST, bank).
2. Switch to test mode while building.
3. Create three subscription plans: **Starter $40/mo**, **Pro $130/mo**, **Elite $400/mo** (price in INR; conversion to USD shown on dashboard for marketing).
4. Register webhook URL: `https://api.vaaani.ai/webhooks/razorpay`. Events: `subscription.authenticated`, `subscription.charged`, `subscription.cancelled`.

**Doppler keys per config:**
- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`
- `RAZORPAY_WEBHOOK_SECRET`

**KYC reality:** Razorpay activation can take 3–7 days after document upload. Start this no later than Sprint 6.

## 5.2 🟥 Cashfree — escrow for closed deals

1. Sign up at https://cashfree.com → Payment Gateway + Payouts + **Escrow** product (escrow is a separate KYC).
2. Test mode while building. Whitelist webhook IP / endpoint.
3. Webhook events: `payment.captured`, `payout.processed`, `escrow.released`.

**Doppler keys per config:**
- `CASHFREE_APP_ID`
- `CASHFREE_SECRET_KEY`
- `CASHFREE_WEBHOOK_SECRET`

## 5.3 🟧 DocuSign **or** PandaDoc — e-signature

Pick one. Decision criterion in handover: **India pricing**.

| Option | India Price (approx) | API quality | Recommendation |
|--------|---------------------|-------------|----------------|
| PandaDoc | $35/user/mo (Essentials, no API) — $65/user/mo (Business, with API) | Good REST, embedded signing | Better for solo founder volume |
| DocuSign | $40/user/mo Standard — eSignature API plans start ~$300/mo | Industry standard, embedded signing | Better only if enterprise brands demand it |

**Doppler keys (whichever you pick):**
- `DOCSIGN_API_KEY` *(or `PANDADOC_API_KEY`)*
- `DOCSIGN_WEBHOOK_SECRET` *(or PandaDoc equivalent)*

## 5.4 🟨 Stripe — international payments (planned, post-V1)

Skip for V1 launch — handover marks it "planned". Sign up when first non-India creator paid plan lands.

---

# Tier 6 — Optional / V1+

## 6.1 🟨 ElevenLabs — voice cloning (warm conversations only, opt-in)

**Compliance warning from handover:** voice cloning is forbidden for cold outreach. Only build this when an opt-in warm-call flow lands post-Sprint 7.

1. Sign up at https://elevenlabs.io, Pro plan.
2. Multilingual v2 voice model.

**Doppler keys per config:** `ELEVENLABS_API_KEY`.

## 6.2 🟨 Replicate — Flux 1.1 Pro for image gen

Only used if the media kit ever needs generated lifestyle imagery. Defer.

**Doppler keys per config:** `REPLICATE_API_TOKEN`.

---

# After every signup

After each tier:

```bash
# Push the new keys into Doppler dev config
doppler secrets set ANTHROPIC_API_KEY=sk-... -p vaaani -c dev
# Repeat for stg / prd

# Verify locally
doppler run -- env | grep ANTHROPIC
```

# Cross-cutting GitHub Actions secrets

Add these once at the GitHub repo level (Settings → Secrets and variables → Actions), used by CI/CD:

| GH Actions Secret | Source |
|-------------------|--------|
| `DOPPLER_TOKEN_STG` | Doppler service token (config: stg) |
| `DOPPLER_TOKEN_PRD` | Doppler service token (config: prd) |
| `FLY_API_TOKEN` | `flyctl auth token` |
| `VERCEL_TOKEN` | https://vercel.com/account/tokens |
| `VERCEL_ORG_ID` | `vercel link` output |
| `VERCEL_PROJECT_ID` | `vercel link` output |
| `TURBO_TOKEN` *(optional)* | Vercel remote cache for Turborepo |
| `TURBO_TEAM` *(optional)* | Vercel team slug |

# Compliance posture for every external account

- **MFA on every account.** No exceptions. Use a hardware key or TOTP, not SMS.
- **Founder-only access during V0** — no shared logins, no team adds until first hire.
- **Audit log every credential rotation** into `audit_log` table once it exists (Sprint 1) with `action='credential_rotated'`.
- **Never paste secrets into the repo, into chat, into LLM context, or into screenshots.**

# When this checklist is done

- All Tier 0 services have Doppler secrets in `dev` config.
- `doppler run -- env` shows ~30 keys when run inside the repo root.
- GitHub Actions has the cross-cutting secrets above.
- You're ready to start Sprint 1: monorepo scaffold + compliance package skeletons + first `pnpm dev` boot.

Ping me when Tier 0 is fully provisioned and I'll scaffold Sprint 1.
