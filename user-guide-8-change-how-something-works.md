## 8. Change how something works

### When to use it

Whenever something in your project should work differently: a screen, a wording, a rule Claude
should follow from now on, or a setting such as where an environment runs. It is also how every
piece of work goes once the product exists, small or large. If something is broken, chapter 9
([Fix an error](user-guide-9-fix-an-error.md)) adds what's specific to that.

### How the work goes

You work in VS Code, and all of the work goes through Claude, in its panel: one person, one
computer, one conversation at a time.

1. **Open a module's folder** and start a Claude session. A module is one part of the platform
   with its own folder, such as Support, Cerberus or your product; usually you open the product.
   Use one VS Code window per module folder, because each module has its own rules, or the
   project's main folder when a change spans several modules.
2. **Say what you want** in plain words: a feature, a fix, a check, a release.
3. **Claude reads the project's rules and notes**, makes the change, tests it and reports back.
4. **You review the result** and decide what happens next.

The platform's own parts (the front door, Support, Cerberus, mail and the Installer) already
work. Your job is the product, the service at `app.nxframework.com`, plus any settings the
platform needs for it.

Two kinds of written instruction keep Claude consistent from one session to the next, because
Claude remembers nothing from earlier conversations except what is written down:

- **Rules**, which Claude reads by itself at the start of every session: your own rules for every
  project, the project's rules, the module's rules, and a memory Claude keeps for each project.
- **Commands**, such as `/make-it-so`, `/commit-session` and `/audit-codebase`. Each one is a
  written procedure for a job you do again and again. [Chapter 16](user-guide-16-your-first-week.md) lists them.

Your project's `TO_DO.md` lists every manual step still open: accounts with outside providers,
your domain's settings, compliance paperwork. Ask Claude to check it when you start a block of
work.

### Change something in your product

**What to tell Claude.** Describe the outcome, not the edits:

> When an order has no ship date, the Orders page must show a "Not yet entered" banner instead of
> a blank.

That works better than naming files. Claude finds the files itself, and the module's rules make it
apply the fix to every file of the same kind, not only the one you noticed. If work was left
pending last time, point Claude at the last session's notes.

**What you will see.** Each Claude session works on its own *branch*: a separate line of changes
that joins the main version of your project only when you keep it. A change then goes like this:

1. **Open handoffs.** When the session starts, Claude tells you about any handoffs waiting for
   this module. A handoff is a written request from one module to another, kept in the project's
   mailbox ([chapter 14](user-guide-14-work-with-other-modules-and-sites.md)).
2. **Plan, edit, test.** Claude plans the change, makes it, and runs the module's own checks: its
   tests, and any extra checks the module defines, such as one for how errors are caught.
3. **Try it in the running app.** For anything a user can see, Claude builds your current work and
   runs it on the copy of the platform on your computer. It signs in through the real sign-in
   page with a one-time code, reads any email in Mailpit, and clicks through the feature. It
   reports PASS or FAIL for each check. Mailpit is a local mailbox that catches every email the
   platform sends on your computer; you can open it yourself at `http://localhost:8025`.
4. **Review.** For a normal change, `/code-review` checks what changed. For a sweep of a whole
   module, use one of the audits ([chapter 16](user-guide-16-your-first-week.md) lists them).
5. **Publish to alpha.** `/make-it-so` builds your current work and publishes it as the new alpha
   version. It refuses if your work is missing changes already in the main version that touch
   this module.
6. **Keep or throw away.**
   - `/commit-session` keeps the work: it saves it, puts it on GitHub, merges it into the main
     version and tidies the branch away.
   - `/abandon-session` throws the session's work away, on your computer and on GitHub, without
     merging. It is hard to undo, and it never touches the main version. If the session holds a
     framework update, it stops and asks you first
     ([chapter 13](user-guide-13-take-in-framework-updates.md)).

**Publishing and keeping are separate on purpose.** `/make-it-so` publishes whatever the session
holds as alpha, so you can try it on a server before it joins the main version. On alpha, the last
version published wins. That is why `/make-it-so` refuses out-of-date work: publishing from an old
branch would quietly roll alpha back.

**How to check it worked.**

- Try the change yourself in the running app.
- Ask Claude *"Is my change live?"* Published is not the same as running: on a server, the new
  version is fetched on a schedule ([chapter 10](user-guide-10-publish-an-update.md)). Claude compares the
  version the running module reports with your latest saved work; they must match.

**At the end of a set of changes**, ask Claude to update the documentation the change affects:
each module's maintainer documentation, which `/document-codebase` refreshes. The module's rules
require it, and Claude does it when you ask.

### Talk to Claude like a colleague

Treat Claude as a capable colleague who knows the code very well, and the history only as far as
it is written down.

- **Describe the outcome, not the edits** (above).
- **For anything large, ask for the plan first.** Use plan mode (a Claude Code setting in which
  Claude only looks and proposes, and changes nothing), or say *"plan this, don't change anything
  yet."* Correct the plan before any code is written: fixing a plan costs little, and unpicking a
  40-file change costs a lot.
- **Ask for evidence, not assurances.** *"Show me the test output"*, *"drive it in the browser and
  show me"*, *"which line proves that?"* The audit rules already say a fix must be re-run before
  it is called `Fixed`. Hold Claude to that.
- **Interrupt early.** If Claude heads the wrong way, press **Esc** in the panel and redirect it.
- **Answer its questions properly.** When Claude asks you to choose, it has reached a real
  decision that the code and rules can't settle: scope, policy, or something hard to undo. Your
  answer is the decision. If it should hold in future sessions, ask Claude to save it to memory.
- **You own the result.** Look at what changed before anything is merged: VS Code's **Source
  Control** view lists every changed file. `/commit-session` keeps everything in the folder, so
  check first that no stray file is there.

### Make a correction stick

**When to use it.** Claude did something you don't want, such as hiding an error, or showing `$0`
where the data is simply missing. Rules are written when something goes wrong, not ahead of time.

**What to tell Claude.** First correct it in the conversation. Then, if the mistake could happen
again, make the correction last. Where it goes depends on how wide it is:

| The correction is… | Where it goes | For example, tell Claude |
|---|---|---|
| A rule **every module** must follow (or every app, every billed module, …) | The **knowledge base**: the platform's rules, one file per rule, with a list of them all. A new module gets it when `/new-module` builds it ([chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)); for an existing module, ask in that module's session | *"Add this to the knowledge base as a rule."* Then, in each existing module: `apply knowledge/<rule>.md` |
| A rule for **one module** | That module's rules file (`CLAUDE.md`), as a numbered rule with its reason | *"Add this to the module's rules, with the reason."* |
| A **fact or preference** | Claude's memory for the project | *"Remember that …"* (Claude writes a memory file) |
| A **chore of several steps** you keep repeating | A command of its own ([chapter 16](user-guide-16-your-first-week.md)) | *"Make this a command."* |

When you catch yourself typing the same multi-step instruction a third time, that's the sign to
make it a command.

**What you will see.** Claude writes the rule, memory or command, and shows you what it wrote.

**How to check it worked.** In a new session, ask for the same kind of thing again: Claude follows
the rule without being told.

**Before you delete a rule.** The rules the framework ships already hold many lessons: how errors
are caught, banners for missing data, showing what a calculated figure is based on, never
weakening a safety check. When a rule seems odd, find out what it was preventing first. Ask
Claude: *"Why was this rule added?"* It looks up when the wording came in, in the history of the
rules file.

### Large work: playbooks and stages

**When to use it.** For a change too big for one conversation.

**What to tell Claude.** First, write a **playbook** together, before any code: *"This is too big
for one session. Let's write a playbook for it first."* A playbook is a design document kept in
the module's notes folder. It states the goal, the rules, the risks and the stages. A stage log
beside it records what each stage did.

Then run each stage in a **fresh Claude session**, started with one sentence, for example:

> Run stage **S4** per `_my_stuff/documentation/ORDERS_PLAYBOOK.md`.

**Why a fresh session for each stage.** It keeps each stage's context clean (everything Claude
holds in mind during one conversation), and its cost measurable: if you track cost, note `/cost`
for each stage in the log. A long session is summarised automatically when its context fills,
which is fine for carrying on with a task. For a new stage, a clean start that reads the playbook
is more reliable than a summary.

**How to check it worked.** The stage log shows what each stage did, stage by stage.

Playbooks are also where the *why* lives. Before changing something a playbook governs, have
Claude read the playbook first.

### Change your mind about the product's shape

Some choices you made when you described the product ([chapter 5](user-guide-5-describe-your-product-and-have-it-built.md))
are easy to change later, and some are not:

- **The description and the list of features to build next**: change them any time.
- **Adding billing later** is a supported step.
- **Declaring later that the product holds health information** (PHI, personal health
  information) turns the HIPAA rules (the US health-privacy law) on as a check every build must
  pass, from then on.
- **Switching between the two page layouts** (`desk` and `sidebar`) means rebuilding the screens;
  the server side stays.
- **Switching between a full app and a service with no screens** (`app` and `headless`) is in
  effect a new module.

So settle those last two before you confirm the build plan.

### Change settings, servers or the platform itself

| You want to… | What to tell Claude, or type | What happens |
|---|---|---|
| Move an environment somewhere else, e.g. production to AWS | *"Move production to AWS"*, or `/target production aws` | Claude changes your settings and adds the provider's steps to your `TO_DO.md`. It never installs anything ([chapter 11](user-guide-11-put-it-on-a-server.md)) |
| Apply settings to a server, or reinstall | `/install <environment>` | Safe to run again; the data is kept ([chapter 11](user-guide-11-put-it-on-a-server.md)) |
| Change the settings of one part of the platform | `/install reconfig <stack> [environment]` | A *stack* is one part of the platform with its containers, such as Support |
| Add or change a setting | *"Add a setting for …"* | It goes into the settings template; then `/review-install` and `/install` put it to use |
| Change the platform code itself (the Installer, router, Support, Cerberus, mail, the commands, the knowledge base, the kits) | *"I want to change how Support …"* | The [maintainers' guide](MAINTAINERS_GUIDE.md) says where each kind of change goes, the checks it must pass, and the end-to-end test |
| Take in the framework's later fixes and features | `/framework-update` | [Chapter 13](user-guide-13-take-in-framework-updates.md) |

### Good to know

- The technical details (what Claude reads when a session starts, where rules and playbooks are
  kept, and the exact commands behind each step) are in
  [Builders: working with Claude](builders/working.md).

---

← [7. Add a module or a second product](user-guide-7-add-a-module-or-a-second-product.md) · [NXframework User Guide](USER_GUIDE.md) · [9. Fix an error](user-guide-9-fix-an-error.md) →
