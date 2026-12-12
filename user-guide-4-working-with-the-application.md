## 4. Working with the application

**For:** a developer building the product on a project, or joining one that is already running.
**At the end** you know the method, the daily loop, the commands, and the habits that keep it
working: one developer, one desktop, one conversation at a time.

### 4.1 The method in short

A project is built by one developer in **Visual Studio Code**, with all of the work going through
**Claude Code** (the VS Code extension). Development is a conversation: you open a module's
folder, start a Claude session and say what you want in plain English (a feature, a fix, an
audit, a deploy). Claude reads the project's rules and notes, makes the change, tests it and
reports back. You review the result and decide what happens next.

Two kinds of written instruction keep that conversation consistent from session to session:

- **Rules** Claude reads automatically at the start of every session: your global `CLAUDE.md`,
  the project's root `CLAUDE.md`, the module's own `CLAUDE.md`, and a persistent memory per
  project.
- **Commands**: slash commands such as `/make-it-so`, `/commit-session` and `/audit-codebase`,
  each a written procedure for a repetitive job.

The platform modules (router, Support, Cerberus, mail, Installer) already work. Your job is the
**Product** module, the service at `app.nxframework.com`, plus whatever configuration the
platform needs for it.

### 4.2 Workstation and tools

A modest machine is enough. The heavy part (reading thousands of files and reasoning about them)
runs in Claude's cloud; locally the machine edits files, runs tests, builds Docker images and
runs the whole platform.

| Item | Guidance |
|---|---|
| Operating system | Windows 11 (Docker Engine inside WSL 2) or Linux (Docker Engine) |
| Memory | 16 GB works, 32 GB is comfortable: a local install runs every platform container at once |
| Disk | Leave **30 GB or more** free where Docker keeps its images (on Windows, the WSL disk on `C:` by default). Every module image is several hundred MB |
| Network | A stable connection; image pushes to GHCR are the largest transfers |

| Tool | What it's used for |
|---|---|
| **VS Code** | The only editor. One window per module folder (each has its own `CLAUDE.md`), or the workspace root when a change spans modules |
| **Claude Code (VS Code extension)** | All design, coding, testing, auditing and deploying, in a side panel next to the code |
| **Claude Code CLI** (`claude`) | Headless runs only, such as `claude -p /code-review max --fix` |
| **Docker Engine** (inside WSL 2 on Windows) | Builds every image, and runs the whole platform locally. Docker Desktop is not needed |
| **Git + GitHub CLI** | The project is ONE private repo, `github.com/NXOrganization/nxframework`, with every module as a folder. `gh` handles sign-in and repo creation |
| **GHCR** (`ghcr.io/nxproject/nxframework_<module>`) | The image registry. Servers pull from it |
| **Node.js** | Runs tests and tooling locally. Each image pins its own Node version in its Dockerfile, so what runs in production is set by the Dockerfile, not by your machine |
| **Chrome + Claude in Chrome** | Lets Claude click through the running app itself, locally or on a server ([2.5](user-guide-2-setting-up-your-project.md#_25-run-it-on-this-machine), step 6) |

On Windows, `setenv.bat` checks for and installs all of them (Chrome optional), plus the Claude
Code extension; on Linux, `setenv.sh` does the same and adds PowerShell 7 (`pwsh`), which the
deploy scripts need there ([chapter 1](user-guide-1-getting-the-framework.md)). `clone.bat` itself only checks Git and the
GitHub CLI; `devsite.bat` installs its own set.

Know from day one:

- **Watch Docker's disk use.** Run `docker system df` now and then, and prune old images and
  build cache before the disk fills.
- **Build stamps are in UTC**, so a stamp may look hours off the wall clock.
- **The machine holds the project's secrets.** `Installer\secrets.env` sits on disk in plain
  text because `install.bat` reads it. Keep the machine physically secure, and keep the data
  synthetic: no real customer data ever lives on a development box.

### 4.3 What Claude knows when a session starts

Claude starts every session with no memory of earlier conversations, except what is written
down. The method works because the important things **are** written down, in layers Claude loads
automatically:

| Layer | Where | What it holds |
|---|---|---|
| Global rules | `%USERPROFILE%\.claude\CLAUDE.md` | Your rules for every project. Example: secrets live only in `Installer\secrets.env` |
| Project rules | `<root>\CLAUDE.md` | The project-wide rules: modules, identity from `workspace.json`, what never to touch |
| Module rules | `<root>\<Module>\CLAUDE.md` | That module's numbered rules: deploy, version stamp, audit commands, error-handling posture, compliance gates. Loaded with the root file when you open the module folder |
| Project memory | `%USERPROFILE%\.claude\projects\<project>\memory\` | Facts Claude learned and saved: decisions, corrections, where a thread stands. `MEMORY.md` is the index it loads each session |
| Commands | `%USERPROFILE%\.claude\commands\*.md` | The slash commands ([4.7](#_47-commands)), merge-installed from the project's `claude_commands/` |
| Skills | `%USERPROFILE%\.claude\skills\` | Larger capabilities, such as `document-codebase` and `document-docx` (from `claude_skills/`) |
| Maintainer docs | `<Module>\_my_stuff\generated_docs\` | Each module's architecture, business rules, data model, operations and ADRs |
| Playbooks | `<Module>\_my_stuff\documentation\*.md` | Long-form designs and staged plans for big work ([4.8](#_48-large-work-playbooks-and-stages)). Claude reads one when you name it |
| Handoffs | `<root>\_handoffs\INDEX.md` | Open requests between modules. Each module's session scans it at the start |

`TO_DO.md` at the root lists every manual step still open (provider accounts, DNS, compliance
paperwork). Ask Claude to check it when you start a work block.

### 4.4 How a rule gets made

Rules are written when something goes wrong, not ahead of time:

1. Claude does something you don't want, such as adding a `catch` that hides an error, or showing
   `$0` where data is simply missing.
2. You correct it in the conversation.
3. If the mistake could happen again, make the correction durable:
   - a rule that **every module** (or every app, every billed module, …) must follow goes in the
     **knowledge base**: a file in `knowledge\` and a row in `knowledge\INDEX.md`
     ([3.6](user-guide-3-creating-the-application.md#_36-build-it-with-new-module)). New modules get it from `/new-module`; for an existing
     module, ask in its session to "apply knowledge/<rule>.md";
   - a **module-wide rule** goes in that module's `CLAUDE.md`, as a numbered rule with its reason;
   - a **fact or preference** goes in memory: say "remember that …" and Claude writes a memory
     file;
   - a **repeated multi-step chore** becomes a command ([4.7](#_47-commands)).

The rules the framework ships already encode many lessons (catch posture, missing-data banners,
calculation transparency, never weakening a control). When a rule seems odd, find out what it was
preventing before you delete it: `git log -S "<phrase>" -- CLAUDE.md`.

### 4.5 Talking to Claude

Treat Claude as a capable colleague who knows the codebase very well and the history only as far
as it is written down.

- **Describe the outcome, not the edits.** "When an order has no ship date, the Orders page must
  show a 'Not yet entered' banner instead of a blank" works better than naming files. Claude finds
  the files, and the module rules make it apply the fix to every file of the same class.
- **For anything large, ask for the plan first.** Use plan mode, or say "plan this, don't change
  anything yet." Correct the plan before any code is written: fixing a plan costs little;
  unpicking a 40-file change costs a lot.
- **Ask for evidence, not assurances.** "Show me the test output", "drive it in the browser and
  show me", "which line proves that?" The audit rules already require a fix to be re-run before it
  is called `Fixed`. Hold Claude to that.
- **Interrupt early.** If Claude heads the wrong way, stop it (Esc in the panel) and redirect.
- **Answer its questions properly.** When Claude asks you to choose, it has reached a real
  decision the code and rules can't settle: scope, policy, or something hard to undo. Your answer
  is the decision; if it should hold in future sessions, have it saved to memory.
- **You own the result.** Review the diff (`git diff`, or the Source Control view) before anything
  is merged. `/commit-session` stages everything, so check `git status` for stray files first.

### 4.6 The daily loop

1. **Open the module** in VS Code (usually `Product`) and start a new Claude session. Claude
   reports any open handoffs addressed to this module.
2. **Describe the change.** Point Claude at the last session's notes if work is pending.
3. **Claude plans, edits and tests.** It runs the module's checks: `npm test` and any linters the
   module defines, such as a catch-posture lint.
4. **Verify in the running app.** For anything a user can see, Claude builds the working tree and
   runs it on the local platform (`/install alpha --local-build`, then
   `https://app.nxframework.localhost`), signs in through the real login with a TOTP code, reads
   any email in Mailpit at `http://localhost:8025`, and clicks through the feature. It reports
   PASS or FAIL per check.
5. **Review.** For a normal change, `/code-review` on the diff. For a sweep, one of the audit
   commands ([4.7](#_47-commands)).
6. **Deploy** with `/make-it-so`. It refuses to build from a branch that is missing commits on
   `main` that touch this module, injects the build identity, builds the image and pushes
   `git-<sha>` and `:alpha` to GHCR.
7. **Confirm it's live.** On a server, Watchtower pulls the new tag within its interval
   (`UPDATE_INTERVAL`; [5.3](user-guide-5-operations.md#_53-watchtower-image-auto-updates)). Check the module's `/health`
   route: `build.commit` must equal `git rev-parse --short HEAD`. Pushed is not the same as
   running.
8. **Keep or discard.** `/commit-session` commits, pushes, merges the session branch into `main`,
   pushes and prunes the branch. `/abandon-session` deletes the branch locally and on origin
   without merging; it is hard to reverse and never touches `main`. If the branch holds a framework
   update, it stops and asks first ([2.14](user-guide-2-setting-up-your-project.md#_214-framework-updates)).

**Deploying and merging are separate on purpose.** `/make-it-so` ships whatever the session
branch holds to `:alpha`, so you can try it on a server before it reaches `main`. `:alpha` is
last-push-wins, which is why `/make-it-so` refuses stale code: building from an old branch would
silently roll alpha back.

At the end of a set of changes, update the documentation the change affects: the module's
`_my_stuff/generated_docs/` (`/document-codebase` refreshes it). The module rules require it, and
Claude does it when asked.

### 4.7 Commands

The commands live in `%USERPROFILE%\.claude\commands\` (merge-installed from the project's
`claude_commands/`), so they work in every module. Type `/` in the Claude panel to see them.

| You want to… | Run | Notes |
|---|---|---|
| Keep the session's work | `/commit-session` | Commit, push, merge to `main`, prune the branch |
| Throw the session's work away | `/abandon-session` | Hard to reverse. Never touches `main`. Stops and asks when the branch holds a framework update |
| Put the current code on alpha | `/make-it-so` | One module. Confirm the stamp afterwards |
| Move a tested version to beta or production | `/promote <module\|all> beta\|prod` | Same image, nothing rebuilt; asks before moving. `--from git-<sha>` rolls back |
| Run the whole platform on this machine | `/install alpha --local-build` | Builds every image from your folders. Test data only |
| Set or change where an environment runs | `/target <env> <provider>` | This machine (`local`), DigitalOcean, AWS, Azure, Google Cloud or a Linux box. Edits configuration; never installs |
| Keep several sets of settings and choose one | `/use-secrets [<name> \| new <name> \| show <name> \| base]` | Profiles inside `secrets.env` (admins, security officers, targets…); takes effect on each environment's next `/install` ([4.10](#_410-environments-deploys-and-secrets)) |
| Leave a module out of an environment, keeping its data | `/disable-module <key\|imaging> [alpha\|beta\|production\|all]` | Edits `secrets.env` only; the next `/install` removes its containers, hosts, landing card, watch and backup, and keeps its volumes, bucket and secrets ([4.11](#_411-working-across-modules)) |
| Bring a switched-off module back | `/enable-module <key\|imaging> [alpha\|beta\|production\|all]` | The next `/install` starts it on the data it kept |
| Bring in a product that exists elsewhere, with its history | `/import-module <source> <Folder>` | Renames the old identity through a map you confirm, drafts its registration (`converting`), writes a conversion report; `gate <Folder>` later makes it `active` ([3.8](user-guide-3-creating-the-application.md#_38-more-than-one-product)) |
| Take the framework's later changes | `/framework-update` | A git merge rewritten with your names; shows the plan and the result, commits only on your OK, on the current branch: run it only on work you will keep, and `/commit-session` right after ([2.14](user-guide-2-setting-up-your-project.md#_214-framework-updates)) |
| Change server configuration, add a stack or a secret | `/review-install`, then `/install <env>` | `install.bat` is the source of truth for every server. Recreates every stack and keeps data volumes. Checks first that the published images hold your latest code ([5.2](user-guide-5-operations.md#_52-installing-and-reconfiguring)) |
| Reconfigure one stack | `/install reconfig <stack> [env]` | Regenerates its environment file from `secrets.env` |
| Show a local install to someone elsewhere | `/share [product [<label>]\|support\|cerberus\|<module key>]` · `/share site [<module> …]` · `/share stop [site\|<module>\|all]` · `/share status` | Local target only. Shows a Cloudflare link and the share's sign-in code (typed in place of the authenticator code); product by default, one of its extra hosts with `/share product <label>`, or another product by its module key. With several products, `/share site …` shares the landing page and the products you pick, each card linking to its share. Test data only ([Sharing a local install](user-guide-5-operations.md#sharing-a-local-install)) |
| Sweep a whole module for bugs | `/audit-codebase` | Multi-agent; each finding verified by a skeptic, then fixed. Writes an HTML report to the module's `_my_stuff` |
| Check every inbound endpoint | `/audit-api` | Validation, sanitization and rate limiting per endpoint, with a matrix report |
| Check database indexes | `/audit-db` | Report only |
| Check shipped dependencies | `/audit-npm` | `npm audit --omit=dev`, in-range fixes only |
| Prove the live app works | `/audit-end-to-end` | Drives the real site, fixes, reviews, deploys and re-verifies until clean |
| Start a new module | `/new-module <name> app` or `headless` | Waits for your sign-off on `functionality.txt` first ([3.6](user-guide-3-creating-the-application.md#_36-build-it-with-new-module)) |
| Refresh the architecture diagram | `/update-arch` | Re-verifies every cross-module edge from source |
| Answer the handoffs waiting on you (or say "handle handoffs") | `/handle-handoffs [recipient …]` | Reads every thread addressed to this module (or, at the root, the whole workspace), decides each ask with reasons (asks you only for real decisions), does small work or plans larger work, writes the reply and its `INDEX.md` row |
| Finish this module's open handoffs | `/complete-handoffs` | The threads you started. Can run under `/loop` until the mailbox is clear |

**Other tools in the same panel:**

- **Module phrases.** Some jobs are defined in a module's `CLAUDE.md` as words rather than files,
  for example "audit codebase", "audit end to end", "audit npm" and "audit api". Each module's
  version names its own focus (money-safety in Cerberus, the PHI-free sink in Support, relay
  safety in mail).
- **Built-in and installed skills.** `/code-review` (with an effort level; `max` is costly, so keep
  it for when a rule asks for it), `/document-codebase` (writes or refreshes
  `_my_stuff/generated_docs/`), `/document-docx` (builds a Word document from them), `/loop`
  (repeat a command on an interval), `/simplify` and `/security-review`.

**Writing your own command.** When you catch yourself typing the same multi-step instruction a
third time, make it a command: a Markdown file in the project's `claude_commands\` with a
`description:` line in its front matter, then the procedure in numbered steps, the guardrails and
what to report. Use the existing files as models: `make-it-so.md` shows a shell block that must
run exactly as written; `complete-handoffs.md` shows a command that loops. Copy it to
`%USERPROFILE%\.claude\commands\` (or rerun the merge-install) and commit it with the project.

### 4.8 Large work: playbooks and stages

A change too big for one conversation gets a **playbook**: a design document in the module's
`_my_stuff/documentation/`, written with Claude before any code. It states the goal, the rules,
the risks and the stages. A companion stage log records what each stage did.

Each stage then runs in a **fresh Claude session**, started with one sentence, for example:

> Run stage **S4** per `_my_stuff/documentation/ORDERS_PLAYBOOK.md`.

Fresh sessions keep each stage's context clean and its token cost measurable (record `/cost` per
stage in the log if you track it). Long sessions are summarised automatically when the context
fills, which is fine for continuing a task; for a new stage, a clean start that reads the playbook
is more reliable than a summary.

Playbooks are also where the "why" lives. Before changing something a playbook governs, have
Claude read the playbook first.

### 4.9 Testing and verification

**A fix is proven, not asserted.**

- **Unit and lint checks** run in every session (`npm test` and the module's linters).
- **Live local testing.** The local platform ([2.5](user-guide-2-setting-up-your-project.md#_25-run-it-on-this-machine)) is a full copy of
  every service on your machine. Claude signs in through the real login and drives the feature
  through its real controls, using Claude in Chrome when connected. Any acceptance scripts you
  keep become the regression suite; make each print PASS or FAIL per check and exit non-zero on
  failure.
- **Audit fixes** are marked `Fixed` only after the failure scenario has been re-run and no longer
  fires. Otherwise they are `Fixed (unverified)`.
- **The kits have their own tests**: `node --test kits/ui_default/tests`, `node --test kits/doc-kit/tests`
  (and `npm ci && npm test` in `kits/doc-kit/server/` and in `kits/espanso-kit/`; `npm ci` in
  `kits/docboard-kit/thumbs/` before the docboard tests, whose thumbnail tests are skipped without it),
  `node --test kits/mcp-kit/tests`, `node --test kits/docboard-kit/tests` and
  `node --test kits/service-kit/tests`. Each app also has drift tests that fail when its copy of a kit
  file differs from the kit, `check-help`, which fails while any field or button has no help, and
  `check-no-card-fields`, which fails if a screen asks for a card number, expiry or security code
  (cards are entered only on Stripe's pages or in its own fields).
  Change a kit in the kit folder, run its tests, then re-copy it into the apps; never edit an app's
  copy. `/audit-codebase` run from inside a kit folder audits just that kit.
- **On a server**, `/audit-end-to-end` clicks through the deployed site the same way.

Never relaxed: **synthetic data only** on a development box; nothing from a local install is
pushed anywhere; reset a local stack and reseed rather than "fixing" its data by hand.

### 4.10 Environments, deploys and secrets

| Tier | Typical target | Image tag | Data |
|---|---|---|---|
| Build | your workstation | `git-<sha>` (immutable; the rollback target) | the build machine is not an environment |
| **alpha** | `local`: this machine, at `nxframework.localhost` | `:alpha` | synthetic only |
| beta | a Linux host (DigitalOcean, AWS, Azure, Google Cloud or your own box) | `:beta` | synthetic only; the gate before production |
| production | a Linux host on AWS, Azure or Google Cloud (with a signed BAA if you hold PHI) | `:prod` | real data |

- **Targets are per environment and can change at any time** (`/target`;
  [5.1](user-guide-5-operations.md#_51-targets-and-cloud-providers)).
- **`install.bat`** generates every stack's compose file and environment file, creates every
  volume and registers every app container with the one shared Watchtower
  ([5.3](user-guide-5-operations.md#_53-watchtower-image-auto-updates)). Rerunning it is the recovery procedure: it is
  idempotent and keeps data. `/make-it-so` can't deploy Installer changes; those go through
  `/install`. The reverse holds too: `/install` never puts new module code on a server. It
  runs the published images, and checks first that they hold your folders' last commits
  ([5.2](user-guide-5-operations.md#_52-installing-and-reconfiguring)).
- **`Installer\secrets.env` is the single source of configuration and secrets.** It is never
  committed; `secrets.env.template` lists every key, names and comments only. One file serves all
  environments: `ALPHA_…`, `BETA_…` and `PROD_…` keys exist where values differ by name (such as
  `PROD_TARGET`, `PROD_DOMAIN`), and any other key can be overridden for one environment as
  `<ENV>__<KEY>` (double underscore), for example `PROD__S3_ENDPOINT` or
  `ALPHA__CRB_NXFRAMEWORK_STRIPE_KEY`. `install.bat` is the only thing that turns it into each
  stack's environment file (`app.env`; on the host it is `~/<stack>/.env`, plus `mail.env` for the
  router's mailer and `smtp.env` for `mail-smtp`).
- **Several sets of settings: profiles.** The same file can hold whole alternative sets — a demo
  with its own admin, security officers and targets, a second client, a training copy — as
  **profiles** (`PROFILE_<NAME>__<KEY>` lines, or `PROFILE_<NAME>__<ENV>__<KEY>` for one
  environment). `ACTIVE_PROFILE` picks the one the next install uses; a profile's lines win over
  everything else, and a key it leaves out comes from the base. **`/use-secrets`** lists the
  profiles, creates one (`new demo from base`), shows one, changes its non-secret values and makes
  one active, showing what will change first. It never prints a secret and never installs: each
  environment switches on its next `/install`, which says which profile it deploys, and only that
  profile's lines travel to the host. It refuses a switch that would change a database password or
  an encryption key on a host that already holds that data.
- **Never** create a second secrets file, commit one, or paste a secret value into a chat or a
  handoff. A new key goes into `Installer\secrets.env.template` (name and comment only), then
  `/review-install`. To share secrets with a second site, seal and publish them
  ([1.4](user-guide-1-getting-the-framework.md#owner-prepare-a-new-site)).
- **Blocking countries (optional).** If your counsel tells you not to serve some countries (export
  controls, sanctions), list their ISO two-letter codes in `BLOCK_COUNTRIES` in `secrets.env`
  (for example `BLOCK_COUNTRIES=AA,BB`; `<ENV>__BLOCK_COUNTRIES` for one environment) and run
  `/install <env>`. The router then answers visitors from those countries with **451 Unavailable
  For Legal Reasons** on every site, while `/legal/` and `/.well-known/` stay readable by
  everyone. Empty (the default) blocks nobody; the framework names no countries.
  - The country comes from Cloudflare's `CF-IPCountry` header, so it works only for traffic
    through Cloudflare (every server site; a local install has no country and is never blocked).
    For a block nobody can step around, also add a Cloudflare WAF rule (Security → WAF →
    Custom rules: *Country is in* your list → Block).
  - Never list a country your own servers, Stripe or another service calls you from: Stripe's
    webhooks and a product's error reports would get 451 too.
  - A typo (anything but two letters or a letter and a digit) stops `/install` before it changes
    anything. Check on the server: `curl -sk -o /dev/null -w '%{http_code}' -H 'CF-IPCountry: AA'
    --resolve <domain>:443:127.0.0.1 https://<domain>/` answers `451` for a listed code.
- **App downloads (optional).** `APPS_DOWNLOADS=on` in `secrets.env` (`<ENV>__APPS_DOWNLOADS`
  for one environment), then `/install <env>`, opens `https://apps.<domain>/<name>`: the router
  serves `<name>.apk` from the `apps-downloads` volume as an Android app download (the phone app
  is `/phone`, [The phone app](user-guide-3-creating-the-application.md#the-phone-app)). The certificate then covers `apps.<domain>` too,
  so its DNS must point at the server first (the wildcard record does). Empty or `off` (the
  default) means no such site; anything else stops `/install`. The router reads the volume
  read-only; you put files in with a throwaway container (the app's README shows how).
- **`:latest` is retired.** Nothing creates or pushes it.
- **Don't build with `--no-cache` by habit.** It changes the digest of an unchanged dependency
  layer and forces every server into a full re-pull.
- **Backups:** [5.4](user-guide-5-operations.md#_54-backups). Set them up before production holds anything you can't
  recreate.

### 4.11 Working across modules

**One repository, one module per session.** Every module is a folder of the one repo. Open the
module you are changing in its own VS Code window, so its `CLAUDE.md` is loaded and its session
stays focused. When one module needs something from another (the Product needs a new Cerberus
price, say), don't edit across folders from the wrong session. Post a **handoff**: a dated
Markdown file in `_handoffs\` plus a row in `_handoffs\INDEX.md`
(`_handoffs/README.md` has the format). The other module's session picks
it up at its next start with `/handle-handoffs` (or the words "handle handoffs"): it decides each ask,
does or plans the work and posts the reply. `/complete-handoffs` drives the threads you started to
completion.

**Platform-wide changes** (a new module, a new configuration key, a new subdomain) go through
`/new-module`, `/review-install`, `/install` and `/update-arch`, in that order.

**A module that registers itself.** A module can instead carry a `platform.json` in its folder
(its key, `converting` or `active`, its containers, volumes and bucket) and a compose template,
`deploy/compose.yaml`, written with the platform's placeholders. Then nothing is added to
`install.bat` by hand: `/install` compiles the file on your machine (Node.js is needed then),
stops on a mistake with the file and the key named, and installs the module as its own stack.
A `converting` module runs on alpha only, so you can bring a product over while beta and
production stay as they are; set it to `active` when it is ready. Check the files without
installing: `node Installer/platform-modules.mjs --root . --check`.
**Switching one off for a while:** `/disable-module <key> beta` (or `alpha`, `production`, `all`)
leaves it out of that environment's next `/install`: its containers are stopped and removed, the
router stops serving its hosts, its landing card goes, and Watchtower and the backup stop covering
it. Its volumes, bucket, secrets and folders stay, so `/enable-module <key> beta` and the next
`/install` bring it back as it was. Modules that call it keep running, but their calls to it fail
while it is off; the command lists them before you confirm. The same commands switch `imaging`
(`<ENV>__IMAGING=off` / `on`). The core modules and the product cannot be switched off; removing a
product for good is the planned `/remove-product` (not built yet). The format and the
placeholders: knowledge/platform-registration.md.
Its hosts accept request bodies up to 10 MB; a module that takes larger uploads sets `"maxBodyMb"`
(up to 200) to at least its app's own limit, or a bigger upload is refused by the router before the
app sees it.
The same file gives the module its own database (`"database": "postgres"` or `"mongo"`, in its
own stack; a MongoDB is a one-node replica set, so the module can use transactions, and the
installer adds that to the module's compose itself. The module's app signs in to its MongoDB
as its own application user, not as root: it can read, write, create and drop its databases
(its tenants' too) but cannot manage users or the server, and the root password stays out of
the app's env file, in a `.db.env` beside it that only the database container reads. If an
install stops because the module's `<key>-db-data` volume holds another database engine's files
(the module changed from MariaDB to MongoDB, say), export what you need from it, move it aside or
remove it, and install again; the installer never deletes it:
Its database). A MongoDB module can also
list collections that must never change (`"appendOnly"`): their rows are chained by hash so that a
change is detected within the hour and reaches Support's security desk as a `ledger-integrity` alert; Support
keeps each chain's anchors and prune records and lists them under **Chains**
([Service calls](kits/service-calls.md#append-only-records-tamper-evidence)). A collection that
already holds rows starts its chain after them, leaving them as they are and not covered. A module that sends mail (a new tenant Owner's setup link, alerts) says `"mail": true`: its env
file then gets the same `EMAIL_*` settings Support and the product get. On this machine that is
always Mailpit, with the local certificate authority the module must trust for the mail
connection (`EMAIL_TLS_CA_B64`), so a module can create tenants in a local install. On a server it
is your mail provider, or the `mail-smtp` bridge with the module's own login when you add its key
to `MAIL_SMTP_APPS` (only if nothing it mails can carry health or legal case content: the bridge
has no BAA). Read it the way Support's mailer does
(Its mail). A module that Cerberus bills says
`"cerberusEntity": { "receiver": "/api/accounting/events" }` (the path its app takes Cerberus's
events on). Each install then registers it in Cerberus under its key, with an internal address
(`http://<key>-app:<port><path>`, no public route needed), whether or not the module runs yet.
It needs no billing secret in `secrets.env`: the two signed pairs between the module and Cerberus are
its only credential, and the installer adds them. If Cerberus is not up yet, the install says so and
the next install registers it (Its Cerberus entity).
A module you registered in Cerberus by hand before this moves to the key at its next
`/framework-update`. Add `"tenants": true` when Cerberus should also create and retire the module's tenants.
A platform owner (`ADMIN_USER`, or one listed in `ADMIN_OWNERS`) then finds the module on the Cerberus
console's **Module tenants** page:
- **Create** takes a name, an optional billing client and the founding Owner (email, first and last
  name). The module makes the tenant and sends the Owner its setup email.
- **Retire** asks for your current authenticator code.
- If the module refuses (an email already in use, say), its reason is shown as it sent it.
- If the module is down, or its answer cannot be verified, the tenant stays **pending**. **Retry** sends
  the same request, so the tenant is never made twice.

The module answers two signed routes for this, and takes Cerberus's events at its receiver path. The
service kit gives it all three (`kits/service-kit/platformTenants.js`), and `/new-module` wires them:
the module writes only its own site creation, teardown and audit
(Its Cerberus entity).

A module whose partners call it with API keys declares them too:
`"keys": { "prefix": "acme_live_", "bindings": ["tenant", "vendor"], "scopes": ["orders.read"] }`.
Add `"scopeMode": "one"` when each key carries exactly one of those scopes (the module then reads
`scope` as one word, not a list). An owner then issues and revokes those keys on Cerberus's
**Module keys** page:
- **Issue** asks for a name, what the key is bound to (one tenant, one vendor lane, or the whole
  platform when the module allows it), its scopes and an optional expiry date. It also asks for your
  current authenticator code.
- **The key is shown once.** Copy it then: Cerberus keeps only its first characters and a fingerprint,
  and sends the module what it needs to check it.
- **Revoke** stops a key once the module applies it. A revoked key is never issued again.
- **Keys the module made or revoked itself** appear on the same page, marked as the module's.

The module checks a key with the service kit (`kits/service-kit/platformKeys.js`, wired by
`/new-module`). It keeps its own copy of the keys' records (never the keys), so a key keeps working
while Cerberus is down. Once a day it compares its copy with Cerberus's; a key Cerberus no longer lists
keeps working and is reported to Support, and only a revoke stops it.

A module can also keep some of its configuration in Cerberus (its webhooks, its partners, its
thresholds), so an owner edits it on Cerberus's console with a record of every change. It lists the
kinds in `"cerberusConfig"` beside its `cerberusEntity`, each with the shape of one item:
`[ { "kind": "webhooks", "event": "webhook", "id": "name", "ops": ["set", "status", "removed"],
"schema": { … } } ]`
(Its configuration in Cerberus).
The owner then finds the module on the **Module configuration** page:
- Pick the module and the kind. The page lists the items and makes the form from the kind's shape.
- **Save** makes a new version. **History** shows every version: who changed what, and when, or
  "the module" for a change it made itself.
- **Status** and **Remove** appear when the kind allows them.
- **A secret field** (a signing secret, say) is write-only. Once saved it is never shown again; leave
  it blank on an edit to keep it. Cerberus keeps it, and sends it to the module, only sealed for that
  module. If you rotate the module's Cerberus pair, enter the secret again.
- If someone else changed the item since you opened it, the save is refused; reload and save again.

The module applies the changes with the service kit (`kits/service-kit/platformConfig.js`, wired by
`/new-module`). Like its keys, it keeps its own copy, so it works while Cerberus is down, and
compares it with Cerberus's once a day.

The same file also gives the module a Redis cache (`"redis": true`), its secrets (ones you enter in `secrets.env`, and
ones the installer generates and keeps) and its signed calls to and from Support, Cerberus, the
product or another module (`"secrets"`). The installer writes all of it into the module's env
file. Its `subdomains` give it its own hosts (`<label>.<your domain>`, with the same protections
as the product's: certificate, maintenance page while it is down, country block, legal pages), and
`landing` its card on the landing page once it is `active`. Add a DNS record for each new host
before the install, as for any platform name; the router needs no change. Change one module's
settings without a full install: `/install reconfig <key>` (for a MongoDB module installed before
its application user existed, run one full `/install` first; reconfig says so). Its `support` key gives it its row in
Support (its errors land there, its signed calls are accepted, and Support's dead-man polls its
health unless `"monitor": false`), and `autofix` lets the autofix runner work on it (off unless
`"enabled": true`; `protected` names paths it must never edit). devsite (`devsite list`) and the
image check pick it up too, so registering a module changes no framework file: `/new-module`
writes these files for you. A module that bills its tenants still adds its Cerberus side by hand
for now (knowledge/platform-registration.md).

### 4.12 A second site day to day

Set-up is in [1.4](user-guide-1-getting-the-framework.md#_14-devsite-a-second-development-site).

| When | Do |
|---|---|
| Start of day | `devsite sync`: pulls the repo (`--ff-only`; it never merges or overwrites your changes), the Claude config and the latest bundle |
| Finish a piece of work | `/commit-session` anywhere in the workspace. It commits the one repo once, pushes, merges into `main` and cleans up the branch |
| Deploy a new version | `/make-it-so` in that module |
| Changed a Claude command or skill | `/commit-session` in `~\.claude` (the **Commands** shortcut opens it) |
| Resealed the secrets, or changed an untracked root file | `devsite publish` (the last publish wins) |

**Both sites deploy to the same `:alpha` tag**, and a server picks up whichever image was pushed
last. So always pull `main` before deploying and merge promptly, so the other site never builds
from stale code. `/make-it-so` enforces it: its step 0 refuses to build when your code is missing
commits already on `main` ("HEAD is missing N commit(s)"); run `git merge origin/main`, resolve any
conflicts, then deploy. For the router, externally built assets it serves are optional: where their
sources are missing, the committed copies are used, and the report says so.

A `sync` or `pull` that cannot fast-forward reports `WARN`; resolve it in VS Code. Every other
message is in the [devsite troubleshooting table](reference/DEVSITE_REFERENCE.md#troubleshooting).

Handing the project to another organization for good is a different job:
[1.5](user-guide-1-getting-the-framework.md#_15-fork-another-organization-takes-ownership).

### 4.13 Things that bite

| Trap | What to know |
|---|---|
| Identity is data | The name, slug, domain, GitHub owner and image prefix come from `workspace.json`. Never hard-code them in a new file |
| `_my_stuff/` | Notes, playbooks, audits and generated docs. Committed to git but **never** in a Docker image (dockerignored). Don't add it to a `COPY` |
| "Fixing" an error by hiding it | A `catch` may hide an error from the user, never from telemetry. Every non-trivial catch carries a posture marker (`fail-closed`, `fail-open`, `surface`, `degrade`, `best-effort`) and reports through `reportHandled`. Don't accept a fix that only silences a symptom |
| Weakening a control | Never weaken a HIPAA/CMIA, authorization, tenancy or money-safety check to make an error go away. Treat it as a critical bug |
| Missing data shown as zero | Absent input gets a "not yet entered" message, never `$0`, `NaN` or a blank. Every computed figure discloses what fed it |
| Personal data in errors | Error reports are scrubbed before they leave a module and again at Support. Never put personal data in an error message, an id field or a URL path |
| Money in the product | The product never holds a Stripe key or moves money. It pushes billable events to Cerberus |
| Line endings | Files that run on Linux must be LF. `.gitattributes` handles it; don't override it |
| Disk space | Docker images accumulate. Prune them regularly |
| Cost | Multi-agent audits and `max`-effort reviews use a lot of tokens. Run them deliberately (one module at a time, in stages), not on every change |

### 4.14 Your first week

1. **Read** [OVERVIEW.md](OVERVIEW.md), then this guide, then `TO_DO.md` at the root.
2. **Read each module's maintainer docs** in `<Module>\_my_stuff\generated_docs\`. Each set has the
   same shape: `README.md` first (purpose, quick start, build, test, run, repo map), then
   `architecture.md`, `modules/`, `business-rules.md`, `data-model.md`, `integrations.md`,
   `operations.md`, `glossary.md` and `adr/`. Start with the **Installer** (how everything reaches
   a server), then **Support** and **Cerberus** (the two services your product talks to most),
   then the Product.
3. **Read every module's `CLAUDE.md`**, starting with the root one, and skim the project's
   `MEMORY.md`.
4. **Run the local platform.** Ask Claude to "install alpha locally with a local build", then sign
   in yourself at `https://app.nxframework.localhost` and open Mailpit at `http://localhost:8025`.
5. **Make one small, real change end to end**, a wording fix say. Run the whole loop: verify
   locally, `/code-review`, `/make-it-so`, check the stamp on `/health`, `/commit-session`.
6. **Run an audit read-only.** Try `/audit-db` or `/audit-npm` to see the report format before you
   run the commands that auto-fix.
7. **Check the handoff mailbox** (`_handoffs\INDEX.md`) to see how the modules talk to each other.
8. **Write your first rule.** When you correct Claude on something it will meet again, add it to
   the module's `CLAUDE.md` or to memory. That is how the system keeps learning.

---

← [3. Creating the application](user-guide-3-creating-the-application.md) · [NXframework User Guide](USER_GUIDE.md) · [5. Operations](user-guide-5-operations.md) →
