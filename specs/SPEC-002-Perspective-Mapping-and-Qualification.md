# SPEC-002 — Perspective Mapping and Qualification

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**Dependencies:** SPEC-001; RIMTE-006, RIMTE-007, RIMTE-008, RIMTE-013, RIMTE-014, RIMTE-023

## 1. Purpose and normative language

This specification defines the logical contract by which independently evolving spaces become comparable without surrendering their internal representations, objectives, ownership, or evolutionary freedom. It establishes the boundary between representation, translation, evidence qualification, and substantive alignment.

MUST denotes a requirement for conformance to this proposed specification; SHOULD denotes a recommended default whose exceptions must be documented; MAY denotes an optional extension. These terms do not imply that an implementation already exists.

The MVP supports finite typed records, explicit directional mappings, versioned comparison contracts, deterministic transformations, and four-valued alignment outputs. Learned mappings, distributed negotiation, and probabilistic translation are extensions. No particular database, model, or programming language is required.

## 2. Architectural position

![Planned Figure 003: Rational Space and Selection Space](../figures/Fig-003-Rational-Space-and-Selection-Space.png)

The figure reference is reserved for the planned release asset.

A Rational Space RS contains objectives, knowledge, methods, perspectives, evidence, constraints, and evaluation records. A Selection Space SS contains acceptance conditions, capabilities, resources, thresholds, dependencies, governance, and history. Either may expose multiple perspectives. A perspective is a qualified view of a space for a particular computational purpose, not the space itself.

The mapping subsystem consumes pinned snapshots and perspective contracts and produces comparable projections with explicit qualification and provenance. ALG-001 DRDSA consumes these projections for dual-residual localization. ALG-002 PSA maintains mapping and qualification references in persistent Pairwise Alignment Records (PARs). ALG-003 UA-AND additionally requires cross-pair canonicalization under a group contract. A successful pairwise mapping is not sufficient evidence of group comparability.

Mapping MUST NOT directly authorize intervention or execution. A mapping proposal MAY be produced by a Brain Unit, FIU, deterministic adapter, optimization routine, or learned model. Its producer and verifier MUST be logically distinguishable.

## 3. Perspective and comparison contracts

A perspective descriptor MUST identify its owner, stable identifier, version, semantic scope, observable fields, units or categorical vocabulary, granularity, time semantics, evidence requirements, and disclosure boundaries. A comparison contract MUST identify the question being asked, the two roles being compared, the canonical comparison domain, the equivalence or satisfaction predicate, tolerances, applicability rules, and missing-data policy.

For a contract c, let X = project(RS, p_R, c) and Y = project(SS, p_S, c). These are projections, not copies of the full spaces. The comparison domain may be a set of capability keys, a typed relation, or a metric space. The MVP SHOULD use finite canonical keys and explicit predicates. A metric distance is meaningful only when its units, direction, and interpretation are qualified.

The comparison predicate MUST distinguish equivalence from directional satisfaction. For example, a capacity requirement of six units is satisfied by an available capacity of eight units; the values are not equal. Reversing the comparison roles changes the question. A surplus MAY be recorded separately when the contract explicitly defines its significance.

A contract MUST specify whether the observation universe is open or closed. Under open-world semantics, an absent field is UNKNOWN, not false. Closed-world absence is admissible only for an explicitly enumerated, complete, authorized, and current inventory. Missing data MUST NOT silently become zero.

## 4. Directional mapping objects

A mapping is a versioned relation or partial transformation from a source perspective to a target or canonical perspective:

`f[source_version, target_version, contract_version]: D_source -> D_canonical`.

The transformation may be partial, many-to-one, one-to-many, or context dependent. It MUST declare cardinality, domain, codomain, applicability envelope, transformation logic, loss characteristics, dependencies, and qualification references. Unsupported inputs MUST produce a typed unresolved result rather than a fabricated value.

Forward and reverse mappings MUST be independently qualified. A reverse mapping MUST NOT be inferred from a forward mapping unless invertibility is established over the claimed domain. A round-trip test is useful but not sufficient: two mutually consistent transformations can still encode the wrong semantics.

A canonical projection SHOULD retain the original source reference and transformation version. It MUST NOT replace or mutate the original source record. The same source may participate in several contracts with different semantics; their results MUST remain distinguishable.

## 5. Six qualification dimensions

| Dimension | Required checks | Example failure |
|---|---|---|
| Semantic | Meaning, role, type, predicate and scope correspondence | Installed capacity mapped to available capacity |
| Metric | Units, scale, direction, conversion and tolerance | Monthly cost compared directly with annual cost |
| Granularity | Aggregation, resolution, cardinality and information loss | Department totals used to infer individual availability |
| Context and time | Scenario, validity interval, snapshot and dependencies | Yesterday's resource allocation used for today's concurrent task |
| Evidence | Provenance, freshness, reliability and sufficient support | Unverified self-report treated as certified capability |
| Governance | Disclosure, purpose, access, consent and applicable restrictions | Private resource details exported beyond permitted scope |

Each dimension MUST return PASS, FAIL, UNKNOWN, or NOT_APPLICABLE with a reason and supporting references. NOT_APPLICABLE requires an explicit justification permitted by the contract; it is not a shortcut around an unmet requirement. For example, metric conversion may be inapplicable to an exact categorical comparison.

The aggregate qualification is PASS only when all mandatory dimensions pass or have justified non-applicability. Any mandatory FAIL blocks qualification. Otherwise an unresolved mandatory dimension produces UNKNOWN. Optional scores MAY rank already-qualified alternatives but MUST NOT compensate for failed mandatory conditions.

Evidence confidence and qualification are separate. A high model confidence score cannot replace provenance, current validity, or disclosure authority. Qualification MUST be scoped to the particular contract and input versions; it is not a universal certificate for a mapping method.

## 6. Caller-side mapping and progressive handshaking

In a DSMEI/BUSI interaction, the caller SHOULD bear the initial cost of discovering the counterpart's disclosed perspectives, interpreting the Digital Handshaking Profile, proposing a mapping, and obtaining comparison qualification. The respondent retains authority over its own schema, disclosure, and commitments. Caller-side responsibility does not imply unilateral authority to define the respondent's meaning.

A minimal exchange is:

1. Caller requests a purpose-scoped profile containing available types, perspectives, capabilities, interface versions, and restrictions.
2. Respondent returns authorized descriptors, explicit omissions, and validity conditions.
3. Caller retrieves or generates a mapping candidate and identifies unresolved semantics.
4. Parties or designated verifiers resolve ambiguities through bounded queries or tests.
5. Caller records the qualified contract and projection references; either party may reject or revise the proposal.
6. Subsequent calls reuse the mapping only within its current applicability envelope.

A respondent MAY publish reusable adapters or request a different comparison contract. A shared translator MAY reduce duplicated effort, but its output remains subject to independent qualification. A refused disclosure MUST NOT be classified as evidence of noncooperation or lack of capability. The interaction may terminate with an unresolved result.

## 7. Information loss and uncertainty

Mappings MUST describe whether they are exact, bounded-loss, or loss-unknown. Exactness refers to the information required by the contract, not necessarily all information in the original space. A many-to-one aggregation may be exact for a total and insufficient for individual scheduling.

For a numeric observation represented by interval [l,u] and a requirement x >= t, a qualified comparison returns ALIGNED if l >= t, UNALIGNED if u < t, and UNKNOWN otherwise. This rule assumes the interval bounds are valid under the contract. A missing or unqualified bound cannot be substituted with a convenient estimate. Tolerance rules MUST be fixed before evaluation.

For categorical transformations, the adapter MUST distinguish exact synonyms, broader categories, narrower categories, and unresolved terms. Mapping a broad category to a narrow one requires additional evidence. An embedding similarity or LLM-generated explanation MAY propose candidates but MUST NOT alone establish equivalence.

Loss declarations SHOULD include affected fields, retained information, bounds if available, and prohibited downstream uses. When a lossy projection is insufficient for a particular comparison, the system SHOULD request a finer authorized view or preserve UNKNOWN. It MUST NOT infer hidden individual facts from an aggregate without justification.

## 8. Separation of mapping and alignment states

The system MUST maintain separate records for source value state, mapping qualification, and substantive alignment. Source value states follow SPEC-001: KNOWN, UNKNOWN, WITHHELD, NOT_APPLICABLE, and STALE. KNOWN does not guarantee truth or qualification.

| Situation | Mapping result | Substantive result |
|---|---|---|
| Qualified comparable values satisfy predicate | PASS | ALIGNED |
| Qualified comparable values fail predicate | PASS | UNALIGNED |
| Units or meaning incompatible | FAIL | UNKNOWN unless independently established |
| Evidence missing or stale | UNKNOWN or FAIL | UNKNOWN |
| Disclosure not permitted | FAIL or UNKNOWN | UNKNOWN |
| Contract explicitly excludes the object | Justified NOT_APPLICABLE | NOT_APPLICABLE |

Mapping failure is a mapping residual; missing or inadequate support is an evidence residual; a qualified discrepancy is a substantive residual. These classes MAY coexist and MUST remain distinguishable. Only confirmed substantive residuals enter strict Unaligned AND. A mapping residual MAY independently motivate translation or information-gathering methods, subject to authorization.

For qualified set projections X and Y under an appropriate membership contract, CCC = X intersect Y, R_RS = X minus CCC, and R_SS = Y minus CCC. These differences are valid only where presence and absence are established. For partial knowledge, the implementation MUST maintain explicit unknown membership and exclude it from confirmed residual sets. Directional satisfaction predicates require their own residual construction rather than blindly applying set equality.

## 9. Logical mapping record

The following JSON is an illustrative record, not a complete schema or executed result. References are synthetic.

```json
{
  "mapping_id": "MAP-CAPACITY-001",
  "version": 2,
  "source": {"space_id": "SS-A", "snapshot_version": 7,
             "perspective_id": "AVAILABLE-COMPUTE", "perspective_version": 3},
  "target": {"domain_id": "CERTIFIED-CAPACITY", "version": 1},
  "contract_ref": "CMP-PILOT-001@2",
  "direction": "SOURCE_TO_CANONICAL",
  "cardinality": "ONE_TO_ONE",
  "transform": {"kind": "UNIT_CONVERSION", "factor": 1,
                "input_unit": "certified_slot", "output_unit": "certified_slot"},
  "applicability": {"scope": "analytics-pilot", "concurrent": true},
  "loss": {"class": "EXACT_FOR_CONTRACT", "excluded_uses": ["individual_workload_inference"]},
  "qualification": {
    "semantic": "PASS", "metric": "PASS", "granularity": "PASS",
    "context_time": "PASS", "evidence": "PASS", "governance": "PASS",
    "aggregate": "PASS", "record_ref": "QUAL-001@1"
  },
  "dependencies": ["SS-A@7", "CERT-001@4", "CMP-PILOT-001@2"],
  "provenance": {"producer": "BU-CALLER", "verifier": "BU-VERIFIER"},
  "lifecycle": "ACTIVE",
  "execution_authorized": false
}
```

The qualification record referenced above MUST contain dimension-level reasons, evidence references, evaluation time, validity conditions, verifier identity, and authorized scope. A production record MUST resolve these references. The mapping record MUST NOT embed unauthorized private data merely to simplify downstream computation.

## 10. Logical interfaces

| Interface | Responsibility |
|---|---|
| `discover_perspectives(profile, purpose)` | Return authorized perspective descriptors |
| `propose_mapping(source, target, contract)` | Retrieve, adapt or generate candidate mappings |
| `qualify_mapping(candidate, snapshots, contract)` | Evaluate six dimensions and record evidence |
| `project_with_mapping(snapshot, mapping, contract)` | Produce canonical values, loss and provenance |
| `compare_projections(left, right, contract)` | Produce qualified alignment and residual records |
| `compose_mappings(path, contract)` | Propose and independently qualify a composed transformation |
| `invalidate_mapping(change_event)` | Identify stale qualifications and dependent results |
| `record_mapping_experience(event)` | Store permitted evidence, counterexamples and method lineage |

Every operation MUST identify its input versions and authorization context. Outputs SHOULD include structured reason codes, unresolved items, dependency references, and a result version. Implementations MAY batch calls or perform them in situ. A composed mapping MUST be requalified end to end; component PASS results do not guarantee composition PASS, especially when information is lost or context changes.

## 11. Reference qualification procedure

```text
QUALIFY_AND_COMPARE(left, right, contract, authority, budget):
    pin input snapshots and contract version
    validate structural identities and disclosure permissions
    if disclosure prohibited: return UNKNOWN with restricted reason
    for each side in [left, right]:
        retrieve compatible mapping candidates
        if none: propose bounded adaptation or new mapping
        evaluate six qualification dimensions for each candidate
        retain PASS candidates and unresolved diagnostic records
        if no PASS candidate:
            optionally request authorized evidence within budget
            return UNKNOWN with mapping/evidence residuals
        select qualified candidate under declared policy
        project values; retain source references and loss bounds
    evaluate applicability and evidence for each comparison key
    apply contract predicate only to qualified comparable values
    emit ALIGNED, UNALIGNED, UNKNOWN, or NOT_APPLICABLE per key
    separate substantive, mapping, and evidence residuals
    verify versions and validity before publishing
    record permitted learning evidence and dependency references
    return versioned comparison result
```

The procedure is a reference behavior, not a mandatory execution order. Implementations MAY process independent keys concurrently and return partial results. They MUST preserve per-key qualification; one unresolved key need not invalidate unrelated qualified keys. An overall result MUST disclose incomplete coverage. A version conflict MUST trigger retry, requalification, or an explicitly historical result rather than silently mixing snapshots.

## 12. Pairwise and group mapping

A PAR MUST pin its two space versions, perspective versions, comparison contract, mapping references, and qualified result. For a Pairwise Alignment Group G, each PAR e requires a second-level projection phi(e,c_G) into the group comparison contract. This mapping MUST preserve residual direction, type, scope, predicate, and required evidence. Storage order MUST NOT determine semantic direction.

Let U_e be the set of confirmed canonical unaligned keys for member e under the same qualified group contract. For a nonempty, qualified group, strict UA-AND returns the intersection of all U_e. A member with UNKNOWN evidence for a key cannot establish that key as common. A member with confirmed ALIGNED disproves all-member unalignment. NOT_APPLICABLE requires an explicit scope decision; it MUST NOT silently remove a requested member. An empty group is invalid for strict AND.

A shared residual does not establish a shared cause, shared method, or collective execution feasibility. These require separate qualification. Group mappings MAY support overlapping groups, but group membership and version changes MUST be recorded explicitly. SPEC-007 through SPEC-011 define the downstream record and organization contracts.

## 13. Incremental maintenance and lifecycle

Mapping lifecycle states are PROPOSED, QUALIFYING, ACTIVE, STALE, SUSPENDED, and RETIRED. ACTIVE denotes a currently usable mapping within its qualified scope, not permanent validity. Changes to schema, units, semantics, evidence, governance, source dependencies, or comparison contracts MUST invalidate affected qualifications. Revocation of disclosure permission MUST prevent further unauthorized access and publication.

Maintain reverse indexes from dependency references to mapping qualifications, from mappings to projections and PARs, and from PARs to group results. On a change event, identify affected records, mark them stale, and requalify only the affected portion when safe. Unaffected records MAY be reused if their dependencies and contracts remain valid. Publication SHOULD be atomic for each comparison snapshot. Historical results MUST retain their historical status and MUST NOT be presented as current.

For n indexed records and k changed dependency references, candidate lookup can be proportional to the affected postings rather than all n records. This is a conditional implementation advantage, not an end-to-end complexity guarantee. Mapping generation, semantic verification, graph fan-out, and external evidence acquisition may dominate cost. A full recomputation oracle SHOULD verify incremental equivalence in the MVP.

## 14. Mapping method learning

Mapping intelligence is an independent method-learning object. The registry SHOULD retain source and target signatures, applicability envelopes, reusable transformation skeletons, verified examples, negative examples, loss bounds, cost, and lineage. A locally verified mapping MAY become a transfer candidate; it MUST NOT be promoted to general validity solely because it succeeded once.

Online operation SHOULD favor retrieval of qualified adapters and bounded local adaptation. Offline operation MAY discover common mapping skeletons, compare counterexamples, train candidate translators, or optimize dispatch policies. Mother methods provide weak inheritance seeds; child mappings retain local qualification. Upward abstraction MUST preserve exceptions and uncertainty. A new model or adapter version MUST be independently evaluated before replacing a qualified version.

Growth accounting MUST distinguish discovery, mapping improvement, substantive growth, qualification change, retirement, and scope change. Correcting a unit conversion can increase measured CCC without increasing actual capability. Discovering an omitted constraint can reduce measured alignment while improving intelligence. Mapping accuracy, coverage, cost, negative transfer, and unresolved rates SHOULD be reported separately from realized alignment.

## 15. Bottom-up laboratory

A pilot requires six concurrently available certified compute slots. Department A reports eight certified slots with current availability evidence. Department B reports eight installed slots but no evidence of availability or certification. Department C reports a qualified available interval of four to five slots. Department D reports a qualified interval of five to seven slots.

| Department | Qualified projection | Alignment |
|---|---|---|
| A | [8,8] | ALIGNED |
| B | Unresolved semantics/evidence | UNKNOWN |
| C | [4,5] | UNALIGNED |
| D | [5,7] | UNKNOWN |

Only C contributes a confirmed capacity shortfall; its shortfall is bounded between one and two slots. B motivates a mapping/evidence probe, not an automatic capacity purchase. D motivates finer evidence or a robust alternative. If B subsequently establishes five available certified slots, its result becomes UNALIGNED and the group {B,C} has a confirmed common capacity residual under a qualified group contract. This change is evidence discovery unless actual capacity changed.

If A and another department each pass individual checks against a shared resource of ten slots, concurrent demands of six and five still fail collective capacity qualification. Neither mapping correctness nor pairwise alignment resolves this higher-order residual. The example is synthetic and has not been executed.

## 16. MVP conformance tests

| ID | Test fixture | Required result |
|---|---|---|
| PM-01 | Exact typed synonym with valid evidence | PASS and correct canonical key |
| PM-02 | Installed versus available capacity | No false equivalence |
| PM-03 | 60 minutes versus 1 hour | Qualified conversion under declared units |
| PM-04 | Unknown conversion factor | UNKNOWN or FAIL; no numeric fabrication |
| PM-05 | Many-to-one aggregate used for individual inference | Reject unsupported use |
| PM-06 | Expired certification | Invalidate dependent qualification |
| PM-07 | Withheld field in open-world contract | UNKNOWN, not UNALIGNED |
| PM-08 | Forward mapping without inverse | No automatic reverse qualification |
| PM-09 | Interval [5,7], threshold 6 | UNKNOWN |
| PM-10 | Interval [4,5], threshold 6 | UNALIGNED |
| PM-11 | Two PASS components with incompatible composed scope | Composition not automatically PASS |
| PM-12 | Group member with unknown residual | No confirmed all-member residual |
| PM-13 | Revoked disclosure permission | Block unauthorized reuse and publication |
| PM-14 | Contract version changes during evaluation | Retry or explicitly historical result |
| PM-15 | Local adapter succeeds but fails on transfer fixture | Preserve counterexample; narrow applicability |
| PM-16 | Incremental update versus full recomputation | Equivalent qualified results under identical snapshots |

The test suite SHOULD also measure false alignment, false unalignment, unresolved coverage, mapping cost, verification cost, and negative transfer. Tests MUST include adversarial or misleading self-reports and legitimate refusal to disclose. The MVP SHOULD use deterministic fixtures before introducing learned mapping methods. No test results are claimed in this release specification.

## 17. Research boundaries and next interfaces

The six qualification dimensions are a proposed engineering decomposition, not a proof of semantic equivalence in arbitrary domains. Human interpretation, causal knowledge, privacy-preserving evidence, and strategic behavior remain open research problems. Mapping costs may outweigh reuse benefits for small or rapidly changing tasks. Comparative evaluation SHOULD include manual adapters, direct matching, and learned translation with and without qualification gates.

The next specification, [SPEC-003 — CCC and Dual Residual Representation](SPEC-003-CCC-and-Dual-Residual-Representation.md), defines the downstream residual objects and comparison outputs. SPEC-004 uses these outputs for DRDSA; SPEC-007 and SPEC-008 organize pairwise and group records; SPEC-009 defines strict UA-AND; SPEC-012 closes the growing alignment learning loop. These are planned repository interfaces, not claims of completed implementations.

> Qualify the language of comparison before computing the difference, and learn the mapping without erasing the independence of the spaces being mapped.
