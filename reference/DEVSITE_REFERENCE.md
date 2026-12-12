# devsite.bat reference

**Audience:** the platform owner and developers at a second site, when they need more than the
steps.
**Status:** matches `Installer\devsite.bat` (one repo for the whole workspace; root taken from the
script's location; GitHub owner, repo, GHCR account and image prefix read from `workspace.json`;
a new site starts from the GitHub invite alone, like `clone.bat`).

The steps (what moves how, preparing a new site as the owner, setting one up, and working with
two sites day to day) are in the user guide:
[chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#working-from-a-second-computer-or-place-devsite)
and [chapter 14](user-guide-14-work-with-other-modules-and-sites.md#work-from-a-second-site-day-to-day). This page
is the detail behind them: where the workspace goes, every command, the repo layout, security
and troubleshooting. Someone who only wants a copy of the code uses `clone.bat`
([chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#a-new-project-of-your-own-clone)); handing the whole platform to
another organization is a fork ([FORK_PLAYBOOK.md](reference/FORK_PLAYBOOK.md)).

**Project identity.** Four values decide where things live, and devsite.bat reads them
from `<root>\workspace.json`:

| Variable in devsite.bat | `workspace.json` key | Meaning | Placeholder |
|---|---|---|---|
| `ORG` | `githubOrg` | GitHub account (a user or an org) that owns the repo. The key name is kept for compatibility. | `NXOrganization` |
| `REPO` | `repo` | The one repo that holds the whole workspace | `nxframework` |
| `GHCR_NS` | `ghcrNamespace` | GHCR account or org that owns the images | `nxproject` |
| `IMAGE_PREFIX` | `imagePrefix` | Put in front of every image name (may be empty) | `nxframework_` |

The repo is `github.com/<ORG>/<REPO>`, the Claude config repo is `<ORG>/<REPO>-claude-config`
(`CLAUDE_REPO`), and every image is `ghcr.io/<GHCR_NS>/<IMAGE_PREFIX><name>`. The values set at
the top of devsite.bat are only the defaults for a first run at a new site, before the clone
has brought `workspace.json`. A missing file or key keeps the default.

**On Linux: `Installer/devsite.sh`.** The same modes, prompts, files and sealed format, so a
Linux site and a Windows site unseal each other's `secrets.env.sealed`. Run it with
`bash devsite.sh [mode]` (no mode = `setup`). The differences:

- Docker is this machine's Docker Engine (`docker info` must work), not WSL 2. A missing tool
  is named with an install hint; nothing is installed for you.
- The root, when the script is not in `<root>/Installer`, is `~/<WS_NAME>`.
- `shortcuts` writes XDG `.desktop` launchers to the desktop folder (`SC_DIR` overrides).
- Node.js does the sealing, so `node` is needed for `seal-secrets` and `unseal-secrets`.
- The Claude config's drive-letter filter (`ccdrive`) is a pass-through: Windows paths in that
  repo stay as they are. A Linux site's Claude memory is keyed by its absolute path, so memory
  moves between sites whose roots match (`/x/y` on Linux matches `<drive>:\x\y` on Windows).

---

## Where the workspace goes

The workspace root (`<root>` on this page) is taken from the script's own location,
not from the current directory, so running it by full path from another folder gives
the same result:

- **Inside a workspace** — when `devsite.bat` sits in a folder named `Installer`,
  the root is the folder above it.
- **First run at a new site** — anywhere else (the folder `devsite.bat` was downloaded into),
  the root is `<drive>:\<WS_NAME>` on that folder's drive. `WS_NAME` (default
  `nxframework`) is set near the top of `devsite.bat`.
- **Override** — set `DEVSITE_ROOT` to use any other folder.

| Location of devsite.bat | Workspace |
|---|---|
| `C:\devsite-setup\devsite.bat` | `C:\<WS_NAME>` |
| `D:\Work\Acme\Installer\devsite.bat` | `D:\Work\Acme` |
| `E:\setup\devsite.bat` | `E:\<WS_NAME>` |

The root is the clone itself, so devsite only clones into a root that is **missing or
empty**. A root that is not empty and is not a clone (someone's work, or the older layout
with one repo per module) is never touched: devsite stops with `FAIL`. Move it aside, or set
`DEVSITE_ROOT`, then run devsite again. A root that is a clone of some other repo is
reported as `WARN` and not pulled.

Keep the root at the same path on both sites (only the drive may differ). The Claude
memory folders are keyed by that path, and the Claude config repo stores paths under
it with drive `D:`. A local git filter (`ccdrive`) shows those paths with this site's
drive when files are checked out, and writes `D:` back when they are committed. For
example, `D:<root path>\Installer\deploy.ps1` reads as `C:<root path>\Installer\deploy.ps1`
on a C: site, and the clone never looks modified just because the drive differs.

**Network paths** (`\\server\share`) are not supported.

---

## Command reference

General form:

```
devsite <command> [argument]
```

Run it from a Command Prompt, or double-click it to run `setup`.

| Command | Who | Purpose |
|---|---|---|
| `setup` | New site | First-time setup from the downloaded `devsite.bat` alone. This is the default. |
| `install` | New site | The full install: tools, sign-in, invite check, clone, bundle, secrets, shortcuts |
| `sync` | Both | Pull the workspace repo, the Claude config and the latest bundle |
| `check-secrets` | Both | List the secret files that are missing |
| `unseal-secrets` | New site | Decrypt `secrets.env.sealed` into `Installer\secrets.env`, and the Claude memory |
| `seal-secrets` | Owner | Encrypt `Installer\secrets.env` and the Claude memory with a password |
| `invite <user> [push\|pull]` | Owner | `push` (default): add a GitHub user to the repo and the Claude config repo, then list the packages to grant. `pull`: read-only access to the repo only. |
| `publish` | Both | Upload the sealed files and the untracked root files to GHCR |
| `images` | Both | Pre-pull the `:alpha` app images |
| `shortcuts` | Both | Recreate the desktop shortcuts |
| `list` | Both | Show the images, packages and shortcuts this site covers (registered modules included) |
| `help` | Both | Print this list |

Every command ends with `Done - N warning(s)` (exit code `0`) or
`Finished with N failure(s)` (exit code `1`). It is safe to run any command again.

---

### `devsite setup`

**This is the first-time entry point. Double-clicking `devsite.bat` runs it.**

It needs nothing but `devsite.bat` itself: the sealed secrets and Claude memory come from
the GHCR bundle.

1. Looks for a `*.sealed` file in the same folder as `devsite.bat` (the older way of
   handing over the secrets). None is needed.
2. Runs `install`. If a sealed file was found, it is put into place before the secrets are
   unlocked, so it takes precedence over the copy in the bundle.

When it was started by a double-click, the window stays open at the end.

---

### `devsite install`

The full installation. Each step is skipped when its work is already done.

| Step | What it does |
|---|---|
| **Tools** | Installs any missing tools with winget: Git, GitHub CLI, VS Code, Node.js LTS. New tools work in the same window, without reopening it. |
| **Docker** | After the clone: checks the Docker engine through `Installer\wsl-docker.ps1`, which is Docker Engine inside WSL 2 (Docker Desktop is not needed). It offers to install WSL 2 with Ubuntu, then Docker Engine, if missing, starts a stopped engine, and logs that engine in to GHCR with your GitHub sign-in. `sync`, `publish` and `images` check it too |
| **Git identity** | Asks for your name and email for commits, if Git does not have them yet, and sets them globally (`git config --global user.name` / `user.email`) |
| **Sign-in** | Signs you in to GitHub in the browser (`gh auth login --web`), connects Git to that account, and logs Docker in to `ghcr.io` with the same account |
| **Invite check** | `gh repo view <ORG>/<REPO>`. No access: stops with what to ask the owner for (your login, push access via `devsite invite <login>`, Write on `devsite-workspace`). Read-only access: a `WARN` that a second site needs push. |
| **Code** | Clones `<ORG>/<REPO>` into `<root>` itself. A root that is already that clone is pulled instead; see [Where the workspace goes](#where-the-workspace-goes) for the other cases. |
| **Claude config** | Clones the Claude config repo in place into `%USERPROFILE%\.claude`. Details are below this table. |
| **Bundle** | Downloads `devsite-workspace`: replaces the `*.sealed` files and adds the files that are missing. It never overwrites a file the clone already has. |
| **Secrets** | Unlocks `Installer\secrets.env` and the Claude memory if `secrets.env` is missing. Asks for the seal password (the owner gives it by phone or another channel). No sealed file in the bundle: a `WARN` telling the owner to seal and publish. |
| **VS Code** | Writes `all-projects.code-workspace`, which opens every module folder (and `_handoffs`) in one window |
| **Shortcuts** | Creates the desktop shortcuts. See `devsite shortcuts`. |
| **Report** | Lists the secret files still missing |

`%USERPROFILE%\.claude` already exists wherever Claude Code is installed, so the Claude
config cannot be a plain clone. Instead:

- The Claude config repo is **optional**. If it does not exist, or is not shared with you,
  devsite prints a `note` and carries on.
- The repo is set up in place. Every shared file (commands, skills, their docs) is checked
  out, and files that are not in the repo, such as credentials, settings and transcripts,
  are left untouched.
- **A `CLAUDE.md` you already have is kept.** If it differs from the shared one, it is
  marked so git ignores your copy. It is never synced and never committed over the shared
  one.
- The repo's `.gitignore` allows only the hand-maintained config, so `/commit-session`
  in `~\.claude` cannot pick up anything private.

At the end it prints:

```
Open everything in VS Code with:
   code "<root>\all-projects.code-workspace"
```

---

### `devsite sync`

**Run this daily, or whenever the other site has pushed work.**

- **Repo:** checks that the root's `origin` is `<ORG>/<REPO>`, then runs `git pull --ff-only`.
  - It **never merges** and never overwrites your local changes.
  - A repo that cannot fast-forward is reported as `WARN`. You resolve it in VS Code.
  - A root that is not a clone yet is cloned (only when it is missing or empty).
- **Claude config:** runs `git pull --ff-only` in `%USERPROFILE%\.claude`. If your own
  edits to commands or skills block it, it reports `WARN`. Commit them with `/commit-session` in `~\.claude`, then sync again.
- **Bundle:** downloads the latest workspace bundle, so you get new sealed files and any
  untracked root files. (A newer `devsite.bat` comes with the repo.)
- **VS Code:** rewrites `all-projects.code-workspace`.

> In a clone the bundle **replaces only the `*.sealed` files**; everything else in it is
> added only where the file is missing. It never deletes anything. Files git tracks,
> `_handoffs` included, travel through the repo.

---

### `devsite check-secrets`

Lists the git-ignored secret files the projects expect but that this machine is missing:

| File | Purpose |
|---|---|
| `Installer\secrets.env` | All platform configuration. Used to install the server. |
| `Support\.env` | Local Support run |

The list is `CC_SECRETS` in `devsite.bat`. Add a module's git-ignored secret files
there when it needs one to run locally.

If only `secrets.env` is missing and a sealed copy exists, it suggests running
`devsite unseal-secrets`.

---

### `devsite unseal-secrets`

Decrypts `<root>\secrets.env.sealed` into `Installer\secrets.env`.

- It asks for the password. Typing is hidden.
- A wrong password or a damaged file is **rejected**. Nothing is written.
- An existing `secrets.env` is first backed up, as
  a file named `secrets.env.bak-pre-unseal-YYYYMMDD-HHMMSS`.
- If `claude-memory.sealed` is also present, the same password restores the Claude
  memory into `%USERPROFILE%\.claude\projects\*\memory`. Files with the same name
  are overwritten. Folder names and the paths inside the files are changed to this
  site's drive.

Use it when the owner has published a new sealed file: run `devsite sync` first to get it
from the bundle (or put a file you were given in `<root>\`).

---

### `devsite seal-secrets`

**Owner.** Encrypts `Installer\secrets.env` into
`<root>\secrets.env.sealed`. With the same password, it also
encrypts the Claude memory of every project under the workspace root
(`%USERPROFILE%\.claude\projects\<drive>-<root key>*\memory`, where the key is the root
path with every non-alphanumeric character turned into `-`) into
`<root>\claude-memory.sealed`.

- It asks for the password twice. It must be at least 12 characters.
- The sealed files sit in the workspace root, and the root `.gitignore` ignores `*.sealed`,
  so `/commit-session` can never commit them.
- Afterwards, run `devsite publish` to include them in the bundle. That is how they reach
  the other site; nothing is emailed.

Seal again whenever `secrets.env` or the Claude memory changes. Use the same password, or tell the
other site the new one.

---

### `devsite invite <username> [push|pull]`

**Owner.** Gives a GitHub user access to the code.

1. Installs the GitHub CLI if it is missing.
2. Signs in if needed, then checks that the signed-in account is an **admin of
   `NXOrganization/nxframework`** (the owner account, or an org owner or repo admin); otherwise it stops.
3. Adds `<username>` as a collaborator on the repo. The person accepts at
   https://github.com/notifications.

What follows depends on the access level:

| Level | For | Also does |
|---|---|---|
| `push` (default) | A second development site | Adds the same push access on the Claude config repo, when it exists (otherwise a `note`). Then lists the 7 package settings pages (`devsite-workspace` plus the 6 app images, each with `IMAGE_PREFIX` in front), says what the person does next (download `Installer/devsite.bat` from the repo page and run it), reminds you to give the seal password by phone, and offers to open the pages in your browser. |
| `pull` | Someone who only gets a copy with `clone.bat` | Nothing else: no Claude config, no packages. Nothing to send either: they download `clone.bat` from the repo page; see [chapter 2 in the user guide](user-guide-2-get-your-own-copy-of-the-framework.md#a-new-project-of-your-own-clone). |

For another organization that takes its own copy and ownership, use `fork invite <admin>`
instead ([FORK_PLAYBOOK.md](reference/FORK_PLAYBOOK.md)).

The package pages are under `github.com/users/<GHCR_NS>/…` or `github.com/orgs/<GHCR_NS>/…`;
devsite asks GitHub which kind of account `GHCR_NS` is. On each page, choose **Manage access**,
then **Invite**, then the username.

| Package | Role |
|---|---|
| `devsite-workspace` | **Write**, so they can also publish the bundle |
| Apps they deploy with `/make-it-so` | **Write** |
| Apps they only pull | **Read** |

GitHub has no API for package access, which is why this part is manual.

> **Tip:** to avoid granting package access for every new person, link each package
> to the repo once. Open the package, choose **Package settings**, then
> **Connect repository**, and turn on **Inherit access** if it is offered.

---

### `devsite publish`

Uploads the shared non-git files to `ghcr.io/nxproject/nxframework_devsite-workspace:current`.

| Included | Source |
|---|---|
| Sealed files | `<root>\secrets.env.sealed`, `<root>\claude-memory.sealed` — always (a new site gets its secrets and memory only from here). A missing `secrets.env.sealed` is a `WARN`. |
| Untracked root files | Every file directly in `<root>` that git does not track (in a root that is not a clone, every root file); never `sync.ffs_db`, `.claude-session` or `all-projects.code-workspace` |
| Handoffs | `<root>\_handoffs\`, only when git does not track it |

Files git tracks are **not** in the bundle; they travel through the repo. The Claude
commands, skills and global `CLAUDE.md` are not in it either: they travel through the
Claude config repo (run `/commit-session` in `~\.claude`).

- Either site can publish. **The last publish wins.**
- It refuses in the framework skeleton (`workspace.json` with `"skeleton": true`, or one that
  does not parse). The framework is never published; publish from a project made with
  `/use-framework`.
- The bundle is linked to the `NXOrganization/nxframework` repo on GitHub.
- When it finishes, it prints the link to the `GHCR_NS` account's packages.

---

### `devsite images`

Pre-pulls `ghcr.io/<GHCR_NS>/<IMAGE_PREFIX><name>:alpha` for every app, so the first
local `docker compose up` is fast:

`router support cerberus mail mail-inbox product`

`mail-inbox` is the second image built from the `mail` folder. `product` exists only once
the Product service has been built and pushed with `/make-it-so`. A module that registers
itself (a folder in `workspace.json` `modules` with a `platform.json`) adds its own image
(`image`, else `key`) to this list and to the packages; `devsite list` shows the result.

An image you do not have access to is reported as `WARN` and skipped.

---

### `devsite shortcuts`

Creates desktop shortcuts that open VS Code. It finds your desktop correctly even
when OneDrive manages it, and it overwrites only these shortcuts:

| Shortcut | Opens |
|---|---|
| Cerberus, Installer, mail, Product, Router, Support, and each registered module | That module folder |
| The workspace root's folder name | The whole workspace folder |
| All Projects | `all-projects.code-workspace` — every module folder in one window |
| Commands | `%USERPROFILE%\.claude\commands` |

A shortcut whose target does not exist yet is skipped with a note.

---

## The repo

One private repo, `github.com/NXOrganization/nxframework`, holds the root files and these
module folders:

| Folder | Role |
|---|---|
| Installer | Platform installer (this folder) |
| router | Edge nginx, landing page, TLS |
| Support | Observability and error sink |
| Cerberus | Management and billing |
| mail | Cloudflare mail (also builds `mail-inbox`) |
| Product | The project's root service |

The list is `SHORTCUTS` in `devsite.bat` (`name|folder` pairs), plus every module folder
with a `platform.json` (knowledge/platform-registration.md),
which devsite adds itself. It names the desktop shortcuts and the folders of
`all-projects.code-workspace`; a folder that does not exist is left out of both.

---

## Working together day to day

The daily routine with two sites, and the `/make-it-so` safeguards that keep one site from
undoing the other's work, are in the user guide:
[chapter 14](user-guide-14-work-with-other-modules-and-sites.md#work-from-a-second-site-day-to-day).

---

## Security

- **Use your own GitHub account.** Never use the owner's account or token.
- **The seal password is the only thing shared outside GitHub.** Give it by phone or a
  password manager — never by email, and never next to a sealed file.
- **No secret travels by email or in git.** The sealed files ride in the GHCR bundle;
  `*.sealed` is git-ignored.
- **How the sealed file is protected:**
  - AES-256 encryption, with the key derived from the password
    (PBKDF2-SHA256, 600,000 iterations).
  - An HMAC-SHA256 check, so tampering or a wrong password is detected.
  - The result is base64-encoded text.
- **Who can download it:** anyone with access to the `devsite-workspace` package.
  The password is the protection, so choose a long one.
- **Never commit:** `secrets.env`, `.env`, `app.env`, `*.sealed` and the keystores are
  git-ignored. Keep it that way.
- **Untracked root files are published.** Every root file git does not track goes into
  the bundle, so never leave a plain-text secret directly in `<root>`.
- **The deploy key is per site.** `DEPLOY_SSH_KEY` in `secrets.env` points to the
  owner's key. The new site should create its own key, update that line, and
  then run `Installer\deploy.ps1 setup-key`.

---

## Troubleshooting

| Message | Cause | Fix |
|---|---|---|
| `<login> cannot see <ORG>/<REPO> - not found or no access` | No invitation yet, it was not accepted, or you signed in with a different account | Ask the owner for what it lists (push access via `devsite invite <login>`, Write on `devsite-workspace`); accept at github.com/notifications; or `gh auth logout -h github.com` and sign in with the right account |
| `<login> can read <ORG>/<REPO> but not push` | You were invited read-only (for `clone.bat`) | Ask the owner to run `devsite invite <login>` (push is the default) |
| `clone failed - is <ORG>/<REPO> shared with this GitHub account?` | The invitation was not accepted, or you signed in with a different account | Accept the invitation at github.com/notifications, then run it again |
| `no secrets.env.sealed in the bundle` | The owner has not sealed and published yet | Owner: `devsite seal-secrets`, `devsite publish`. Then `devsite sync` and `devsite unseal-secrets` |
| `<root> exists, is not empty and is not a clone of <ORG>/<REPO>` | The workspace folder already holds files (for example the older one-repo-per-module layout) | Move it aside, or set `DEVSITE_ROOT` to another folder, then run it again |
| `<root> is a git clone of "<url>", not <ORG>/<REPO> - not pulled` | The root's `origin` points at another repo | Fix `origin` (`git remote set-url origin …`) or use another root |
| `could not pull ghcr.io/nxproject/nxframework_devsite-workspace:current` | The bundle has not been published, or you have no package access | Owner: run `devsite publish` and grant you Write on the package (the page `devsite invite` lists) |
| `no Docker engine in WSL` | WSL 2 or Docker Engine is missing, the WSL install asked for a reboot, or Docker Desktop's WSL integration owns `docker` in the distro while Desktop is stopped | Do what the line above it says (install, reboot, start Desktop or turn its integration off for the distro), then run it again |
| `A tool could not be installed or found` | winget failed, or an installer needs a reboot | Reboot or open a new window, then run it again |
| `wrong password, or <file> is damaged` | Wrong password, or an older or partial file | Check the password with the owner (by phone). Ask them to seal and publish again, then `devsite sync`. |
| `GitHub CLI is signed in as "<user>", who is not an admin of NXOrganization/nxframework` | `devsite invite` was run with an account that cannot add collaborators | `gh auth login` as the owner account (or an admin of the repo), then run it again |
| `not fast-forwarded - local commits or conflicting edits` | You have local work, or the branch has diverged | Open the workspace and pull or merge in VS Code |
| `.claude: not fast-forwarded - local edits to commands/skills` | You edited a Claude command or skill and have not committed it | `/commit-session` in `~\.claude`, then `devsite sync` |
| `NXOrganization/nxframework-claude-config not found or not shared - Claude config not synced` | The owner has no Claude config repo, or has not shared it with you | Nothing, if none is shared. Otherwise accept the invitation, then run `devsite sync` |
| `.claude: fetch failed - is NXOrganization/nxframework-claude-config shared with this GitHub account?` | The repo exists but could not be fetched (for example it is still empty) | Ask the owner; then run `devsite sync` |
| `Run devsite.bat from a folder on a local drive` | The script was started from a network path | Copy it to a local folder, such as `C:\devsite-setup` |
| `/make-it-so` stops with "HEAD is missing N commit(s)" | `main` has work you do not have | `git merge origin/main`, then deploy again |
| Claude cannot see `_handoffs` | A project's `.claude/settings.json` points to a fixed `_handoffs` path | Use `<root>\_handoffs` with plain file tools, or change that path to your drive |
