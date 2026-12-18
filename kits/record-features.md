# Record features

Five optional parts for your product's **record** (its main entry — a case, a patient visit, a
shelf item): notes, documents, activities, appointments and workflow. Attach any of them; each
works alone, and together they feed each other (a ready workflow step becomes a task, a new note
shows on the timeline).

```
record features: notes, activities, appointments, workflow, phone     (documents come with the documents line;
                                                                 phone: see A paired phone, phone-kit.md)
```

They appear as tabs in the record's detail page.

## Notes

A notes feed per record: typed notes (your product's types), pinned notes first, search, and
**private notes** only their author sees. Only the author edits a note (a manager can, for shared
notes); every edit keeps the earlier version; deleted notes are kept, hidden. Notes are plain
text — nothing in a note can run as code. Notes written by the system (an email, an integration)
land in the same feed.

**With HIPAA or CMIA there are no shared notes.** When your project's compliance includes `hipaa`
or `cmia`, every note is seen only by the person who wrote it: the page offers no "Who sees it"
choice, and a note can't be made shared. Notes the system writes (an email, an integration) go to
the one person they are for. Shared notes written before the setting stay as they were. Adding or
removing `hipaa` or `cmia` takes effect at the next install.

## Documents

The record's folders and files — see [Documents](kits/documents.md).

## Activities

Tasks with assignees, a due date and a result; **My tasks** across records; and the record's
**timeline** — notes added, documents added, appointments, workflow steps done, tasks completed.
A task exists only once it is saved. Tasks made by the workflow or by deadlines are made once per
step and stay removed if a manager removes one. Optional time entries, locked once billed.

## Appointments

Each record's appointments and a month **calendar** across records (only records you may open).
Attendees are people of your office, guests need a valid email. **Reminders** arrive through the
bell, once per person, at each appointment's lead time (again if it moves). Download any
appointment as an `.ics` file for your own calendar. **Dates of the record** (a hearing, a
deadline) can become appointments that move when the date changes and disappear when it is cleared.

## Workflow

A process your product defines: steps, decisions with branches, parallel paths that join, due
dates from each step's duration, and the role a step is assigned to. The server checks every move:
only a ready step can be completed, a decision needs one of its branches, and a step cannot be
reopened once later steps are done. Every move is recorded with who made it. A workflow with a
mistake in it (a step pointing nowhere, a loop, a step nobody can reach) stops the app at start-up
instead of misbehaving later.

`/new-module` asks for what each part needs: note types, appointment types and the record dates
that become appointments, and your workflow as a list of steps.

## For everyone

Every action checks that you may open (or change) that record; read-only roles see but cannot
change; every read and change is audited; two people changing the same thing at once never
silently overwrite each other — the second is asked to reload.
