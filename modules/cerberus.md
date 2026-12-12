# Cerberus

Cerberus is the platform's billing service. Your products work out what to charge; Cerberus bills
it through your one Stripe account, decides who is locked out for not paying, keeps the books in
an append-only ledger and copies receivables to QuickBooks Online.

| | |
|---|---|
| Address | `https://cerberus.nxframework.com` (local: `https://cerberus.nxframework.localhost`); the operator console is at `/console` |
| Containers | `cerberus-app` (the service) and `cerberus-db` (PostgreSQL 16, its own database) |
| Image | `ghcr.io/nxproject/nxframework_cerberus` |
| Settings | `Installer/secrets.env`, section `# ── Cerberus (billing)`; QuickBooks, rates, the security policy and operators are stored in Cerberus itself |
| Maintainer docs | Cerberus/_my_stuff/generated_docs/ |

## What it does for you

- **One Stripe account for every product.** Your company has one Stripe account (entity
  `nxframework`). Each product is a revenue segment of it (the first one is entity `product`), not
  a separate company, so there is no Stripe Connect and no money moves between products. Products
  hold no Stripe keys at all.
- **Invoices and charges.** A product pushes a billable amount; Cerberus creates the Stripe invoice
  (with net terms, 15 days by default) or charges a saved card at once, and collects it.
- **Credit limits and lockout.** A client is locked when it is on manual hold, its subscription
  failed or was cancelled, it has an overdue or written-off balance, or it is over its credit limit.
  Cerberus tells the product, and the product degrades that tenant to read-only: reads still work,
  changes are refused until the bill is paid (knowledge/tenant-billing.md).
- **Usage and provider costs.** Products report metered use (and costs such as AI tokens); Cerberus
  prices them from rate tables you set and invoices each closed month.
- **Renewal and trial reminders.** For a plan of a year or more, and for a free trial, Cerberus
  emails the client's billing address before it renews or the trial turns paid: the product, the
  amount, the date and how to cancel online. Once per renewal; monthly plans get none (and
  today's plans are monthly). Cancelling stays one call for your product, behind the same
  sign-in as subscribing ([user guide, chapter 4](user-guide-4-connect-outside-services.md#stripe-quickbooks-online-and-anthropic)).
- **An append-only ledger.** Every charge, refund, dispute and payout is one ledger row. Rows are
  never edited; a correction is a new row.
- **QuickBooks Online.** Receivables are mirrored to QuickBooks as invoices, and closed there when
  they are paid or voided. Refunds and disputes are not synced; record those in QuickBooks by hand.
- **Stored secrets are encrypted.** Stripe keys, QuickBooks tokens and sign-in seeds are sealed
  with AES-256-GCM under `CERBERUS_DATA_KEY`.

Stripe and QuickBooks stay your systems of record. Cerberus is the layer between them and your
products, and the only place money actions start.

### The console

Sign in at `https://cerberus.<domain>/console` with your email and a 6-digit authenticator code.
Operators have one of three roles: **viewer** (reports), **operator** (also money actions) and
**admin** (everything).

| Page | Who | What it is for |
|---|---|---|
| Dashboard | everyone | Income per product: net revenue, collected, outstanding, overdue, refunds, chargebacks; a banner for undelivered money-events |
| Ledger | everyone | Every ledger row, by product and kind |
| AR aging | everyone | Every open and overdue receivable, by days past due |
| Operations | operator, admin | Disputes, refunds, and a client's credit limit, net terms and manual hold |
| Overview | admin | Each product (entity) and whether its Stripe and channels are configured. Read-only: the Installer registers products |
| Apps | admin | A product's tenants, its system settings, and its product and per-tenant rate tables |
| Service markups | admin | The platform-wide root of the rate chain (Site → Product → Service markups), for the services your products use; **Model prices**: what each AI model costs per 1M tokens |
| Security | admin | One breach-contact and suspicious-access policy, shared by every product |
| Operators | admin | Add operators, set roles, reset an operator's authenticator |
| Audit | admin | Every privileged console action: who, what, when, from where |

## What you set

In `Installer/secrets.env` (key names from `secrets.env.template`; `<CONST>` is your slug in
capitals, `NXFRAMEWORK` here):

| Key | What it is | Who fills it |
|---|---|---|
| `CRB_NXFRAMEWORK_STRIPE_KEY` | Your Stripe restricted secret key | you ([chapter 4](user-guide-4-connect-outside-services.md#stripe-quickbooks-online-and-anthropic)) |
| `CRB_NXFRAMEWORK_STRIPE_WH` | The webhook's signing secret (`whsec_…`) | you |
| `CRB_NXFRAMEWORK_STRIPE_ACCT` | The Stripe account id (`acct_…`) | you |
| `ALPHA__CRB_NXFRAMEWORK_STRIPE_KEY` | A test key for alpha only (any key can be overridden per environment this way) | you, optional |
| `CERBERUS_DATA_KEY` | The 64-hex key that encrypts every stored secret | `/use-framework`; **keep it pinned and backed up** |
| `CERBERUS_ADMIN_SECRET` | The Bearer secret for the admin API (`/admin/*`, `/reports/*`) | `/use-framework` |
| `CERBERUS_PG_PASSWORD` | The database password | `/use-framework` |
| `CRB_PRODUCT_INBOUND_SECRET`, `CRB_PRODUCT_OUTBOUND_SECRET` | The product's channel with Cerberus | `/use-framework` |
| `NXS_PRODUCT__CERBERUS_*`, `NXS_CERBERUS__PRODUCT_*`, `NXS_CERBERUS__SUPPORT_*` | Signing keys between Cerberus, the product and Support | `/use-framework` |
| `PRODUCT_CERBERUS_EVENTS_URL` | Where the product receives Cerberus's signed events (default `http://product-app:3000/api/accounting/events`) | leave empty |
| `ADMIN_USER`, `ADMIN_FIRST`, `ADMIN_LAST` | The first console admin (the first platform owner) | `/use-framework` |
| `ADMIN_OWNERS` | More console admins: every platform owner is seeded (`"email,First,Last; …"`) | leave empty |

Without the Stripe key, Cerberus runs but bills nothing; the install says so. Generated keys and
how to rotate them: Installer/README.md.

**`CERBERUS_DATA_KEY` is the one key you must never lose or change.** Without it, the stored
Stripe keys, QuickBooks tokens and operator sign-in seeds cannot be read. `ROTATE_SECRETS`
refuses it. Back it up together with the database.

Not in `secrets.env`: QuickBooks app credentials (entered through the admin API, below), rates,
the security policy and operators (in the console).

## Everyday jobs

### Sign in for the first time

- **Local install:** enter `ADMIN_USER` and the code `999999` ([This machine](user-guide-11-put-it-on-a-server.md#this-machine)).
- **Server:** enter `ADMIN_USER`, click **email me the authenticator setup**, scan the QR code from
  that email into your authenticator app, then sign in with its code.

### Step away from the console

After 30 minutes without activity (15 when `workspace.json` `compliance` holds `cmia`;
`SESSION_IDLE_MINUTES`, set by the install) the console **locks** instead of
signing you out: the screen is covered, and the page under it keeps what you were doing. Enter
your current authenticator code to carry on. **Lock** in the header locks it at once. Five
wrong codes sign you out; the session still ends 12 hours after sign-in.

### Add an operator

**Operators** → email, name, role → **Add operator**. The setup email goes to that address. To
replace a lost phone, click **Reset TOTP** on their row.

### Connect Stripe

1. Follow [chapter 4](user-guide-4-connect-outside-services.md#stripe-quickbooks-online-and-anthropic):
   the three `CRB_<CONST>_STRIPE_*` keys and the webhook endpoint
   `https://cerberus.<domain>/webhooks/stripe/<slug>`.
2. Send the webhook these events: `charge.*`, `invoice.*`, `charge.dispute.*`, `payout.paid`,
   `payout.failed`, `refund.failed`, `charge.refund.updated`, `customer.subscription.*`
   (which includes `customer.subscription.trial_will_end`) and `invoice.upcoming`. Before you
   sell a yearly plan or a trial, also turn on **Upcoming renewal events** in Stripe (Billing →
   Subscriptions and emails); without it Stripe never sends `invoice.upcoming`.
3. Run `/install <env>`. It registers the Stripe account and the product with Cerberus on every run.
4. **Overview** shows the products; Stripe's webhook page should show successful deliveries.

Stripe must reach the webhook over the internet, so a local install receives no Stripe events.

### Connect QuickBooks Online

There is no console screen for this; use the admin API with `CERBERUS_ADMIN_SECRET`
(`H="Authorization: Bearer $CERBERUS_ADMIN_SECRET"`). Each product connects its own QuickBooks company.

1. Create an Intuit app with the redirect URI `https://cerberus.<domain>/qbo/callback`.
2. Save its credentials: `curl -H "$H" -H "Content-Type: application/json" -d '{"clientId":"…","clientSecret":"…","env":"production"}' https://cerberus.<domain>/admin/qbo/product/config`
   (`env` is `sandbox` or `production`).
3. `curl -H "$H" https://cerberus.<domain>/admin/qbo/product/connect` returns `authUrl`. Open it
   within 10 minutes, in the browser you will finish in, and approve in Intuit.
4. `curl -H "$H" https://cerberus.<domain>/admin/qbo/product/status` should show `connected: true`.

### Set prices for metered use

**Apps** → choose the product → **Product rate table** (or **Site rate table** for one tenant).
Leave a cell empty to inherit from **Service markups**; `0` is a real zero. Usage with no price is
held, not billed, until you enter one; the next close bills it.

Service markups lists only the provider services a product uses (its rate template carries the
line) and names the rest. A product starts using Lob, Twilio or ElevenLabs by adding that line to
its template; see provider-costs.

**Which lines a product has.** The lines come from the project's file
`Cerberus/rates.d/<entity>.json`, or from the built-in template when there is no file. That
includes the product's own per-unit lines, such as a charge per filing, which the product reports
as usage. Change the file, then publish Cerberus (`/make-it-so` in `Cerberus`). The format is in
rates.d/README.md. If a file is malformed, Cerberus refuses to
start and names each problem in its log and in Support. The file holds no prices: you enter them
here.

### Price AI use

Every AI call the product makes is reported with its model and token counts (ai-kit, through
billing-kit), on the **AI — tokens** line. **Service markups → Model prices**: for each model the
product runs, enter what it costs in dollars per 1M input and output tokens.

- **llm** is the self-hosted model. There is no provider bill, so pick a price that recovers the
  GPU or host: for example the host's monthly cost divided by the millions of tokens it serves in a
  month. The model id is its LLM catalog id (e.g. `qwen3-32b-awq`).
- **anthropic** rows hold Anthropic's list prices.
- A model with no price is not free: its calls are held and bill as soon as you save a price.
- Then set the markup on the **AI — tokens** line (Service markups, or per product / tenant on
  **Apps**). **Fixed $** there is added once per call, not per token.

### Change a client's credit, or put it on hold

**Operations** → choose the product → **Credit & hold**: the client's external id (the tenant's id),
a credit limit in cents (empty = unchanged), net terms in days (1–3650), **Manual hold**. Cerberus
recomputes the lockout at once and tells the product. Every change is audited.

### Refund a payment

Refunds start only here; a product cannot start one. **Operations** → **Refund**: the Stripe
charge (`ch_…`) or PaymentIntent (`pi_…`), an amount in cents (empty = full), a reason. A second
refund of the same amount within 15 minutes asks you to confirm it is really a second refund.

### Answer a dispute

**Operations** → **Load open disputes** → choose one. Cerberus shows the evidence it could match.
Add your own fields if it matched nothing, then **Submit evidence** or **Accept (concede)**. Watch
the **Due by** date.

### Read and export the books

**Dashboard** for totals, **Ledger** for rows, **AR aging** for who owes what. For a CSV:
`curl -H "$H" "https://cerberus.<domain>/reports/ledger.csv?from=2026-01-01&to=2026-12-31"`
(add `&entity=product` for one product).

### Change a setting or add a product

- A changed key in `secrets.env`: `/install reconfig cerberus [env]`, or `/install <env>` for Stripe keys.
- A second product: `/new-module` registers its Cerberus entity ([chapter 7](user-guide-7-add-a-module-or-a-second-product.md#add-a-second-product)).
  Pick its id once: renaming an entity later creates a second one.

### Back it up

Back up the Cerberus database **and** `CERBERUS_DATA_KEY`, stored apart: a database restored
without its key cannot open any stored secret. What each environment needs, and the capture tool
(`cerberus-postgres.sql.gz`), are in [chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#what-is-backed-up-stage-by-stage).

## Checking it works

- `https://cerberus.<domain>/health` answers `"ok":true` and the deployed commit.
- `https://cerberus.<domain>/ready` answers 200; 503 means the database is down, `degraded` means
  many recent errors.
- The console **Dashboard** shows no undelivered money-events banner.
- **Overview** shows each product with Stripe, outbound and inbound configured.
- In Support, nothing new from the Cerberus system.
- On a server, `docker logs nxframework-cerberus-app` shows `[cerberus]` boot lines and no `OBSERVABILITY DEGRADED`.

## When something goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| Container stops at boot: `CERBERUS_DATA_KEY is not set` or `malformed` | The key is missing or not 64 hex | Restore the original key in `secrets.env`, `/install`. Never mint a new one for an existing database |
| `Could not decrypt …` in the log | The wrong `CERBERUS_DATA_KEY` for this database | Restore the original key. If it is lost: `/install` (re-seals the Stripe keys), reconnect QuickBooks, **Reset TOTP** for every operator |
| Charges answer 409 "Stripe account … is not configured" | No Stripe key | Set `CRB_<CONST>_STRIPE_KEY`, `/install <env>` |
| Stripe shows webhook 400s | Wrong endpoint or signing secret | Endpoint `/webhooks/stripe/<slug>`; re-set `CRB_<CONST>_STRIPE_WH`, `/install <env>` |
| Stripe shows webhook 503s | A temporary failure while reacting | Usually clears on Stripe's retry; check Support |
| Dashboard banner: undelivered money-events | The product was down for about a day, or rejects the signature | Fix the product, then re-drive each: `curl -X POST -H "$H" https://cerberus.<domain>/admin/outbox/<id>/redrive` |
| Support alert: a renewal or trial reminder "was not delivered" or "could not be sent" | No `EMAIL_*` settings (spooled), or the client has no email | Set the `EMAIL_*` keys and `/install <env>`, or add the client's email; a failed send is retried on its own |
| A client is not locked after an unpaid invoice | The overdue check runs hourly (and 3 minutes after boot) | Wait for the next run; check the receivable in **AR aging** |
| Usage "HELD" in Support | No unit rate or cost for that line | Enter it on **Apps** or **Service markups** |
| AI cost "HELD (unpriced_model)" in Support | The model has no price | **Service markups → Model prices**: add the model; held calls bill at once |
| QuickBooks status shows `needsReauth` | Intuit refused the refresh token | Repeat the connect steps 3–4; unmirrored invoices catch up hourly |
| Nobody can sign in to the console | No admin seeded, or every admin is locked | Set `ADMIN_USER` and `/install`; to unlock: `curl -X POST -H "$H" -H "Content-Type: application/json" -d '{"email":"…"}' https://cerberus.<domain>/console/api/bootstrap-unlock` |
| `cerberus.<domain>` shows "Cerberus is temporarily unavailable" | `cerberus-app` is restarting or down | `docker logs nxframework-cerberus-app`; `/install <env>` to recover |

More symptoms: the Cerberus runbook (`Cerberus/_my_stuff/generated_docs/operations.md`).

## More detail

- Cerberus maintainer docs (`Cerberus/_my_stuff/generated_docs/README.md`): architecture,
  business rules (`Cerberus/_my_stuff/generated_docs/business-rules.md`) (lockout, ledger, refunds),
  the console (`Cerberus/_my_stuff/generated_docs/modules/console.md`),
  QuickBooks (`Cerberus/_my_stuff/generated_docs/modules/qbo.md`),
  operations (`Cerberus/_my_stuff/generated_docs/operations.md`).
- How a product bills through Cerberus: knowledge/tenant-billing.md
  and the `billing` option in [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#what-you-can-choose).
- Installing and reconfiguring: [chapter 11](user-guide-11-put-it-on-a-server.md#install-again-or-change-settings).
