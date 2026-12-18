## 15. Keep it safe and backed up

### When to use it

- Before production holds anything you can't recreate: to plan its backups.
- Before you wipe or rebuild a server: to keep a copy of its data.
- When personal information may have been exposed, changed or lost.
- When someone reports a security weakness, or an update fixes one.
- To understand signing in, and the lock that covers the screen when you step away.
- To bring back the data of a product you removed for good.

### What is backed up, stage by stage

| Stage | Its data | Backup |
|---|---|---|
| **alpha** | made up | None needed: an install and the project's sample data rebuild it |
| **beta** (testing) | made up | The provider's snapshots of the server (on DigitalOcean, a tick box) |
| **production** | real | **The provider's managed database backups, with point-in-time recovery** (you can restore to any moment, not only to last night), **plus a backup vault** (for example AWS Backup) that keeps copies for **6 years or more**. The automatic backups alone stop at 35 days. Design this in your production plan, and set it up before production holds anything you can't recreate |

**Practise the restore you will really use, where you will use it.** Practising a nightly copy
on alpha teaches you nothing about restoring production's managed backups, because production
doesn't use that kind of copy. A restore nobody has tried is only a hope.

**What to tell Claude:**

> Help me plan production's backups before we go live.

### Keep a copy of a server's databases

Every install puts a **capture tool** on the machine it installs: it copies the stage's databases
into a dated folder on that server, when you ask. It is not a backup system. Nothing runs it on a schedule, and it never
deletes old copies. It is for two occasional jobs:

1. **Keeping test data you built by hand** before you wipe or rebuild a server. Test clients,
   users and billing settings typed in by hand took real hours, and the project's sample data
   doesn't cover them.
2. **Moving data between stages or providers** (for example from DigitalOcean to AWS). The copy
   works with any provider; a provider's snapshot doesn't.

It can't, and must never, be used on production's managed databases; their own automatic backups
are far better than a nightly copy.

**What to tell Claude:**

> Capture beta's databases before I rebuild that server.

**What you will see.** The capture runs on the server and saves a dated folder under
`/var/backups/nxframework/`. Each database the server has is copied; a part the server doesn't
run is skipped, not counted as a failure.

**How to check it worked.** Claude reports that every database was captured. If anything failed,
it says what. Ask *"What captures does beta have?"* to see the list.

**Good to know:**

- **Only the databases.** Stored files (documents, images) live in file storage, not in the
  databases, and are not in the capture.
- **The keys are not in the capture, on purpose.** Some fields are locked (encrypted) with keys
  kept in each part's settings on the server. Storing the keys beside the data would let one
  stolen copy unlock itself. The other side of that: **a capture restored without those keys gives
  unreadable fields, and looks like a clean restore until you open one.**
- **Passwords never touch the disk** during a capture.
- **A failure is loud.** An empty or suspiciously small copy counts as a failure, an empty dated
  folder is deleted rather than left as a decoy, and the failure is logged on the server.
- **Old captures stay** until you delete them.

### The webmail's nightly backup

The webmail (the mail module's **Inbox**, which runs on Cloudflare) is not in the capture. It has
its own **nightly backup**, on the server of the stage that runs the Inbox. Each night it copies
the Inbox's database and its stored mail into a separate storage bucket (a *bucket* is one named
container in file storage) in that stage's file storage, and keeps each copy for the number of
days you set.

**What it needs:**

- a **Cloudflare token** that can only edit the Inbox's database
  ([chapter 4](user-guide-4-connect-outside-services.md) shows how to make it). It is kept on the server, so it
  must never be the token used for deploying;
- a key for the backup bucket. With the server's built-in storage, the install makes the bucket
  and a key limited to it, and you set its secret. With a provider's storage, you create the
  bucket and a key that works only in it. The install checks that the key can see the bucket
  before it turns the backup on.

Leave the Cloudflare token empty and there is no Inbox backup: the install warns you and skips
the nightly backup (or removes it, if it was there).

**What to tell Claude:**

> Set up the Inbox's nightly backup on production.

**How to check it worked.** The install doesn't warn about the Inbox backup. If a nightly backup
fails, an error report reaches Support.

### When personal information may have been exposed

Follow [the incident runbook](reference/INCIDENT_RESPONSE.md) whenever personal information may
have been exposed, changed or lost.

**What to tell Claude:**

> We may have had a data breach. Walk me through the incident runbook.

**What the runbook covers:**

- **Who does what,** named before launch: the incident lead, the security officer, your lawyer
  and an executive.
- **The first hour,** and how to **contain** an incident with the platform's own tools: stop one
  part (the router shows its maintenance page in its place), switch a feature or AI off, change a
  secret and install again, or go back to an earlier version with `/promote`.
- **The evidence to keep:** Support's error log, the tenants' audit trails, the record of who
  reached the system, the request logs, snapshots, and which versions were running.
- **The deadlines,** for every law the legal pages can cover (GDPR 72 hours, HIPAA at most 60
  days, Brazil's LGPD 3 business days, the US states' "most expedient", and more), and who is
  told: the tenant, for data you handle on its behalf; the authorities and the people affected,
  for your own.
- **Ready-made notices** for an authority, a tenant and the people affected.

**Support's incident register.** In the Support desk, the **Incidents** tab (admins only):

1. **Open an incident** with the time you became aware of it and what it touched: the laws, the
   systems, the kinds of data, the tenants.
2. The list shows each incident's **next deadline** and the 72-hour mark.
3. On an incident's page, mark it contained, close or reopen it, record decisions and the notices
   you sent. A notice sent to the right recipient under a law marks that law's deadline as met.
   Its timeline shows everything that happened.

Personal details are removed from what you type: describe what happened and whose tenant it was,
never who. Every change is recorded.

Your lawyer decides who is told, and when; the runbook gives them the facts. The legal pages'
Data & Compliance page tells the public the same promises, for the laws you have turned on.

**How to check it worked.** The incident is in the Incidents tab, with its deadlines; each notice
you record marks its deadline as met.

### When someone reports a weakness

Anyone who finds a security weakness can find out how to tell you. Every site has a standard
`/.well-known/security.txt` file with your security contact, and the legal pages include a
**Security and Vulnerability Disclosure** page. That page makes promises, so keep them:

- **Answer each report within 3 business days.** Then reproduce it and rate it: critical, high,
  medium or low.
- **If personal data may have been exposed, it is an incident:** follow the section above.
- **Fix and publish:** a critical problem within 7 days, a high one within 30 days, others in
  the next release.

**What to tell Claude:**

> Someone reported a security problem in the product. Help me check it and fix it.

> Check our software for known security problems and fix them.

**What you will see.** For known problems in the software the platform uses, Claude runs
`/audit-npm` and fixes what it can. Then the fix is published to alpha (`/make-it-so`) and
promoted to beta and production (`/promote`), as in chapter 10. Support, Cerberus and mail are
fixed to exact versions of Node.js (the engine they run on), so a fix in Node.js reaches you only
when you raise that version: check it whenever you run `/audit-npm`.

**How to check it worked.** `/audit-npm` reports nothing left to fix, and the fixed version is on
each stage.

The whole process, the deadlines and the laws that may apply (the EU Cyber Resilience Act, NIS2):
[patching and vulnerability reports](reference/PATCHING.md).

`security.txt` carries an expiry date, as its standard requires. The router sets it 180 days
ahead each time it starts, and keeps moving it forward while it runs.

### Signing in, and the lock when you step away

**Signing in** to any part of the platform (Support, the Cerberus console, the Inbox, the
product) is **one screen**: your email and your authenticator's current code, together. There
are no passwords, and no "trust this browser": every sign-in needs a code.

**Stepping away locks the screen; it doesn't sign you out.** After a while with no activity, a
lock covers the screen. The page underneath keeps what you were doing, even a half-typed form.
Type your authenticator's **current code** to carry on (on your own computer, `999999`, which
works only there). **Lock**, at the top of Support and the Cerberus console (in the Inbox, in its
settings menu), locks it at once. Every part does this the same way, with the same screen and the
same words.

**How long "a while" is depends on your compliance.** It is **30 minutes**, or **15 minutes** when
your project's compliance includes `cmia` (California's law on medical information; chapter 3
asks for it). It is one rule for the whole platform: every part with a sign-in, including the
modules you add, gets the same time at the next install. The install log says which:
`Idle lock: 15 min (compliance allows at most 15)`.

**What to tell Claude:**

> Lock the screens after 10 minutes instead.

Claude sets a shorter time in your settings file (in whole minutes); it takes effect at the next
install. A longer time than your compliance allows is cut to the limit, with a warning. Adding or
removing `cmia` also takes effect at the next install.

**Good to know:**

- **The lock is kept on the server.** While a screen is locked, its session answers nothing but
  the unlock, so someone at your desk can't use it.
- **Five wrong codes end the session,** and the sign-in screen comes back. A code you already used
  is refused but not counted, and so is a try while your account's sign-in is locked out.
- **A session still ends 12 hours after sign-in,** locked or not, and when you sign out.
- **If your account is locked out** by wrong codes (yours or someone else's), unlocking the
  screen waits too. An admin can clear it ([the Cerberus guide](modules/cerberus.md)).

**How to check it worked.** Leave a page alone past the time: the lock covers it, and your current
code brings back the page as you left it.

### Bring back a removed product's data

When you removed a product for good ([chapter 14](user-guide-14-work-with-other-modules-and-sites.md#remove-a-product-for-good)), its data was kept in
an archive on each server. Use this to look something up in it, or to bring the product back.

**What you need:**

- the archive, still on that server, or a copy of it you put back there (the project's settings say
  where each one is);
- `ARCHIVE_KEY` in your settings file: without it the archive can't be opened;
- the product's passwords kept in your settings file (their names start with the stage, such as
  `BETA__`): its database opens only with the password it was made with.

**What to tell Claude:**

> Bring back the billing portal's data on beta from its archive.

To look only, say so: *"…into a copy I can look at"*.

**What you will see.** Claude shows which archive it will use and what is in it, and asks before it
starts. Then, on that server:

- the archive is checked first; a damaged archive stops it;
- each of the product's data stores comes back from the archive, and Claude checks that it holds as
  many files and bytes as when it was archived;
- its file storage comes back the same way, and is then copied into the storage again;
- a restore never writes into a store that already holds something, and never changes the archive, so
  you can restore again as often as you need.

**To bring the product itself back,** ask for that:

> Bring the billing portal back into the project, with its data on beta.

Claude puts its folder back from the project's history, restores its data under its own names
**before** the stage is installed, and then asks you to switch it on and install that stage. The
install finds the kept passwords, so its database opens with them. Keys you removed from the settings
file (chapter 14) must be entered again: its setup steps say where each one comes from.

**How to check it worked.** Claude reports each part restored with its count of files and bytes, the
same as the archive. For a product brought back, its pages show its old records.

**Good to know:**

- **Restore on the server that holds the archive.** To restore on another server, copy the archive
  there first (into the same folder); the key and the passwords come from your settings file.
- **Keep the archive** after a restore: it is still the copy of record until you are sure.
- **Billing records** were never in the archive: Cerberus kept them (chapter 14).

### Good to know

The technical details (what the capture tool copies and how to restore it, the Inbox backup's
settings, the sign-in and lock settings) are in [Builders: operations](builders/operations.md).
Bringing back a removed product's data, step by step underneath, is in
[Builders: modules](builders/modules.md#bringing-a-removed-products-data-back-underneath).

---

← [14. Work with other modules and sites](user-guide-14-work-with-other-modules-and-sites.md) · [NXframework User Guide](USER_GUIDE.md) · [16. Your first week](user-guide-16-your-first-week.md) →
