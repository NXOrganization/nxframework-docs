## 9. Fix an error

### When to use it

When something in your project is wrong: a page shows the wrong thing, a feature fails, a check
reports a problem, or an error report reaches Support. It works the same way as any other change
([chapter 8](user-guide-8-change-how-something-works.md)); this chapter adds what matters for a fix. The rule
behind it all: **a fix is proven, not asserted.**

### Tell Claude what's wrong

**What to tell Claude.** Say what you saw and what should happen instead, not which file to
change:

> On the Orders page, an order with no items entered yet shows a total of $0. It should say "Not
> yet entered".

**What you will see.** Claude finds the cause, fixes it, and runs the module's checks. For
anything a user can see, it then tries the fix in the running app on your computer and reports
PASS or FAIL for each check.

**How to check it worked.** Ask for evidence, not assurances: *"Show me the test output"*,
*"drive it in the browser and show me"*, *"which line proves that?"* Then try it yourself.

### How a fix is proven

- **Quick checks in every session.** Each module has its own tests and checks, and Claude runs
  them every session.
- **Live testing on your computer.** The local copy of the platform
  ([chapter 3](user-guide-3-start-a-project.md)) is a full copy of every service. Claude signs in through the
  real sign-in page and works the feature through its real buttons and fields, using Claude in
  Chrome when it is connected. Any acceptance tests you keep (scripts that try a feature the way a
  user would) become the checks every later change must pass. Have each one report PASS or FAIL
  for every check, and fail as a whole if any check fails.
- **Audit fixes.** An audit marks a fix `Fixed` only after it has re-run the situation that caused
  the problem and the problem no longer happens. Otherwise it is marked `Fixed (unverified)`.
- **The kits have their own tests.** A kit is a ready-made feature the apps copy in
  ([chapter 6](user-guide-6-add-a-ready-made-feature.md)). Each app also has checks that fail:
  - when its copy of a kit file differs from the kit;
  - while any field or button has no help text;
  - if a screen asks for a card number, expiry date or security code. Cards are entered only on
    Stripe's own pages or in Stripe's own fields.

  To change a kit, change it in the kit's own folder, run its tests, then copy it into the apps
  again. Never edit an app's copy. `/audit-codebase`, run from inside a kit's folder, audits just
  that kit.
- **On a server**, `/audit-end-to-end` clicks through the published site the same way.

### Fixes not to accept

Some "fixes" make the symptom go away and leave a worse problem. Watch for these:

| Trap | What to know |
|---|---|
| Hiding the error | A fix may hide an error from the user, but never from the error reports. Don't accept a fix that only silences a symptom |
| Weakening a safety check | Never weaken a health-privacy (HIPAA, CMIA), permission, tenant-separation or money-safety check to make an error go away. Treat such a change as a critical bug. (A tenant is one customer organization using your product; their data is kept apart from every other's) |
| Missing data shown as zero | When data hasn't been entered, the page says so ("not yet entered"), never `$0`, `NaN` or a blank. Every calculated figure says what it was based on |
| Personal details in errors | Error reports have personal details removed before they leave a module, and again at Support. Never put personal details in an error message, an id or a web address |
| Money in the product | The product never holds a Stripe key or moves money. It tells Cerberus what to bill |
| Names typed in | The project's name, short name, domain, GitHub owner and image prefix come from one place, the project's identity settings. A new file never types them in |
| Notes in the app | Each module's `_my_stuff` folder holds notes, playbooks, audit reports and generated documentation. It is saved in your repository but never goes into the published app, and must stay that way |
| Line endings | Files that run on Linux must use Linux line endings. A project setting already takes care of it; don't override it |

### Look for problems before your users do

**What to tell Claude.** Ask for an audit, a deep check of one kind across a whole module:

> Audit this module's code for bugs.

The audits (sweeping a module for bugs, checking every way into the app, the database indexes,
the outside code the app ships with, and the live app end to end) are listed in
[chapter 16](user-guide-16-your-first-week.md).

**What you will see.** A report of what was found, and for the audits that fix things, each fix
with its proof.

**Mind the cost.** Audits that use several Claude agents at once, and code reviews at the `max`
effort level, use a lot of tokens (the units Claude's use is measured and billed in). Run them
deliberately, one module at a time and in stages, not on every change.

### Never relaxed

- **Made-up data only** on your computer.
- **Nothing from a local install is pushed anywhere.**
- **Reset and reseed.** When a local copy's data goes wrong, reset it and load the test data
  again, rather than "fixing" the data by hand.

### Good to know

- **Watch the disk.** Old versions of the platform's parts pile up; clear them out regularly
  ([chapter 1](user-guide-1-set-up-your-computer.md)).
- The technical details (the exact test commands for each kit, how errors are caught and
  reported, and the settings behind each trap) are in
  [Builders: working with Claude](builders/working.md#tests-and-traps).

---

← [8. Change how something works](user-guide-8-change-how-something-works.md) · [NXframework User Guide](USER_GUIDE.md) · [10. Publish an update](user-guide-10-publish-an-update.md) →
