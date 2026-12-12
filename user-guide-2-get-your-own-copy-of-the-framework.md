## 2. Get your own copy of the framework

### When to use it

When you need the framework's code on your computer. There are three ways to get it, depending
on what you want:

| You want… | Use | What you end up with |
|---|---|---|
| **A new project of your own** | **clone** | A fresh copy that belongs to you, with no link back. Chapter 3 turns it into your project |
| **To work on an existing project from a second computer or place** | **devsite** | The same project, kept in step with the first site, including its settings |
| **To hand the whole project to another organization** | **fork** | That organization's own copy, under its own GitHub account, with its own settings and servers. Nothing stays connected afterwards |

Most people want the first: **clone**.

### How access works

- **Only by invitation.** The owner invites your GitHub account, and GitHub emails you the
  invitation. That's the only email. No password, key or token is ever sent in a file or a message.
- **You download one small file.** Signed in to GitHub, you open the framework's page, click the
  file named for your case, and choose **Download raw file**. When you run it, it asks you to sign
  in to GitHub again in your browser, then checks that your invitation is in place. If it isn't,
  it stops and tells you exactly what to ask the owner for.
- **Settings travel sealed.** For a second site or a handover, the project's settings go along
  locked with a **seal password**. The owner tells you that password by phone or another channel,
  never by email, and never next to a file.

### A new project of your own (clone)

**Before you start:**
1. Set up your computer (chapter 1).
2. If you can, write down what your product should do first (chapter 5 shows how). You can skip
   this and add it later.
3. Accept the GitHub invitation: the email, or your notifications on GitHub.

**Steps:**
1. On the framework's GitHub page, click **`clone.bat`** (on Linux or a Mac, **`clone.sh`**) and
   choose **Download raw file**.
2. Double-click it (on Linux or a Mac, run `bash clone.sh`). If Windows SmartScreen stops it,
   choose **More info → Run anyway**.
3. Answer its questions (below). It does the rest.
4. Open the new folder in VS Code and go on to chapter 3, *Start a project*.

**What you will see.** It asks:
- **where to put the copy**: a new or empty folder on this computer (it suggests `nxframework` in
  your user folder);
- **where your product description is**, if you wrote one (press Enter to skip);
- **who your security officers are**: the people who get security and breach alerts. Give one or
  more email addresses, separated by commas; Enter takes your own;
- whether to install Git and the GitHub CLI, if they're missing;
- whether to set up Docker on this computer, if it isn't set up yet.

It downloads the framework, cuts the link to the original, makes fresh secret keys for your copy
(never the owner's), and installs the two commands Claude needs to set it up. It never shows you a
secret.

**How to check it worked.** The folder you chose holds the framework's files. Open it in VS Code
and ask Claude:

> Is this a fresh copy of the framework, ready to set up as my project?

Claude confirms it's a fresh copy, not yet set up as a project, and offers to start chapter 3.

### Working from a second computer or place (devsite)

A second development site is the same project, worked on in two places at once. Someone who only
wants a copy of the code uses clone instead.

**The owner prepares it once** (see *If you're the owner*, below), then tells you the seal password
by phone.

**Steps for the new site:**
1. Accept the GitHub invitation.
2. Make an empty folder, for example `C:\devsite-setup`. Don't give it the project's name: the
   project's own folder is created next to it, at `C:\<project name>`.
3. From the framework's GitHub page, open the **Installer** folder, click **`devsite.bat`** and
   choose **Download raw file** into that empty folder. (On Linux: `devsite.sh`, run with
   `bash devsite.sh`.)
4. Double-click it.

**What you will see:**
- Windows asks your permission to install any missing tools: say yes.
- It offers to set up Docker if it's missing. If Windows asks to restart, do, then double-click
  `devsite.bat` again; it carries on.
- A browser opens: **sign in to GitHub** with your own account.
- If this computer has never been used with Git, it asks **your name and email** for the record
  of changes.
- It asks for the **seal password**, which unlocks the project's settings.
- It puts shortcuts on your desktop.

The window stays open at the end so you can read what happened.

**After that:**
- Use the `devsite.bat` inside the project's `Installer` folder from now on. You can delete the
  setup folder.
- Make your own key for reaching servers, rather than using the owner's. Ask Claude: *"Make my own
  deploy key for this site and set it up."*
- Daily work with two sites is in [chapter 14](user-guide-14-work-with-other-modules-and-sites.md).

**How to check it worked.** The project opens in VS Code from the desktop shortcut. Ask Claude
*"Sync this site with the other one"*: it runs `devsite sync`, which finishes without errors.

### Handing the project to another organization (fork)

A fork is a one-time handover: the other organization gets its own complete, independent copy of
the code and the development notes, under its own GitHub organization, with its own settings and
servers. After it, nothing is kept in step.

- **Never the owner's secrets.** The new organization gets freshly made keys and empty accounts
  to fill in with its own. Its setup refuses to finish while any value matches one of the
  owner's.
- **The new organization names its own security officers.**
- **It runs in phases**, some by the owner and some by the receiving organization's admin,
  starting with decisions to settle first (copy or transfer, history, scope, data, legal). The
  steps are in the [fork playbook](reference/FORK_PLAYBOOK.md): read it whole before a handover.

**What to tell Claude** (the owner): *"I want to hand this project to another organization. Walk
me through the fork playbook."* (The receiving admin: *"We're receiving a fork; walk me through
our side."*)

**How to check it worked.** The last phase checks the fork for you, then separates the two:
access is removed, the handover package is deleted, and any shared credential is changed.

### If you're the owner: give someone access

**What to tell Claude:**

> Invite the GitHub user `janedoe` to get a copy of the framework.

> Prepare a second development site for `janedoe`.

**What you will see:**
- **For a copy**, Claude gives that account **Read** access, and GitHub sends the invitation.
  There's nothing for you to send. Taking access away later doesn't take back a copy already
  made: it's theirs.
- **For a second site**, Claude first saves the current work (the new site copies it from
  GitHub). Then it seals the project's settings with a password you choose, 12 characters or
  more, which you type yourself, and publishes them. Then it invites the person with the right to
  save changes. GitHub has no way for Claude to grant access to the sealed settings, so Claude
  gives you the exact pages where you grant it by hand.
- Seal and publish again whenever the project's settings change.

**How to check it worked.** The person's invitation shows on the repository's **Collaborators**
page in GitHub, and their script runs without stopping at the access check.

### Good to know

- **The project's settings file is yours alone.** It holds your passwords and keys
  (`Installer\secrets.env`). It is never saved to GitHub: never paste it or send it. To share it
  with a second site, seal it (above).
- **A project keeps all three ways.** Once a copy becomes your project, clone, devsite and fork
  point at your project's own repository, so you can give out copies, add sites and hand it over
  in the same way. In a copy of a project (not of the framework), you fill in the project's
  identity in the settings file yourself before the first install.
- The technical details (what each script changes, file by file, and the commands behind each
  step) are in [Builders: getting a copy](builders/copies.md).

---

← [1. Set up your computer](user-guide-1-set-up-your-computer.md) · [NXframework User Guide](USER_GUIDE.md) · [3. Start a project](user-guide-3-start-a-project.md) →
