## 6. Add a ready-made feature

### When to use it

When your product needs something many products need: documents, appointments, AI, phone calls,
text messages, letters by post. Much of what a product can do comes as **kits**: ready-made,
tested parts that Claude copies into your product when your description asks for them, and only
then.

Kits are added when the product is first built (chapter 5), or later, when you ask for one.

### What the kits give you

| Kit | Turn it on by asking for… | What it gives |
|---|---|---|
| [UI](kits/ui-default.md) | nothing: every full app has it | the standard look, pop-up messages, the assist button, help on every page |
| [Documents](kits/documents.md) | documents | PDF, Word and video tools; the record's folders and files |
| [Record features](kits/record-features.md) | record features | notes, activities, appointments, a workflow (and a paired phone: [A paired phone](kits/phone-kit.md)) |
| [Documents for AI](kits/documents-for-ai.md) | documents readable by AI | every document as text (scans read by text recognition), for AI to read |
| [Document dashboard](kits/docboard.md) | a document dashboard | the documents of every record you may open, on one page and as dashboard panels: tags, types, your own fields, saved views as a table or as cards with small pictures, changing many at once |
| [LLM](kits/llm.md) | AI | a language model of your own, running in the product's own containers |
| [AI features](kits/ai-features.md) | AI | AI features, each with a switch, a budget and a record of every use |
| [Snippets](kits/snippets.md) | snippets | short triggers that expand to text as people type (licence: GPL-3.0-or-later) |
| [Service calls](kits/service-calls.md) | nothing: always there | signed calls between the platform's modules |
| [Billing for paid providers](kits/billing-kit.md) | billing, with AI or a paid service | each AI use and each paid service's charge reported to Cerberus, and kept until it is delivered |
| [Phone calls](kits/voice-kit.md) | phone calls | a 📞 button beside phone numbers: your phone rings, then you are connected; billed per minute |
| [AI phone calls](kits/voice-kit.md#ai-phone-calls) | phone calls and an AI voice agent | an AI assistant calls the person about a record, says it is an AI, and leaves a draft you review and apply |
| [Dictation](kits/voice-kit.md#dictation) | dictation | a 🎤 beside text boxes: speak and the words appear; billed per minute |
| [Text messages](kits/sms-kit.md) | text messages | texts from templates with the opt-out line, a record of who agreed to receive them, and STOP / START / HELP replies; billed per message part |
| [Letters by post](kits/mail-kit.md) | letters by post | a record's document mailed as printed letters through Lob, one per recipient and never twice. Lob bills you; the price each tenant pays comes from your own price sheet |
| [A paired phone](kits/phone-kit.md) | a paired phone (a record feature) | each user's own phone, paired by scanning a QR code: photos into a record's documents, calls and texts from the phone |

All of them, with what each needs: [Kits](kits/README.md).

**Only what you use is copied in.** A product carries nothing from a kit it doesn't use: a service
with no screens has no UI kit, an app without Word documents has no Word editor or its fonts, and
a kit's tests, documentation and build files never go into your product.

**A fix to a kit reaches you.** Each copy is checked against the framework's own, so when a kit is
fixed, your product gets the fix the next time the kit is copied in.

### What to tell Claude

Say what you want your users to be able to do; you don't need the kit's name:

> Add appointments to our records, with reminders.

> Let staff send text messages to customers from a record.

### What you will see

- Claude names the kit that does it and adds the matching choice to your product's description
  (chapter 5).
- It asks for what the kit needs from you: the kinds of note or appointment, the steps of a
  workflow, the AI features you want, which texts the product sends.
- It shows you the list of what it will copy in **before it builds anything**, and waits for your
  OK.
- Some kits run a part of their own beside your product (the converter for documents read by AI,
  the language model). Those are switched on in the project's settings file and published with
  the product.
- A kit that uses a paid outside service (Twilio for calls and texts, ElevenLabs for the voice
  agent and dictation, Lob for letters) needs an account with that service. Connecting outside
  services is [chapter 4](user-guide-4-connect-outside-services.md).

### How to check it worked

Each kit's page ends with a short **Checking it** section: something you can try in the running
app, such as booking a test appointment or uploading a scanned PDF and reading its text. Install
the product on this computer again (chapter 3), then try it.

### Good to know

- **Licences.** Each kit's page says which licence its parts are under, and every one is recorded
  in the files `PROVENANCE.md` and `THIRD_PARTY_NOTICES.md` at the root of your project. Have your
  lawyer look at snippets (GPL-3.0-or-later) and at the PDF engine behind documents read by AI
  (AGPL-3.0, or a paid licence) before launch. Some AI models need their licence accepted before
  they are used ([LLM](kits/llm.md)).
- **Paid services are billed to your tenants** with your markup, through Cerberus (chapter 5,
  *What you can choose*).
- **Changing your mind about a kit later** is [chapter 8](user-guide-8-change-how-something-works.md).
- How kits are copied, kept identical and kept out of the product's image:
  [Builders: the product](builders/product.md#kits-underneath).

---

← [5. Describe your product and have it built](user-guide-5-describe-your-product-and-have-it-built.md) · [NXframework User Guide](USER_GUIDE.md) · [7. Add a module or a second product](user-guide-7-add-a-module-or-a-second-product.md) →
