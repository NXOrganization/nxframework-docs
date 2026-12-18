# The product — the technical details

For builders. The user guide's [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md),
[chapter 6](user-guide-6-add-a-ready-made-feature.md) and
[chapter 7](user-guide-7-add-a-module-or-a-second-product.md) say what to ask for; this page says
what happens underneath. The commands below are what Claude runs when you ask it. The product's
settings and everyday jobs are on the [Product module page](modules/product.md); the exact form
of the description file is on [Builders: the product description](builders/spec.md).

## Container names

Each container is named `<slug>-<name>` on the host, where the slug is the project's short name
(for example `nxframework-product-app`); the bare name (`product-app`) stays as an alias between
containers. This page uses the bare names.

## What /new-module builds

Run it in the product's folder once `functionality.txt` says what you want (the `REPLACE THIS
FILE` placeholder is gone) and `/use-framework` has run.

1. **It reads the options**: from `functionality.txt`, then the command line, then by asking, in
   short rounds with follow-ups only when they apply (which meter for `metered`, which records for
   `phi`, the other module for a `companion`). A reference to an app that is not part of the
   project is flagged, not guessed. The answers are written back into the file's header.
2. **It shows the summary** (name, archetype, shell, billing, PHI, the roles and who may add, edit
   and remove users, the tenant settings, the feature backlog) and builds nothing until you
   confirm.
3. **It creates the module with the platform spine wired in:** sign-in with two-factor (TOTP)
   codes, the tenancy wall and the tenant settings editor (apps), the Support error channel
   (`reportHandled`), its storage bucket and its MongoDB database (both already provisioned for the
   product), the build identity on `/health`, and, if billing was declared, the Cerberus billing
   client and its entity. It also writes the module's `CLAUDE.md` and
   `_my_stuff/PROJECT_OVERVIEW.md`, and a desktop shortcut that opens the folder.
4. **It registers the product with the platform.** For the product this is mostly done already:
   `install.bat` ships its stack (the app, its database, the environment file, Watchtower), its
   keys and its `app.` address. `/new-module` updates the landing page's entry (title and
   description) and Support's row, and `/review-install` checks the result. A second module with
   its own address is registered in full, router included ([below](#more-than-one-product)).
5. **It verifies:** `/audit-codebase` and `/audit-api` on the new module. Then
   `/install alpha --local-build` brings it up locally (re-run it if the platform was installed
   before the product existed); sign in at `https://app.nxframework.localhost`. On a server:
   `/make-it-so` publishes the image as `:alpha`, `/promote product beta` (or `prod`) moves it on,
   and `/install <env>` or Watchtower picks it up.

**The rules it follows are the knowledge base.** Every rule a module must meet (sign-in, tenancy,
tenant settings, the UI kit, accessibility, legal and privacy, storage, error reporting, billing,
registration, …) is one file in `knowledge\`, listed in the knowledge base's index with when it
applies. `/new-module` applies every rule that fits, shows the list before it builds, writes each
rule's lines into the module's `CLAUDE.md`, and checks each one at the end.

The scaffold ships the spine and none of the features: the `Features to build next` list is the
backlog.

## What the platform gives the product

Never build these yourself:

| Need | Use | Never |
|---|---|---|
| Errors and health | `reportHandled` / `nx.reportHandled` → Support, scrubbed at both ends | log personal data, or let a fault die at stdout |
| Money | push a billable event (charge, usage, subscription) to Cerberus; react to its signed money events | hold a Stripe key or move money in the product |
| Email | the `EMAIL_*` settings the installer writes: the `mail-smtp` bridge with the product's own login when `MAIL_SMTP_APPS` lists `product` (only if nothing it mails can carry health or legal case content: the bridge has no BAA), else your own provider | talk to an email provider from code, or hard-code mail settings |
| Files | the S3 port the scaffold wires | write user files to the container's disk |
| Data | `product-db`, the MongoDB the installer runs beside the product: `MONGO_URL` and `DB_NAME` in its env file (`MONGO_URL` signs in as `product-app`, which can read, write, create and drop databases but cannot manage users or the server; no database password is in the env file); the system-wide data in `DB_NAME`, each tenant in its own database named by its site id (the tenancy rule). It is a one-node replica set, so writes that must land together can use a transaction (`session.withTransaction`) | run a database of your own, keep tenants apart only by a field, or build a connection string from `PRODUCT_DB_PASSWORD` (it no longer reaches the product: [upgrade notes](reference/UPGRADE_NOTES.md)) |
| Sign-in | the scaffold's login + TOTP | build a second auth path |
| Its addresses | `PRODUCT_HOSTS` in its env file: every host the product answers on, the main one (`PRODUCT_SUBDOMAIN`, `app.` by default) first, then each extra label in `PRODUCT_ALIASES`. A product with two faces on one container (a filing tool for some tenants, the whole application for others) picks its shell by the request's `Host` from that list and accepts each as its own origin. `PUBLIC_BASE_URL` stays the main host: links in emails use it | read the host from a header the browser can set (`X-Forwarded-Host`), or start a second container for the second face |
| Talking to another module | a **signed** request (`nx-hmac v2`, from `kits/service-kit/`): every call between modules carries a key id, a timestamp, a one-time nonce and a signature over the method, path and body; the other side checks it before reading anything | send a shared key or a bearer token, or put any secret in the browser |
| The client's address | `req.ip`, with Express `trust proxy` set from `kits/service-kit/trustProxy.js`: the installer writes `TRUST_PROXY_HOSTS=router-app`, so the address the router saw counts only when the request really came through the router (the platform-registration rule, *Its client address*) | read `X-Forwarded-For` yourself, or set `trust proxy` to `true` (the client writes that header) |

## Signed calls between modules

Each pair of modules that talk (the product and Support, the product and Cerberus, mail and
Support, …) has its own secret, made and pinned by the Installer and written only to those two
modules. A captured request can't be replayed or changed, and a module can't pretend to be
another. Pages never hold a secret: an error report from the browser goes to the app's own server,
which signs it and passes it on. `/new-module` sets all of this up for a new module; keys can be
rotated with `ROTATE_SECRETS`. The full rule is the service-auth rule. See also
[Service calls](kits/service-calls.md).

## The UI kit

Every full app follows one UI standard, kept at the root in `kits/ui_default/`:

- **`kits/ui_default/UI_GUIDELINES.md`**: layout for both shells, theme tokens (light and dark),
  controls and input formats, the two-level validation, toasts and save states, writing style,
  records and submissions, roles, privacy on screen and print.
- **`kits/ui_default/cc-notify.js`**: the one popup engine: toasts, confirm and prompt dialogs,
  with the small API `nx.alert(msg, type)` and `await nx.confirm(msg, { ok, type })`. The browser's
  `alert`, `confirm` and `prompt` are never used.
- **`kits/ui_default/cc-assist.js`**: the **assist button**, one floating bell, bottom right, on
  every page: the user's notifications and help for the page shown. Each page writes its help in a
  `help.js`, and a test (`check-help`) fails while any field or button has no description (the
  assist-button rule).

`/new-module` copies the kit into each full app (`ui/shared/`; the ui-kit rule), writes the rule
into the app's `CLAUDE.md` and adds a drift test. To change the standard, edit `kits/ui_default/`
and re-copy it into each app; never edit an app's copy. Support and Cerberus keep their own
consoles. What users see: [UI kit](kits/ui-default.md).

## Kits underneath

All the kits live in `kits/` at the root ([Kits](kits/README.md)). `/new-module` copies a kit in
only when the spec asks for it. A module copies **only the kit parts it uses**, names them in its
`CLAUDE.md` under *Kits used*, and its image carries nothing else from a kit: a headless service
has no UI kit, an app without `docx` has no Word editor or document fonts, and no kit tests, docs
or build sources ever ship (the kits-in-image rule). Each copy is checked against the framework's
by a drift test, so a fix to a kit reaches every product on its next re-copy.

Where each kit's code comes from: the document kit `kits\doc-kit\` (its server part
`kits\doc-kit\server\`), the MCP kit `kits\mcp-kit\`, the docboard kit `kits\docboard-kit\`, the
espanso kit `kits\espanso-kit\` (snippets), the phone kit `kits\phone-kit\`, the service kit
`kits\service-kit\`. Kits that run their own container are switched on in `Installer/secrets.env`
(`PRODUCT_CONVERTER=on` for the converter) and published by `/make-it-so` with the product.

| Kit | Turned on by |
|---|---|
| [UI](kits/ui-default.md) | every full app |
| [Documents](kits/documents.md) | `documents:` |
| [Record features](kits/record-features.md) | `record features:` (`phone`: [A paired phone](kits/phone-kit.md)) |
| [Documents for AI](kits/documents-for-ai.md) | `documents: … mcp` |
| [Document dashboard](kits/docboard.md) | `documents: … docboard` |
| [LLM](kits/llm.md) | `ai:` |
| [AI features](kits/ai-features.md) | `ai:` |
| [Snippets](kits/snippets.md) | `snippets: yes` |
| [Service calls](kits/service-calls.md) | always |
| [Billing for paid providers](kits/billing-kit.md) | `billing:` with `providers:` or `ai:` |
| [Phone calls](kits/voice-kit.md) | `providers: voice_carrier` |
| [AI phone calls](kits/voice-kit.md#ai-phone-calls) | `providers: voice_carrier, voice_agent` |
| [Dictation](kits/voice-kit.md#dictation) | `providers: speech_to_text` |
| [Text messages](kits/sms-kit.md) | `providers: sms_carrier` |
| [Letters by post](kits/mail-kit.md) | `providers: mail_lob` |
| [A paired phone](kits/phone-kit.md) | `record features: phone` |

## More than one product

Several products share the router, Support, Cerberus, mail and storage; each gets its own
subdomain, image, database, bucket and billing entity. Cerberus is multi-product by design (each
product is a revenue segment, not a separate company).

1. **A new folder beside `Product`** at the root, named for the product (for example `Clinic`).
   The first product's folder may be renamed too; `workspace.json` → `product.folder` records the
   first product's folder.
2. **Its `functionality.txt`** in that folder, and a **subdomain** of its own. The first product
   has `workspace.json` `product.subdomain` (`app` by default); to change it, edit that and
   `PRODUCT_SUBDOMAIN` in `secrets.env`, then `/install`.
3. **`/new-module` in that folder.** It builds the module and registers it: its stack in
   `install.bat`, Watchtower, its Support routing row, its Cerberus entity (when billed) and its
   `secrets.env` keys. It also puts it on the router: a vhost for `<subdomain>.nxframework.com`, the
   subdomain on the certificate's name list, and a card in `router/html/products.json` so the
   landing page lists it.
4. **`/install alpha --local-build`**, then `https://<subdomain>.nxframework.localhost`.

**A second face of the same product** is not a second product: list its label in `workspace.json`
`product.aliases` and `PRODUCT_ALIASES` in `secrets.env` (e.g. `filing`), then `/install`. The
router serves it exactly like the main host, from the same container, and it goes on the
certificate and the storage CORS list; a server also needs its DNS record unless the `A *`
wildcard covers it. The install stops on a label the platform or a module already uses.

**Where a new module needs the router.** The router builds its site configs and landing page into
its image, so a new subdomain (say `reports.<domain>`) only works once a rebuilt router runs. On
this machine, `/install alpha --local-build` does it. On a server: `/make-it-so` in `router` and in
the new module, `/promote` them for beta or production, then `/install <env>`, which also re-issues
the certificate with the new name. The product needs none of this: `app.` ships ready.

Products talk to each other only through a handoff or an API, never by reaching into each other's
folders.

## Importing a module

**`/import-module <source> <Folder>`**, instead of `/new-module`. The source is a folder, an
`owner/repo` or a git URL, and it is only read, never changed.

1. **Plan.** It counts the source's history and drafts a **name map**: the old brand, domains,
   image owner, header and setting prefixes, each with this project's name. Other names it finds
   (a partner's domain, a feature's setting prefix) are listed but switched off until you switch
   them on. It names any settings file (`.env`, `app.env`, …) ever committed in the source: its
   values come with the history, so rotate every secret it held. With a UI, it asks whether to
   keep the CSS as is (a declared deviation from the UI standard's look; popups, page help and
   accessibility still apply), convert it (a step that restyles it to
   `kits/ui_default/UI_GUIDELINES.md`), or decide at the gate.
2. **Apply**, once the map is confirmed. The whole history lands under `<Folder>/` (`git log` on
   any file shows its old commits), the names are replaced inside the folder, a `platform.json` is
   drafted with `status: converting` (alpha only), and `<Folder>` joins `workspace.json`
   `modules`. Nothing else changes, and nothing is committed until you say so.
3. **The conversion report**, `<Folder>/_my_stuff/CONVERSION_REPORT.md`: every knowledge rule, met
   or a gap with file and line, and every call to Support, Cerberus, the legal pages, the health
   route or the build identity that does not follow the platform's contract (the module's own
   browser relay, `POST /api/support/report`, is part of that contract, not an old path). Its last
   section splits the work into steps, one session each.
4. **The gate**, `/import-module gate <Folder>`: no gap and no old name left, the module's tests,
   `/audit-api` and its flow on alpha pass, no framework file changed. Then the module becomes
   `active` and installs on beta and production too. A rule the module may keep breaking is not a
   gap once declared and approved: a row in the `## Declared deviations` table of the module's
   `CLAUDE.md` (rule, what differs, why, and `<who>, <date>` in Approved; the module-structure
   rule). A row nobody approved fails the gate.

## The phone app

With `record features: phone`, people pair an Android app that carries the product's name. It is
in `kits/phone-kit/android/`, and each project builds, signs and publishes its own (the README in
that folder has every command):

1. **Settings** in `kits/phone-kit/android/gradle.properties`: `/use-framework` filled in the
   package id (`com.<slug>.phone`, a hyphen becomes `_`), the name and the addresses. The package
   id can never change after the first release.
2. **Build** with JDK 17 and the Android SDK (Android Studio has both). `./gradlew :core:test` runs
   the app's tests.
3. **Sign** with the project's own key: make it once with `keytool`, put its passwords in
   `keystore.properties` (never committed), and keep a copy of both somewhere safe outside the
   machine. Every update must be signed with the same key, or every phone has to reinstall and pair
   again. `./gradlew :app:assembleRelease` writes `dist/phone.apk`.
4. **Publish** at `https://apps.<domain>/phone`: turn on app downloads once (`APPS_DOWNLOADS`;
   [user guide, chapter 10](user-guide-10-publish-an-update.md)), then copy the APK into the
   `apps-downloads` volume. Raise `versionCode` for every new APK; phones then offer the update.

## The imaging module

The framework's optional **imaging** module (`imaging/`) is a headless DICOMweb service. The rule
is the imaging rule in the knowledge base; the API, limits and configuration are in
`imaging/README.md` (Limits, Configuration).

- **Turning it on:** `imaging: yes` in `/new-module` for the product, or `IMAGING=on` in
  `secrets.env` (`<ENV>__IMAGING=on` for one environment). `/new-module` copies the client into the
  product and adds `imaging` to `workspace.json`.
- **Installing:** publish the image once (`/make-it-so` in `imaging/`), then `/install <env>`. The
  install creates the service (`imaging-app`), its database (`imaging-db`, backed up nightly with
  the others: [user guide, chapter 15](user-guide-15-keep-it-safe-and-backed-up.md)), its bucket
  (`imaging`, or `IMAGING_BUCKET`), its own storage key, and the signing keys between the product,
  imaging and Support. Support then watches it and files its errors under **Imaging**.
- **External S3 store** (beta, production): create the bucket and a key limited to it first, and
  set `IMAGING_S3_ACCESS_KEY` / `IMAGING_S3_SECRET`. Encryption at rest: `IMAGING_S3_SSE=AES256`
  (or `aws:kms` with `IMAGING_S3_SSE_KMS_KEY_ID`), or, only when the provider encrypts the bucket
  itself, `IMAGING_ALLOW_UNENCRYPTED=1`; with neither, the install stops. The local store needs
  nothing (the install writes the opt-out: keep that disk encrypted).
- **Deleting:** the product deletes a study, or erases a whole tenant that leaves, through the
  service (the imaging rule); the study is unfindable at once and never comes back from a restore.
- **Backups:** the images are in the bucket, which the nightly backup does not copy: protect it with
  the store's own versioning or replication (a local SeaweedFS: back up its volume). If the
  database is lost, the index can be rebuilt from the bucket (`imaging/README.md`).
- **Switching it off:** with `IMAGING=off` (what `/disable-module imaging` writes) the install stops
  and removes imaging's containers and keeps its database volume, bucket and secrets. A setting
  left empty after an install that had it on only warns.
- **Limits:** each tenant gets a fair share of the upload and retrieve slots, a store has five
  minutes for a whole batch, an image whose descriptive fields are oversized is refused (the
  product shows it as refused), and a search that matches too much is refused until it is
  narrowed. One tenant's malformed uploads slow only that tenant's uploads. A delete and an upload
  into the same study wait for each other, and the client waits out a busy service before
  repeating a delete. The defaults suit a normal product.

## The conversion module

The framework's optional **convert** module (`convert/`) turns Word-type documents (DOC, DOCX, ODT,
RTF) into PDF for every module of a project that combines documents, so that LibreOffice is in one
image instead of each. The rule is in the knowledge base's document-tools rule (*One converter for
several modules*); the API, limits and settings are in `convert/README.md`.

- **When:** one converting module keeps LibreOffice in its own image (`converter: image`, the
  default); two or more share this module (`converter: shared`). `/new-module` asks when `combine`
  is chosen.
- **Turning it on:** list `convert` in `workspace.json` `modules`: it registers with its own
  `platform.json` (key `convert`, container `convert-app`), so nothing in `install.bat` changes. Its
  key is the framework's: a project module named `convert` outside `convert/` stops the compile.
- **A module that uses it:** copies `kits/doc-kit/server/convert-client.js` (drift test), passes
  `make({ nx, caller: '<key>' }).forTenant(<tenant>)` to `combine` as its converter, and lists
  `"convert"` in `secrets.calls` (the product slot is already a caller: `calledBy`). The install
  writes the pair `NXS_<CALLER>__CONVERT_KEY_ID` / `_SECRET` into both `.env` files.
- **Installing:** publish the image once (`/make-it-so` in `convert/`), then `/install <env>`. No
  database, bucket, volume, subdomain or secret of its own; Support watches it as **Document
  conversion**.
- **Bounds** (the companion-pair rule's document-service exception): no published port, every call
  and every answer signed (the answer bound to the request's nonce), a read-only root and a tmpfs
  emptied after each conversion, one log line per call with no document content, and no outbound
  call but Support.
- **Settings:** `CONVERT_MAX_MB` (1–100, 20), `CONVERT_TIMEOUT_SEC` (5–300, 60),
  `CONVERT_CONCURRENCY` (1–4, 1), `CONVERT_QUEUE` (0–50, 8); a value out of range stops its boot.
- **Busy or down:** the client maps it to the converter's `busy` (503 with `Retry-After`) or
  `unavailable`, so `combine` still joins PDFs and names the Word item that needs conversion.
- **Switching it off:** `/disable-module convert` (`<ENV>__MODULES_OFF`), only once no module
  calls it.
