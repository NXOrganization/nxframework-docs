# Where things live

For builders: every file and folder of a project, and what it is. `<root>` is the project's folder
(the workspace root). Paths outside `Documentation\` are named here as text only, because only
`Documentation\` is published.

| Path | What it is |
|---|---|
| `<root>\` | The project: one git repo, `github.com/NXOrganization/nxframework` |
| `<root>\workspace.json` | The project's identity (name, slug, domain, owner, repo, image prefix) and environment targets |
| `<root>\CLAUDE.md` | The project-wide rules for Claude |
| `<root>\TO_DO.md` | Every manual step still open (written by `/use-framework`) |
| `<root>\README.md` | The repo's front page: how to get in, and where to start |
| `<root>\setenv.bat` | Prepares a Windows machine: checks for and installs the tools (the user guide's [chapter 1](user-guide-1-set-up-your-computer.md)) |
| `<root>\clone.bat`, `clone.sh` | A fresh copy for a new project, Windows and Linux/macOS (the user guide's [chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md); [Getting a copy](builders/copies.md)) |
| `<root>\Documentation\USER_GUIDE.md` | [The user guide](USER_GUIDE.md) |
| `<root>\Documentation\builders\` | These pages: the technical side, for builders ([index](builders/README.md)) |
| `<root>\Documentation\index.html`, `.nojekyll` | A [docsify](https://docsify.js.org) viewer that serves the Documentation folder as a website (e.g. GitHub Pages), opening on the user guide |
| `<root>\.github\nxdocs-fix\` | **The framework's repository only**, like the workflow that runs it (`/use-framework` deletes it, `/framework-update` never brings it in). The documentation generator: before the site is published it removes `SKELETON-ONLY` and `PRIVATE` blocks, splits `USER_GUIDE.md` into one page per chapter, and stops the job when it finds a secret or text marked private. `publish-exclude.txt` lists files never copied |
| `<root>\.github\workflows\publish-docsify.yml` | **The framework's repository only.** A project made from the framework does not have it (`/use-framework` deletes it, `/framework-update` never brings it in) and never publishes or updates the framework's documentation; the job also skips itself in any other repository. GitHub Action: on every push to `main` that touches `Documentation/`, copies that folder (and nothing else) into the public Pages repo `NXOrganization/nxframework-docs` (site: `https://nxorganization.github.io/nxframework-docs/`), then fixes the copy's links for docsify: links that leave `Documentation/` or point into the private repo keep their words but lose the link, subfolder links and numbered-heading anchors are corrected, folders get an index page, and missing targets are reported as warnings. Needs the Actions secret `PAGES_DEPLOY_TOKEN` (a fine-grained PAT with Contents read/write on that repo only) |
| `<root>\Documentation\OVERVIEW.md` | [What the platform is](OVERVIEW.md) |
| `<root>\Documentation\modules\` | One user guide per module: [router](modules/router.md), [Product](modules/product.md), [Support](modules/support.md), [Cerberus](modules/cerberus.md), [mail](modules/mail.md), [Storage](modules/storage.md), [Installer](modules/installer.md): what it does for you, what you set, everyday jobs, checks and fixes |
| `<root>\Documentation\MAINTAINERS_GUIDE.md` | [Changing the platform code itself](MAINTAINERS_GUIDE.md): where each kind of change goes, the verification gate, the end-to-end test |
| `<root>\Documentation\examples\` | Worked examples: [stores/](examples/stores/BUILD_PLAN.md), a whole first project from spec to build plan (the user guide's [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)) |
| `<root>\Documentation\reference\` | Deep dives: [devsite commands](reference/DEVSITE_REFERENCE.md), [the fork playbook](reference/FORK_PLAYBOOK.md), [upgrade notes](reference/UPGRADE_NOTES.md) (framework changes your own code may have to follow; `/framework-update` shows them), [the Cloudflare checklist](reference/CLOUDFLARE_SETUP.md), [sharing a local install through a Cloudflare tunnel](reference/SHARE_TUNNEL.md), [the incident runbook](reference/INCIDENT_RESPONSE.md), [patching and vulnerability reports](reference/PATCHING.md), [the controls map for SOC 2 and ISO 27001](reference/CONTROLS_MAP.md) |
| `<root>\Documentation\kits\` | [The kits](kits/README.md), for people building and running products: what each gives, how to turn it on, its settings and how to check it (the user guide's [chapter 6](user-guide-6-add-a-ready-made-feature.md)) |
| `<root>\_handoffs\` | The cross-module mailbox (`INDEX.md`, `README.md`); empty in a new clone or fork |
| `<root>\knowledge\` | The knowledge base: the rules every module follows, one file each (listed in `knowledge/INDEX.md`) |
| `<root>\kits\` | The kits modules copy, each module only the parts it uses (listed in `kits/README.md`) |
| `<root>\kits\ui_default\` | The default UI kit every full app copies (the user guide's [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md); [the UI kit](kits/ui-default.md)) |
| `<root>\kits\doc-kit\` | The document tools (PDF, Word, video) an app copies when it declares `documents` (the user guide's [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)) |
| `<root>\kits\mcp-kit\` | The Markdown text of every record document and the MCP server AI agents read it through, copied when an app declares `mcp` (the user guide's [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)) |
| `<root>\kits\docboard-kit\` | The documents of every record on one page and on the dashboard (labels, saved views, bulk edit), copied when an app declares `docboard` (the user guide's [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)) |
| `<root>\kits\service-kit\` | The signer and verifier every module copies for its calls to other modules (the user guide's [chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)) |
| `<root>\claude_commands\`, `claude_skills\` | The project's commands and skills (installed into `%USERPROFILE%\.claude\`) |
| `<root>\Installer\` | `install.bat`, `deploy.ps1`, `wsl-docker.ps1` (Docker in WSL for every Windows tool), `appenv.lib.sh`, `reconfig.sh`, `install-watchers.sh`, `platform-modules.mjs` (compiles the modules' `platform.json` at deploy), `import-module.mjs` (the engine of `/import-module`), `secrets.env` (never committed), `secrets.env.template`, `local-ca.pem` (after a local install), `.ssh\` (the deploy key), `devsite.bat`, `fork.bat` (and their Linux twins `devsite.sh`, `fork.sh`), `framework-update.mjs` (the engine of `/framework-update`), `image-freshness.ps1` (the image check before an install); its own `README.md` |
| `<root>\Product\` | Your product: `functionality.txt`, then the module `/new-module` builds |
| `<root>\router\legal\` | Your legal documents (`legal.json` + one Markdown file each), served at `/legal/` on every site and linked from every login (the user guide's [chapter 4](user-guide-4-connect-outside-services.md)) |
| `<root>\PROVENANCE.md` | Who owns what: the framework's owner and the project's, and everything that is someone else's (generated from `provenance.json` and `provenance.project.json`) |
| `<root>\THIRD_PARTY_NOTICES.md` | Every third-party package, library, base image and font each image ships, with its licence; regenerate with `node Installer/third-party-notices.mjs` |
| `<root>\sbom\` | One SBOM per image (`<image>.cdx.json`, CycloneDX 1.5), written by the same command |
| `<root>\<Module>\CLAUDE.md` | That module's rules for Claude |
| `<root>\<Module>\_my_stuff\` | Notes, playbooks, audits and generated docs. Never shipped in an image |
| `<root>\<Module>\_my_stuff\generated_docs\` | That module's maintainer documentation |
| `%USERPROFILE%\.claude\CLAUDE.md` | Your global rules |
| `%USERPROFILE%\.claude\commands\`, `skills\` | The installed commands and skills |
| `%USERPROFILE%\.claude\projects\<project>\memory\` | Claude's persistent memory for the project |
| `/var/backups/nxframework/` (server) | Database captures ([the capture tool](builders/operations.md#the-database-capture-tool)) |
