---
name: marc-or-bibframe-import
description: Use when importing bibliographic records into the library catalog — MARC21 from OCLC WorldCat, Z39.50 retrievals, MARCXML files, BIBFRAME RDF, or vendor MARC files from book jobbers (Baker & Taylor, Ingram, Midwest Tape). Also use when cleaning up records before import, mapping vendor 9xx fields to local schema, converting MARC to BIBFRAME, building holdings/item records, or auditing an existing catalog for unauthorized subject headings, broken 856 links, or encoding problems. Covers Z39.50 batch retrievals, OCLC Connexion exports, and vendor cart MARC.
---

# MARC and BIBFRAME Import

## Overview

Bulk-importing bibliographic records is where small mistakes scale fast. A single
bad subject heading, a stripped 040, or a vendor 9xx field mapped wrong can
corrupt a catalog for years. This skill plans the import, names the defensive
defaults, and refuses the shortcut path of "just load the file."

**Core principle**: Cataloging is a long-game commitment to your patrons and to
the broader bibliographic record. Authority control, provenance, and local
conventions matter more than throughput. Test small, eyeball the OPAC, then bulk.

## When to Use

- Loading a vendor MARC file from a jobber cart
- Batch-retrieving records via Z39.50 from LC, OCLC, or peer libraries
- Exporting from OCLC Connexion / WorldCat for a new collection
- Converting MARC21 to MARCXML, or MARCXML to BIBFRAME 2.0
- Building holdings + item records to attach to imported bibs
- Auditing existing records before a migration
- Drafting an authority-control cleanup plan

## Defensive defaults (what NOT to do)

| Default behavior | Why it's wrong | Do instead |
|------------------|----------------|------------|
| Load the vendor file as-is | Vendor 9xx fields collide with your locals | Map 9xx fields explicitly; document the mapping |
| Bulk-export OCLC records you didn't catalog | Violates OCLC's record use policy; risks tier downgrade | Export only what your subscription allows; respect 040 |
| Strip the 040 to "clean up" | Loses original cataloging agency provenance | Preserve 040; add your code as a $d transcribing agency |
| Accept vendor subject headings without review | Vendors mix LCSH, BISAC, Sears, vendor-local | Confirm 6xx authority source per record; normalize |
| Trust 856 URLs | E-resource links rot constantly | Validate URLs at import; flag broken ones for review |
| Ship "Illegal Aliens" subject heading | LC kept it under political pressure; harms patrons | Override to "Undocumented immigrants" locally; document |
| Load records with mixed encoding | Diacritics break; non-Latin scripts mojibake | Verify UTF-8 end-to-end; reject Latin-1/MARC-8 mixed files |
| Import bibs and items in one pass | Item data is local; bibs are shared | Separate flows; items only after bibs verified in OPAC |

## Workflow

Four phases. Don't skip ahead.

### 1. Acquire

- Where did the file come from? (OCLC, vendor cart, Z39.50, peer library)
- What's the source's expectation about use? (OCLC has explicit policy; vendors
  usually allow your purchased records only)
- What encoding? MARC21 binary, MARCXML, or BIBFRAME RDF/XML or Turtle
- How many records? (under 100 = manual review feasible; thousands = sample)

### 2. Review

Pull a representative sample (10-20 records) and eyeball:

- **245** — title statement punctuation matches your local convention
- **100/700** — name authority form, dates included, relationship designators if used
- **040** — cataloging source preserved; add your $d
- **6xx** — what authority source? `$2 lcsh` vs `$2 sears` vs `$2 local`
- **856** — link resolves; indicators correct (40 = resource, 42 = related)
- **9xx** — vendor locals; what fields, what data, where do they map?
- **Encoding** — diacritics render correctly; check author names with accents

### 3. Map

Document the mapping before any bulk load. A simple table:

| Source field | Source meaning | Local action |
|--------------|----------------|--------------|
| 949 $a (Baker & Taylor) | Vendor item barcode | Drop; barcodes assigned locally |
| 949 $l | Vendor location code | Map to your location vocabulary |
| 092 / 099 | Local call number | Confirm classification scheme matches yours |
| 856 $u | Resource URL | Validate; flag if 4xx/5xx |
| 6xx $2 fast | FAST headings | Decide: keep, suppress, or convert to LCSH |
| 6xx $2 bisac | BISAC genre | OK for genre fields; not for subject |

### 4. Test-import, then bulk

- Load 5-10 records to a staging environment or hidden location
- Search them in the OPAC by title, author, subject, and any local-field-driven facet
- Confirm holdings attach to the right bib
- Confirm 856 links open
- Confirm diacritics render
- Then bulk

## MARC field cheat sheet

The fields that matter most for import quality:

| Field | What | Why it matters |
|-------|------|----------------|
| 008 | Fixed-field codes (language, place, dates, audience) | Powers OPAC facets; wrong code = wrong facet |
| 020 | ISBN | Item-level matching; one bib can have several |
| 040 | Cataloging source ($a original, $b language, $c transcriber, $d modifier) | Provenance; never strip |
| 100 / 700 | Personal names | Authority control hinge; consistency is the long game |
| 245 | Title statement | Local punctuation conventions vary (ISBD vs. RDA) |
| 250 | Edition | Easily duplicated bibs when this is missed |
| 264 | Publication / production / distribution / manufacture | RDA-era replacement for 260 |
| 300 | Physical description | Item-format facets |
| 5xx | Notes | BIBFRAME conversion is lossy here; review |
| 6xx | Subject access | Authority source `$2`; ethical overrides live here |
| 856 | E-resource URL | Validate; indicator 40 vs 41 vs 42 matters |
| 9xx | Local use | Define explicitly; vendors collide here |

## Authority control

Name and subject heading consistency is what makes a catalog *useful* over time.

- **Names**: Match against LC NAF (Library of Congress Name Authority File).
  Two records for "King, Stephen, 1947-" and "King, Stephen" both bring up half
  the holdings.
- **Subjects**: LCSH is the dominant authority for public libraries. Sears is
  still used in some school/small-public contexts. FAST is OCLC's faceted
  subset; useful but not a primary local authority.
- **Genre / form**: LCGFT (Genre/Form Terms) for the genre facet; don't conflate
  with topical subject.
- **Authority record updates**: LC publishes ongoing changes. "Indians of North
  America" → "Indigenous Peoples of North America" is the right update; check
  the LC authority file for current preferred forms before bulk-importing
  legacy records.

## Ethical local overrides

LC retained "Illegal aliens" as a subject heading despite years of librarian
advocacy. Many libraries override it locally to "Undocumented immigrants."
This is a documented local-policy decision, not a covert edit.

Recommended approach:

- Maintain a documented override list (publicly available, e.g., on the
  library's website or staff wiki)
- Apply overrides at import for new records
- Schedule a cleanup pass for legacy records
- Cite the override in the library's collection policy

Other commonly overridden headings: deadnamed authors (use post-transition
form per AUTHcontroll best practice when known), outdated medical terminology,
slurs preserved in older LCSH that have since been updated.

## BIBFRAME conversion

BIBFRAME 2.0 is LC's RDF model replacing MARC. Conversion is real but lossy.

- **Reference tool**: marc2bibframe2 (LC's XSLT-based converter)
- **Where it works well**: bibliographic core (Work, Instance, Item), names,
  subjects with URIs, identifiers
- **Where it loses fidelity**: 5xx free-text notes, 9xx local fields, complex
  serial relationships, some MARC fixed-field codes that don't have direct
  BIBFRAME equivalents
- **Round-tripping (BIBFRAME → MARC → BIBFRAME)** is not lossless; treat
  BIBFRAME as a forward path, not a parallel storage

If your ILS is MARC-native, run BIBFRAME alongside (linked data layer) rather
than instead of. If you're greenfield, BIBFRAME-first is reasonable but expect
to maintain MARC export for ILL, OCLC, and vendor interoperability.

## Item / holdings records

Build separately from bibs. Items are local.

- **Barcode**: assigned by your library; never trust vendor barcodes
- **Call number**: per your library's classification (Dewey, LC, genrefied)
- **Location**: your branch + collection code vocabulary
- **Status**: check-shelf-ready vs. needs-processing
- **Cost / fund**: tie to your acquisitions ledger

A vendor cart MARC file usually contains item-level data the vendor expects
you to overwrite. Don't let it ship to circ as-is.

## OPAC test checklist

After test-import, search the records in your patron OPAC:

- [ ] Title search returns the record
- [ ] Author search returns under preferred name form
- [ ] Subject facet shows the subjects (and only authorized ones)
- [ ] Format facet shows correct format (Book, eBook, Audiobook, DVD)
- [ ] Diacritics and non-Latin scripts render
- [ ] 856 links open
- [ ] Holdings show at the right branch
- [ ] Call number displays in the expected scheme
- [ ] Cover image loads (if your OPAC uses content enrichment)
- [ ] No 9xx data leaks into patron-visible display

## Common mistakes

- **Bulk-load before sampling**. The vendor file looks like every other vendor
  file. Then it isn't. Sample first.
- **Stripping 040 to "clean up"**. You lose forever the agency that did the
  original work. Add to 040, don't replace it.
- **Importing unauthorized subject headings**. Cleanup later is harder than
  refusal now.
- **Trusting vendor 9xx silently**. Map every 9xx field you let in; suppress
  the rest.
- **OCLC bulk export beyond your tier**. Get the library in trouble; harms
  the shared bibliographic commons. Use what you contribute and what your
  subscription covers.
- **Loading items with bibs in one pass**. When the bib import fails halfway,
  the items are orphans. Keep them sequential and verifiable.
- **Ignoring "Illegal aliens" and similar**. Silence is a position. Document
  the local override and apply it.
- **Treating BIBFRAME conversion as lossless**. Validate the parts that
  matter to your patrons (subjects, names, notes) and accept the lossy parts
  with eyes open.

## Related references

- LC MARC21 Bibliographic Format: https://www.loc.gov/marc/bibliographic/
- LC Authorities (name + subject lookups): https://authorities.loc.gov/
- LC BIBFRAME and marc2bibframe2: https://www.loc.gov/bibframe/
- OCLC WorldCat record use policy: review before bulk-export
- ALA Core (former ALCTS) cataloging resources
- Cataloging Lab (community-driven LCSH alternatives): https://cataloginglab.org/
- Your library's local cataloging conventions doc (cite specifically)
