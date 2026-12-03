# Patching and vulnerability handling

How a security weakness gets from "someone told us" or "a scanner found it" to a fixed image
running on every environment, and how fast. The public promise is the **Security** legal page
(`router/legal/security.md`, served at `https://<domain>/legal/security.html`); this page is how
you keep it.

## 1. Where reports come from

| Source | Where it arrives |
|---|---|
| A researcher or a customer | The security contact: `router/legal/legal.json` `business.securityEmail` (empty = `business.email`). It is published in `https://<domain>/.well-known/security.txt` on every site and on the Security page. |
| Your dependencies | `/audit-npm` in each module (below), and GitHub's Dependabot alerts on the repository if you turn them on. |
| Your base images | The Node, nginx and Python images each module's Dockerfile starts `FROM` (below). |
| Your own testing | `/audit-api` and `/audit-codebase` in a module. |
| A live attack | Support's alerts and errors; then this is an incident first: [INCIDENT_RESPONSE.md](reference/INCIDENT_RESPONSE.md). |

## 2. Handling a report

1. **Acknowledge within 3 business days** (the Security page promises it). Thank the reporter and
   say what happens next. Never ask them to send personal data.
2. **Reproduce and rate it.** Use a severity you can explain:
   - **critical**: anyone on the internet can read or change other people's data, or take over
     an account or the server, with no special access;
   - **high**: the same, but it needs an account, a tenant, or unusual conditions;
   - **medium / low**: limited impact, hard to exploit, or defence in depth.
3. **Was data exposed?** If anyone's personal data may have been read or changed, open an
   incident now ([INCIDENT_RESPONSE.md](reference/INCIDENT_RESPONSE.md)) and record it in Support's
   **Incidents** tab: the notification clocks may already be running.
4. **Fix it** (section 3), **ship it** (section 4), and tell the reporter it is fixed. Credit them
   if they want.
5. Keep a short note of each report: when it came in, the severity, when it was fixed, and when
   the reporter was told. That note is your evidence that the promise is kept.

## 3. Fixing

- **Your code:** fix the cause in the module, add a test that fails without the fix, and run the
  module's tests. If the same mistake can be elsewhere, fix every place (the audits' completeness
  rule).
- **A dependency (`npm`):** run `/audit-npm` in the module. It reports the production dependency
  tree's known vulnerabilities, applies in-range fixes, and treats a major upgrade as a
  review-then-apply step. `package.json` and `package-lock.json` change together, because each
  image installs with `npm ci`.
- **A base image:** the Dockerfiles start from:

  | Module | Base | What a fix needs |
  |---|---|---|
  | Support, Cerberus | `node:24.18.0-slim` (an exact version) | raise the version in the Dockerfile, then rebuild |
  | mail | `node:22-bookworm-slim@sha256:…` (an exact image) | update the digest, then rebuild |
  | router | `nginx:stable`, `node:24-bookworm-slim` (moving tags) | rebuild once the fixed image is published under the tag |
  | kits (converter, LLM gateway) | `node:22-bookworm-slim`, `python:3.12-slim-bookworm` | rebuild the product that uses them |

  An exact pin never changes by itself: that keeps builds repeatable, but it means **a fix in
  the base image reaches you only when you raise the pin**. Check the Node and nginx security
  releases when you run `/audit-npm`.
- **Third-party licences:** after changing dependencies, `node Installer/third-party-notices.mjs`
  regenerates `THIRD_PARTY_NOTICES.md` and each image's SBOM in `sbom/` (`--check` is part of the
  verification gate, and `/make-it-so` refuses a stale one). Give a customer who asks for an SBOM
  the file at the commit of the image they run.

## 4. Shipping

1. `/make-it-so` in the module builds the image and pushes `git-<sha>` and `:alpha` to GHCR.
2. On a server with automatic updates (`WATCHTOWER_ENABLE`, polling every `UPDATE_INTERVAL` in
   `Installer/secrets.env`), Watchtower pulls the new `:alpha` and recreates only that container.
   With automatic updates off, re-run the install for that environment (`/install <env>`).
3. Check alpha: the module's `/health` shows the new `build.commit`.
4. `/promote <module> beta`, then `/promote <module> prod` (or `/promote <module> prod --from
   alpha` when there is no beta). Promotion moves a tag to the image you already tested; nothing
   is rebuilt.
5. Check each environment the same way, then tell the reporter.

## 5. How fast

| Severity | Fixed and running in production within |
|---|---|
| Critical, or being exploited now | as fast as possible: the same day if you can; contain it at once (the levers in [INCIDENT_RESPONSE.md](reference/INCIDENT_RESPONSE.md)), fix within 7 days at most |
| High | 30 days |
| Medium, low | the next normal release |

These are the targets the Security page states. If a fix will take longer, tell the reporter why
and when to expect it. Change the targets only together with that page.

## 6. Laws that may apply

- **EU Cyber Resilience Act (CRA):** it covers products with digital elements placed on the EU
  market. A pure online service is generally outside it, but software you ship to customers (an
  app, an agent, a device) may be in scope. If it applies, its reporting duties for actively
  exploited vulnerabilities and severe incidents run from September 2026: an early warning within
  24 hours, a notification within 72 hours, a final report later. Ask counsel whether it applies
  to what you sell.
- **NIS2** (EU) applies to some medium and large providers of digital services (for example
  cloud computing services and online marketplaces), as each EU country has written it into its
  law. If it applies, a significant incident needs an early warning to the national CSIRT or
  authority within 24 hours and a notification within 72 hours. Ask counsel whether you are in
  scope; the runbook's clocks ([INCIDENT_RESPONSE.md](reference/INCIDENT_RESPONSE.md)) cover the privacy
  laws only.
- **Privacy and health laws** (GDPR, HIPAA and the others your legal pages cover) apply when a
  vulnerability exposed personal data: that is an incident, handled by the runbook.

Counsel decides what applies; this page only makes sure you have the facts and the dates.
