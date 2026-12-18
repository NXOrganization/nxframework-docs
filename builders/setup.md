# Setting up a project — the technical details

For builders. The user guide's chapters 3 and 4 say what to do; this page says what happens
underneath, with the exact commands, settings and file paths. The commands below are what Claude
runs when you ask it; you don't need to type them.

## /use-framework

**Where it runs.** On a copy made by `clone.bat` or `clone.sh`. It refuses:
- the framework's own master folder;
- a project that was already converted;
- a tree that still has a git remote.

In a converted project it is gone from the project (it removes `claude_commands/use-framework.md`). The copy `clone.bat` installed in `%USERPROFILE%\.claude\commands` stays, and refuses to run there: `workspace.json` says `"skeleton": false`.

**What it reads first.** If `Product\functionality.txt` holds your spec, it takes the product mode,
the landing-page tagline and a first draft of the compliance answer from it.

**Seeding.** Answers can be given on the command line, for example
`/use-framework Acme acme.io full`; anything missing is asked.

**The three rounds**, with the technical names:

| Round | Questions |
|---|---|
| 1 | the project's **name**; where **alpha, beta and production** each run (this machine, a cloud provider, or a Linux box); the public **root domain** (or "later") |
| 2 | the **cloud provider** for each cloud answer (DigitalOcean, AWS, Azure, Google Cloud); **product mode** (full: UI + API, or headless: API only); the **slug**; the **legal entity**; the **business address** (or "later") and an optional phone, shown on the legal pages; the **GitHub owner and repo** (ONE private repo for the whole project, or "later": a provisional `<slug>/<slug>` that `TO_DO.md` tells you how to change); the **GHCR namespace and image prefix**; the **admin, support and security-officer emails** and the admin's name; the **product subdomain** (`app` unless you name another, e.g. the product's own name; the product always lives in `Product/`, and its own name comes from its spec) |
| 3 | the **environment domains** and, for each real server, its **host and SSH login** (shown as drafts to accept or change); **billing** (Stripe + QuickBooks, Stripe only, none yet); **compliance scope** (HIPAA, CMIA, FERPA, COPPA, SOPIPA, each optional); **where your users are** (EU/UK, California or other US states, Brazil, Canada, India, Costa Rica, other: it picks the privacy laws the legal pages cover, and never limits who can sign up); the Support **autofix runner** (off/on); whether to **install the commands** into `~/.claude` now |

"You decide" is accepted for most questions; the drafted value is then used and marked as a
default.

**The confirmation gate.** One table with every value (defaults marked) and a list of what will
happen; **Confirm** or **Change something**. Nothing is rewritten, generated, deleted or installed
before Confirm. A run interrupted after that is offered for resume the next time `/use-framework`
runs.

### What it changes, file by file

| | What happens |
|---|---|
| **Placeholders** | every framework placeholder (the template's name, slug, domain, GitHub repo and image names) in every text file is rewritten. The product folder stays `Product`. The copy is checked afterwards: no placeholder may remain |
| **Removed** | the framework-only files: `TBD.txt`, `PLAYBOOK.md`, `_framework/`, `claude_commands/use-framework.md`, `.github/workflows/publish-docsify.yml`, the `.github/nxdocs-fix/` folder (and `.github/` when left empty), `.claude-session`, any `.claude/settings.local.json` and `all-projects.code-workspace`. `_handoffs/` is reset to an empty mailbox (its `README.md` and an empty `INDEX.md`) |
| **Kept** | `clone.bat`, `devsite.bat`, `fork.bat`, the kits and the docs (the maintainers' guide included, without its framework-only parts), rewritten to point at your repo |
| **`workspace.json`** | your identity and targets; `"skeleton": false`; `framework` (the framework repository and the commit the copy came from, for `/framework-update`: [chapter 13](user-guide-13-take-in-framework-updates.md)) |
| **`Installer\secrets.env`** | rebuilt from the template. Every secret is reset: all generated keys (including the service-auth pair keys and any `clone.bat` made) are minted fresh, and a value copied from another project is never kept; if one matches the master's, the command stops. The identity keys (GitHub, GHCR, admin, targets, domains, product mode) are filled; every third-party credential (Stripe, Cloudflare, S3, SMTP, Anthropic…) is left empty. Values are never shown |
| **SSH deploy key** | `Installer\.ssh\id_ed25519`, only when some environment runs on a real server (otherwise `/target` creates it later) |
| **Git** | ONE new repository at the root (root files and every module folder), one initial commit, no remote. It asks for your git name and email if git has none |
| **Commands** | the project's `claude_commands` (and skills) merged into `%USERPROFILE%\.claude`, with diffs shown and replaced files backed up as `*.bak-<date>`; or a `TO_DO.md` item if you chose "later" |
| **`README.md`** | its framework introduction replaced by your project's |
| **`router/legal/legal.json`** | the business details, the effective date and the flags from the billing, compliance and user-region answers; the legal documents are built once to prove they render |
| **`TO_DO.md`** | at the root: every manual step left, with the real values filled in |

It ends with a short summary and the next command, usually `/install alpha --local-build`.

### TO_DO.md

A checklist (`- [ ]`) with your values filled in. `/target` appends a section whenever an
environment's target changes. Items left over from the run can include: the deny-list check (when
its patterns were not available), tests not run (Cerberus needs a local Postgres), commands not
installed, an empty admin name, the business address, an SSH key not generated, or a public domain
left for later. The docs step is `/document-codebase` in each module, then `/document-docx`.

## The settings file

- Every value goes into `Installer\secrets.env`; `Installer\secrets.env.template` holds the key
  names only.
- `install.bat` is the only thing that turns it into each stack's config, so there is no config
  drift.
- `<PFX>` in a key is `ALPHA`, `BETA` or `PROD`. A `<PFX>__<KEY>` value overrides `<KEY>` for that
  environment only. The mail send driver is per environment by name instead:
  `ALPHA_MAIL_SEND_DRIVER`, `BETA_MAIL_SEND_DRIVER`, `PROD_MAIL_SEND_DRIVER` (one underscore; as in
  the template).

## The local install

- `/install alpha --local-build` is the same as `Installer\deploy.ps1 install -Env alpha -LocalBuild`.
  It builds every image from the workspace folders, since nothing has been published yet, and starts
  the platform.
- **Docker.** On Windows: WSL 2 with an Ubuntu distro, and the free Docker Engine inside it; Docker
  Desktop is not needed. `setenv.bat` and `clone.bat` offer to set both up, and the install sets up
  Docker Engine itself if it is missing.
- **The local certificate authority.** The first install creates `<root>\Installer\local-ca.pem`.
  - Windows: the install imports it into *Trusted Root Certification Authorities* for the current
    user (no admin needed; Windows prompts once). Later installs skip it while that certificate is
    still trusted. If the import fails, the install prints the command with the full path filled
    in: `Import-Certificate -FilePath "<root>\Installer\local-ca.pem" -CertStoreLocation Cert:\CurrentUser\Root`.
  - macOS: the System keychain, *Always Trust*. Firefox: its enterprise-roots setting.
  - Without it Chrome stops on its privacy-error page for `https://<slug>.localhost`, and Claude's
    browser checks cannot get through.
- **The sites:** `https://<slug>.localhost`, `https://app.<slug>.localhost` (the product subdomain; a
  maintenance page until a product exists), `https://support.<slug>.localhost`, and the Cerberus
  console at `https://cerberus.<slug>.localhost/console/` (the bare `cerberus.` host is its API and
  answers 404).
- **The local sign-in code `999999`.** The Installer writes `LOCAL_TOTP_BYPASS=1` only for the
  `local` target, and each app also refuses the code unless its own domain is `*.localhost`, so it
  never works on beta or production. A share has its own code
  ([the share reference](reference/SHARE_TUNNEL.md)). The set-up emails of the real
  authenticator flow land in Mailpit at `http://localhost:8025`.
- **Browser checks.** *Claude in Chrome* plus `/chrome`; `/audit-end-to-end` and every browser check
  drive the real app through it.
- What the local target needs and supports, compared with a server:
  [chapter 11](user-guide-11-put-it-on-a-server.md).

## GitHub

GitHub holds the code (ONE private repository, `<owner>/<repo>`), the images (private GHCR
packages, `ghcr.io/<namespace>/<prefix><module>`) and the access (collaborators on the repo, access
on each package). `workspace.json` names them: `githubOrg` (the owner), `repo`, `ghcrNamespace` and
`imagePrefix`.

**Provisional owner.** "Later" at `/use-framework` leaves the tree on `<slug>/<slug>`; `TO_DO.md`'s
GitHub section says where to change it before the first push.

**The GitHub CLI.** `setenv.bat` installs it and `clone.bat` signs it in.
- `gh auth status`: the signed-in account and its token scopes.
- If needed: `gh auth login --web -h github.com -p https`, then `gh auth setup-git`, so git uses the
  same sign-in and never asks for a password.
- For pushing images with the CLI's sign-in: `gh auth refresh -h github.com -s read:packages,write:packages`.

**The repository.**
1. `gh repo view <owner>/<repo>` must answer "Could not resolve" (the name is free).
2. `gh repo create <owner>/<repo> --private`: ONE private repo for the whole project.
3. `git -C "<root>" remote add origin https://github.com/<owner>/<repo>.git`, then
   `git -C "<root>" push -u origin main`. The HTTPS form uses the CLI's sign-in; an SSH key on
   GitHub works too: `git@github.com:<owner>/<repo>.git`.

**The personal access token, `GHCR_USER` / `GHCR_TOKEN`.** ONE classic PAT, in
`Installer\secrets.env`. GHCR does not accept fine-grained tokens.

| Used by | For | Scope it needs |
|---|---|---|
| `install.bat`, on every target | logging the Docker engine in to GHCR, to pull the private images; on a server it also writes Watchtower's login (`/etc/watchtower/config.json`, readable by root only) | `read:packages` |
| `/install`'s image check | reading which commit each published image was built from | `read:packages` |
| `/make-it-so` | pushing images, through the login a local install made | `write:packages` |
| `/commit-session` | pushing, pulling `main` and cleaning up the session branch (ls-remote, delete, prune), when plain git cannot sign in | `repo` |
| Support's autofix runner (servers, only when it is on) | cloning and pushing the repo, pushing images | `repo`, `write:packages` |

- Scopes when making it: `repo` and `write:packages` (which includes `read:packages`); not
  `delete:packages`, not `admin:*`. 90 days' expiry. With SAML single sign-on: **Configure SSO →
  Authorize**.
- `GHCR_USER` is the login of the account that made the token (a person, not the organization).
- **Check:** `/install <env>`, or `Installer\deploy.ps1 check-images -Env <env>`, lists every image.
  "registry refused (401/403)" = a missing scope, or SSO not authorized; "unpublished" is fine
  before the first `/make-it-so`.
- **Servers:** a second classic token with only `read:packages` (e.g. `<slug> servers`) as
  `BETA__GHCR_TOKEN` / `PROD__GHCR_TOKEN`, with `<ENV>__GHCR_USER` if another account made it. The
  `<ENV>__` value wins for that environment only. A server with the autofix runner on needs `repo`
  and `write:packages` instead.
- **Renewal:** new token → replace the value → `/install <env>` on every server (it rewrites the
  Docker and Watchtower logins) → on a second development site, `devsite seal-secrets` and
  `devsite publish` ([Getting a copy](builders/copies.md#devsite-what-moves-and-how)) → delete the old token.
  If it leaked: delete it first, then renew.

**Sharing.** Always by GitHub invite: `Installer\devsite.bat invite <user>` for a second development
site; a **Read** collaborator invite for a copy (no script needed); `Installer\fork.bat invite <admin>`
for another organization. Details: [Getting a copy](builders/copies.md).

**The autofix runner's deploy key.** With the runner on, the repo gets a deploy key with write
access (the runner's own README, `Support/autofix-runner/README.md` in the repository). The runner
clones the repo once and works in each module's folder (`GITHUB_REPO`, `<KEY>_REPO_SUBDIR`).

## Domain, Cloudflare and email

- Until a public domain is chosen, the tree uses `<slug>.localhost`; `/target` offers to adopt the
  real domain.
- The nameservers are Cloudflare; the registrar only holds the registration (Auto-Renew on,
  Registrar Lock on).
- **DNS:** `A @` and `A *` → the host IP, for each environment's domain. DNS only until the first
  install has issued the certificate (HTTP-01); then **Proxied** on every server stage, with
  "Always Use HTTPS" off (port 80 answers the ACME challenge and redirects by itself).
- **TLS:** SSL "Full (strict)". The router speaks TLS 1.3 only, with post-quantum hybrid key
  exchange (ML-KEM) whenever the other side supports it. Cloudflare does both towards the origin on
  its own. Anything that reaches the server directly must support TLS 1.3.
- **Turnstile:** a site whose hostnames include each apex; its keys go to `TURNSTILE_*`. The
  same widget guards every module's sign-in, setup-email and sign-up routes (action `sign_in` /
  `sign_up`) and the landing's Request access (`request_access`); the Installer gives each module
  the pair, and the local target gets Cloudflare's test keys with `TURNSTILE_ALLOW_ANY_HOSTNAME=on`.
- **In front of a server stage:** the origin firewalled to Cloudflare's ranges (`EDGE_ONLY=on`);
  Super Bot Fight Mode (Pro+) or Bot Management (Enterprise), never Free's Bot Fight Mode; one
  skip rule for the declared machine paths (`platform.json` `edge.machinePaths`, which refuse a
  session cookie), printed by `deploy.ps1 edge-rules <env>`; per-IP rate limiting rules on sign-in
  and `/api/`. Behind them, each module limits per IP and per user (a minute and an hour window).
  Clicks: [reference/CLOUDFLARE_SETUP.md](reference/CLOUDFLARE_SETUP.md), phase E.
- **Workers Paid plan:** required by Email Sending.
- **Mail keys**, in the `# ── MAIL` section of `secrets.env` (tokens from *Account API Tokens →
  Create Token → Custom token*; copy each token's secret, not its ID, without "Bearer"):

  | Key | Cloudflare token | Notes |
  |---|---|---|
  | `MAIL_CF_ACCOUNT_ID` | none: the **Account ID** from the zone's *Overview* page | |
  | `MAIL_CF_SEND_TOKEN` | **Entire account: Email Sending → Edit**, nothing else | used by the SMTP bridge `mail-smtp` |
  | `MAIL_CF_DEPLOY_TOKEN` | **Entire account:** Workers Scripts, D1, Workers R2 Storage, Workers KV Storage → **Edit**; no zone, DNS or Email Routing rights | used by the Inbox deployer |
  | `MAIL_CF_BACKUP_TOKEN` | **Entire account: D1 → Edit**, nothing else | kept on the server for the nightly Inbox backup, so never reuse the deploy token. Empty = no backup timer (`install.bat` warns and skips it) |

- **Receiving (Email Routing):** accept its MX records; route `admin@` and `support@` (the
  catch-all) to the Inbox Worker `orange-inbox-email`; no forwarding to outside mailboxes. Record any
  existing routing first: it is the rollback.
- **Sending (Email Sending):** on-board the domain, accept its records (`cf-bounce`, DKIM); one SPF
  record; a DMARC record (`p=none`, reports to `support@`).
- **The Inbox:** the Worker's custom domain `inbox.<domain>` (a Worker custom domain only, never a
  server vhost or certificate name), and the `MAIL_INBOX_*` keys.
- `<PFX>_MAIL_SEND_DRIVER=cloudflare` for each environment that sends through Cloudflare.

Click by click, with the risky steps, rollbacks, fallback-SMTP cautions and status checks:
[the Cloudflare checklist](reference/CLOUDFLARE_SETUP.md). Showing a local install uses a quick
tunnel, which needs none of this: [the share reference](reference/SHARE_TUNNEL.md).

## Object storage

- **Alpha (local):** the local S3 test double, SeaweedFS, run as the `storage-s3` service (its
  container is `<slug>-storage-s3`; the bare name is its alias between containers).
- **Beta and production** run no local store: bucket(s) on the provider's S3-compatible store
  (Spaces, S3, Google Cloud Storage, or Azure through an S3 gateway), with CORS, server-side
  encryption and versioning. Keys: `<PFX>__S3_ENDPOINT`, `<PFX>__S3_REGION`, `<PFX>__S3_ACCESS_KEY`,
  `<PFX>__S3_SECRET`, and a second key limited to the product's bucket in
  `<PFX>__PRODUCT_S3_ACCESS_KEY` / `<PFX>__PRODUCT_S3_SECRET` (on alpha the install makes that one).

More on storage: [the storage module page](modules/storage.md).

## Stripe, QuickBooks Online and Anthropic

- **Stripe** (unless billing is "none yet"): a restricted key → `CRB_<CONST>_STRIPE_KEY`; a webhook
  endpoint `https://cerberus.<domain>/webhooks/stripe/<slug>`, its signing secret →
  `CRB_<CONST>_STRIPE_WH`; the account id → `CRB_<CONST>_STRIPE_ACCT`; test keys can go in
  `ALPHA__CRB_<CONST>_STRIPE_KEY`. `<CONST>` is the slug in capitals (for example
  `CRB_NXFRAMEWORK_STRIPE_KEY`).
- **Renewal notices** (ROSCA, California's Automatic Renewal Law): Cerberus emails the client's
  billing address once per renewal for plans of a year or more and for trials; monthly plans get
  none, and today's Cerberus sells monthly plans only. Before selling a yearly plan or a trial:
  Stripe's **Upcoming renewal events** on (Billing → Subscriptions and emails); Cerberus's
  `EMAIL_*` keys set (without them the notice is not delivered and Support gets an alert); **Cancel**
  next to the plan in the product's tenant settings, one step plus a confirm (the knowledge base's
  tenant billing rule, rule 8).
- **QuickBooks Online** (Stripe + QBO only): an Intuit developer app with the redirect URI
  `https://cerberus.<domain>/qbo/callback`. Its credentials are set per entity through Cerberus'
  admin API (the console has no QuickBooks screen), not in `secrets.env`:
  [the Cerberus guide](modules/cerberus.md#connect-quickbooks-online).
- **Anthropic** (autofix runner on only): `ANTHROPIC_PLATFORM_KEY`. The runner works on servers
  only.

## Compliance settings

- `workspace.json` `compliance` lists the regimes (`hipaa`, `cmia`, `ferpa`, `coppa`, `sopipa`) and
  the privacy laws of where the users are (`gdpr`, `ccpa`, `lgpd`, `pipeda`, `dpdp`, `cr8968`).
  `TO_DO.md` lists the steps for exactly those; edit the list when the product's data changes, and
  add the matching steps.
- The security officers are `SECURITY_OFFICER_EMAILS`. Encryption at rest means the disk (or LUKS)
  and S3 server-side encryption.
- The privacy-law contacts are lines under "Who we are" in `router/legal/privacy.md`.
- The framework's controls for SOC 2 and ISO 27001, with the file or rule behind each:
  [the controls map](reference/CONTROLS_MAP.md).

## Legal pages

**Where they live.** `router/legal/`: one Markdown file per document, plus `legal.json`. The router
builds them into pages at `https://<domain>/legal/`, and at the same path on `app.`, `support.` and
`cerberus.`. Every login and the landing footer show the links, and the Inbox's sign-in page reads
the same list. The router also serves `/.well-known/security.txt` on every site. The Data Processing
Agreement (`/legal/dpa.html`) and, with HIPAA, the Business Associate Agreement (`/legal/baa.html`)
are built but linked from nowhere.

**`legal.json`:**
- `business`: the entity, registered address, contact email and an optional phone, shown on every
  page and in the landing footer (`/use-framework` fills them in). `securityEmail` is where
  vulnerability reports go (the Security page and `security.txt`); empty, they go to the contact
  email.
- `effective`: the date the documents take effect.
- `reviewed`: `true` once counsel has approved the documents; the banner then goes. The build
  refuses `true` without an address.
- `flags`: `billing`, `hipaa`, `cmia`, `ferpa`, `coppa` and `sopipa` switch the conditional sections
  and the refund page; keep them in step with `workspace.json` `compliance` and the billing choice.
- The privacy-law flags: `gdpr` (EU, EEA, UK, Switzerland), `ccpa` (California and the other US
  state privacy laws), `lgpd` (Brazil), `pipeda` (Canada), `dpdp` (India) and `cr8968` (Costa
  Rica). Each turns on that law's section of Data & Compliance (legal basis, rights, how to ask), its
  row in the response-time table, and its contact line and transfer note in the Privacy Policy. A
  `legal.json` without them gets `gdpr` and `ccpa` on and the rest off. `/use-framework` sets them
  from where the users are.
- `documents`: the list of pages. Each entry has a name, a title, a short link text, where the link
  shows (`login`, `landing`), an optional `when` flag, and `"unlisted": true` for a page that is
  built but linked from nowhere (the DPA and BAA).

**Editing a document:**
- Plain Markdown: `##` and `###` headings, paragraphs, `-` and `1.` lists, tables, `**bold**`,
  `*italic*` and links. No raw HTML.
- Filled in for you: `{{NAME}}`, `{{ENTITY}}`, `{{ADDRESS}}`, `{{EMAIL}}`, `{{SECURITY_EMAIL}}`,
  `{{PHONE}}`, `{{EFFECTIVE}}` and `{{DOMAIN}}` (`{{SECURITY_EMAIL}}` falls back to the contact email
  when `securityEmail` is empty).
- A conditional section goes between `<!-- if billing -->` and `<!-- endif -->`; `if not coppa`,
  `if hipaa|cmia` (any of) and `if gdpr & billing` (all of) work too.
- List the bracketed values left to fill: `grep -n '\[[^]]*\]' router/legal/*.md`.
- **Adding a document:** its `.md` file and an entry in `documents`. To remove one, delete both.
- **Check before deploying:** `node router/legal-build/build.mjs router/legal <any-folder>`. It stops
  on an unknown placeholder or flag, an unclosed block, a link to a page that is switched off, or
  raw HTML. The router image runs the same build, so a broken document never ships. `/make-it-so`
  in `router` publishes the change.

## Licences and provenance

- `node Installer/third-party-notices.mjs` writes `THIRD_PARTY_NOTICES.md` (every package, vendored
  library, base image and font each image ships, with its licence) and an SBOM per image,
  `sbom/<image>.cdx.json`, in the CycloneDX format. `--check` reports anything out of date, and
  `/make-it-so` will not build until they are current. Commit them with the change: the SBOM of an
  image is the file at the commit its `git-<sha>` tag names. Read the **Needs review** list before
  launch.
- `PROVENANCE.md`, written by the same tool: the framework's part comes from `provenance.json`
  (never edited in a project); the project's from `provenance.project.json`, which `/use-framework`
  creates with the legal entity as owner. Every image, font or vendored folder added gets an entry
  (`/new-module` and `/import-module` add theirs). Kit parts a module copies unchanged need none: the
  tool recognises them by content and lists them under the kit's entry. `--check` fails on anything
  declared nowhere (the knowledge base's provenance rule).
- The document converter, `kits/mcp-kit/converter`, is used only by modules that declare `mcp` in
  `documents:`. It ships PyMuPDF: AGPL-3.0 unless a commercial licence is bought from Artifex.

## Launch checks

The knowledge base's rules every app follows:
- **legal-and-privacy:** only strictly necessary cookies and no trackers; a data notice next to
  every form; a way for a tenant Owner to export and delete one person's data; a working unsubscribe
  on any marketing email; honest pricing and cancellation.
- **accessibility:** WCAG 2.2 AA, checked with an axe-core run and a keyboard-only walk-through.
