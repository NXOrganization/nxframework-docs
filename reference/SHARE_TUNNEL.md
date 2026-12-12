# Sharing a local install through a Cloudflare tunnel

How to show a project running on your own machine (the `local` target) to someone on another
machine, what happens underneath, and what to do when it does not work. The short version is in
the user guide, [Sharing a local install](user-guide-5-operations.md#sharing-a-local-install); the rule the
modules follow is knowledge/remote-share.md.

## What a Cloudflare tunnel is

A local install lives at `https://<slug>.localhost` and its subdomains. Those names only work on
your own machine, and nothing outside can connect in: there is no public address, and your router
or firewall would block it anyway.

A **Cloudflare tunnel** turns that around. A small program, `cloudflared`, runs next to the
platform and opens an **outgoing** connection to Cloudflare. Cloudflare gives that connection a
public `https://` address, and every visit to the address is sent back down the same connection
to your machine. Nothing listens for incoming traffic, so no port is opened and no firewall rule
changes.

The platform uses Cloudflare's **quick tunnels**:

- **No account, no setup.** No Cloudflare login, no domain, no DNS record and no token.
- **A random address**, like `https://relaxed-demo-words.trycloudflare.com`, new every time a
  share starts. It cannot be chosen or kept.
- **For testing and demos.** Cloudflare offers quick tunnels with no uptime guarantee and with
  limits on concurrent requests; they are not for production traffic. Cloudflare also documents
  that quick tunnels do not carry server-sent events, so a page that updates live (Support's
  error list) may need a manual refresh.

## How the platform sets one up

`/share <module>` (product when no module is given), or `.\deploy.ps1 share <module>` from the
`Installer\` folder, does everything. A product with extra hosts (`PRODUCT_ALIASES`) shares one
of them with `/share product <label>`; the product has one share at a time. Nothing is installed on Windows: `cloudflared`
runs as a container in the same Docker engine as the platform (inside WSL on Windows).

```
 remote browser ──https──▶ Cloudflare ◀──outgoing── share-product ──https──▶ router-app ──▶ product-app
 (any network)            relaxed-demo-words        (cloudflared,            (Host: app.<slug>.localhost)
                          .trycloudflare.com         nxframework-shared)
```

1. It checks the environment's target is `local` and its domain is `*.localhost`. A server
   target is refused: it already has a public address.
2. It starts the container `share-<module>` from a pinned `cloudflare/cloudflared` image, on the
   platform's Docker network. The tunnel forwards to the router (`https://router-app:443`) with
   the module's local name (`app.<slug>.localhost` for the product, `support.` or `cerberus.`
   for the others), so the router sends the visit to the right app. The router's certificate is
   checked against the project's local CA; only the public CA certificate is given to the
   container, never its key.
3. It reads the random address from the tunnel's log (it waits up to 60 seconds).
4. It creates the share's own random 6-digit sign-in code (kept for as long as the share runs).
5. It tells the module about both. Behind the tunnel the browser reports the share's address as
   its origin, while the app sees its local name; an app that compares the two (Support's
   approval pages, the product's sign-in and every write) would refuse every request. The
   address is written into the module's settings as `SHARE_ORIGINS`, the code as
   `SHARE_SIGNIN_CODE`, and the app container is recreated. (Cerberus's console compares a token
   rather than origins for its writes; it uses the address only to recognise sign-ins that came
   through the share.)
6. It prints the address, the code and the caveats.

`share stop <module>` removes that container, forgets the address and recreates the module without
it; `share stop` alone does it for every share. `share status` lists what is shared.

Any module the install runs with a host of its own can be shared: `product`, `support`,
`cerberus`, and each **registered module** by its `key` (`/share ledger`; it tunnels to the host
its landing card uses, else its first subdomain).

## Sharing the landing page (several products)

A quick tunnel serves **one host**. A project with one product shares that product; a project
with several shares its **landing page** and the products the page should lead to:

```powershell
.\deploy.ps1 share site product ledger   # the page, plus product and ledger (each its own link + code)
.\deploy.ps1 share crm                   # later: add crm; its card on the shared page links to it
.\deploy.ps1 share stop ledger           # take ledger off; its card says "Not shared right now"
.\deploy.ps1 share stop site             # end the page; the product shares keep running
```

With Claude: `/share site product ledger`, `/share crm`, `/share stop ledger`, `/share stop site`.

```
 remote browser ──▶ <words>.trycloudflare.com ──▶ share-site ──▶ router-app (Host: <slug>.localhost) ── the landing page
        │                                                          reads /shared/share-links.js
        └── clicks "Sign in" on a card ──▶ <other words>.trycloudflare.com ──▶ share-ledger ──▶ router-app ──▶ ledger-app
```

- `share-site` forwards to the apex (`<slug>.localhost`). The page has no sign-in, so the site
  share has **no code**; each product shared with it has its own code, printed beside its link.
- On every share start and stop, `share.sh` rewrites `share-links.js` in the router's `modules`
  folder (mounted read-only into the router, served at `/shared/share-links.js`, never cached):
  the page's share address and the address of each module shared right now, by module key. Only
  public tunnel addresses go in it, never a code.
- The page uses those links **only when it was opened through the site share**. There, a card
  whose product is shared links to its share; one that is not says "Not shared right now"; the
  Request access form is hidden (its backend accepts only the real apex address). Opened on your
  machine, the page is unchanged.
- Changes show at the visitor's next page load: no restart of the router or the products.
- The links file is served by the router image from this version on. With an older router image
  the share still starts, the tool warns, and the cards keep their local (dead) links until a
  newer router image is installed (`/framework-update`, `/make-it-so router`, `/install`).

## An example tunnel

Take a project named **Acme** (slug `acme`), installed locally, whose product is at
`https://app.acme.localhost`. The quickest way to put it on the internet is one `cloudflared`
command run on the same machine:

```
cloudflared tunnel --url https://localhost:443 --http-host-header app.acme.localhost --origin-server-name app.acme.localhost --no-tls-verify
```

What each part does:

| Part | Meaning |
|---|---|
| `tunnel` with no name | A **quick tunnel**: no account, a random `https://<words>.trycloudflare.com` address, printed in the output. |
| `--url https://localhost:443` | Where visits are delivered: the platform's router, which listens on port 443 of this machine. |
| `--http-host-header app.acme.localhost` | The router chooses the app by the name in the request. Visitors ask for `<words>.trycloudflare.com`, which the router does not know, so the tunnel rewrites the name to the product's local name. Use `support.acme.localhost` or `cerberus.acme.localhost` to show those instead. |
| `--origin-server-name app.acme.localhost` | The name the tunnel asks for when it opens the TLS connection to the router, so the router presents the certificate for `*.acme.localhost`. |
| `--no-tls-verify` | Accept that certificate without checking it. It is signed by the project's own local CA, which `cloudflared` does not know. |

The page loads, but this hand-run tunnel stops short in three ways:

- **Sign-in fails with *Cross-origin request refused*.** The browser says it comes from
  `https://<words>.trycloudflare.com`; the product sees `app.acme.localhost`, and its same-origin
  guard refuses the mismatch. Nothing told the product to trust the tunnel's address.
- **Nobody remote can sign in anyway.** `999999` is refused through any tunnel, and a remote
  person has no authenticator. Only `share` creates the code that lets them in.
- **It needs `cloudflared` installed on the machine** (on Windows:
  `winget install Cloudflare.cloudflared`) and a terminal kept open.
- **Nothing stops it** when you switch the engine to another project; it would then publish that
  project.

`deploy.ps1 share product` runs the same tunnel, finished. For Acme it is equivalent to:

```
docker run -d --name share-product --restart no --network acme-shared \
  --label nx.project=acme --label nx.share=product \
  -v /var/lib/acme/share/ca.pem:/etc/nx-share/ca.pem:ro \
  cloudflare/cloudflared:2026.11.2 tunnel --no-autoupdate \
    --url https://router-app:443 \
    --http-host-header app.acme.localhost \
    --origin-server-name app.acme.localhost \
    --origin-ca-pool /etc/nx-share/ca.pem
```

followed by creating the share's sign-in code, writing the address and the code into the product's settings (`SHARE_ORIGINS`, `SHARE_SIGNIN_CODE`) and recreating
the product. The differences from the hand-run command:

- it runs **inside Docker** next to the platform, so nothing is installed on Windows, and it
  reaches the router by its container name (`router-app`) instead of through `localhost`;
- it **checks** the router's certificate against the project's local CA (`--origin-ca-pool`)
  instead of turning the check off (`--no-tls-verify`);
- the product **trusts the tunnel's exact address** while the share runs, so sign-in and every
  write work;
- remote people can **sign in** at all: with the hand-run tunnel there is no way in (no
  authenticator, `999999` refused), with `share` they use the share's own code;
- `--restart no` and the `nx.project` label: it never comes back after a reboot, and an install
  of another project stops it.

Run as `.\deploy.ps1 share product`, the end of the output looks like this:

```
  ============================================================================
  product is shared at:

      https://relaxed-demo-words.trycloudflare.com

  Sign-in code for this share:  483 920

  Remote people sign in with an active user's email and THIS code (no
  authenticator needed). Give the link and the code only to them, ideally by
  different channels: together they open every account, admins included.
  * TEST DATA ONLY. Never show real people's records through a share.
  * 999999 does not work through the share; the code above does not work on
    this machine. ...
  ============================================================================
```

## Set-up, step by step

Before the first share:

- **The project is installed locally** (`/install alpha`, with `ALPHA_TARGET=local`) and the
  module you want to show is running. For the product, that means a product exists and is
  installed.
- **This machine can reach Cloudflare.** `cloudflared` asks for the address over https (port
  443), then carries the traffic on outgoing port 7844 (UDP, falling back to TCP). A home
  network almost always allows it; some locked-down corporate networks do not (see
  Troubleshooting).
- **Docker can pull** `cloudflare/cloudflared` from Docker Hub (only the first time).

Then, from the project's `Installer\` folder:

```powershell
.\deploy.ps1 share product            # or: support, cerberus   (add -Env alpha if needed)
```

or ask Claude for **`/share`** (product; `/share support`, `/share cerberus` for the others), which
shows just the link and the code. The last lines print the address and the share's sign-in code:

```
  product is shared at:

      https://relaxed-demo-words.trycloudflare.com

  Sign-in code for this share:  483 920
```

Running the same command again prints the same address and code while the share runs. Several
modules can be shared at once, each with its own address and code.

## Giving someone access

A remote person cannot set up an authenticator: their set-up email lands in Mailpit on your
machine, and a local install has no outbound mail until the project has a real domain. So each
share has **its own sign-in code**, printed with the link:

1. **An account.** Create their user in the app as usual (any email address), or let them use an
   existing test user.
2. **The link and the code.** Send them the share address and the share's 6-digit code, ideally
   by two different channels (the link by email, the code by message or on a call).
3. **Sign in.** They open the link, enter the user's email and the share's code where the
   authenticator code goes.

How the code behaves:

- It works **only through this share**: not on your machine (use `999999` there) and not
  through any other tunnel.
- `999999` is **refused** through the share. It is written in the framework's docs, so anyone
  could try it.
- It lasts as long as the share. `share stop`, a reboot or a Docker restart end it; the next
  share gets a new address **and a new code**. `share status` shows the current code.
- After **50 wrong codes** through the share it stops working, so nobody can guess it. Stop
  and start the share for a new one.
- Together, the link and the code open **every account, admins included**. Give both only to
  the people the share is for.

## Stopping a share

```powershell
.\deploy.ps1 share stop product       # stops one share (site, product, support, cerberus or a module key)
.\deploy.ps1 share stop               # stops every share
.\deploy.ps1 share status             # what is shared right now
```

With Claude: `/share stop` (product), `/share stop support`, `/share stop site`, `/share stop all`,
`/share status`.

A share also ends when its container stops: a reboot, a WSL or Docker restart, or `wipe.sh`. It
never restarts on its own, so a forgotten share does not come back after a reboot. The next
`share` gets a new address; tell the person the new one.

## What a remote person can and cannot do

- **Can:** sign in with the share's code and use the shared module like a local user.
- **Cannot:** open links to the other subdomains (Support, the Cerberus console, the object
  store's file links), because those point at `*.localhost`. Share those modules too if needed;
  each gets its own address. (On a shared landing page, the product cards follow the shares.)
- **Shares one rate limit.** Everyone using a share reaches the app from the tunnel's address,
  so they share the sign-in attempt limits and lockout. A few people at once is fine; many failed
  sign-ins lock out all of them for a while.
- **Sees test data only.** Anyone who has the address reaches the sign-in page. A local install
  never holds real people's records (PHI, student records, client files), and a share must not
  change that.

## Why it is safe to leave on for a demo

- `999999` is refused for anything that arrived through Cloudflare. Cloudflare adds its own
  headers to every request it forwards (`Cf-Ray`, `Cdn-Loop`, …) and a visitor cannot
  remove them; the apps also refuse a request whose origin or host is not a `*.localhost` name.
  (`Cf-Connecting-Ip` is not one of the signs: the router sets it on every request, local ones
  too.)
- Signing in through the share needs the link **and** the share's random code, which only you
  hold. The code works only through that share's exact address, and 50 wrong guesses switch it
  off (a one-in-twenty-thousand chance of a lucky guess).
- The share's address is trusted only on a local install and only as an exact match. It is
  written into the module's settings only while that share runs; after a reboot the old,
  now-dead address stays there until the next `share`, `share stop` or install rewrites the
  settings. It leads nowhere by then (Cloudflare never hands the same random address out again
  in practice); run `share stop` to clear it anyway.
- The address is random and unlisted, but treat it as public: anyone who sees it can reach the
  sign-in page.

## Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| `share is for a LOCAL install only` | The environment's target is a server. | Servers already have a public address; share only `local`. |
| `<module>-app is not running` | The module is not installed or has stopped. | `/install alpha` (or start the module), then share again. |
| `No tunnel address after 60s` and a log with `failed to dial` / `connection refused` / `timeout` | The network blocks outgoing connections to Cloudflare. | Try another network (a phone hotspot proves it), or ask IT to allow outgoing port 7844 (UDP and TCP) and 443 to Cloudflare. |
| Log shows `x509` / `certificate` errors | The local CA changed (a re-install after `wipe.sh --certs`) while the share ran. | `.\deploy.ps1 share stop`, then share again. |
| The page shows *Cross-origin request refused* | The module's guard does not know the address: the share was started by hand (not `deploy.ps1 share`), or a product built before this rule does not read `SHARE_ORIGINS` yet. | Use `deploy.ps1 share`; for an older product, apply `knowledge/remote-share.md` in its session. |
| `999999` is refused | Expected through a share. | Use the share's code (`share status` shows it). |
| The share's code is refused | Mistyped, an old code (the share was restarted), 50 wrong codes reached it, or the user is not active. | `share status` for the current code; if it was used up, `share stop` and share again. Check the user is active. |
| The share's code is refused on this machine | Expected: it works only through the share. | Use `999999` locally. |
| The maintenance page | The product is not installed (the router shows it for a missing app). | Install the product, then share again. |
| The address stopped working | The share stopped (reboot, Docker restart, `share stop`). | Share again and send the new address. |
| Live lists do not update | Quick tunnels do not carry server-sent events. | Refresh the page. |

## Not provided: a fixed address

A quick tunnel's address is random. A fixed one (say `demo.<your domain>`) needs a **named**
Cloudflare tunnel: a Cloudflare account, a domain on Cloudflare, a tunnel token and a DNS route.
The framework does not set that up yet. Once a project has its real domain, a beta or production
server is usually the better place for a standing demo.

## Do not run cloudflared by hand

The hand-run command in [An example tunnel](#an-example-tunnel) is there to show what a share
is, not to use: the app does not trust its address (writes fail with *Cross-origin request
refused*), it skips the certificate check, and nothing stops it when another project takes over
the engine. Always use `deploy.ps1 share`.
