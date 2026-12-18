# Releases — the technical details

For builders. The user guide's [chapter 10](user-guide-10-publish-an-update.md) says how to
publish and promote, and [chapter 13](user-guide-13-take-in-framework-updates.md) how to take
in framework updates; this page says what happens underneath. The commands below are what Claude
runs when you ask it; you don't need to type them.

## Images, names and tags

- **Each module builds and publishes its own image from its own folder:**
  `ghcr.io/nxproject/nxframework_<image>`. The name is built from `workspace.json`:
  `ghcr.io/<ghcrNamespace>/<imagePrefix><image>`.
- **The tags:**

  | Tier | Typical target | Image tag | Data |
  |---|---|---|---|
  | Build | your workstation | `git-<sha>` (immutable; the rollback target) | the build machine is not an environment |
  | alpha | `local`: this machine, at `nxframework.localhost` | `:alpha` | synthetic only |
  | beta | a Linux host (DigitalOcean, AWS, Azure, Google Cloud or your own box) | `:beta` | synthetic only; the gate before production |
  | production | a Linux host on AWS, Azure or Google Cloud (with a signed BAA if you hold PHI) | `:prod` | real data |

- **`/make-it-so`** builds one module, injects the build identity (`NX_COMMIT`, `NX_BUILT_AT`,
  served by the module's health route as `build.commit` / `build.built`) and pushes `git-<sha>`,
  then `:alpha` on the same digest. Its step 0 refuses to build when `HEAD` lacks commits already
  on `main` that touch this module (`git rev-list HEAD..origin/main -- .`), because `:alpha` is
  last-push-wins: building from an old branch would silently roll alpha back.
- **`/promote <module|all> beta|prod [--from alpha|beta|git-<sha>]`** moves `:beta` or `:prod`
  without rebuilding: `docker buildx imagetools create --prefer-index=false --tag <base>:<to>
  <base>@<source digest>`, then reads the tag back and checks the digest. `--from` defaults to
  `alpha` for beta and `beta` for prod; `--from git-<sha>` is a rollback.
- **`:latest` is retired.** Nothing creates or pushes it.
- **Don't build with `--no-cache` by habit.** It changes the digest of an unchanged dependency
  layer and forces every server into a full re-pull.

**Image tags in the stacks, never `:latest`.** Every stack's compose pins `:$APP_IMAGE_TAG`,
resolved by `install.bat` from `DEPLOY_ENV` in `secrets.env`, which is required and has no
default: `alpha` → `:alpha`, `beta` → `:beta`, `production` → `:prod`. `install.bat` writes each
compose with a non-pullable `:PENDING_ENV_TAG` placeholder and rewrites it on disk
(`retag_compose`), dying if any placeholder is left, so a compose can never ship a floating tag.
Watchtower takes no tag argument: it follows whatever tag each watched container was started
with. **Do not "fix" anything back to `:latest`**: a shared mutable tag would make alpha, beta and
production pull the same image.

## Installs and the stacks

- **`install.bat`** generates every stack's compose file and environment file, creates every
  volume and registers every app container with the one shared Watchtower (below). Rerunning it is
  the recovery procedure: it is idempotent and keeps data.
- `/make-it-so` can't deploy Installer changes; those go through `/install`. The reverse holds too:
  `/install` never puts new module code on a server. It runs the published images, and checks
  first that they hold your folders' last commits (the image check, described in the user guide's
  [chapter 11](user-guide-11-put-it-on-a-server.md)).
- More on the Installer: the [Installer module page](modules/installer.md).

## secrets.env, underneath

- **`Installer\secrets.env` is the single source of configuration and secrets.** It is never
  committed; `secrets.env.template` lists every key, names and comments only.
- **One file serves all environments.** `ALPHA_…`, `BETA_…` and `PROD_…` keys exist where values
  differ by name (such as `PROD_TARGET`, `PROD_DOMAIN`), and any other key can be overridden for
  one environment as `<ENV>__<KEY>` (double underscore), for example `PROD__S3_ENDPOINT` or
  `ALPHA__CRB_NXFRAMEWORK_STRIPE_KEY`.
- **`install.bat` is the only thing that turns it into each stack's environment file**: `app.env`;
  on the host it is `~/<stack>/.env`, plus `mail.env` for the router's mailer and `smtp.env` for
  `mail-smtp`.
- **Profiles.** `PROFILE_<NAME>__<KEY>` lines, or `PROFILE_<NAME>__<ENV>__<KEY>` for one
  environment. `ACTIVE_PROFILE` picks the one the next install uses. A profile's lines win over
  everything else, and a key it leaves out comes from the base. `/use-secrets` manages them
  (list, `new demo from base`, show, change non-secret values, make one active); only the active
  profile's lines travel to the host.
- **Never** create a second secrets file, commit one, or paste a secret value into a chat or a
  handoff. A new key goes into `Installer\secrets.env.template` (name and comment only), then
  `/review-install`. To share secrets with a second site, seal and publish them
  ([Builders: getting a copy](builders/copies.md#devsite-what-moves-and-how)).

## Country block, underneath

- `BLOCK_COUNTRIES` in `secrets.env` takes ISO two-letter codes (for example
  `BLOCK_COUNTRIES=AA,BB`; `<ENV>__BLOCK_COUNTRIES` for one environment), then `/install <env>`.
  The router answers a listed country with **451 Unavailable For Legal Reasons** on every site,
  while `/legal/` and `/.well-known/` stay readable by everyone. Empty (the default) blocks nobody.
- The country comes from Cloudflare's `CF-IPCountry` header, so it works only for traffic through
  Cloudflare (every server site; a local install has no country and is never blocked). For a block
  nobody can step around, also add a Cloudflare WAF rule (**Security → WAF → Custom rules**:
  *Country is in* your list → **Block**).
- Never list a country your own servers, Stripe or another service calls you from: Stripe's
  webhooks and a product's error reports would get 451 too.
- A typo (anything but two letters or a letter and a digit) stops `/install` before it changes
  anything. Check on the server:
  `curl -sk -o /dev/null -w '%{http_code}' -H 'CF-IPCountry: AA' --resolve <domain>:443:127.0.0.1 https://<domain>/`
  answers `451` for a listed code.

## App downloads, underneath

`APPS_DOWNLOADS=on` in `secrets.env` (`<ENV>__APPS_DOWNLOADS` for one environment), then
`/install <env>`, opens `https://apps.<domain>/<name>`: the router serves `<name>.apk` from the
`apps-downloads` volume as an Android app download (the phone app: [phone kit](kits/phone-kit.md)).
The certificate then covers `apps.<domain>` too, so its DNS must point at the server first (the
wildcard record does). Empty or `off` (the default) means no such site; anything else stops
`/install`. The router reads the volume read-only; you put files in with a throwaway container
(the phone kit's Android README shows how).

## Watchtower: image auto-updates

Every deployable app container on a server auto-updates through **one shared
[Watchtower](https://containrrr.dev/watchtower/) container**. Watchtower only **pulls**: a source
change reaches a server only after that module's image is pushed with `/make-it-so`. Local
installs have no Watchtower.

### Coverage is a name list, not labels

`install.bat` and `install-watchers.sh` start Watchtower with an explicit list of app container
names (for example `router-app router-mail support-app cerberus-app mail-smtp`), built from those
actually present on the host. It updates exactly those and ignores everything else. That list is
`APP_CONTAINERS` in `Installer/appenv.lib.sh`, the one place both scripts read, for the
registration and for the coverage report.

The list holds the short names. On the host every container's name starts with the project's
slug (`nx_cn support-app` → `<slug>-support-app`, for example `nxframework-support-app`), and the
scripts pass those full names to Watchtower. The short name stays each container's hostname
between containers.

**Why a name list.** The older opt-in label (`com.centurylinklabs.watchtower.enable: "true"`) had
to be on the *deployed* compose file on the server, which is a separate file from the repo's
compose and drifted without the label, so a stack silently never updated. A name list cannot
drift: if the container exists, it is watched. App composes may still carry the label; it is
harmless and unused. The list itself was once spelled out in both scripts and drifted too, which
is why there is now one copy. Watchtower also replaced per-stack systemd timers, whose start
timeout could kill a slow image pull mid-download; a long-running container has no such timeout,
and a slow pull simply lands on a later poll.

**Adding a stack:** add its `<name>-app` container to `APP_CONTAINERS`, then re-run the
installer. No compose label is needed. The product's container, `product-app`, is already in the
list; `/new-module` adds any further module (a registered module's containers join the list from
its `platform.json`: [Builders: modules](builders/modules.md#the-registration-file-platformjson)).

### Rules

1. **Only app containers go in the list.** Databases (MariaDB, Postgres, Mongo, Redis), the
   object store `storage-s3`, nginx and certbot are deliberately left out: only an app image is
   safe to hot-swap. `appenv.lib.sh` asserts it, and adding a stateful container aborts the run
   rather than let Watchtower restart a database.
2. **Never let the list be empty.** An empty list makes Watchtower watch EVERY container; the
   scripts floor it to one app container that always exists after an install.
3. **The image must be pullable** from a registry Watchtower can reach and sign in to (GHCR
   through the host's mounted `docker login` config, or Docker Hub). A container running a
   locally-built-only image has no registry digest to compare, so Watchtower cannot update it.

### Running and checking it

- Full install, `/install <env>` (`sudo bash install.bat` on the host), also recreates the stacks.
  **Re-running it re-points Watchtower at every app container on the host**: the one-command fix
  when a stack isn't updating.
- Watcher only, fast: `/install watchers <env>` (`deploy.ps1 watchers`, or
  `sudo bash install-watchers.sh` as root from a folder with `secrets.env`). It tears down any old
  timers, (re)starts Watchtower with the name list and prints what is watched, without recreating
  stacks.
- Poll interval: `UPDATE_INTERVAL` in `secrets.env` (default `5min`).
- Registry sign-in: Watchtower mounts the host's `docker login` config read-only; without one,
  `install.bat` writes `/etc/watchtower/config.json` (mode 0600) from `GHCR_USER` / `GHCR_TOKEN`
  and mounts that instead. The token never goes on a command line or into the container's
  environment.
- Image: `nickfedor/watchtower:1.20.2` by default (the maintained fork; upstream
  `containrrr/watchtower` stopped at 1.7.1); override with `WATCHTOWER_IMAGE`.
- Tail it with `docker logs -f nxframework-watchtower`. A healthy session line reads
  `Scanned=N Updated=M`, where N is the number of watched app containers (not 1).
- Verify coverage any time (it reads the same single list, so it cannot disagree):

  ```bash
  . ./appenv.lib.sh
  NX_PROJECT=nxframework   # the project's slug: container names start with it
  for c in $APP_CONTAINERS; do
    docker inspect "$(nx_cn "$c")" >/dev/null 2>&1 && echo "present: $(nx_cn "$c")"
  done
  docker logs --tail 3 nxframework-watchtower   # Scanned=N should equal the count above
  ```

### The watched containers

| Stack | Watched container | Image |
|---|---|---|
| router | `router-app` | `ghcr.io/nxproject/nxframework_router:$APP_IMAGE_TAG` |
| router | `router-mail` | `ghcr.io/nxproject/nxframework_router:$APP_IMAGE_TAG` (the router's mailer, same image) |
| Support | `support-app` | `ghcr.io/nxproject/nxframework_support:$APP_IMAGE_TAG` |
| Cerberus | `cerberus-app` | `ghcr.io/nxproject/nxframework_cerberus:$APP_IMAGE_TAG` |
| mail | `mail-smtp` | `ghcr.io/nxproject/nxframework_mail:$APP_IMAGE_TAG` |
| Product | `product-app` | `ghcr.io/nxproject/nxframework_product:$APP_IMAGE_TAG` (once the image exists) |
| Product | `product-converter` | `ghcr.io/nxproject/nxframework_product-converter:$APP_IMAGE_TAG` (only with `PRODUCT_CONVERTER=on`: the document converter) |
| Product | `product-llm` | `ghcr.io/nxproject/nxframework_product-llm:$APP_IMAGE_TAG` (only with `PRODUCT_LLM=on`: the self-hosted model's gateway) |
| Product | `product-db` | `mongo:7.0` (third-party, so never watched; it starts with `product-app`) |
| imaging (optional) | `imaging-app` | added by the install when `IMAGING=on` |
| Every other product or module | the containers its `platform.json` lists for watching | added by the install from the module's `platform.json`, for each module active in that environment (never its database or cache) |

The list is only complete at install time. The fixed part is the `APP_CONTAINERS` line in
`appenv.lib.sh`; each install adds imaging and every registered product or module to it, so a
product added later is watched from its first install, with no change to any script. The install
prints the full list, and the coverage check above reads the same one. The container names above
are the short names; on the host each starts with the project's slug.

## Framework updates, underneath

- **Where it starts.** `workspace.json` `framework` records the framework repository (`source`)
  and the framework commit the project matches (`base`). `clone.bat` / `clone.sh` note the commit
  they copied that day (`clonedCommit`), and `/use-framework` keeps it there; devsite and fork copy
  the project's `workspace.json`, so a second site or a fork keeps the same `base`. A project made
  before this existed has no `base`: `detect-base` compares the project's first commit (made by
  `/use-framework`) with up to 40 framework commits before it (`--max`; each rewritten with the
  project's identity), shows the closest, and `record` stores
  it once you agree; only `workspace.json` is committed.
- **The engine** is `Installer/framework-update.mjs` (subcommands `status`, `detect-base`,
  `record`, `plan`, `apply`, `finish`, `abort`, and for the project's own changes `drift`,
  `touched`, `review`, `module-kind`). It writes only inside the project's repository and a
  temporary clone; nothing is pushed.
- **The plan** rebuilds the framework at `base` and at its newest commit, both with the project's
  names in place of the placeholders, and git-merges only the difference. Not taken:
  framework-only files, and the project's own `workspace.json`, `TO_DO.md`, product folder, rate
  lines (`Cerberus/rates.d/`) and handoff mailbox (only `_handoffs/README.md` comes from the
  framework, never its threads or `INDEX.md`). It shows the upgrade notes the update adds
  ([upgrade notes](reference/UPGRADE_NOTES.md)).
- **The merge** is an ordinary git merge. A new key in `secrets.env.template` that a person fills
  gets its steps in `TO_DO.md`. Then come the checks: `bash -n`, `node --check`, the tests.
- **On commit,** `framework.base` moves to the new commit. Changed shared commands are
  merge-installed into `~/.claude`, and the report says whether to reinstall (`/install`) or
  rebuild images (`/make-it-so`).
- **Commits on the current branch.** `/abandon-session` stops when the branch holds update commits
  not on `main` (and refuses while an update is applied but not yet committed or aborted), until
  the user chooses **Abandon anyway**. If an update was lost with an abandoned session,
  `framework.base` went back with the branch, so `/framework-update` offers the same changes
  again, and the commands already in `~/.claude` are found unchanged.
- **The project's own changes to framework files.** `/commit-session` records the answers in
  `framework-changes.json` at the root, committed with the work. `/framework-update drift` lists
  every framework file the project differs in, each *not reviewed*, *changed since review*, *kept
  on purpose* or *sent to the framework*, and shows the differences on request.
- **Access.** The project needs read access to the framework repository (the owner grants it with
  `devsite invite <you> pull`). `/framework-update status` only reports how far behind the project
  is.
