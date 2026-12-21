# SPEC-006 — MTE Qualification and Intervention Scoring

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0 | **Status:** Proposed engineering specification  
**Primary algorithm:** ALG-001 — Dual-Residual Driven Space Alignment (DRDSA)

## 1. Purpose and normative scope

This specification defines the boundary between evolutionary entry qualification, comparative intervention scoring, and growing transition-path selection. MTE means **Minimal Threshold Evolution**, not Method Evolution and Transfer (MET). MTE concerns entry into a viable evolutionary transition; MET concerns the learning and transfer of methods.

A rationally desirable method need not be executable in the current Selection Space. Conversely, an executable method need not be desirable or legitimate. The system MUST preserve this distinction rather than collapse all considerations into a single utility score.

MUST denotes a requirement for conformance to this proposed specification; SHOULD denotes a recommended default; MAY denotes an optional extension. These terms do not imply that an implementation or empirical validation already exists.

Related specifications: [SPEC-004](SPEC-004-Dual-Residual-Driven-Alignment-Algorithm.md), [SPEC-005](SPEC-005-Intervention-Method-and-Execution-Contract.md), and [SPEC-012](SPEC-012-Growing-Alignment-Learning-Loop.md).

![Planned Figure 007 — MTE qualification and growing intervention paths](../figures/Fig-007-MTE-Qualification-and-Growing-Intervention-Paths.png)

*Figure reference reserved for the planned repository illustration.*

## 2. Intelligence responsibility separation

| Responsibility | Input | Output |
|---|---|---|
| Qualification | Candidate, context, evidence, constraints | Gate decisions and threshold margins |
| Scoring | Qualified candidates, evaluation contract | Comparable score records and uncertainty |
| Transition planning | Current state, blocked goals, intermediate methods | Conditional paths and checkpoint contracts |
| Authorization | Qualified execution contract, accountable authority | Scoped permission or refusal |
| Verification | Actual execution and frozen verification contract | Outcome, counterexample, residual and debt records |
| Learning | Verified experience and failures | Versioned method, qualification or scoring proposals |

Qualification MUST NOT grant authorization. A score MUST NOT substitute for a mandatory gate. A planned outcome MUST NOT be recorded as a verified result. Each responsibility MAY be implemented by a separate Brain Unit or a logically isolated service within one implementation.

## 3. Qualification context and object contract

A qualification request MUST pin the candidate Intervention Method Asset (IMA), proposed Execution Contract (EC), Verification Contract (VC), Rational Space and Selection Space versions, applicable comparison contract, mapping versions, evidence references, evaluation time, resource scope and governance policy. A group request MUST also pin the coalition and its dependency graph.

A Qualification Record (QR) MUST include identity, version, input references, gate definitions, gate decisions, margins where meaningful, evidence and uncertainty, blocking reasons, validity interval, responsible verifier, and dependency references. A record MUST distinguish the following:

- `PASS`: sufficient evidence establishes the gate under its stated contract.
- `FAIL`: sufficient evidence establishes violation.
- `UNKNOWN`: insufficient, conflicting, stale or withheld evidence prevents a decision.
- `NOT_APPLICABLE`: the contract explicitly establishes that a conditional gate does not apply.

An omitted mandatory gate is UNKNOWN, not PASS. NOT_APPLICABLE requires a recorded reason and MUST NOT be used to bypass a mandatory applicable gate. Overall qualification is FAIL if any applicable mandatory gate fails; otherwise UNKNOWN if any remains unresolved; otherwise PASS. An invalid or empty mandatory-gate configuration MUST be rejected for execution-oriented requests.

## 4. Mandatory gates

| Gate family | Required examination |
|---|---|
| Semantic and evidence | Qualified mapping, relevant evidence, provenance and freshness |
| Capability and resources | Available capability, budget, capacity, reservations and time |
| Authority and governance | Applicable rights, consent where required, lawful scope and policy |
| Safety and risk | Mandatory safety constraints and acceptable risk limits |
| Cooperation and dependencies | Participant commitments, compatible schedules and shared-resource feasibility |
| Execution and verification | Executable steps, stop conditions, recovery and independent verification |

The applicable policy MUST distinguish mandatory gates from preferences. Mandatory requirements cannot be offset by high expected benefits, popularity, low cost or a favorable score. A legitimate refusal MUST NOT be treated as a defect that the system is entitled to remove.

A low-cost diagnostic probe MAY be proposed when evidence is unknown. The probe is itself an intervention with its own qualification, authorization, budget and verification requirements. Permission to investigate does not imply permission to deploy.

## 5. Threshold margins and uncertainty

For a lower-bound requirement, define a qualified margin `d_k = g_k(m,s,C) - theta_k(m,s,C)`, where m is a method, s is the current state and C is the relevant coalition. The threshold residual is `r_k = max(0,-d_k)`. For upper-bound constraints reverse the sign, or normalize the predicate explicitly. Equality passes only when the contract uses an inclusive boundary.

For a qualified margin interval [l,u], an inclusive nonnegative gate passes when l >= 0, fails when u < 0, and remains UNKNOWN otherwise. For a strict positive gate, the corresponding conditions are l > 0 and u <= 0. Bounds MUST carry units, scope, evidence and uncertainty semantics. Interval bounds are not automatically probability distributions or confidence intervals.

Example: certified capacity is [5,7] units and the requirement is 6. The margin is [-1,1]; the gate is UNKNOWN. Capacity [4,5] yields FAIL; [6,8] yields PASS. Installed capacity without certification evidence remains UNKNOWN even when the reported number is large.

Categorical gates such as explicit authorization need not have numeric margins. Their evidence and decision logic MUST remain visible. A threshold residual is a localization aid, not a license to modify the threshold. Changing a mandatory threshold requires its own legitimate policy process and a new contract version.

## 6. MTE entry and minimal sufficient coalitions

Define the feasible set F(s) as candidates satisfying all applicable mandatory gates in state s. The best-scoring member of F(s) is not necessarily the unconstrained rational optimum. If F(s) is empty, the system MUST report the blockage or propose independently qualified information-gathering or intermediate interventions.

A minimal sufficient coalition is inclusion-minimal under a specified cooperation contract: it satisfies the contract, while no proper subset does. It need not be the smallest by cardinality, cheapest, most equitable or globally optimal coalition. Finding a coalition MUST respect voluntary participation, applicable rights and shared dependencies. A majority vote is not a substitute for these conditions.

For the MVP, enumerate only explicitly bounded candidate coalitions or use a declared heuristic. Unrestricted subset enumeration over n participants can require 2^n candidates. A heuristic result MUST NOT be advertised as globally minimal without a proof or exhaustive check under the declared model.

## 7. Multi-perspective scoring contract

Only PASS candidates enter the execution-oriented ranking. Blocked candidates MAY receive a separate research-priority or diagnostic-priority score, clearly labeled as non-executable. Scoring MUST use a versioned evaluation contract specifying the objective, baseline, horizon, units, normalization, weights, uncertainty policy, missing-data policy, tie policy and permitted trade-offs.

Recommended score dimensions are verified alignment potential, intervention cost, residual coverage, execution risk, reversibility, learning value, coordination overhead, future options and threshold debt. The evaluation SHOULD include effects on both spaces and on affected third parties. It MUST distinguish predicted improvement from observed improvement.

A simple baseline is `S(m) = E[Delta V(m)] / (C(m) + lambda R(m) + epsilon)`, where all denominator terms are converted into compatible cost units, epsilon is strictly positive, and Delta V is a defined benefit measure. This ratio is optional and unsuitable where costs are negative, benefits are incomparable, or the risk conversion is unjustified. It MUST NOT be interpreted as a causal estimate without supporting evidence.

For a weighted score, normalize each criterion using a declared fixed reference range and orientation. Weights SHOULD sum to one. A change in weights creates a new evaluation version. Missing criteria MUST NOT silently receive zero or cause weights to be redistributed. The system SHOULD preserve the component vector and report Pareto alternatives rather than rely exclusively on a scalar ranking.

## 8. Scoring Tree with Uncertainty

A Scoring Tree is a candidate hierarchical organization of evaluation responsibilities. Leaf nodes hold qualified measurements or estimates. Internal nodes aggregate explicitly defined compatible quantities or normalized criteria. Hard gates remain outside compensatory aggregation.

Each node MUST identify its perspective, aggregation rule, evidence, uncertainty representation, dependencies, and version. The tree SHOULD avoid double counting correlated criteria, for example counting the same resource saving as both direct cost reduction and an independent efficiency benefit without adjustment.

For nonnegative fixed weights w_j and bounded normalized scores [l_j,u_j], a conservative weighted interval is [sum(w_j*l_j), sum(w_j*u_j)]. This bound need not be tight when criteria are dependent. It does not establish a probability of success. If probability models are used, dependence assumptions and calibration MUST be documented.

A robust dominance rule may rank A above B when the lower score bound of A exceeds the upper bound of B. Overlapping intervals are inconclusive under that rule; the system MAY request more evidence, present alternatives, or apply a predeclared risk preference. It MUST NOT fabricate precision to force a total order.

Example with weights benefit 0.5, economy 0.3, reversibility 0.2: A has intervals [0.7,0.9], [0.6,0.8], [0.8,1.0], yielding [0.69,0.89]. B has [0.8,0.9], [0.4,0.6], [0.5,0.7], yielding [0.62,0.77]. Neither robustly dominates the other by interval separation. These are synthetic normalized estimates, not measured outcomes.

## 9. Intervention economy and threshold debt

Cost accounting SHOULD include discovery, mapping, diagnosis, adaptation, qualification, execution, coordination, verification, recovery and amortized method-library maintenance. Compare equivalent service outcomes and time horizons. Report both local and collective costs so that transferred burdens are not mistaken for savings.

Threshold debt records deferred or transferred obligations associated with crossing a present threshold. For debt category k, `D_k(t+1) = D_k(t) + A_k(t) - R_k(t) + J_k(t)`, with additions A, verified repayments R, and revaluation or discovery J in compatible units. Categories MAY include technical, resource, organizational, noncritical evidence, dependency and externalized burdens. Mandatory safety, consent and governance gates MUST NOT be deferred as debt.

A debt record MUST name the obligation, owner, affected parties, due condition, uncertainty, repayment plan and escalation policy. A transfer is not repayment. An unknown future liability is not zero. The scoring contract SHOULD separately expose debt and option loss rather than conceal them in immediate cost.

## 10. Growing transition paths

A path is a sequence of conditional interventions, not a promise of future feasibility. Represent each edge by an IMA, expected state transition, EC and VC templates, mandatory gates, estimated costs, checkpoint and fallback. The actual next state is observed only after authorized execution and verification.

At each checkpoint the system MUST refresh affected evidence, recompute relevant residuals, requalify the next edge, check remaining budget and preserve stop or alternative branches. Future permissions and resources MUST NOT be assumed from earlier authorization. Small-Change intervention is a bounded engineering strategy, not the definition of MTE: a large transition can cross a minimal threshold, and a small change can fail to do so.

Intermediate Structure Generation (ISG) MAY create a pilot, adapter, temporary coalition or staged service. Rational Space Intervention (RSI), Selection Space Intervention (SSI) and Cross-Space Translation (CST) are equally legitimate path components. The path planner SHOULD consider revising the objective when new Selection Space evidence reveals a missing constraint or opportunity.

## 11. Synthetic laboratory: staged deployment

Initial certified capacity is 50 units. A pilot requires 60; full deployment requires 80. Available budget is 12 cost units. Direct deployment is estimated to cost 15. A pilot costs 5 and is expected to produce capacity 65; conditional expansion costs 6 and is expected to reach 80. Assume all other mandatory gates are independently satisfied for the pilot, and expansion requires a new check.

| Candidate | Cost | Present decision |
|---|---:|---|
| Direct deployment | 15 | FAIL: budget margin -3 |
| Pilot | 5 | PASS under stated synthetic assumptions |
| Expansion after pilot | 6 | UNKNOWN until checkpoint evidence and authorization |

The planned staged cost is 11, leaving one unit if both estimates hold. If the pilot actually verifies capacity 65, its capacity margin is +5. The remaining budget is 7, so the expansion has a budget margin +1. Neither result proves the other expansion gates. If the pilot verifies only 58, its capacity margin is -2; the system MUST stop the planned expansion and localize the new residual. If pilot cost rises to 7, remaining budget is 5 and expansion fails its budget gate even if capacity is sufficient.

A separate collective case has A requiring 6 concurrent units and C requiring 5, with a shared capacity of 10. Both pass individual capacity checks but the coalition margin is -1. Independent execution costs 16; proposed shared execution costs 14+c where c is coordination cost. Potential savings are 2-c only under equivalent verified outcomes. No positive saving can compensate for the collective capacity failure. Knowledge or method sharing may still qualify independently.

## 12. Machine-readable qualification and scoring example

```json
{
  "qualification_id": "QR-PILOT-001",
  "version": 1,
  "method_ref": "IMA-STAGED-CAPACITY@1",
  "execution_contract_ref": "EC-PILOT@1",
  "verification_contract_ref": "VC-PILOT@1",
  "snapshot_refs": ["RS-DEPLOY@3", "SS-TEAM-A@7"],
  "evaluation_contract_ref": "EVAL-DEPLOY@1",
  "evidence_mode": "SYNTHETIC_FIXTURE",
  "gates": [
    {"id": "budget", "mandatory": true, "state": "PASS", "margin": 7, "unit": "cost_unit"},
    {"id": "pilot_readiness", "mandatory": true, "state": "UNKNOWN", "reason": "readiness evidence not supplied"}
  ],
  "overall_state": "UNKNOWN",
  "score": null,
  "execution_authorized": false,
  "dependency_refs": ["BUDGET-A@2", "READINESS-A@1"],
  "next_action": "REQUEST_QUALIFIED_READINESS_EVIDENCE"
}
```

This intentionally incomplete fixture demonstrates fail-closed behavior. It is not the fully qualified pilot in Section 11. A production implementation MUST supply the complete applicable gate set, validity interval, provenance and authority records; this example is not an authorization token or a standalone executable schema.

## 13. Reference procedure

```text
QUALIFY_AND_SELECT(candidates, snapshot, policy, budget):
    validate_versioned_contracts(snapshot, policy)
    qualified = []; blocked = []
    for candidate in bounded(candidates, budget.search_limit):
        qr = evaluate_all_applicable_gates(candidate, snapshot, policy)
        persist(qr)
        if qr.state != PASS:
            blocked.append(qr)
            continue
        score = evaluate_scoring_tree(candidate, qr, policy.evaluation)
        if score.is_comparable:
            qualified.append((candidate, qr, score))
        else:
            record_unrankable(candidate, score)
    alternatives = pareto_or_policy_rank(qualified)
    if alternatives is empty:
        return bounded_probe_or_transition_proposals(blocked)
    return alternatives  # proposals, not execution authority

EXECUTE_SELECTED(proposal, authority):
    revalidate_versions_gates_and_reservations(proposal)
    require_scoped_authorization(authority, proposal.execution_contract)
    result = execute_bounded_with_checkpoints(proposal)
    outcome = independently_verify(result, proposal.verification_contract)
    record_actual_costs_residuals_debt_and_counterexamples(outcome)
    invalidate_affected_dependencies(outcome)
    publish_permitted_learning_event(outcome)
    return outcome
```

Search, probes, retries and recursive calls MUST be bounded. A stale proposal MUST be requalified rather than silently executed. A failure after partial execution requires explicit recovery or compensation according to SPEC-005. If no safe authorized path exists, return a blocked or deferred result.

## 14. Logical interfaces and incremental maintenance

| Interface | Responsibility |
|---|---|
| `evaluate_gates()` | Produce evidence-linked gate decisions |
| `compute_threshold_margin()` | Evaluate qualified numeric margins |
| `qualify_coalition()` | Check collective commitments and dependencies |
| `evaluate_scoring_tree()` | Compute component scores and uncertainty |
| `compare_candidates()` | Return ranked or nondominated alternatives |
| `propose_transition_paths()` | Generate bounded conditional paths |
| `requalify_checkpoint()` | Refresh qualification after a transition |
| `record_threshold_debt()` | Record obligations and verified repayment |
| `invalidate_qualification()` | Propagate version and evidence invalidation |
| `record_evaluation_experience()` | Publish permitted learning evidence |

Maintain reverse dependency indexes from evidence, constraints, resources, policy and method versions to gate and score nodes. A change MUST invalidate affected decisions before reuse. For a fixed tree with cached aggregates, updating k leaves of depth d may require O(kd) ancestor visits; this excludes evidence acquisition, mapping, nonlocal dependency propagation and optimization. A full recomputation oracle SHOULD compare results on the same frozen snapshot. Resource reservations require atomic or otherwise demonstrably safe concurrency control; cached PASS decisions alone cannot prevent overbooking.

## 15. Learning qualification and scoring methods

Qualification rules, scoring trees and path planners MAY themselves become versioned method assets. Offline learning can propose improved mappings, diagnostic features, score weights and search order; online execution can localize and adapt those proposals. Weak inheritance transfers a candidate rule and its applicability envelope, not the original permission or evidence validity.

Learning MUST NOT autonomously weaken mandatory gates to improve acceptance rates. Changes to normative requirements require accountable policy authorization. Score calibration SHOULD use held-out cases, negative outcomes, uncertainty calibration and subgroup analysis where appropriate. Avoid learning only from selected successes: rejected candidates and failed transfers can provide valuable evidence, subject to disclosure rights and selection-bias limitations.

Growth accounting MUST separate discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. An improved score caused solely by a changed weight or reduced evaluation scope is not evidence of improved reality. Preserve independent alternatives, refusal, exit, portability and reversibility. A system that achieves alignment by suppressing legitimate differences fails the intended freedom-preserving objective.

## 16. MVP conformance tests

| ID | Fixture and expected result |
|---|---|
| T01 | All applicable mandatory gates PASS: candidate eligible for scoring, not execution |
| T02 | One mandatory FAIL and high benefit: exclude from executable ranking |
| T03 | Missing mandatory evidence: UNKNOWN |
| T04 | FAIL plus UNKNOWN: overall FAIL, preserve both reasons |
| T05 | Unjustified NOT_APPLICABLE: reject or UNKNOWN |
| T06 | Empty mandatory configuration: reject execution-oriented request |
| T07 | Inclusive margin zero: PASS |
| T08 | Strict margin zero: FAIL |
| T09 | Margin interval crosses boundary: UNKNOWN |
| T10 | Incompatible units: no numeric comparison |
| T11 | Stale evidence: invalidate dependent gate and score |
| T12 | Missing score component: do not silently renormalize |
| T13 | Overlapping score intervals: no robust dominance by separation |
| T14 | Changed weights: new evaluation version, no substantive growth claim |
| T15 | Shared demand 11, capacity 10: collective FAIL despite individual PASS |
| T16 | Coordination cost 3: shared cost 17 exceeds independent cost 16 |
| T17 | Direct cost 15, budget 12: FAIL |
| T18 | Pilot verifies 58 against 60: block planned expansion |
| T19 | Pilot spends 7 of 12, expansion costs 6: budget FAIL |
| T20 | Qualification PASS without authority: execution denied |
| T21 | Authority revoked or reservation expired: stop and requalify |
| T22 | Attempt to defer mandatory safety as debt: reject |
| T23 | Transferred obligation: retain debt record |
| T24 | Incremental result equals full recomputation under identical inputs |
| T25 | Exhausted search budget: bounded defer, no unqualified execution |
| T26 | Learned rule attempts unauthorized gate relaxation: reject |

These are proposed acceptance tests, not executed test results.

## 17. Benchmark and research relay

Use the project-wide G0 Global Re-Optimization, G1 Independent Pairwise Matching, G2 Dual-Residual Driven Alignment, G3 Pairwise Alignment + Unaligned AND, and G4 Growing Alignment Method Learning benchmark. All groups MUST face equivalent mandatory governance and safety constraints, evidence access and evaluation budgets. A baseline MUST NOT be made artificially unsafe to favor the proposed method.

Test whether staged qualification improves realized value under constrained budgets, whether uncertainty-aware scoring reduces false confidence, whether cached qualification reduces total computation net of invalidation overhead, and whether debt-aware selection preserves future options. Measure false passes, false failures, unknown rates, calibration, total intervention cost, verified alignment, collective feasibility and option retention. Include counterexamples in which direct optimization is cheaper, staged paths fail, or coordination costs erase reuse savings.

Open research includes nonlinear and probabilistic thresholds, correlated uncertainty, learned Scoring Tree structure, multi-party negotiation, high-order resource conflicts, long-horizon debt accounting and independent qualification-method learning. The first MVP uses deterministic predicates, bounded intervals, explicit policies and synthetic fixtures; it does not require ANN or Transformer models.

## 18. Engineering principle and navigation

> Qualify the threshold before ranking the method; rank the qualified alternatives without hiding uncertainty; and learn the path without turning today's threshold into tomorrow's boundary.

MTE qualification, comparative scoring and transition planning are independent but mutually reinforcing intelligence responsibilities. Their integration is intended to grow feasible rationality, not to maximize conformity.

**Previous:** [SPEC-005 — Intervention Method and Execution Contract](SPEC-005-Intervention-Method-and-Execution-Contract.md)  
**Next:** [SPEC-007 — Pairwise Alignment Record](SPEC-007-Pairwise-Alignment-Record.md)  
**Related:** [RIMTE-012](../papers/RIMTE-012-Intervention-Localization-and-MTE-Qualification.md), [RIMTE-020](../papers/RIMTE-020-Threshold-Debt-Lock-In-and-Evolutionary-Freedom.md), [EX-002](../examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md), [EXT-007](../extensions/EXT-007-Multi-Perspective-Scoring-with-Uncertainty.md).

All interfaces, examples and performance hypotheses in this document are proposed. Repository-relative references may point to planned assets. No production implementation, benchmark execution or empirical superiority is claimed.
