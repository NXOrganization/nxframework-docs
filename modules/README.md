# Module guides

One guide per module of the platform. Each says what the module does for you, what you set,
the everyday jobs, how to check it works and what to do when it doesn't. The
[overview](OVERVIEW.md#the-modules) shows how the modules fit together; the
[user guide](USER_GUIDE.md) walks through every job in order.

| Module | What it is | Guide |
|---|---|---|
| router | The public entry point: TLS, subdomains, the landing page, legal pages and `security.txt`. | [Router](modules/router.md) |
| Product | The root service: what the project is for. | [Product](modules/product.md) |
| Support | Error and health intake, the staff desk, security alerts, incidents, autofix. | [Support](modules/support.md) |
| Cerberus | Billing: Stripe, invoices, credit limits and lockout, the ledger, QuickBooks Online. | [Cerberus](modules/cerberus.md) |
| mail | Email: the sending bridge, Cloudflare Email Sending and the Inbox. | [Mail](modules/mail.md) |
| Storage | The S3-compatible object store. | [Storage](modules/storage.md) |
| Installer | Turns `secrets.env` into every stack's settings and brings the platform up. | [Installer](modules/installer.md) |

Each module's maintainer docs (how the code works) are in
`<module>/_my_stuff/generated_docs/`; they are not part of this site.
