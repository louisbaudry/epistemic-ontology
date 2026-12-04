# SPEC-001 — Core assertion pattern

**Version:** 0.1 | **Status:** Approved by the owner, 2026-10-04. Amended 2026-10-15 by SPEC-005 decisions 1, 2 and 5 (the kind `assumption`, §5.4, `indicators` and the rendering rule in §5.3, conformance items 8 and 9) and 2026-10-21 by decision 7 (the optional `note` on an evidence link, §5.1) and 2026-10-22 by decision 8 (the optional `process_note` on the marker of an automated contribution, §10); see CHANGELOG.
**Supersedes:** — | **Superseded by:** —

### Provenance of this draft

Drafted by an AI assistant (Anthropic Claude Code agent session) at the
owner's direction. Approved by the owner on 2026-10-04; the text is otherwise unchanged by the approval.

- **Read in full:** eight earlier decision records and a band table, and one
  earlier specification (§1–§2.1), none cited here (CHANGELOG, 2026-10-19);
  one adopting project's profile of this model.
- **Verified against the standards' own texts (2026-10-03):** the CRMinf 1.2.1
  class and property definitions used in §9; the PROV-O ontology file (domain,
  range and subproperty of each property used); the Web Annotation vocabulary
  file (each class and property used). Fetched from cidoc-crm.org and w3.org.
- **Verified against the standards' own texts (2026-12-04):** CIDOC CRM 7.1.3
  (`E2 Temporal Entity`, `E3 Condition State`, `E52 Time-Span`, `P4 has
  time-span`, `P81 ongoing throughout`, `P82 at some time within`, from the HTML edition on
  cidoc-crm.org); the CRMinf 1.2.1 definitions of `I2`, `I5`, `I6` and `J1`
  (the class and property listing on cidoc-crm.org); the PROV-O ontology file
  (`wasInfluencedBy`, `wasDerivedFrom`, `qualifiedDerivation`, `Derivation`);
  the Library of Congress EDTF specification of 2019-02-04 (levels 0 and 1);
  RFC 5646 (BCP 47) §2.2.3. The SKOS row relies on the check recorded in
  `vocab/README.md` (2026-10-14), not repeated here.
- **Not verified:** the wording of the ICD 203 bands (the seven terms were
  later checked against ICD 203's table; see CHANGELOG); ISO 8601-1 and
  ISO 8601-2 themselves (not freely available; only the EDTF specification's
  account of them was read). §9 marks each row.

---

## 1. Purpose and scope

This specification defines the one pattern every statement of knowledge
follows, so that "what a source says", "what was established" and "what an
analyst concludes" are never confused, and so that uncertainty and absence
are recorded explicitly.

**In scope:** the assertion, its kinds, its basis in evidence, the separate
assessments attached to it, absence, quantities, revision, and the recording
of automated assistance.

**Out of scope:** persons and organisations (a later spec); sources, captures
and excerpts beyond what an evidence link needs; vocabularies as data;
argument structure (schemes and defeaters); physical schema, storage and
interchange formats. The pattern here covers documentary assertions,
evidence relations, project assertions and assessments.

The key words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119 and
RFC 8174, and only where a conformance check can follow.

## 2. Terms

| Term | Meaning |
|---|---|
| **Referent** | Anything a statement can be about: a person, organisation, place, event, product type, document. |
| **Source** | A document, page, record, recording or other artefact that says something. |
| **Excerpt** | A short passage of a source, quoted verbatim with a locator. |
| **Assertion** | A recorded statement about a referent, with a kind, a holder, a basis and its uncertainty. |
| **Evidence link** | A relation from an excerpt to an assertion, with a stance. |
| **Assessment** | A judgment attached to an assertion: likelihood, analytic confidence, and any profile-defined dimension. |
| **Asserter** | The agent who holds an assertion: a person, a source, an organisation or a process. |
| **Dependency** | A relation from an assertion to an assumption it rests on, stating what follows for it if the assumption proves wrong (§5.4). |

"Fact" is a word of ordinary speech, not a stored kind (decision recorded in
CHANGELOG 0.1.0). It is a **display label**, derived and never stored:

1. The label "fact" MAY be shown for an assertion of kind `finding` that has at
   least one active supporting evidence link (§5.1).
2. It MUST be computed when shown. If the last supporting link is withdrawn,
   the label disappears with it; nothing is migrated.
3. A profile MAY apply a stricter rule (for example, a minimum number of
   independent origins, §5.2, or a `reviewed` state). It MUST state that rule
   in the profile, and MUST NOT show the label for assertions that fail the
   rule in rule 1.
4. No stored field, identifier or export uses `fact` as a kind.

## 3. Assertion kinds

Every assertion carries exactly one kind. `assumption` is the core's own
addition (SPEC-005 §4.1, owner, 2026-10-15).

| Identifier | Meaning |
|---|---|
| `observation` | A direct record of what was perceived or measured, by a named observer, with the instrument or method. |
| `claim` | A proposition asserted by a source or actor, held by them, recorded with attribution. Recording a claim does not establish it. |
| `assessment` | An evaluative judgment by a named assessor on a stated basis. |
| `hypothesis` | A proposition put forward for testing, with no commitment that it is true. |
| `assumption` | A supposition used to frame or support an argument, held by the analyst or project that adopts it and not asserted as true of the world (§5.4). |
| `finding` | A conclusion of a defined investigation, with its scope and method. |
| `project-conclusion` | A conclusion the project as a whole adopts after review. |

Rules:

1. A kind MUST NOT be changed on an existing assertion. A claim that is later
   established is a new `finding` that cites the claim; the claim remains.
2. A `finding` MUST have at least one active supporting evidence link (§5).
   A profile that cannot meet this MUST NOT use the kind.
3. An attributed claim and a finding with the same wording are different
   assertions. "The company says X" and "X" are never the same record.
4. `finding`, `claim` and `assessment` are **required**: every conforming
   profile supports them. `observation`, `hypothesis`, `assumption` and
   `project-conclusion` are **optional**: a profile uses them only if it needs
   them, and a profile MUST NOT give any of the seven identifiers another
   meaning.
5. A profile MUST NOT add a kind without a recorded decision in this
   repository.
6. **Receiving an unsupported kind.** When assertions are exchanged and the
   receiver does not support a kind, it MUST NOT silently drop the assertion or
   convert it to another kind. It MUST either store it with its original
   kind identifier, marked unsupported and held as `draft` (§10), or reject it
   with a stated reason.

## 4. The assertion record

An assertion carries the following elements. The pattern is
implementation-neutral.

| Element | Content | Required |
|---|---|---|
| `id` | Opaque, immutable, never reused. | MUST |
| `kind` | One of §3. | MUST |
| `subject` | The referent the assertion is about. | MUST |
| `content` | The proposition: a typed relation, a value with a quantity (§7), a status, or an absence (§6). | MUST |
| `valid_time` | When the proposition holds in the world. Partial dates allowed (§8). May be unknown. | MAY |
| `asserted_at` | When the assertion entered the record. | MUST |
| `asserter` | Who holds it (§2). For a `claim`, the source or actor making it, not the recorder. | MUST |
| `recorded_by` | Who entered it. | MUST |
| `basis` | Evidence links (§5) and, for judgments, the reasoning in prose. | MUST for `finding` and `assessment` |
| `assessment` | Likelihood and confidence where assessed (§5.3). | MAY |
| `review` | `draft`, `unreviewed` or `reviewed` (§10). | MUST |
| `supersedes` | The assertion(s) this one replaces (§8). | MAY |

Two times are always kept apart: **`valid_time`** is about the world;
**`asserted_at`** is about the record. "What did we believe on a given date"
filters on the second; "what was true of a given period" filters on the first.

## 5. Evidence and assessment

### 5.1 Evidence links

An evidence link joins one excerpt to one assertion with a **stance**:
`supports`, `contradicts` or `contextualizes`.

1. Stance belongs to the link, not to the excerpt. The same excerpt may
   support one assertion and contradict another.
2. A link MAY be withdrawn with a reason. It MUST NOT be deleted. An assertion
   whose last supporting link is withdrawn MUST be flagged for review, not
   silently left standing.
3. An excerpt MUST keep the passage verbatim in its original language. A
   translation is stored beside it, with its method, and is never evidence in
   place of the original.
4. A link MAY carry one `note`: prose saying why the source pertains to this
   assertion, or, on a `contextualizes` link, why it is included. It explains
   pertinence only. It is not a stance, not an assessment of the source and not
   evidence, and it carries no level or score. It is optional: where the
   excerpt makes the pertinence apparent, none is needed. Pertinence is a
   property of the use of a source for an assertion, which is why the note is on
   the link and not on the source or the excerpt (SPEC-005 §7, decision 7).

### 5.2 Independence of origin

Corroboration counts **independent origins**, not documents. Five reports
repeating one release are one origin. Where it matters, a source's dependence on
another is recorded as a typed relation, from this list:
`cites`, `reposts`, `syndicates`, `derives-from`,
`shares-underlying-document`, `shares-underlying-witness`,
`common-evidentiary-origin`. An implementation SHOULD be able to report how
many independent origins support an assertion. Independence is a researched
conclusion, the established absence of dependence, never a default assumption.
A profile MAY record only an untyped "derived from" link, and then MUST NOT
count origins as independent from it alone.

### 5.3 Assessments

Uncertainty has separate dimensions and they MUST NOT be collapsed into one
number:

| Dimension | Meaning | Values |
|---|---|---|
| **Likelihood** | How probable the proposition is. | The ICD 203 bands, stored by identifier, never as a number: `almost-no-chance`, `very-unlikely`, `unlikely`, `roughly-even-chance`, `likely`, `very-likely`, `almost-certain`. |
| **Analytic confidence** | How good the basis for the judgment is: evidence quality, independence of origin, strength of reasoning. | `low`, `moderate`, `high`, or `not-assessed`. |

`not-assessed` is a state, not a level: it records that nobody has yet judged
the basis, so it is never ordered between or compared with `low`, `moderate`
and `high`. It is an addition to the three-level scale `low`, `moderate`, `high`; an
exchange with a system that has only the three levels MUST drop the dimension,
not map it to `low`.

Each assessment that has a level MUST carry a short rationale;
`not-assessed` needs none.

Likelihood has no `not-assessed` value. An assessment whose likelihood is not
given, where the gap matters, records why with an absence state from §6
(for example `not-applicable` for an assessment of a capability, or
`not-researched`); it does not use a likelihood value.

Likelihood and analytic confidence are the only assessment dimensions in the
core. A dimension that depends on something a project owns, such as a baseline
of what is already known (novelty) or an agreed research question (relevance),
is defined **in the profile that uses it**, not here. A profile that adds one
MUST define its values and meaning in the profile, MUST NOT reuse a core
identifier for it, MUST NOT combine it with any other dimension into a score,
and MUST NOT average contradictory assessments.

The identifier of a profile-defined dimension MUST carry the profile's own
prefix, written `<profile>:<name>` (for example `example-project:relevance`),
where the profile declares its prefix as a short lowercase token. The core
defines no such dimension and no values for one, so two profiles that both
use the word "relevance" never share an identifier.

An assessment MAY carry **indicators**: short prose naming observable
conditions that, if detected, would change the judgment, its likelihood or its
confidence. They are text only, with no structure (SPEC-005 §4.2).

**Rendering.** A text generated from assertions MUST NOT state a likelihood band
and an analytic confidence level in the same sentence (ICD 203 D.6.e(2)(b); see
SPEC-005 §4.5).

### 5.4 Assumptions and dependencies

An **assumption** is a supposition used to frame or support an argument. It is
not a `claim` (nobody asserts it as true of the world), not a `finding` (no
investigation concluded it), not an `assessment` and not a `hypothesis` (which
is put forward for testing, not held so that an argument can proceed). The
wording follows ICD 203 D.6.e(3) (SPEC-005 §4.1).

1. An assertion of kind `assumption` is held by the analyst or project that
   adopts it (its `asserter`). It follows every other rule of §4 and §10.
2. An assertion rests on an assumption through a **dependency**: one record
   that names the dependent assertion, the assumption, and, as required text,
   what follows for the dependent assertion if the assumption proves wrong. The
   text is on the dependency and not on the assumption, because the consequence
   differs between dependents.
3. A dependency MAY be withdrawn with a reason. It MUST NOT be deleted.
4. An assumption is not evidence. It never counts toward the supporting link a
   `finding` needs (§3 rule 2), which only an evidence link (§5.1) can give.
5. When an assumption is superseded (§8) or found wrong, each assertion with an
   active dependency on it MUST be flagged for review, not silently left
   standing.
6. That an assertion rests on an assumption nobody recorded cannot be checked.
   Recording a dependency is how an assertion states that it does.

## 6. Absence

A missing value never means "no". Where a gap matters it is recorded with one
of the absence states:

`unknown`, `not-researched`, `no-evidence-found`, `unavailable`, `withheld`,
`redacted`, `lost-or-destroyed`, `not-applicable`, `indeterminate`.

"No evidence found" is a `finding` with its scope and method, not an empty
field. An explicit negative ("X did not occur") is an ordinary assertion:
attributed, dated and evidenced.

## 7. Quantities

A number taken from a source keeps its **original expression** as written
(in the original language where relevant), together with its semantic type
(`exact`, `approximate`, `at-least`, `at-most`, `range`, `greater-than`,
`fewer-than`), value or values and unit, stated precision, any uncertainty the
source gives, and, for a computed value, its derivation method. A converted or
normalised value is derived data, stored beside the original and never in place
of it. Aggregation respects the semantic type: a sum of `at-least` values is an
`at-least`.

## 8. Dates, language and revision

- Dates a source gives MAY be partial: ISO 8601 text (`2026`, `2026-09`,
  `2026-09-29`). A date MUST NOT be padded to a day the source did not give.
  Where uncertainty or approximation must be expressed, EDTF MAY be used.
- Language is a BCP 47 tag. An original and its transliteration carry
  different tags (`uk` and `uk-Latn`).
- Assertions are append-only. A correction is a new assertion with `supersedes`
  naming the one it replaces; the earlier one stays readable. Removal of
  material that must not be kept is a governed exception recorded outside the
  assertion, not an edit.

## 9. Mappings to standards

Verified means checked against the standard's own published definitions:
on 2026-10-03 (CRMinf 1.2.1, the PROV-O ontology file, the Web Annotation
vocabulary file) or on 2026-12-04 (the assumption, `valid_time`, partial-date and language rows; see Provenance). They
are conceptual mappings, not a schema.

| This spec | Standard | Mapping | Status |
|---|---|---|---|
| Assertion | CRMinf | An `I2 Belief` held by the asserter, `J4 that` an `I4 Proposition Set`, with `J5 holds to be` an `I6 Belief Value`. | Verified |
| How an assertion came about (`basis`) | CRMinf | The belief is concluded (`J2 concluded that`) by an `I1 Argumentation`. For a `finding` or `assessment` that is an `I5 Inference Making`, whose premises are beliefs (`J1 used as premise`). For adopting what a source says it is an `I7 Belief Adoption`, which rests on trust in the source and is `J7 based on evidence from` an `E73 Information Object`, and yields an `I12 Adopted Belief`. A reviewer adopting an automated proposal (§10) is an `I7`. | Verified |
| Evidence stance (`supports`, `contradicts`, `contextualizes`) | CRMinf | No stance property was found in CRMinf 1.2.1's property list; `J7` and `J1` say only that something is evidence or a premise. Stance is an extension. | Verified: gap |
| Assertion, asserter, recording | PROV-O | The assertion as a `prov:Entity`; `prov:wasAttributedTo` an agent (domain Entity, range Agent); `prov:wasGeneratedBy` the recording activity (domain Entity, range Activity). | Verified |
| `supersedes` | PROV-O | `prov:wasRevisionOf` (Entity to Entity, a subproperty of `prov:wasDerivedFrom`), where the new assertion revises the old; otherwise `prov:wasDerivedFrom`. | Verified |
| Excerpt to source | PROV-O | `prov:wasQuotedFrom` (a subproperty of `prov:wasDerivedFrom`); PROV-O says the more specific subproperty should be used where it applies. | Verified |
| Excerpt locator | Web Annotation | An annotation whose target (`oa:hasTarget`) is a `oa:SpecificResource` with `oa:hasSource` the preserved copy and `oa:hasSelector` a `oa:TextQuoteSelector` (`oa:exact`, `oa:prefix`, `oa:suffix`) and, where stable, a `oa:TextPositionSelector` (`oa:start`, `oa:end`, 0-based). | Verified |
| Verbatim excerpt text | Web Annotation | `oa:exact` is defined as the selected text "after normalization", so it is not guaranteed verbatim. The excerpt therefore keeps the verbatim passage in its own field and uses the selector only to locate it. Position selectors hold only against the exact preserved copy they were made on, which is why the core anchors to captures (SPEC-003). | Verified: caveat |
| Assumption, dependency (§5.4) | CRMinf | An `assumption` is an `I2 Belief`; the dependent assertion's `I5 Inference Making` uses it as premise (`J1 used as premise`, domain `I5`, range `I2`). CRMinf has no class or belief value that marks a belief as a supposition rather than a conclusion (`I6 Belief Value` requires only "TRUE", "FALSE" and "UNKNOWN"), and nothing for `if_wrong`. Both are extensions. | Verified: gap |
| Assumption, dependency (§5.4) | PROV-O | The dependent assertion `prov:wasDerivedFrom` the assumption (domain and range `Entity`), qualified with `prov:qualifiedDerivation` to a `prov:Derivation` that can carry `if_wrong` and `withdrawn_reason`. PROV-O says `prov:wasInfluencedBy` should not be used without one of its subproperties, so the broader relation is not used. Reading a dependency as a derivation ("the construction of a new entity based on a pre-existing entity") is a judgement, not a PROV-O statement. | Verified: caveat |
| Vocabularies (kinds, stances, bands, absence) | SKOS | Each as a concept scheme, identifiers as concept notations (`skos:notation`). | Verified: SKOS terms checked 2026-10-14 (`vocab/README.md`) |
| `valid_time` | CIDOC CRM 7.1.3 | The event or state the proposition is about is an `E2 Temporal Entity` that `P4 has time-span` an `E52 Time-Span` (many to one); a partial date bounds that time-span, for example through `P81 ongoing throughout` (minimum extent) and `P82 at some time within` (maximum extent), both from `E52` to `E61 Time Primitive`. Caveat: `E3 Condition State` covers only the physical condition of material things, so a non-physical state (holding a role, owning a share) has no specific CRM class; `E2` is abstract and typically has no direct instances. | Verified: caveat |
| Partial dates (§8) | EDTF, ISO 8601 | `2026`, `2026-09` and `2026-09-29` are EDTF level 0 (reduced precision for year and for month), which the EDTF specification says are features of ISO 8601-1. The uncertainty and approximation qualifiers `?`, `~` and `%` are EDTF level 1, features of ISO 8601-2. | Verified: EDTF specification (2019-02-04); ISO 8601 not read |
| Language and script tags (§8) | BCP 47 (RFC 5646) | A tag is language plus optional four-letter script subtag from ISO 15924, which follows the language subtag (§2.2.3); `uk-Latn` is Ukrainian in Latin script, as RFC 5646's own example `sr-Latn` is Serbian in Latin script. | Verified |

The planned crosswalk spec will extend these and record where each loses
information.

## 10. Review and automated assistance

`review` takes one of: `draft` (proposed, not adopted; the starting state of
anything a process proposed), `unreviewed` (entered by the analyst, not yet
checked by anyone else), `reviewed`.

Output from a language model or other automated process MUST NOT become
evidence, and MUST NOT enter as anything but `draft`. Where a process
contributed to an assertion, the record MUST carry, fixed at creation: the
process or model identifier, its role (for example `extraction`, `translation`,
`suggested-match`) and the date. A reviewer's adoption is a separate, attributed
act. Until then the assertion is a belief held by the automated agent, not by
the project.

The record MAY also carry one `process_note`: prose describing the process well
enough to repeat its use, such as its version, the prompt or parameters, its
settings, information about its training data, and any performance figures the
provider states. It is fixed at creation with the rest of the record. A stated
performance figure is the provider's claim about the process: it is not a
likelihood or an analytic confidence, MUST NOT be mapped to either (§5.3), and
does not make automated output evidence (SPEC-005 §7, decision 8).

## 11. Conformance

An implementation conforms to this core if, for every assertion it stores:

1. exactly one kind from §3, never changed, and the three required kinds
   supported;
2. a `finding` has an active supporting evidence link, and the last one's
   withdrawal flags it;
3. stance lives on the evidence link;
4. no single score combines likelihood, confidence or any profile dimension;
5. quantities, dates and original-language text are kept as the source gave
   them;
6. corrections supersede and never overwrite;
7. automated output enters as `draft` with its marker;
8. a dependency names an assumption and states what follows if it proves wrong
   (§5.4);
9. a text generated from assertions never states a likelihood band and an
   analytic confidence level in one sentence (§5.3). This concerns generated
   text and is not checked by the shapes.

Machine-readable conformance tests (SHACL shapes), approved 0.1, are in
[`shapes/`](../shapes/spec-001.ttl); they check what a
single record can show and say which rules they leave out.

## 12. Candidate decisions for the owner

Items 1 to 6 are decided.

1. ~~**`fact` as a kind.**~~ Decided: not a stored kind; a derived display
   label (§2). Recorded in CHANGELOG 0.1.0.
2. ~~**`observation`, `hypothesis`, `project-conclusion`.**~~ Decided:
   optional in the core; `finding`, `claim` and `assessment` required; receivers
   follow §3 rule 6. Recorded in CHANGELOG 0.1.0.
3. ~~**`not-assessed` confidence.**~~ Decided: a core value, as a state and
   not a level (§5.3). Recorded in CHANGELOG 0.1.0.
4. ~~**Where profile-level assessment dimensions live** (novelty,
   relevance).~~ Decided: in profiles only (§5.3). Recorded in CHANGELOG 0.1.0.
5. ~~**Likelihood without a value.**~~ Decided: no new likelihood value; a
   likelihood that is not given records why with a §6 absence state (§5.3).
   Recorded in CHANGELOG 0.1.0.
6. ~~**Naming of profile dimensions.**~~ Decided: a profile-defined dimension's
   identifier carries the profile's prefix, `<profile>:<name>` (§5.3). Recorded
   in CHANGELOG 0.1.0.
