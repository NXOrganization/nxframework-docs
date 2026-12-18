# Documents

Two kits work together: the **document tools** (`doc-kit`) that open files, and the **documents
part of the record features** (`record-kits/documents`) — the record's folders and files and the
server side that stores them.

## What you get

| Kind (`documents:`) | Tool | What a user can do |
|---|---|---|
| `pdf` | PDF viewer (PDF.js) | view PDFs, fill PDF forms with the record's values one click away, see what is still missing |
| `docx` | Word editor | edit Word documents in the browser, insert the record's values, fill `{{field}}` templates |
| `video` | video viewer | play videos with captions |
| `combine` | (server) | make one PDF from several of a record's documents — PDFs and Word documents (`.docx`, `.doc`, `.odt`, `.rtf`), in your order, filled forms printed as filled, optionally marked DRAFT and numbered per page |
| any of them | the documents panel | the record's folders: upload (drag and drop), open, download, rename, move, delete, new folder |

- **Saving is safe:** every save keeps the previous version in a read-only `archive/` folder, and a
  document changed by someone else meanwhile is refused instead of overwritten. The tool then offers
  Reload: it opens the latest version and drops what you changed in this tab (no draft is kept), so
  the page is no longer marked as having unsaved changes.
- **Uploads are checked:** only allowed file types, and the file's real content must match its type
  (a renamed program is refused); active content (HTML, SVG, scripts) is never accepted. Files go
  through a virus scan (a product without one says so explicitly).
- **Every read and change is audited**, and only people who may open the record see its documents.
- **Templates and forms are filled on the server** (`docx`, `pdf`): what could not be filled — an
  empty value, a choice the form does not offer, a value too long — is listed, never dropped.
  A Word template can **repeat** a table row or a paragraph once per item of a list (invoice lines,
  the parties served): `{{#lines}}` in the row's first cell and `{{/lines}}` in its last cell, or both
  in one paragraph. The same markers as docxtemplater, so such templates move over unchanged.
- **One bad document stops a combined PDF** and is named; nothing is left out silently.

## Turning it on

```
documents: pdf, docx        (any of pdf, docx, video, combine; mcp adds Documents for AI)
```

Only the tools you list are copied into the app (the Word editor's fonts only with `docx`).
`combine` adds LibreOffice to the app's image (about 300 MB) to turn Word documents into PDF. When
two or more modules of the project convert, they share the optional conversion module instead
(`converter: shared`; the user guide's chapter 7, *Word documents to PDF, shared*), and only the
small client `convert-client.js` is copied into each.

## Checking it

Upload a PDF to a record, open it, change something, close the tab — it is saved; open it in two
tabs and save both — the second is told someone else changed it; delete it — a copy is in
`archive/`; try to upload an `.html` file — refused.
