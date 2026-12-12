# Getting a copy — the technical details

For builders. The user guide's chapter 2 says what to do; this page says what each script does
underneath. The commands below are what Claude runs when you ask it; you don't need to type them.

## Where the code lives

The framework is **one private GitHub repository**, `github.com/NXOrganization/nxframework`,
holding the root files and every module folder. In a project made from it, the same is true of the
project's own repository.

## Setting up a computer, underneath

How `setenv.bat` (Windows) installs each tool:

| Tool | Why | How |
|---|---|---|
| Git and the GitHub CLI | `clone.bat`, `devsite.bat` and `fork.bat` download with them | `winget` |
| VS Code | the editor the whole workflow uses | `winget` |
| Claude Code (VS Code extension) | Claude works inside VS Code | `code --install-extension anthropic.claude-code` |
| Node.js LTS | `/use-framework` runs its scripts with `node`; local tests | `winget` |
| Chrome (optional, asked separately) | for the "Claude in Chrome" extension | `winget` |
| WSL 2 with Ubuntu, then Docker Engine inside it | runs the platform on your machine; Docker Desktop is not needed | `wsl --install`, then Docker's own script |

`setenv.sh` (Linux) runs as your own user and uses `sudo` for the installs. It installs with apt
or dnf from each tool's own package source: Git, the GitHub CLI, VS Code with the Claude Code
extension, Node.js LTS (22 or newer), optionally Chrome, plus PowerShell 7 (`pwsh`, which runs the
deploy scripts on Linux) and Docker Engine.

## How the scripts sign in

- Each script signs in with the GitHub CLI in your browser (`gh auth login --web`), because a
  browser download session doesn't carry over to the CLI. It then checks access with
  `gh repo view`. The scripts hold no token or password.
- Sealed settings (devsite, fork) travel inside a private GHCR package only invited people can
  read. GitHub has no API for package access, so the owner grants it by hand on each package's
  settings page; `devsite invite`, `fork publish-handoff` and `fork invite` print the exact pages.
- Windows SmartScreen: **More info → Run anyway**, or right-click the file → **Properties →
  Unblock** first.

## Which script, side by side

| | **clone** | **devsite** | **fork** |
|---|---|---|---|
| **Download** | `clone.bat` (Windows) or `clone.sh` (Linux/macOS), repo root | `Installer/devsite.bat` or `Installer/devsite.sh` (Linux) | `Installer/fork.bat` or `Installer/fork.sh` (Linux) |
| **What you get** | A fresh copy (no `.git`, no link back) with new local keys and an empty `_handoffs/` mailbox | A clone of the same workspace you push to, plus its secrets and Claude memory | Your organization's own repo `NEWORG/<repo>` (all branches and tags, rebranded), your workspace with an empty `_handoffs/` mailbox, and the owner's notes |
| **Owner does first** | invites your account with **Read** access | `devsite seal-secrets` + `devsite publish` once, then `devsite invite <user>` (push access) and grants **Write** on the `devsite-workspace` package (and the app packages they deploy) | `fork stage` → review → `fork seal` → `fork publish-handoff`, then `fork invite <admin>` (read access) and grants **Read** on the `fork-handoff` package |
| **You run** | `clone.bat [folder]` or `bash clone.sh [folder]` | `devsite.bat` in an empty folder (`devsite setup`), or `bash devsite.sh` | create the organization `NEWORG`, then `fork take NEWORG` (`bash fork.sh take NEWORG` on Linux) |
| **Out of band** | nothing | the seal password | the seal password |
| **Then** | open the folder and run `/use-framework`, which writes `TO_DO.md` | use `C:\<WS_NAME>\Installer\devsite.bat` from now on; `devsite sync` keeps both sites current | run `devsite.bat setup`, then fill `Installer\secrets.env` from the template and `SECRET_FILES.md` |

`TO_DO.md` is written by `/use-framework`, not by the scripts. A devsite or fork recipient works in
an existing project, so its `TO_DO.md` (if any) arrives with the repo.

The Linux twins (`clone.sh`, `Installer/devsite.sh`, `Installer/fork.sh`) take the same steps and
ask the same questions; they name a missing tool instead of installing it. The Windows scripts are
stored byte for byte with Windows line endings (CRLF), so the raw download runs as it is; the twins
use LF.

## clone, step by step

**Owner, inviting.** Read access is enough. Any of:
- **Web:** the repo → **Settings → Collaborators → Add people**, role **Read**;
- **GitHub CLI**, signed in as an admin of the repo:
  `gh api -X PUT repos/NXOrganization/nxframework/collaborators/<user> -f permission=pull`;
- `Installer\devsite.bat invite <user> pull`: the same checks and messages as devsite. Without
  `pull`, `devsite invite <user>` gives **push** access, for a second site.

To remove access: **Settings → Collaborators → Remove**, or
`gh api -X DELETE repos/NXOrganization/nxframework/collaborators/<user>`.

**Recipient.** Windows 10 or 11 (or Linux/macOS with `clone.sh`, which needs `git`, `gh` and
`openssl` and defaults to `~/nxframework`). On Windows the folder defaults to
`%USERPROFILE%\nxframework`; it must be new or empty and on a local drive (not a network path or a
drive root). Git and the GitHub CLI are offered through `winget`. The security officers
(`SECURITY_OFFICER_EMAILS`): an entry that is not an email address is asked again; Enter takes your
git email, or skips when there is none (`/use-framework` then asks again);
`CLONE_SECURITY_OFFICERS=a@x,b@y` answers without asking.

What `clone` does, in order:
1. checks Git and the GitHub CLI;
2. signs you in (`gh auth login --web`) and lets git use that sign-in (`gh auth setup-git`);
3. checks you can see the repository. If not, it stops with *"Ask the owner to invite your
   GitHub account `<login>` to NXOrganization/nxframework (read access)"*: accept the invitation,
   or sign in with the right account (`gh auth logout -h github.com`), and run it again;
4. downloads the repo into the folder and **removes `.git`**: a copy, not a checkout;
5. records `"clonedFrom"`, `"clonedAt"` and `"clonedCommit"` (the commit copied, from which
   `/framework-update` later starts) in `workspace.json` instead of the owner's `masterPath`; it
   stays `"skeleton": true`;
6. empties the handoff mailbox: `_handoffs/` keeps `README.md` and an empty `INDEX.md`;
7. puts your spec in `Product\functionality.txt`, or keeps the placeholder;
8. creates `Installer\secrets.env` from `secrets.env.template` and fills **only the locally
   generated keys** with new random values (the same keys and sizes the installer makes, plus the
   Inbox's VAPID key pair), and `SECURITY_OFFICER_EMAILS`. Values are never shown. Your identity
   and every third-party credential (GitHub, Stripe, Cloudflare, Anthropic, S3, SMTP) stay empty;
9. installs `/use-framework` and `/target` into `%USERPROFILE%\.claude\commands`, only if they
   are not there. If a different version is there, it asks before replacing it and keeps the old
   one as `<name>.md.bak-<date>`. Nothing else in that folder is touched;
10. offers to set up the local Docker engine (WSL 2 with Ubuntu, Docker Engine inside it).

## devsite: what moves, and how

Only the workspace root (the folder that holds `Installer`) is shared.

| What | How it moves |
|---|---|
| Source code (root files and every module folder), each module's `_my_stuff` notes | **GitHub**: the one repo. The workspace root **is** the clone |
| Claude Code config (global `CLAUDE.md`, commands, skills) | **GitHub**: `NXOrganization/nxframework-claude-config`, cloned in place into `%USERPROFILE%\.claude`. Optional: skipped with a note when the repo does not exist |
| `Installer\secrets.env` and the Claude project memory | **Sealed** (`secrets.env.sealed`, `claude-memory.sealed`) in the GHCR bundle `ghcr.io/nxproject/nxframework_devsite-workspace:current`, unlocked with the seal password |
| Root files git does not track | The same GHCR bundle |
| The seal password | **Out of band**: phone or a password manager |
| Other secrets (`.env`, `app.env`, keystores, SSH keys) | **Not transferred.** Hand them over separately; `devsite check-secrets` lists what is missing |

**Owner, preparing a site:**
1. `/commit-session`: setup clones the repo from GitHub, so GitHub must have the current version.
2. `devsite seal-secrets`, with a password of 12 or more characters: seals `Installer\secrets.env`
   and the Claude memory.
3. `devsite publish`: puts both sealed files in the bundle (warns if `secrets.env.sealed` is
   missing).
4. `devsite invite <user>` (push is the default), signed in as an admin of the repo. Then on each
   package page it lists, **Manage access → Invite**: **Write** on `devsite-workspace`, **Write** on
   the app packages they publish with `/make-it-so`, **Read** on those they only pull. Tip: link
   each package to the repo once (**Package settings → Connect repository**, with **Inherit
   access** if offered) and you no longer grant package access person by person.
5. Seal and publish again whenever `secrets.env` or the Claude memory changes (same password, or
   tell the other site the new one).

**New site, underneath:** checks for winget (built in to current Windows); installs Git, the GitHub
CLI, VS Code and Node.js; checks the Docker engine after the clone; with read access only, warns
that you won't be able to push; clones the repo into `C:\<WS_NAME>` (`WS_NAME` defaults to
`nxframework`; that folder must not exist yet, or be empty) and the Claude config into
`%USERPROFILE%\.claude`; downloads the bundle and unseals it; creates desktop shortcuts and
`all-projects.code-workspace`. The older way still works: a `secrets.env.sealed` the owner gave you
as a file, put next to `devsite.bat` before you run it, is used instead of the bundle's copy.
`DEPLOY_SSH_KEY` in `secrets.env` points to the owner's key: make your own, update that line, then
run `Installer\deploy.ps1 setup-key`.

Every devsite command, where the workspace goes (`DEVSITE_ROOT`), how the sealed files are
protected, and troubleshooting: [the devsite reference](reference/DEVSITE_REFERENCE.md#command-reference).

## fork, underneath

| | devsite (new developer) | fork (new organization) |
|---|---|---|
| GitHub | Collaborator on the owner's repo | Own organization: `github.com/NEWORG/<REPO>` |
| Images | `ghcr.io/nxproject/nxframework_*` | `ghcr.io/NEWORG/*` (no prefix), rebuilt from the fork |
| Secrets | The owner's `secrets.env`, sealed | Its own: `fork take` builds it with freshly generated keys and empty credentials |
| Servers | The owner's | Its own |
| Afterwards | `devsite sync` every day | Independent; its copy of `devsite.bat` serves its own developers |

`Installer\fork.bat` (on Linux `Installer/fork.sh`, run with `bash`) does the mechanical work;
`NEWORG` stands for the receiving organization. The fork starts with an empty `_handoffs/`
mailbox: the owner's handoff files do not go with it. By invitation (the default), in order:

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
   then `fork take NEWORG`; then `devsite.bat setup` (or `bash devsite.sh setup`); fill the keys
   listed in `fork-export\FORK_TODO.md` with your own accounts; images and server
   ([Phase 7](reference/FORK_PLAYBOOK.md#phase-7-receiving-org-bring-up-receiving-lead)).
6. **Both:** `fork verify NEWORG`, then separate: access removed, the hand-off package deleted,
   handed-over credentials rotated ([Phases 8 and 9](reference/FORK_PLAYBOOK.md#phase-9-separate)).

Details of each step:

- `fork take` mirrors the repo into `NEWORG` (all branches and tags, a `fork-base` tag), rebrands
  it, commits and pushes, clones it, and puts the sealed hand-off in place: the workspace at
  `<drive>:\<WS_NAME>`, Claude memory under `%USERPROFILE%\.claude\projects`, and
  `fork-export\received-<date>\` beside it (`secrets.env.template`, `SECRET_FILES.md`,
  `FORK_MANIFEST.txt`, `REVIEW.txt`, outside the repo). It asks you to **type `NEWORG`** before
  anything is pushed. `fork take NEWORG --plan` shows the plan first.
- **Secrets.** The hand-off carries key names, a few non-secret settings (targets,
  `PRODUCT_MODE`, …) and fingerprints, never a secret value. `fork take` (and `fork receive`)
  builds `Installer\secrets.env` the way `/use-framework` does: every generated key (the `NXS_*`
  pair keys, `CERBERUS_DATA_KEY`, the database passwords, …) made fresh, the identity set to
  `NEWORG`, the security officers asked for (the owner's are refused; `FORK_SECURITY_OFFICERS`
  answers without asking), and every third-party credential left empty and listed in
  `fork-export\FORK_TODO.md`. It refuses to finish while any value equals one of the owner's, and
  prints key names only. Handing over a credential the new organization must keep sharing is the
  owner's explicit choice (`FORK_HAND_OVER`, then a rotation on the owner's side).
- The phases, with the owner-driven alternative and troubleshooting:
  [the fork playbook](reference/FORK_PLAYBOOK.md).

## The settings file

- `Installer\secrets.env` is git-ignored.
- **One line per key.** Never paste a multi-line SSH key, certificate or PGP block into it. Put it
  on one line as base64 of the whole file (`base64 -w0 key.pem`; in PowerShell
  `[Convert]::ToBase64String([IO.File]::ReadAllBytes('key.pem'))`). The installer checks the file
  before reading it and stops on a bad line, naming the line and the key, never the value.

Maintainers can test all three scripts without GitHub or GHCR: see the
[maintainers' guide, section 6](MAINTAINERS_GUIDE.md#_6-testing-a-change-end-to-end).
