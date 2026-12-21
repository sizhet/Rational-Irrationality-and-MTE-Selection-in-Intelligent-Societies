# SPEC-004 — Dual-Residual Driven Alignment Algorithm

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Algorithm:** ALG-001 — Dual-Residual Driven Space Alignment (DRDSA)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and normative scope

DRDSA is a candidate computational primitive for bringing independently evolving Rational Spaces (RS) and Selection Spaces (SS) into qualified, mutually beneficial alignment. It does not presume that either space is correct, complete, or entitled to control the other. It localizes directional differences, investigates their causes, discovers intervention methods, qualifies feasible transitions, and learns from independently verified outcomes.

MTE means **Minimal Threshold Evolution**, not Method Evolution and Transfer (MET). MTE qualification concerns viable evolutionary entry conditions; MET supplies complementary method-generation, execution, and verification responsibilities.

MUST, SHOULD, and MAY express requirements, recommendations, and optional extensions within this proposed specification. They do not assert that an implementation already conforms.

The initial MVP MUST support finite typed objects, qualified exact-set comparisons, and bounded scalar or interval comparisons. Approximate geometry, learned mappings, probabilistic inference, and multi-party negotiation are extensions, not mandatory dependencies.

**Dependencies:** [SPEC-001](SPEC-001-Dual-Space-Representation.md), [SPEC-002](SPEC-002-Perspective-Mapping-and-Qualification.md), [SPEC-003](SPEC-003-CCC-and-Dual-Residual-Representation.md).

**Research basis:** [RIMTE-011](../papers/RIMTE-011-Dual-Residual-Driven-Space-Alignment.md), [RIMTE-012](../papers/RIMTE-012-Intervention-Localization-and-MTE-Qualification.md).

Planned architecture figure: [Fig-006](../figures/Fig-006-Dual-Residual-Driven-Space-Alignment.png). The figure is a repository reference, not an assertion of completed implementation.

## 2. Algorithm boundary and responsibilities

DRDSA MUST distinguish the following responsibilities:

| Responsibility | Output |
|---|---|
| Representation | Versioned RS and SS snapshots |
| Mapping qualification | Comparable projections and qualification evidence |
| Two-Ways CCC | Qualified commonality and directional residuals |
| Residual localization | Addressable affected structural objects |
| Cause localization | Supported hypotheses, alternatives, and unknowns |
| Method localization | Candidate interventions with applicability envelopes |
| MTE qualification | Hard-gate decisions and threshold margins |
| Selection | Ranked qualified alternatives or explicit deferral |
| Execution | Authorized bounded transition and execution receipt |
| Verification | Independent outcome and counterexample record |
| Learning | Versioned method experience and dependency updates |

A single software service MAY implement multiple responsibilities. Logical separation MUST remain observable through distinct records and decision boundaries. In particular, the component proposing a method MUST NOT treat its own proposal as independent verification or execution authorization.

The algorithm is composable with PSA (ALG-002) and UA-AND (ALG-003). A single-pair invocation does not require a group. A group-discovered residual MAY trigger a local DRDSA invocation, but group membership alone confers no authority.

## 3. Input, output, and state

A request MUST identify two space snapshots, their role orientation, a comparison contract, the caller, permitted purposes, a budget, and a termination policy. Snapshot references MUST include stable identities and immutable versions. A comparison contract MUST identify perspective, scope, units, predicate, tolerance, evidence requirements, and disclosure rules.

The logical state is:

`Z_t = (RS_t, SS_t, C_t, L_t, J_t)`

Here C is qualified CCC, L is mapping intelligence, and J is intervention intelligence. This C is not the constraint component of RS. Each may evolve independently. Directional residuals and their provenance are derived records associated with the state.

An invocation MUST return a result even when no intervention is qualified. Required output fields include run identity, input versions, mapping status, CCC and residual references, diagnosis records, candidate decisions, budget usage, termination reason, and dependency references. If execution occurred, include authorization, execution receipt, verification status, resulting versions, and learning event references.

Suggested run states: `CREATED`, `COMPARING`, `LOCALIZING`, `QUALIFYING`, `AWAITING_AUTHORIZATION`, `EXECUTING`, `VERIFYING`, `UPDATING`, `COMPLETED`, `DEFERRED`, `STALE`, `FAILED`. These describe run progress, not the truth of a residual. A completed run may contain unresolved residuals.

## 4. Qualified comparison and directional residuals

DRDSA MUST use SPEC-002 qualification before comparing projections. For a closed, qualified exact-membership contract, let X and Y denote canonical RS and SS sets. Then:

```
C = X intersect Y
R_RS = X minus Y
R_SS = Y minus X
```

The equalities reconstruct X and Y only under the specified determinate set contract. Missing, withheld, stale, or ambiguous evidence MUST NOT be treated as confirmed absence. Mutual absence is not positive CCC. Under asymmetric requirement-capability predicates, surplus capability may be an SS-originating residual without being a task failure.

The comparison MUST distinguish substantive, mapping, and evidence residuals. Only confirmed substantive unalignment is eligible for strict UA-AND under a qualified group contract. Mapping and evidence residuals may trigger their own interventions.

For a qualified capacity interval [l,u], requirement r and permitted shortfall tolerance tau, define effective threshold t = r - tau. If l >= t, the capacity predicate is ALIGNED; if u < t, it is UNALIGNED; otherwise UNKNOWN. The signed gap interval is [r-u,r-l]. No point estimate may silently replace an uncertain interval.

Residual identity MUST preserve direction, contract, canonical key, scope, provenance, and version. Magnitude and status changes SHOULD update the same logical residual lineage where semantics remain stable. A material semantic change MUST create a new lineage or explicit migration record.

## 5. Three independent localization responsibilities

### 5.1 Residual Localization

Find affected objects and their dependency neighborhood. Use canonical keys, differential-tree nodes, reverse dependency indexes, or qualified metric queries. Return the residual references, scope, evidence, affected constraints, and uncertainty. A search hit is not a diagnosis.

### 5.2 Cause Localization

Produce candidate explanations and distinguish observed facts from inferred causes. A compute shortfall may reflect insufficient hardware, unavailable scheduling capacity, certification failure, or a mismatch in units. The same residual signature can have different causes.

Each diagnosis SHOULD contain supporting evidence, contradictory evidence, alternative hypotheses, applicability scope, and a status such as `SUPPORTED`, `REFUTED`, or `UNRESOLVED`. Where evidence cannot distinguish hypotheses, preserve uncertainty and consider a bounded probe. A causal claim requires an appropriate validation design; correlation alone is insufficient.

### 5.3 Intervention Method Localization

Search for methods by residual signature, supported causes, available resources, constraints, and relevant negative evidence. Four candidate search mechanisms are direct retrieval, weak inheritance, local adaptation, and new generation. They need not run in a rigid order.

Two-Ways CCC MAY compare candidate method prerequisites with the current environment: common prerequisites support retrieval; incompatible prerequisites eliminate or restrict candidates; unknown prerequisites trigger qualification or probing. Neither commonality nor embedding similarity is proof of applicability.

A differential-tree node MAY hold reusable method references, evidence, and dispatch rules. The logical location of intelligence is independent of its physical execution service.

## 6. Four intervention families

| Family | Target and example |
|---|---|
| RSI — Rational Space Intervention | Revise an objective, add omitted local knowledge, or improve a candidate method |
| SSI — Selection Space Intervention | Develop capacity, improve an interface, or remove a legitimate operational bottleneck |
| CST — Cross-Space Translation | Qualify terminology, units, context, or evidence exchange |
| ISG — Intermediate Structure Generation | Create a reversible pilot, adapter, staged workflow, or bounded cooperation structure |

Residual origin does not determine intervention target. An RS-originating shortfall can reveal an unrealistic requirement; an SS-originating capability can motivate a new rational method. Legitimate disagreement MAY remain unresolved. The algorithm MUST NOT optimize agreement by coercion, suppressing evidence, or silently lowering mandatory requirements.

A candidate MUST declare intended effects, preconditions, affected parties, cost bounds, risk, uncertainty, reversibility, required authority, dependencies, and verification criteria. SPEC-005 will elaborate the execution contract. An intervention may change mapping or evidence without changing substantive capacity; such changes MUST be accounted for separately.

## 7. MTE qualification and intervention scoring

For a candidate h and mandatory threshold k, define margin `d_k(h,s) = g_k(h,s) - theta_k(h,s)` where larger is better after qualified orientation. A negative margin indicates a shortfall. For uncertain margins, a lower bound >= 0 passes, an upper bound < 0 fails, and an interval crossing zero remains unknown. Non-numeric predicates use explicit qualification rules.

Mandatory gates MUST cover semantic and evidence adequacy, capability and resources, authority and governance, safety and risk, cooperation dependencies, and execution/verification readiness. A gate is `PASS`, `FAIL`, `UNKNOWN`, or explicitly justified `NOT_APPLICABLE`. Any mandatory FAIL blocks execution; any mandatory UNKNOWN blocks execution until resolved. A bounded diagnostic probe is a separate intervention with its own gates and authorization.

Method feasibility and execution authority MUST be recorded separately. A technically feasible candidate may be ranked for consideration while authorization remains pending; it MUST NOT execute until all execution gates pass.

A simple candidate ranking baseline is:

`Score(h) = E[Delta V(h)] / (Cost(h) + lambda * Risk(h) + epsilon)`

This is permitted only when quantities are normalized under a declared policy, denominator is positive, and uncertainty is reported. Delta V measures verified-value potential rather than mere distance reduction. Hard gates are not compensatory scoring dimensions. A multi-perspective Scoring Tree with Uncertainty is a proposed extension detailed in SPEC-006.

Minimal Threshold does not mean Minimal Change. A small-change intervention may cross a threshold economically, but a larger transition may be necessary or preferable. Compare feasible alternatives including no action, independent execution, and staged transitions. Do not claim global optimality from local ranking.

## 8. Reference procedure

```text
DRDSA(request):
    validate request, budget, authority scope
    snapshot := pin(request.RS, request.SS, request.contract)
    repeat within termination policy:
        mapping := qualify_mapping(snapshot)
        comparison := compare_qualified_parts(snapshot, mapping)
        residuals := localize(comparison, mapping.blockers)
        if no actionable residuals:
            return result(QUIESCENT_OR_ALIGNED, unresolved=residuals)
        diagnoses := diagnose(residuals, permitted_evidence)
        candidates := retrieve_inherit_adapt_generate(diagnoses)
        decisions := qualify_candidates(candidates, snapshot, budget)
        feasible := candidates passing all applicable technical gates
        if feasible is empty:
            return result(DEFERRED, blockers=decisions)
        chosen := rank_and_select(feasible, policy, no_action_option)
        if chosen is NO_ACTION:
            return result(DEFERRED, reason=NO_BENEFICIAL_ACTION)
        contract := prepare_execution_contract(chosen, snapshot)
        authorization := obtain_independent_authorization(contract)
        if authorization not granted:
            return result(AWAITING_AUTHORIZATION_OR_DENIED)
        if versions_or_dependencies_changed(snapshot, contract):
            invalidate_affected_records()
            return result(STALE, retry_allowed=policy)
        reserve_required_resources_atomically(contract)
        receipt := execute_bounded(contract, idempotency_key)
        outcome := independently_verify(receipt, contract)
        if outcome indicates failure or unsafe effect:
            contain_and_compensate_if_authorized(contract, receipt)
        event := record_experience(chosen, outcome, actual_cost)
        snapshot := commit_observed_updates_and_invalidate(snapshot, outcome)
        publish_permitted_learning(event)
        if stopping_condition_met():
            return result(termination_reason, unresolved=current_residuals)
    return result(BUDGET_OR_ITERATION_LIMIT)
```

The procedure is reference pseudocode, not executable code. Implementations MUST handle exceptions, partial execution, resource reservation failure, authorization expiry, and verification delays. A blocked mapping for one perspective SHOULD NOT prevent unrelated qualified comparisons unless a shared dependency requires it. No-action and deferral are legitimate outputs.

## 9. Execution and independent verification

Execution MUST be bounded by scope, time, resources, authority, and a stop policy. A contract MUST bind the exact method and input versions, verification criteria, allowed side effects, and rollback or compensation plan. A retry MUST use an idempotency mechanism or explicitly establish that duplicate effects are safe. An external action cannot be assumed atomic merely because a database update is atomic.

Before execution, recheck all volatile gates and reserve shared resources consistently. Pairwise resource feasibility does not imply collective feasibility. If two interventions demand 6 and 5 units concurrently from a pool of 10, both can pass individually but joint execution fails by one unit.

Verification MUST distinguish execution success from outcome success. It SHOULD measure realized change against the frozen comparison contract, actual cost, unexpected effects, new residuals, and threshold debt. An independent verifier MUST have sufficient evidence and must not simply accept the generator's prediction. A delayed or ambiguous outcome remains `INCONCLUSIVE`, not verified success.

Rollback is not always possible. Where effects are irreversible, the contract MUST state this and require appropriate authorization and risk qualification. Compensation is not equivalent to restoration. Failed interventions and adverse effects MUST remain visible in the learning record.

## 10. Incremental maintenance and consistency

Maintain reverse indexes from source object versions to mappings, projections, CCC records, residuals, diagnoses, candidate qualifications, and execution contracts. A change event MUST invalidate dependent records before they are reused. Unaffected qualified records MAY be reused if their comparison contract and evidence validity remain unchanged.

Suggested maintenance procedure:

```text
on_change(event):
    affected := dependency_closure(event.changed_refs)
    mark_stale(affected)
    recompute qualified projections and residuals for affected keys
    requalify dependent diagnoses and candidate methods as needed
    publish atomic versioned comparison snapshot
    notify authorized PAR/PAG consumers of invalidated references
```

Use optimistic version checks or equivalent concurrency control. Readers MUST NOT combine incompatible snapshot versions without an explicit qualified temporal contract. Event delivery MAY be at least once; consumers SHOULD deduplicate by event identity and detect sequence gaps. Full recomputation MUST be available as a correctness oracle for incremental tests.

Expected hash-set comparison cost is O(n+m) for n and m qualified keys, excluding mapping and evidence work. For k changed keys and a affected dependency references, indexed maintenance may cost O(k+a) plus requalification and verification costs. Tree ancestor maintenance may add O(kd) for depth d. These estimates assume bounded index operations and do not cover unrestricted dependency closure, candidate generation, optimization, or external execution. Worst-case updates may approach full recomputation.

## 11. Logical interface and record example

| Interface | Responsibility |
|---|---|
| `start_alignment(request)` | Create a version-pinned run |
| `localize_residuals(run_ref)` | Identify affected objects |
| `diagnose_residual(residual_ref)` | Produce evidence-linked hypotheses |
| `localize_methods(diagnosis_ref, budget)` | Retrieve or generate candidates |
| `qualify_intervention(candidate_ref, snapshot_ref)` | Return gates and margins |
| `prepare_execution(candidate_ref)` | Produce a proposed execution contract |
| `execute_authorized(contract_ref, authorization_ref)` | Execute within authority |
| `verify_outcome(receipt_ref)` | Independently evaluate effects |
| `apply_change(event_ref)` | Invalidate and incrementally update |
| `record_experience(outcome_ref)` | Append learning evidence |

Illustrative JSON record (not a complete schema):

```json
{
  "run_id": "DRDSA-LAB-001",
  "version": 1,
  "algorithm": "ALG-001",
  "rs_ref": "RS-ANALYTICS@3",
  "ss_ref": "SS-DEPT-A@7",
  "comparison_contract_ref": "CERTIFIED-CAPACITY@1",
  "residual_ref": "RES-A-CAPACITY@2",
  "direction": "RS_ORIGINATING",
  "residual_class": "SUBSTANTIVE",
  "alignment_state": "UNALIGNED",
  "diagnosis": {"hypothesis": "capacity_shortfall", "status": "SUPPORTED"},
  "candidate": {"method_ref": "STAGED-CAPACITY@1", "family": "ISG"},
  "technical_qualification": "PASS",
  "execution_authorization": "PENDING",
  "run_state": "AWAITING_AUTHORIZATION",
  "execution_receipt_ref": null,
  "verification_ref": null,
  "budget": {"limit": 12, "unit": "synthetic_cost_unit"}
}
```

The example represents a proposed staged method, not a verified outcome. Its technical PASS applies only to the declared first-stage envelope; later stages require new qualification. Real records MUST include individual gate evidence and dependencies rather than relying on this abbreviated aggregate.

## 12. Bottom-up synthetic laboratory

Consider an analytics deployment with current certified capacity 50 units, pilot threshold 60, and full deployment threshold 80. The budget is 12 synthetic cost units. Direct full deployment costs 15. A staged method proposes an increase from 50 to 65 for cost 5, followed by an increase from 65 to 80 for cost 6. Assume initially that all other technical prerequisites for the first stage are satisfied and that costs are comparable.

| State or candidate | Capacity | Relevant threshold | Margin | Cost |
|---|---:|---:|---:|---:|
| Initial | 50 | 60 | -10 | 0 |
| Pilot proposal | 65 | 60 | +5 | 5 |
| Full-stage proposal | 80 | 80 | 0 | 6 additional |
| Direct full proposal | 80 | 80 | 0 | 15 |

The direct method fails the budget gate. The staged path has proposed total cost 11, leaving one unit of budget. It is not automatically qualified end to end: first-stage authorization, actual pilot performance, and second-stage resources must be checked separately.

Suppose pilot verification reports only 58 certified units rather than 65. The pilot remains unaligned by two units; the planned second stage MUST NOT be treated as a verified path to 80. Re-localize the cause, update cost and evidence, and reconsider alternatives. If the remaining budget cannot support a safe qualified transition, defer.

Suppose instead that SS reveals a previously omitted mandatory data-retention requirement. This is an SS-originating residual that may require RSI rather than more capacity. The new requirement changes scope; it must not be counted as deterioration of the original fixed-contract capacity benchmark.

All values are synthetic. No real deployment, causal experiment, or performance benchmark has been performed. This laboratory demonstrates decisions and counterexamples, not empirical superiority.

## 13. Learning, growth accounting, and evolutionary freedom

The method registry SHOULD preserve candidate, locally verified, transfer candidate, and retired lifecycle states. A local success is evidence for its context, not universal qualification. Weak inheritance transfers a seed, not execution permission. Mother methods may emerge through abstraction of multiple child experiences, including failures and counterexamples. Each adapted child requires independent qualification.

Record at least six growth event classes: discovery, mapping improvement, substantive growth, qualification change, retirement, and scope change. A reduction in unknowns is not necessarily a substantive capacity improvement. Removing a difficult object from scope is not alignment growth. Compare fixed-contract metrics separately from evolving scope metrics.

Threshold debt records future costs or obligations accepted to cross a current threshold. It MUST NOT be used to bypass mandatory safety, authority, or legal gates. Record owner, due condition, uncertainty, repayment evidence, and externalized burden. Preserve alternative methods, exit rights, portability, and legitimate disagreement. An intervention that increases agreement by removing independent choices may reduce evolutionary freedom even if a scalar alignment score improves.

## 14. Termination, failure handling, and learning control

A run MUST have bounded time, budget, iterations, recursive calls, and retry count. Suggested termination reasons include `TARGET_QUALIFIED`, `NO_ACTIONABLE_RESIDUAL`, `INSUFFICIENT_EVIDENCE`, `NO_QUALIFIED_METHOD`, `AUTHORIZATION_DENIED`, `RESOURCE_CONFLICT`, `BUDGET_EXHAUSTED`, `STALE_INPUT`, `VERIFICATION_PENDING`, and `SAFETY_STOP`.

Quiescence is not proof of full alignment. An unknown or withheld residual may remain. A method that repeatedly fails SHOULD be quarantined for diagnosis rather than retried indefinitely. Candidate proliferation SHOULD be controlled by novelty, evidence, reuse potential, maintenance burden, and diversity. Learning control itself may become a learnable method, but cannot rewrite mandatory governance policy without authorized review.

## 15. MVP conformance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Unqualified semantic mapping | No substantive comparison for affected key |
| T02 | Missing or withheld evidence | UNKNOWN, not confirmed absence |
| T03 | Exact-set decomposition | Both original sets reconstruct |
| T04 | SS-originating extra capability | Preserve surplus; do not automatically label task failure |
| T05 | Same residual, different causes | Separate diagnoses and candidate qualification |
| T06 | Unresolved cause | Preserve alternatives; probe only with own authorization |
| T07 | Candidate hard-gate FAIL | Block execution regardless of score |
| T08 | Mandatory gate UNKNOWN | Block execution pending evidence |
| T09 | Technical PASS, authority pending | No execution |
| T10 | Snapshot changes before execution | Stale contract; requalify |
| T11 | Staged path 5+6 within budget 12 | First stage may qualify; second stage conditional |
| T12 | Pilot delivers 58 rather than 65 | Pilot remains unaligned; recompute path |
| T13 | Shared capacity 10, demands 6+5 | Joint resource gate fails |
| T14 | Duplicate execution request | No duplicate unsafe effect |
| T15 | Execution succeeds, outcome fails | Record failure, not verified method success |
| T16 | Verification inconclusive | No promotion to verified method |
| T17 | Mapping-only improvement | Separate growth event, no claimed capacity gain |
| T18 | Scope change | Separate fixed-contract and evolving-scope metrics |
| T19 | Incremental update | Equals full oracle under identical contract and versions |
| T20 | Unaffected CCC reuse | Preserve valid provenance and result |
| T21 | Budget exhausted or no action chosen | Terminate with unresolved residuals visible |
| T22 | Legitimate refusal | Preserve autonomy; no unauthorized intervention |
| T23 | Negative transfer evidence | Restrict applicability or branch method lineage |
| T24 | Threshold debt proposal bypasses mandatory gate | Reject proposal |

These are proposed acceptance tests. Passing them would establish selected conformance properties, not empirical superiority or general safety.

## 16. Benchmark and research relay

Use the repository-wide comparison groups: G0 Global Re-Optimization; G1 Independent Pairwise Matching; G2 Dual-Residual Driven Alignment; G3 Pairwise Alignment + Unaligned AND; G4 Growing Alignment Method Learning. DRDSA is the principal G2 primitive and may be reused by G3 and G4. Use equal information, authorization, evaluation budgets, and verification standards; report unavailable capabilities rather than giving one group privileged evidence.

Measure alignment quality, computational economy, intervention economy, method reuse, collective feasibility, evolutionary freedom, and learning efficiency. Include mapping cost, index maintenance, diagnosis cost, failed probes, authorization delays, and debt. Compare against simple solvers on small stable problems; local residual-driven computation may be more expensive when changes are global or dependencies dense.

Candidate hypotheses: localized updates reduce total cost under sparse change; bidirectional diagnosis discovers omitted constraints missed by one-way adaptation; qualified staged interventions improve feasible entry under bounded budgets; negative evidence reduces harmful transfer. Test each with controlled ablations and counterexamples. These hypotheses remain unverified.

## 17. Integration and next specifications

SPEC-005 will define intervention method assets and execution contracts. SPEC-006 will specify MTE qualification and scoring. SPEC-007 and SPEC-008 will organize persistent pairwise records and groups. SPEC-009 and SPEC-010 will govern strict Unaligned AND and shared-method qualification. SPEC-011 will organize UGDT; SPEC-012 will close the growing learning loop.

The initial implementation SHOULD start with [EX-001](../examples/EX-001-Minimal-Dual-Space-Alignment-Lab.md) and [EX-002](../examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md), using deterministic comparison, explicit evidence, and simulated execution before introducing learned mapping or autonomous external actions. These are planned repository references.

> Localize the difference, investigate its cause, qualify the intervention, verify the transition, and learn the method without sacrificing the independence of either space.

DRDSA is a candidate method-learning primitive, not a guarantee of convergence, consensus, optimality, or organizational legitimacy.
