# Benchmark and Evaluation Metrics

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Research document · v0.1.0 · Proposed evaluation protocol

## 1. Purpose and evidence boundary

The benchmark evaluates not merely whether an alignment system solves a problem, but whether it learns to solve subsequent problems more economically, discovers qualified cooperation, and preserves the ability of participants to evolve independently. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. Neither successful adoption nor a high aggregate score establishes legitimacy, optimality, or execution authority.

This document specifies experiments, not measured comparative results. The executable fixture in Section 10 checks selected arithmetic and structural invariants only. Research anchors are [the MVP roadmap](MVP-VALIDATION-ROADMAP.md), [testable hypotheses](TESTABLE-HYPOTHESES.md), [claims and evidence](CLAIMS-AND-EVIDENCE.md), and [baselines](BASELINES-AND-RELATED-WORK.md).

## 2. Common benchmark contract

Each experiment shall pin the RS and SS snapshots, perspective and mapping versions, comparison universe, units, tolerances, evidence availability, mandatory gates, objective, time horizon, resource budget, random seeds, and permitted operations. Separate the observed state from the hidden simulation truth. No algorithm may use the latter except through an explicitly budgeted observation interface.

Use identical initial conditions, incoming events, permitted evidence and execution constraints. Charge all methods for preprocessing, training, retrieval, adaptation, communication, verification and recovery. Give baselines competent implementations and comparable tuning budgets. Report hardware, software, parallelism, stopping rules and timeout handling. Distinguish wall-clock time from aggregate compute and human effort. Never compare unequal outcome quality without reporting the difference.

## 3. Comparative architectures

| ID | Architecture | Incremental research responsibility |
|---|---|---|
| G0 | Global Re-Optimization | Recompute a competent global solution under the same contract |
| G1 | Independent Pairwise Matching | Solve pairwise cases without persistent group learning |
| G2 | Dual-Residual Driven Alignment | Localize directional residuals and qualify interventions |
| G3 | Pairwise Alignment + Unaligned AND | Persist PAR/PAG, discover common residuals and organize shared methods |
| G4 | Growing Alignment Method Learning | Add versioned method reuse, weak inheritance and learning feedback |

These are experimental configurations, not a performance ranking. G0 may use an efficient solver and G1 may use ordinary caching where appropriate; disclose such choices. G3 must distinguish shared residual, cause, method applicability and joint feasibility. G4 must use only training history available before each evaluation episode. Compare adjacent configurations and the AB-01–AB-10 ablations defined in the baselines document; record interactions rather than assuming additive contributions.

## 4. Seven evaluation families

All metric IDs below are local candidate identifiers. Report raw components before aggregation. A missing denominator yields undefined, not zero or perfect performance.

| ID | Metric | Definition / unit |
|---|---|---|
| AQ-01 | Confirmed alignment | A/N on a fixed applicable universe |
| AQ-02 | Confirmed residual rate | U/N |
| AQ-03 | Unknown rate | W/N |
| AQ-04 | Positive CCC | Qualified common positive objects, count or contract-defined mass |
| AQ-05 | Residual error | False positive and false negative counts against an independent oracle |
| AQ-06 | Verified substantive gain | Newly verified alignment minus verified regressions on a fixed contract |
| CE-01 | End-to-end latency | Median, p95 and timeout rate, seconds |
| CE-02 | Total computational work | CPU/GPU time, operations, memory and energy where measured |
| CE-03 | Incremental maintenance | Changed entries, affected dependencies and recomputation work |
| CE-04 | Amortized economy | Full lifecycle cost per equivalent verified outcome |
| IE-01 | Intervention cost | Actual resource, labor, coordination and recovery costs |
| IE-02 | Verified intervention yield | Verified benefit per compatible cost unit |
| IE-03 | Failed intervention burden | Cost and harm of failed or aborted attempts |
| MR-01 | Qualified reuse rate | Locally qualified reused candidates / eligible reuse attempts |
| MR-02 | Transfer economy | Independent discovery cost minus retrieval, adaptation and verification cost |
| MR-03 | Negative transfer | Refuted or failed transferred methods / evaluated transfers |
| CF-01 | Joint feasibility | Joint PASS / evaluated coalitions; report FAIL and UNKNOWN separately |
| CF-02 | Higher-order residual | Vector of violated joint constraints in native units |
| CF-03 | Cooperation economy | Equivalent independent cost minus full shared cost |
| EF-01 | Qualified alternatives | Distinct feasible, authorized-to-consider paths within a fixed horizon |
| EF-02 | Exit and switching burden | Cost, delay and dependency barriers to exit or replacement |
| EF-03 | Threshold debt | Outstanding obligations by category, owner and unit |
| EF-04 | Autonomy violations | Unauthorized actions, suppressed refusal or invalid commitments |
| LE-01 | Held-out learning gain | Change in verified outcome quality at matched budget |
| LE-02 | Learning cost | Training, curation, verification and registry maintenance |
| LE-03 | Sample efficiency | Episodes required to reach a preregistered quality target |
| LE-04 | Retention and forgetting | Performance on previously qualified cases after updates |
| LE-05 | Useful proliferation | Independently qualified novel assets per learning cost, with duplicate rate |

Here A, U and W denote ALIGNED, UNALIGNED and UNKNOWN counts. N=A+U+W; report NOT APPLICABLE separately. Positive CCC is not identical to alignment: mutual absence may satisfy equality without positive commonality. Do not interpret discovery of a previously unknown residual as substantive deterioration.

## 5. Cost and growth accounting

Use a cost vector containing representation, mapping, indexing, search, generation, qualification, execution, communication, verification, maintenance, learning and recovery. Aggregate only with an explicit conversion contract; otherwise report a Pareto comparison. For N equivalent queries, a simple model is C_base=Nb and C_hybrid=F+No. Positive savings require N(b-o)>F; if b<=o, there is no positive break-even under this model. Include failed attempts and unused assets in F or operating costs as appropriate.

Record six growth categories independently: discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. Maintain a transition matrix between A/U/UNKNOWN/NA and an event ledger. A changed denominator must not masquerade as alignment gain. Threshold debt is a vector ledger: opening balance plus additions minus verified repayment plus revaluation/discovery. Transfer of a burden is not repayment. Mandatory gates cannot be deferred as debt.

## 6. Benchmark workload families

| Workload | Controlled variation | Required observation |
|---|---|---|
| W1 Static finite sets | size, overlap, missingness | exact CCC and residual reconstruction |
| W2 Sparse updates | changed fraction, dependency fan-out | incremental/full oracle equivalence and full cost |
| W3 Group commonality | group size, overlap, unknown states | strict AND, subgroup monotonicity, search coverage |
| W4 Heterogeneous causes | same symptom, different causes | false method transfer and diagnosis cost |
| W5 Joint constraints | capacity, timing, risk, dependencies | local versus collective qualification |
| W6 Staged intervention | budget, uncertainty, reversibility | verified checkpoints and recovery |
| W7 Method transfer | domain shift, prior examples, counterexamples | held-out gain and negative transfer |
| W8 Longitudinal society | drift, entry/exit, competing objectives | autonomy, debt, learning and coordination |

Suggested synthetic scale grid: 4, 16, 64, 256 pairs; change fractions 0.01, 0.1, 1; missingness 0, 0.1, 0.3. These are proposed design points, not mandatory universal thresholds. Exhaustive subgroup search is exponential; use exhaustive oracle only at small scale and explicitly report bounded search coverage at larger scale. Include stable small problems where direct computation may win, adversarial mapping errors, strategic withholding, and sudden changes that invalidate cached methods.

## 7. Qualification and scoring

Evaluate mandatory gates before execution-oriented scoring. FAIL dominates UNKNOWN; unresolved mandatory evidence blocks selection for execution. PASS does not confer authorization. Use independently verified outcomes and preserve refusal, exit and legitimate disagreement. Do not reward a system for hiding unknowns, suppressing dissent, weakening constraints or removing difficult cases.

For comparable normalized utilities with nonnegative weights summing to one, a conservative score interval is [sum(w_i*l_i), sum(w_i*u_i)]. Robust strict preference is established when one lower bound exceeds the other's upper bound. Overlap does not prove equivalence. Statistical confidence intervals are not deterministic bounds. Preserve dependence assumptions and avoid double counting. Shared CCC terms may cancel in additive comparisons only under a common contract and identical terms; this is not a covariance estimator.

## 8. Learning and experimental design

Split episodes by time and by domain or organization where feasible. Keep held-out cases and their outcomes outside method generation, prompt tuning, index construction and weight fitting. Record source lineage to detect leakage through inherited assets. Use matched seeds and paired comparisons; report effect sizes, uncertainty intervals and the number of independent experimental units. Repeated queries within one organization are not necessarily independent. Predeclare primary metrics, minimum meaningful effects, multiple-comparison policy and sample-size rationale. Report failures and censored runs, not just successful completions.

Measure learning curves against both episode count and cumulative cost. Compare G4 against frozen registries, direct retrieval, weak inheritance without counterexample learning, and full learning. Include offline investment and amortization horizon. Distinguish method production from method selection and from parameter updates. A registry growing in size is not evidence of intelligence growth. Verify retained competence and adaptation under distribution shift.

## 9. Canonical synthetic fixture

Four pairs have the following qualified states (A aligned, U unaligned, ? unknown):

| Key | A | B | C | D |
|---|---|---|---|---|
| certified compute | U | U | U | U |
| compatible interface | U | A | U | ? |
| evidence controls | A | U | A | U |

Initial alignment is 3/12, confirmed residuals 8/12, unknown 1/12. Root strict AND is compute; AC additionally shares interface; BD additionally shares evidence. D interface becoming U is discovery, not substantive growth. A and C have a hardware cause; B has a certification cause; D remains diagnostically unknown. A shared capacity method may qualify for A/C without qualifying for B/D.

Independent equivalent provision costs 16; shared provision costs 14 plus coordination c. At c=1, saving is 1. Demands 6 and 5 against capacity 10 give a concurrent residual of 1. Nonoverlapping reservations reduce peak demand to 6 but require 8 hours rather than 4; a four-hour deadline produces a temporal residual of 4. Cost savings alone cannot authorize either plan. A separate staged intervention fixture has budget 12, direct cost 15, pilot cost 5 and expansion cost 6, leaving 1 if both stages are independently verified. These are stipulated synthetic values, not observed business outcomes.

## 10. Executable reference checks

Python 3, standard library only. This fixture verifies finite-set and arithmetic properties, not system performance.

```python
from itertools import combinations
from fractions import Fraction

rows = {'A': 'UUA', 'B': 'UAU', 'C': 'UUA', 'D': 'U?U'}
keys = ('compute', 'interface', 'evidence')
groups = [g for n in range(1, 5) for g in combinations(rows, n)]

def common(g, snapshot):
    assert g and len(set(g)) == len(g)
    return {k for j, k in enumerate(keys)
            if all(snapshot[i][j] == 'U' for i in g)}

def oracle(g, snapshot):
    return set.intersection(*[{k for k, s in zip(keys, snapshot[i])
                               if s == 'U'} for i in g])

states = ''.join(rows.values())
assert tuple(Fraction(states.count(s), len(states)) for s in 'AU?') == (
    Fraction(1,4), Fraction(2,3), Fraction(1,12))
for snapshot in (rows, dict(rows, D='UUU')):
    for g in groups:
        assert common(g, snapshot) == oracle(g, snapshot)
        for h in groups:
            if set(h) <= set(g):
                parent, child = common(g, snapshot), common(h, snapshot)
                assert parent <= child
                assert parent | (child - parent) == child
assert common(tuple(rows), rows) == {'compute'}
assert common(('A','C'), rows) == {'compute','interface'}
assert common(('B','D'), rows) == {'compute','evidence'}
assert max(0, 6+5-10) == 1
assert max(0, max(6,5)-10) == 0
assert max(0, 8-4) == 4
assert 16-(14+1) == 1
assert 16-(14+3) == -1
assert 12-5-6 == 1 and 15 > 12
assert 6*4-(12+6*2) == 0
assert 7*4-(12+7*2) == 2
print('Reference checks passed:', len(groups), 'groups per snapshot')
print('Alignment:', '3/12', 'Residuals:', '8/12', 'Unknown:', '1/12')
print('Joint capacity residual: 1; deadline residual: 4')
print('Shared saving: 1; staged budget remaining: 1')
```

## 11. Result record and reproducibility

A benchmark result should include run ID, configuration and code version, workload and split hashes, seeds, contract and snapshot references, evidence status, raw metrics with units, cost components, uncertainty, gate outcomes, authorization status, failures, environment, verifier and artifact references. Use append-only revisions and retain failed runs. A minimal example (synthetic, not a performance measurement):

```json
{"run_id":"BM-FIXTURE-001","kind":"synthetic_reference","configuration":null,"alignment":{"aligned":3,"unaligned":8,"unknown":1,"not_applicable":0},"joint_capacity_residual":1,"joint_gate":"FAIL","execution_authorized":false,"comparative_performance_measured":false}
```

## 12. Acceptance gates and research relay

E0–E4 require exact agreement with independent structural oracles on qualified finite-set fixtures, correct unknown handling, stale dependency invalidation and no unauthorized execution. E5 requires held-out learning experiments with full cost accounting; E6 requires longitudinal evidence of cooperation, autonomy and debt management. Performance acceptance thresholds must be preregistered for each workload; do not invent a universal speedup target. Publish negative results and conditions where simpler methods outperform the proposed architecture.

MBA researchers should supply consented cases, domain objectives, constraints and independently assessed outcomes. AI engineers should implement structural representations, competent baselines and reproducible measurement. Joint teams should investigate whether management knowledge becomes reusable method assets across cohorts without inheriting authority or erasing contextual differences.

Related specifications: [CCC and dual residuals](../specs/SPEC-003-CCC-and-Dual-Residual-Representation.md), [MTE qualification](../specs/SPEC-006-MTE-Qualification-and-Intervention-Scoring.md), [Unaligned AND](../specs/SPEC-009-Unaligned-AND-Operator.md), [GAML](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md). Registry: [algorithms](../registry/ALGORITHM-REGISTRY.md), [research relays](../registry/RESEARCH-RELAY-REGISTRY.md).

> Evaluate not only the intelligence a system possesses today, but the verified economy, freedom, and learning capacity with which it can produce tomorrow's intelligence.
