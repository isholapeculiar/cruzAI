CRUZAI 1.3.1 — SEARCH, SECURITY, BILLING AND ADMIN UPDATE
======================================================

This is a local-testing update built on the latest supplied multi-user/security
version. It includes the existing cruzAI chat, Tavily search, Cloudflare AI,
conversation history, social-media specialist, image upload/generation/editing,
camera capture, generated-image sharing/download, and account separation,
plus the changes below. This release also improves
search-quality decisions and fixes edge cases found during a cross-feature review.

IMPORTANT: LOCAL TESTING ONLY
-----------------------------
Do not expose this build to the public and do not run it on 0.0.0.0. It is not a
production security certification. Actual Paystack API calls, card payments,
recurring charges and live webhook delivery have NOT been tested here.

BACK UP BEFORE INSTALLING
-------------------------
1. Stop the current cruzAI server with Ctrl+C in its Anaconda Prompt.
2. Copy the entire existing cruzAI project folder to a safe backup location.
3. At minimum, separately preserve:
   - .env
   - cruzai_memory.db
   - media/
   - website/logo.png
4. Keep that backup until the updated application has passed your own local
   browser checks.

INSTALL
-------
1. Extract this ZIP file.
2. Copy cruzAI.py into the root of your existing cruzAI project folder,
   replacing the old cruzAI.py.
3. Copy website/index.html into the existing website folder, replacing the
   old index.html.
4. The .env.example file is a reference only. Do NOT rename it to .env and do
   NOT overwrite your existing .env.
5. Do NOT replace cruzai_memory.db, media/, or website/logo.png.
6. Users will need to sign in again because the updated authentication uses
   HttpOnly cookies rather than JavaScript-readable session tokens.

RUN
---
Open Anaconda Prompt and run:

    conda activate anaconda-2026.07
    cd /d "C:\Users\HP\OneDrive\Documents\cruzAI"
    python -m uvicorn cruzAI:app --host 127.0.0.1 --port 8001

Then open:

    http://127.0.0.1:8001

Do not close the Anaconda Prompt while using cruzAI.

ADMINISTRATOR ACCESS
--------------------
- On an empty local database, the first account registered becomes admin.
- Existing accounts and the current admin role are preserved in an existing DB.
- The admin sees ADMIN · UNLIMITED and bypasses per-account plan quotas for
  Tavily, AI requests and image requests.
- Shared provider safety caps still apply to the admin and every other user.
  They prevent one account from exhausting the installation's shared provider
  capacity.
- Default shared caps are 900 app-metered Tavily points/month, 50 Cloudflare
  AI requests/day, and 10 Cloudflare image requests/day. They can be adjusted
  in .env after reviewing the provider capacity you have actually purchased.
- The admin can still manually assign Free, Starter or Pro to a user. Manual
  admin plan assignments are treated as administrator overrides and do not
  expire automatically. Active real automatic billing must be cancelled in
  Paystack before an administrator can manually override that account.

Per-account limits for non-admin accounts:

    Free:    20 Tavily points/month; 30 AI requests/day; 3 image requests/day
    Starter: 100 Tavily points/month; 100 AI requests/day; 15 image requests/day
    Pro:     300 Tavily points/month; 250 AI requests/day; 40 image requests/day

Cloudflare request counts are NOT Neurons. The current integration does not
reliably expose exact per-user Neuron consumption. Check the Cloudflare
Dashboard for actual Neuron use.

SEARCH QUALITY UPDATE
---------------------
- Search detection includes common factual questions and age/biography phrasing.
- cruzAI performs a basic Tavily search first to control cost.
- It evaluates relevance, usable evidence, and source diversity rather than
  relying only on result count or snippet length.
- If evidence is weak, it performs at most one advanced Tavily retry, merges
  and de-duplicates the sources, and ranks the combined results.
- Good basic results do not trigger the more expensive retry.
- If evidence remains weak or the retry is unavailable, the model is instructed
  to state uncertainty instead of presenting unverified details as facts.
- Identity lookups extract at most the strongest selected page after both
  search passes, avoiding a duplicate extract request during the retry.

LOCAL PAYMENT SIMULATION (NO REAL MONEY)
----------------------------------------
To test the new billing screens without a Paystack account or a real charge:

1. Open your existing .env in a text editor.
2. Add this line:

       CRUZAI_LOCAL_PAYMENT_TESTS=true

3. Make sure PAYSTACK_SECRET_KEY is not set while using the fake local mode.
   Do not paste secrets into ChatGPT or into frontend code.
4. Restart cruzAI.
5. Sign in with a normal non-admin account, open Usage dashboard, choose
   Starter or Pro, choose Manual or Automatic renewal, and press Continue.
6. Confirm the local simulation prompt. It marks a fake payment successful;
   it does not contact Paystack and does not charge money.
7. Check the plan, renewal mode and payment history in the Usage dashboard.

The local Automatic option simulates the initial plan activation only. It does
not run real monthly billing cycles or send real cancellation/renewal webhooks.
Those lifecycle events require Paystack test-mode integration and a reachable
webhook endpoint.

Local fake payments are automatically unavailable in production and are
unavailable whenever a Paystack secret key is configured. They must never be
used as a public payment mechanism.

PAYSTACK INTEGRATION — WHEN AN ACCOUNT IS READY
-----------------------------------------------
A parent/guardian should handle the Paystack account setup and any real payment
operations while you are under 18. Keep all secret keys private; never send
them in chat, screenshots, frontend JavaScript or source-control repositories.

Prices have deliberately NOT been invented. The optional settings are shown
in .env.example. Add them to your existing .env only when decided:

- PAYSTACK_MODE=test for test integration; production requires live mode.
- PAYSTACK_SECRET_KEY is backend-only.
- PAYSTACK_WEBHOOK_SECRET is the webhook signing secret for the same Paystack
  environment (the newer whsec_ signing secret is preferred).
- PAYSTACK_PUBLIC_BASE_URL must be the public HTTPS origin in production.
- PAYSTACK_STARTER_PRICE_KOBO and PAYSTACK_PRO_PRICE_KOBO are amounts in kobo.
  For example, NGN 1,000 is 100000 kobo.
- PAYSTACK_STARTER_PLAN_CODE and PAYSTACK_PRO_PLAN_CODE are required for
  automatic monthly renewal. Each Paystack plan must be monthly, NGN, and have
  exactly the amount configured in cruzAI.

Payment behavior implemented:
- Manual renewal: a one-time checkout; cruzAI grants a paid month only after
  server-side verification confirms the reference, success status, NGN
  currency and exact expected amount.
- Automatic renewal: checkout uses the configured monthly Paystack plan code.
  The server validates that the plan amount, currency and interval match the
  configured price before starting checkout. A second pending checkout of
  either renewal type is blocked for 30 minutes to reduce accidental duplicate
  charges or subscriptions; stale pending records are marked abandoned.
- Automatic renewal can be managed/cancelled through Paystack's secure
  subscription-management link. Paystack webhook confirmation switches the
  account to manual renewal while preserving paid access until the paid-through
  period expires.
- Successful recurring charges extend access; failed-payment events update
  the billing status. The current UI shows that status; email notifications
  are not configured in this build.
- Plan expiry is checked on authenticated requests. Manual renewals require the
  user to complete a new checkout after expiry.
- Users can see their recent payment history. The administrator can see recent
  payments across accounts.
- Duplicate payment references and duplicate webhook events are handled
  idempotently.

Paystack's webhook URL for a public HTTPS deployment will be:

    https://YOUR-DOMAIN/api/paystack/webhook

Configure that exact endpoint in Paystack after deploying to a publicly
reachable HTTPS host. Paystack's modern timestamped signature is validated
against the raw request body; the server also verifies successful transactions
before granting paid access. The app checks Paystack plan configuration before
automatic checkout. Consult the official Paystack transaction, subscription,
plan and webhook documentation when configuring the real account.

SECURITY CHANGES
----------------
- Session tokens are stored hashed in SQLite and delivered to the browser in
  HttpOnly, SameSite=Lax cookies (so Paystack can redirect back to the app);
  production cookies are Secure.
- Passwords use PBKDF2-SHA256 with per-password salts.
- Login and registration throttling is stored in SQLite, survives server
  restarts, and coordinates processes sharing the same database file.
- Cookie-authenticated state-changing requests require same-origin intent. SameSite=Lax permits the top-level Paystack return navigation while the Origin check continues to protect state-changing requests.
- Security response headers, a restrictive same-origin Content Security
  Policy, request-size checks, and production-only HSTS are enabled.
- API docs/OpenAPI endpoints are disabled when CRUZAI_ENV=production.
- The first production administrator registration requires the private
  CRUZAI_ADMIN_BOOTSTRAP_KEY. Remove that key from .env after creating the
  first administrator.
- User conversation and attachment queries remain account-scoped.
- Uploaded and provider-generated images are checked for decodability and
  excessive dimensions; private image responses use no-store caching.
- Mobile camera capture and device-file selection share the same validated
  image-upload flow. Generated images have download links and use the device's
  native file-sharing sheet where supported; unsupported browsers are directed
  to download the image instead. Image sharing does not create public URLs.
- Successful payment grants are serialized in SQLite to prevent concurrent
  callback/webhook delivery from granting the same payment twice.
- Subscription event handling accounts for subscription.create arriving before
  charge.success, and cancellation-at-period-end preserves paid access.
- Billing actions derive the account from the authenticated session; the
  browser cannot choose another user's account to receive a plan.
- Paystack secrets are never sent to the browser.

PUBLIC-LAUNCH LIMITATIONS — DO NOT SKIP
--------------------------------------
This update is not ready to expose publicly. Before launch, complete a separate
production deployment/security review, including at least:

- HTTPS behind a correctly configured reverse proxy, trusted-host rules and
  correct production cookie/HSTS settings.
- A production database and shared rate-limit store (SQLite throttling works
  across processes sharing one DB file, but not across multiple hosts).
- Email verification, password recovery and account notification delivery.
- A shared reservation-based quota system for multi-host/high-concurrency
  deployments; current SQLite checks are appropriate for local testing and
  a single-host trial, but simultaneous requests can briefly race the usage
  checks before their successful usage events are recorded.
- Persistent private image storage, access controls and tested backups.
- Production secrets management, log redaction, monitoring and restore tests.
- Public HTTPS Paystack webhook delivery tests, real test-mode transaction
  verification, recurring renewal/cancellation/failure tests, and then a
  separately approved live-mode launch.
- A controlled first-admin setup and registration policy for the deployed
  domain.

The app should remain bound to 127.0.0.1 during this local test phase.

CHECKS RUN ON THIS PACKAGE
--------------------------
- Python syntax compilation passed.
- Frontend JavaScript syntax check passed with Node.js.
- Isolated FastAPI tests passed for first-admin registration, administrator
  unlimited individual quotas, shared-cap enforcement, regular-user limits,
  local manual and automatic checkout simulations, payment idempotency,
  payment history, expiry downgrade, manual renewal-mode changes, administrator
  plan overrides, admin-only access, persistent rate limiting, secure cookie
  attributes, production bootstrap-key protection, and rejection of local
  fake payments in production.
- Timestamped Paystack webhook signature validation and unauthenticated webhook
  delivery/deduplication passed in isolated tests.
- Tests used temporary databases and did not modify your real .env,
  cruzai_memory.db, media folder or logo.
- No real Paystack, Cloudflare or Tavily API calls, real payments, real webhook
  deliveries or live browser session were performed as part of these checks.


VERSION 1.3.1 ADMIN DASHBOARD ADDITIONS
--------------------------------------
- The administrator Usage dashboard now lists each account's current-month Tavily points, search/extract counts, today's AI request count, and today's image request count.
- Per-account plan limits and remaining balances are displayed. Administrator individual quotas are shown as unlimited; shared provider caps still apply.
- Each account shows its subscription renewal mode, status, paid-through date when available, registration date, conversation count, and payment-record count.
- Administrators can still change non-admin account plans using the existing plan selector. The administrator's own plan selector is intentionally omitted.
- A read-only plan and pricing overview is added for the administrator. It does not create a purchase flow for the admin.
- Usage month/day windows are normalized using SQLite UTC date functions to handle both legacy SQLite timestamps and ISO-format event timestamps consistently.
- Existing user billing controls, payment history, search, chat, image, and conversation features are retained.
