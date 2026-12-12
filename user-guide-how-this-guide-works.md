## How this guide works

**You describe the outcome you want. Claude builds it and keeps it working.** You don't need to
know how to program. Claude Code is the AI assistant that works inside your editor: it reads your
project's code and the platform's written rules, asks you about anything that's unclear, shows you
its plan, and changes nothing until you say yes.

So this guide doesn't teach you the code. Each chapter is one job you might want done, and each
one tells you the same four things:

- **When to use it:** the situation the chapter is for.
- **What to tell Claude:** an example of what to type, in your own words. You don't have to copy
  it exactly; say what you want.
- **What you will see:** the questions Claude asks, the plan it shows you, what changes.
- **How to check it worked:** something you can see or try yourself.

**What you start with.** A new project already has a working platform underneath your product:

- **A secure front door**: your web addresses, with the padlock (HTTPS), a landing page, and a
  maintenance page while something restarts.
- **Error reports**: when anything goes wrong, a report reaches a staff desk called Support, with
  personal details removed first.
- **Billing**: Stripe card payments, invoices, usage charges, credit limits and QuickBooks Online,
  handled by the part of the platform called Cerberus.
- **Email and file storage**: mail goes out through Cloudflare, and files are kept in cloud
  storage.

Your product, the part only you can describe, is built on top of that. You write what it should
do in plain language, and Claude builds it, then adds each new feature in a conversation with you.
The result is ordinary code in your own private repository, so anyone you hire can read it.

**Your part** is deciding what the product does, trying what Claude builds, and approving each
step before it reaches real users. Nothing goes to them until you approve it. A change moves
through up to three stages:

- **alpha**: your own computer, with made-up data;
- **beta**: a test server;
- **production**: the real one.

**The chapters**, in the order a new project usually needs them:

1. [Set up your computer](user-guide-1-set-up-your-computer.md)
2. [Get your own copy of the framework](user-guide-2-get-your-own-copy-of-the-framework.md)
3. [Start a project](user-guide-3-start-a-project.md)
4. [Connect outside services](user-guide-4-connect-outside-services.md)
5. [Describe your product and have it built](user-guide-5-describe-your-product-and-have-it-built.md)
6. [Add a ready-made feature](user-guide-6-add-a-ready-made-feature.md)
7. [Add a module or a second product](user-guide-7-add-a-module-or-a-second-product.md)
8. [Change how something works](user-guide-8-change-how-something-works.md)
9. [Fix an error](user-guide-9-fix-an-error.md)
10. [Publish an update](user-guide-10-publish-an-update.md)
11. [Put it on a server](user-guide-11-put-it-on-a-server.md)
12. [Show it to someone](user-guide-12-show-it-to-someone.md)
13. [Take in framework updates](user-guide-13-take-in-framework-updates.md)
14. [Work with other modules and sites](user-guide-14-work-with-other-modules-and-sites.md)
15. [Keep it safe and backed up](user-guide-15-keep-it-safe-and-backed-up.md)
16. [Your first week](user-guide-16-your-first-week.md)

The technical side, for builders and for anyone curious about what happens underneath, is in
[Builders](builders/README.md).

---

[NXframework User Guide](USER_GUIDE.md) · [1. Set up your computer](user-guide-1-set-up-your-computer.md) →
