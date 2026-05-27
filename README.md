# Public Library Skills

A skills pack for AI coding assistants (Claude Code, Codex, Cursor, etc.) supporting public-library work.

These skills give your AI assistant the defensive defaults a general LLM doesn't bring: intellectual freedom, patron privacy, accessibility, equity. ALA-aligned. Anti-corporate, anti-cop, plain language.

## Install (Claude Code)

```
/plugin marketplace add samchada/library-skills
/plugin install public-library-skills
```

Restart or `/reload-plugins` to make the skills available.

## What's included

Nineteen skills across seven clusters:

**Voice meta-skill**
- `library-worker-voice` — constructive-practitioner voice that other skills inherit

**Patron & community communications**
- `book-challenge-response` — when a patron, parent, board member, or group challenges a title
- `patron-complaint-response` — non-collection complaints (staff, service, policy enforcement, fines)
- `accessibility-accommodation-letter` — drafting "yes" responses to accommodation requests
- `bilingual-program-flyer` — source-language text written to be translated cleanly

**Governance & public records**
- `public-records-response` — Sunshine Law / FOIA requests; patron-data confidentiality
- `board-packet-assemble` — board agenda, director's report, OMA compliance
- `policy-update-draft` — new or revised library policy, equity-default review
- `trustee-onboarding-doc` — welcome and orientation materials for new board members

**Reporting & data**
- `ohio-pls-annual-report` — Ohio Public Library Statistics (adapt for federal IMLS PLS)
- `imls-grant-narrative` — LSTA / NLG / Laura Bush / Sparks logic models and impact framing
- `monthly-stats-summary` — board-facing stats summaries with anomaly flagging

**Collection development**
- `weed-decision` — CREW/MUSTIE with equity-aware overrides
- `readers-advisory-thoughtful` — appeal-factor framing, anti-profiling, format range
- `collection-gap-audit` — representation taxonomy, banned-book defense register

**Programs**
- `storytime-plan` — age-appropriate, sensory-friendly, multilingual defaults
- `program-design-equity-default` — who-isn't-here-and-why audit for any program

**Library tech**
- `marc-or-bibframe-import` — OCLC/Z39.50/vendor MARC, BIBFRAME conversion, authority control
- `patron-data-handling` — confidentiality, third-party transmission, breach response, AI integration

## Notes

- **State-specific is Ohio.** Several skills cite Ohio Revised Code; each has "adapt for your state" callouts.
- **These are v0.1 drafts.** Use them, edit them, file issues. Sample drafts are illustrative, not gospel.
- **Voice consistency.** All skills inherit from `library-worker-voice`. If a draft sounds corporate or apologetic, the voice skill is the rewrite guide.

## Why this exists

Most "AI for libraries" content is vendors selling chatbots or grad students writing think-pieces. This is practical: skills librarians can install in their AI tools that encode professional ethics by default.

If your library uses Claude/AI assistants for any patron-facing or governance work, these defaults matter. A general LLM will apologize away the right to read, accidentally leak patron data, or write policy in cop-coded language. These skills correct.

## Contributing

PRs welcome. Especially:
- State-specific adaptations (Texas, California, New York, Illinois, etc.)
- Additional skills for niches not yet covered
- Real-use feedback — what fired wrong, what defaults broke under pressure

## License

MIT. Use freely.

---

By [Sam Chada](https://samchada.com). Built on Claude Code's skills framework.
