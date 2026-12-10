# NXframework User Guide

**You describe your product, and Claude builds it on a platform that is already there.**
Most web services spend weeks on the same groundwork: TLS, routing, error tracking, billing,
email and file storage. NXframework ships all of it as working, connected modules. The product
isn't hand-coded either. You write what it should do in plain language
(`Product/functionality.txt`), and Claude Code builds it with `/new-module`, following the
platform's written rules ([chapter 3](#_3-creating-the-application)). Then it adds each feature
in a conversation with you ([chapter 4](#_4-working-with-the-application)). Your time goes into
deciding what the product does, reviewing and testing what Claude builds, and approving each
step before it ships. The code is ordinary code in your own repository, so you can read or
change any of it yourself.

**What you get from the start**
- **A secure front door.** The nginx router handles TLS (Let's Encrypt on servers, a local
  certificate authority on your machine), subdomains, a landing page and maintenance pages.
- **Error intake.** Every service reports errors to Support with personal data removed, and
  staff get a desk to triage them.
- **Billing.** Cerberus handles Stripe, invoices, usage, credit limits, an append-only ledger
  and QuickBooks Online. Your product sends a billable event and gets a signed confirmation
  back.
- **Email and storage.** Mail goes out through Cloudflare. Files go to S3-compatible storage:
  SeaweedFS locally, and AWS S3, DigitalOcean Spaces or Google Cloud Storage in the cloud.

**From copy to running project in a few commands**
- `/use-framework` asks you a few questions and turns a copy into your project. It sets the
  name and domain, creates one git repo, and writes a `TO_DO.md` that lists every manual step
  left.
- `/new-module`, run in the product's folder (`Product`), builds your product from its
  `functionality.txt`: it asks for anything the spec leaves open, shows you the plan, and builds
  nothing until you confirm ([chapter 3](#_3-creating-the-application)).
- `/install alpha --local-build` runs the whole platform on your machine, with a real HTTPS
  domain and every outgoing email caught by Mailpit. It builds every image from your folders.
- `/make-it-so` publishes a module's image (tagged `:alpha`), and `/promote` moves a tested image to
  `:beta` or `:prod` without rebuilding it. A server only runs published images, so these come
  before its first install ([2.12](#_212-emails-and-the-first-remote-install)).
- `/target` and `/install` move an environment (alpha, beta or production) to DigitalOcean,
  AWS, Azure, Google Cloud or your own Linux box. You can change targets at any time.

**Fewer moving parts to think about**
- **One configuration file.** `secrets.env` holds the settings and secrets for every
  environment. `install.bat` is the only thing that turns it into each stack's config, so
  there's no config drift.
- **Images deployed by tag.** Each module is a Docker image tagged `:alpha`, `:beta` or
  `:prod`. `/make-it-so` publishes a new image as `:alpha`, `/promote` moves that same image to `:beta`
  or `:prod`, and Watchtower picks it up on the servers.
- **Built for Claude Code.** Slash commands like `/new-module`, `/audit-codebase` and
  `/review-install` turn routine work into repeatable steps.

**Ready for compliance work.** Encryption at rest, scrubbed error reports, HSTS and a strict
content security policy are built in. That makes it a solid base for products handling health
or student records. Your project's `TO_DO.md` lists what the code can't cover, such as a
signed BAA with your cloud provider and backup retention.

**In short:** you can have a secure, billable, observable, multi-environment web product
running in hours instead of months.

<!-- SKELETON-ONLY:BEGIN — /use-framework deletes everything between these markers -->
**Background: why the framework works this way.** NXframework applies a methodology that was
first used to build an earlier platform: AI-augmented development, where software is cheap
enough to build by experiment, rules are written down once and enforced everywhere, and every
change is audited before it ships. The paper that describes it, and the economics behind it, is
The Change. What that earlier platform looks like today,
its modules and how data moves through them and out to outside services, is in
its architecture: the system the framework's
modules (sign-in, tenancy, Support, Cerberus, mail) were drawn from. Both are confidential
historical records kept only in the framework (they are not part of any project made from it).
<!-- SKELETON-ONLY:END -->

---

This is the one guide for everyone who gets, sets up, builds on or runs a project made from
the NXframework framework. Read it top to bottom the first time: every step you need is in
it, in the order you need it. Later, jump to the chapter for the job at hand.

| Chapter | For | At the end you have |
|---|---|---|
| [1. Getting the framework](#_1-getting-the-framework) | anyone invited to the repo, and the owner who invites them | a copy, a second development site, or your organization's own fork |
| [2. Setting up your project](#_2-setting-up-your-project) | whoever turns a fresh copy into a project | your named project, its repo, running on your machine, and the path to real servers |
| [3. Creating the application](#_3-creating-the-application) | whoever specifies the product | `functionality.txt` written and the product module built by `/new-module` |
| [4. Working with the application](#_4-working-with-the-application) | the developer, day to day | the daily loop, the commands, testing, deploys and secrets |
| [5. Operations](#_5-operations) | whoever runs the servers | targets and providers, installs, image auto-updates, backups |
| [Appendix](#appendix-where-things-live) | everyone | where every file and folder lives |

What the platform is (the modules, how a request flows, environments, compliance posture) is
in [OVERVIEW.md](OVERVIEW.md); each module has a user guide in [modules/](modules/README.md) (click a
module name in the overview). Detail most readers never need is in [reference/](reference/);
this guide links to the exact section when you do. Each module's maintainer docs are in
`<module>/_my_stuff/generated_docs/`.

---

## 1. Getting the framework

**For:** someone the owner has invited, and the owner doing the inviting. **At the end** you
have a copy for a new project, a second development site of an existing one, or your
organization's own fork.

**First, on a Windows machine: `setenv.bat`.** Before any of the three scripts, download
`setenv.bat` from the repo page
(signed in: **Download raw file**) and double-click it. It checks for each tool the workflow
needs and, asking first, installs what is missing:

| Tool | Why | How |
|---|---|---|
| Git and the GitHub CLI | `clone.bat`, `devsite.bat` and `fork.bat` download with them | `winget` |
| VS Code | the editor the whole workflow uses | `winget` |
| Claude Code (VS Code extension) | Claude works inside VS Code | `code --install-extension anthropic.claude-code` |
| Node.js LTS | `/use-framework` runs its scripts with `node`; local tests | `winget` |
| Chrome (optional, asked separately) | for the "Claude in Chrome" extension | `winget` |
| WSL 2 with Ubuntu, then Docker Engine inside it | runs the platform on your machine; Docker Desktop is not needed | `wsl --install`, then Docker's own script |

- **Safe to run again.** Whatever is already there is left as it is. Installing WSL may ask for a
  reboot: run `setenv.bat` again afterwards and it carries on with Docker Engine.
  `setenv.bat check` only reports and installs nothing.
- **What it can't do for you** (it lists them at the end): sign in to Claude in VS Code, which
  needs a Claude plan that includes Claude Code; and add "Claude in Chrome" from the Chrome Web
  Store, then run `/chrome` in Claude Code.
- Tools `winget` just installed may need a **new window** before they work.
- **Linux:** download `setenv.sh`
  the same way and run it as your own user: `bash setenv.sh` (it uses `sudo` for the installs), or
  `bash setenv.sh check` to only report. It checks the same tools and installs the missing ones
  with apt or dnf from each tool's own package source: Git, the GitHub CLI, VS Code with the Claude
  Code extension, Node.js LTS (22 or newer), optionally Chrome, plus **PowerShell 7** (`pwsh`, which
  runs the deploy scripts on Linux) and **Docker Engine**. On a server with no desktop, VS Code and
  Chrome are optional (use VS Code's Remote - SSH from your own desktop). Other distributions get
  the download pages instead.
- **macOS:** there is no `setenv` script. Install Git, the GitHub CLI, VS Code with the Claude Code
  extension, Node.js LTS, PowerShell and a Docker engine yourself, e.g. with Homebrew
  ([4.2](#_42-workstation-and-tools)).
- Each script has a Linux twin you run with `bash`: `clone.sh` (Linux and macOS),
  `Installer/devsite.sh` and `Installer/fork.sh` (Linux). Same steps and questions; they name a
  missing tool instead of installing it.

### 1.1 How access works

The framework lives in ONE private GitHub repo, `github.com/NXOrganization/nxframework`: the root
files and every module folder. There are three ways in, and all three work the same way:

- **Access is by GitHub invitation only.** The owner invites your GitHub account and GitHub
  sends the invitation email. Nothing else is emailed. No token, password or key is ever put
  in a file or a message.
- **You download one script from the repo page.** Signed in, open the file and use
  **Download raw file**. The script signs in again with the GitHub CLI in your browser
  (`gh auth login --web`), because a browser download session does not carry over to the CLI,
  then checks your access with `gh repo view`. Without access it stops and says exactly what
  to ask the owner for: your GitHub login and which access. The scripts hold no token or
  password.
- **Secrets never travel by email or in git.** Where secrets or notes go along (devsite,
  fork), they ride **sealed** inside a private GHCR package that only invited people can
  read. The **seal password is the only thing shared out of band**: by phone or another
  channel, never by email and never next to a file.
- **Package access is granted by hand.** GitHub has no API for it, so the owner grants it per
  package on its settings page. `devsite invite`, `fork publish-handoff` and `fork invite`
  print the exact pages.

If you got an invite:

1. Accept the invitation (the email, or https://github.com/notifications).
2. Download the script for your case (table below) from the repo page with **Download raw file**.
3. Run it. If Windows SmartScreen stops it: **More info → Run anyway**, or right-click the file
   → **Properties → Unblock** first.
4. devsite and fork ask for the **seal password**. The owner gives it to you by phone or another
   channel, never by email.

### 1.2 Which script, side by side

| | **clone**: a new project | **devsite**: a second development site | **fork**: another organization takes ownership |
|---|---|---|---|
| **Download** | `clone.bat` (Windows) or `clone.sh` (Linux/macOS), repo root | `Installer/devsite.bat` (Windows) or `Installer/devsite.sh` (Linux) | `Installer/fork.bat` (Windows) or `Installer/fork.sh` (Linux) |
| **What you get** | A fresh **copy** (no `.git`, no link back) with new local keys and an empty `_handoffs/` mailbox, which `/use-framework` turns into your own project | A **clone** of the same workspace you push to, plus its secrets and Claude memory | Your org's **own repo** `NEWORG/<repo>` (all branches and tags, rebranded), your workspace with an empty `_handoffs/` mailbox, and the owner's notes |
| **Owner does first** | invites your GitHub account with **Read** access on the repo: **Settings → Collaborators** on GitHub (or one of the other ways in [1.3](#owner-invite-someone-for-a-copy)); no package access, nothing sealed | `devsite seal-secrets` + `devsite publish` once, then `devsite invite <user>` (push access) and grant **Write** on the `devsite-workspace` package (and the app packages they deploy) | `fork stage` → review → `fork seal` → `fork publish-handoff`, then `fork invite <admin>` (read access) and grant **Read** on the `fork-handoff` package |
| **You run** | `clone.bat [folder]` or `bash clone.sh [folder]` | double-click `devsite.bat` in an empty folder (`devsite setup`), or `bash devsite.sh` | create the organization `NEWORG`, then `fork take NEWORG` (`bash fork.sh take NEWORG` on Linux) |
| **Asks you** | the folder for the copy (default `%USERPROFILE%\nxframework`, must be new or empty); the path to your `functionality.txt` (Enter to skip); the **security officers**, who get security and breach alerts (one or more emails, comma-separated; default your git email); yes/no to install Git and the GitHub CLI if missing; yes/no before replacing a different `/use-framework` or `/target` you already have | Windows admin prompts for the tools it installs; yes/no to set up WSL 2 and Docker Engine if missing; your GitHub sign-in (browser); the **seal password**; your name and email for git commits, only if git has none | your GitHub sign-in (browser); to **type `NEWORG`** to confirm before anything is pushed; the **seal password**; your organization's **security officers** (one or more emails, comma-separated; the owner's are refused) |
| **Does** | checks your access to `NXOrganization/nxframework`, downloads it and removes `.git` (a copy, not a checkout), generates the local secret keys, installs the two framework commands, offers to set up the local Docker engine (WSL 2 with Ubuntu, Docker Engine inside it) | installs Git, GitHub CLI, VS Code and Node.js; checks your access; clones the repo and the Claude config; sets up Docker Engine inside WSL 2; downloads the sealed workspace bundle and unseals it | mirrors the repo into `NEWORG` (all branches and tags, a `fork-base` tag), rebrands it to `NEWORG`, commits and pushes, clones it, downloads the sealed hand-off and puts it in place |
| **Creates** | the copy (`workspace.json` gets `"clonedFrom"` and `"clonedCommit"`); `Installer\secrets.env` with only the generated keys and `SECURITY_OFFICER_EMAILS` filled; `/use-framework` and `/target` in `%USERPROFILE%\.claude\commands` (an older one kept as `<name>.md.bak-<date>`) | the workspace at `C:\<WS_NAME>`; `%USERPROFILE%\.claude` (config and Claude memory); `Installer\secrets.env`; desktop shortcuts and `all-projects.code-workspace` | the workspace at `<drive>:\<WS_NAME>`; Claude memory under `%USERPROFILE%\.claude\projects`; `fork-export\received-<date>\` beside it with `secrets.env.template`, `SECRET_FILES.md`, `FORK_MANIFEST.txt` and `REVIEW.txt` (outside the repo) |
| **Out of band** | nothing | the seal password | the seal password |
| **Then** | open the folder in VS Code and run **`/use-framework`** ([chapter 2](#_2-setting-up-your-project)); it writes **`TO_DO.md`**, every manual step left | use `C:\<WS_NAME>\Installer\devsite.bat` from now on; `devsite sync` keeps both sites current | run `devsite.bat setup`, then fill `Installer\secrets.env` from the template and `SECRET_FILES.md` |
| **Steps** | [1.3](#_13-clone-a-new-project-of-your-own) | [1.4](#_14-devsite-a-second-development-site) | [1.5](#_15-fork-another-organization-takes-ownership) |

`TO_DO.md` is written by `/use-framework`, not by the scripts. A devsite or fork recipient
works in an existing project, so its `TO_DO.md` (if any) arrives with the repo.

### 1.3 Clone: a new project of your own

#### Owner: invite someone for a copy

Read access is enough for a copy. Either:

- **Web:** on `https://github.com/NXOrganization/nxframework` → **Settings → Collaborators → Add
  people**, enter their GitHub username, role **Read**; or
- **GitHub CLI** (signed in as an admin of the repo):
  `gh api -X PUT repos/NXOrganization/nxframework/collaborators/<user> -f permission=pull`; or
- `Installer\devsite.bat invite <user> pull`, which runs the same checks and prints the same
  messages as devsite. (Without `pull`, `devsite invite <user>` gives **push** access, for a
  second development site.)

There is nothing to send: GitHub's invitation email is the only message. To take access away:
**Settings → Collaborators → Remove**, or
`gh api -X DELETE repos/NXOrganization/nxframework/collaborators/<user>`. A copy already made stays
with them; it is theirs.

#### Recipient: get your copy

You need Windows 10 or 11 (or Linux/macOS with `clone.sh`) and a GitHub account.

0. **Prepare the machine once:** `setenv.bat` (Windows) or `bash setenv.sh` (Linux), as described at the start of
   [chapter 1](#_1-getting-the-framework). Skip it if this machine already has the tools.
1. **Write your product spec first, if you can.** `clone.bat` asks for `functionality.txt`;
   [chapter 3](#_3-creating-the-application) says how to write it. You can skip it and replace
   `Product\functionality.txt` later, before `/new-module`.
2. **Accept the invitation**: the GitHub email, or https://github.com/notifications.
3. **Download `clone.bat`.** Open `https://github.com/NXOrganization/nxframework` (signed in), click
   `clone.bat` in the file list, then **Download raw file**. On Linux or macOS download
   `clone.sh` instead.
4. **Run it**: double-click, or from a terminal `clone.bat [folder]`. On Linux or macOS:
   `bash clone.sh [folder]` (same steps; it needs `git`, `gh` and `openssl`; the folder
   defaults to `~/nxframework`).
   - On Windows the folder defaults to `%USERPROFILE%\nxframework`. It must be new or empty and
     on a local drive (not a network path or a drive root).
   - It offers to install Git and the GitHub CLI with `winget` if they are missing, and asks
     first.
   - It asks for the path to your product spec. Press Enter to skip.
   - It asks for the **security officers**: who gets security and breach alerts
     (`SECURITY_OFFICER_EMAILS`). Give one or more emails, comma-separated; Enter takes the
     default (your git email), or skips when there is none, and `/use-framework` asks again.
     An entry that is not an email address is asked again. `CLONE_SECURITY_OFFICERS=a@x,b@y`
     answers without asking.
5. What it does, in order:
   1. checks Git and the GitHub CLI;
   2. signs you in to GitHub in your browser if you are not signed in (`gh auth login --web`),
      and lets git use that sign-in (`gh auth setup-git`);
   3. checks you can see `NXOrganization/nxframework`. If not, it stops with *"Ask the owner to invite
      your GitHub account `<login>` to NXOrganization/nxframework (read access)"*. Accept the
      invitation, or sign in with the right account (`gh auth logout -h github.com`), and run it
      again;
   4. downloads the repo into the folder and **removes `.git`**: a copy, not a checkout;
   5. records `"clonedFrom"`, `"clonedAt"` and `"clonedCommit"` (the exact commit copied, from
      which `/framework-update` later starts, [2.14](#_214-framework-updates)) in `workspace.json`
      instead of the owner's `masterPath` (it stays `"skeleton": true`);
   6. empties the handoff mailbox: `_handoffs/` keeps `README.md` and an empty `INDEX.md`, so no
      handoff history comes with the copy;
   7. puts your spec in `Product\functionality.txt`, or keeps the placeholder;
   8. creates `Installer\secrets.env` from `secrets.env.template` and fills **only the locally
      generated keys** with new random values (the same keys and sizes the installer mints,
      plus the Inbox's VAPID key pair), and `SECURITY_OFFICER_EMAILS` with your answer. Values
      are never shown. Your identity and every third-party credential (GitHub, Stripe,
      Cloudflare, Anthropic, S3, SMTP) stay empty;
   9. installs the two framework commands Claude Code needs, `/use-framework` and `/target`,
      into `%USERPROFILE%\.claude\commands`, only if they are not there. If a different version
      is there, it asks before replacing it and keeps the old one as `<name>.md.bak-<date>`.
      Nothing else in that folder is touched.
6. **Open the folder in VS Code / Claude Code and run `/use-framework`.** Continue with
   [chapter 2](#_2-setting-up-your-project).

### 1.4 Devsite: a second development site

`Installer\devsite.bat` sets up, and keeps in sync, a second development site of a project, so
two sites work on the same code at the same time. (Someone who only wants a copy of the code
uses clone instead, [1.3](#_13-clone-a-new-project-of-your-own).) Only the workspace root (the
folder that holds `Installer`) is shared; nothing outside it is. On Linux, use
`Installer/devsite.sh` (`bash devsite.sh [mode]`): the same modes and sealed files, with this
machine's Docker Engine; the steps below are written for Windows
([reference/DEVSITE_REFERENCE.md](reference/DEVSITE_REFERENCE.md) lists the differences).

| What | How it moves |
|---|---|
| Source code (root files and every module folder), each module's `_my_stuff` notes, `_handoffs` | **GitHub**: the one repo, `github.com/NXOrganization/nxframework`. The workspace root **is** the clone (`<root>\.git`) |
| Claude Code config (global `CLAUDE.md`, commands, skills) | **GitHub**: `github.com/NXOrganization/nxframework-claude-config`, cloned in place into `%USERPROFILE%\.claude`. Optional: skipped with a note when the repo does not exist |
| `Installer\secrets.env` and the Claude project memory | **Sealed** (`secrets.env.sealed`, `claude-memory.sealed`) in the GHCR bundle `ghcr.io/nxproject/nxframework_devsite-workspace:current`, unlocked with the seal password |
| Root files git does not track | The same GHCR bundle |
| The seal password | **Out of band**: phone or a password manager, never by email, never with a file |
| Other secrets (`.env`, `app.env`, keystores, SSH keys) | **Not transferred.** Hand them over separately; `devsite check-secrets` lists what is missing |

#### Owner: prepare a new site

You do this once for each new site.

1. **Commit and push**: run `/commit-session` in the workspace. Setup clones the repo from
   GitHub, so GitHub must have the current version.
2. **Seal the secrets**: `devsite seal-secrets`, with a password of 12 or more characters. It
   seals `Installer\secrets.env` and the Claude memory.
3. **Publish the workspace bundle**: `devsite publish`. It puts both sealed files in the bundle,
   and warns if `secrets.env.sealed` is missing.
4. **Invite the person**: `devsite invite <their-username>` (push is the default), signed in with
   an account that is an admin of `NXOrganization/nxframework`. Then, on each package page it lists,
   choose **Manage access → Invite**: **Write** on `devsite-workspace`, **Write** on the app
   packages they deploy with `/make-it-so`, **Read** on those they only pull.
   Tip: link each package to the repo once (**Package settings → Connect repository**, with
   **Inherit access** if offered) and you no longer grant package access person by person.
5. **Nothing to send.** They download `Installer/devsite.bat` from the repo page themselves.
6. **Give them the seal password** by phone or another channel, never by email.

Seal and publish again whenever `secrets.env` or the Claude memory changes (same password, or
tell the other site the new one).

#### New site: set it up

1. **Check you are ready**: a GitHub account; the invitation to
   `github.com/NXOrganization/nxframework` accepted (and to the Claude config repo, if the owner shares
   one); Windows 10 or 11 with winget (built in to current Windows).
2. **Create an empty folder** on the drive where the work should live, for example
   `C:\devsite-setup`. Do not name it after the workspace (`WS_NAME`, default `nxframework`):
   the workspace itself is created at `C:\<WS_NAME>`, which must not exist yet or be empty.
3. **Download `devsite.bat` into it**: on the repo page (signed in), go into `Installer`, click
   `devsite.bat`, then **Download raw file**. SmartScreen: **More info → Run anyway**, or
   **Properties → Unblock**.
4. **Double-click `devsite.bat`.** Then:
   - missing tools are installed (Git, GitHub CLI, VS Code, Node.js): approve the
     Windows admin prompts;
   - after the clone it checks the Docker engine: Docker Engine inside WSL 2 (Docker Desktop is
     not needed). If WSL or Docker Engine is missing it offers to install it. If WSL asks you to
     reboot, do it, then double-click `devsite.bat` again; it continues where it left off;
   - a browser opens so you **sign in to GitHub** with your own account;
   - if git has no identity yet, it asks for **your name and email for git commits**;
   - it checks your invitation. Without access it stops and says what to ask the owner for (your
     login, **push** access via `devsite invite <login>`, **Write** on the `devsite-workspace`
     package). With read access only, it warns that you will not be able to push;
   - the repo is cloned into `C:\<WS_NAME>`, the Claude config into `%USERPROFILE%\.claude`;
   - the workspace bundle is downloaded from GHCR and you are asked for the **seal password**,
     which unlocks `secrets.env` and the Claude memory;
   - desktop shortcuts and a VS Code workspace (`all-projects.code-workspace`) are created.

   The window stays open at the end so you can read the result. (The older way still works: if
   the owner gave you `secrets.env.sealed` as a file, put it next to `devsite.bat` before step 4;
   it is used instead of the bundle's copy.)
5. From then on use **`C:\<WS_NAME>\Installer\devsite.bat`**; `devsite sync` keeps it up to date.
   You can delete `C:\devsite-setup`.
6. **Make your own deploy key.** `DEPLOY_SSH_KEY` in `secrets.env` points to the owner's key:
   create your own, update that line, then run `Installer\deploy.ps1 setup-key`.

Daily work with two sites is in [4.12](#_412-a-second-site-day-to-day). Every devsite command,
where the workspace goes (and `DEVSITE_ROOT`), how the sealed files are protected, and the
troubleshooting table are in
[reference/DEVSITE_REFERENCE.md](reference/DEVSITE_REFERENCE.md#command-reference).

### 1.5 Fork: another organization takes ownership

A fork is a one-time handover: the new organization gets its own independent copy of all code
and development notes, under its own GitHub organization, registry, secrets and servers. After
it, nothing is synced. `Installer\fork.bat` (on Linux `Installer/fork.sh`, run with `bash`) does
the mechanical work; `NEWORG` stands for the receiving organization. The fork starts with an
empty `_handoffs/` mailbox: the owner's handoff files do not go with it.

| | devsite (new developer) | fork (new organization) |
|---|---|---|
| GitHub | Collaborator on `github.com/NXOrganization/nxframework` | Own org: `github.com/NEWORG/<REPO>` |
| Images | `ghcr.io/nxproject/nxframework_*` | `ghcr.io/NEWORG/*` (no prefix), rebuilt from the fork |
| Secrets | The owner's `secrets.env`, sealed | Its own: `fork take` builds it with freshly generated keys and empty credentials; none of the owner's values |
| Servers | The owner's | Its own |
| Afterwards | `devsite sync` every day | Independent; its copy of devsite.bat serves its own developers |

By invitation (the default), in order:

1. **Owner:** settle the decisions first (copy or transfer, history, scope, secrets, data,
   legal): [Phase 0](reference/FORK_PLAYBOOK.md#phase-0-decide-first). Then `fork check`
   ([Phase 1](reference/FORK_PLAYBOOK.md#phase-1-owner-pre-flight)).
2. **Receiving admin:** create the organization `NEWORG` on GitHub, as an organization, not a
   personal account ([Phase 2a](reference/FORK_PLAYBOOK.md#_2a-create-the-organization-receiving-organizations-owner)).
3. **Owner:** `fork stage`, review every item of `REVIEW.txt`, `fork seal`
   ([Phase 6](reference/FORK_PLAYBOOK.md#phase-6-hand-off-archive-everything-that-is-not-in-git)),
   then `fork publish-handoff` (the private package `ghcr.io/nxproject/nxframework_fork-handoff:current`)
   and `fork invite <admin>`, and grant **Read** on the page it prints
   ([6f](reference/FORK_PLAYBOOK.md#_6f-publish-and-invite-way-a)).
4. **Owner:** give the seal password by phone or another channel, never by email.
5. **Receiving admin:** accept the invitation, download `Installer/fork.bat` (or
   `Installer/fork.sh`) from the repo page into any folder, and run `fork take NEWORG --plan`,
   then `fork take NEWORG`; then `devsite.bat setup` (or `bash devsite.sh setup`); fill the keys listed in `fork-export\FORK_TODO.md` with your own accounts;
   images and server ([Phase 7](reference/FORK_PLAYBOOK.md#phase-7-receiving-org-bring-up-receiving-lead)).
6. **Both:** `fork verify NEWORG`, then separate: access removed, the hand-off package deleted,
   handed-over credentials rotated ([Phases 8 and 9](reference/FORK_PLAYBOOK.md#phase-9-separate)).

**A fork never keeps the owner's secrets.** The hand-off carries the key names, a few non-secret
settings (targets, `PRODUCT_MODE`, …) and fingerprints, never a secret value. `fork take` (and
`fork receive`) builds `Installer\secrets.env` the way `/use-framework` does: every generated key
(the `NXS_*` pair keys, `CERBERUS_DATA_KEY`, the database passwords, …) minted fresh, the identity
set to `NEWORG`, the **security officers** asked for (one or more emails, comma-separated;
`FORK_SECURITY_OFFICERS` answers without asking), and every third-party credential (Stripe,
Cloudflare, Anthropic, S3, SMTP, the deploy key, …) left empty and listed in
`fork-export\FORK_TODO.md`. It refuses to finish while any
value equals one of the owner's, and prints key names only. Handing over a credential the new
organization must keep sharing is the owner's explicit choice (`FORK_HAND_OVER`, then a rotation on
the owner's side): [Phase 6](reference/FORK_PLAYBOOK.md#_6a6d-stage).

**History papers.** The framework's confidential history papers (`_framework/`) never go to a
fork. When the repo or its history holds them, `fork take` removes them from the fork's files and from every branch and tag of its history before
anything reaches `NEWORG`: [the history papers](reference/FORK_PLAYBOOK.md#the-history-papers-_framework).

The full procedure, the owner-driven alternative, and troubleshooting are in
[reference/FORK_PLAYBOOK.md](reference/FORK_PLAYBOOK.md). It is long; read it whole before a
handover.

### 1.6 Notes for all three scripts

- **`Installer\secrets.env` is yours alone.** It is git-ignored: never commit it, paste it or
  send it. To share it with a second development site, seal and publish it (1.4).
- **One line per key in `secrets.env`.** Never paste a multi-line SSH key, certificate or PGP
  block into it. Put it on one line as base64 of the whole file (`base64 -w0 key.pem`; in
  PowerShell `[Convert]::ToBase64String([IO.File]::ReadAllBytes('key.pem'))`). The installer
  checks the file before reading it and stops on a bad line, naming the line and the key
  (never the value).
- **The three scripts are stored byte for byte (CRLF)** in the repo, so the raw download runs as
  it is. Their Linux twins (`clone.sh`, `Installer/devsite.sh`, `Installer/fork.sh`) are LF.
- **A project made from the framework keeps all three.** `/use-framework` points them at the
  project's own repo, so the project can hand out copies, add development sites and hand itself
  to another organization the same way. In a copy of a project (not of the framework),
  `clone.bat` still generates the local keys, but you fill the identity keys in `secrets.env`
  yourself before `/install`.
- **Maintainers** can test all three scripts without GitHub or GHCR:
  [MAINTAINERS_GUIDE.md](MAINTAINERS_GUIDE.md) §6.

---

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
  ([chapter 3](#_3-creating-the-application)). `/use-framework` takes the product mode, the
  landing-page tagline and a first draft of the compliance answer from it.
- Decide, roughly: the project's name, its public domain (or "later"), and where each
  environment will run (alpha usually on this machine; [5.1](#_51-targets-and-cloud-providers)).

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
template; [4.10](#_410-environments-deploys-and-secrets)).

### 2.5 Run it on this machine

The local install is the whole platform on your machine, for building and testing with made-up
data. What the local target needs and supports is in [5.1](#local-this-machine).

1. **Docker.** On Windows: WSL 2 with an Ubuntu distro. The engine is the free Docker Engine
   inside it, and Docker Desktop is not needed. `setenv.bat` and `clone.bat` offer to set both up, and the install
   sets up Docker Engine itself if it is missing ([5.1](#local-this-machine)).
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
   [Sharing a local install](#sharing-a-local-install).) If you want to try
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
| `/install`'s image check ([5.2](#_52-installing-and-reconfiguring)) | reading which commit each published image was built from | `read:packages` |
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
   ([1.4](#_14-devsite-a-second-development-site)), so the site gets the new value.
5. Delete the old token on the same GitHub page.

**If it leaked:** delete it on that page at once, then follow the renewal steps.

#### 2.6.5 Sharing the project

1. Always by GitHub invite:
   - a second development site: `Installer\devsite.bat invite <user>`
   - a copy: a **Read** collaborator invite on GitHub (no script needed, see [1.3](#owner-invite-someone-for-a-copy))
   - another organization: `Installer\fork.bat invite <admin>` ([chapter 1](#_1-getting-the-framework))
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
   | `MAIL_CF_BACKUP_TOKEN` | **Entire account: D1 → Edit**, nothing else | kept on the server for the nightly Inbox backup ([5.4](#the-inbox-nightly-backup)), so never reuse the deploy token. Empty = no backup timer (`install.bat` warns and skips it) |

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
[Sharing a local install](#sharing-a-local-install).

### 2.8 Servers

For each environment on a real server (provider details in [5.1](#_51-targets-and-cloud-providers)):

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
   has no password login: add the key to the VM's SSH keys instead ([5.1](#google-cloud)).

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
  the roles in the incident runbook ([5.5](#_55-security-incidents)).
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
  billing is on), Data & Compliance (the privacy rights of each law that applies, and how fast you answer a request), an Accessibility Statement, and Security and Vulnerability Disclosure (how to report a weakness and what you promise to do: [5.6](#_56-vulnerability-reports-and-patching)).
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
   module's image as fresh, STALE or unpublished ([5.2](#_52-installing-and-reconfiguring)); every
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
   them), **Incidents** ([5.5](#_55-security-incidents)) and **Chains** (each module's append-only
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

**Next:** describe and build the product, [chapter 3](#_3-creating-the-application).

---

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
if large, a playbook; [4.8](#_48-large-work-playbooks-and-stages)). The spine stays the same; your
features sit on top of it. The day-to-day loop is [chapter 4](#_4-working-with-the-application).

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
each other only through a handoff ([§4.11](#_411-working-across-modules)) or an API, never by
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
   ([4.10](#_410-environments-deploys-and-secrets), `APPS_DOWNLOADS`), then copy the APK into the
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
   with the others, [5.4](#_54-backups)), its bucket (`imaging`, or `IMAGING_BUCKET`), its own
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
| **Chrome + Claude in Chrome** | Lets Claude click through the running app itself, locally or on a server ([2.5](#_25-run-it-on-this-machine), step 6) |

On Windows, `setenv.bat` checks for and installs all of them (Chrome optional), plus the Claude
Code extension; on Linux, `setenv.sh` does the same and adds PowerShell 7 (`pwsh`), which the
deploy scripts need there ([chapter 1](#_1-getting-the-framework)). `clone.bat` itself only checks Git and the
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
     ([3.6](#_36-build-it-with-new-module)). New modules get it from `/new-module`; for an existing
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
   (`UPDATE_INTERVAL`; [5.3](#_53-watchtower-image-auto-updates)). Check the module's `/health`
   route: `build.commit` must equal `git rev-parse --short HEAD`. Pushed is not the same as
   running.
8. **Keep or discard.** `/commit-session` commits, pushes, merges the session branch into `main`,
   pushes and prunes the branch. `/abandon-session` deletes the branch locally and on origin
   without merging; it is hard to reverse and never touches `main`. If the branch holds a framework
   update, it stops and asks first ([2.14](#_214-framework-updates)).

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
| Bring in a product that exists elsewhere, with its history | `/import-module <source> <Folder>` | Renames the old identity through a map you confirm, drafts its registration (`converting`), writes a conversion report; `gate <Folder>` later makes it `active` ([3.8](#_38-more-than-one-product)) |
| Take the framework's later changes | `/framework-update` | A git merge rewritten with your names; shows the plan and the result, commits only on your OK, on the current branch: run it only on work you will keep, and `/commit-session` right after ([2.14](#_214-framework-updates)) |
| Change server configuration, add a stack or a secret | `/review-install`, then `/install <env>` | `install.bat` is the source of truth for every server. Recreates every stack and keeps data volumes. Checks first that the published images hold your latest code ([5.2](#_52-installing-and-reconfiguring)) |
| Reconfigure one stack | `/install reconfig <stack> [env]` | Regenerates its environment file from `secrets.env` |
| Show a local install to someone elsewhere | `/share [product [<label>]\|support\|cerberus\|<module key>]` · `/share site [<module> …]` · `/share stop [site\|<module>\|all]` · `/share status` | Local target only. Shows a Cloudflare link and the share's sign-in code (typed in place of the authenticator code); product by default, one of its extra hosts with `/share product <label>`, or another product by its module key. With several products, `/share site …` shares the landing page and the products you pick, each card linking to its share. Test data only ([Sharing a local install](#sharing-a-local-install)) |
| Sweep a whole module for bugs | `/audit-codebase` | Multi-agent; each finding verified by a skeptic, then fixed. Writes an HTML report to the module's `_my_stuff` |
| Check every inbound endpoint | `/audit-api` | Validation, sanitization and rate limiting per endpoint, with a matrix report |
| Check database indexes | `/audit-db` | Report only |
| Check shipped dependencies | `/audit-npm` | `npm audit --omit=dev`, in-range fixes only |
| Prove the live app works | `/audit-end-to-end` | Drives the real site, fixes, reviews, deploys and re-verifies until clean |
| Start a new module | `/new-module <name> app` or `headless` | Waits for your sign-off on `functionality.txt` first ([3.6](#_36-build-it-with-new-module)) |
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
- **Live local testing.** The local platform ([2.5](#_25-run-it-on-this-machine)) is a full copy of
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
  [5.1](#_51-targets-and-cloud-providers)).
- **`install.bat`** generates every stack's compose file and environment file, creates every
  volume and registers every app container with the one shared Watchtower
  ([5.3](#_53-watchtower-image-auto-updates)). Rerunning it is the recovery procedure: it is
  idempotent and keeps data. `/make-it-so` can't deploy Installer changes; those go through
  `/install`. The reverse holds too: `/install` never puts new module code on a server. It
  runs the published images, and checks first that they hold your folders' last commits
  ([5.2](#_52-installing-and-reconfiguring)).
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
  ([1.4](#owner-prepare-a-new-site)).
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
  is `/phone`, [The phone app](#the-phone-app)). The certificate then covers `apps.<domain>` too,
  so its DNS must point at the server first (the wildcard record does). Empty or `off` (the
  default) means no such site; anything else stops `/install`. The router reads the volume
  read-only; you put files in with a throwaway container (the app's README shows how).
- **`:latest` is retired.** Nothing creates or pushes it.
- **Don't build with `--no-cache` by habit.** It changes the digest of an unchanged dependency
  layer and forces every server into a full re-pull.
- **Backups:** [5.4](#_54-backups). Set them up before production holds anything you can't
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

Set-up is in [1.4](#_14-devsite-a-second-development-site).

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
[1.5](#_15-fork-another-organization-takes-ownership).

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

## 5. Operations

**For:** whoever chooses where the platform runs and keeps it running. **At the end** you know
what each target needs, how installs and reconfigurations reach it, how servers pick up new
images, and what is backed up.

### 5.1 Targets and cloud providers

The platform needs very little from a provider: **a Linux host reachable over SSH** and **an
S3-compatible object store**. Everything else (Docker, the stacks, certificates, the firewall) is
set up by `install.bat`. That is why a target can change at any time.

| Target | Host | Object storage | TLS | Good for | PHI / student records |
|---|---|---|---|---|---|
| `local` | This machine: Docker Engine (inside WSL 2 on Windows) | SeaweedFS (`storage-s3`) on the same machine | Local CA | Building and testing, no outside box | **Never**: test data only |
| `digitalocean` | Droplet, Ubuntu LTS | Spaces (S3 API) | Let's Encrypt | Low-cost beta | Only after confirming a signed BAA |
| `aws` | EC2, Ubuntu LTS | S3 | Let's Encrypt | Production | Yes, under the AWS BAA, HIPAA-eligible services only |
| `azure` | Virtual Machine, Ubuntu LTS | Blob via an S3-compatible gateway, or S3-compatible storage | Let's Encrypt | Production | Yes, under Microsoft's BAA, in-scope services only |
| `gcp` | Compute Engine VM, Ubuntu LTS | Cloud Storage (its S3-compatible XML API, HMAC keys) | Let's Encrypt | Production | Yes, under Google Cloud's BAA, covered services only |
| `linux` | Any Linux host you manage (on-prem, colocation, VPS) | SeaweedFS (`storage-s3`) on the host (alpha only), or any S3-compatible endpoint | Let's Encrypt | Full control | Yes, if **you** provide every safeguard (no provider BAA) |

#### Local: this machine

The default to start with. The platform only talks to "a Docker engine" (`docker`,
`docker compose`), and on every machine that engine is the free **Docker Engine**. Docker Desktop
is not needed: one dependency (and one licence) less. (`docker-desktop` is the older name of this
target and still works.)

- **Windows:** Docker Engine runs inside WSL 2, in the default distro (Ubuntu). `install.bat`
  runs there as root (`deploy.ps1` stages it), and every Windows tool reaches the same engine
  through `Installer\wsl-docker.ps1`: `clone.bat`, `devsite.bat`, `fork.bat`, `/install` and
  `/make-it-so` (`setenv.bat`, which runs before there is a workspace, does the same steps). Whichever runs first sets it up: it offers to install WSL 2 with Ubuntu (a
  reboot may follow), then installs Docker Engine there with Docker's own script and turns on
  systemd in the distro so the engine starts with WSL. WSL forwards ports 80, 443 and 8025 to
  Windows, so the browser reaches the sites as usual.
- **Docker Desktop, if you have it:** left alone. Nothing installs, starts, stops or reconfigures
  it. If its *WSL integration* is on for the distro and it answers there, it is used. If Desktop is
  running but its integration is off, the tools use Docker Engine and say how to switch. If
  that integration is on but Desktop is stopped, the tools say so: start Desktop, or turn its
  integration off for the distro to use Docker Engine. `LOCAL_ENGINE=desktop` or `engine` in
  `secrets.env` pins the choice for `/install`. With the integration off, the two engines are
  separate, and only one of them can publish ports 80 and 443 at a time.
- **A plain `docker` for every folder (optional, Windows).** To retire Docker Desktop for older
  projects too, uninstall it and give the machine one forwarder. Make a folder
  `%USERPROFILE%\.docker-wsl\` holding:
  - a copy of `Installer\wsl-docker.ps1`;
  - `docker.cmd`: `@powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0wsl-docker.ps1" docker %*`;
  - for Git Bash, a `docker` script running `MSYS_NO_PATHCONV=1 exec powershell.exe … -File <that folder>/wsl-docker.ps1 docker "$@"`.

  Put the folder first on your user PATH. `docker` then reaches the WSL engine from cmd,
  PowerShell and Git Bash in any folder. `/make-it-so` and `/promote` use that copy when a repo
  has no workspace root. Tools that call the Docker API directly (IDE Docker panels, Testcontainers)
  do not see this engine. Refresh the copy when `wsl-docker.ps1` changes.
- **Several projects on one machine:** one project runs at a time (they share ports 80/443), but
  each keeps **its own data and its own names**. Data volumes are named after the project
  (`<slug>-support-db-data`, …), its stack folders sit under `~/<slug>/`, and every container and
  compose project starts with the slug too (`<slug>-support-app`, `<slug>-support`), so `docker ps`
  shows whose each one is and no project's stack can take over another's. Inside the project the
  short names still work as hostnames (`support-app:3001`); on the host use the full name
  (`docker logs <slug>-support-app`). Installing project B
  replaces A's containers and says so, including the ones B does not start (a stack A has and B
  does not, such as A's product when B has none yet), so nothing of A's keeps answering under B's
  names. A's data stays in A's volumes, and `/install alpha`
  from A's workspace brings A back as it was. Projects installed before this keep their original
  volume names and folders, so nothing is moved or lost. If an engine holds unnamed volumes that
  could belong to either of two projects, the install stops before changing anything and asks
  you to choose (`NX_LEGACY_VOLUMES=adopt` or `leave`). `/install reconfig` refuses while another
  project holds the engine, and `wipe.sh` only removes its own project's data.
- **Linux:** Docker Engine, installed by `install.bat` if it is missing.
- **macOS:** not supported for `local` yet (the installer is Linux bash). Use a Linux VM, or a
  Linux host target.
- **Prerequisites:** on Windows, WSL 2 with a distro (Ubuntu), set up for you if missing; on
  Linux, bash and sudo.
- **Domain:** `<slug>.localhost`. Browsers send every `*.localhost` name to this machine, so no
  DNS and no hosts file.
- **Certificates:** `install.bat` creates a local CA and a wildcard certificate. On Windows the
  install trusts `Installer\local-ca.pem` for your user; elsewhere trust it once
  ([2.5](#_25-run-it-on-this-machine), step 3).
- **Mail:** every email lands in Mailpit at `http://localhost:8025`. Cloudflare Email Sending and
  the Inbox are not used.
- **Sign-in:** the code `999999` signs any active user in to Support, the Cerberus console and
  the product (`LOCAL_TOTP_BYPASS=1`, written only for the `local` target; each app also
  requires a `*.localhost` domain and a request made on this machine, so it never works
  through a share; a share has its own code).
- **Showing it to someone elsewhere:** see [Sharing a local install](#sharing-a-local-install)
  below.
- **Images:** pulled from GHCR, or built from this workspace with
  `deploy.ps1 install -Env alpha -LocalBuild` (`/install alpha --local-build`). A new project with
  nothing published uses the local build.
- **Not here:** NTP, Let's Encrypt, systemd units, auto-updates (Watchtower), the autofix runner,
  the health monitor, backup timers and the firewall. They are server features.
- **Licensing:** none. Docker Engine is free; only Docker Desktop needs a paid subscription in
  larger organizations, and it is not used.
- **Compliance:** a laptop is never a place for PHI or real student records. Use made-up data
  only.

#### Sharing a local install

A local install is reachable only from this machine. To show it to someone elsewhere (a client,
a tester, a colleague), share one module through a **Cloudflare quick tunnel**: a small
program, `cloudflared`, runs as a container next to the platform, opens an outgoing connection
to Cloudflare, and Cloudflare gives it a public `https://<random-words>.trycloudflare.com`
address whose visits come back down that connection. No Cloudflare account, domain, DNS, port
forwarding or install on Windows is needed. How it works, an example tunnel explained flag by
flag (and why a hand-run `cloudflared` command is not enough), set-up details and
troubleshooting: [reference/SHARE_TUNNEL.md](reference/SHARE_TUNNEL.md).

For a project `acme`, `.\deploy.ps1 share product` runs the equivalent of
`cloudflared tunnel --url https://router-app:443 --http-host-header app.acme.localhost
--origin-server-name app.acme.localhost` (checking the router's certificate against the local
CA) inside Docker, then tells the product to trust the tunnel's address.

**Before the first share:** the project is installed locally and the module you want to show is
running, and this machine can make outgoing connections to Cloudflare (port 443, and 7844 UDP or
TCP; home networks allow it, some corporate ones do not).

1. **Start it:** ask Claude for **`/share`** (the product; or `/share support`, `/share cerberus`,
   or another product by its module key, e.g. `/share ledger`; add `alpha` if alpha is not your `DEPLOY_ENV`), or run `.\deploy.ps1 share product` from
   `Installer\`. It prints a link like
   `https://<random-words>.trycloudflare.com` and a **sign-in code for this share** (6 digits).
   Running it again shows the same link and code.
2. **Give the person an account, the link and the code.** Create their user in the app as usual
   (any email), or use an existing test user. They sign in on the link with that email and the
   share's code, in the place of the authenticator code: a remote person cannot set up an
   authenticator, because the set-up email stays in Mailpit on your machine. Send the link and
   the code by two different channels if you can.
3. **Stop it** when you are done: `/share stop` (the product; `/share stop support`, `/share stop site`, or
   `/share stop all` for every share), or `.\deploy.ps1 share stop [<module>]`. `/share status`
   (`.\deploy.ps1 share status`) lists what is shared, with each code. A reboot or a Docker restart also ends a share, and the next
   one gets a new link and a new code.

**Several products: share the landing page.** A link opens one host, so a project with more than
one product shares its landing page and the products it should lead to:
**`/share site product ledger`** (`.\deploy.ps1 share site product ledger`). It prints the page's
link (no sign-in, no code) and, for each product, its own link and code. On the shared page, each
shared product's **Sign in** goes to its share; a product you did not share shows "Not shared
right now", and Request access is hidden. Change the page whenever you like: `/share crm` adds a
product (its card links to it at once), `/share stop ledger` takes one off; visitors see it at
their next page load. `/share stop site` ends the page and leaves the product shares running;
`/share stop all` ends everything. The page's links need a router image from this version on:
with an older one, the tool says so and the cards keep their local links.

What to know:

- **The share's code** works only through that share (on your own machine use `999999`), and
  `999999` does not work through a share (it is a published code). After 50 wrong codes the
  share's code stops working; stop and start the share for a new one. The link and the code
  together open every account, admins included: give them only to the people the share is for.
- **Test data only.** Anyone with the link reaches the sign-in page.
- **One module per link.** Links to the other subdomains (Support, the Cerberus console, the
  object store) point at `*.localhost` and do not open remotely; share that module too if
  needed (the shared landing page's product cards are the exception: they follow the shares,
  above). Links inside emails point at the local names as well.
- **One rate-limit bucket.** Everyone using a share arrives from the tunnel's address, so they
  share the per-address sign-in limits and lockout.
- **How it stays safe:** the module accepts the share's exact address as its own origin, and
  the share's code for sign-in, only while that share runs (`SHARE_ORIGINS`,
  `SHARE_SIGNIN_CODE`, written for the `local` target only); every app refuses `999999` for
  anything that came through Cloudflare. Details:
  knowledge/remote-share.md.
- **Servers** (beta, production, any remote target) have real addresses; `share` refuses them.

#### DigitalOcean

- **Host:** a Droplet (2 vCPU / 4 GB is a comfortable start), Ubuntu LTS, your SSH key. Add a
  Cloud Firewall that allows 22, 80 and 443.
- **Storage:** Spaces in the same region. `S3_ENDPOINT=https://<region>.digitaloceanspaces.com`,
  with Spaces access keys in `S3_ACCESS_KEY` / `S3_SECRET`.
- **BAA:** check DigitalOcean's current position **before** any PHI goes there. If no BAA is
  signed, use DigitalOcean for beta with test data only.

#### AWS

- **Host:** EC2 (t3.medium or larger), Ubuntu LTS, an Elastic IP. The security group allows 22
  (from your address only), 80 and 443. Encrypt the EBS volumes.
- **Storage:** S3 with default encryption (SSE-S3 or SSE-KMS), versioning and Block Public Access.
  `S3_ENDPOINT=https://s3.<region>.amazonaws.com`. Use an IAM user or role scoped to the
  bucket(s).
- **BAA:** accept the AWS BAA in AWS Artifact, and use only HIPAA-eligible services for PHI.

#### Azure

- **Host:** a Virtual Machine (B2s or larger), Ubuntu LTS, a static public IP. The network
  security group allows 22 (from your address only), 80 and 443. Encrypt the disks.
- **Storage:** the platform speaks the S3 API. Use an S3-compatible gateway in front of Blob
  Storage, or an S3-compatible service; `S3_ENDPOINT` is then that gateway's https URL.
- **BAA:** Microsoft's BAA covers in-scope services through its product terms. Confirm each
  service you use is in scope.

#### Google Cloud

The `gcp` target.

- **Host:** a Compute Engine VM (e2-medium, 2 vCPU / 4 GB, or larger), Ubuntu LTS, a reserved
  static external IP. VPC firewall rules allow 22 (from your address only), 80 and 443: the
  VM's "Allow HTTP/HTTPS traffic" boxes add the last two, and the default network's
  `default-allow-ssh` rule opens 22 to everyone, so narrow its source to your address. Disks
  are encrypted by default.
- **Login and key:** Compute Engine turns SSH password login off, so `deploy.ps1 setup-key`
  does not work there. Instead, add the contents of `Installer\.ssh\id_ed25519.pub` to the VM's
  SSH keys (the VM's *Edit → Security and access → SSH keys*, or the project's *Metadata → SSH
  keys* for every VM) and type the login as its user name (`/target` drafts `deploy`). Google
  creates that user with sudo rights. Then, once, from the VM's browser SSH window, give it a
  password with `sudo passwd <login>`: that is `<PFX>__DEPLOY_PASSWORD`, which the install feeds
  to `sudo`. If you use OS Login instead of metadata keys, the login is your OS Login user name.
- **Storage:** Cloud Storage through its S3-compatible XML API.
  `S3_ENDPOINT=https://storage.googleapis.com`, `S3_REGION=auto`. Create the bucket(s) in the
  same region as the VM, turn on uniform bucket-level access, keep public access prevention on,
  and set CORS to `https://app.<domain>` (`gcloud storage buckets update gs://<bucket>
  --cors-file=cors.json`). Then create a service account with *Storage Object Admin* on those
  buckets only, and under *Cloud Storage → Settings → Interoperability* an HMAC key for it: the
  access ID goes in `S3_ACCESS_KEY`, the secret in `S3_SECRET`. Data is encrypted at rest by
  default; add a customer-managed key (CMEK) if your policy asks for one. Turn on object
  versioning.
- **BAA:** accept Google Cloud's BAA in the Cloud console (it covers the listed services only;
  Compute Engine and Cloud Storage are on it), and confirm every other service you use is too.

#### A self-managed Linux box

The `linux` target.

- **Host:** any Linux host with a static public IP, or ports 80/443 forwarded to it.
  `install.bat` sets up Docker and the OS firewall (ufw, firewalld or iptables).
- **Storage:** SeaweedFS on the host (`storage-s3`; leave `S3_ENDPOINT` empty, alpha only), or any
  S3-compatible endpoint over https.
- **Compliance:** there is no provider BAA. You own physical security, disk encryption (LUKS),
  backups and their retention, and patching.

#### Sizing a host and its databases

Every environment runs on one host, so its memory has to hold everything at once. The figures
below are a rough guide. Check them on a running install with `docker stats`.

| What | Plan for about |
|---|---|
| The framework's stacks (router, Support and its MariaDB, Cerberus and its Postgres, mail, the monitors) | 1.5 GB |
| The product (`product-app`) | 0.25 GB |
| Each MongoDB (`product-db`, a module's `<key>-db`) | its cache + 0.25 GB |
| Each registered module's app | 0.25 GB |
| Each Postgres of a module | 0.25 GB |
| The document converter (`PRODUCT_CONVERTER=on`) | 1 GB |
| A local model (`PRODUCT_LLM`) | the model's size + 1 GB (or a GPU host, below) |

Then leave about a quarter of the host free for the operating system, Docker and spikes.
Example: the framework, the product (cache 0.5 GB) and two Mongo modules (cache 0.25 GB each) come
to about 1.5 + 0.25 + 0.75 + 2 × (0.25 + 0.5) = 4 GB, so a 4 GB host is tight and a 6–8 GB one is
comfortable.

- **Local** (alpha): your workstation (16 GB works, 32 GB is comfortable; *4.2*). The default caps
  keep every MongoDB small, so you rarely change anything here.
- **DigitalOcean, AWS, Azure, Google Cloud:** the 4 GB sizes named above (2 vCPU / 4 GB,
  t3.medium, B2s, e2-medium) fit the framework, the product and one or two modules. Go to 8 GB for
  more modules, the converter or a busy production.
- **A self-managed Linux box:** the same arithmetic, against the memory you give the platform.

**The settings** (in `secrets.env`, per environment with the `<ENV>__` prefix, applied at the next
install or `reconfig`):

- **Without them, each MongoDB plans its cache for about half of the host's memory.** Several
  MongoDBs on one host would then plan for more memory than the host has. So every one is capped:
  - `PRODUCT_DB_CACHE_GB` is the product's (default 0.5);
  - `MONGO_CACHE_GB` is each registered module's (default 0.25, MongoDB's smallest);
  - `<KEY>_DB_CACHE_GB` sets one module's (e.g. `ORDERS_DB_CACHE_GB=1`).

  Raise a cap for a database whose working set (its often-read data and indexes) is larger: a cache
  that is too small makes reads go to disk. Lower ones leave room for more modules.
- **Memory limits (optional):** `PRODUCT_DB_MEM_LIMIT`, `SUPPORT_DB_MEM_LIMIT`,
  `CERBERUS_DB_MEM_LIMIT` and `<KEY>_DB_MEM_LIMIT` (`512m`, `2g`; empty means no limit) stop one
  database from taking the host's memory from the rest. Set a limit to at least the cache plus
  0.25 GB, or the database is killed under load.

A bad value (a cache under 0.25 or not a number, a limit without its unit) stops the install and
names the key. A module's own `--wiredTigerCacheSizeGB` is replaced by the setting.

#### A GPU host for AI

A product with `ai:` runs its language model on the environment's own host ([Kits → LLM](kits/llm.md)).
Without a GPU it runs a small model for development only; real legal or medical work needs a GPU
host. `/target` asks each environment's GPU tier (24, 48 or 80 GB), suggests the provider's
instance and an image that already has the NVIDIA driver, and puts the steps in `TO_DO.md` —
first among them, asking the provider for GPU quota, which usually starts at zero. `/install`
checks the driver, adds NVIDIA's container toolkit if it is missing, and starts the model after the
rest of the product; a GPU or model problem is a warning, never a product outage.

#### Moving between targets

1. `/target <env> <target>`, or edit `<ENV>_TARGET`, `<ENV>_DOMAIN` and the
   `<ENV>__DEPLOY_HOST` / `<ENV>__S3_*` keys in `secrets.env` yourself.
2. Do the provider steps above. `TO_DO.md` lists them for the chosen target.
3. `/install <env>` (`deploy.ps1 install -Env <env>`).

Data does not move by itself: each environment has its own databases and object store. When an
environment moves **from one server to another** (a provider or host change), `/target` offers to
move its data and, if you agree, records the old server's details in `secrets.env`
(`MOVEFROM_<ENV>__*`). Then, after `/install <env>` on the new server:

1. **Dry run:** `.\deploy.ps1 move-data plan -Env <env>` checks both servers and shows the size of
   every database, volume and bucket, and a rough downtime. Nothing is stopped or copied. It also
   warns when `CERBERUS_DATA_KEY` or `SUPPORT_PII_KEY` is not pinned in `secrets.env`: the moved
   data is sealed with the old server's keys, so pin both (from the old server's
   `/var/lib/nxframework/secrets/`), re-run `/install <env>` on the new server, then move. The move
   itself refuses until they are pinned.
2. **Health data:** a signed BAA with the new provider first.
3. **The move,** in a downtime window: `.\deploy.ps1 move-data -Env <env> -Yes`. The old site's apps
   stop; its databases (product, Support, Cerberus) and the Support mail spool are exported,
   encrypted with a one-time key, and copied over SSH; the new server restores them, counts every
   collection, table and file, and starts its apps only if every count matches. Then the buckets
   are copied provider to provider and compared.
4. **DNS:** point `<domain>` and its subdomains at the new server.
5. **Rollback period:** the old server stays stopped with its data untouched.
   `.\deploy.ps1 move-data thaw-old -Env <env>` brings it back and lists what it started (a
   retried move keeps the full list, so nothing is left stopped). When you no longer need it, delete
   it and its buckets at the provider, then `/target <env> forget-old`.

Nothing moves from or to a local install (it holds test data only): export and import data
explicitly there ([5.4](#_54-backups)), and never copy real records down to a local install.

### 5.2 Installing and reconfiguring

Three deploy verbs:

```
install.bat   = PROVISION (rare, all stacks)     /install          (deploy.ps1 install -Env <env>)
reconfig.sh   = CONFIGURE (often, one stack)     /install reconfig (deploy.ps1 reconfig <stack> -Env <env>)
/make-it-so   = IMAGE (per module; Watchtower pulls it on servers)
```

`deploy.ps1` directly, from `Installer\`:

```powershell
.\deploy.ps1 install -Env alpha                 # local (alpha's target): install on this machine
.\deploy.ps1 install -Env alpha -LocalBuild     # ...building the images from this workspace
.\deploy.ps1 setup-key -Env production          # ONE-TIME per host: append the public key (prompts for the password once)
.\deploy.ps1 install -Env production            # stage, copy over SSH, run install.bat as root
.\deploy.ps1 reconfig support -Env production   # one stack (support, cerberus or product)
.\deploy.ps1 watchers -Env production           # reinstall the shared Watchtower (servers only)
.\deploy.ps1 push -Env beta                     # upload the toolchain only, run nothing
.\deploy.ps1 check-images -Env beta             # are the published images built from this workspace? (read-only)
.\deploy.ps1 install -Env beta -RequireFresh    # stop, instead of warning, when one is not
.\deploy.ps1 move-data plan -Env production     # after a server-to-server /target: what would move (dry run)
.\deploy.ps1 move-data -Env production -Yes     # move it (Moving between targets, above)
```

**An install runs the published images, not your folders.** A server, and a local install
without `-LocalBuild`, pulls each module's image under the environment's tag (`:alpha`,
`:beta`, `:prod`). Only rebuilding the image changes the code inside it: the router's nginx
templates and landing page, a service's code. `install.bat` rewrites only the stack files
(compose, environment files, certificates). So before every install that pulls, `deploy.ps1`
checks each module's image (`Installer\image-freshness.ps1`). It asks GHCR, read-only with the
token from [2.6.4](#_264-the-personal-access-token-ghcr_user--ghcr_token), which commit the image
was built from, and compares it with the last commit to the module's folder:

| Status | Means | Do |
|---|---|---|
| **fresh** | the image holds the folder's last commit | nothing |
| **STALE** | the folder changed after the image was built | `/make-it-so` in that module; for beta or production then `/promote <module> beta\|prod` |
| **unpublished** | no image under that tag yet | publish it, or ignore it for a module not deployed yet |
| **unknown** | no access (see the reason), or the build commit is not in this clone (`git fetch`) | fix the reason |

`/install` shows the list first and, when something is STALE, asks whether to publish first,
install anyway or stop. `deploy.ps1 install` on its own only warns, unless you pass
`-RequireFresh`. Uncommitted changes in a module are in no image, and the check says so.
Between installs, Watchtower ([5.3](#_53-watchtower-image-auto-updates)) pulls a moved tag by
itself, so a router or service change reaches a server with `/make-it-so` (and `/promote`),
and no `/install` is needed unless a stack file must change.

- `-Env` defaults to `DEPLOY_ENV` in `secrets.env`. The `secrets.env` that travels is a copy with
  `DEPLOY_ENV` set to the chosen environment, so you never edit the workspace file to switch.
- **SSH hosts:** key-based login with the native OpenSSH client. `DEPLOY_HOST`, `DEPLOY_USER`,
  `DEPLOY_SSH_KEY` and `DEPLOY_PASSWORD` (usually as `PROD__DEPLOY_HOST`, …) live in
  `secrets.env`. `install`, `reconfig` and `watchers` run `sudo -S` and feed `DEPLOY_PASSWORD` over
  stdin, never on the command line. `setup-key` only **adds** a key; it does not touch
  `sshd_config` or disable password login. If the host has `Defaults requiretty` in sudoers, the
  stdin-sudo path fails ("must have a tty").
- **Generated secrets** (such as `CERBERUS_ADMIN_SECRET`): when blank in `secrets.env`,
  `install.bat` generates them, stores them on the host, warns you to pin them and never prints
  them. Later runs reuse the stored value; a new one is made only on request
  (`deploy.ps1 install -Env <env> -Rotate <KEY>[,<KEY>]` or `-Rotate all-generated`). Which keys,
  what rotation refuses, and what to do after a rotation:
  Installer/README.md.

### 5.3 Watchtower: image auto-updates

Every deployable app container on a server auto-updates through **one shared
[Watchtower](https://containrrr.dev/watchtower/) container**. Watchtower only **pulls**: a source
change reaches a server only after that module's image is pushed with `/make-it-so` (each module
builds and pushes its own `ghcr.io/nxproject/nxframework_<image>` from its own folder). Local
installs have no Watchtower.

**Coverage is a name list, not labels.** `install.bat` and `install-watchers.sh` start Watchtower
with an explicit list of app container names (for example `router-app router-mail support-app
cerberus-app mail-smtp`), built from those actually present on the host. It updates exactly
those and ignores everything else. That list is `APP_CONTAINERS` in `Installer/appenv.lib.sh`,
the one place both scripts read, for the registration and for the coverage report.

> Why: the older opt-in label (`com.centurylinklabs.watchtower.enable: "true"`) had to be on the
> *deployed* compose file on the server, which is a separate file from the repo's compose and
> drifted without the label, so a stack silently never updated. A name list cannot drift: if the
> container exists, it is watched. App composes may still carry the label; it is harmless and
> unused. The list itself was once spelled out in both scripts and drifted too, which is why
> there is now one copy. Watchtower also replaced per-stack systemd timers, whose start timeout
> could kill a slow image pull mid-download; a long-running container has no such timeout, and a
> slow pull simply lands on a later poll.

**Adding a stack:** add its `<name>-app` container to `APP_CONTAINERS`, then re-run the
installer. No compose label is needed. The product's container, `product-app`, is already in the
list; `/new-module` adds any further module.

Rules:

1. **Only app containers go in the list.** Databases (MariaDB, Postgres, Mongo, Redis), the object
   store `storage-s3`, nginx and certbot are deliberately left out: only an app image is safe to
   hot-swap. `appenv.lib.sh` asserts it, and adding a stateful container aborts the run rather
   than let Watchtower restart a database.
2. **Never let the list be empty.** An empty list makes Watchtower watch EVERY container; the
   scripts floor it to one app container that always exists after an install.
3. **The image must be pullable** from a registry Watchtower can reach and sign in to (GHCR
   through the host's mounted `docker login` config, or Docker Hub). A container running a
   locally-built-only image has no registry digest to compare, so Watchtower cannot update it.

**Running and checking it:**

- Full install, `/install <env>` (`sudo bash install.bat` on the host), also recreates the
  stacks. **Re-running it re-points Watchtower at every app container on the host**: the
  one-command fix when a stack isn't updating.
- Watcher only, fast: `/install watchers <env>` (`deploy.ps1 watchers`, or
  `sudo bash install-watchers.sh` as root from a folder with `secrets.env`). It tears down any old
  timers, (re)starts Watchtower with the name list and prints what is watched, without recreating
  stacks.
- Poll interval: `UPDATE_INTERVAL` in `secrets.env` (default `5min`).
- Registry sign-in: Watchtower mounts the host's `docker login` config read-only; without one,
  `install.bat` writes `/etc/watchtower/config.json` (mode 0600) from `GHCR_USER` / `GHCR_TOKEN` and mounts
  that instead. The token never goes on a command line or into the container's environment.
- Image: `nickfedor/watchtower:1.20.2` by default (the maintained fork; upstream
  `containrrr/watchtower` stopped at 1.7.1); override with `WATCHTOWER_IMAGE`.
- Tail it with `docker logs -f nxframework-watchtower`. A healthy session line reads `Scanned=N Updated=M`,
  where N is the number of watched app containers (not 1).
- Verify coverage any time (it reads the same single list, so it cannot disagree):

  ```bash
  . ./appenv.lib.sh
  for c in $APP_CONTAINERS; do
    docker inspect "$c" >/dev/null 2>&1 && echo "present: $c"
  done
  docker logs --tail 3 watchtower   # Scanned=N should equal the count above
  ```

**Image tags, never `:latest`.** Every stack's compose pins `:$APP_IMAGE_TAG`, resolved by
`install.bat` from `DEPLOY_ENV` in `secrets.env`, which is required and has no default: `alpha` →
`:alpha`, `beta` → `:beta`, `production` → `:prod`. `install.bat` writes each compose with a
non-pullable `:PENDING_ENV_TAG` placeholder and rewrites it on disk (`retag_compose`), dying if any
placeholder is left, so a compose can never ship a floating tag. Watchtower takes no tag argument:
it follows whatever tag each watched container was started with. **Do not "fix" anything back to
`:latest`**: a shared mutable tag would make alpha, beta and production pull the same image.

| Stack | Watched container | Image |
|---|---|---|
| router | `router-app` | `ghcr.io/nxproject/nxframework_router:$APP_IMAGE_TAG` |
| router | `router-mail` | `ghcr.io/nxproject/nxframework_router:$APP_IMAGE_TAG` (the router's mailer, same image) |
| Support | `support-app` | `ghcr.io/nxproject/nxframework_support:$APP_IMAGE_TAG` |
| Cerberus | `cerberus-app` | `ghcr.io/nxproject/nxframework_cerberus:$APP_IMAGE_TAG` |
| mail | `mail-smtp` | `ghcr.io/nxproject/nxframework_mail:$APP_IMAGE_TAG` |
| Product | `product-app` | `ghcr.io/nxproject/nxframework_product:$APP_IMAGE_TAG` (once the image exists) |
| Product | `product-db` | `mongo:7.0` (third-party, so never watched; it starts with `product-app`) |

The authoritative set is the `APP_CONTAINERS` line in `appenv.lib.sh`; read it, not this table,
when checking coverage.

### 5.4 Backups

| Environment | Data | Backup |
|---|---|---|
| alpha | **synthetic** | none needed: it rebuilds from `install.bat` and `seeds/` |
| beta (QA) | **synthetic** | provider snapshots (on DigitalOcean, a checkbox) |
| production | real | **managed database backups with point-in-time recovery (PITR)**, plus a backup vault (e.g. AWS Backup) for the **≥6-year retention** that automated backups cannot hold (they cap at 35 days). Design it in the production plan, and set it up before production holds anything you can't recreate |

**Rehearse the mechanism you will actually use, in the environment that will use it.** Running a
nightly dump on alpha "to rehearse disaster recovery" rehearses a mechanism production does not
run, and teaches nothing about a managed snapshot or PITR. A restore nobody has executed is a
hypothesis.

#### The database capture tool

`install.bat` §8c installs `/usr/local/bin/nxframework-backup.sh`, an **on-demand** capture tool,
not a backup system: no timer, no cron entry, no retention, by design. It is generated by
`install.bat` like everything else: edit §8c and re-run the install, never the script on the
server. It is for two deliberate, occasional jobs:

1. **Capturing a hand-built test corpus** before you wipe or rebuild a host. Hand-entered tenants,
   users and billing configuration represent real hours; `seeds/` doesn't cover them.
2. **Moving data between environments** (for example from DigitalOcean to AWS). Logical dumps are
   engine-native and portable; a provider snapshot isn't.

It cannot and must not be used on managed production databases (there is no container to
`docker exec` into); automated backups with PITR beat a nightly dump outright.

```bash
sudo /usr/local/bin/nxframework-backup.sh     # -> /var/backups/nxframework/<UTC timestamp>/
ls -l /var/backups/nxframework/               # what you have captured
```

- Exit 0: every database present was captured. Exit 1: something failed (details on stderr and in
  `journalctl -t nxframework-backup`). `BACKUP_DIR` (default `/var/backups/nxframework`) is the
  only setting, in `secrets.env`.
- **Nothing is ever pruned.** Delete old captures by hand.

| Stack | Container | Engine | File |
|---|---|---|---|
| Support | `support-db` | mariadb:10.11 | `support-mariadb.sql.gz` |
| Cerberus | `cerberus-db` | postgres:16-alpine | `cerberus-postgres.sql.gz` |
| Product | `product-db` | mongo:7.0 | `product-mongo.archive.gz` |
| Imaging (only with `IMAGING=on`) | `imaging-db` | postgres:16-alpine | `imaging-postgres.sql.gz` |

Plus a `MANIFEST.txt`. A stack that isn't on the host is skipped, not failed. A new database
container goes into `install.bat` §8c and this table.

- **Databases only.** Document bytes live in object storage (SeaweedFS `storage-s3` on alpha, S3 or
  an S3-compatible store elsewhere), not on database volumes, and are not captured.
- **Credentials never touch disk.** MariaDB's root password is read from the container's own
  environment inside the exec'd shell; Postgres dumps over the container's local socket as
  `$POSTGRES_USER`; MongoDB's root password goes to `mongodump` in a temporary file on the
  container's memory disk, removed right after.
- **Encryption keys are deliberately not captured.** They live in each app's `app.env`; storing
  them beside the data would let one stolen archive yield both ciphertext and key. The converse
  trap: **a capture restored without those keys gives unreadable ciphertext, and looks like a
  clean restore until you open an encrypted field.**
- **Failures are loud.** An empty or implausibly small dump (under 200 bytes) is a failure (an
  empty-but-healthy database dumps to a few hundred bytes, an empty gzip stream to 20–30). A dated
  folder with no dumps is deleted rather than left as a decoy. Any failure exits non-zero and
  logs `user.err` to syslog.

**Restoring:**

```bash
gunzip -c support-mariadb.sql.gz | docker exec -i nxframework-support-db mariadb -uroot -p"$PW"
gunzip -c cerberus-postgres.sql.gz | docker exec -i nxframework-cerberus-db psql -U postgres
gunzip -c imaging-postgres.sql.gz | docker exec -i nxframework-imaging-db psql -U postgres
gunzip -c product-mongo.archive.gz | docker exec -i nxframework-product-db sh -c \n  'mongorestore --archive -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin'
```

This was verified on 2026-07-16 by a round trip against the real engines (seeded data → capture →
restore into fresh empty containers → exact values returned), with both failure paths tested.
The MongoDB capture was verified the same way on 2026-12-03. That is the bar.

> Why a tool and not a timer: it was first built as a nightly systemd timer, after a
> disaster-recovery document was found to prescribe nightly off-host dumps that nothing performed.
> The finding was right and the fix wrong: the environments holding real data use managed
> databases, so the real gap is production-side design (automated backups, PITR, a vault for
> ≥6 years), not a timer on a host full of test data. The timer was removed the same day; the
> script stayed for the two jobs above.

#### The Inbox nightly backup

The webmail (the mail module's Inbox, on Cloudflare D1 and R2) is not covered by the capture
tool. `install.bat` §7q installs a separate nightly `mail-inbox-backup` timer on the server that
deploys the Inbox (`MAIL_INBOX_DEPLOY_ENV`). It exports the Inbox database and copies its mail
objects to the `mail-inbox-backup` bucket (`MAIL_INBOX_BACKUP_S3_BUCKET`) in that environment's
object store, keeping each copy for `MAIL_INBOX_BACKUP_RETENTION_DAYS` (1–3650).

- **Built-in store** (alpha on a server): the install makes the bucket and a key limited to it; set
  `MAIL_INBOX_BACKUP_S3_SECRET`.
- **Provider store** (`S3_ENDPOINT`): create the bucket and a key that can read, write, list and
  delete in it and nowhere else, and set `MAIL_INBOX_BACKUP_S3_ACCESS_KEY` and
  `MAIL_INBOX_BACKUP_S3_SECRET` (never the `S3_*` or `PRODUCT_S3_*` key). The install proves the key
  lists the bucket before it installs the timer.

- It needs `MAIL_CF_BACKUP_TOKEN` in `secrets.env`: a Cloudflare token with **D1 Edit only**
  ([2.7](#_27-domain-cloudflare-and-email), step 6). It is kept on the server, which is why it must
  never be the deploy token.
- Leave it empty and there is no Inbox backup: `install.bat` warns and skips (or removes) the
  timer.
- Failures reach Support (`InboxBackupUnitFailed`, and the backup's own reports). Details:
  `mail/_my_stuff/generated_docs/operations.md`.

### 5.5 Security incidents

When personal information may have been exposed, changed or lost, follow
[reference/INCIDENT_RESPONSE.md](reference/INCIDENT_RESPONSE.md). It covers:

- **Roles,** to name before launch: the incident lead, the security officer
  (`SECURITY_OFFICER_EMAILS`), counsel and an executive.
- **The first hour,** and how to **contain** an incident with the platform's own levers: stop one
  module's container (the router shows its maintenance page), switch a feature or AI off, rotate a
  secret through `secrets.env` and `/install`, roll an image back with `/promote`.
- **The evidence to keep:** Support's error log, the tenants' audit trails, the system access
  log, request logs, snapshots, and the image tags that were running.
- **The clocks,** for every law the legal pages can cover (GDPR 72 hours, HIPAA at most 60 days,
  LGPD 3 business days, the US states' "most expedient", …), and who is told: the tenant, for
  data we process for it; the authorities and the people, for our own.
- **Notice templates** for an authority, a tenant and the people affected.
- **Support's incident register**, the **Incidents** tab in Support (admins only): open an
  incident with the time you became aware and what it touched (laws, systems, kinds of data,
  tenants); the list shows each one's next deadline and the 72-hour mark. On an incident's page,
  mark it contained, close or reopen it, record decisions and the notices you sent (a notice to the
  right recipient under a law marks that law's deadline met), and read its timeline. Text is
  scrubbed of personal details: describe what happened and whose tenant, never who. Every change
  is audited.

Counsel decides who is notified and when; the runbook gives them the facts. The legal pages' Data
& Compliance page tells the public the same commitments, for the flags you have on.

### 5.6 Vulnerability reports and patching

Anyone who finds a security weakness can find out how to tell you: every site serves
`/.well-known/security.txt` with your security contact (`router/legal/legal.json`
`business.securityEmail`), and the legal pages include a **Security and Vulnerability
Disclosure** page. That page makes promises, so keep them:

- **Answer each report within 3 business days**, then reproduce it and rate it (critical, high,
  medium, low).
- **If personal data may have been exposed, it is an incident:** follow [5.5](#_55-security-incidents).
- **Fix and ship:** a critical issue within 7 days, a high one within 30 days, others in the next
  release. `/audit-npm` fixes vulnerable dependencies; `/make-it-so` ships the image to alpha,
  and `/promote` moves it to beta and production.
- **Base images:** Support, Cerberus and mail pin exact Node images, so a fix in Node reaches you
  only when you raise the pin. Check when you run `/audit-npm`.

The whole process, the timelines and the laws that may apply (the EU Cyber Resilience Act, NIS2):
[reference/PATCHING.md](reference/PATCHING.md).

`security.txt` carries an expiry date, as the standard requires. The router sets it 180 days
ahead (`SECURITY_TXT_DAYS`) each time it starts and keeps moving it forward while it runs.

### 5.7 Signing in and the idle lock

Every sign-in on the platform (Support, the Cerberus console, the Inbox, the product) is **one
screen**: email and the current authenticator code together. There are no passwords, and no
"trust this browser": each sign-in needs a code.

**Stepping away locks the station; it does not sign you out.** After a stretch without activity
(`SESSION_IDLE_MINUTES`, the Inbox's `APP_SESSION_IDLE_MINUTES`) the screen is
covered by a lock and the page under it keeps what you were doing, a half-typed form included.
Enter your **current authenticator code** to carry on (on a local install, `999999`). **Lock** in
the header (Support, the Cerberus console; the Inbox's settings menu) locks it at once. Every
module does this the same way, with the same screen and the same words: the timeout is one
platform rule, not a per-module setting.

**How long the stretch is depends on your compliance.** It is **30 minutes**, or **15 minutes**
when `workspace.json` `compliance` holds `cmia` (California medical information; `/use-framework`
asks for it). You do not set it per module: `/install` reads `compliance`, and every module with a
sign-in (Support, the Cerberus console, the Inbox, the product and the modules you add) gets the
same window. The install log says which one: `Idle lock: 15 min (compliance allows at most 15)`.
To lock sooner, set a shorter `SESSION_IDLE_MINUTES` in `Installer/secrets.env` (whole minutes).
A longer value than compliance allows is cut to the limit, with a warning. Adding or removing
`cmia` takes effect at the next `/install`.

- The server holds the lock: while locked, the session answers nothing but the unlock, so the
  cookie is useless to anyone at the desk.
- Five wrong codes end the session, and the sign-in screen comes back. A code you already used
  is refused but not counted, and so is a try while your account's sign-in is locked out.
- The session still ends 12 hours after sign-in (`SESSION_TTL_HOURS`), locked or not, and on
  sign-out.
- If your account's sign-in is locked by wrong codes (yours or someone else's), unlocking waits
  too; an admin can clear it (Cerberus: `bootstrap-unlock`, [modules/cerberus.md](modules/cerberus.md)).

The rule every app follows: knowledge/session-lock.md.

---

## Appendix: where things live

| Path | What it is |
|---|---|
| `<root>\` | The project: one git repo, `github.com/NXOrganization/nxframework` |
| `<root>\workspace.json` | The project's identity (name, slug, domain, owner, repo, image prefix) and environment targets |
| `<root>\CLAUDE.md` | The project-wide rules for Claude |
| `<root>\TO_DO.md` | Every manual step still open (written by `/use-framework`) |
| `<root>\README.md` | The repo's front page: how to get in, and where to start |
| `<root>\setenv.bat` | Prepares a Windows machine: checks for and installs the tools ([chapter 1](#_1-getting-the-framework)) |
| `<root>\clone.bat`, `clone.sh` | A fresh copy for a new project, Windows and Linux/macOS ([1.3](#_13-clone-a-new-project-of-your-own)) |
| `<root>\Documentation\USER_GUIDE.md` | This guide |
| `<root>\Documentation\index.html`, `.nojekyll` | A [docsify](https://docsify.js.org) viewer that serves the Documentation folder as a website (e.g. GitHub Pages), opening on this guide |
| `<root>\.github\workflows\publish-docsify.yml` | **The framework's repository only.** A project made from the framework does not have it (`/use-framework` deletes it, `/framework-update` never brings it in) and never publishes or updates the framework's documentation; the job also skips itself in any other repository. GitHub Action: on every push to `main` that touches `Documentation/`, copies that folder (and nothing else) into the public Pages repo `NXOrganization/nxframework-docs` (site: https://nxorganization.github.io/nxframework-docs/), then fixes the copy's links for docsify: links that leave `Documentation/` or point into the private repo keep their words but lose the link, subfolder links and numbered-heading anchors are corrected, folders get an index page, and missing targets are reported as warnings. Needs the Actions secret `PAGES_DEPLOY_TOKEN` (a fine-grained PAT with Contents read/write on that repo only) |
| `<root>\Documentation\OVERVIEW.md` | What the platform is |
| `<root>\Documentation\modules\` | One user guide per module: [router](modules/router.md), [Product](modules/product.md), [Support](modules/support.md), [Cerberus](modules/cerberus.md), [mail](modules/mail.md), [Storage](modules/storage.md), [Installer](modules/installer.md): what it does for you, what you set, everyday jobs, checks and fixes |
| `<root>\Documentation\MAINTAINERS_GUIDE.md` | Changing the platform code itself: where each kind of change goes, the verification gate, the end-to-end test |
| `<root>\Documentation\examples\` | Worked examples: [stores/](examples/stores/), a whole first project from spec to build plan ([3.5](#_35-example)) |
| `<root>\Documentation\reference\` | Deep dives: [devsite commands](reference/DEVSITE_REFERENCE.md), [the fork playbook](reference/FORK_PLAYBOOK.md), [upgrade notes](reference/UPGRADE_NOTES.md) (framework changes your own code may have to follow; `/framework-update` shows them), [the Cloudflare checklist](reference/CLOUDFLARE_SETUP.md), [sharing a local install through a Cloudflare tunnel](reference/SHARE_TUNNEL.md), [the incident runbook](reference/INCIDENT_RESPONSE.md), [patching and vulnerability reports](reference/PATCHING.md), [the controls map for SOC 2 and ISO 27001](reference/CONTROLS_MAP.md) |
| `<root>\Documentation\kits\` | The kits, for people building and running products: what each gives, how to turn it on, its settings and how to check it ([3.10](#_310-kits-optional-building-blocks)) |
| `<root>\_handoffs\` | The cross-module mailbox (`INDEX.md`, `README.md`); empty in a new clone or fork |
| `<root>\knowledge\` | The knowledge base: the rules every module follows, one file each (INDEX) |
| `<root>\kits\` | The kits modules copy, each module only the parts it uses (README) |
| `<root>\kits\ui_default\` | The default UI kit every full app copies ([3.9](#_39-the-standard-product-ui)) |
| `<root>\kits\doc-kit\` | The document tools (PDF, Word, video) an app copies when it declares `documents` ([Documents](#documents)) |
| `<root>\kits\mcp-kit\` | The Markdown text of every record document and the MCP server AI agents read it through, copied when an app declares `mcp` ([Documents](#documents)) |
| `<root>\kits\docboard-kit\` | The documents of every record on one page and on the dashboard (labels, saved views, bulk edit), copied when an app declares `docboard` ([Documents](#documents)) |
| `<root>\kits\service-kit\` | The signer and verifier every module copies for its calls to other modules ([3.7](#_37-what-the-platform-gives-the-product)) |
| `<root>\claude_commands\`, `claude_skills\` | The project's commands and skills (installed into `%USERPROFILE%\.claude\`) |
| `<root>\Installer\` | `install.bat`, `deploy.ps1`, `wsl-docker.ps1` (Docker in WSL for every Windows tool), `appenv.lib.sh`, `reconfig.sh`, `install-watchers.sh`, `platform-modules.mjs` (compiles the modules' `platform.json` at deploy), `import-module.mjs` (the engine of `/import-module`), `secrets.env` (never committed), `secrets.env.template`, `local-ca.pem` (after a local install), `.ssh\` (the deploy key), `devsite.bat`, `fork.bat` (and their Linux twins `devsite.sh`, `fork.sh`), `framework-update.mjs` (the engine of `/framework-update`), `image-freshness.ps1` (the image check before an install); its README |
| `<root>\Product\` | Your product: `functionality.txt`, then the module `/new-module` builds |
| `<root>\router\legal\` | Your legal documents (`legal.json` + one Markdown file each), served at `/legal/` on every site and linked from every login ([legal pages](#legal-pages-notices-and-launch-checks)) |
| `<root>\PROVENANCE.md` | Who owns what: the framework's owner and the project's, and everything that is someone else's (generated from `provenance.json` and `provenance.project.json`) |
| `<root>\THIRD_PARTY_NOTICES.md` | Every third-party package, library, base image and font each image ships, with its licence; regenerate with `node Installer/third-party-notices.mjs` |
| `<root>\sbom\` | One SBOM per image (`<image>.cdx.json`, CycloneDX 1.5), written by the same command |
| `<root>\<Module>\CLAUDE.md` | That module's rules for Claude |
| `<root>\<Module>\_my_stuff\` | Notes, playbooks, audits and generated docs. Never shipped in an image |
| `<root>\<Module>\_my_stuff\generated_docs\` | That module's maintainer documentation |
| `%USERPROFILE%\.claude\CLAUDE.md` | Your global rules |
| `%USERPROFILE%\.claude\commands\`, `skills\` | The installed commands and skills |
| `%USERPROFILE%\.claude\projects\<project>\memory\` | Claude's persistent memory for the project |
| `/var/backups/nxframework/` (server) | Database captures ([5.4](#the-database-capture-tool)) |
