# Phone calls

A 📞 button beside every phone number in your product. Click it, say yes, and your own phone
rings; when you answer, you are connected to the number you clicked. The person you call sees
your company's number, not yours. It uses Twilio, and each call is billed to the tenant per
minute through Cerberus.

## What you get

- **The button**, on every phone field (fields marked `type="tel"`, or named phone, mobile,
  cell, fax). If calling is not set up, the button opens your device's own dialler instead.
- **Your number comes from your profile.** The call always rings the number saved on your own
  user profile; nobody can make it ring someone else's phone first. No number on your profile →
  the button tells you to add one.
- **North America only** by default. A tenant can turn on international calling in its settings
  (expensive international numbers are how stolen accounts make money, so it starts off).
- **A call about a record** (a client's phone, say) is allowed only when you can see that record,
  and it is written to the audit log first.
- **Privacy:** the product keeps the last 4 digits of each number with the call, never the whole
  number, and never puts a number in logs, error reports or billing.
- **Billing:** Twilio charges for both halves of the call (your phone and the number you called).
  Each half is reported to Cerberus once, when it ends, in whole minutes (61 seconds = 2 minutes).
  A call nobody answered costs nothing.

## Turning it on

Declare phone calls in `functionality.txt` (`providers: voice_carrier`). `/new-module` copies the
kit, adds the `voice_carrier` line to the product's rates in Cerberus and lists these keys for
`Installer/secrets.env` in `TO_DO.md`:

| Key | Where to get it |
|---|---|
| `PRODUCT_TWILIO_ACCOUNT_SID` | Twilio Console → Account → API keys & tokens → Account SID (starts with `AC`) |
| `PRODUCT_TWILIO_AUTH_TOKEN` | the same page → Auth token. Use the **test** credentials until you go live: they place no real calls |
| `PRODUCT_TWILIO_FROM_NUMBER` | Twilio Console → Phone Numbers → buy a number with Voice; written as `+1XXXXXXXXXX`. This is the number people see |
| `PRODUCT_PUBLIC_ORIGIN` | your product's public address, e.g. `https://app.<your domain>`: Twilio calls the product back here |

Then, in Cerberus → **Service markups**, enter the cost per minute for **Voice carrier — Twilio**
(Twilio's price per minute for your country) and your markup.

## Checking it

- Click 📞 on a test record with your own mobile number on your profile: your phone rings, then
  the number is called.
- After the call, Cerberus lists one usage per half of the call (`GET
  /admin/entities/product/usage`), with the tenant and the minutes.
- With Twilio's test credentials nothing is dialled; the tests in `kits/voice-kit/tests` cover the
  rest without any real call.

# AI phone calls

A button on a record that has an AI assistant call the person, ask the product's questions, and
leave you a **draft** of what it learned. You review the draft and apply the values you want.
It uses Twilio for the call and ElevenLabs for the voice; the words come from your product's own
AI model, with its usual audit and budgets.

- **Before the call:** you confirm the person agreed to be called. The product then checks the
  tenant's do-not-call list, the person's local calling hours (by their area code; an unknown
  area code is not called) and the tenant's AI switch. Any failure means no call.
- **The agent says it is an AI** in its first words.
- **"Don't call me again"** puts the number on the tenant's do-not-call list.
- **The draft** is labelled AI-generated and nothing is written to the record by itself. A value
  that would replace one already on the record starts unticked. Applying is audited.
- **Privacy:** the full number is kept only until the call is processed, then only the last 4
  digits. No audio or transcript is stored by the kit or written to logs.
- **Billing:** the phone leg is `voice_carrier` (Twilio minutes), the conversation is
  `voice_agent` (ElevenLabs minutes), and the model's turns are ordinary AI token usage.

# Dictation

A 🎤 beside text boxes: speak, and the words go where the cursor is. With ElevenLabs set up the
audio is transcribed by ElevenLabs (and, where the field asks for it, tidied by your product's AI;
the field is then marked AI-generated). Without it, the browser's own recogniser is used, and the
button has a dashed border so you can tell. Each dictation is billed as `speech_to_text` in whole
minutes (at least 1). The audio is never stored.

## Turning them on

Declare them in `functionality.txt` (`providers: voice_carrier, voice_agent` for AI calls,
`speech_to_text` for dictation). `/new-module` copies the kit, adds the Cerberus lines and lists
these keys for `Installer/secrets.env` in `TO_DO.md`:

| Key | Where to get it |
|---|---|
| `PRODUCT_ELEVENLABS_API_KEY` | ElevenLabs → Developers → API keys → Create (allow speech to text and agents). Use a development workspace until you go live |
| `PRODUCT_ELEVENLABS_AGENT_ID` | ElevenLabs → Agents → your agent → its ID (AI calls only) |
| `PRODUCT_ELEVENLABS_WEBHOOK_SECRET` | ElevenLabs → Agents → Settings → Post-call webhook pointing at `https://<product host>/api/call/agent/webhook` (transcription); copy its secret |
| `PRODUCT_ELEVENLABS_LLM_KEY` | a random value you make (24+ characters, e.g. `openssl rand -hex 24`); enter the same value as the agent's Custom LLM API key |

Set up the agent in ElevenLabs: **LLM** = Custom LLM, URL
`https://<product host>/api/call/agent/llm/v1`, API key as above; **audio** input and output
μ-law 8000 Hz; a **data collection** item `do_not_call` (boolean) plus your product's own; and
allow **first message** overrides in its security settings (the product sends the AI disclosure
as the first line).

Then, in Cerberus → **Service markups**, enter the cost per minute for **Voice agent —
ElevenLabs** and **Speech to text — ElevenLabs**, and your markup.

**Not tested here:** a real call, conversation or transcription. Try them with development
accounts before turning them on for tenants.
