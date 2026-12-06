# Upgrade notes

Framework changes that your project's **own code** may have to follow: a value your product or
module read that the framework no longer gives it, a contract that changed shape. Everything
else a framework update brings needs nothing from you beyond `/framework-update` and the install
it names.

`/framework-update` shows the entries an update adds, both in its plan (before anything changes)
and in its final report. Newest first. Each entry says who is affected, what to change and how to
check it.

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
