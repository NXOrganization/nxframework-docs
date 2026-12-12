## 3. Creating the application

**For:** whoever specifies the product. **At the end** `Product\functionality.txt` says what
you are building, and `/new-module` has built the product module from it, with the platform
already wired in.

### 3.1 The spec file

Your product (the service at `app.<domain>`) is described by **one plain-text file**:

```
<project>\Product\functionality.txt
```

`Product` is the folder name unless `/use-framework` renamed it; the file is always in the
product's folder. `clone.bat` can put yours there when it asks, or you replace the framework's
placeholder (it starts with `REPLACE THIS FILE`) by hand.

| Step | What it takes from the file |
|---|---|
| `/use-framework` | the product **mode** (full or headless), the landing-page tagline (one line), and the drafts of the **compliance** question (HIPAA, CMIA, FERPA, COPPA, SOPIPA, each optional) and of **where the users are** |
| `/new-module` | everything: the options below, the description and the feature backlog. It asks for anything missing, writes the answers back into the file's header, and builds the product from it |

While the placeholder is in place, both treat the product as "not specified yet".

### 3.2 The format

Two parts: a short **header** of `key: value` lines that answers the options exactly, then your
**description** in any length and style. You may leave out any header line (`/new-module` asks
for it), but a line you write is taken as your answer.

```
name: pos
archetype: app
shell: sidebar
phi: no
billing: per-seat
documents: none
companion: none
languages: en, pt (staff); en, pt, es (storefront)

Description
-----------
What the product is for, who uses it, the tenant model, the roles, the screens and
workflows, the data it holds, and anything it must never do. Numbered lists work well.

Every product is **multi-tenant**. If yours serves a single organization ("no tenants"), say
so: it is built exactly like any other, with one tenant created at setup, so adding a second
tenant later needs no change ([knowledge/tenancy.md](../knowledge/tenancy.md)).

Roles
-----
role · rank · class · read-only? · relay? · users: add <roles> · edit <roles> · remove <roles> · sees / does · lands on
permission: key · label · what it allows · who grants it
user section: section · tab · fields

Dashboard
---------
widget · shows · for roles · switch

Record
------
noun: <singular> / <plural>
title: the fields that name one
subject: person | none
key date: <field> | none
assigned: yes | no
field · label · text | date | enum | number · filter? · column? · masked?

Tenant settings
---------------
section · tab · fields · tenant | system
switch: key · label · what it hides

Features to build next
----------------------
name · shortcode · purpose
```

### 3.3 The options

| Header key | Values | What it decides |
|---|---|---|
| `archetype` | `app` · `headless` | `app` is a full application with a UI (login with two-factor sign-in, tenants, pages). `headless` is a service with an HTTP API and no UI (`/api/*` and `/health` only) |
| `shell` | `desk` · `sidebar` | **apps only**: how the UI holds its pages (below). Must be chosen; never defaulted |
| `worker` | `none` · `bullmq` | **headless only**: `none` answers requests inline; `bullmq` adds a background worker with its own queue for long or CPU-heavy jobs |
| `phi` | `yes` · `no` | whether it holds protected health information. `yes` makes the HIPAA rules a build gate |
| `billing` | `none` · `flat` · `per-seat` · `metered` (any combination) | whether and how tenants are billed through Cerberus. Metered asks which meter (e.g. AI tokens) |
| `providers` | `none`, or any of `ai` · `voice_carrier` · `phone_number` · `sms_carrier` · `voice_agent` · `speech_to_text` · `mail_lob` | **billed modules only**: the paid services the module uses for its tenants (AI, Twilio calls, numbers and texts, an ElevenLabs voice agent and dictation, Lob post). Each one is reported to Cerberus and billed with your markup; `ai` comes with `ai:`. Asked only when the description mentions one (provider-costs) |
| `documents` | `none` · `pdf` · `docx` · `video` · `combine` · `mcp` · `docboard` (any combination) | **apps only**: which document tools the app gets: PDF viewing and form filling, Word documents, a video viewer ([Documents](#documents)) |
| `companion` | `none`, or the other module and its endpoints | a full app paired with a headless service it calls |
| `languages` | e.g. `en, pt` | the UI languages; list a public portal's separately if they differ |
| `tenant` | `<one> / <many>`, e.g. `site / sites` | what your people call a tenant (default `tenant / tenants`). Every screen, email and help page uses your word, and Cerberus's console does too for a registered module; the code, its routes and its data keep "tenant" ([Tenant ids and the system office](#tenant-ids-and-the-system-office)) |

#### desk or sidebar

| | `desk` | `sidebar` |
|---|---|---|
| Layout | One page that hosts every screen as a **tab**; many records open at once | A fixed **left menu**; one page at a time in the main pane |
| Switching records | Tabs keep their state while hidden; closing a tab saves first | A list row opens the record; Back returns; a second record needs a second browser tab |
| Links | Tabs live inside the desk page | Every page has its own address (deep links, bookmarks) |
| Build and debug | More moving parts (embedded pages talking to the holder) | Simpler |
| Best for | Case-centric work: a user juggling several records at once (claims, files, tickets) | Most business apps: menus of screens, one task at a time (back office, POS, admin) |

The server side (sign-in, tenants, Support reporting, storage, billing) is the same for both;
switching later means redoing the UI layer, not the server.

#### Users and roles

Each tenant has **users**, and each user has one **role**. Roles decide what the app does for
each person: the menu and pages they see, the actions they may take, where they land after
signing in, and whether everything is read-only for them. The server checks the same roles, so
hiding something on screen is never the only protection.

- **Write one `Roles` row per role**, highest first. **Owner** always exists and is the highest;
  the rest are yours. A higher role has every right of the roles below it.
- **Say who may add, edit and remove users** in each row (`users: add … · edit … · remove …`),
  naming the roles each covers: a list, `below` (every role under this one), `any`, or `none`.
  A role can never manage a role above its own, only an Owner manages Owners, nobody manages
  themselves, and the last Owner can't be demoted or removed.
- **Permissions** are extra rights for one person, beside their role (for example, letting a
  cashier void sales).
- **User sections** add your product's own fields to each user's record.

`/new-module` always asks about user administration. If you leave it to Claude, the default is:
Owner manages everyone; Manager adds, edits and removes Staff and Viewers; Staff and Viewers
manage no one. The full rule is knowledge/users-and-roles.md.

#### Documents

If the product works with documents, list the kinds in the `documents` header line. Each one
adds a ready-made tool from the framework's **document kit** (`kits\doc-kit\`), copied into the app.
Only the kinds you list are copied, so the app's image carries no tool it does not use:

- `pdf`: view PDFs and fill in PDF forms, with the record's values one click away, checks on
  each field, and a list of what is still missing.
- `docx`: edit Word documents in the browser, insert the record's values, and fill templates
  (`{{field}}` placeholders) from a record; a template can repeat a table row or a paragraph once
  per item of a list (`{{#lines}}` … `{{/lines}}`, as docxtemplater writes it).
- `video`: play videos, with captions.
- `combine`: make one PDF from several of a record's documents (PDFs and Word documents, in the
  order chosen), for printing, filing or sending as one packet. Filled forms print as filled; a
  review copy can be marked DRAFT. Word documents are turned into PDF by LibreOffice, which this
  option adds to the app's image (about 300 MB).

Template filling (`docx`), PDF form filling (`pdf`) and combining are done on the server by the
document kit's **server part** (`kits\doc-kit\server\`), copied into the app like the tools. Anything
it could not fill is listed for the user, never dropped.
- `mcp`: let AI agents read the documents. Every document of a record also gets a Markdown
  text, kept up to date as documents are saved, renamed or deleted. An AI client (your own app's
  assistant, or Claude connected with a short-lived token the app gives a user with the
  `ai_documents` permission) lists and reads them over MCP, one record at a time, with the same
  access checks and audit as a person opening the record. The text is made in a separate
  **converter** container that holds no secrets and has no outside network: PDFs keep their headings
  and tables and are read page by page (so an answer can cite a page), **scanned PDFs and images are
  read by OCR** in the product's languages, and Word, Excel and HTML are converted too. Turn it on
  with `PRODUCT_CONVERTER=on` in `secrets.env`. A text made from an older version is marked stale.
  PyMuPDF, the PDF engine, is AGPL-3.0 or commercial: have your counsel confirm the AGPL fits your
  product, or license it from Artifex. The code comes
  from the **MCP kit** (`kits\mcp-kit\`); the rule is
  knowledge/document-mcp.md.
- `docboard`: the documents of every record a user may open on one **Documents** page and as
  **panels on the dashboard**. Each document gets labels (title, date, coloured tags with an
  **inbox** tag for new documents, a type, a correspondent, your own custom fields); people filter
  by them, save **views** (on the dashboard, in the menu, shared), and change many documents at
  once (with **Mark reviewed** to clear the inbox). Lists and counts never show a document of a
  record the person may not open. `/new-module` asks whether cards show first-page thumbnails.
  The code comes from the **docboard kit** (`kits\docboard-kit\`); what users see is in
  [Document dashboard](kits/docboard.md), the rule is
  knowledge/document-dashboard.md.

Documents belong to a record (or are templates). They are saved back automatically. Every
save keeps the previous version. If two people edit the same document, the second is told
rather than overwriting the first. Archived documents are read-only.

The rules are knowledge/document-tools.md,
pdf-forms.md and
word-processing.md.

#### Record features

`record features: notes, activities, appointments, workflow, phone` — any of them, or `none`. Each adds a
tab to the record: a **notes** feed (typed, pinned, private notes, edit history), **activities**
(tasks with assignees and due dates, My tasks, the record's timeline), **appointments** (a calendar,
reminders through the bell, `.ics` files, record dates that become appointments) and a
**workflow** your product defines (steps, decisions, parallel paths, due dates, history). Documents
come with the `documents` line. **phone** pairs each user's own phone: "From phone" in Documents
takes a photo into the folder shown, and calls or texts can be placed from it ([A paired
phone](kits/phone-kit.md)). `/new-module` asks for the data each one needs (note types,
appointment types, the workflow's steps). Details: [Kits → Record features](kits/record-features.md).

#### AI

`ai: general`, `legal` or `medical` (or `none`). Your product gets a **language model in its own
containers** — on every target, never an outside AI service — and AI features on it with
switches, budgets and a record of every use. Every AI answer is labelled "AI-generated", every AI
chat says it is an AI, and an answer that could decide something significant about a person is
applied only after a person accepts it. The profile picks the default model for each host's
GPU; **legal and medical work needs a GPU host**, and a model must be pinned (and some licences
accepted) before it is used. Details: [Kits → LLM](kits/llm.md) and [Kits → AI features](kits/ai-features.md).

**Billing AI use.** When the product bills its tenants, every AI call is reported to Cerberus
with its model and token counts. Cerberus prices it from **Service markups → Model prices**
(dollars per 1M tokens per model, which you set to cover the GPU or host) and adds the markup of
the **AI — tokens** line. Until a model has a price its calls are held, not lost
([Cerberus → Price AI use](modules/cerberus.md#price-ai-use)).

#### Snippets

`snippets: yes` (or `no`, the default). People type a short trigger such as `;sig` in any text field
and it becomes the snippet's text. The tenant keeps a shared list in its settings and each user
may add their own; plain text, with today's date and a few other safe extras. It comes from the
**espanso kit** (`kits\espanso-kit\`), which is **GPL-3.0-or-later**: its source must stay available
to the people your app serves it to, which your counsel confirms before launch. Details:
[Kits → Snippets](kits/snippets.md).

#### Dashboard

Each role lands on its own page after signing in (the `lands on` column of `Roles`). For most
roles that is the **dashboard**: their own work first. It always has a **Needs attention** strip
(overdue, at risk, waiting on me; each panel hidden when empty) and **My records** with a count
per status. The `Dashboard` part of the spec adds widgets and says which roles see each one.

- Counts are always exact: the server counts everything in scope, not just the page on screen.
- If something fails to load, the dashboard says so and offers Retry; it never shows a zero it
  does not know.
- It refreshes itself when you come back to it; there is nothing to reload by hand.

The full rule is knowledge/dashboard.md.

#### Search

Every app has one **search page**, and every list of records in the app works the same way.
Each **record** gets a row in a shared index holding only the fields people search and list
by. What a record *is* is the key decision of your product, and the spec's `Record` section
says it: a legal product's record is a case, a grocery's is a shelf item. Give its noun (used on
every screen: "Add new shelf item", "My shelf items"), the fields that name one, whether each is
about a person (that adds name, address, phone and email), its key date, whether records are
assigned to people (that gives "mine" lists), and your own fields. Every record also has an
internal and an external id, a type and a status. Mark a sensitive number `masked` and only
its last four digits are kept in the index.

- **Searching** matches from the start of a field ("smi" finds Smith); several words must
  appear in that order, and a name search also tries first + last together ("jane smi" finds
  Jane Smith). Filters combine; dates and statuses filter exactly.
- **People see only what they may open:** the tenant's records, of the types switched on for
  them, and, if you say so, only those assigned to them. The server applies that before it
  counts or pages, so nothing is hidden by accident and nothing leaks.
- **Results** show "20 of 140" when there are more, and group records of the same person. A
  search that fails says so; it never pretends nothing matched.
- **Add new** creates the index row and the record in one step and opens it.

The full rule is knowledge/search-kindex.md.

#### Tenant settings

A **tenant** is a client of the product, normally an organization; a product has one or more.
Every full app has a **tenant settings editor**, where each tenant's settings are entered:

- **Base sections** come with every app: organization and contacts (needed to sign in, so always
  shown), local (time zone, business hours, language), user-defined fields, and access and
  privacy. The `Tenant settings` part of the spec adds your product's own sections, each on a tab
  you name. Mark a section `system` when only the platform owner may set it (limits, assigned
  numbers, rates).
- **Who edits:** the tenant's owner and user managers edit their own tenant; the platform owner
  (the system tenant) can edit any tenant, giving a reason and a two-factor code, and the change
  is recorded in that tenant's audit trail.
- **What each tenant sees is decided by the system tenant.** On a Configuration tab only it can
  see, the platform owner hides sections and switches whole functions off (`switch:` rows), for
  one tenant or for many at once. Hiding deletes nothing: turning it back on brings the earlier
  settings back. The server enforces all of it, not just the screen.

The full rule is knowledge/tenant-settings.md.

#### Tenant ids and the system office

Every tenant gets a **tenant id** when it is created, whether the product has one tenant or
many, and so does the system office. It looks like `1A2B3-CXY4Z`: ten letters and digits that
are hard to misread (there is no I, L, O or U). Nobody types or chooses it, and it never changes.
Quote it when you talk to support. Tenants that existed before tenant ids were added get one
automatically, and nothing else about them changes. The full rule is knowledge/tenancy.md.

**Your word for a tenant.** If your people say "site", "practice" or "clinic", put
`tenant: site / sites` in the spec's header. Every word a person reads then uses it: the menus,
the settings, the emails, the help, "Switch site", the "Site id" label. The code, the web
addresses and the data still say tenant, so nothing about how tenants work changes. The product
and each registered module write the same words in their `platform.json` (`tenantNoun`), and
Cerberus's console uses them for that product's tenants. The words below say tenant; read your own.

The **system office** is the product's own operator. Its owners are the **platform owners**: the
admin named by `ADMIN_USER` in `secrets.env` and each one listed in `ADMIN_OWNERS`, each shown as
"Owner (platform owner)" in its users list. Nobody can change or remove those entries; to hand an
ownership to someone else, change `ADMIN_USER` or the `ADMIN_OWNERS` list (the old entry stays a
system admin an owner may demote or remove). Besides the owners, the system office can have **system admins**, who help each
tenant set itself up and support it afterwards:

- After signing in, a system admin is asked **which tenant to work in**: the system office, or
  any tenant, found by name or tenant id.
- Entering a tenant takes a **reason** and a **two-factor code**, and lasts a limited time (two
  hours by default). Inside, the system admin can do what the tenant's owner can. A banner shows
  on every page, and **Switch tenant** or **Leave** is always one click away.
- Every change is recorded in the tenant's audit trail as "<name> (system)". The tenant's owners
  are notified each time, and can always see the **system access log**: who came in, when, why,
  and what they changed. The system tenant cannot hide that log.
- Only the platform owner adds system admins, creates or removes tenants, and changes many
  tenants at once.

The full rule is knowledge/system-access.md.

### 3.4 Rules that keep the spec working

- **Be self-contained.** Describe what you want in this file. A reference to another app ("like
  X", "follow X's guidelines") is not an answer: X is not part of your project, so `/new-module`
  stops and asks what you mean rather than guess.
- **Use the literal option words** (`app`, `headless`, `desk`, `sidebar`, …) in the header.
- **Say what data it holds.** Health, education and children's data change the compliance
  questions; "none of these" is a valid answer.
- **Name the platform pieces correctly** when you mention them: the router, the Installer
  (`install.bat`, `secrets.env`), Cerberus (billing and site management), Support, mail. You do
  not need to ask for them: every product gets them.

### 3.5 Example

```
name: pos
archetype: app
shell: sidebar
phi: no
billing: per-seat
documents: none
companion: none
languages: en, pt (staff); en, pt, es (storefront)

Description
-----------
A multi-tenant point-of-sale system for grocery chains, at app.<domain>.

1. Tenancy: each tenant is a grocery brand. A brand has any number of stores; a store
   has any number of cash registers.
2. Roles: owner and executive belong to a brand; manager and staff belong to a store.
3. Store operations: receiving, stock adjustments and transfers, sales at the register,
   refunds and voids, shift close-out.
4. Brand management: daily, weekly and monthly sales and stock levels per store.
5. Storefront: a public portal where shoppers check availability and buy, with delivery
   management (picking, drivers, delivery slots).
6. Grocery specifics: PLUs and barcodes, weighed items, promotions and loyalty.

Roles
-----
Owner · 5 · brand · no · no · users: add any · edit any · remove any · everything · Reports
Executive · 4 · brand · no · no · users: add below · edit below · remove below · reports, stores, settings · Reports
Manager · 3 · store · no · no · users: add Staff · edit Staff · remove Staff · its store: inventory, sales, shifts · Sales
Staff · 2 · store · no · yes · users: none · its register: sales, refunds up to a limit · Register
Auditor · 1 · brand · yes · no · users: none · reports, read only · Reports
permission: canVoid · Void sales · void a completed sale · Manager and above
user section: register · Store · assigned store, register, refund limit

Dashboard
---------
today's sales · sales and refunds today, per register · Owner, Executive, Manager · -
low stock · items below their reorder level · Manager · -
my shift · my register, takings so far, shift close-out · Staff · -

Record
------
noun: shelf item / shelf items
title: name, size
subject: none
key date: none
assigned: no
sku · SKU · text · filter · column
barcode · Barcode · text · filter · column
category · Category · enum · filter · column
store · Store · enum · filter · column
on hand · On hand · number · - · column

Tenant settings
---------------
receipts · Store · receipt header, footer, logo · tenant
tax · Store · tax rates by category, tax-inclusive pricing · tenant
limits · Store · stores allowed, registers per store · system
switch: storefront · Storefront · the public portal and its settings
switch: delivery · Delivery · picking, dispatch and the driver app

Features to build next
----------------------
stores · STR · stores and registers per brand
inventory · INV · receiving, adjustments, transfers, counts
sales · SAL · register sales, refunds, voids, shift close-out
reports · RPT · brand-level sales and stock dashboards
storefront · SHOP · public catalogue, availability, checkout
delivery · DLV · picking, dispatch, driver app
```

**This sample is a first draft, and it breaks several rules on purpose.** Its `Staff` role hides
three different jobs, nobody drives the deliveries, the relay has nothing assigned to relay
about, and the roles land on pages that are not in the backlog.
[FROM_DRAFT_TO_SPEC.md](examples/stores/FROM_DRAFT_TO_SPEC.md) puts it beside the final spec and
explains every change, with the rule behind it. Read it before you write your own.

**The whole process, worked through.** This spec was taken through every step on a test
project, NECSales, and the result is kept as an example for a first project. It shows what each
step asks, what it does, and how a spec that clashes with the rules gets resolved. It is in
[examples/stores/](examples/stores/):

| File | What it shows |
|---|---|
| [FROM_DRAFT_TO_SPEC.md](examples/stores/FROM_DRAFT_TO_SPEC.md) | The draft above beside the final spec: every difference, the rule that caused it, and eight lessons for any spec |
| [SESSION_RECORD.md](examples/stores/SESSION_RECORD.md) | The session from start to finish: the `/use-framework` intake and what it changed, the local install, planning the product with `/new-module`, the owner's decisions, and the findings it fed back to the framework |
| [functionality.txt](examples/stores/functionality.txt ':ignore') | The spec above as it ended up: seven roles told apart by class, a Driver, landing pages per role, a companion `payments` module, Portugal as the first market |
| [BUILD_PLAN.md](examples/stores/BUILD_PLAN.md) | The plan `/new-module` produced from it (plan only, no code): the decisions, the rules that apply and the deviations from them, the mapping onto PostgreSQL, the build phases and the definition of done |

They are kept as written on that day. Where the framework has changed since, a note at the top
of each file says so.

### 3.6 Build it with /new-module

Run it once the file says what you want (the `REPLACE THIS FILE` placeholder is gone) and the
project has its identity (`/use-framework` has run).

1. **Open the product's folder** (`Product`) in VS Code and start a Claude session there.
2. **Type `/new-module`.** No arguments are needed: in a project it finds the `Product` folder
   and reads its `functionality.txt` (elsewhere, the folder you are in). You may seed options on
   the command line (`/new-module app sidebar`), but a line you wrote in the file wins. The spec's
   `name:` is your product's display name: the product always lives in `Product`, runs as
   `product-app` at `app.<domain>`, and keeps those names.
3. **Answer what it asks.** Any header option the file leaves open is asked in short rounds,
   with follow-ups only when they apply (which meter for `metered`, which records for `phi`, the
   other module for a `companion`). A reference to an app that is not part of the project is
   flagged, not guessed. Your answers are written back into the file's header.
4. **Confirm the summary.** It shows the name, archetype, shell, billing, PHI, the roles (and who may add, edit and remove users), the tenant settings and the feature
   backlog, and **builds nothing until you confirm**. Change anything here; it is the cheapest
   moment.
5. **Let it build.** It creates the module with the platform spine already wired: sign-in with
   two-factor (TOTP) codes, the tenancy wall and the tenant settings editor (apps), the Support error channel
   (`reportHandled`), its storage bucket and its MongoDB database (both already provisioned for
   the product), the build identity on `/health`, and, if you
   declared billing, the Cerberus billing client and its entity. It also writes the module's
   `CLAUDE.md` and `_my_stuff/PROJECT_OVERVIEW.md`, and a desktop shortcut that opens the folder.
6. **It registers the product with the platform.** For the product this is mostly done already:
   `install.bat` ships its stack (the app, its database, the environment file, Watchtower), its
   keys and its `app.` address. `/new-module` updates the landing page's entry (title and
   description) and Support's row, and `/review-install` checks the result. A second module with
   its own address is registered in full, router included
   ([below](#where-a-new-module-needs-the-router): what that takes to deploy).
7. **Verify.** It finishes with `/audit-codebase` and `/audit-api` on the new module. Then bring
   it up locally with `/install alpha --local-build` (re-run it if you installed the platform
   before the product existed) and sign in at `https://app.nxframework.localhost`. To run it on a
   server: `/make-it-so` publishes the image as `:alpha`, `/promote product beta` (or `prod`) moves
   it on, and `/install <env>` or Watchtower picks it up.

<a id="where-a-new-module-needs-the-router"></a>**A module with its own address needs the router too.** The
router builds its site configs and landing page into its image, so a new subdomain (say
`reports.<domain>`) only works once a rebuilt router runs. On this machine,
`/install alpha --local-build` does it. On a server: `/make-it-so` in `router` and in the new
module, `/promote` them for beta or production, then `/install <env>`, which also re-issues the
certificate with the new name. The product needs none of this: `app.` ships ready.

**What you get is a clean base.** The scaffold ships the spine and none of your features: the
`Features to build next` list is the backlog you build from, one feature per conversation (or,
if large, a playbook; [4.8](user-guide-4-working-with-the-application.md#_48-large-work-playbooks-and-stages)). The spine stays the same; your
features sit on top of it. The day-to-day loop is [chapter 4](user-guide-4-working-with-the-application.md).

**The rules it follows are the knowledge base.** Every rule a module must meet (sign-in, tenancy,
tenant settings, the UI kit, accessibility, legal and privacy, storage, error reporting, billing,
registration, …) is one file in `knowledge\`, listed in knowledge/INDEX.md with when it applies.
`/new-module` applies every rule that fits, shows you the list before it builds, writes each rule's
lines into the module's `CLAUDE.md`, and checks each one at the end.

### 3.7 What the platform gives the product

Never build these yourself:

| Need | Use | Never |
|---|---|---|
| Errors and health | `reportHandled` / `nx.reportHandled` → Support, scrubbed at both ends | log personal data, or let a fault die at stdout |
| Money | push a billable event (charge, usage, subscription) to Cerberus; react to its signed money events | hold a Stripe key or move money in the product |
| Email | the `EMAIL_*` settings the installer writes: the `mail-smtp` bridge with the product's own login when `MAIL_SMTP_APPS` lists `product` (only if nothing it mails can carry health or legal case content: the bridge has no BAA), else your own provider | talk to an email provider from code, or hard-code mail settings |
| Files | the S3 port the scaffold wires | write user files to the container's disk |
| Data | `product-db`, the MongoDB the installer runs beside the product: `MONGO_URL` and `DB_NAME` in its env file (`MONGO_URL` signs in as `product-app`, which can read, write, create and drop databases but cannot manage users or the server; no database password is in the env file); the system-wide data in `DB_NAME`, each tenant in its own database named by its site id (tenancy). It is a one-node replica set, so writes that must land together can use a transaction (`session.withTransaction`) | run a database of your own, keep tenants apart only by a field, or build a connection string from `PRODUCT_DB_PASSWORD` (it no longer reaches the product: [upgrade notes](reference/UPGRADE_NOTES.md)) |
| Sign-in | the scaffold's login + TOTP | build a second auth path |
| Its addresses | `PRODUCT_HOSTS` in its env file: every host the product answers on, the main one (`PRODUCT_SUBDOMAIN`, `app.` by default) first, then each extra label in `PRODUCT_ALIASES`. A product with two faces on one container (a filing tool for some tenants, the whole application for others) picks its shell by the request's `Host` from that list and accepts each as its own origin. `PUBLIC_BASE_URL` stays the main host: links in emails use it | read the host from a header the browser can set (`X-Forwarded-Host`), or start a second container for the second face |
| Talking to another module | a **signed** request (`nx-hmac v2`, from `kits/service-kit/`): every call between modules carries a key id, a timestamp, a one-time nonce and a signature over the method, path and body; the other side checks it before reading anything | send a shared key or a bearer token, or put any secret in the browser |
| The client's address | `req.ip`, with Express `trust proxy` set from `kits/service-kit/trustProxy.js`: the installer writes `TRUST_PROXY_HOSTS=router-app`, so the address the router saw counts only when the request really came through the router (Its client address) | read `X-Forwarded-For` yourself, or set `trust proxy` to `true` (the client writes that header) |

**How module-to-module calls are protected.** Each pair of modules that talk (the product and
Support, the product and Cerberus, mail and Support, …) has its own secret, made and pinned by
the Installer and written only to those two modules. A captured request can't be replayed or
changed, and a module can't pretend to be another. Pages never hold a secret: an error report
from the browser goes to the app's own server, which signs it and passes it on. `/new-module`
sets all of this up for a new module; keys can be rotated with `ROTATE_SECRETS`. The full rule is
knowledge/service-auth.md.

### 3.8 More than one product

One project can run several products on the same platform: they share the router, Support,
Cerberus, mail and storage, and each gets its own subdomain, image, database, bucket and
billing entity. Cerberus is multi-product by design (each product is a revenue segment, not a
separate company).

1. **Create a new folder beside `Product`** at the root, named for the product (for example
   `Clinic`). The first product's folder may be renamed too; `workspace.json` → `product.folder`
   records the first product's folder.
2. **Write its `functionality.txt`** in that folder ([§3.1](#_31-the-spec-file)) and give it a
   **subdomain** of its own (the first product has `workspace.json` `product.subdomain`, `app`
   by default; to change it, edit that and `PRODUCT_SUBDOMAIN` in `secrets.env`, then `/install`).
   A second **face of the same product** is not a second product: list its label in
   `workspace.json` `product.aliases` and `PRODUCT_ALIASES` in `secrets.env` (e.g. `filing`), then
   `/install`. The router serves it exactly like the main host, from the same container, and it
   goes on the certificate and the storage CORS list; a server also needs its DNS record unless
   the `A *` wildcard covers it. The install stops on a label the platform or a module already
   uses.
3. **Run `/new-module` in that folder** ([§3.6](#_36-build-it-with-new-module)). It builds the module
   and registers it with the platform: its stack in `install.bat`, Watchtower, its Support routing
   row, its Cerberus entity (when billed) and its `secrets.env` keys. It also puts it on the
   router: a vhost for `<subdomain>.nxframework.com`, the subdomain on the certificate's name list,
   and a card in `router/html/products.json` so the landing page lists it. The landing page is
   just the platform name, its tagline, one card per product (with Sign in, or "API only" for a
   headless one) and the Request access box; with no products it says "Products are coming soon".
4. **Re-run `/install alpha --local-build`** and open `https://<subdomain>.nxframework.localhost`.

Each product is its own module: its own `CLAUDE.md`, session and `/make-it-so`. Products talk to
each other only through a handoff ([§4.11](user-guide-4-working-with-the-application.md#_411-working-across-modules)) or an API, never by
reaching into each other's folders.

**A product that already exists elsewhere** (built before, or outside the framework) comes in with
**`/import-module <source> <Folder>`** instead of `/new-module`. The source is a folder, an
`owner/repo` or a git URL, and it is only read, never changed.

1. **Plan.** It counts the source's history and drafts a **name map**: the old brand, domains,
   image owner, header and setting prefixes, each with this project's name. Other names it finds
   (a partner's domain, a feature's setting prefix) are listed but switched off until you switch
   them on. It also names any settings file (`.env`, `app.env`, …) ever committed in the source:
   its values come with the history, so rotate every secret it held. When the product has a UI,
   it also asks whether to **keep its CSS as is**: kept, the product keeps its own look and that
   becomes a declared deviation from the UI standard's look (popups, page help and accessibility
   still apply); converted, the conversion gets a step that restyles it to
   `kits/ui_default/UI_GUIDELINES.md`; or decide later, at the gate.
2. **Apply**, once you confirm the map. The whole history lands under `<Folder>/` (`git log` on
   any file shows its old commits), the names are replaced inside the folder, a `platform.json`
   is drafted with `status: converting` (alpha only), and `<Folder>` joins `workspace.json`
   `modules`. Nothing else changes, and nothing is committed until you say so.
3. **The conversion report**, `<Folder>/_my_stuff/CONVERSION_REPORT.md`: every knowledge rule,
   met or a gap with file and line, and every call to Support, Cerberus, the legal pages, the
   health route or the build identity that does not follow the platform's contract (the module's
   own browser relay, `POST /api/support/report`, is part of that contract, not an old path). Its last
   section splits the work into steps, one session each.
4. **The gate**, `/import-module gate <Folder>`: no gap and no old name left, the module's tests,
   `/audit-api` and its flow on alpha pass, no framework file changed. Then the module becomes
   `active` and installs on beta and production too. A rule the module is allowed to keep breaking
   is not a gap once it is declared and approved: a row in the `## Declared deviations` table of
   the module's `CLAUDE.md` (rule, what differs, why, and `<who>, <date>` in Approved;
   `knowledge/module-structure.md`). A row nobody approved fails the gate.

### 3.9 The standard product UI

Every full app follows one UI standard, kept at the root in `kits/ui_default/`:

- **`kits/ui_default/UI_GUIDELINES.md`** — layout for both shells, theme tokens (light and dark), controls and
  input formats, the two-level validation, toasts and save states, writing style, records and
  submissions, roles, privacy on screen and print.
- **`kits/ui_default/cc-notify.js`** — the one popup engine: toasts, confirm and prompt dialogs, with the small
  API `nx.alert(msg, type)` and `await nx.confirm(msg, { ok, type })`. The browser's `alert`, `confirm`
  and `prompt` are never used.
- **`kits/ui_default/cc-assist.js`** — the **assist button**: one floating bell, bottom right, on every
  page. It shows the user's **notifications** (unread count, open the linked record, send a
  message, urgent items to acknowledge) and **help for the page being shown**: a description of
  every field and button on it, with search, "Show me" and "Point at it". Each page writes its
  help in a `help.js`, and a test (`check-help`) fails while any field or button has no
  description (knowledge/assist-button.md).

`/new-module` copies the kit into each full app (`ui/shared/`; rule knowledge/ui-kit.md), writes the rule into the app's
`CLAUDE.md` and adds a drift test. To change the standard, edit `kits/ui_default/` and re-copy it into each app;
never edit an app's copy. Support and Cerberus keep their own consoles.

All the kits live in `kits/` at the root (kits/README.md). A module copies **only
the kit parts it uses**, names them in its `CLAUDE.md` under *Kits used*, and its image carries
nothing else from a kit: a headless service has no UI kit, an app without `docx` has no Word editor
or document fonts, and no kit tests, docs or build sources ever ship
(knowledge/kits-in-image.md).

### 3.10 Kits: optional building blocks

Much of what a product can do comes as **kits**: ready-made, tested code that `/new-module` copies
in when your spec asks for it, and only then — so a product's image carries nothing it does not
use. Each copy is checked against the framework's, so a fix to a kit reaches every product on its
next re-copy.

| Kit | Turn it on | What it gives |
|---|---|---|
| [UI](kits/ui-default.md) | every full app | the standard look, popups, the assist button, page help |
| [Documents](kits/documents.md) | `documents:` | PDF, Word and video tools; the record's folders and files |
| [Record features](kits/record-features.md) | `record features:` | notes, activities, appointments, workflow (and phone: [A paired phone](kits/phone-kit.md)) |
| [Documents for AI](kits/documents-for-ai.md) | `documents: … mcp` | every document as text (scans by OCR), for AI over MCP |
| [Document dashboard](kits/docboard.md) | `documents: … docboard` | the documents of every record you may open on one page and as dashboard panels: tags, types, custom fields, saved views as a table or as cards with thumbnails, bulk edit |
| [LLM](kits/llm.md) | `ai:` | a self-hosted model in the product's own containers |
| [AI features](kits/ai-features.md) | `ai:` | AI features with switches, budgets and an audit |
| [Snippets](kits/snippets.md) | `snippets: yes` | short triggers that expand to text as people type (GPL-3.0-or-later) |
| [Service calls](kits/service-calls.md) | always | signed calls between modules |
| [Billing reports](kits/billing-kit.md) | `billing:` with `providers:` or `ai:` | each AI call and each paid provider charge reported to Cerberus, kept until it is delivered |
| [Phone calls](kits/voice-kit.md) | `providers: voice_carrier` | a 📞 button beside phone numbers: your phone rings, then you are connected; billed per minute |
| [AI phone calls](kits/voice-kit.md#ai-phone-calls) | `providers: voice_carrier, voice_agent` | an AI assistant calls the person about a record, says it is an AI, and leaves a draft you review and apply |
| [Dictation](kits/voice-kit.md#dictation) | `providers: speech_to_text` | a 🎤 beside text boxes: speak and the words appear; billed per minute |
| [Text messages](kits/sms-kit.md) | `providers: sms_carrier` | texts from templates with the opt-out line, a consent registry, STOP/START/HELP; billed per segment |
| [Letters by post](kits/mail-kit.md) | `providers: mail_lob` | a record's document mailed as printed letters through Lob, one per recipient and never twice; billed per letter from your price sheet |
| [A paired phone](kits/phone-kit.md) | `record features: phone` | each user's own phone, paired by QR code: photos into a record's documents, calls and texts from the phone |

All of them: [Kits](kits/README.md).

#### The phone app

With `record features: phone`, people pair an **Android app** that carries your product's name.
It is in `kits/phone-kit/android/`, and each project builds, signs and publishes its own
(its README has every command):

1. **Check its settings** in `kits/phone-kit/android/gradle.properties`: `/use-framework` filled in
   the package id (`com.<slug>.phone`, a hyphen becomes `_`), the name and your addresses. The
   package id can never change after the first release.
2. **Build** with JDK 17 and the Android SDK (Android Studio has both). `./gradlew :core:test`
   runs the app's tests.
3. **Sign** with your project's **own** key: make it once with `keytool`, put its passwords in
   `keystore.properties` (never committed), and keep a copy of both somewhere safe outside the
   machine. Every update must be signed with the same key, or every phone has to reinstall and
   pair again. `./gradlew :app:assembleRelease` writes `dist/phone.apk`.
4. **Publish** it at `https://apps.<domain>/phone`: turn on app downloads once
   ([4.10](user-guide-4-working-with-the-application.md#_410-environments-deploys-and-secrets), `APPS_DOWNLOADS`), then copy the APK into the
   `apps-downloads` volume. Raise `versionCode` for every new APK; phones then offer the update.

#### Imaging (optional module)

A product that keeps clinical images (X-ray, CT, MR, ultrasound: DICOM files) can use the
framework's **imaging** module (`imaging/`): a service with no screens of its own that stores the
images, finds them again by patient, date or type, and hands them back. Only your product's
server talks to it, each call signed with the product's own key and limited to one tenant. The
images themselves go to your S3 storage, and the search index to the module's own database.
Your product shows them; a preview in the browser is labelled "not for diagnosis", with the
original file as a download (rule: `knowledge/imaging.md`; the API: `imaging/README.md`).

It is **off** until you turn it on:

1. Choose **imaging: yes** in `/new-module` for the product (or set `IMAGING=on` in
   `secrets.env` yourself; `<ENV>__IMAGING=on` for one environment). It copies the client into
   the product and adds `imaging` to `workspace.json`.
2. Publish the imaging image once (`/make-it-so` in `imaging/`), then `/install <env>`. The
   install creates the service (`imaging-app`), its database (`imaging-db`, backed up nightly
   with the others, [5.4](user-guide-5-operations.md#_54-backups)), its bucket (`imaging`, or `IMAGING_BUCKET`), its own
   storage key, and the signing keys between the product, imaging and Support. Support then
   watches it and files its errors under **Imaging**.
3. On an external S3 store (beta, production), create the bucket and a key limited to it first,
   and set `IMAGING_S3_ACCESS_KEY` / `IMAGING_S3_SECRET`. Choose encryption at rest:
   `IMAGING_S3_SSE=AES256` (or `aws:kms` with `IMAGING_S3_SSE_KMS_KEY_ID`), or, only when the
   provider encrypts the bucket itself, `IMAGING_ALLOW_UNENCRYPTED=1`; with neither, the install
   stops. The local store needs nothing (the install writes the opt-out: keep that disk encrypted).
4. Deleting: the product deletes a study, or erases a whole tenant that leaves, through the
   service (`knowledge/imaging.md`); the study is unfindable at once and never comes back from a
   restore.

The images themselves are in the bucket, which the nightly backup does not copy: protect it with
the store's own versioning or replication (a local SeaweedFS: back up its volume). If the
database is lost, the index can be rebuilt from the bucket (`imaging/README.md`). Turning it
`off` again stops nothing that is running; the install only warns.

Its limits keep one tenant, or one misbehaving caller, from blocking the others: each tenant gets
a fair share of the upload and retrieve slots, a store has five minutes for a whole batch, an
image whose descriptive fields are oversized is refused (the product shows it as refused), and a
search that matches too much is refused until it is narrowed. One tenant's malformed uploads slow
only that tenant's uploads, never the others'. A delete and an upload into the same study wait for
each other, and the client waits out a busy service before repeating a delete. The settings and
their defaults are in `imaging/README.md` (Limits, Configuration); the defaults suit a normal
product.

### 3.11 Changing your mind later

Editing the description or the backlog is always fine. Adding billing later is a supported step.
Declaring PHI later turns the HIPAA rules on as a build gate from then on. Switching `desk` ↔
`sidebar` means rebuilding the UI layer (the server stays), and switching `app` ↔ `headless` is
effectively a new module, so settle those two before you confirm.

---

← [2. Setting up your project](user-guide-2-setting-up-your-project.md) · [NXframework User Guide](USER_GUIDE.md) · [4. Working with the application](user-guide-4-working-with-the-application.md) →
