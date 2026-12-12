# Product

Product is your own application: the service the project exists for. The framework ships an
empty, ready slot for it. You describe the product in one text file, and `/new-module` builds it
there with sign-in, tenants, error reporting, storage and billing already wired in.

| | |
|---|---|
| Address | `https://app.nxframework.com` (on this machine: `https://app.nxframework.localhost`) |
| Folder | `Product/`. Its spec is `Product/functionality.txt` |
| Containers | `product-app` (the app), `product-db` (its MongoDB). Optional: `product-converter` (documents for AI) and `product-llm` with its helpers (a self-hosted model) |
| Image | `ghcr.io/nxproject/nxframework_product` |
| Settings | `PRODUCT_*` keys in `Installer/secrets.env`; the `product` block in `workspace.json` (folder, subdomain, mode) |
| Until it is built | `app.` shows a maintenance page |

## What it does for you

**Two modes.** You pick one when you set up the project, and the spec's `archetype` says the same:

| Mode | `archetype:` | What `app.<domain>` serves |
|---|---|---|
| full | `app` | the UI and the API: login with two-factor codes, tenants, your pages |
| headless | `headless` | only `/api/*` and `/health`; any other address goes to the landing page |

**What the platform gives it** ([user guide, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#what-the-platform-gives-your-product)), so
you never build these yourself:

- **Sign-in** (full mode). Email plus a 6-digit code from an authenticator app, with a setup email
  that carries the QR code. The platform owners are `ADMIN_USER` and each `ADMIN_OWNERS` entry. On this machine the code is
  always `999999` (knowledge/sign-in.md).
- **Tenants.** Every product is multi-tenant. A product for one organization simply has one
  tenant. Each tenant has its own database and its own id (like `1A2B3-CXY4Z`); the platform owner
  creates tenants ([user guide, Tenant ids and the system office](user-guide-5-describe-your-product-and-have-it-built.md#tenant-ids-and-the-system-office)).
- **Errors go to Support.** The product reports caught errors with `reportHandled` (in the
  browser, `nx.reportHandled`), and server faults are forwarded too. Each report is scrubbed of
  personal data and appears in [Support](modules/support.md) under "Product".
- **Billing through Cerberus.** With a `billing:` line, the product works out what to charge and
  sends it to Cerberus, which handles Stripe and invoices. The product never holds a Stripe key.
  If Cerberus reports a tenant as locked (unpaid), that tenant can still read but not save
  (knowledge/tenant-billing.md).
- **Files in S3 storage**, in the product's own bucket (`product` by default). Locally that is
  SeaweedFS; on servers your provider's S3 ([user guide, chapter 4](user-guide-4-connect-outside-services.md#file-storage)).
  User files never go to the container's disk.
- **Data** in `product-db`: one system database plus one database per tenant. It is a one-node
  replica set (`rs0`), so the product can use transactions. The product connects with `MONGO_URL`
  only, as the user `product-app`, which may read, write and create or drop databases but cannot
  manage users or the server. Neither database password is in the product's env file: both sit
  in the stack's `.db.env`, which only the container start reads.
- **Mail.** The installer writes the product's mail settings (`EMAIL_*`) into its env file: your
  own mail provider, or the platform's mail bridge if you add `product` to `MAIL_SMTP_APPS`. The
  bridge has no BAA, so use it only when nothing the product mails can carry health or legal case
  content. On this machine every email lands in Mailpit at `http://localhost:8025`.
- **Kits**: ready-made parts (documents, record features, AI, snippets, …) copied in only when the
  spec asks for them ([Kits](kits/README.md)).
- **Its place on the platform**: the `app.` address and certificate, the landing-page card, its
  install stack, image updates by Watchtower, and its signing keys with Support and Cerberus.

## What you set

**The spec, `Product/functionality.txt`.** A header of `key: value` lines (`name`, `archetype`,
`shell`, `phi`, `billing`, `documents`, `ai`, `record features`, `languages`, …), then your
description: who uses it, the roles, the record, the screens and the data it holds. The framework
ships a placeholder that starts with `REPLACE THIS FILE`; until you replace it, the product counts
as "not specified yet". The format and every option are in
[user guide, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#your-products-description-file), with a worked example in
[chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#an-example).

**In `Installer/secrets.env`:**

| Key | What it does |
|---|---|
| `PRODUCT_MODE` | `full` or `headless`. The router reads it to decide what the product's host serves |
| `PRODUCT_SUBDOMAIN` | The product's host label (default `app`): `PUBLIC_BASE_URL` is `https://<label>.<domain>` |
| `PRODUCT_ALIASES` | Optional extra host labels for the same container (e.g. `filing`), for a product with two faces. Each is served exactly like the main label. The product receives every host, main first, as `PRODUCT_HOSTS` (`app.<domain>,filing.<domain>`): pick the shell by `Host`, and accept each as the product's own origin. Mail links and `security.txt` keep the main label |
| `ADMIN_USER`, `ADMIN_FIRST`, `ADMIN_LAST` | The first platform owner: an owner of the system office |
| `ADMIN_OWNERS` | More platform owners, each exactly what `ADMIN_USER` is: `"email,First,Last; email,First,Last"` |
| `PRODUCT_DB_PASSWORD` | Minted. The root password of `product-db` (user `product`), for the installer's own steps; it never reaches the product. The database keeps the password it was created with, so pin it |
| `PRODUCT_DB_APP_PASSWORD` | Minted. The password of `product-app`, the user `MONGO_URL` signs in as. Pin it too; a changed value is put back in step at the database's next start |
| `PRODUCT_JWT_SECRET` | Minted. Signs sign-in sessions; pin it |
| `PRODUCT_S3_BUCKET` | The bucket (default `product`) |
| `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET` | Storage on beta and production (empty locally) |
| `CRB_NXFRAMEWORK_STRIPE_KEY` and the other Stripe keys | Billing, held by Cerberus only ([user guide, chapter 4](user-guide-4-connect-outside-services.md#stripe-quickbooks-online-and-anthropic)) |
| `PRODUCT_CONVERTER`, `PRODUCT_LLM` (and its `PRODUCT_LLM_*` keys) | `on` runs the documents-for-AI converter or the self-hosted model ([Documents for AI](kits/documents-for-ai.md), [LLM](kits/llm.md)) |
| `RESET_ON_BOOT` | Danger, test environments only: `true` asks the product to wipe its data once on its next boot, if your product supports it |
| `PRODUCT_<ANYTHING>` | Your own settings. Every `PRODUCT_*` key reaches the product unchanged, except the two database passwords |

The signing keys between the product and Support or Cerberus (`NXS_PRODUCT__*`, `NXS_*__PRODUCT_*`,
`CRB_PRODUCT_*`) are minted by the installer; leave them empty.

## Everyday jobs

### Build the product the first time

1. Write `Product/functionality.txt` ([user guide, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#write-the-description)).
2. Open `Product` in VS Code, start a Claude session, and type `/new-module`. Answer what it asks,
   check the summary, and confirm. It builds nothing before you do
   ([user guide, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#have-it-built)).
3. It writes the module's `CLAUDE.md` (the rules it follows) and `_my_stuff/PROJECT_OVERVIEW.md`,
   registers the product with the platform, and ends with `/audit-codebase` and `/audit-api`.
4. Run it: `/install alpha --local-build`, then sign in at `https://app.nxframework.localhost`
   with your `ADMIN_USER` email and `999999`.

You get a clean base, not your features. The spec's `Features to build next` list is the backlog.

### Add a feature

One feature per Claude session in `Product`: describe it, let Claude build and test it, check it
in the running app, review the diff, then `/make-it-so` and `/commit-session`. The full loop is
[user guide, chapter 8](user-guide-8-change-how-something-works.md#change-something-in-your-product).

### Add a kit or an option later

Add the line to `functionality.txt` (for example `record features: notes`), then ask Claude in a
`Product` session to apply the matching rule, for example "apply knowledge/record-features.md".
The rules are listed in knowledge/INDEX.md. Adding billing later is a
supported step. Switching `desk` and `sidebar` rebuilds the UI; switching `app` and `headless` is
in effect a new module ([user guide, chapter 8](user-guide-8-change-how-something-works.md#change-your-mind-about-the-products-shape)).

### Add a setting of your own

1. Add `PRODUCT_<NAME>=value` to `Installer/secrets.env` (per environment: `PROD__PRODUCT_<NAME>`).
2. Apply it: `/install reconfig product <env>`.
3. The product reads it from its environment.

### Publish and promote

1. `/make-it-so` in `Product` publishes the image as `:alpha`.
2. `/promote product beta` (or `prod`) moves that same image on. On a server, Watchtower picks it
   up; the first time, run `/install <env>` ([user guide, chapter 11](user-guide-11-put-it-on-a-server.md#the-first-install-on-a-server)).
3. After the first deploy, make sure Support watches the product
   ([Support: Watch the product](modules/support.md#watch-the-product-once-it-is-deployed)).

### Show it to someone elsewhere

`/share` puts your local install on a temporary public link and prints a sign-in code for it
(`999999` does not work through a share). See
[Show it to someone](user-guide-12-show-it-to-someone.md).

## Checking it works

- `https://app.<domain>/health` answers, and its `build.commit` equals the commit you published
  (`git rev-parse --short HEAD`). Pushed is not the same as running.
- Full mode: you can sign in. Headless: `/health` answers, and the bare address goes to the
  landing page.
- A forced error shows up in Support under "Product", with no personal data in it.
- On the host: `docker logs nxframework-product-app`.

## When something goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| `app.` shows a maintenance page | The product isn't built or deployed, or `product-app` is down | Build it (`/new-module`), then `/install alpha --local-build`; on a server, check `docker logs nxframework-product-app` |
| `/new-module` says the product is "not specified yet" | The placeholder spec is still there | Replace `Product/functionality.txt` |
| `/install` lists the product as STALE or unpublished | The image is older than the folder, or was never published | `/make-it-so` in `Product`, then `/promote` for beta or production ([user guide, chapter 11](user-guide-11-put-it-on-a-server.md#install-again-or-change-settings)) |
| `999999` is refused | Not a local install, or you came in through a share | Use the authenticator code, or the share's own code |
| No setup email on a server | The mailbox settings `EMAIL_*` are empty | Fill them in and run `/install reconfig product <env>` |
| `product-db` refuses the app after a reinstall, or stays unhealthy | `PRODUCT_DB_PASSWORD` changed, but the database keeps its first one (its healthcheck signs in, so it never becomes healthy) | Put the original value back in `secrets.env` |
| The install stops: "The product keeps its data in MongoDB (product-db), but the volume … holds PostgreSQL" (or MariaDB) | `product-db-data` was left by another engine | Follow the steps in the message: export what it holds, then keep it aside under another name or remove it, and run the install again. Nothing is deleted for you |
| Product code cannot reach its database after a framework update | It built its own connection string from `PRODUCT_DB_PASSWORD`, which no longer reaches the product (framework Stage 38c) | Use `MONGO_URL` ([upgrade notes](reference/UPGRADE_NOTES.md)) |
| `product-db` stays unhealthy with the right password | The replica set is not a writable primary yet | `docker inspect --format '{{json .State.Health}}' nxframework-product-db` shows what the healthcheck said |
| A tenant can read but every save fails | Cerberus reports the tenant as locked for billing | Settle the account in Cerberus; the lock lifts when Cerberus says so |
| The product's errors are not in Support | The desk opens on "Not handled"; production reports to beta's Support | Set the kind filter to **Handled**; look in beta's Support for production |
| The browser at `app.` jumps to the landing page | Headless mode | Expected: only `/api/*` and `/health` are served |
| Data vanished after an install | `RESET_ON_BOOT=true` was left on | Set it back to `false` |

**Backups.** On a server, the on-demand database capture tool also dumps `product-db`
(`product-mongo.archive.gz`; [user guide, chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#keep-a-copy-of-a-servers-databases)).
It is for test data and moves between environments, not a backup system: plan the product's
production backups with the rest ([chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#what-is-backed-up-stage-by-stage)).

## More detail

- Specifying and building it: [user guide, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md);
  working on it day to day: [chapter 8](user-guide-8-change-how-something-works.md)
- More than one product: [user guide, chapter 7](user-guide-7-add-a-module-or-a-second-product.md#add-a-second-product)
- The rules it follows: knowledge/INDEX.md, especially
  tenancy, error-reporting,
  storage, tenant-billing,
  headless-service and
  platform-registration
- [Kits](kits/README.md) and [the standard product UI](user-guide-5-describe-your-product-and-have-it-built.md#the-standard-look-and-the-help-button)
- Once built: `Product/CLAUDE.md` (written by `/new-module`) and `Product/_my_stuff/generated_docs/`
  (written by `/document-codebase`) for the maintainer view
