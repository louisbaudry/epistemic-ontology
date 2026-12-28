# Changelog

Versions follow the specification set as a whole. Before 1.0, any minor
version may change a term; after 1.0, a change to a term's meaning is a major
version and the old term is deprecated, not removed.

## 0.1.0 — unreleased

- Namespace base confirmed (#59): the base `https://louisbaudry.github.io/epistemic-ontology/`
  is kept and GitHub Pages is enabled on `main` (owner, 2026-12-28). Checked
  that `core/core.ttl`, `vocab/*.ttl` and `shapes/*.ttl` are served (HTTP 200,
  `text/turtle`). Not changed: a term IRI such as `core/Assertion` or a concept
  IRI returns 404, because there are no per-term pages; the IRIs are
  identifiers. The "unconfirmed" markers are removed from `core/core.ttl`,
  `vocab/`, `shapes/` and the READMEs. No term added or changed.
- Approval recorded (#58): the SPEC-002 RDF names and shapes (PR #55, merged
  2026-12-18) and the SPEC-003 RDF names and shapes (PR #57, merged
  2026-12-22) are approved 0.1; the "proposed, pending owner approval" markers
  in `core/core.ttl`, `shapes/` and the READMEs are replaced by these dates.
  The README paragraphs now cover all three specs. No term added or changed.
- Proposal, pending owner approval (#44, SPEC-003 part): RDF names for SPEC-003
  §4 to §8 in `core/core.ttl`: classes `Holding`, `Representation` and
  `Capture`; properties `completeness`, `truncated`, `captured_length`,
  `custodian`, `anchor`, `capturing_agent`, `original_capture_time`,
  `retrieval_time`, `excerpt_kind` and `rights_position`. All new; none reuses
  or redefines an identifier. No class or link names for an item, a source or
  a holding-to-representation relation were added. `shapes/spec-003.ttl` with
  12 test files, one JSON-LD example, and the rebuilt `context/spec-001.jsonld`.
  The anchoring rule is opt-in by `excerpt_kind` (see `shapes/README.md`).
- Proposal, pending owner approval (#44, SPEC-002 part): RDF names for SPEC-002
  §3 to §5 in `core/core.ttl`: classes `Referent`, `NameAssignment` and
  `IdentifierAssignment` (both subclasses of `Assertion`), properties
  `referent_kind`, `referent_status`, `value`, `name_type`, `scheme` and
  `language`. All new; no identifier reused or redefined. The proposed
  `core:period` was dropped: an assignment's period is `core:valid_time`, its
  status `core:review` and its basis an evidence link, all SPEC-001 names.
  `shapes/spec-002.ttl` with 15 test files (3 valid, 12 invalid), one JSON-LD
  example, the rebuilt `context/spec-001.jsonld` and both runners now load every
  `spec-*.ttl`. SPEC-003's names follow in a separate PR.
- SPEC-001 §9: the closing sentence now points at SPEC-004 instead of calling
  the crosswalk spec "planned". Wording only; no term or meaning changed.
- SPEC-002 §11 and provenance: the remaining mapping rows are verified
  against the standards' own texts (2026-12-09). CIDOC CRM 7.1.3 has no class
  for a name assignment (`E15` covers identifiers only); a name assignment is
  an `E13 Attribute Assignment` or a bare `P1` link, so the Name row moves from
  "Partly verified" to "Verified: gap". schema.org (30.1), FollowTheMoney
  (`4.11.3`) and Wikidata rows are split and verified; the single "Not
  verified" row is gone. No term or meaning changed. This completes the #45
  re-check of SPEC-001 to SPEC-004.
- SPEC-004 §4 and provenance: FtM rows re-checked on 2026-12-08 against
  schema version `4.11.3` (`main`) as well as `v3.8.4`, and the five FtM
  schemata not read before (`Family`, `Associate`, `Address`, `Value`,
  `Asset`) are now read. One statement was wrong for `4.11.3`: `Interval`
  defines `proof`, so the role-event row no longer says the event has no
  `proof` link. schema.org `ratingValue` (expects `Number` or `Text`) and the
  latest release (30.1) are confirmed; partial dates in `Date` stay not
  verified. No mapping term or strength changed. Part of the #45 re-check; the
  SPEC-002 rows are still to do.
- SPEC-003 §9: two findings from the 2026-10-11 mapping check are corrected
  after reading the sources (2026-12-05). (1) The PREMIS Event Type vocabulary
  at id.loc.gov does list `capture` (code `cap`), `fixity check` (`fix`) and
  `ingestion` (`ing`), with `ingestion start` and `ingestion end`; the earlier
  entry below says `capture` was not a listed `eventType` example and that the
  vocabulary could not be read. Only labels and codes were read, not
  definitions. (2) The LRMoo `F5 Item` scope note is identical in 1.0 and 1.1.1
  (the earlier summaries differed) and covers an electronic file stored on a
  physical carrier; whether a web capture is an `F5` stays a modelling
  judgement, now stated as one. The earlier entry is left as written. No term
  changed.
- SPEC-001 §9: the rows marked "Not verified" are checked against the
  standards' texts (2026-12-04). `valid_time` maps to CIDOC CRM 7.1.3 `P4 has
  time-span` (caveat: no specific class for a non-physical state). Assumptions
  and dependencies map to CRMinf `I2 Belief` used as premise (`J1`), with a gap
  (no supposition marker, nothing for `if_wrong`), and to PROV-O
  `wasDerivedFrom` with a qualified `Derivation` (caveat: a judgement). Two rows
  added for partial dates (EDTF levels 0 and 1) and language tags (BCP 47). The
  SKOS row cites the 2026-10-14 check in `vocab/README.md`. No term changed;
  ISO 8601 itself not read.
- CI (`.github/workflows/checks.yml`): the shape tests and the context checks
  run on every pull request and on pushes to `main`, with pyshacl 0.40.1 and
  rdflib 7.6.0 on Python 3.13. No term changed.
- SPEC-001 §11 no longer calls the shapes a draft awaiting approval; they
  were approved 0.1 on 2026-10-15 (entry below). Wording only; no term changed.
- GLOSSARY: rows added for nine SPEC-001 terms already in `core/core.ttl`
  (automated contribution, `content`, `if_wrong`, `original_expression`,
  quantity, `rationale`, `semantic_type`, `subject`, `withdrawn_reason`), each
  taken from the spec text. No term minted or changed.
- SPEC-005 decision 8 (owner, 2026-10-22, as recommended): an optional prose
  `process_note` on the SPEC-001 §10 marker of an automated contribution:
  version, prompt or parameters, settings, training-data information and any
  performance figures the provider states. A stated figure is the provider's
  claim, never a likelihood or an analytic confidence. New term `process_note`
  (core, GLOSSARY); no vocabulary. Added to `core/core.ttl`, the Automation
  shape (at most one, non-empty) with two test files, and the regenerated
  context. The §3.3 row for AI-generated reporting or services is now
  `carried`. Verified: 27 shape tests and the context checks pass under pyshacl
  0.40.1 and rdflib 7.6.0.
- SPEC-005 decision 7 (owner, 2026-10-21, as recommended): an optional prose
  `note` on the evidence link, saying why the source pertains to the assertion
  or why a `contextualizes` link is included (SPEC-001 §5.1 item 4). New term
  `note` (core, GLOSSARY); no vocabulary. Added to `core/core.ttl`, the
  EvidenceLink shape (at most one, non-empty) with three test files, and the
  regenerated context. ICS 206-01 read in full (the supplied text, not
  compared with the ODNI original) and mapped in SPEC-005 §3.3. Findings: it
  prescribes no letter-and-number grade and defines no field, so decision 7's
  reason for waiting lapsed; one correction to §3.2 (a title is not named
  among a source record's minimum fields, so that row is `partly`); a second
  gap, the description of an automated process (version, prompt, settings,
  training data), is recorded as open decision 8 (§4.8), recommended A, an
  optional prose `process_note`. Verified: 25 shape tests and the context
  checks pass under pyshacl 0.40.1 and rdflib 7.6.0.
- Decision: the repository cites no other repository, archive or
  decision-record series (owner, 2026-10-19). All such citations (a layer in
  the README, the README's upstream bullet, the `Upstream:` header of
  SPEC-001 to SPEC-005, inline decision-record numbers in the specs and the
  vocabulary scope notes, the `upstream` glossary row, and the CLAUDE.md rule
  about it) are removed, and the 2026-10-04 decision that recorded the
  one-way dependency is withdrawn as moot. Provenance blocks now say how many
  earlier records were read without naming them. No term minted, changed or
  retired; identifiers keep their meaning. Earlier commits in the history
  still carry the old text.
- Repository created.
- SPEC-001 (core assertion pattern) drafted.
- Decision: `fact` is a derived display label for a `finding` with at least one
  active supporting evidence link, not a stored kind (owner, 2026-10-03).
- Decision: `finding`, `claim` and `assessment` are required kinds;
  `observation`, `hypothesis` and `project-conclusion` are optional, with a rule
  for receiving an unsupported kind (owner, 2026-10-03).
- Decision: `not-assessed` is a core analytic-confidence value, a state and not
  a level, dropped (never mapped to `low`) when exchanging with a three-level
  system (owner, 2026-10-03).
- Decision: novelty, relevance and any other project-dependent assessment
  dimension are defined in profiles, not in the core (owner, 2026-10-03).
- Decision: licence is CC BY 4.0 for everything; revisit a separate code
  licence when the first code or schema files are added (owner, 2026-10-03).
- SPEC-001 verified against earlier decision records and the
  standards' own texts. Corrections: quantity types now include `greater-than`
  and `fewer-than`, uncertainty and derivation method; source
  dependence uses seven typed relations; `basis` maps to
  the CRMinf I1/I5/I7 pattern, not to a property of the belief; the
  excerpt-to-source link is `prov:wasQuotedFrom`; `oa:exact` is normalised, so
  the verbatim excerpt is kept in its own field; CRMinf 1.2.1 has no evidence
  stance property.
- SPEC-002 (persons and organisations) drafted: names and identifiers as
  assignments, referent status, roles as temporal events, the match lifecycle,
  merge and split lineage, and a person policy each profile must declare. Four
  candidate decisions open (SPEC-002 §13).
- Decision: the core ships no default person policy; each profile that records
  persons declares its own (SPEC-002 §9; owner, 2026-10-03).
- Decision: match confirmation is one rule in the core (a human, on
  discriminating evidence); a profile may be stricter. A three-tier
  review scheme is not adopted (SPEC-002 §7; owner, 2026-10-03).
- Decision: name types stay a starting list in SPEC-002 §4; a SKOS vocabulary
  follows after the specs are approved (owner, 2026-10-03).
- Decision: no named minor is recorded as a person unless the profile's policy
  explicitly allows it and says why (SPEC-002 §9; owner, 2026-10-03).
- SPEC-003 (sources, captures and excerpts) drafted: the four documentary
  layers, holdings and completeness, capture series, third-party captures and
  custody wording, the anchoring rule, quotations with omissions and
  derivation, declared dependence. Three candidate decisions open (SPEC-003
  §11). Verified against RFC 7089; LRMoo, PREMIS and WARC mappings not
  verified.
- Decision: likelihood has no `not-assessed` value; a likelihood that is not
  given records why with a SPEC-001 §6 absence state, such as `not-applicable`
  (SPEC-001 §5.3, §12 item 5; owner, 2026-10-04).
- Decision: a profile-defined assessment dimension's identifier carries the
  profile's own prefix, `<profile>:<name>`; the core defines no values for it
  (SPEC-001 §5.3, §12 item 6; owner, 2026-10-04). Existing profiles that name
  novelty or relevance without a prefix have not adopted this yet and follow it
  when they next change or exchange.
- Decision: SPEC-001 and SPEC-002 approved as 0.1 by the owner on 2026-10-04.
  SPEC-003 remains a draft with three open points. Before 1.0 a term may still
  change, by a recorded decision.
- SPEC-004 (crosswalks to FollowTheMoney, BODS and schema.org) drafted:
  term-by-term mappings with what each loses, and rules for every export and
  import (loss list, no upgrade of a claim, flattened exports, imports enter
  as `draft` claims held by the exporter). No core term minted or changed.
  Verified on 2026-10-04 against
  FtM's schema files and documentation, BODS v0.4's published schema
  reference, and schema.org's vocabulary file; FtM schemas, BODS codelists
  and schema.org date rules not read are listed in its provenance block.
- Decision: imports from an external standard enter as `draft` claims held by
  the exporter; both directions are mapped; a BODS export rounds a partial
  date and annotates it; schema.org pending terms (`Quotation`,
  `translationOfWork`) are allowed in exports and named in the loss list
  (SPEC-004 §3.4, §3.5, §6.2, §10; owner, 2026-10-04).
- SPEC-003 mappings checked on 2026-10-11 against LRMoo 1.0 and 1.1.1
  (class and property declarations), PREMIS 3.0 (data dictionary), WARC 1.1
  (IIPC text) and the Web Annotation vocabulary (`oa:hasState`,
  `oa:TimeState`). Findings: LRMoo `F5 Item` is a physical class, so a digital
  copy does not clearly map to it; a PREMIS `Representation` is a complete
  rendition, so a `fragment` or `metadata-only` holding does not map to it;
  `capture` is a PREMIS glossary term and not a listed `eventType` example;
  the PREMIS `eventType` vocabulary could not be read. No core term minted or
  changed; SPEC-003 stays a draft with its three open points.
- SPEC-004 mappings checked on 2026-10-12 against FtM schema files and
  documentation, BODS v0.4's schema reference (codelists read in full) and
  schema.org pages. Findings: the BODS `unspecifiedReason` codelist has seven
  values and all are mapped; BODS `nameType`, `interestType` and `entityType`
  now mapped (a group without legal personality has no BODS counterpart;
  `entityType` and FtM `Organization` both assume legal personality); FtM
  `Directorship` and `Employment` added as role-event targets; schema.org's
  `Quotation` page says "new" and `translationOfWork` "bib", not "pending", so
  the wording of SPEC-004 §6.2 and decision 4 may be stale. Whether schema.org
  accepts partial dates is still unresolved. No core term minted or changed;
  SPEC-004 stays a draft.
- Decision: SPEC-004's loss-list rule for `Quotation` and `translationOfWork`
  names each term with the schema.org section its page gives and the version
  checked (version 30.1: `Quotation` "new", `translationOfWork` "bib"), instead
  of calling them pending; exports may still use both (SPEC-004 §6.1, §6.2,
  §10.4; owner, 2026-10-13). Replaces the wording of the 2026-10-04 decision;
  its substance (allowed, listed) is unchanged.
- Decision: `fragment` stays a completeness value for a deliberately partial
  holding, and a new `truncated` flag, with the captured length, marks a capture
  cut short; a truncated holding is never presented as the document (SPEC-003
  §4.6, §5.1, §10, §11 item 1; owner, 2026-10-13). New term: `truncated`.
- Decision: qualifying criteria for third-party archives belong in profiles; the
  core keeps only the rule that the capturing agent is recorded (SPEC-003 §5.3
  item 6, §11 item 2; owner, 2026-10-13).
- Decision: the core names WARC as an acceptable capture format and commits to
  no format (SPEC-003 §9, §11 item 3; owner, 2026-10-13). No text change.
- Decision: SPEC-003 and SPEC-004 approved as 0.1 by the owner on 2026-10-13, after the
  mapping checks and open-point decisions recorded above. Their provenance
  blocks keep the lists of what was not verified. Before 1.0 a term may still
  change, by a recorded decision.
- Decision: `assessment` keeps both senses, the assertion kind (SPEC-001 §3) and
  the likelihood and analytic confidence attached to another assertion
  (SPEC-001 §5.3), and the glossary says so; no spec text and no term changes
  (GLOSSARY.md; owner, 2026-10-13).
- Vocabularies drafted as SKOS (`vocab/`): 17 concept schemes, 84 concepts, one
  Turtle file per scheme, covering the controlled values of SPEC-001 to
  SPEC-004. Definitions only where the specifications give them. No core term
  minted or changed. Open for the owner: the namespace base (GitHub Pages,
  unconfirmed) and whether a separate licence is wanted for these first schema
  files (see the 0.1.0 licence decision).
  The SKOS terms used were checked against the W3C SKOS Reference on 2026-10-14
  (SPEC-001 §9 still lists the SKOS mapping as not verified; its text is
  unchanged).
- Shapes drafted (`shapes/`): SHACL for the SPEC-001 §11 rules a single record
  can show, with 17 example files tested under pyshacl 0.40.1. Rules about a
  system over time (kind never changed, required kinds supported, original left
  unchanged on correction) are listed as not checked. EDTF in `valid_time` and
  profile dimensions are not checked either.
- Decision (proposed, owner approval pending): the core mints RDF terms in
  `core/core.ttl`, named exactly after the record elements of SPEC-001 (`kind`,
  `subject`, `content`, `valid_time`, `asserted_at`, `asserter`, `recorded_by`,
  `basis`, `assessment`, `review`, `supersedes`) and the classes `Assertion`,
  `EvidenceLink`, `Excerpt`, `Assessment`, `Quantity`, `Automation`. Added
  beyond the spec's element names, only to make rules checkable: `contributed_by`
  (links an assertion to its automation marker), `excerpt`, `assertion`,
  `withdrawn_reason`, `text` and the Automation and Assessment fields. The
  namespace base is still unconfirmed.
- Decision: the core RDF terms in `core/core.ttl`, as proposed in the entry
  above, are approved as 0.1: the classes `Assertion`, `EvidenceLink`,
  `Excerpt`, `Assessment`, `Quantity`, `Automation`, the properties named after
  the SPEC-001 record elements, and the added `contributed_by`, `excerpt`,
  `assertion`, `withdrawn_reason`, `text` and the Automation and Assessment
  fields (owner, 2026-10-14). The shapes in `shapes/` stay a draft. The
  namespace base is still unconfirmed. Before 1.0 a term may still change by a
  recorded decision.
- JSON-LD context drafted (`context/`): one JSON-LD 1.1 context for the SPEC-001
  record elements, generated from `core/core.ttl` and `vocab/*.ttl`, with four
  examples checked against the Turtle test files and the shapes. No core term
  minted or changed. Controlled values are written by notation and read within
  their own property. Contexts for SPEC-002 to SPEC-004 wait for their RDF
  terms. Open for the owner: approval of the context; the namespace base.
- Decision: the SHACL shapes for SPEC-001 §11 (`shapes/spec-001.ttl`) and the
  JSON-LD context for the SPEC-001 record elements (`context/spec-001.jsonld`)
  are approved as 0.1 (owner, 2026-10-15). Their provenance blocks keep the
  lists of what was not checked. The vocabularies in `vocab/` they read remain
  a first draft; a change to a concept IRI would change both. Before 1.0 a term
  may still change by a recorded decision.
- Decision: the 17 SKOS concept schemes in `vocab/` (84 concepts) are approved as
  0.1 (owner, 2026-10-15). Their provenance block keeps the list of what was not
  checked (the ICD 203 band wording, SKOS validation beyond parsing). The core
  terms, shapes and JSON-LD context that read their concept IRIs are approved
  as well, so the whole machine-readable set is now 0.1. Open for the owner: the
  namespace base (GitHub Pages) and a separate licence for the schema files.
  Before 1.0 a term may still change by a recorded decision.
- SPEC-005 (mapping to the IC Analytic Standards, ICD 203) drafted
  (2026-10-15). Read for it: the text of ICD 203 (ODNI archive copy, with its
  2022 technical amendments). Not read: ICD 206 (the retrievable PDF is an
  image scan). Finding: the core carries the likelihood bands, analytic
  confidence, evidence stance and append-only revision that ICD 203 asks for,
  partly carries source quality and alternatives, and had no way to record
  assumptions or indicators. The seven likelihood terms were checked against
  ICD 203's table and match.
- Decision: SPEC-005 decisions 1 to 5, each as recommended (owner, 2026-10-15):
  1. a seventh assertion kind, `assumption`, optional, with a dependency record
     that states what follows if it is wrong (SPEC-001 §3, §5.4). It is the
     core's own addition;
  2. `indicators`, optional prose on an assessment (SPEC-001 §5.3);
  3. source-quality factors: an assessment about a source carrying one `factor`
     of ten taken from ICD 203 D.6.e(1), no level, grade or number (SPEC-005
     §4.3; new scheme `source-quality-factors`);
  4. the second row of ICD 203's likelihood terms as `skos:altLabel` and its
     printed percentage ranges in the scope notes, as documentation only;
  5. the rule that a generated text never states a likelihood band and a
     confidence level in one sentence (SPEC-001 §5.3, §11 item 9).
  Routine calls inside these: the implication if wrong sits on the dependency,
  not on the assumption; an unjudged factor has no record and `not-assessed` is
  not reused for it; `core:withdrawn_reason` no longer declares a domain, since
  it now applies to evidence links and dependencies. Machine-readable files
  updated to match: `core/core.ttl`, `vocab/assertion-kinds.ttl`,
  `vocab/likelihood-bands.ttl`, `vocab/source-quality-factors.ttl` (18 schemes,
  95 concepts), `shapes/spec-001.ttl` (22 test files pass under pyshacl),
  `context/spec-001.jsonld` (rebuilt). SPEC-001 is amended in place; its status
  line says so. Decision 6 stays open: the owner supplies an ICD 206 text.
  Adopting profiles that list their kinds need to add `assumption` if they use it.
- SPEC-005 §3.2 (owner, 2026-10-15): the owner supplied a text of ICD 206 (a
  .docx converted from a scan, with conversion artefacts) and decision 6 became
  its mapping. Findings: a source reference citation maps to what the core
  holds (evidence link, dependence relations, source record, capture, excerpt
  locus); the source descriptor lists the same ten factors as ICD 203, so
  decision 3 is confirmed and unchanged; a source summary statement needs no
  stored element; neither ICD 203 nor ICD 206 prescribes a letter-and-number
  reliability grade. One small gap (a prose reason why a cited source pertains)
  is held for decision 7: ICS 206-01, the open-source citation standard that
  ICD 206 names, has not been read and is the owner's to supply. Glossary: added
  source descriptor and source summary statement. No identifier or schema
  changed.
- SPEC-005 §8 (owner, 2026-10-16): ICD 710 read; ICD 501 only summarised. The
  owner wants handling labels and discovery metadata implemented in a later
  version (1 or 2). Recorded as deferred, with the trigger, six no-regret
  habits, a proposed sequence and what to obtain. No term, vocabulary or shape
  changed.
- SPEC-005 decision 7 (owner, 2026-10-19): the owner supplied a text of ICS 206-01
  (ODNI, 2 December 2024, Markdown conversion). It is filed unchanged at
  `references/ICS-206-01.md`, except that the signatory's name is omitted
  because this repository keeps no personal names. It was not compared with the
  ODNI original and has not been mapped; decision 7 stays open. New folder
  `references/` for third-party texts, which are outside the repository's
  CC BY 4.0 licence (README updated). No term, vocabulary or shape changed.
