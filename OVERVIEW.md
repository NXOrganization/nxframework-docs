# NXframework — Overview

NXframework is a product and the small platform that runs it. The platform gives the
product what every serious web service needs from day one — a secure front door, error
intake, billing, email and file storage — so the product can focus on its own work.

This page explains what the pieces are, how a request moves through them, and how a
project goes from a fresh copy to a running installation. Each module has its own
maintainer docs in `<module>/_my_stuff/generated_docs/`. Click a module name below for its user guide.

## The modules

| Module | What it is | Address |
|---|---|---|
| **[router](modules/router.md)** | The only public entry point: nginx terminating TLS for every name, plus the static landing page and its "Request access" form. | `nxframework.com` (apex) and every subdomain |
| **[Product](modules/product.md)** | The root service — what the project is actually for. Runs as `product-app`. Full mode serves its UI and API; headless mode serves only `/api/*` and `/health`. | `app.nxframework.com` |
| **[Support](modules/support.md)** | Error and health intake for every service, the staff desk that triages them, security alerts, and an optional autofix runner. | `support.nxframework.com` |
| **[Cerberus](modules/cerberus.md)** | Billing: one Stripe account, products as revenue segments, invoices, usage, credit limits and lockout, an append-only ledger, and QuickBooks Online. Stored secrets are encrypted at rest. | `cerberus.nxframework.com` |
| **[mail](modules/mail.md)** | Email: a submission bridge (`mail-smtp`) that apps send through, sending via Cloudflare Email Sending, and the Inbox webmail on Cloudflare Workers. | `inbox.nxframework.com` |
| **imaging** (optional) | A DICOMweb service for products that keep clinical images (X-ray, CT, MR, ultrasound): stores, finds and returns them for the product, one tenant per signed call; bytes in the object store, index in its own Postgres. Off until a project turns it on (`IMAGING=on`; [User guide](user-guide-7-add-a-module-or-a-second-product.md#medical-images-the-imaging-module), `imaging/README.md`). | none (reached only inside the platform) |
| **convert** (optional) | Turns Word documents (DOC, DOCX, ODT, RTF) into PDF for every product of the project that combines documents, so one copy of LibreOffice serves them all. Signed calls only, one tenant each; nothing kept. Off until a project lists it in `workspace.json` `modules` ([User guide](user-guide-7-add-a-module-or-a-second-product.md#word-documents-to-pdf-shared-the-conversion-module), `convert/README.md`). | none (reached only inside the platform) |
| **[Storage](modules/storage.md)** | An S3-compatible object store. Locally and on alpha it is SeaweedFS (`storage-s3`); elsewhere a provider's S3 (AWS S3, DigitalOcean Spaces, …). | `s3.nxframework.com` (local/alpha only) |
| **[Installer](modules/installer.md)** | Turns one `secrets.env` into every stack's configuration and brings the platform up on a target. Not a running service. | — |

Every service except the Installer is a Docker image (`ghcr.io/nxproject/nxframework_<module>`)
built from its own folder of the one repository and deployed by tag: `:alpha`, `:beta` or `:prod`.

## How a request flows

```mermaid
flowchart LR
  B[Browser] -->|HTTPS| R[router: nginx]
  R -->|apex| L[landing page]
  R -->|app.| P[product-app]
  R -->|support.| S[support-app]
  R -->|cerberus.| C[cerberus-app]
  R -->|s3. local/alpha| O[storage-s3]
  P -->|errors, health| S
  C -->|errors| S
  P -->|charges, usage| C
  C -->|signed money events| P
  P -->|mail| M[mail-smtp]
  S -->|alerts, sign-in codes| M
  C -->|sign-in codes| M
  P -->|files| O
```

- **TLS everywhere.** The router holds the certificates (Let's Encrypt on a server, a
  local CA on your machine) and reaches each service by container name on the shared
  Docker network. A service that is down shows a maintenance page; the front door stays up.
- **Errors go to Support, scrubbed.** Each service forwards its errors through a scrubbed
  channel, and Support scrubs again at the sink: personal data is not stored in error reports.
- **Money goes through Cerberus.** A product computes what to charge and pushes a billable
  event; Cerberus creates the invoice, books the ledger row, and tells the product back
  through an HMAC-signed event.

## Environments and targets

There are three environments, each with its own domain, its own image tag and its own
**target** — the place it runs. Targets can change at any time.

| Environment | Typical target | Domain |
|---|---|---|
| alpha | `local` — this machine (Docker Engine: inside WSL 2 on Windows, native on Linux) | `nxframework.localhost` |
| beta | a Linux host on DigitalOcean, AWS, Azure, Google Cloud or your own box | a staging domain |
| production | a Linux host on AWS, Azure or Google Cloud (with a signed BAA) | `nxframework.com` |

A local install is a full platform on your machine: `https://nxframework.localhost`,
`https://app.nxframework.localhost`, … with a local certificate authority and every email
caught by Mailpit at `http://localhost:8025`. It is for building and testing with made-up
data only. See [Where a stage can run](user-guide-11-put-it-on-a-server.md#where-a-stage-can-run) in the user guide for what each target needs.

## Configuration

`Installer/secrets.env` is the **single source** of configuration and secrets (it is never
committed; `secrets.env.template` lists every key). One file serves all environments:
`ALPHA_…`, `BETA_…`, `PROD_…` keys exist where values differ by name, and any other key can
be overridden for one environment as `PROD__<KEY>`. `install.bat` is the only thing that
turns it into each stack's environment file.

## The life of a project

```mermaid
flowchart LR
  F[copy of the framework] -->|/use-framework| N[named project + TO_DO.md]
  N -->|/new-module in Product| P[product built from functionality.txt]
  P -->|/install alpha --local-build| A[running on this machine]
  A -->|/target production aws| T[production target set]
  T -->|/install production| PR[running in the cloud]
  P -->|/make-it-so per module| I[images in GHCR, :alpha]
  I -->|/promote all prod| IP[:prod images]
  IP --> PR
```

1. **Make the project.** Get a fresh copy of the framework with `clone.bat`
   ([user guide, chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#a-new-project-of-your-own-clone)) and run `/use-framework` in it. It asks for the
   name, domain, GitHub owner and repo, and targets, rewrites every placeholder, mints
   fresh local secrets (no secret from the copy is ever kept), creates ONE git repository at
   the root — the root files and every module folder — and writes `TO_DO.md` with every
   remaining manual step ([user guide, chapter 3](user-guide-3-start-a-project.md)).
2. **Build the product.** Run `/new-module` in the product's folder (`Product`). It reads
   `functionality.txt`, asks for whatever is missing, applies every rule in `knowledge/` that
   fits, and builds nothing until you confirm ([user guide, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)).
3. **Run it locally.** `/install alpha --local-build` builds the images from your folders
   and starts everything on your machine.
4. **Publish images.** `/make-it-so` in a module builds its image and pushes `git-<sha>`
   and `:alpha` to GHCR. A server only pulls, so every module (router, Support, Cerberus, mail,
   the product) is published once before the first server install. `/promote` then moves the
   tested images to `:beta` or `:prod`, the tags those environments run, without rebuilding.
5. **Go to a real target.** `/target production aws` records the host, domain and storage
   for production; the provider steps are appended to `TO_DO.md`. Then `/promote all prod --from alpha`
   (or from `beta` once there is a beta) and `/install production`.
6. **Keep it current.** `/install <env>` re-provisions all stacks idempotently;
   `deploy.ps1 reconfig <stack>` changes one stack's configuration; on servers, Watchtower
   pulls new images by tag.

## Compliance posture

The platform is built for workloads that may carry health or student records:

- TLS on every address, HSTS, a strict CSP on the landing page.
- Error reports are scrubbed of personal data before storage; the Request access form
  takes structured fields only.
- Billing credentials, tokens and sign-in seeds are encrypted at rest (AES-256-GCM).
- Each environment's data stays in that environment; a local install never holds real data.
- **Legal pages are the project's own files.** The documents are Markdown in `router/legal/`:
  privacy, terms, cookies, refunds, data rights, accessibility and security. The router serves
  them at `/legal/` on every site, and every login and the landing footer link to them. A data
  processing agreement and (with HIPAA) a Business Associate Agreement are built too, unlinked,
  for customers who ask.
- **No trackers.** Only strictly necessary cookies are used, and there are no analytics or
  advertising tools, so no consent banner is needed.
- **Accessibility.** Every UI targets WCAG 2.2 AA (`knowledge/accessibility.md`).
- **Licences and SBOMs.** `THIRD_PARTY_NOTICES.md` lists every third-party licence each image
  ships, and `sbom/` holds a CycloneDX software bill of materials per image.
- **Card data stays with Stripe.** No screen asks for a card number, so the platform stays out
  of card-data scope (PCI DSS SAQ A); a test in every app checks it.
- **Security reports.** `/.well-known/security.txt` and a Security page tell researchers how to
  report a weakness; [PATCHING](reference/PATCHING.md) and the
  [incident runbook](reference/INCIDENT_RESPONSE.md) say what happens next.
- **SOC 2 and ISO 27001.** The platform is not certified and cannot be: those cover your
  company. [The controls map](reference/CONTROLS_MAP.md) shows, control by control, what the
  framework already does and what you must still do.

What the platform cannot do for you — a BAA with the cloud provider, a named security
officer, backup retention, breach-notification contacts, FERPA/COPPA/SOPIPA obligations
for student data — is listed in the project's `TO_DO.md`.

## Where to go next

| You want to… | Read |
|---|---|
| Build the product day to day (the Claude Code workflow, commands, testing, deploys) | [User guide, chapter 8](user-guide-8-change-how-something-works.md) |
| Install or change a target | [User guide, chapter 11](user-guide-11-put-it-on-a-server.md), ../Installer/README.md |
| Describe your product (`functionality.txt`, desk vs sidebar, …) | [User guide, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md) |
| Give someone a copy, or get one | [User guide, chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md) |
| Everything you need to do, in order | [USER_GUIDE.md](USER_GUIDE.md) |
| Know the rules every module follows (sign-in, tenancy, tenant settings, errors, billing, …) | ../knowledge/INDEX.md |
| Understand one module | `<module>/_my_stuff/generated_docs/README.md` |
| See every manual step left | `TO_DO.md` (in a project made from the framework) |
| Work on a module with Claude | that module's `CLAUDE.md` |
