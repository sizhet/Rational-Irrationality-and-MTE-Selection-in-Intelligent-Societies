# RIMTE-012 — Intervention Localization and MTE Qualification

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
*From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence*

Version: v0.1.0 | Part C — Three-Level Structural Alignment Algorithms  
Status: Proposed research and engineering design; not empirically validated.

## Abstract

Dual-Residual Driven Space Alignment (DRDSA) identifies qualified differences between Rational Space (RS) and Selection Space (SS). Identifying a difference, however, does not establish its cause, reveal an effective intervention, or authorize execution. This paper separates intervention method localization, Minimal Threshold Evolution (MTE) qualification, and comparative scoring into independently learnable intelligence responsibilities. It proposes directional residual signatures, differential-tree dispatch, weak method inheritance, diagnostic probes, hard qualification gates, uncertainty-aware scoring, and growing transition paths. These components support local computation while retaining the ability to discover new methods and intermediate structures. A synthetic enterprise laboratory illustrates how an initially infeasible deployment can become feasible through a sequence of independently qualified interventions. The central research hypothesis is that learning how to create feasible transitions can be more valuable than repeatedly selecting among fixed feasible alternatives. No empirical superiority is claimed.

**Keywords:** intervention localization, MTE, differential tree, method learning, Scoring Tree with Uncertainty, dual-space alignment, evolutionary freedom.

## 1. From residual discovery to actionable intelligence

RIMTE-011 establishes ALG-001 (DRDSA). Its output is not merely a distance between two spaces, but an organized collection of qualified commonalities, directional residuals, unknowns, and candidate opportunities for intervention. The present paper develops the decision machinery between residual discovery and execution.

Three questions must remain separate:

1. Where is the residual, and what might explain it?
2. Which intervention methods could address it?
3. Which of those methods are sufficiently qualified, and which are preferable under current conditions?

A residual is not a diagnosis. A diagnosis is not a method. A method proposal is not an execution authorization. Conflating these objects creates false confidence and encourages interventions that reduce measured differences without producing useful intelligence.

MTE means **Minimal Threshold Evolution**, not Method Evolution and Transfer (MET). MTE concerns entry into viable evolution; MET concerns the learning and transfer of methods. Their interaction is important, but their responsibilities are distinct.

## 2. Structural inputs and outputs

The localization unit consumes a versioned residual record, a qualified comparison contract, the relevant RS and SS projections, dependency information, and a method registry. The qualification unit additionally consumes the current resource ledger, authorization policy, execution context, and evidence requirements.

A residual signature can be represented as

`sig(r) = (direction, type, perspective, magnitude, context, evidence, dependencies, versions)`.

Direction identifies the originating projection, not the target of intervention. A rational-side residual may be resolved by revising an unrealistic rational model, growing selection-side capacity, improving translation, or generating an intermediate structure.

The output is a set of method proposals with applicability conditions, qualification records, predicted effects, uncertainty, and execution contracts. An empty qualified set is a legitimate result. The system must not manufacture permission merely because a residual persists.

## 3. Three localization responsibilities

**Residual localization** identifies affected structural objects and the scope of a discrepancy. **Cause localization** identifies plausible explanations, including multiple interacting causes. **Intervention method localization** retrieves or generates methods that could alter the relevant conditions.

For example, an apparent lack of certified computing capacity may arise from insufficient hardware, an unrecognized certification record, an incompatible measurement period, or a prohibition on external processing. Each cause implies different interventions. A purchase recommendation is premature until these distinctions have been investigated.

Cause hypotheses should be represented with supporting and opposing evidence, rather than silently replacing the residual with a single explanation. A method may be useful across several hypotheses, but that robustness must be established separately.

## 4. Differential-tree dispatch and per-node intelligence

Directional residual differential trees provide a candidate organization for localization. A root separates RS-originating and SS-originating residuals; subsequent nodes partition by qualified type, perspective, context, or dependency. Mapping and evidence residuals retain separate responsibilities.

Each node may maintain:

- applicability predicates and exclusion predicates;
- references to reusable intervention methods;
- evidence from previous successes, failures, and inconclusive trials;
- estimated search and execution costs;
- child dispatch rules and escalation paths.

The tree is an index and intelligence carrier, not a proof of causality. Overlapping residual categories may require multiple indexes or a dependency graph. A candidate excluded by one node must not be globally excluded unless the exclusion predicate is valid across all relevant contexts.

Per-node intervention intelligence can grow independently. A specialized interface node can learn translation methods while a resource node learns scheduling or allocation methods. The parent node can inherit useful abstractions without inheriting every local assumption.

## 5. Retrieval, weak inheritance, adaptation, and generation

A practical localization policy uses four progressively more expensive operations:

1. Retrieve a previously qualified method under a matching contract.
2. Retrieve a weakly inherited method from a related node or context.
3. Adapt a method by changing parameters, interfaces, dependencies, or execution order.
4. Generate a new method or intermediate structure when existing candidates are insufficient.

This order is a default computational policy, not a mandatory sequence. A known unsafe method is excluded immediately; a novel urgent problem may require generation before retrieval is exhausted.

Weak inheritance transfers a method seed and its evidence lineage, not its qualification. A child method must be requalified against the destination context. Negative evidence should travel with positive evidence, especially when a method failed under a condition that also exists in the destination.

The four intervention families remain RSI (Rational Space Intervention), SSI (Selection Space Intervention), CST (Cross-Space Translation), and ISG (Intermediate Structure Generation). A composite method may invoke several families in a controlled order.

## 6. Two-Ways CCC as a method-search filter

Two-Ways CCC can support both positive localization and negative exclusion. Positive commonality identifies reusable preconditions, interfaces, and evidence. Negative comparison identifies missing prerequisites, incompatible constraints, and known failure conditions.

For a method `h`, let `P(h)` be its required conditions and `K(s)` the qualified known conditions of state `s`. Their intersection provides evidence of applicability; the difference `P(h) \\ K(s)` identifies unresolved prerequisites. A missing prerequisite is not automatically false: it may be unknown.

The method registry therefore distinguishes confirmed satisfaction, confirmed violation, unknown, and not applicable. Only a qualified contradiction can justify definitive exclusion. Unknown conditions may justify a probe or deferment.

This approach may reduce repeated search, but its value depends on the quality of the indexing predicates and comparison contracts. Incorrect negative filters can eliminate useful novel methods.

## 7. Diagnostic probes and information economy

When cause or applicability is uncertain, a low-cost probe may be preferable to immediate intervention. Examples include checking a certification record, testing a read-only adapter in a sandbox, or requesting an authorized resource estimate.

A probe is itself a method with an execution contract, cost, risk, and verification requirement. It cannot bypass consent or access restrictions simply because it is described as diagnostic.

A candidate information-value criterion is

`VOI(p) = E[max_a EU(a | outcome(p))] - max_a EU(a) - Cost(p)`.

This is a decision-theoretic baseline, not a requirement to assign precise probabilities where evidence is insufficient. Interval estimates, scenario analysis, and qualitative uncertainty may be more appropriate. Probe selection should also account for delay and the possibility that measurement changes the system.

## 8. MTE qualification as a hard gate

Let `s` denote the current state, `h` a candidate intervention, and `C` a proposed cooperating coalition. For each applicable threshold perspective `k`, define a signed margin

`d_k(h,C,s) = g_k(h,C,s) - theta_k(h,C,s)`.

The orientation of each metric must be normalized so that nonnegative margins satisfy the threshold. For upper-bound constraints, reverse the subtraction. Threshold residuals are `max(0,-d_k)` when the margin is known.

A candidate is qualified only when all required conditions are established:

- semantic and evidence qualification;
- sufficient capability, resources, and dependencies;
- authorization and applicable governance constraints;
- safety and acceptable risk limits;
- execution and verification readiness.

The output is PASS, FAIL, or UNKNOWN, with reasons and evidence references. UNKNOWN does not pass. Non-applicable conditions are explicitly excluded from the conjunction. For interval margins, a conservative MVP passes when the lower bound is nonnegative, fails when the upper bound is negative, and otherwise returns UNKNOWN.

MTE qualification does not mean that every participant must agree. It requires a sufficient authorized coalition and satisfaction of applicable rights and dependencies. Voluntary acceptance must be distinguished from compelled compliance.

## 9. Minimal threshold is not minimal change

A small intervention can be insufficient to cross an entry threshold. A larger structural change can be the lowest-cost viable route. Conversely, an expensive comprehensive transformation may be unnecessary when a narrow adapter or local pilot suffices.

MTE therefore seeks sufficient entry conditions under a specified context, rather than a universal smallest mutation. Minimality is relative to an explicit ordering: cost, effort, coalition size, risk, or another qualified perspective. These orderings may disagree.

A minimal sufficient coalition is inclusion-minimal when removing any member makes it insufficient. It need not be the smallest-cardinality or cheapest coalition. Searching for the globally cheapest feasible coalition may be combinatorial; the MVP may use bounded search and report its limits.

## 10. Scoring Tree with Uncertainty

Qualification and scoring are separate. A high expected benefit cannot compensate for a failed authorization or safety gate.

Among qualified candidates, a scoring tree can organize expected substantive alignment gain, future capability growth, cost, delay, risk, reversibility, reuse potential, and uncertainty. Each leaf records units, normalization, evidence, and confidence. Parent nodes aggregate only compatible quantities using declared rules.

A simple baseline is

`Score(h) = E[Delta Q(h)] / (Cost(h) + lambda Risk(h) + epsilon)`.

Here cost and risk must be expressed on a compatible normalized scale; epsilon is positive. This ratio is not suitable for every decision, particularly when costs approach zero or gains are negative. A constrained multi-objective ranking or Pareto comparison is often preferable.

For a weighted additive MVP, use normalized utility intervals and nonnegative weights summing to one. If score intervals overlap, preserve the ambiguity or request more evidence rather than pretending that the ranking is exact. Correlated leaf uncertainties must not be treated as independent without justification.

The scoring tree should retain the right to select no intervention. Persistent legitimate disagreement is not automatically a defect.

## 11. Growing transition paths

![MTE qualification and growing intervention paths — planned figure](../figures/Fig-007-MTE-Qualification-and-Growing-Intervention-Paths.png)

A desired method may be infeasible in the current state but reachable through intermediate states. Represent a transition path as

`s0 --h1--> s1 --h2--> ... --hL--> sL`.

Every edge must be qualified against the state in which it is executed. Future qualification is conditional, not guaranteed by a successful first step. After each verified transition, update the state and replan as necessary.

Intermediate structures can include adapters, pilot environments, shared services, revised cooperation contracts, or temporary resource arrangements. They are candidate secondary intelligence structures in the SISL sense: they assume a specific responsibility that the primary structure cannot currently fulfill efficiently.

Path selection must consider cumulative cost, dependencies, irreversible commitments, and threshold debt. A cheap first step may create a costly lock-in. A path should retain exit options where practical and expose deferred obligations explicitly.

## 12. Candidate algorithm

```text
LOCALIZE_AND_QUALIFY(residual, snapshot, registry, policy, budget):
    verify_comparison_contract(residual, snapshot)
    if residual.status != UNALIGNED:
        return diagnostic_or_no_action(residual)
    nodes = locate_relevant_nodes(residual.signature)
    hypotheses = diagnose(nodes, residual, snapshot)
    candidates = retrieve_and_weakly_inherit(nodes, hypotheses, registry)
    candidates += bounded_adaptation_and_generation(hypotheses, budget)
    results = []
    for h in candidates:
        if qualified_exclusion(h, snapshot):
            record_exclusion(h)
            continue
        q = qualify(h, snapshot, policy)
        if q == UNKNOWN:
            propose_authorized_probe_or_defer(h)
        if q == PASS:
            results.append(score_with_uncertainty(h, snapshot))
        record_qualification(h, q)
    return rank_or_preserve_ambiguity(results), diagnostic_records

EXECUTE_SELECTED(h, snapshot):
    recheck_versions_resources_and_authorization(h)
    execute_under_contract(h)
    outcome = independently_verify(h)
    update_affected_spaces_and_residuals(outcome)
    record_method_lineage_and_evidence(h, outcome)
```

Execution is deliberately outside localization. A proposal unit cannot grant itself execution rights. A verification unit must be sufficiently independent of the proposal and execution units to detect failure and unintended effects.

## 13. Bottom-up MBA laboratory: a shared analytics service

Consider a synthetic enterprise with three departments. RS proposes a shared analytics service requiring 80 certified capacity units and a validated interface. Department A has 50 certified units and a compatible interface; B has 80 units but lacks interface validation; C has 50 units and a data-residency restriction. All numbers are illustrative.

The direct deployment is infeasible for each department for different reasons. The shared capacity residual of A and C does not imply that a common external hosting method is permissible for both.

For A, compare three candidate paths under a budget of 12 cost units:

| Candidate | Cost | Capacity after action | Qualification |
|---|---:|---:|---|
| Direct purchase | 15 | 80 | FAIL: budget |
| Uncertified shared capacity | 4 | 80 nominal | FAIL: certification |
| Certified pilot allocation | 5 | 65 | PASS for pilot only |
| Expansion after verified pilot | 6 | 80 | Conditional on pilot and renewed authorization |

Assume the pilot has its own approved threshold of 60 units. Its margin is `65 - 60 = 5`. The full deployment margin after the pilot is still `65 - 80 = -15`. The pilot is not evidence that full deployment is already qualified.

If the pilot succeeds and the expansion is authorized, total cost is 11 units and final capacity is 80. If the pilot fails, the expansion is deferred. A synthetic failure scenario should include recovery costs and any stranded resources; the example does not establish that this path is economically superior in real enterprises.

For B, the method localization unit dispatches to interface validation rather than capacity acquisition. For C, it first qualifies local processing and residency constraints. A reusable capacity-planning mother method may be inherited by A and C, but their child execution methods differ.

This laboratory demonstrates the distinction between shared residual, shared cause, and shared intervention method, anticipating ALG-003.

## 14. Engineering record and interfaces

```json
{
  "method_id": "IM-CAPACITY-PILOT-001",
  "version": "0.1.0",
  "family": "ISG",
  "residual_refs": ["R-A-CERTIFIED-CAPACITY"],
  "target_space": "SS-A",
  "snapshot_version": "A-17",
  "parent_method_id": null,
  "qualification": {
    "status": "PASS",
    "scope": "pilot_only",
    "capacity_margin": 5,
    "budget_margin": 7,
    "authorization_ref": "SYNTHETIC-AUTH-01"
  },
  "predicted_effect": {"capacity_units": 15},
  "verification": {"metric": "certified_capacity", "minimum": 60},
  "execution_status": "NOT_EXECUTED",
  "follow_on_status": "CONDITIONAL",
  "evidence_status": "SYNTHETIC_EXAMPLE"
}
```

The example is a candidate record, not a normative schema. SPEC-005 and SPEC-006 will refine the contract. In a production system, qualification must include explicit evidence for all required gates, expiry, resource reservations, and rollback or compensation conditions. A stale snapshot invalidates dependent qualifications.

ALG-002 maintains independent pairwise records and invokes this unit locally. ALG-003 discovers qualified common residuals across pairs and may call shared localization before dispatching locally adapted methods. Group-level qualification cannot substitute for local execution qualification. Shared resource conflicts require additional cross-pair checks.

## 15. Computational economy and limitations

With a balanced index, localization may visit a small number of nodes rather than scan an entire registry. A candidate bound is `O(d + c q)`, where `d` is the number of visited index nodes, `c` the retrieved candidate count, and `q` the average qualification cost. This excludes mapping, diagnosis, generation, and execution. Overlapping branches, dense dependencies, or weak indexing can make the search approach a full scan.

Path search may grow exponentially with depth under unrestricted branching. The MVP should use bounded depth, explicit budgets, dominance pruning only under qualified comparable states, and replanning after each verified step. Report search truncation rather than claiming global optimality.

Offline learning can improve dispatch and candidate ranking; online computation remains responsible for current qualification. Learned scores cannot replace hard constraints. Incremental maintenance requires dependency tracking and invalidation when mapping, evidence, or authorization changes.

## 16. Growing intervention intelligence

Each trial produces a learning record linking residual signature, causal hypotheses, method lineage, context, qualification, execution, and verified outcomes. Failures and inconclusive outcomes are first-class records. A successful result under one context provides weak evidence for another, not automatic transferability.

Method generation, execution, and verification can evolve separately. A mother method may encode a reusable transition pattern; child methods specialize it for local contexts. Controlled mutation and comparative trials may improve method applicability. Registry growth must be governed by evidence quality, deduplication, retirement, and bounded proliferation.

This architecture connects NCII weak inheritance, FIU method composition, MET method evolution and transfer, SISL secondary structures, and EFI evolutionary freedom. In a BUSI society, professional Brain Units may provide localization, qualification, or verification services through explicit cooperation contracts without centralizing all intelligence.

## 17. Validation plan and falsifiable hypotheses

Use the repository-wide G0–G4 benchmark progression: global re-optimization; independent pairwise matching; DRDSA; pairwise alignment with Unaligned AND; growing alignment method learning. Within G2–G4, ablate differential-tree dispatch, weak inheritance, diagnostic probes, and uncertainty-aware scoring independently.

Measure realized qualified alignment gain, candidate evaluations, computation and intervention cost, time to first viable transition, false qualification rate, missed useful methods, reuse success, cumulative threshold debt, and preservation of legitimate alternatives. Use matched initial states, fixed budgets, repeated seeds, and held-out contexts. Count failed and deferred interventions, not just successful ones.

- H12-1: residual-indexed localization reduces candidate evaluations without materially reducing useful-method recall. Refute with high miss rates or overhead exceeding scan savings.
- H12-2: separating qualification from scoring reduces unsafe or infeasible execution proposals compared with a compensatory score alone. Refute if no meaningful improvement appears under matched policies and budgets.
- H12-3: qualified intermediate paths increase realized feasible value under heterogeneous thresholds. Refute when transition overhead, delay, or lock-in outweighs benefits.
- H12-4: weak inheritance with local requalification improves held-out method reuse efficiency without increasing false qualification. Refute when transfer errors or maintenance costs dominate.

These are hypotheses, not reported results. Include adversarial cases involving mapping errors, correlated uncertainties, changing authorization, shared-resource conflicts, and apparently common residuals with distinct causes.

## 18. Research relay and conclusion

MBA researchers can investigate how real organizations identify sufficient cooperation conditions, evaluate staged investments, and distinguish genuine capability growth from compliance. AI engineers can implement versioned residual indexes, method contracts, qualification gates, and reproducible transition-path experiments. Joint work should compare the architecture with constraint programming, case-based reasoning, planning, and organizational learning rather than presume novelty or superiority over these fields.

The central contribution proposed here is a separation of intelligence responsibilities that makes intervention localization and MTE qualification independently learnable. The goal is not to force RS and SS into agreement, but to discover qualified methods through which both can grow while retaining legitimate differences and evolutionary freedom.

**Navigation:** [Previous — RIMTE-011](RIMTE-011-Dual-Residual-Driven-Space-Alignment.md) · [Next — RIMTE-013](RIMTE-013-Pairwise-Space-Alignment.md)

**Planned companion specifications:** [SPEC-005](../specs/SPEC-005-Intervention-Method-and-Execution-Contract.md), [SPEC-006](../specs/SPEC-006-MTE-Qualification-and-Intervention-Scoring.md).

**Planned laboratory:** [EX-002](../examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md).

All forward references and the figure are planned repository assets. The models, pseudocode, and numerical examples are proposed designs; no implementation or empirical benchmark has been performed for this paper.
