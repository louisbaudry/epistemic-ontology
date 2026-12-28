# Shapes

SHACL shapes for the conformance rules of [SPEC-001 §11](../specs/SPEC-001-core-assertion.md), the record-level rules of SPEC-002 §12 and of SPEC-003 §10.
**Version 0.1, approved by the owner on 2026-10-15.** The
specification is the authority; each shape message cites the rule it checks.

| File | Content |
|---|---|
| [spec-001.ttl](spec-001.ttl) | The shapes for SPEC-001 §11 |
| [spec-002.ttl](spec-002.ttl) | The shapes for the record-level rules of SPEC-002 §12 (proposed 2026-12-16, approved 2026-12-18) |
| [spec-003.ttl](spec-003.ttl) | The shapes for the record-level rules of SPEC-003 §10 (proposed 2026-12-18, approved 2026-12-22) |
| [../core/core.ttl](../core/core.ttl) | The RDF names the shapes use, one per record element of SPEC-001 §4, §5.1, §5.3, §7, §10 (approved 0.1, see CHANGELOG) |
| [tests/](tests/) | Example data: files named `valid-*` must conform, files named `invalid-*` must not |

Run the tests with `python3 shapes/tests/run.py` (needs `pyshacl` and `rdflib`). CI runs it on every
pull request and on pushes to `main` (`.github/workflows/checks.yml`, pyshacl
0.40.1, rdflib 7.6.0).
The shapes are self-contained: the concept IRIs are listed in `sh:in`, so no
vocabulary graph needs loading.

## Rules checked

| SPEC-001 §11 | Checked |
|---|---|
| 1. exactly one kind | one kind, from the seven of §3. "Never changed" and "the three required kinds supported" are properties of a system over time, not of a record: not checked |
| 2. a `finding` has an active supporting link | a link counts when its stance is `supports` and it has no `withdrawn_reason`. The flagging on withdrawal is the system's job: not checked |
| 3. stance on the link | one stance per link; none on an excerpt |
| 4. no single score | a number on an assessment fails; likelihood, confidence and absence state are one of their listed values |
| 5. values as given | `valid_time` is a typed date; an excerpt's text is language-tagged; a quantity keeps its original expression and one semantic type |
| 6. corrections supersede | `supersedes` is an IRI and not the record itself. That the earlier record stays unchanged is not checked |
| 7. automated output is `draft` | a record with `contributed_by` has the review state `draft`; the marker has process, role and date |
| 8. a dependency states its implication | a dependency names one dependent and one assumption (an assertion of kind `assumption` in the graph checked) and non-empty `if_wrong` text; that a withdrawn assumption flags its dependents is the system's job: not checked |
| 9. no likelihood and confidence in one sentence | concerns generated text: not checked |

Also checked: a `factor` (SPEC-005 §4.3) is one of the ten listed and sits only on an assertion of kind `assessment`; `indicators` is one non-empty text; a link carries at most one `note` (SPEC-001 §5.1), non-empty; a marker carries at most one `process_note` (SPEC-001 §10), non-empty. Also checked from SPEC-001 §4: the required elements, and a `basis` on a
`finding` or an `assessment`.

## SPEC-002 rules checked

| SPEC-002 §12 | Checked |
|---|---|
| 1. names and identifiers are assignments with a basis | a `core:NameAssignment` has one non-empty `value`, one `name_type` of the six, one BCP 47 `language` (form only), one `subject` and at least one evidence link pointing at it. A `core:IdentifierAssignment` has one `value`, one `scheme`, one `subject` and a basis. That identity is an opaque `id` is not checked |
| 2. status is one of §5 | a `core:Referent` has exactly one `referent_status` of the four, and exactly one `referent_kind` (any IRI, since a profile may add kinds). "A new referent starts as `candidate`" and "`fabricated` and `disproved` referents are kept" are properties over time: not checked |
| 3, 4, 5, 6 | roles as events, matching, rejected matches and merges concern history and the whole store: not checked |
| 7. profile policy | a profile's own declaration: not checked |

A name or identifier assignment is also an assertion: data types it as both `core:Assertion` and its own class, so the SPEC-001 shapes apply to it too. Its period is `core:valid_time` and its review state `core:review`.

## SPEC-003 rules checked

| SPEC-003 §10 | Checked |
|---|---|
| 3. every excerpt targets a pinned preserved representation | an excerpt that states its kind (`core:excerpt_kind`, one of the three of §7) has exactly one `core:anchor`, and an anchor is a `core:Representation`, so a live locator alone fails. This is opt-in by `excerpt_kind`: SPEC-001 excerpts predate SPEC-003 and carry no anchor, so requiring one on every `core:Excerpt` would fail the SPEC-001 examples. A profile that adopts SPEC-003 requires `excerpt_kind` |
| 4. successive captures are separate holdings with agent and original time | a `core:Capture` has one capturing agent, one original capture time and one retrieval time. That captures of one locator are separate holdings in a series is a relation across records: not checked |
| 7. a holding states its completeness | a `core:Holding` has exactly one completeness of the seven and one custodian; a holding with `truncated true` has a `captured_length` (a non-negative integer). That a truncated or non-original holding is not presented as the document concerns presentation: not checked |
| 8. a rights position is stated | a record that carries `core:rights_position` has exactly one non-empty value (`unknown` is a value). That every source record carries one is not checked: the core has no source class |
| 1, 2, 5, 6 | one identifier per layer, translations never replacing originals, no capture the custodian did not make, no quotation derived from a paraphrase: these need the links between records or judgement about them: not checked |

The links from an item to its holdings and from a holding to its representations are not named, so "exactly one item" and "a copy held elsewhere has no representation link" are not checked.

## Provenance

- **Read:** SPEC-001 §3, §4, §5.1, §5.3, §6, §7, §8, §10, §11 and the
  vocabularies in [../vocab/](../vocab/).
- **Checked:** both Turtle files parse; every concept IRI in the shapes exists
  in `vocab/`; the 54 files in `tests/` (all `spec-*.ttl` loaded together) give the expected result under pyshacl
  0.40.1, each invalid file failing for its intended rule (the output names it).
- **Not checked:**
  - the shapes against the SHACL Recommendation's text beyond what pyshacl
    accepts, and against any second SHACL engine;
  - EDTF values in `valid_time` (only `xsd:gYear`, `xsd:gYearMonth` and
    `xsd:date` are accepted, so an EDTF value fails and a profile that uses
    EDTF needs its own shape);
  - profile dimensions (rule 4 names them): a profile adds its own shapes;
  - checks across records (history, redirects), which need the whole store;
  - that the IRIs resolve: the namespace base is confirmed (GitHub Pages serves
    the `.ttl` files), but a term IRI such as `core:Assertion` is an identifier
    and returns no page.
- **Examples** use invented, neutral subjects.
