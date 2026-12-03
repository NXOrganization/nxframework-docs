# Controls map: SOC 2 and ISO 27001

This page is for whoever prepares the company for a SOC 2 report or an ISO/IEC 27001
certification. For each common control it shows three things:

1. **What the framework already does**, with the file or rule that does it.
2. **What the company must still do**: the policies, reviews and decisions no code can make.
3. **The evidence an auditor will ask for.**

**Nothing here is a certification or a claim of compliance.** SOC 2 is an attestation report
that an independent CPA firm writes about *your* controls over a period of time. ISO 27001 is a
certificate for *your* information security management system (ISMS). Both cover the
company, its people and its processes, not just the software. The framework gives you working
technical controls and a record of how they work. The rest is yours.

The control references are to the 2017 Trust Services Criteria (SOC 2, "CC" = common criteria,
"A" = availability) and to ISO/IEC 27001:2022 Annex A. Use them as pointers when you build your
own control list, not as a finished mapping.

Paths are relative to the project root. "Rule" means a file in `knowledge/`, which
`/new-module` applies to every module it builds.

---

## 1. Access control and authentication

**SOC 2:** CC6.1, CC6.2, CC6.3, CC6.6. **ISO 27001:** 5.15, 5.16, 5.17, 5.18, 8.2, 8.3, 8.5.

**The framework provides:**

- Sign-in with a second factor (TOTP) for every app, and a setup email that never names the
  user in the authenticator: rule `knowledge/sign-in.md`.
- Roles that decide what each user sees and may change, and who may add or remove users:
  rule `knowledge/users-and-roles.md`.
- A wall between tenants: one tenant's data cannot be read or changed from another's
  session: rule `knowledge/tenancy.md`.
- System administrators work inside a tenant only after choosing it with a stated reason;
  granting that right takes a TOTP step-up, and every change is in the audit trail: rule
  `knowledge/system-access.md`.
- Staff sign-in lockout after repeated failures, with an allowlist so an operator cannot be
  locked out from a known address: `Support/server/ipAllowlist.js`.
- Every call between modules is signed (key id, timestamp, nonce, body hash) and checked for
  replay: rule `knowledge/service-auth.md`, shared code `kits/service-kit/nx-hmac.cjs`.
- Per-address and per-account rate limits: `Support/server/rateLimit.js`,
  `Cerberus/src/ratelimit.js`.
- One public entry point: the router, with ports 80 and 443 only (`router/CLAUDE.md`). A local
  install binds to this machine only, so its development sign-in code cannot be used from the
  network: rule `knowledge/remote-share.md`.

**The company must still:**

- Write an access control policy: who gets which role, who approves it, and how fast access is
  removed when someone leaves or changes job.
- Review access regularly (for example each quarter): the users of every app, Support and
  Cerberus operators, and the people who hold `Installer/secrets.env`, the servers, GitHub,
  Cloudflare, Stripe and the cloud account.
- Require MFA on those outside accounts too (GitHub, Cloudflare, Stripe, the cloud provider,
  the domain registrar). The framework cannot enforce it there.

**Evidence:** the policy; dated access reviews with what changed; user lists exported from each
app and service; proof that MFA is enforced on the outside accounts; leaver tickets showing the
access removed.

## 2. Audit logging and monitoring

**SOC 2:** CC7.2, CC7.3, CC4.1. **ISO 27001:** 8.15, 8.16, 8.17.

**The framework provides:**

- Audit trails for sensitive changes, with who, what and when: rule
  `knowledge/users-and-roles.md` (user and role changes), rule `knowledge/system-access.md`
  (system administrators' work in a tenant), `Support/server/audit.js` (Support's settings and
  approvals), `Cerberus/src/console/audit.js` (every money action and configuration change in the
  billing console, append-only).
- One channel for handled errors, so failures are reported rather than hidden, with personal
  data scrubbed before a report leaves a service: rule `knowledge/error-reporting.md`,
  `Support/server/errorScrub.js`.
- A dead-man check that notices a service that has stopped answering
  (`Support/server/monitor.js`), and Support's own failure counters
  (`Support/server/selfHealth.js`).
- A platform-wide list of who is told when a breach is suspected: `Cerberus/src/security.js`.

**The company must still:**

- Decide how long each log and audit trail is kept, and where (keep them out of reach of the
  people whose actions they record).
- Name who watches Support's alerts and the dead-man check, and how fast they respond.
- Keep the servers' clocks synchronised, so log times can be compared.

**Evidence:** the logging and monitoring policy; samples of audit rows for a user change, a
refund and a settings change; the alert routing (who receives what); records of alerts handled.

## 3. Encryption in transit and at rest

**SOC 2:** CC6.1, CC6.7. **ISO 27001:** 8.24, 8.20, 5.17.

**The framework provides:**

- TLS for every public name, HTTP only redirecting to HTTPS, and HTTP Strict Transport Security:
  `router/nginx/templates/default.conf.template`. Certificates renew automatically and nginx
  reloads them (`router/docker/40-cert-reload.sh`). Cloudflare's SSL mode is "Full (strict)", so
  the leg from Cloudflare to the server is verified TLS too: `Documentation/USER_GUIDE.md` section 2.7.
- Stored credentials in the billing service (Stripe keys, QuickBooks tokens, sign-in seeds)
  sealed with AES-256-GCM under a key the installer mints: `Cerberus/src/dataKey.js`.
- Secrets kept in one file that is never committed, `Installer/secrets.env` (key names only in
  `Installer/secrets.env.template`), and turned into each service's environment file only by
  `Installer/install.bat`.
- Calls between modules travel on the host's private Docker network and are signed (section 1),
  not encrypted: they never leave the host.

**The company must still:**

- Turn on disk encryption for the servers and their volumes, and server-side encryption for the
  object store (rule `knowledge/storage.md`: it is set on the provider).
- Decide who holds `Installer/secrets.env` and the Cerberus data key, how they are backed up,
  and when they are rotated. A lost data key makes the stored credentials unreadable.
- Write a short cryptography policy (what is encrypted, with what, who holds the keys).

**Evidence:** the provider settings showing disk and storage encryption on; the key-holder list
and rotation record; a TLS scan of each public name.

## 4. Change management and secure development

**SOC 2:** CC8.1, CC7.1. **ISO 27001:** 8.25, 8.29, 8.31, 8.32, 8.4, 8.9.

**The framework provides:**

- One git repository; each piece of work on its own branch, merged into `main` by
  `/commit-session` (`claude_commands/commit-session.md`).
- Images built from a commit and tagged with it (`git-<sha>`), never overwritten; an image built
  from uncommitted code says so; a build that lacks commits already on `main` is refused:
  `claude_commands/make-it-so.md`, rule `knowledge/build-and-deploy.md`.
- Beta and production run only images already tested on an earlier tier, moved by tag without a
  rebuild: `claude_commands/promote.md`.
- Separate environments (alpha, beta, production), with synthetic data only below production:
  `Documentation/USER_GUIDE.md` section 4.10.
- A verification gate before any framework change is called done (tests, script checks,
  container checks), and a rule that every change to framework code is decided and recorded:
  `Documentation/MAINTAINERS_GUIDE.md` section 5, rule `knowledge/framework-changes.md`.
- Review and audit commands: `/code-review`, `/audit-codebase` (`claude_commands/audit-codebase.md`),
  `/audit-api` (`claude_commands/audit-api.md`).
- The rules every module is built to (`knowledge/INDEX.md`), and drift tests that fail when a
  module's copy of shared code differs from the kit (rule `knowledge/kits-in-image.md`).

**The company must still:**

- Protect `main` on GitHub: require a pull request and an approving review by someone other than
  the author, and limit who can push.
- Record who approved each promotion to production.
- Write a change management and secure development policy, and train developers on it.

**Evidence:** the branch protection settings; a sample of merged changes with their reviews and
test results; the promotion record (which `git-<sha>` went to production, when, approved by
whom).

## 5. Backups and recovery

**SOC 2:** A1.2, A1.3, CC7.5. **ISO 27001:** 8.13, 8.14, 5.29, 5.30.

**The framework provides:**

- Reinstalling keeps every data volume, so re-running the installer is the recovery procedure:
  `Installer/install.bat`, test `Installer/test/data-volumes.test.sh`.
- An on-demand database capture tool on each server, installed by `Installer/install.bat`
  (section 8c), and the Inbox's nightly backup: `Documentation/USER_GUIDE.md` section 5.4.
- A verified move of an environment's data to a new server: `Installer/move-data.sh`.

**The company must still:**

- Set up real backups for production: managed database backups with point-in-time recovery,
  and a backup vault for long retention (six years or more where HIPAA applies). The capture
  tool is not a backup system.
- Set the recovery time and recovery point objectives, and test a restore on a schedule.
- Write a business continuity and disaster recovery plan.

**Evidence:** the backup configuration and retention; dated restore tests with their results;
the continuity plan and its last review.

## 6. Vulnerability management

**SOC 2:** CC7.1, CC6.8. **ISO 27001:** 8.8, 8.7, 8.19.

**The framework provides:**

- A published way to report a weakness: `/.well-known/security.txt` and the Security page
  (`router/legal/security.md`, `router/docker/32-security-txt.sh`), with response targets.
- The patching process, from report to shipped fix: `Documentation/reference/PATCHING.md`.
- A dependency scan with fixes (`/audit-npm`, `claude_commands/audit-npm.md`).
- A list of every third-party component in each image, with its licence, and a software bill of
  materials per image: `Installer/third-party-notices.mjs` (writes `THIRD_PARTY_NOTICES.md` and
  `sbom/`).
- Base images pinned, and servers updated automatically when a new image is published
  (Watchtower: `Documentation/USER_GUIDE.md` section 5.3).
- Security headers and a strict content security policy on the public pages (`router/CLAUDE.md`).

**The company must still:**

- Adopt the fix timelines (the Security page promises some) and track each finding to closure.
- Patch the servers' operating systems, and scan them.
- Commission a penetration test (for example yearly, and after major changes).

**Evidence:** scan results with dates; the list of findings with when each was fixed;
penetration test reports and their follow-up.

## 7. Incident response

**SOC 2:** CC7.3, CC7.4, CC7.5. **ISO 27001:** 5.24, 5.25, 5.26, 5.27, 5.28, 6.8.

**The framework provides:**

- A runbook: what to do, in order, with the legal deadlines for each kind of data:
  `Documentation/reference/INCIDENT_RESPONSE.md`.
- An incident register in Support, with a clock per law for each notice that may be owed:
  `Support/server/incidents.js`.
- The contacts told when a breach is suspected: `Cerberus/src/security.js`.
- What the company promises people and tenants after an incident:
  `router/legal/data-compliance.md`.

**The company must still:**

- Name the incident team and its deputies, with counsel's and the insurer's contacts.
- Practise: a tabletop exercise at least once a year.
- Hold a review after each incident and record what changed.

**Evidence:** the incident response policy; the register with each incident's timeline and
notices; exercise and review records.

## 8. Suppliers and sub-processors

**SOC 2:** CC9.2. **ISO 27001:** 5.19, 5.20, 5.21, 5.22, 5.23.

**The framework provides:**

- The list of providers that handle personal data, in the Privacy Policy and in the data
  processing agreement's Annex 3: `router/legal/privacy.md`, `router/legal/dpa.md`.
- Templates for the agreements customers ask for: the data processing agreement
  (`router/legal/dpa.md`) and, with HIPAA, the Business Associate Agreement
  (`router/legal/baa.md`). Both need counsel before use.
- Card data kept entirely with Stripe, so the platform stays out of card-data scope: rule
  `knowledge/tenant-billing.md` (rule 9), checked by `kits/ui_default/tools/check-no-card-fields.js`.

**The company must still:**

- Review each provider before use and then yearly: get its SOC 2 report or ISO certificate, and
  sign its data processing agreement (and a BAA where PHI is involved).
- Keep the provider list in the legal pages current.

**Evidence:** the supplier register with each review; the signed agreements; providers' reports.

## 9. Privacy and data protection

**SOC 2:** P series, C1.1, C1.2. **ISO 27001:** 5.34, 8.10, 8.11, 8.12.

**The framework provides:**

- Legal pages built from the project's own documents, no trackers, a data notice beside every
  form, and an Owner's tool to export and delete one person's data: rule
  `knowledge/legal-and-privacy.md`.
- Personal data kept out of error reports and service emails (section 2).
- An optional block on countries counsel says not to serve: `BLOCK_COUNTRIES`,
  `router/docker/33-country-block.sh`.

**The company must still:**

- Keep a record of processing, run impact assessments where the law requires them, and log
  each data subject request and its answer.
- Set and apply retention periods for each kind of data.

**Evidence:** the record of processing; the request log; deletion records.

---

## What the framework cannot provide

These are always the company's, and an auditor will ask for each:

- **The ISMS itself** (ISO 27001 clauses 4 to 10): its scope, the information security policy,
  objectives, management review and internal audit.
- **Risk assessment and treatment:** a risk register, reviewed at least yearly, and (for ISO)
  the Statement of Applicability listing every Annex A control as applied or not, and why.
- **People controls:** background checks where lawful, confidentiality agreements, security
  awareness training, and a disciplinary process.
- **An asset inventory:** servers, accounts, laptops, data stores and who owns each.
- **Physical and endpoint security** for the offices and the laptops that hold
  `Installer/secrets.env` or reach the servers.
- **Choosing the audit:** SOC 2 Type I (design at one date) or Type II (operation over a
  period, usually 3 to 12 months), the Trust Services Criteria in scope, and the auditor.

When a control here changes (a new rule, a moved file), update this page in the same change.
