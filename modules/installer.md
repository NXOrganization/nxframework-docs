# Installer

The Installer puts the platform on a machine. It reads one file, `Installer/secrets.env`, writes
every stack's compose and environment file from it, and starts the stacks on the target of the
environment you name. It is a folder of scripts, not a running service.

| | |
|---|---|
| Where it runs from | `Installer\` in your workspace: `deploy.ps1` on your workstation; `install.bat` (a bash script, despite the name) runs as root on the target |
| Where it installs | each environment's target: `local` (this machine: Docker Engine, inside WSL 2 on Windows), `digitalocean`, `aws`, `azure`, `gcp` or `linux` (your own box) |
| Environments | alpha, beta, production; they run the images tagged `:alpha`, `:beta`, `:prod` |
| What it writes | each stack's compose file and environment file (`app.env`), the Docker volumes, certificates, and on servers the Watchtower auto-updater, firewall and host services |
| Where its settings live | `Installer\secrets.env` (never committed; `secrets.env.template` lists the key names) and the project identity in `workspace.json` |
| Claude commands | `/install`, `/target`, `/use-secrets`, `/share`, `/promote`, `/review-install` |

**The rule.** Every secret that survives an install lives in `Installer/secrets.env`, and
`install.bat` is the only thing that turns it into each stack's `app.env` (`reconfig.sh` reuses
the same generators for one stack). Never make a second secrets file, commit one, or paste a value
into a chat or a handoff.

## What it does for you

- **One command per install.** `/install <env>` runs `deploy.ps1 install`. On `local` it stages
  the scripts inside WSL 2 and runs `install.bat` there; on any other target it copies them to the
  host over SSH and runs `install.bat` with `sudo`. A copy of `secrets.env` travels with
  `DEPLOY_ENV` set to the environment you chose, so you never edit the file to switch.
- **Everything on the box.** `install.bat` installs Docker if it is missing, creates the volumes,
  writes every stack's files, starts the router, Support, Cerberus, mail and the product, and on
  servers gets Let's Encrypt certificates, the firewall and Watchtower. On `local` it uses a local
  certificate authority and catches every email in Mailpit at `http://localhost:8025`.
- **Safe to re-run.** An install is idempotent and keeps data volumes. Re-running it is the
  recovery procedure.
- **Generated secrets.** A blank database password or service key is generated on the host,
  stored there, and reused on every later run. The install warns you to pin it in `secrets.env`
  and never prints it.
- **Honest result.** If a stack does not come up, the install still finishes the other stacks,
  then lists the problem as a blocker and exits non-zero, so a broken stack never reports green.
- **Image check.** Before it pulls, it tells you whether each published image holds your module
  folder's last commit ([user guide, chapter 11](user-guide-11-put-it-on-a-server.md#install-again-or-change-settings)).

An install never puts new module code on a server. Servers run the published images; new code
reaches them through `/make-it-so` (and `/promote` for beta and production), then Watchtower
pulls it ([user guide, chapter 10](user-guide-10-publish-an-update.md#how-servers-pick-up-a-new-version)).

## What you set

### `Installer/secrets.env`

`/use-framework` creates it from the template, fills your identity and generates fresh secrets.
The rest you fill as your `TO_DO.md` asks. The groups, in the template's order (key names only):

| Group | Keys (examples) |
|---|---|
| Environment and targets | `DEPLOY_ENV`, `ALPHA_TARGET` / `BETA_TARGET` / `PROD_TARGET`, `ALPHA_DOMAIN` / `BETA_DOMAIN` / `PROD_DOMAIN`, `LOCAL_ENGINE`, `ROTATE_SECRETS` |
| Remote hosts | `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_PASSWORD` |
| Identity and registry | `GHCR_NAMESPACE`, `IMAGE_PREFIX`, `GITHUB_ORG`, `GITHUB_REPO`, `GHCR_USER`, `GHCR_TOKEN` |
| Administrator and contacts | `ADMIN_USER`, `ADMIN_FIRST`, `ADMIN_LAST`, `ADMIN_OWNERS`, `SECURITY_OFFICER_EMAILS`, `LE_EMAIL` |
| Product | `PRODUCT_MODE`, `PRODUCT_SUBDOMAIN`, `PRODUCT_ALIASES`, `PRODUCT_DB_PASSWORD`, `PRODUCT_DB_APP_PASSWORD`, `PRODUCT_CONVERTER`, `PRODUCT_LLM`, `PRODUCT_LLM_GPU` |
| Object storage | `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET`, `STORAGE_BUCKETS` |
| Email and mail | `EMAIL_HOST`, `EMAIL_USER`, `EMAIL_PASS`, `MAIL_CF_ACCOUNT_ID`, `MAIL_CF_SEND_TOKEN`, `MAIL_INBOX_ADMINS` |
| Router | `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`, `ROUTER_CONTACT_TO`, `BLOCK_COUNTRIES` (optional country block), `APPS_DOWNLOADS` (optional `apps.` downloads host) |
| imaging (optional) | `IMAGING` (on = the DICOMweb service imaging-app + imaging-db; empty = off), `IMAGING_BUCKET`, `IMAGING_S3_ACCESS_KEY` / `IMAGING_S3_SECRET`, `IMAGING_POSTGRES_PASSWORD`, `IMAGING_S3_SSE` / `IMAGING_S3_SSE_KMS_KEY_ID` / `IMAGING_ALLOW_UNENCRYPTED` (encryption at rest: an external store needs one of them) |
| Service auth | `NXS_<CALLER>__<CALLEE>_KEY_ID` / `_SECRET` pairs (with `IMAGING=on` also `PRODUCT__IMAGING` and `IMAGING__SUPPORT`), `NXS_REQUIRE_SIGNED` |
| Support and Cerberus | `SUPPORT_PROVISIONING_KEY`, `SUPPORT_PII_KEY`, `CERBERUS_DATA_KEY`, `CERBERUS_ADMIN_SECRET`, `CRB_NXFRAMEWORK_STRIPE_KEY` |
| Operations | `UPDATE_INTERVAL`, `WATCHTOWER_ENABLE`, `HEALTH_MONITOR_ENABLE`, `AUTOFIX_ENABLE` |
| Profiles | `ACTIVE_PROFILE`, and `PROFILE_<NAME>__<KEY>` lines |
| Data move | `MOVEFROM_<ENV>__*` (written by `/target`; never fill these by hand) |

The full list, with defaults and which keys are required:
configuration reference (`Installer/_my_stuff/generated_docs/operations.md`).

Three ways to vary a value:

- **Per environment by name:** `<ENV>_TARGET` and `<ENV>_DOMAIN` (`ENV` = `ALPHA`, `BETA` or `PROD`).
- **Per environment override:** any other key as `<ENV>__<KEY>` (double underscore), for example
  `PROD__DEPLOY_HOST` or `PROD__S3_ENDPOINT`.
- **Profiles:** whole alternative sets in the same file (`/use-secrets`). The order, highest first:
  `PROFILE_<P>__<ENV>__<KEY>`, `PROFILE_<P>__<KEY>`, `<ENV>__<KEY>`, `<KEY>`.

Format: one `KEY=value` per line, LF line endings. A certificate or key block goes on one line as
base64. **Pin the generated values** (copy them from `/var/lib/nxframework/secrets/` on the host
into `secrets.env`) and back up `secrets.env` yourself: a lost `CERBERUS_DATA_KEY` cannot be
recovered.

### `workspace.json`

You rarely edit it. The Installer and its commands read `skeleton` (an install refuses while it is
`true`), `slug`, `domain`, `githubOrg`, `repo`, `ghcrNamespace`, `imagePrefix`, `product.folder`
and `modules`. `/target` keeps `targets` in step with `secrets.env`; the install itself reads the
target from `secrets.env`.

## Everyday jobs

Run the commands in a Claude session in your project, or the `deploy.ps1` lines from `Installer\`
in PowerShell. `-Env` defaults to `DEPLOY_ENV`.

**Install or re-install an environment.**
1. On this machine, the first time: `/install alpha --local-build`
   (`.\deploy.ps1 install -Env alpha -LocalBuild`), which builds the images from your folders.
   Then follow [user guide, chapter 3](user-guide-3-start-a-project.md#run-it-on-this-computer) to trust the
   certificate and sign in.
2. On a server: publish and promote the images first
   ([user guide, chapter 11](user-guide-11-put-it-on-a-server.md#the-first-install-on-a-server)), then
   `/install <env>`. If a module shows **STALE**, `/install` asks whether to publish first.
3. To apply a changed setting to every stack, run the same command again.

**Change one stack's settings.** Edit `secrets.env`, then `/install reconfig <stack> [env]`
(`.\deploy.ps1 reconfig <stack> -Env <env>`). It works for `support`, `cerberus` and `product`;
any other change needs a full install.

**Set or change a target.**
1. `/target <env> <target>`, for example `/target production aws`. It asks for what is missing
   (domain, host, login, storage, GPU tier) and writes `secrets.env`, `workspace.json` and
   `TO_DO.md`. It never installs and never asks for a password in chat.
2. Do the provider steps it added to `TO_DO.md` ([user guide, chapter 11](user-guide-11-put-it-on-a-server.md#choose-a-server-for-a-stage),
   [chapter 11](user-guide-11-put-it-on-a-server.md#where-a-stage-can-run)).
3. Once per new host: `.\deploy.ps1 setup-key -Env <env>` (it asks for the host password once).
   Google Cloud has no password login; add the key to the VM instead
   ([Builders: Google Cloud](builders/servers.md#google-cloud)).
4. `/install <env>`. `/target <env> none` stops using an environment; it deletes no data.

**Move data to a new server.** When `/target` moves an environment from one server to another, it
offers to record the old one. After `/install <env>` on the new server:
1. `.\deploy.ps1 move-data plan -Env <env>`: a dry run with sizes. If it warns that
   `CERBERUS_DATA_KEY` or `SUPPORT_PII_KEY` is not pinned, copy both from the old server into
   `secrets.env`, run `/install <env>` again, then go on.
2. In a downtime window: `.\deploy.ps1 move-data -Env <env> -Yes`.
3. Point DNS at the new server. `.\deploy.ps1 move-data thaw-old -Env <env>` brings the old one
   back if you need to roll back; `/target <env> forget-old` when you are done.

Nothing moves to or from a local install. Full steps:
[user guide, chapter 11](user-guide-11-put-it-on-a-server.md#move-a-stage-to-another-server).

**Share a local install.** `/share` gives a `https://….trycloudflare.com` link and a 6-digit
sign-in code for the product (`/share support`, `/share cerberus` for the others). Give them only to
the people the share is for. `/share status` lists shares; `/share stop` ends one, `/share stop all`
ends every one. Local target only, test data only
([user guide, Show it to someone](user-guide-12-show-it-to-someone.md),
[SHARE_TUNNEL.md](reference/SHARE_TUNNEL.md)).

**Switch settings profiles.** `/use-secrets` lists the profiles; `/use-secrets new demo from base`
makes one; `/use-secrets demo` makes it active, after showing what changes; `/use-secrets base`
goes back. Nothing changes on a target until that environment's next `/install`, which names the
profile it deploys ([user guide, chapter 10](user-guide-10-publish-an-update.md)).

**Promote an image.** `/make-it-so` in a module publishes `:alpha`. `/promote <module|all> beta`
points `:beta` at that exact image; `/promote all prod` (from beta, or `--from alpha` when there is
no beta) does the same for production. `/promote <module> prod --from git-<sha>` rolls back.
Nothing is rebuilt. A running server picks up the new tag through Watchtower; a first install uses
`/install <env>`.

**Rotate a generated secret.** `.\deploy.ps1 install -Env <env> -Rotate <KEY>[,<KEY>]` (or
`-Rotate all-generated`). What it refuses and what to do afterwards:
Installer README (`Installer/README.md`).

**After adding a module or a configuration key.** Put the key name in `secrets.env.template`, then
run `/review-install`. It compares what every module needs with what `install.bat` provides and
updates the installer and the template. Then `/install`.

## Checking it works

- **The verdict.** `/install` leads with "installed" or "failed", and checks the containers
  itself. `install.bat complete` alone only means the script reached its end; blockers are listed
  at the end of the output and make the run fail.
- **The profile.** `deploy.ps1` prints `Environment`, `Target` and, when one is active, `Profile`.
- **Containers, on this machine:**
  `powershell -NoProfile -ExecutionPolicy Bypass -File Installer\wsl-docker.ps1 docker ps`.
  After a minute or two every container should be `Up`, and those with a health check `healthy`.
  On a server, run `docker ps` there with `sudo`.
- **The sites, locally:** `https://<slug>.localhost`, `https://app.<slug>.localhost`,
  `https://support.<slug>.localhost`, `https://cerberus.<slug>.localhost/console/`, and Mailpit
  at `http://localhost:8025`. Sign in with `999999`.
- **The sites, on a server:** `https://<domain>`, `https://app.<domain>/health`,
  `https://support.<domain>/health` and `https://cerberus.<domain>/health`. After a promote, each
  `/health` shows the promoted build.
- **Images:** `.\deploy.ps1 check-images -Env <env>` reports each module's image as fresh,
  STALE, unpublished or unknown, without changing anything.

## When something goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| "This is the framework skeleton ... never deployed" | You are in the framework template, not a project | Make a project with `/use-framework` and install that |
| SSH permission denied on the first install | The deploy key is not on the host yet | `.\deploy.ps1 setup-key -Env <env>`, then `/install <env>` again (Google Cloud: add the key to the VM) |
| The install stops: host, login or password is empty | `<ENV>__DEPLOY_HOST`, `__DEPLOY_USER` or `__DEPLOY_PASSWORD` is missing | `/target <env>` for host and login; add the password to `secrets.env` yourself |
| "no Docker engine in WSL" or "Docker Desktop is not answering" | WSL 2 or Docker Engine is missing, or Docker Desktop's WSL integration is on while Desktop is stopped | Let the install set up WSL and Docker Engine (reboot if asked); or start Desktop, or turn its integration off for the distro |
| "you must have a tty" | The host has `Defaults requiretty` in sudoers | Remove it for the deploy user |
| A module is STALE | Its folder changed after the image was built | `/make-it-so` in that module, `/promote` for beta or production, then install |
| "Support image ... is not available" (or another stack not started) | No image under this environment's tag | Publish and promote it; locally, use `--local-build` |
| "Let's Encrypt dry-run failed" | A name has no DNS record, or port 80 is closed | Add the records ([Cloudflare checklist](reference/CLOUDFLARE_SETUP.md)), open port 80, install again |
| Browser warns on `https://<slug>.localhost` | The local certificate authority is not trusted | Install again, or import `Installer\local-ca.pem` ([user guide, chapter 3](user-guide-3-start-a-project.md#run-it-on-this-computer)) |
| "GHCR_TOKEN not set in secrets.env", then image pulls fail | No registry login | Set `GHCR_USER` and `GHCR_TOKEN` ([user guide, chapter 4](user-guide-4-connect-outside-services.md#the-access-token)) |
| "S3_ENDPOINT is set" on alpha, or "no S3_ENDPOINT" on beta or production | Alpha uses the local store; beta and production need an external one | Empty `S3_ENDPOINT` for alpha; set `<ENV>__S3_ENDPOINT` for the others |
| "secrets.env has CRLF line endings" | The file was saved with Windows line endings | Save it with LF |
| A server never picks up a new image | Its container is not watched, or Watchtower is off | `/install watchers <env>` |
| `/use-secrets` refuses a switch | It would change a database password or encryption key on a host that holds data | Keep those values the same in the profile, or move or reset that data first |
| A database rejects its password (a "DOWN" blocker) | The volume keeps the password it was created with | Follow the blocker text (runbook (`Installer/_my_stuff/generated_docs/operations.md`)); re-running does not fix it |

## More detail

- [User guide, chapter 11](user-guide-11-put-it-on-a-server.md): targets and providers,
  installing and reconfiguring, Watchtower, backups.
- [User guide, chapter 10](user-guide-10-publish-an-update.md).
- Installer README (`Installer/README.md`): every file in the folder, the deploy verbs,
  generated secrets and rotation.
- Maintainer docs: overview (`Installer/_my_stuff/generated_docs/README.md`),
  architecture (`Installer/_my_stuff/generated_docs/architecture.md`),
  deploy rules (`Installer/_my_stuff/generated_docs/business-rules.md`),
  what an install leaves on a box (`Installer/_my_stuff/generated_docs/data-model.md`),
  operations and runbook (`Installer/_my_stuff/generated_docs/operations.md`),
  deploy.ps1,
  move-data (`Installer/_my_stuff/generated_docs/modules/move-data.md`),
  share (`Installer/_my_stuff/generated_docs/modules/share.md`).
- The sharing rule: knowledge/remote-share.md.
- Second development site and hand-off to another organization (also Installer tools):
  [user guide, chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#working-from-a-second-computer-or-place-devsite) and
  [chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md#handing-the-project-to-another-organization-fork).
