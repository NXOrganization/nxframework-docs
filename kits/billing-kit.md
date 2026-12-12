# Billing for paid providers

When your product uses a service that costs money per use — the AI model, phone calls, a voice
agent, phone numbers, printed letters — the billing kit tells the billing console (Cerberus) about
each use. Cerberus prices it, adds your markup and puts it on the tenant's next invoice. Your
product never holds a price.

## What you get

One small file copied into your product (`server/lib/billing/billing.js`, with a drift test). It
checks each event, keeps it in a list in the database until Cerberus has it (so an outage never
loses a charge), signs it and sends it. Events carry counts and ids only — never a name, an
address, a phone number or any content.

| Service | Billed per | Where the price comes from |
|---|---|---|
| AI (the self-hosted model, or Anthropic) | token | Cerberus → Service markups → **Model prices**: your price per 1M input and output tokens for each model (for the self-hosted model, set it to cover the server) |
| Phone calls (Twilio) | minute | Cerberus → Service markups: the unit cost per minute |
| Voice AI agent (ElevenLabs) | minute | the same, per agent minute |
| Phone numbers (Twilio) | number per month | the same, per number per month |
| Printed mail (Lob) | piece | Lob bills you for each letter itself, but does not say what a letter cost, so the tenant's price comes from your price sheet: your Lob plan's prices, copied in ([Letters by post](kits/mail-kit.md)) |

On top of each, the markup and fixed amount you set (Service markups, the product's rates on
**Apps**, or one tenant's own rates).

## Turning it on

It comes with `ai:` when the product bills its tenants, and with any paid provider in
`functionality.txt` (phone calls, a voice agent, printed mail). `/new-module` copies it, adds the
service's line to the product's rate table in Cerberus and lists the provider keys to put in
`Installer/secrets.env` in `TO_DO.md`. Card processing fees are not passed on: Cerberus pays
them (see the knowledge rule `card-fees.md` before changing that).

## Checking it

- Cerberus's admin API lists each use with its tenant (`GET /admin/entities/product/costs` and
  `/usage`); held ones are also reported to Support.
- An AI model with no price yet has its uses **held**, never billed at $0; enter its price under
  Model prices and they are billed at the next hourly retry.
- With Cerberus stopped, the product keeps working; the uses are sent when it is back.
