# Letters by post

Mail a document from a record as a printed letter: a "Mail letters" button beside the document,
the people to send it to, and the mail class. Lob prints and posts each letter, and each one is
billed to the tenant through Cerberus.

## What you get

- **One letter per recipient.** The composer lists the people the record has addresses for; an
  incomplete address is shown but cannot be ticked. You can add a recipient by hand.
- **Check address.** For an address you type, Lob says whether it is deliverable and suggests a
  corrected form. The suggestion is shown; it is used only when you click "Use the suggested
  address".
- **Mail class:** First-Class, Certified, or Certified with a return receipt (your product may
  offer Registered too). Color printing only when the account allows it; two-sided by default.
- **A confirmation** lists every recipient and address before anything is mailed: a printed
  letter cannot be recalled.
- **Never mailed twice.** Sending the same document to the same person again is refused as
  "already mailed". If Lob did not answer (a timeout), trying again within a day is safe: Lob
  recognises the retry and does not print a second letter. After a day, an administrator checks
  Lob's dashboard and releases the letter before it can be sent again.
- **Tracking.** Each letter's status follows Lob's updates: mailed, in transit, delivered,
  returned to sender.
- **Billing:** each letter is reported to Cerberus once, when it enters the mail. A letter Lob
  rejects or cancels costs nothing.
- **Health and legal records:** an account marked as holding them can mail letters only when your
  company has a business associate agreement (BAA) with Lob.

## Turning it on

Declare letters in `functionality.txt` (`providers: mail_lob`). `/new-module` copies the kit, adds
the `mail_lob` line to the product's rates in Cerberus, and lists two keys in `TO_DO.md`:
`PRODUCT_LOB_API_KEY` and `PRODUCT_LOB_WEBHOOK_SECRET`. Then:

1. In Lob's dashboard → **API Keys**: put the **test** key (`test_…`) in `Installer/secrets.env`
   for alpha and beta, and the **live** key (`live_…`) for production. The test key prints and
   mails nothing, and costs nothing.
2. In Lob → **Webhooks**: add `https://<product host>/api/letters/webhook` for the letter events
   (at least *created*, *mailed*, *in transit*, *delivered*, *returned to sender*, *rejected*,
   *failed*, *deleted*, and their *certified* forms). Copy the webhook's **secret** into
   `PRODUCT_LOB_WEBHOOK_SECRET`.
3. **The price sheet.** Lob does not say what a letter cost, so copy your plan's prices from
   Lob's pricing page into the product's price file (cents): the first sheet in black and white
   and in color, each extra sheet, the large-envelope charge (over 6 sheets), and the Certified /
   return receipt fees. Update it when your plan or Lob's prices change; a letter the sheet cannot
   price is held (and reported) until it can.
4. In Cerberus → **Service markups**, set your markup for **Physical mail — Lob**.
5. Each tenant sets a **return address** in its settings; without one, nothing is mailed.

## Checking it

- With the test key, mail a test document to yourself: the composer says "Test mode", and the
  letter appears in Lob's dashboard (test) with its PDF.
- Send it again: it is refused as already mailed.
- With the live key on production, mail one letter to yourself: Cerberus lists its cost when Lob
  reports it mailed (`GET /admin/entities/product/costs`).

**Not tested here:** a real letter through Lob. The kit's tests cover everything else with a
scripted Lob.
