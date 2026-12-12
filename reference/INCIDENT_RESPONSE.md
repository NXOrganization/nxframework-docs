# Incident response: the first 72 hours

What to do when personal information may have been exposed, changed, lost or made unavailable: a
stolen password, a leaked key, a bug that showed one tenant's records to another, a lost laptop
with a database capture on it, an attacker in a server. It is written for the operator on duty
and the people they call.

> **This is a runbook, not legal advice.** The deadlines below summarise the laws the legal pages
> can be switched on for (`router/legal/legal.json` `flags`), as of December 2026. Laws change,
> and the facts decide which apply. **Counsel decides who is notified and when.** The operator's
> job is to contain the incident, keep the evidence and start the clocks.

## Contents

1. [Roles](#_1-roles)
2. [The first hour](#_2-the-first-hour)
3. [Contain it](#_3-contain-it)
4. [Keep the evidence](#_4-keep-the-evidence)
5. [Our role decides who we tell](#_5-our-role-decides-who-we-tell)
6. [The clocks](#_6-the-clocks)
7. [Deciding to notify](#_7-deciding-to-notify)
8. [Notice templates](#_8-notice-templates)
9. [Afterwards](#_9-afterwards)

## 1. Roles

Name these people before launch, and write their contacts where the person on duty will find
them at 3 a.m. (not only in a system that might be down). One person may hold more than one role
in a small company; nobody holds all of them.

| Role | Who | Does |
|---|---|---|
| **Incident lead** | the operator on duty, until handed over | runs the response, keeps the log (§4), decides on containment |
| **Security officer** | `SECURITY_OFFICER_EMAILS` in `Installer/secrets.env` | is told at once; owns the assessment and the record of the incident |
| **Counsel** | your lawyer, or outside counsel on call | decides whether, whom and when to notify; reviews every notice before it is sent |
| **Executive** | an owner or officer of the company | approves notices and any public statement; speaks for the company |
| **Technical help** | whoever knows the affected module | finds the cause, fixes it, proves the fix |

## 2. The first hour

1. **Start the log** (§4). Write the time you learned of it, and from whom. Every clock in §6 runs
   from when the company became **aware**, and that time will be asked for.
2. **Tell the security officer and counsel.** A phone call, not only an email. Then the executive.
3. **Stop it getting worse** (§3). Containment comes before investigation; don't wait to understand
   everything.
4. **Keep the evidence** (§4) before anything is rebuilt, restored or rotated over it.
5. **Write down what you know and don't know:** what happened, when it started, which systems,
   which tenants, which kinds of data (§7), roughly how many people. "Unknown" is an answer.
6. **Don't** contact the attacker, delete logs, wipe a machine, or tell tenants or users anything
   before counsel agrees on the words. Don't speculate in chat channels or tickets that many people
   can read.

## 3. Contain it

Pick what fits. Each is reversible; prefer the narrowest one that stops the harm.

| Problem | Lever |
|---|---|
| A module is leaking or being abused | Stop its container on the server (`docker stop nxframework-product-app`, `support-app`, `cerberus-app`, …). The router keeps running and shows that subdomain's maintenance page; the other modules are untouched. |
| The product must stay up but one feature is the hole | Turn the feature off in the tenant settings, or AI off for everyone (the platform switch, `knowledge/ai-features.md`); a hot-fix through `/make-it-so` and `/promote` |
| Traffic from an attacker | Cloudflare: block the addresses or countries, or turn on "Under Attack" mode for the zone |
| A stolen password or TOTP device | Disable the user (Owners can; `knowledge/users-and-roles.md`) |
| Sessions may be stolen | Change `PRODUCT_JWT_SECRET` (or the module's session secret) in `Installer/secrets.env` and reinstall the environment (`/install <env>`): every session ends and everyone signs in again |
| A leaked key or password (Stripe, S3, Cloudflare, SMTP, a service-auth pair key) | Revoke it at the provider first, then put the new value in `Installer/secrets.env` and reinstall (`/install <env>`): `install.bat` is the only thing that writes `app.env`. Never edit `app.env` on the server by hand |
| A compromised server | Disconnect it from the network (the provider's firewall), snapshot its disks (§4), and build a new one with `/target` and `/install`; never keep using it |
| A bad image | `/promote` the previous good `git-<sha>` back to `:prod` (Watchtower pulls it) |

## 4. Keep the evidence

Evidence decides what you must tell people, and it is what the authorities ask for. Copy it
somewhere the incident cannot reach, read-only, with the time you took it. **It holds personal
data:** keep it encrypted, give access only to the people in §1, and delete it when counsel says.

- **The incident log:** one file, times in UTC, every action, decision and who made it. Write it as
  you go. It becomes the record GDPR Art. 33(5) and PIPEDA require.
- **Support's incident register** (admins only): open the incident there as soon as it is
  confirmed, with the time you became aware, the systems, tenants, kinds of data and laws. It
  keeps the timeline (decisions with who made them, notices with when and to whom), shows each
  law's clock from §6 counting down, and audits every change. Its text is scrubbed like error
  reports: describe what happened and which tenant, never who. It is the **Incidents** tab in
  Support's staff UI (admins only): the list shows each incident's next deadline and its 72-hour
  mark; an incident's page has the status buttons (contain, close, reopen), every law's clock with
  its rule and start, the timeline, and the forms to record a decision or a notice that was sent.
  Recording a notice to the right recipient under a law marks that law's clock met. The same
  register is an API (`/api/v1/incidents`, described in
  `Support/_my_stuff/generated_docs/modules/incidents.md`).
- **Support's error log:** the errors and alerts around the time (Support's staff UI, filtered by
  system and time). They are scrubbed of personal data, so they are safe to share with technical
  help.
- **Audit trails:** each tenant's audit trail (who did what, from where, including sign-ins,
  failed sign-ins, lockouts, role changes and AI disclosures), and the system access log (every
  system admin's session in a tenant, `knowledge/system-access.md`). Export the rows for the
  window, don't just look at them.
- **Request logs:** the router's and Cloudflare's. They are kept only a short time
  (`router/legal/privacy.md`: at most [30] days), so copy them first.
- **Disk and database snapshots** of affected servers, taken before anything is changed
  (provider snapshots; production's backups and point-in-time recovery, USER_GUIDE chapter 15).
- **What was running:** the image tags (`git-<sha>`) of every container at the time, and the
  `secrets.env` key **names** that were exposed (never copy their values into the log).

## 5. Our role decides who we tell

| Information | Our role | We tell |
|---|---|---|
| **Customer Content** (what tenants and their users put into the product) | processor / service provider / business associate | **the tenant**, quickly, with what we know. The tenant is the controller: it tells its authorities and its people, and we help |
| **Our own data** (account holders, people who asked for access, people who wrote to us, billing contacts) | controller / business | **the authorities and the people** directly, as §6 requires |

A tenant's contract (the terms, a DPA, a BAA, a school agreement) may set a shorter time than the
law. The shortest one applies.

## 6. The clocks

Start each clock from the time in step 1 of §2. "Without undue delay" means as soon as you
reasonably can: not "after the investigation is finished".

| Law (legal-page flag) | To whom | Deadline |
|---|---|---|
| **GDPR / UK GDPR** (`gdpr`) | the supervisory authority (lead authority in the EU; the ICO in the UK) | **72 hours** from becoming aware, unless the breach is unlikely to put people at risk. A late report says why it is late |
| | the people affected | without undue delay, when the risk to them is **high** |
| | (as processor) the tenant | without undue delay |
| | (always) | record every breach, reported or not (Art. 33(5)) |
| **US state breach laws** (`ccpa`; they apply wherever affected residents live) | the residents | in the most expedient time possible and without unreasonable delay; several states set a fixed limit (often 30 to 60 days). Check each state where affected people live |
| | state attorneys general and regulators | many states; California's Attorney General when more than 500 California residents are notified (a sample copy) |
| | (as service provider) the data owner | immediately following discovery |
| **HIPAA** (`hipaa`; we are the tenant's business associate) | the tenant (covered entity) | without unreasonable delay and **at most 60 days** from discovery; the BAA usually sets less |
| | (the tenant's duty, with our help) individuals; HHS; the media | individuals within 60 days; HHS within 60 days when 500 or more people are affected, otherwise in the yearly log (within 60 days of the year's end); the media when 500 or more residents of one state or area |
| **CMIA** (`cmia`) | (a licensed clinic's or health facility's duty) the California Department of Public Health and the patient | **15 business days** after detection (Health & Safety Code §1280.15) |
| **FERPA / SOPIPA** (`ferpa`, `sopipa`) | the school or district | at once; their agreement and state student-privacy laws set the notice to parents; record the disclosure |
| **COPPA** (`coppa`) | parents (or the school) | as the state breach laws require; tell the school at once |
| **LGPD** (`lgpd`) | ANPD and the people affected | **3 business days**, when the incident may cause relevant risk or damage (ANPD Resolution 15/2024) |
| **PIPEDA** (`pipeda`) | the Office of the Privacy Commissioner and the people affected | as soon as feasible, when there is a real risk of significant harm; keep a record of **every** breach for 24 months |
| **DPDP** (`dpdp`) | the Data Protection Board and each person affected | without delay; a detailed report to the Board within **72 hours** (DPDP Rules, as they come into force) |
| **Law 8968** (`cr8968`) | the people affected, and PRODHAB as its rules require | the period its regulation sets (five business days); confirm with counsel |

Payment cards never reach the platform (Stripe holds them), so a breach of the platform is not a
card breach. If Stripe tells you of one on their side, follow their instructions.

## 7. Deciding to notify

Counsel decides; bring them these facts, from the log:

- **What happened**, and whether it is over.
- **What kind of data:** names and emails only; sign-in data (the authenticator secret is
  encrypted at rest); Customer Content of which tenants; health information (PHI), education
  records, children's data, government ids, financial data. Sensitive kinds raise the risk.
- **Whose:** which tenants; roughly how many people; where they live (it picks the laws in §6).
- **Was it readable?** Data encrypted at rest whose key was not exposed is usually not a reportable
  breach under the US state laws and HIPAA's safe harbour. Say what was encrypted, and where the
  keys were.
- **What harm is likely:** identity theft, fraud, discrimination, distress, loss of
  confidentiality of health or education records.
- **What has been done** to contain it and to reduce the harm.

Record the decision, who made it and why, even when the answer is "no notice needed".

## 8. Notice templates

Fill every `[bracket]`. Plain words; no blame, no speculation, no promises you cannot keep.
Counsel reviews each one before it is sent.

### 8.1 To a supervisory authority (GDPR Art. 33(3) contents)

Most authorities have an online form; these are the facts it asks for.

```text
Controller: [legal entity], [address]. Contact: [security officer or DPO, email, phone].
EU representative: [name and address, if any].

Nature of the breach: [what happened: e.g. unauthorised access to a database by ...]
Discovered: [date, time UTC]. Started: [date, time UTC, or "unknown"]. Ongoing: [yes/no].
Categories of people: [customers' staff / account holders / patients of a tenant / ...]
Approximate number of people: [n]. Approximate number of records: [n].
Categories of data: [names, email addresses, ...; say if special category or children's data].
Likely consequences: [...]
Measures taken or proposed: [containment, fixes, steps to reduce the harm].
People informed: [yes, on [date] / planned for [date] / not needed, because ...].
Reported late: [if after 72 hours, why].
Further information to follow: [yes, by [date]].
```

### 8.2 To a tenant (we process their data)

```text
Subject: Security incident affecting your data in [product name]

[Tenant name],

On [date] we learned of a security incident that affects data your organisation keeps in
[product name]. We are telling you now, before our investigation is complete, so that you can
meet your own obligations.

What happened: [...]
When: [start] to [end, or "still under investigation"].
Your data involved: [which records or kinds of data; approximate number of people].
What we have done: [containment, fixes].
What we know is still open: [...]

We will send you an update by [date] and whenever we learn something material. We will help you
with any notice you must give: the facts, the numbers, and copies of the logs you need.

Your contact for this incident: [name, email, phone].
```

### 8.3 To the people affected

These headings are the ones California requires (Civil Code §1798.82(d)) and they work everywhere.
Add what a particular law needs: HIPAA notices give a toll-free number or other contact, and the
steps people should take; GDPR notices name the DPO or contact point.

```text
NOTICE OF DATA BREACH

What happened
On [date] we learned that [plain description]. It [began on / took place between] [dates].

What information was involved
[Name and email address; ... Say plainly what was NOT involved, if that helps.]

What we are doing
[Contained how; fixed how; who we told (the authorities, the police, if any); what we are
changing so it does not happen again.]

What you can do
[Concrete steps: change your password; watch for emails pretending to be from us (we will never
ask for your password or code); for financial data, check your statements; credit freeze or
monitoring if offered: how to enrol, until when.]

For more information
[Contact: email, phone (toll-free for HIPAA), postal address, hours.] You can also contact
[the data protection authority / your state attorney general] at [contact].

[Legal entity], [date]
```

## 9. Afterwards

- **Close the log:** the cause, the fix, the notices sent (copies, dates, recipients), and the
  decisions with their reasons. Keep it with the evidence (§4) for as long as counsel says, and at
  least as long as any law in §6 requires (PIPEDA: 24 months; HIPAA documentation: 6 years).
- **Review within two weeks:** what went well, what was slow, what would have caught it earlier.
  Fix the cause class across the platform, not only the one place (`/audit-codebase`,
  `/audit-api`).
- **Update this runbook** and the contacts in §1 with what you learned.
- **Rotate anything that might have been seen**, even if you think it was not used (§3).
