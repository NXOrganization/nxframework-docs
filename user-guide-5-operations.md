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
  ([2.5](user-guide-2-setting-up-your-project.md#_25-run-it-on-this-machine), step 3).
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
token from [2.6.4](user-guide-2-setting-up-your-project.md#_264-the-personal-access-token-ghcr_user--ghcr_token), which commit the image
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
  docker logs --tail 3 nxframework-watchtower   # Scanned=N should equal the count above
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
  ([2.7](user-guide-2-setting-up-your-project.md#_27-domain-cloudflare-and-email), step 6). It is kept on the server, which is why it must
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

← [4. Working with the application](user-guide-4-working-with-the-application.md) · [NXframework User Guide](USER_GUIDE.md) · [Appendix: where things live](user-guide-appendix-where-things-live.md) →
