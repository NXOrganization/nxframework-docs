# The product description — the technical details

For builders. The user guide's [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)
says what to describe; this page gives the exact form of the description file and every option.
Claude writes and maintains the file for you; you don't need to type any of this.

## Where the file is and who reads it

```
<project>\Product\functionality.txt
```

`Product` is the folder name unless `/use-framework` renamed it; the file is always in the
product's folder (`workspace.json` → `product.folder`). `clone.bat` can put yours there when it
asks, or you replace the framework's placeholder (it starts with `REPLACE THIS FILE`) by hand.

| Step | What it takes from the file |
|---|---|
| `/use-framework` | the product **mode** (full or headless), the landing-page tagline (one line), and the drafts of the **compliance** question (HIPAA, CMIA, FERPA, COPPA, SOPIPA, each optional) and of **where the users are** |
| `/new-module` | everything: the options below, the description and the feature backlog. It asks for anything missing, writes the answers back into the file's header, and builds the product from it |

While the placeholder is in place, both treat the product as "not specified yet".

## The format

Two parts: a short **header** of `key: value` lines that answers the options exactly, then the
**description** in any length and style. Any header line may be left out (`/new-module` asks for
it), but a line that is written is taken as the answer. Use the literal option words (`app`,
`headless`, `desk`, `sidebar`, …).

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
tenant later needs no change (the tenancy rule).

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

## The header options

| Header key | Values | What it decides |
|---|---|---|
| `name` | a name | in the product slot, the product's **display name** only: the product always lives in `Product`, runs as `product-app` at `app.<domain>`, and keeps those names |
| `archetype` | `app` · `headless` | `app` is a full application with a UI (login with two-factor sign-in, tenants, pages). `headless` is a service with an HTTP API and no UI (`/api/*` and `/health` only) |
| `shell` | `desk` · `sidebar` | **apps only**: how the UI holds its pages. Must be chosen; never defaulted |
| `worker` | `none` · `bullmq` | **headless only**: `none` answers requests inline; `bullmq` adds a background worker with its own queue for long or CPU-heavy jobs |
| `phi` | `yes` · `no` | whether it holds protected health information. `yes` makes the HIPAA rules a build gate |
| `billing` | `none` · `flat` · `per-seat` · `metered` (any combination) | whether and how tenants are billed through Cerberus. Metered asks which meter (e.g. AI tokens) |
| `providers` | `none`, or any of `ai` · `voice_carrier` · `phone_number` · `sms_carrier` · `voice_agent` · `speech_to_text` · `mail_lob` | **billed modules only**: the paid services the module uses for its tenants (AI, Twilio calls, numbers and texts, an ElevenLabs voice agent and dictation, Lob post). Each one is reported to Cerberus and billed with your markup; `ai` comes with `ai:`. Asked only when the description mentions one (the provider-costs rule) |
| `documents` | `none` · `pdf` · `docx` · `video` · `combine` · `mcp` · `docboard` (any combination) | **apps only**: which document tools the app gets: PDF viewing and form filling, Word documents, a video viewer, a combined PDF, AI access, the document dashboard ([below](#documents)) |
| `companion` | `none`, or the other module and its endpoints | a full app paired with a headless service it calls |
| `languages` | e.g. `en, pt` | the UI languages; list a public portal's separately if they differ |
| `tenant` | `<one> / <many>`, e.g. `site / sites` | what your people call a tenant (default `tenant / tenants`). Every screen, email and help page uses your word, and Cerberus's console does too for a registered module; the code, its routes and its data keep "tenant" ([below](#the-tenant-word)) |
| `record features` | `none`, or any of `notes` · `activities` · `appointments` · `workflow` · `phone` | **apps only**: tabs on the record ([below](#record-features)) |
| `ai` | `none` · `general` · `legal` · `medical` | **apps only**: a self-hosted model and AI features ([below](#ai)) |
| `snippets` | `no` (default) · `yes` | **apps only**: text expansion ([below](#snippets)) |
| `imaging` | `no` (default) · `yes` | **apps only**: DICOM images through the optional imaging module ([the product page](builders/product.md#the-imaging-module)). Not in the user guide's old options table; checked against the `/new-module` command, which offers it only when the project has the `imaging/` folder |

The two shells side by side are in the user guide,
[chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#desk-or-sidebar). The server side (sign-in, tenants, Support
reporting, storage, billing) is the same for both; switching later means redoing the UI layer, not
the server.

## The sections

### Roles

- **One `Roles` row per role**, highest first. **Owner** always exists and is the highest; the
  rest are yours. A higher role has every right of the roles below it.
- **`users: add … · edit … · remove …`** in each row names the roles each covers: a list,
  `below` (every role under this one), `any`, or `none`. A role can never manage a role above its
  own, only an Owner manages Owners, nobody manages themselves, and the last Owner can't be demoted
  or removed.
- **`permission:`** rows are extra rights for one person, beside their role (for example, letting
  a cashier void sales).
- **`user section:`** rows add the product's own fields to each user's record.
- `/new-module` always asks about user administration. Left to Claude, the default is: Owner
  manages everyone; Manager adds, edits and removes Staff and Viewers; Staff and Viewers manage no
  one.
- The `lands on` column is the page each role opens on after signing in.
- The full rule is the users-and-roles rule in the framework's knowledge base.

### Dashboard

`widget · shows · for roles · switch` rows add widgets beyond the base ones (**Needs attention**
and **My records**) and say which roles see each. The full rule is the dashboard rule.

### Record

What one entry of the shared search index is: `noun` (used on every screen), `title` (the fields
that name one), `subject` (`person` adds name, address, phone and email), `key date`, `assigned`
(`yes` gives "mine" lists), then one row per field of the product's own. Every record also has an
internal and an external id, a type and a status. A field marked `masked` keeps only its last
four digits in the index. The full rule is the search-index rule (`search-kindex`).

### Tenant settings

`section · tab · fields · tenant | system` rows add the product's own sections to the base ones;
`system` means only the platform owner may set it (limits, assigned numbers, rates). `switch:` rows
are functions the system tenant can switch off for one tenant or many. The full rule is the
tenant-settings rule.

### Features to build next

`name · shortcode · purpose` rows: the backlog the product is built from, one feature per
conversation.

## Documents

Each kind copies a tool from the framework's **document kit** (`kits\doc-kit\`) into the app; only
the kinds listed are copied.

- `pdf`: PDF viewing and form filling.
- `docx`: Word editing; templates use `{{field}}` placeholders, and a table row or paragraph
  repeats once per item of a list with `{{#lines}}` … `{{/lines}}`, as docxtemplater writes it.
- `video`: a video viewer with captions.
- `combine`: one PDF from several documents; Word documents are converted by LibreOffice, added to
  the app's image (about 300 MB), or, with `converter: shared`, by the framework's shared `convert`
  module when two or more modules convert ([the conversion module](builders/product.md#the-conversion-module)).
- Template filling (`docx`), PDF form filling (`pdf`) and combining run on the server, in the
  document kit's **server part** (`kits\doc-kit\server\`), copied into the app like the tools.
- `mcp`: a Markdown text of every document, read by AI clients over MCP with the record's own
  access checks and audit. The client is the app's own assistant, or Claude connected with a
  short-lived token the app gives a user with the `ai_documents` permission. The text is made in
  the **converter** container (no secrets, no outside network), turned on with
  `PRODUCT_CONVERTER=on` in `Installer/secrets.env`. The code comes from the **MCP kit**
  (`kits\mcp-kit\`); the rule is the document-MCP rule. See [Documents for AI](kits/documents-for-ai.md).
- `docboard`: the document dashboard, from the **docboard kit** (`kits\docboard-kit\`);
  `/new-module` asks whether cards show first-page thumbnails. What users see is on
  [Document dashboard](kits/docboard.md); the rule is the document-dashboard rule.

The rules are the document-tools, pdf-forms and word-processing rules.

## Record features

`record features: notes, activities, appointments, workflow, phone`, any of them, or `none`. Each
adds a tab to the record. `/new-module` asks for the data each one needs (note types, appointment
types, the workflow's steps). `phone` needs documents too. Details:
[Record features](kits/record-features.md) and [A paired phone](kits/phone-kit.md).

## AI

`ai: general`, `legal` or `medical` (or `none`). The profile picks the default model for each
host's GPU; legal and medical work needs a GPU host, and a model must be pinned (and some licences
accepted) before it is used. Billing of AI use: see
[Cerberus: Price AI use](modules/cerberus.md#price-ai-use). Details: [LLM](kits/llm.md) and
[AI features](kits/ai-features.md).

## Snippets

`snippets: yes` (or `no`, the default). It comes from the **espanso kit** (`kits\espanso-kit\`),
which is GPL-3.0-or-later. Details: [Snippets](kits/snippets.md).

## The tenant word

`tenant: site / sites`. The product and each registered module write the same words in their
`platform.json` (`tenantNoun`), and Cerberus's console uses them for that product's tenants. Tenant
ids, the system office and system access are in the user guide,
[chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#tenant-ids-and-the-system-office); the rules are the tenancy and
system-access rules.

## Options on the command line

`/new-module` needs no arguments: in a project it finds the `Product` folder and reads its
`functionality.txt` (elsewhere, the folder you are in). Options may be seeded on the command line
(`/new-module app sidebar`), but a line written in the file wins.

## The example

The draft the user guide's example starts from. It breaks several rules on purpose:
[From the first draft to a working spec](examples/stores/FROM_DRAFT_TO_SPEC.md) explains each
change, and the final version is [functionality.txt](examples/stores/functionality.txt ':ignore').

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

## The rules behind it

Every rule a module must meet is one file in the framework's knowledge base (`knowledge\`), listed
in its index with when it applies. The ones this page names: users-and-roles, dashboard,
search-kindex, tenant-settings, tenancy, system-access, provider-costs, document-tools, pdf-forms,
word-processing, document-mcp, document-dashboard. `/new-module` applies every rule that fits;
see [Builders: the product](builders/product.md#what-new-module-builds).
