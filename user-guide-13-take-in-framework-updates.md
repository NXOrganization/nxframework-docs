## 13. Take in framework updates

### When to use it

Your project started as a copy of the framework. So when the framework gets a fix or a new
feature later, it doesn't reach your project by itself. Use this chapter when you want the
framework's later changes in your project.

To only see how far behind you are, without changing anything, ask Claude *"How far behind the
framework is this project?"* (it runs `/framework-update status`).

### Before you start: update only on top of work you will keep

Claude works in **sessions**. A session's work sits on its own *branch* (a separate line of work)
until `/commit-session` saves it into `main`, the project's main line. `/abandon-session` throws a
session's work away instead.

The update is saved **on your current branch**, after whatever is already saved there. From then
on, your work and the update travel together:

- **`/commit-session` keeps both**: it merges them into `main`.
- **`/abandon-session` throws both away.** The update is lost with your work. Worse, the shared
  Claude commands it already installed on your computer stay at the newer version, while your
  project goes back to the older framework.

As a safety net, `/abandon-session` stops when the branch holds an update. It lists the update and
asks you, and deletes nothing unless you choose **Abandon anyway**. It also refuses while an
update is applied but not yet saved or cancelled.

So:

- **Finish what is in progress first.** If you are trying something you may drop, don't update
  now. Keep it with `/commit-session` or drop it with `/abandon-session`, then update in a fresh
  session with nothing of yours in progress.
- **Never save an experiment just to get past** the message "Commit or set aside your changes
  first". That message asks for work you are keeping, not for a save of any kind.
- **Right after the update, run `/commit-session`**, before any other work. Then the update is on
  `main`, every development site gets it, and no later abandon can take it away.

### What to tell Claude

> Bring in the framework's latest changes.

### What you will see

Claude runs `/framework-update`. It changes nothing until you say so at each step.

1. **Where it starts.** Your project records which framework version it matches (its *base*): the
   framework as it was on the day the copy was made. Clone records the exact version it copied, and
   a second site (devsite) or a handed-over project (fork) carries the same record.
   - A project made before this was recorded has no base. The first update finds it by comparing
     your project's first saved version (made when it was set up, right after the copy) with the
     framework's versions from just before then. It shows
     you the match, records it once you agree, and saves only that record (in `workspace.json`).
2. **Your own changes to framework code, first.** If your project has changed framework files
   that nobody has reviewed yet, Claude lists them and offers to review them before the update
   (see *Your own changes to framework code*, below).
3. **The plan.** Claude rebuilds the framework as it was at your base and as it is now, both with
   your project's names in place of the framework's, and lists every file the framework changed:
   - **take**: you never touched it;
   - **new**: a file the framework added;
   - **merge**: you both changed it, in different places;
   - **CONFLICT**: you both changed the same lines;
   - **you deleted it**: the framework changed a file you removed.

   It also lists what it leaves alone: files that belong only to the framework, and your own
   `workspace.json`, `TO_DO.md`, product folder, price lines and handoff mailbox. (Of the mailbox,
   only its `README.md` comes from the framework, never its threads or its `INDEX.md`.)

   And it shows the **upgrade notes** the update brings ([upgrade notes](reference/UPGRADE_NOTES.md)):
   changes your own code may have to follow, such as a value the framework no longer gives your
   product.

   Nothing changes until you say **Apply**.
4. **The merge.** Your edits stay. Where you and the framework changed the same lines, Claude
   keeps both changes (for example, a module you registered goes into the framework's new list),
   and asks you when they really disagree. If the update adds a setting that a person has to fill
   in, Claude writes its steps into `TO_DO.md`. Then it runs the checks and the tests.
5. **Your OK.** You see the result and choose:
   - **Commit**: the update is saved, and your project's base moves to the new framework version,
     so the next update starts from there;
   - **Abort**: everything goes back exactly as it was;
   - **Leave it staged**: nothing is saved yet, so you can look first.

   After a commit, Claude installs any shared commands that changed on your computer, and tells
   you whether to reinstall (`/install`) or republish images (`/make-it-so`). Its report repeats
   the upgrade notes, so you can do what they ask.

### How to check it worked

- Run `/commit-session` at once, so the update reaches `main`.
- Then ask *"How far behind the framework is this project?"*: Claude says it is up to date.

**If an update was lost** with an abandoned session, just run `/framework-update` again. The
recorded base went back with the branch, so the same changes are offered again, and the commands
already on your computer are found unchanged.

### Your own changes to framework code

Your project may change the modules that came with the framework (the Installer, router, Support,
Cerberus, mail and the kits). But each such change is one of three kinds, decided and recorded
first:

- **project-specific**, made at a place the framework provides for it (registering a module, your
  product's billing template);
- **a general fix**: send it to the framework rather than patching only your copy, then take it
  back with `/framework-update`;
- **a local change**, as a last resort.

Three things keep track of them:

- **`/commit-session`** checks, before saving, whether the work changes framework files that
  nobody has reviewed, and asks you how to record them. Your answers are saved with the work.
- **The drift review.** Ask Claude *"Show me where this project differs from the framework."* It
  runs `/framework-update drift` and lists every framework file your project differs in, each
  marked *not reviewed*, *changed since review*, *kept on purpose* or *sent to the framework*. It
  shows the differences when you ask. `/framework-update` offers this review before each update.
- **Handoffs.** When a session sends a request to a framework module (for example from your
  product to Cerberus), or is about to change code to answer one, it tells you that framework
  code may change, and decides the kind with you first. Handoffs are in
  [chapter 14](user-guide-14-work-with-other-modules-and-sites.md).

### Good to know

- **Run it with nothing in progress** that you might abandon (see the warning above), then
  `/commit-session` at once.
- **You need read access to the framework's repository.** The owner grants it with
  `devsite invite <you> pull`.
- The technical details (where the base is recorded, what each step runs, and how the review is
  stored) are in [Builders: releases](builders/releases.md#framework-updates-underneath).

---

← [12. Show it to someone](user-guide-12-show-it-to-someone.md) · [NXframework User Guide](USER_GUIDE.md) · [14. Work with other modules and sites](user-guide-14-work-with-other-modules-and-sites.md) →
