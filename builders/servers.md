# Servers — the technical details

For builders. The user guide's [chapter 11](user-guide-11-put-it-on-a-server.md) and
[chapter 12](user-guide-12-show-it-to-someone.md) say what to ask for; this page says what
happens underneath: each target, each provider's settings, sizing, the install itself and the
share tunnel. The commands below are what Claude runs when you ask it; you don't need to type
them.

In the settings below, `<PFX>` (or `<ENV>`) is `ALPHA`, `BETA` or `PROD`: a key such as
`PROD__DEPLOY_HOST` applies to that environment only. All of them live in `Installer\secrets.env`.

## What a target needs

The platform needs **a Linux host reachable over SSH** and **an S3-compatible object store**.
Everything else (Docker, the stacks, certificates, the firewall) is set up by `install.bat`, which
is why a target can change at any time.

| Target | Host | Object storage | TLS | Good for | PHI / student records |
|---|---|---|---|---|---|
| `local` | This machine: Docker Engine (inside WSL 2 on Windows) | SeaweedFS (`storage-s3`) on the same machine | Local CA | Building and testing, no outside box | **Never**: test data only |
| `digitalocean` | Droplet, Ubuntu LTS | Spaces (S3 API) | Let's Encrypt | Low-cost beta | Only after confirming a signed BAA |
| `aws` | EC2, Ubuntu LTS | S3 | Let's Encrypt | Production | Yes, under the AWS BAA, HIPAA-eligible services only |
| `azure` | Virtual Machine, Ubuntu LTS | Blob via an S3-compatible gateway, or S3-compatible storage | Let's Encrypt | Production | Yes, under Microsoft's BAA, in-scope services only |
| `gcp` | Compute Engine VM, Ubuntu LTS | Cloud Storage (its S3-compatible XML API, HMAC keys) | Let's Encrypt | Production | Yes, under Google Cloud's BAA, covered services only |
| `linux` | Any Linux host you manage (on-prem, colocation, VPS) | SeaweedFS (`storage-s3`) on the host (alpha only), or any S3-compatible endpoint | Let's Encrypt | Full control | Yes, if **you** provide every safeguard (no provider BAA) |

## The local target

The platform only talks to "a Docker engine" (`docker`, `docker compose`), and on every machine
that engine is the free **Docker Engine**. Docker Desktop is not needed. `docker-desktop` is the
older name of this target and still works.

- **Windows:** Docker Engine runs inside WSL 2, in the default distro (Ubuntu). `install.bat` runs
  there as root (`deploy.ps1` stages it), and every Windows tool reaches the same engine through
  `Installer\wsl-docker.ps1`: `clone.bat`, `devsite.bat`, `fork.bat`, `/install` and `/make-it-so`
  (`setenv.bat`, which runs before there is a workspace, does the same steps). Whichever runs
  first sets it up: it offers to install WSL 2 with Ubuntu (a reboot may follow), then installs
  Docker Engine there with Docker's own script and turns on systemd in the distro so the engine
  starts with WSL. WSL forwards ports 80, 443 and 8025 to Windows, so the browser reaches the
  sites as usual.
- **Docker Desktop, if you have it:** left alone. Nothing installs, starts, stops or reconfigures
  it. If its *WSL integration* is on for the distro and it answers there, it is used. If Desktop
  is running but its integration is off, the tools use Docker Engine and say how to switch. If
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
  has no workspace root. Tools that call the Docker API directly (IDE Docker panels,
  Testcontainers) do not see this engine. Refresh the copy when `wsl-docker.ps1` changes.
- **Several projects on one machine:** one project runs at a time (they share ports 80/443), but
  each keeps its own data and its own names. Data volumes are named after the project
  (`<slug>-support-db-data`, …), its stack folders sit under `~/<slug>/`, and every container and
  compose project starts with the slug too (`<slug>-support-app`, `<slug>-support`), so
  `docker ps` shows whose each one is and no project's stack can take over another's. Inside the
  project the short names still work as hostnames (`support-app:3001`); on the host use the full
  name (`docker logs <slug>-support-app`). Installing project B replaces A's containers and says
  so, including the ones B does not start (a stack A has and B does not, such as A's product when
  B has none yet), so nothing of A's keeps answering under B's names. A's data stays in A's
  volumes, and `/install alpha` from A's workspace brings A back as it was. Projects installed
  before this keep their original volume names and folders, so nothing is moved or lost. If an
  engine holds unnamed volumes that could belong to either of two projects, the install stops
  before changing anything and asks you to choose (`NX_LEGACY_VOLUMES=adopt` or `leave`).
  `/install reconfig` refuses while another project holds the engine, and `wipe.sh` only removes
  its own project's data.
- **Linux:** Docker Engine, installed by `install.bat` if it is missing.
- **macOS:** not supported for `local` yet (the installer is Linux bash). Use a Linux VM, or a
  Linux host target.
- **Prerequisites:** on Windows, WSL 2 with a distro (Ubuntu), set up for you if missing; on
  Linux, bash and sudo.
- **Domain:** `<slug>.localhost`. Browsers send every `*.localhost` name to this machine, so no
  DNS and no hosts file.
- **Certificates:** `install.bat` creates a local CA and a wildcard certificate. On Windows the
  install trusts `Installer\local-ca.pem` for your user; elsewhere trust it once (the user
  guide's [chapter 3](user-guide-3-start-a-project.md)).
- **Mail:** every email lands in Mailpit at `http://localhost:8025`. Cloudflare Email Sending and
  the Inbox are not used.
- **Sign-in:** the code `999999` signs any active user in to Support, the Cerberus console and the
  product (`LOCAL_TOTP_BYPASS=1`, written only for the `local` target). Each app also requires a
  `*.localhost` domain and a request made on this machine, so it never works through a share; a
  share has its own code.
- **Images:** pulled from GHCR, or built from this workspace with
  `deploy.ps1 install -Env alpha -LocalBuild` (`/install alpha --local-build`). A new project with
  nothing published uses the local build.
- **Not here:** NTP, Let's Encrypt, systemd units, auto-updates (Watchtower), the autofix runner,
  the health monitor, backup timers and the firewall. They are server features.
- **Licensing:** none. Docker Engine is free; only Docker Desktop needs a paid subscription in
  larger organizations, and it is not used.
- **Compliance:** a laptop is never a place for PHI or real student records. Use made-up data
  only.

## Preparing a server

For each environment on a real server:

1. **Create the host**: a DigitalOcean Droplet, AWS EC2 instance, Azure VM or Google Compute
   Engine VM with Ubuntu LTS and at least 2 vCPU / 4 GB. For your own Linux box: provision or
   reuse the host, give it a static public IP or forward ports 80/443 to it, keep an OS firewall,
   and plan disk encryption and the HIPAA physical safeguards yourself, since no provider BAA
   applies.
2. **Firewall:** 22 (from your address only), 80 and 443.
3. **Record it:** `/target <env> <provider>` (or fill `<PFX>__DEPLOY_HOST` / `<PFX>__DEPLOY_USER`
   yourself), and set `<PFX>__DEPLOY_PASSWORD` yourself.
4. **Install the deploy key:** `Installer\deploy.ps1 setup-key -Env <env>` appends
   `Installer\.ssh\id_ed25519.pub` to the host. It prompts for the password once. Google Cloud has
   no password login: add the key to the VM's SSH keys instead ([Google Cloud](#google-cloud),
   below).

## Each provider in detail

### DigitalOcean

- **Host:** a Droplet (2 vCPU / 4 GB is a comfortable start), Ubuntu LTS, your SSH key. Add a
  Cloud Firewall that allows 22, 80 and 443.
- **Storage:** Spaces in the same region. `S3_ENDPOINT=https://<region>.digitaloceanspaces.com`,
  with Spaces access keys in `S3_ACCESS_KEY` / `S3_SECRET`.
- **BAA:** check DigitalOcean's current position **before** any PHI goes there. If no BAA is
  signed, use DigitalOcean for beta with test data only.

### AWS

- **Host:** EC2 (t3.medium or larger), Ubuntu LTS, an Elastic IP. The security group allows 22
  (from your address only), 80 and 443. Encrypt the EBS volumes.
- **Storage:** S3 with default encryption (SSE-S3 or SSE-KMS), versioning and Block Public Access.
  `S3_ENDPOINT=https://s3.<region>.amazonaws.com`. Use an IAM user or role scoped to the
  bucket(s).
- **BAA:** accept the AWS BAA in AWS Artifact, and use only HIPAA-eligible services for PHI.

### Azure

- **Host:** a Virtual Machine (B2s or larger), Ubuntu LTS, a static public IP. The network security
  group allows 22 (from your address only), 80 and 443. Encrypt the disks.
- **Storage:** the platform speaks the S3 API. Use an S3-compatible gateway in front of Blob
  Storage, or an S3-compatible service; `S3_ENDPOINT` is then that gateway's https URL.
- **BAA:** Microsoft's BAA covers in-scope services through its product terms. Confirm each
  service you use is in scope.

### Google Cloud

The `gcp` target.

- **Host:** a Compute Engine VM (e2-medium, 2 vCPU / 4 GB, or larger), Ubuntu LTS, a reserved
  static external IP. VPC firewall rules allow 22 (from your address only), 80 and 443: the VM's
  "Allow HTTP/HTTPS traffic" boxes add the last two, and the default network's
  `default-allow-ssh` rule opens 22 to everyone, so narrow its source to your address. Disks are
  encrypted by default.
- **Login and key:** Compute Engine turns SSH password login off, so `deploy.ps1 setup-key` does
  not work there. Instead, add the contents of `Installer\.ssh\id_ed25519.pub` to the VM's SSH
  keys (the VM's *Edit → Security and access → SSH keys*, or the project's *Metadata → SSH keys*
  for every VM) and type the login as its user name (`/target` drafts `deploy`). Google creates
  that user with sudo rights. Then, once, from the VM's browser SSH window, give it a password
  with `sudo passwd <login>`: that is `<PFX>__DEPLOY_PASSWORD`, which the install feeds to `sudo`.
  If you use OS Login instead of metadata keys, the login is your OS Login user name.
- **Storage:** Cloud Storage through its S3-compatible XML API.
  `S3_ENDPOINT=https://storage.googleapis.com`, `S3_REGION=auto`. Create the bucket(s) in the
  same region as the VM, turn on uniform bucket-level access, keep public access prevention on,
  and set CORS to `https://app.<domain>`
  (`gcloud storage buckets update gs://<bucket> --cors-file=cors.json`). Then create a service
  account with *Storage Object Admin* on those buckets only, and under *Cloud Storage → Settings →
  Interoperability* an HMAC key for it: the access ID goes in `S3_ACCESS_KEY`, the secret in
  `S3_SECRET`. Data is encrypted at rest by default; add a customer-managed key (CMEK) if your
  policy asks for one. Turn on object versioning.
- **BAA:** accept Google Cloud's BAA in the Cloud console (it covers the listed services only;
  Compute Engine and Cloud Storage are on it), and confirm every other service you use is too.

### A self-managed Linux box

The `linux` target.

- **Host:** any Linux host with a static public IP, or ports 80/443 forwarded to it.
  `install.bat` sets up Docker and the OS firewall (ufw, firewalld or iptables).
- **Storage:** SeaweedFS on the host (`storage-s3`; leave `S3_ENDPOINT` empty, alpha only), or any
  S3-compatible endpoint over https.
- **Compliance:** there is no provider BAA. You own physical security, disk encryption (LUKS),
  backups and their retention, and patching.

## Sizing a host and its databases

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

- **Local** (alpha): your workstation (16 GB works, 32 GB is comfortable; the user guide's
  [chapter 1](user-guide-1-set-up-your-computer.md)). The default caps keep every MongoDB small,
  so you rarely change anything here.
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

  Raise a cap for a database whose working set (its often-read data and indexes) is larger: a
  cache that is too small makes reads go to disk. Lower ones leave room for more modules.
- **Memory limits (optional):** `PRODUCT_DB_MEM_LIMIT`, `SUPPORT_DB_MEM_LIMIT`,
  `CERBERUS_DB_MEM_LIMIT` and `<KEY>_DB_MEM_LIMIT` (`512m`, `2g`; empty means no limit) stop one
  database from taking the host's memory from the rest. Set a limit to at least the cache plus
  0.25 GB, or the database is killed under load.

A bad value (a cache under 0.25 or not a number, a limit without its unit) stops the install and
names the key. A module's own `--wiredTigerCacheSizeGB` is replaced by the setting.

## A GPU host for AI

A product with `ai:` runs its language model on the environment's own host
([the LLM kit](kits/llm.md)). Without a GPU it runs a small model for development only; real
legal or medical work needs a GPU host. `/target` asks each environment's GPU tier (24, 48 or
80 GB), suggests the provider's instance and an image that already has the NVIDIA driver, and puts
the steps in `TO_DO.md`, first among them asking the provider for GPU quota, which usually starts
at zero. `/install` checks the driver, adds NVIDIA's container toolkit if it is missing, and
starts the model after the rest of the product; a GPU or model problem is a warning, never a
product outage.

## Moving between targets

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
3. **The move,** in a downtime window: `.\deploy.ps1 move-data -Env <env> -Yes`. The old site's
   apps stop; its databases (product, Support, Cerberus) and the Support mail spool are exported,
   encrypted with a one-time key, and copied over SSH; the new server restores them, counts every
   collection, table and file, and starts its apps only if every count matches. Then the buckets
   are copied provider to provider and compared.
4. **DNS:** point `<domain>` and its subdomains at the new server.
5. **Rollback period:** the old server stays stopped with its data untouched.
   `.\deploy.ps1 move-data thaw-old -Env <env>` brings it back and lists what it started (a
   retried move keeps the full list, so nothing is left stopped). When you no longer need it,
   delete it and its buckets at the provider, then `/target <env> forget-old`.

Nothing moves from or to a local install (it holds test data only): export and import data
explicitly there ([the capture tool](builders/operations.md#the-database-capture-tool)), and never copy
real records down to a local install.

## Installing and reconfiguring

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

### The image check before an install

An install runs the published images, not your folders. A server, and a local install without
`-LocalBuild`, pulls each module's image under the environment's tag (`:alpha`, `:beta`, `:prod`).
Only rebuilding the image changes the code inside it: the router's nginx templates and landing
page, a service's code. `install.bat` rewrites only the stack files (compose, environment files,
certificates). So before every install that pulls, `deploy.ps1` checks each module's image
(`Installer\image-freshness.ps1`). It asks GHCR, read-only with the `GHCR_USER` / `GHCR_TOKEN`
token (the user guide's [chapter 4](user-guide-4-connect-outside-services.md)), which commit
the image was built from, and compares it with the last commit to the module's folder:

| Status | Means | Do |
|---|---|---|
| **fresh** | the image holds the folder's last commit | nothing |
| **STALE** | the folder changed after the image was built | `/make-it-so` in that module; for beta or production then `/promote <module> beta\|prod` |
| **unpublished** | no image under that tag yet | publish it, or ignore it for a module not deployed yet |
| **unknown** | no access (see the reason), or the build commit is not in this clone (`git fetch`) | fix the reason |

`/install` shows the list first and, when something is STALE, asks whether to publish first,
install anyway or stop. `deploy.ps1 install` on its own only warns, unless you pass
`-RequireFresh`. Uncommitted changes in a module are in no image, and the check says so. Between
installs, Watchtower (the user guide's [chapter 10](user-guide-10-publish-an-update.md)) pulls
a moved tag by itself, so a router or service change reaches a server with `/make-it-so` (and
`/promote`), and no `/install` is needed unless a stack file must change.

### How deploy.ps1 reaches a host

- `-Env` defaults to `DEPLOY_ENV` in `secrets.env`. The `secrets.env` that travels is a copy with
  `DEPLOY_ENV` set to the chosen environment, so you never edit the workspace file to switch.
- **SSH hosts:** key-based login with the native OpenSSH client. `DEPLOY_HOST`, `DEPLOY_USER`,
  `DEPLOY_SSH_KEY` and `DEPLOY_PASSWORD` (usually as `PROD__DEPLOY_HOST`, …) live in
  `secrets.env`. `install`, `reconfig` and `watchers` run `sudo -S` and feed `DEPLOY_PASSWORD`
  over stdin, never on the command line. `setup-key` only **adds** a key; it does not touch
  `sshd_config` or disable password login. If the host has `Defaults requiretty` in sudoers, the
  stdin-sudo path fails ("must have a tty").
- **Generated secrets** (such as `CERBERUS_ADMIN_SECRET`): when blank in `secrets.env`,
  `install.bat` generates them, stores them on the host, warns you to pin them and never prints
  them. Later runs reuse the stored value; a new one is made only on request
  (`deploy.ps1 install -Env <env> -Rotate <KEY>[,<KEY>]` or `-Rotate all-generated`). Which keys,
  what rotation refuses, and what to do after a rotation: the Installer's README
  (`Installer/README.md`, section *Generated secrets: kept unless blank, rotated only on request*),
  and the [Installer guide](modules/installer.md#everyday-jobs).

## The first remote install

**The addresses** (in `secrets.env`):

- `ADMIN_USER`: the first platform owner (seeded as an admin of Support, Cerberus, the product and
  every module with a sign-in) and the Let's Encrypt contact;
- `ADMIN_OWNERS` (optional): more platform owners, each exactly what `ADMIN_USER` is, as one
  quoted value `"a@x.com,First,Last; b@y.com,First,Last"`;
- `support@`: the From address and the catch-all mailbox;
- the security officer (`SECURITY_OFFICER_EMAILS`): breach alerts.

A server never builds: it pulls each module's image from your registry (`ghcr.io/<namespace>`),
and a new project's registry is empty. So:

1. **Publish every module once:** `/make-it-so` in `router`, `Support`, `Cerberus`, `mail` (it also
   publishes `mail-inbox`) and, once it is built, `Product`. Each publishes `:alpha`.
2. **For beta or production,** move those images to the environment's tag: `/promote all beta`, or
   `/promote all prod --from alpha` when there is no beta. An alpha server uses `:alpha` as it is.
3. `/target <env> <target>` if not done yet, then `/install <env>`. It first lists each module's
   image as fresh, STALE or unpublished ([above](#the-image-check-before-an-install)); every
   module you deploy should be fresh.
4. Check `https://<domain>`, `https://app.<domain>/health`, `https://support.<domain>/health` and
   `https://cerberus.<domain>/health`.
   - **Where errors land:** alpha and beta each report to their own Support. Production reports
     to **beta's** Support (production has no fixer of its own), unless there is no reachable beta
     (no `BETA_DOMAIN`, or beta on a local machine), in which case it keeps its own. So watch
     beta's Support desk for production's errors, and pin the same service-auth key for
     production → beta's Support (the `secrets.env.template` comments say which).
5. Once the product is deployed, set the `product` row to `monitor: true` in
   `Support/server/systems.js`.
6. In the Support desk (admins), under **Settings → Reply webhooks**, give each system the address
   that takes Support's replies (`<SYS>_WEBHOOK_URL`); without one, **Reply** on that system's
   messages is unavailable. The desk's other admin views (**Users**, **Fix jobs**, **Incidents**,
   **Chains**) are described in the user guide's
   [chapter 11](user-guide-11-put-it-on-a-server.md) and in
   [the Support guide](modules/support.md).

## Sharing a local install

The user guide's [chapter 12](user-guide-12-show-it-to-someone.md) says how to share. The full
explanation, with an example tunnel explained flag by flag (and why a hand-run `cloudflared`
command is not enough), set-up details and troubleshooting, is
[Sharing a local install through a Cloudflare tunnel](reference/SHARE_TUNNEL.md).

- **The tunnel.** `cloudflared` runs as a container next to the platform, opens an outgoing
  connection to Cloudflare, and Cloudflare gives it a public `https://<random-words>.trycloudflare.com`
  address whose visits come back down that connection. For a project `acme`,
  `.\deploy.ps1 share product` runs the equivalent of
  `cloudflared tunnel --url https://router-app:443 --http-host-header app.acme.localhost --origin-server-name app.acme.localhost`
  (checking the router's certificate against the local CA) inside Docker, then tells the product
  to trust the tunnel's address.
- **The network.** This machine must reach Cloudflare outbound on port 443, and 7844 over UDP or
  TCP.
- **Commands.** `/share` (the product), `/share support`, `/share cerberus`, or another product by
  its module key (e.g. `/share ledger`); add `alpha` if alpha is not your `DEPLOY_ENV`. From
  `Installer\`: `.\deploy.ps1 share product`. Stop: `/share stop` (the product),
  `/share stop support`, `/share stop site`, `/share stop all`, or
  `.\deploy.ps1 share stop [<module>]`. List: `/share status` (`.\deploy.ps1 share status`).
  The landing page with its products: `/share site product ledger`
  (`.\deploy.ps1 share site product ledger`); `/share crm` adds a product, `/share stop ledger`
  takes one off.
- **How it stays safe.** The module accepts the share's exact address as its own origin, and the
  share's code for sign-in, only while that share runs (`SHARE_ORIGINS`, `SHARE_SIGNIN_CODE`,
  written for the `local` target only); every app refuses `999999` for anything that came through
  Cloudflare. The rule behind it is the knowledge base's *remote share* rule
  (`knowledge/remote-share.md`).
- **Servers** (beta, production, any remote target) have real addresses; `share` refuses them.
