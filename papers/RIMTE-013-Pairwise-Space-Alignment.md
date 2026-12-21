# RIMTE-013 — Pairwise Space Alignment

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
**Part C — Three-Level Structural Alignment Algorithms**  
**Algorithm:** ALG-002 — Pairwise Space Alignment (PSA)  
**Version:** v0.1.0 · Research proposal and candidate engineering design

## Abstract

An intelligent society contains multiple independently evolving spaces of knowledge, objectives, methods, resources, acceptance and execution. A single global alignment operation can obscure local differences, impose unnecessary coordination costs, and confuse agreement between two participants with feasibility for an entire society. This paper proposes Pairwise Space Alignment (PSA), the second core algorithm of RIMTE-SI. PSA organizes qualified bilateral comparisons as persistent structural objects, each maintaining its own perspective mappings, Two-Ways CCC, directional residuals, intervention history and learning state. It delegates local active alignment to ALG-001, Dual-Residual Driven Space Alignment (DRDSA), while providing the records required by ALG-003, Unaligned AND (UA-AND). Pairwise organization permits incremental maintenance, independent learning and selective cooperation without requiring a universal metric or a single central intelligence. Its advantages are conditional: mapping errors, dense dependencies and conflicting local interventions may defeat locality. The proposed architecture therefore preserves unknown states, explicit provenance, authorization and higher-order feasibility checks. A synthetic enterprise laboratory and a falsifiable evaluation plan illustrate the engineering direction. No empirical performance claims are made.

**Keywords:** Pairwise Space Alignment; Two-Ways CCC; dual residuals; Structural Intelligence; MTE; Method Learning; Brain Unit Society; incremental computation.

![Planned Figure 008 — Pairwise Space Alignment Architecture](../figures/Fig-008-Pairwise-Space-Alignment-Architecture.png)

*Figure 008. Proposed architecture; the figure is a planned repository asset.*

## 1. From a Pair of Spaces to a Society of Spaces

RIMTE-011 establishes a local operation for bringing a Rational Space (RS) and a Selection Space (SS) closer through qualified active intervention. The next problem is organizational rather than merely numerical: how should a society maintain many such operations when each participant has different perspectives, resources and evolutionary trajectories?

Consider a strategic proposal evaluated by engineering, finance, operations and several external partners. Each relationship exposes different commonalities and residuals. A global average may hide a mandatory safety constraint or an unavailable resource. Conversely, requiring every participant to agree on every detail may prevent otherwise feasible cooperation.

PSA makes the relationship itself an explicit intelligence-bearing object. A pair can retain useful common structures, discover local constraints, learn translation methods and develop its own intervention history. It can be revisited without reconstructing every other relationship.

The purpose is not to replace collective intelligence with isolated bilateral decisions. It is to provide a tractable substrate on which collective intelligence can subsequently operate.

## 2. Algorithmic Responsibility and Boundaries

| Algorithm | Primary responsibility | Output |
|---|---|---|
| ALG-001 — DRDSA | Active alignment within a qualified pair | Updated local state and verified intervention evidence |
| ALG-002 — PSA | Organization and maintenance of multiple pairwise relationships | Versioned pairwise alignment records and dependency information |
| ALG-003 — UA-AND | Discovery of common confirmed residuals across selected pairs | Qualified shared residual candidates |

These responsibilities are composable rather than a mandatory linear pipeline. PSA may maintain a comparison without executing an intervention. UA-AND may operate on existing records. A group-level discovery may trigger new local DRDSA calls, subject to authorization.

PSA does not guarantee transitive alignment, shared causes, common methods or global feasibility. Those are distinct qualification problems.

## 3. A Typed Graph of Independently Evolving Spaces

Let the society contain spaces V = {S_1, ..., S_n}. Each space has a stable identity, owner, type, version, access policy and independently maintained structural state.

Define a typed comparison graph G_t = (V_t, E_t). An edge e = (a, b, c) identifies two endpoints and a comparison contract c. Multiple contracts may connect the same endpoints, for example financial feasibility and technical compatibility. Thus the practical structure is a typed multigraph, not necessarily a complete graph.

The first MVP uses a star topology: one RS and several SS instances. Generalization to RS–RS, SS–SS and heterogeneous Brain Unit spaces is possible only where an explicit comparison contract establishes meaningful semantics. The labels RS and SS describe roles in a particular task, not permanent rankings of intelligence.

An edge is stored once with a canonical endpoint ordering. Its directional evidence and residuals are stored separately. Reversing the presentation of a pair must not create a duplicate record or imply that directional mappings are inverses.

Edge creation is demand-driven. A task, dependency, partner request or discovered residual may justify a new comparison. Edges without current relevance may be archived rather than continuously recomputed.

## 4. Pairwise Alignment Record (PAR)

A Pairwise Alignment Record is the minimum persistent unit of PSA. It is not merely a similarity score. It records the conditions under which a comparison was made and the intelligence accumulated through that comparison.

A candidate record is:

```
PAR = (identity, endpoints, versions, contract,
       directional_mappings, qualification,
       CCC, residual_a, residual_b, unknowns,
       dependencies, intervention_history,
       method_references, lifecycle, provenance)
```

| Component | Responsibility |
|---|---|
| Identity and endpoints | Stable relationship identity and ownership |
| Versions | Endpoint snapshots and mapping/contract versions |
| Contract | Scope, perspective, metric, tolerance and evidence rules |
| Directional mappings | Qualified translations and known information loss |
| CCC | Common qualified structural objects |
| Directional residuals | Confirmed non-common structures with origin and type |
| Unknowns | Unresolved comparisons, missing evidence and mapping failures |
| Dependencies | Objects and external conditions affecting validity |
| Intervention history | Proposed, authorized, executed and verified actions |
| Method references | Reusable methods and local adaptation evidence |
| Lifecycle | Freshness, suspension, invalidation and retirement |
| Provenance | Evidence sources, responsible units and audit trail |

The record may contain references to private endpoint data rather than copies. A participant can expose a qualified capability assertion without disclosing its complete internal model. The comparison contract specifies what evidence may be shared and what remains local.

## 5. Qualified Two-Ways CCC within a Pair

For a contract c, let X_e and Y_e denote qualified comparable projections of the two endpoint states. In the finite-set MVP, the comparison is exact on a common canonical key universe:

$$C_e = X_e \cap Y_e$$

$$R_{e,a} = X_e \setminus C_e, \qquad R_{e,b} = Y_e \setminus C_e.$$

These equations apply only within the domain for which presence and absence are decidable under the contract. Missing evidence is not evidence of absence. An item with an unqualified mapping is excluded from this decomposition and retained in an unknown or mapping-residual ledger.

For numeric attributes, the contract defines a directional margin, units, tolerance and uncertainty. A residual may be represented by an interval rather than a point. If the interval crosses the decision boundary, the status is UNKNOWN unless additional evidence resolves it.

The two directions retain different intelligence. A requirement present in RS but absent in SS may motivate capability growth, redesign or an intermediate structure. A local constraint present in SS but absent in RS may motivate revision of the rational model. Neither direction determines the intervention target automatically.

## 6. Independent Mapping and Comparison Qualification

Each pair may require a different perspective mapping. An enterprise's definition of certified capacity may differ from a partner's raw compute availability. A common name does not establish equivalence.

Following RIMTE-007, qualification covers semantics, metric, granularity, context and time, evidence, and governance. Directional translations may be lossy or asymmetric. Caller-side mapping, inspired by DSMEI and BUSI, is a candidate responsibility allocation: the initiating Brain Unit proposes a translation against the partner's disclosed profile, and both sides validate the comparison where required.

A pair can reuse a mapping method from another pair, but reuse is weak inheritance, not automatic qualification. The inherited method must be checked against the new endpoints, scope and versions.

Four comparison outcomes are maintained per object: ALIGNED, UNALIGNED, UNKNOWN and NOT_APPLICABLE. Lifecycle states such as STALE or SUSPENDED are separate from these outcomes. A previously confirmed residual that becomes stale cannot participate as current confirmed evidence in group computation.

## 7. Pairwise Lifecycle and Local Intelligence

A candidate lifecycle is:

```
PROPOSED -> QUALIFYING -> ACTIVE
ACTIVE -> STALE -> QUALIFYING
ACTIVE -> SUSPENDED -> QUALIFYING
ACTIVE or SUSPENDED -> RETIRED
```

A record can be ACTIVE while containing some UNKNOWN objects. Active means that the contract and current snapshot are usable within their declared scope, not that all differences are resolved.

Each pair can develop local mapping methods, residual signatures, diagnostic probes, intervention methods and verified outcomes. These are relationship-specific intelligence assets. The record can reference shared registries while preserving local exceptions.

Generation, execution and verification remain separate responsibilities. A proposal to alter an endpoint is not authorization to do so. An independently verified outcome is required before recording a successful intervention. Failed and inconclusive attempts are retained for learning.

## 8. Candidate PSA Algorithm

```text
PSA(task, space_registry, pair_registry, method_registry, budget):
    edges = localize_relevant_pairs(task, space_registry)
    for edge in edges within budget:
        contract = obtain_authorized_comparison_contract(edge, task)
        if contract is unavailable:
            record_blocker(edge); continue
        snapshots = read_versioned_endpoint_snapshots(edge, contract)
        par = load_or_create_record(edge, contract)
        affected = determine_affected_scope(par, snapshots, contract)
        if affected is empty and par is fresh:
            continue
        mappings = localize_and_qualify_mappings(par, affected)
        comparison = qualified_two_ways_CCC(snapshots, mappings, affected)
        par = merge_comparison_with_unaffected_valid_records(par, comparison)
        par = update_directional_residual_trees(par)
        publish_if_versions_match(par, snapshots)
        if active_intervention_requested_and_authorized(task, par):
            proposals = DRDSA_propose(par, method_registry, budget)
            dispatch_only_qualified_and_coordinated_proposals(proposals)
    return fresh_records_and_explicit_blockers(edges)
```

The execution dispatcher must check shared resources and dependencies before committing a local proposal. After execution, independent verification produces endpoint events, which trigger invalidation and recomputation. Publication uses version checks; if an endpoint changes during computation, the affected result is retried or marked stale rather than silently accepted.

The algorithm is a candidate design, not a tested implementation. Scheduling, retries and transaction mechanisms may vary by deployment.

## 9. Incremental Maintenance and Computational Economy

Maintain an inverted dependency index from endpoint objects, mapping versions and contract versions to affected pair records and residual nodes. When an object changes, identify the affected edges and recompute only the qualified scope that depends on it.

For a graph with E edges, full pairwise recomputation costs approximately the sum of the individual mapping and comparison costs. A complete undirected graph has n(n-1)/2 endpoint pairs before multiple contracts are considered. PSA does not eliminate this worst-case quadratic relationship count.

For a changed object with q affected records, the update cost is the dependency lookup plus the sum of local mapping, comparison and tree-maintenance costs for those q records. Under stable mappings, exact hashed keys and bounded tree depth d, changing k keys in a record may require expected O(k) set updates and O(kd) ancestor updates. This excludes mapping inference, method search, execution and verification costs.

The advantage depends on sparsity, locality, stable contracts and index maintenance overhead. Dense dependencies or global mapping changes can require broad invalidation. A fair benchmark must charge storage, index updates and stale-result recovery, not only the fast path.

## 10. Pairwise Alignment Is Not Transitive

Suppose A and B agree on a deployment interface, and B and C agree on a reporting interface. A and C need not share either interface. Even if all comparisons concern the same metric, tolerance-based equivalence may be non-transitive: values 0, 0.8 and 1.6 are adjacent within tolerance 1, but the endpoints are not.

More importantly, bilateral feasibility does not imply simultaneous feasibility. Two pairs may each require six units of a shared resource whose total capacity is ten. Both local checks pass when evaluated independently, but their combined demand of twelve fails.

PSA must therefore distinguish pairwise evidence from higher-order constraints. A coordination layer can reserve shared resources, check conflicting commitments and require requalification before execution. Higher-order alignment residuals are an explicit research extension, not an implicit capability of PSA.

## 11. Bottom-Up MBA Laboratory: Shared Analytics Service

Consider a rational strategy space R and three departmental selection spaces A, B and C. All use the same qualified contract for a synthetic analytics service. The requirements are certified compute, a compatible interface and approved evidence controls. Each token denotes a confirmed Boolean condition, not a raw numeric capacity.

| Pair | Qualified CCC | RS-originating residual | SS-originating residual |
|---|---|---|---|
| R–A | evidence_controls | certified_compute, interface | local_batch_window |
| R–B | interface, evidence_controls | certified_compute | existing_reporting_workflow |
| R–C | evidence_controls | certified_compute, interface | data_residency_constraint |

Assume the listed local constraints are confirmed and absent from the current rational model under a qualified comparison. They are not necessarily obstacles: the existing reporting workflow may provide a reusable method seed.

The three records remain independent. DRDSA may propose an interface adapter for A, a resource intervention for B, and a residency-compatible architecture for C. The strategy space can learn from all three local residuals.

The strict intersection of the RS-originating residual sets is {certified_compute}. The subgroup intersection for A and C additionally contains interface. These are candidates for UA-AND, not proof that the departments share a cause or that one intervention will work everywhere.

Suppose independent compute upgrades cost 7, 6 and 8 units, totaling 21. A shared service costs 10 fixed units plus 2, 3 and 4 units for local adaptation, totaling 19. If group coordination and qualification cost 3 additional units, the shared option costs 22 and is more expensive than independent upgrades. If coordination costs only 1, the total is 20. The break-even coordination cost is 2 units. This example deliberately illustrates that shared residual discovery does not guarantee intervention economy.

The shared service must also pass capacity, residency, authorization and simultaneous demand checks. If those checks fail, retain independent or subgroup solutions. All values are synthetic and no business performance is inferred.

## 12. Interface to ALG-003: Residuals as Group-Level Objects

For a selected group H of pair records, let U_e be the confirmed unaligned keys for a specified direction, residual type and common qualified comparison contract. The strict group operator is:

$$U_H^{AND} = \bigcap_{e \in H} U_e.$$

The group must be nonempty, and all included records must be fresh and eligible. A key is confirmed shared only when every selected pair provides confirmed unaligned evidence for that key. Unknown or non-applicable entries do not count as confirmed residuals. If evidence is missing, the group may retain a separate unresolved candidate instead of asserting absence or presence.

PSA supplies the identity, direction, qualification, freshness and provenance needed for this operation. ALG-003 owns group-level discovery and shared residual qualification. Cause localization and intervention method qualification remain additional responsibilities.

Groups may overlap. A pair can participate in a department group, a resource group and a partner group without duplicating its underlying record. Group membership and contract versions must be tracked explicitly.

## 13. Engineering Representation

The following illustrative JSON is a candidate interface, not a normative schema. The eventual contract is specified in SPEC-007 and group organization in SPEC-008.

```json
{
  "pair_id": "PAR-R-A-analytics",
  "endpoints": [{"id":"R","version":4},{"id":"A","version":9}],
  "contract_id": "analytics-v1",
  "mapping_versions": {"R_to_A":2,"A_to_R":3},
  "lifecycle": "ACTIVE",
  "ccc": ["evidence_controls"],
  "residuals": {
    "R_origin": ["certified_compute","interface"],
    "A_origin": ["local_batch_window"]
  },
  "unknowns": ["peak_concurrent_demand"],
  "dependency_refs": ["R.requirements","A.capacity","A.interface"],
  "intervention_refs": [],
  "method_refs": [],
  "evidence_refs": ["synthetic-lab-snapshot-1"],
  "execution_authorized": false
}
```

Production records require per-object evidence, qualification, timestamps, access rules and invalidation dependencies. The compact example omits those details for readability. A group query must not expose private evidence merely because a pair has contributed a shared residual key.

## 14. Growing Pairwise Intelligence and Brain Unit Societies

PSA provides a structural memory for autonomous cooperation. A Brain Unit can learn which partner understands a perspective, which translation works, which resource constraints recur, and which commitments have been verified. These experiences can become reusable method seeds.

Following MET, method generation, execution and verification are decoupled. Following NCII, evidence from a related relationship can support weak inheritance but cannot replace local qualification. SISL motivates the separation of mapping, dependency indexing and group organization into secondary intelligence structures. FIU provides a candidate organization for mother methods and locally adapted child methods. EFI motivates retention of independent branches and alternatives.

MTE (Minimal Threshold Evolution) concerns the sufficient conditions for a viable cooperative transition. It is not MET (Method Evolution and Transfer). A pair may develop a small qualified pilot before full cooperation is possible. It may also decide that no acceptable intervention exists. A refusal or a legitimate independent preference must not be treated as an error to eliminate.

## 15. Validation Roadmap and Falsifiable Hypotheses

Use synthetic versioned spaces with known ground-truth mappings, residuals, shared resource constraints and controlled update locality. Compare the repository's five planned baselines:

| Group | Baseline |
|---|---|
| G0 | Global Re-Optimization |
| G1 | Independent Pairwise Matching |
| G2 | Dual-Residual Driven Alignment |
| G3 | Pairwise Alignment + Unaligned AND |
| G4 | Growing Alignment Method Learning |

To isolate PSA's contribution, additionally ablate persistent records and dependency indexing while holding comparison and intervention policies constant. Report computation time, memory, stale-result rate, residual precision/recall, unknown coverage, intervention cost, verified outcome quality, reuse and autonomy violations. Use equal budgets and equivalent authorization rules.

- H1: Persistent pairwise records reduce repeated computation under sparse local updates. Refute if total maintenance cost is not lower than recomputation under the declared workload.
- H2: Explicit directional residuals improve diagnosis relative to a single symmetric distance. Refute if diagnosis accuracy and cost do not improve under controlled asymmetry.
- H3: Qualified pair records improve shared residual precision compared with unqualified group matching. Refute if precision does not improve at comparable coverage, or if abstention hides excessive missed residuals.
- H4: Relationship-specific method learning improves later intervention efficiency without reducing verified quality or autonomy. Refute if transfer errors, maintenance overhead or governance violations offset benefits.

Include adversarial cases: non-transitive tolerances, stale mappings, shared resource conflicts, identical residuals with different causes, changing group membership and legitimate refusal. No experiment has yet been executed for this paper.

## 16. Open Residuals and Research Relay

For MBA researchers: model a real organizational coordination problem as a graph of independent spaces. Identify which decisions require bilateral agreement and which require collective feasibility. Estimate coordination overhead and compare independent, subgroup and shared interventions.

For AI engineers: implement versioned pair records, dependency invalidation and four-valued comparison states. Test concurrent updates and group eligibility. Investigate whether learned mapping and intervention dispatch can reduce costs without compromising qualification.

Open research includes dynamic graph construction, privacy-preserving evidence exchange, multi-contract reconciliation, higher-order residuals, adaptive group discovery and learned scheduling. A complete graph is not the default objective; the graph itself may grow through qualified cooperation.

## 17. Conclusion

PSA transforms pairwise comparison from an ephemeral computation into a persistent, independently learnable structural intelligence object. It connects local dual-residual intervention to group-level residual discovery while preserving the autonomy and differences of participating spaces. Its potential advantage is the organization of intelligence at the granularity where evidence, methods and cooperation can actually be qualified.

The central principle is: maintain local alignment intelligence independently, discover reusable intelligence collectively, and qualify every transition in its actual execution context.

## Repository Navigation

- Previous: [RIMTE-012 — Intervention Localization and MTE Qualification](RIMTE-012-Intervention-Localization-and-MTE-Qualification.md)
- Next: [RIMTE-014 — Pairwise Alignment Group Organization](RIMTE-014-Pairwise-Alignment-Group-Organization.md)
- Foundation: [RIMTE-011 — DRDSA](RIMTE-011-Dual-Residual-Driven-Space-Alignment.md)
- Group operator: [RIMTE-015 — Unaligned AND](RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md)
- Planned specifications: [SPEC-007](../specs/SPEC-007-Pairwise-Alignment-Record.md), [SPEC-008](../specs/SPEC-008-Pairwise-Alignment-Group.md)
- Planned laboratory: [EX-003](../examples/EX-003-Multi-Space-Pairwise-Alignment-Lab.md)

*Research status: candidate architecture, formal definitions and synthetic examples. Repository links to later assets are intentional placeholders pending their creation. Cross-repository conceptual references are not empirical validation.*
