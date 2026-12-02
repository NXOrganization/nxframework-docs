# Documents for AI

Every document of a record also gets a **text version** (Markdown), kept up to date as documents
are saved, renamed or deleted. AI — your product's own assistant, or an AI client a user connects
with a short-lived token — reads it **over MCP**, one record at a time, with the same access checks
and audit as a person opening the record.

```
documents: pdf, docx, mcp
```

## The converter

The text is made in a separate **converter** container that holds no secrets and has no outside
network:

| Files | Engine | What you get |
|---|---|---|
| PDF, XPS, EPUB, scans and images | PyMuPDF | headings, reading order and tables; **scans read by OCR** in your product's languages; the text page by page, so answers can cite a page |
| Word, Excel, HTML | markitdown | the text as Markdown |

Turn it on with `PRODUCT_CONVERTER=on` in `Installer/secrets.env`; `/make-it-so` publishes the
converter with the product. A text made from an older version of a document is marked **stale**
(and redone); a page with no text even after OCR is reported, not passed on as empty.

## Licences

PyMuPDF is AGPL-3.0 or commercial (Artifex). It runs unmodified in its own container; have your
counsel confirm that fits your product, or buy the commercial licence.

## Checking it

Upload a scanned PDF to a record: after a moment its text is readable, marked "read by OCR". Ask
an AI client for page 2 of it: you get page 2 only.
