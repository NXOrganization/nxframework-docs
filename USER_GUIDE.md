<!-- nxdocs-fix:split -->
# NXframework User Guide

**You describe your product, and Claude builds it on a platform that is already there.**
Most web services spend weeks on the same groundwork: TLS, routing, error tracking, billing,
email and file storage. NXframework ships all of it as working, connected modules. The product
isn't hand-coded either. You write what it should do in plain language
(`Product/functionality.txt`), and Claude Code builds it with `/new-module`, following the
platform's written rules ([chapter 3](user-guide-3-creating-the-application.md)). Then it adds each feature
in a conversation with you ([chapter 4](user-guide-4-working-with-the-application.md)). Your time goes into
deciding what the product does, reviewing and testing what Claude builds, and approving each
step before it ships. The code is ordinary code in your own repository, so you can read or
change any of it yourself.

**What you get from the start**
- **A secure front door.** The nginx router handles TLS (Let's Encrypt on servers, a local
  certificate authority on your machine), subdomains, a landing page and maintenance pages.
- **Error intake.** Every service reports errors to Support with personal data removed, and
  staff get a desk to triage them.
- **Billing.** Cerberus handles Stripe, invoices, usage, credit limits, an append-only ledger
  and QuickBooks Online. Your product sends a billable event and gets a signed confirmation
  back.
- **Email and storage.** Mail goes out through Cloudflare. Files go to S3-compatible storage:
  SeaweedFS locally, and AWS S3, DigitalOcean Spaces or Google Cloud Storage in the cloud.

**From copy to running project in a few commands**
- `/use-framework` asks you a few questions and turns a copy into your project. It sets the
  name and domain, creates one git repo, and writes a `TO_DO.md` that lists every manual step
  left.
- `/new-module`, run in the product's folder (`Product`), builds your product from its
  `functionality.txt`: it asks for anything the spec leaves open, shows you the plan, and builds
  nothing until you confirm ([chapter 3](user-guide-3-creating-the-application.md)).
- `/install alpha --local-build` runs the whole platform on your machine, with a real HTTPS
  domain and every outgoing email caught by Mailpit. It builds every image from your folders.
- `/make-it-so` publishes a module's image (tagged `:alpha`), and `/promote` moves a tested image to
  `:beta` or `:prod` without rebuilding it. A server only runs published images, so these come
  before its first install ([2.12](user-guide-2-setting-up-your-project.md#_212-emails-and-the-first-remote-install)).
- `/target` and `/install` move an environment (alpha, beta or production) to DigitalOcean,
  AWS, Azure, Google Cloud or your own Linux box. You can change targets at any time.

**Fewer moving parts to think about**
- **One configuration file.** `secrets.env` holds the settings and secrets for every
  environment. `install.bat` is the only thing that turns it into each stack's config, so
  there's no config drift.
- **Images deployed by tag.** Each module is a Docker image tagged `:alpha`, `:beta` or
  `:prod`. `/make-it-so` publishes a new image as `:alpha`, `/promote` moves that same image to `:beta`
  or `:prod`, and Watchtower picks it up on the servers.
- **Built for Claude Code.** Slash commands like `/new-module`, `/audit-codebase` and
  `/review-install` turn routine work into repeatable steps.

**Ready for compliance work.** Encryption at rest, scrubbed error reports, HSTS and a strict
content security policy are built in. That makes it a solid base for products handling health
or student records. Your project's `TO_DO.md` lists what the code can't cover, such as a
signed BAA with your cloud provider and backup retention.

**In short:** you can have a secure, billable, observable, multi-environment web product
running in hours instead of months.


---

This is the one guide for everyone who gets, sets up, builds on or runs a project made from
the NXframework framework. Read it top to bottom the first time: every step you need is in
it, in the order you need it. Later, jump to the chapter for the job at hand.

| Chapter | For | At the end you have |
|---|---|---|
| [1. Getting the framework](user-guide-1-getting-the-framework.md) | anyone invited to the repo, and the owner who invites them | a copy, a second development site, or your organization's own fork |
| [2. Setting up your project](user-guide-2-setting-up-your-project.md) | whoever turns a fresh copy into a project | your named project, its repo, running on your machine, and the path to real servers |
| [3. Creating the application](user-guide-3-creating-the-application.md) | whoever specifies the product | `functionality.txt` written and the product module built by `/new-module` |
| [4. Working with the application](user-guide-4-working-with-the-application.md) | the developer, day to day | the daily loop, the commands, testing, deploys and secrets |
| [5. Operations](user-guide-5-operations.md) | whoever runs the servers | targets and providers, installs, image auto-updates, backups |
| [Appendix](user-guide-appendix-where-things-live.md) | everyone | where every file and folder lives |

What the platform is (the modules, how a request flows, environments, compliance posture) is
in [OVERVIEW.md](OVERVIEW.md); each module has a user guide in [modules/](modules/README.md) (click a
module name in the overview). Detail most readers never need is in [reference/](reference/);
this guide links to the exact section when you do. Each module's maintainer docs are in
`<module>/_my_stuff/generated_docs/`.
