# Modules — the technical details

For builders. The user guide's [chapter 14](user-guide-14-work-with-other-modules-and-sites.md)
says how to work across modules and sites; this page says what happens underneath. The commands
below are what Claude runs when you ask it; you don't need to type them.

## How modules talk to each other

- **Signed calls.** Every call between modules is signed (`nx-hmac v2`, from
  `kits/service-kit/`): a key id, a timestamp, a one-time nonce and a signature over the method,
  the path and the body. The other side checks it before reading anything. Each pair of modules
  has its own secret, which the install makes and keeps. Never send a shared key or a bearer
  token, and never put a secret in the browser. Details: [Service calls](kits/service-calls.md).
- **Errors.** Every service reports its errors to Support, with personal data removed first:
  [Support](modules/support.md).
- **Documents for AI agents (MCP).** An app that declares `mcp` lets AI agents read its documents
  over MCP: [Documents for AI](kits/documents-for-ai.md).
- **Events from Cerberus** reach a module at its receiver path (below: *Its Cerberus entity*).

## Handoffs, underneath

- **One repository, one module per session.** Every module is a folder of the one repo; open the
  module you are changing in its own VS Code window, so its `CLAUDE.md` is loaded.
- **A handoff** is a dated Markdown file in `_handoffs\` plus a row in `_handoffs\INDEX.md`. The
  format is in `_handoffs/README.md`:
  - one file per message, `<FROM>__<TO>__<topic>__YYYY-MM-DD.md` (`FROM` and `TO` are module folder
    names); a reply keeps the topic and adds `__REPLY` (then `__REPLY2`, …); the files sharing a
    topic form one thread;
  - each message opens with its subject and the lines **Date**, **From**, **To**, **Re** and
    **Status** (`OPEN`, `ANSWERED` or `CLOSED`);
  - a finished thread moves, every file of it, into `_handoffs/completed/`, its rows set to
    `CLOSED`. Nothing is deleted.
- **`/handle-handoffs`** (or the words "handle handoffs") answers what waits on a module at its
  next start: it decides each ask, does or plans the work and posts the reply.
  **`/complete-handoffs`** drives the threads you started to completion.
- **A handoff to a framework module** (e.g. Product → Cerberus), or a change of code to answer one,
  makes the session tell you that framework code may change, and decide the kind with you first
  ([Builders: releases](builders/releases.md#framework-updates-underneath)).
- **Platform-wide changes** (a new module, a new configuration key, a new subdomain) go through
  `/new-module`, `/review-install`, `/install` and `/update-arch`, in that order.

## The registration file (platform.json)

A module can carry a `platform.json` in its folder (its key, `converting` or `active`, its
containers, volumes and bucket) and a compose template, `deploy/compose.yaml`, written with the
platform's placeholders. Then nothing is added to `install.bat` by hand: `/install` compiles the
file on your machine (Node.js is needed then), stops on a mistake with the file and the key named,
and installs the module as its own stack. devsite (`devsite list`) and the image check pick it up
too, so registering a module changes no framework file: `/new-module` writes these files for you.

- **Status.** A `converting` module runs on alpha only, so you can bring a product over while beta
  and production stay as they are; set it to `active` when it is ready.
- **Check the files without installing:** `node Installer/platform-modules.mjs --root . --check`.
- **Request size.** Its hosts accept request bodies up to 10 MB. A module that takes larger
  uploads sets `"maxBodyMb"` (up to 200) to at least its app's own limit, or a bigger upload is
  refused by the router before the app sees it.
- **Hosts and card.** Its `subdomains` give it its own hosts (`<label>.<your domain>`, with the
  same protections as the product's: certificate, maintenance page while it is down, country
  block, legal pages), and `landing` its card on the landing page once it is `active`. Add a DNS
  record for each new host before the install, as for any platform name; the router needs no
  change.
- **Redis.** `"redis": true` gives it a Redis cache.
- **Secrets and signed calls.** `"secrets"` gives it its secrets (ones you enter in `secrets.env`,
  and ones the installer generates and keeps) and its signed calls to and from Support, Cerberus,
  the product or another module. The installer writes all of it into the module's env file.
- **Support and autofix.** Its `support` key gives it its row in Support (its errors land there,
  its signed calls are accepted, and Support's dead-man polls its health unless
  `"monitor": false`). `autofix` lets the autofix runner work on it (off unless
  `"enabled": true`; `protected` names paths it must never edit).
- **Reconfigure one module** without a full install: `/install reconfig <key>`. For a MongoDB
  module installed before its application user existed, run one full `/install` first; reconfig
  says so.

### Its database

`"database": "postgres"` or `"mongo"` gives the module its own database, in its own stack.

- A MongoDB is a one-node replica set, so the module can use transactions; the installer adds that
  to the module's compose itself.
- The module's app signs in to its MongoDB as its own application user, not as root: it can read,
  write, create and drop its databases (its tenants' too) but cannot manage users or the server.
  The root password stays out of the app's env file, in a `.db.env` beside it that only the
  database container reads.
- If an install stops because the module's `<key>-db-data` volume holds another database engine's
  files (the module changed from MariaDB to MongoDB, say), export what you need from it, move it
  aside or remove it, and install again. The installer never deletes it.

### Append-only collections

A MongoDB module can list collections that must never change (`"appendOnly"`). Their rows are
chained by hash, so that a change is detected within the hour and reaches Support's security desk
as a `ledger-integrity` alert. Support keeps each chain's anchors and prune records and lists them
under **Chains** ([Service calls: append-only records](kits/service-calls.md#append-only-records-tamper-evidence)).
A collection that already holds rows starts its chain after them, leaving them as they are and not
covered.

### Its mail

A module that sends mail (a new tenant Owner's setup link, alerts) says `"mail": true`. Its env
file then gets the same `EMAIL_*` settings Support and the product get.

- On this machine that is always Mailpit, with the local certificate authority the module must
  trust for the mail connection (`EMAIL_TLS_CA_B64`), so a module can create tenants in a local
  install.
- On a server it is your mail provider, or the `mail-smtp` bridge with the module's own login when
  you add its key to `MAIL_SMTP_APPS`. Only if nothing it mails can carry health or legal case
  content: the bridge has no BAA.
- Read the settings the way Support's mailer does.

### Its Cerberus entity

A module that Cerberus bills says `"cerberusEntity": { "receiver": "/api/accounting/events" }`
(the path its app takes Cerberus's events on). Each install then registers it in Cerberus under
its key, with an internal address (`http://<key>-app:<port><path>`, no public route needed),
whether or not the module runs yet. It needs no billing secret in `secrets.env`: the two signed
pairs between the module and Cerberus are its only credential, and the installer adds them. If
Cerberus is not up yet, the install says so and the next install registers it. A module you
registered in Cerberus by hand before this moves to the key at its next `/framework-update`.

**Tenants.** Add `"tenants": true` when Cerberus should also create and retire the module's
tenants. A platform owner (`ADMIN_USER`, or one listed in `ADMIN_OWNERS`) then finds the module on
the Cerberus console's **Module tenants** page (what the page does: the user guide's
[chapter 14](user-guide-14-work-with-other-modules-and-sites.md#manage-a-modules-tenants-keys-and-settings-from-cerberus)). The
module answers two signed routes for this, and takes Cerberus's events at its receiver path. The
service kit gives it all three (`kits/service-kit/platformTenants.js`), and `/new-module` wires
them: the module writes only its own site creation, teardown and audit.

**API keys.** A module whose partners call it with API keys declares them too:
`"keys": { "prefix": "acme_live_", "bindings": ["tenant", "vendor"], "scopes": ["orders.read"] }`.
Add `"scopeMode": "one"` when each key carries exactly one of those scopes (the module then reads
`scope` as one word, not a list). An owner issues and revokes those keys on Cerberus's **Module
keys** page. Cerberus keeps only a key's first characters and a fingerprint, and sends the module
what it needs to check it. The module checks a key with the service kit
(`kits/service-kit/platformKeys.js`, wired by `/new-module`). It keeps its own copy of the keys'
records (never the keys), so a key keeps working while Cerberus is down. Once a day it compares its
copy with Cerberus's; a key Cerberus no longer lists keeps working and is reported to Support, and
only a revoke stops it.

**Configuration kept in Cerberus.** A module can keep some of its configuration in Cerberus (its
webhooks, its partners, its thresholds), so an owner edits it on Cerberus's console with a record
of every change. It lists the kinds in `"cerberusConfig"` beside its `cerberusEntity`, each with
the shape of one item:
`[ { "kind": "webhooks", "event": "webhook", "id": "name", "ops": ["set", "status", "removed"], "schema": { … } } ]`.
The owner edits it on the **Module configuration** page. A secret field is write-only: Cerberus
keeps it, and sends it to the module, only sealed for that module; if you rotate the module's
Cerberus pair, enter the secret again. The module applies the changes with the service kit
(`kits/service-kit/platformConfig.js`, wired by `/new-module`). Like its keys, it keeps its own
copy, so it works while Cerberus is down, and compares it with Cerberus's once a day.

## Switching a module off, underneath

`/disable-module <key> beta` (or `alpha`, `production`, `all`) edits `secrets.env` only
(`<ENV>__MODULES_OFF` for a registered module; `<ENV>__IMAGING=off` / `on` for `imaging`). The next
`/install` of that environment stops and removes its containers, the router stops serving its
hosts, its landing card goes, and Watchtower and the backup stop covering it. Its volumes, bucket,
secrets and folders stay, so `/enable-module <key> beta` and the next `/install` bring it back as
it was. Modules that call it keep running, but their calls to it fail while it is off; the command
lists them before you confirm. The core modules and the product cannot be switched off.

## Removing a product for good, underneath

`/remove-product <Folder|key>` takes a module the project added (its own `platform.json`) out of
the project. The engine is `Installer/remove-product.mjs`:

- `plan --folder <Folder>` is read-only. It lists where the module runs (each environment's target and
  state), what stays on the hosts (containers, volumes, bucket, Cerberus entity), what goes from the
  project, its `secrets.env` key names, the hand steps and the files that mention it. A `BLOCKED` line
  names an environment with a target where the module is still installed.
- `apply --folder <Folder> --confirm <key> [--remove-keys]` needs a clean tree and no `BLOCKED` line.
  It `git rm`s the folder and `Cerberus/rates.d/<key>.json`, takes the module out of `workspace.json`
  `modules` and records it in `removedModules`, takes its key out of the other modules'
  `secrets.calls` / `calledBy` and out of the `secrets.env` lists (`MODULES_OFF`, `MAIL_SMTP_APPS`,
  `IMAGING_CALLERS`), deletes its own `secrets.env` lines only with `--remove-keys`, and appends a
  `TO_DO.md` section. If what is left no longer registers, it puts everything back. It never commits.

It refuses the framework itself, the product slot, a framework module and an unregistered folder.
Nothing on a host is touched: the data stays there, switched off, and the `removedModules` record
keeps its container, volume and bucket names for the host step. Its host side is
`Installer/remove-data.sh` (run as root on the host): `archive` copies each volume, encrypted, into
`/var/backups/<slug>/removed/<key>-<time>/`; `verify` reads it back (checksums, then each volume
unpacked into a throwaway volume and counted); `remove` deletes the volumes only with a verified
archive of them, never one a container still mounts or one not named `<key>-…`; `restore` puts a volume
back into a new one. From the workstation it is `.\deploy.ps1 remove-data <key> -Env <env>` (a dry run)
and `-Yes` (archive, verify, remove, then the record in `workspace.json`), encrypted with `ARCHIVE_KEY`
from `secrets.env`, which it writes there the first time. Before the volumes go, the passwords its data needs (its database passwords and
generated secrets) are copied from the host into `secrets.env` as `<ENV>__<NAME>`, never printed;
afterwards its stored secrets and its stack folder on the host are removed too. Its bucket goes into the
same archive (copied with rclone, read back with the volumes) and is then emptied and deleted, only when
it still holds exactly what was archived and the store no longer lists it; a bucket the platform or
another module still uses is refused. Its Cerberus entity is retired by Cerberus at each environment's next
install (the record reaches it as `CERBERUS_RETIRED_ENTITIES`): deleted when it holds no billing records,
otherwise kept with them, its channels cleared, and reported for the owner to reconcile.

`apply --remove-keys` never deletes the passwords its data needs (the record's `storeSecrets`, under any
prefix): a pinned one lives only in `secrets.env`. Its other keys go with
`keys --key <key>` (read-only: each `KEY` line, each `KEPT` password, each environment still `WAITING`,
then `READY`, `NOT READY` or `NOTHING to remove`) and `keys --key <key> --confirm <key>`, which refuses
while any environment with a target is not yet `host cleaned` (and `bucket removed` when it had a
bucket), removes the listed lines, and ticks the line in `TO_DO.md`. `ARCHIVE_KEY` is never one of them.

## Bringing a removed product's data back, underneath

The archive is the way back. On the host that holds it (`hosts.<env>` in the record names the folder,
under `BACKUP_DIR/removed`), as root:

1. **The key file:** `ARCHIVE_KEY` from `secrets.env` into a file only root can read, sent for the run
   and removed after (as `remove-data.ps1` does).
2. **A volume:** `RD_ARCHIVE_ROOT=<the folder holding the archive> bash remove-data.sh restore <archive dir> <keyfile> <volume> <new volume>`.
   `<volume>` is the name in `MANIFEST` (the `platform.json` name); `<new volume>` is the host name to
   create, used as given. It checks `SHA256SUMS` first, refuses a volume that exists and is not empty,
   and compares the restored file count and bytes with `MANIFEST` (`RESTORED <volume> into <new> (files
   <n> bytes <b>)`).
   - **To look only:** any new name, then a throwaway container on it. A database keeps the password it
     was made with: the kept `<ENV>__<NAME>` line in `secrets.env` (its `storeSecrets` name).
   - **To bring the product back:** its folder from history (`git checkout <lastCommit> -- <folder>`,
     plus `Cerberus/rates.d/<key>.json` if it had one), its line back in `workspace.json` `modules` and
     in the other modules' pairs the removal took out (its `TO_DO.md` section lists them). Restore each
     volume under its own host name (`<project>-<name>`, the `MANIFEST` host name) **before** the install,
     which would otherwise create it empty. The install then reads the kept `<ENV>__<NAME>` password
     (`apply_env_overrides`: it replaces `<NAME>` for that environment, and a pinned value is used as it
     is), so the restored database opens with it. Keys removed with `keys` are entered again. Its
     record in `removedModules` may stay: a module registered again is never retired by Cerberus.
3. **A bucket:** `restore` with the bucket's name (`bucket <name>` in `MANIFEST`) brings its objects back
   as files in a new volume. Then rclone copies them into the store, with the same rclone settings as
   the host step (remote `src`; on a provider this environment's `S3_*`; for the built-in store the pair
   in `<home>/<project>/storage/.env`, on `<project>-shared`, at `http://storage-s3:8333`):
   `docker run --rm --network <project>-shared --env-file <rclone env> -v <new volume>:/data:ro rclone/rclone:1.68.2 copy /data src:<bucket>`,
   then `rclone size src:<bucket>` against `MANIFEST`, then `docker volume rm <new volume>`. For the
   built-in store, a bucket brought back with its product is listed again by the install
   (`STORAGE_BUCKETS`).

A restore never changes the archive. Neither restore step is a `deploy.ps1` command: Claude runs them
on the host when asked (USER_GUIDE chapter 15).

## A second site, underneath

- **`devsite sync`** pulls the repo (`--ff-only`; it never merges or overwrites your changes), the
  Claude config and the latest bundle. A `sync` or `pull` that cannot fast-forward reports `WARN`.
- **`/commit-session`**, anywhere in the workspace, commits the one repo once, pushes, merges into
  `main` and cleans up the branch. In `~\.claude` (the **Commands** shortcut opens it) it saves a
  changed Claude command or skill.
- **`devsite publish`** after resealing the secrets or changing an untracked root file (the last
  publish wins).
- **Both sites deploy to the same `:alpha` tag**, and a server picks up whichever image was pushed
  last. `/make-it-so` step 0 refuses to build when the code is missing commits already on `main`
  ("HEAD is missing N commit(s)"); run `git merge origin/main`, resolve any conflicts, then deploy.
- **The router's externally built assets** it serves are optional: where their sources are
  missing, the committed copies are used, and the report says so (optional pairs in the module's
  `.deploy-assets` manifest).
- Every devsite command and message: the [devsite reference](reference/DEVSITE_REFERENCE.md#troubleshooting).
