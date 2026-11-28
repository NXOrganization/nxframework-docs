# Stores — build plan

> **Worked example, kept as written.** This is the build plan `/new-module` produced for the Stores product (in the project: `Stores/PLAYBOOK.md`), planning only, no code. It was recorded on 2026-11-26 on
> NECSales, a test project made from the framework to try the whole process (clone →
> `/use-framework` → `/install` → `/new-module`) with the spec of
> [USER_GUIDE.md §3.5](../../USER_GUIDE.md#35-example). Paths are shortened to `<root>` (the
> project folder) and a personal name is left out; nothing else was changed.
>
> **Since then** the framework took in the session's findings (§6 of
> [SESSION_RECORD.md](SESSION_RECORD.md)):
> - the local engine is Docker Engine inside WSL 2, or Docker Desktop when its WSL integration
>   answers;
> - `/use-framework` items 1–7 are fixed, and the product folder is now always `Product`
>   (this project renamed it `Stores`);
> - `/new-module` fills the product slot from `Product/`, and the spec's `name:` is only the
>   display name;
> - the product slot now comes with its own MongoDB (`product-db`), the database the rules are
>   written for. This plan chose PostgreSQL, which would now be a stated deviation;
> - the maintainer guide ships with every project.
>
> The product-specific rules this plan needed (store scope, the storefront, payments, hardware,
> Portuguese fiscal law) stay with the product: see
> [FROM_DRAFT_TO_SPEC.md](FROM_DRAFT_TO_SPEC.md) §7.

**Status:** plan only. No code, folders, registration edits or deploy have been made for this
module. Written 2026-11-26 from [functionality.txt](functionality.txt) and the platform rules in
[../knowledge/](../../../knowledge/INDEX.md), following the `/new-module` procedure up to (not
including) its build step. Revised the same day with the owner's answers (§3).

**How to use it:** confirm the items still open in §3.2, then work the phases in §6 in order.
Each phase ends with the checks in §8 for the rules it touched. When a rule and this playbook
disagree, the rule wins (or the deviation is stated in the module's `CLAUDE.md`, as listed in
§3.3); fix this file.

---

## 1. What the product is

A multi-tenant point-of-sale system for grocery chains, served at `app.necsales.com` (alpha:
`app.necsales.localhost`), with a public shopper portal at `online.necsales.com` (alpha:
`online.necsales.localhost`).

- **Tenant** = a grocery **brand**. A brand has many **stores**; a store has many **registers**.
- **Corporate** (the brand) sees every store from a brand-wide dashboard. **Store** roles see
  only their store.
- **Store operations:** receiving, restocking, stock adjustments and transfers, counts; register
  sales, refunds and voids; shift close-out; delivery picking and dispatch.
- **Brand management:** daily, weekly and monthly sales and stock per store.
- **Storefront:** shoppers check availability and buy online, with delivery slots.
- **Grocery specifics:** PLUs and barcodes, weighed items, promotions, loyalty.

| Option | Value | Source |
|---|---|---|
| archetype | `app` (full app, UI + API) | spec |
| shell | `sidebar`: role-split operational work, one page at a time, deep-linkable | spec |
| PHI | no, so the HIPAA/CMIA build gate is off | spec |
| billing | per-seat (graduated), read-only-degrade gate | spec; gate posture is the platform default |
| documents | none | spec |
| companion | `payments`, a new headless module Stores calls for payments (Viva.com) and, later, certified fiscal documents. Built before SAL with its own `/new-module`. | owner, O10 |
| languages | staff UI: en, pt; storefront: en, pt, es | spec |
| database | **PostgreSQL** (`product-db`) | owner, §3.1 |

## 2. Identity and layout

The module fills the platform's **existing product slot**, which the framework ships ready for it.
That slot is named `product` everywhere except the folder; the plan keeps that name (renaming
it to `stores` would touch every list below for no gain).

| Item | Value |
|---|---|
| Folder | `<root>\Stores` (`PRODUCT_FOLDER=Stores`) |
| Repo layout | one repo: the folder `Stores` in `github.com/necsales/necsales` (**provisional**, see root `TO_DO.md`). No new repo, no `git init`, no remote. |
| System key / container | `product` / `product-app:3000` |
| Database | `product-db` (`postgres:16-alpine`, the same image as `cerberus-db`) |
| Image | `ghcr.io/necsales/product` (`git-<sha>`, `:alpha`; never `:latest`) |
| Staff origin | `https://app.necsales.com` (router vhost `app.`, already present) |
| Storefront origin | `https://online.necsales.com` (new vhost, Phase 6 SHOP) |
| Billing entity | `product` in Cerberus (already registered by the installer), role `standalone` |
| S3 bucket | `product` (already in `STORAGE_BUCKETS`) |
| Service-auth pairs | `NXS_PRODUCT__SUPPORT`, `NXS_PRODUCT__CERBERUS`, `NXS_CERBERUS__PRODUCT`, `NXS_SUPPORT__PRODUCT` (already minted) |
| Cerberus channel secrets | `CRB_PRODUCT_INBOUND_SECRET` / `CRB_PRODUCT_OUTBOUND_SECRET` (already minted) |
| Support autofix row | `product` row in `Support/server/systems.js` (`subdir: "Stores"`, `monitor: false`) |
| Desktop shortcut | `Stores.lnk` → `Code.exe "<root>\Stores"` (made in Phase 1) |

### Canonical siblings

| Role | Sibling | Use |
|---|---|---|
| `<full>` | none | The spine is written from the rules: "not ported — written from the contract" in `PROJECT_OVERVIEW.md`. |
| `<sidebar>` | none | The shell is built from `knowledge/ui-shell.md` *Sidebar shell*. |
| `<runtime>` | none | `nx.call` is written from the contract. |
| `<billing>` | **Cerberus** (`http://cerberus-app:3000` in-cluster) | Billing client, events, lockout. Its API: `Cerberus/_my_stuff/generated_docs/`. Also the model for a Postgres-backed Node service. |
| Support | **Support** | Error intake. Port `Support/server/auth/localBypass.js` (local sign-in code). |

Kits copied byte for byte: `ui-kit/` (popups, assist button, help) and `service-kit/nx-hmac.cjs`.

---

## 3. Decisions

### 3.1 Settled by the owner (2026-11-26)

**D1 — Platform name:** `product` (system key, image, container, entity, secret prefix); the
folder and display name are `Stores`.

**D2 — Store scope: yes.** Store-owned data carries `store_id`. A server-side store scope is
AND-ed into every query for store roles, before sort and limit. Corporate roles see every store.
A Manager administers users of their own store only. Written up as the new rule
`knowledge/store-scope.md` (Phase 0), with:
- the scope predicate (class ≠ `corporate` ⇒ store-scoped);
- `assigned_store` on the user record;
- the tests: out-of-scope rows seeded ahead of in-scope ones; no cross-store reads, counts or
  writes; Manager user admin limited to the own store.

**D3 — Storefront: build the staff app first**, and write `knowledge/storefront.md` before SHOP.
The storefront lives at **`online.<domain>`**:
- alpha: `online.necsales.localhost`, covered by the local wildcard certificate;
- production: `online.necsales.com`, a new router vhost, an `online` entry in `CERT_SANS`, and
  an `A`/wildcard DNS record.

The storefront rule decides:
- **Which brand:** a path `online.<domain>/<brand>`, or a per-brand subdomain.
- **Shopper identity:** guest checkout or shopper accounts. Shopper sign-in is not the staff
  sign-in path; it needs its own rule.
- **Payments:** a processor's hosted checkout plus card terminals at the registers, keeping card
  data out of the platform. This is separate from Cerberus tenant billing.
- **Personal data:** loyalty and delivery addresses are PII, scrubbed on every egress.

**D4 — Roles and landing pages (replaces Staff).** Seven roles; see §4. Who lands where:
- corporate roles → the **brand dashboard**;
- managers → the **store dashboard**;
- cashiers → the **POS screen**;
- stock associates → the **stocking scheduler**;
- drivers → the **delivery schedule**.

**D5 — Where each kind of work is reached (resolves the kindex question).**
- **Search** (kindex: shelf items) is a **store-level** tool, in the menu for Manager and Stock
  associate. The POS item lookup uses the same kindex endpoints.
- **Sales** are reached from the **dashboard**: sales widgets, then their lists and reports.
- **Shifts** are store-level, reached from the **store dashboard**.
- **Deliveries** are reached from the **store dashboard** by managers, and from the **stocking
  scheduler** (picking jobs) by stock associates. Drivers land on their own schedule.

So kindex holds **shelf items only** (type `INV`). Sales, shifts, jobs and deliveries are their
own surfaces with their own lists (§3.3).

**D6 — Drivers:** a `Driver` role, landing on the delivery schedule (part of D4).

**O1 — Storefront domain: `online.necsales.*`** (alpha `online.necsales.localhost`,
production `online.necsales.com`). No second domain.

**O2 — Cashier help calls use the notification logic, not the relay.** The Cashier role has
`relay: no`. The POS screen has a **Call stock help** action with a reason picker (price check,
restock, spill, carry-out). It posts to the product's own route, never sending its own text or
recipients. The server then calls `notify()` with a new kind, `stock_help`, declared in
`library/notificationKinds.js`, which:
- goes to the **on-shift stock associates of the cashier's store**, with the Manager as fallback
  when none is on shift;
- is **mandatory** (can't be turned off);
- carries server-written, minimum-necessary text (register, aisle or item, reason) and a
  structured link to the item or register;
- is **urgent**: it escalates through the server sweep to the store Manager when nobody
  acknowledges it in time (delay to set, default 2 minutes), and closes as a group once one stock
  associate acknowledges it.

This keeps every assist-button rule as written: users send messages only, recipients are
same-tenant users, and urgent items escalate on the server, never on a browser timer.

**D9 — Product database: PostgreSQL**, its own container `product-db`, not shared with
Cerberus. See §5 for how the rules' storage terms map onto Postgres, and Phase 1 for the
installer work.

**O3 — Voids:** Manager and above void **by rank**. `canVoid` lets a Manager grant voids to
a trusted cashier. It is privileged: never a self-grant, granted with a TOTP step-up, audited.
Every void records who, when, which sale and a reason.

**O4 — Tax and receipts:** brand-level defaults in tenant settings (`tax`, `receipts`), with an
optional **per-store override** on the store record (STR). The POS resolves store → brand, on
the server.

**O6 — Seat basis:** a seat is an **active user** (login enabled), counted per brand. The
graduated per-seat bands are `system` fields; `limits` (stores allowed, registers per store) is
set by the platform owner to match the plan.

**O7 — PCI DSS:** card data never touches the platform:
- card terminals for in-store payments, and a processor-hosted checkout for online payments;
- the platform stores only the processor's tokens and references, plus the last four digits and
  card brand for receipts;
- target scope: PCI SAQ A (online) and the processor's P2PE terminal programme (in store);
- add a compliance line to the root `TO_DO.md` when SAL/SHOP start. `compliance` stays `[]`,
  since PCI isn't one of the platform's regimes.

**O8 — Corporate search:** not in the corporate menu. Corporate roles drill into a store from
the brand dashboard.

**O5 — Register hardware and offline operation: suggestions (to confirm before SAL).** The POS
is a web page under the app's CSP (`connect-src 'self'`, no inline script), so the browser can't
talk to devices on the store network directly. Each suggestion below respects that.

| Device | Suggestion | How the browser reaches it | Notes |
|---|---|---|---|
| **Register terminal** | A Windows 11 or ChromeOS all-in-one touchscreen (or an Android tablet) running **Chrome or Edge in kiosk mode** | — | One browser profile per register. Kiosk mode locks the screen to `app.<domain>/app/#/pos`. |
| **Register pairing** | A Manager pairs each device with a register through a one-time code from the store page | An HttpOnly, signed **device cookie** naming the store + register | The cashier signs in as themselves; the register comes from the device, not from the user record. That keeps "register" on the user record as a default only. |
| **Barcode scanner** | A USB or Bluetooth **HID (keyboard-wedge)** 1D/2D imager (e.g. Zebra DS2208, Honeywell Voyager 1470g) | It types like a keyboard. Configure a prefix and suffix (e.g. `F12` … `Enter`) so the POS tells scans from typing. | No driver, no device API. Reads UPC/EAN, GS1 DataBar (produce) and QR. |
| **Scale (weighed items)** | Recommended path: **price-embedded barcodes** (GS1 prefix `2`: PLU + weight or price) printed by the deli and produce label scales; the POS decodes them. Live scale at the register: a scanner-scale (e.g. Datalogic Magellan 9300i) or a POS scale over USB/serial | Price-embedded labels need nothing. A live scale needs the **Web Serial API** (Chrome/Edge only, user-granted once per device), or a small local bridge. | The weight must come from a **legal-for-trade** certified scale (NTEP in the US, INMETRO in Brazil, IPQ in Portugal), never typed by the cashier. Start with labels; add live scales as a second step. |
| **Receipt printer** | 80 mm **ESC/POS thermal** printer (e.g. Epson TM-m30III, Star TSP143IV) with its OS driver | The browser prints a receipt page styled for 80 mm. Chrome's `--kiosk-printing` prints silently to the default printer. | No direct network calls to the printer, so CSP holds. Vendor web-print SDKs (Epson ePOS, Star WebPRNT) would need a CSP exception and are not recommended. |
| **Cash drawer** | Drawer cabled to the receipt printer's **drawer-kick (RJ-12) port** | The printer driver's "open drawer on print" setting fires it on cash receipts | No software integration. A "No sale" open is a printed slip, audited. |
| **Card terminal** | A processor's **cloud-connected smart terminal** (the "server-driven" model, e.g. Adyen or Square Terminal API) | The server tells the terminal to collect an amount; the browser shows the status | Card data stays inside the terminal (P2PE). See O10 for where the processor integration lives. |
| **Customer display** | Optional: a second screen showing the running basket | A second kiosk window on `#/pos-display` fed by the same sale (server push) | Later. |
| **Stock associates** | Android **mobile computers** with a built-in scanner (e.g. Zebra TC22) running Chrome | The stocking scheduler and receiving pages are mobile-first; the scanner is keyboard-wedge as above | Shelf-label printing (ZPL label printers) can follow with INV. |
| **Drivers** | Their own phones, in the browser | The delivery schedule is mobile-first; proof of delivery is a photo to S3 | No app install. |

Offline operation, in two steps:
- **Step 1 (first SAL release): online-only, made resilient.**
  - The POS detects lost connectivity at once and shows a clear "Register offline — sales
    paused" state. It never half-saves a sale: every sale carries an idempotency key, so a
    retry can't duplicate it.
  - Operational mitigation: a secondary internet link per store (e.g. LTE failover on the
    router).
  - Cards follow the terminal's own rules.
- **Step 2 (later): an offline queue for cash sales.**
  - A service worker (allowed under `script-src 'self'`) keeps the POS screen and the price
    file cached, and queues each cash sale in IndexedDB with its idempotency key and the
    register's signed device identity.
  - On reconnect the queue replays in order. The server accepts each sale once, reconciles
    stock (`on_hand` may go negative), and flags negatives in **Needs attention**.
  - Card payments offline only if the chosen processor offers store-and-forward with a cap, and
    then only up to that cap.
  - A queued sale is never shown as completed in reports until the server accepts it.

### 3.2 Still open

| # | Question | Recommendation | Needed by |
|---|---|---|---|
| O5 | Confirm the hardware and offline suggestions above | as suggested; start with price-embedded labels and online-only | SAL |

Settled by the owner (2026-11-26):
- **O10 — Viva.com** for in-store and online payments, behind a processor-agnostic payments port.
  The processor code lives in a new headless **`payments`** companion module (§3.4).
- **O11 — Training mode for the demo.** Every document is printed "Modo de formação — não é
  documento fiscal" and never reported. A certified invoicing provider's API goes in before any
  real trading, through the same `payments` module.

### 3.4 Portugal (O9 — settled: the demo and first market is Portugal)

**Locale and money.**
- Staff UI `pt-PT` (European Portuguese, not pt-BR) and `en`; storefront `pt-PT`, `en`, `es`.
- Currency EUR, integer cents on the wire. Dates `dd/mm/aaaa`, time zone `Europe/Lisbon`.

**IVA (VAT).** Rates on the mainland are 23 % (normal), 13 % (intermediate) and 6 % (reduced,
which covers most basic foods); the Azores and Madeira have lower rates of their own. These are
the `tax` settings' categories (O4), with a per-store override for stores on the islands. Prices
are shown IVA-inclusive (the `tax-inclusive pricing` setting on), and receipts break IVA down by
rate.

**Fiscal law for POS software (the AT, Autoridade Tributária).** Invoicing and POS software
used commercially in Portugal must meet these:
- **Certified by the AT.** Uncertified software may not issue invoices or receipts for real
  trading.
- **Document types and series:** *fatura simplificada* (the usual till receipt), *fatura*
  (when the shopper asks for one with their NIF), *fatura-recibo*, *nota de crédito* (refunds),
  each in its own series. Series are registered with the AT, which returns a validation code.
- **ATCUD:** a unique document code (series validation code + sequence number) printed on every
  document.
- **QR code** on every document, in the AT's specified format.
- **Signed hash chain:** each document is signed (RSA) and linked to the previous document of
  its series; 4 characters of the hash are printed. Documents can't be edited or deleted, only
  corrected by a credit note.
- **Customer NIF** is optional on a simplified invoice. The POS asks "Contribuinte?" and
  validates the number's check digit.
- **SAF-T (PT)** XML export, and reporting invoices to the AT (e-Fatura) by the legal deadline.

Two ways to meet it:
- **A certified invoicing provider's API.** The POS sends each sale; the provider issues the
  fiscal document (ATCUD, QR, hash) and handles AT reporting. Examples with APIs: InvoiceXpress,
  Moloni, Vendus. This is the fastest path to legal trading. Its credentials are write-only
  tenant secrets in the `payments` module or its own small module.
- **Certifying Stores itself with the AT.** This takes months, and every release stays bound to
  the certified rules. It only pays off at scale.

For the demo (O11): a **training mode** per store, where every document is printed "Modo de
formação — não é documento fiscal" and is never reported. Switch to the provider before any
real trading.

**Scales.** Weighing instruments used for sale must be approved under Portuguese legal
metrology (IPQ). Price-embedded labels from approved scales keep the POS out of scope (O5).

**Payment methods shoppers expect.**
- Cards on the national **Multibanco (MB)** network and Visa/Mastercard.
- **MB WAY**, the dominant mobile wallet: in store by NFC or QR, online by phone number.
- **Multibanco references** online (pay later at an ATM or by home banking).
- Apple Pay and Google Pay.

**Processors (O10).**

| Processor | In store (terminals) | Online (storefront) | Fit |
|---|---|---|---|
| **Viva.com** (recommended) | Terminals and **tap-on-phone** (the Viva Terminal app on Android). Direct connection to Multibanco, so it takes MB cards, MB WAY (NFC, and QR on Android) and cards. Cloud terminal API. | Cards, MB WAY, wallets | One provider for both channels, a direct MB connection, and an Android phone as the demo terminal (no hardware to buy). |
| **Adyen** | Terminal API on its own PCI terminals; MB WAY (phone number entered on the terminal), Multibanco, cards | Cards, MB WAY, Multibanco, wallets | Strong, but onboarding is aimed at large merchants. A good later option for big chains. |
| **Stripe** | Terminal takes cards and contactless wallets; its docs list MB WAY as online only | Cards, MB WAY, Multibanco, wallets | Fine for the storefront, but weak for a Portuguese till without MB WAY in store. |
| **SIBS Pay / easypay / ifthenpay / Eupago** (Portuguese PSPs) | Not an in-store terminal API (a bank's SIBS terminal stays standalone) | MB WAY, Multibanco references, cards, wallets | Good, cheap storefront options. The till would then need a second provider. |

Recommendation:
- **Viva.com for both channels**, behind the processor-agnostic payments port. Its code lives in
  a separate headless **`payments`** module, so Stores holds no processor SDK or keys. Each
  brand's Viva merchant credentials are write-only tenant secrets there.
- For the demo, an Android phone running the Viva Terminal app is the card terminal.
- Confirm Viva's current cloud-terminal API, sandbox access and fees directly with Viva before
  SAL; the comparison above is from public material.

### 3.3 Stated deviations from the rules (go into the module's `CLAUDE.md`)

- **kindex = shelf items only.** search-kindex says every dataset record has a kindex row. Here,
  sales, shifts, jobs and deliveries are reached from the dashboard and schedulers, not from
  search. Their lists still follow kindex's query rules: anchored tokens, scope before limit,
  bounds, a 5 s limit, audited reads. They never get a second free-text search over records.
- **Storage engine is PostgreSQL** where the rules use document-store terms (§5 mapping).
- **Store scope** (D2) is an extra scope dimension beyond tenancy; it lives in its own rule.

---

## 4. The spec as the rules will read it

### Roles

Ranks govern **management and user administration** only. The three store functions (Cashier,
Stock associate, Driver) share a rank and are told apart by **class**, so a cashier never inherits
a driver's rights. Every functional surface is gated with `classOf(role)` (plus
`atLeast(role,'Manager')` where a manager may also use it), never by rank alone.

| Role | Rank | Class | Scope | Read-only | Users: add / edit / remove | Sees / does | Lands on |
|---|---|---|---|---|---|---|---|
| Owner | 6 | corporate | brand | no | any / any / any | everything, every store; tenant settings | Brand dashboard |
| Executive | 5 | corporate | brand | no | below (Manager, Cashier, Stock associate, Driver, Auditor) | reports, stores, settings, every store | Brand dashboard |
| Manager | 4 | manager | store | no | Cashier, Stock associate, Driver (own store) | its store: sales, shifts, deliveries, inventory, search | Store dashboard |
| Cashier | 2 | cashier | store | no | none | its register: sales, refunds up to its limit, its own shift close-out; Call stock help (O2) | POS screen |
| Stock associate | 2 | stock | store | no | none | its store: receiving, restocking, counts, transfers, delivery picking, search | Stocking scheduler |
| Driver | 2 | driver | store | no | none | its store's deliveries assigned to it | Delivery schedule |
| Auditor | 1 | corporate | brand | **yes** | none | brand dashboard and reports, read only | Brand dashboard |

- **Permission:** `canVoid` · Void sales · void a completed sale · granted by Manager and above
  (privileged, O3).
- **User section:** `register` on tab Store: assigned store (every store role), register and
  refund limit (Cashier). A `2xxx` code.
- **Bounds the role module enforces:** only an Owner acts on an Owner; never above one's own rank;
  never oneself; never the last Owner; a Manager only within their own store (D2).

### Surfaces and the menu (sidebar)

| Surface (view) | Feature | Owner / Executive | Auditor | Manager | Cashier | Stock assoc. | Driver |
|---|---|---|---|---|---|---|---|
| `dashboard`, brand-wide | base + RPT | ✓ (land) | ✓ read-only (land) | — | — | — | — |
| `dashboard`, store-wide | base + SAL/DLV | drill-down | drill-down, read-only | ✓ (land) | — | — | — |
| `search` (shelf items) | base + INV | — (O8) | — | ✓ | item lookup inside POS | ✓ | — |
| `pos` (POS screen + my shift) | SAL | — | — | ✓ | ✓ (land) | — | — |
| `shifts` (store) | SAL | via dashboard | via dashboard | via dashboard | own close-out in POS | — | — |
| `jobs` (stocking scheduler) | JOB | — | — | ✓ (assign) | — | ✓ (land) | — |
| `deliveries` (management) | DLV | via dashboard | — | via dashboard | — | picking via `jobs` | — |
| `delivery_schedule` | DLV | — | — | ✓ | — | — | ✓ (land) |
| `reports` | RPT | ✓ | ✓ | own store | — | — | — |
| `stores` (stores and registers) | STR | ✓ | read-only | own store, read-only | — | — | — |
| `object_site` (tenant settings) | base | ✓ | — | — | — | — | — |
| `object_user` (users) | base | ✓ | — | own store | own record | own record | own record |

Until a feature exists, its landing surface falls back to search, then to the user's own record
(dashboard rule). The `delivery` switch hides `deliveries`, `delivery_schedule`, picking jobs and
the deliveries widget, and their routes answer 403 `function_disabled`.

### Record (kindex)

- **noun:** shelf item / shelf items. **title:** name, size (the default sort). **subject:** none.
  **key date:** none. **assigned:** no.
- **One entry = one item at one store** (the `store` field). The brand **catalogue item** (PLU,
  barcode, price, tax category, weighed flag, reorder level) lives in INV, and shelf items point
  to it.

| field | label | type | filter | column | masked |
|---|---|---|---|---|---|
| sku | SKU | text | yes | yes | no |
| barcode | Barcode | text | yes | yes | no |
| category | Category | enum (list to define) | yes | yes | no |
| store | Store | enum (the brand's stores, from STR) | yes | yes | no |
| on_hand | On hand | number | no | yes | no |

The base fields are added automatically: internal id `INV-<random>`, external id, type, status,
workflow status. `on_hand` is derived from stock movements, never typed in. For store roles, the
store scope (D2) makes the `store` filter redundant: they only ever see their own store.

### Dashboard widgets (one dashboard, two scopes)

| Widget | Shows | Roles | Switch |
|---|---|---|---|
| sales | sales and refunds today / this week / this month; per store (brand) or per register (store) | Owner, Executive, Auditor, Manager | — |
| low stock | items below their reorder level; a count per store for the brand | Owner, Executive, Manager | — |
| shifts | open shifts and close-outs; opens the store's shift page | Manager | — |
| deliveries | today's delivery slots and their status; opens delivery management | Manager | `delivery` |

- Plus the base **Needs attention** strip. **My shelf items** shows the store's most recently
  changed shelf items, since `assigned: no`.
- On the brand dashboard each per-store row drills into that store's dashboard: read-only for the
  Auditor, and still subject to corporate rights.
- The Cashier's "my shift" moves into the POS screen, because cashiers don't land on the dashboard.
- Counts come from server aggregates with the same scope as their lists.

### Tenant settings (beyond the base sections)

| Section | Tab | Fields | Who sets |
|---|---|---|---|
| receipts | Store | receipt header, footer, logo (brand default, O4) | tenant |
| tax | Store | tax rates by category, tax-inclusive pricing (brand default, O4) | tenant |
| limits | Store | stores allowed, registers per store | **system** |

- **Switches:** `storefront` (the public portal and its settings) and `delivery` (picking,
  dispatch, the driver schedule).
- Codes are permanent `1xxx` numbers, published in `_my_stuff/documentation/SECTION_CODES.md`.
- The receipt logo is stored in S3.

### Feature backlog (in build order)

| # | Feature | Code | Purpose | Depends on |
|---|---|---|---|---|
| 1 | stores | STR | stores and registers per brand; per-store tax and receipt overrides | spine, D2, O4 |
| 2 | inventory | INV | catalogue items, shelf items, receiving, adjustments, transfers, counts | STR |
| 3 | jobs | JOB | stocking scheduler: receiving, restocking, count and picking jobs, assigned to stock associates | INV |
| 4 | sales | SAL | POS screen (sales, refunds, voids, my shift), shift close-out, store shift page, register pairing, Portuguese fiscal documents (training mode first) | INV, O5, O10, O11 |
| 5 | reports | RPT | brand and store sales and stock dashboards and reports | SAL, INV |
| 6 | storefront | SHOP | public catalogue, availability, checkout at `online.<domain>` | INV, storefront rule, O10 |
| 7 | delivery | DLV | delivery slots, management (managers), picking (JOB), delivery schedule (drivers) | SHOP, JOB |

---

## 5. The rules that apply (17), in knowledge-base order

These are not applied: `document-tools`, `pdf-forms`, `word-processing` (documents: none);
`headless-service` (an app; it applies to the `payments` module instead).

**`companion-pair` applies from SAL onward:**
- Stores calls `payments` over HTTP, signed with new pair secrets `NXS_PRODUCT__PAYMENTS` and
  `NXS_PAYMENTS__PRODUCT` (payment results are signed responses);
- `payments` reports to Support;
- the contract (create payment, terminal status, refund, fiscal document) is written into both
  modules' `CLAUDE.md`.

New rules to write: `store-scope` (Phase 0), `storefront` (before SHOP).

### Mapping the rules' storage terms onto PostgreSQL

| Rule term | In Stores |
|---|---|
| system DB (`DB_NAME`), `_`-prefixed collections | database `product` in `product-db`: users, sites, audit, nonces, notifications |
| database per tenant, `req.resolveDb` | **one Postgres database per brand** (`product_t_<slug>`), created by `site_create` and dropped by `teardownSite` after the audit rows are kept; `req.resolveDb` returns that tenant's connection pool, from the signed session only |
| model `save` / `findOneAndUpdate` hooks | one data-access layer per table; every writer goes through it (no raw `INSERT`/`UPDATE` elsewhere) |
| uppercase shadow fields `<field>_` | generated columns `upper(<field>)`, each with a b-tree `text_pattern_ops` index; compound index on the default sort `(name_u, size_u)` |
| anchored regex `^t1.*t2` | `LIKE 'T1%T2%'` with the tokens escaped (`%`, `_`, `\`), using the pattern index; always parameterised, never string-built |
| `select: false` masked shadows | not selected by any default query (no masked fields today) |
| 5-second query limit | `SET LOCAL statement_timeout = '5s'` per search transaction; a timeout answers 503 |
| unique internal id with partial filter | `UNIQUE` on `internal_id` |
| nonce store with a TTL index | a `nonces` table with `expires_at`, swept on a timer |
| migrations | versioned SQL migrations applied at boot to the system DB and every tenant DB (fail closed: a tenant whose migration fails is not served) |

### Rule by rule

| # | Rule | What it means for Stores |
|---|---|---|
| 1 | [module-structure](../../../knowledge/module-structure.md) | `_my_stuff/{development,plans,documentation}` with this playbook moved to `_my_stuff/plans/` once building starts; `.dockerignore` excludes `_my_stuff` and `PLAYBOOK.md`; handoffs only in `<root>\_handoffs\`; `PROJECT_OVERVIEW.md`; `CLAUDE.md` carrying every rule's lines + §3.3 deviations. |
| 2 | [build-and-deploy](../../../knowledge/build-and-deploy.md) | Dockerfile with a `deps` stage; `compose.yml` (`image: ghcr.io/necsales/product:build`, plus a local Postgres for development); no `compose.prod.yaml`; `NX_COMMIT`/`NX_BUILT_AT` last; `/health` with `build` (and a DB check); `build-info.js` + `cc-build.js` footer with no literal date. |
| 3 | [base-shell](../../../knowledge/base-shell.md) | The spine only, with the exact CSP (`script-src 'self'`, no inline scripts or handlers). No datasets in the base build, no product integrations until their feature (payments, scales, printers). Non-PHI. Billing spine included. |
| 4 | [ui-shell](../../../knowledge/ui-shell.md) | **Sidebar:** `ui/app/index.html` (`<aside>` + `<main>`), `cc-router.js` hash routes, `nx.views` modules, `cc-menu.js` rows from the surfaces table (§4), save-before-leave + `beforeunload` warning, `nx.call`. Login lands on each role's page (D4), with incomplete site/user first. No desk code. The storefront is a separate front end (storefront rule). |
| 5 | [sign-in](../../../knowledge/sign-in.md) | Staff: login + TOTP (fixed label), setup email with QR, neutral probe answers, legal pages, `localBypass.js` checked first (`999999` only on `*.localhost` with `LOCAL_TOTP_BYPASS=1`). Shoppers are out of scope (storefront rule). |
| 6 | [tenancy](../../../knowledge/tenancy.md) | Tenant = brand; system office from `ADMIN_*`; a database per brand (§5 mapping); tenant only from the signed session; platform owner = `email === ADMIN_USER && siteName === DB_NAME`; `site_create` creates the brand DB and Owner with full rollback; `teardownSite` keeps audit. Plus `store-scope` (D2). |
| 7 | [users-and-roles](../../../knowledge/users-and-roles.md) | `cc-roles.js` from §4: ranks, classes (`corporate`, `manager`, `cashier`, `stock`, `driver`), `isReadOnly` (Auditor), `can('canVoid')`; SELF / MANAGER / PLATFORM OWNER allowlists; `requireUserAdmin` + the generated admin matrix (7 × 7 × add/edit/remove + role changes, plus the own-store bound); last-Owner and no-self-admin guards; the `register` section. |
| 8 | [search-kindex](../../../knowledge/search-kindex.md) | `library/kindex_fields.js` (§4); generated upper-case columns + pattern indexes; anchored tokens (100 chars / 8 tokens); scope (tenant ∩ enabled types ∩ store) before limit; bounds; 5 s; audited reads; the six endpoints; one-call create; `ui/search` with its three states. Shelf items only (§3.3). |
| 9 | [dashboard](../../../knowledge/dashboard.md) | Landing per role (D4) with a fallback; one dashboard, brand or store scope by class; base widgets + §4 widgets; one aggregate per count, with the list's scope; no polling; failed loads never zero. |
| 10 | [tenant-settings](../../../knowledge/tenant-settings.md) | `ui/object_site` + `cc-section-codes.js` + `SECTION_CODES.md`; base + receipts/tax/limits; `limits` is `system`; switches `storefront` and `delivery` in `cc-function-switches.js`, enforced server-side; hide-never-remove; cross-tenant edits need a reason + step-up + an audit row; `services/siteSettings.js`. Editors: Owner and user managers (rule). Restrict Manager to view only, since their user rights make them user managers. |
| 11 | [ui-kit](../../../knowledge/ui-kit.md) | Copy the kit byte for byte; never `alert/confirm/prompt`; build to `ui-kit/UI_GUIDELINES.md`. The POS screen follows the same tokens and controls, with large touch targets. |
| 12 | [assist-button](../../../knowledge/assist-button.md) | One bell in the shell, after sign-in; Notifications + Help; `data-help` + `help.js` **in en and pt** for every field and button; `notificationKinds.js` (low stock, job assigned, delivery assigned, shift close-out due, lockout, and the urgent `stock_help` of O2 with its escalation sweep); no relay roles. |
| 17 | [storage](../../../knowledge/storage.md) | `STORAGE_DRIVER=s3`, bucket `product`, overlay model; no user files on disk (receipt logos, item images). |
| 18 | [error-reporting](../../../knowledge/error-reporting.md) | `nx.reportHandled` → `/api/support/report` → Support, signed with `NXS_PRODUCT__SUPPORT`, `from_system:'product'`; `errorScrub.js` on every egress (shopper and loyalty PII included); 5xx and unhandled rejections forwarded; catch markers + `lint:catches`. |
| 19 | [service-auth](../../../knowledge/service-auth.md) | `service-kit/nx-hmac.cjs` (drift test); sign product → Support and product → Cerberus; verify Cerberus → product (`X-Accounting-Signature`, v2 additive); raw body reserved; replay store in Postgres (§5 mapping). |
| 20 | [tenant-billing](../../../knowledge/tenant-billing.md) | Zero Stripe. A fail-soft client to entity `product`; `POST /api/accounting/events` pre-auth, raw body, HMAC; graduated per-seat pricing with a `basis` on every figure (O6); read-only-degrade gate (402 on writes, reads pass, 60 s fail-open cache, billing status + logout always reachable). **The POS must be told plainly when the brand is in read-only degrade**, because sales are writes. `Site` billing fields are `system`; provision on create, close on teardown. |
| 22 | [platform-registration](../../../knowledge/platform-registration.md) | Mostly update in place (§7), plus the database (Phase 1) and the storefront vhost (SHOP). |

---

## 6. Build phases

### Phase 0 — rules and spec
1. Nothing open blocks Phases 1–5. Only O5 (hardware and offline) remains open, and it's needed
   before SAL.
2. Write `knowledge/store-scope.md` and add its row to `knowledge/INDEX.md`.
3. Keep `functionality.txt` the source: the role module and its tests are generated from it.

### Phase 1 — installer: the product database (D9)
In an Installer session, copying the `cerberus-db` pattern in `install.bat`:
- **Container:** a `product-db` service (`postgres:16-alpine`) in the product stack's generated
  compose, with a named volume, `pg_isready` health check, and `product-app` `depends_on` it
  being healthy.
- **Password:** `nx_secret PRODUCT_PG_PASSWORD …` (minted, pinned), with the same password
  reconcile and "DOWN" blocker as Cerberus.
- **The `product-db` user** may create databases (one per brand), but is not a superuser.
- **Env:** in `write_product_dotenv`, add `DATABASE_URL` (or `PGHOST`/`PGUSER`/`PGPASSWORD`/
  `PGDATABASE`), `DB_NAME=product`, `ADMIN_USER`/`ADMIN_FIRST`/`ADMIN_LAST`, and
  `PRODUCT_JWT_SECRET` (minted, pinned).
- **Backups:** `necsales-backup.sh` gets a `pg_dumpall` of `product-db`, beside Cerberus's.
- **Never-watch:** `product-db` matches the `-db` entry of `APP_NEVER_WATCH` (no change; check it).
- **Template:** `secrets.env.template` gets `PRODUCT_PG_PASSWORD` and `PRODUCT_JWT_SECRET`
  (names only). Mint both in this project's `secrets.env`.
- Run `/review-install`.

Verify:
- `bash -n install.bat`;
- `/install alpha --local-build`: `product-db` is healthy, and `app.` still shows the maintenance
  page (no image yet);
- the backup script dumps it.

Then create the desktop shortcut.

### Phase 2 — module skeleton (rules 1, 2)
`_my_stuff/`, `.dockerignore`, `PROJECT_OVERVIEW.md`, `CLAUDE.md`, `package.json`, Dockerfile,
`compose.yml`, `server.js` with `/health` (+ `build` + DB ping), the CSP header, `build-info.js`,
and the migration runner. Check: the image builds, and `/install alpha --local-build` serves
`app.necsales.localhost/health`.

### Phase 3 — the spine (rules 3–12, 17, 18, 19)
In this order, tests first in each step:
1. tenancy + sign-in (system office, per-brand databases, TOTP, local code)
2. users-and-roles (`cc-roles.js` + the generated matrix)
3. store scope (D2)
4. tenant settings
5. kindex + search (shelf items)
6. sidebar shell + menu + router (§4 surfaces; unbuilt surfaces fall back)
7. dashboard (brand and store scope)
8. ui-kit + assist button + help (en, pt)
9. storage
10. error reporting + service-auth

### Phase 4 — billing (rule 20)
Client, events route, pricing (O6), gate (and the POS degrade notice), `Site` billing fields,
lifecycle hooks. Handoff in `<root>\_handoffs\`: `PRODUCT__Cerberus__…` (confirm entity
`product`, role `standalone`, field mapping).

### Phase 5 — registration, verification, first deploy (rule 22)
- §7 checklist, then §8.
- `/audit-codebase`, `/audit-api`.
- `/make-it-so`, once the GitHub owner is decided and the GHCR credentials are set.
- Support row `monitor: true`.
- `/commit-session` at `<root>`.

### Phase 6+ — features, one at a time
STR → INV → JOB → SAL → RPT → SHOP → DLV (§4). Each feature gets:
- its surface and short code, registered in both maps;
- enabling per tenant ∩ user;
- its §4 menu and role rows, with server guards;
- help in en/pt (and es for the storefront);
- tests.

SAL waits for O5 and for the `payments` module: run `/new-module payments headless` and confirm
the Viva.com sandbox first. SHOP waits for the storefront rule. It adds the `online.` vhost, `CERT_SANS` entry,
`products.json` entry and DNS steps in `TO_DO.md`.

---

## 7. Platform registration checklist

| Item | State now | Action |
|---|---|---|
| `install.bat` product stack | `product-app` only, gated on its image | add `product-db` + env keys (Phase 1) |
| Router `app.` vhost + `CERT_SANS` | present | none |
| Router `online.` vhost + `CERT_SANS` | absent | add with SHOP |
| `router/html/products.json` | entry `app` / `product` / "NECSales" | update `title`/`description` (e.g. "Stores — point of sale for grocery chains"); add `online` with SHOP |
| Watchtower names | `product-app` is in `APP_CONTAINERS` (`appenv.lib.sh`) | none (`product-db` is never watched) |
| `workspace.json` `modules` | has `Stores` | none |
| Support `systems.js` row | `product`, `subdir: "Stores"`, `monitor: false` | `monitor: true` at first deploy; check `stamp`, `healthUrl` |
| `autofix-runner/lib.js` `SYSTEM_KEYS` | lists `product` | none |
| `install.bat` `_afx_add PRODUCT` | present, folder from `PRODUCT_FOLDER` | none |
| `secrets.env` / template | service-auth pairs and CRB secrets minted | add `PRODUCT_PG_PASSWORD`, `PRODUCT_JWT_SECRET` (Phase 1) |
| Cerberus entity `product` | registered blank | Stripe attached later on the Cerberus side |
| `devsite.bat` `SHORTCUTS` / `IMAGES` | `"Stores\|Stores"` / `product` | none |
| Architecture doc | none in this workspace | skip, and say so |

## 8. Definition of done

Per rule, the **Verify** list in its knowledge file. The ones that matter most here:

- **Tenancy:** a brand-A token can't read or write brand B, including with B's id in the body or
  URL. Each brand has its own database, and `teardownSite` keeps the audit rows.
- **Store scope:**
  - Store roles can't see, search, count or change another store's shelf items, sales, shifts,
    jobs, deliveries or users. Seed out-of-scope rows ahead of in-scope ones.
  - Corporate roles see every store.
  - A Manager can't administer another store's users.
- **Roles:**
  - The generated user-admin matrix matches §4.
  - Cashier, Stock associate and Driver can't reach each other's surfaces (class gates, not rank).
  - The Auditor gets 403 on every mutation and sees no Save.
  - `canVoid` needs a step-up and can't be self-granted.
  - `stock_help` reaches only the on-shift stock associates of the cashier's store, carries
    server-written text, escalates exactly once to the Manager when unacknowledged, and clears
    for everyone when one recipient acknowledges.
  - Each role lands on its page, or on the fallback while that page is unbuilt.
- **Search:**
  - The token builder bounds the query, escapes `%`/`_`/`\` and stays parameterised.
  - Unknown, `$` or object keys are dropped.
  - A timeout answers 503.
  - Create leaves no orphan row.
  - "Could not be completed" is never shown as "No shelf items found".
- **Dashboard:** counts equal list totals under the same filter and scope; a failed load is
  never zero; brand vs store scope is right per class.
- **Tenant settings:**
  - A tenant user changing `limits` gets 403.
  - With `storefront` or `delivery` off, their routes answer 403 `function_disabled`.
  - Hidden values are kept.
- **Billing:**
  - A signed `lockout.changed` leaves reads working, sends writes (POS sales included) to 402,
    and keeps billing status reachable.
  - A bad or stale signature is refused.
  - No Stripe anywhere.
- **Service-auth:** an altered request, a stale time, a replayed nonce or an unknown key gets
  the generic 401.
- **Errors:** a forced error reaches Support as `from_system:'product'`, with no personal data.
- **UI:** kit drift test; no `alert(`/`confirm(`/`prompt(`; `node tools/check-help.js ui --languages en,pt`.
- **Build:** `docker compose config`; `/health` returns `build` and the DB state; the footer shows
  built → commit → dev.
- **Smoke, per role (7):** sign in (alpha: admin email + `999999`), land on the declared page;
  the menu and actions match §4; a forbidden URL gets 403.
