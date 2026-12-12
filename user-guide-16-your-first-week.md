## 16. Your first week

### When to use it

In your first week on a project, whether you have just started it or are joining one that is
already running. By the end of it you know the way of working, the daily loop, what you can ask
for, and the habits that keep it working.

### Your first week, step by step

1. **Read** the [overview](OVERVIEW.md), then this guide, then `TO_DO.md` in the project's main
   folder: the manual steps still open.
2. **Read each module's maintainer documentation**, in `<Module>\_my_stuff\generated_docs\`. Every
   module's set has the same shape and starts with `README.md`: what the module is for, and how
   to build, test and run it. Start with the **Installer** (how everything reaches a server), then
   **Support** and **Cerberus** (the two services your product talks to most), then your
   product.
3. **Read every module's rules** (its `CLAUDE.md` file), starting with the one in the project's
   main folder, and skim Claude's memory index for the project (`MEMORY.md`).
4. **Run the platform on your computer.** Tell Claude:

   > Install alpha locally with a local build.

   Then sign in yourself at `https://app.nxframework.localhost`. On your own computer the sign-in
   code is always `999999`. It works only on a local install: never through a share, and never on
   a server ([chapter 3](user-guide-3-start-a-project.md)). Open Mailpit, the local mailbox that catches every
   email the platform sends, at `http://localhost:8025`.
5. **Make one small, real change from start to finish**, a wording fix, say. Run the whole loop
   ([chapter 8](user-guide-8-change-how-something-works.md)): try it locally, `/code-review`, `/make-it-so`,
   check that the running version is your latest, then `/commit-session`.
6. **Run a small audit first**, to see what an audit report looks like: try `/audit-db`, which
   only reports. `/audit-npm` fixes as it goes: it applies the safe, in-range fixes itself (the
   table below says what each one does).
7. **Look at the handoff mailbox** (`_handoffs\INDEX.md`) to see how the modules ask each other
   for work ([chapter 14](user-guide-14-work-with-other-modules-and-sites.md)).
8. **Write your first rule.** When you correct Claude on something it will meet again, add it to
   the module's rules or to Claude's memory ([chapter 8](user-guide-8-change-how-something-works.md)). That is
   how the system keeps learning.

**How to check it worked.** You have signed in to your own local copy, made one change that went
all the way from a request to the main version, and read one audit report.

### What you can ask for

**What to tell Claude.** You can always say what you want in your own words. For the jobs you
repeat, the project has **commands**: type `/` in the Claude panel to see them all. Each one works
from any module's folder.

| You want to… | Type | What to know |
|---|---|---|
| Keep the session's work | `/commit-session` | Saves it, puts it on GitHub, merges it into the main version and tidies the branch away |
| Throw the session's work away | `/abandon-session` | Hard to undo. Never touches the main version. Stops and asks if the session holds a framework update |
| Publish your current work as alpha | `/make-it-so` | One module at a time. Check afterwards that the running version is the new one |
| Move a tested version to beta or production | `/promote` | The same version, nothing rebuilt; asks before it moves anything. It can also go back to an earlier version ([chapter 10](user-guide-10-publish-an-update.md)) |
| Run the whole platform on this computer | `/install alpha --local-build` | Builds every part from your folders. Test data only ([chapter 3](user-guide-3-start-a-project.md)) |
| Set or change where an environment runs | `/target` | This computer, DigitalOcean, AWS, Azure, Google Cloud or a Linux server. Changes settings only; never installs ([chapter 11](user-guide-11-put-it-on-a-server.md)) |
| Keep several sets of settings and choose one | `/use-secrets` | Named sets inside your settings file (admins, security officers, targets, …). The choice takes effect on each environment's next install ([chapter 10](user-guide-10-publish-an-update.md)) |
| Leave a module out of an environment, keeping its data | `/disable-module` | Changes settings only. The next install removes its running parts, web addresses, landing-page card, watch and backup, and keeps its data, its file storage and its keys ([chapter 14](user-guide-14-work-with-other-modules-and-sites.md)) |
| Bring a switched-off module back | `/enable-module` | The next install starts it on the data it kept |
| Bring in a product that exists elsewhere, with its history | `/import-module` | Renames the old names through a list you confirm, drafts its registration, and writes a conversion report. A later step makes it active ([chapter 7](user-guide-7-add-a-module-or-a-second-product.md)) |
| Take in the framework's later changes | `/framework-update` | Shows the plan and the result, and saves only on your OK, into the current session: run it only in a session you will keep, and `/commit-session` right after ([chapter 13](user-guide-13-take-in-framework-updates.md)) |
| Change a server's settings, add a part or a setting | `/review-install`, then `/install` | The installer is what every server is built from. It recreates every part and keeps the data, and first checks that the published versions hold your latest code ([chapter 11](user-guide-11-put-it-on-a-server.md)) |
| Change the settings of one part | `/install reconfig` | Rebuilds that part's settings from your settings file |
| Show a local install to someone elsewhere | `/share` | Only for an install on your computer. Gives a Cloudflare link and a sign-in code for that share, typed in place of the authenticator code. Shares the product unless you name another part; with several products, it can share the landing page and the products you pick. Test data only ([chapter 12](user-guide-12-show-it-to-someone.md)) |
| Sweep a whole module for bugs | `/audit-codebase` | Several Claude agents work at once; each finding is checked by a skeptical second agent, then fixed. Writes a report you open in your browser, in the module's `_my_stuff` folder |
| Check every way into the app | `/audit-api` | For each address the app answers: is what comes in checked, cleaned and limited? With a table of the results |
| Check the database's indexes | `/audit-db` | A report only |
| Check the outside code the app ships with | `/audit-npm` | Applies only the safe, in-range fixes |
| Prove the live app works | `/audit-end-to-end` | Drives the real site, fixes, reviews, publishes and checks again, until clean |
| Start a new module | `/new-module` | Waits for your sign-off on its description first ([chapter 5](user-guide-5-describe-your-product-and-have-it-built.md)) |
| Refresh the architecture diagram | `/update-arch` | Checks every connection between modules again, from the code |
| Answer the handoffs waiting for you | `/handle-handoffs`, or say "handle handoffs" | Reads every request addressed to this module (or, from the main folder, to the whole project) and decides each one with reasons, asking you only for real decisions. Does small work, plans larger work, and writes the reply ([chapter 14](user-guide-14-work-with-other-modules-and-sites.md)) |
| Finish this module's open handoffs | `/complete-handoffs` | The requests you started. It can repeat on its own, with `/loop`, until the mailbox is clear |

**What you will see.** A command is a written procedure: Claude follows its steps and its
safeguards, then reports what it did.

**How to check it worked.** Read the report, and check what the table's last column says to
check, such as the running version after `/make-it-so`.

**More in the same panel:**

- **Module phrases.** Some jobs are written into a module's rules as words rather than commands,
  such as "audit codebase", "audit end to end", "audit npm" and "audit api". Each module's version
  has its own focus: money safety in Cerberus, keeping health information out of error reports in
  Support, safe passing-on of mail in mail.
- **Built-in and installed skills:** `/code-review` (with an effort level; `max` is costly, so keep
  it for when a rule asks for it), `/document-codebase` (writes or refreshes a module's maintainer
  documentation), `/document-docx` (builds a Word document from it), `/loop` (repeats a command on
  an interval), `/simplify` and `/security-review`.
- **Your own commands.** A chore you keep repeating can become a command of its own
  ([chapter 8](user-guide-8-change-how-something-works.md)).

### Good to know

The exact wording of each command, with all its options, and how to write a command of your own
are in [Builders: working with Claude](builders/working.md#commands).

---

← [15. Keep it safe and backed up](user-guide-15-keep-it-safe-and-backed-up.md) · [NXframework User Guide](USER_GUIDE.md)
