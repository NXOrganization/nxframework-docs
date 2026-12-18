## 7. Add a module or a second product

### When to use it

- You want a **second product** on the same platform, at its own address.
- Your product needs a **second face**: the same product, shown differently at a second address.
- You have a product that **already exists** elsewhere and want to bring it in.
- You want your users' **phone app** built and published.
- Your product keeps **medical images** (X-rays and other scans), through the optional imaging
  module.
- Two or more parts of your project turn **Word documents into PDFs**, and should share one
  converter (the optional conversion module).

A *module* is one part of the platform with its own folder, such as your product, Support or
Cerberus.

### What a second product gets

One project can run several products on the same platform. They **share** the router (the front
door), Support, Cerberus, mail and file storage. Each product **has its own** address, its own
published version, its own database, its own storage space and its own place in billing. Cerberus
is built for several products: each product is a separate line of income, not a separate
company.

Each product is its own module, with its own notes for Claude, its own sessions and its own
publishing. Products talk to each other only through a handoff (a written request from one
module's session to another's, [chapter 14](user-guide-14-work-with-other-modules-and-sites.md)) or through an
API, never by reaching into each other's folders.

### Add a second product

**What to tell Claude.**

> Add a second product to this project, called Clinic, at clinic.<my domain>. Here is what it
> does: …

**What you will see.**
1. **A new folder** beside `Product`, at the top of your project, named for the product (for
   example `Clinic`). The first product's folder may be renamed too; the project records which
   folder is the first product's.
2. **Its own description file** in that folder, written with you exactly as in chapter 5, and its
   own **address** (the first product's is `app.` unless you changed it).
3. **The build**, with `/new-module` run in that folder (chapter 5). It builds the module and
   registers it with the platform: the installer learns to run it and keep it updated, Support
   gets a row for its errors, Cerberus gets it as a billing entity (when it is billed), and the
   settings file gets its keys. It also puts it on the router: its address, its name on the
   security certificate, and a card on the landing page.

**The landing page** is just the platform's name, its tagline, one card per product (with *Sign
in*, or "API only" for a product with no screens) and the *Request access* box. With no products
it says "Products are coming soon".

**How to check it worked.** Ask Claude to install alpha with a local build again
(`/install alpha --local-build`), then open `https://<its address>.nxframework.localhost`. The
landing page shows its card.

<a id="where-a-new-module-needs-the-router"></a>

### A module with its own address needs the router too

The router keeps its site settings and the landing page inside its own published version, so a
new address (say `reports.<your domain>`) only works once a rebuilt router is running.

- **On this computer**, installing with a local build (`/install alpha --local-build`) does it.
- **On a server**, Claude publishes both the router and the new module (`/make-it-so` in each),
  moves them to beta or production (`/promote`), then installs (`/install <env>`), which also
  renews the security certificate with the new address ([chapter 10](user-guide-10-publish-an-update.md) and
  [chapter 11](user-guide-11-put-it-on-a-server.md)).

Your first product needs none of this: `app.` comes ready.

### A second face of the same product

A product with two faces (for example a filing tool for some tenants and the whole application
for others) is **not** a second product. It is the same running product at a second address.

**What to tell Claude.**

> Give the product a second address, filing.<my domain>, for the filing tool.

**What you will see.** Claude adds the address's first part (here `filing`) to the project's
settings and installs again. The router serves it exactly like the main address, from the same
running copy of the product, and it goes on the security certificate and the storage's list of
allowed addresses. On a server it also needs its own DNS record (the entry that points a name at
your server), unless your catch-all `*` record already covers it. The install stops if the name is
already used by the platform or another module.

**Changing the first product's address** (from `app.` to something else) is a change to the same
settings, followed by an install. Ask Claude.

**How to check it worked.** Open the new address: you see the product, in its second face.

### Bring in a product that already exists

A product built earlier, or outside the framework, comes in with **`/import-module`** instead of
`/new-module`. You give it where the product is (a folder, a GitHub repository, or a git address)
and the folder it should go into. The source is only read, never changed.

**What to tell Claude.**

> Import our existing booking app from GitHub into a new module called Booking.

**What you will see.**
1. **A plan.** Claude counts the source's history and drafts a **name map**: its old brand name,
   web addresses, image owner and setting names, each beside this project's name. Other names it
   finds (a partner's address, a feature's setting names) are listed but switched off until you
   switch them on. It also names any settings file ever saved in the source's history: its
   values come along with that history, so **change every secret it held**. If the product has
   screens, it asks whether to **keep its own look**. Kept, the product keeps its look, recorded
   as an approved departure from the standard look (pop-ups, page help and accessibility still
   apply). Converted, the work gets a step that restyles it to the standard. Or you decide later,
   at the gate.
2. **The import**, once you confirm the map. The whole history arrives in the new folder (each
   file's old changes are still there), the names are replaced inside that folder, and the module
   is recorded as *converting*, which means it installs on alpha only. The project lists it as a
   module. Nothing else changes, and nothing is saved to GitHub until you say so.
3. **The conversion report.** Every platform rule, either met or a gap (with the file and line),
   and every place where the module talks to Support, Cerberus, the legal pages, the health check
   or the version label in a way that doesn't follow the platform's agreement. Its last section
   splits the work into steps, one session each.
4. **The gate.** When the work is done, ask Claude to run the gate. It passes when there is no gap
   and no old name left, the module's tests, the API check and its run on alpha pass, and no
   framework file was changed. Then the module becomes *active* and installs on beta and
   production too. A rule the module may keep breaking is not a gap once it is recorded and
   approved, with what differs, why, and who approved it on which date. A departure nobody
   approved fails the gate.

**How to check it worked.** The conversion report has no gaps left, and the gate says the module
is active.

### Build and publish the phone app

If your product has a **paired phone** (chapter 6), people install an **Android app** that carries
your product's name. Each project builds, signs and publishes its own.

**What to tell Claude.**

> Build the phone app, sign it with our own key, and publish it.

**What you will see.**
1. **Its settings checked.** When the project was set up, the app got its package id (the app's
   permanent name in Android: `com.<your project's short name>.phone`, with any hyphen turned into
   `_`), its display name and your addresses. **The package id can never change after the first
   release.**
2. **The build.** It needs Java (JDK 17) and the Android SDK; Android Studio has both. The app's
   tests run first.
3. **Signing with your project's own key.** Claude makes the key once and puts its passwords in a
   file that is never saved to GitHub. **Keep a copy of both somewhere safe, off this computer.**
   Every update must be signed with the same key; otherwise every phone has to reinstall the app
   and pair again.
4. **Publishing** at `https://apps.<your domain>/phone`. App downloads are turned on once
   ([chapter 10](user-guide-10-publish-an-update.md)), then the app file goes into the download area. Each new
   version gets a higher version number, and phones then offer the update.

**How to check it worked.** On a phone, open `https://apps.<your domain>/phone`, install the app
and pair it ([A paired phone](kits/phone-kit.md)).

### Medical images (the imaging module)

A product that keeps clinical images (X-ray, CT, MR, ultrasound: DICOM files) can use the
framework's **imaging** module. It has no screens of its own: it stores the images, finds them
again by patient, date or type, and hands them back. Only your product's server talks to it, each
call signed with the product's own key and limited to one tenant. The images themselves go to
your file storage, and the list used to find them goes to the module's own database. Your product
shows the images; a preview in the browser is labelled "not for diagnosis", with the original file
as a download.

It is **off** until you turn it on.

**What to tell Claude.**

> Our product needs to store and show X-rays. Turn on the imaging module.

(When the product is first built, Claude asks about medical images; answer yes.)

**What you will see.**
1. **It is switched on** for the product, for every environment or for one. Claude copies the
   part that talks to imaging into the product and adds imaging to the project's modules.
2. **It is published once and installed.** The install creates the service, its database (backed
   up every night with the others, [chapter 15](user-guide-15-keep-it-safe-and-backed-up.md)), its storage
   space (`imaging` unless you name another), its own storage key, and the signing keys between
   the product, imaging and Support. Support then watches it and files its errors under
   **Imaging**.
3. **On a server's storage** (beta and production, at an outside storage provider), you first
   create the storage space and a key that can reach only it, and put the key in the settings
   file (`IMAGING_S3_ACCESS_KEY`, `IMAGING_S3_SECRET`). Then choose how the images are encrypted
   at rest: by the storage itself (`IMAGING_S3_SSE=AES256`, or `aws:kms` with
   `IMAGING_S3_SSE_KMS_KEY_ID`), or, only when the provider already encrypts the whole storage
   space, `IMAGING_ALLOW_UNENCRYPTED=1`. With neither, the install stops. Storage on this computer
   needs nothing (the install sets the opt-out for you: keep this computer's disk encrypted).

**Deleting.** The product deletes a study, or erases a whole tenant that leaves, through the
imaging service. The study can't be found from that moment, and never comes back from a restore.

**Backups.** The images are in the storage space, which the nightly backup does not copy: protect
it with the storage's own versions or copies (on this computer: back up the storage's data). If
the database is lost, the list used to find images can be rebuilt from the storage.

**Turning it off again.** Ask Claude to switch imaging off (`/disable-module imaging`). The next
install removes its containers and keeps its images, its database and its settings, so turning it
back on starts it again on the same data.

**Fair limits.** Its limits keep one tenant, or one misbehaving caller, from blocking the others:
- each tenant gets a fair share of the upload and retrieval slots;
- a whole batch of uploads has five minutes;
- an image whose descriptive details are oversized is refused (the product shows it as refused);
- a search that matches too much is refused until it is narrowed;
- one tenant's broken uploads slow only that tenant's uploads, never anyone else's;
- a delete and an upload into the same study wait for each other, and the product waits out a
  busy service before trying a delete again.

The defaults suit a normal product.

**How to check it worked.** Store a test image in a record (made-up data only) and open it again:
the preview is labelled "not for diagnosis", and the original file downloads.

### Word documents to PDF, shared (the conversion module)

A product that makes one PDF from several documents turns its Word documents into PDF with a
program called LibreOffice, which makes the product about 300 MB bigger. That is fine for one
product. When **two or more** parts of your project do it (your product and a second product, say),
they can share the framework's **conversion** module instead: one copy of LibreOffice for the whole
project, and smaller products.

It has no screens and no web address. Only your products' servers talk to it, each call signed
with that product's own key and naming the tenant it is for. It takes a Word document (DOC, DOCX,
ODT or RTF), hands back the PDF, and keeps nothing: the document is never stored or written to its
log, and its working files are wiped as soon as the PDF goes back.

It is **off** until you turn it on.

**What to tell Claude.**

> Our product and our second product both make PDFs from Word documents. Share one converter.

(When a new part of the project is built with *Combine*, Claude asks where its Word documents are
turned into PDFs, and recommends the shared converter when another part already does it.)

**What you will see.**
1. **It is switched on.** Claude adds the conversion module to the project's modules, copies the
   small part that talks to it into each product that uses it, and takes LibreOffice out of those
   products.
2. **It is published once and installed.** Claude publishes it once (`/make-it-so` in `convert`).
   The next install starts it and gives each product that uses it its signing keys. Support then
   watches it and files its errors under **Document conversion**. It needs no settings, storage or
   web address of yours.

**If it is busy or stopped.** A PDF that needs a Word document waits briefly and then says the
converter is busy, or not available, and to try again. PDFs that are already PDFs still combine.

**Limits.** A document up to 20 MB, one minute for each conversion, one at a time with up to eight
waiting. Ask Claude to change one if your documents need it (`CONVERT_MAX_MB`,
`CONVERT_TIMEOUT_SEC`, `CONVERT_CONCURRENCY`, `CONVERT_QUEUE` in the settings file).

**Turning it off again.** Only once no product uses it: ask Claude to switch the products back to
their own LibreOffice first, then to switch the conversion module off (`/disable-module convert`).

**How to check it worked.** In a record, combine a Word document (made-up data only) with a PDF:
the combined PDF has both, and the product's image no longer carries LibreOffice.

### Good to know

- The technical side (the files and settings a second product or a second face changes, the
  import's name map and report, the phone app's build commands, the imaging module's
  containers, settings and limits, and the conversion module's) is on [Builders: the product](builders/product.md#more-than-one-product).

---

← [6. Add a ready-made feature](user-guide-6-add-a-ready-made-feature.md) · [NXframework User Guide](USER_GUIDE.md) · [8. Change how something works](user-guide-8-change-how-something-works.md) →
