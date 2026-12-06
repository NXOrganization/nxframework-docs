# Upgrade notes

Framework changes that your project's **own code** may have to follow: a value your product or
module read that the framework no longer gives it, a contract that changed shape. Everything
else a framework update brings needs nothing from you beyond `/framework-update` and the install
it names.

`/framework-update` shows the entries an update adds, both in its plan (before anything changes)
and in its final report. Newest first. Each entry says who is affected, what to change and how to
check it.

## 2026-12-06 — A registered module's Cerberus entity comes from `platform.json` (Stage 39a1)

- **Who:** a project that registers a module's Cerberus entity by hand in `install.bat` (a recorded
  local change), and any `platform.json` that already carries a `cerberusEntity` block (it used to be
  checked as an object and ignored).
- **What changed:** `"cerberusEntity": { "receiver": "<path>", "tenants": true|false }` is now acted on.
  The installer registers entity `<key>` (role `standalone`, `outboundUrl`
  `http://<key>-app:<port><receiver>`) with no secret, and adds the module's two pairs with `cerberus`.
  Cerberus delivers its events signed with nx-hmac v2 only: `X-NX-Key` and `X-NX-Signature`, with **no
  `X-Accounting-Signature`**. Any other key inside the block (or a block without `receiver`) now stops
  the install.
- **Do:** put the block in the module's `platform.json`, then take the hand-written registration out of
  `install.bat` (and any `CRB_<KEY>_*` secrets). Check that the module's receiver verifies nx-hmac v2 as
  callee `<key>`, caller `cerberus` (`kits/service-kit`), not the legacy header. Then `/install`.
- **Check:** the install log says `Cerberus entity '<key>' registered (money-events → http://<key>-app:…)`;
  Cerberus's console overview shows the module's outbound column ✓; `/framework-update drift` no longer
  lists `install.bat` for it.

## 2026-12-06 — An app's own error answer reaches the browser; module mail (Stage 40)

- **Who:** an app (the product, Support, Cerberus or a registered module) that answers 502, 503 or
  504 itself and counted on the router to show its maintenance page instead; and a registered module
  that sends mail with settings of its own (`<KEY>_SMTP_*`, a file spool in production).
- **What changed:** the router shows the maintenance page only when it cannot reach the app (the
  name does not resolve, the connection is refused, it times out). Anything the app answers, its own
  503 included, now reaches the browser with its body and `Content-Type`. A module with
  `"mail": true` in its `platform.json` gets the platform's `EMAIL_*` block (Mailpit with the local CA
  on this machine; on a server the direct mailbox, or its own mail-smtp login when `MAIL_SMTP_APPS`
  names it).
- **Do:** an app that wants the maintenance look while it starts up answers with a page of its own
  (or lets the request fail to connect). A module that mails: add `"mail": true`, read `EMAIL_*` as
  `Support/server/auth/mailer.js` does (with `EMAIL_TLS_CA_B64` as an extra CA for SMTP only), drop
  its own SMTP settings and any production file spool, then `/install`.
- **Check:** a JSON 503 from the app shows as JSON in the browser's network panel; on a local install
  the module's setup mail arrives in Mailpit (`http://localhost:8025`).

## 2026-12-06 — The product signs in to its database as `product-app` (Stage 38c)

- **Who:** product code that builds its own MongoDB connection string from `PRODUCT_DB_PASSWORD`,
  or reads that key for any other reason. A product that connects with `MONGO_URL` (what the
  scaffold does) needs nothing.
- **What changed:** the product's app now signs in as its own application user `product-app`
  (role `nx_app`: read, write, create and drop databases, never users, roles or the server).
  `MONGO_URL` carries that user. `PRODUCT_DB_PASSWORD` (the root user `product`) and the new
  `PRODUCT_DB_APP_PASSWORD` no longer reach the product's env file: they live in the product
  stack's `.db.env` (0600), which only the container start reads.
- **Do:** connect with `MONGO_URL` only. Then run one full `/install` per environment: it mints
  `PRODUCT_DB_APP_PASSWORD`, writes `.db.env` and the new compose file, and the database creates
  `product-app` at its next start (an existing volume keeps its data). `/install reconfig product`
  refuses until that install has run, and says so.
- **Check:** `grep -rn PRODUCT_DB_PASSWORD <product folder>` finds nothing in your code.

## 2026-12-06 — A MongoDB module signs in as its own user (Stage 38a)

- **Who:** a registered module with `"database": "mongo"` whose code reads `DB_PASSWORD` (the
  root password) from its env file.
- **What changed:** the module's app signs in as the user `<key>` (role `nx_app`) through
  `MONGO_URL`. `DB_PASSWORD` and `DB_APP_PASSWORD` sit in the stack's `.db.env`, for the database
  container only.
- **Do:** connect with `MONGO_URL` only, then one full `/install`.
- **Check:** `grep -rn DB_PASSWORD <module folder>` finds only the db service in
  `deploy/compose.yaml` (`${DB_PASSWORD}`, `${DB_APP_PASSWORD}`).
