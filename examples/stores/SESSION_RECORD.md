# How NECSales was created — the session record

> **Worked example, kept as written.** This is the record of the whole session (in the project: `HOW_IT_WAS_CREATED.md`). It was recorded on 2026-11-26 on
> NECSales, a test project made from the framework to try the whole process (clone →
> `/use-framework` → `/install` → `/new-module`) with the spec of
> [USER_GUIDE.md, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#an-example). Paths are shortened to `<root>` (the
> project folder) and a personal name is left out; nothing else was changed.
>
> **Since then** the framework took in the session's findings (§6 of
> [SESSION_RECORD.md](examples/stores/SESSION_RECORD.md)):
> - the local engine is Docker Engine inside WSL 2, or Docker Desktop when its WSL integration
>   answers;
> - `/use-framework` items 1–7 are fixed, and the product folder is now always `Product`
>   (this project renamed it `Stores`);
> - `/new-module` fills the product slot from `Product/`, and the spec's `name:` is only the
>   display name;
> - the product slot now comes with its own MongoDB (`product-db`), the database the rules are
>   written for. This example keeps PostgreSQL, the owner's choice (D9), as its stated
>   deviation from that;
> - the maintainer guide ships with every project.
>
> The product-specific rules this plan needed (store scope, the storefront, payments, hardware,
> Portuguese fiscal law) stay with the product: see
> [FROM_DRAFT_TO_SPEC.md](examples/stores/FROM_DRAFT_TO_SPEC.md) §7.

A record of the working session of 2026-11-26 that turned a copy of the platform framework into
the NECSales project, installed it on this machine, and planned its product module, **Stores**.
It covers what was asked, what was decided, what was done, and what is still open. No secret
values appear here.

**Why this session happened:** it was a test of the framework's steps (clone → `/use-framework`
→ `/install` → `/new-module` → a playbook), driven by a demo `functionality.txt`. What tripped
along the way is listed in §6 and feeds changes to the framework.

---

## 1. Starting point

- `<root>` (the project folder) was a fresh copy of the framework, made by `clone.bat` the same day.
  Its `workspace.json` still held the framework's placeholder identity and `"skeleton": true`.
- There was no git repository and no remote anywhere in the tree.
- `clone.bat` had already generated a local `Installer/secrets.env`.
- `Product/functionality.txt` held a partly filled spec: a header (`name: pos`, `archetype: app`,
  `shell: sidebar`, `phi: no`, `billing: per-seat`) above the template's guidance text.

## 2. Turning the copy into a project (`/use-framework`)

### The intake

| Question | Answer |
|---|---|
| Where alpha runs | Docker Desktop (this machine), `necsales.localhost` |
| Where beta and production run | not yet (to be set later with `/target`) |
| Project name | NECSales |
| Root domain | `necsales.com` |
| Description | "A store management system" |
| Product mode | full (UI + API at `app.necsales.com`) |
| Billing | Stripe + QuickBooks Online |
| Compliance | none (the spec says no PHI; a store system holds no health, student or children's data) |
| Install maintainer commands now | yes |
| Legal entity | NECSales |
| GitHub owner / repo | decided later; `necsales/necsales` used as a provisional value |
| Admin | the owner (name left out of this example) |
| Product folder | `Stores` (renamed from `Product`, after the copy's folder name) |
| Autofix | off (it runs on servers only, and none is configured) |

The full table was shown for sign-off, and nothing was changed until it was confirmed.

### What was done

1. **Resume point and identity:**
   - `.use-framework/state.json` written as the resume point;
   - `workspace.json` rewritten with the confirmed identity;
   - the commands and the deny-list snapshotted;
   - clone.bat's secrets file parked.
2. **Framework-only files deleted:** `TBD.txt`, `PLAYBOOK.md`, `MAINTAINERS_GUIDE.md`,
   `_framework/`, `claude_commands/use-framework.md`, `.claude-session`.
   The skeleton-only blocks were stripped from `CLAUDE.md` and `Documentation/USER_GUIDE.md`.
3. **Placeholder rewrite:** 210 files changed. A few leftovers were fixed by hand: the account
   name in `Installer/fork.bat` and its docs, and three audit-report paths.
4. **README and landing page:** the README got the project's own introduction, and the landing
   page got the tagline "A store management system."
5. **Folder rename:** `Product/` → `Stores/`. Windows first refused because a file in the folder
   was open in the editor; the rename succeeded once it was closed. The references were updated
   in `Installer/devsite.bat`, `Support/server/systems.js`, `CLAUDE.md`, `clone.bat`, `clone.sh`
   and the user guide.
6. **Verification:**
   - no placeholder left anywhere;
   - the deny-list hits were all accepted ones (the PHI scrubber's pattern, two whitelisted mail
     items, the admin's own address);
   - syntax checks passed on every changed shell, JS and JSON file and on `install.bat`;
   - tests were not run, because no `node_modules` was installed.
7. **`Installer/secrets.env` rebuilt from the template:**
   - the identity filled in;
   - every generated secret minted fresh, and the 17 that clone.bat had generated reset;
   - third-party credentials left empty;
   - confirmed to be git-ignored.
8. **SSH deploy key:** not created, since no remote environment exists yet.
9. **Git:** one fresh repository at the root, one commit `351d617` ("Initial commit: NECSales
   platform (from the framework)"), no remote.
10. **Commands and skills:** every one in `~/.claude` was already identical, so nothing was
    copied or replaced.
11. **`TO_DO.md`** written with every step that needs a person, an account or a credential.

**Noted for the framework maintainer:** `Installer/fork.bat` and its docs still mention
`_framework/`. That is fork.bat's check for the framework-only papers (absent here, so it
does nothing), but it conflicts with `/use-framework`'s "no `_framework/` reference" check.

## 3. Installing alpha on this machine (`/install alpha --local-build`)

**Result:** installed.
- **Containers:** all ten platform containers healthy (router, router mail, certbot, Support +
  database + Redis, Cerberus + database, storage, Mailpit).
- **Sites:** `https://necsales.localhost` and the Support and Cerberus health pages answered 200,
  and Mailpit was up.
- **Product:** `https://app.necsales.localhost` showed the maintenance page, as expected with no
  product built yet.

Learned along the way:
- **Local sign-in:** a local install accepts the admin email with the code `999999`. Section 1
  of `TO_DO.md` still describes the Mailpit setup-code route, which local installs don't need.
- **Certificate:** the browser trusts the local certificate once `Installer\local-ca.pem` is
  imported into the current user's Trusted Root store.
- **Docker engine:** the containers run on a **Docker Engine installed inside WSL Ubuntu**, not
  on Docker Desktop's engine, so Docker Desktop shows no containers. To see them:
  `wsl -d Ubuntu -u root -- docker ps`. Whether to keep it that way or move to Docker Desktop is
  still open.

## 4. Planning the product module, Stores (`/new-module`, plan only)

The spec ended with a note, "Create playbook only, no code", which the owner confirmed. The
module was taken through the `/new-module` intake and rule selection only. The result is
[BUILD_PLAN.md](examples/stores/BUILD_PLAN.md) (in the project: `Stores/PLAYBOOK.md`). No module code, folders, registration edits or deploy
were made.

### The spec

The owner replaced the skeleton spec with the real one: a multi-tenant point-of-sale system for
grocery chains. Each tenant is a brand with stores and registers. It covers store operations,
brand reporting, a public storefront with delivery, and grocery specifics (PLUs, weighed items,
promotions, loyalty). It is saved as [functionality.txt](examples/stores/functionality.txt ':ignore') (in the project: `Stores/functionality.txt`), with
`name: Stores` so it builds into the existing folder.

### Findings that shaped the plan

- **The installer already has a slot for the product,** named `product`: image, container,
  `app.` subdomain, Cerberus billing entity, storage bucket, service-auth secrets, and the
  Support, Watchtower and devsite entries. The plan keeps that name, and only the folder is
  `Stores`.
- **No existing module is a full tenant app,** so the core (sign-in, tenancy, roles, search,
  settings) will be written from the knowledge-base rules rather than ported.
- **The installer gives the product no database,** although the tenancy and search rules need
  one per tenant.
- **Some parts of the spec clashed with the rules:** landing pages, the relay, search scope, and
  a missing driver role. The owner resolved each one.

### Decisions

| # | Topic | Decision |
|---|---|---|
| D1 | Platform name | keep `product` for system key, image, container, entity, secrets; folder and display name `Stores` |
| D2 | Stores inside a brand | a server-side store scope for store roles; corporate roles see every store; written up as a new rule, `knowledge/store-scope.md` |
| D3 | Storefront | built after the staff app, at `online.necsales.*`, with its own rule written first |
| D4 | Roles and landing | Owner, Executive and Auditor (corporate) land on the brand dashboard; Manager on the store dashboard; **Cashier** on the POS screen; **Stock associate** on the stocking scheduler; **Driver** on the delivery schedule |
| D5 | Where work is reached | search (shelf items) is store-level; sales are reached from the dashboard; shifts from the store dashboard; deliveries from the store dashboard (managers) and the stocking scheduler (stock associates) |
| D9 | Database | PostgreSQL, its own `product-db` container, one database per brand |
| O1 | Storefront domain | `online.necsales.localhost` / `online.necsales.com` |
| O2 | Cashier help | a "Call stock help" action raising an urgent notification to the on-shift stock associates, escalating to the Manager; no relay |
| O3 | Voids | Manager and above by rank; `canVoid` lets a Manager grant it to a cashier |
| O4 | Tax and receipts | brand defaults with a per-store override |
| O6 | Billing seat | an active user |
| O7 | PCI | card data never touches the platform (terminals and hosted checkout) |
| O8 | Corporate search | none; corporate drills into a store from the brand dashboard |
| O9 | Country | **Portugal**, where the demo takes place: EUR, IVA, the tax authority's rules for POS software, `pt-PT` |
| O10 | Payments | **Viva.com** in store and online, in a separate headless `payments` module |
| O11 | Fiscal documents | training-mode receipts for the demo; a certified invoicing provider before any real trading |

The playbook also records:
- suggestions for the register hardware and for offline operation (O5, still to confirm);
- the Portuguese fiscal requirements (certified software, ATCUD, QR code, signed hash chain,
  SAF-T);
- a comparison of the payment processors available in Portugal;
- how the rules' document-database terms map onto PostgreSQL.

### Build order in the playbook

1. **Rules:** write `knowledge/store-scope.md`.
2. **Installer:** add the Postgres product database.
3. **Module skeleton.**
4. **The core:** sign-in, tenancy, roles, store scope, settings, search, sidebar shell,
   dashboard, UI kit and help, storage, error reporting, signed calls.
5. **Billing** through Cerberus.
6. **Registration, verification, first deploy.**
7. **Features in order:** stores → inventory → stocking jobs → sales (after the `payments`
   module) → reports → storefront → delivery.

## 5. State at the end of the session

- **Committed:** the converted project, in commit `351d617`.
- **Not committed yet:**
  - `Stores/functionality.txt` (the real spec);
  - `Stores/PLAYBOOK.md`;
  - this file.
- **Running:** alpha, on this machine, on WSL Ubuntu's Docker engine.
- **Open:**
  - O5: register hardware and offline operation;
  - which Docker engine alpha should use;
  - the GitHub owner and repo (provisional `necsales/necsales`);
  - the outdated sign-in line in `TO_DO.md` §1;
  - every item in `TO_DO.md`.
- **Next step:** Phase 1 of the playbook, adding the Postgres product database to the installer.

## 6. Framework findings (input for framework changes)

What tripped during this run, with the framework file to change for each.

### `/use-framework`

1. **A `_framework/` check that can't pass.** §3.1 step 6 says to stop if any file still
   mentions `_framework/`. But `Installer/fork.bat`, `Documentation/reference/FORK_PLAYBOOK.md`,
   `Documentation/USER_GUIDE.md` §1 and `Installer/_my_stuff/generated_docs/modules/fork-bat.md`
   mention it legitimately, as fork.bat's framework-only papers check. Either narrow the grep or reword
   those files.
2. **Folder rename misses files.** `clone.bat` and `clone.sh` hard-code
   `Product\functionality.txt`, and `USER_GUIDE.md` names `<root>\Product\`, but §3.3 doesn't
   list them. Better: have the clone scripts read `workspace.json` `product.folder`.
3. **Rename fails if the folder is open.** Windows refuses to rename `Product\` while a file in
   it is open in VS Code. §3.3 should warn about this, or retry and ask.
4. **Step order:**
   - §4's `git check-ignore --no-index` needs a repo, which §6 only creates later.
   - `TO_DO.md` (§8) and `"skeleton": false` (§9) come after the commit (§6), so the "one commit"
     doesn't hold the final state. This run amended the commit to include them.
5. **JSON check misses nested `.vscode` files.** The §3.4 exclusion covers only a top-level
   `.vscode/*.json`, so `Cerberus/.vscode/tasks.json` failed `JSON.parse`. Use `**/.vscode/*.json`.
6. **No "later" for GitHub.** The intake has a "later" option for the domain but not for the
   owner and repo, so a provisional `necsales/necsales` had to be invented.
7. **TO_DO §1 is wrong for local installs.** It describes the Mailpit setup-code route, but
   local installs accept the admin email with `999999`.

### `/install` (local target)

8. **The wrong engine is picked silently.** It used a `dockerd` running inside WSL Ubuntu
   instead of Docker Desktop, so Docker Desktop showed no containers. It should say which engine
   it chose, or honour "Docker Desktop" when that was the intake answer.

### `/new-module` and the product slot

9. **The product slot is ignored.** `/new-module` has no path for the root product. `name:`
   drives the folder, image, subdomain and secrets, so `name: pos` would have built a second
   module beside `Stores\`, while the installer expects `product`, `app.` and `PRODUCT_FOLDER`.
10. **A bare run can't find the spec.** A bare `/new-module` must ask for the name before it can
    find the spec. It could default to `workspace.json` `product.folder`.
11. **The installer gives the product no database.** `write_product_dotenv` passes no
    `DB_NAME`, `ADMIN_*` or JWT secret, although `knowledge/platform-registration.md` lists them
    and the tenancy and search rules need one database per tenant.
12. **The rules assume a document database** (collections, shadow fields, `findOneAndUpdate`).
    They give no Postgres guidance, even though the installer already runs Postgres for Cerberus.

### Knowledge-base gaps the demo spec exposed

13. **Missing rules:**
    - scope below the tenant (stores within a brand);
    - a public, signed-out surface (the storefront);
    - customer payments as opposed to tenant billing. `knowledge/tenant-billing.md`'s check,
      "no Stripe anywhere in the module", blocks merchant processing.
14. **Rules that contradict a reasonable spec:**
    - `dashboard.md`: "a role that lands elsewhere has no dashboard", although the dashboard
      table gives those roles widgets;
    - `assist-button.md`: the relay needs assigned records, but the spec has `assigned: no`;
    - `search-kindex.md`: every feature row must be a search-index type, but sales, shifts and
      deliveries aren't shelf items;
    - `users-and-roles.md`: cumulative-by-rank rights leak between peer roles (cashier, stock
      associate, driver), so the rules need guidance on gating by class at equal rank.
15. **No room for hardware or national law.** POS hardware under the strict browser security
    policy, and country fiscal law (Portugal's certified POS software), have no home in the rules.

### The demo spec itself

16. **It trips several rules on its own:**
    - `name: pos` doesn't match the product folder;
    - there's no driver role, though delivery is in the features;
    - Staff has relay on with nothing assigned;
    - every role lands off the dashboard.

    Keep it if that's deliberate (it makes a good test); otherwise fix the framework's sample spec.
