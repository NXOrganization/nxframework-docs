## 1. Set up your computer

### When to use it

Once, on each computer you will work on, before anything else. It installs the free tools the
framework needs. Claude can't do this step for you, because Claude is one of the tools it
installs.

### What your computer needs

A modest machine is enough. The heavy work, reading thousands of files and reasoning about them,
happens in Claude's cloud. Your computer edits files, runs tests and runs a complete copy of the
platform for you to try.

| | What you need |
|---|---|
| **System** | Windows 11 or Linux. On a Mac there is no setup script, so you install the tools yourself (see *On a Mac*, below) |
| **Memory** | 16 GB works; 32 GB is comfortable, because your computer runs every part of the platform at once |
| **Disk space** | **30 GB or more** free. On Windows that is drive `C:` unless you have moved it |
| **Internet** | A steady connection. Publishing an update uploads a few hundred MB per part |
| **A Claude plan** | One that includes Claude Code |

### What to do (Windows)

1. Ask the person who invited you for access to the framework's repository on GitHub, and sign in
   to GitHub in your browser.
2. On the repository's main page, open **`setenv.bat`** and choose **Download raw file**.
3. Double-click the downloaded `setenv.bat`. It checks each tool below and, asking you first,
   installs whatever is missing. Answer **Yes** when it asks.
4. If it asks you to restart the computer, do, then double-click `setenv.bat` again. It carries
   on from where it stopped.
5. When it finishes, it lists two things it can't do for you. Do both:
   - open **VS Code**, click the Claude icon, and **sign in to Claude**;
   - if you want Claude to click through your app in a browser, add **Claude in Chrome** from the
     Chrome Web Store, then type `/chrome` in Claude.

What it installs, and why:

| Tool | What it's for |
|---|---|
| **VS Code** | The editor you work in. Claude sits in a panel beside your files |
| **Claude Code** (a VS Code extension) | Claude itself: it designs, builds, tests, checks and publishes, all from that panel |
| **Git and the GitHub CLI** | Fetch the framework and keep every version of your project safe on GitHub |
| **Node.js** | Runs the framework's setup scripts and tests on your computer |
| **WSL 2 with Ubuntu, then Docker Engine inside it** | Runs a complete copy of the platform on your computer. WSL is Windows' built-in Linux; Docker runs each part of the platform in its own sealed box, called a *container*. You don't need Docker Desktop |
| **Chrome** (optional; it asks separately) | So Claude can open your app and click through it to check its work |

Good to know:

- **It is safe to run again.** Anything already installed is left alone.
  `setenv.bat check` only reports what's there, and installs nothing.
- A tool that was just installed may need a **new window** before it works.

### On Linux

Download **`setenv.sh`** from the same place and run it as your own user: `bash setenv.sh` (it
asks for your password where it needs to install), or `bash setenv.sh check` to only report.

It installs the same tools, using your system's own installer (apt or dnf), plus two more:
- **PowerShell 7**, which the framework's install scripts need on Linux;
- **Docker Engine**, directly, with no WSL.

On a server with no screen, VS Code and Chrome are optional: work from your own computer with VS
Code's *Remote - SSH*. On other Linux distributions it gives you the download pages instead.

### On a Mac

There is no setup script. Install these yourself, for example with Homebrew:
- Git and the GitHub CLI;
- VS Code with the Claude Code extension;
- Node.js (the LTS version);
- PowerShell;
- a Docker engine.

### What to tell Claude

Once VS Code and Claude are working, you can ask Claude to check the rest:

> Check that this computer has everything the framework needs.

### What you will see

Claude runs the setup script's check and tells you what's installed and what's missing, in plain
words. Anything missing, it offers to install, or tells you the one step only you can do (such as
signing in).

### How to check it worked

- The **Claude panel** opens in VS Code and answers you.
- `setenv.bat check` (or `bash setenv.sh check`) reports every tool as present.

### Good habits from day one

- **Keep real data off this computer.** It is for building and trying things with made-up data
  only: never real customers' details, health records or student records. Its settings file
  holds your project's passwords and keys in plain text, because the installer reads it there, so
  keep the computer itself secure. A part of the project that keeps its own small test copy for
  trying things gets that copy's settings file from the installer too, at each install on this
  computer: nobody types passwords into it, and it is never saved in the project's history.
- **Watch the disk.** Each part of the platform takes a few hundred MB, and old versions pile up.
  When space runs low, ask Claude: *"Docker is using a lot of disk; clean up what we no longer
  need."*
- **Times are in UTC.** The build times the platform shows are UTC, so they can look hours off
  your clock.

---

← [How this guide works](user-guide-how-this-guide-works.md) · [NXframework User Guide](USER_GUIDE.md) · [2. Get your own copy of the framework](user-guide-2-get-your-own-copy-of-the-framework.md) →
