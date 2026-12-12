## 11. Put it on a server

### When to use it

When you want a stage (alpha, beta or production) to run somewhere other than your own computer,
or to move it somewhere else. It also covers installing a stage again and changing its settings.

Each stage has its own **target**: the place where it runs. You choose it, and you can change it
at any time. A new project starts with everything on this machine.

### Where a stage can run

The platform needs very little from a provider:
- **a Linux server it can reach over SSH** (SSH is the secure way the installer logs in to a
  server to set it up);
- **file storage that speaks the S3 language** (S3 is Amazon's way of storing files, and most
  providers offer storage that works the same way).

The installer sets up everything else itself: Docker, the platform's parts, the certificates for
the padlock and the firewall. That is why you can change a target whenever you like.

| Target | The server | File storage | Good for | Health or student records |
|---|---|---|---|---|
| **This machine** (`local`) | Your own computer | Kept on the same computer | Building and trying things, with no outside server | **Never**: made-up data only |
| **DigitalOcean** (`digitalocean`) | A *Droplet* (DigitalOcean's name for a server) | Spaces | A low-cost beta | Only after you confirm a signed BAA |
| **AWS** (`aws`) | An EC2 server | S3 | Production | Yes, under the AWS BAA, using only its HIPAA-eligible services |
| **Azure** (`azure`) | A Virtual Machine | Blob storage behind an S3-compatible gateway, or an S3-compatible service | Production | Yes, under Microsoft's BAA, using only the services it covers |
| **Google Cloud** (`gcp`) | A Compute Engine VM | Cloud Storage | Production | Yes, under Google Cloud's BAA, using only the services it covers |
| **Your own Linux box** (`linux`) | Any Linux server you manage: in your office, a data centre or a rented server | Kept on the same server (alpha only), or any S3-compatible storage | Full control | Yes, if **you** provide every safeguard (no provider BAA) |

A **BAA** (Business Associate Agreement) is the contract in which a provider agrees to protect
health information the way the US HIPAA law requires. Without one, a provider may hold test data
only. The provider servers all run Ubuntu LTS, the long-term version of Ubuntu Linux.

### This machine

The default to start with, and the target chapter 3 installed for you.

- **What runs it.** The free **Docker Engine**. You don't need Docker Desktop: one thing (and one
  licence) less. On Windows the engine runs inside WSL 2, Windows' built-in Linux. The first
  framework tool that needs it offers to set it up (a restart of the computer may follow). On
  Linux, the installer adds Docker Engine if it is missing.
- **A Mac** can't be this target yet, because the installer is written for Linux. Use a Linux
  virtual machine, or a Linux server as the target.
- **If you also have Docker Desktop,** it is left alone: nothing installs, starts, stops or
  changes it. If the two would clash, the tools tell you what to do.
- **Web addresses** end in `<slug>.localhost` (your project's short name, then `.localhost`).
  Browsers send every `.localhost` address to your own computer, so nothing needs setting up.
- **The padlock.** The installer makes its own certificate. On Windows it is trusted for you;
  elsewhere you trust it once ([chapter 3](user-guide-3-start-a-project.md)).
- **Emails** are not sent. Every one lands in Mailpit, a mailbox on your computer, at
  `http://localhost:8025`.
- **Signing in.** The code `999999` signs any active user in to Support, the Cerberus console and
  the product. It works only here: on this machine, at a `.localhost` address, from this
  computer. It never works through a share or on a server.
- **Showing it to someone elsewhere:** see [chapter 12](user-guide-12-show-it-to-someone.md).
- **The platform's parts** come ready-made from your project's image store on GitHub, or are built
  from your own folders. A new project with nothing published yet is built from your folders.
- **Not here:** the server-only features. That means clock syncing, Let's Encrypt certificates,
  services that start with the server, automatic updates, the automatic fixer, the health monitor,
  timed backups and the firewall.
- **Cost:** nothing. Docker Engine is free.
- **Made-up data only.** A laptop is never a place for health information or real student
  records.

**Several projects on one computer.** Only one project runs at a time, because they share the
same web ports. Each one keeps **its own data and its own names**, so installing one never
touches another's data. Installing project B replaces all of A's running parts, even ones B
doesn't have, and says so. A's data stays where it was, and installing alpha again from A's folder brings A back as it was.

### Choose a server for a stage

**Before you start,** at the provider, for each stage that goes on a server:

1. **Create the server**: Ubuntu LTS, with at least 2 processors (vCPU) and 4 GB of memory. For
   your own Linux box: set one up or reuse one. Give it a fixed public address, or forward its
   web ports (80 and 443) to it. Keep its own firewall on, and plan disk encryption and the
   physical safeguards HIPAA asks for yourself, since no provider BAA applies.
2. **Open the firewall** for the web (80 and 443) and for SSH (22), SSH from your own address
   only.

**What to tell Claude:**

> Run beta on DigitalOcean.

> Move production to AWS.

**What you will see.** Claude runs `/target`, which asks for whatever you haven't said: the
stage's web address, the server's address, the login name, the key it logs in with, and the file
storage. It writes the answers into your settings file and adds every step only you can do to
`TO_DO.md`, the project's list of open manual steps, including the provider steps for the target
you chose. It never installs anything. Passwords and storage keys are never asked for in the
chat: you type those into the settings file yourself (`Installer\secrets.env`).

**Then, once per server, put the deploy key on it.** The deploy key is the key the installer
logs in with. Run this from the `Installer` folder, in your own PowerShell window, and type the
server's password when it asks (once):

```powershell
.\deploy.ps1 setup-key -Env beta
```

Google Cloud is different: it has no password login, so you add the key in Google's console
instead (see *Google Cloud*, below).

**How to check it worked.** Ask Claude *"Where does each stage run?"*: it shows the target of
alpha, beta and production. `TO_DO.md` lists the provider steps still open.

#### What each provider needs

- **DigitalOcean.** A Droplet with 2 vCPU and 4 GB is a comfortable start, with your SSH key.
  Add a Cloud Firewall (DigitalOcean's firewall) that allows 22, 80 and 443. File storage is
  Spaces, in the same region, with its own access keys. Check DigitalOcean's current position on
  a BAA **before** any health information goes there. With no signed BAA, use DigitalOcean for
  beta, with test data only.
- **AWS.** An EC2 server (size t3.medium or larger) with a fixed address (an *Elastic IP*). Its
  firewall (the *security group*) allows 22 from your address only, 80 and 443. Encrypt its disks.
  File storage is S3, encrypted, with versions kept and public access blocked, and a login limited
  to your storage. Accept the AWS BAA in AWS Artifact, and use only HIPAA-eligible services for
  health information.
- **Azure.** A Virtual Machine (size B2s or larger) with a fixed public address. Its firewall
  (the *network security group*) allows 22 from your address only, 80 and 443. Encrypt its disks.
  The platform's file storage speaks the S3 language, so you put an S3-compatible gateway in front
  of Azure's Blob storage, or use an S3-compatible service. Microsoft's BAA covers the services
  in its scope through its product terms: confirm each one you use is in scope.
- **Google Cloud.** A Compute Engine VM (e2-medium, 2 vCPU and 4 GB, or larger) with a reserved
  fixed address. Allow 22 from your address only, 80 and 443. Ticking the VM's *Allow HTTP/HTTPS
  traffic* boxes opens 80 and 443. Google's default network opens 22 to everyone, so narrow it to
  your address. Disks are encrypted by default. Google turns password login off, so instead of
  `setup-key` you paste the deploy key into the VM's SSH keys and give its login a password once
  (`TO_DO.md` and Claude give you the steps). File storage is Cloud Storage, in the same region
  as the VM, with versions kept. Accept Google Cloud's BAA in its console: it covers only the
  services it lists (Compute Engine and Cloud Storage are on it), so confirm every other service
  you use is too.
- **Your own Linux box.** Any Linux server with a fixed public address, or with ports 80 and 443
  forwarded to it. The installer sets up Docker and the server's firewall. File storage is kept on
  the server itself (alpha only), or any S3-compatible storage. There is no provider BAA: you own
  physical security, disk encryption, backups and how long they are kept, and keeping the system
  up to date.

The exact settings for each provider (storage addresses, keys, the Google Cloud steps) are in
[Builders: servers](builders/servers.md#each-provider-in-detail).

#### How big a server

Each stage runs on one server, so its memory has to hold everything at once. A rough guide:

- The framework alone needs about 1.5 GB; the product and each module you add need more on top.
- Leave about a quarter of the server free for the system and for busy moments.
- **On a provider,** the 4 GB sizes above (2 vCPU and 4 GB, t3.medium, B2s, e2-medium) fit the
  framework, the product and one or two modules. Go to 8 GB for more modules, the document
  converter or a busy production.
- **Your own Linux box:** the same sums, against the memory you give the platform.
- **This machine:** your own computer (16 GB works, 32 GB is comfortable; see
  [chapter 1](user-guide-1-set-up-your-computer.md)). You rarely change anything here.

Each database's share of memory is a setting, so several databases on one server don't plan for
more memory than it has. To check a running stage, or to give a busy database more room, ask
Claude: *"Is beta's server big enough? Check what each part is using."* The figures and the
settings are in [Builders: servers](builders/servers.md#sizing-a-host-and-its-databases).

#### A server with a graphics card, for AI

A product with AI runs its language model on the stage's own server ([the LLM kit](kits/llm.md)).
Without a graphics card (a *GPU*) it runs a small model, for development only. Real legal or
medical work needs a GPU server.

When you choose a target, `/target` asks for each stage's GPU size (24, 48 or 80 GB). It suggests
the provider's server type and a system image that already has the graphics driver, and puts the
steps in `TO_DO.md`. The first of them: ask the provider for GPU quota, which usually starts at
zero. The install then checks the driver, adds what the model needs to use the card, and starts
the model after the rest of the product. A GPU or model problem is only a warning: the product
keeps running.

### The first install on a server

**The email addresses** in your settings file that the install uses:

- `ADMIN_USER`: the first platform owner. They are made an admin of Support, Cerberus, the
  product and every module with a sign-in. It is also the contact address for Let's Encrypt, the
  free service that issues a server's padlock certificates.
- `ADMIN_OWNERS` (optional): more platform owners, each exactly like `ADMIN_USER`, written as one
  quoted value: `"a@x.com,First,Last; b@y.com,First,Last"`.
- `support@` your domain: the address emails come from, and the mailbox that catches the rest.
- The security officers: they get breach alerts.

**A server never builds anything.** It downloads each part of the platform, ready-made, from your
project's image store on GitHub (an *image* is one part, packaged to run). A new project's store
is empty, so the first time:

1. **Publish every part once.** Ask Claude: *"Publish router, Support, Cerberus and mail, and the
   product once it's built."* Each one is published for alpha (Claude uses `/make-it-so` in each
   folder; publishing mail also publishes its Inbox).
2. **For beta or production,** move those versions on to the stage: *"Promote everything to
   beta."* With no beta, *"Promote everything from alpha to production."* An alpha server uses
   the alpha versions as they are.
3. **Install:** *"Install beta."* (Choose the server first, above, if you haven't.)

**What you will see.** Before it installs, Claude lists each part as **fresh**, **STALE** or
**unpublished** (see *Install again, or change settings*, below). Every part you put on the
server should be fresh. Then the install runs.

**How to check it worked.** Open these in your browser, with your stage's domain in place of
`<domain>`:
- `https://<domain>`: the landing page;
- `https://app.<domain>/health`, `https://support.<domain>/health` and
  `https://cerberus.<domain>/health`: each answers that it is healthy.

**After the first install:**

- **Where errors land.** Alpha and beta each send their errors to their own Support desk.
  Production sends its errors to **beta's** Support desk, because production has no fixer of its
  own. The exception: with no beta that can be reached (no beta domain, or beta on your own
  computer), production keeps its own. So watch beta's Support desk for production's errors.
  Production and beta's Support must then share the same key, pinned in the settings file (the
  settings template's notes say which). Ask Claude: *"Set up production's errors to reach beta's
  Support."*
- **Watch the product.** Once the product is on the server, ask Claude: *"Turn on Support's
  monitoring for the product."* Support's health monitor then checks it too.
- **Let Support reply.** In the Support desk (admins only), under **Settings → Reply webhooks**,
  give each system the address that takes Support's replies. Without one, **Reply** isn't
  available on that system's messages.
- **The desk's other admin views:**
  - **Users**: add staff. **New authenticator**, for someone who lost theirs, signs them out and
    emails them a new setup.
  - **Fix jobs**: the queue of automatic fixes, to read only. You approve or reject each one
    from the links in its email, or send those links again.
  - **Incidents**: see [chapter 15](user-guide-15-keep-it-safe-and-backed-up.md).
  - **Chains**: each module's records that can only be added to, never changed: the last one
    anchored, the last hourly check, and every clean-up.

  More in [the Support guide](modules/support.md).

### Install again, or change settings

There are three ways a change reaches a stage:

| What changed | What to tell Claude | How often |
|---|---|---|
| Everything, from scratch | *"Install beta."* (`/install`) | Rarely |
| One part's settings (Support, Cerberus or the product) | *"Apply the new Support settings on production."* (`/install reconfig`) | Often |
| One part's code | Publish it (chapter 10). On a server, the new version is picked up by itself | Every update |

**An install runs the published versions, not your folders.** A server, and this machine unless
it builds from your folders, downloads each part as published for the stage (alpha, beta or
production). Only publishing a part again changes the code inside it, such as the router's web
pages or a service's code. An install itself only rewrites the server's setup files. So before
every install that downloads, Claude checks each part against your folders:

| Status | Means | Do |
|---|---|---|
| **fresh** | the published part holds your folder's last saved change | nothing |
| **STALE** | the folder changed after the part was published | publish it again; for beta or production, then promote it |
| **unpublished** | nothing published for that stage yet | publish it, or ignore it for a part not on the server yet |
| **unknown** | the check had no access (it says why), or the published change isn't in your copy yet | fix the reason it gives |

**What you will see.** The list comes first. When something is STALE, Claude asks whether to
publish first, install anyway or stop. Changes you haven't saved (committed) are in no published
part, and the check says so.

Between installs, a server picks up a newly published or promoted part by itself
([chapter 10](user-guide-10-publish-an-update.md)), so a code change needs no new install unless a setup file
must change.

**Keys the installer makes.** Some keys, such as Cerberus's admin key, are made on the server
when you leave them empty in the settings file. The install stores them there, warns you to copy
them into your settings file so they stay fixed ("pin" them), and never shows them. Later installs
reuse them. A new one is made only when you ask: *"Make a new Cerberus admin key on production."*

**How to check it worked.** The install ends without errors, and the health addresses above
answer. Ask Claude *"Is everything on beta fresh?"* to see the list again without installing.

### Move a stage to another server

**What to tell Claude:**

> Move beta from DigitalOcean to AWS.

**What you will see.** Claude runs `/target` for the new target, and `TO_DO.md` lists the
provider steps. Do those, then install the stage on the new server.

**Data doesn't move by itself:** each stage has its own databases and file storage. When a stage
moves **from one server to another** (a new provider or a new server), `/target` offers to move
its data too. If you agree, it records the old server's details. Then, after the install on the
new server:

1. **A dry run first.** Ask *"Plan the data move for beta."* It checks both servers and shows the
   size of everything that would move, and a rough downtime. Nothing is stopped or copied. It also
   warns if two keys aren't pinned: the moved data is locked with the old server's keys, so those
   keys must be copied into your settings file and the new server installed again. The move
   refuses until they are.
2. **Health information:** sign a BAA with the new provider first.
3. **The move,** at a time when the stage can be down: *"Move beta's data now."* The old site's
   apps stop. Its databases (the product, Support, Cerberus) and Support's stored mail are
   exported, locked with a one-time key and copied across. The new server restores them, counts
   every record and file, and starts its apps only if every count matches. Then the stored files
   are copied from the old provider to the new one and compared.
4. **Point your domain** and its sub-addresses (its DNS records) at the new server.
5. **A rollback period.** The old server stays stopped, with its data untouched. *"Bring the old
   beta server back"* restarts it and lists what it started. When you no longer need it, delete
   it and its storage at the provider, then tell Claude: *"Forget beta's old server."*

Nothing moves to or from this machine, because it holds test data only. There, export and import
data on purpose ([chapter 15](user-guide-15-keep-it-safe-and-backed-up.md)), and never copy real records down
to your own computer.

**How to check it worked.** The move reports every count matching, and the stage's address
answers from the new server.

### Good to know

- **Each stage is separate.** Its own server, databases and file storage, its own web address.
- **Your settings file holds the server passwords.** They are never asked for in the chat and
  never shown.
- **Changing a target is safe.** `/target` only records your choice; nothing changes on a server
  until you install.
- The technical details (each provider's exact settings, the sizing figures, the install commands
  and how the installer logs in) are in [Builders: servers](builders/servers.md).

---

← [10. Publish an update](user-guide-10-publish-an-update.md) · [NXframework User Guide](USER_GUIDE.md) · [12. Show it to someone](user-guide-12-show-it-to-someone.md) →
