# SPEC-008 — Pairwise Alignment Group

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.  
**Algorithm:** ALG-002 — Pairwise Space Alignment (PSA)  
**Downstream consumers:** ALG-003 — Unaligned AND (UA-AND); Unaligned Group Differential Tree (UGDT); Growing Alignment Method Learning (GAML).

## 1. Purpose and normative scope

A Pairwise Alignment Group (PAG) is a persistent, versioned organization of Pairwise Alignment Records (PARs) under a qualified group comparison contract. It enables the discovery of common directional residuals, subgroup-specific differences, reusable intervention knowledge, and candidate shared methods without requiring the participating spaces to surrender their independent representations or governance.

A PAG is a computational organization, not necessarily a coalition, legal entity, execution organization, or authority hierarchy. Membership does not imply consent to intervention or permission to disclose all underlying information.

MUST and MUST NOT identify mandatory requirements for conformance to this proposed MVP. SHOULD identifies a recommended default; MAY identifies an optional extension. These requirements are design commitments, not claims of demonstrated performance.

Prerequisites are [SPEC-001](SPEC-001-Dual-Space-Representation.md), [SPEC-002](SPEC-002-Perspective-Mapping-and-Qualification.md), [SPEC-003](SPEC-003-CCC-and-Dual-Residual-Representation.md), and [SPEC-007](SPEC-007-Pairwise-Alignment-Record.md). The conceptual basis is [RIMTE-014](../papers/RIMTE-014-Pairwise-Alignment-Group-Organization.md).

## 2. Logical group model

Define the candidate logical model:

`PAG_t = (I, M_t, P_t, D_t, Q_t, B_t, H_t, V_t)`

| Component | Responsibility |
|---|---|
| I | Stable identity, purpose, owner or steward, lineage |
| M | Nonempty set of pinned PAR identities and versions |
| P | Canonical group perspective and comparison contract |
| D | Direction, residual type, scope and missingness policy |
| Q | Membership and cross-pair qualification records |
| B | Dependency, resource, disclosure and governance boundaries |
| H | Group experience, method references and counterexamples |
| V | Immutable revision, lifecycle, validity and provenance |

The group MAY be represented by relational tables, a graph, typed objects or a distributed service. The logical responsibilities MUST remain distinguishable. Cached group results are derived artifacts, not replacements for the underlying PARs.

A group MAY evolve its membership under a compatible purpose and contract. A material change of meaning, direction policy or purpose MUST create a new semantic lineage or an explicitly qualified migration. Historical revisions MUST remain distinguishable.

## 3. Membership and group families

A member reference MUST include a PAR identifier and immutable version. A strict group MUST contain at least one member and MUST NOT count the same PAR identity twice. Distinct PARs between the same spaces MAY coexist when their contracts differ and the group contract explicitly permits them. Such records do not automatically constitute independent evidence.

Candidate group families include:

| Family | Formation driver |
|---|---|
| Anchor group | Common rational or selection anchor |
| Perspective group | Compatible comparison perspective |
| Residual group | Candidate common directional residual |
| Intervention group | Candidate reusable intervention method |
| Dependency group | Shared resource, prerequisite or coordination constraint |

These families may overlap. Group discovery is a proposal operation; group activation is a separate qualification operation. A candidate discovered by similarity search MUST NOT be treated as a qualified group merely because its members are close in an embedding space.

Membership qualification MUST distinguish PASS, FAIL and UNKNOWN. It is separate from each member's ALIGNED, UNALIGNED, UNKNOWN and NOT_APPLICABLE comparison states. A qualified member can legitimately contain unknown residual keys.

## 4. Second-level Perspective Mapping

First-level mapping establishes comparability within a PAR. Second-level mapping establishes comparability between PAR outputs. Neither is implied by the other.

A group comparison contract (GCC) MUST specify:

- Canonical perspective identifiers, semantic predicates and applicable universe of keys.
- Residual direction and type, including any explicitly qualified orientation transformation.
- Units, scale, comparison operator, granularity and tolerance.
- Context, observation window, validity interval and version compatibility policy.
- Evidence sufficiency, provenance and permitted aggregation rules.
- Missingness, applicability and disclosure policy.

Each member projection MUST pass the six qualification dimensions of SPEC-002: semantic, metric, granularity, context/time, evidence and governance. Qualification of the projection interface does not require all projected values to be known; unknown values MUST remain explicit.

A canonical key SHOULD include perspective, residual direction, residual type and scope. For example:

`analytics-pilot / certified-compute / RS_ORIGINATING / CAPABILITY_SHORTFALL`

The same textual label is insufficient to establish identity. Installed capacity, certified capacity and concurrently available capacity are different predicates unless a qualified mapping establishes the required equivalence.

A caller proposing a group SHOULD bear the initial mapping responsibility, consistent with caller-side mapping in DSMEI and BUSI. Other participants retain the right to challenge the mapping, withhold information, refuse membership or leave subject to applicable commitments. Mapping authority does not grant execution authority.

## 5. Group projection and strict commonality

For a fixed contract c, direction d, type t and pinned group G, define `U_i(c,d,t)` as the set of confirmed substantive UNALIGNED keys in the qualified projection of member i.

`C(G,c,d,t) = intersection of U_i(c,d,t) for all i in G`.

This is the strict Unaligned AND input/output boundary; SPEC-009 defines the operator in detail. A group MUST NOT silently omit an unqualified member to manufacture a common residual. It MAY propose a separately identified subgroup and qualify that subgroup explicitly.

For each canonical key, retain counts of U, A, UNKNOWN and NA over the fixed membership. The counts MUST sum to the member count. Missing observations default to UNKNOWN unless a qualified closed-world contract proves absence and specifies its comparison consequence. NOT_APPLICABLE requires an explicit scope determination.

A key is confirmed common only when every member is U. A known A or NA disproves strict all-member commonality; otherwise unknown observations prevent confirmation. A group with failed or unknown membership qualification MUST report an incomplete or blocked strict query rather than an authoritative empty intersection.

For nonempty H contained in G, with identical contract and pinned member projections, `C(G) ⊆ C(H)`. The subgroup differential is `D(H|G) = C(H) \ C(G)`. Hence `C(H) = C(G) ∪ D(H|G)`. This property is conditional on fixed semantics and snapshots, not on arbitrary changes in group scope.

## 6. Persistent group intelligence

The PAG SHOULD retain references to common residuals, subgroup differences, candidate causes, intervention method assets, qualification records, negative evidence and verified outcomes. Each reference MUST carry its applicability scope and source version.

Four distinctions are mandatory:

1. Shared residual does not imply shared cause.
2. Shared cause does not establish shared method applicability.
3. Shared method applicability does not establish collective execution feasibility.
4. Collective feasibility does not establish authorization or consent.

Knowledge sharing, method sharing and execution sharing MAY proceed independently under their respective contracts. A failed collective execution proposal need not invalidate a qualified common residual or a reusable method asset.

## 7. Machine-readable example

The following JSON is illustrative, not a complete production schema. Referenced objects are synthetic.

```json
{
  "pag_id": "PAG-COMPUTE-001",
  "version": 3,
  "purpose": "discover shared analytics-pilot capability residuals",
  "lifecycle": "ACTIVE",
  "members": [
    {"par_id": "PAR-A", "version": 7, "qualification": "PASS"},
    {"par_id": "PAR-B", "version": 4, "qualification": "PASS"},
    {"par_id": "PAR-C", "version": 9, "qualification": "PASS"}
  ],
  "group_contract": {
    "id": "GCC-COMPUTE-01", "version": 2,
    "perspective": "analytics-pilot",
    "direction": "RS_ORIGINATING",
    "residual_type": "CAPABILITY_SHORTFALL",
    "unit": "certified-capacity-unit",
    "missing_policy": "UNKNOWN"
  },
  "projection_qualification": "PASS",
  "derived_common_keys": ["certified-compute"],
  "dependency_refs": ["PAR-A@7", "PAR-B@4", "PAR-C@9", "GCC-COMPUTE-01@2"],
  "method_refs": [],
  "execution_authority": "NONE",
  "evidence_status": "SYNTHETIC"
}
```

The group version MUST pin the mapping and evidence dependencies needed to reproduce its projection, either directly or through immutable references. Production records MUST also retain validity and disclosure information. The example's PASS values are assumed laboratory inputs, not empirical findings.

## 8. Lifecycle and consistency

Recommended lifecycle:

`PROPOSED → QUALIFYING → ACTIVE → STALE → REQUALIFYING → ACTIVE`

SUSPENDED and RETIRED are additional states. A failed qualification may leave a group blocked in QUALIFYING or move it to SUSPENDED according to policy. An ACTIVE group MUST have a valid contract and qualified membership projections. It may contain UNKNOWN key states.

A dependency change MUST invalidate affected current claims before they are reused. An immutable historical group revision remains interpretable as historical evidence, subject to retention and disclosure rules. A stale revision MUST NOT be presented as a current qualified result.

Publishing a revision MUST be atomic with respect to membership, projection references and derived counts. Readers MUST NOT observe counts from one revision with membership from another. Use optimistic version checks or equivalent transactional controls. Duplicate change events SHOULD be idempotent. Out-of-order events MUST NOT roll the current revision backward.

## 9. Logical interfaces

| Interface | Responsibility |
|---|---|
| `propose_group(members, purpose, contract)` | Create candidate group |
| `qualify_membership(group_ref)` | Validate pinned references and membership rules |
| `qualify_group_mapping(group_ref)` | Validate second-level projections |
| `publish_group(expected_version, candidate)` | Atomically publish qualified revision |
| `get_group(group_ref)` | Retrieve authorized snapshot |
| `project_member(group_ref, par_ref)` | Obtain canonical member projection |
| `query_common_residuals(group_ref, filter)` | Dispatch strict UA-AND query |
| `propose_subgroup(group_ref, member_refs)` | Create separately qualified subgroup |
| `refresh_group(group_ref, change_event)` | Invalidate and incrementally refresh |
| `record_group_experience(group_ref, outcome)` | Append permitted learning evidence |

Each operation MUST enforce its own access and disclosure scope. Query results MUST identify the group version, contract version, completeness status and evidence provenance. No interface in this specification grants permission to execute an intervention.

## 10. Reference procedure

```text
BUILD_PAG(member_refs, contract, purpose, budget):
    require nonempty unique PAR identities
    pin member and contract revisions
    candidate = propose_group(member_refs, purpose, contract)
    for ref in member_refs:
        if budget exhausted: return INCOMPLETE(candidate)
        q = qualify_membership_and_projection(ref, contract)
        record q and dependency references
        if q != PASS: return BLOCKED(candidate, q)
        projection = project_member(ref, contract)
        preserve UNKNOWN and NOT_APPLICABLE
        accumulate canonical key state counts
    verify counts and snapshot consistency
    common = keys whose U count equals member count
    publish atomically if dependency versions remain valid
    return qualified group revision and common keys
```

A blocked result SHOULD preserve diagnostic information for subsequent mapping repair or evidence acquisition. It MUST NOT be interpreted as evidence that no common residual exists.

```text
REFRESH_PAG(group_ref, event):
    mark affected current claims stale
    locate affected member projections via reverse index
    pin new candidate revision and dependencies
    if contract or membership semantics changed:
        requalify affected scope or rebuild
    else:
        for each affected member/key:
            remove old state contribution
            requalify and compute new contribution
            add new contribution
        recompute affected common-key decisions
    if any mandatory projection qualification is not PASS:
        publish blocked status; do not publish current strict result
    else:
        check version consistency and publish atomically
    invalidate dependent UGDT and method qualifications as required
```

The reference procedure is intentionally deterministic for the MVP. External evidence acquisition and learned mapping are separately bounded operations.

## 11. Indexing and computational economy

Maintain a reverse index from PAR identity/version to dependent PAGs, and from mapping, evidence and contract dependencies to affected projections. A canonical-key posting index MAY store member states or sparse exceptions with explicit default semantics.

For a fixed finite universe of r keys and n members, dense construction requires O(nr) state processing. Sparse construction can approach O(L + r + n), where L is the number of stored entries, if missingness defaults and counts can be represented without materializing all absent cells. For k changed keys affecting at most b groups, local counter maintenance may require O(bk) operations under constant-time lookup and bounded update fan-out.

These estimates exclude mapping, qualification, dependency traversal beyond the stated fan-out, storage transactions, communication and verification. Membership changes can affect the entire key universe. No sublinear worst-case guarantee is asserted.

A full recomputation oracle MUST be available for testing incremental correctness at identical pinned snapshots. Benchmark total cost, including index construction, maintenance and invalidation, against competent independent pairwise and global baselines.

## 12. Bottom-up laboratory

Use a common analytics rational space and four selection spaces. Assume qualified canonical projections for the following keys. U = confirmed UNALIGNED; A = ALIGNED; ? = UNKNOWN.

| Canonical key | PAR-A | PAR-B | PAR-C | PAR-D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

Expected strict results:

| Group | Confirmed common residuals |
|---|---|
| ABCD | Certified compute |
| AC | Certified compute; compatible interface |
| BD | Certified compute; evidence controls |
| AD | Certified compute; interface remains unresolved |

For the full group, interface is not common because B is A; D's unknown does not change that disproof. If D's interface is later confirmed U, AD gains the interface residual, but ABCD does not. The update is evidence discovery, not automatically substantive improvement.

Assume A and C lack hardware capacity, B lacks certification, and D's cause is unknown. The common compute residual is therefore not sufficient to infer a common cause. A and C may share a capacity intervention method after local qualification. B may require a certification method; D may require an authorized diagnostic probe.

For A and C, independent execution costs 8 + 8 = 16. A candidate shared service costs 12 plus two adaptations of 1 each and coordination cost c. Conditional savings are `2 - c`. At c=1, shared cost is 15; at c=3, it is 17. Equivalent verified outcomes are assumed for this comparison. If simultaneous demands are 6 and 5 but capacity is 10, collective execution fails its capacity gate even when each demand individually passes. Method sharing remains a separate possibility.

All values are synthetic. The laboratory is a test design, not a reported experiment.

## 13. Dynamic grouping and bounded discovery

A PAG MAY be proposed from an anchor, a residual posting list, a method applicability envelope or a dependency neighborhood. Exact enumeration of nonempty subsets of n members yields `2^n - 1` candidates; unrestricted enumeration is not an MVP requirement.

Use bounded candidate generation: seed from high-support keys, intersect postings, limit group size or search depth, deduplicate by canonical membership and contract, and retain a declared exploration budget. Record omitted search regions and termination reasons. Heuristics MUST NOT be described as exhaustive unless completeness is demonstrated.

Group formation intelligence can learn which group proposals yield useful verified methods, lower total costs or informative counterexamples. It SHOULD retain failed proposals and avoid selection bias from evaluating only successful groups. Overlapping groups form a graph or DAG of qualified relationships; they need not form a partition. Group-level learning MUST NOT silently overwrite member-level evidence or governance.

## 14. UGDT and method learning interfaces

A UGDT node MAY reference a qualified PAG revision. Under fixed contracts, an edge from G to a nonempty subgroup H carries `C(H) \ C(G)`. In an overlapping DAG, this differential is edge-relative; it MUST NOT be assumed identical across different parents.

Per-node intervention intelligence MAY organize local diagnosis, method references, qualification and verified outcomes. Structural inheritance follows the fixed-contract set relation. Method inheritance is conditional and weak; evidence inheritance is contextual; execution authority is independent.

Group method learning SHOULD support upward abstraction from local successes and failures, downward adaptation of mother methods, and lateral transfer across qualified groups. Each transferred method requires independent local qualification. Group formation, mapping, localization, diagnosis and intervention are distinct learnable method families.

## 15. Governance, growth and evolutionary freedom

A group MUST respect permitted disclosure, purpose limitation, refusal and exit. Group summaries MUST NOT reveal withheld member information through small-group inference or unauthorized drilldown. Where necessary, return a restricted or incomplete result rather than violating disclosure boundaries.

MTE means Minimal Threshold Evolution. Group formation and shared execution are separate MTE qualification problems. Mandatory safety, rights and authority gates MUST NOT be lowered by a learned scoring method. Threshold debt MUST be tracked for authorized deferred burdens; transfer to another member is not repayment.

Growth accounting MUST distinguish discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. A larger common residual set may reflect improved discovery or a worsening shared condition. A smaller set may reflect genuine improvement, lost evidence or changed membership. Report fixed-contract comparisons and changed-scope results separately.

## 16. MVP conformance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Empty membership | Reject |
| T02 | Duplicate PAR identity | Reject or explicitly deduplicate before qualification |
| T03 | Unpinned member version | Reject publication |
| T04 | Same label, incompatible predicate | Block projection |
| T05 | Incompatible units or granularity | Block until qualified conversion |
| T06 | Reversed direction without mapping | Block comparison |
| T07 | Unauthorized disclosure | Deny projection |
| T08 | Unknown membership qualification | Strict result incomplete |
| T09 | Qualified member with unknown key | Preserve unknown |
| T10 | Missing key under open-world contract | UNKNOWN |
| T11 | Explicit NA | Exclude from strict commonality |
| T12 | All four compute states U | Confirm common compute |
| T13 | Interface states U,A,U,? | Not common |
| T14 | AD interface U,? | Unresolved |
| T15 | D interface becomes U | AD gains interface; ABCD unchanged |
| T16 | AC subgroup | Compute and interface common |
| T17 | BD subgroup | Compute and evidence common |
| T18 | Fixed-contract subgroup monotonicity | Parent common set contained in child set |
| T19 | Mapping dependency invalidated | Current result stale or blocked |
| T20 | Concurrent version change | Reject conflicting publication or retry |
| T21 | Duplicate change event | No double-counting |
| T22 | Out-of-order event | No revision rollback |
| T23 | Incremental update vs full oracle | Identical qualified states and counts |
| T24 | Common residual, distinct causes | No automatic common diagnosis |
| T25 | Shared method, demand 11, capacity 10 | Collective capacity FAIL |
| T26 | Member withdrawal | Requalify new revision; no silent scope substitution |
| T27 | Search budget exhausted | Explicit incomplete search status |
| T28 | Unauthorized execution requested from PAG | Deny; require separate contract and authorization |

These tests are proposed acceptance criteria and have not been executed.

## 17. Implementation boundary and research relay

The initial implementation SHOULD use finite typed keys, deterministic group contracts, immutable PAR revisions, a transactional group store, explicit four-state projections, reverse dependency indexes and a full recomputation oracle. Learned mapping, approximate group search, probabilistic aggregation and distributed privacy-preserving computation remain extensions.

Compare independent pairwise matching, PSA with persistent PAGs, and PSA plus strict UA-AND under the same evidence, budgets and contracts. Measure end-to-end computation, maintenance cost, discovery coverage, false commonality, verified method reuse and collective feasibility. Include negative cases, changing membership, mapping errors and resource conflicts.

Planned figure: [Fig-008 — Pairwise Space Alignment Architecture](../figures/Fig-008-Pairwise-Space-Alignment-Architecture.png). The figure is a planned repository asset, not required to execute this specification.

Next specifications: [SPEC-009 — Unaligned AND Operator](SPEC-009-Unaligned-AND-Operator.md), [SPEC-010 — Shared Residual and Method Qualification](SPEC-010-Shared-Residual-and-Method-Qualification.md), and [SPEC-011 — Unaligned Group Differential Tree](SPEC-011-Unaligned-Group-Differential-Tree.md).

## 18. Engineering principle

> Organize qualified relationships into growing groups, discover common differences without erasing local differences, and learn collective methods without converting computational membership into authority.

A PAG is a bridge from independent pairwise intelligence to collective learning. Its success must be measured not merely by the number of common residuals it finds, but by the quality, economy, verifiability and freedom-preserving character of the intelligence it helps produce.
