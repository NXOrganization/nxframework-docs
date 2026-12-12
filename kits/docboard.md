# Document dashboard

The documents of **every record** a user may open, in one place, and on the dashboard. Each document
gets labels: a title, its own date, coloured **tags** (one of them can be the **inbox** tag, put on
every new document until someone marks it reviewed), a **type**, a **correspondent** and your own
**custom fields** (text, numbers, amounts with a currency, dates, yes/no, choices, links, links to
another document).

```
documents: pdf, docboard
```

It needs the record's documents (they come with the `documents` line). `/new-module` asks whether
cards show a picture of the first page (thumbnails); the default is yes.

## What your users see

- **Documents** (a page of its own): every document they may open, filtered by tags, type,
  correspondent, dates, custom fields and text, sorted, as a **table** or as **cards**. Each filter
  is a chip they can remove. **Details** shows a document's labels; people who may change the
  record can change them there.
- **Saved views**: a filter with its sort and look, saved by name. A view can be **on the
  dashboard** and **in the menu**; a Manager can share one with everyone (each person still sees
  only their own documents). Built in: **Recently added** and, when there is an inbox tag, **Inbox**.
- **Dashboard panels**: each view on the dashboard is a panel with a count, **Show all** and its
  first documents. Each person orders their own panels (drag the handle, or Move up / Move down in
  its menu) and can hide one.
- **Changing many at once**: select documents (or all that match the filter, at most 1000; the count
  is shown first), then add or remove a tag, set the type, correspondent or a custom field, or
  **Mark reviewed** (out of the inbox). Each is confirmed first; afterwards the documents that
  were not changed are listed with the reason.
- **In a record**: the record's documents show their tags, and a **Cards** button shows a folder as
  cards.

## What it never does

- It never shows a document of a record the person may not open: lists, counts, panels and
  thumbnails all use the same access as search, and every row is checked again.
- A list that failed to load says so, never "no documents"; a count that failed says "count
  unavailable", never 0.
- A label is changed only by someone who may change the record. Every change, and every list of
  documents, is in the audit.

## Who manages the lists

Tags, types, correspondents and custom fields are your organisation's lists. Everyone who reads
documents sees them; Managers and up change them (the product can name other roles).

## Licences

The document dashboard itself uses only permissive licences (MIT, Apache-2.0, Zlib). Thumbnails are
drawn with PDF.js and a canvas library in a separate, limited process; the dashboard has no
GPL-family code. Other kits do (Snippets is GPL, Documents for AI uses an AGPL library). The licence
of every part of the platform is recorded in your project's `PROVENANCE.md` and
`THIRD_PARTY_NOTICES.md`, at its root.

## Checking it

Upload a PDF to a record: it appears on the Documents page and in **Recently added**, with a
thumbnail after a moment. Tag it; filter by that tag; save the filter as a view on the dashboard;
the panel's count equals the list's total. Sign in as someone who may not open that record: the
document is in none of their lists or counts.
