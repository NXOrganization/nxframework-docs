# UI kit (`ui_default`)

Every full app uses exactly one UI kit; today that is `ui_default`. A headless service has none.

## What you get

- **The UI standard** (`UI_GUIDELINES.md`): the layout of both shells (desk and sidebar), record
  screens (a rail of sections down the left with a Tools group, never tabs across the top), the
  sign-in card and where each role lands, theme colours for light and dark (and how an imported
  product's old colours map to them), controls and popups, validation, messages, privacy on screen
  and in print (a generated document never names the hosting platform).
- **One popup engine** (`cc-notify.js`): toasts, confirm and prompt dialogs. The browser's own
  `alert` / `confirm` / `prompt` are never used.
- **The assist button** (`cc-assist.js`): one bell, bottom right, on every page — notifications,
  urgent items with acknowledge and escalation, announcements, and **help for every field and
  button** on the page shown.
- **The relay** (`cc-relay.js`): a front desk passes a call or message to the right person on a record.
- **AI labels** (`cc-ai.js`, apps with `ai:` only): "AI-generated" on AI answers, "Needs a person's
  confirmation" on significant ones, and a notice at the start of every AI chat.
- **A help check** (`tools/check-help.js`): the app's tests fail while any field or button has no help.
- **A card-field check** (`tools/check-no-card-fields.js`): the app's tests fail if its screens ever
  ask for a card number, expiry date or security code. Cards are entered only on Stripe's pages
  or in Stripe's own fields, so your platform never handles card data (PCI DSS: the simplest
  self-assessment, SAQ A).

## Turning it on

Nothing to do: every full app gets it. It is copied into the app's `ui/shared/` (and the help
and card-field checks into `tools/`).

## Checking it

The app's tests include a drift test for the copied files, `check-help` and `check-no-card-fields`. In the running app:
the bell is there, its help explains the field you point at, and no browser popup ever appears.

## Another look?

A project can add its own UI kit as `kits/ui_<name>/`; an app then names the one it copies. Keep
the public functions (`nx.alert`, `nx.confirm`, `nx.assist`, `nx.help`, `nx.relay`) the same.
