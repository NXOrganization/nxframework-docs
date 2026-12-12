## 3. Start a project

### When to use it

Once, right after you have a fresh copy of the framework (chapter 2,
[clone](user-guide-2-get-your-own-copy-of-the-framework.md)). At the end, the copy is your project:

- it has your project's name everywhere;
- it has its own git repository, the record of every version of your code;
- it runs on your computer;
- it has a checklist, **`TO_DO.md`**, of every step left before it can run on real servers.

In a project that has already been set up, the setup command `/use-framework` is gone from the
project: it removes the project's copy of itself when it finishes. The copy on your computer stays,
but refuses to run in a project that is already set up. This chapter is then the record of what was done, and its later sections
(*Your to-do list*, *Run it on this computer*) still apply.

### Before you start

- **A copy made by clone** (chapter 2). The setup refuses to run:
  - on the framework's own master folder;
  - on a project that was already set up;
  - on a copy that is still linked to a GitHub repository (a *git remote*: the address a copy
    sends its changes to). A copy made by clone has no such link.
- **Optional but useful: your product description**, in `Product\functionality.txt`
  ([chapter 5](user-guide-5-describe-your-product-and-have-it-built.md) shows how to write it). Claude takes
  three things from it: whether the product has web pages (the *product mode*), the tagline for
  your landing page, and a first draft of the compliance answer.
- **Decide, roughly:**
  - the project's **name**;
  - its public **web address** (the *domain*, such as `acme.io`), or "later";
  - **where each stage will run**: alpha usually on this computer
    ([chapter 11](user-guide-11-put-it-on-a-server.md) explains the other places).

### Set it up as your project

#### What to tell Claude

Open the copy's folder in VS Code, start Claude, and type:

> /use-framework

If you already know some answers, you can add them on the same line, for example
`/use-framework Acme acme.io full` (the name, the domain and the product mode). Anything you
leave out, Claude asks for.

#### What you will see

Claude asks its questions in **three short rounds**, because later questions depend on earlier
answers:

| Round | What it asks |
|---|---|
| **1** | The project's **name**. Where **alpha, beta and production** each run: this computer, a cloud provider, or a Linux box. The public **root domain**, or "later" |
| **2** | The **cloud provider** for each "cloud" answer: DigitalOcean, AWS, Azure or Google Cloud. The **product mode**: *full* (web pages and an API) or *headless* (an API only). An *API* is the doorway other programs use to talk to your product. The **slug**: a short lower-case name used in web addresses and file names. The **legal entity**: your company's legal name. The **business address** (or "later") and an optional phone, both shown on your legal pages. The **GitHub owner and repository**: ONE private repository for the whole project, or "later" (see below). Where the **published versions** of your platform are stored on GitHub (the *GHCR namespace and image prefix*). The **admin, support and security-officer emails**, and the admin's name. The **product subdomain**: the first part of your product's web address, `app` unless you name another (the product's own name, for example). The product always lives in the `Product` folder; its own name comes from its description |
| **3** | The **web address of each stage** and, for each real server, its **address and sign-in name**. These are shown as drafts for you to accept or change. **Billing**: Stripe and QuickBooks Online, Stripe only, or none yet. **Compliance**: which of HIPAA, CMIA, FERPA, COPPA and SOPIPA apply (each is optional). **Where your users are**: EU/UK, California or other US states, Brazil, Canada, India, Costa Rica, or other. This picks the privacy laws your legal pages cover; it never limits who can sign up. Whether to turn on Support's **autofix runner**, a helper on your servers that tries to fix reported errors by itself (off or on). Whether to **install Claude's commands** for this project now |

- **"You decide"** is accepted for most questions. Claude then uses the value it drafted, and marks
  it as a default.
- **GitHub "later".** If you have no GitHub account or organization chosen yet, the project uses a
  temporary name made from your slug. `TO_DO.md` tells you how to change it before the first
  upload ([chapter 4](user-guide-4-connect-outside-services.md#the-account-and-the-organization)).

**Then the confirmation.** Before anything changes, Claude shows **one table** with every value,
with the defaults marked, and a list of what will happen. You answer **Confirm** or **Change
something**. Nothing is rewritten, created, deleted or installed until you confirm.

If the run is interrupted after you confirm, type `/use-framework` again: it offers to carry on
from where it stopped.

#### What it changes

| | What happens |
|---|---|
| **Your names** | Every framework placeholder (the template's name, slug, domain, GitHub repository and image names) in every file becomes yours. The product folder stays `Product`. Afterwards the copy is checked: no placeholder may remain |
| **Removed** | The files that only make sense in the framework itself: its plans, its original brief, its framework-only records, the setup command, the tool that publishes the framework's own website, and this computer's session notes. The modules' shared mailbox is emptied |
| **Kept** | The clone, devsite and fork scripts, the ready-made kits, and these documents (the maintainers' guide too, without its framework-only parts), all pointed at your repository |
| **The project's identity file** (`workspace.json`) | Your names and where each stage runs. It also records which version of the framework your copy came from, so you can take in framework updates later ([chapter 13](user-guide-13-take-in-framework-updates.md)) |
| **The settings file** (`Installer\secrets.env`) | Built again from scratch. **Every secret is new**: every key the platform makes for itself is made fresh, and a value copied from another project is never kept. If one matches the framework's own, setup stops. Your names, addresses and choices are filled in. Every account of an outside service (Stripe, Cloudflare, file storage, email, Anthropic…) is left empty for you ([chapter 4](user-guide-4-connect-outside-services.md)). Values are never shown |
| **A key for reaching servers** | Made only when some stage runs on a real server. Otherwise it is made later, when you first choose a server |
| **Git** | ONE new repository for the whole project, with one first save and **no link to GitHub yet**. If git doesn't know your name and email, Claude asks for them |
| **Claude's commands** | The project's commands are added to your Claude settings. Claude shows you each difference first and keeps a backup of anything it replaces. If you chose "later", this becomes a `TO_DO.md` item |
| **`README.md`** | Its introduction to the framework is replaced by one about your project |
| **Your legal pages** | Filled in with your business details, the date they take effect, and the switches from your billing, compliance and user-region answers. They are built once to prove they work ([legal pages](user-guide-4-connect-outside-services.md#legal-pages-notices-and-launch-checks), chapter 4) |
| **`TO_DO.md`** | At the top of the project: every step left that needs you, with your real values filled in |

It ends with a short summary and the next step: usually installing alpha on this computer (below).

#### How to check it worked

- **`TO_DO.md`** is in the project's top folder, with your project's name and web addresses in it.
- **The setup won't run twice.** If you type `/use-framework` again, it refuses, because the
  project is already set up.
- Ask Claude:

  > What's left on my TO_DO list?

  Claude reads the list back to you, starting with *Run it on this computer* when alpha is local.

### Your to-do list

`TO_DO.md` is a checklist with your own values filled in. Tick each item as you go. Whenever you
change where a stage runs, Claude adds a section to it.

Its order, and where each step is explained:

1. **Run it on this computer**, when alpha is local: [below](#run-it-on-this-computer).
2. **Moving to a real server**, one block per service:
   - [GitHub](user-guide-4-connect-outside-services.md#github), [your domain, Cloudflare and email](user-guide-4-connect-outside-services.md#your-domain-cloudflare-and-email),
     [file storage](user-guide-4-connect-outside-services.md#file-storage),
     [Stripe, QuickBooks Online and Anthropic](user-guide-4-connect-outside-services.md#stripe-quickbooks-online-and-anthropic),
     [compliance](user-guide-4-connect-outside-services.md#compliance) and
     [legal pages, notices and launch checks](user-guide-4-connect-outside-services.md#legal-pages-notices-and-launch-checks), all in
     chapter 4;
   - servers, the admin emails and the first install on a server, in
     [chapter 11](user-guide-11-put-it-on-a-server.md).
3. **Documents:** `/document-codebase` in each module, then `/document-docx`. The first writes the
   technical notes for each part of the platform; the second turns them into one Word document.
4. **Left over from the setup:** anything it skipped or couldn't do. For example:
   - the *deny-list* check (a scan for names that must never appear in a project), if it couldn't
     run;
   - tests it didn't run (Cerberus's tests need a local database);
   - commands not installed;
   - an empty admin name, or the business address;
   - a server key not made;
   - a public domain left for later.

Every value you are asked for goes into the settings file, `Installer\secrets.env`. The framework
ships only the names of the settings, never values ([chapter 10](user-guide-10-publish-an-update.md)).

### Run it on this computer

The local install is the whole platform on your computer, for building and trying things with
made-up data. What this computer needs to run it is in [chapter 1](user-guide-1-set-up-your-computer.md); what a
local install supports, compared with a server, is in [chapter 11](user-guide-11-put-it-on-a-server.md).

#### What to tell Claude

> Install alpha on this computer.

Or type the command `/install alpha --local-build`.

#### What you will see

- **Docker first.** The platform runs in Docker Engine (chapter 1 set it up). If it is missing, the
  install sets it up itself.
- **It builds every part from your folders**, since nothing has been published yet, then starts
  the platform.
- **The padlock, once.** The first install makes a local *certificate authority*: a small file,
  `Installer\local-ca.pem`, that lets your browser trust the padlock on your local web addresses.
  - **Windows:** the install trusts it for you, for your user only, with no administrator rights
    needed. Windows shows a security prompt once: answer **Yes**. Later installs skip this while
    it is still trusted. If it fails, the install prints the exact command to run yourself, with
    your folder filled in, for example:
    `Import-Certificate -FilePath "D:\Projects\Acme\Installer\local-ca.pem" -CertStoreLocation Cert:\CurrentUser\Root`.
    Restart the browser if it was open.
  - **Mac:** add the file to the System keychain and set it to *Always Trust*.
  - **Firefox:** turn on its *enterprise roots* setting.

  Without this, Chrome stops on its privacy-error page for `https://<slug>.localhost`, and
  Claude's browser checks can't get through.

#### Open the sites

Replace `<slug>` with your project's slug:

| Address | What it is |
|---|---|
| `https://<slug>.localhost` | The landing page |
| `https://app.<slug>.localhost` (or your product subdomain) | Your product. A maintenance page until a product exists |
| `https://support.<slug>.localhost` | Support, the error-report desk |
| `https://cerberus.<slug>.localhost/console/` | The Cerberus console, for billing. The bare `cerberus.` address is for other programs only, and answers "404, not found" |

#### Sign in with 999999

A local install has no real mailbox, so on this computer the sign-in code is always **`999999`**.
Enter your admin email and `999999` on the Support login and the Cerberus console login (and on
your product's login, once it exists). You don't need an authenticator app.

**It works only on a local install**, for the person at this computer:
- the installer turns it on only for a local install;
- each app also refuses it unless its own web address ends in `.localhost`;
- so it never works on beta or production, nor through a share, which has its own code. To show
  your local install to someone elsewhere, see [chapter 12](user-guide-12-show-it-to-someone.md).

To try the real authenticator sign-in instead, the set-up emails still arrive in **Mailpit**, at
`http://localhost:8025`. Mailpit catches every email a local install sends, so none reaches a real
person.

#### Connect Chrome

If you added *Claude in Chrome* in [chapter 1](user-guide-1-set-up-your-computer.md), Claude can now open
your app and click through it. `/audit-end-to-end` and every browser check use it to try the real
app.

#### How to check it worked

- The landing page opens at `https://<slug>.localhost` **with the padlock**, and no privacy
  warning.
- You can sign in to Support and to the Cerberus console with your admin email and `999999`.
- Ask Claude:

  > Open the local site in Chrome and check that everything is up.

### Good to know

- **Test data only.** Never put health records or real student records on this computer
  ([chapter 1](user-guide-1-set-up-your-computer.md), *Good habits*).
- **The settings file is yours alone.** Never paste it or send it (chapter 2, *Good to know*).
- The technical details (the setup's checks, which files it changes, the install command behind
  each step) are in [Builders: setting up a project](builders/setup.md).

---

← [2. Get your own copy of the framework](user-guide-2-get-your-own-copy-of-the-framework.md) · [NXframework User Guide](USER_GUIDE.md) · [4. Connect outside services](user-guide-4-connect-outside-services.md) →
