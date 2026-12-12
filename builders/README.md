# Builders

The technical side of the platform, for people who build on it or want to know what happens
underneath. The [user guide](USER_GUIDE.md) doesn't need any of this: Claude reads it for you.
Detail goes in the existing reference pages (such as the [devsite reference](reference/DEVSITE_REFERENCE.md)) and the [module pages](modules/README.md);
these pages point there.

| Page | Goes with | What it holds |
|---|---|---|
| [Getting a copy](builders/copies.md) | chapters 1 and 2 | how the setup scripts install each tool; what clone, devsite and fork do, file by file |
| [Setting up a project](builders/setup.md) | chapters 3 and 4 | what `/use-framework` changes; GitHub, the domain, Cloudflare, email, storage, Stripe, QuickBooks Online, Anthropic and compliance, underneath |
| [The product description](builders/spec.md) | chapter 5 | the description file's format and every option, with its exact syntax, and the full example |
| [The product](builders/product.md) | chapters 5, 6 and 7 | what `/new-module` builds, what the platform gives a product, the kits, a second product, the phone app and the imaging module, underneath |
| [Working with Claude](builders/working.md) | chapters 1, 8, 9 and 16 | what Claude knows when a session starts, rules and memory, the commands, playbooks and stages, tests |
| [Releases](builders/releases.md) | chapters 10 and 13 | images, names and tags; installs and stacks; the settings file; Watchtower; framework updates, underneath |
| [Servers](builders/servers.md) | chapters 11 and 12 | each target and provider in detail, sizing, installs, moving between targets, sharing a local install |
| [Modules](builders/modules.md) | chapter 14 | service calls and their signatures, events, error intake, handoffs, the registration file |
| [Operations](builders/operations.md) | chapter 15 | backups, the database capture tool, the webmail's nightly backup, incidents, patching, sign-in and the idle lock |
| [Where things live](builders/where-things-live.md) | every chapter | every file and folder, and what it is for |
