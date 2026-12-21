# RIMTE-017 — Unaligned Group Differential Trees

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Version: v0.1.0 | Part C — Structural Alignment Algorithms and Growing Intelligence  
Status: Proposed architecture and synthetic examples; implementation and empirical validation pending.

## Abstract

Pairwise Space Alignment (PSA) preserves the independent alignment intelligence of relationships between evolving spaces. Unaligned AND (UA-AND) discovers qualified residuals shared by selected groups of those relationships. Neither operation alone provides a persistent organization for the resulting intelligence. This paper proposes the Unaligned Group Differential Tree (UGDT), a secondary intelligence structure that organizes common residuals, subgroup increments, local exceptions, and intervention-method intelligence across multiple granularities. Its central construction is the difference between the common residual set of a group and that of its parent group under a stable comparison contract. The structure supports localized computation, qualified weak inheritance, shared intervention discovery, and independent local verification. Overlapping groups require explicit membership and provenance, potentially represented by a directed acyclic graph rather than a single tree. A synthetic enterprise example illustrates the distinction between shared residuals, shared causes, shared methods, and collectively feasible execution. The proposed advantages are research hypotheses, not demonstrated performance results.

![Proposed Unaligned Group Differential Tree architecture](../figures/Fig-011-Unaligned-Group-Differential-Tree.png)

*Figure 11 (planned): full-group common residuals, subgroup increments, local residuals, and node-level intervention intelligence. The figure is a conceptual architecture, not experimental evidence.*

## 1. From a computed commonality to a growing structure

ALG-001 (DRDSA) localizes and intervenes on directional residuals between two spaces. ALG-002 (PSA) maintains Pairwise Alignment Records (PARs). ALG-003 (UA-AND) identifies residual commonality across qualified Pairwise Alignment Groups (PAGs). UGDT is an organizational layer above these operations, not a replacement for them or a fourth mandatory algorithm.

A group intersection may be computed and discarded. A persistent structure instead retains the comparison contract, membership, evidence, intervention candidates, counterexamples, and verified outcomes. Repeated computations can then contribute to a growing intelligence asset.

The research question is whether this organization reduces repeated computation and repeated method discovery without sacrificing local autonomy, evidence quality, or collective feasibility. The structure is useful only when its maintenance cost is justified by its subsequent use.

## 2. Formal construction

Let G be a nonempty group of qualified PAR identifiers, and let c specify a fixed canonical perspective, residual direction, residual type, comparison granularity, evidence policy, and evaluation epoch. For each member i, U_i(c) is the set of canonical residual keys confirmed UNALIGNED under c.

Define the common residual set:

    C(G,c) = intersection of U_i(c) over i in G.

For a child group H contained in G, under the same contract and consistent snapshots:

    C(G,c) ⊆ C(H,c).

The edge differential is:

    D(H | G,c) = C(H,c) \ C(G,c).

For a root R, define D(R | null,c) = C(R,c). Along any valid root-to-node path, the union of these increments reconstructs the node's common residual set. The increments are disjoint along that path. They need not be disjoint across different branches.

This is a differential organization of confirmed residual commonality, not a partition of all evidence. A residual key identifies a comparable condition, not a complete diagnosis. Magnitudes, confidence, source evidence, and local constraints remain attached to member-level records.

### 2.1 Conditions of the monotonicity property

The property requires nonempty groups, stable canonical keys, the same direction and residual type, and consistent evaluation snapshots. It does not apply across arbitrary perspective changes, incompatible thresholds, or changed evidence policies. Such transitions require a new contract or qualified mapping, not silent inheritance.

A child with the same membership as its parent adds no membership-based information. A singleton is a valid terminal group but produces no cross-member commonality. An empty group is invalid for this operator; it must not yield a universal residual set by vacuous truth.

### 2.2 Four-state semantics

Each member-key comparison has one of four states: ALIGNED, UNALIGNED, UNKNOWN, or NOT_APPLICABLE. Only confirmed UNALIGNED contributes to C. Unknown evidence must not be treated as either alignment or confirmed misalignment. A not-applicable member cannot be silently dropped from a strict group query. An applicability-filtered subgroup is a different, explicitly recorded query.

The tree stores or references the noncontributing states as well as the positive intersection. Otherwise an empty intersection could be mistaken for a fully aligned group.

## 3. Structural responsibility and node contract

A UGDT node represents a group under a particular comparison contract. A proposed node record contains:

| Field | Responsibility |
|---|---|
| node_id, version | Stable identity and versioned state |
| group_ref, member_refs | Explicit membership and PAR versions |
| contract_ref | Perspective, direction, type, granularity, evidence policy |
| common_residual_ref | Materialized or derived common residual set |
| parent_edges | Parent references and edge-specific differentials |
| support_index | Member-level evidence and four-state status |
| local_exceptions | Constraints, counterexamples, unknowns, and applicability exclusions |
| method_refs | Diagnostic and intervention methods with qualification envelopes |
| dependency_refs | Mapping, evidence, resource, and governance dependencies |
| history | Changes, execution outcomes, invalidations, and lineage |

The group node owns the organization of commonality. It does not own the independent spaces or acquire authority to execute interventions on their behalf. PARs remain the authoritative sources of local alignment state; execution authority remains with the relevant participants and governance contracts.

This division follows the SISL principle of secondary intelligence responsibility: introduce a structure because it performs a distinct reusable computation, not because every intelligence object must be placed in one universal hierarchy.

## 4. Three granularities of differential organization

At the root, common residuals identify conditions shared by every member of the selected group. These conditions may justify shared diagnostic research or a common method seed.

At a subgroup, the edge differential identifies additional common conditions not shared by the entire parent group. It enables a more specific method search without repeating all root-level discovery.

At a singleton or local attachment, remaining residuals and local constraints support independent intervention. A local exception can also qualify or invalidate a proposed inherited method even when the residual itself is common at the root.

A node with an empty differential can still be useful as an organizational or governance boundary. Conversely, a node with a large differential need not deserve a dedicated persistent structure if its group is temporary and unlikely to be queried again.

## 5. Worked synthetic example: enterprise capability alignment

Consider four departments A, B, C, and D, each aligned independently against a strategic Rational Space. Use one fixed RS-originating capability contract. The following statuses are synthetic.

| Canonical residual key | A | B | C | D |
|---|---|---|---|---|
| certified_compute | U | U | U | U |
| compatible_interface | U | A | U | ? |
| evidence_controls | A | U | A | U |
| training_qualification | U | U | U | ? |
| data_residency | U | N | ? | A |

U = confirmed unaligned; A = aligned; ? = unknown; N = not applicable.

The root group ABCD has common set {certified_compute}. The AC subgroup has common set {certified_compute, compatible_interface, training_qualification}; its increment is {compatible_interface, training_qualification}. The BD subgroup has common set {certified_compute, evidence_controls}; its increment is {evidence_controls}.

A further overlapping subgroup ABC has common set {certified_compute, training_qualification}. Its increment relative to ABCD is {training_qualification}. This overlaps the AC increment and should not be counted twice as unique intelligence production.

A possible disjoint tree view is:

```text
ABCD: + certified_compute
├── AC: + compatible_interface, training_qualification
│   ├── A: + data_residency
│   └── C: + (none confirmed)
└── BD: + evidence_controls
    ├── B: + training_qualification
    └── D: + (none confirmed)
```

Unknown data residency in C, unknown interface and training in D, and not-applicable data residency in B remain explicitly represented. Empty increments at C and D do not imply complete alignment.

The overlapping ABC group may be maintained separately or added as a DAG node. If AC has both ABC and ABCD as parents, its edge differential relative to ABC is only {compatible_interface}; relative to ABCD it includes training_qualification as well. The differential is therefore an edge property, not an intrinsic node label in a multi-parent representation.

## 6. From tree to DAG and multi-perspective organization

A strict tree is a practical MVP when child memberships partition their parent and each node has one parent. Real group formation can be overlapping: the same PAR may belong to an interface group, an evidence group, and a resource-dependency group.

A membership-inclusion DAG can represent overlapping groups under the same contract. Edges should point from strict supersets to subsets, which prevents cycles. Multiple paths to a node must reconstruct the same common set. Shared residuals and methods should have canonical identifiers so that storage, execution planning, and benefit accounting do not duplicate them.

Different perspectives need not obey the same inclusion ordering. A resource group and a governance group may use different contracts even with identical members. Such groups belong to separate trees or DAG layers connected by qualified typed links. Cross-perspective links are not automatically differential inheritance edges.

The MVP should implement a tree first, then test whether overlap frequency and cross-group reuse justify DAG maintenance. A full concept lattice or exhaustive subgroup enumeration is not a prerequisite.

## 7. Group localization and controlled proliferation

With p members there are 2^p - 1 nonempty subsets. Enumerating them all is generally unsuitable. Instead, a residual-to-member inverted index can propose groups from confirmed support sets. Existing organizational groups, anchor groups, shared resource dependencies, and recurring intervention signatures can also seed candidate groups.

Candidate groups should be qualified by minimum support, expected reuse, potential benefit, evidence reliability, maintenance cost, and governance compatibility. These are search controls, not reasons to redefine strict AND. A threshold-based frequent residual query is a separate extension, not a substitute for confirmation across every member of a declared group.

Useful stopping conditions include maximum depth, group budget, insufficient new commonality, stale evidence, or lack of qualified intervention opportunities. A group may be retired while preserving its historical methods and evidence under the applicable retention policy.

## 8. Candidate construction algorithm

```text
BUILD_UGDT(root, contract, snapshot, budget):
    require root is nonempty and qualified
    root_common = UA_AND(root, contract, snapshot)
    create root node with root_common
    queue = [root node]
    while queue not empty and budget remains:
        parent = pop(queue)
        candidates = localize_groups(parent, support_index, budget)
        for H in candidates:
            require nonempty strict subset of parent.members
            require same contract and compatible snapshot
            if tree mode: require disjoint sibling membership
            child_common = UA_AND(H, contract, snapshot)
            require parent.common subset of child_common
            delta = child_common minus parent.common
            if not worth_maintaining(H, delta, dependencies): continue
            child = get_or_create(H, contract, snapshot)
            attach_edge(parent, child, delta)
            retain member evidence and local exceptions
            localize diagnostic and intervention method seeds
            enqueue child only if new or explicitly scheduled
    return versioned structure and unresolved candidate log
```

Group localization and method localization are separate responsibilities. A group can be useful even before any intervention method is known. The method search must not mutate the residual classification merely to improve apparent alignment.

## 9. Incremental maintenance and invalidation

Maintain an inverted index from PAR to affected groups and from residual key to member status. For a fixed group, maintain the number of members with confirmed UNALIGNED status for each key. A key belongs to the strict intersection precisely when its support count equals the group's membership size.

When a PAR changes, first verify its version and contract. Update the affected status counters, recompute common-set membership for touched keys, and propagate changed edge differentials to adjacent nodes. Invalidate method qualifications whose dependencies changed. Record evidence changes separately from substantive interventions.

A membership change is more expensive than a single status update: the required support count changes for every key. Adding a member may shrink the common set; removing one may enlarge it without any substantive improvement or deterioration in the underlying spaces. Report such events as scope changes.

Mapping changes may invalidate many keys at once. If the impact cannot be bounded safely, rebuild the affected contract layer. Stale records should be marked rather than presented as current verified intelligence.

For a prequalified fixed group with N confirmed residual occurrences, hash-based support construction has expected O(N + p) time, excluding mapping and qualification. A status change affecting a groups costs expected O(a) counter updates, plus affected edge updates, dependency propagation, and output materialization. Dense overlapping groups can make a large. Storage depends on membership references, support indexes, edge differentials, and provenance; the tree is not guaranteed to compress the data. Compare against full recomputation and independent pairwise maintenance rather than claiming unconditional savings.

## 10. Per-node intervention intelligence

A node can maintain several independent intelligence assets: residual recognition, diagnostic probes, candidate cause models, intervention method seeds, execution contracts, verification procedures, and failure evidence. These assets may mature at different rates.

A root method can be inherited by a child only as a qualified candidate. The child must compare its local conditions with the method's applicability envelope. Positive CCC identifies reusable prerequisites; negative comparison identifies missing conditions, known incompatibilities, and disqualifiers. Unknowns trigger a probe or deferral rather than an assumption of compatibility.

A child can return a verified improvement to the parent as a method-learning proposal. The parent must distinguish the reusable method core from local adaptations. Multiple child methods may support the emergence of a Mother Intervention Method even if no mother existed initially. This is a bottom-up abstraction opportunity, not proof that the common component causes success.

The next paper, RIMTE-018, develops these per-node responsibilities in greater detail.

## 11. Shared residual does not imply shared execution

In the example, all four departments lack certified compute. Suppose A and C lack capacity, B lacks certification, and D has an unresolved cause. A root-level diagnostic checklist may be shared by all. A capacity allocation method may be shared by AC, a certification method may be local to B, and D may require a diagnostic probe.

Suppose independent interventions cost 30 units, while a mixed shared/local plan is estimated at 28 units including coordination. The nominal saving is 2 units, conditional on equivalent service outcomes and qualified execution. If additional capacity or verification costs exceed 2 units, the economic advantage disappears.

Further suppose A and C each require six simultaneous capacity units and a shared service has ten. Both pairwise checks can pass when each is considered alone, but joint execution fails by two units. This higher-order residual is not captured by strict UA-AND. A separate collective feasibility check must consider concurrency, resources, dependencies, consent, and governance.

The structure must preserve the distinction between common residual, common cause, common method, and common execution feasibility. Common cause is not a necessary prerequisite for every shared method: a sufficiently general diagnostic method may handle several causes. Its applicability must still be verified independently.

## 12. MTE qualification and evolutionary freedom

MTE means Minimal Threshold Evolution. At each node, an intervention must satisfy the mandatory entry conditions for the intended participants and execution context. A high score cannot compensate for missing authorization, safety, resources, or verification capability.

A group-level method may be adopted by a minimal sufficient coalition rather than the entire group. The resulting coalition is explicitly represented as a new execution group, not a silent modification of the original analytical group. Participants retain the ability to decline, propose alternatives, or leave when the governing contract permits.

The tree must not reward suppression of disagreement or exclusion of difficult members as substantive alignment growth. Changes in membership, evidence, mapping, and substantive capability are separately accounted for. Threshold debt, including deferred costs and transferred risks, remains visible at the relevant nodes and execution groups.

## 13. Engineering representation

The following illustrative record uses references rather than duplicating authoritative PAR data. It is not a finalized schema.

```json
{
  "node_id": "UGDT-AC",
  "version": 1,
  "members": ["PAR-A@3", "PAR-C@2"],
  "contract_ref": "CAPABILITY-RS-v1",
  "snapshot_ref": "epoch-001",
  "common_keys": ["certified_compute", "compatible_interface", "training_qualification"],
  "parent_edges": [
    {
      "parent_id": "UGDT-ABCD",
      "delta_keys": ["compatible_interface", "training_qualification"]
    }
  ],
  "evidence_ref": "support-AC-001",
  "unknown_refs": ["PAR-C:data_residency"],
  "method_refs": [
    {"id": "SIM-capacity-allocation", "status": "proposed"}
  ],
  "execution_authority": "external_participant_contracts",
  "qualification_status": "candidate"
}
```

A production implementation should define version compatibility, evidence expiry, authorization, idempotent updates, and transactional consistency. The planned SPEC-011 provides the detailed contract; SPEC-007 through SPEC-010 supply the upstream record and operator definitions.

## 14. Validation roadmap

Use the repository-wide G0–G4 benchmark: global re-optimization, independent pairwise matching, dual-residual driven alignment, pairwise alignment plus UA-AND, and growing alignment method learning. Within G3 and G4, add an ablation comparing flat group intersections, persistent UGDT, and overlap-aware DAG organization. Keep intervention budgets, evidence access, governance rules, and verification criteria comparable.

Measure computation time including maintenance, memory consumption, mapping and qualification cost, residual reconstruction correctness, duplicate method-search effort, verified method reuse, intervention cost, collective feasibility failures, and preservation of local alternatives. Report unknown coverage separately from confirmed alignment.

Proposed hypotheses:

- H17.1: Persistent differential organization reduces repeated residual-query work when groups and contracts are stable and queries recur.
- H17.2: Node-local method indexes reduce redundant method discovery while preserving local qualification quality.
- H17.3: Overlap-aware organization improves reuse accounting relative to duplicated independent trees when overlap is substantial.
- H17.4: Explicit separation of group commonality and collective feasibility reduces erroneous shared execution proposals relative to unqualified reuse.

Counterexamples include rapidly changing membership, expensive mappings, sparse commonality, high overlap maintenance costs, incompatible local causes, and dense dependencies. A negative result should narrow the applicability envelope rather than be discarded.

Minimum correctness tests include reconstruction along every path, rejection of empty groups, unknown-state handling, direction mismatch rejection, membership changes, stale evidence invalidation, duplicate membership rejection, and incremental/full recomputation equivalence under the same snapshot. Synthetic examples in this paper are hand-derived; no benchmark or implementation test has been performed.

## 15. Connections to Structural Intelligence

UGDT extends the differential-tree idea from differences within a space to differences in common residuals across groups of relationships. Its structural responsibility is secondary to PAR and PAG, consistent with SISL. NCII provides a research direction for weak inheritance of node-level intelligence. FIU supplies a possible mother-child organization of reusable intervention flows. MET addresses Method Evolution and Transfer, distinct from MTE. EFI motivates preservation of alternative branches and open-ended growth. BUSI provides the broader context of autonomous Brain Units negotiating cooperation and learning from shared work.

These are architectural connections, not claims that integration has already been implemented. Each interface requires its own qualification and validation.

## 16. Research relay

For MBA researchers, a useful exercise is to construct a group residual matrix for a multi-department change program, compare independent and shared interventions, and identify where a shared diagnosis is valuable even when shared execution is not. Include governance constraints, dissent, and the full cost of coordination.

For AI engineers, implement the strict tree MVP using canonical residual keys, support counters, versioned PAR references, and deterministic incremental updates. Add a method registry with applicability envelopes and independently verified outcomes. Then introduce overlapping groups and measure whether DAG reuse offsets maintenance overhead.

A joint relay should investigate learnable group formation: can historical intervention outcomes guide which candidate groups deserve persistent organization, without changing the semantics of strict AND or hiding minority residuals? This is a candidate method-learning problem, not a requirement for the first implementation.

## 17. Conclusion

The Unaligned Group Differential Tree transforms residual commonality from a transient calculation into a candidate persistent intelligence structure. Its defining operation is the qualified difference between subgroup and parent-group common residuals. Its larger purpose is to organize diagnostic and intervention intelligence at the granularity where it can be reused, independently qualified, and allowed to grow.

The tree is not a mechanism for forcing uniformity. It preserves local differences, unknowns, exceptions, and independent execution authority. Its value will depend on whether it can produce more verified intelligence at lower total cost while preserving evolutionary freedom.

> Organize common residuals where they are shared; preserve local residuals where they differ; let intervention intelligence grow at both levels.

### Repository navigation

- Previous: [RIMTE-016 — Shared Residuals and Shared Intervention Intelligence](RIMTE-016-Shared-Residuals-and-Shared-Intervention-Intelligence.md)
- Foundations: [RIMTE-013 — Pairwise Space Alignment](RIMTE-013-Pairwise-Space-Alignment.md), [RIMTE-014 — Pairwise Alignment Group Organization](RIMTE-014-Pairwise-Alignment-Group-Organization.md), [RIMTE-015 — Unaligned AND](RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md)
- Next: [RIMTE-018 — Per-Node Intervention Intelligence](RIMTE-018-Per-Node-Intervention-Intelligence.md)
- Planned specification: [SPEC-011 — Unaligned Group Differential Tree](../specs/SPEC-011-Unaligned-Group-Differential-Tree.md)
- Planned laboratory: [EX-004 — Unaligned AND and Shared Method Lab](../examples/EX-004-Unaligned-AND-and-Shared-Method-Lab.md)
