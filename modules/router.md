# Router

The router is your platform's front door. It is one nginx image that receives every web
request for your domain, holds the TLS certificates, and sends each request to the right
service by its address. It also serves the landing page, the legal pages and
`/.well-known/security.txt`.

| | |
|---|---|
| Addresses | `https://nxframework.com` (the landing page) and `app.`, `support.`, `cerberus.` and `s3.` (`s3.` is used on alpha only), and `apps.` when app downloads are on |
| Containers | `router-app` (nginx) and `router-mail` (the "Request access" form's backend); on a server, `certbot` renews the certificate |
| Image | `ghcr.io/nxproject/nxframework_router` (both containers run it) |
| Source | the `router/` folder |
| Settings | `Installer/secrets.env` (domain, product mode, Request access keys) and files in `router/` (landing page, product list, legal pages) |

## What it does for you

- **One public entry point.** Ports 80 and 443 are the only ones open to the web. Port 80
  only redirects to HTTPS (and answers Let's Encrypt's checks).
- **Routing by address.** Each name goes to one container on the shared Docker network:

  | Address | Goes to |
  |---|---|
  | `nxframework.com` | the landing page, built into the image |
  | `app.nxframework.com` | the product (`product-app`), including its live connections under `/ws/` (the paired phone, AI phone calls) |
  | `support.nxframework.com` | Support (`support-app`) |
  | `cerberus.nxframework.com` | Cerberus (`cerberus-app`) |
  | `s3.nxframework.com` | the built-in object store (`storage-s3`), alpha only: see [Storage](modules/storage.md) |
  | `apps.nxframework.com` | app downloads (the phone app at `/phone`), only with `APPS_DOWNLOADS=on` |
  | any other name | a 503 "address unavailable" page |

  `inbox.` and `mail.` are not served here: they live on Cloudflare.
- **A front door that stays up.** If a service is down, updating or not deployed yet, its
  address shows a maintenance page. The other addresses keep working. That page is only for when
  the router cannot reach the service at all: whatever the service answers itself, an error such as
  "the ledger is unavailable, nothing was done" included, reaches the browser unchanged, so the
  screen can say what happened.
- **Certificates.** On a server, Let's Encrypt issues one certificate for the domain and every
  subdomain, and the router picks up each renewal by itself. A local install uses a local
  certificate authority instead ([user guide, chapter 3](user-guide-3-start-a-project.md#run-it-on-this-computer)).
- **The landing page.** It shows your project name, a one-line tagline, one card per product
  with its Sign in button, the legal links, and a **Request access** form. The form takes
  structured fields only (email, optional name and organization, a type from a list), checks
  Cloudflare Turnstile, and emails the request to you. It stores nothing.
- **The legal pages.** Your documents in `router/legal/` become pages at `/legal/` on the apex,
  `app.`, `support.` and `cerberus.`. Every login and the landing footer link to them.
  The Data Processing Agreement (`/legal/dpa.html`) and, with HIPAA, the Business Associate
  Agreement (`/legal/baa.html`) are built too but linked from nowhere: you send them to a
  Customer that asks, once counsel has filled them in.
- **security.txt.** `https://nxframework.com/.well-known/security.txt` (and the same path on
  `app.`, `support.` and `cerberus.`) tells security researchers where to report a
  vulnerability (RFC 9116). It lists your security contact, a link to the Security page
  (`/legal/security.html`) and an expiry date 180 days ahead (`SECURITY_TXT_DAYS`, 1 to 364).
  The router renews that date at
  every start and every 12 hours while it runs, so it never goes stale.
- **Security headers and limits.** HTTPS everywhere with HSTS, a strict content security policy on
  the landing page, per-visitor rate limits on the router's own pages, and the visitor's real
  IP address restored from Cloudflare so each app's own limits and audit records see the person,
  not Cloudflare.

## What you set

| Setting | Where | What it does |
|---|---|---|
| `ALPHA_DOMAIN`, `BETA_DOMAIN`, `PROD_DOMAIN` | `Installer/secrets.env` | The apex domain of each environment. Every address is built from it. |
| `PRODUCT_SUBDOMAIN` | `Installer/secrets.env` | The product's host label (default `app`): the product lives at `<label>.<domain>`. The vhost, the certificate, the landing card and the S3 CORS origin follow it. Not `support`, `cerberus`, `s3`, `apps`, `smtp`, `inbox`, `mail` or `www`. |
| `PRODUCT_ALIASES` | `Installer/secrets.env` | Optional extra labels for the product (e.g. `filing`): each is another name of the product's vhost (same headers, limits, legal pages, maintenance page), a name on the certificate and an S3 CORS origin. The landing card keeps the main label. Same rules as `PRODUCT_SUBDOMAIN`, not that label again. |
| `PRODUCT_MODE` | `Installer/secrets.env` | `full` (default): the product's host serves its screens and API. `headless`: only `/api/*` and `/health`; other paths go to the landing page, and the card shows "API only". |
| `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` | `Installer/secrets.env` | The Cloudflare Turnstile widget for Request access. Its hostnames must include each apex. Empty on a local install = Cloudflare's test keys. Empty on a server = the form says requests are unavailable. |
| `ROUTER_CONTACT_TO` | `Installer/secrets.env` | Who receives access requests (default `EMAIL_USER`). |
| `LE_EMAIL` | `Installer/secrets.env` | The Let's Encrypt account email (default `ADMIN_USER`). |
| Tagline | `router/html/index.html` (the `#tagline` paragraph and the meta description) | The line under your name on the landing page. `/use-framework` writes it. |
| Product cards | `router/html/products.json` | One entry per product: `subdomain`, `product`, `title`, `description`, and optional `hide` and `mode`. List order is display order. |
| Legal pages | `router/legal/legal.json` and one `.md` file per page | Business details, flags, and the list of pages. See [Legal pages, notices and launch checks](user-guide-4-connect-outside-services.md#legal-pages-notices-and-launch-checks). |
| Security contact | `router/legal/legal.json` `business.securityEmail` | Where vulnerability reports go: shown in `security.txt` and on the Security page. Empty = `business.email`. |
| `BLOCK_COUNTRIES` | `Installer/secrets.env` | Optional. ISO two-letter codes; visitors from them get **451** on every site except `/legal/` and `/.well-known/` ([user guide, chapter 10](user-guide-10-publish-an-update.md)). Empty = nobody blocked. |
| `APPS_DOWNLOADS` | `Installer/secrets.env` | Optional. `on` serves `https://apps.<domain>/<name>` as the Android app `<name>.apk` from the `apps-downloads` volume ([user guide, chapter 10](user-guide-10-publish-an-update.md), [Build and publish the phone app](user-guide-7-add-a-module-or-a-second-product.md#build-and-publish-the-phone-app)). Empty = no such site. |
| `SECURITY_TXT_DAYS` | the router's environment (`router/compose.yaml`, written by `install.bat`) | How many days ahead the `security.txt` `Expires:` date is set (default 180; outside 1 to 364 falls back to 180). |

`install.bat` turns the `secrets.env` keys into the router's own settings files. You never edit
those on the host.

## Everyday jobs

### Publish a change to the router

Files in `router/` (the landing page, `products.json`, the legal pages) are built into the image,
so a change reaches a site only through a new image.

1. **Local:** `/install alpha --local-build` rebuilds the images from your folders.
2. **Server:** run `/make-it-so` in `router`. It stamps the build date in the landing footer,
   builds the image and pushes `:alpha`. Watchtower on an alpha server pulls it.
3. For beta or production, then `/promote router beta`, or `/promote router prod` (add
   `--from alpha` when there is no beta). Watchtower there pulls the moved tag
   ([user guide, chapter 10](user-guide-10-publish-an-update.md#how-servers-pick-up-a-new-version)).

A change to a `secrets.env` key needs `/install <env>` instead. (`/install reconfig` does not
cover the router.)

### Change the landing page

- **Tagline:** edit the `#tagline` paragraph and the meta description in
  `router/html/index.html`, then publish.
- **Product cards:** edit `router/html/products.json`, then publish. Set `"hide": true` to stage a
  card without showing it. With no visible card the page says "Products are coming soon".
  A card for a new subdomain also needs a new nginx address: that is a maintainer change
  (How to make a typical change (`router/_my_stuff/generated_docs/modules/nginx.md`)).

### Edit the legal pages

1. Edit the Markdown in `router/legal/` and, if needed, `legal.json`
   ([how](user-guide-4-connect-outside-services.md#legal-pages-notices-and-launch-checks)).
2. Check them: `node router/legal-build/build.mjs router/legal <any-folder>`. It stops on any
   mistake, and the image build runs the same check.
3. Publish.

### Set the security contact

1. Set `business.securityEmail` in `router/legal/legal.json` (for example
   `security@nxframework.com`). Make sure mail to it reaches a person.
2. Read `router/legal/security.md` (the "Security and Vulnerability Disclosure" page). It
   promises a reply within 3 business days: keep that promise, or change the page.
3. Publish, then open `https://<domain>/.well-known/security.txt` and check the `Contact:` line.

A report that shows personal data may have been exposed is a security incident: follow
[user guide, chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#when-personal-information-may-have-been-exposed).

### Turn on Request access

1. In Cloudflare, create a Turnstile widget whose hostnames include each apex
   ([user guide, chapter 4](user-guide-4-connect-outside-services.md#your-domain-cloudflare-and-email), step 4).
2. Put its keys in `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET_KEY`, and optionally set
   `ROUTER_CONTACT_TO`.
3. `/install <env>`.

### Switch the product to API only

Set `PRODUCT_MODE=headless` in `secrets.env` (or `PROD__PRODUCT_MODE` for one environment), then
`/install <env>`.

## Checking it works

1. Open `https://<domain>`. You see the landing page, a card per product, and the legal links in
   the footer (Security among them).
2. Open `https://<domain>/legal/security.html` and `https://<domain>/.well-known/security.txt`.
   The second shows `Contact:`, an `Expires:` date about 180 days ahead, and `Policy:`.
3. Open `https://app.<domain>/health`, `https://support.<domain>/health` and
   `https://cerberus.<domain>/health`.
4. On the host (over SSH on a server; in the WSL Ubuntu shell on Windows):

   ```bash
   sudo docker ps --filter name=router                # router-app and router-mail: (healthy)
   sudo docker exec nxframework-router-app curl -fsS http://127.0.0.1:8081/nginx-health
   sudo docker logs nxframework-router-app 2>&1 | grep -E '^\[(legal|security.txt|cc-directory)\]'
   ```

   The last command shows the start-up lines, for example
   `[security.txt] published for '<domain>', expires <date>.`

## When something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| One address shows "temporarily unavailable" or "Under Maintenance" | The router cannot reach its service: down, updating, not deployed yet, or too slow to answer (the service's own error answers are passed through, never replaced) | `sudo docker ps` for that container, then its logs. For `app.` before the product exists, this is expected. |
| A name shows "This address isn't available" | No address is set up for that name (a typo, or a subdomain the router does not serve) | Use a served name. A new subdomain is a maintainer change. |
| Certificate warning on every address (server) | Still on the start-up self-signed certificate: DNS not pointed yet, or issuance failed | Check the `A @` and `A *` records, then re-run `/install <env>`. The install prints the exact certbot command when it fails. |
| Certificate warning on a local install | The local certificate authority is not trusted | [User guide, chapter 3](user-guide-3-start-a-project.md#run-it-on-this-computer), step 3 |
| `router-app` restarts in a loop | A broken `products.json`, a bad domain value, or a missing certificate | `sudo docker logs nxframework-router-app`, fix the cause, publish or re-install |
| Request access always says requests are unavailable | Turnstile keys missing, no mailbox (`ROUTER_CONTACT_TO` and `EMAIL_USER` empty), or `router-mail` is down | Set the keys, `/install <env>`. `sudo docker logs nxframework-router-mail` says what is missing. |
| Request access says it could not confirm you are a person | The Turnstile widget does not list this apex | Add the hostname to the widget in Cloudflare |
| Visitors get "not available in your country or region" (451) | Their country is in `BLOCK_COUNTRIES` | Intended; to change it, edit the list and `/install <env>` |
| Router stops at start: `[country-block] BLOCK_COUNTRIES has '…'` | A code in the list is not two characters | Fix it in `secrets.env`, `/install <env>` |
| `apps.<domain>/phone` answers 404 | No `phone.apk` in the `apps-downloads` volume | Copy it in (the app's README (`kits/phone-kit/android/README.md`)) |
| `apps.<domain>` answers 503 "address unavailable" or a certificate warning | `APPS_DOWNLOADS` is not `on`, or the certificate was issued before it was | Set it, `/install <env>` |
| Router stops at start: `17-apps-gate: APPS_DOWNLOADS must be on, off or empty` | A typo in the value | Fix it in `secrets.env`, `/install <env>` |
| `security.txt` is missing (404) | The running image predates it | Publish the router |
| `security.txt` shows the support address, not the security one | `business.securityEmail` is empty | Set it in `legal.json`, publish |
| A legal page shows "template, not reviewed" | `reviewed` is `false` in `legal.json` | Set it to `true` once counsel has approved the pages (an address is required) |
| `s3.<domain>` answers 502 | No built-in object store on this box (beta and production) | Nothing: no one uses `s3.` there |
| A change to `router/` does not show on the site | The running image is older than the change | Publish it; `/install` warns when an image is STALE ([user guide, chapter 11](user-guide-11-put-it-on-a-server.md#install-again-or-change-settings)) |

## More detail

- Setup steps in the user guide: [Your domain, Cloudflare and email](user-guide-4-connect-outside-services.md#your-domain-cloudflare-and-email),
  [Compliance](user-guide-4-connect-outside-services.md#compliance), [Install again, or change settings](user-guide-11-put-it-on-a-server.md#install-again-or-change-settings).
- Cloudflare click by click: [reference/CLOUDFLARE_SETUP.md](reference/CLOUDFLARE_SETUP.md).
- The rules for legal pages: knowledge/legal-and-privacy.md.
- Maintainer docs: overview (`router/_my_stuff/generated_docs/README.md`),
  operations and troubleshooting (`router/_my_stuff/generated_docs/operations.md`),
  nginx (`router/_my_stuff/generated_docs/modules/nginx.md`),
  Request access (`router/_my_stuff/generated_docs/modules/router-mail.md`),
  legal pages (`router/_my_stuff/generated_docs/modules/legal.md`).
- Working on the router with Claude: router/CLAUDE.md.
