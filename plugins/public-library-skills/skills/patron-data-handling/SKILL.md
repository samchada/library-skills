---
name: patron-data-handling
description: Use when anything touches patron records, borrowing history, account data, demographics, or analytics that could be traced to individuals. Includes report generation, vendor integrations, internal dashboards, AI assistant or chatbot prompts that could leak PII, third-party services (analytics, marketing, ad tech), e-resource vendor SSO, marketing or program emails, data warehouse exports, anonymized research datasets, and accidental exposure or breach incidents. Also covers subpoena, warrant, or public-records requests that touch patron data; state-law confidentiality questions; and patron-data API responses.
---

# Patron Data Handling

## Overview

Patron borrowing records are confidential by law in most states and by
professional ethics everywhere. This skill is the gate. It refuses defaults
that leak — verbose logs, casual vendor sharing, "anonymized" datasets that
aren't, AI prompts that ship history to OpenAI — and replaces them with
minimization, principle-of-least-privilege, and an audit trail.

**Core principle**: Privacy is the floor, not a feature. A library that
cannot promise confidentiality cannot do its job. Every other consideration
sits on top of that floor.

## When to Use

- Designing or reviewing any feature that reads, writes, or transmits patron data
- Adding a third-party integration (analytics, vendor SSO, e-resource platform)
- Generating a report or dashboard that includes patron-level data
- Writing AI assistant / chatbot prompts that include patron records
- Drafting data retention or deletion logic
- Responding to a subpoena, warrant, or public-records request
- Investigating a suspected data exposure
- Reviewing logs for PII leakage
- Onboarding a new staff role or permission set
- Sharing data with a researcher, partner agency, or board

## Defensive defaults (what NOT to do)

| Default behavior | Why it's wrong | Do instead |
|------------------|----------------|------------|
| Log full request bodies | Catches names, cards, search terms | Log structured events; redact identifiers |
| Pass patron history to LLM | Sends regulated data to a third party | Scrub PII; aggregate; or don't send |
| Add Google Analytics / Facebook Pixel | Builds patron profiles for ad targeting | Privacy-respecting analytics (Plausible, Matomo on-prem); document any exception |
| Retain holds / reading history by default | Creates a long subpoena target | Opt-in retention; expire by default; patron-controlled |
| Share "anonymized" dataset by removing names | Re-identification is trivial at small N | k-anonymity; suppress cells under n=5; remove dates of birth |
| Give all staff full patron-record access | Insider risk; muscle-memory leaks | Least privilege; circ-desk view ≠ admin view |
| Comply with informal police request | Bypasses legal review; violates state law | Require valid warrant/subpoena; loop in counsel |
| Include other patrons' data in API responses | Cross-patron leakage in pagination/joins | Filter by authenticated patron; never return others' rows |
| Email patrons through third-party with full borrowing history | Marketing vendors are not bound by library confidentiality | DPA + minimum data; or send from library systems |

## Legal floor

- **ALA Code of Ethics, Article III**: "We protect each library user's right
  to privacy and confidentiality with respect to information sought or
  received and resources consulted, borrowed, acquired or transmitted."
- **State confidentiality statutes**: most states protect library records by
  law. Ohio: ORC 149.432. California: Govt Code 6267. Know yours.
- **Patron data is generally exempt from public-records release**. The
  patron's identity tied to a record is what's protected — not aggregate
  counts.
- **Subpoena vs. warrant**: subpoenas can be challenged; warrants generally
  must be complied with but still warrant counsel review for scope.

## Data taxonomy

Know what you're holding before you decide what to do with it.

| Class | Examples | Handling |
|-------|----------|----------|
| Direct identifiers | Name, card number, address, phone, email, DOB | Confidential; legal protection |
| Borrowing data | Current checkouts, holds, reading history | Confidential; statutorily protected in most states |
| Account metadata | Account creation date, fines, blocks | Confidential (tied to identity) |
| Demographics | Age band, household composition, language | Sensitive; collect only with purpose + consent |
| Behavioral | Search queries, OPAC clicks, session paths | Treat as borrowing-adjacent; same protections |
| Program participation | Storytime attendance, computer class signup | Confidential when tied to identity |
| Aggregate counts | "523 checkouts last week" | Safe to publish; watch small-cell re-identification |
| Anonymized analytics | Page views with no patron join | Generally safe; verify no fingerprinting |

## Minimization checklist

For every patron-data touchpoint:

- [ ] Do we need to collect this field at all?
- [ ] If yes, how long do we retain it?
- [ ] What is the expiry / deletion job and is it running?
- [ ] Who has access? (Role list with names)
- [ ] Is the field in logs? (If yes, redact)
- [ ] Is the field in backups? (How long are backups kept?)
- [ ] Is the field exported anywhere? (Vendor, partner, BI tool)
- [ ] Does the patron know we have this and can they see/delete it?

## Third-party transmission rules

Before patron data leaves the library's systems:

1. **Is the transmission necessary** for the service the patron asked for?
   E-resource SSO to OverDrive: yes. Marketing email to a vendor that also
   serves a hundred non-library clients: probably no.
2. **Data Processing Agreement (DPA)** signed? Covers confidentiality,
   retention, sub-processor notice, breach notification timing, deletion
   on contract termination.
3. **Minimum data**: send only the fields the service actually needs. SSO
   usually needs an ID, not a borrowing history.
4. **Logging**: is the transmission logged on our side? Can we reconstruct
   what was sent if asked?
5. **AI/LLM services**: patron data going to Claude, OpenAI, or Gemini is
   regulated data going to a third-party processor. Scrub before sending,
   or aggregate, or don't send. "We anonymized it" usually means we removed
   the name — borrowing history alone re-identifies in many cases.
6. **Analytics and ad-tech**: Facebook Pixel, Google Ads conversion tags,
   and similar build profiles. Default: don't install. If forced (grant
   reporting, etc.), document why, and pursue a privacy-respecting
   alternative for the next budget cycle.

## Aggregation and "anonymization"

Removing names isn't anonymization. Re-identification works with as little
as DOB + ZIP + sex in some studies. For any released dataset:

- **Suppress small cells**: counts under n=5 should be suppressed or
  rolled up. (k-anonymity rough rule; tighter for sensitive intersections.)
- **No DOB**, no full ZIP, no full street address in any released cut.
- **Watch intersections**: "Spanish-speaking patrons in branch X, age 60+,
  borrowing health resources" can collapse to one person.
- **Hold-out review**: a second pair of eyes before publication or sharing.

## Subpoena / warrant / public-records workflow

1. **Don't volunteer information.** A casual "officer at the desk" request
   is not legal process.
2. **Receive in writing.** Verbal requests get "please put it in writing
   and address it to the director."
3. **Loop in the director and counsel** immediately. ALA's Office for
   Intellectual Freedom maintains an attorney referral program.
4. **Read the scope.** Subpoenas can be over-broad; counsel can move to
   narrow or quash. Warrants generally must be honored but still need
   scope review.
5. **Document everything.** Who received it, when, what was produced, who
   signed off.
6. **Patron notification**: depends on the order. Some warrants come with
   gag provisions; check before notifying.
7. **Public-records requests for patron data**: patron-identifying records
   are generally exempt under state law. Aggregate counts may be releasable.
   Don't release identity-linked records under a public-records request
   absent counsel review.

## Breach response (first 24 hours)

If patron data was exposed (mis-sent email, leaked dataset, vendor breach
notice, log file in public storage):

1. **Contain**: stop the bleed (rotate keys, pull the file, close the bucket)
2. **Assess scope**: what data, how many patrons, who saw it
3. **Document timeline**: when did exposure start, when discovered, when
   contained
4. **Notify director and counsel**
5. **State breach-notification statute**: most states require notice within
   30-60 days of discovery; some sooner. Know yours.
6. **Notify patrons**: plain-language, specific, what we know, what we're
   doing, how they can ask questions
7. **Notify vendors** if a vendor is implicated
8. **Post-mortem**: what changed in process so this doesn't recur

## Staff access principles

Not all staff need all patron data. Common role tiers:

| Role | Sees |
|------|------|
| Circulation | Current patron account, current checkouts/holds (active session) |
| Reference | Patron account for service-context lookups; not borrowing history detail |
| Cataloging / tech services | Item/bib data; no patron-identifying access required |
| Admin / director | Full access for incident response and reporting |
| Volunteers | Generally no patron-data access |

Audit access logs periodically. Pull patterns that look like personal
curiosity (single-patron repeat lookups by one staff member) for a
private conversation, not punishment first.

## AI assistants and chatbots

If an LLM-backed feature touches patron data:

- **What goes in the prompt**: minimum necessary. A "what should I read
  next" agent does not need the patron's full 5-year history; recent
  borrows by genre is usually enough.
- **What comes out**: validate the output doesn't echo PII back through
  logs or to other patrons.
- **Who's the processor**: Anthropic, OpenAI, Google? Each has different
  data retention. Check zero-retention or enterprise terms before
  sending regulated data.
- **Logs**: LLM provider logs may retain prompts. Read the terms.
- **On-prem alternatives**: a local Llama / Mistral instance for
  patron-sensitive features avoids the third-party transmission question
  entirely; trade against quality.

## Common mistakes

- **Logging request bodies that contain patron IDs**. Easiest leak;
  almost never necessary; usually a debug flag left on.
- **"It's anonymized" without doing the math**. Removing names is not
  anonymization. Check small cells and intersections.
- **Vendor onboarding without a DPA**. The honeymoon ends at the breach
  notification.
- **AI integration that ships full borrowing history to OpenAI**. Patron
  history is regulated data; the LLM provider is a processor.
- **Letting all staff have admin-level patron view**. Insider risk is
  real; muscle-memory leaks happen.
- **Complying with informal police requests**. Even when the officer is
  friendly. Especially when the officer is friendly.
- **Public-records release of patron data because the requester was
  insistent**. The statute exempts patron records for a reason.
- **Marketing tools with full lists**. Send minimum data, or send from
  library systems with a built-in unsubscribe.
- **Holds/history retention default-on**. Patron-controlled, opt-in,
  expire by default.

## Related references

- ALA Code of Ethics: https://www.ala.org/tools/ethics
- ALA Privacy Field Guides (per-domain, e.g., E-Book Lending, Students)
- ALA Office for Intellectual Freedom: attorney referral, breach response
- Library Freedom Project: privacy training and tools
- EFF Surveillance Self-Defense (patron-facing resources)
- Your state library association's privacy resources
- Your state's library confidentiality statute (cite by number in policy)
- Your library's own privacy policy and incident response plan
