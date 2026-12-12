## 10. Publish an update

### When to use it

When Claude has built or changed something, you have tried it on your own computer, and you want
it on a server: first on alpha, then, once it is tested, on beta and production. This chapter also
covers the settings and secrets each stage uses.

Two words come up often here:

- **A module** is one part of the platform, such as Support, Cerberus or your product.
- **An image** is a packaged, ready-to-run copy of one module's code. A server only ever runs
  published images, never the files in your folder. So a change reaches a server only after its
  module's image is published.

### The three stages, and the label each one follows

Every published image carries labels (*tags*). Each stage runs the version that carries its label:

| Stage | Where it usually runs | Label | Data |
|---|---|---|---|
| Building | your computer | `git-<sha>`: one label per saved version of the code. It is never moved, so it is the version you can always go back to | your computer builds the images, but it is not one of the stages |
| **alpha** | this computer (`local`), at `nxframework.localhost` | `:alpha` | made-up data only |
| **beta** | a Linux server (DigitalOcean, AWS, Azure, Google Cloud or your own box) | `:beta` | made-up data only; the last check before production |
| **production** | a Linux server on AWS, Azure or Google Cloud | `:prod` | real data |

- If production will hold health records (*PHI*, protected health information), its cloud
  provider must have signed a **BAA**, the agreement under which a provider may hold them.
- Where each stage runs is set per stage, and you can change it at any time (chapter 11,
  [Put it on a server](user-guide-11-put-it-on-a-server.md)).

### Publish a change to alpha

Open the module's folder in VS Code (each module has its own Claude session; see
[chapter 14](user-guide-14-work-with-other-modules-and-sites.md)).

**What to tell Claude:**

> Publish this module.

**What you will see.** Claude runs `/make-it-so` for that one module:

- **First, it checks your code is up to date.** If your work is missing changes that are already
  saved on `main` (the project's main line of saved work) for this module, it stops with
  "HEAD is missing N commit(s)" and lists them. This matters because everyone publishes to the
  same `:alpha` label, and the last one published wins: building from old code would quietly
  take alpha back to an older version. Ask Claude to bring `main` in (it runs
  `git merge origin/main`), look at any conflict it shows you, then publish again.
- **Then it builds the image**, with the version and the build time stamped inside it, and
  publishes it twice: under its own `git-<sha>` label, and as `:alpha`.
- **Its report** says what was published. If the image holds changes that were not saved yet,
  it says so prominently, because then the `git-<sha>` label doesn't fully describe what is in
  the image.

**Publishing and saving are separate on purpose.** `/make-it-so` publishes whatever your current
session holds, so you can try it on a server before it reaches `main`. Saving it to `main` is
`/commit-session`, when the work is approved.

**How to check it worked.** Published is not the same as running.

- **On a server**, the new version arrives on its own within a few minutes (see *How servers pick
  up a new version*, below). Then ask Claude: *"Is the server running the version I just
  published?"* Claude reads the module's health page: the version it shows (`build.commit`) must
  match your latest saved version.
- **On this computer**, nothing picks it up by itself. Run `/install` again to use the new image.

### Move a tested version to beta or production

**What to tell Claude:**

> The product works on alpha. Move it to beta.

> Everything on beta is tested. Move all of it to production.

**What you will see.** Claude runs `/promote`. It rebuilds nothing: it points the `:beta` or
`:prod` label at the exact image you tested, so what reaches production is byte for byte what
ran before.

- By default, beta takes what is on alpha, and production takes what is on beta. With no beta
  stage, you can move a version from alpha straight to production (`/promote all prod --from
  alpha`).
- It shows you one table: each module, the version that would move, the version there now, and
  what it will do: **move**, **already there**, or **skipped**. A module is skipped when it was
  never published; publish it first.
- Nothing moves until you choose **Promote**.
- Only `/promote` moves `:beta` and `:prod`. `:alpha` belongs to `/make-it-so`.

**Going back to an earlier version.** Each published version keeps its `git-<sha>` label, so you
can put one back:

> Production has a problem since the last update. Put the product back to the previous version.

Claude finds the earlier version and moves the label to it (`/promote product prod --from
git-<sha>`), with the same table and the same question first.

**How to check it worked.**

- **A server that already runs that stage** picks up the moved label on its own. Ask Claude to
  check the module's health page: it shows the `git-<sha>` you promoted.
- **A stage's first install** needs `/install <env>`, which uses the moved labels
  ([chapter 11](user-guide-11-put-it-on-a-server.md)).

### How servers pick up a new version

Every server runs one small helper, called **Watchtower**, that keeps its modules up to date:

- Every 5 minutes (unless you change `UPDATE_INTERVAL` in your settings file), it looks for a new
  image under the label that server follows. When the label has moved, it downloads the new image
  and restarts that module.
- It only downloads. It never builds anything, so a change reaches a server only after it is
  published.
- It updates only the modules' own parts. Databases, file storage and the web server are never
  restarted by it.
- It watches every product and module the server runs, including ones you add later: each install
  adds them to its list, so a new product is kept up to date from its first install.
- A copy on your own computer has no Watchtower: run `/install` there instead.

**If a module on a server isn't updating,** tell Claude:

> The product on beta isn't picking up new versions. Fix the automatic updates.

Claude runs the install for that stage again (`/install <env>`). That re-points Watchtower at
every module on the server, and is the one-step fix. A quicker way, which restarts only the helper
and doesn't recreate anything else, is `/install watchers <env>`: it prints what it now watches.

**How to check it worked.** Ask Claude to read Watchtower's log on that server. A healthy line
reads `Scanned=N Updated=M`, where N is the number of modules it watches (not 1).

### When you need an install instead

Publishing and installing do different jobs:

- **`/install`** sets up a stage: it writes every part's settings files, creates the storage
  each part keeps its data in, and tells Watchtower what to watch. Running it again is the way to
  recover: it is safe to repeat, and it keeps your data.
- `/make-it-so` can't deliver a change to the Installer (the part that installs the platform).
  That goes through `/install`.
- The reverse holds too: `/install` never puts new module code on a server. It runs the published
  images, and first checks that they hold your folders' latest saved changes
  ([chapter 11](user-guide-11-put-it-on-a-server.md)).

### Settings and secrets for each stage

**One file holds them all.** `Installer\secrets.env` holds every setting, password and key, for
all three stages. It is never saved to GitHub. A second file, `secrets.env.template`, lists every
setting's name with a comment, and never a value. The installer is the only thing that turns the
settings file into each part's own settings; you never edit those.

**A value that differs by stage:**

- Some settings have one line per stage, such as `PROD_TARGET` and `PROD_DOMAIN`.
- Any other setting can be given a different value for one stage, by putting the stage's name and
  two underscores in front of it: for example `PROD__S3_ENDPOINT`.

> Use a different storage endpoint on production only.

Claude adds the line for that stage, and it takes effect on that stage's next install.

**Never:**

- create a second settings file, or save one to GitHub;
- paste a password or key into a chat or a handoff.

A new setting's name goes into `secrets.env.template` (name and comment only), then Claude runs
`/review-install`. To share your settings with a second site, seal and publish them
([chapter 2](user-guide-2-get-your-own-copy-of-the-framework.md)).

#### Several sets of settings (profiles)

The same file can hold whole alternative sets of settings, called **profiles**: a demo with its
own admin, security officers and servers, a second client, or a training copy.

**What to tell Claude:**

> Make a demo profile from my current settings, with its own admin.

> Which profiles do I have? Make the demo one active.

**What you will see.** Claude runs `/use-secrets`. It lists the profiles, creates one (for
example *new demo from base*), shows one, changes its non-secret values, and makes one active. It
shows you what will change first.

- A profile's values win over everything else. A setting it leaves out comes from the base.
- It never shows a secret, and never installs anything.
- It refuses a switch that would change a database password or an encryption key on a server that
  already holds that data.

**How to check it worked.** Each stage switches on its next `/install`, which says which profile
it deploys. Only that profile's settings travel to the server.

### Optional: block visitors from some countries

If your legal adviser tells you not to serve some countries (for export controls or sanctions),
you can block them. The framework names no countries; by default nobody is blocked.

**What to tell Claude:**

> Block visitors from these countries on production: …

**What you will see.** Claude lists their two-letter country codes in `BLOCK_COUNTRIES` in your
settings file (for one stage only, `<ENV>__BLOCK_COUNTRIES`), and you run `/install <env>`.
Visitors from those countries then get the message **451 Unavailable For Legal Reasons** on every
site. Your legal pages (`/legal/`) and `/.well-known/` stay readable by everyone.

- It works only on servers, because the visitor's country comes from Cloudflare. A copy on your
  own computer has no country, and is never blocked. For a block nobody can get around, also add
  a matching rule in Cloudflare (the steps are on the builders page).
- **Never list a country your own servers, Stripe or another service calls you from.** Stripe's
  payment notices and a product's error reports would be refused too.
- A typo (anything but two letters, or a letter and a digit) stops `/install` before it changes
  anything.

**How to check it worked.** Ask Claude to check the block on the server: a listed country's code
gets the answer `451`.

### Optional: offer app downloads

If you have your own Android app (the phone app is described on the
[phone kit page](kits/phone-kit.md)), the platform can offer it for download.

**What to tell Claude:**

> Turn on app downloads on production.

**What you will see.** Claude sets `APPS_DOWNLOADS=on` in your settings file (for one stage,
`<ENV>__APPS_DOWNLOADS`), and you run `/install <env>`. That opens `https://apps.<your
domain>/<name>`, which offers `<name>.apk` for download.

- The site's padlock certificate then covers `apps.<your domain>` too, so that address must point
  at the server first (a wildcard record in your domain's settings does).
- Empty or `off` (the default) means no such site. Any other value stops `/install`.
- You put the app files in place as described in the phone kit's own instructions.

**How to check it worked.** Open `https://apps.<your domain>/<name>` in a browser: the download
starts.

### Good to know

- **There is no `:latest` label.** Nothing creates or publishes it, and nothing should be changed
  back to it: one shared label would make alpha, beta and production all run the same image.
- **Don't ask for a build "without the cache" by habit.** It changes parts of the image that
  didn't change, so every server downloads the whole image again.
- **Set up backups before production holds anything you can't recreate**
  ([chapter 15](user-guide-15-keep-it-safe-and-backed-up.md)).
- The technical details (image names, how the labels move, how Watchtower is set up, and how the
  settings file reaches each part) are in [Builders: releases](builders/releases.md).

---

← [9. Fix an error](user-guide-9-fix-an-error.md) · [NXframework User Guide](USER_GUIDE.md) · [11. Put it on a server](user-guide-11-put-it-on-a-server.md) →
