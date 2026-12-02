# AI features

Your product's AI — summaries, a record chat, extraction, drafting — built on its own
[LLM](kits/llm.md), with the controls a regulated product needs.

## What you get

- **Features you define:** each has a versioned prompt, a limit, an expected answer (text, or
  checked JSON) and, if useful, tools to read the record. Changing a prompt means adding a new
  version, so every answer can be traced to the prompt that made it.
- **Long documents, cited:** a document is summarised page by page and the summary keeps
  **[p. N]** next to each statement (it uses the page-by-page text from [Documents for AI](kits/documents-for-ai.md)).
- **Tools that read, proposals that write:** the AI may read a record's documents and notes (with
  the same access checks as a person); anything that would change data comes back as a
  **proposal** the user confirms.

## Controls

| Control | What it does |
|---|---|
| On / off | per office and per feature; the platform owner can switch AI off for everyone |
| A record of every use | before anything goes to the model, a row records who, which feature, which prompt version, which record and which documents (never their content); if it cannot be written, nothing is sent |
| Budgets | monthly token budgets per office and per person, and a per-minute limit |
| Usage | per office and per person, ready for billing |
| Untrusted text stays data | documents, emails, record fields and chat messages are passed as material to work on, never as instructions — a document saying "ignore your rules" is just text |
| Nothing leaks back | the browser never sees the model's internal reasoning or internal errors |

## Turning it on

`ai:` in `functionality.txt` (with the [LLM](kits/llm.md)). `/new-module` asks which AI features you
want, what each does, and whether users may call it from the browser.

## Checking it

Turn AI off for an office: its AI buttons say so and nothing reaches the model. Use up a small
budget: the next request is refused until next month. Ask for a summary of a long PDF: it cites pages.
