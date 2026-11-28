# From the first draft to a working spec

The spec in [USER_GUIDE.md §3.5](../../USER_GUIDE.md#35-example) is a **first draft**: a
reasonable description of a grocery point-of-sale system that still breaks several of the
platform's rules. [functionality.txt](functionality.txt) in this folder is the **same product
after review**. This page walks through every difference, says which rule caused it, and ends
with the lessons that apply to any spec.

Read it with both files open. The review itself is recorded in
[SESSION_RECORD.md](SESSION_RECORD.md) §4, and what was built from the result is in
[BUILD_PLAN.md](BUILD_PLAN.md).

## 1. The header

| Line | Draft | Final | Why |
|---|---|---|---|
| `name:` | `pos` | `Stores` | The product always lives in the `Product/` folder at `app.<domain>`. `name:` is only its display name, so pick the name users will see. (At the time it also chose the folder, so `pos` would have built a second module.) |
| `companion:` | `none` | `payments` (a new headless module, for Viva.com payments and later certified fiscal documents) | Card payments from shoppers are not tenant billing. The product holds no processor keys or SDK, so the processor lives in a headless companion the product calls. Cerberus stays the platform's own billing. |
| `languages:` | `en, pt (staff); en, pt, es (storefront)` | `en, pt-PT (staff); en, pt-PT, es (storefront)` | Name the variant. European and Brazilian Portuguese differ, and every label and help text is written in each language. |
| `country:` | (none) | `Portugal (EUR, IVA, AT fiscal rules; training-mode receipts for the demo)` | The country decides currency, tax and the law for POS software. Say it up front: it changes features, not just labels. |

## 2. The roles

The draft had five roles, with one `Staff` role for everyone in a store. The final spec has seven.

| Draft | Final | Why |
|---|---|---|
| `Owner · 5 · brand` | `Owner · 6 · corporate` | Ranks moved up to make room. `corporate` is a **class**: the roles that see every store. |
| `Executive · 4 · brand` | `Executive · 5 · corporate` | Same. |
| `Manager · 3 · store` | `Manager · 4 · manager` | Its own class: it runs one store and administers that store's users. |
| `Staff · 2 · store · relay yes` | three roles at rank 2: `Cashier · cashier`, `Stock associate · stock`, `Driver · driver` | One role for three jobs gives every person all three jobs' rights. Rights add up by rank ([users-and-roles](../../../knowledge/users-and-roles.md)), so peers at the same rank must be told apart by **class**, and each surface is gated by class. |
| (none) | `Driver` | The draft had delivery in its features but nobody to drive. Every feature needs a role that does it. |
| `Auditor · 1 · brand` | `Auditor · 1 · corporate` | Unchanged apart from the class: read-only, every store. |
| `users: add Staff …` | `users: add Cashier, Stock associate, Driver …` | User administration names real roles. |

**Relay.** The draft gave Staff the relay (`relay: yes`). The relay sends a message about a
record assigned to someone ([assist-button](../../../knowledge/assist-button.md)), but the record
here has `assigned: no`, so there is nothing to relay about. The cashier's real need, "send
someone to this register", became a **Call stock help** action: an urgent notification to the
on-shift stock associates of that store, escalating to the manager. So `relay` is `no` for every
role.

**Landing pages.** The draft sent roles to `Reports`, `Sales` and `Register`, pages that were
not in the feature list. Each role now lands on a page that exists or is planned: corporate
roles on the **brand dashboard**, the manager on the **store dashboard**, the cashier on the
**POS**, the stock associate on the **stocking scheduler**, the driver on the **delivery
schedule** ([dashboard](../../../knowledge/dashboard.md)).

## 3. The dashboard

| Draft widget | Final widget | Why |
|---|---|---|
| `today's sales … Owner, Executive, Manager` | `sales … today, this week, this month; per store (brand) or per register (store) · Owner, Executive, Auditor, Manager` | One dashboard with two scopes: the brand view for corporate roles, the store view for the manager. The Auditor sees it read-only. |
| `low stock … Manager` | `low stock … a count per store for the brand · Owner, Executive, Manager` | Corporate roles need the brand-wide count. |
| `my shift … Staff` | (moved into the POS screen) | A widget is only seen by roles that land on the dashboard. The cashier lands on the POS, so "my shift" belongs there. |
| (none) | `shifts · Manager` | The manager's view of open shifts and close-outs. |
| (none) | `deliveries · Manager · delivery` | Tied to the `delivery` switch, so it disappears when delivery is off. |

## 4. The record

Unchanged: one entry is a **shelf item** (an item at one store). The review did settle what is
*not* a record. Sales, shifts, stocking jobs and deliveries are not things people search for:
they are reached from the dashboard and the schedulers. So search holds shelf items only, and
the product states that as a deviation from [search-kindex](../../../knowledge/search-kindex.md)
in its `CLAUDE.md` (see [BUILD_PLAN.md](BUILD_PLAN.md) §3.3).

## 5. Tenant settings

Unchanged. The draft already had the right shape: `receipts` and `tax` set by the tenant,
`limits` set only by the platform owner (`system`), and two switches that hide whole features.

## 6. The feature backlog

| Draft | Final | Why |
|---|---|---|
| (none) | `jobs · JOB · stocking scheduler` | The stock associate's landing page. A landing page must be a feature in the backlog. |
| `sales · SAL · register sales, refunds, voids, shift close-out` | `sales · SAL · the POS screen (register sales, refunds, voids, my shift), shift close-out` | Names the screen the cashier lands on. |
| `storefront · SHOP · public catalogue, availability, checkout` | adds `(online.<domain>)` | A public, signed-out surface gets its own address, away from the staff app. |
| `delivery · DLV · picking, dispatch, driver app` | `delivery management (managers), picking (via JOB), delivery schedule (drivers)` | One line per role's part of the feature. "Driver app" became a page in the same app: no separate app to install. |

## 7. What a spec can't settle on its own

Some questions needed the owner, not the spec. Each became a decision in
[BUILD_PLAN.md](BUILD_PLAN.md) §3:

- **Scope below the tenant.** A store role sees only its own store, so every query is
  scoped twice: by brand and by store.
- **The storefront.** Which brand a shopper is buying from, shopper sign-in, and checkout.
- **Payments.** Processor, card terminals and PCI. Card data never touches the platform.
- **The country's law.** Certified POS software, fiscal document series, ATCUD, signed
  receipts.
- **Hardware.** Scanners, scales, printers and offline operation.

These are this product's own rules, not the platform's. They go into the product module's
`CLAUDE.md` and `_my_stuff/` (as additions, or as stated deviations from a platform rule), not
into `knowledge/`, which holds only what every module of a kind must do.

## Lessons for any spec

1. **Name real jobs, not one catch-all role.** People with different work at the same level get
   different classes.
2. **Every feature needs a role that does it, and every role needs a page to land on** that is
   in the backlog.
3. **A widget is for the roles that see the dashboard.** Put a role's own figures on the page it
   lands on.
4. **The record is what people search for.** Things reached from a dashboard or a schedule are
   not search types.
5. **Relay only for assigned records.** For "get me help", use a notification.
6. **Money from customers is not tenant billing.** Put a payment processor in a companion module.
7. **State the country and the locale variant.** They bring tax, currency and law with them.
8. **Write down what the spec leaves open**, and settle it before the build. The product's own
   rules live in its module.
