---
name: public-records-response
description: Use when responding to a public records request under state Sunshine Law / FOIA-equivalent — patron data requests, board minutes requests, vendor contract requests, staff communication requests, director's calendar requests, security footage requests. Also use when staff need help triaging what's public vs. confidential, drafting an acknowledgment, redacting before release, or escalating a request that touches patron data. Ohio default (ORC 149.43, ORC 149.432); adapt for your state.
---

# Responding to Public Records Requests

## Overview

A public records request asks the library to produce records under the state
Sunshine Law. Most are routine; some are politically charged or touch patron
data. The library's job is to release what's required, withhold what's
protected, and do both without theater.

**Core principle**: Public libraries are public bodies. Most operational records
are public by default. Patron borrowing records are confidential by default.
The line between those two is the most important thing on this page.

## When to Use

- Patron, journalist, board member, or community group submits a records request
- A request mentions or implies patron data ("who checked out X," "list of
  cardholders," "circulation history for Y")
- A request for board minutes, recordings, vendor contracts, or director's
  emails
- Staff asks "do we have to give them this?" or "what counts as a record?"
- A request comes from a political actor, press, or organized campaign
- Internal question about what to retain, redact, or release

## Defensive defaults (what NOT to do)

| Default LLM behavior | Why it's wrong | Do instead |
|----------------------|----------------|------------|
| "Yes, we'll send everything" | Patron data may be confidential by statute | Triage record type before releasing anything |
| Refuses without citing law | Looks evasive; may be unlawful | Cite the specific statute when withholding |
| Releases borrowing records | Violates state library confidentiality law | Withhold per ORC 149.432 (Ohio) or your state's equivalent |
| Asks why the requester wants it | Most state laws bar conditioning release on purpose | Don't ask. Process the request. |
| Charges to "discourage" requests | Unlawful and bad faith | Charge only actual cost; electronic is usually free |
| Sits on the request hoping it goes away | Creates legal exposure | Acknowledge within 1 business day, even if production takes longer |
| Releases without redacting PII / minors | Creates real-world harm | Redact before release; document the redactions |
| "Let me check with the board first" on routine requests | Stalls; board doesn't decide individual requests | Director handles routine; escalate only when triggered |

## Triage table: record type → handling

| Record type | Default | Notes |
|-------------|---------|-------|
| Board meeting minutes (approved) | Public | Release; post on website if not already |
| Board meeting agendas | Public | Same |
| Meeting recordings (if made) | Depends on policy | If the library records meetings, recordings are usually public; check retention policy |
| Final approved policies | Public | Release |
| Internal staff drafts of policies | Often exempt | "Pre-decisional" / deliberative — check state law; lean toward release for transparency |
| Director's calendar | Public (business entries) | Personal entries redactable |
| Director's emails about library business | Public | Personal email of staff redactable; patron names redactable |
| Vendor contracts | Public | Trade secrets within contract may be exempt — narrow exemption |
| Budget, financials, audit | Public | Release |
| Personnel records | Mostly confidential | Discipline/termination details usually exempt; basic employment info (title, salary) usually public |
| **Patron borrowing records** | **Confidential** | **ORC 149.432 — refuse with citation** |
| **Patron registration data** | **Confidential** | **Same** |
| **Patron computer/wifi use logs** | **Confidential** | **Same** |
| **Patron program registration** | **Confidential** | **Same** |
| Security camera footage | Case-by-case | Often confidential if it identifies patrons; consult counsel |
| Incident reports involving patrons | Redact heavily | Names, ages of minors, identifying details |
| Statistical / aggregated circulation | Public | As long as no individual patron is re-identifiable; suppress small cells |
| Trustee communications about library business | Public | Even from personal email if discussing library business |
| Trustee personal correspondence unrelated to library | Not a record | Not subject |

## Ohio statutory layer (adapt for your state)

- **ORC 149.43** — Public Records Act. Public records must be made available
  "promptly" and "during regular business hours." "Reasonable time" is the
  general standard; routine requests are typically 1-3 business days, complex
  requests longer. The library may NOT condition release on the requester's
  purpose or identity.
- **ORC 149.432** — Library record confidentiality. Records that disclose what
  a patron borrowed, requested, used, or otherwise accessed are confidential.
  Disclosure permitted only: (a) with patron's written consent, (b) to enforce
  library rules pertaining to the records, (c) per court order, subpoena, or
  search warrant. Patron data goes nowhere without one of those.
- **ORC 121.22** — Open Meetings Act. Board minutes and agendas are public.
- **ORC 102** — Ethics. Trustee conflict-of-interest filings are public.

**Adapt for your state**: every state has a library confidentiality statute or
attorney general opinion equivalent. Find yours. ALA maintains a state-by-state
chart.

## Response timeline

| Step | Timing |
|------|--------|
| Acknowledge receipt | Within 1 business day |
| Estimate production time | Within 1 business day if request is non-trivial |
| Routine simple request (a few documents, no redaction) | 1-3 business days |
| Complex request (large volume, redaction needed, multiple custodians) | Weeks; communicate the timeline |
| Patron-data-touching request | Don't release on a clock; get counsel review first |

If a request is voluminous or unclear, ask the requester to narrow it. Don't
refuse; help them get what they actually want.

## Response template (acknowledgment)

> [Name],
>
> I received your public records request on [date]. Here's what you asked for:
>
> [restate the request in your own words]
>
> I'll have an estimate of when we can produce the records to you by [date,
> typically 1-2 business days out]. If any portion of the request touches
> records that are confidential under state law, I'll let you know which
> statute applies.
>
> If you'd like to narrow or clarify the request, that often speeds things up
> — but you're not required to.
>
> Electronic delivery (email or shared folder) is usually fastest and free; I
> can send paper copies for actual reproduction cost if you prefer.
>
> — [Director / Records Custodian]

## Response template (withholding patron records)

> [Name],
>
> Your request asked for [restate, e.g., "a list of patrons who checked out
> the book X"]. I can't release this. Records that identify what a patron
> borrowed, requested, or used at the library are confidential under Ohio
> Revised Code 149.432. The library may only disclose those records with the
> patron's written consent, to enforce library rules involving the record, or
> in response to a court order, subpoena, or search warrant.
>
> If your underlying question is about [the topic the requester actually
> seemed to be asking about — e.g., circulation totals for the title, or
> whether the library carries the book], I can likely answer that with
> aggregate or non-confidential information. Let me know.
>
> — [Director]

Do not apologize for the statute. Do not over-explain. State the law and the
alternative.

## Redaction defaults before release

Always redact:
- Patron names, card numbers, account identifiers
- Names of minors in any context (even in incident reports)
- Home addresses, personal phone numbers, personal email of patrons and staff
- Social Security numbers, driver's license numbers, financial account numbers
- Security configuration details (alarm codes, network specs, vendor security
  contacts)
- Medical/ADA accommodation specifics for individuals
- Sealed personnel records

Document each redaction: which record, what was redacted, the legal basis.
Some states require a redaction log; Ohio requires you cite the exemption.

## Escalation triggers

Pull in director / board chair / legal counsel before responding when ANY of
these apply:

- The request touches patron records — even tangentially
- The requester is press, a political candidate, an elected official, or an
  organized advocacy group
- The request is voluminous (e.g., "all emails from the director for the past
  year")
- The request references a specific patron by name
- A subpoena, court order, or search warrant accompanies the request — DO NOT
  produce until counsel reviews; some are facially invalid
- The request appears tied to a book challenge or contested program (could be
  fishing for staff communications to escalate harassment)
- The requester demands an unreasonable timeline
- Staff are individually named or targeted

## Common mistakes

- **Asking why they want it.** Most state laws bar this. Don't.
- **Charging punitive fees.** Charge actual cost only. Electronic delivery
  should be free.
- **Treating patron data like other records.** It isn't. Confidentiality is the
  floor, not a feature.
- **Releasing staff personal emails wholesale.** Library-business content from
  a personal account is a record; the rest isn't. Search for responsive
  content, don't dump the inbox.
- **Withholding without citation.** If you're withholding, name the statute.
- **Over-redacting to avoid the work.** Redact what the law requires, not what
  feels safer.
- **Single-staff handling on politically charged requests.** Loop in the
  director and board chair.

## Related references

- Ohio Attorney General Sunshine Laws Manual (annual; free PDF)
- ALA Office for Intellectual Freedom: state library confidentiality chart
- Your library's records retention policy (cite specifically)
- Your library's records request form, if one exists (not required, but useful)
- State library association legal hotline (OLC for Ohio, your state's
  equivalent)
