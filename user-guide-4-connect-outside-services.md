## 4. Connect outside services

### When to use it

When your project is ready to leave your computer: before its first install on a server, or when
you turn on something that needs an outside account. Each service below is one block of your
`TO_DO.md` ([chapter 3](user-guide-3-start-a-project.md#your-to-do-list)), in this order:

- [GitHub](#github): where your code and the published versions of your platform are kept;
- [your domain, Cloudflare and email](#your-domain-cloudflare-and-email);
- [file storage](#file-storage);
- [Stripe, QuickBooks Online and Anthropic](#stripe-quickbooks-online-and-anthropic): payments,
  accounting and the AI service;
- [compliance](#compliance), with your
  [legal pages, notices and launch checks](#legal-pages-notices-and-launch-checks).

Servers themselves, the admin emails and the first install on a server are in
[chapter 11](user-guide-11-put-it-on-a-server.md).

**Where the values go.** Every key, token and password you get from these services goes into one
file, the settings file **`Installer\secrets.env`**. It holds the settings and secrets of every
stage. The installer is the only thing that turns it into each part's own settings, so they never
drift apart. Never paste a token into a chat, an issue or a command.

Some settings are per stage. Their names start with **`ALPHA`**, **`BETA`** or **`PROD`**, written
`<PFX>` below.

### GitHub

GitHub holds three things for your project:

- **the code**: ONE private *repository* (the online copy of your project, with every version);
- **the published versions** of each part of the platform: private *packages* in GitHub's
  container registry (GHCR). A package holds a *container image*, the packed, ready-to-run version
  of one part, which your servers download;
- **who may see them**: the people invited to the repository, and the access set on each package.

The project's identity file, `workspace.json`, records the names of all three.

#### The account and the organization

**What you do** (on github.com; Claude can't do these for you):

1. **A GitHub account** for yourself, with two-factor sign-in turned on (**Settings → Password and
   authentication**). An organization requires it of its members.
2. **An organization**, for a company project: github.com → **+** → **New organization** → the
   **Free** plan. It becomes the *owner*: the repository and the packages then belong to the
   organization, not to one person, and stay when people leave. A personal project can use your
   own account as the owner instead.
3. **Let members create packages** (an organization only): **Settings → Packages → Package
   creation**, and allow **Private**. Without it, the first publish of an update is refused.
4. **If you answered "later"** for the GitHub owner when you set up the project, it still uses a
   temporary name, `<slug>/<slug>`. Change it now, before the first upload, as the GitHub section of
   `TO_DO.md` says.

**What to tell Claude:**

> I've created the GitHub organization `acme-co`. Change the project's temporary GitHub name to
> `acme-co/acme`.

#### GitHub on this computer

`setenv.bat` installed GitHub's command-line tool, and clone signed it in (chapters 1 and 2).

**What to tell Claude:**

> Check that GitHub is signed in on this computer.

**What you will see.** Claude shows which GitHub account is signed in, and what it is allowed to
do. If it needs to, it signs you in again in your browser and lets git use the same sign-in, so
git never asks for a password. To publish versions with that sign-in, it adds the right to read
and write packages.

#### The repository

**What to tell Claude:**

> Create the private GitHub repository for this project and upload the project to it.

**What you will see.** Claude checks that the name is free, creates ONE private repository for the
whole project, links your project to it and uploads it. It uses GitHub's sign-in on this computer;
a key for GitHub (an *SSH key*) works too.

**How to check it worked.** The repository's page on GitHub shows your project's files, marked
**Private**.

#### The access token

The platform's own scripts reach GitHub with ONE *personal access token*: a long password made for
programs, kept in the settings file as **`GHCR_USER`** (your GitHub login) and **`GHCR_TOKEN`**
(the token). It is used:

- by every install, on every target, to download the private packages. On a server it also writes
  the sign-in that Watchtower uses (Watchtower is the helper on each server that picks up new
  versions);
- by the install's image check, which reads which version of the code each published package was
  built from;
- by `/make-it-so`, which publishes a new version;
- by `/commit-session`, which saves your work to GitHub, when plain git can't sign in;
- by Support's autofix runner, on servers, only when it is on.

It has to be a **classic** token: GitHub's package registry doesn't accept the newer
"fine-grained" kind.

**What you do:**

1. On github.com: your picture → **Settings → Developer settings → Personal access tokens →
   Tokens (classic) → Generate new token (classic)**.
2. **Note:** what it's for, for example `<slug> workstation`. **Expiration:** 90 days, not "No
   expiration". Put a reminder in your calendar.
3. **Scopes:** tick **`repo`** and **`write:packages`** (which includes reading packages). Nothing
   else: not `delete:packages`, not any `admin:` scope.
4. Click **Generate token** and copy it now. GitHub shows it only once.
5. **If your organization uses single sign-on (SAML):** next to the token, **Configure SSO →
   Authorize** for the organization. Without it, every call is refused.
6. In `Installer\secrets.env`, set `GHCR_USER=` to your GitHub login (the person who made the
   token, not the organization) and `GHCR_TOKEN=` to the token. Never save this file to GitHub, and
   never paste the token into a chat, an issue or a command.

**What to tell Claude:**

> Check that my GitHub token can see the project's images.

**What you will see.** Claude runs the install's image check and lists every package:

- **"registry refused (401/403)"** means a scope is missing, or single sign-on isn't authorized;
- **"unpublished"** is fine before your first publish.

**A read-only token for servers (recommended).** A server keeps its registry sign-in on its disk,
so give servers a second classic token with only **`read:packages`**, named for example
`<slug> servers`. Put it in the same settings file as `BETA__GHCR_TOKEN` and `PROD__GHCR_TOKEN`,
with a matching `BETA__GHCR_USER` or `PROD__GHCR_USER` if another account made it. The value for a
stage wins for that stage only, so this computer keeps the full token. A server with the autofix
runner on needs `repo` and `write:packages` instead.

**Renewing it**, before it expires:

1. Make the new token the same way.
2. Replace the value in the settings file.
3. Ask Claude to reinstall every server (*"Install beta again with the new token"*). That rewrites
   the registry and Watchtower sign-ins there.
4. If you have a second development site, ask Claude to seal and publish the settings again, so
   that site gets the new value ([chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#working-from-a-second-computer-or-place-devsite)).
5. Delete the old token on the same GitHub page.

**If it leaked:** delete it on that page at once, then follow the renewal steps.

#### Sharing the project

- **Always by GitHub invitation:**
  - a second development site: see [chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#working-from-a-second-computer-or-place-devsite);
  - someone who gets a copy: a **Read** invitation on GitHub, no script needed
    ([chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#if-youre-the-owner-give-someone-access));
  - another organization: see [chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#handing-the-project-to-another-organization-fork).
- **If the autofix runner is on**, the repository needs a *deploy key* with write access: a key
  that lets the runner, and nothing else, save changes to it. The runner copies the repository
  once and works in each module's folder. Ask Claude: *"Set up the autofix runner's deploy key."*

### Your domain, Cloudflare and email

**If you left the public domain for later, choose it first.** Until then the project uses
`<slug>.localhost`. When you change where a stage runs (`/target`), Claude offers to switch to the
real domain once you have one.

Your domain's *nameservers* (the service that answers "where is this address?") are Cloudflare, so
every address record is edited in Cloudflare. Your registrar, where you bought the domain, only
holds the registration.

**What you do**, in this order:

1. **Add the domain to Cloudflare** and point the registrar's nameservers at Cloudflare. At the
   registrar, turn **Auto-Renew** on and **Registrar Lock** on.
2. **Address records.** For each stage's domain, two records pointing at that server's IP address:
   one for the domain itself and one for every name under it (`A @` and `A *`). Start them as
   *DNS only* (the plain setting): the first install then gets its free certificate (Let's
   Encrypt) without trouble. For beta and production, switch them to *Proxied* once that
   certificate is there (step 11): all traffic then passes through Cloudflare, which hides the
   server's address and keeps scripts out.
3. **Encryption mode:** set SSL to **"Full (strict)"**. The platform's front door speaks
   **TLS 1.3 only** (the newest version of the encryption behind the padlock), with *post-quantum*
   protection (ML-KEM) whenever the other side supports it, as NSA's December 2026 advisory asks.
   Cloudflare does both towards your server on its own, so there is nothing to switch on. Anything
   that reaches your server directly, without Cloudflare, must support TLS 1.3.
4. **Turnstile**, Cloudflare's check that a visitor is a person: add a site whose hostnames include
   each stage's main domain (and the Inbox's address, if it is not under that domain), and put its
   keys in the `TURNSTILE_` settings. Every sign-in page (the Inbox's too), every
   sign-up form and the landing page's *Request access* box use it, so most people never see a
   puzzle and scripts cannot sign in. On your own computer the platform uses Cloudflare's test keys
   instead, so nothing is needed there. On a server without the keys, or while Cloudflare cannot
   be reached, the sign-in pages say *Sign-in is unavailable right now* instead of letting anyone
   in; *Could not confirm you are a person* means the check itself said no, so try again. Someone
   who cannot pass the check (it asks for something they cannot do) contacts you through the
   address on the *Accessibility* page, linked under every sign-in.
5. **The Workers Paid plan** on your Cloudflare account. Cloudflare's Email Sending requires it.
6. **Mail tokens and the account ID**, in the `MAIL` section of the settings file. Make each token
   under **Account API Tokens → Create Token → Custom token**, with only the rights shown:

   | Setting | What to put there | Rights |
   |---|---|---|
   | `MAIL_CF_ACCOUNT_ID` | the **Account ID**, copied from the domain's *Overview* page | none: it isn't a token |
   | `MAIL_CF_SEND_TOKEN` | the token that sends mail | **Entire account: Email Sending → Edit**, nothing else |
   | `MAIL_CF_DEPLOY_TOKEN` | the token that sets up the Inbox | **Entire account:** Workers Scripts, D1, Workers R2 Storage, Workers KV Storage → **Edit**; no zone, DNS or Email Routing rights |
   | `MAIL_CF_BACKUP_TOKEN` | the token for the Inbox's nightly backup ([chapter 15](user-guide-15-keep-it-safe-and-backed-up.md)), kept on the server, so never reuse the deploy token | **Entire account: D1 → Edit**, nothing else. Left empty, there is no nightly backup: the install warns and skips it |

   Copy each token's **secret**, not its ID, and without the word "Bearer".
7. **Receiving mail (Email Routing).** Turn it on and accept its mail records. Send `admin@` and
   `support@` (which catches every other address) to the Inbox, the platform's own web mailbox. Mail
   is never forwarded to outside mailboxes. Write down any routing that's already there first: it
   is how you undo the change.
8. **Sending mail (Email Sending).** Add the domain and accept its records (`cf-bounce` and
   *DKIM*, which prove your mail really comes from you). Keep **one** *SPF* record. Add a *DMARC*
   record set to `p=none`, with reports going to `support@`.
9. **The Inbox's address:** `inbox.<domain>`, set up in Cloudflare as the Inbox's own custom
   domain (never on your server or its certificate), and the `MAIL_INBOX_` settings.
   The Inbox uses the same fixed names in Cloudflare every time (for example `orange-inbox-web`).
   If your Cloudflare account already holds another platform's Inbox, give this one a prefix
   with `MAIL_INBOX_NAME_PREFIX` (lower-case letters, digits and `-`, ending in `-`, for example
   `acme-`), so the two never overwrite each other. Set it once, before the Inbox is first set up:
   changing it later sets up a second, empty Inbox.
10. For each stage that sends mail through Cloudflare, set `<PFX>_MAIL_SEND_DRIVER=cloudflare`.

11. **Keep scripts out (beta and production)**, after each stage's first install. Some tools copy a
    person's sign-in from their browser and then pull data from your product's behind-the-scenes
    connections (its *API*, the addresses the pages fetch their data from) with a script. Three
    things stop them, all done in Cloudflare and in your settings file:
    - **Cloudflare in front of everything:** the address records switched to *Proxied*, encryption
      on "Full (strict)", and your server set to answer only Cloudflare (`EDGE_ONLY=on` for that
      stage, then reinstall; the install does this only once the records are *Proxied*, and tells
      you if they are not yet). Nobody can then reach the server around Cloudflare.
    - **Bot protection:** Cloudflare's **Pro** plan or higher, with *Super Bot Fight Mode* (or, on
      the Enterprise plan, *Bot Management*). The Free plan's *Bot Fight Mode* is not used: it would
      also block Stripe's payment notices. A short list of addresses that programs are meant to
      call (payment notices, certificate renewals, health checks) is let through, and those
      addresses never accept a person's sign-in. Claude prints the exact rules to paste into
      Cloudflare for each stage.
    - **Limits on how fast anyone can go:** Cloudflare limits each internet address on the sign-in
      pages and the API, and each site (the Inbox too) limits each signed-in person as well as each
      address, per minute and per hour. Someone who goes past a limit sees **Too many requests — wait a moment
      and try again.** A person who uses up the hourly limit shows up in your Support desk as
      "Hourly request budget spent", which usually means a script is using their sign-in. The
      limits are sized for a person working fast; if real people reach them, ask Claude to raise
      them (they are settings, `API_RATE_…`, and take effect at the next install).

**What to tell Claude:**

> Walk me through setting up my domain and email in Cloudflare, one step at a time.

> Put Cloudflare's protection in front of the beta sites.

> Print the Cloudflare rules for production.

**What you will see.** Claude takes you through the Cloudflare checklist,
[reference/CLOUDFLARE_SETUP.md](reference/CLOUDFLARE_SETUP.md): each step click by click, with the
risky steps marked, how to undo each one, cautions about a fallback mail server, and quick checks
of where you are.

**How to check it worked.** The checklist's *quick status checks*: for example, mail sent to
`support@` arrives in the Inbox, and mail you send shows as passing DKIM and DMARC. For step 11,
the checklist's last step: each site still signs you in, a test payment notice from Stripe still
arrives, and the server's own address no longer answers on its own.

**Showing a local install to someone** elsewhere needs none of this (no Cloudflare account, no
domain): it uses a temporary Cloudflare link, see [chapter 12](user-guide-12-show-it-to-someone.md).

### File storage

Files your users upload are kept in *object storage*: cloud storage that holds files in named
areas called *buckets*.

- **Alpha, on your computer:** nothing to do. It uses a local stand-in for cloud storage
  (SeaweedFS).
- **Beta and production** have no local store. **What you do:**
  1. Create the bucket or buckets at your provider's S3-compatible storage (S3 is the common
     standard): DigitalOcean Spaces, Amazon S3, Google Cloud Storage, or Azure through an S3
     gateway.
  2. Turn on **CORS** (which lets your web pages reach the bucket), **server-side encryption** and
     **versioning** (which keeps earlier versions of each file).
  3. Put the storage address and keys in the settings file: `<PFX>__S3_ENDPOINT`,
     `<PFX>__S3_REGION`, `<PFX>__S3_ACCESS_KEY` and `<PFX>__S3_SECRET`.
  4. Make a second key that can reach only the product's bucket, and put it in
     `<PFX>__PRODUCT_S3_ACCESS_KEY` and `<PFX>__PRODUCT_S3_SECRET`. On alpha the install makes this
     one for you.

**What to tell Claude:**

> Help me set up file storage for beta on DigitalOcean Spaces.

**How to check it worked.** On that server, a file uploaded in your product can be opened again.

### Stripe, QuickBooks Online and Anthropic

#### Stripe

Unless you chose "none yet" for billing. Stripe takes your customers' card payments.

**What you do** (in Stripe):

1. Create the account and a **restricted key**. It goes in `CRB_<CONST>_STRIPE_KEY`.
2. Add a **webhook endpoint** (the address where Stripe tells Cerberus about each payment):
   `https://cerberus.<domain>/webhooks/stripe/<slug>`. Its signing secret goes in
   `CRB_<CONST>_STRIPE_WH`.
3. The **account ID** goes in `CRB_<CONST>_STRIPE_ACCT`.
4. Stripe's **test keys** can go in `ALPHA__CRB_<CONST>_STRIPE_KEY`.

`<CONST>` is your slug in capital letters (for example `CRB_NXFRAMEWORK_STRIPE_KEY`).

**What to tell Claude:**

> Help me connect Stripe for billing.

More about billing, and every everyday job in Cerberus: [the Cerberus guide](modules/cerberus.md#connect-stripe).

#### Renewal reminders and cancelling

US law (ROSCA, and California's Automatic Renewal Law) expects a notice before a yearly renewal,
or before a free trial turns paid, and cancelling online as easily as signing up.

**Cerberus sends the notice.** For a plan of a year or more, and for a trial, it emails the
client's billing address once per renewal: the product, the amount, the date and how to cancel.
Monthly plans get no notice. Today's Cerberus sells monthly plans only, so nothing is sent yet.

**Before you sell a yearly plan or a trial:**

1. In the Stripe dashboard, turn on **Upcoming renewal events** (**Billing → Subscriptions and
   emails**), so Stripe tells Cerberus ahead of each renewal.
2. Make sure Cerberus can send mail (its `EMAIL_` settings). Without them the notice isn't
   delivered, and Support gets an alert.
3. Check that your product's tenant settings page has **Cancel** next to the plan: one step plus a
   confirmation (the platform's tenant billing rule, rule 8).

#### QuickBooks Online

Only if you chose Stripe and QuickBooks Online.

1. Create an **Intuit developer app** with the redirect address
   `https://cerberus.<domain>/qbo/callback`.
2. Its credentials are **not** kept in the settings file. They are set for each business entity
   through Cerberus (the console has no QuickBooks screen): the steps are in
   [the Cerberus guide](modules/cerberus.md#connect-quickbooks-online).

#### Anthropic

Only if Support's autofix runner is on: the runner uses Claude through Anthropic's service, with
the key in `ANTHROPIC_PLATFORM_KEY`. The runner works on servers only.

### Compliance

**The platform's technical safeguards are always on** (see
[the compliance posture in the overview](OVERVIEW.md#compliance-posture)), among them encryption
at rest, scrubbed error reports, and strict security settings for browsers (HSTS and a strict
content security policy). That makes it a solid base for
products that handle health or student records. **The paperwork is yours**, and `TO_DO.md` lists
what the code can't cover, such as a signed agreement with your cloud provider and a backup
retention policy.

**Which steps you get.** `TO_DO.md` lists only the rules (*regimes*) you chose when you set up the
project; with none chosen, it says so. The same list holds the privacy laws of where your users
are (GDPR, CCPA, LGPD, PIPEDA, DPDP and Costa Rica's Law 8968), from the "where are your users"
question, and each adds its own steps (below).

**What to tell Claude**, if your product later holds health, education or children's data:

> Our product will now hold health records. Add HIPAA to the project's compliance list and the
> steps that go with it.

**SOC 2 and ISO 27001.** A customer who asks for a SOC 2 report or an ISO 27001 certificate is
asking about your company, not only the software. [The controls map](reference/CONTROLS_MAP.md)
lists each common control, what the framework already does for it, what you still must do, and the
evidence an auditor will want.

**The steps, by regime:**

- **Always:**
  - a named security officer (the security-officer emails you gave at setup);
  - encryption at rest (the server's disk, and the storage's server-side encryption);
  - a policy for how long backups are kept;
  - breach-notification contacts, and the roles in the incident runbook
    ([chapter 15](user-guide-15-keep-it-safe-and-backed-up.md)).
- **HIPAA** (US health data):
  - a *BAA*, a business associate agreement, with the cloud provider and with every processor that
    may touch patient health information (PHI). AWS, Azure and Google Cloud offer one. **Check
    DigitalOcean's current position on BAAs before any PHI goes there.** A Linux box of your own
    has none, so you own every safeguard;
  - PHI never goes through Cloudflare Workers or mail;
  - notes on a record are seen only by the person who wrote it: there are no shared notes.
- **CMIA** (California medical information): breach notice within 15 business days (California
  Health & Safety Code §1280.15); patient health information disclosed only as CMIA permits. Notes
  on a record are seen only by the person who wrote it, as with HIPAA.
- **FERPA** (US student records):
  - act as a "school official" under a written agreement with each school or district (a
    legitimate educational interest, under the school's direct control);
  - no re-disclosure;
  - send parents' requests to see or correct records to the school;
  - keep a record of disclosures.
- **COPPA** (children under 13):
  - a school may consent for educational use only;
  - no commercial use of the data;
  - a written data-retention and deletion policy, and a written security program.
- **California SOPIPA / AB 1584:**
  - no targeted advertising, profiling or sale of student data;
  - reasonable security;
  - delete on the district's request;
  - AB 1584 contract terms: the records stay the district's, are deleted at the contract's end,
    and parents get a breach notice.
- **Student data, under any regime:** a signed data-privacy agreement with each district (many
  states publish a standard one).
- **Privacy laws of where your users are.** Each contact below is a line under "Who we are" in
  your Privacy Policy (`router/legal/privacy.md`): fill it in, or remove it.
  - **GDPR** (EU, EEA, UK, Switzerland): decide with your lawyer whether you need an EU
    representative (if you have no establishment in the EU) and a data protection officer, and
    name them or remove their lines. With UK users, a UK representative too. Keep a record of
    processing activities, a data processing agreement with each processor, and Standard
    Contractual Clauses for transfers.
  - **CCPA and other US states:** check whether their thresholds apply to you. Nothing is sold or
    shared, and the Global Privacy Control signal is honoured; if that ever changes, act on the
    signal first.
  - **LGPD (Brazil):** name the *encarregado* (the data protection officer).
  - **PIPEDA (Canada):** name the privacy officer. With users in Quebec, check Law 25 too.
  - **DPDP (India):** name the grievance contact. Users under 18 need a parent's consent.
  - **Law 8968 (Costa Rica):** name the person responsible for the databases, and check whether
    they must be registered with PRODHAB.
  - **Anywhere else:** the pages have no section for that law. Ask your lawyer, then ask Claude to
    add a section for it, behind a new switch.

#### Legal pages, notices and launch checks

**Your legal documents are your own files**, one per page, in the `router/legal` folder. The
platform turns them into web pages at `https://<domain>/legal/` (and at the same address on
`app.`, `support.` and `cerberus.`). Every login page and the landing page's footer link to them
for you, and so does the Inbox's sign-in page. You never edit web code, and never copy a page into
a module.

**What ships:**

- Privacy Policy;
- Terms of Service;
- Cookie Policy;
- Refund Policy, only while billing is on;
- Data & Compliance: the privacy rights under each law that applies, and how fast you answer a
  request;
- an Accessibility Statement;
- Security and Vulnerability Disclosure: how to report a weakness, and what you promise to do
  ([chapter 15](user-guide-15-keep-it-safe-and-backed-up.md)).

- **Two more are built but not linked anywhere**, for you to send to a customer who asks:
  - a **Data Processing Agreement** (`/legal/dpa.html`; the Terms promise one on request);
  - when HIPAA applies, a **Business Associate Agreement** (`/legal/baa.html`), signed before any
    PHI is put in.

  Both are templates with values in brackets that your lawyer must fill in and review before you
  offer them.
- **A file for security researchers.** Every site also serves `/.well-known/security.txt`, the
  standard file they look for, with your security contact and a link to the Security page.
- **Every page starts as a template**, and shows a "template, not reviewed" banner until you say
  otherwise.

**What you do:**

1. **Fill every value in brackets**, such as `[State/Country]`. Ask Claude to list them.
2. **Check your business details.** Your entity, registered address, contact email and an optional
   phone show on every page and in the landing page's footer; the setup filled them in. Reports of
   security weaknesses go to your security email, or to the contact email if there is none.
3. **Set the date** the documents take effect.
4. **Keep the switches in step.** Your billing choice, your compliance rules and where your users
   are each turn sections on or off (and the Refund Policy). Each privacy-law switch adds that
   law's part of Data & Compliance (legal basis, rights, how to ask, how fast you answer) and its
   contact line and transfer note in the Privacy Policy. Without any of them set, GDPR and CCPA are
   on and the rest off; the setup sets them from where your users are. With GDPR on, fill in or
   remove the EU representative and data protection officer lines under "Who we are"; the other
   laws have a contact line of their own to fill. The Global Privacy Control paragraph is always
   shown: the signal is honoured, and since nothing is sold or shared, it changes nothing.
5. **Have your lawyer review them.** Once they approve, tell Claude, and it marks the documents as
   reviewed. The banner then goes. The pages refuse to be marked reviewed without a business
   address.

**What to tell Claude:**

> List every value in brackets in the legal pages that I still need to fill in.

> In the Refund Policy, say that refunds are possible within 14 days.

> Add a page for our Acceptable Use Policy, linked on the login pages.

> Our lawyer approved the legal pages. Mark them as reviewed and publish them.

**What you will see.** Claude edits the page (each is a plain text file), checks that every page
still builds, and publishes the change when you say so. The check stops on any mistake, such as an
unknown placeholder, a link to a page that is switched off, or web code in a page. The front door
runs the same check when it is built, so a broken document never reaches your users.

**How to check it worked.** Open `https://<domain>/legal/` (on your computer,
`https://<slug>.localhost/legal/`): your pages show with your details, and the banner is gone once
they are reviewed.

**Third-party licences.** Your platform includes other people's software. A tool writes
`THIRD_PARTY_NOTICES.md`: every package, borrowed library, base image and font each part ships,
with its licence. It also writes a *software bill of materials* (SBOM) for each part: a standard
list of everything inside it, which customers and security scanners read. The tool tells you when
any of these is out of date, and publishing refuses to build until they are current. They are
saved with each change, so the SBOM of a published version is the one saved with its code.
- **Read its "Needs review" list before launch.**
- **The document converter** (part of [documents for AI](kits/documents-for-ai.md), used only by
  modules that turn it on) ships PyMuPDF. PyMuPDF is under the AGPL-3.0 licence unless you buy
  a commercial licence from Artifex.

**Who owns what.** `PROVENANCE.md`, written by the same tool, says who owns the framework's work
and yours, and lists everything that is someone else's: borrowed code, fonts, and work derived
from others', such as the snippets kit's espanso port. The framework's part is never edited in a
project; yours names your legal entity as owner, from the setup. When a buyer or reviewer asks
where the code, images or fonts came from, the answer is there, and Claude reads it instead of
asking you. Every image, font or borrowed folder you add gets an entry (adding a module does this
for its own). Kit parts a module copies unchanged need none: the tool recognises them and lists
them under the kit. The check fails on anything declared nowhere.

> Update the third-party licence list and show me anything that needs review.

**Launch checks.** Before launch, Claude checks the rules every app follows:

- **Legal and privacy:** only cookies that are strictly needed, and no trackers; a data notice
  next to every form; a way for a tenant's Owner to export and delete one person's data; a working
  unsubscribe on any marketing email; honest pricing and cancelling.
- **Accessibility:** the WCAG 2.2 AA standard, checked with an automatic accessibility scan (axe)
  and a walk-through using only the keyboard.

> Run the launch checks for legal, privacy and accessibility.

### Good to know

- **A new GitHub token is shown only once**, so copy it straight into the settings file.
- The technical details (the commands Claude runs, what each token is used for, the legal pages'
  settings and placeholders, and where each file lives) are in
  [Builders: setting up a project](builders/setup.md).

---

← [3. Start a project](user-guide-3-start-a-project.md) · [NXframework User Guide](USER_GUIDE.md) · [5. Describe your product and have it built](user-guide-5-describe-your-product-and-have-it-built.md) →
