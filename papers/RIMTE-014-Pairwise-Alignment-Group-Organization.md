# RIMTE-014 — Pairwise Alignment Group Organization

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
*From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence*  
Version: v0.1.0 | Part C — Three-Level Structural Alignment Algorithms  
Status: Proposed research architecture; implementation and empirical validation pending.

## Abstract

Pairwise Space Alignment (PSA, ALG-002) provides independently maintained alignment records between evolving spaces. Yet independent pairwise computation alone cannot efficiently discover recurring obstacles, organize shared intervention opportunities, or evaluate the dependencies introduced by collective execution. This paper proposes the Pairwise Alignment Group (PAG) as a secondary intelligence structure that organizes selected Pairwise Alignment Records (PARs) under explicit membership, comparison, governance, and lifecycle contracts. Groups are task-dependent, potentially overlapping, and independently versioned. They preserve directional residuals and uncertainty rather than collapsing heterogeneous participants into an average representation. A group supplies the qualified computational domain for ALG-003, Unaligned AND (UA-AND), while leaving causal diagnosis, shared method qualification, and collective feasibility to distinct intelligence responsibilities. We describe group formation, incremental maintenance, residual indexing, method learning, and a synthetic management laboratory. The principal hypothesis is that reusable group organization can reduce repeated comparison and intervention search without sacrificing local autonomy or epistemic integrity. This is an engineering proposal, not a demonstrated performance result.

![Fig-008 — Pairwise Space Alignment Architecture](../figures/Fig-008-Pairwise-Space-Alignment-Architecture.png)

*Planned figure reference; the illustration is a separate repository asset.*

## 1. From pairwise intelligence to group intelligence

RIMTE-011 establishes Dual-Residual Driven Space Alignment (DRDSA, ALG-001). RIMTE-013 establishes PSA, which preserves the intelligence accumulated in each relationship. The present paper introduces an organizational layer between PSA and UA-AND.

Consider a rational space RS representing a proposed enterprise service and selection spaces SS_A, SS_B, and SS_C representing independently governed departments. Each pair may possess a distinct comparison contract, mapping, CCC, directional residuals, and intervention history. The repeated appearance of a resource shortfall across pairs suggests a possible shared opportunity, but does not establish that the shortfalls are comparable or that a common intervention is feasible.

The group layer answers three questions:

1. Which pairwise records should participate in a particular collective computation?
2. Under what common perspective and evidence contract may their residuals be compared?
3. How can the group preserve and grow reusable intelligence without replacing its constituent pairs?

Group organization is not merely preprocessing. It is a potentially learnable intelligence responsibility in its own right. A group can accumulate useful membership rules, mapping adapters, evidence requirements, unsuccessful grouping attempts, and reusable method seeds.

## 2. Three levels of intelligence organization

| Level | Persistent object | Primary responsibility |
|---|---|---|
| Per-Node Intelligence | Residual differential-tree node | Localize structural differences, causes, and methods |
| Per-Pair Intelligence | PAR | Maintain qualified mappings, CCC, directional residuals, and relationship history |
| Per-Group Intelligence | PAG | Organize comparable pairs, discover collective residuals, and coordinate shared method discovery |

These are complementary granularities, not a mandatory centralized hierarchy. A node can request group-level evidence; a group can dispatch a method seed to a pair; a pair can reject the seed after local qualification. Group intelligence does not inherit authority to modify member spaces merely by aggregating their records.

This design is consistent with the Secondary Intelligence Structure Library (SISL) research direction: a secondary structure assumes a distinct responsibility while preserving the interfaces and autonomy of primary structures.

## 3. Formal representation of a Pairwise Alignment Group

Let the space network be a typed multigraph N=(V,E), where V contains independently versioned spaces and E contains PAR identifiers. Multiple records may connect the same spaces under different comparison contracts. A group is a selected collection of records, not necessarily a clique or a connected subgraph.

Define the candidate group state:

$$
G_t=(I,M_t,P_t,D_t,Q_t,B_t,H_t,V_t).
$$

| Component | Meaning |
|---|---|
| I | Stable group identity and declared purpose |
| M | Member PAR references and pinned versions |
| P | Group perspective and canonical comparison contract |
| D | Direction and residual-type selection policy |
| Q | Membership and evidence qualification rules |
| B | Dependency, resource, and governance boundaries |
| H | Group history, method references, and evaluation records |
| V | Group version and lifecycle state |

The group identity remains stable across compatible membership changes, while its version changes. A material change in purpose or comparison semantics may instead require a new group identity with a lineage reference. A group must distinguish a live membership view from an immutable evaluation snapshot.

The MVP uses a star-shaped network with a common RS and multiple SS members. General pair orientations, multiple rational spaces, and cross-network groups are extensions requiring explicit semantic adapters.

## 4. Group formation perspectives

Group formation is driven by a declared computational purpose. Useful candidate families include:

- **Anchor groups:** pairs sharing a common reference space and task.
- **Perspective groups:** pairs comparable under a specific resource, capability, evidence, or governance perspective.
- **Residual groups:** pairs with evidence of a recurring residual signature.
- **Intervention groups:** pairs potentially eligible for a reusable method or shared service.
- **Dependency groups:** pairs coupled through a resource, execution order, or cooperation contract.

These families can overlap. A department may participate in a compute-capacity group, a data-governance group, and a deployment-dependency group simultaneously. Membership in one does not imply membership in another.

Residual-driven formation introduces selection bias: a group constructed specifically from pairs exhibiting residual x cannot be used to estimate the prevalence of x in the original population. Store the discovery population and selection rule separately from the resulting group. For evaluation, use predefined or held-out groups where appropriate.

## 5. Membership qualification and orientation

A PAR is eligible for a group only when its task scope, comparison semantics, direction, versions, evidence permissions, and governance conditions are compatible with the group contract. Eligibility does not require that the pair actually exhibit a particular residual unless that condition is explicitly part of the discovery rule.

The group contract defines canonical roles, such as rational-side and selection-side. A pair stored in reverse endpoint order must be translated by a qualified role mapping. Direction must never be inferred solely from storage order.

For each candidate member, qualification returns PASS, FAIL, or UNKNOWN. PASS admits the record to a qualified snapshot; FAIL records a reason; UNKNOWN triggers evidence collection or deferral. A member with an unknown residual status may still be admitted when its comparison contract is valid. Membership qualification and residual qualification are different responsibilities.

A strict group query must not silently drop a requested member whose qualification is unresolved. Either report the query as incomplete, or explicitly produce a new, smaller qualified subgroup and identify the excluded records. Otherwise, the meaning of AND changes without notice.

## 6. Cross-pair perspective mapping

Pairwise mapping makes two spaces comparable within one PAR. Group mapping makes residuals from different PARs comparable with one another. The latter is a second comparison responsibility and may require additional qualification.

For a group perspective p, let phi_(e,p) map a residual descriptor from pair e into a canonical group descriptor. The mapping must preserve relevant semantics, units, granularity, time window, evidence conditions, and authorization. It need not be invertible; a lossy mapping must declare its information loss and the comparisons it permits.

For example, a shortage of certified compute capacity and a shortage of raw compute capacity are not automatically the same residual. They may share a broad parent type, but the qualification and intervention requirements can differ. Group-level comparison may establish commonality at the parent level while retaining the child-level distinctions.

UTN-oriented identifiers and typed descriptors are useful candidate interfaces, but a common name is not proof of semantic equivalence. Group mappings should retain links to source evidence and local residual identifiers.

## 7. Group residual state and the UA-AND interface

For a qualified snapshot S with nonempty member set M, define a canonical residual key x by perspective, direction, type, and scope. Each member reports one of four states:

| State | Meaning |
|---|---|
| U | Confirmed unaligned under the group contract |
| A | Confirmed aligned under the group contract |
| ? | Unknown, stale, or insufficient evidence |
| N/A | Not applicable to this comparison |

A missing record is UNKNOWN unless a closed-world completeness contract establishes otherwise. N/A is not aligned and is not evidence of unalignment.

Define U_e as the set of canonical keys confirmed unaligned in pair e. For the strict, qualified group query:

$$
U_G^{AND}=\bigcap_{e\in M}U_e.
$$

This is the interface to ALG-003, not its complete specification. For a particular key, an all-member U establishes confirmed common unalignment; an A disproves that all members are unaligned; UNKNOWN prevents confirmation in the absence of a disproof; N/A requires an explicit scope decision. Empty groups return no valid collective result, rather than a vacuous universal residual set.

Keep RS-originating and SS-originating residual queries separate unless a qualified higher-level perspective explicitly permits combining them. Shared residuals are residual-level CCC; they are not automatically shared causes or shared intervention methods.

## 8. Group lifecycle and overlapping organization

A candidate lifecycle is PROPOSED → QUALIFYING → ACTIVE → STALE → REQUALIFYING, with SUSPENDED and RETIRED as additional states. An active group may be split, merged, or extended through a versioned operation. Historical snapshots remain immutable for reproducibility.

Groups can overlap without forcing their members into a partition. A group inclusion relationship can be represented as a DAG when a subgroup has several parents. The Unaligned Group Differential Tree (UGDT), developed in RIMTE-017, can be a useful local projection of this richer structure. A single global tree is not assumed.

Group creation should be bounded by expected reuse value and maintenance cost. Enumerating every subset of n pairs produces 2^n subsets, including the empty subset. The MVP therefore supports explicitly requested groups and a bounded number of candidate subgroups derived from residual signatures or domain rules. Automatic subgroup discovery is an extension, not a requirement for basic correctness.

## 9. Incremental maintenance and computational economy

Maintain a reverse index from PAR identifiers to dependent groups, and from canonical residual keys to member-state postings. For each group snapshot, optional counters track U, A, UNKNOWN, and N/A. These counters must sum to the membership count for each materialized key.

When a PAR changes, first invalidate dependent snapshots or mark them stale. Recompute only affected projections when the dependency index and comparison contract justify local updates. Changes to group semantics, mapping rules, or evidence authorization may invalidate the entire projection.

Let L be the total number of projected member-key entries and b the number of groups affected by a changed PAR. Under ordinary hash-table assumptions, initial sparse indexing costs expected O(L), excluding mapping and qualification. A delta affecting k projected keys in each of b groups can cost expected O(bk), excluding requalification and downstream interventions. Dense materialization of n members by r keys costs O(nr) storage. Sparse indexes save space only when implicit states are represented correctly; absence cannot silently mean alignment.

These are conditional computational bounds, not benchmark results. Mapping costs, invalidation fan-out, concurrency, and group maintenance may outweigh reuse benefits. An exact full recomputation remains a useful reference oracle.

## 10. Candidate group organization algorithm

```text
ORGANIZE_GROUP(request, PAR_store, group_registry):
    contract = define_group_contract(request)
    candidates = retrieve_requested_PARs(request)
    if candidates is empty: return INVALID_EMPTY_GROUP
    snapshot = pin_versions(candidates)
    for pair in snapshot:
        q = qualify_membership(pair, contract)
        record(q)
        if q != PASS: mark_requested_query_incomplete()
    if requested_query_incomplete():
        return INCOMPLETE_WITH_REASONS
    for pair in snapshot:
        projection = map_residuals_to_group(pair, contract)
        preserve_unknowns_and_provenance(projection)
        update_member_state_index(projection)
    group = persist_versioned_group(contract, snapshot, index)
    register_reverse_dependencies(group)
    return group

ON_PAR_CHANGE(pair_id, delta):
    for group in dependent_groups(pair_id):
        mark_stale(group)
        if local_update_is_qualified(group, delta):
            build_new_snapshot_and_apply_delta(group, delta)
        else:
            schedule_full_requalification(group)
        invalidate_dependent_AND_and_method_results(group)
```

A production implementation must ensure atomic publication of snapshots and consistent source versions. Readers must not combine counters from different group versions. The algorithm organizes evidence; it does not authorize intervention execution.

## 11. Engineering representation

The following illustrative JSON is a candidate interface for SPEC-008. Identifiers and version values are synthetic.

```json
{
  "group_id": "PAG-COMPUTE-001",
  "version": 3,
  "purpose": "discover shared certified-compute shortfalls",
  "lifecycle": "ACTIVE",
  "members": [
    {"par_id": "PAR-A", "version": 7, "membership": "PASS"},
    {"par_id": "PAR-B", "version": 4, "membership": "PASS"},
    {"par_id": "PAR-C", "version": 9, "membership": "PASS"}
  ],
  "comparison_contract": {
    "id": "GCC-COMPUTE-01",
    "version": 2,
    "perspective": "certified-compute-capacity",
    "direction": "RS_ORIGINATING",
    "scope": "analytics-pilot",
    "unit": "certified-capacity-unit",
    "missing_state": "UNKNOWN"
  },
  "residual_index_ref": "IDX-PAG-COMPUTE-001-V3",
  "dependency_refs": ["SHARED-CAPACITY-POOL"],
  "method_refs": [],
  "execution_authority": "NONE",
  "provenance_ref": "SNAPSHOT-003"
}
```

The group stores references to pairwise evidence rather than duplicating all private data. Access to a group-level result does not imply access to each member's underlying records. Evidence disclosure, aggregation permissions, and retention must be governed independently.

## 12. Bottom-up MBA laboratory: shared analytics service

### Story

An enterprise proposes a certified analytics service. Four departments maintain separate selection spaces. Each has independently evaluated the service against its local capabilities and constraints. The organization wants to identify reusable interventions without imposing a uniform deployment plan.

### Rules and data

All values below are synthetic. Assume qualified comparison contracts for the listed keys and a common observation window. U means confirmed unaligned, A confirmed aligned, and ? unknown.

| Canonical RS-originating residual | A | B | C | D |
|---|---|---|---|---|
| Certified compute capacity | U | U | U | U |
| Compatible interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

The full group {A,B,C,D} has one confirmed strict common residual: certified compute capacity. The subgroup {A,C} has two: certified compute and compatible interface. The subgroup {B,D} has certified compute and evidence controls. D's unknown interface state does not qualify D for an interface-residual subgroup on the basis of confirmed unalignment.

Suppose the independent compute interventions cost 7, 6, 8, and 9 units, totaling 30. A shared service costs 18 units centrally, local adaptations cost 2 units per department, and coordination and qualification cost 3 units. Total shared cost is 29, yielding a conditional saving of 1 unit. If coordination rises to 5 units, the shared cost becomes 31, and the independent option is cheaper by 1 unit.

This comparison assumes equivalent service outcomes and excludes unmodeled risks. If the shared pool has insufficient capacity, the shared method fails collective qualification regardless of its cost. A smaller group or staged deployment may be proposed and independently qualified under MTE (Minimal Threshold Evolution).

### Algorithmic exercise

Construct PAR references, form the full group, map residual keys, calculate the strict AND, and form the two subgroups. Change D's interface state from UNKNOWN to U and publish a new group snapshot. The full-group interface result remains non-common because B is A, while subgroup {A,C,D} now has confirmed common interface unalignment. Verify incremental results against full recomputation.

### Relay questions

MBA participants should investigate whether a shared service changes bargaining power, cost allocation, autonomy, or long-term dependency. AI engineers should implement the index and versioning contract, measure update cost, and test invalidation when a mapping changes. Both should evaluate the same intervention under equivalent outcome and governance criteria.

## 13. Collective feasibility and higher-order residuals

Pairwise qualification is not sufficient for collective execution. If two departments each independently require six capacity units and the shared pool has ten, both individual checks may pass while the joint demand of twelve fails. The two-unit shortfall is a higher-order residual, not necessarily a shared pairwise residual.

Group organization must expose resource coupling, scheduling constraints, conflicting interventions, and external effects to a separate collective qualification responsibility. In particular, group membership is not a commitment to participate in a shared intervention. The group may discover a candidate method, but each participant retains its local qualification and authorization responsibilities.

This distinction links RIMTE-SI to Brain Unit Society Intelligence (BUSI): autonomous cooperation requires explicit commitments and contracts, not merely structural similarity.

## 14. Growing group intelligence and method learning

Group intelligence can learn which grouping perspectives reveal reusable methods, which adapters are reliable, and which coordination structures are economical. A group method record should include the discovery context, membership rule, mapping version, candidate intervention, local adaptations, collective qualification, verified outcomes, and counterexamples.

A mother intervention method can supply child methods to multiple pairs. Weak inheritance provides candidates, not guarantees. Successful local adaptation may improve the mother method; failed transfer should narrow its applicability conditions. Generation, execution, and verification remain distinct responsibilities, consistent with MET (Method Evolution and Transfer).

The group itself can evolve through split, merge, retirement, or creation of a new perspective. Such changes must not be counted as substantive alignment growth merely because they remove difficult members. Growth Accounting from RIMTE-010 distinguishes scope changes from genuine capability growth.

The research objective is not maximal group size or universal agreement. It is the growth of qualified cooperation and reusable intelligence while preserving evolutionary freedom, dissent, and independent exploration.

## 15. MVP validation and testable hypotheses

Use the repository-wide comparison ladder: G0 global re-optimization; G1 independent pairwise matching; G2 dual-residual driven alignment; G3 pairwise alignment plus Unaligned AND; G4 growing alignment method learning. To isolate group organization, compare G3 with and without persistent group indexes under identical contracts and queries.

| Hypothesis | Test and falsification condition |
|---|---|
| H14-1: Persistent groups reduce repeated comparison work | Replay recurring group queries; reject if total mapping, maintenance, and query costs do not improve at comparable correctness |
| H14-2: Qualified cross-pair mapping reduces false common residuals | Inject unit, scope, and semantic mismatches; reject if false positives do not decrease or useful recall collapses |
| H14-3: Overlapping groups improve method discovery | Compare bounded overlapping groups with a fixed partition on held-out tasks; reject if verified method reuse does not improve net of search cost |
| H14-4: Incremental maintenance preserves exact results | Replay additions, removals, evidence changes, and mapping revisions; any mismatch with the full-recomputation oracle falsifies exactness |

Measure residual precision and recall against synthetic ground truth, unknown-state handling, query latency, maintenance cost, memory, verified method reuse, intervention cost, collective feasibility violations, and autonomy-preserving outcomes. Report workload distributions and negative results. No experimental outcomes are claimed in this paper.

## 16. Open residuals and research relay

Open problems include efficient subgroup discovery under combinatorial growth, qualified mapping across different anchor spaces, privacy-preserving residual comparison, asynchronous evidence freshness, learned group formation, and higher-order dependency modeling. Strict AND is the initial operator; threshold, weighted, conditional, and multi-granularity commonality are later research directions with distinct semantics.

For management research, the challenge is to discover when organizing shared obstacles produces real cooperation rather than administrative overhead. For AI engineering, the challenge is to turn group organization into a reusable, independently evolving secondary intelligence structure. Both relays should retain the distinction between shared residual, shared cause, shared method, and shared execution feasibility.

## 17. Conclusion and repository navigation

Pairwise Alignment Group Organization extends independent relationship intelligence into collective structural computation without dissolving local differences. It provides the qualified domain on which Unaligned AND operates and the organizational substrate on which shared intervention intelligence can grow. Its value depends on mapping correctness, explicit membership, versioned evidence, bounded maintenance costs, and independent collective qualification.

The next paper defines ALG-003 in detail. The present architecture is a proposed design, not a completed implementation or a demonstrated universal advantage.

- Previous: [RIMTE-013 — Pairwise Space Alignment](RIMTE-013-Pairwise-Space-Alignment.md)
- Next: [RIMTE-015 — Unaligned AND of Pairwise Alignment Groups](RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md)
- Related: [RIMTE-016 — Shared Residuals and Shared Intervention Intelligence](RIMTE-016-Shared-Residuals-and-Shared-Intervention-Intelligence.md)
- Planned specification: [SPEC-008 — Pairwise Alignment Group](../specs/SPEC-008-Pairwise-Alignment-Group.md)
- Planned laboratory: [EX-004 — Unaligned AND and Shared Method Lab](../examples/EX-004-Unaligned-AND-and-Shared-Method-Lab.md)

Internal cross-references identify planned repository assets; their availability is not asserted by this draft.
