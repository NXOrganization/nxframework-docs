# Support

Support is where every service on the platform reports its errors, health problems and security
alerts, and where you and your staff triage them. It also keeps the register of security
incidents and, if you turn it on, runs an autofix loop that proposes code fixes for recurring
errors.

| | |
|---|---|
| Address | `https://support.nxframework.com` (on this machine: `https://support.nxframework.localhost`) |
| Containers | `support-app` (the desk and its API), `support-db` (MariaDB), `support-redis` (cache) |
| Image | `ghcr.io/nxproject/nxframework_support` |
| Host services (servers only) | the health monitor (`platform-health-monitor`) and, when on, the autofix runner (`autofix-runner`, with the nightly `autofix-batch.timer`) |
| Settings | `Installer/secrets.env`. `install.bat` writes Support's env file from it; never edit that file |
| Who signs in | Support's own staff accounts, not your product's users |

## What it does for you

- **Takes in errors from every service.** The product, Cerberus, mail and Support itself report
  their errors here. Each call is signed with that service's own key, so the source ("Product",
  "Cerberus", …) can't be faked. A burst of the same error becomes one entry, not hundreds of
  alerts.
- **Holds no personal data.** Each service scrubs an error before sending it, and Support scrubs
  it again on arrival. A user appears only as a pseudonym (`u_` and 16 characters), a keyed hash
  made with `SUPPORT_PII_KEY`: you can see "the same user again" without knowing who it is.
- **Emails you.** Admins get an email for each new error (at most one per error every 30 minutes,
  and 30 an hour in all) and for every high or urgent message. Security alerts go to the security
  officer.
- **Watches the other services.** Support polls the `/health` of Cerberus and mail (and of the
  product, once you switch that on) every minute, and messages the admins when one goes down or
  comes back. On a server, the health monitor also reports containers that turn unhealthy,
  crash-loop or stop.
- **Keeps the incident register** (the **Incidents** tab, admins only): each security incident,
  what it touched, and the legal notification clocks that run from it.
- **Witnesses the modules' append-only records** (the **Chains** tab, admins only). A module that
  declares records nobody may change posts each one's latest row every hour; Support keeps them, and
  each sanctioned removal. A changed or rewound record raises a `ledger-integrity` security alert; a
  check silent for 3 hours raises a high message.
- **Proposes fixes (optional).** With autofix on, a runner on the server asks Claude to fix a
  recurring error in the module it came from, and emails you the change to approve or reject.
  Approved fixes are built and pushed as `:alpha` overnight.

**Production reports to beta.** When beta runs on a server, production's services send their
errors, and their health monitor and autofix reports, to **beta's** Support. Production has no
fixer of its own. Look for production's errors at `support.<beta domain>`. With no server beta,
production uses its own Support.

## What you see

Sign in at the Support address with your email and the 6-digit code from your authenticator app.
On this machine the code is always `999999` ([user guide, chapter 3](user-guide-3-start-a-project.md#run-it-on-this-computer)).
A new user clicks **Email me a setup code (QR)** once to get the QR code for the app.

| Tab | Who | What it is for |
|---|---|---|
| **Errors** | admins | The triage desk. Filter by status (new, reviewed, resolved), system, kind and severity. **Mark reviewed**, **Mark resolved**, or **Delete** each error. Live updates arrive without a reload |
| **Messages** | everyone | Notices from the services: high and urgent messages, security alerts, and "service down / recovered". **Mark read**, **Acknowledge**, **Reply**, **Dismiss**. **Reply** sends your answer to the service the message came from, through that service's reply webhook (set under **Settings**); with none set, the reply fails and says so |
| **API Keys** | admins | The keys the host services use. Revoke an old key here after a rotation |
| **Users** | admins | Add a user (email, name, role **Staff** or **Admin**) or remove one. **New authenticator** replaces a user's authenticator: the old one stops working, the user is signed out everywhere, and a setup email with a new QR code goes to them |
| **Incidents** | admins | The incident register ([below](#record-a-security-incident)) |
| **Chains** | admins | Each module's append-only records: the last anchored row, when the hourly check last reported (**check MISSED** after 3 hours of silence), how many anchors are kept, and every prune record (when, which rows, why). Read-only; the modules write it, signed |
| **Fix jobs** | admins | The autofix runner's jobs, most recently changed first: each one's state, what it is for (the error, its file and line, how many errors), the proposed change and the errors behind it. A proposed fix offers **Resend the approval email**; approving and rejecting stay in that email |
| **Settings** | admins | Support's stored settings. **Reply webhooks** lists every service's `<SERVICE>_WEBHOOK_URL`, and which have none (so **Reply** to them fails). A URL must be http or https, with no user name or password, and not localhost or a loopback or link-local address. Credentials stay hidden until you click **Show** |

Staff see only Messages. Give the admin role to the people who triage errors.

## What you set

All in `Installer/secrets.env`, then `/install <env>`. For a change to the Support container
alone, `/install reconfig support <env>` is enough; the health monitor and autofix keys need the
full install, which sets up those host services. Keys marked *minted* are generated when empty;
the install warns you to pin them in `secrets.env`, so do.

| Key | What it does |
|---|---|
| `ADMIN_USER` | The first Support admin (also Cerberus's and the product's): the first platform owner. Required |
| `ADMIN_OWNERS` | More platform owners: each is seeded as a Support admin and receives the admin alerts, like `ADMIN_USER` |
| `SECURITY_OFFICER_EMAILS` | Who receives security alerts. Empty means the admins get them |
| `SUPPORT_PII_KEY` | *Minted.* The key behind user pseudonyms. A new value stops new reports matching old ones, so keep it |
| `SUPPORT_DB_PASSWORD`, `SUPPORT_DB_ROOT_PASSWORD` | *Minted.* Support's database |
| `SUPPORT_LOCKOUT_ALLOWLIST` | Fixed office addresses (IPs or CIDRs) that are never locked out of sign-in |
| `ALERT_ON_ERROR`, `ALERT_THROTTLE_MIN`, `ALERT_MAX_PER_HOUR` | Alert emails on or off, and their throttle (defaults `true`, `30`, `30`) |
| `HEALTH_MONITOR_ENABLE` | The container health monitor on servers (on unless `false`) |
| `HEALTH_MONITOR_API_KEY` | *Minted.* The monitor's key |
| `HEALTH_MONITOR_FALLBACK_URL` | A webhook that does not depend on Support (ntfy, a Slack relay, …). Gets alerts about Support itself and any alert Support could not take. Strongly recommended |
| `AUTOFIX_ENABLE` | `true` turns the autofix runner on (servers only; off by default) |
| `AUTOFIX_AUTO_APPROVE` | `true` ships low-risk fixes without your click. Medium and high always wait for you |
| `AUTOFIX_APPROVAL_TTL_HOURS` | How long an emailed Approve link works, in hours (1–720, default 72) |
| `AUTOFIX_QUEUE_HANDLED` | `true` lets errors a module caught itself start fix jobs too (default `false`) |
| `AUTOFIX_RUNNER_API_KEY` | *Minted.* The runner's key |
| `ANTHROPIC_PLATFORM_KEY` | The Claude key the runner uses ([user guide, chapter 4](user-guide-4-connect-outside-services.md#stripe-quickbooks-online-and-anthropic)) |
| `NXS_PRODUCT__SUPPORT_*`, `NXS_CERBERUS__SUPPORT_*`, `NXS_MAIL__SUPPORT_*` | *Minted.* Each service's signing key for Support |

**Once production exists,** pin the `NXS_…__SUPPORT_*` pairs, `HEALTH_MONITOR_API_KEY` and
`AUTOFIX_RUNNER_API_KEY` in `secrets.env` with no `BETA__` or `PROD__` prefix, so production's
services and beta's Support share the same values. Otherwise beta's Support refuses production.

The autofix runner also needs `GHCR_TOKEN` with `repo` and `write:packages`
([user guide, chapter 4](user-guide-4-connect-outside-services.md#the-access-token)).

## Everyday jobs

### Triage errors

1. Open **Errors**. The default view is **New** errors of the kind **Not handled**: failures
   nobody caught.
2. Read the error: system, page or file, stack, how often it was seen. **Copy to clipboard**
   gives you text to paste into a Claude session in that module.
3. Fix it in the module (usually `Product`), deploy with `/make-it-so`, then **Mark resolved**.
4. To see what a module reported on purpose (its `reportHandled` calls), set the kind filter to
   **Handled**.

Don't delete an error that may be part of a security incident: it is evidence.

### Add a staff member

1. **Users** → **Add user**: email, name, role.
2. The new user gets a setup email with a QR code (on this machine it lands in Mailpit at
   `http://localhost:8025`). They scan it, then sign in with the code.

### Check your alert email works

On **Errors**, under **Test alert email**, pick a template, then **Preview** (opens it, sends
nothing) or **Send to admins →** (sends a sample marked `[TEST]`).

### Record a security incident

When personal data may have been exposed, changed or lost, follow
[the incident runbook](reference/INCIDENT_RESPONSE.md) and record it in Support:

1. **Incidents** → **Open an incident**. Give the time you became aware (every clock runs from
   it), and what it touched: laws, systems, kinds of data, tenant ids.
2. The list shows each incident's next deadline and its 72-hour mark.
3. On the incident's page: **Mark contained**, **Close**, or **Reopen**; record each decision;
   and under **Record a notice that was sent**, log every notice. A notice to the right recipient
   under a law marks that law's deadline met.

Describe what happened and whose tenant, never who: the text is scrubbed of personal details.
Nothing is ever deleted, and every change is audited. More in
[user guide, chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#when-personal-information-may-have-been-exposed).

### Approve or reject an autofix

1. The **fix proposed** email shows the change, its risk, the files and the commit.
2. Click **Approve & ship** or **Reject**, then confirm on the page that opens. Each link works once and
   expires after 72 hours. An expired link offers **Email the admins a fresh link**. A lost email: open
   the job under **Fix jobs** and click **Resend the approval email** (earlier links stop working).
3. The nightly batch (02:00) merges, builds and pushes approved fixes as `:alpha`. Errors close
   only once the fix is confirmed live. Promote it onwards with `/promote` as usual.

The runner never changes Support, the Installer or `claude_commands`, and never touches another
module than the one the error came from. Support's own errors always go to a person.

### Watch the product once it is deployed

Support does not poll the product until you say so. After the product's first deploy, set the
`product` row to `monitor: true` in `Support/server/systems.js`, then `/make-it-so` in `Support`
([user guide, chapter 11](user-guide-11-put-it-on-a-server.md#the-first-install-on-a-server)). `/new-module`
normally does this when it first deploys the product.

### Change Support itself

Support is framework code. Decide first whether a change is project-specific, a fix to send to
the framework, or a recorded local change (knowledge/framework-changes.md).
Then `/make-it-so` in `Support` publishes `:alpha`, and `/promote Support beta` (or `prod`) moves
it on.

## Checking it works

- `https://support.<domain>/health` answers `"ok": true`, and its `build.commit` matches the
  commit you published. It answers 503 when Support's own intake keeps failing.
- `https://support.<domain>/ready` answers `"db": "up"`.
- You can sign in, and **Send to admins →** delivers a `[TEST]` email.
- On the host: `docker logs nxframework-support-app`; on a server also
  `journalctl -u platform-health-monitor` and, with autofix on, `journalctl -u autofix-runner`.

## When something goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| A new user (or the first admin) gets no setup email | No working mail. Support never writes the secret anywhere but the email | Set up email ([user guide, chapter 4](user-guide-4-connect-outside-services.md#your-domain-cloudflare-and-email)). On this machine use `999999` or read Mailpit |
| Someone lost their authenticator | Their secret is never emailed again once they have signed in | Another admin clicks **New authenticator** on their row under **Users**: a new setup email goes out. If it says the email was not sent, the old authenticator is already gone; fix mail, then click it again. Keep two admins |
| **Reply** says `<SERVICE>_WEBHOOK_URL not configured` | That service has no reply webhook | Set it under **Settings** → **Reply webhooks** |
| Sign-in answers "Too many attempts" for everyone | Support sees every visitor as the router's address | Re-run `/install <env>`, which sets the proxy trust. The lock lifts by itself after 15 minutes |
| One office keeps getting locked out | A shared address, or someone guessing a colleague's email | Add the office's fixed address to `SUPPORT_LOCKOUT_ALLOWLIST`, then reconfigure |
| The Errors list is empty, but the product reported something | The desk opens on **Not handled**; deliberate reports are **Handled** | Change the kind filter |
| Production's errors are missing | They go to beta's Support | Look at `support.<beta domain>` |
| Beta's Support refuses production's services | Their signing keys were minted per environment | Pin the `NXS_…__SUPPORT_*` pairs without a prefix (above) and re-install both |
| Pseudonyms in new reports don't match older ones | `SUPPORT_PII_KEY` changed | Pin the key in `secrets.env` and keep it |
| No alert emails | Mail not set up, or `ALERT_ON_ERROR=false` | Send a test alert; check `docker logs nxframework-support-app` for `[mail]` lines |
| Support is down and nobody was told | No independent alert path | Set `HEALTH_MONITOR_FALLBACK_URL` |
| The product is never reported down | Its row still has `monitor: false` | See [Watch the product](#watch-the-product-once-it-is-deployed) |
| Fix jobs never get proposed | Autofix off, or its key does not match | Check `AUTOFIX_ENABLE` and `journalctl -u autofix-runner` |

The full runbook, with every log line, is in
Support's operations guide (`Support/_my_stuff/generated_docs/operations.md`).

## More detail

- [Incident response runbook](reference/INCIDENT_RESPONSE.md) and [user guide, chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#when-personal-information-may-have-been-exposed)
- The error-reporting rule every module follows (`knowledge/error-reporting.md`)
- [Install again, or change settings](user-guide-11-put-it-on-a-server.md#install-again-or-change-settings), rotating minted secrets (`Installer/README.md`)
- Maintainer docs: overview (`Support/_my_stuff/generated_docs/README.md`),
  staff UI (`Support/_my_stuff/generated_docs/modules/staff-ui.md`),
  incidents (`Support/_my_stuff/generated_docs/modules/incidents.md`),
  autofix (`Support/_my_stuff/generated_docs/modules/autofix.md`),
  alerting (`Support/_my_stuff/generated_docs/modules/alerting.md`),
  system registry (`Support/_my_stuff/generated_docs/modules/system-registry.md`)
