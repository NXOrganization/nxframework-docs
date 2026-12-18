# Cloudflare + registrar setup: the platform domain (nxframework.com)

A click-by-click checklist for the dashboards, for the **single platform domain**: its mail (phases A to D) and the
protection in front of its sites (phase E). What is needed and in which order is in
[chapter 4](user-guide-4-connect-outside-services.md#your-domain-cloudflare-and-email) of the user guide; this page is the clicks behind it. The mail run order is
`DESIGN_SEND_DRIVERS.md` §4 (the bridge) and `ORANGE_INBOX_RUN.md` (the Inbox), both in `mail/_my_stuff/documentation/`; they use this checklist's steps.

**Who does what**
- **You:** the Cloudflare and registrar dashboards, plus `Installer/secrets.env`.
- **Claude, when you say "go":** installs, verification, Support checks.
- **Inbox:** the admin screens at `https://inbox.nxframework.com`, signed in as `admin@nxframework.com`.

**Markers:** 🟢 changes nothing for mail users · 🔴 changes where mail goes or DNS (do it in a quiet window).

**Design this checklist relies on**
- The domain's nameservers are **Cloudflare**, so **all DNS is edited in Cloudflare**. The registrar only holds the
  registration (and, if the domain already has a mailbox provider that `EMAIL_*` uses as its fallback sender, that
  provider). A domain with no mail yet has no fallback: skip every step below that names one.
- **Inbox names:** the Inbox deploys the Workers `orange-inbox-web`, `orange-inbox-email` and `nx-mail-tail`, D1
  `orange-inbox`, R2 `orange-inbox-raw` / `orange-inbox-attachments` and KV `orange-inbox-DRAFTS`. With
  `MAIL_INBOX_NAME_PREFIX` set in `secrets.env` (e.g. `acme-`), every one of them carries it (`acme-orange-inbox-email`,
  ...), and so does every step below that names one: read each name below with the prefix in front.
- **Inbound:** Cloudflare Email Routing. Each routed address is a rule **Send to a Worker → `orange-inbox-email`**
  (`<MAIL_INBOX_NAME_PREFIX>orange-inbox-email` when set).
  `support@` (the domain catch-all mailbox) and `admin@` each land in their own Inbox mailbox. There is no forwarding
  to outside mailboxes.
- **Outbound:** Cloudflare Email Sending, used by the SMTP bridge `mail-smtp` (REST API) and by the Inbox Workers
  (`send_email` binding). The platform apps send as `support@nxframework.com`.

---

## Phase A: Cloudflare account prep 🟢 (no effect on anyone's mail)

- [ ] **A1. Workers Paid plan.** Cloudflare → *Workers & Pages* → *Plans* → subscribe to **Workers Paid**. Email
  Sending requires it.
- [ ] **A2. Name check.** *Workers & Pages* → confirm there are **no** Workers named `orange-inbox-web`,
  `orange-inbox-email` or `nx-mail-tail` that something else owns (and, under *Storage & Databases*, no D1
  `orange-inbox`, R2 `orange-inbox-raw` / `orange-inbox-attachments` or KV `orange-inbox-DRAFTS`). If there are, the
  deployer would overwrite those Workers and write into that database: set `MAIL_INBOX_NAME_PREFIX` in `secrets.env`
  (lower-case letters, digits and `-`, ending in `-`, at most 39 characters) **before the first Inbox deploy**, and
  check the prefixed names are free instead. Changing the prefix later deploys a second, empty Inbox.
- [ ] **A3. Send token** (the bridge). *Manage Account* → *Account API Tokens* → *Create Token* → *Custom token* →
  **Entire account: Email Sending → Edit**, nothing else. No DNS or routing rights. Copy the **token secret** (not the
  token ID, and without "Bearer").
- [ ] **A4. Deploy token** (the Inbox deployer). *Create Token* → **Entire account**: Workers Scripts, D1, Workers R2
  Storage and Workers KV Storage → **Edit**. **No zone, DNS or Email Routing rights**: routing rules and the custom
  domain stay dashboard steps.
- [ ] **A4b. Backup token** (the nightly Inbox backup). *Create Token* → *Custom token* → **Entire account: D1 →
  Edit**, nothing else (the D1 export API needs Edit; no Workers, R2, KV, zone or DNS rights). Copy the token secret.
  This one is kept on the server for the nightly timer, which is why it must never be the A4 deploy token. Leave it
  empty only if you do not want the nightly backup: `install.bat` then skips the timer and says so.
- [ ] **A5. Account ID.** From the zone's *Overview* page (right sidebar) → copy **Account ID**.
- [ ] **A6. Put them in `Installer/secrets.env`** (the `# ── MAIL` section), by name:
  ```
  MAIL_CF_ACCOUNT_ID=<A5>
  MAIL_CF_SEND_TOKEN=<A3>
  MAIL_CF_DEPLOY_TOKEN=<A4>
  MAIL_CF_BACKUP_TOKEN=<A4b>
  ```
  The other Inbox keys are listed in `ORANGE_INBOX_RUN.md` §3.

## Phase B: registrar safety 🟢 (read-only; changes nothing)

- [ ] **B1. Registrar settings.** *Domain List* → the domain:
  - **Nameservers stay "Custom DNS: Cloudflare"** (don't change them);
  - **Auto-Renew ON**;
  - **Registrar Lock ON**.
- [ ] **B2. Mark the fallback sender** (only if there is one). While a fallback SMTP provider is still the `EMAIL_*` fallback (`mail/CLAUDE.md` rule 5), the
  mailbox in `EMAIL_USER` must keep working. **Do not delete it, and do not change its password** (or if you must,
  update `EMAIL_PASS` in `secrets.env` and re-run the install).
- [ ] **B3. Don't cancel anything at the registrar** until nothing sends through the fallback SMTP provider on any box.

## Phase C: receiving 🔴

- [ ] **C1. Record today's routing** 🟢. Cloudflare → the zone → *Email* → *Email Routing* → *Routing rules*. Copy
  every **Custom address** (address → destination) and the **Catch-all** setting into a note. **This is your rollback.**
- [ ] **C2. Enable Email Routing** 🔴 (only if it isn't already). *Email Routing* → **Enable**, and accept the MX
  records it proposes (`route1/2/3.mx.cloudflare.net`). Before an MX change, lower the old MX TTL to 5 min a day ahead
  and screenshot the old records.
- [ ] **C3. Mailboxes** 🟢. After the Inbox deploy (`ORANGE_INBOX_RUN.md` Phase 5), the admin creates the domain and
  the mailboxes `support@` (catch-all) and `admin@` in the Inbox.
- [ ] **C4. Move addresses one at a time** 🔴.
  1. *Routing rules* → the address → **Send to a Worker → `orange-inbox-email`** (`<MAIL_INBOX_NAME_PREFIX>orange-inbox-email`
     when set).
  2. Test: send to it from an outside mailbox and check it arrives in its Inbox mailbox.
  3. Repeat for each address.

**Rollback (C):** set each rule back to the destination recorded in C1. This takes minutes and needs no MX change.

## Phase D: sending 🔴

- [ ] **D1. On-board the domain.** Cloudflare → *Compute* → *Email Service* → *Email Sending* → **On-board domain** →
  `nxframework.com` → accept the DNS records it proposes (`cf-bounce.*`, DKIM).
- [ ] **D2. SPF.** Keep **one** SPF TXT record. If Cloudflare asks to merge, merge into the existing one:
  ```
  v=spf1 include:_spf.mx.cloudflare.net include:<fallback-provider-spf> ~all
  ```
  Include `include:<fallback-provider-spf>` only while a fallback SMTP provider is the `EMAIL_*` fallback; with none, the
  record is `v=spf1 include:_spf.mx.cloudflare.net ~all`. Never two SPF records.
- [ ] **D3. Keep the fallback's DKIM** 🟢. Don't touch the fallback provider's `default._domainkey` record while it sends.
- [ ] **D4. DMARC** 🟢 (`p=none` only reports and never blocks, so this can be done any time). *DNS* → *Records* →
  **Add record**: Type **TXT**, Name **`_dmarc`**, TTL **Auto**, Content
  `v=DMARC1; p=none; rua=mailto:support@nxframework.com` → Save. Reports must go to an in-domain address (an outside one is
  usually ignored unless that domain authorizes it); `support@` lands in the Inbox.
- [ ] **D5. Test.** Trigger a TOTP/setup email from any app (it goes through `mail-smtp`) to an outside mailbox →
  *Show original* → **DKIM PASS (s=cf-bounce, aligned), DMARC PASS**. SPF may show none (Cloudflare's bounce
  envelope); DMARC aligns through DKIM.
- [ ] **D6. Later.** Once nothing sends through the fallback SMTP provider, remove `include:<fallback-provider-spf>` and the
  `default._domainkey` record, then cancel the fallback SMTP provider.

**Don't route or certify `mail.<DOMAIN>`** if it points at an outside mail provider: its HTTP-01 answer would fail the
whole certificate lineage. `inbox.nxframework.com` is a **Worker custom domain** only, never a box vhost or certificate SAN.

## Phase E: Cloudflare in front of the sites 🔴 (beta and production; alpha when it runs on a server)

This keeps scripts out: they cannot get past the sign-in check, and they cannot use a person's copied sign-in on the
API. Do it once per stage's domain, after that stage's first install has its certificate.

- [ ] **E1. Plan.** The zone is on **Pro or higher** (*Overview → Plan*). Do not use the Free plan's **Bot Fight
  Mode**: it cannot be turned off for Stripe's webhooks or certificate renewals. If it is on, turn it off
  (*Security → Bots*).
- [ ] **E2. Certificate first** 🟢. The stage's install has run with the records **DNS only** and issued its certificate
  (the install says so; `https://<domain>` shows a valid padlock).
- [ ] **E3. Proxy every name** 🔴. *DNS → Records*: `A @` and `A *` → **Proxied** (orange cloud). Leave `mail.` DNS only
  if it points at an outside mailbox.
- [ ] **E4. Encryption** 🟢. *SSL/TLS → Overview* → **Full (strict)**. *SSL/TLS → Edge Certificates* → **Always Use
  HTTPS: Off** (the server redirects to HTTPS itself and must answer certificate renewals over plain HTTP).
- [ ] **E5. Turnstile** 🟢. *Turnstile* → the platform's widget → **Hostnames** include this stage's domain (the names
  under it are covered; add the Inbox's address too if it is not under that domain). Its keys are the `TURNSTILE_*`
  settings; sign-in (the Inbox's too), sign-up and Request access all use it.
- [ ] **E6. Bot protection** 🔴. *Security → Bots*:
  - **Pro / Business, Super Bot Fight Mode:** Definitely automated **Block**; Likely automated (Business)
    **Managed Challenge**; Verified bots **Allow**; Static resource protection **Off**; JavaScript detections **On**.
  - **Enterprise, Bot Management:** JavaScript detections **On**; then two custom rules in E8.
- [ ] **E7. The skip rule for machine paths** 🔴. *Security → WAF → Custom rules → Create rule*, name
  `nx machine paths`, placed first, action **Skip** → **All Super Bot Fight Mode rules** and **All rate limiting rules**
  (Enterprise: also **All remaining custom rules**). Paste the expression that `deploy.ps1 edge-rules <env>` prints
  (ask Claude: "print the Cloudflare rules for beta"). Without any routes of your own it looks like this, with your
  domain:
  ```
  starts_with(http.request.uri.path, "/.well-known/acme-challenge/")
  or (http.request.method eq "GET" and http.request.uri.path eq "/health")
  or (http.host eq "cerberus.nxframework.com" and http.request.method eq "POST" and starts_with(http.request.uri.path, "/webhooks/stripe/"))
  or (http.host eq "support.nxframework.com" and http.request.method eq "POST" and http.request.uri.path eq "/api/v1/errors")
  ```
  The printout adds the routes your product and modules declare for programs (their webhooks, `/api/mcp`). Never
  skip a whole host.
- [ ] **E8. Enterprise only: the bot-score rules** 🔴. Two more custom rules after E7 (its skip keeps them off the
  machine paths), both in the printout: **Block** when `(starts_with(http.request.uri.path, "/api/") or http.request.method eq "POST") and
  cf.bot_management.score lt 30 and not cf.bot_management.verified_bot`; **Managed Challenge** a page load
  (`http.request.method eq "GET"`) with the same score test.
- [ ] **E9. Rate limiting rules** 🔴. *Security → WAF → Rate limiting rules*, counted **per IP**, as many as the plan
  allows, in this order:
  1. `nx sign-in`: `POST` to the sign-in, setup-email and sign-up routes (the printout's expression lists them):
     **10 per minute → Block 10 minutes** (Free: 5 per 10 seconds → Block 10 seconds).
  2. `nx api`: `starts_with(http.request.uri.path, "/api/")` on the product and module names: **600 per minute → Block 1
     minute**.
  3. Enterprise with Advanced Rate Limiting: `nx api session`, `/api/` counted by the session cookie, 120 per minute.
- [ ] **E10. Lock the server to Cloudflare** 🔴. In `Installer/secrets.env`, `EDGE_ONLY=on` for this stage, then
  `/install <env>`: the server's firewall then accepts web traffic only from Cloudflare (SSH is unchanged), and keeps
  doing so after a restart. The install locks only once the domain answers through Cloudflare (E3 done); before that it
  leaves the server open and says so. Instead of this step, a firewall at your cloud provider that lets in only
  [Cloudflare's addresses](https://www.cloudflare.com/ips/) on ports 80 and 443 does the same job.
- [ ] **E11. Check** 🟢.
  - `curl -sI https://<domain>` shows `server: cloudflare`; the server's own IP on port 443 does not answer.
  - Sign in to each site in a browser: it works, with no puzzle for most people.
  - Stripe → *Developers → Webhooks* → **Send test webhook**: it arrives (the Cerberus console's ledger or its log).
  - *Security → Events*: the skip rule matches only the machine paths; blocked bots appear under Super Bot Fight Mode.

**Rollback (E):** first `EDGE_ONLY=off` + `/install <env>` (otherwise the server stays closed to direct traffic), then
set the records back to **DNS only**, disable the custom and rate limiting rules, and set Super Bot Fight Mode's actions
to **Allow**.

---

## Quick status checks (any time)
- Inbox: `https://inbox.nxframework.com/p/api/health`, which should show `"ok":true` and the deployed commit.
- Bridge: `docker exec nxframework-mail-smtp node -e "fetch('http://127.0.0.1:8025/health').then(r=>r.text()).then(console.log)"`.
- Cloudflare *Email Routing* → *Activity log* shows each inbound message and whether the Worker accepted it.
- Errors: the Support dashboard → **Mail**.
