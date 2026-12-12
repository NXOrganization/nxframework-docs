# Fork Playbook — Hand the platform to a new organization

**Prepared:** November 2026
**Audience:** The platform owner doing the hand-off. Phase 7 is for the receiving organization's lead.
**Status:** Ready to use with fork.bat. Tested on 2026-11-20 (check, rebrand, stage, seal and receive; --plan for the rest). No handover has been run. On 2026-11-25 reduced to the platform module set, with the workspace root taken from fork.bat's location, and split into a GitHub owner and a separate GHCR account with an image prefix; later that day moved to one repo for the whole workspace. Later still, the invite-driven handover was added (`fork publish-handoff`, `fork invite`, `fork take`); it was tested locally end to end with the test switches (a bare repo as the source, a folder as NEWORG and another as GHCR), together with the older `mirror`, `rebrand`, `push` and `verify`. Nothing has been run against GitHub or GHCR.
**Companion to:** [DEVSITE_REFERENCE.md](reference/DEVSITE_REFERENCE.md). The short version of the handover is [chapter 2 in the user guide](user-guide-2-get-your-own-copy-of-the-framework.md#handing-the-project-to-another-organization-fork).
**Tagline:** One handover: the new organization's own copy of all code and development notes.

`devsite.bat` adds a developer to **this** project. The developer works in
`github.com/NXOrganization/nxframework`, and both sites stay in sync from then on.

Three names matter throughout, all read from devsite.bat (and `workspace.json`):

| Name | devsite.bat | Placeholder | Holds |
|---|---|---|---|
| **Source owner** | `ORG` | `NXOrganization` | A GitHub user or org. It owns the workspace repo and the Claude config repo, and may own unrelated repos that the fork never touches. |
| **Workspace repo** | `REPO` | `nxframework` | The root files and every module folder, as `github.com/NXOrganization/nxframework`; the Claude config repo is `NXOrganization/nxframework-claude-config` |
| **Image account + prefix** | `GHCR_NS`, `IMAGE_PREFIX` | `nxproject`, `nxframework_` | The images, as `ghcr.io/nxproject/nxframework_<name>` |

A **fork** is a one-time handover. The new organization gets its own independent copy of
all code and development notes, under its own GitHub organization, container registry,
secrets and servers. After the handover nothing is synced, and either side can change
anything without affecting the other.

| | devsite (new developer) | Fork (new organization) |
|---|---|---|
| GitHub | Collaborator on `github.com/NXOrganization/nxframework` | Own org: `github.com/NEWORG/<REPO>` |
| Images | `ghcr.io/nxproject/nxframework_*` | `ghcr.io/NEWORG/*` (no prefix), rebuilt from the fork |
| Secrets | Owner's `secrets.env`, sealed | Own `secrets.env`, built by `fork take` with fresh generated keys and empty credentials — none of the owner's values |
| Servers | Owner's | Own |
| After the handover | `devsite sync` every day | Independent. Their copy of devsite.bat serves their own developers. |

`Installer\fork.bat` (on Linux its twin `Installer/fork.sh`, run as `bash fork.sh <mode>`: the same
modes, prompts and hand-off format) does the mechanical work; this playbook says when to run each command,
and covers the decisions and reviews no script should make for you. Throughout,
**`NEWORG`** stands for the receiving GitHub organization.

## Two ways to run the handover

**A. By invitation (the default)** — the same GitHub-invite mechanism as `clone.bat` and
`devsite.bat` ([chapter 2 of the user guide](user-guide-2-get-your-own-copy-of-the-framework.md#how-access-works)). The receiving organization does the
GitHub work **with its own account**; the owner never joins NEWORG. Nothing is emailed.

| Step | Owner | Receiving organization's admin |
|---|---|---|
| 1 | Phase 0 decisions, `fork check` (phase 1) | Create the organization NEWORG (phase 2a) |
| 2 | `fork stage` → review → `fork seal` (phase 6) | |
| 3 | `fork publish-handoff` — pushes the sealed hand-off as the **private** package `ghcr.io/nxproject/nxframework_fork-handoff:current` | |
| 4 | `fork invite <admin>` — **read** access to `NXOrganization/nxframework` (and the Claude config repo, if any); then grant **Read** on `nxframework_fork-handoff` (and any pinned image) on the package page it prints | Accept the invitation (email or https://github.com/notifications) |
| 5 | Give the **seal password** by phone or another channel — never by email | Download `Installer/fork.bat` from the repo page (signed in, **Download raw file**; SmartScreen: **More info → Run anyway**) into any folder |
| 6 | | `fork take NEWORG --plan`, then `fork take NEWORG` (phases 3–5 and 7) |
| 7 | Phase 9: remove the admin's access, delete the package | The rest of phase 7 |

**Out of band: only the seal password.** The hand-off travels sealed inside the GHCR package,
readable only by the people the owner grants; the repo travels through the invitation.

**B. Owner-driven (older, still supported)** — the owner is invited into NEWORG (phase 2b–2d)
and runs `fork mirror`, `fork rebrand`, `fork push`, `fork images` with their own account,
then hands over `handoff.sealed` (by `fork publish-handoff`, or as a file for `fork receive`).

---

## Phase 0: Decide first

Settle these before running any command. The defaults are the recommended choices.

| Decision | Default | Alternative |
|---|---|---|
| **Copy or transfer** | **Copy (mirror).** The owner keeps `github.com/NXOrganization/nxframework` and continues working. | GitHub "Transfer repository" moves the repo away from the owner. Use it only if the owner is leaving the project entirely. **Never use the Fork button.** A fork of a private repo stays linked to the original and is deleted when access is revoked. |
| **Git history** | **Keep the full history.** Commit messages and blame are development notes too. | Squash to one "initial import" commit per repo. Choose this only if the secret scan in Phase 1 finds something you cannot rotate. |
| **Framework-only papers** (`_framework/`, only if the repo or its history has it) | **Never handed over.** They are removed from the fork's files and history ([the framework-only papers](#the-framework-only-papers-_framework)). | — |
| **Repos in scope** | The workspace repo plus the Claude config repo (see the scope table below) | Add any other repos the new org wants by hand. |
| **Production secrets** | **Not handed over.** No secret value is in the hand-off. `fork take` mints every generated key afresh, leaves every third-party credential empty for the new org's own accounts, and refuses to finish while any value equals one of the owner's (see [what take builds](#the-new-secretsenv)). | Hand over specific **third-party** values deliberately, for a service both sides keep sharing: `FORK_HAND_OVER=KEY1,KEY2` on `fork stage` ([6a–6d](#_6a6d-stage)), then **rotate them on the owner's side**. Generated keys are never handed over. |
| **Personal stacks** | **Removed from the fork** (Phase 4c), if the workspace deploys any | |
| **Product names, domains, trademarks** | Out of scope here. The fork runs on its own domains (`*_DOMAIN` in secrets.env). | |
| **Production data** (databases, S3 or the local object store, mail) | **Out of scope.** It can contain client data (and PHI), so moving it is a legal matter, not a development task. | If it is ever required: an agreement first, then [the backups section of the user guide](user-guide-15-keep-it-safe-and-backed-up.md#what-is-backed-up-stage-by-stage) |
| **Legal** | Sign the IP / licence agreement **before Phase 3**. | Check the licences of any vendored third-party code; their obligations go with the code. |

### Scope

| Group | Repo | In the fork? |
|---|---|---|
| **Workspace**, `REPO` in devsite.bat | `NXOrganization/nxframework`: the root files and the module folders Installer, router, Support, Cerberus, mail, Product | **Yes** |
| **Claude config**, `CLAUDE_REPO` in devsite.bat | `NXOrganization/nxframework-claude-config`: global CLAUDE.md, commands, skills, and their generated docs. Optional: when it does not exist, fork.bat notes it and skips it. | **Yes** |
| **Not part of the workspace** | Every other repo of the source owner, anything outside the workspace root, and any side project listed in `$Personal` in fork.bat (empty by default) | **No.** Confirm this list. |

Outside git, the fork gets `_archive`, the root files git does not track, the
git-ignored notes inside the repo, and the Claude project memory (Phase 6). It starts with an **empty
`_handoffs/`** mailbox: the rebrand commit keeps `README.md`, resets `INDEX.md` to its empty table
and deletes every other handoff file (`completed/` too); the hand-off carries none. It does **not** get anything
outside the workspace root, `sync.ffs_db`, the owner's `*.sealed` files, or anything else in `~\.claude`
such as credentials, settings and transcripts.

---

## fork.bat at a glance

`Installer\fork.bat` does the mechanical work of every phase. You make the decisions and do
the reviews. Run it from a Command Prompt in `<root>\Installer`, where `<root>` is the workspace
root. fork.bat takes the root from its own location (the folder above `Installer`); set `FORK_CC`
to use another one.

```
fork <command> [NEWORG] [option]
```

Double-clicking it, or running `fork help`, lists the commands.

| Command | Phase | Who | What it does |
|---|---|---|---|
| `fork check [--no-scan]` | 1 | Owner | Pre-flight report: repos clean and pushed, notes in git, GitHub issues, PRs and releases, secrets in history. Changes nothing. |
| `fork stage [--restage]` | 6a–6d | Owner | Builds the hand-off folder, then stops so you can review it. No secret value goes, unless `FORK_HAND_OVER` names it |
| `fork seal` | 6e | Owner | Encrypts the reviewed folder into one file |
| `fork publish-handoff` | 6f | Owner | Pushes that file to GHCR as the private package `<IMAGE_PREFIX>fork-handoff:current` (no repo link, so the repo's collaborators do not inherit access) and prints the page to grant Read on |
| `fork invite USER` | 6f | Owner | Invites the receiving admin with **read** access to the workspace repo and the Claude config repo (when it exists), and lists the package pages to grant Read on |
| `fork take NEWORG [--plan]` | 3–5, 7 | Receiving admin | With **their** account, from a lone `fork.bat`: mirrors the repo(s) into NEWORG (all branches and tags, `fork-base` tag), rebrands, commits and pushes, copies pinned images, clones the workspace, pulls the hand-off package, asks for the seal password, receives it and builds NEWORG's own `Installer\secrets.env` ([below](#the-new-secretsenv)). Safe to re-run: repos that already have `fork-base` are not mirrored again, and a `secrets.env` it built is kept. |
| `fork receive FILE` | 7 | Receiving lead | Unpacks a `handoff.sealed` file into their workspace and Claude memory, and builds `secrets.env` the same way |
| `fork mirror NEWORG [--plan]` | 3 | Owner (way B) | Copies the workspace repo and the Claude config repo, with all branches and tags, into NEWORG and adds a `fork-base` tag |
| `fork rebrand NEWORG` | 4a, 4c | Owner (way B) | Points the fork's own copies at NEWORG and reports the personal stacks left to remove. Local only. |
| `fork push NEWORG [--plan]` | 4d | Owner (way B) | Commits and pushes the prepared fork |
| `fork images NEWORG [--plan]` | 5 | Owner (way B) | Copies mirrored third-party image pins to `ghcr.io/NEWORG`. There are none today, so it reports that and exits cleanly. |
| `fork verify NEWORG` | 8 | Owner | Checks tags, leftover references, personal stacks and images |

**How it behaves:**

- **Nothing reaches GitHub or GHCR until you type the organization's name** (for
  `publish-handoff`, the package name) to confirm. `--plan` prints what would happen and stops. fork.bat refuses the source owner as a target. It
  never pushes from a copy whose `origin` is not the new organization.
- **The framework skeleton is never forked.** In a tree whose `workspace.json` says
  `"skeleton": true` (or does not parse), `mirror`, `push`, `images`, `publish-handoff` and `take`
  refuse. Make a project from the framework with `/use-framework` and fork that project.
- **`fork take` needs only fork.bat.** Downloaded alone, it starts from its built-in source
  (`NXOrganization/nxframework`, images `ghcr.io/nxproject/nxframework_`), then reads everything
  else from the source repo itself (`Installer/devsite.bat`, `workspace.json`,
  `Installer/install.bat`). It signs in with `gh auth login --web` and checks access with
  `gh repo view`; without access it prints what to ask the owner for (the admin's GitHub
  login, read access via `fork invite <login>`, Read on `nxframework_fork-handoff`). The
  workspace goes to `<drive>:\<WS_NAME>` (devsite.bat's `WS_NAME`; set `FORK_CC` to change
  it) and must be missing, empty, or already a clone of `NEWORG/<REPO>`.
- **One source of truth.** The repo, the Claude config repo, the image list and the secret-file
  list come from the `set` lines in `devsite.bat` beside it (`REPO`, `CLAUDE_REPO`, `IMAGES`,
  `CC_SECRETS`). The identity is read the same way devsite.bat reads it: `githubOrg`, `repo`,
  `ghcrNamespace` and `imagePrefix` in `<root>\workspace.json` win over devsite.bat's `ORG`, `REPO`,
  `GHCR_NS` and `IMAGE_PREFIX` lines, so the two tools never disagree. Any mirrored image pins (none
  today) come from `install.bat`. An older devsite.bat with one repo per module (`CC_REPOS`) is
  still understood.
- **Everything it writes goes to `fork-export` beside the workspace root** (`<root>\..\fork-export`,
  or `<drive>:\fork-export` when the root is the top of a drive). Set `FORK_OUT` to use another folder.

| In `fork-export` | Written by | Contents |
|---|---|---|
| `scan\` | `check` | One gitleaks report per repo, with secret values redacted |
| `mirrors\` | `mirror` | Bare copies of both repos, used for the push |
| `FORK_MANIFEST.txt` | `mirror` | The commit each repo of the fork starts from |
| `work\` | `rebrand` | Normal clones of the fork (`work\<REPO>`, `work\<REPO>-claude-config`), where phase 4 edits are made |
| `handoff\` | `stage` | The hand-off folder you review |
| `handoff.sealed` | `seal` | The encrypted file `publish-handoff` pushes (or that you send) |
| `received-package\` | `take` | The downloaded package (still sealed); removed once it is received |
| `received-<date>\` | `take`, `receive` | The unpacked hand-off: `secrets.env.template`, `secrets.settings.env`, `secrets.fingerprints`, `SECRET_FILES.md`, `REVIEW.txt`, kept outside the repo (`secrets.handover.env`, if any, is deleted once used) |
| `FORK_TODO.md` | `take`, `receive` | Every key of the new `secrets.env` a person must fill, by name, and the files to create |

The decrypted zip is written only inside `fork-export` (never `%TEMP%`) and deleted as soon as
it is unpacked.

- **Every command ends with** `Done - N warning(s)` (exit code 0) or `Finished with N failure(s)` (exit code 1). Each line starts with `ok`, `note`, `WARN` or `FAIL`.

The tools it needs (Git, the GitHub CLI and Docker) are the ones `devsite install` sets up.
`fork check` installs gitleaks with winget the first time.

---

## Phase 1: Owner pre-flight

Run `devsite sync`, finish any open session with `/commit-session`, then:

```
fork check
```

It reports, without changing anything:

| Check | Result | What to do |
|---|---|---|
| **1a. Committed and pushed** | The workspace repo (`<root>`) and the Claude config (`~\.claude`) are on `main`, clean, and level with GitHub | `FAIL` means work exists only on this machine, so the fork will not get it. Commit and push it, or decide to leave it behind. `WARN` lists uncommitted changes, other branches and branches that exist only locally. |
| **1a-bis. Notes in git** | No file in any module's `_my_stuff` is git-ignored, apart from the exceptions below | Track the file (remove its `.gitignore` rule, scan it, commit), or accept that it travels only through phase 6 |
| **1b. GitHub-only items** | No issues, pull requests or releases. Git does not carry these. | Export any that exist with `gh issue view` or `gh release download`, and add them to the hand-off folder in phase 6 |
| **1c. Secrets in history** | gitleaks finds nothing in any repo's history | See below |

### 1a-bis: what stays out of git on purpose

Each module's `_my_stuff` (playbooks, plans, audits, specs, generated docs) is **tracked in git in
the workspace repo**, so it travels with the code. It stays out of the Docker images because of
`.dockerignore`, not `.gitignore`. These are the only exceptions:

| Path | Why it stays ignored |
|---|---|
| `<project>/_my_stuff/tests/browser/` smoke files | Test credentials and run reports |

### 1c: secrets in the history

Whatever is in a repo's history goes to the new organization. For each finding in
`fork-export\scan\<repo>.json`:

1. **Decide whether it is real.** Many findings are test values in test files or docs.
2. **Rotate every real one on the owner's side.** It is a live credential that is about to leave
   your control.
3. Then either accept it, since the old value no longer works, or rewrite it out of the copy in `fork-export\mirrors` with `git filter-repo --replace-text` before phase 3 pushes. Rewriting
   changes every commit ID, so do it before anyone clones the fork.

`fork check --no-scan` skips the scan, which is useful when you are only rechecking 1a.

---

## Phase 2: Receiving org prepares GitHub

This is done in a browser, because GitHub has no API for creating an organization. The
receiving organization's owner does 2a–2c; the platform owner does 2d.

> **Way A (by invitation):** only **2a** is needed, plus 2c for the receiving admin's own
> GitHub CLI if the organization restricts third-party apps. The platform owner is not
> invited into NEWORG at all. The receiving admin must be an owner of NEWORG (or a member
> allowed to create private repos); `fork take` checks that their membership is active, and
> asks the GitHub CLI for the `read:org`, `read:packages` and `write:packages` scopes.

`NEWORG` is the organization's account name, the same kind of name as devsite.bat's `ORG`: the first
part of `github.com/NEWORG/<REPO>` and `ghcr.io/NEWORG/router`. The fork uses it for both the
repos and the images. It is not a GitHub "Project",
which is an unrelated planning-board feature.

### 2a. Create the organization (receiving organization's owner)

1. Go to **github.com/organizations/plan** and choose a plan. The free plan includes private
   repos.
2. Choose the name. It may use letters, digits and hyphens, up to 39 characters, and becomes
   part of every repo and image address.
3. Create it as an **organization**, not a personal account. fork.bat refuses a personal account.
   In an organization, people join through teams and each image can inherit access from its repo.
   With a personal account, access has to be granted image by image.

### 2b. Give the platform owner access (receiving organization's owner)

Invite the platform owner's own GitHub account (the one they run fork.bat with) from the
organization's **People** page. Choose one of these:

| Option | Role to invite as | Also set | When to choose it |
|---|---|---|---|
| **A. Simplest** | **Owner** | Nothing | Usually. It covers every step. Downgrade or remove the account in phase 9. |
| **B. Least access** | **Member** | The two settings below | When the organization does not want an outside account as an owner, even briefly |

For option B, set these under the organization's **Settings**:

| Setting | Where | Value | Why |
|---|---|---|---|
| Repository creation | Member privileges | Tick **Private** | `fork mirror` creates the 2 repos as private repos |
| Package creation | Packages | Allow **Private** | Only needed when `fork images` has a mirrored image to create. There is none today, so you can skip this setting. |

Nothing else is needed. Whoever creates a repo becomes its admin, so the platform owner can
push to it, push tags to it and set its default branch without further grants. Likewise, the
creator of an image can push to it. The organization's owner does **not** add the account to
repos one by one, grant image access one by one, or share their own credentials.

### 2c. Allow the GitHub CLI (receiving organization's owner)

fork.bat works through the GitHub CLI (`gh`), which GitHub treats as a third-party app.

- **Third-party access.** Open Settings → **Third-party access** → OAuth app policy. If access
  is restricted, approve **GitHub CLI**, or approve the request the platform owner sends in 2d.
  Without this, creating repos and pushing fail with permission errors, even with the right role.
- **Single sign-on (GitHub Enterprise only).** If the organization requires SAML single sign-on,
  the platform owner must also authorize their `gh` token for it. That is in their GitHub
  settings, under **Applications**.

### 2d. Accept and prepare the CLI (platform owner)

1. Accept the invitation at `github.com/orgs/NEWORG/invitation`, or from the email.
2. Give the GitHub CLI the scopes the later phases need, with the command after this list.
3. If 2c's third-party access is restricted, open `github.com/settings/applications` →
   **Authorized OAuth Apps** → GitHub CLI, and click **Request** next to NEWORG. The
   organization's owner then approves it.
4. Run `fork mirror NEWORG --plan`. It checks that NEWORG is an organization and that you are
   an active member, then lists what it would create. Nothing is changed.

```
gh auth refresh -h github.com -s read:org,read:packages,write:packages
```

| You need | Granted by | Removed in |
|---|---|---|
| Membership of NEWORG (Owner, or Member with 2b's settings) | Receiving organization's owner (2b) | Phase 9, step 1 |
| GitHub CLI allowed in NEWORG | Receiving organization's owner (2c) | Phase 9, step 1 (revoke it if no longer wanted) |
| CLI scopes `read:org`, `read:packages`, `write:packages` | You (2d) | Not needed: they only reach what your account can reach |

---

## Phase 3: Mirror the repos

Way A: `fork take NEWORG` does phases 3, 4a–4b, 4d and 5 in this order with the receiving
admin's account, after one confirmation, and writes the same `FORK_MANIFEST.txt`. Its commit
is "Fork: take <ORG>/<REPO> into NEWORG". Personal stacks (4c) must already be gone from the
source before way A, because the receiving side cannot judge them; `fork take` still reports
any it finds. Way B:

```
fork mirror NEWORG --plan
fork mirror NEWORG
```

The plan lists the 2 repos (the workspace repo and the Claude config repo), the default branch of
each, and whether it already exists in NEWORG. After you type `NEWORG` to confirm, for each repo
it:

1. Makes a bare copy in `fork-export\mirrors`. That carries every branch and tag, and leaves
   out GitHub's hidden pull-request refs, which GitHub refuses on push. If its history holds
   `_framework/`, that copy (never the owner's repo) is
   rewritten first: the papers never go to a fork ([the framework-only papers](#the-framework-only-papers-_framework)).
2. Tags the default branch `fork-base`, the record of where the fork started.
3. Creates `NEWORG/<repo>` as a **private** repo if it does not exist, pushes all branches and
   tags, and sets the default branch.
4. Writes the repo, branch and commit to `fork-export\FORK_MANIFEST.txt`.

Repo names stay the same in NEWORG (`NEWORG/<REPO>` and `NEWORG/<REPO>-claude-config`). That is
what lets devsite.bat's `REPO` and `CLAUDE_REPO`, the workspace folder and the Claude memory keys work
unchanged. The command is safe to re-run: it copies again and pushes whatever is new.

---

## Phase 4: Prepare the fork (owner, before the new org starts work)

### 4a: point the fork at NEWORG

```
fork rebrand NEWORG
```

This clones both repos of the fork into `fork-export\work` and, in every tracked text file,
replaces the source owner with `NEWORG` **only where it names the owner of the workspace repo**
(`<ORG>` and `<REPO>` are devsite.bat's values):

- `github.com/<ORG>/<REPO>` and `github.com:<ORG>/<REPO>`
- `repos/<ORG>/<REPO>` (GitHub API paths)
- a bare `<ORG>/<REPO>`, as in `gh repo clone <ORG>/<REPO>`
- each of those followed by `-claude-config` (the Claude config repo)
- devsite.bat's `set "ORG=<ORG>"`
- `"githubOrg": "<ORG>"` in `workspace.json`
- `GITHUB_ORG=<ORG>` in a secrets file

Everything else is left alone: the bare word (often the same as the project slug: folder names,
volumes, the Docker network), any other repo of the source owner (the owner may be a personal
account that also holds unrelated repos), and image names such as `<ORG>/<REPO>_<image>`. It
changes nothing on GitHub. Two kinds of reference stay unchanged on purpose:

- **History files:** audit reports, `audits\` folders, changelogs and `for_the_history_book`.
  They record what happened.
- **Files that are not valid UTF-8,** which it reports so you can edit them by hand.

It keeps each file's encoding and line endings. For each repo it reports how many files changed
and how many lines were left on purpose. devsite.bat's `invite` already works for an organization
(it checks for an admin of `ORG/REPO`, and finds `users/` or `orgs/` package pages by itself),
so nothing else in it needs changing for the org.

### 4b: point the fork at its own images (done by rebrand)

`GHCR_NS` and `IMAGE_PREFIX` are not the owner, so the context forms above never touch them.
`fork images` (phase 5) copies to `ghcr.io/NEWORG/<name>` with **no prefix**, and `fork verify`
looks for the images there, so `fork rebrand` also sets, in `work\<REPO>`:

| File | Set to |
|---|---|
| `Installer\devsite.bat` | `set "GHCR_NS=NEWORG"` and `set "IMAGE_PREFIX="` |
| `workspace.json` | `"ghcrNamespace": "NEWORG"` and `"imagePrefix": ""` (`githubOrg` is one of the forms above) |
| `Installer\fork.bat` | `$DefaultImages = 'ghcr.io/NEWORG/'` (its `$DefaultSource` is a bare `<ORG>/<REPO>`, one of the forms above), so the fork's own `fork take` starts from the fork |
| `Installer/devsite.sh`, `Installer/fork.sh` | `DEFAULT_IMAGES="ghcr.io/NEWORG/"` (their `DEFAULT_SOURCE` is a bare `<ORG>/<REPO>`) |
| `_handoffs/` | Emptied: `README.md` kept, `INDEX.md` reset, every other file deleted |

Check both in the diff. The receiving org sets the same values in its `secrets.env` in phase 7.

### 4c: remove the personal stacks

Some workspaces also deploy side projects that are not part of the platform. List them in
`$Personal` near the top of fork.bat (names matched as whole words) and their `secrets.env` key
prefixes in `$PersonalKeyPrefixes`. Both lists are empty by default, and then 4c reports
nothing to do.

When the list is not empty, `fork rebrand` ends by listing every line in the workspace repo that
still names one of them, with a count per file. Remove them from the copy in `fork-export\work\<REPO>`:

| Folder | What to remove |
|---|---|
| Installer | Their stacks in `install.bat` (usually the bulk of the matches), plus the matching parts of `appenv.lib.sh` and the generated docs |
| Documentation | Their parts of `USER_GUIDE.md` (the Watchtower section) and the reference docs |
| router | Their nginx templates, their entries in `default.conf.template`, and the `README.md` and `CLAUDE.md` sections |
| Support | Their rows in `server/systems.js` and its generated doc |

Deciding what is personal takes judgment, so this is not automated. The easiest way is to open
Claude in `fork-export\work\<REPO>\Installer` and ask it to remove every stack that is not one of the
platform modules, naming the stacks above, with matching generated-doc changes. Do the same
in the other folders, and finish with `/review-install`. Run `fork rebrand NEWORG` again to see
what is left. A second run changes nothing that is already done.

### 4d: commit and push

```
fork push NEWORG --plan
fork push NEWORG
```

The plan lists each of the 2 repos that has changes. After you confirm, it commits them as
"Fork: prepare NEWORG" and pushes to NEWORG. Before it touches a repo, it checks that the
repo's `origin` is `NEWORG/<repo>`.

---

## Phase 5: Registry

**App images are rebuilt, not copied.** The new organization builds every image from its fork
with `/make-it-so` (phase 7), which also proves the fork builds.

**Today nothing is copied.** The local object store is SeaweedFS (`SEAWEEDFS_IMAGE` in install.bat, a pinned
tag of the public `chrislusf/seaweedfs` image on Docker Hub), which every box pulls directly. So
`fork images` reports "no mirrored third-party images to copy" and exits cleanly, with no
warning. It does not need GitHub sign-in or Docker for that. You can run it, or skip the phase.

```
fork images NEWORG --plan
fork images NEWORG
```

The mechanism is kept for a future mirror. If install.bat ever pins another third-party image
as `NAME_IMAGE="${NAME_IMAGE:-${GHCR_BASE}<ref>:<tag>}"`, add `NAME_IMAGE` to `$MirroredPins`
in fork.bat. For each listed pin, `fork images` pulls `ghcr.io/<GHCR_NS>/<IMAGE_PREFIX><ref>`.
It refuses the image if its ID does not match a `config sha256:` noted beside the pin. It then
pushes it as `ghcr.io/NEWORG/<ref>` (no prefix) and compares the digests. It uses Docker Engine
inside WSL 2 (`Installer\wsl-docker.ps1`; Docker Desktop is not needed).

---

## Phase 6: Hand-off archive (everything that is not in git)

### 6a–6d: stage

```
fork stage
```

It builds `fork-export\handoff`:

| In `handoff\` | Contents | Left out automatically |
|---|---|---|
| `workspace\` | `_archive`, plus the root files git does not track (the tracked ones are already in the fork) | `_handoffs` (the fork starts with an empty mailbox); `sync.ffs_db`, `.claude-session`, `all-projects.code-workspace`, the owner's `*.sealed` files, `_my_stuff` |
| `repo-files\<REPO>\` | Any file in the workspace repo that git ignores and that might matter (a safety net: the notes are in git), at its path under the root | Secrets, keystores, build output, office lock files, root machine files (`all-projects.code-workspace`, `fork-export\`, `.use-framework\`, `*.sealed`), and **runtime data**: the data stores of a local run (`storage\`, `data\`, `uploads\`), which can hold client documents |
| `claude-memory\` | The Claude memory of every project under the workspace root, without the drive letter | Folders listed in `$MemoryExclude` (empty by default) |
| `secrets.env.template` | Every key in `Installer\secrets.env`, with **no values** | Keys of the personal stacks |
| `secrets.settings.env` | The few **non-secret** settings `fork take` carries as they are: `DEPLOY_ENV`, `ALPHA_TARGET` / `BETA_TARGET` / `PROD_TARGET`, `LOCAL_ENGINE`, `PRODUCT_MODE`, `PRODUCT_SUBDOMAIN`, `PRODUCT_ALIASES`, `PRODUCT_FOLDER`, `AUTOFIX_ENABLE` (and their `<ENV>__` forms) | Domains, hosts, people: the new org sets its own |
| `secrets.fingerprints` | A salted PBKDF2-SHA256 fingerprint of every credential-shaped value (generated secrets, passwords, API keys and tokens, the admin and security-officer identities) of 12 characters or more, so `fork take` can prove the new file shares none of them; any other key is listed by name only. Never a value. | The settings above and the identity keys |
| `secrets.handover.env` | **Only when you set `FORK_HAND_OVER`:** the values of the third-party keys you chose to hand over (sealed into the package; the plain copy is deleted from the staging folder right after sealing) | Everything else |
| `SECRET_FILES.md` | The other secret files the projects expect, from devsite.bat | |
| `FORK_MANIFEST.txt` | From phase 3 | |
| `HANDOFF_MANIFEST.txt` | Your answer for the framework-only papers: `history-papers: included`, `excluded` or `none` | |
| `REVIEW.txt` | Your review checklist | |

It then prints `REVIEW.txt`. **Work through every item before sealing.** The checklist covers:

- **Archives and memory folders to decide on:** any `_archive\<name>.7z` listed in `$ArchiveReview`
  and memory folder listed in `$MemoryReview` (both empty by default). Are they platform or
  personal? Delete what should not go.
- **`ignored-files.txt`:** read every line, and delete from `repo-files\` anything that should not go.
- **The user and feedback memories, listed by name.** They describe the owner's preferences and
  sometimes the owner personally. Keep the ones that are project conventions, delete the personal
  ones, and remove each deleted file's line from that folder's `MEMORY.md`.
- **The template's comment lines.** A comment can quote an old value or name a personal stack.
  The checklist gives the line numbers to look at first.
- **Client data.** Skim the memory for names, case details or log lines, and remove them.
- **Handed-over values**, only if you set `FORK_HAND_OVER`: keep only what the new organization
  must go on sharing with you, and plan the rotation on your side (Phase 9).

**Handing over a credential (opt-in).** By default no secret value goes. When the new organization
must keep using a third-party service of yours for a while (a shared Stripe or Cloudflare account,
say), name those keys for the stage:

```
set FORK_HAND_OVER=CRB_NXFRAMEWORK_STRIPE_KEY,MAIL_CF_SEND_TOKEN
fork stage --restage
```

Only third-party keys that have a value qualify. `fork stage` refuses a generated key (the
`NXS_*` pair keys, `CERBERUS_DATA_KEY`, the database passwords: the fork always mints its own) and
the settings that `fork take` sets itself. `fork take` writes those values, lists them in `FORK_TODO.md`
as "replace with your own", and exempts them from the identity check only while they are unchanged.
**Rotate them on your side** once the new organization has its own (Phase 9).

Make your edits directly in `fork-export\handoff`. Running `fork stage` again refuses to
overwrite the folder. `fork stage --restage` rebuilds it from scratch, and **discards your edits**.
Run it after phase 3 if you staged before mirroring, so the manifest is included.

### The framework-only papers (`_framework/`)

`_framework/` holds framework-only papers. They name the organisation the framework came from,
so they **never go to a fork** (owner, 2026-11-26). Nothing is
asked. `HANDOFF_MANIFEST.txt` (sealed) and `HANDOFF.txt` record `history-papers: excluded` (or
`none` when the repo never had them).

- Before the push to NEWORG, the **mirrored copy** (never your repo) is rewritten so no branch
  or tag holds `_framework/`. It uses `git filter-repo --path _framework --invert-paths` if
  installed, else `git filter-branch` with `--prune-empty` and `--tag-name-filter cat`. The old
  objects are then dropped (reflogs expired, `gc --prune=now`). It is then checked: no commit may
  touch `_framework/`, and none of the papers' blobs (taken from your repo first) may be among
  its objects. If any remains, nothing is pushed and `fork` says so. The rewritten commits get
  new ids, so `fork-base` is the rewritten default branch. git-ignored files under `_framework/`
  are left out of the hand-off too.
- A `fork take` with no published hand-off strips them the same way.
- **Your repo still has them.** In way A the receiving admin can read your repo during the take.
  Remove that access as soon as `fork take` is done (Phase 9). Never merge `upstream` later
  without removing `_framework/` again.

### 6e: seal and send

```
fork seal
```

It asks twice for a password of at least 12 characters. It writes
`fork-export\handoff.sealed`, then prints its size and SHA-256 checksum.

- **Encryption:** AES-256, with the key derived from the password (PBKDF2-SHA256, 600,000
  rounds), and an HMAC check so a wrong password or a damaged file is detected. This is the same
  protection as `devsite seal-secrets`, streamed to a file because the hand-off can be hundreds of MB.
- **Password:** give it **by a different channel** from everything else, such as a phone call
  or a password manager — never by email. It is the only thing shared outside GitHub.

### 6f: publish and invite (way A)

```
fork publish-handoff
fork invite <their-admin>
```

`fork publish-handoff` pushes `handoff.sealed`, with a `HANDOFF.txt` that records its SHA-256
and your answer for the framework-only papers (it refuses when the hand-off was staged again after sealing),
as `ghcr.io/nxproject/nxframework_fork-handoff:current` — a `FROM scratch` image that is never
run. It has **no** `org.opencontainers.image.source` label, so it is not linked to the repo and
the repo's other collaborators (development sites, `clone.bat` readers) do not inherit access.
Keep it **private**. It prints its package settings page: **Manage access → Invite** the
receiving admin with role **Read**.

`fork invite <admin>` (signed in as an admin of `NXOrganization/nxframework`) gives that GitHub
account **read** access to the workspace repo and to the Claude config repo when it exists, and
prints the package pages to grant Read on (the hand-off, and any pinned image). GitHub emails the
invitation; nothing else is sent. `fork take` checks the SHA-256 when it downloads the package.

**Way B / without GHCR:** send `handoff.sealed` by any channel for `fork receive FILE`, with its
SHA-256 so they can check it arrived intact.

---

## Phase 7: Receiving org bring-up (receiving lead)

**Way A — `fork take`.** Accept the invitation, download `Installer/fork.bat` from
`github.com/NXOrganization/nxframework` (signed in, **Download raw file**) into any folder, and run:

```
fork take NEWORG --plan
fork take NEWORG
```

On Linux, download `Installer/fork.sh` instead and run `bash fork.sh take NEWORG`: it needs Git,
the GitHub CLI, Node.js and this machine's Docker Engine, and puts the workspace in `~/<WS_NAME>`.

Type `NEWORG` to confirm. It needs Git and the GitHub CLI (`winget install --id Git.Git -e`,
`GitHub.cli`). For the hand-off package it uses Docker Engine inside WSL 2: a lone fork.bat
fetches `Installer\wsl-docker.ps1` from the source repo, which offers to set up WSL and Docker
Engine if missing (Docker Desktop is not needed). It then mirrors, rebrands and pushes into NEWORG, clones
`NEWORG/<REPO>` into `<drive>:\<WS_NAME>` (keep the owner's root path; only the drive may
differ), pulls `nxframework_fork-handoff`, asks for the **seal password** (from the owner by
phone, never by email) and puts the hand-off in place exactly as `fork receive` does (the
table below). If the package is not published yet, or you have no Read on it, it says so; run
`fork take NEWORG` again later — the finished steps are skipped. Then run
`<root>\Installer\devsite.bat setup` (on Linux `bash <root>/Installer/devsite.sh setup`: tools, Claude config, shortcuts) and continue with step 3.

**Way B — the older route:**

1. **Workspace.** Download `Installer/devsite.bat` from `NEWORG/<REPO>` into an empty folder such as
   `C:\devsite-setup`, and run `devsite install`. It installs the tools, signs you in, clones
   `NEWORG/<REPO>` into the workspace root (`C:\<WS_NAME>`, which must be missing or empty, see
   [DEVSITE_REFERENCE.md](reference/DEVSITE_REFERENCE.md#where-the-workspace-goes)) and the Claude config repo into
   `%USERPROFILE%\.claude`. Use the same root path as the owner (only the drive may differ), or
   the Claude memory folders will not match. Two warnings are expected at this point: no bundle
   has been published yet, and secrets are missing.
2. **Hand-off.** From `<root>\Installer`, run `fork receive <path>\handoff.sealed`
   and enter the password. The section after this list says what it puts where.
   (Way A has done steps 1 and 2.)
3. **Secrets and identity.** `fork take` / `fork receive` have built `Installer\secrets.env`
   ([below](#the-new-secretsenv)) with fresh generated keys, `GITHUB_ORG=NEWORG`,
   `GITHUB_REPO=<REPO>`, `GHCR_NAMESPACE=NEWORG` and an empty `IMAGE_PREFIX` (matching phase 4b).
   Work through `fork-export\FORK_TODO.md` and fill in **your own** values: your domains, your
   server (`DEPLOY_HOST`, `DEPLOY_USER`), `GHCR_USER` (no default; the account that owns the token)
   and `GHCR_TOKEN`, and your own accounts for every third-party API. install.bat builds every image
   name from `GHCR_NAMESPACE` and `IMAGE_PREFIX`, and stops if `GHCR_NAMESPACE` or `GITHUB_ORG` is
   missing. `<root>\workspace.json` came with the clone and already names `NEWORG`, with an empty
   `imagePrefix` (phase 4a and 4b). Generate your own deploy key, then
   run `Installer\deploy.ps1 setup-key`. Create the per-project files listed in `SECRET_FILES.md`.
4. **Your own devsite bundle.** Run `devsite seal-secrets` with your own password, then `devsite publish`. From now on NEWORG's developers get the code (with the notes, and `_handoffs` from here on) through git, and the secrets, the
   Claude memory and any untracked root files through devsite, as described in [chapter 2 in the user guide](user-guide-2-get-your-own-copy-of-the-framework.md#working-from-a-second-computer-or-place-devsite).
5. **Images.** Run `/make-it-so` in each module.
   On each new package at `github.com/orgs/NEWORG/packages`, turn on **Inherit access from source repository**.
6. **Server.** Run `/install` against your own Linux server, and check each stack's health endpoint.
7. **People.** Add your developers to an organization team, then onboard them with `devsite`.

### What fork receive (and fork take) does with the hand-off

It unpacks the file into `fork-export\received-<date>` (beside the root), then puts each part in place:

| Part | Goes to |
|---|---|
| `_archive`, and the untracked root files | `<root>`. `_handoffs/` is reset to empty (a hand-off from an older fork.bat may still carry handoff files) |
| The repo's git-ignored files (`repo-files\<REPO>\…`) | The same paths under `<root>`, which is the clone |
| Claude memory | `%USERPROFILE%\.claude\projects`, under this machine's drive letter, with the paths inside the files changed to match |
| `secrets.env.template`, `SECRET_FILES.md`, `FORK_MANIFEST.txt`, `HANDOFF_MANIFEST.txt`, `REVIEW.txt` | Left in the unpacked `fork-export\received-<date>` folder, outside the repo, so no commit can pick them up. Delete that folder once `secrets.env` is filled in. |
| `secrets.settings.env`, `secrets.fingerprints`, `secrets.handover.env` | Used to build `<root>\Installer\secrets.env` (next section). The hand-over file is deleted right after. |

### The new secrets.env

A fork never keeps the previous owner's secrets — the same rule `/use-framework` applies to a copy.
After placing the hand-off (or, when there is none yet, straight after the clone), `fork take` and
`fork receive` build `<root>\Installer\secrets.env` from the repo's own `secrets.env.template`:

| Keys | What it gets |
|---|---|
| Every generated secret: each `NXS_<CALLER>__<CALLEE>_SECRET` (64 hex) with its `_KEY_ID` = `<caller>-<callee>-<yyyymmdd>-<8 hex>` and empty `_PREV_` keys; `SUPPORT_PROVISIONING_KEY`, `CERBERUS_DATA_KEY`, `SUPPORT_PII_KEY`, `MAIL_INBOX_INTERNAL_SECRET` (64 hex); `CERBERUS_PG_PASSWORD`, `CERBERUS_ADMIN_SECRET`, `SUPPORT_DB_PASSWORD`, `SUPPORT_DB_ROOT_PASSWORD`, `PRODUCT_DB_PASSWORD`, `PRODUCT_DB_APP_PASSWORD`, `PRODUCT_JWT_SECRET`, `CRB_PRODUCT_INBOUND_SECRET`, `CRB_PRODUCT_OUTBOUND_SECRET`, `HEALTH_MONITOR_API_KEY`, `AUTOFIX_RUNNER_API_KEY`, `MAIL_SMTP_PASS_*` (48 hex); the VAPID pair | **Minted fresh** |
| `GHCR_NAMESPACE`, `GITHUB_ORG`, `GITHUB_REPO`, `IMAGE_PREFIX` | NEWORG, NEWORG, `<REPO>`, empty |
| `SECURITY_OFFICER_EMAILS` (who gets security and breach alerts) | **Asked:** one or more emails, comma-separated; default the admin email, else your git email. The owner's value is refused. `FORK_SECURITY_OFFICERS=a@x,b@y` answers without asking; Enter with no default leaves it empty, listed in `FORK_TODO.md` |
| The settings in `secrets.settings.env` | Carried as they were |
| Opt-in hand-over (`secrets.handover.env`) | The owner's value, listed in `FORK_TODO.md` to replace |
| Everything else — Stripe, QuickBooks, Cloudflare, Turnstile, Anthropic, S3, SMTP, `GHCR_USER` / `GHCR_TOKEN`, `DEPLOY_PASSWORD`, webhook URLs, the owner's domains, hosts and contacts | **Empty**, listed by name in `fork-export\FORK_TODO.md` |
| The owner's `<ENV>__` overrides and keys the template does not have | Not written (an empty `<ENV>__KEY=` would blank `KEY`), listed in `FORK_TODO.md` |

Then it compares every non-empty value (settings and unchanged hand-overs aside) with the owner's
fingerprints, and **refuses to finish if any is identical**, naming the keys — never a value. It prints
key names only. A `secrets.env` it built earlier (first line `# secrets.env for NEWORG - built by
fork.bat`) is kept on a re-run: nothing is minted again, only settings still empty are filled, and the
check runs again. A `secrets.env` it did **not** build is refused (it may hold the owner's values):
move it out of the workspace and run again. Your own SSH deploy key and the files in `SECRET_FILES.md`
are listed in `FORK_TODO.md` too.

To check the memory, open a project in VS Code and ask Claude something only the memory would
know. If Claude does not know it, compare the folder names under `%USERPROFILE%\.claude\projects`
with the one Claude Code created for that project, and rename to match. Delete
`fork-export\received-<date>` once everything is in place.

---

## Phase 8: Verify

```
fork verify NEWORG
```

| Check | Pass when |
|---|---|
| `fork-base` tags | Each repo's tag in NEWORG matches `FORK_MANIFEST.txt` |
| Owner references | No line outside history files still names the source owner in one of the forms phase 4a rewrites (other mentions of the word are not checked) |
| devsite.bat | The fork's `Installer\devsite.bat` has `ORG=NEWORG` |
| Personal stacks | The workspace repo names none (skipped when `$Personal` is empty) |
| Images | Every app image (`:alpha`) is published as `ghcr.io/NEWORG/<name>`, with no prefix. Before phase 7, step 5 these show as `WARN`. |

**Then check by hand:**

| Check | Pass when |
|---|---|
| Clean onboarding | On a machine that has never seen the owner's account or image account, `devsite setup` ends with `Done` and **0 failures** |
| Nothing points back | On the new server, every image in `docker ps --format "{{.Image}}"` is from `ghcr.io/NEWORG` |
| Notes arrived | `_handoffs\INDEX.md` opens, the Claude memory answers, and `git ls-files "*/_my_stuff/*"` at the root gives the same count as in the owner's workspace |

---

## Phase 9: Separate

Once phase 8 passes:

1. The receiving org **removes the platform owner** from NEWORG, or downgrades them from Owner to
   Member for an agreed support period. If GitHub CLI was approved only for the handover (2c),
   the organization can revoke that too. The repos and images the platform owner created stay
   with the organization.
2. The owner **removes the receiving org's people** from `github.com/NXOrganization/nxframework`, from
   `github.com/NXOrganization/nxframework-claude-config`, and from every `ghcr.io/nxproject/nxframework_`
   package they were given during the handover, and **deletes the `nxframework_fork-handoff`
   package** (way A). Check `gh api repos/NXOrganization/nxframework/collaborators`,
   the same for `NXOrganization/nxframework-claude-config`, and each package's Manage access page. The
   owner account's other repos and images were never shared; leave them alone.
3. The owner **rotates every credential** that was handed over deliberately, and every real one
   that the phase 1c scan found.
4. The owner deletes `fork-export`. It holds bare copies of both repos, the staged notes and
   the sealed file.

**Later updates, if wanted:** the fork stays compatible with the source repo. The repo name is
unchanged, and the `fork-base` tag records the starting point. If both parties agree to share later
work, the owner grants read access (`devsite invite <user> pull`), and the new organization adds
`https://github.com/NXOrganization/nxframework.git` as an `upstream` remote and merges from `upstream/main`.
Phase 4's commit is the only expected source of conflicts.

---

## Troubleshooting

| Message | Cause | Fix |
|---|---|---|
| `<login> cannot see <ORG>/<REPO> (not found or no access)` (`fork take`) | The admin was not invited, has not accepted, or is signed in with another account | The owner runs `fork invite <login>`; accept at github.com/notifications; or `gh auth logout -h github.com` and sign in with the right account |
| `could not pull ghcr.io/…fork-handoff:current` (`fork take`) | Not published yet, or no Read on the package | Owner: `fork publish-handoff`, then grant Read on the page it prints. Run `fork take NEWORG` again |
| `the hand-off's SHA-256 … does not match the published …` | The download is incomplete or the package was replaced mid-way | Run `fork take NEWORG` again |
| `<root> exists and is not empty` / `is a git clone of …, not NEWORG/<REPO>` (`fork take`) | The workspace folder is taken | Move it aside, or set `FORK_CC` to another folder at the same path as the owner's root on another drive |
| `github.com/NEWORG is not an organization this account can see` | The organization does not exist yet, the name is wrong, or it is a personal account | Create it as an organization (phase 2), then invite the owner |
| `... is not an active member of NEWORG` | The invitation is not accepted yet | Accept it at `github.com/orgs/NEWORG/invitation` |
| `NEWORG is <ORG> itself` | The source owner was given as the target | Use the new organization's name |
| `<ORG>/<REPO>-claude-config - not found or empty (optional) - not mirrored` | The source owner has no Claude config repo, or this account cannot read it | Nothing, if there is none; otherwise share it and run the command again |
| `NEWORG/<repo> - could not create the repo` | As a Member, private repo creation is not allowed, or the GitHub CLI is not approved | Phase 2b (Repository creation: Private) and 2c (approve GitHub CLI), or make the account an Owner |
| `ghcr.io/NEWORG/<image> - push failed` | Private package creation is not allowed for members, or the token lacks `write:packages` | Phase 2b (Package creation: Private), then `gh auth refresh -h github.com -s read:packages,write:packages` |
| Errors mentioning `OAuth App access restrictions` or `SAML` | The organization restricts third-party apps, or requires single sign-on | Phase 2c and 2d, step 3 |
| `... points at '...', not NEWORG/<repo> - refusing to use it` | A folder in `fork-export\work` was cloned from somewhere else | Delete that folder and run `fork rebrand NEWORG` again |
| `push to NEWORG failed` | The branch or `fork-base` tag in NEWORG differs from the one being pushed | Read the git message above it. On a re-run after a history rewrite, delete the repo in NEWORG and mirror again. |
| `... already exists. Finish reviewing it and run fork seal` | `fork stage` will not overwrite a folder you may have edited | Seal it, or run `fork stage --restage` to rebuild it and lose the edits |
| `... value(s) are IDENTICAL to the previous owner's: KEY, ...` (`fork take`, `fork receive`) | A value in the new `secrets.env` equals one of the owner's: pasted in by hand, or a hand-over the owner no longer includes | Put your own value in for each key named. For a generated key, delete `secrets.env` and run again to mint a fresh one (credentials you already filled are then lost) |
| `... secrets.env exists and was not built by fork.bat for NEWORG` | A `secrets.env` from somewhere else is in the workspace | Move it out of the workspace (it may hold the owner's values), then run again |
| `FORK_HAND_OVER names KEY - ...` (`fork stage`) | A generated key, a setting, or a key with no value | Name only third-party keys that have a value |
| `wrong password, or ... is damaged` | Wrong password, or the file is incomplete | Check the password. Compare the SHA-256 checksum `fork seal` printed with `certutil -hashfile handoff.sealed SHA256`. |
| `docker login to ghcr.io failed` | The GitHub CLI token lacks the package scopes | `gh auth refresh -h github.com -s read:packages,write:packages` |
| `gitleaks is not available` | winget is missing or the install failed | `winget install Gitleaks.Gitleaks`, open a new window, run `fork check` again |
