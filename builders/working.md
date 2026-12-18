# Working with Claude — the technical details

For builders. The user guide's chapters 8 ([Change how something works](user-guide-8-change-how-something-works.md)),
9 ([Fix an error](user-guide-9-fix-an-error.md)) and 16 ([Your first week](user-guide-16-your-first-week.md))
say what to do; this page says what sits underneath. The commands below are what Claude runs when
you ask it; you rarely need to type them yourself.

## Workstation and tools

The hardware and the tools `setenv.bat` / `setenv.sh` install are in
[chapter 1 of the user guide](user-guide-1-set-up-your-computer.md). In more detail:

| Tool | What it's used for |
|---|---|
| **VS Code** | The only editor. One window per module folder (each has its own `CLAUDE.md`), or the workspace root when a change spans modules |
| **Claude Code (VS Code extension)** | All design, coding, testing, auditing and deploying, in a side panel next to the code |
| **Claude Code CLI** (`claude`) | Headless runs only, such as `claude -p /code-review max --fix` |
| **Docker Engine** (inside WSL 2 on Windows) | Builds every image, and runs the whole platform locally. Docker Desktop is not needed |
| **Git + GitHub CLI** | The project is ONE private repo, `github.com/NXOrganization/nxframework`, with every module as a folder. `gh` handles sign-in and repo creation |
| **GHCR** (`ghcr.io/nxproject/nxframework_<module>`) | The image registry. Servers pull from it. Image pushes to GHCR are the largest transfers |
| **Node.js** | Runs tests and tooling locally. Each image pins its own Node version in its Dockerfile, so what runs in production is set by the Dockerfile, not by your machine |
| **Chrome + Claude in Chrome** | Lets Claude click through the running app itself, locally or on a server |

- Disk: leave 30 GB or more free where Docker keeps its images (on Windows, the WSL disk on `C:`
  by default). Every module image is several hundred MB. Run `docker system df` now and then, and
  prune old images and build cache before the disk fills.
- `setenv.bat` installs all of the tools above (Chrome optional) plus the Claude Code extension;
  `setenv.sh` does the same on Linux and adds PowerShell 7 (`pwsh`), which the deploy scripts
  need there. `clone.bat` itself only checks Git and the GitHub CLI; `devsite.bat` installs its
  own set ([Getting a copy](builders/copies.md)).

## What Claude knows when a session starts

Claude starts every session with no memory of earlier conversations, except what is written down.
The important things are written down, in layers Claude loads automatically:

| Layer | Where | What it holds |
|---|---|---|
| Global rules | `%USERPROFILE%\.claude\CLAUDE.md` | Your rules for every project. Example: secrets live only in `Installer\secrets.env` |
| Project rules | `<root>\CLAUDE.md` | The project-wide rules: modules, identity from `workspace.json`, what never to touch |
| Module rules | `<root>\<Module>\CLAUDE.md` | That module's numbered rules: deploy, version stamp, audit commands, error-handling posture, compliance gates. Loaded with the root file when you open the module folder |
| Project memory | `%USERPROFILE%\.claude\projects\<project>\memory\` | Facts Claude learned and saved: decisions, corrections, where a thread stands. `MEMORY.md` is the index it loads each session |
| Commands | `%USERPROFILE%\.claude\commands\*.md` | The slash commands ([below](#commands)), merge-installed from the project's `claude_commands/` |
| Skills | `%USERPROFILE%\.claude\skills\` | Larger capabilities, such as `document-codebase` and `document-docx` (from `claude_skills/`) |
| Maintainer docs | `<Module>\_my_stuff\generated_docs\` | Each module's architecture, business rules, data model, operations and ADRs |
| Playbooks | `<Module>\_my_stuff\documentation\*.md` | Long-form designs and staged plans for big work ([below](#playbooks-and-stages)). Claude reads one when you name it |
| Handoffs | `<root>\_handoffs\INDEX.md` | Open requests between modules. Each module's session scans it at the start |

`TO_DO.md` at the root lists every manual step still open (provider accounts, DNS, compliance
paperwork).

## The daily loop, underneath

1. Open the module in VS Code (usually `Product`) and start a new session; it scans
   `_handoffs\INDEX.md` for threads addressed to the module.
2. Checks every session: `npm test` and any linters the module defines, such as a catch-posture
   lint.
3. Verifying in the running app: `/install alpha --local-build` builds the working tree and runs
   it on the local platform, at `https://app.nxframework.localhost`. Claude signs in through the
   real login with a TOTP code and reads any email in Mailpit at `http://localhost:8025`.
4. Review: `/code-review` on the diff for a normal change; an audit command for a sweep.
5. `/make-it-so` refuses to build from a branch that is missing commits on `main` that touch this
   module, injects the build identity, builds the image and pushes `git-<sha>` and `:alpha` to
   GHCR. `:alpha` is last-push-wins.
6. Confirming it's live: on a server, Watchtower pulls the new tag within its interval
   (`UPDATE_INTERVAL`; [chapter 10](user-guide-10-publish-an-update.md)). Check the module's
   `/health` route: `build.commit` must equal `git rev-parse --short HEAD`. Pushed is not the same
   as running.
7. `/commit-session` commits, pushes, merges the session branch into `main`, pushes and prunes the
   branch. It stages everything, so check `git status` for stray files first, and review the diff
   (`git diff`, or the Source Control view) before anything is merged. `/abandon-session` deletes
   the branch locally and on origin without merging; it never touches `main`, and if the branch
   holds a framework update it stops and asks first.
8. At the end of a set of changes, `/document-codebase` refreshes the module's
   `_my_stuff/generated_docs/`.

## Rules, memory and commands

Where a correction is made durable:

- A rule that **every module** (or every app, every billed module, …) must follow: a file in
  `knowledge\` and a row in `knowledge\INDEX.md`. New modules get it from `/new-module`; for an
  existing module, ask in its session to `apply knowledge/<rule>.md`.
- A **module-wide rule**: that module's `CLAUDE.md`, as a numbered rule with its reason.
- A **fact or preference**: memory. "Remember that …" makes Claude write a memory file.
- A **repeated multi-step chore**: a command ([Writing your own command](#writing-your-own-command)).

To find out what an odd rule was preventing before you delete it:
`git log -S "<phrase>" -- CLAUDE.md`.

## Commands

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
| Keep several sets of settings and choose one | `/use-secrets [<name> \| new <name> \| show <name> \| base]` | Profiles inside `secrets.env` (admins, security officers, targets…); takes effect on each environment's next `/install` |
| Leave a module out of an environment, keeping its data | `/disable-module <key\|imaging> [alpha\|beta\|production\|all]` | Edits `secrets.env` only; the next `/install` removes its containers, hosts, landing card, watch and backup, and keeps its volumes, bucket and secrets |
| Bring a switched-off module back | `/enable-module <key\|imaging> [alpha\|beta\|production\|all]` | The next `/install` starts it on the data it kept |
| Take a product out of the project for good | `/remove-product <Folder\|key>` | Plan first (read-only), then the key typed to confirm; removes the folder, its registration, pairs and list entries (its `secrets.env` keys only if you agree) and writes the hand steps to `TO_DO.md`. Refuses while it is installed anywhere; its data stays on the hosts |
| Bring in a product that exists elsewhere, with its history | `/import-module <source> <Folder>` | Renames the old identity through a map you confirm, drafts its registration (`converting`), writes a conversion report; `gate <Folder>` later makes it `active` |
| Take the framework's later changes | `/framework-update` | A git merge rewritten with your names; shows the plan and the result, commits only on your OK, on the current branch: run it only on work you will keep, and `/commit-session` right after |
| Change server configuration, add a stack or a secret | `/review-install`, then `/install <env>` | `install.bat` is the source of truth for every server. Recreates every stack and keeps data volumes. Checks first that the published images hold your latest code |
| Reconfigure one stack | `/install reconfig <stack> [env]` | Regenerates its environment file from `secrets.env` |
| Show a local install to someone elsewhere | `/share [product [<label>]\|support\|cerberus\|<module key>]` · `/share site [<module> …]` · `/share stop [site\|<module>\|all]` · `/share status` | Local target only. Shows a Cloudflare link and the share's sign-in code (typed in place of the authenticator code); product by default, one of its extra hosts with `/share product <label>`, or another product by its module key. With several products, `/share site …` shares the landing page and the products you pick, each card linking to its share. Test data only ([sharing a local install](reference/SHARE_TUNNEL.md)) |
| Sweep a whole module for bugs | `/audit-codebase` | Multi-agent; each finding verified by a skeptic, then fixed. Writes an HTML report to the module's `_my_stuff` |
| Check every inbound endpoint | `/audit-api` | Validation, sanitization and rate limiting per endpoint, with a matrix report |
| Check database indexes | `/audit-db` | Report only |
| Check shipped dependencies | `/audit-npm` | `npm audit --omit=dev`, in-range fixes only |
| Prove the live app works | `/audit-end-to-end` | Drives the real site, fixes, reviews, deploys and re-verifies until clean |
| Start a new module | `/new-module <name> app` or `headless` | Waits for your sign-off on `functionality.txt` first |
| Refresh the architecture diagram | `/update-arch` | Re-verifies every cross-module edge from source |
| Answer the handoffs waiting on you (or say "handle handoffs") | `/handle-handoffs [recipient …]` | Reads every thread addressed to this module (or, at the root, the whole workspace), decides each ask with reasons (asks you only for real decisions), does small work or plans larger work, writes the reply and its `INDEX.md` row |
| Finish this module's open handoffs | `/complete-handoffs` | The threads you started. Can run under `/loop` until the mailbox is clear |

**Other tools in the same panel:**

- **Module phrases.** Some jobs are defined in a module's `CLAUDE.md` as words rather than files,
  for example "audit codebase", "audit end to end", "audit npm" and "audit api". Each module's
  version names its own focus (money-safety in Cerberus, the PHI-free sink in Support, relay
  safety in mail).
- **Built-in and installed skills.** `/code-review` (with an effort level; `max` is costly, so
  keep it for when a rule asks for it), `/document-codebase` (writes or refreshes
  `_my_stuff/generated_docs/`), `/document-docx` (builds a Word document from them), `/loop`
  (repeat a command on an interval), `/simplify` and `/security-review`.

### Writing your own command

When you catch yourself typing the same multi-step instruction a third time, make it a command: a
Markdown file in the project's `claude_commands\` with a `description:` line in its front matter,
then the procedure in numbered steps, the guardrails and what to report. Use the existing files as
models: `make-it-so.md` shows a shell block that must run exactly as written; `complete-handoffs.md`
shows a command that loops. Copy it to `%USERPROFILE%\.claude\commands\` (or rerun the
merge-install) and commit it with the project.

## Playbooks and stages

A playbook lives in the module's `_my_stuff/documentation/`, with a companion stage log. Each
stage runs in a fresh session started with one sentence, such as
`Run stage S4 per _my_stuff/documentation/ORDERS_PLAYBOOK.md`. Record `/cost` per stage in the log
if you track token cost.

## Changing settings and servers

| You want to… | Use |
|---|---|
| move an environment (e.g. production to AWS) | `/target <env> <provider>`: edits `secrets.env`, `workspace.json` and `TO_DO.md` (it appends the provider steps); never installs |
| apply configuration to a server, or reinstall | `/install <env>` (idempotent; data volumes are kept) |
| change one stack's configuration | `/install reconfig <stack> [env]` |
| add or change a configuration key | `Installer\secrets.env.template`, then `/review-install` and `/install` |
| change the platform code itself (Installer, router, Support, Cerberus, mail, commands, knowledge base, kits) | the [maintainers' guide](MAINTAINERS_GUIDE.md#_3-where-each-kind-of-change-goes): where each kind of change goes, the verification gate and the end-to-end test |
| take the framework's later fixes and features | `/framework-update` ([chapter 13](user-guide-13-take-in-framework-updates.md)) |

## Tests and traps

**Tests.**

- Unit and lint checks run in every session: `npm test` and the module's linters.
- Acceptance scripts: make each print PASS or FAIL per check and exit non-zero on failure.
- The kits' own tests: `node --test kits/ui_default/tests`, `node --test kits/doc-kit/tests` (and
  `npm ci && npm test` in `kits/doc-kit/server/` and in `kits/espanso-kit/`; `npm ci` in
  `kits/docboard-kit/thumbs/` before the docboard tests, whose thumbnail tests are skipped without
  it), `node --test kits/mcp-kit/tests`, `node --test kits/docboard-kit/tests` and
  `node --test kits/service-kit/tests`.
- In each app: drift tests that fail when its copy of a kit file differs from the kit;
  `check-help`, which fails while any field or button has no help; and `check-no-card-fields`,
  which fails if a screen asks for a card number, expiry or security code.

**Traps, in technical terms.**

| Trap | What to know |
|---|---|
| Identity is data | The name, slug, domain, GitHub owner and image prefix come from `workspace.json`. Never hard-code them in a new file |
| `_my_stuff/` | Notes, playbooks, audits and generated docs. Committed to git but never in a Docker image (dockerignored). Don't add it to a `COPY` |
| Catches | A `catch` may hide an error from the user, never from telemetry. Every non-trivial catch carries a posture marker (`fail-closed`, `fail-open`, `surface`, `degrade`, `best-effort`) and reports through `reportHandled` |
| Line endings | Files that run on Linux must be LF. `.gitattributes` handles it; don't override it |

## Maintainer docs

Each module's `<Module>\_my_stuff\generated_docs\` has the same shape: `README.md` first (purpose,
quick start, build, test, run, repo map), then `architecture.md`, `modules/`,
`business-rules.md`, `data-model.md`, `integrations.md`, `operations.md`, `glossary.md` and
`adr/`.
