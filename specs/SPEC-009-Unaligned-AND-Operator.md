# SPEC-009 — Unaligned AND Operator

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Algorithm:** ALG-003 — UA-AND  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and scope

The Unaligned AND operator discovers confirmed common directional substantive residuals across a nonempty group of Pairwise Alignment Records (PARs). It is a second-level CCC computation: the first level compares spaces; the second compares the differences produced by those comparisons.

The operator supplies a structural foundation for shared intervention discovery, Unaligned Group Differential Trees (UGDTs), and Growing Alignment Method Learning (GAML). It does not infer causality, authorize intervention, or establish a coalition.

The three algorithms are composable rather than a mandatory linear pipeline: ALG-001 (DRDSA) computes and acts on dual residuals; ALG-002 (PSA) maintains pairwise relationship intelligence; ALG-003 discovers common residuals over qualified relationships. A group-level discovery can trigger a new local DRDSA investigation.

MTE means **Minimal Threshold Evolution**; MET means **Method Evolution and Transfer**. They are distinct concepts.

Planned illustration: [Fig-009 — Unaligned AND of Pairwise Alignment Groups](../figures/Fig-009-Unaligned-AND-of-Pairwise-Alignment-Groups.png).

## 2. Normative language and dependencies

MUST and MUST NOT denote required MVP conformance; SHOULD denotes a recommended design; MAY denotes an optional extension. These requirements describe a candidate contract, not a claim that software has been implemented.

The operator consumes SPEC-001 space snapshots, SPEC-002 mapping qualifications, SPEC-003 directional residuals, SPEC-007 PARs and SPEC-008 Pairwise Alignment Groups (PAGs). SPEC-005 and SPEC-006 govern downstream method qualification and execution, not the intersection itself.

## 3. Input contract

An invocation MUST identify:

- A nonempty PAG and its immutable version.
- A unique set of pinned PAR identities and versions.
- A canonical group comparison contract and version.
- A finite canonical comparison universe K, or a reproducible bounded enumeration rule.
- A selected residual direction, type and scope policy.
- Qualified second-level mappings and evidence references for every participating member.
- A consistency policy, disclosure policy and evaluation time.

The MVP supports exact typed canonical keys. A key includes perspective identity, direction, residual type, semantic scope, granularity and comparison predicate identity. Units and tolerance are governed by the contract. A display label alone MUST NOT establish key equality.

The same PAR identity MUST NOT be counted twice. Conflicting versions of one member MUST be rejected rather than silently deduplicated. The group contract MUST identify which members are expected to contribute. A failed or unknown member qualification MUST NOT be handled by silently removing that member.

## 4. Second-level qualification

A qualified pairwise comparison does not establish cross-pair comparability. Before intersection, each member projection MUST satisfy applicable semantic, metric, granularity, context/time, evidence and governance requirements of SPEC-002.

Member-level qualification is PASS, FAIL or UNKNOWN. A mandatory dimension may be marked not applicable only under an explicit contract rule. An invocation with a non-PASS mandatory member qualification MUST return a blocked or incomplete result, not a certified strict intersection. A separately identified and qualified subgroup MAY be evaluated as a different query.

Per-key missing evidence is distinct from member-level qualification failure. A member may have a valid projection contract while a particular key remains UNKNOWN. The latter is handled by the four-state logic below.

RS-originating and SS-originating residuals MUST remain distinguishable. Reorientation requires an explicit qualified transformation; swapping labels without transforming predicates and direction is invalid. Mapping and evidence residuals MUST NOT be included in the strict substantive-residual intersection.

## 5. Canonical state semantics

For each member i and key k, define S_i(k) in {U, A, ?, N}:

| State | Meaning |
|---|---|
| U | Confirmed UNALIGNED under the selected directional substantive predicate |
| A | Confirmed ALIGNED under that predicate |
| ? | UNKNOWN: evidence, mapping at key level, or membership information is insufficient |
| N | NOT_APPLICABLE under an explicit scope decision |

A missing entry defaults to UNKNOWN unless the comparison contract establishes a justified closed-world rule and its exact interpretation. Withheld information MUST NOT be interpreted as absence or alignment. Stale evidence MUST be requalified before it can support U or A.

An extra capability may be a structural residual without constituting task misalignment. Only residuals confirmed as UNALIGNED under the selected predicate enter U. The original directional residual remains available for other qualified comparisons.

## 6. Strict operator

Let G be a nonempty qualified group, c its fixed comparison contract, d the selected direction and t the selected type. Define:

```
U_i(c,d,t) = { k in K : S_i(k) = U }
C(G;c,d,t) = intersection of U_i(c,d,t) for all i in G
```

A key is in C(G) if and only if every member confirms the same canonical directional substantive misalignment. This is a strict AND, not a majority vote, similarity score, weighted sum or threshold count.

For a complete group-state report, use the following mutually exclusive categories in the stated order:

| Condition | Group state |
|---|---|
| Every member U | COMMON_CONFIRMED |
| At least one N | OUT_OF_COMMON_SCOPE |
| Otherwise, at least one A | NOT_COMMON |
| Otherwise, at least one ? | UNRESOLVED |

The precedence is a reporting convention: explicit non-applicability takes precedence over disproof by A. Both reasons MUST remain available in the state counts and provenance. An UNKNOWN key cannot establish commonality, but an A can disprove strict commonality even when another member is UNKNOWN. N is never counted as U. An empty group MUST be rejected; vacuous truth is not a valid research result here.

## 7. Output contract

A result MUST contain invocation identity, pinned input versions, canonical contract, evaluation time, qualification status, confirmed common keys, unresolved keys, non-common keys, out-of-common-scope keys, per-key state counts and provenance references. It MUST distinguish an empty confirmed intersection from a blocked computation.

A valid result can have unresolved keys. Such a result is complete as a four-state evaluation over K but not necessarily complete knowledge of the underlying world. It MUST NOT be represented as proof that no other common residual exists.

Each confirmed key SHOULD link to member-specific residual magnitudes, evidence, diagnostic hypotheses and method references without merging these into a single asserted cause. Magnitudes with different units MUST NOT be summed. Even compatible magnitudes require an explicit aggregation meaning and dependency policy.

## 8. Mathematical properties and limits

Under a fixed universe, contract, direction, type and member snapshots, strict intersection has the following properties:

- Permutation invariance: member order does not change C(G).
- Singleton identity: C({i}) = U_i.
- Subgroup monotonicity: for nonempty H subset G, C(G) is a subset of C(H). A key confirmed by every member of G is necessarily confirmed by every member of H.
- Compositional intersection: C(G union H) = C(G) intersect C(H), for compatible nonempty groups with consistent versions on overlapping members.
- Edge-relative difference: D(H|G) = C(H) minus C(G), and C(H) = C(G) union D(H|G), with disjoint components.

These are exact set properties, not empirical performance claims. They do not hold automatically across changing contracts, mapping revisions, different evidence snapshots, fuzzy matching or threshold-based variants. Group-state summaries beyond the confirmed set require the full state counts or equivalent sufficient information. An empty intersection alone cannot reconstruct unresolved states.

## 9. Machine-readable example

The following synthetic record illustrates the logical contract; identifiers are local examples rather than registered production assets.

```json
{
  "result_id": "UA-AND-ABCD-001",
  "version": 1,
  "group_ref": {"id": "PAG-ABCD", "version": 3},
  "contract_ref": {"id": "GCC-ANALYTICS", "version": 1},
  "direction": "RS_ORIGINATING",
  "residual_type": "SUBSTANTIVE",
  "scope": "analytics-pilot",
  "members": [
    {"id": "PAR-A", "version": 7},
    {"id": "PAR-B", "version": 4},
    {"id": "PAR-C", "version": 9},
    {"id": "PAR-D", "version": 2}
  ],
  "member_qualification": "PASS",
  "evaluation_status": "EVALUATED",
  "missing_state": "UNKNOWN",
  "keys": [
    {"key": "certified-compute", "counts": {"U": 4, "A": 0, "?": 0, "N": 0}, "state": "COMMON_CONFIRMED"},
    {"key": "compatible-interface", "counts": {"U": 2, "A": 1, "?": 1, "N": 0}, "state": "NOT_COMMON"},
    {"key": "evidence-controls", "counts": {"U": 2, "A": 2, "?": 0, "N": 0}, "state": "NOT_COMMON"}
  ],
  "confirmed_common_keys": ["certified-compute"],
  "unresolved_keys": [],
  "unknown_member_observations": [{"member": "PAR-D", "key": "compatible-interface"}],
  "provenance_mode": "PINNED_MEMBER_PROJECTIONS",
  "execution_authority": "NONE",
  "evidence_status": "SYNTHETIC_EXAMPLE"
}
```

A production record MUST additionally resolve evaluation timestamps, mapping versions, evidence references and access policy. The example intentionally omits actual evidence payloads. The interface key is not common because B disproves it, although D's observation remains unknown.

## 10. Reference procedure

```text
UA_AND(group_ref, contract_ref, direction, type, budget):
    G, c = resolve_pinned_inputs(group_ref, contract_ref)
    reject empty G, duplicate identities, incompatible versions
    verify scope and disclosure permissions
    Q = qualify_all_member_projections(G, c, direction, type)
    if any mandatory qualification is not PASS:
        return BLOCKED(Q, pinned_inputs)
    K = enumerate_canonical_universe(c, budget)
    if enumeration incomplete:
        return INCOMPLETE(no certified full result)
    for k in K:
        counts = {U:0, A:0, UNKNOWN:0, NA:0}
        for member in G:
            state, provenance = resolve_qualified_state(member, k, c)
            counts[state] += 1
            retain_authorized_provenance(member, k, provenance)
        assert sum(counts) == size(G)
        if counts.U == size(G): state = COMMON_CONFIRMED
        else if counts.NA > 0: state = OUT_OF_COMMON_SCOPE
        else if counts.A > 0: state = NOT_COMMON
        else: state = UNRESOLVED
        record(k, counts, state)
    validate_snapshot_consistency()
    return publish_immutable_result_with_dependencies()
```

A budget interruption MUST NOT publish an unexamined key as NOT_COMMON. A partial diagnostic result MAY be returned with explicit coverage, but cannot masquerade as the full group evaluation. Publication MUST be atomic or use an equivalent consistent snapshot protocol.

## 11. Logical interfaces

| Interface | Responsibility |
|---|---|
| `qualify_group_projection()` | Validate pinned membership and second-level mapping |
| `resolve_canonical_state()` | Resolve a member/key state and provenance |
| `compute_unaligned_and()` | Evaluate strict intersection and group states |
| `explain_group_key()` | Expose authorized member-level reasons |
| `compare_subgroups()` | Compare compatible groups and edge differences |
| `apply_member_delta()` | Update affected key counts |
| `invalidate_group_result()` | Mark dependent results stale |
| `recompute_oracle()` | Full reference evaluation |
| `propose_residual_groups()` | Bounded candidate group search |
| `export_method_seeds()` | Export qualified residual references for downstream learning |

These interfaces are logical responsibilities; SQL, typed objects, graph storage or FIU services MAY implement them. Export MUST respect disclosure policy and confer no execution authority.

## 12. Incremental maintenance and computational economy

Maintain a reverse PAR-to-PAG index, canonical-key posting lists and qualification dependencies. For each group/key maintain four counts u,a,q,n. Their sum MUST equal the pinned group size. A transition from UNKNOWN to U decrements q and increments u exactly once. A key becomes confirmed common only when u equals the group size.

Use event identities and expected versions to prevent duplicate or out-of-order updates. A member revision MUST invalidate affected group snapshots before a replacement is advertised as current. Historical snapshots remain reproducible. A mapping or contract revision may change the key universe and require full reconstruction rather than a local count adjustment.

For n members and r canonical keys, dense evaluation takes O(nr) state lookups under constant-time lookup assumptions. Sparse construction can take O(L+r+n) with L explicit entries, a common default UNKNOWN and indexed exceptions. Explicit N/A scope rules or nonconstant mapping work may increase this cost. For k changed member/key entries and at most b affected groups per entry, counter updates take O(bk) assuming indexed lookup, excluding qualification, storage transactions, provenance expansion and dependency traversal. Full provenance output can itself require O(nr) space; count-only summaries require O(r) per group plus shared source references.

The full recomputation oracle MUST agree with incremental results for identical pinned inputs. Performance advantages are hypotheses to be measured, including index construction and maintenance costs.

## 13. Bottom-up laboratory

Use four departments with a common analytics objective and independently evolving selection spaces. Assume all second-level comparison contracts pass. The evidence-controls key below denotes a confirmed substantive control gap, not missing evidence about the comparison itself.

| Canonical key | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

Expected results:

| Group | Confirmed common keys | Unresolved keys |
|---|---|---|
| ABCD | Compute | None |
| AC | Compute, Interface | None |
| BD | Compute, Evidence controls | None |
| AD | Compute | Interface |
| D | Compute, Evidence controls | Interface |

If D's interface is independently verified as U, AD gains Interface. ABCD still does not gain Interface because B is A. This is discovery of a previously unknown state, not necessarily substantive growth. If B later changes to U through a verified real-world change, ABCD gains Interface under the same contract. The change history MUST distinguish these two events.

If C's projection qualification expires, ABCD is blocked until requalified. ABD may be evaluated only as an explicitly separate qualified subgroup. Its result cannot be labeled ABCD.

## 14. From common residuals to shared intervention intelligence

A and C may lack hardware capacity, B may lack certification, and D may have an unresolved cause. All four can share the same certified-compute residual without sharing a cause. UA-AND supplies candidate problem commonality; SPEC-010 qualifies shared knowledge, methods and execution separately.

A and C could share a capacity-service method. Independent costs of 8 each total 16; shared service cost 12 plus two adaptation costs of 1 and coordination cost c totals 14+c. Conditional savings equal 2-c, assuming equivalent verified outcomes and comparable costs. At c=1 the savings are 1; at c=3 the shared option costs 1 more.

Even with favorable costs, simultaneous demand 6+5=11 exceeds shared capacity 10. Individual feasibility does not imply collective feasibility. This higher-order residual requires a separate collective qualification. Method sharing may remain valuable even when joint execution fails. The operator MUST NOT create reservations, commitments or authority.

## 15. Group search and UGDT integration

With n distinct members, 2^n-1 nonempty subsets exist. Exhaustive enumeration is not required. Candidate search SHOULD use posting lists, common anchors, residual signatures, method seeds, dependency neighborhoods and explicit budgets. A posting list of confirmed U members is a candidate subgroup, not a substitute for qualifying its contract.

Under fixed contracts, adding members cannot enlarge the strict common set. This property can prune searches for groups sharing a specified residual. It does not justify pruning all possible method-sharing groups, since methods may address heterogeneous residuals.

UGDT nodes retain group identity, common keys, edge-relative differences, provenance and method references. Overlapping groups MAY form a DAG; each edge has its own parent-relative difference. Structural inheritance is exact only under the fixed comparison conditions. Method inheritance is conditional and execution authority independent.

## 16. Learning, growth and governance

Record discovery, mapping improvement, substantive change, qualification change, retirement and scope change separately. A larger common residual set can indicate newly discovered problems, not improved alignment. A smaller set can indicate actual resolution, loss of evidence, member departure or scope change. Report the cause of the change rather than interpreting set size alone as progress.

Group formation, canonical mapping, residual localization and method selection can each become independently learned methods. Preserve counterexamples and held-out evaluation. A learned grouping policy MUST NOT suppress legitimate dissent or exclude difficult members to inflate apparent alignment. Members retain refusal, exit and independent exploration rights. Computational membership is not consent to cooperation.

## 17. MVP conformance tests

| ID | Test and expected result |
|---|---|
| T01 | Empty group: reject |
| T02 | Singleton: confirmed set equals its U set |
| T03 | Duplicate member identity: reject |
| T04 | Conflicting member versions: reject |
| T05 | Permuted members: identical semantic result |
| T06 | All U: COMMON_CONFIRMED |
| T07 | U and A: NOT_COMMON |
| T08 | U and UNKNOWN: UNRESOLVED |
| T09 | A and UNKNOWN: NOT_COMMON, retain unknown count |
| T10 | N present: OUT_OF_COMMON_SCOPE, retain all counts |
| T11 | Missing key without closed-world rule: UNKNOWN |
| T12 | Withheld evidence: no inferred U or A |
| T13 | Stale evidence: requalify or mark unknown |
| T14 | Incompatible direction: reject unqualified mapping |
| T15 | Mapping/evidence residual: exclude from substantive intersection |
| T16 | Extra capability not violating predicate: exclude from U |
| T17 | Member qualification FAIL: block original group |
| T18 | Member qualification UNKNOWN: block original group |
| T19 | Explicit qualified subgroup: separate result identity |
| T20 | Subgroup monotonicity: verify under fixed inputs |
| T21 | Edge difference: exact reconstruction |
| T22 | Compatible group union: intersection identity |
| T23 | ABCD canonical example: Compute only |
| T24 | D UNKNOWN to U: AD gains Interface, ABCD unchanged |
| T25 | Duplicate delta event: no double count |
| T26 | Contract change: invalidate and rebuild as required |
| T27 | Incremental update: equal full recomputation |
| T28 | Budget exhaustion: explicit incomplete status |
| T29 | Shared residual with different causes: no automatic common cause |
| T30 | Joint demand exceeds capacity: no collective execution qualification |
| T31 | Restricted provenance: no unauthorized disclosure |
| T32 | Result publication: no execution authority granted |

These are proposed acceptance tests. No test execution or implementation result is asserted.

## 18. Benchmark and open research relay

Compare independent pairwise matching (G1), DRDSA (G2), PSA plus UA-AND (G3), and growing method learning (G4), alongside global re-optimization (G0) where appropriate. Use identical cases, evidence, budgets, constraints and outcome criteria. Measure exact confirmed-set correctness, unresolved-state handling, incremental equivalence, mapping and index overhead, downstream method reuse, coordination cost and collective feasibility. Include negative cases and held-out transfer tasks.

Extensions include multi-granularity CCC, threshold and weighted commonality, conditional Boolean combinations, privacy-preserving group computation, learned group formation and higher-order residual discovery. Each requires a separate semantic contract; none should be advertised as strict AND without proving equivalence. In particular, majority commonality cannot establish unanimity.

## 19. Integration and guiding principle

Related papers: [RIMTE-015](../papers/RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md), [RIMTE-016](../papers/RIMTE-016-Shared-Residuals-and-Shared-Intervention-Intelligence.md), and [RIMTE-017](../papers/RIMTE-017-Unaligned-Group-Differential-Trees.md).

Next specifications: [SPEC-010 — Shared Residual and Method Qualification](SPEC-010-Shared-Residual-and-Method-Qualification.md), [SPEC-011 — Unaligned Group Differential Tree](SPEC-011-Unaligned-Group-Differential-Tree.md), and [SPEC-012 — Growing Alignment Learning Loop](SPEC-012-Growing-Alignment-Learning-Loop.md). Links are repository-relative planned integration points, not assertions that all target files are already published.

> Discover the commonality of qualified differences, preserve the intelligence of local differences, and turn shared problems into opportunities for collective learning without converting them into obligations to act.
