# Service calls

Every call between the platform's modules — the product to Support, the product to the billing
authority, the billing authority back to the product — is **signed** (`nx-hmac v2`): a key id, a
timestamp, a one-time number and a signature over the method, the path and the body. The receiving
side checks it before reading anything, so a stolen or replayed request is refused.

## What you get

One small file (`nx-hmac.cjs`, no dependencies) copied into each module that calls or is called by
another, with a drift test. Each pair of modules has its own secret, made by the install and kept;
no key is shared by the whole platform.

## Turning it on

Nothing to do: `/new-module` adds it to every module that talks to another, and the install
creates the pair secrets.

## Checking it

A call with a wrong signature, an old timestamp or a repeated one-time number is refused with
the same plain "unauthorized"; the module's tests include the drift test.
