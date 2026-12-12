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
  ([4.2](user-guide-4-working-with-the-application.md#_42-workstation-and-tools)).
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
| **Then** | open the folder in VS Code and run **`/use-framework`** ([chapter 2](user-guide-2-setting-up-your-project.md)); it writes **`TO_DO.md`**, every manual step left | use `C:\<WS_NAME>\Installer\devsite.bat` from now on; `devsite sync` keeps both sites current | run `devsite.bat setup`, then fill `Installer\secrets.env` from the template and `SECRET_FILES.md` |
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
   [chapter 1](#). Skip it if this machine already has the tools.
1. **Write your product spec first, if you can.** `clone.bat` asks for `functionality.txt`;
   [chapter 3](user-guide-3-creating-the-application.md) says how to write it. You can skip it and replace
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
      which `/framework-update` later starts, [2.14](user-guide-2-setting-up-your-project.md#_214-framework-updates)) in `workspace.json`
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
   [chapter 2](user-guide-2-setting-up-your-project.md).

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

Daily work with two sites is in [4.12](user-guide-4-working-with-the-application.md#_412-a-second-site-day-to-day). Every devsite command,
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

[NXframework User Guide](USER_GUIDE.md) · [2. Setting up your project](user-guide-2-setting-up-your-project.md) →
