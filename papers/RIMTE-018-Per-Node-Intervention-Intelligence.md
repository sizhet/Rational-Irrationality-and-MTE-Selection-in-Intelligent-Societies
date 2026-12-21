# RIMTE-018 — Per-Node Intervention Intelligence

## From Residual Organization to Independently Growing Intervention Method Intelligence

**Research series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed architecture and testable engineering hypotheses; not an empirically validated implementation.

## Abstract

An Unaligned Group Differential Tree (UGDT) organizes common and differential residuals across groups of pairwise space alignments. This paper proposes that each node of such a structure may additionally host independently growing intervention intelligence. Rather than treating a node as a passive container of residuals, we associate it with diagnostic knowledge, candidate intervention methods, applicability envelopes, qualification records, execution references, verification evidence, and method lineage. The resulting architecture separates structural inheritance from method inheritance and method inheritance from execution authority. It supports downward transfer of reusable method seeds, upward abstraction from independently verified child methods, and lateral transfer between related nodes. Minimal Threshold Evolution (MTE) governs entry into feasible intervention paths, while independent verification and evolutionary freedom constrain learning and deployment. A synthetic enterprise laboratory illustrates why common residuals need not have common causes, and why node-local intelligence may remain valuable even when collective execution is infeasible. The paper specifies candidate contracts, algorithms, evaluation criteria, and research relays for implementing this architecture.

**Keywords:** Per-Node Intelligence; UGDT; dual residuals; intervention localization; weak inheritance; MTE; method learning; structural intelligence; BUSI.

![UGDT and node-level intervention organization](../figures/Fig-011-Unaligned-Group-Differential-Tree.png)

*Figure 11 (planned repository asset). Structural organization and intervention intelligence at multiple granularities.*

## 1. Research position

RIMTE-SI introduces three composable algorithms: ALG-001 (Dual-Residual Driven Space Alignment), ALG-002 (Pairwise Space Alignment), and ALG-003 (Unaligned AND). RIMTE-017 organizes the results of the third algorithm into a UGDT. The present paper adds an intelligence-production responsibility to that organization rather than introducing a fourth mandatory core algorithm.

The distinction is important. A structural node answers where a residual is common. An intelligent node may also help answer why it occurs, what interventions are available, under which conditions they can be used, and what has been learned from their outcomes. These responsibilities need not be implemented by one model, process, or agent. A node can delegate work to specialized Brain Units or reference an external method registry. The node is an addressable locus of intelligence, not necessarily a physically autonomous computational process.

The research objective is to turn repeated alignment work into reusable and growing intervention intelligence without suppressing legitimate local differences.

## 2. Structural foundation and invariants

Let G be a nonempty qualified group of Pairwise Alignment Records, and c a fixed comparison contract including direction, residual type, perspective, evidence requirements and version. Let U_i(c) denote confirmed unaligned keys of member i. Define:

```text
C(G,c) = intersection of U_i(c), for i in G
D(H | G,c) = C(H,c) minus C(G,c), for nonempty H subset G
```

Under an unchanged contract, C(G,c) is a subset of C(H,c). Along a strict tree path the union of the root set and edge differences reconstructs the terminal common set. In a DAG, the difference belongs to an edge and is relative to its particular parent. This structural identity does not imply any corresponding identity for intervention methods.

Unknown, not applicable, confirmed aligned and confirmed unaligned remain distinct. A missing observation cannot establish a residual. A changed mapping or comparison contract invalidates the relevant reconstruction assumptions. Evidence must be requalified before a node is reused.

## 3. A candidate node intelligence contract

Define a node intelligence record N as:

```text
N = (I, S, L, E, D, M, Q, X, V, H, B)
```

| Component | Responsibility |
|---|---|
| I | Stable identity, group membership and version |
| S | Structural residual references and comparison contract |
| L | Localization indexes and dispatch interfaces |
| E | Evidence references, provenance and freshness |
| D | Diagnostic hypotheses, discriminating tests and counterexamples |
| M | Candidate methods and applicability envelopes |
| Q | Qualification results, uncertainty and scoring records |
| X | Authorized execution references and resource reservations |
| V | Independent verification records |
| H | Method lineage, transfer history and learning events |
| B | Budget, governance, privacy and autonomy boundaries |

This is a candidate logical contract, not a requirement to duplicate every record at every node. Immutable shared records may be referenced by identifier. Local records must preserve their own scope, provenance and validity conditions. Structural changes and method changes should have separate version histories so that a new method does not silently rewrite the evidence supporting a residual.

## 4. Three independent localization responsibilities

Residual Localization identifies the affected structural objects, direction, scope and comparison perspective. Cause Localization distinguishes competing explanations for the residual. Intervention Method Localization discovers methods capable of modifying relevant state variables.

For example, a common shortage of certified computing capacity can result from hardware scarcity, certification failure, scheduling conflict or incomplete measurement. A node can inherit a diagnostic test for this shortage without inheriting the conclusion that any one cause is present. It can also retrieve a capacity allocation method without receiving authority to allocate capacity.

A diagnostic record should distinguish observed facts, candidate causes, evidence for and against each cause, unresolved alternatives, and proposed discriminating probes. A low-cost probe is itself an intervention with a bounded purpose, authorization and verification requirement. It must not be treated as a harmless operation merely because its expected cost is low.

## 5. Four intervention families at a node

The intervention families introduced in RIMTE-009 remain applicable:

- RSI: Rational Space Intervention, including correction of objectives, models, evidence and omitted constraints.
- SSI: Selection Space Intervention, including growth of capabilities, resources, interfaces and voluntary cooperation.
- CST: Cross-Space Translation, including repair of semantic, metric and contextual mappings.
- ISG: Intermediate Structure Generation, including staged transition methods and new secondary structures.

Residual direction is not a deterministic dispatch rule. An RS-originating residual can reveal a mistaken rational model and therefore justify RSI rather than SSI. An SS-originating residual may reveal valuable local knowledge. The node should localize the cause and target of intervention independently of the direction of the observed difference.

A mapping repair must be recorded separately from substantive capability growth. Otherwise a change in representation can be mistaken for an improvement in realized alignment.

## 6. Per-node method localization and dispatch

A candidate retrieval pipeline uses residual signatures, perspective identifiers, cause hypotheses, context, dependency conditions and prior failure records. It first considers direct retrieval, then weak inheritance, adaptation and new method generation. This ordering is a cost-aware default, not a fixed execution law.

Two-Ways CCC can assist method retrieval. Positive common conditions identify reusable method components. Negative differences identify known incompatibilities and missing prerequisites. Unknown conditions remain unresolved and may trigger probes. A method with a similar name or residual signature does not automatically satisfy the local contract.

Dispatch may target a local method, a parent registry, a related node, a specialized diagnostic Brain Unit or a generative model. Cross-system calling can use DSMEI-style perspective translation and BUSI-style handshaking. The caller must preserve the requested scope, interface requirements and authority boundaries; a returned candidate is not an execution commitment.

## 7. Structural inheritance versus weak method inheritance

Three forms of inheritance must remain separate:

| Inheritance | What transfers | Qualification |
|---|---|---|
| Structural | Common residual keys along a valid containment edge | Exact under the fixed contract |
| Method | Reusable procedure, component or diagnostic seed | Conditional on applicability |
| Evidence | Prior observations and verification records | Contextual; not automatically local proof |

Execution authority is not inherited by any of these mechanisms.

Downward inheritance allows a child node to reuse a parent method core while adapting parameters, dependencies, interfaces and verification requirements. Upward abstraction allows several verified child methods to contribute a new mother method. Lateral transfer allows related nodes to exchange seeds even when they do not share a direct parent.

A mother method may emerge after its children. Its applicability envelope must state both supported contexts and known exclusions. Conflicting child evidence should narrow or branch the envelope rather than be averaged into a misleading universal method. This is a proposed connection to NCII weak inheritance and FIU mother-child organization.

## 8. MTE qualification and scoring

MTE means Minimal Threshold Evolution, not Method Evolution and Transfer (MET). A candidate method must satisfy mandatory entry conditions before execution. For a method h at node n, let g_j(h,n,s) be a measured or otherwise qualified condition and theta_j its required threshold. Where a numerical comparison is meaningful, the margin is:

```text
margin_j = g_j(h,n,s) - theta_j(h,n,s)
```

Mandatory conditions may instead be Boolean or typed predicates. Qualification is PASS only when every required condition is established; FAIL when a required condition is contradicted; UNKNOWN when none is contradicted but evidence remains insufficient. Authorization, safety, resource availability, cooperation dependencies and verifiability are noncompensatory gates.

Only qualified candidates enter comparative scoring. A baseline score may be expected qualified benefit divided by normalized cost plus risk penalty and a positive stabilizer. A multi-perspective Scoring Tree with Uncertainty is preferable when benefits and costs cannot responsibly be reduced to one scalar. Record intervals, evidence quality, dependencies and the decision rule. Do not infer calibrated probabilities from unsupported confidence labels.

MTE entry is not global optimality. A qualified pilot may be useful even when full deployment is infeasible. Each subsequent stage must be requalified, including cumulative costs, threshold debt and exit options.

## 9. Generation, execution and verification

Method generation proposes a candidate and its predicted effects. Execution applies an authorized, qualified method within a declared scope. Verification independently evaluates the resulting state against a frozen comparison contract and expected outcome.

These roles can be implemented by separate services or Brain Units. Logical separation is required even in a single-process MVP. A method generator cannot promote its own prediction to verified evidence. Execution success does not imply that the residual was resolved, and resolution of one residual does not establish overall benefit.

Verification should distinguish substantive growth, mapping improvement, evidence discovery, qualification change, retirement and scope change. It should also detect newly introduced residuals, resource conflicts and costs transferred to other participants. Rollback or compensation may be necessary; irreversible interventions require stronger prior qualification rather than a fictional rollback promise.

## 10. Candidate node-level algorithm

```text
NODE_INTERVENTION(node_id, trigger, budget):
    snapshot = load_versioned_node(node_id)
    affected = localize_affected_objects(snapshot, trigger)
    if not comparison_contract_valid(snapshot, affected):
        return request_mapping_or_evidence_requalification()

    residuals = confirmed_residuals(snapshot, affected)
    hypotheses = diagnose(residuals, snapshot.evidence)
    candidates = retrieve_local_methods(hypotheses)
    candidates += weak_inheritance_seeds(snapshot, hypotheses)
    candidates += bounded_adaptation_or_generation(hypotheses, budget)

    for h in deduplicate(candidates):
        result = qualify(h, snapshot, current_dependencies())
        record_qualification(h, result)
        if result == UNKNOWN:
            propose_bounded_authorized_probe(h)
        if result == PASS:
            score_with_uncertainty(h)

    plan = select_qualified_plan_or_defer()
    if plan is absent:
        return preserve_residual_and_candidates()
    if not revalidate_versions_authority_and_resources(plan):
        return retry_or_defer()

    outcome = authorized_execute(plan)
    evidence = independent_verify(outcome, snapshot.contract)
    append_learning_event(plan, outcome, evidence)
    invalidate_and_refresh_affected_dependencies(evidence)
    publish_permitted_method_seeds_and_counterexamples(evidence)
    return evidence
```

The algorithm may terminate without an intervention. Repeated failure, insufficient evidence, budget exhaustion, legitimate disagreement or unavailable authority are valid stopping conditions. A scheduler must bound recursive dispatch, retries and candidate proliferation. Concurrent execution requires reservation or another suitable coordination mechanism to prevent stale qualifications from authorizing conflicting operations.

## 11. Bottom-up MBA laboratory

Consider four departments A, B, C and D sharing an enterprise strategy space. Their qualified common residual is certified computing capacity. Subgroup AC additionally lacks a compatible interface; subgroup BD lacks evidence controls. The root node hosts a reusable diagnostic procedure, while subgroup and leaf nodes host more specific methods.

| Department | Capacity diagnosis | Candidate intervention |
|---|---|---|
| A | Hardware shortage, confirmed | Allocate capacity |
| B | Certification failure, confirmed | Repair certification workflow |
| C | Hardware shortage, confirmed | Allocate capacity |
| D | Cause unknown | Bounded diagnostic probe |

Suppose separate allocations for A and C cost 8 units each. A shared allocation costs 12 plus 1 unit of local adaptation for each department. If coordination costs 1 unit, the shared plan costs 15 versus 16, conditional on equivalent verified service. If coordination costs 3, the shared plan costs 17 and loses its cost advantage. These are illustrative assumptions, not observations.

Now suppose A requires 6 capacity units and C requires 5, while the proposed shared service provides 10. Each local demand fits independently, but concurrent execution fails by 1 unit. The subgroup node must retain the collective feasibility residual even if both pairwise qualifications passed. A staged allocation might be considered only if service timing permits and both departments authorize it.

B should not inherit the capacity allocation method merely because its residual key matches. D should not be assigned either method until its cause and prerequisites are sufficiently qualified. The root diagnostic method can still be shared by all four. This illustrates the separation of knowledge sharing, method sharing and execution sharing.

## 12. Incremental maintenance and computational economy

A practical implementation indexes residual keys to nodes, methods to applicability conditions, and dependencies to qualification records. When a local observation changes, the index identifies affected records. Unaffected evidence and method cores remain reusable. A change in shared capacity, however, can invalidate several otherwise unchanged nodes.

Let k be the number of changed indexed entries, a the number of affected dependency references, and q the actual cost of requalification and verification. Under ordinary hash assumptions, index lookup and traversal may cost O(k+a), with total work O(k+a+q) for this simplified maintenance stage. This excludes expensive mapping, method generation, execution and graph-wide consistency checks. Dense dependencies or global contract changes can eliminate the incremental advantage.

The relevant economic comparison includes storage, index maintenance, diagnosis, coordination, execution and verification. Node-local computation is not automatically cheaper than a global approach. Its proposed advantage is strongest when changes are localized and validated intelligence is repeatedly reused.

## 13. Engineering representation

The following illustrative JSON record is a logical example, not a finalized schema:

```json
{
  "node_id": "UGDT-AC",
  "version": 3,
  "members": ["PAR-A", "PAR-C"],
  "contract_ref": "compute-contract-v1",
  "parent_edges": ["ABCD-to-AC"],
  "residual_refs": ["certified-compute", "compatible-interface"],
  "diagnosis_refs": ["hardware-shortage-A", "hardware-shortage-C"],
  "method_candidates": [
    {
      "method_id": "shared-capacity-v1",
      "lineage_ref": "capacity-allocation-mother-v1",
      "local_qualification": "PASS",
      "collective_qualification": "FAIL",
      "blocking_condition": "concurrent-demand-11-exceeds-capacity-10",
      "execution_authorized": false
    }
  ],
  "verification_refs": [],
  "learning_status": "proposed"
}
```

A production record needs per-member qualification, timestamps, evidence provenance, resource reservation identifiers, access controls and explicit contract versions. It should reference rather than expose sensitive evidence when cross-node sharing is not authorized.

## 14. Growing method intelligence and controlled proliferation

A node learns not merely which method succeeded but under which conditions it succeeded, which alternatives failed, which probes discriminated causes, and which changes enabled qualification. The resulting learning event can become a reusable method seed.

Candidate lifecycle states include proposed, locally verified, transfer candidate and retired. Transfer candidates require new local qualification. Promotion of a mother method requires independent evidence across its claimed applicability envelope; a single successful child does not establish generality. Negative results and uncertainty should remain available to prevent repeated unsuccessful exploration.

Proliferation should be controlled through novelty, expected reuse, evidence quality, maintenance cost and diversity criteria. Deduplication must not erase meaningful contextual differences. Independent branches should remain available when their value is uncertain or when participants legitimately choose different goals. A node with no current residual can retain useful historical methods subject to retention and freshness policies.

## 15. Evolutionary freedom and governance

The purpose of node intelligence is not to compel every participant to conform to a parent method. A reduction in measured residuals obtained by suppressing dissent, hiding evidence or narrowing the comparison scope is not qualified growth. Participants must retain appropriate refusal, exit, appeal and alternative-method rights.

Shared registries need explicit rules for evidence access, contribution, attribution, withdrawal and method retirement. A node can learn from a refusal without treating refusal as a defect to be eliminated. Threshold debt must be recorded when current feasibility is obtained by deferring or transferring costs and risks.

This architecture connects to BUSI through autonomous cooperation, to SISL through secondary-structure responsibility, to NCII through weak inheritance, to FIU through mother-child method organization, to MET through method learning, and to EFI through open-ended evolution. These are proposed research interfaces, not claims of implemented integration.

## 16. MVP validation and falsification

Use the canonical RIMTE-SI benchmark ladder: G0 global re-optimization; G1 independent pairwise matching; G2 dual-residual driven alignment; G3 pairwise alignment plus Unaligned AND; G4 growing alignment method learning. Within G4, ablate node-local storage, downward inheritance, upward abstraction and negative-evidence reuse separately. Keep task streams, initial knowledge, resource budgets and verification rules comparable.

| Hypothesis | Test | Potential falsifier |
|---|---|---|
| H1: Node-local intelligence reduces repeated diagnostic work | Repeated residual tasks with controlled context shifts | Maintenance and requalification erase savings |
| H2: Weak inheritance improves method discovery | Compare retrieval with and without qualified parent seeds | Increased false transfers or no time advantage |
| H3: Upward abstraction improves transfer | Hold out new contexts from mother-method construction | No improvement over independent local methods |
| H4: Multi-granularity organization preserves autonomy while improving realized alignment | Measure verified benefit, refusal handling and collective feasibility | Apparent gains depend on coercion, hidden costs or resource conflicts |

Report alignment quality under a fixed contract, unknown coverage, computational cost, intervention cost, verified reuse, false transfer rate, collective feasibility, threshold debt and learning efficiency. Track autonomy violations and preserved alternatives separately from aggregate scores. Use adversarial cases involving common residuals with different causes, stale mappings, overlapping groups, conflicting resource reservations and failed verification. No benchmark results are claimed here.

## 17. Open research relay and conclusion

The first MVP can implement a strict UGDT with explicit node contracts, deterministic retrieval, typed qualification predicates and an append-only learning log. Later relays may introduce learned dispatch, multi-perspective DAGs, uncertainty-aware scoring, cross-system calling and offline mother-method abstraction. The MBA relay can study which responsibilities should be shared across departments and which should remain local. The AI engineering relay can implement and ablate the same organization on synthetic Brain Unit societies.

The central proposition is that a differential tree can organize not only differences but also the intelligence needed to act on those differences. Structural commonality provides an address for reuse; qualification establishes whether reuse is justified; independent verification supplies evidence for further learning. None substitutes for the others.

> Preserve the common structure, learn at the node where the difference matters, and share only the intelligence that has earned its transfer qualification.

### Repository navigation

- Previous: [RIMTE-017 — Unaligned Group Differential Trees](RIMTE-017-Unaligned-Group-Differential-Trees.md)
- Next: [RIMTE-019 — Growing Alignment Method Learning](RIMTE-019-Growing-Alignment-Method-Learning.md)
- Related planned specifications: SPEC-005 (Intervention Method and Execution Contract), SPEC-006 (MTE Qualification and Intervention Scoring), SPEC-010 (Shared Residual and Method Qualification), SPEC-011 (Unaligned Group Differential Tree), SPEC-012 (Growing Alignment Learning Loop).
- Related planned extensions: EXT-005 (Weak Inheritance of Intervention Methods), EXT-006 (Offline Learning and Online Alignment), EXT-007 (Multi-Perspective Scoring with Uncertainty).

All cross-repository relationships and implementation contracts in this paper are research proposals. The laboratory uses synthetic values; no implementation, empirical benchmark or external literature verification was performed for this paper.
