# Kits

A **kit** is ready-made, tested code that a product attaches on an optional basis. You declare
what you want in `functionality.txt`; `/new-module` copies in exactly those kits — nothing else —
and a drift test keeps each copy identical to the framework's, so a fix in a kit reaches every
product on its next re-copy. Kits live in the framework's `kits/` folder.

**Only the kits you use go into your product's image.** A headless service carries no UI kit, an
app without Word documents has no Word editor, and no kit's tests, docs or build sources ever ship.

| Kit | What your product gets | Turn it on (`functionality.txt`) | Page |
|---|---|---|---|
| UI (`ui_default`) | The standard look, popups, the assist button (notifications, help on every page), the relay | every full app | [UI](kits/ui-default.md) |
| Documents | PDF viewing and form filling, a Word editor, a video viewer — and the record's folders and files | `documents: pdf, docx, video` | [Documents](kits/documents.md) |
| Record features | Notes, activities (tasks and a timeline), appointments (calendar, reminders), workflow | `record features: notes, activities, appointments, workflow` | [Record features](kits/record-features.md) |
| Combined PDF | One PDF from several of a record's documents (PDFs and Word documents), in your order, filled forms printed as filled, optionally marked DRAFT; adds about 300 MB to the app's image | `documents: …, combine` | [Documents](kits/documents.md) |
| Documents for AI | Every document as text — scans read by OCR, page by page — readable by AI agents over MCP | `documents: …, mcp` | [Documents for AI](kits/documents-for-ai.md) |
| Document dashboard | The documents of every record a user may open on one page and as dashboard panels: tags (with an inbox), types, correspondents, custom fields, saved views as a table or as cards with thumbnails, bulk edit | `documents: …, docboard` | [Document dashboard](kits/docboard.md) |
| LLM | A self-hosted language model in your product's own containers, on every target | `ai: general`, `legal` or `medical` | [LLM](kits/llm.md) |
| AI features | Summaries, chat and other AI features on that model, with switches, budgets and an audit | comes with `ai:` | [AI features](kits/ai-features.md) |
| Snippets | Short triggers that expand to text as people type (`;sig` → a signature), shared per tenant and personal per user | `snippets: yes` | [Snippets](kits/snippets.md) |
| Billing for paid providers | Each use of a paid service (AI tokens, phone calls and numbers, a voice agent, printed mail) sent to Cerberus, which prices it and puts it on the tenant's invoice | comes with `ai:` or a paid provider when the product bills its tenants | [Billing for paid providers](kits/billing-kit.md) |
| Phone calls | A 📞 button beside every phone number: your phone rings first, then you are connected; each call billed to the tenant | `providers: voice_carrier` | [Phone calls](kits/voice-kit.md) |
| AI phone calls | An AI assistant calls the person about a record, says it is an AI, and leaves a draft you review and apply | `providers: voice_carrier, voice_agent` | [AI phone calls](kits/voice-kit.md#ai-phone-calls) |
| Dictation | A 🎤 beside text boxes: speak and the words appear; billed per minute | `providers: speech_to_text` | [Dictation](kits/voice-kit.md#dictation) |
| Phone numbers | Numbers from Twilio held for a tenant; each number billed to that tenant once a month, and released when the tenant is removed | `providers: phone_number` | [Phone calls](kits/voice-kit.md) |
| Text messages | Texts from templates with the opt-out line, a consent registry, STOP/START/HELP, replies on the right tenant; billed per segment | `providers: sms_carrier` | [Text messages](kits/sms-kit.md) |
| Letters by post | A record's document mailed as printed letters (First-Class, Certified), one per recipient and never twice, with an address check; billed per letter | `providers: mail_lob` | [Letters by post](kits/mail-kit.md) |
| A paired phone | Each user pairs their phone by QR code; "From phone" puts photos into a record's documents; optional calls and texts from the phone; an Android app with your product's name | `record features: phone` | [A paired phone](kits/phone-kit.md) |
| Service calls | Signed calls between the platform's modules | always (every module that talks to another) | [Service calls](kits/service-calls.md) |

## How a kit is attached

1. Say what you want in `functionality.txt` (the options are in [the user guide, chapter 5](user-guide-5-describe-your-product-and-have-it-built.md#what-you-can-choose)).
2. `/new-module` shows the kits it will copy before building, copies them, wires them up and adds
   the drift test. For data a kit needs from you — note types, a workflow, AI features — it asks.
3. Some kits also run their own container (the converter for documents-for-AI, the LLM). Those are
   switched on in `Installer/secrets.env` (`PRODUCT_CONVERTER=on`, `PRODUCT_LLM=on`) and published
   by `/make-it-so` with the product.

## Changing a kit

Change it in the framework's `kits/` folder, run its tests, then re-copy it into the products that
use it — never edit a product's copy (its drift test fails). In a project made from the framework,
kits are framework code: decide first whether the change is project-specific, a general fix to
send to the framework, or a recorded local change (the maintainers' guide explains how).
