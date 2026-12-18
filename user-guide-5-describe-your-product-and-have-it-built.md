## 5. Describe your product and have it built

### When to use it

When you know what your product should do and want Claude to build it. You describe it in plain
words; Claude turns that into the product's description file, asks about anything that's
missing, and then builds the product with the platform already connected to it.

Do this once your project is set up (chapter 3). You can write the description earlier, even
before you have a copy of the framework, and add it later.

At the end, your product's description file says what you are building, and your product exists:
a working base with sign-in, tenants, error reports, storage and billing in place, ready for you
to add your own features one at a time.

### Your product's description file

Your product, the service people reach at `app.<your domain>`, is described by **one plain-text
file** in your project:

```
Product\functionality.txt
```

`Product` is the folder's name unless it was renamed when the project was set up; the file is
always in the product's folder. You can give it to `clone.bat` when it asks (chapter 2), or have
Claude write it. Until then the file holds the framework's placeholder, which starts with
`REPLACE THIS FILE`, and the product counts as "not specified yet".

The file has two parts:

- **A short list of choices at the top**, one per line, such as whether it has screens or not.
  Claude writes these with you. A choice that's written down is taken as your answer; one that's
  missing, Claude asks you about.
- **Your description**, in your own words, any length and any style.

Two steps read the file:

| Step | What it takes from the file |
|---|---|
| **Setting up the project** (`/use-framework`, chapter 3) | whether the product is a full app or a service with no screens; the one-line tagline for the landing page; and first drafts of your answers about the data laws that apply (HIPAA, CMIA, FERPA, COPPA, SOPIPA, each optional) and about where your users are |
| **Building the product** (`/new-module`, below) | everything: the choices, the description and the list of features to build. It asks for anything missing, writes your answers back into the top of the file, and builds the product from it |

### Write the description

**What to tell Claude.** Describe the product the way you'd describe it to a new colleague:

> Help me write the description of my product. It's a point-of-sale system for grocery chains:
> each chain has stores, each store has cash registers, and shoppers can order online for
> delivery.

A good description covers:
- what the product is for and who uses it;
- how your clients are organized (each client is a **tenant**: see below);
- the roles people have, and what each one sees and does;
- the screens and the everyday tasks;
- the data it holds, and anything it must never do.

Numbered lists work well.

**Every product is multi-tenant.** A *tenant* is one client of your product, normally an
organization. If your product serves only one organization, say so: it is built exactly like any
other, with one tenant created at setup, so adding a second tenant later needs no change.

**What you will see.** Claude asks about anything the description leaves open, in short rounds,
then writes the file: the choices at the top, your description, and these parts, each in plain
rows Claude writes for you:

- **Roles**: who uses the product and what each role may do;
- **Dashboard**: what each role sees first after signing in;
- **Record**: what one "thing" in your product is (below);
- **Tenant settings**: the settings each client fills in;
- **Features to build next**: your list of features, each with a short name and a purpose.

**How to check it worked.** Open `Product\functionality.txt` and read it. The placeholder line
`REPLACE THIS FILE` is gone, and the description says what you meant. If it doesn't, tell Claude
what to change.

### What you can choose

These are the choices at the top of the file. You don't have to know them in advance: Claude asks
about each one that isn't settled, and explains the trade-off.

- **A full app or a service with no screens.** A full app has sign-in with a two-factor code,
  tenants and pages. A service with no screens (*headless*) only answers other programs: it has
  an API (the way programs talk to it) and a health check, nothing else.
- **How the screens are held** (full apps only): as tabs on one page (*desk*) or with a menu on
  the left (*sidebar*). You must choose; Claude never picks one for you (below).
- **A background worker** (services with no screens only): whether long or heavy jobs run in a
  separate background worker with its own queue, or every request is answered straight away.
- **Health information**: whether the product holds protected health information. If it does,
  the HIPAA rules become a check the build must pass.
- **Billing**: whether and how your tenants are billed, through Cerberus: none, a flat
  subscription, per seat, by usage, or any combination. For usage, Claude asks what is measured
  (for example AI use).
- **Paid services** (billed products only): the outside services the product uses for its
  tenants: AI, phone calls, phone numbers and text messages (Twilio), an AI voice agent and
  dictation (ElevenLabs), and letters by post (Lob). Each use is reported to Cerberus and billed
  to the tenant with your markup. Claude asks only when your description mentions one.
- **Documents** (full apps only): which document tools the app gets: PDFs, Word documents, video,
  one PDF made from several documents, documents readable by AI, and a page of every document
  (below).
- **A companion service**: a full app paired with a separate service with no screens that it
  calls.
- **Languages**: the languages of the screens. If a public part (such as a storefront) uses
  different ones, list those separately.
- **Your word for a tenant**: what your people call a tenant, for example "site / sites" (below).
- **Record features** (full apps only): notes, tasks, appointments, a workflow, and a paired phone
  (below).
- **AI** (full apps only): a language model of the product's own, for general, legal or medical
  work (below).
- **Snippets** (full apps only): short triggers that expand to text as people type (below).
- **Medical images** (full apps only): whether the product keeps X-rays and other clinical images,
  through the optional imaging module (chapter 7).

The exact form of each line is on [Builders: the product description](builders/spec.md).

#### desk or sidebar

| | **desk** | **sidebar** |
|---|---|---|
| Layout | One page that holds every screen as a **tab**; many records open at once | A fixed **menu on the left**; one page at a time in the main area |
| Switching records | Tabs keep their state while hidden; closing a tab saves first | A row in a list opens the record; Back returns; a second record needs a second browser tab |
| Links | Tabs live inside the desk page | Every page has its own address, so you can bookmark it or send a link |
| Building and fixing | More moving parts (pages inside the desk talk to it) | Simpler |
| Best for | Work centred on cases: one person juggling several records at once (claims, files, tickets) | Most business apps: menus of screens, one task at a time (back office, point of sale, admin) |

Sign-in, tenants, error reports, storage and billing work the same either way. Switching later
means redoing the screens, not the rest.

#### Documents

If the product works with documents, say which kinds. Each kind adds a ready-made tool from the
framework's document kit, and only the kinds you choose are copied in, so the product carries no
tool it doesn't use:

- **PDF**: view PDFs and fill in PDF forms, with the record's values one click away, a check on
  each field, and a list of what is still missing.
- **Word**: edit Word documents in the browser, insert the record's values, and fill templates
  from a record. A template can repeat a table row or a paragraph once for each item in a list.
- **Video**: play videos, with captions.
- **Combine**: make one PDF from several of a record's documents (PDFs and Word documents, in the
  order chosen), for printing, filing or sending as one packet. Filled forms print as filled, and
  a copy for review can be marked DRAFT. Word documents are turned into PDF by LibreOffice, which
  this choice adds to the product (about 300 MB). When another part of your project already does
  this, Claude offers to share one converter instead (the conversion module, chapter 7).
- **Documents for AI**: every document of a record also gets a text version, kept up to date as
  documents are saved, renamed or deleted. An AI assistant (your app's own, or Claude, connected
  with a short-lived pass the app gives to a user who has the *AI documents* permission) lists
  and reads them, one record at a time, with the same access checks and the same record of who
  read what as a person opening the record. The text is made by a separate part of the platform,
  the **converter**, which holds no secrets and can't reach the internet. PDFs keep their
  headings and tables and are read page by page, so an answer can name the page. **Scanned PDFs
  and images are read by OCR** (text recognition) in the product's languages, and Word, Excel and
  web pages are converted too. A text made from an older version of a document is marked out of
  date. The converter is switched on in the project's settings file. Its PDF engine, PyMuPDF, is
  under the AGPL-3.0 licence or a paid one: have your lawyer confirm the AGPL fits your product,
  or buy the licence from Artifex. See [Documents for AI](kits/documents-for-ai.md).
- **Document dashboard**: the documents of every record a person may open, on one **Documents**
  page and as **panels on the dashboard**. Each document gets labels: a title, a date, coloured
  tags (with an **inbox** tag for new documents), a type, a correspondent and your own fields.
  People filter by them, save **views** (on the dashboard, in the menu, or shared), and change
  many documents at once (**Mark reviewed** clears the inbox). Lists and counts never show a
  document from a record the person may not open. Claude asks whether the cards show a small
  picture of each document's first page. See [Document dashboard](kits/docboard.md).

Filling templates, filling PDF forms and combining are done on the server. Anything that couldn't
be filled is listed for the user, never silently dropped.

Documents belong to a record (or are templates). They are saved automatically, and every save
keeps the previous version. If two people edit the same document, the second is told rather than
overwriting the first. Archived documents can be read but not changed.

#### Record features

Each one adds a tab to a record:

- **Notes**: a feed of notes, with types, pinned and private notes, and a history of edits.
- **Activities**: tasks with the people assigned and due dates, a *My tasks* list, and the
  record's timeline.
- **Appointments**: a calendar, reminders through the bell, calendar files people can add to
  their own calendar, and dates on a record that become appointments.
- **Workflow**: a process your product defines, with steps, decisions, paths that run side by
  side, due dates and a history.
- **Phone**: each user pairs their own phone. *From phone* in a record's documents takes a photo
  into the folder that's open, and calls or texts can be placed from the phone
  ([A paired phone](kits/phone-kit.md)).

Documents come with the *Documents* choice above. Claude asks for what each feature needs: the
kinds of note, the kinds of appointment, the workflow's steps. Details:
[Record features](kits/record-features.md).

#### AI

Choose **general**, **legal** or **medical** (or none). Your product gets a **language model that
runs in its own containers** (a container is one running part of the platform, sealed off from the
others), on every kind of computer it runs on. While your product uses this self-hosted model,
nothing is sent to an outside AI service. On top of it come AI features, each with a switch, a
budget and a record of every use.

- Every AI answer is labelled "AI-generated", and every AI chat says it is an AI.
- An answer that could decide something significant about a person is applied only after a
  person accepts it.
- The choice of general, legal or medical picks the default model for each server's graphics
  card (GPU). **Legal and medical work needs a server with a GPU.**
- A model must be pinned (and some licences accepted) before it is used.

Details: [LLM](kits/llm.md) and [AI features](kits/ai-features.md).

**Billing AI use.** When the product bills its tenants, every AI use is reported to Cerberus with
its model and the amount of text it handled (counted in *tokens*). Cerberus prices it from
**Service markups → Model prices**, where you set dollars per million tokens for each model to
cover the GPU or the server, and adds the markup of the **AI — tokens** line. Until a model has a
price, its uses are held, not lost ([Cerberus: Price AI use](modules/cerberus.md#price-ai-use)).

#### Snippets

People type a short trigger such as `;sig` in any text box, and it becomes the snippet's text.
Each tenant keeps a shared list in its settings, and each user may add their own. Snippets are
plain text, with today's date and a few other safe extras. It is off unless you choose it.

The snippets kit is under the **GPL-3.0-or-later** licence: its source code must stay available to
the people your app serves it to. Have your lawyer confirm that before launch. Details:
[Snippets](kits/snippets.md).

### What every app has

These come with every full app. Your description says how they fit your product.

#### Users and roles

Each tenant has **users**, and each user has one **role**. Roles decide what the app does for each
person: the menu and pages they see, what they may do, where they land after signing in, and
whether everything is read-only for them. The server checks the same roles, so hiding something
on screen is never the only protection.

- **List your roles, highest first.** **Owner** always exists and is the highest; the rest are
  yours. A higher role has every right of the roles below it.
- **Say who may add, edit and remove users** for each role: a list of roles, every role below
  this one, any role, or none. A role can never manage a role above its own, only an Owner manages
  Owners, nobody manages themselves, and the last Owner can't be demoted or removed.
- **Permissions** are extra rights for one person, beside their role (for example, letting a
  cashier void sales).
- **User sections** add your product's own fields to each user's record.

Claude always asks about who manages users. If you leave it to Claude, the default is: the Owner
manages everyone; a Manager adds, edits and removes Staff and Viewers; Staff and Viewers manage no
one.

#### Dashboard

Each role lands on its own page after signing in. For most roles that is the **dashboard**: their
own work first. It always has a **Needs attention** strip (overdue, at risk, waiting on me; each
panel hidden when empty) and **My records**, with a count for each status. Your description adds
more panels and says which roles see each one.

- Counts are always exact: the server counts everything in scope, not just the page on screen.
- If something fails to load, the dashboard says so and offers **Retry**. It never shows a zero it
  doesn't know.
- It refreshes itself when you come back to it; there is nothing to reload by hand.

#### Records and search

What one **record** *is* is the key decision of your product. A legal product's record is a case;
a grocery's is a shelf item. Your description says:

- its name, one and many (used on every screen: "Add new shelf item", "My shelf items");
- the fields that name one;
- whether each record is about a person (that adds name, address, phone and email);
- its key date;
- whether records are assigned to people (that gives "mine" lists);
- your own fields.

Every record also has an internal and an external id, a type and a status. Every app has one
**search page**, and every list of records works the same way: each record has a row in a shared
search index that holds only the fields people search and list by. Mark a sensitive number as
masked, and only its last four digits are kept in that index.

- **Searching** matches from the start of a field ("smi" finds Smith). Several words must appear
  in that order, and a name search also tries first and last name together ("jane smi" finds Jane
  Smith). Filters combine; dates and statuses filter exactly.
- **People see only what they may open:** their tenant's records, of the types switched on for
  them, and, if you say so, only those assigned to them. The server applies that before it counts
  or pages, so nothing is hidden by accident and nothing leaks.
- **Results** show "20 of 140" when there are more, and group records about the same person. A
  search that fails says so; it never pretends nothing matched.
- **Add new** creates the record and its search row in one step, and opens it.

#### Tenant settings

Every full app has a **tenant settings** page, where each tenant's settings are entered.

- **Base sections** come with every app: the organization and its contacts (needed to sign in, so
  always shown), local settings (time zone, business hours, language), fields the tenant defines
  itself, and access and privacy. Your description adds your product's own sections, each on a
  tab you name. Mark a section as *system* when only the platform owner may set it (limits,
  assigned numbers, rates).
- **Who edits:** the tenant's owner and the people who manage its users edit their own tenant. The
  platform owner can edit any tenant, giving a reason and a two-factor code, and the change is
  recorded in that tenant's audit trail (its record of changes).
- **What each tenant sees is decided by the platform owner.** On a *Configuration* tab only the
  platform owner sees, they hide sections and switch whole functions off, for one tenant or many
  at once. Hiding deletes nothing: switching it back on brings the earlier settings back. The
  server enforces all of it, not just the screen.

#### Tenant ids and the system office

Every tenant gets a **tenant id** when it is created, whether the product has one tenant or many,
and so does the system office. It looks like `1A2B3-CXY4Z`: ten letters and digits that are hard
to misread (there is no I, L, O or U). Nobody types or chooses it, and it never changes. Quote it
when you talk to support. Tenants that existed before tenant ids were added get one
automatically, and nothing else about them changes.

**Your word for a tenant.** If your people say "site", "practice" or "clinic", tell Claude, and the
top of the description gets a line like `tenant: site / sites`. Every word a person reads then uses
it: the menus, the settings, the emails, the help, "Switch site", the "Site id" label. Cerberus's
console uses the same words for that product's tenants. Behind the scenes the code, the web
addresses and the data still say tenant, so nothing about how tenants work changes. This guide
says tenant; read your own word.

The **system office** is the product's own operator. Its owners are the **platform owners**: the
admin named by `ADMIN_USER` in the project's settings file and each one listed in `ADMIN_OWNERS`,
each shown as "Owner (platform owner)" in its list of users. Nobody can change or remove those
entries. To hand an ownership to someone else, change `ADMIN_USER` or the
`ADMIN_OWNERS` list; the old entry stays a system admin, whom an owner may demote or remove.

Besides the owners, the system office can have **system admins**, who help each tenant set itself
up and support it afterwards:

- After signing in, a system admin is asked **which tenant to work in**: the system office, or any
  tenant, found by name or tenant id.
- Entering a tenant takes a **reason** and a **two-factor code**, and lasts a limited time (two
  hours by default). Inside, the system admin can do what the tenant's owner can. A banner shows
  on every page, and **Switch tenant** or **Leave** is always one click away.
- Every change is recorded in the tenant's audit trail as "<name> (system)". The tenant's owners
  are told each time, and can always see the **system access log**: who came in, when, why, and
  what they changed. The system office can't hide that log.
- Only the platform owner adds system admins, creates or removes tenants, and changes many tenants
  at once.

### Rules that keep the description working

- **Make it complete on its own.** Describe what you want in the file itself. "Like X" or "follow
  X's guidelines" is not an answer: X isn't part of your project, so Claude stops and asks what
  you mean rather than guess.
- **Use the exact words for the choices** at the top (`app`, `headless`, `desk`, `sidebar`, …).
  Claude writes these for you.
- **Say what data it holds.** Health, education and children's data change the questions about
  data laws; "none of these" is a valid answer.
- **Name the platform's parts correctly** when you mention them: the router (the front door), the
  Installer (`install.bat` and the settings file `secrets.env`), Cerberus (billing and site
  management), Support, and mail. You don't need to ask for them: every product gets them.

### An example

Here is the kind of description the example starts from, in plain words:

> A multi-tenant point-of-sale system for grocery chains. Each tenant is a grocery brand; a brand
> has any number of stores, and a store has any number of cash registers. Owner and Executive
> belong to a brand; Manager and Staff belong to a store. Stores receive stock, adjust and
> transfer it, sell at the register, refund and void, and close out shifts. The brand sees daily,
> weekly and monthly sales and stock levels per store. Shoppers use a public storefront to check
> availability and buy, with delivery (picking, drivers, delivery slots). Grocery specifics:
> PLUs and barcodes, weighed items, promotions and loyalty.

The whole file, with its choices, roles, dashboard, record, tenant settings and feature list, is
on [Builders: the product description](builders/spec.md#the-example).

**That example is a first draft, and it breaks several rules on purpose.** Its Staff role hides
three different jobs, nobody drives the deliveries, the role that relays messages has nothing
assigned to relay about, and the roles land on pages that aren't in the feature list.
[From the first draft to a working spec](examples/stores/FROM_DRAFT_TO_SPEC.md) puts it beside the
final version and explains every change, with the rule behind it. Read it before you write your
own.

**The whole process, worked through.** This description was taken through every step on a test
project, NECSales, and the result is kept as an example for a first project. It shows what each
step asks, what it does, and how a description that clashes with the rules gets resolved:

| File | What it shows |
|---|---|
| [FROM_DRAFT_TO_SPEC.md](examples/stores/FROM_DRAFT_TO_SPEC.md) | The draft beside the final version: every difference, the rule that caused it, and eight lessons for any description |
| [SESSION_RECORD.md](examples/stores/SESSION_RECORD.md) | The session from start to finish: setting up the project and what it changed, the local install, planning the product with `/new-module`, the owner's decisions, and the findings it fed back to the framework |
| [functionality.txt](examples/stores/functionality.txt ':ignore') | The description as it ended up: seven roles told apart by class, a Driver, a landing page for each role, a companion `payments` service, Portugal as the first market |
| [BUILD_PLAN.md](examples/stores/BUILD_PLAN.md) | The plan `/new-module` produced from it (a plan only, no code): the decisions, the rules that apply and where it departs from them, how it maps onto its database, the build phases and what "done" means |

The example keeps its data in PostgreSQL, a different database from the MongoDB every product
gets; that is its stated departure from the standard. The files are kept as written on that day.
Where the framework has changed since, a note at the top of each file says so.

### Have it built

Do this once the description says what you want (the `REPLACE THIS FILE` placeholder is gone) and
the project is set up (chapter 3).

**What to tell Claude.**
1. Open the product's folder (`Product`) in VS Code and start a Claude session there.
2. Type `/new-module`. Nothing else is needed: it finds the `Product` folder and reads its
   description. Or just say:

> Build my product from its description.

**What you will see.**
1. **Questions.** Any choice the file leaves open is asked in short rounds, with follow-ups only
   when they apply (what is measured for usage billing, which records hold health information,
   which service a companion is). A reference to an app that isn't part of your project is
   flagged, not guessed. Your answers are written back into the top of the file.
2. **The rules it will follow.** Every rule a product must meet (sign-in, tenants, tenant
   settings, the standard look, accessibility, legal and privacy, storage, error reports, billing,
   joining the platform, …) is written down in the framework's knowledge base, one rule per file.
   Claude applies every rule that fits, shows you the list before it builds, and checks each one
   at the end.
3. **A summary to confirm.** It shows the name, whether it's a full app or a service, the screen
   layout, billing, health information, the roles (and who may add, edit and remove users), the
   tenant settings and the feature list. **It builds nothing until you confirm.** Change anything
   here: it's the cheapest moment. The name you gave is the name people see; the product itself
   always stays in the `Product` folder at the `app.` address.
4. **The build.** It creates the product with the platform already connected: sign-in with
   two-factor codes, tenants kept apart and the tenant settings page (full apps), error reports to
   Support, its file storage and its database (both already prepared for the product), the
   version it runs shown on its health check, and, if you chose billing, its link to Cerberus. It
   also writes the product's own notes for Claude and a desktop shortcut that opens its folder.
5. **Joining the platform.** For the product this is mostly done already: the installer already
   knows how to run it, with its keys and its `app.` address. Claude updates the product's card on
   the landing page (its title and description) and its row in Support, and checks the result. A
   second module with its own address needs more ([chapter 7](user-guide-7-add-a-module-or-a-second-product.md)).
6. **Checks.** It finishes by reviewing the new code and checking its API for safety.

**How to check it worked.**
- Ask Claude to run the product on this computer: *"Install alpha with a local build"*
  (`/install alpha --local-build`). If you installed the platform before the product existed,
  do this again now.
- Open `https://app.nxframework.localhost` and sign in. On your own computer the sign-in code is
  always `999999`; it works only here, and every app refuses it through a share or on a server
  (chapter 3).
- To run it on a server, ask Claude to publish it and move it to beta or production
  ([chapter 10](user-guide-10-publish-an-update.md) and [chapter 11](user-guide-11-put-it-on-a-server.md)).

### What you get: a clean base

The first build gives you the platform's foundation and **none of your features**. The *Features
to build next* list in your description is the list you build from: one feature per conversation
with Claude, or, for a large one, a written plan in stages. The foundation stays the same; your
features sit on top of it. The everyday way of adding features, and how large work is planned,
are in [chapter 8](user-guide-8-change-how-something-works.md).

### What the platform gives your product

Your product never builds these itself; the platform provides them:

- **Error reports.** Faults and errors go to Support, with personal details removed at both ends.
  A fault is never left to vanish in a log, and no personal data is written to a log.
- **Money.** The product tells Cerberus what to charge (a charge, usage, a subscription) and reacts
  to Cerberus's signed messages about money. It never holds a Stripe key or moves money itself.
- **Email.** The installer gives the product its mail settings: either the platform's own mail
  bridge, or your own email provider. Use the platform's bridge only if nothing the product mails
  can carry health or legal case content, because it has no BAA (the agreement HIPAA requires).
- **Files.** User files go to the product's cloud storage, never to the disk of its container.
- **Data.** The product's own database, run by the installer beside it. Each tenant has its own
  database inside it. Changes that must be saved together can be saved as one step: all of them,
  or none.
- **Sign-in.** The sign-in with two-factor codes that came with the build. There is never a
  second way in.
- **Its addresses.** Every address the product answers on is set by the platform. A product can
  have a second face on a second address, served by the same running copy (for example a filing
  tool for some tenants and the whole application for others), and it picks which face to show by
  the address used. Links in emails always use the main address.
- **Talking to another module.** Every call between parts of the platform is **signed**: it
  carries a one-time proof that it is genuine and unchanged, checked before anything is read.
- **The visitor's address.** The product trusts the address the router saw only when the request
  really came through the router.

**How calls between modules are protected.** Each pair of modules that talk to each other (the
product and Support, the product and Cerberus, mail and Support, …) has its own secret key, made
by the Installer and given only to those two. A captured request can't be replayed or changed,
and one module can't pretend to be another. Web pages never hold a secret: an error report from
the browser goes to the app's own server, which signs it and passes it on. `/new-module` sets all
of this up for a new module, and the keys can be changed (rotated) whenever you need.

### The standard look and the help button

Every full app follows one **standard for its screens**, kept in the framework's UI kit:

- **The guidelines** cover the layout for both screen styles, light and dark themes, the controls
  and how dates and numbers are typed, checking what people enter, the small pop-up messages and
  save states, the writing style, records and submissions, roles, and privacy on screen and when
  printing.
- **One way to show messages and questions**: small pop-up messages and confirm dialogs, always
  the platform's own. The browser's plain pop-up boxes are never used.
- **The assist button**: one floating bell, bottom right, on every page. It shows the user's
  **notifications** (an unread count, opening the linked record, sending a message, urgent items to
  acknowledge) and **help for the page being shown**: a description of every field and button on
  it, with search, *Show me* and *Point at it*. A check fails while any field or button on a page
  has no description.

`/new-module` copies the kit into each full app, writes the standard into the app's notes for
Claude, and adds a check that the copy stays the same as the framework's. To change the standard,
change the kit and copy it again into each app; an app's own copy is never edited. Support and
Cerberus keep their own consoles.

### Good to know

- **Changing your mind later** (billing, health information, the screen style) is in
  [chapter 8](user-guide-8-change-how-something-works.md).
- **Ready-made features**, such as appointments or text messages, are in
  [chapter 6](user-guide-6-add-a-ready-made-feature.md).
- **A second product, another module, the phone app or medical images**:
  [chapter 7](user-guide-7-add-a-module-or-a-second-product.md).
- The exact form of every line in the description and the full example are on
  [Builders: the product description](builders/spec.md). What the platform gives a product,
  technically (the settings it receives, signed calls, its database, how it joins the platform),
  is on [Builders: the product](builders/product.md).

---

← [4. Connect outside services](user-guide-4-connect-outside-services.md) · [NXframework User Guide](USER_GUIDE.md) · [6. Add a ready-made feature](user-guide-6-add-a-ready-made-feature.md) →
