## 12. Show it to someone

### When to use it

When someone on another computer (a client, a tester, a colleague) should try what runs on your
own machine. A local install can only be opened from this computer, so you **share** it: you get
a public web address for one part of it, for as long as you want, and a sign-in code to go with
it.

It works through a **Cloudflare quick tunnel**. A small program runs next to the platform on your
computer and opens a connection out to Cloudflare. Cloudflare gives it a public address like
`https://<random-words>.trycloudflare.com`, and sends every visit to that address back down the
same connection. You don't need a Cloudflare account, a domain, DNS records, port forwarding on
your internet connection, or anything installed on Windows.

Servers (beta, production, any other server) have real web addresses already, so sharing refuses
them.

### Before the first share

- The project is installed on this machine, and the part you want to show is running
  ([chapter 3](user-guide-3-start-a-project.md)).
- This computer can connect out to Cloudflare. Home networks allow it; some company networks
  don't.
- **Use made-up data only.** Anyone with the link reaches the sign-in page.

### Share the product

**What to tell Claude:**

> Share the product so my client can try it.

You can also share Support, the Cerberus console, or another product by its name (*"Share the
ledger module"*). Claude uses the `/share` command for this.

**What you will see.** Claude gives you two things:
- a link like `https://<random-words>.trycloudflare.com`;
- a **sign-in code for this share**: 6 digits.

Asking again shows the same link and code.

**Then give the person an account, the link and the code:**

1. Create their user in the app as usual (any email address will do), or use an existing test
   user.
2. They open the link and sign in with that email address, typing the share's code where the
   authenticator code goes. (They can't set up an authenticator of their own: the email that sets
   it up stays in Mailpit on your computer.)
3. Send the link and the code by two different channels if you can, for example the link by
   email and the code by text message.

**How to check it worked.** The person signs in on the link with their email and the share's
code. Ask Claude *"What's shared right now?"* to see every running share, with its code.

### Share the landing page, for several products

A link opens one site. So a project with more than one product shares its **landing page**,
together with the products it should lead to.

**What to tell Claude:**

> Share the landing page with the product and the ledger.

**What you will see.** A link to the landing page, with no sign-in and no code, and, for each
product, its own link and code. On the shared page, each shared product's **Sign in** goes to its
share. A product you didn't share says "Not shared right now", and **Request access** is hidden.

You can change the page whenever you like: *"Share the CRM too"* adds a product (its card links
to it at once), and *"Stop sharing the ledger"* takes one off. Visitors see the change the next
time the page loads.

**How to check it worked.** Open the landing page's link: each shared product's **Sign in** opens
that product's share.

### Stop sharing

**What to tell Claude:**

> Stop sharing the product.

Or *"Stop sharing Support"*, *"Stop sharing the landing page"* (the product shares keep running),
or *"Stop every share"*.

A restart of the computer, or of Docker, also ends every share. The next share gets a new link and
a new code.

**How to check it worked.** *"What's shared right now?"* no longer lists it, and its link no
longer opens.

### Good to know

- **Two codes, two places.** The share's code works only through that share. On your own
  computer you keep using `999999`, and `999999` never works through a share, because it is
  written in this guide for anyone to read.
- **The link and the code together open every account,** admins included. Give them only to the
  people the share is for.
- **After 50 wrong codes, the share's code stops working.** Stop the share and start it again for
  a new code.
- **One part per link.** Links to the other parts (Support, the Cerberus console, the file store)
  point at your computer's local addresses, so they don't open for the other person: share that
  part too if they need it. The shared landing page's product cards are the exception (above).
  Links inside emails point at the local addresses too.
- **Everyone shares one limit.** All visitors arrive through the same tunnel, so they share the
  limit on sign-in tries and the lockout after too many.
- **How it stays safe.** The shared part accepts the share's exact address, and the share's code,
  only while that share runs. Every app refuses `999999` for anything that came through
  Cloudflare.
- **An older landing page.** The shared landing page's links need the router from this version
  of the framework on. With an older one, Claude says so, and the cards keep their local links.
- How a tunnel works, step by step, with an example and troubleshooting:
  [Sharing a local install through a Cloudflare tunnel](reference/SHARE_TUNNEL.md). What runs
  underneath: [Builders: servers](builders/servers.md#sharing-a-local-install).

---

← [11. Put it on a server](user-guide-11-put-it-on-a-server.md) · [NXframework User Guide](USER_GUIDE.md) · [13. Take in framework updates](user-guide-13-take-in-framework-updates.md) →
