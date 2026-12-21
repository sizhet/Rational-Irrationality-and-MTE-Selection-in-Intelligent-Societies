# EXT-007 — Multi-Perspective Scoring with Uncertainty

**Research:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed extension; executable synthetic reference experiment, not empirical validation.

## Abstract

Residual localization, operational qualification and comparative evaluation are distinct intelligence responsibilities. This extension proposes a multi-perspective Scoring Tree with Uncertainty (STU) that evaluates qualified intervention candidates without treating incomplete evidence as certainty or allowing high aggregate scores to compensate for mandatory constraints. It connects Two-Ways CCC, DRDSA, PSA, UA-AND and GAML through versioned evaluation contracts, directional evidence residuals, interval aggregation and independent verification. The research objective is not merely to learn weights, but to learn how to construct, qualify, adapt and improve evaluation methods while preserving legitimate differences in objectives and evolutionary freedom.

## 1. From residual localization to comparative intelligence

A differential tree organizes differences. A scoring tree organizes evaluative responsibilities. Neither replaces the other. A residual can indicate a missing capability without determining the value of its repair. A method can repair a residual while creating a new dependency, risk or burden. A score can rank alternatives without proving that any is authorized or executable.

The proposed division is:

| Component | Responsibility |
|---|---|
| Two-Ways CCC | Qualified commonality and directional residuals |
| DRDSA | Residual, cause and intervention localization |
| MTE qualification | Noncompensatory feasibility and mandatory constraints |
| STU | Comparative evaluation of qualified candidates |
| Independent verification | Actual outcome and counterexample production |
| GAML | Learning evaluation and intervention methods |

MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. A high score is not an evolutionary entry threshold, and passing an entry threshold does not establish optimality.

## 2. Evaluation contracts

Define an evaluation contract E = (I, O, P, B, N, W, A, U, G, V): identity/version, objectives, perspectives, baseline and horizon, normalization, weights, aggregation, uncertainty semantics, governance, and verification. Every score pins this contract and the candidate, evidence and space versions. Comparisons across contracts require qualified translation or separate reporting.

A perspective specifies the predicate, unit, direction of preference, scope, evidence requirements and applicability. A normalization function maps a measurement to a declared utility scale, commonly [0,1]. Fixed anchors are preferred for longitudinal comparisons; changing the candidate pool must not silently change the scale. Cost and risk can be decreasing utilities, but mandatory safety, consent and authority remain gates rather than utilities.

The evaluation contract must identify whose preferences are represented. A collective score is not an automatic aggregation of personal worth or a substitute for consent. Legitimate disagreement may be represented by multiple contracts or Pareto alternatives.

## 3. Candidate scoring tree

A node is a logical evaluation object with identity, perspective, children, aggregation rule, evidence references, uncertainty representation, dependencies, applicability, version and governance boundary. Leaves represent qualified measurements or explicitly declared estimates. Internal nodes combine compatible child utilities. The root is a comparative result, not an execution command.

Example hierarchy:

```text
Intervention evaluation
├── Expected benefit
│   ├── Residual reduction
│   └── Useful capability growth
├── Resource economy
│   ├── Implementation and coordination cost
│   └── Maintenance and recovery cost
└── Evolutionary freedom
    ├── Reversibility and portability
    └── Future alternatives and threshold debt
```

Risk, distributional effects and verification quality can be separate branches when the contract requires them. Avoid double counting the same evidence or cost through overlapping branches. A DAG can share evidence references, but shared references do not justify repeated utility contributions.

## 4. Qualification precedes scoring

Mandatory gate families include semantic/evidence qualification, capability/resources, authority/governance, safety/risk, cooperation/dependencies and execution/verification. Each returns PASS, FAIL, UNKNOWN or explicitly justified NOT_APPLICABLE. FAIL dominates UNKNOWN; unresolved mandatory gates block execution-oriented ranking. An empty mandatory gate configuration is invalid.

Diagnostic priority can be calculated separately for blocked candidates to decide which uncertainty to investigate. It must not be presented as an execution score. A candidate passing all gates still needs independent execution authorization and current-state revalidation.

## 5. Uncertainty representation and propagation

Distinguish bounded measurement intervals, statistical confidence intervals, predictive distributions, subjective confidence and missing evidence. These have different semantics. The MVP uses deterministic utility bounds conditional on the declared evidence model, not probabilities.

For leaf utilities u_i in [l_i,h_i] and fixed nonnegative weights w_i summing to one, the conservative weighted sum interval is

$$S=[\sum_i w_i l_i,\sum_i w_i h_i].$$

This enclosure requires no independence assumption. It may be loose when feasible joint values are constrained. Correlation-aware propagation requires an explicit joint model; multiplying confidence values or treating overlapping intervals as probability statements is unjustified. Unknown soft utility can be represented by the full declared utility range with a missing-evidence flag; unknown mandatory evidence blocks qualification. Never silently drop a missing branch and renormalize remaining weights.

Nonlinear aggregation requires valid bounds over the joint feasible set. For monotone functions, endpoint bounds may suffice; otherwise use certified optimization or explicitly approximate simulation. Uncertain weights require a feasible weight set and joint minimization/maximization, not arbitrary independent endpoints.

## 6. Worked example: overlapping score intervals

Use three normalized perspectives: benefit, economy and evolutionary freedom, weighted 0.5, 0.3 and 0.2. Both candidates are assumed locally qualified in this synthetic comparison.

| Candidate | Benefit | Economy | Freedom | Aggregate |
|---|---|---|---|---|
| P | [.70,.90] | [.60,.80] | [.80,1.00] | [.69,.89] |
| Q | [.80,.90] | [.40,.60] | [.50,.70] | [.62,.77] |

P has a higher midpoint (0.79 versus 0.695), but its lower bound is below Q's upper bound. Robust strict dominance is not established. A declared maximin policy prefers P; a midpoint policy also prefers P here, but neither is a proof that P is better in every admissible realization.

A third candidate R with utility [0.95,1] on all perspectives but a failed mandatory safety gate is excluded from execution-oriented scoring. A fourth with unknown authorization is blocked pending clarification. No utility advantage overrides these gates.

## 7. Two-Ways CCC and comparative evidence

Before comparing candidates, establish a qualified common evaluation contract. Common perspectives, baseline, units and evidence semantics form a comparison CCC. Candidate-specific evidence, missing perspectives and incompatible assumptions remain directional residuals. Shared evidence can be cached and reused where its validity and scope permit.

Common terms may cancel in an additive score difference only when their values, weights and semantics are identical under the same contract. For uncertain shared terms, cancellation requires the same underlying quantity, not merely identical interval endpoints. Nonlinear interactions may prevent cancellation entirely.

The difference interval for independent bounds is [L_P-U_Q,U_P-L_Q], here [-0.08,0.27]. This is an enclosure without a claim of statistical independence. Shared-variable modeling may tighten it. The remaining uncertainty can drive targeted evidence acquisition. Two-Ways CCC is not a covariance estimator; covariance requires a probabilistic model and suitable observations.

## 8. Active uncertainty intervention

Uncertainty is itself a potential localization object. Distinguish measurement uncertainty, mapping uncertainty, model uncertainty, preference uncertainty and future-state uncertainty. Each may require a different intervention: measurement, translation, model testing, deliberation or scenario exploration.

A bounded probe should identify the decision it may change, the expected information benefit, cost, authorization and stopping condition. Narrowing a score interval is not necessarily useful if the decision remains unchanged. A probe that discovers adverse evidence may increase a residual while improving intelligence. Do not equate reduced uncertainty with substantive alignment growth.

## 9. Collective scoring and higher-order residuals

For a PAG, local scores can be retained as a vector rather than immediately collapsed. UA-AND identifies confirmed shared residuals, not shared preferences. A common method can be locally qualified yet fail joint constraints.

For example, A requires six resource units and C five, while shared capacity is ten. Concurrent execution has residual one. Nonoverlapping execution removes that residual but requires eight hours rather than four. Under a four-hour deadline it fails the temporal gate. Under an eight-hour deadline it may pass those two gates, subject to all remaining checks. Only then should costs, benefits and burden allocation be compared.

A collective evaluation contract should expose distributional consequences, disagreement, veto rights and externalized burdens. A favorable average does not compensate for a mandatory local or joint constraint. Group membership and execution consent remain separate.

## 10. Scoring method learning

GAML can learn perspective discovery, normalization, aggregation, weight selection, uncertainty calibration, evidence acquisition and dispatch policies. Learned weights may reflect predictive usefulness or declared preferences; these are distinct objectives. Outcome prediction must not silently replace normative decisions about acceptable tradeoffs.

Offline learning can propose a versioned scoring tree using historical episodes, negative outcomes and held-out tests. Online evaluation must pin the current contract, check drift and requalify evidence. An LLM or Transformer may propose perspectives or weights, but deterministic gates and independent outcome verification retain their responsibilities.

A mother scoring method can supply a reusable skeleton; child methods adapt perspectives and scales to local contexts. Weak inheritance transfers a candidate method, not proof of validity or authority. Negative transfer should be recorded even when a new method is later successful.

## 11. Threshold debt and temporal evaluation

Compare transition paths over an explicit horizon. Include implementation, operation, maintenance, migration, coordination, verification and recovery costs. Track deferred obligations separately in a threshold-debt ledger. Mandatory controls cannot be deferred through scoring.

A portable pilot may score lower on immediate cost and higher on future alternatives than a proprietary pilot. Report scenario-sensitive outcomes and the assumptions behind future switching costs. Do not collapse incomparable debt categories into one number without an agreed conversion model. Preserve the option to stop, revise objectives or pursue an alternative method.

## 12. Reference algorithm

```text
EVALUATE(candidates, contract, snapshot):
    validate contract and pin versions
    for candidate in candidates:
        qualify mapping, evidence and mandatory gates
        if not PASS: record blocking reasons; continue
        localize qualified leaf utilities and missing evidence
        propagate uncertainty through the scoring tree
        record dependencies and evaluation provenance
    compute robust dominance and Pareto alternatives
    apply only the declared decision policy, or defer
    if valuable: propose a separately qualified evidence probe
    revalidate gates and obtain authorization before execution
    independently verify outcomes; append learning episode
```

With a fixed tree of n nodes, a full additive evaluation requires O(n) arithmetic operations after measurements are available. For k changed leaves and depth d, a dependency index can identify at most O(kd) ancestor visits before deduplication. Mapping, evidence retrieval, joint optimization, qualification, communication and verification costs are excluded from these bounds and must be measured separately. Shared DAG dependencies require their own accounting.

## 13. Executable synthetic reference experiment

The following dependency-free Python 3 program tests interval aggregation, gate separation, missing soft evidence, robust comparison and the collective capacity/time counterexample. It does not implement a production scoring tree, statistical calibration or autonomous learning.

```python
from fractions import Fraction as F
from itertools import product

PASS, FAIL, UNKNOWN, NA = 'PASS', 'FAIL', 'UNKNOWN', 'NA'

def qualify(gates):
    if not gates or any(g not in {PASS, FAIL, UNKNOWN, NA} for g in gates):
        raise ValueError('invalid gates')
    if all(g == NA for g in gates):
        raise ValueError('no applicable mandatory gate')
    return FAIL if FAIL in gates else UNKNOWN if UNKNOWN in gates else PASS

def score(bounds, weights, gates):
    if qualify(gates) != PASS:
        return None
    if not bounds or len(bounds) != len(weights):
        raise ValueError('invalid shape')
    w = [F(str(x)) for x in weights]
    if any(x < 0 for x in w) or sum(w) != 1:
        raise ValueError('invalid weights')
    # None is missing soft evidence, not zero utility.
    b = [(F(0), F(1)) if x is None else tuple(F(str(y)) for y in x)
         for x in bounds]
    if any(not 0 <= l <= h <= 1 for l, h in b):
        raise ValueError('invalid bounds')
    return tuple(sum(wi * bi[j] for wi, bi in zip(w, b)) for j in (0, 1))

def dominates(a, b):
    return a[0] > b[1]

def joint(staged, deadline, authorized=False):
    peak, duration = (6, 8) if staged else (11, 4)
    residuals = max(0, peak-10), max(0, duration-deadline)
    status = FAIL if any(residuals) else PASS
    return status, residuals, status == PASS and authorized

w = [.5, .3, .2]
pb = [(.7,.9), (.6,.8), (.8,1)]
qb = [(.8,.9), (.4,.6), (.5,.7)]
p, q = score(pb,w,[PASS]), score(qb,w,[PASS])
assert p == (F('.69'),F('.89'))
assert q == (F('.62'),F('.77'))
assert not dominates(p,q) and not dominates(q,p)
assert (p[0]-q[1],p[1]-q[0]) == (F('-.08'),F('.27'))
assert score([(1,1)]*3,w,[FAIL]) is None
assert score([(1,1)]*3,w,[UNKNOWN]) is None
assert qualify([UNKNOWN,FAIL]) == FAIL
assert score([None,(.6,.8),(.8,1)],w,[PASS]) == (F('.34'),F('.94'))
assert dominates((F('.8'),F('.9')), (F('.5'),F('.7')))
for bounds in (pb,qb):
    s = score(bounds,w,[PASS])
    for corner in product(*bounds):
        value = sum(F(str(a))*F(str(b)) for a,b in zip(w,corner))
        assert s[0] <= value <= s[1]
assert joint(False,8) == (FAIL,(1,0),False)
assert joint(True,8) == (PASS,(0,0),False)
assert joint(True,4) == (FAIL,(0,4),False)
for bad in ([],[NA],['INVALID']):
    try:
        qualify(bad)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid gate accepted')
print('P:', tuple(map(float,p)), 'Q:', tuple(map(float,q)))
print('Robust dominance:', dominates(p,q))
print('Staged:', joint(True,8))
print('All reference assertions passed.')
```

The NA values in this small program are assumed to have been justified upstream. The authorization flag in the joint fixture is illustrative, not a real authorization mechanism.

## 14. Candidate scoring method asset

```json
{
  "id": "IMA-STU-QUALIFIED-INTERVAL-COMPARISON-001",
  "version": 1,
  "status": "PROPOSED",
  "family": "evaluation_and_intervention_selection",
  "applicability": "qualified comparable bounded utilities",
  "aggregation": "fixed_nonnegative_weighted_sum",
  "uncertainty_semantics": "deterministic_enclosure",
  "mandatory_gate_policy": "noncompensatory",
  "decision_policy": "robust_dominance_or_declared_fallback",
  "negative_transfer": ["incompatible scales", "unqualified joint constraints"],
  "synthetic_fixture": true,
  "empirical_evidence_refs": [],
  "execution_authorized": false
}
```

This is an illustrative IMA specialization, not a replacement for the repository's intervention method and execution contracts.

## 15. Validation and comparative research

Compare G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 growing alignment method learning using identical evaluation contracts and budgets. Within each group, compare point scoring, interval scoring, robust/Pareto selection and adaptive evidence acquisition. Use held-out scenarios and competent baselines. Report decision regret where ground truth exists, bound violations, calibration only for probabilistic outputs, gate violations, abstention, evidence cost, computation and verified outcomes. Track distributional effects and threshold debt separately.

Test contract mismatch, missing mandatory evidence, duplicated evidence, correlated uncertainty, weight drift, subgroup conflicts, stale snapshots and negative transfer. The executable fixture covers only a subset. No comparative superiority or empirical calibration is claimed.

## 16. Open residuals and research relay

1. Can qualified perspective discovery reduce evaluation omissions without increasing irrelevant complexity?
2. When does shared evidence cancellation produce useful computational savings?
3. Can learned scoring methods improve held-out decisions without encoding historical selection bias?
4. How should collective evaluation preserve disagreement and minority constraints?
5. When is active uncertainty reduction more valuable than immediate intervention?
6. Can scoring-tree and differential-tree co-evolution improve verified outcomes at lower full lifecycle cost?

Related repository texts: [SPEC-006](../specs/SPEC-006-MTE-Qualification-and-Intervention-Scoring.md), [SPEC-012](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md), [EXT-002](EXT-002-Higher-Order-Alignment-Residuals.md), [EXT-006](EXT-006-Offline-Learning-and-Online-Alignment.md), and [EX-009](../examples/EX-009-Capital-Allocation-and-Investment-Constraints.md). Relative links require release-level verification.

## 17. Conclusion

Learn to compare qualified possibilities without confusing confidence with certainty, preference with feasibility, or evaluation with authority. A growing scoring tree should improve not only its numerical predictions but also its capacity to discover missing perspectives, expose uncertainty, preserve legitimate disagreement and support independently verified evolution.
