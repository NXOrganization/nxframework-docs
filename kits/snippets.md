# Snippets

People type a short **trigger** in any text field of your product, and it turns into longer text:
`;sig` becomes a signature, `;addr` the office address, `;today` today's date. The text expander
is **espanso-js**, a browser port of the espanso desktop tool, from the framework's espanso kit.

## What you get

- **Tenant snippets**, shared by everyone in the tenant, kept in a **Snippets** section of the
  tenant settings by the people who may change settings.
- **Personal snippets** each user keeps in their own preferences. A personal snippet with the same
  trigger as a tenant one wins for that user.
- **Plain text only**, with a few safe extras: a fixed value, today's date in any format, or a
  random choice from a list. No formatting, no HTML, nothing read from the page or the clipboard.
- **Works everywhere people type** in the app — single-line fields, text areas and rich editors —
  except password fields and fields that hold secrets, masked values, card numbers or one-time
  codes.
- A new or changed snippet works at once, without reloading the page.

## Turning it on

```
snippets: yes
```

`/new-module` asks who may edit the tenant's snippets and for any starter snippets.

## The licence

espanso-js is **GPL-3.0-or-later**, like espanso itself. Your app sends it to every user's browser,
so its source code must stay available to them: it is in your project's repository
(`kits/espanso-kit/`), and you publish it or provide it on request. Have your counsel confirm this
before launch; the product's third-party notices list it for review.

## Checking it

Add a tenant snippet `;hi` → `Hello there`; type `;hi` in a record's text field — it becomes
*Hello there*. Add a personal `;hi` → `Hi!` — you now get *Hi!*, a colleague still gets *Hello
there*. Type `;hi` in the password field of the sign-in page — nothing happens.
