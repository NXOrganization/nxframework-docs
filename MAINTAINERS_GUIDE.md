# Maintaining the NXframework platform

This guide is for whoever changes the **platform code itself**: the Installer, the router,
Support, Cerberus, mail, the commands, the knowledge base and the kits. It is not about the
product, which chapter 3 of the [user guide](USER_GUIDE.md) covers. For what the platform is and
how a request flows, read the [overview](OVERVIEW.md); for everything a user and a developer do
day to day, the [user guide](USER_GUIDE.md). Keep the user guide in step when a script, a command
or the daily loop changes (each fact lives in one place in it).

<!-- SKELETON-ONLY:BEGIN — /use-framework deletes everything between these markers -->
**In the framework.** This folder is the template that projects are made from. This guide
ships with every project, because a project may change its own copy of the platform code
too; `/use-framework` removes these framework-only blocks (and the last two sections) and
rewrites the rest. Decisions, history and open items of the framework live in
PLAYBOOK.md.
<!-- SKELETON-ONLY:END -->

## 1. Ground rules

<!-- SKELETON-ONLY:BEGIN — /use-framework deletes everything between these markers -->
- **The framework is never deployed.** Nothing is installed, and no DNS, certificate or
  cloud resource is created for it. `workspace.json` has `"skeleton": true`, and
  `deploy.ps1`, `/install`, `/share`, `/target`, `/make-it-so` and `/audit-end-to-end` refuse while
  it does. To see a change running, make a throwaway project (§6).
- **Placeholders only.** The project identity is `NXframework` / `NXFRAMEWORK` /
  `nxframework` / `nxframework.com`, read from `workspace.json`. Never hard-code a real
  name, domain, email, org or path (§8).
- **The framework's GitHub account holds other repos and images.** The framework is the
  repo `github.com/NXOrganization/nxframework` and the images `ghcr.io/nxproject/nxframework_<module>`.
  Never create or touch a repo or image in that account whose name does not start with
  `nxframework`, and never write an image name there without the `nxframework_` prefix.
- **No references to any other workspace**: its name, paths, products, people, domains or
  credentials. The deny-list (§5) enforces it.
<!-- SKELETON-ONLY:END -->
- **The identity comes from `workspace.json`.** Name, slug, domain, GitHub owner and repo,
  image namespace and prefix: read them, never hard-code them in a script or a doc.
- **One source for secrets.** Every value that survives an install lives in
  `Installer/secrets.env`; `install.bat` (and `reconfig.sh` for one stack) is the only
  thing that turns it into a stack's environment file. `secrets.env.template` holds key
  names only, never a value.
- **One repo; images are named from the namespace.** The source is ONE private repo,
  `github.com/NXOrganization/nxframework` (`workspace.json` `githubOrg` = the owner, a key name
  kept for older readers, and `repo`). Images are
  `ghcr.io/<GHCR_NAMESPACE>/<IMAGE_PREFIX><module>`, here `ghcr.io/nxproject/nxframework_<module>`.
- **Shared commands stay backward-compatible.** `claude_commands/` and `claude_skills/`
  are also installed into `~/.claude`, where other workspaces use them, including older ones
  without `workspace.json` (§4).
- **No paths of one machine.** Write `<root>` (the folder holding `workspace.json`) in docs
  and reports, never a drive-letter path such as `D:\Projects\<folder>`.

## 2. What is in the folder

The whole folder is **one git repository** (`<root>\.git`, branch `main`), published as the
private `github.com/NXOrganization/nxframework`. Every path below is a folder or file in it.

| Path | What it is |
|---|---|
| `Installer/`, `router/`, `Support/`, `Cerberus/`, `mail/`, `Product/` | The modules (folders, not repos). Each has a `CLAUDE.md` (rules for working in it), its own `.gitignore` / `.gitattributes` (git applies them inside the folder), and `_my_stuff/generated_docs/` (maintainer docs from `/document-codebase`). Each image is built from its module folder. The product folder's name is `workspace.json` `product.folder`. |
| `imaging/` | The optional imaging module: a headless DICOMweb service (`src/core/*` pure engine with injected ports, `src/server/*` Express with `nx-hmac v2` per caller and the tenant in the signed path `/api/dicomweb/<tenant>/…`, S3 bytes, Postgres index, bounded parse workers, the Support channel) and `client/` (the signed client a product copies). Off until a project turns it on (rule `knowledge/imaging.md`). |
| `Documentation/` | `OVERVIEW.md` (its module names link to `modules/`), `modules/` (one user guide per module: what it does, what you set, everyday jobs, checks; update a module's guide when its settings or jobs change), `USER_GUIDE.md` (one guide, five chapters: getting the framework, setting up your project, creating the application, working with it, operations), this `MAINTAINERS_GUIDE.md`, `examples/` (worked examples kept as written on their day, e.g. `stores/`: a whole first project from spec to build plan, linked from user guide §3.5), and `reference/` (`DEVSITE_REFERENCE.md`, `FORK_PLAYBOOK.md`, `CLOUDFLARE_SETUP.md`, `SHARE_TUNNEL.md`, `INCIDENT_RESPONSE.md`, `PATCHING.md`, `CONTROLS_MAP.md`: update its file and rule references when a control moves), linked from the guide only where a deep dive is needed. |
| `setenv.bat` | Prepares a Windows machine before `clone.bat`: checks for and (asking first) installs Git, the GitHub CLI, VS Code with the Claude Code extension, Node.js LTS, optionally Chrome, and WSL 2 with Docker Engine (its Docker step follows `Installer/wsl-docker.ps1`: keep them in step). `setenv.bat check` only reports. Stored CRLF byte for byte (`-text`), like `clone.bat`. |
| `setenv.sh` | The Linux twin of `setenv.bat` (keep the two in step): the same tools, plus PowerShell 7 (`pwsh`, for `deploy.ps1`) and Docker Engine, installed with apt or dnf from each tool's own package source after asking; run as the user (sudo for installs; refuses root unless `SETENV_ALLOW_ROOT=1`). No desktop session → VS Code and Chrome optional. `bash setenv.sh check` only reports. LF, like every `.sh`. |
| `clone.bat`, `clone.sh` | Gives an invited person a fresh, detached copy with new local keys, an empty `_handoffs/` and the security officers they name (user guide chapter 1). `clone.sh` is the Linux/macOS twin. `clone.bat` is stored CRLF byte for byte (`-text`), because it is downloaded raw from the repo page; `clone.sh` is LF (`*.sh`). |
| `Installer/devsite.bat`, `Installer/fork.bat` | A second development site, and another organization taking its own copy. Both are reached the same way as `clone.bat` (a GitHub invite, then a raw download from the repo page), so both are stored CRLF byte for byte too (`-text` in `Installer/.gitattributes` and the root one). There is deliberately no root copy or wrapper: one source each, linked from `README.md`. |
| `Installer/devsite.sh`, `Installer/fork.sh` | Their Linux twins, siblings in `Installer/` (still no root copy): the same modes, prompts, refusals and file formats, so a sealed file made on one system opens on the other. Each is a bash stub plus a Node.js section (the `.bat` files embed PowerShell the same way). fork.sh reads `devsite.bat`'s `set` lines, the one source of the repo list and identity defaults. A change to a `.bat` goes into its `.sh` twin in the same commit. LF (`*.sh`). |
| `Installer/wsl-docker.ps1` | The Docker engine for every Windows tool: Docker Engine inside WSL 2, set up when missing (Docker Desktop is not needed). |
| `Installer/image-freshness.ps1` | The image check `deploy.ps1` runs before an install that pulls (and as `check-images`): for each module image under the environment's tag, the build commit (`NX_COMMIT`, or the `git-<sha>` tag on the same digest) against the module folder's last commit, read-only from GHCR. A new module is found from `workspace.json` `modules` and its compose file, so nothing needs registering. |
| `Installer/move-data.ps1`, `Installer/move-data.sh` | `deploy.ps1 move-data`: moves an environment's data from the server `/target` recorded (`MOVEFROM_<ENV>__*` in `secrets.env`) to its current one — freeze, encrypted export, verified restore, bucket copy; never deletes on the old host (`Installer/_my_stuff/generated_docs/modules/move-data.md`). `deploy.ps1` strips `MOVEFROM_` lines from every staged `secrets.env`, so the old credentials never reach a host. |
| `Installer/import-product.mjs` | The engine of `/import-product`: `plan` (clone, count, draft the name map; read-only), `apply` (the source's history rewritten into `<Folder>/` through `fast-export --no-data` and a path prefix, merged `--no-commit`; the name map at word boundaries; `platform.json` and `deploy/compose.yaml` drafted and checked with `platform-modules.mjs`'s own `validateModule`; the conversion report; `workspace.json` `modules`), `report`, `gate [--activate]`, `abort`. Test: `Installer/test/import-product.test.mjs`. |
| `Installer/framework-update.mjs` | The engine of `/framework-update`: merges the framework's changes since `workspace.json` `framework.base` into a project, rewritten with the project's identity (`Installer/_my_stuff/generated_docs/modules/framework-update.md`). It holds a second copy of the placeholder rules (§8), with the tokens assembled from parts so a project's rewrite leaves it alone. Tests: `node --test "Installer/test/*.test.mjs"`. |
| `router/legal/`, `router/legal-build/` | The legal documents: `legal/` is the **project's own** text (`legal.json` with business details, flags and the document list, plus one Markdown file each; framework templates until `/use-framework` fills them), `legal-build/` the dependency-free renderer (`build.mjs`, its `assets/` `legal.css` + `legal-links.js`, `test/`). The router image renders them in a build stage, `docker/31-legal-domain.sh` fills `{{DOMAIN}}` at start, and `nginx/snippets/nx-legal.conf` serves `/legal/` on the apex, `app.`, `support.` and `cerberus.`. Every login and the landing footer link them through `/legal/legal-links.js`; the Inbox reads `/legal/index.json` server-side (mail patch 0015). Rules: `knowledge/legal-and-privacy.md`, `knowledge/accessibility.md`. |
| `THIRD_PARTY_NOTICES.md`, `sbom/`, `Installer/third-party-notices.mjs` | Every third-party package, vendored library, base image and font each image ships, with its licence and a **Needs review** list (copyleft, unknown), plus one CycloneDX 1.5 SBOM per module image (`sbom/<image>.cdx.json`; kits get none). Generated, never edited by hand; the SBOM of an image `git-<sha>` is the file at that commit, and `/make-it-so` refuses to build while they are stale; `Installer/third-party-licences.json` records licences a lockfile lacks. |
| `README.md` | "Got an invite?" steps (which of the three scripts for which case), then what the project is. |
| `claude_commands/` | Slash commands, merge-installed into `~/.claude/commands`. |
| `claude_skills/` | `document-codebase`, `document-docx` (merge-installed into `~/.claude/skills`). |
| `knowledge/` | The knowledge base: every rule a module must follow, one file each (`INDEX.md` lists them with the condition under which each applies). `/new-module` is only the procedure that applies them. |
| `kits/` | Every kit, one folder each (`kits/README.md`; the user-facing pages are `Documentation/kits/`, published with the docs). Modules copy kit files byte for byte (drift tests), **only the parts they use** (`knowledge/kits-in-image.md`), so an image never carries an unused kit, tool, test or doc. A new kit goes here, with its rule in `knowledge/`. |
| `kits/doc-kit/` | The document tools: `shared/` (the opener `cc-document.js`, the sidebar host `view-doc.js`), `pproc/` (PDF.js + our hook), `wproc/` (the DOCX editor + our wrapper), `vproc/` (video) and `tests/` (`node --test kits/doc-kit/tests`). Third-party engines live unmodified under `vendor/` with `LICENSE` and `VERSION`. Copied into apps that declare `documents:` (rules `knowledge/document-tools.md`, `pdf-forms.md`, `word-processing.md`). Kept in every project, for the modules that need it later. |
| `kits/ui_default/` | The default UI kit: the UI standard (`cc-notify.js`, `UI_GUIDELINES.md`), copied into every full app, never into a headless service (rule `knowledge/ui-kit.md`). Another UI kit would be `kits/ui_<name>/`; an app copies exactly one. Kept in every project. |
| `kits/mcp-kit/` | Record documents for AI: the Markdown shadow tree (`lib/shadow.js`), the converter sidecar `converter/` (its own image: PyMuPDF + Tesseract OCR for PDF/scans, markitdown-ts for Office/HTML; no secrets, internal network only), tokens, and the stateless MCP server (`lib/mcp.js`, `lib/http.js`); `tests/` (`node --test kits/mcp-kit/tests`). Copied into apps that declare `mcp` in `documents:` (rule `knowledge/document-mcp.md`). |
| `kits/record-kits/` | Notes, documents, activities, appointments and workflow for a record: a shared `core` (gate, HTTP helpers, events, tab strip, stylesheet) and five optional parts, each `server/` + `ui/` (rule `knowledge/record-features.md`). The Mongo operators the kits may use are exactly those `core/tests/memory-db.js` implements. |
| `kits/llm-kit/` | The self-hosted LLM: `gateway/` (the gateway, the pinned weights download, model selection, the catalog a product edits) and `client/` (the app's client). Install: the `product-llm-pull` / `-backend` / `product-llm` blocks in `install.bat` (rule `knowledge/llm.md`). |
| `kits/ai-kit/` | The app's AI layer on the LLM kit: features, versioned prompts, `<data>` blocks, switches, the disclosure audit, budgets, tools, page-cited summaries, the "AI-generated" label and a person's confirmation of significant results (rule `knowledge/ai-features.md`; the labels' UI is `kits/ui_default/cc-ai.js`). |
| `kits/service-kit/` | Signed service-to-service calls (`nx-hmac.cjs`, rule `knowledge/service-auth.md`). |
| `kits/billing-kit/` | A product's provider charges and metered usage, reported signed to Cerberus through a durable outbox (`cost()` / `usage()` / `flush()`; rule `knowledge/provider-costs.md`). ai-kit reports each call's tokens through it. |
| `kits/voice-kit/` | Phone calls through Twilio: `server/twilio.js` (the carrier: calls, answer documents, signatures), `server/voice.js` (`createVoice`: click-to-call routes, webhooks, the CallSid → tenant index, billing per leg), `server/tcpa.js` (do-not-call, consent, calling hours for automated calls), `server/meter.js` (minutes to billing events), `server/elevenlabs.js` (signed URL, speech to text, the webhook signature), `server/agent.js` (`createAgent`: the AI call — signed media stream bridge, the custom-LLM route through ai-kit, the post-call webhook, drafts), `server/dictation.js` (`createDictation`), `ui/cc-click-to-call.js` (the 📞 button), `ui/cc-voice-agent.js` (consent and the draft review), `ui/cc-voice.js` (the 🎤 dictation). Rule `knowledge/voice.md`. |
| `kits/sms-kit/` | Text messages through Twilio: `server/sms.js` (`createSms`: `send()` with the guard order, routes, webhooks, the number registry and shared-number routes, billing per segment), `server/consent.js` (the consent registry), `server/templates.js` (declared templates, tenant wording, the opt-out footer, segments), `ui/cc-sms.js` (send dialog, registry, template editor). Uses voice-kit's `server/twilio.js` (`sendMessage`, message callbacks) and `server/tcpa.js`. Rule `knowledge/sms.md`. |
| `kits/mail-kit/` | Letters through Lob: `server/mail.js` (`createMail`: each piece claimed before Lob is called, the same-key retry of an unknown outcome, the signed webhook, billing once at the first in-mail event, routes, `release()`, the pending-price sweep), `server/lob.js` (the Lob client, address check, webhook signature), `server/prices.js` (a letter's price from the operator's sheet), `ui/cc-letters.js` (the composer). Rule `knowledge/physical-mail.md`. |
| `kits/phone-kit/` | A paired phone: `server/devices.js` (pairing codes and devices, hashed, one live phone per user), `server/phone.js` (`createPhone`: the page's routes, the pairing page and claim, the phone's routes, the request queue, the photo upload through record-kits `documents.addFile`, the `/ws/phone` socket, pub/sub), `ui/cc-phone.js` (pairing window, "From phone" Documents tool, call and text). Rule `knowledge/phone-app.md`. `android/`: the Android app (Gradle: `core/` pure Kotlin with its JVM tests, `app/`; identity in `gradle.properties`; each project signs it with its own key and publishes it at `apps.<domain>`). |
| `_handoffs/` | The file-based message channel between modules (`README.md`, `INDEX.md`). |
| `workspace.json` | Project identity (`githubOrg` = GitHub owner, `repo`), the product folder, per-environment targets. |
| `CLAUDE.md` | Workspace rules. |
| `.gitignore`, `.gitattributes` | The union of the modules' ignore rules (secrets, keys, `*.sealed`, local state), and LF for everything that runs on Linux (`install.bat` included), CRLF for `*.bat` / `*.ps1`. |

<!-- SKELETON-ONLY:BEGIN — /use-framework deletes everything between these markers -->
Framework-only, deleted from a project's copy by `/use-framework` (and never taken by
`/framework-update`): `PLAYBOOK.md`, `TBD.txt` (the original brief, never modified),
`claude_commands/use-framework.md`, `.github/workflows/publish-docsify.yml` (publishes the
framework's documentation site; it also refuses to run in any other repo), and `_framework/`
(records kept verbatim: `history/THE_CHANGE.md`, the paper on the methodology the framework
applies, written about the platform it came from, and `history/NXI_ONE_ARCHITECTURE.md`, that
platform's current architecture; both confidential). `_framework/` names that organisation and
its products, so it is excluded from the deny-list. It never goes to a fork: `fork take` removes
it from the fork's files and history. Never link it from a shipped file. In the framework,
`workspace.json` also has `"skeleton": true` and `masterPath` (a `clone.bat` copy has
`clonedFrom` instead), and `README.md` has a `FRAMEWORK-INTRO` block that `/use-framework`
replaces.
<!-- SKELETON-ONLY:END -->

`devsite.bat` clones and pulls this one repo (the root IS the clone); its GHCR bundle only
carries the sealed secrets and untracked root files.

**One distribution mechanism for all three scripts.** The owner invites a GitHub account
(`devsite invite <user> pull` for a copy, `devsite invite <user>` for a development site,
`fork invite <admin>` for another organization) and grants GHCR package access by hand on the
pages those commands print (GitHub has no API for it). The recipient downloads the script raw,
it signs in with `gh auth login --web`, checks access with `gh repo view`, and on no access says
exactly what to ask for. Secrets and notes never go by email or into git: they ride sealed in a
private GHCR package (`<prefix>devsite-workspace`, `<prefix>fork-handoff`). The seal password is
the only thing shared out of band, and every message that mentions it says so.

## 3. Where each kind of change goes

| Change | Edit | Also |
|---|---|---|
| A new configuration key | `Installer/secrets.env.template` (name + comment, no value); read it in `install.bat` or an `appenv.lib.sh` writer | `reconfig.sh` if a stack it supports uses it; minted secrets via `nx_secret` (stable, never printed); a key a person fills gets its setup steps in the user guide |
| A stack's env file | its `write_<stack>_dotenv` in `appenv.lib.sh` (owner-only, `chmod 600` first) | shared with `reconfig.sh` |
| A target rule (local vs host) | `appenv.lib.sh` (`resolve_deploy_target`, `apply_local_mode_defaults`) | `install.bat`'s early read before §1 must agree |
| The local Docker engine (Windows) | `Installer/wsl-docker.ps1` | every Windows tool uses it; `install.bat` §2 for the engine checks inside WSL |
| A new subdomain | `router/nginx/templates/default.conf.template` (the :443 vhost and the :80 list) | `CERT_SANS` in `install.bat`; `html/products.json` if it is a product |
| A new module | `/new-module`: a new FOLDER in the one repo (no new repo) | register it in `install.bat` (incl. its `_afx_add` row), `APP_CONTAINERS`, Support's `systems.js` (`repo` + `subdir`), `workspace.json.modules`, devsite.bat `SHORTCUTS` |
| A rule only one product needs (its own scope below the tenant, a public surface, customer payments, hardware, one country's law) | that module's `CLAUDE.md` and `_my_stuff/`, as an addition or a stated deviation | never `knowledge/`: it holds only what every module of a kind must do |
| A rule every module (or every app, every billed module, …) must follow | `knowledge/<rule>.md` + its row in `knowledge/INDEX.md` (format there) | a new `functionality.txt` option goes into `/new-module` §0 and user guide chapter 3; never write the rule only into a command |
| A command or skill | `claude_commands/` or `claude_skills/` | backward-compatible (§4); no project's or organisation's names in it |
| A legal document's text or a new document | `router/legal/<name>.md` + its `documents` entry in `legal.json` (placeholders `{{NAME}}` … `{{DOMAIN}}`, never a literal identity; `<!-- if <flag> -->` blocks) | `node router/legal-build/build.mjs router/legal <tmp>` must pass; in the framework the documents are templates every project starts from, so keep brackets for owner-only values |
| A login page or a page footer | `data-legal-links="login"` / `"landing"` + `/legal/legal-links.js` | never copy a legal page into a module or serve anything under `/legal/` (the router answers first); a site the router does not front reads `https://<root>/legal/index.json` (as mail patch 0015 does) |
| A new image, font or vendored folder, or code adapted from someone else's | `provenance.json` (framework) or `provenance.project.json` (project) | an entry: `ours` (`path`, `what`) or `notOurs` (`path`, `name`, `author`, `licence`, `kind`, `source`, `notes`), then `node Installer/third-party-notices.mjs` rewrites `PROVENANCE.md` (`knowledge/provenance.md`) |
| A new dependency, vendored library, base image or font | the module | regenerate `THIRD_PARTY_NOTICES.md` and `sbom/` (`node Installer/third-party-notices.mjs`), read its **Needs review** list and commit both; a licence the lockfile lacks goes into `Installer/third-party-licences.json` with its source |
| Behaviour or a public API in a module | the code | the module's `_my_stuff/generated_docs` in the same change (each module's `CLAUDE.md` says so) |
| A decision | an ADR in the module's `_my_stuff/generated_docs/adr/` | say what it replaces, in the ADR itself |
| A fix every project should get | the framework, committed and pushed | each project takes it with `/framework-update`; it arrives as a merge, so keep changes to files projects extend (`install.bat`, `systems.js`, the registries) small and well-placed |
| A change a project's own code may have to follow (a value a product or module read that the framework no longer gives it, a contract that changes shape) | the framework, as above | an entry at the top of `Documentation/reference/UPGRADE_NOTES.md` (who, what changed, what to do, how to check): `/framework-update` shows the entries an update adds in its plan and its report |
| In a project: a change to a framework module (Installer, router, Support, Cerberus, mail, the kits, …) | decide first (knowledge/framework-changes.md): project-specific at an extension point (make it here), general (send it to the framework, then `/framework-update`), or a last-resort local change | record it: `framework-update.mjs review … --as local\|upstream`; `/commit-session` asks about unreviewed ones (`touched`), `/framework-update drift` lists them all; a handoff to a framework module alerts the user |

<!-- SKELETON-ONLY:BEGIN — /use-framework deletes everything between these markers -->
In the framework, also log every decision in `PLAYBOOK.md`'s progress log (and its
carry-forward table if something stays open).
<!-- SKELETON-ONLY:END -->

## 4. Shared commands and skills

- Every command that needs a path finds the workspace root the same way: walk up from the
  working directory to the first folder with `workspace.json`, else the first with
  `Installer\install.bat`. Values come from `workspace.json` when it exists; otherwise the
  command's own fallback, which is what an older workspace uses.
- **Two repo layouts.** ONE repo at the root (`workspace.json` has `repo`, or `<root>\.git`
  exists and the module has no `.git` of its own): git work happens once at the root, and an
  image is built from its module folder. An older workspace: one repo per module. Commands
  that touch git (`/commit-session`, `/abandon-session`, `/make-it-so`, `/new-module`) detect
  the layout and keep the per-module path.
- A value an older workspace needs, but a shared command must not contain, goes into the
  **per-machine** `~/.claude/site-defaults.json` (or `~/.claude/skills/<skill>/site-defaults.json`),
  never into the shared file. Today: `archDirs`, `secretsEnv`, and the docx renderer's
  `preso` / `entity`.
- Keep the build-arg names `NX_COMMIT` / `NX_BUILT_AT` and the `X-Accounting-*` headers:
  they are contracts shared with older workspaces.
- A shared command must not quote this workspace's identity (name, slug, image prefix): every
  project installs the same file. Say "the prefix in `workspace.json`", not the value.
- Commands are merge-installed: identical files are skipped, differing ones are shown as a
  diff and backed up as `*.bak-<date>` before replacing.

## 5. The verification gate

Run all of it before calling a change done.

<!-- SKELETON-ONLY:BEGIN — /use-framework deletes everything between these markers -->
- **Deny-list** (framework only): the patterns in PLAYBOOK.md §8 item 1 (one case-insensitive
  list plus a case-sensitive one), run over everything except `.git`, `node_modules`, `vendor`,
  `PLAYBOOK.md`, `TBD.txt` and `_framework/`. Only the whitelisted hits listed there may
  remain. (The patterns are kept only in PLAYBOOK.md so that no shipped file contains them;
  details and the whitelist: PLAYBOOK.md §8.)
- **Empty mailbox** (framework only): `_handoffs/` holds `README.md`, `INDEX.md` and open threads
  only. A closed thread is deleted (not moved to `completed/`) and its rows removed, so no copy
  ships another workspace's history (`_handoffs/README.md`, "A new copy starts empty").
<!-- SKELETON-ONLY:END -->
- **Secrets scan:** no `.env`, `secrets.env` or private key in the repo; token shapes
  (`ghp_`, `sk-ant-`, `sk_live_`, `AKIA`, `-----BEGIN`) only in test fixtures.
- **Scripts:** `bash -n` on every `.sh` outside `vendor/` (upstream code stays unmodified; report a fault upstream) and on `install.bat`; `deploy.ps1` and
  `wsl-docker.ps1` and `move-data.ps1` must parse; `node --check` on server JavaScript.
- **Data move** (when `move-data.*` changed): `sudo bash Installer/test/move-data.test.sh` on a
  machine with Docker (in WSL on Windows). It runs a real round trip on throwaway `mdtest-*`
  containers and refuses to start if any exists, so a local install on the same engine is safe.
- **Secrets profiles** (when `apply_env_overrides` or `secrets-profile.ps1` changed): `bash Installer/test/secrets-profiles.test.sh`.
- **Espanso kit** (when `kits/espanso-kit/` changed): `npm ci && npm test` in it; after a rebuild,
  `VERSION` carries the new sha256 (its test checks it).
- **Record, LLM and AI kits:** `node --test kits/record-kits/tests`, `node --test kits/llm-kit/gateway/tests`,
  `node --test kits/llm-kit/client/tests`, `node --test kits/ai-kit/tests`, `node --test kits/billing-kit/tests`, `node --test kits/voice-kit/tests`, `node --test kits/sms-kit/tests`, `node --test kits/mail-kit/tests`, `node --test kits/phone-kit/tests`.
- **Phone app** (when `kits/phone-kit/android/` changed): `./gradlew :core:test` in it (JDK 17; with the
  Android SDK, `./gradlew test` and `./gradlew :app:assembleDebug`). Where no JDK 17 is available, say the
  app was not built.
- **Router WebSockets** (when a proxy snippet or the `app.` vhost changed): `bash router/test/websocket.test.sh`
  (static checks; with Docker, real handshakes through the image against a stand-in product on a throwaway
  `mdtest-ws-net` network, in both `PRODUCT_MODE`s).
- **Router TLS** (when `router/nginx/conf.d/nx-tls.conf`, a `:443` vhost, the base image or a placeholder
  certificate changed): `bash router/test/tls.test.sh` (static checks; with Docker it builds the image and
  handshakes against every vhost: TLS 1.3 only, post-quantum hybrid preferred, P-384 fallback, weak groups refused).
- **Apps downloads** (when the router's `apps.` host or `APPS_DOWNLOADS` changed): `bash router/test/apps-downloads.test.sh`
  (static checks; with Docker it builds the router image and runs `nginx -t` and real requests, on and off).
- **Converter** (when `kits/mcp-kit/converter/` changed): `node --test kits/mcp-kit/converter/tests`, then
  `sudo bash kits/mcp-kit/converter/tests/image.test.sh` (builds the image and runs it hardened, with no
  network, on generated PDFs, scans, DOCX and HTML).
- **Framework updates:** `node --test "Installer/test/*.test.mjs"` (the update engine on throwaway repos, and,
  in the framework, the drift check against `/use-framework`'s `rewrite.mjs`; the third-party notices generator).
- **Legal pages:** `node --test "router/legal-build/test/*.test.mjs"` (the renderer, `legal-links.js`, and a
  build of the shipped `router/legal/`), plus `node --test` in `router/mailer` (the landing page).
- **Third-party notices and SBOMs:** `node Installer/third-party-notices.mjs --check` must exit 0 (it
  covers `THIRD_PARTY_NOTICES.md`, every `sbom/*.cdx.json` and `PROVENANCE.md`, and fails on an
  empty owner or a vendored folder, image or font declared nowhere); read any new **Needs review** item.
- **Imaging** (when `imaging/` changed): `npm test` in it (the service, the client, service auth, the
  `nx-hmac.cjs` drift, the catch lint), then `npm run test:pg` (the Postgres parity suite on a throwaway
  `mdtest-imaging-pg` from the cached `postgres:16-alpine`; it refuses if that container exists).
- **Tests:** `npm test` in `Support`, `mail/nx` (serial) and `Cerberus` (needs a throwaway
  Postgres on 127.0.0.1:54329, user/password `cerb`/`pgpw`, database `cerberus`; one test is
  known to be flaky under Docker on Windows, so re-run it before investigating).
  The session lock (knowledge/session-lock.md) has a test in each:
  `Cerberus/test/session-lock.test.js`, `Support/test/sessionLock.db.test.js` (skips without a
  throwaway MariaDB, `SUPPORT_TEST_DB_*`) and `mail/nx/test/inboxSessionLock.test.mjs` (patch 0016).
  Each idle-lock change also wants a browser run with `SESSION_IDLE_MINUTES=1`.
- **Same sign-in and lock everywhere:** `node --test "knowledge/test/*.test.mjs"` reads every
  module that has a sign-in (the Cerberus console, the Support desk, the Inbox patches, the UI kit's
  bell) and fails when one drifts from sign-in or
  session-lock: a default, a lock-screen word, the background header,
  the window events. A change to the timeout is made to the rule and every module together.
- **Containers:** `docker compose config` on each compose file; build the router image
  and run `nginx -t` on the rendered template in both `PRODUCT_MODE`s (the image's `legal` stage
  renders `router/legal/` too, so a broken document fails the build). On Windows, run docker
  through `powershell -File Installer\wsl-docker.ps1 docker …`.
- **End to end:** §6.

## 6. Testing a change end to end

- **A throwaway copy**, either way:
  - `robocopy <root> D:\tmp\nxframework-test /E /XD node_modules .git /XF all-projects.code-workspace`, or
  - **through `clone.bat`, with no GitHub** (tests the recipient's path too): commit, then
    `git clone --bare <root> D:\tmp\nxframework-bare.git` and run
    `set CLONE_SOURCE=D:\tmp\nxframework-bare.git` + `set CLONE_COMMANDS_DIR=D:\tmp\clone-cmds`
    (so `~\.claude\commands` is not touched) + `clone.bat D:\tmp\nxframework-test`. Check: no
    `.git`, `workspace.json` has `clonedFrom` and no `masterPath`, `Installer\secrets.env`
    has the generated keys at their sizes (print lengths only, never values), the
    template's keys in order, LF; `*.bat` CRLF, `install.bat` / `*.sh` LF; `_handoffs/` holds
    only `README.md` and the empty `INDEX.md`. `CLONE_SECURITY_OFFICERS=a@x,b@y` answers the
    security officers question (check `SECURITY_OFFICER_EMAILS`). `clone.sh` takes the same
    switches as environment variables.
- **The image check, with no GHCR:** run a throwaway `registry:2` on a spare port (through
  `Installer\wsl-docker.ps1 docker …`), push `FROM scratch` images to it from a throwaway git
  workspace (one with `ENV NX_COMMIT=<sha>`, one tagged only `git-<sha>` + `:alpha`), and run
  `image-freshness.ps1 -Root <workspace>` with `IMAGE_FRESHNESS_REGISTRY=http://localhost:<port>`.
  Expect fresh, then STALE (exit 1) after a commit to one module, and unpublished for another
  tag. Remove the registry container and the images afterwards.
- **devsite.bat and fork.bat, with no GitHub and no GHCR.** After committing, make the
  bare repo as above, then work only under `D:\tmp\<test>`:
  - devsite switches: `DEVSITE_TEST_SOURCE=<bare repo>` (no gh, Docker or winget),
    `DEVSITE_TEST_BUNDLE=<folder>` (stands in for the GHCR bundle: `publish` writes it,
    `setup` / `sync` read it), `DEVSITE_TEST_CLAUDE=<bare repo>` (optional Claude config
    repo), `DEVSITE_CLAUDE_DIR=<folder>` (instead of `~\.claude`), `SC_DIR=<folder>`
    (shortcuts). Either test switch refuses to run without `DEVSITE_ROOT`.
  - fork switches: `FORK_TEST_SOURCE=<bare repo>` (its Claude config repo, if any, is the
    sibling `<CLAUDE_REPO>.git`), `FORK_TEST_DEST=<folder>` (NEWORG: bare repos made on
    demand), `FORK_TEST_GHCR=<folder>` (a package is a sub-folder), plus `FORK_CC`,
    `FORK_OUT`, `FORK_CLAUDE_DIR`.
  - Passwords and confirmations are read from stdin when input is redirected:
    `printf 'pw\npw\n' | cmd /c "call ...\devsite.bat seal-secrets"` (use `call` to get the
    exit code). `fork take` / `fork receive` also ask for the security officers: feed a line,
    an empty one (the default), or set `FORK_SECURITY_OFFICERS`.
  - The Linux twins (`devsite.sh`, `fork.sh`) take the same switches; run them on a Linux box
    or in WSL (`bash Installer/devsite.sh …`). Cross-check the formats: a `secrets.env.sealed`
    and a `handoff.sealed` made by one system must open on the other.
  - Owner: clone the bare repo to `<t>\ws`, add a test `Installer\secrets.env` and a
    memory folder for `<t>\ws` under `DEVSITE_CLAUDE_DIR`, run `devsite seal-secrets` and
    `devsite publish`; rename `ws` aside (the new site must use the same path). New site:
    copy only `devsite.bat` into an empty `<t>\lone` and run `devsite setup` with
    `DEVSITE_ROOT=<t>\ws`. Check `secrets.env` is byte-identical, the memory is restored
    with this drive's paths, and nothing changed in the real `~\.claude` or `%TEMP%`.
  - Fork: from the owner's workspace `fork stage`, `fork seal`, `fork publish-handoff`
    (`FORK_TEST_GHCR`); rename the root aside; copy only `fork.bat` into an empty folder and
    run `fork take NEWORG` with `FORK_CC` = the owner's old root path. Check every branch and
    tag plus `fork-base` in `<dest>\<repo>.git`, the rebrand forms (`"githubOrg"`,
    `set "ORG=`, `GHCR_NS`, `IMAGE_PREFIX`, `ghcrNamespace`, `imagePrefix`, fork.bat's
    `$DefaultSource` / `$DefaultImages`, devsite.sh's and fork.sh's `DEFAULT_SOURCE` /
    `DEFAULT_IMAGES`, clone.bat's `$Source`, an emptied `_handoffs/`), `fork verify NEWORG`, a re-run
    (nothing mirrored again) and a wrong password (refused). **Secrets:** the new
    `Installer\secrets.env` shares no generated value with the owner's (compare SHA-256, print
    names only), every third-party key is empty and listed in `fork-export\FORK_TODO.md`, every
    `NXS_*` pair is present and well-formed, an owner value pasted into the new file is refused,
    and a re-run leaves the file byte-identical.
<!-- SKELETON-ONLY:BEGIN — /use-framework deletes everything between these markers -->
  - **History papers** (framework only; they never go to a fork): build the test source with a
    commit that adds `_framework/history/x.md` (plus a branch and an annotated tag that change
    it), and run the whole fork. `fork stage` asks nothing. In `<dest>\<repo>.git`, the take workspace and `fork-export\mirrors`,
    `git log --all --full-history -- _framework` is empty and none of the owner's paper blob ids
    (`git ls-tree -r <commit> -- _framework` over those commits) is in
    `git cat-file --batch-check --batch-all-objects`; every branch and tag is still there; the
    owner's repo is unchanged. A `fork take` with no published hand-off strips it the same way;
    a re-run changes nothing.
- **A `/use-framework` dry run** on the copy, with a test identity (e.g. `Acme`, alpha =
  `local`, `acme.localhost`). Skip the `~/.claude` merge for a test. Then `grep -ri nxframework`
  in the copy must be empty and the deny-list must pass; `clone.bat` must name `<owner>/<repo>`,
  and `git -C <copy> log` shows one fresh commit.
<!-- SKELETON-ONLY:END -->
- **A local install of the copy:** `/install alpha --local-build` there. Check
  `https://<slug>.localhost`, `app.` (maintenance until a product exists), `support.`,
  `cerberus./console/`, `cerberus./health`, `s3.`, and that email reaches Mailpit at
  `http://localhost:8025`. Run it twice: it must be idempotent. One project runs at a time
  per engine (ports 80 and 443, fixed container names); each keeps its own data volumes
  (`<slug>-<name>`) and stack folders (`~/<slug>/`). A throwaway project with a new slug therefore
  replaces the running containers but never touches another project's data, and
  `/install` from that project's workspace brings it back. A copy with the SAME slug as a real
  project shares its volumes: install it only when that project's local data may change.
- **Fix what breaks in the source** (not in the copy), then repeat.
- **Remove what the test created:** compare `docker ps -a / volume ls / network ls / images`
  with the lists you took before, and remove only the new entries; remove the WSL staging
  folders (`/root/<slug>-installer`, `/root/<slug>/` with its stack folders, `/var/lib/<slug>`,
  `/var/backups/<slug>`) and its record `/var/lib/nx-platform/projects/<slug>`. `wipe.sh` from the copy
  does this for its own project only.

## 7. Where things are recorded

- **Each module's `_my_stuff/generated_docs/`**: how that module works, its business
  rules, operations, ADRs, and the questions its code does not answer.
- **`TO_DO.md`** at the root of a project: every step that needs a person, an account or a
  credential (written by `/use-framework`, extended by `/target`).
<!-- SKELETON-ONLY:BEGIN — /use-framework deletes everything between these markers -->
- **PLAYBOOK.md** (framework only): the plan, every decision (Q1–Q13), the progress log and
  the carry-forward table of open items.

## 8. Framework only: writing text that rewrites correctly

`/use-framework` rewrites every text file (not `.git`, `node_modules`, `mail/vendor`, binaries)
in this order, longest and most specific first:

| # | Form in the framework | Becomes |
|---|---|---|
| 0 | a drive-letter path to the master, in any case (`D:\NXFramework\…`, `d:/nxframework/…`) | `<root>\…` |
| 1 | `github.com/NXOrganization/nxframework`, `github.com:NXOrganization/nxframework`, `repos/NXOrganization/nxframework`, a bare `NXOrganization/nxframework` (never `…/nxframework_<image>`), the docs site host `nxorganization.github.io/nxframework`, `nxframework-claude-config`, `GITHUB_ORG=NXOrganization`, `GITHUB_REPO=nxframework`, `"githubOrg": "NXOrganization"`, `"repo": "nxframework"` | the project's `<owner>/<repo>` (repo defaults to the slug). Every owner form also accepts the framework's previous owner name, for older framework text |
| 2 | `ghcr.io/nxproject/nxframework_` | `ghcr.io/<namespace>/<prefix>` |
| 3 | devsite.bat's `set "ORG=…"`, `set "REPO=…"`, `set "GHCR_NS=…"`, `set "IMAGE_PREFIX=…"`, and the rows documenting them in `Documentation/reference/DEVSITE_REFERENCE.md` / `reference/FORK_PLAYBOOK.md` | the new identity |
| 3b | `com.nxframework.phone` (the phone app's Android package id, `kits/phone-kit/android/gradle.properties`) | `com.<slug with - as _>.phone` |
| 4 | `NXframework Entity` | the legal entity |
| 5 | `nxframework.com` | the root domain |
| 6 | `NXFRAMEWORK` | the slug as a constant (`CRB_NXFRAMEWORK_STRIPE_KEY` → `CRB_ACME_STRIPE_KEY`) |
| 7 | `NXframework` | the display name |
| 8 | `nxframework` | the slug (paths, volumes, the `nxframework-shared` network, `nxframework.localhost`) |

So, when you write:

- **Mean the repo?** Use one of the forms in row 1 (`github.com/NXOrganization/nxframework`,
  `NXOrganization/nxframework`), or `<owner>/<repo>` in prose. A bare `nxframework` is read as
  the slug. There are no per-module repos: a module is `<repo>/<Module>/`.
- **Mean an image?** Write `ghcr.io/nxproject/nxframework_<module>`. The image account and
  the repo's owner can be different names (row 2 and row 1). A bare account or owner name
  survives the rewrite unchanged, so avoid it: the residue step must then decide by hand
  which one it meant. Scripts derive both from rewritten forms (fork.bat:
  `$DefaultSource` and `$DefaultImages`; devsite.sh and fork.sh: `DEFAULT_SOURCE` and
  `DEFAULT_IMAGES`) instead of spelling them out.
- **Mean the company?** `NXframework Entity`.
- **Mean a path on this machine?** Write `<root>`. Row 0 catches a master path that slipped
  into a report, but a path to any other folder is not rewritten.
- **A shared command** (`claude_commands/`, `claude_skills/`) must not quote a placeholder
  value as a rule (e.g. "the prefix must be `nxframework_`"): the rewrite would turn it into
  the project's value in the project's copy. Say where the value comes from instead.
- **Third-party text** (vendored code, lockfiles) must not contain `nxframework` at all.
- **A reference to a framework-only file** (`PLAYBOOK.md`, `TBD.txt`, `_framework/`,
  `use-framework.md`) goes inside a `SKELETON-ONLY` block, in `CLAUDE.md` or a Markdown file
  under `Documentation/`, or not into a shipped file at all.
- Run a `/use-framework` dry run (§6) after adding a new form; then grep the copy for
  `nxframework`: it must be empty.
- **The rules live in two places:** `/use-framework`'s `rewrite.mjs` (§3.2, the first conversion)
  and `makeRules` in `Installer/framework-update.mjs` (every later update). Change both in the
  same commit, and add the new form to the drift test's corpus (`Installer/test/`). The test fails
  if the two give different output.
- A project's `workspace.json` keeps `framework.source` (`github.com/NXOrganization/nxframework`): the
  only place a project may name the framework, so that `/framework-update` knows where to fetch.

## 9. Framework only: publishing framework images

Only when explicitly asked, and only to `ghcr.io/nxproject/nxframework_<module>`. The same
holds for the repo: creating `NXOrganization/nxframework` (after checking the name is unused),
pushing `main`, inviting people (`devsite invite <user> [pull]`, `fork invite <admin>`, see
user guide chapter 1) and publishing the `nxframework_devsite-workspace` or
`nxframework_fork-handoff` packages happen only on the user's explicit OK.
`/make-it-so` and `/promote` refuse in the framework unless the request says so. Publishing an image is
not deploying it: nothing is installed anywhere.
<!-- SKELETON-ONLY:END -->
