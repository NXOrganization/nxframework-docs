## 2. Setting up your project

**For:** whoever has a fresh copy from `clone.bat` or `clone.sh`. **At the end** the copy is
your project: named, with its own git repository, running on your machine, and with a
checklist (`TO_DO.md`) of every step to real servers.

In a project that has already been set up, `/use-framework` is gone (it removes itself). This
chapter is then the record of what was done, and its later sections still apply.

### 2.1 Before you start

- A copy made by `clone.bat` or `clone.sh`. `/use-framework` refuses to run on the framework's
  own master folder, on a project that was already converted, and on a tree that still has a
  git remote.
- Optional but useful: your product spec in `Product\functionality.txt`
  ([chapter 3](user-guide-3-creating-the-application.md)). `/use-framework` takes the product mode, the
  landing-page tagline and a first draft of the compliance answer from it.
- Decide, roughly: the project's name, its public domain (or "later"), and where each
  environment will run (alpha usually on this machine; [5.1](user-guide-5-operations.md#_51-targets-and-cloud-providers)).

### 2.2 Run /use-framework

Open the copy's root folder in VS Code, start a Claude session and type `/use-framework`. You
can seed answers on the command line (`/use-framework Acme acme.io full`); anything missing is
asked, in three short rounds:

| Round | Questions |
|---|---|
| 1 | the project's **name**; where **alpha, beta and production** each run (this machine, a cloud provider, or a Linux box); the public **root domain** (or "later") |
| 2 | the **cloud provider** for each cloud answer (DigitalOcean, AWS, Azure, Google Cloud); **product mode** (full: UI + API, or headless: API only); the **slug**; the **legal entity**; the **business address** (or "later") and an optional phone, shown on your legal pages; the **GitHub owner and repo** (ONE private repo for the whole project, or "later": a provisional `<slug>/<slug>` that TO_DO tells you how to change); the **GHCR namespace and image prefix**; the **admin, support and security-officer emails** and the admin's name; the **product subdomain** (`app` unless you name another, e.g. the product's own name; the product always lives in `Product/`, and its own name comes from its spec) |
| 3 | the **environment domains** and, for each real server, its **host and SSH login** (shown as drafts to accept or change); **billing** (Stripe + QuickBooks, Stripe only, none yet); **compliance scope** (HIPAA, CMIA, FERPA, COPPA, SOPIPA, each optional); **where your users are** (EU/UK, California or other US states, Brazil, Canada, India, Costa Rica, other: it picks the privacy laws your legal pages cover, and never limits who can sign up); the Support **autofix runner** (off/on); whether to **install the commands** into `~/.claude` now |

"You decide" is accepted for most questions; the drafted value is then used and marked as a
default.

**The confirmation gate.** Before anything changes, it shows **one table** with every value
(defaults marked) and a list of what will happen. You answer **Confirm** or **Change
something**. Nothing is rewritten, generated, deleted or installed until you confirm. If the
run is interrupted after that, running `/use-framework` again offers to resume where it
stopped.

### 2.3 What it changes and creates

| | What happens |
|---|---|
| **Placeholders** | every framework placeholder (the template's name, slug, domain, GitHub repo and image names) in every text file is rewritten to yours. The product folder stays `Product`. The copy is checked afterwards: no placeholder may remain |
| **Removed** | the framework-only files: `TBD.txt`, `PLAYBOOK.md`, `_framework/`, `claude_commands/use-framework.md`, `.claude-session` |
| **Kept** | `clone.bat`, `devsite.bat`, `fork.bat`, the kits and these docs (the maintainer guide included, without its framework-only parts), rewritten to point at your repo |
| **`workspace.json`** | your identity and targets; `"skeleton": false`; `framework` (the framework repository and the commit your copy came from, for [`/framework-update`](#_214-framework-updates)) |
| **`Installer\secrets.env`** | rebuilt from the template. **Every secret is reset**: all generated keys (including the service-auth pair keys and any `clone.bat` made) are minted fresh, and a value copied from another project is never kept — if one matches the master's, the command stops; your identity keys (GitHub, GHCR, admin, targets, domains, product mode) are filled; every third-party credential (Stripe, Cloudflare, S3, SMTP, Anthropic…) is left empty for you. Values are never shown |
| **SSH deploy key** | `Installer\.ssh\id_ed25519`, only when some environment runs on a real server (otherwise `/target` creates it later) |
| **Git** | ONE new repository at the root (root files and every module folder), one initial commit, **no remote yet**. It asks for your git name and email if git has none |
| **Commands** | the project's `claude_commands` (and skills) merged into `%USERPROFILE%\.claude`, with diffs shown and replaced files backed up as `*.bak-<date>`, or left as a TO_DO item if you chose "later" |
| **`README.md`** | its framework introduction replaced by your project's |
| **`router/legal/legal.json`** | your business details, the effective date and the flags from your billing, compliance and user-region answers; the legal documents are built once to prove they render ([legal pages](#legal-pages-notices-and-launch-checks)) |
| **`TO_DO.md`** | at the root: every manual step left, with your real values filled in |

It ends with a short summary and the next command, usually `/install alpha --local-build`.

### 2.4 Your TO_DO list

`TO_DO.md` is a checklist (`- [ ]`) with your values filled in. Tick items as you go;
`/target` appends a section whenever you change where an environment runs. Its order, and where
each step is explained:

1. **Run it on this machine**, when alpha is local: [2.5](#_25-run-it-on-this-machine).
2. **Moving to a real target**, one block per service: [GitHub](#_26-github),
   [domain, Cloudflare and email](#_27-domain-cloudflare-and-email), [servers](#_28-servers),
   [object storage](#_29-object-storage),
   [Stripe, QuickBooks Online and Anthropic](#_210-stripe-quickbooks-online-and-anthropic),
   [compliance](#_211-compliance),
   [legal pages, notices and launch checks](#legal-pages-notices-and-launch-checks), and
   [admin emails and the first remote install](#_212-emails-and-the-first-remote-install).
3. **Docs:** `/document-codebase` in each module, then `/document-docx`.
4. **Left over from this run:** anything skipped or not possible, such as the deny-list check
   (if its patterns were not available), tests not run (Cerberus needs a local Postgres),
   commands not installed, an empty admin name, a business address, an SSH key not generated,
   or a public domain left for later.

Every value you are asked for goes into `Installer\secrets.env` (key names only in the
template; [4.10](user-guide-4-working-with-the-application.md#_410-environments-deploys-and-secrets)).

### 2.5 Run it on this machine

The local install is the whole platform on your machine, for building and testing with made-up
data. What the local target needs and supports is in [5.1](user-guide-5-operations.md#local-this-machine).

1. **Docker.** On Windows: WSL 2 with an Ubuntu distro. The engine is the free Docker Engine
   inside it, and Docker Desktop is not needed. `setenv.bat` and `clone.bat` offer to set both up, and the install
   sets up Docker Engine itself if it is missing ([5.1](user-guide-5-operations.md#local-this-machine)).
2. **Install:** `/install alpha --local-build` (the same as
   `Installer\deploy.ps1 install -Env alpha -LocalBuild`). It builds every image from your
   folders, since nothing has been published yet, and starts the platform.
3. **Trust the local certificate authority once.** The first install creates
   `<root>\Installer\local-ca.pem`.
   - Windows: the install does this for you. It imports the certificate into *Trusted Root
     Certification Authorities* for your user (no admin needed). Windows shows a security
     prompt once: answer **Yes**. Later installs skip it while that certificate is still
     trusted. If the import fails, the install prints the command to run yourself, with the
     full path filled in:
     `Import-Certificate -FilePath "<root>\Installer\local-ca.pem" -CertStoreLocation Cert:\CurrentUser\Root`
     (for example `"D:\Projects\Acme\Installer\local-ca.pem"`). Restart the browser if it was open;
   - macOS: add it to the System keychain and set it to *Always Trust*;
   - Firefox: enable its enterprise-roots setting.

   Without it Chrome stops on its privacy-error page for `https://<slug>.localhost`, and
   Claude's browser checks cannot get through.
4. **Open the sites:** `https://<slug>.localhost`, `https://app.<slug>.localhost` (a maintenance
   page until a product exists), `https://support.<slug>.localhost` and the Cerberus
   console at `https://cerberus.<slug>.localhost/console/` (the bare `cerberus.` address is its
   API and answers 404).
5. **Sign in with 999999.** A local install has no real mailbox, so on this machine the
   sign-in code is always **`999999`**: enter your admin email and `999999` on the Support
   login and on the Cerberus console login (and on the product's login once it exists). No
   authenticator app is needed. This works only on a local install: the Installer turns it on
   (`LOCAL_TOTP_BYPASS=1`) only for the `local` target, and each app also refuses it unless its
   own domain is `*.localhost`, so it never works on beta or production. (Nor through a
   share, which has its own code: to show the install to someone elsewhere, see
   [Sharing a local install](user-guide-5-operations.md#sharing-a-local-install).) If you want to try
   the real authenticator flow, the set-up emails still land in Mailpit at
   `http://localhost:8025`.
6. **Connect Chrome once.** Install the *Claude in Chrome* extension and run `/chrome` in Claude
   Code. `/audit-end-to-end` and every browser check drive the real app through it.
7. **Test data only.** Never health records or real student records on this machine.

### 2.6 GitHub

GitHub holds three things for the project:
- the **code**: ONE private repository, `<owner>/<repo>`
- the **images**: private packages in the GitHub Container Registry (GHCR), `ghcr.io/<namespace>/<prefix><module>`
- **who may see them**: collaborators on the repo, and access on each package

`workspace.json` names them: `githubOrg` (the owner), `repo`, `ghcrNamespace` and `imagePrefix`.

#### 2.6.1 The account and the organization

1. **A GitHub account** for yourself, with two-factor authentication on (Settings → Password
   and authentication). An organization requires it of its members.
2. **An organization** for a company project (github.com → **+** → **New organization** → the
   Free plan). It is the `<owner>`: the repo and the packages then belong to the organization,
   not to one person, and survive people leaving. A personal project can use your own account
   as the owner.
3. **Let members create packages** (an organization only): Settings → **Packages** →
   **Package creation**: allow **Private**. Without it, the first `/make-it-so` is refused.
4. If you answered "later" for the owner at `/use-framework`, the tree still uses the
   provisional `<slug>/<slug>`: change it now, as `TO_DO.md`'s GitHub section says, before
   the first push.

#### 2.6.2 The GitHub CLI on this machine

`setenv.bat` installs it and `clone.bat` signs it in. To check, or to sign in yourself:

1. `gh auth status`: shows the signed-in account and its token scopes.
2. If needed, `gh auth login --web -h github.com -p https`, then `gh auth setup-git`, so that
   git uses the same sign-in and never asks for a password.
3. For pushing images with the CLI's sign-in: `gh auth refresh -h github.com -s read:packages,write:packages`.

#### 2.6.3 The repository

1. Check that the name is free: `gh repo view <owner>/<repo>` must answer "Could not resolve".
2. Create ONE private repo for the whole project: `gh repo create <owner>/<repo> --private`.
3. Add the remote and push:
   `git -C "<root>" remote add origin https://github.com/<owner>/<repo>.git`, then
   `git -C "<root>" push -u origin main`. The HTTPS form uses the CLI's sign-in. An SSH key
   on GitHub works too: `git@github.com:<owner>/<repo>.git`.

#### 2.6.4 The personal access token: `GHCR_USER` / `GHCR_TOKEN`

The platform's scripts reach GitHub with ONE classic personal access token (PAT), kept in
`Installer\secrets.env`:

| Used by | For | Scope it needs |
|---|---|---|
| `install.bat`, on every target | logging the Docker engine in to GHCR, to pull the private images; on a server it also writes Watchtower's login (`/etc/watchtower/config.json`, readable by root only) | `read:packages` |
| `/install`'s image check ([5.2](user-guide-5-operations.md#_52-installing-and-reconfiguring)) | reading which commit each published image was built from | `read:packages` |
| `/make-it-so` | pushing images, through the login a local install made | `write:packages` |
| `/commit-session` | pushing, pulling `main` and cleaning up the session branch (ls-remote, delete, prune), when plain git cannot sign in | `repo` |
| Support's autofix runner (servers, only when it is on) | cloning and pushing the repo, pushing images | `repo`, `write:packages` |

It has to be a **classic** token: GHCR does not accept fine-grained tokens.

1. github.com → your picture → **Settings** → **Developer settings** → **Personal access
   tokens** → **Tokens (classic)** → **Generate new token (classic)**.
2. **Note:** what it is for, e.g. `<slug> workstation`. **Expiration:** 90 days (put a
   reminder in your calendar), not "No expiration".
3. **Scopes:** `repo` and `write:packages` (which includes `read:packages`). Nothing else: not
   `delete:packages`, not `admin:*`.
4. **Generate token** and copy it now. GitHub shows it only once.
5. **An organization with single sign-on (SAML):** next to the token, **Configure SSO** →
   **Authorize** for the organization. Without it, every call is refused.
6. In `Installer\secrets.env`, set `GHCR_USER=<your GitHub login>` (the account that made
   the token: a person, not the organization) and `GHCR_TOKEN=<the token>`. Never commit the
   file, and never paste the token into a chat, an issue or a command line.
7. **Check it:** `/install <env>` (or `Installer\deploy.ps1 check-images -Env <env>`) lists
   every image. "registry refused (401/403)" means a missing scope, or SSO not authorized.
   "unpublished" is fine before the first `/make-it-so`.

**A read-only token for servers (recommended).** A server keeps its registry login on disk,
so give it a second classic token with only `read:packages`, named e.g. `<slug> servers`.
Put it in the same `secrets.env` as `BETA__GHCR_TOKEN` / `PROD__GHCR_TOKEN`, and the
matching `<ENV>__GHCR_USER` if another account made it. The `<ENV>__` value wins for that
environment only, so this machine keeps the full token. A server with the autofix runner on
needs `repo` and `write:packages` instead.

**Renewing it** (before it expires):
1. Make the new token the same way.
2. Replace the value in `secrets.env`.
3. Run `/install <env>` on every server. It rewrites the Docker and Watchtower logins there.
4. On a second development site, run `devsite seal-secrets` and `devsite publish`
   ([1.4](user-guide-1-getting-the-framework.md#_14-devsite-a-second-development-site)), so the site gets the new value.
5. Delete the old token on the same GitHub page.

**If it leaked:** delete it on that page at once, then follow the renewal steps.

#### 2.6.5 Sharing the project

1. Always by GitHub invite:
   - a second development site: `Installer\devsite.bat invite <user>`
   - a copy: a **Read** collaborator invite on GitHub (no script needed, see [1.3](user-guide-1-getting-the-framework.md#owner-invite-someone-for-a-copy))
   - another organization: `Installer\fork.bat invite <admin>` ([chapter 1](user-guide-1-getting-the-framework.md))
2. If the autofix runner is on, give the repo a deploy key with write access
   (`Support/autofix-runner/README.md`). The runner clones the repo once and works in each
   module's folder (`GITHUB_REPO`, `<KEY>_REPO_SUBDIR`).

### 2.7 Domain, Cloudflare and email

If you left the public domain for later, choose it first. Until then the tree uses
`<slug>.localhost`, and `/target` offers to adopt the real domain when you have one.

The domain's nameservers are Cloudflare, so all DNS is edited in Cloudflare; the registrar only
holds the registration. In order:

1. **Zone.** Add the domain to Cloudflare and point the registrar's nameservers at it. At the
   registrar: Auto-Renew on, Registrar Lock on.
2. **DNS records.** `A @` and `A *` → the host IP, for each environment's domain. Proxied gives
   DDoS protection and hides the IP, but the origin must then serve a valid certificate;
   DNS-only keeps Let's Encrypt's HTTP-01 check simple.
3. **TLS mode:** SSL "Full (strict)". The router speaks **TLS 1.3 only**, with post-quantum hybrid
   key exchange (ML-KEM) whenever the other side supports it, as NSA's December 2026 advisory asks.
   Cloudflare does both towards your server on its own, so there is nothing to switch on. Anything
   that reaches the server directly, without Cloudflare, must support TLS 1.3.
4. **Turnstile:** a site whose hostnames include each apex; its keys go to `TURNSTILE_*`.
5. **Workers Paid plan** on the Cloudflare account. Email Sending requires it.
6. **Mail tokens and account ID**, in the `# ── MAIL` section of `secrets.env`:

   | Key | Cloudflare token (*Account API Tokens → Create Token → Custom token*) | Notes |
   |---|---|---|
   | `MAIL_CF_ACCOUNT_ID` | none: copy **Account ID** from the zone's *Overview* page | |
   | `MAIL_CF_SEND_TOKEN` | **Entire account: Email Sending → Edit**, nothing else | used by the SMTP bridge `mail-smtp` |
   | `MAIL_CF_DEPLOY_TOKEN` | **Entire account:** Workers Scripts, D1, Workers R2 Storage, Workers KV Storage → **Edit**; no zone, DNS or Email Routing rights | used by the Inbox deployer |
   | `MAIL_CF_BACKUP_TOKEN` | **Entire account: D1 → Edit**, nothing else | kept on the server for the nightly Inbox backup ([5.4](user-guide-5-operations.md#the-inbox-nightly-backup)), so never reuse the deploy token. Empty = no backup timer (`install.bat` warns and skips it) |

   Copy each token's **secret** (not its ID, and without "Bearer").
7. **Receiving (Email Routing).** Enable it and accept its MX records. Route `admin@` and
   `support@` (the catch-all) to the Inbox Worker (`orange-inbox-email`); there is no forwarding
   to outside mailboxes. Record any existing routing first: it is your rollback.
8. **Sending (Email Sending).** On-board the domain and accept its records (`cf-bounce`, DKIM);
   keep **one** SPF record; add a DMARC record (`p=none`, reports to `support@`).
9. **The Inbox.** The Inbox Worker's custom domain `inbox.<domain>` (a Worker custom domain only,
   never a server vhost or certificate name) and the `MAIL_INBOX_*` keys.
10. Set `<PFX>_MAIL_SEND_DRIVER=cloudflare` for each environment that sends through Cloudflare.

Each of these as a click-by-click checklist, with the risky steps marked, the rollbacks, the
fallback-SMTP cautions and quick status checks:
[reference/CLOUDFLARE_SETUP.md](reference/CLOUDFLARE_SETUP.md).

Showing a **local** install to someone elsewhere uses a Cloudflare *quick tunnel*, which needs
none of the above (no account, no domain):
[Sharing a local install](user-guide-5-operations.md#sharing-a-local-install).

### 2.8 Servers

For each environment on a real server (provider details in [5.1](user-guide-5-operations.md#_51-targets-and-cloud-providers)):

1. **Create the host**: a DigitalOcean Droplet, AWS EC2 instance, Azure VM or Google Compute
   Engine VM with Ubuntu LTS and at least 2 vCPU / 4 GB. For your own Linux box: provision or
   reuse the host, give it a static public IP or forward ports 80/443 to it, keep an OS
   firewall, and plan disk encryption and the HIPAA physical safeguards yourself, since no
   provider BAA applies.
2. **Firewall:** 22 (from your address only), 80 and 443.
3. **Record it:** `/target <env> <provider>` (or fill `<PFX>__DEPLOY_HOST` /
   `<PFX>__DEPLOY_USER` yourself), and set `<PFX>__DEPLOY_PASSWORD` yourself.
4. **Install the deploy key:** `Installer\deploy.ps1 setup-key -Env <env>` appends
   `Installer\.ssh\id_ed25519.pub` to the host. It prompts for the password once. Google Cloud
   has no password login: add the key to the VM's SSH keys instead ([5.1](user-guide-5-operations.md#google-cloud)).

`<PFX>` is `ALPHA`, `BETA` or `PROD`.

### 2.9 Object storage

- **Alpha (local):** nothing to do. It uses the local S3 test double (SeaweedFS, `storage-s3`).
- **Beta and production** run no local store. Create the bucket(s) on the provider's
  S3-compatible store (Spaces, S3, Google Cloud Storage, or Azure through an S3 gateway), with CORS, server-side
  encryption and versioning. Put the keys in `<PFX>__S3_ENDPOINT`, `<PFX>__S3_REGION`,
  `<PFX>__S3_ACCESS_KEY` and `<PFX>__S3_SECRET`, and a second key limited to the product's bucket in
  `<PFX>__PRODUCT_S3_ACCESS_KEY` / `<PFX>__PRODUCT_S3_SECRET` (on alpha the install makes that one).

### 2.10 Stripe, QuickBooks Online and Anthropic

**Stripe**, unless billing is "none yet":

1. Create the account and a restricted key → `CRB_<CONST>_STRIPE_KEY`.
2. Add a webhook endpoint `https://cerberus.<domain>/webhooks/stripe/<slug>`; its signing secret
   → `CRB_<CONST>_STRIPE_WH`.
3. The account id → `CRB_<CONST>_STRIPE_ACCT`.
4. Test keys can go in `ALPHA__CRB_<CONST>_STRIPE_KEY`.

`<CONST>` is your slug in capitals (for example `CRB_NXFRAMEWORK_STRIPE_KEY`).

**Renewal reminders and cancelling.** US law (ROSCA, California's Automatic Renewal Law) expects
a notice before a yearly renewal or before a free trial turns paid, and cancelling online as
easily as signing up. Cerberus sends the notice: for a plan of a year or more, and for a trial,
it emails the client's billing address (the product, the amount, the date and how to cancel),
once per renewal. Monthly plans get no notice. Today's Cerberus sells monthly plans only, so
nothing is sent yet. Before you sell a yearly plan or a trial:

1. In the Stripe dashboard, turn on **Upcoming renewal events** (Billing → Subscriptions and
   emails), so Stripe tells Cerberus ahead of each renewal.
2. Make sure Cerberus can send mail (the `EMAIL_*` keys); without them the notice is not
   delivered and Support gets an alert.
3. Check your product's tenant settings has **Cancel** next to the plan, one step plus a
   confirm (tenant billing rule 8).

**QuickBooks Online**, only for Stripe + QBO: create an Intuit developer app with the redirect
URI `https://cerberus.<domain>/qbo/callback`. Its credentials are set per entity through
Cerberus' admin API (the console has no QuickBooks screen), not in `secrets.env`: the steps are
in [the Cerberus guide](modules/cerberus.md#connect-quickbooks-online).

**Anthropic**, only if the autofix runner is on: `ANTHROPIC_PLATFORM_KEY`. The runner works on
servers only.

### 2.11 Compliance

The platform's technical safeguards are always on ([OVERVIEW.md](OVERVIEW.md#compliance-posture)).
The paperwork is yours. `TO_DO.md` lists only the regimes in `workspace.json` `compliance`; with
none declared it says so, and if the product later holds health, education or children's data,
edit `compliance` and add the matching steps. `compliance` also holds the privacy laws of where
your users are (`gdpr`, `ccpa`, `lgpd`, `pipeda`, `dpdp`, `cr8968`), from the `/use-framework`
region question; each adds its own TO_DO steps (below).

Customers who ask for a **SOC 2** report or an **ISO 27001** certificate are asking about your
company, not only the software. [The controls map](reference/CONTROLS_MAP.md) lists each common
control, what the framework already does for it (with the file or rule), what you must still do,
and the evidence an auditor will want.

- **Always:** a named security officer (`SECURITY_OFFICER_EMAILS`); encryption at rest (disk or
  LUKS, S3 server-side encryption); a backup retention policy; breach-notification contacts, and
  the roles in the incident runbook ([5.5](user-guide-5-operations.md#_55-security-incidents)).
- **HIPAA:** a BAA with the cloud provider and with every processor that may touch PHI (AWS,
  Azure and Google Cloud offer one; **check DigitalOcean's current BAA position before any PHI goes there**; a
  Linux box has none, so you own every safeguard). PHI never goes through Cloudflare Workers or
  mail.
- **CMIA:** breach notice within 15 business days (Cal. Health & Safety Code §1280.15); patient
  health information disclosed only as CMIA permits.
- **FERPA:** act as a "school official" under a written agreement with each school or district
  (legitimate educational interest, under the school's direct control); no re-disclosure; route
  parents' access and amendment requests to the school; keep a record of disclosures.
- **COPPA:** under-13 users; a school may consent for educational use only; no commercial use of
  the data; a written data-retention and deletion policy and a written security program.
- **California SOPIPA / AB 1584:** no targeted advertising, profiling or sale of student data;
  reasonable security; delete on the district's request; AB 1584 contract terms (records stay
  the district's, deleted at contract end, breach notice to parents).
- **Student data, any regime:** a signed data-privacy agreement with each district (many states
  publish a standard one).
- **Privacy laws of where your users are** (each contact is a line under "Who we are" in
  `router/legal/privacy.md`; fill it in or remove it):
  - **GDPR:** decide with counsel whether you need an EU representative (no establishment in the
    EU) and a data protection officer, and name them or remove their lines; with UK users, a UK
    representative too. A record of processing activities, a data processing agreement with each
    processor, and Standard Contractual Clauses for transfers.
  - **CCPA and other US states:** check whether their thresholds apply to you. Nothing is sold or
    shared, and Global Privacy Control is honoured; if that ever changes, act on the signal first.
  - **LGPD (Brazil):** name the encarregado. **PIPEDA (Canada):** name the privacy officer; with
    users in Quebec, check Law 25 too. **DPDP (India):** name the grievance contact; under-18s need a
    parent's consent. **Law 8968 (Costa Rica):** name the person responsible for the databases, and
    check whether they must be registered with PRODHAB.
  - **Anywhere else:** the pages have no section for that law. Ask counsel, then add one behind a
    new flag.

#### Legal pages, notices and launch checks

Your legal documents are your own files in **`router/legal/`**, one Markdown file each, plus
`legal.json`. The router turns them into pages at `https://<domain>/legal/` (and at the same
path on `app.`, `support.` and `cerberus.`). Every login and the landing footer show the links
for you, and the Inbox's sign-in page reads the same list. You never edit HTML and never copy a
page into a module.

- **What ships:** Privacy Policy, Terms of Service, Cookie Policy, Refund Policy (only while
  billing is on), Data & Compliance (the privacy rights of each law that applies, and how fast you answer a request), an Accessibility Statement, and Security and Vulnerability Disclosure (how to report a weakness and what you promise to do: [5.6](user-guide-5-operations.md#_56-vulnerability-reports-and-patching)).
  Two more are built but **not linked anywhere**, for you to send to a Customer that asks: a
  **Data Processing Agreement** (`/legal/dpa.html`; the Terms promise one on request) and, when
  HIPAA is in scope, a **Business Associate Agreement** (`/legal/baa.html`; signed before any PHI is
  put in). Both are templates with bracketed values that counsel must fill and review before you
  offer them.
  The router also serves `/.well-known/security.txt` on every site, the standard file security
  researchers look for, with your security contact and a link to that page.
  Each is a starting template, and each page shows a "template, not reviewed" banner until you
  say otherwise.
- **`legal.json`:**
  - `business`: your entity, registered address, contact email and an optional phone. These are
    shown on every page and in the landing footer, and `/use-framework` fills them in.
    `securityEmail` is where vulnerability reports go (the Security page and `security.txt`);
    left empty, reports go to the contact email.
  - `effective`: the date the documents take effect.
  - `reviewed`: set it to `true` once counsel has approved the documents. The banner then goes,
    and the build refuses `true` without an address.
  - `flags`: `billing`, `hipaa`, `cmia`, `ferpa`, `coppa` and `sopipa`. They switch the documents'
    conditional sections and the refund page on or off, so keep them in step with
    `workspace.json` `compliance` and your billing choice.
  - The privacy-law flags say where your users are: `gdpr` (EU, EEA, UK, Switzerland), `ccpa`
    (California and the other US state privacy laws), `lgpd` (Brazil), `pipeda` (Canada), `dpdp`
    (India) and `cr8968` (Costa Rica). Each turns on that law's section of Data & Compliance (legal
    basis, rights, how to ask) and its row in the response-time table, plus its contact line and
    transfer note in the Privacy Policy. A `legal.json` without them gets `gdpr` and `ccpa` on and
    the rest off. `/use-framework` sets them from where your users are. With `gdpr` on, fill in or remove the EU representative and DPO lines under "Who
    we are"; the other laws have a contact line of their own to fill. The Global Privacy Control
    paragraph is always shown: the signal is honoured, and since nothing is sold or shared it
    changes nothing.
  - `documents`: the list of pages. Each entry has a name, a title, a short link text, where the
    link shows (`login`, `landing`), an optional `when` flag, and `"unlisted": true` for a page
    that is built but linked from nowhere (the DPA and BAA).
- **Editing a document:**
  - Write plain Markdown: `##` and `###` headings, paragraphs, `-` and `1.` lists, tables,
    `**bold**`, `*italic*` and links.
  - `{{NAME}}`, `{{ENTITY}}`, `{{ADDRESS}}`, `{{EMAIL}}`, `{{SECURITY_EMAIL}}`, `{{PHONE}}`,
    `{{EFFECTIVE}}` and `{{DOMAIN}}` are filled in for you (`{{SECURITY_EMAIL}}` falls back to the
    contact email when `securityEmail` is empty).
  - A section that applies only sometimes goes between `<!-- if billing -->` and
    `<!-- endif -->` (`if not coppa`, `if hipaa|cmia` for any of, and `if gdpr & billing` for all of, work too).
  - Fill every bracketed value, such as `[State/Country]`. List them with
    `grep -n '\[[^]]*\]' router/legal/*.md`.
- **Adding a document:** add its `.md` file and an entry in `documents`. To remove one, delete
  both.
- **Check before you deploy:** run `node router/legal-build/build.mjs router/legal <any-folder>`.
  It stops on any mistake, such as an unknown placeholder or flag, an unclosed block, a link to a
  page that is switched off, or raw HTML. The router image runs the same build, so a broken
  document never ships. `/make-it-so` in `router` publishes the change.
- **Third-party licences:** `node Installer/third-party-notices.mjs` writes
  `THIRD_PARTY_NOTICES.md`, the list of every package, vendored library, base image and font each
  image ships, with its licence. It also writes a **software bill of materials** (SBOM) per image,
  `sbom/<image>.cdx.json` in the CycloneDX format, which customers and security scanners read.
  `--check` tells you when any of them is out of date, and `/make-it-so` will not build until
  they are current. Commit them with the change: the SBOM of an image is the file at the commit
  its `git-<sha>` tag names.
  - Read its **Needs review** list before launch.
- **Who owns what:** `PROVENANCE.md` (written by the same tool) states who owns the framework's
  work and the project's, and lists everything that is someone else's: vendored code, fonts, and
  derived work such as the snippets kit's espanso port. The framework's part comes from
  `provenance.json` and is never edited in a project. Yours is `provenance.project.json`, which
  `/use-framework` creates with your legal entity as owner. When a buyer or reviewer asks where the
  code, images or fonts came from, the answer is there, and Claude reads it instead of asking you.
  Every image, font or vendored folder you add gets an entry (`/new-module` and `/import-module`
  add theirs). Kit parts a module copies unchanged need none: the tool recognises them by content
  and lists them under the kit's entry. `--check` fails on anything declared nowhere (knowledge/provenance.md).
  - The document converter (`kits/mcp-kit/converter`, used only by modules that declare `mcp` in
    `documents:`) ships PyMuPDF. PyMuPDF is AGPL-3.0 unless you buy a commercial licence from
    Artifex.
- **Launch checks** (the rules every app follows):
  - legal-and-privacy: only strictly necessary cookies and
    no trackers; a data notice next to every form; a way for a tenant Owner to export and delete
    one person's data; a working unsubscribe on any marketing email; honest pricing and
    cancellation.
  - accessibility: WCAG 2.2 AA, checked with an axe-core run and
    a keyboard-only walk-through.

### 2.12 Emails and the first remote install

**The addresses:**

- `ADMIN_USER`: the first platform owner (seeded as an admin of Support, Cerberus, the product and
  every module with a sign-in) and the Let's Encrypt contact;
- `ADMIN_OWNERS` (optional): more platform owners, each exactly what `ADMIN_USER` is, as one quoted
  value `"a@x.com,First,Last; b@y.com,First,Last"`;
- `support@`: the From address and the catch-all mailbox;
- the security officer: breach alerts.

**The first remote install.** A server never builds: it pulls each module's image from your
registry (`ghcr.io/<namespace>`), and a new project's registry is empty. So:

1. **Publish every module once:** `/make-it-so` in `router`, `Support`, `Cerberus`, `mail` (it also
   publishes `mail-inbox`) and, once it is built, `Product`. Each publishes `:alpha`.
2. **For beta or production,** move those images to the environment's tag: `/promote all beta`,
   or `/promote all prod --from alpha` when there is no beta. An alpha server uses `:alpha` as it
   is.
3. `/target <env> <target>` if not done yet, then `/install <env>`. It first lists each
   module's image as fresh, STALE or unpublished ([5.2](user-guide-5-operations.md#_52-installing-and-reconfiguring)); every
   module you deploy should be fresh.
4. Check `https://<domain>`, `https://app.<domain>/health`, `https://support.<domain>/health`
   and `https://cerberus.<domain>/health`.
   - **Where errors land:** alpha and beta each report to their own Support. Production reports
     to **beta's** Support (production has no fixer of its own), unless there is no reachable
     beta (no `BETA_DOMAIN`, or beta on a local machine), in which case it keeps its own. So
     watch beta's Support desk for production's errors, and pin the same service-auth key for
     production → beta's Support (the `secrets.env.template` comments say which).
5. Once the product is deployed, set the `product` row to `monitor: true` in
   `Support/server/systems.js`.
6. In the Support desk (admins), under **Settings → Reply webhooks**, give each system the
   address that takes Support's replies (`<SYS>_WEBHOOK_URL`); without one, **Reply** on that
   system's messages is unavailable. The desk's other admin views: **Users** (add staff; **New
   authenticator** for someone who lost theirs, which signs them out and emails a new setup),
   **Fix jobs** (the autofix queue, read-only: approve or reject from the emailed links, or resend
   them), **Incidents** ([5.5](user-guide-5-operations.md#_55-security-incidents)) and **Chains** (each module's append-only
   records: the last anchored row, the last hourly check, every prune). Details:
   [the Support guide](modules/support.md).

### 2.13 Changing things later

| You want to… | Use |
|---|---|
| move an environment (e.g. production to AWS) | `/target <env> <provider>`: edits `secrets.env`, `workspace.json` and `TO_DO.md` (it appends the provider steps); never installs |
| apply configuration to a server, or reinstall | `/install <env>` (idempotent; data volumes are kept) |
| change one stack's configuration | `/install reconfig <stack> [env]` |
| add or change a configuration key | `Installer\secrets.env.template`, then `/review-install` and `/install` |
| change the platform code itself (Installer, router, Support, Cerberus, mail, commands, knowledge base, kits) | [MAINTAINERS_GUIDE.md](MAINTAINERS_GUIDE.md): where each kind of change goes, the verification gate and the end-to-end test |
| take the framework's later fixes and features | `/framework-update` ([2.14](#_214-framework-updates)) |

### 2.14 Framework updates

Your project is a copy of the framework, so a fix made in the framework later does not reach
it by itself. `/framework-update` brings it in.

> **⚠ Update only on top of work you will keep.** `/framework-update` commits the update **on
> your current branch**, after whatever is already committed there. From then on, your work and
> the update travel together:
>
> - `/commit-session` keeps both: it merges them into `main`.
> - **`/abandon-session` throws both away.** The update is lost with your work. The shared commands
>   it already installed into `~/.claude` stay at the newer version, while your project goes back to
>   the older framework. As a safety net, `/abandon-session` stops when the branch holds an
>   update. It lists the update and asks, and deletes nothing unless you choose **Abandon anyway**.
>   It also refuses while an update is applied but not yet committed or aborted.
>
> So, before you run it:
>
> - **Finish what is in progress first.** If you are trying something you may drop, do not update
>   now. Either keep it with `/commit-session` or drop it with `/abandon-session`, then run
>   `/framework-update` in a fresh session with nothing of yours in progress.
> - **Never commit an experiment just to get past** "Commit or set aside your changes first". That
>   message asks for work you are keeping, not for a commit of any kind.
> - **Right after the update, run `/commit-session`**, before starting other work, so the update is
>   on `main` and no later abandon can take it with it.
>
> If an update was lost with an abandoned session, run `/framework-update` again. `framework.base`
> went back with the branch, so the same changes are offered again, and the commands already in
> `~/.claude` are found unchanged.

1. **Where it starts.** `workspace.json` `framework` records the framework repository
   (`source`) and the framework commit your project matches (`base`). `clone.bat` / `clone.sh`
   note the commit they copied, and `/use-framework` keeps it there. A project made before this
   existed has no `base`: the first `/framework-update` finds it by comparing your project's
   first commit with the framework's commits of that day. It shows you the match, records it
   once you agree, and commits only `workspace.json`.
2. **The plan.** It rebuilds the framework at `base` and at its newest commit, both with your
   project's names in place of the placeholders, and lists every file the framework changed:
   - **take**: you never touched it
   - **new**: a file the framework added
   - **merge**: you both changed it, in different places
   - **CONFLICT**: you both changed the same lines
   - **you deleted it**: the framework changed a file you removed

   It also lists what it leaves alone: framework-only files, and your own `workspace.json`,
   `TO_DO.md`, product folder, rate lines and handoff mailbox (only the mailbox's `README.md`
   comes from the framework, never its threads or `INDEX.md`). And it shows the **upgrade notes** the update brings
   ([reference/UPGRADE_NOTES.md](reference/UPGRADE_NOTES.md)): a change your own code may have to
   follow, such as a value the framework no longer gives your product. Nothing changes until you
   say **Apply**.
3. **The merge.** It is an ordinary git merge, so your edits stay. Claude resolves each
   conflict so that both changes survive (e.g. a module you registered goes into the
   framework's new list) and asks you when they really disagree. A new key in
   `secrets.env.template` that a person fills gets its steps in `TO_DO.md`. Then come the
   checks (`bash -n`, `node --check`, the tests).
4. **Your OK.** You see the staged result and choose **Commit**, **Abort** (everything back
   exactly as it was) or **Leave it staged**. On commit, `framework.base` moves to the new
   commit, so the next update starts from there. Changed shared commands are merge-installed
   into `~/.claude`, and it tells you whether to reinstall (`/install`) or rebuild images
   (`/make-it-so`). Its report repeats the upgrade notes, so you can do what they ask.

**Your own changes to framework code.** Your project may change the modules that came with the
framework (Installer, router, Support, Cerberus, mail, the kits), but each such change is one
of three kinds (knowledge/framework-changes.md):
project-specific at a place the framework provides for it (registering a module, your product's
billing template), a **general fix** (send it to the framework rather than patching only your
copy, then take it back with `/framework-update`), or a last-resort local change. Three things
keep track of them:

- **`/commit-session`** checks, before committing, whether the commit changes framework files
  that have not been reviewed, and asks you how to record them. The answers go into
  `framework-changes.json` at the root, committed with the work.
- **`/framework-update drift`** lists every framework file your project differs in, each marked
  *not reviewed*, *changed since review*, *kept on purpose* or *sent to the framework*, and shows
  the differences on request. `/framework-update` offers this review before each update.
- **Handoffs.** When a session posts a handoff to a framework module (e.g. Product → Cerberus),
  or is about to change code to answer one, it tells you that framework code may change, and
  decides the kind with you first.

Run it on a clean working tree, with nothing in progress that you might abandon (see the warning
at the top of this section), then run `/commit-session` at once, so the update reaches `main` and
every development site gets it. You need read access to the framework repository
(the owner grants it with `devsite invite <you> pull`). `/framework-update status` only reports
how far behind you are. The engine is `Installer/framework-update.mjs`.

**Next:** describe and build the product, [chapter 3](user-guide-3-creating-the-application.md).

---

← [1. Getting the framework](user-guide-1-getting-the-framework.md) · [NXframework User Guide](USER_GUIDE.md) · [3. Creating the application](user-guide-3-creating-the-application.md) →
