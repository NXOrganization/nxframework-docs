# Service calls

Every call between the platform's modules — the product to Support, the product to the billing
authority, the billing authority back to the product — is **signed** (`nx-hmac v2`): a key id, a
timestamp, a one-time number and a signature over the method, the path and the body. The receiving
side checks it before reading anything, so a stolen or replayed request is refused.

## What you get

One small file (`nx-hmac.cjs`, no dependencies) copied into each module that calls or is called by
another, with a drift test. Each pair of modules has its own secret, made by the install and kept;
no key is shared by the whole platform.

A call made for one tenant, or on behalf of a signed-in user, can carry the tenant and the user
**inside the signature** (the signed context). The receiving side then knows which tenant and
which person the call is for, and refuses the call if either was changed on the way. It never
trusts a tenant or a user that arrives unsigned.

## Turning it on

Nothing to do: `/new-module` adds it to every module that talks to another, and the install
creates the pair secrets.

## Checking it

A call with a wrong signature, an old timestamp or a repeated one-time number is refused with
the same plain "unauthorized", and so is a call whose signed tenant or user was changed. The
module's tests include the drift test.

## Append-only records (tamper evidence)

A module that keeps a record nobody may change (an exchange log, an audit trail) lists those
collections in its `platform.json` (`"appendOnly"`, MongoDB modules only). The service kit's
`appendOnly.js` then links each row to the one before it with a hash, and checks the chain every hour
(and walks all of it once a day). Changing or deleting an old row, cutting rows off the end, or hiding
a row is **detected**, though not prevented: the module's own database user can still write. Rows
that a retention rule must remove are replaced by stubs that keep the links, and only after the
removal is recorded. The record of each check, and of each removal, is kept outside the module's
database, in Support, so whoever can write the database cannot also rewrite the evidence.

What you see in Support:

- **Chains** (admins): each module's chains, with the last anchored row, the last check, and every
  prune record (when, which rows, why).
- **Messages**: a security alert `ledger-integrity` when a chain is broken, or when a module's head
  went back or was rewritten; a high message when a chain's hourly check has been silent for 3 hours,
  or when a prune was refused (rows can be pruned only after a check has anchored them).

A `ledger-integrity` alert can mean someone changed the records: treat it as a possible security
incident ([Incident response](reference/INCIDENT_RESPONSE.md)), not as a bug to clear. A restore of
the module's database from an older backup raises it too (the head goes back): say so in the
incident record when that is the cause.
