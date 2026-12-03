# Text messages

Send texts to the people in your product: a "Send a text" button beside a phone number, a
registry of who agreed to be texted, and wording each tenant can adjust. It uses Twilio, and each
text is billed to the tenant per segment through Cerberus.

## What you get

- **Texts from templates only.** Your product defines the messages it sends (an appointment
  reminder, "please call us", a sign-in code). A person sending a text picks one of the messages
  marked for people to send; nobody can type free text, so no record details go out by text.
- **The opt-out line is always added** ("Reply STOP to opt out." / "Responda STOP para cancelar.").
- **Consent first.** A text goes only to a number with recorded consent. If there is none, the
  dialog lets you record it (say how the person agreed), and the registry keeps the history.
  Marketing texts need written consent.
- **STOP works everywhere.** When someone texts STOP, every tenant that texted them stops, and the
  number also goes on the do-not-call list for automated calls. Only the person can opt back in
  (by texting START), or you can record new written consent.
- **Quiet hours.** Texts go out between 8 am and 9 pm where the person is (by area code), except
  messages marked as urgent by the product (a sign-in code).
- **Replies** land on the right tenant's timeline: a tenant's own number, or, on the shared
  number, the tenant that texted that person last. HELP gets an automatic answer with the
  company's name and phone.
- **Each tenant can reword the messages** (administrators), within the placeholders the message
  allows.
- **Billing:** each text, and each reply received, is reported to Cerberus once, in segments (a
  text of up to 160 plain characters is 1 segment; accented characters such as á shorten it to
  70). A text that fails costs nothing.

## Turning it on

Declare texts in `functionality.txt` (`providers: sms_carrier`). `/new-module` copies the kit and
the Twilio files it needs, adds the `sms_carrier` line to the product's rates in Cerberus, and
lists the Twilio keys in `TO_DO.md` (the same four as [phone calls](kits/voice-kit.md#turning-it-on):
`PRODUCT_TWILIO_ACCOUNT_SID`, `_AUTH_TOKEN`, `_FROM_NUMBER`, `_PUBLIC_ORIGIN`). Then:

1. In Twilio, on the number: turn on **Messaging**, and set "A message comes in" to
   `https://<product host>/api/sms/inbound` (HTTP POST).
2. **US numbers:** register an **A2P 10DLC** brand and campaign in Twilio (Messaging →
   Regulatory compliance). Without it, carriers filter the texts. It takes days; start early.
3. In Cerberus → **Service markups**, enter the cost per segment for **Text messages — Twilio**
   (Twilio's price per segment for your country) and your markup.

## Checking it

- Record consent for your own mobile number, send "please call us" from a test record: it
  arrives with the opt-out line.
- Reply HELP: you get the company's name and phone. Reply STOP: the registry shows the opt-out,
  and sending again is refused. Reply START: you can be texted again.
- Cerberus lists one usage per text (`GET /admin/entities/product/usage`).

**Not tested here:** a real text through Twilio. The kit's tests cover everything else.
