# SPEC-003 — CCC and Dual Residual Representation

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**Dependencies:** SPEC-001, SPEC-002; RIMTE-008, RIMTE-011, RIMTE-015, RIMTE-017

![Two-Ways CCC and Dual Residuals](../figures/Fig-004-Two-Ways-CCC-and-Dual-Residuals.png)

*Figure reference reserved for the planned repository illustration.*

## 1. Purpose and normative language

This specification defines the comparison products consumed by Dual-Residual Driven Space Alignment (DRDSA), Pairwise Space Alignment (PSA), and Unaligned AND (UA-AND). It separates qualified commonality, directional substantive residuals, mapping defects, and evidence gaps. It also defines how these products can become independently addressable objects of further comparison, intervention, and method learning.

MUST denotes a required condition for conformance to this proposed MVP contract; SHOULD denotes a recommended default; MAY denotes an optional extension. These terms describe design requirements, not claims of an implemented standard.

The specification is substrate-independent. A relational implementation, typed object store, graph, or distributed Brain Unit service may implement the same logical contract. CCC is used in its SI sense; the set operations below specify one restricted computational realization, not an exhaustive definition of CCC throughout SI.

## 2. Comparison boundary

Let RS and SS be independently versioned Rational and Selection Spaces. The comparison contract c identifies a perspective, semantic roles, canonical universe, units, tolerance, scope, time window, evidence policy, mapping versions, and disclosure policy. It MUST identify which comparisons are symmetric and which are directional.

A comparison operates on qualified projections X and Y, not directly on arbitrary native objects. A projection MUST retain references to its source snapshot and mapping. A valid mapping does not imply that every projected value is known or sufficiently evidenced.

For the finite set MVP, define K as the subset of the canonical universe for which both membership predicates are determined under c. Restrict X and Y to K before computing exact commonality or confirmed absence. Under open-world semantics, an omitted item is unknown unless qualified evidence establishes absence. A closed-world policy MUST be explicit, scoped, and supported by evidence of completeness.

The contract MUST NOT equate different predicates merely because their labels are similar. A requirement and a capability may be compared through a qualified satisfaction predicate; they are not automatically identical objects.

## 3. Exact set-based Two-Ways CCC

For the restricted exact-membership realization:

```text
C      = X ∩ Y
R_RS   = X \ Y
R_SS   = Y \ X
N      = K \ (X ∪ Y)
```

C is positive shared membership. R_RS and R_SS are directional substantive residuals. N records confirmed mutual absence; it is not positive CCC and MUST NOT be counted as a delivered capability.

Within K the four sets are disjoint and partition K. The reconstruction invariants are X = C ∪ R_RS and Y = C ∪ R_SS. The residuals are disjoint under this exact-membership contract. These identities do not automatically generalize to fuzzy matching, approximate geometric commonality, or many-to-many mappings.

The forward and reverse views of Two-Ways CCC preserve what each side contributes and what remains unmatched. They are not two independent opportunities to count the same commonality twice. A reverse view MUST preserve provenance and swap the roles consistently. If the reverse mapping is a different qualified comparison contract, its results require independent calculation rather than a simple swap.

## 4. Alignment state and commonality state

Each applicable comparison key MUST have exactly one alignment state for a pinned comparison snapshot:

| State | Meaning |
|---|---|
| ALIGNED | Qualified evidence establishes satisfaction of the declared comparison predicate. |
| UNALIGNED | Qualified evidence establishes violation of that predicate. |
| UNKNOWN | Evidence, mapping, freshness, or uncertainty prevents a determination. |
| NOT_APPLICABLE | The predicate is outside the explicitly justified scope. |

Alignment and positive CCC membership are separate fields. Under an equality-of-membership predicate, mutual absence can be ALIGNED while positive CCC is false. Under a requirement-satisfaction predicate, an extra capability may be a useful SS-originating residual without constituting a failure to satisfy the requirement. The contract MUST specify whether surplus is a mismatch, an opportunity, or outside the satisfaction predicate.

The following truth table applies to the exact symmetric membership contract only:

| X membership | Y membership | Alignment | Structural product |
|---|---|---|---|
| Present | Present | ALIGNED | Positive CCC |
| Present | Absent | UNALIGNED | RS-originating residual |
| Absent | Present | UNALIGNED | SS-originating residual |
| Absent | Absent | ALIGNED | Confirmed mutual absence |
| Unknown | Any | UNKNOWN | Unresolved comparison |
| Any | Unknown | UNKNOWN | Unresolved comparison |

A justified out-of-scope key is NOT_APPLICABLE before this table is evaluated. A withheld value MUST NOT be treated as absent. Stale evidence MUST be requalified or produce UNKNOWN. An unresolved comparison MAY carry multiple diagnostic reason codes.

## 5. Metric and interval residuals

For a scalar perspective in which greater capability is preferable, let r be the required value and s the observed capability. Both MUST be expressed in the same qualified canonical unit and context. Let τ ≥ 0 be the permitted shortfall tolerance.

```text
signed_gap = r - s
shortfall  = max(0, r - s - τ)
surplus    = max(0, s - r)
```

The requirement predicate is ALIGNED when s ≥ r - τ, otherwise UNALIGNED. Surplus is separately recorded as a possible SS-originating opportunity. It does not negate another key's shortfall. A symmetric closeness predicate instead uses |r-s| ≤ τ. Lower-is-better metrics MUST explicitly reverse the relevant inequality or use a qualified monotone transformation.

For interval evidence r ∈ [rL,rU], s ∈ [sL,sU], a conservative gap interval is [rL-sU,rU-sL]. For the one-sided requirement predicate:

- ALIGNED if the upper gap bound is at most τ.
- UNALIGNED if the lower gap bound exceeds τ.
- UNKNOWN otherwise.

This interval enclosure assumes valid bounds; dependence information may tighten it but MUST NOT be invented. Confidence intervals are not deterministic bounds unless the contract explicitly defines the probabilistic interpretation and decision policy. For a fixed threshold of 6, a qualified capability interval [4,5] is UNALIGNED; [5,7] is UNKNOWN; [6,8] is ALIGNED at zero tolerance.

A metric residual MUST retain raw values or authorized references, units, orientation, tolerance, gap bounds, and uncertainty semantics. Unlike the exact set case, a scalar difference alone generally cannot reconstruct both original values. Vector residuals SHOULD remain component-wise until a qualified aggregation policy exists. Incompatible units MUST NOT be summed.

## 6. Residual classes and direction

The MVP distinguishes three classes:

| Class | Responsibility |
|---|---|
| SUBSTANTIVE | Confirmed difference or opportunity under a qualified comparison. |
| MAPPING | Defect or unresolved condition in semantic, metric, granularity, context, evidence, or governance mapping qualification. |
| EVIDENCE | Missing, stale, conflicting, or insufficient evidence for a determination. |

A mapping evidence defect and an observation evidence gap MAY coexist. Implementations SHOULD link related records rather than force them into one category. Mapping and evidence residuals are legitimate learning objects, but MUST NOT enter the strict substantive UA-AND operator as confirmed mismatches.

Substantive residual direction MUST be RS_ORIGINATING or SS_ORIGINATING relative to the comparison contract. Diagnostic residuals MAY use CROSS_SPACE or a qualified source-side role. Direction identifies the origin of the structural difference, not blame, causality, intervention target, or organizational authority.

An RS-originating residual may be resolved by revising an unrealistic rational proposal. An SS-originating residual may reveal a capability, local constraint, or innovation that should enrich RS. Either may call a cross-space translation or intermediate structure generation method. Intervention dispatch MUST NOT be determined by direction alone.

## 7. Logical object envelopes

A comparison product MUST expose the following logical fields. Storage layout is optional.

| Field | Meaning |
|---|---|
| identity, version | Stable lineage and immutable record revision |
| comparison_ref | Contract identity and version |
| snapshot_refs | Pinned source space snapshots |
| mapping_refs | Qualified mapping revisions |
| canonical_key | Typed semantic comparison key |
| state | Alignment state and reason codes |
| evidence_refs | Authorized provenance and freshness |
| dependencies | Inputs whose changes may invalidate the product |
| scope | Applicability, time, purpose, and disclosure boundaries |

A CCC record additionally MUST identify commonality type, participating source references, qualification status, and any approximation or loss. A residual record additionally MUST identify class, direction, residual type, magnitude where meaningful, diagnostic status, and lifecycle status. Candidate causes and intervention references SHOULD be separate linked objects.

Identity SHOULD remain stable across magnitude changes within the same semantic contract and source relationship. A material change in predicate, orientation, scope meaning, or canonical semantics requires a new lineage or explicit migration record. Versioning MUST preserve the historical comparison rather than overwrite its evidence.

## 8. Residual signatures and method localization

A Residual Signature is a typed, versioned search descriptor, not a proof of causality. A canonical comparison key can be represented as `(perspective, predicate, role_direction, residual_type, scope_class)`. A method-search signature MAY add magnitude band, uncertainty, dependency features, observed symptoms, and qualified context descriptors.

Exact signature matching supports deterministic indexing. Approximate matching, ANN, Transformer proposals, or differential-tree localization MAY retrieve candidate methods. Similarity scores MUST NOT substitute for semantic qualification, causal diagnosis, or execution authorization.

A signature SHOULD distinguish invariant structural features from local adaptation parameters. It MUST NOT expose private source data beyond the approved disclosure contract. Hashes of sensitive or low-entropy values are not automatically anonymous.

The method registry SHOULD retain positive and negative applicability evidence. Two residuals with the same signature may have different causes; two different signatures may be served by the same generic method skeleton after qualification.

## 9. Machine-readable example

The following synthetic record illustrates a confirmed capacity shortfall. References are illustrative identifiers, not a complete dataset or JSON Schema.

```json
{
  "residual_id": "RES-A-CAPACITY-001",
  "version": 3,
  "comparison_ref": "CMP-PILOT-001@2",
  "snapshot_refs": {"RS": "RS-PILOT@4", "SS": "SS-A@7"},
  "mapping_refs": ["MAP-A-CAPACITY@2"],
  "canonical_key": {
    "perspective": "certified_concurrent_capacity",
    "predicate": "minimum_requirement",
    "direction": "RS_ORIGINATING",
    "residual_type": "capacity_shortfall",
    "scope_class": "analytics_pilot"
  },
  "class": "SUBSTANTIVE",
  "alignment_state": "UNALIGNED",
  "metric": {
    "unit": "certified_capacity_unit",
    "required": 6,
    "observed_interval": [4, 5],
    "tolerance": 0,
    "gap_interval": [1, 2],
    "uncertainty_semantics": "qualified_bounds"
  },
  "evidence_refs": ["EV-A-17@1"],
  "dependencies": ["SS-A@7", "RS-PILOT@4", "MAP-A-CAPACITY@2", "EV-A-17@1"],
  "diagnosis_status": "UNKNOWN",
  "candidate_method_refs": [],
  "lifecycle": "ACTIVE",
  "scope": {"purpose": "pilot_planning", "disclosure": "authorized_group"},
  "execution_authorized": false
}
```

The residual is confirmed, but its cause is unknown. A capacity purchase, certification procedure, scheduling change, or requirement revision remains a candidate until independently diagnosed and qualified.

## 10. Reference comparison procedure

```text
COMPARE_DUAL(rs_snapshot, ss_snapshot, contract):
    pin snapshots, contract, mapping versions, evidence policy
    verify structural validity and disclosure authority
    for key in contract.comparison_universe:
        if justified_out_of_scope(key):
            emit NOT_APPLICABLE; continue
        q = qualify_mapping_and_evidence(key, pinned_inputs)
        if q is not PASS:
            emit UNKNOWN with diagnostic residuals
            continue
        x, y = qualified_projections(key)
        result = evaluate_declared_predicate(x, y, contract)
        emit comparison state and provenance
        emit positive CCC when established
        emit directional substantive residuals when established
        emit unresolved evidence records when indeterminate
    validate invariants and dependency references
    publish atomic versioned comparison result
```

A failure to authorize access MUST prevent access rather than merely add a warning after retrieval. Publication MUST respect the recipient's disclosure scope. An implementation may compute authorized subsets, but MUST identify incomplete coverage and MUST NOT claim a complete comparison over omitted keys.

The algorithm does not select or execute interventions. It produces inputs for DRDSA and the subsequent qualification and scoring procedures.

## 11. Differential-tree organization

Directional residuals SHOULD be organized independently in differential trees or equivalent indexed structures. A node is an addressable locus of structural commonality, differences, evidence, diagnosis, and method references. Tree position is not organizational authority.

A tree contract MUST define parent-child refinement semantics. For exact nested sets, a child may store the difference relative to its parent, allowing reconstruction from the path. For arbitrary overlapping groups or non-nested metric descriptors, that property MUST NOT be assumed. A DAG extension SHOULD store edge-relative differences and explicit reconstruction rules.

Node intelligence MAY call professional mapping, diagnosis, or intervention units. Method inheritance is weak and conditional; structural inheritance under an exact contract does not establish method applicability. Unknown keys MUST remain accessible to evidence acquisition methods rather than disappear from the tree.

## 12. Residual-level CCC and group comparison

The output of a first-level space comparison can become the input of a second-level comparison. Let U_i(cg,d,t) be the set of canonical keys representing confirmed UNALIGNED substantive residuals from pair i, qualified under group contract cg, direction d, and residual type t.

For a nonempty qualified group G:

```text
U_AND(G,cg,d,t) = intersection of U_i(cg,d,t) for all i in G
```

Pairwise qualification is necessary but not sufficient for group qualification. Second-level mapping MUST align semantic keys, role orientation, granularity, scope, units where relevant, and evidence policies. Equal text labels are insufficient. An SS-originating surplus that is not a confirmed violation of the group predicate MUST NOT be silently included in U_i.

For each requested key, a confirmed ALIGNED member disproves all-member unalignment. UNKNOWN prevents confirmation unless another member already disproves it. NOT_APPLICABLE requires an explicit group scope decision; it MUST NOT silently remove a member. An empty group is invalid for this operator. An unqualified member MUST NOT be silently excluded to produce a more favorable intersection.

Shared residual identity, shared cause, shared method applicability, and collective execution feasibility are four distinct qualification responsibilities. A shared residual can support a common diagnostic method without supporting a common intervention or joint execution.

## 13. Synthetic laboratory

Consider a common requirement for certified concurrent capacity of 6 units, compatible interface, and evidence controls. Assume the latter two predicates use qualified binary observations.

| Key | A | B | C | D |
|---|---|---|---|---|
| Certified capacity | U | U | U | U |
| Compatible interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

U = confirmed UNALIGNED; A = ALIGNED; ? = UNKNOWN. The full-group strict AND contains only certified capacity. Subgroup AC contains capacity and interface; subgroup BD contains capacity and evidence controls. If D's interface is later confirmed U, subgroup ACD gains interface commonality, but the full group does not because B is aligned.

Suppose A and C lack physical capacity, B lacks certification, and D's cause remains unknown. These diagnoses are additional synthetic assumptions, not deductions from the table. A and C might share a capacity method; B may require certification; D needs a bounded diagnostic probe. A shared service with capacity 10 cannot simultaneously satisfy demands 6 and 5, even though each demand independently fits. That is a higher-order feasibility residual, not a defect in the pairwise AND calculation.

For an exact membership example, let X={audit, interface, capacity} and Y={audit, local_scheduler}, with all four memberships determined on both sides. CCC={audit}, R_RS={interface, capacity}, R_SS={local_scheduler}. The local scheduler may provide an alternative transition method. It is not necessarily a defect to remove.

## 14. Logical interfaces and incremental maintenance

| Interface | Responsibility |
|---|---|
| compare_dual | Produce pinned comparison products |
| get_ccc | Retrieve qualified commonality by contract and version |
| list_residuals | Filter by class, direction, type, scope, and state |
| build_signature | Produce a qualified method-search descriptor |
| localize_residual | Retrieve relevant nodes and dependencies |
| project_residual | Produce a group-qualified canonical residual projection |
| invalidate_products | Mark affected comparison products stale |
| recompute_delta | Recompute affected keys and publish a new snapshot |
| record_outcome | Link verified intervention evidence without rewriting history |

A reverse dependency index SHOULD connect source objects, evidence, mapping versions, and comparison contracts to products and downstream PARs, groups, trees, and method qualifications. When an input changes, affected current products MUST be marked stale or replaced atomically. Historical products remain available under their original versions and access policy.

A new comparison MUST NOT combine incompatible snapshot versions. Downstream group results MUST be invalidated when a member's relevant state, qualification, or canonical key changes. Incremental output MUST agree with full recomputation under the same pinned inputs.

For n finite canonical keys, expected hash-based set operations are O(n) time and O(n) space, excluding mapping and evidence qualification. For k changed keys and a affected dependency references, indexed maintenance may approach O(k+a), excluding requalification, graph traversal beyond counted references, and publication overhead. Dense cross-key dependencies or contract changes may require full recomputation. These are conditional algorithmic estimates, not measured performance.

## 15. Lifecycle, governance, and growth accounting

A residual revision may be ACTIVE, STALE, SUPERSEDED, RESOLVED, or RETIRED. Lifecycle is separate from alignment state. A resolved residual requires evidence of resolution under an appropriate comparison contract; retirement due to scope change is not resolution. Reopening a residual MUST retain its lineage and prior evidence.

The system SHOULD distinguish discovery, mapping improvement, substantive growth, qualification change, retirement, and scope change. An increased CCC caused solely by a mapping correction MUST NOT be reported as newly created real-world capability. Discovery of a previously hidden residual can be intelligence growth even when measured alignment declines.

Alignment coverage SHOULD report aligned, unaligned, unknown, and not-applicable counts separately on a declared universe. Positive CCC coverage is a separate measure. Weighted metrics require fixed, justified weights and compatible denominators. Excluding difficult keys or suppressing dissent MUST NOT be represented as substantive growth.

Comparison products do not grant authority to modify either space. Participants retain their disclosure rights, legitimate refusal, appeal, and independent exploration. A proposed intervention MUST pass its own execution and verification contracts. Threshold debt and future dependencies SHOULD be linked when relevant; current commonality does not establish future feasibility.

## 16. MVP conformance tests

These tests specify expected behavior; they have not been executed.

| ID | Test | Expected result |
|---|---|---|
| T01 | Exact qualified set decomposition | Disjoint products and reconstruction invariants hold |
| T02 | Both memberships absent | No positive CCC; equality predicate aligned |
| T03 | Missing open-world membership | UNKNOWN, no confirmed substantive mismatch |
| T04 | Withheld observation | No inference of absence; disclosure respected |
| T05 | Mapping unit mismatch | Mapping residual; comparison UNKNOWN |
| T06 | Stale observation | Evidence residual; no current confirmed mismatch |
| T07 | Capacity [4,5], threshold 6 | UNALIGNED; gap bounds [1,2] |
| T08 | Capacity [5,7], threshold 6 | UNKNOWN |
| T09 | Capacity [6,8], threshold 6 | ALIGNED at zero tolerance |
| T10 | Surplus under one-sided predicate | ALIGNED with optional opportunity record |
| T11 | Reverse exact symmetric view | Residual roles swap; CCC preserved |
| T12 | Same label, incompatible group semantics | No qualified shared residual |
| T13 | Group with unknown member | No confirmed all-member U for that key |
| T14 | Empty group | Invalid operator input |
| T15 | Shared residual, different causes | No automatic shared intervention qualification |
| T16 | Pairwise capacity passes, joint fails | Independent collective feasibility failure |
| T17 | Mapping revision changes canonical key | Downstream products invalidated |
| T18 | Incremental vs full recomputation | Equivalent products under identical pinned inputs |
| T19 | Scope retirement | Not counted as substantive resolution |
| T20 | Comparison without execution authority | No intervention execution permitted |

Tests SHOULD include randomized finite-set partition checks, boundary values at tolerance, conflicting evidence, overlapping groups, and concurrent updates. The full-recomputation oracle MUST use the same semantic and evidence contract as the incremental implementation.

## 17. Integration and open residuals

SPEC-004 consumes these products to localize and qualify active interventions. SPEC-005 defines intervention execution contracts; SPEC-006 defines MTE qualification and scoring. SPEC-007 and SPEC-008 organize persistent pairwise records and groups. SPEC-009 formalizes strict UA-AND; SPEC-010 separates shared residual and method qualification. SPEC-011 defines UGDT organization; SPEC-012 closes the growing alignment learning loop.

Open extensions include geometric CCC, approximate commonality, Boolean combinations of multiple qualified CCC predicates, probabilistic evidence, cross-perspective dependencies, and learned residual signatures. These extensions require their own invariants and counterexamples. In particular, approximate pairwise similarity need not be transitive, so it cannot be substituted for exact canonical group intersection without a new contract.

The proposed MVP deliberately begins with finite typed keys, explicit mappings, and simple interval comparisons. It does not require a learned embedding model, a centralized social optimizer, or a universal metric of rationality. Future experiments should compare the costs of maintaining these structures with independent matching and global re-optimization, including cases where the structural overhead outweighs reuse benefits.

## 18. Guiding principle

> Compute qualified commonality without erasing directional differences; let the differences themselves become qualified objects of collective intelligence and method learning.

The objective is not to eliminate every difference. It is to make differences intelligible, preserve their provenance and independence, discover legitimate opportunities for intervention, and learn the methods by which independently evolving spaces can grow together.

**Next specification:** [SPEC-004 — Dual-Residual Driven Alignment Algorithm](SPEC-004-Dual-Residual-Driven-Alignment-Algorithm.md).
