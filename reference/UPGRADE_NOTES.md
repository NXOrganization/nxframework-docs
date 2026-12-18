# Upgrade notes

Framework changes that your project's **own code** may have to follow: a value your product or
module read that the framework no longer gives it, a contract that changed shape. Everything
else a framework update brings needs nothing from you beyond `/framework-update` and the install
it names.

`/framework-update` shows the entries an update adds, both in its plan (before anything changes)
and in its final report. Newest first. Each entry says who is affected, what to change and how to
check it.

## 2026-12-18 — One shared converter for Word documents (optional)

- **Who:** a project with **two or more** modules that combine documents (`documents: combine`),
  each carrying LibreOffice in its own image. A project with one such module, or none, needs
  nothing.
- **What changed:** the framework has a new optional module, `convert` (`convert/`), that turns
  DOC, DOCX, ODT and RTF into PDF for every module of the project, so LibreOffice lives in one image.
  It is off until `convert` is listed in `workspace.json` `modules`. Its client,
  `kits/doc-kit/server/convert-client.js`, plugs into `combine` as its converter
  (`make({ nx, caller }).forTenant(tenant)`). The name `convert` is now the framework's: a module
  of yours with that key, outside `convert/`, stops the install's compile; rename it first.
- **Do (only if you want to share it):** ask Claude to share one converter between your modules.
  For each module: copy the client with its drift test, pass it to `combine`, add `"convert"` to
  `secrets.calls` in its `platform.json` (the product needs none), and remove the LibreOffice line
  and `SOFFICE_BIN` from its `Dockerfile`. Then list `convert` in `modules`, publish it once
  (`/make-it-so` in `convert/`) and the modules, and install.
- **Check:** `node Installer/platform-modules.mjs --root . --check` lists `convert`; after the
  install, each calling module's `.env` holds `NXS_<MODULE>__CONVERT_KEY_ID`, and combining a Word
  document with a PDF in a record gives one PDF.

## 2026-12-18 — A person check on sign-in and sign-up; per-user API limits; Cloudflare in front

- **Who:** every product or module of yours that a person signs in to, or that has an API, and every
  project with a beta or production stage on a server.
- **What changed:** three platform rules (sign-in, API rate limits, Cloudflare in front), made to
  stop tools that copy a person's sign-in from their browser and pull data through the API with a
  script:
  - **Sign-in, the "email me the authenticator setup" request and every sign-up form** send a
    Cloudflare Turnstile token with the form; the server checks it before it reads the account
    (success, hostname and action all required). A failed check is 403 `Could not confirm you are a
    person. Try again.`, never counted against the account's lockout; Cloudflare unreachable is
    503 (fail closed). The keys are the platform's `TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY`,
    which the install writes into each module's `.env` (a registered module asks with
    `"turnstile": true` in `platform.json`); a local install gets Cloudflare's test keys.
  - **Every API route** is limited per IP before sign-in and **per signed-in user** after it, each
    with a minute and an hour window; background requests (`X-NX-Background: 1`) have their own
    bucket.
  - **A route that programs call** (a provider's webhook, a signed call, a token API) is declared in
    `platform.json` `edge.machinePaths` and **refuses a session cookie**: these are the only routes
    Cloudflare's bot protection lets through.
  - **The Installer** writes the Turnstile pair and any `API_RATE_*` limits you set into each
    module's `.env`, has a new `EDGE_ONLY` setting per stage (the server answers only Cloudflare),
    and `deploy.ps1 edge-rules <env>` prints the Cloudflare rules to paste. The landing page's
    Request access now refuses a Turnstile answer that does not name its own action.
  - **The Support desk and the Cerberus console** check the token on their sign-in and setup-email
    requests, with one shared file, `kits/service-kit/turnstile.cjs`. A module of yours copies that
    file unchanged and checks the token the same way (`/new-module` does it for a new module; the
    kit's README shows how).
  - **The Support desk and the Cerberus console** now have these limits: per address, 600 requests
    a minute and 12 000 an hour (10 and 60 on sign-in), and per signed-in person 120 a minute and
    1 800 an hour (30 and 900 for the page's own timed requests). A person who uses up the hour
    shows up in the Support desk as "Hourly request budget spent". Their machine routes (Support's
    signed intake, Cerberus's Stripe webhook and app API) refuse a request that carries a browser
    session. Cloudflare now lets only Support's `POST /api/v1/errors` past its bot check, not all of
    `/api/v1/`: re-paste the skip rule that `deploy.ps1 edge-rules <env>` prints.
  - **The Inbox** checks the token on its sign-in and its setup-link request too (Inbox patch 0018).
    The install passes the same `TURNSTILE_*` pair to the Inbox's deploy; without it the deploy warns
    and Inbox sign-in answers *Sign-in is unavailable right now*. If the Inbox's address is not under
    the stage's domain, add it to the widget's hostnames. The Accessibility page is now linked under
    every sign-in (`router/legal/legal.json`), where the sign-in cards say help can be found.
  - **The Inbox** limits each signed-in person too (Inbox patch 0019): 120 requests a minute and
    1 800 an hour, 30 and 900 for the page's own timed requests, with the same 429 answer as the
    other modules, and a report in Support ("hourly request budget spent") when someone spends the hour. `API_RATE_USER_*` and `API_RATE_BACKGROUND_*` apply
    to it; the next install deploys it (a new D1 table, `nx_rate_hour`).
- **Do:** take this framework update and run an install on each server stage, so every module's
  `.env` has the keys. Then ask Claude to apply the sign-in, API rate-limit and Cloudflare rules in
  each of your modules' sessions: without the keys, a module that checks the token refuses sign-in
  on a server. Then do phase E of the Cloudflare checklist
  ([reference/CLOUDFLARE_SETUP.md](reference/CLOUDFLARE_SETUP.md)) for each server stage.
- **Check:** sign-in works in a browser; a sign-in posted without a token gets 403; a script that
  replays an API call with a copied cookie is blocked by Cloudflare; Stripe's test webhook still
  arrives.

## 2026-12-17 — No shared notes with HIPAA or CMIA

- **Who:** a product or module that uses the record kits' **notes** (`createNotes`), in a project
  whose `workspace.json` `compliance` holds `hipaa` or `cmia`. Other projects need nothing beyond
  re-copying the kit (the drift test names it); their notes behave as before.
- **What changed:** with `hipaa` or `cmia`, the install writes `NOTES_PRIVATE_ONLY=1` into the
  product's and every module's `.env` (from `workspace.json`, through `deploy.ps1`; a `secrets.env`
  line never changes it). `createNotes` has a new option, `privateOnly`: a new note is private,
  `visibility: "team"` is refused with 400 `shared_notes_off`, no note is made shared, and the
  page hides its "Who sees it" choice. Team notes written before stay as they are. A system note
  (`addSystemNote`) is private to the user of the ctx it is given (`forUser`), who may also change
  it (record-features).
- **Do:** re-copy `kits/record-kits/notes/server/notes.js` and `notes/ui/cc-notes.js` (the drift
  test names them), and pass `privateOnly: process.env.NOTES_PRIVATE_ONLY === '1'` to `createNotes`.
  A caller of `addSystemNote` gives the ctx of the user the note is for. Then `/install`.
- **Check:** the app's `.env` has `NOTES_PRIVATE_ONLY=1`; the notes page shows no "Who sees it"
  choice; a second user does not see the first one's new note.

## 2026-12-11 — The imaging service signs its answers; callers verify them

- **Who:** a project with the optional imaging module (`IMAGING=on`) and every module that calls it
  (`IMAGING_CALLERS`), through its copy of `imaging/client/`. A project without imaging needs nothing.
- **What changed:** every answer imaging gives a verified request (QIDO and metadata JSON, WADO
  bytes, a STOW result, a delete's counts, an empty 204, and a refusal after the verify) now carries
  `X-NX-Key` / `X-NX-Signature`: nx-hmac v2 over `<t>.<n>.RESPONSE.<status>.<request nonce>.<body hash>`,
  under the same pair key the request was signed with (`NXS_<CALLER>__IMAGING_*`; no new secret),
  over the exact body bytes (service-auth, *Responses*). Only the
  refusals given before the verify (the generic 401, a 429 or 503, a STOW refused on its framing)
  stay unsigned. `imaging/client/imagingClient.js` now verifies every answer before reading it: an
  answer that does not verify is an `ImagingError` with code `answer_unverified` (status 502,
  retryable) and is never acted on; an unsigned 401, 429 or 503 is read for its status and
  `Retry-After` only (codes `unauthorized`, `too_many_requests`, `unavailable`; its body is not read).
- **Do:** `/make-it-so` in `imaging` and promote it to each environment **before** a caller takes the
  new client (an older imaging answers unsigned, and the new client refuses every unsigned answer).
  Then re-copy `imaging/client/` into each caller (the drift test names it). A caller that wraps the
  client's `fetch` must hand back the service's `X-NX-Key` and `X-NX-Signature` headers and the
  exact body bytes. A caller that read an error's `code` from an unsigned 503 body (for example
  `service_unavailable`) now gets `unavailable`.
- **Check:** `npm test` in `imaging/` (`test/signed-answers.test.js`); in the caller, a search and an
  image read still work, and the caller's drift test passes.

## 2026-12-11 — The Inbox's Cloudflare names can carry a prefix

- **Who:** a project that deploys the mail module's Inbox (`MAIL_INBOX_DEPLOY=true`) into a Cloudflare
  account where another platform's Inbox already runs, or may. A project that leaves the new key empty
  needs nothing: its names do not change.
- **What changed:** a new `secrets.env` key, `MAIL_INBOX_NAME_PREFIX`. Empty = the names as before (the
  Workers `orange-inbox-web`, `orange-inbox-email` and `nx-mail-tail`, D1 `orange-inbox`, R2
  `orange-inbox-raw` / `orange-inbox-attachments`, KV `orange-inbox-DRAFTS`). Set (lower-case letters,
  digits and `-`, ending in `-`, at most 39 characters, e.g. `acme-`), every one of those names carries
  it, and so does every binding, service binding, `tail_consumers` entry, migration target, Mail Drop
  link and the nightly backup's key root (`<prefix>orange-inbox/` in the backup bucket). Inbox patch
  `0017` makes the web Worker read the attachments bucket and email Worker names from the deployer
  instead of hard-coding them. A malformed prefix stops the Inbox deploy and its backup timer, with
  the rule in the install log.
- **Do:** only if the names above are taken in your account: set `MAIL_INBOX_NAME_PREFIX` **before the
  first Inbox deploy** (changing it later deploys a second, empty Inbox beside the first), `/make-it-so`
  in `mail`, then `/install` on the Inbox's environment. In Cloudflare, attach `inbox.<domain>` to
  `<prefix>orange-inbox-web` and point every Email Routing rule at `<prefix>orange-inbox-email`
  ([CLOUDFLARE_SETUP.md](reference/CLOUDFLARE_SETUP.md), A2 and C4).
- **Check:** the deploy log's `Cloudflare names (MAIL_INBOX_NAME_PREFIX …)` line lists only prefixed
  names, and *Workers & Pages* shows the prefixed Workers beside the other platform's, untouched.

## 2026-12-10 — A registered module sees the real client address

- **Who:** a registered module (its own `platform.json`) with a server, above all one reached through
  the router (`subdomains`) that rate-limits or locks out by address; and a product that keys anything
  on the client's address (its `.env` had only the hop count `TRUST_PROXY=1`).
- **What changed:** the installer now writes `TRUST_PROXY_HOSTS=router-app` into every module's `.env`
  and the product's (which keeps `TRUST_PROXY=1`),
  as it already did for Support, Cerberus and the imaging service. Before, a module got no proxy trust,
  so `req.ip` was the router's address for every client and every caller shared one rate-limit bucket.
  The service kit has `trustProxy.js`, the same contract those three use
  (`knowledge/platform-registration.md`, *Its client address*).
- **Do:** copy `kits/service-kit/trustProxy.js` into the module (with a drift test), set Express
  `trust proxy` from `trustProxySetting(process.env, { report })`, key limits on `req.ip`, and drop a
  `TRUST_PROXY_HOSTS` line you added to the module's `deploy/compose.yaml` by hand (the `.env` has it
  now). Never `trust proxy: true`. Then `/install` (or `reconfig <key>`) to rewrite the `.env`.
- **Check:** the module's boot banner says `X-Forwarded-For trusted only from router-app`; two clients
  on different networks no longer share a rate-limit bucket.

## 2026-12-09 — A reloaded document tool no longer leaves the page "unsaved"

- **Who:** an app with `documents: docx` or `pdf` (the doc-kit's Word or PDF tool, in the sidebar shell
  or a desk tab).
- **What changed:** after a save answered 409 and the user chose Reload, the shell kept the document
  marked as unsaved, so leaving the page warned although nothing was unsaved. Both tools now post
  `{type:'docDirty', dirty:false}` once when their page starts. A tool of your own that posts `docDirty`
  should do the same.
- **Do:** re-copy `wproc/js/wproc.js` and `pproc/js/nx-pproc.js` into the app's `ui/` (the drift test
  names them). Nothing else changes.
- **Check:** the drift test; then edit a document in two tabs, save both, choose Reload in the second,
  and leave the page: there is no "unsaved changes" warning.

## 2026-12-09 — Word templates can repeat a table row or a paragraph

- **Who:** a module that fills Word templates with the doc-kit (`documents: docx`), and one that keeps
  a second merge engine (docxtemplater) for templates with lists.
- **What changed:** `docx-merge.js` takes `repeats: { <name>: [ { <field>: value, … }, … ] }`.
  `{{#name}}` in a table row's first cell and `{{/name}}` in its last cell repeat the row; both in one
  paragraph repeat the paragraph; inside a copy `{{x}}` reads the item, then the record's fields. An
  empty list removes the row or paragraph. Any other shape is left as written and listed in `unknown`
  as `#name`; more than 1000 items is `too_many_items`. `scan` adds `repeats`, and a field used only
  inside a repeat is no longer listed in `scan().fields`. A template without `{{#…}}` merges exactly
  as before.
- **Do:** re-copy the kit's `server/docx-merge.js` into the module (its drift test names the file),
  pass `repeats` from the route that fills templates, and show `#name` entries of `unknown` like any
  other unfilled name. A preflight that required every `scan().fields` name from the record now finds
  the repeat's fields in `scan().repeats[].fields`.
- **Check:** `npm test` in `kits/doc-kit/server`, the module's drift test, and a template with a
  repeated row filled from a record.

## 2026-12-09 — `/import-product` is now `/import-module`

- **Who:** anyone who imports an existing product, or has an import in progress.
- **What changed:** the command is `/import-module` (in line with `/new-module`, `/enable-module` and
  `/disable-module`), and its engine is `Installer/import-module.mjs` (was `import-product.mjs`). Same
  steps, same arguments (`report`, `gate`, `abort`), same state under `.git/nx-import/<Folder>/`, so an
  import started before the rename carries on with the new name.
- **Do:** take the update (`/framework-update`), then use `/import-module`. A script or note of your
  own that calls `Installer/import-product.mjs` needs the new name.
- **Check:** `node Installer/import-module.mjs` prints its usage.

## 2026-12-09 — `IMAGING=off` now removes imaging's containers; modules can be switched off

- **Who:** a project whose `secrets.env` says `IMAGING=off` (or `<ENV>__IMAGING=off`) on an
  environment where imaging containers still run from an earlier install; and anyone who wants to
  leave a registered module out of one environment.
- **What changed:** `off` written out is now a switch: the next install stops and removes
  `<slug>-imaging-app` and `<slug>-imaging-db` (its volume `imaging-pg-data`, its bucket and its
  secrets stay). An empty `IMAGING` keeps the old behaviour (a warning only). New commands
  `/disable-module` and `/enable-module` write `<ENV>__MODULES_OFF` (a registered module) or
  `<ENV>__IMAGING`; a module switched off is left out of that environment's install and its
  containers are removed, never its data.
- **Do:** if you meant imaging to keep running, set `IMAGING=on` for that environment (or leave it
  empty to keep it unmanaged, as before) before the next `/install`.
- **Check:** the install log has `Imaging is switched off on <env>: removed …` only where you meant it.

## 2026-12-09 — A module may declare its own markup line in `Cerberus/rates.d`

- **Who:** a project with a product or module that computes an amount itself and wants the operator to
  set a markup on it in the billing console.
- **What changed:** a `rates.d/<entity>.json` line may be `{ "line": "<id>", "label": "…", "unit": "…",
  "kind": "markup" }`. It is a markup row (percentage and fixed amount, per-client overrides) with no
  unit-cost cell. The module resolves it for the client, adds it to its amount and charges the total
  through `POST /entities/<entity>/charges`. Usage on it is refused. A markup line removed from the file
  is dropped at the next boot while nothing depends on it.
- **Do:** add the line, rebuild and publish Cerberus (`/make-it-so` in `Cerberus`), enter the markup in the
  console (`Cerberus/rates.d/README.md`, `knowledge/tenant-billing.md`).
- **Check:** Cerberus boots, and the client-rates route lists the line with `kind: "markup"`.

## 2026-12-09 — Container names carry the project's slug

- **Who:** every project, at its next `/install` on each environment. Nothing to edit by hand.
- **What changed:** every container the platform starts is named `<slug>-<name>` (`<slug>-support-app`,
  `<slug>-watchtower`, `<slug>-share-site`) and every compose project `<slug>-<stack>`, so two projects
  on one Docker engine never collide or take over each other's stacks. The short name stays the
  container's hostname (a network alias inside the project), so app URLs, the router's upstreams and
  `.env` files do not change. The install removes each stack's old bare-named containers before
  starting the new ones; data volumes are already per project and stay as they are. A registered
  module's compose keeps its short names: `platform-modules.mjs --check` now also refuses a
  `container_name` that is not 4 spaces in, and `networks` written as a flow mapping or with
  inline settings (`knowledge/platform-registration.md`, *Container names are the project's*).
- **Do:** after `/framework-update`, run `node Installer/platform-modules.mjs --check`, then
  `/install` each environment as usual. From then on, on the host: `docker logs <slug>-support-app`.
  Anonymous volumes (Redis's working data, which holds nothing that is not rebuilt) start fresh
  once. A dev compose in a module folder (`Support/compose.yaml`, `Cerberus/docker-compose.yml`,
  `mail/compose.yml`, `router/compose.local.yaml`) now names its containers `<slug>-…-dev`.
- **Check:** `docker ps --format '{{.Names}}'` lists only `<slug>-…` names for the platform, and
  `bash Installer/test/container-names.test.sh` passes.
- **Fixed the same day: the router's old containers were not removed.** The first version of this
  change left the bare-named router stack running, so the new `<slug>-router-app` could not bind
  80/443 (`Bind for 127.0.0.1:80 failed: port is already allocated`, then `[blocker] Router is DOWN`)
  and every subdomain answered from the old stack, or nothing did. Taking the fix with
  `/framework-update` is enough for an install that has not run yet. If your router is already down
  after an install, remove the old containers (their volumes stay), then `/install` again:
  `sudo docker rm -f router-app router-mail router-certbot-1 router-cert-init-1`.

## 2026-12-09 — Kit copies no longer need a provenance entry

- **Who:** a project whose notices `--check` fails on provenance (Stage 44), especially on kit parts its modules copied
  (PDF.js, the docx-editor, the document fonts).
- **What changed:** `third-party-notices.mjs` finds a byte-for-byte copy of someone else's declared work by content and
  covers it with that entry; `PROVENANCE.md` lists it under *Copies of declared work*. Its messages now name
  `provenance.project.json` in a project.
- **Do:** after `/framework-update`, run `node Installer/third-party-notices.mjs` and declare only what its
  `provenance:` lines still list (your own images and fonts, and your own vendored code) in `provenance.project.json`.
  Remove any entry you added for an unchanged kit copy, if you like: it is no longer needed.
- **Check:** `node Installer/third-party-notices.mjs --check` exits 0.

## 2026-12-09 — Re-copy the notes kit and nx-hmac; a per-module body limit; unguessable key ids

- **Who:** a module that copies `kits/record-kits/notes/server/` or `kits/service-kit/nx-hmac.cjs`;
  a module that takes uploads over 10 MB; a module with a reject limit on signed calls.
- **What changed:**
  - The notes kit refuses a visibility change from anyone but the note's author (403): a
    moderator can no longer make a team note private.
  - `nx-hmac.cjs`: an async `onRefuse` that rejects is swallowed, never an unhandled rejection.
    `onRefuse` is documented as where a module charges a refusal to its reject limit.
  - `platform.json` takes `maxBodyMb` (1–200, default 10): its vhosts' `client_max_body_size`.
  - Pair key ids minted from now on are `<caller>-<callee>-<yyyymmdd>-<8 hex>`. Existing ids stay
    until their next rotation.
- **Do:** re-copy the parts you use byte for byte (their drift tests fail until you do). In a
  module with a reject limit, charge it from `onRefuse` for every reason but `replay_store_error`
  (`kits/service-kit/README.md`). A module whose app accepts bodies over 10 MB sets `maxBodyMb` to
  at least its own limit, then runs `/install`.
- **Check:** the module's drift tests pass; an upload just under the app's limit reaches the app
  (no bare nginx 413).

## 2026-12-06 — Who owns what is declared: provenance (Stage 44)

- **Who:** every project.
- **What changed:** the framework ships `provenance.json` (its owner's declaration: what is ours,
  what is someone else's, with author, licence and source) and `PROVENANCE.md`, generated from it.
  `node Installer/third-party-notices.mjs --check` now also fails on an empty owner, a vendored
  folder, image or font declared nowhere, or a declared licence that differs from the one found.
  Images no longer count as ours by file name (`logo.png`, `favicon.*`, `icon-*.svg`) once
  `provenance.json` exists. Rule: `knowledge/provenance.md`.
- **Do:** create `provenance.project.json` at the root: `{ "owner": "<your legal entity>", "asOf":
  "<today>", "ours": [], "notOurs": [] }`. Run `node Installer/third-party-notices.mjs` and read its
  `provenance:` lines: each one is an image, font or vendored folder of your own modules to declare
  (`ours` for yours, `notOurs` for someone else's). Never edit `provenance.json`.
- **Check:** `node Installer/third-party-notices.mjs --check` exits 0 and says every vendored folder,
  font and image is declared.

## 2026-12-06 — The product names its tenant (Stage 42, 42b)

- **Who:** a product or module whose people say something other than "tenant" (site, practice,
  clinic). Everyone else: nothing to do; the words stay tenant / tenants.
- **What changed:**
  - The spec may have a header line `tenant: <one> / <many>` (`knowledge/tenancy.md`, *What a
    tenant is called*). Every word a person reads follows it; code, routes and data keep "tenant".
  - A registered module may declare `"tenantNoun": { "one": "site", "many": "sites" }` in its
    `platform.json`. install.bat sends it to Cerberus, whose *Module tenants* page then uses it.
  - Stage 42b: the product's own `platform.json` takes `tenantNoun` too. install.bat now always
    sends the word (empty when none, which clears it); a Cerberus older than Stage 42 gets the call
    again without it, with a warning. Cerberus's API keys form, Apps page and per-tenant rates
    use it as well. A word with an apostrophe (`doctor's office`) now installs.
  - The Assist kit (`kits/ui_default/cc-assist.js`) takes `configure({ tenantNoun: { one, many } })`,
    and `validateCompose` takes the noun as a third argument (optional).
- **Do:** if your product uses another word, add the `tenant:` line to its spec and the
  `tenantNoun` key to its `platform.json`. **Rebuild and install Cerberus** to see it: an older
  Cerberus still registers the product or module, without the word, and the install warns.
- **Check:** Cerberus's console, *Module tenants*, with that module chosen, says "Site id" and
  "Create a site".

## 2026-12-06 — One way to handle a half-made tenant

- **Who:** every module with `cerberusEntity.tenants: true` (its `createSite` for the kit's
  `mountPlatformTenants`).
- **What changed:** `knowledge/platform-registration.md` (*Its Cerberus entity*) now names one way to
  handle a creation that stopped part way. Before, each module chose its own.
  - `createSite` writes the `requestId` on the tenant at its first write and marks the tenant
    complete at its last.
  - Called again with the same `requestId` (the kit allows that once the claim's 5-minute lease has
    passed), it returns that request's complete tenant, or removes an incomplete one and makes it
    again.
  - Remains of another request, or of none, are refused with `Refusal(409, 'incomplete_tenant')` and
    left for an operator.
- **Do:** check each such module's `createSite`. A module that refuses its own request's remains with
  409 must instead clear them and make the tenant again.
- **Check:** a module test that stops `createSite` part way, then calls it again with the same
  `requestId`, ends with one whole tenant.

## 2026-12-06 — Every MongoDB's cache is capped; size each host (Stage 41)

- **Who:** every project. It matters most to one with several MongoDBs on one host (the product's
  plus its Mongo modules).
- **What changed:**
  - At the next install, every MongoDB starts with a cache cap instead of planning for about half
    of the host's memory: `product-db` 0.5 GB (`PRODUCT_DB_CACHE_GB`), each module's `<key>-db`
    0.25 GB (`MONGO_CACHE_GB`, or `<KEY>_DB_CACHE_GB` for one module).
  - A `--wiredTigerCacheSizeGB` in a module's own compose `command` is now **replaced** by that
    setting. The database's log says so in one line.
  - Optional memory limits: `PRODUCT_DB_MEM_LIMIT`, `SUPPORT_DB_MEM_LIMIT`,
    `CERBERUS_DB_MEM_LIMIT` and `<KEY>_DB_MEM_LIMIT` (empty = none).
  - A module may not declare those names as its own secrets or settings, nor the product
    `PRODUCT_DB_CACHE_GB` or `PRODUCT_DB_MEM_LIMIT`; the compile refuses them.
  - Nothing in a module's compose has to change.
- **Do:**
  - If a module's compose passed its own `--wiredTigerCacheSizeGB`, move that value to
    `<KEY>_DB_CACHE_GB` in `secrets.env` (or rely on `MONGO_CACHE_GB`), then take the flag out of
    the compose.
  - For beta and production, size each host and set the caps for it ([Builders: servers](builders/servers.md#sizing-a-host-and-its-databases), *Sizing a
    host and its databases*), per environment with the `<ENV>__` prefix.
  - A database whose working set is larger than 0.25 GB gets a larger cap.
- **Check:**
  - On an alpha install, run `docker exec nxframework-<key>-db mongosh --quiet -u root -p <its DB_PASSWORD>
    --authenticationDatabase admin --eval 'db.serverStatus().wiredTiger.cache["maximum bytes configured"]'`.
    It shows the cap in bytes (0.25 GB = 268435456).
  - `docker stats` shows each database's memory under its limit.

## 2026-12-06 — An update no longer brings the framework's handoff threads

- **Who:** a project that ran `/framework-update` before this change.
- **What changed:** an update used to merge the framework's own `_handoffs/` into yours: its thread
  files, its `completed/` folder and its `INDEX.md` rows. Now only `_handoffs/README.md` comes from
  the framework; everything else in `_handoffs/` is your own.
- **Do:** after this update, in a commit of your own, delete the framework's threads that an earlier
  update copied in (`framework__project__…` and `project__framework__…` files you did not write or
  receive yourself), and remove their rows from `_handoffs/INDEX.md`, keeping your own.
- **Check:** `git log --diff-filter=A -- _handoffs/` shows which update commit added them; the next
  `/framework-update` plan lists the framework's `_handoffs/` files as "not taken (project-owned)".

## 2026-12-06 — Registration sends a module's configuration kinds; rebuild Cerberus first (Stage 39c)

- **Who:** every project with a registered module that has a `cerberusEntity`.
- **What changed:** install.bat now registers each such module with one more field, `configKinds`
  (the module's `cerberusConfig`, base64; empty for a module that declares none). `cerberusConfig`
  is a new top-level `platform.json` key. A Cerberus image from before this change refuses the
  unknown field, so the registration warns and the module is not re-registered.
- **Do:** after `/framework-update`, build and push Cerberus (`/make-it-so` for Cerberus) before you
  run `/install`. To have Cerberus keep a module's configuration, add `"cerberusConfig"`
  (`knowledge/platform-registration.md`, *Its configuration in Cerberus*). The module side is
  `kits/service-kit/platformConfig.js` (`/new-module`, *Its configuration in Cerberus*).
- **Check:** the install log says `Cerberus entity '<key>' registered`, with no warning, for every
  module. A module with `cerberusConfig` appears on Cerberus's **Module configuration** page.

## 2026-12-06 — Registration sends a module's key settings; rebuild Cerberus first (Stages 39b1, 39b2)

- **Who:** every project with a registered module that has a `cerberusEntity`.
- **What changed:** install.bat now registers each such module with four more fields
  (`keysPrefix`, `keysBindings`, `keysScopes`, `keysScopeMode`, empty for a module that declares
  no `keys`).
  `cerberusEntity.keys` is no longer refused. A Cerberus image from before this change refuses the
  unknown fields, so the registration warns and the module is not re-registered.
- **Do:** after `/framework-update`, build and push Cerberus (`/make-it-so` for Cerberus) before you
  run `/install`. To have Cerberus issue a module's API keys, add `"keys": { "prefix", "bindings",
  "scopes" }` to its `cerberusEntity` (`knowledge/platform-registration.md`, *Its Cerberus entity*),
  and `"scopeMode": "one"` when each key carries exactly one scope (`scope` is then a string on the
  wire). The module side is `kits/service-kit/platformKeys.js` (`/new-module`, *Its API keys*); the
  module's `.env` now has `CERBERUS_URL` and `CERBERUS_ENTITY` for its reports and reconcile.
- **Also:** Cerberus's outbox now stops at once (dead-letter) when a module answers 409 or 422 to one of
  its own events (`<module>.apikey.*`, `<module>.<event>.set|removed|status`). It used to retry them
  for a day. Money events still retry.
- **Check:** the install log says `Cerberus entity '<key>' registered`, with no warning, for every
  module. A module with `keys` appears on Cerberus's **Module keys** page.

## 2026-12-06 — `NX_APPEND_ONLY` splits on whitespace; a chain can start after existing rows

- **Who:** a module with `"appendOnly"` that copied the service kit's start-up snippet, which split
  `NX_APPEND_ONLY` on `/s+/` (the letter s), and a module that rewrote a collection's older rows to
  bring them into the chain.
- **What changed:** the snippet now splits on `/\s+/`. `ensureChain(db, c, { startAfterSeq: N })`
  starts a chain after the rows a collection already holds, without touching them; Support is told
  once that they are not covered.
- **Do:** change `/s+/` to `/\s+/` where you read `NX_APPEND_ONLY`. A module that has not yet brought
  old rows in uses `startAfterSeq` instead of rewriting them; one whose rows are already chained
  changes nothing (the option would refuse its head).
- **Check:** `grep -rn "split(/s+/)" <module folder>` finds nothing; a collection name containing an
  `s` (such as `_sessions_log`) appears whole in Support's **Chains**.

## 2026-12-06 — A registered module's Cerberus entity comes from `platform.json` (Stage 39a1)

- **Who:** a project that registers a module's Cerberus entity by hand in `install.bat` (a recorded
  local change), and any `platform.json` that already carries a `cerberusEntity` block (it used to be
  checked as an object and ignored).
- **What changed:** `"cerberusEntity": { "receiver": "<path>", "tenants": true|false }` is now acted on.
  The installer registers entity `<key>` (role `standalone`, `outboundUrl`
  `http://<key>-app:<port><receiver>`) with no secret, and adds the module's two pairs with `cerberus`.
  Cerberus delivers its events signed with nx-hmac v2 only: `X-NX-Key` and `X-NX-Signature`, with **no
  `X-Accounting-Signature`**. Any other key inside the block (or a block without `receiver`) now stops
  the install.
- **Do:** put the block in the module's `platform.json`, then take the hand-written registration out of
  `install.bat` (and any `CRB_<KEY>_*` secrets). Check that the module's receiver verifies nx-hmac v2 as
  callee `<key>`, caller `cerberus` (`kits/service-kit`), not the legacy header. Then `/install`.
- **Check:** the install log says `Cerberus entity '<key>' registered (money-events → http://<key>-app:…)`;
  Cerberus's console overview shows the module's outbound column ✓; `/framework-update drift` no longer
  lists `install.bat` for it.

## 2026-12-06 — An app's own error answer reaches the browser; module mail (Stage 40)

- **Who:** an app (the product, Support, Cerberus or a registered module) that answers 502, 503 or
  504 itself and counted on the router to show its maintenance page instead; and a registered module
  that sends mail with settings of its own (`<KEY>_SMTP_*`, a file spool in production).
- **What changed:** the router shows the maintenance page only when it cannot reach the app (the
  name does not resolve, the connection is refused, it times out). Anything the app answers, its own
  503 included, now reaches the browser with its body and `Content-Type`. A module with
  `"mail": true` in its `platform.json` gets the platform's `EMAIL_*` block (Mailpit with the local CA
  on this machine; on a server the direct mailbox, or its own mail-smtp login when `MAIL_SMTP_APPS`
  names it).
- **Do:** an app that wants the maintenance look while it starts up answers with a page of its own
  (or lets the request fail to connect). A module that mails: add `"mail": true`, read `EMAIL_*` as
  `Support/server/auth/mailer.js` does (with `EMAIL_TLS_CA_B64` as an extra CA for SMTP only), drop
  its own SMTP settings and any production file spool, then `/install`.
- **Check:** a JSON 503 from the app shows as JSON in the browser's network panel; on a local install
  the module's setup mail arrives in Mailpit (`http://localhost:8025`).

## 2026-12-06 — The product signs in to its database as `product-app` (Stage 38c)

- **Who:** product code that builds its own MongoDB connection string from `PRODUCT_DB_PASSWORD`,
  or reads that key for any other reason. A product that connects with `MONGO_URL` (what the
  scaffold does) needs nothing.
- **What changed:** the product's app now signs in as its own application user `product-app`
  (role `nx_app`: read, write, create and drop databases, never users, roles or the server).
  `MONGO_URL` carries that user. `PRODUCT_DB_PASSWORD` (the root user `product`) and the new
  `PRODUCT_DB_APP_PASSWORD` no longer reach the product's env file: they live in the product
  stack's `.db.env` (0600), which only the container start reads.
- **Do:** connect with `MONGO_URL` only. Then run one full `/install` per environment: it mints
  `PRODUCT_DB_APP_PASSWORD`, writes `.db.env` and the new compose file, and the database creates
  `product-app` at its next start (an existing volume keeps its data). `/install reconfig product`
  refuses until that install has run, and says so.
- **Check:** `grep -rn PRODUCT_DB_PASSWORD <product folder>` finds nothing in your code.

## 2026-12-06 — A MongoDB module signs in as its own user (Stage 38a)

- **Who:** a registered module with `"database": "mongo"` whose code reads `DB_PASSWORD` (the
  root password) from its env file.
- **What changed:** the module's app signs in as the user `<key>` (role `nx_app`) through
  `MONGO_URL`. `DB_PASSWORD` and `DB_APP_PASSWORD` sit in the stack's `.db.env`, for the database
  container only.
- **Do:** connect with `MONGO_URL` only, then one full `/install`.
- **Check:** `grep -rn DB_PASSWORD <module folder>` finds only the db service in
  `deploy/compose.yaml` (`${DB_PASSWORD}`, `${DB_APP_PASSWORD}`).
