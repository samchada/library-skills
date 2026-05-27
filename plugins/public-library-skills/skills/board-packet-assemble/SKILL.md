---
name: board-packet-assemble
description: Use when preparing a library board of trustees meeting packet — drafting the agenda, director's report, financial summary, policy first/second readings, consent agenda items, executive session motion language, or assembling the full packet for distribution. Also use when reviewing a draft packet for Open Meetings Act compliance, vague agenda items, or patron-data leakage. Pairs with the board-package automation project if it's running. Ohio default (ORC 121.22); adapt for your state.
---

# Assembling a Board Packet

## Overview

The board packet is the document trustees, staff, and the public use to
understand what the board will decide. It's a legal artifact (notice and
agenda are part of Open Meetings Act compliance), a governance artifact
(trustees rely on it to do their fiduciary work), and a transparency artifact
(the public reads it to track decisions).

**Core principle**: A good packet lets a trustee walk in cold and make
informed decisions, and lets a community member read it and know what the
board is about to do. Vague packets, late additions, and gossip-tinged
director's reports all fail that test.

## When to Use

- Building the packet for an upcoming regular or special board meeting
- Drafting individual sections (agenda, director's report, financials, policy
  drafts)
- Reviewing a draft packet before distribution
- Translating staff-level concerns into trustee-appropriate framing
- Drafting executive session motion language
- Cleaning a packet before public posting (PII, patron data, drafts marked as
  final)

## Defensive defaults (what NOT to do)

| Default LLM behavior | Why it's wrong | Do instead |
|----------------------|----------------|------------|
| Generic agenda items ("Old Business," "New Business" only) | OMA requires specificity | Name each item: "Vote on revised Code of Conduct policy" |
| Bundles unrelated items into one motion | Hides decisions | One vote per substantive decision |
| Includes patron names or borrowing data in stats | Violates library confidentiality | Aggregate; suppress small cells; redact incident reports |
| Director's report editorializes about trustees | Poisons the board | Factual, mission-aligned; no commentary on board members |
| Adds items the day of the meeting | OMA notice issue; ambushes trustees | Lock agenda at distribution; add only via formal motion at meeting open |
| Financials show current month only | No context for variance | Show YTD vs. budget, YoY comparison, flag variances |
| Long narrative reports without action requested | Wastes board time | Each section says what's for INFO, DISCUSSION, or ACTION |
| Executive session for "personnel" without specifying | Overbroad; courts have struck this down | Cite the specific OMA exception in the motion |

## Standard packet sections

In the order trustees expect them:

1. **Cover / table of contents** — meeting date/time/location/format, packet
   contact, link to virtual access if hybrid
2. **Agenda** — see below for specificity rules
3. **Minutes of the previous meeting** — for approval (consent or separate)
4. **Director's report** — factual, mission-aligned, what happened since last
   meeting; flag anything trustees need to know
5. **Financial summary** — YTD vs. budget, current-month variance, cash
   position, capital projects, fund balances
6. **Committee reports** — finance, personnel, building, etc. — only if those
   committees met
7. **Old business** — items previously discussed, now for decision or update
8. **New business** — first-time items; each one labeled INFO/DISCUSSION/ACTION
9. **Policy first/second readings** — if any
10. **Consent agenda** — routine items (minutes, monthly bills, routine
    personnel actions) approved en bloc unless pulled
11. **Public comment** — note time-allotted, rules (typically 3 minutes, no
    board response required)
12. **Executive session, if any** — with the specific OMA exception cited in
    the motion
13. **Adjournment**
14. **Supporting documents** — appendices, data, draft policies, vendor
    proposals

## Open Meetings Act layer (Ohio ORC 121.22 — adapt for your state)

**Notice**: Regular meeting schedule must be on file and publicly available.
Special meetings require 24 hours' notice (with media notification on
request). Emergency meetings require immediate notice with the specific
emergency stated.

**Agenda specificity**: The agenda must let the public know what's being
decided. "Personnel matters" is too vague. "Vote on hire of part-time
circulation clerk" is specific enough.

**Executive session — NARROW grounds (ORC 121.22(G))**:
- Personnel: hire, fire, discipline, promote, demote, compensate, evaluate of
  a public employee (NOT general policy)
- Real estate: purchase or sale
- Pending or imminent court action with counsel
- Collective bargaining
- Security arrangements
- Confidential investigations
- Trade secrets

**The motion language matters.** Use the statute's exact language:

> "Motion to adjourn into executive session under ORC 121.22(G)(1) to consider
> the [appointment / employment / dismissal / discipline / promotion /
> demotion / compensation] of a public employee."

Roll-call vote required. Only the named topic may be discussed. No decisions
in executive session — return to public session to vote.

**Email votes are not valid** in Ohio (and most states). The board cannot
decide things between meetings via email. Information-sharing is fine;
deciding is not.

## Agenda specificity examples

| Too vague | Specific enough |
|-----------|-----------------|
| Old business | Vote on revised Meeting Room Policy (second reading) |
| Personnel | Approve hire of part-time technical services assistant |
| New business | Discussion: levy timing for 2027 ballot |
| Director's report | Director's report — including update on roof project |
| Financial | Approve August financials and pay bills list |
| Policy | Vote on Patron Code of Conduct (first reading) |

## Director's report — what belongs

Belongs:
- Operational updates (statistics, programs, facilities, staffing)
- Progress on board-approved strategic priorities
- Anomalies (incidents, complaints, unusual variances) — factually
- Items the board needs to know to do its work (legal, financial, regulatory)
- Recommendations for board action, clearly labeled

Doesn't belong:
- Editorial commentary about trustees or other board members
- Detailed individual personnel matters (those go to exec session if needed)
- Patron names or borrowing data
- Unflattering details about specific patrons or community members
- Anything that should be in a separate written report (e.g., audit findings —
  reference, don't paraphrase)

## Financial summary — what belongs

- Current month and YTD revenue vs. budget
- Current month and YTD expenses vs. budget
- YoY comparison (this Aug vs. last Aug, this YTD vs. last YTD)
- Cash position and fund balances
- Capital project status (committed, spent, remaining)
- Levy / millage status if relevant
- Anything over [board-defined threshold] variance, explained briefly
- Bills list for approval (if your board approves bills)

Not a finance lecture. A trustee should be able to read it in 5 minutes and
ask informed questions.

## Patron data scrubbing

Before any packet goes public (and assume every packet will be public):

- Circulation stats: aggregate to the title or collection level; suppress
  small-cell counts (e.g., < 5 patrons) that could re-identify
- Incident reports: redact names, ages of minors, identifying details; keep
  the operational facts (what happened, what staff did, follow-up needed)
- Program registration: counts only, never names
- Computer use: counts only
- Outreach contacts: organization names fine; individual community member
  names redacted unless they're public figures acting in that capacity

If the board needs patron-identifying information to make a decision (rare —
maybe a trespass review), handle in executive session under the appropriate
OMA exception, not in the packet.

## Common mistakes

- **Last-minute additions.** Send the packet at least the timeframe your
  bylaws require (often 1 week before). Don't add items in the room except
  via formal motion.
- **Vague agenda items.** "Personnel" / "Old Business" without specifics
  invites OMA challenges and confuses the public.
- **Untimely financials.** Reporting June numbers in October isn't
  governance, it's archaeology. Close the books on a schedule.
- **Director's report as venting space.** Trustees can't help if the report
  is editorial. Stay factual.
- **Patron data leakage.** Easiest way for a small library to make the news.
- **Executive session for non-exempt topics.** "Let's go into exec to talk
  about the budget" — no. Budget is public business.
- **Consent agenda used to hide decisions.** Consent is for genuinely routine
  items. Substantive policy or personnel never goes on consent.
- **Public comment treated as Q&A.** Public comment is to be received, not
  debated. The board listens; it doesn't have to respond in the moment.

## Sample minimum agenda

```
LIBRARY BOARD OF TRUSTEES
Regular Meeting — [Date], [Time]
[Location, with virtual access link if hybrid]

1. Call to order, roll call
2. Adoption of agenda
3. Public comment (3 minutes per person)
4. Consent agenda
   a. Approve minutes of [date] regular meeting
   b. Approve August bills list ($XX,XXX)
   c. Accept resignation of [position], effective [date]
5. Director's report (INFO)
6. Financial report — August (ACTION: approve)
7. Old business
   a. Patron Code of Conduct — second reading (ACTION: vote)
8. New business
   a. Levy timing for 2027 ballot (DISCUSSION)
   b. Approve quote for HVAC service contract (ACTION: vote)
9. Executive session, if needed
10. Adjournment
```

## Related references

- ORC 121.22 (Ohio Open Meetings Act) — and your state's equivalent
- Ohio Attorney General Sunshine Laws Manual (free annual PDF)
- Your library's bylaws (cite for packet distribution timing, quorum, voting
  rules)
- Your state library association's trustee resources
- Board's strategic plan (the packet should track against it)
