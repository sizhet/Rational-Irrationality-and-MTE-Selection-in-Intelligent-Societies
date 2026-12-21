# SPEC-011 — Unaligned Group Differential Tree

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending  
**Dependencies:** SPEC-003, SPEC-004, SPEC-007–010  
**Research basis:** RIMTE-017, RIMTE-018, RIMTE-019

## 1. Purpose and normative language

The Unaligned Group Differential Tree (UGDT) organizes the commonality of qualified differences across pairwise alignment relationships. It transforms independently maintained Pairwise Alignment Records (PARs) and Pairwise Alignment Groups (PAGs) into a multigranularity structure for residual localization, intervention discovery and growing collective method intelligence.

MUST denotes a conformance requirement, SHOULD a recommended engineering practice, and MAY an optional extension. These requirements describe a proposed MVP, not a claim of implemented capability. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer.

![Planned UGDT architecture](../figures/Fig-011-Unaligned-Group-Differential-Tree.png)

The figure reference is reserved for the planned repository illustration.

## 2. Responsibility and scope

UGDT consumes qualified outputs of ALG-002 (PSA) and ALG-003 (UA-AND), and provides addressable localization targets for ALG-001 (DRDSA). It does not replace any of these algorithms. A node represents a computational group, not an authority hierarchy, an execution coalition or a compulsory organizational membership.

The MVP MUST support a rooted tree of nested, nonempty member sets. Overlapping sibling groups MAY be represented as distinct tree occurrences referencing the same PARs. A canonical multi-parent DAG is an extension. Neither representation implies that every possible subgroup must be materialized.

## 3. Comparison domain and mathematical model

Let G be a nonempty set of distinct PAR identities with pinned versions. Let c denote a fixed qualified group comparison contract, including canonical key universe K, perspective, direction, residual type, scope, evidence rules and mapping versions. For each member i, define U_i(c) as the keys confirmed substantively UNALIGNED under c. UNKNOWN, ALIGNED and NOT_APPLICABLE are excluded from U_i, but MUST remain accessible as separate states.

Define:

```
C(G,c) = intersection of U_i(c) for i in G
D(H|G,c) = C(H,c) minus C(G,c), for nonempty H subset of G
```

For nested groups under identical comparison semantics and member snapshots, C(G,c) is a subset of C(H,c): any key unaligned for every member of G is unaligned for every member of H. Consequently:

```
C(H,c) = C(G,c) union D(H|G,c)
C(G,c) intersection D(H|G,c) = empty set
```

The root stores its common set; each edge stores its additional common keys. Along a valid root-to-node path, the union of root keys and edge differences reconstructs the node's common set exactly. These are conditional mathematical properties, not measured performance results.

An empty group is invalid. A singleton reconstructs its member's confirmed residual set under the same projection. Changing contract, direction, type or snapshot invalidates the proof unless compatibility is established anew. A difference between unrelated groups is not a UGDT inheritance edge.

## 4. Four-state semantics and qualification

Every member-key projection MUST distinguish ALIGNED, UNALIGNED, UNKNOWN and NOT_APPLICABLE. Missing evidence is UNKNOWN unless an explicit closed-world contract justifies a stronger conclusion. A mapping failure is not substantive misalignment.

For a qualified group and key, report COMMON_CONFIRMED if all members are U; OUT_OF_COMMON_SCOPE if any member is explicitly N/A; NOT_COMMON if none is N/A and at least one is A; otherwise UNRESOLVED. Preserve underlying member states even when a summary state takes precedence.

An unqualified or stale group MUST NOT publish a current confirmed intersection. Members MUST NOT be silently dropped to produce a favorable result. A separately qualified subgroup is permitted and receives its own identity and provenance.

## 5. Node and edge objects

A proposed node model is N=(I,S,L,E,D,M,Q,X,V,H,B), with the following responsibilities:

| Component | Responsibility |
|---|---|
| I | Stable identity, immutable version, lineage |
| S | PAG reference, member snapshots, contract |
| L | Residual keys and localization references |
| E | Evidence and source certificates |
| D | Cause hypotheses and diagnostic results |
| M | Candidate and verified intervention method references |
| Q | Local and collective qualification records |
| X | Execution contract references, never implicit authority |
| V | Independent verification records |
| H | Learning history and counterexamples |
| B | Governance, disclosure, budget and lifecycle boundaries |

A node MUST distinguish its reconstructed common set from its incoming differential payload. The root has no incoming differential. An edge MUST contain parent and child versions, subset proof, contract reference, difference keys, dependency references and lifecycle state. In a DAG the difference is edge-relative; storing one universal incoming difference for a multi-parent node is incorrect.

An empty differential is valid and does not imply identical membership or identical method intelligence. Structural compression MAY omit redundant materialized payloads but MUST preserve identities and provenance.

## 6. Organization and bounded group formation

Candidate groups MAY originate from common anchors, perspectives, residual postings, intervention signatures or resource dependencies. Group formation is itself a learnable method family. The MVP SHOULD use deterministic seeds, bounded depth, maximum group count, minimum support and explicit computation budgets. Minimum support is a search policy, not a change to strict AND semantics.

A candidate child MUST be a proper nonempty subset of its parent. Siblings need not partition the parent; if they overlap, reports MUST deduplicate member identities when counting coverage or resources. A tree MAY be incomplete: absent branches mean unsearched or unmaterialized groups, not proven absence of commonality.

For n members there are 2^n - 1 nonempty subsets. The system MUST NOT claim exhaustive discovery after a bounded search. Store search policy, examined candidates, stop reason and remaining frontier. Deterministic tie-breaking SHOULD be used for reproducible MVP runs.

## 7. Canonical bottom-up laboratory

Assume all four PARs share a qualified comparison contract. The following data are synthetic.

| Canonical key | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | UNKNOWN |
| Evidence controls | A | U | A | U |

The root ABCD has common set {compute}. Child AC adds {interface}; child BD adds {evidence}. A and C singleton leaves add no further confirmed keys; B and D likewise add none. D's interface remains unresolved at its singleton, not erased by the empty edge.

An overlapping child AD initially has only {compute}. If D's interface becomes confirmed U through new evidence, AD adds {interface}; the root remains unchanged because B is aligned. The change is discovery growth unless independent evidence establishes a substantive change. AC and AD can both reference A without duplicating A's execution authority or resource capacity.

If C reports an omitted data-retention constraint, a revised comparison contract may be required. Rebuild or requalify affected projections; do not report a scope revision as an intervention success.

## 8. Per-node intervention intelligence

Each node SHOULD expose three independent localization services: residual localization, cause localization and intervention method localization. Common residuals are search drivers, not causal proof. A and C may have hardware shortages, B a certification failure, and D an unknown cause, despite the same compute residual.

The root may learn a generic diagnostic method with conditional branches. AC may learn a specialized capacity expansion method; BD may learn an evidence-control method. Each local method instance MUST be qualified against its own applicability envelope. A node MAY retain knowledge and methods even when execution is infeasible.

Use SPEC-005 IMA, EC and VC contracts and SPEC-010 Shared Intervention Method qualification rather than creating incompatible execution semantics. Method generation, execution and verification MUST remain independently accountable. A node is an addressable locus of intelligence; it need not be a physically autonomous process or Brain Unit.

## 9. Multi-directional inheritance

Structural inheritance is exact only for qualified nested sets under fixed semantics. Method inheritance is conditional and weak: a parent provides seeds, templates or hypotheses, while the child validates applicability and adapts locally. Evidence inheritance is contextual; a verified outcome in one environment is not automatically evidence of success elsewhere. Execution authority MUST NOT be inherited.

Upward abstraction extracts reusable skeletons from independently verified child outcomes and counterexamples. Lateral transfer compares signatures, constraints and context between nodes, including unrelated branches. Negative transfer MUST be recorded. A mother method may be revised, specialized, suspended or retired without erasing historical child records.

A method may apply beyond the residual keys stored on its node. Explicit coverage records MUST identify which keys and members are actually supported. A shared cause is not a necessary condition for a generic branching method, and a shared residual does not prove a shared method.

## 10. Higher-order feasibility and autonomy

Knowledge sharing, method sharing and execution sharing MUST be independently qualified. In the AC example, A requires six concurrent capacity units and C requires five. A shared pool of ten passes either individual capacity check but fails simultaneous collective demand by one. This is a higher-order residual, not an error in the pairwise intersection.

If independent equivalent execution costs 8 + 8 = 16 and a shared service costs 12 + 1 + 1 + coordination c, potential savings equal 2 - c. At c=1 the saving is one; at c=3 sharing costs one more. These synthetic comparisons assume equivalent quality and complete costs. Capacity and cost alone do not establish authorization or overall qualification.

Higher-order residuals MAY initiate a new DRDSA call. Cooperation remains voluntary and separately governed. Refusal, exit, dissent, disclosure limits and independent exploration MUST be respected. No score may compensate for a mandatory failed or unknown gate. Threshold debt must be recorded rather than hidden through deferral or burden transfer.

## 11. Machine-readable example

```json
{
  "node_id": "UGDT-AC",
  "version": 3,
  "parent_ref": "UGDT-ABCD@2",
  "pag_ref": "PAG-AC@3",
  "members": ["PAR-A@7", "PAR-C@9"],
  "contract_ref": "GCC-COMPUTE-01@2",
  "direction": "RS_ORIGINATING",
  "residual_type": "requirement_shortfall",
  "common_keys": ["compute", "interface"],
  "incoming_delta": ["interface"],
  "group_qualification": "PASS",
  "method_refs": ["SIM-CAPACITY@1"],
  "local_method_qualification": {"PAR-A": "PASS", "PAR-C": "PASS"},
  "collective_qualification": "FAIL",
  "higher_order_residual": {"demand": 11, "capacity": 10, "shortfall": 1},
  "execution_authorized": false,
  "evidence_status": "SYNTHETIC",
  "lifecycle": "ACTIVE"
}
```

This is an illustrative logical record, not a finalized JSON Schema. ACTIVE denotes current structural validity in the simulated snapshot, not authorization. Production records MUST carry source evidence, dependency references, access policy and timestamps.

## 12. Reference algorithms

```text
BUILD_UGDT(root_pag, contract, budget):
    pin root membership, PAR versions, mappings and evidence
    require nonempty qualified group and authorized data access
    root.common = UA_AND(root_pag, contract).confirmed
    frontier = [root]
    while frontier not empty and budget permits:
        parent = select(frontier)
        for candidate in bounded_group_proposals(parent):
            charge search budget; stop if exhausted
            require proper nonempty subset of parent.members
            qualify candidate under same contract and pinned versions
            if qualification != PASS: record rejection; continue
            common = UA_AND(candidate, contract).confirmed
            assert parent.common subset_of common
            delta = common minus parent.common
            create versioned child and edge with provenance
            attach eligible child to frontier
    validate reconstruction and dependencies
    atomically publish snapshot and search stop reason
```

```text
NODE_INTERVENTION(node, trigger, budget):
    require current qualified node and permitted access
    localize residual and requalify evidence
    diagnose competing causes; retain unknowns
    retrieve, weakly inherit, adapt or generate candidate methods
    qualify candidates locally; use bounded authorized probes if needed
    score PASS candidates only under declared evaluation policy
    if no eligible candidate: record defer or stop; return
    if shared execution proposed: qualify collective dependencies
    revalidate versions, resources, authority and execution contract
    if authorized: execute bounded intervention with checkpoints
    independently verify outcome, costs and side effects
    append learning event; invalidate affected dependencies
    publish permitted seeds and counterexamples
```

Recursion, probes, retries and method proliferation MUST be budgeted. Stop on insufficient evidence, exhausted resources, refusal, legitimate unresolved disagreement or unavailable authority. No automatic execution is required merely because a method was found.

## 13. Logical interfaces

| Interface | Contract |
|---|---|
| build_tree | Qualified root, contract and budget to versioned snapshot |
| propose_children | Parent and formation policy to bounded candidates |
| qualify_edge | Pinned parent/child to subset and semantic qualification |
| reconstruct_common | Node version and path to exact common set |
| localize_node | Residual signature to permitted node occurrences |
| attach_method | Method reference and qualification to new node version |
| inherit_method | Source method and target context to candidate only |
| record_outcome | Independent verification to learning event |
| invalidate_dependencies | Changed source versions to affected objects |
| refresh_tree | Affected objects and new snapshot to atomic replacement |
| query_frontier | Search snapshot to examined and pending candidates |

Interfaces MUST return explicit invalid, stale, unknown or unauthorized states where applicable. A query MUST NOT leak protected member information through counts, signatures or error details.

## 14. Incremental maintenance and computational economy

Maintain reverse indexes from PAR versions to PAGs and node occurrences, canonical keys to member postings, and evidence/mapping/contract references to derived objects. A member-key update can affect multiple overlapping nodes. Recompute affected group summaries, then recompute every affected incident edge against its new parent and child versions. A changed parent common set can change an edge even when the child's common set is unchanged.

Use immutable snapshots and atomic publication, or explicitly mark affected products STALE until recomputed. Never mix a new child with an old parent under a purportedly current snapshot. Duplicate events MUST be idempotent. A contract change may require full reconstruction.

For k changed indexed entries, a traversed dependency references and q requalification operations, candidate local work is O(k+a+q) if each operation has bounded cost and affected edge/key work is included in a. This excludes mapping, method search, external execution, communication, verification and transaction costs. Dense construction over n members and r keys is O(nr) per group; total tree construction depends on selected groups and their sizes. No universal sublinear guarantee is claimed.

A full recomputation oracle MUST compare common sets, edge deltas, four-state summaries and qualification status under identical inputs. Measure index storage, invalidation fan-out, maintenance overhead and latency, not only intersection time.

## 15. Lifecycle and growth accounting

Suggested states are PROPOSED, QUALIFYING, ACTIVE, STALE, SUSPENDED and RETIRED. Requalification publishes a new version; historical records remain addressable subject to retention policy. Membership or contract changes MUST preserve provenance; materially different purpose or semantics SHOULD create a new lineage.

Report discovery growth, mapping improvement, substantive growth, qualification change, retirement and scope change separately. An increased number of common residuals can reflect better discovery or worsening reality, not necessarily improvement. A reduced count can reflect successful intervention, lost evidence, member exit or scope removal. Track verified outcomes against a fixed comparison universe where possible, and report unknown and N/A separately.

Method learning metrics SHOULD include qualified reuse, adaptation cost, negative transfer, verified outcome quality and maintenance cost. Group formation learning MUST be evaluated on held-out cases, not only the groups that produced successful interventions.

## 16. Conformance tests

The following are proposed acceptance tests; none is reported as executed.

| ID | Fixture and required result |
|---|---|
| T01 | Empty root: reject. |
| T02 | Singleton: common set equals qualified member U set. |
| T03 | Duplicate PAR identity: reject or explicitly normalize before computation. |
| T04 | Child not a subset: reject edge. |
| T05 | Identical parent/child membership: reject strict refinement edge. |
| T06 | Incompatible contract: reject structural inheritance. |
| T07 | Reversed residual direction without mapping: reject. |
| T08 | Stale mapping: invalidate affected node. |
| T09 | Unknown key: do not confirm commonality. |
| T10 | N/A key: preserve out-of-common-scope status. |
| T11 | Aligned member: disprove strict commonality. |
| T12 | ABCD fixture: root common set is compute. |
| T13 | AC fixture: incoming delta is interface. |
| T14 | BD fixture: incoming delta is evidence. |
| T15 | Singleton empty delta: retain node identity and unknown states. |
| T16 | Every path: exact reconstruction equals direct UA-AND. |
| T17 | Overlapping AC and AD: deduplicate A in aggregate resource reports. |
| T18 | Multi-parent extension: calculate separate edge-relative differences. |
| T19 | D unknown becomes U: update AD but not root common set. |
| T20 | Parent changes while child common set is unchanged: refresh edge. |
| T21 | Duplicate update event: no duplicate learning or resource allocation. |
| T22 | Concurrent refresh: no mixed-version current snapshot. |
| T23 | Incremental update: match full recomputation oracle. |
| T24 | Same residual, different causes: retain separate hypotheses. |
| T25 | Inherited method outside envelope: FAIL or UNKNOWN, not PASS. |
| T26 | Parent authority present: child receives no automatic authority. |
| T27 | A demand 6, C demand 5, pool 10: collective capacity FAIL. |
| T28 | Failed collective execution: permitted knowledge/method sharing remains possible. |
| T29 | Member exit: requalify group, do not claim substantive alignment growth. |
| T30 | Budget exhaustion: publish incomplete search status. |
| T31 | Unauthorized disclosure: deny access without leaking protected details. |
| T32 | Negative transfer: preserve counterexample and trigger method review. |

## 17. Benchmark and implementation roadmap

Start with an in-memory finite-set implementation, explicit four-state matrix, deterministic subgroup generator and versioned method references. Compare G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 growing alignment method learning. Isolate UGDT's contribution through a G3 ablation with flat group storage versus differential organization, using equal group candidates and evidence.

Measure exact reconstruction, update latency, total compute and storage costs, method retrieval and adaptation costs, intervention outcomes, collective feasibility and freedom-preserving alternatives. Use synthetic fixtures first, then held-out management or Brain Unit cases. Include adversarial mapping errors, overlapping groups, changing scopes, resource conflicts and failed transfers. A flat index may outperform a tree for small or unstable groups; this is a valid experimental outcome.

## 18. Open residuals and research relay

Open questions include learnable group formation, optimal tree versus DAG organization, cross-perspective differential structures, approximate and threshold AND, privacy-preserving distributed intersections, uncertainty-aware node dispatch, and control of method proliferation. These are extensions, not MVP conformance claims.

UGDT provides a bridge to SISL through secondary structure organization, NCII through weak inheritance, MET through method responsibility separation, FIU through composable execution, EFI through evolutionary freedom, and BUSI through voluntary collective learning. SPEC-012 will specify the growing alignment learning loop across node, pair, group and cross-group levels.

**Guiding principle:** Inherit qualified structural commonality exactly, inherit method intelligence conditionally, and preserve independent authority while collective intelligence grows.
