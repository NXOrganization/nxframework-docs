## 14. Work with other modules and sites

### When to use it

- When a change in one module needs something from another: your product needs a new price from
  Cerberus, say.
- When a module should be set up, switched off for a while, or managed from Cerberus's console.
- When you work on the same project from a second computer or place (a *second site*), every day.

### One module per session

Your whole project is one repository, and every module is a folder in it. Open the module you are
changing in its own VS Code window. Then Claude reads that module's own instructions (its
`CLAUDE.md` file), and its session stays focused on that module.

When one module needs something from another, don't ask the wrong session to edit across
folders. Send a **handoff** instead.

### Ask another module for something (handoffs)

A handoff is a short written request from one module's session to another's, kept in the
project's shared mailbox (the `_handoffs` folder), with one line for it in the mailbox's list.

**What to tell Claude** (in the module that needs something):

> The product needs a new monthly price for its premium plan. Ask Cerberus for it.

**What you will see.** Claude writes the request, dated, and adds it to the mailbox's list. If the
request goes to a module that came with the framework (such as Cerberus), it tells you that
framework code may change, and decides with you first what kind of change it would be
([chapter 13](user-guide-13-take-in-framework-updates.md)).

**The other module picks it up.** Open that module's window and say:

> Handle handoffs.

(or type `/handle-handoffs`). At its next start, that session reads what is waiting, decides each
request, does or plans the work, and posts the reply.

**To finish what you started,** type `/complete-handoffs` in the module that sent the requests:
it drives each of them to completion.

**How to check it worked.** The mailbox's list shows the request, then the reply, and the thread
is closed once nothing more is owed.

### Changes that touch the whole platform

A new module, a new setting or a new web address affects every part. Those go through four
commands, in this order:

1. `/new-module`: builds the module;
2. `/review-install`: brings the installer up to date with it;
3. `/install`: installs it;
4. `/update-arch`: updates the drawing of how the modules connect.

### A module that sets itself up

A module can describe itself in one file in its folder (`platform.json`): its name, its parts,
its storage, its web addresses and the other modules it talks to. Then nothing is added to the
installer by hand: the installer reads the file and sets the module up as its own part of the
platform. `/new-module` writes this file for you, so adding a module changes no framework file.

- **A module being brought over** from somewhere else is marked *converting*. It runs on alpha
  only, so beta and production stay as they are while you work on it. When it is ready, it is
  marked *active*, and installs everywhere.
- **New web addresses.** A module can have its own addresses (`<name>.<your domain>`), with the
  same protections as your product's. Add an address record for each one in your domain's
  settings before the install.
- **Large uploads.** A module's web addresses accept uploads of up to 10 MB. If a module takes
  bigger files, Claude raises its limit (up to 200 MB) to at least the module's own; otherwise a
  bigger upload is refused before it reaches the module.
- **Billing.** A module that Cerberus bills is registered in Cerberus automatically, at every
  install. Nothing is added by hand, and no billing password goes in the settings file.
- **Changing one module's settings** doesn't need a full install. Ask Claude to reconfigure that
  module (`/install reconfig <key>`, where the key is the module's short name).

**What to tell Claude:**

> Check this module's setup file, without installing anything.

**What you will see.** Claude checks the file and reports any mistake, naming the file and the
setting. An install does the same check and stops on a mistake.

What the file can hold, setting by setting, is on the builders page (linked at the end).

### Switch a module off for a while

**What to tell Claude:**

> Switch the billing portal off on beta for now. Keep its data.

**What you will see.** Claude runs `/disable-module <key> beta` (or `alpha`, `production`,
`all`). Before you confirm, it lists the modules that call this one: they keep running, but their
calls to it fail while it is off. On that stage's next `/install`:

- the module's parts are stopped and removed;
- its web addresses stop working, and its card leaves the landing page;
- automatic updates and backups stop covering it.

Its data, files, settings and folders all stay. The same commands switch the optional imaging
module off and on.

**To bring it back:**

> Switch the billing portal back on for beta.

Claude runs `/enable-module <key> beta`, and the next `/install` starts it on the data it kept.

- The core modules (router, Support, Cerberus, mail, the Installer) and your product can't be
  switched off.
- To remove a product for good, see the next section.

**How to check it worked.** After the install, the module's web addresses are no longer served and
its landing card is gone. After switching it back on and installing, both return.

### Remove a product for good

A product here is a module your project added: one you built with `/new-module`, or brought in
with `/import-module`. Your main product and the platform's own modules are never removed.

**First, switch it off** on every stage where it runs, and install each one (the section above).
Nothing of it is then running anywhere.

**What to tell Claude:**

> Remove the billing portal from the project for good.

**What you will see.** Claude runs `/remove-product <key>` and shows its plan before changing
anything:

- where it ran, and what of it stays on each server: its data, its files and its billing records;
- what goes from the project: its folder, its entry in the project's settings, its billing lines,
  and the other modules' links to it;
- its passwords and keys in the settings file (names only, never their values);
- what you will do by hand: the web address records, the published image, the Cloudflare rules;
- other files that still mention it.

If it is still running on a stage, Claude stops and tells you how to switch it off there first.

Claude then asks whether to remove its passwords and keys too. Keep them until its data is saved
elsewhere: they are how that data is read. Last, Claude asks you to **type the product's short
name**. Anything else cancels.

**What happens.**

- Its folder leaves the project. Its history stays, so it can be brought back.
- The project's settings record what each server still holds of it.
- Your to-do list (`TO_DO.md`) gets a section with the steps left for you.
- Nothing is deleted on any server yet: its data stays there, switched off.
- At the next install of each stage, Cerberus removes the product's billing entry. If the product ever
  billed anything, the entry and its billing records are kept instead, it is sent nothing more, and
  you are told (in the error reports) so you can settle it on Cerberus's console.
- Nothing is saved to the project's history until you say so: Claude asks before it commits.

**How to check it worked.** The product's folder is gone, `TO_DO.md` has a *Removed* section,
and checking the other modules' setup files (the section above) reports no mistake.

**To undo it** before anything else changes: ask Claude to revert the removal commit, then switch
the product back on and install.

**Then, delete its data on each stage.** When you are sure, one stage at a time:

> Archive the billing portal's data on beta, then delete it there.

Claude first shows what is on that stage's server and asks before it starts. Then:

- its data is copied into an archive on that server, locked with a key kept in your settings file
  (`ARCHIVE_KEY`; Claude creates it the first time);
- the archive is opened again and checked against the data, and only then is the data deleted;
- the passwords its data needs are copied into your settings file first (never shown), and then its
  passwords and its folder on the server are deleted too;
- its file storage (bucket) goes into the same archive, is checked the same way, and is then emptied
  and deleted; storage that the platform or another product still uses is never touched;
- the project's settings record where the archive is.

Keep `ARCHIVE_KEY` and those passwords: without them the archive can't be opened or used. Before you
delete a server, copy its archives somewhere else. Getting the data back is in
[chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#bring-back-a-removed-products-data).

**Last, its keys.** When every stage is done (its data archived and deleted, or it never ran there),
Claude offers to remove the product's other passwords and keys from your settings file:

> Remove the billing portal's keys from the settings file.

Claude lists them first (names only) and asks before it removes them. Until every stage is done, it
refuses and says which stages are still waiting. **The passwords its data needs always stay**, and so
does `ARCHIVE_KEY`: remove them yourself, and only once you will never need its archives again. Your
to-do list marks the step done.

### Manage a module's tenants, keys and settings from Cerberus

A module can let Cerberus, the platform's management console, look after some of its work. A
platform owner (the admin named in your settings, or anyone listed as an owner) then does it on
Cerberus's console. The module asks for this in its setup file (above), and `/new-module` wires
it in.

**Module tenants** (when Cerberus should create and retire the module's tenants, meaning the
customer organizations that use it):

- **Create** asks for a name, an optional billing client, and the founding Owner (email, first and
  last name). The module makes the tenant and sends the Owner a setup email.
- **Retire** asks for your current authenticator code.
- If the module refuses (an email already in use, say), you see its reason as it sent it.
- If the module is down, or its answer can't be verified, the tenant stays **pending**. **Retry**
  sends the same request again, so the tenant is never made twice.

**Module keys** (when partners call the module with API keys, the passwords their systems use):

- **Issue** asks for a name, what the key is for (one tenant, one vendor lane, or the whole
  platform when the module allows it), what it may do (its *scopes*) and an optional end date.
  It also asks for your current authenticator code.
- **The key is shown once.** Copy it then. Cerberus keeps only its first characters and a
  fingerprint.
- **Revoke** stops a key once the module applies it. A revoked key is never issued again.
- **Keys the module made or revoked itself** appear on the same page, marked as the module's.
- The module keeps its own copy of the keys' records (never the keys), so a key keeps working
  while Cerberus is down. Once a day it compares its copy with Cerberus's. A key Cerberus no
  longer lists keeps working and is reported to Support; only a revoke stops it.

**Module configuration** (when some of the module's settings, such as its webhooks, partners or
limits, are kept in Cerberus, so an owner edits them with a record of every change):

- Pick the module and the kind of setting. The page lists the items and makes the form for you.
- **Save** makes a new version. **History** shows every version: who changed what and when, or
  "the module" for a change it made itself.
- **Status** and **Remove** appear when that kind of setting allows them.
- **A secret field** (a signing secret, say) can be written but never read. Once saved it is never
  shown again; leave it blank when you edit, to keep it. If the module's connection to Cerberus is
  renewed, enter the secret again.
- If someone else changed the item since you opened it, your save is refused: reload, and save
  again.
- Like its keys, the module keeps its own copy, so it works while Cerberus is down, and compares
  it with Cerberus's once a day.

**How to check it worked.** The module appears on the matching page of Cerberus's console
(**Module tenants**, **Module keys** or **Module configuration**).

### Work from a second site, day to day

Setting up a second site is in [chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md). After that:

| When | Do |
|---|---|
| Start of the day | Ask Claude to sync this site (`devsite sync`). It brings in the project, the Claude settings and the latest shared settings. It never merges or overwrites your own changes |
| You finish a piece of work | `/commit-session`, anywhere in the project. It saves the work, sends it to GitHub, merges it into `main` and tidies up |
| You want a new version on a server | `/make-it-so` in that module ([chapter 10](user-guide-10-publish-an-update.md)) |
| You changed a Claude command or skill | `/commit-session` in your Claude settings folder (the **Commands** shortcut on your desktop opens it) |
| You resealed the settings, or changed a project file that GitHub doesn't keep | `devsite publish` (the last one published wins) |

**Both sites publish to the same `:alpha` label,** and a server picks up whichever was published
last. So always bring in `main` before publishing, and save your work into `main` promptly, so the
other site never builds from old code. `/make-it-so` checks this for you: it refuses to build when
your code is missing changes already on `main` ("HEAD is missing N commit(s)"). Ask Claude to bring
`main` in, look at any conflict it shows you, then publish.

For the router, files that are built somewhere else (such as an app download) are optional: where
their source isn't on this computer, the copies already in the project are used, and the report
says so.

**If a sync can't bring changes in cleanly,** it reports `WARN`. Resolve it in VS Code, or ask
Claude to help. Every other message is in the
[devsite troubleshooting table](reference/DEVSITE_REFERENCE.md#troubleshooting).

**How to check it worked.** `devsite sync` finishes without a warning, and the other site's latest
work is in your folders.

Handing the project to another organization for good is a different job: see *Handing the
project to another organization* in [chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md).

### Good to know

- The technical details (the mailbox's file format, the module setup file setting by setting, the
  Cerberus connections, and how modules sign their calls to each other) are in
  [Builders: modules](builders/modules.md).

---

← [13. Take in framework updates](user-guide-13-take-in-framework-updates.md) · [NXframework User Guide](USER_GUIDE.md) · [15. Keep it safe and backed up](user-guide-15-keep-it-safe-and-backed-up.md) →
