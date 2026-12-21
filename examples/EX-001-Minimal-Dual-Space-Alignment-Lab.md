# EX-001 — Minimal Dual-Space Alignment Lab

**Research:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed reproducible teaching laboratory; synthetic data, not empirical validation.  
**Prerequisites:** SPEC-001–006 and RIMTE-006–012.  
**Estimated duration:** 60–90 minutes.

## 1. Learning objectives

Build two independently versioned spaces, qualify their comparison, compute positive CCC and directional residuals, diagnose a discrepancy, select a feasible intervention, verify its outcome, and preserve the experience as a candidate method asset. The laboratory separates optimality, adoptability, authorization and verified effectiveness. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer.

## 2. Story: a small analytics pilot

A department wants to introduce an analytics workflow. Its rational design requires an audit trail, a compatible interface and certified computing capacity. The department already has an audit trail and a local scheduler, but its interface is incompatible and its certified capacity is insufficient. The scheduler was omitted from the original design; it may be useful local intelligence rather than an obstacle.

The department has eight synthetic budget units for the current iteration. A complete replacement costs twelve units. A bounded interface adapter costs three units; a certified capacity upgrade costs five. These are stipulated laboratory inputs, not market prices. The department retains the right to refuse a proposed change. A laboratory controller may simulate authorized changes only after qualification.

## 3. Rules and comparison contract

Use a finite universe K = {audit, interface, capacity, scheduler}. Each key denotes a positive, qualified capability predicate. Audit means an operational audit trail satisfying the pilot policy; interface means compatibility with the specified API; capacity means at least six certified concurrent workload units; scheduler means availability of a local scheduling capability.

The comparison contract CMP-001@1 fixes pilot scope, predicate definitions, units, evidence requirements and snapshot versions. The scheduler is optional: its presence in SS is not automatically a violation. The required predicates are audit, interface and capacity. Missing evidence is UNKNOWN, never false by default. NOT_APPLICABLE requires an explicit scope decision. No method may silently redefine the predicates or lower a mandatory gate.

For this fixture all four memberships are known. A positive commonality is present in both projections. A directional residual is present in only one. A residual direction is not a diagnosis, blame assignment or execution instruction.

## 4. Initial data

| Key | RS-PILOT@1 | SS-DEPT@1 | Evidence |
|---|---|---|---|
| audit | present | present | EV-01: audit test passes |
| interface | present | absent | EV-02: compatibility test fails |
| capacity | present | absent | EV-03: certified capacity = 4 units |
| scheduler | absent | present | EV-04: scheduler inventory |

Here RS membership denotes desired or represented capabilities, not physical possession. SS membership denotes observed qualified capabilities. The mapping makes these roles comparable without claiming that the two spaces are identical.

```json
{
  "comparison": "CMP-001@1",
  "rational_snapshot": "RS-PILOT@1",
  "selection_snapshot": "SS-DEPT@1",
  "mapping": "MAP-PILOT@1",
  "required": ["audit", "interface", "capacity"],
  "optional": ["scheduler"],
  "rational_projection": ["audit", "interface", "capacity"],
  "selection_projection": ["audit", "scheduler"],
  "capacity_required": 6,
  "capacity_observed": 4,
  "capacity_unit": "certified_concurrent_workload_unit",
  "budget": 8,
  "evidence_status": "SYNTHETIC"
}
```

## 5. Step 1 — qualify the mapping

Check semantic identity, metric units, granularity, scope and time, evidence and governance. In the base fixture each dimension passes by stipulation. In a real deployment each requires evidence. A reported six raw processor units is not equivalent to six certified concurrent workload units. Such a substitution must produce UNKNOWN until the mapping is qualified.

Record the source versions and mapping version. Do not compare unqualified projections or silently exclude a required key.

## 6. Step 2 — compute Two-Ways CCC

Let X and Y denote the qualified RS and SS projections respectively.

- C = X ∩ Y = {audit}.
- R_RS = X − C = {interface, capacity}.
- R_SS = Y − C = {scheduler}.
- Mutual absence = K − (X ∪ Y) = empty set.

Reconstruct X = C ∪ R_RS and Y = C ∪ R_SS. The three sets are pairwise disjoint. Reversing the same qualified comparison swaps the directional residuals and preserves C.

The required-capability alignment measure is 1/3. The scheduler is a selection-originating structural residual but is not a failed mandatory requirement. Do not confuse positive CCC, equality and one-sided requirement satisfaction.

For capacity, the signed gap is 6 − 4 = 2 certified units. With zero tolerance the shortfall is max(0, 2) = 2. If the observed capacity were a qualified interval [5,7], the requirement status would be UNKNOWN because the interval crosses six.

## 7. Step 3 — localize and diagnose

| Residual | Candidate diagnosis | Evidence needed | Candidate intervention |
|---|---|---|---|
| interface | API version mismatch | compatibility trace | SSI: adapter |
| capacity | insufficient certified hardware | workload and certification tests | SSI: certified upgrade |
| scheduler | omitted useful local capability | scheduling test and policy review | RSI: revise rational design |

SSI is Selection Space Intervention; RSI is Rational Space Intervention. CST (Cross-Space Translation) and ISG (Intermediate Structure Generation) remain alternative families. A mapping failure would first motivate CST or evidence acquisition, not a hardware purchase. The diagnoses above are stipulated hypotheses until checked by the laboratory evidence cards.

## 8. Step 4 — generate and qualify methods

| Method | Cost | Intended outcome | Budget gate at t0 |
|---|---:|---|---|
| M-REPLACE | 12 | interface and capacity | FAIL |
| M-ADAPTER | 3 | interface | PASS |
| M-UPGRADE | 5 | capacity | PASS |
| M-SCHEDULER-REVIEW | 0 | assess omitted capability | PASS |

Budget is only one gate. The base fixture stipulates semantic/evidence, capability, safety, authority, dependency and verification gates pass for the adapter and upgrade. The replacement is excluded before scoring. The review is read-only and independently authorized; adopting the scheduler requires a separate decision. UNKNOWN mandatory gates block execution. A qualified method is not automatically authorized.

For a simple deterministic ordering, use verified-target count expected per cost unit among qualified positive-cost candidates: adapter 1/3, upgrade 1/5. This is a teaching heuristic, not a universal scoring rule. If capacity is a prerequisite for interface testing, dependency ordering overrides this heuristic. Here the fixture stipulates independent tests. Do not score the zero-cost review using division by zero; schedule it as a separate evidence task.

## 9. Step 5 — execute and independently verify

The simulator grants explicit authorization for the adapter only. Reserve three budget units, apply the adapter, and run an independent compatibility test. The stipulated test passes. Publish SS-DEPT@2 atomically with evidence EV-05. Remaining budget is five.

Requalify the upgrade against the new snapshot and budget. Obtain separate authorization, reserve five units, apply the upgrade, and run an independent certified workload test. The stipulated result is six units. Publish SS-DEPT@3 with EV-06. Remaining budget is zero.

| Checkpoint | RS-originating residuals | Positive CCC | Required coverage | Remaining budget |
|---|---|---|---|---:|
| t0 | interface, capacity | audit | 1/3 | 8 |
| t1 | capacity | audit, interface | 2/3 | 5 |
| t2 | none | audit, interface, capacity | 3/3 | 0 |

The scheduler residual remains throughout. Its removal is not required for success. The complete replacement was infeasible under the current budget; the two independently qualified changes form a feasible path in this fixture. This illustrates MTE entry through viable transitions, not a proof that incremental intervention is always optimal.

## 10. Step 6 — let rational intelligence grow

The review identifies a useful scheduling capability. Suppose a separate policy and compatibility review confirms its suitability, and the rational-space owner approves its inclusion. Publish RS-PILOT@2 with scheduler represented as optional. Recompute the comparison with the same predicate universe and evidence scope. Positive CCC now contains all four keys, while mandatory coverage remains 3/3.

Record this as rational-design adaptation and representation growth, not as a newly created physical capability. If the objective or comparison scope changes, publish a new contract and report scope change separately. Do not claim substantive operational improvement merely because a representation changed.

## 11. Reference algorithm

```text
ALIGN_EPISODE(rs, ss, contract, budget):
    pin versions and verify access
    mapping = qualify_mapping(rs, ss, contract)
    if mapping is not PASS: return diagnostic residuals
    comparison = compare_dual(rs, ss, mapping, contract)
    while budget and iteration limit permit:
        residual = localize_required_residual(comparison)
        if none: break
        hypotheses = diagnose(residual, evidence)
        candidates = retrieve_or_generate(hypotheses)
        qualified = filter_mandatory_PASS(candidates, current_state)
        if empty: record blockers; break
        method = select(qualified, evaluation_contract)
        if not explicitly_authorized(method): break
        reserve resources and revalidate versions
        outcome = execute_bounded(method)
        result = independent_verify(outcome, verification_contract)
        append episode including failures and actual costs
        publish observed state or mark uncertain; invalidate dependents
        if result is not PASS: stop or invoke authorized compensation
        comparison = incremental_compare(current_state)
        assert comparison == full_recomputation(current_state)
    return comparison, episode_history
```

The simulator must record actual costs even when an intervention fails. It must not assume rollback restores spent resources or external state.

## 12. Executable reference kernel (Python 3)

The following dependency-free kernel verifies finite-set arithmetic and the stipulated successful trajectory. It does not implement authorization, real execution, mapping qualification or a production method registry.

```python
K = {"audit", "interface", "capacity", "scheduler"}
X = {"audit", "interface", "capacity"}
Y = {"audit", "scheduler"}
required = X.copy()
budget = 8

def compare(x, y):
    assert x <= K and y <= K
    c = x & y
    a, b = x - c, y - c
    assert x == c | a and y == c | b
    assert not (c & a or c & b or a & b)
    return c, a, b

assert compare(X, Y) == ({"audit"}, {"interface", "capacity"}, {"scheduler"})
for key, cost, verified in [("interface", 3, True), ("capacity", 5, True)]:
    assert cost <= budget
    budget -= cost
    if not verified:
        break
    Y = Y | {key}
    print(key, sorted(compare(X, Y)[0]), budget)
assert required <= Y and budget == 0
assert compare(X, Y)[2] == {"scheduler"}
X = X | {"scheduler"}  # stipulated approved rational revision
assert compare(X, Y) == (K, set(), set())
```

Expected printed lines:

```text
interface ['audit', 'interface'] 5
capacity ['audit', 'capacity', 'interface'] 0
```

## 13. Failure and counterexample cards

| Card | Change to fixture | Expected behavior |
|---|---|---|
| F1 | Capacity evidence is missing | UNKNOWN, not confirmed shortfall |
| F2 | Capacity interval [5,7] | UNKNOWN at threshold six |
| F3 | Raw units substituted for certified units | Mapping not qualified |
| F4 | Adapter costs four instead of three | Remaining budget four; upgrade blocked |
| F5 | Adapter test fails after spending three | No verified interface growth; record failure and stop |
| F6 | Authorization revoked before execution | No execution |
| F7 | Scheduler violates retention policy | Do not adopt; preserve evidence and governance constraint |
| F8 | Required capacity is lowered to four | New objective/contract; not verified capacity growth |
| F9 | Snapshot changes during reservation | Revalidate or abort stale plan |
| F10 | Complete replacement costs seven and passes all gates | Compare it fairly; incremental path need not win |

## 14. Learning episode and candidate method asset

```json
{
  "episode_id": "LE-EX001-ADAPTER-01",
  "method_ref": "IMA-ADAPTER@1",
  "family": "SSI",
  "comparison_ref": "CMP-001@1",
  "before": "SS-DEPT@1",
  "after": "SS-DEPT@2",
  "residual_key": "interface",
  "diagnosis": "API_VERSION_MISMATCH",
  "cost": 3,
  "verification": "PASS",
  "evidence_refs": ["EV-02", "EV-05"],
  "evidence_class": "SYNTHETIC",
  "transfer_status": "CANDIDATE_ONLY",
  "execution_authority_inherited": false
}
```

A future department may retrieve this method through its residual signature, but must independently qualify API semantics, security, cost, dependencies and verification. A failed adaptation is valuable negative evidence. The synthetic episode cannot establish empirical method effectiveness.

## 15. Verification checklist and evaluation

The learner should demonstrate the exact initial partition, both reconstructed projections, the two verified simulated transitions, budget conservation, persistent scheduler residual, and the distinction between operational growth and rational representation growth. Repeat with all failure cards. Compare incremental results with full recomputation after each version change.

Record required coverage, unresolved evidence count, mapping cost, diagnosis cost, intervention cost, verification cost and remaining alternatives. In this toy example the intervention cost is eight versus a stipulated twelve for replacement; replacement is not a feasible baseline under budget eight. A fair benchmark must compare feasible methods at equivalent quality and include all costs. No runtime or economic advantage is established by this exercise alone.

## 16. Relay questions

1. When does an SS-originating residual reveal a missing rational perspective rather than an obstacle?
2. How should a mapping method learn from incompatible units without weakening evidence requirements?
3. Under what conditions would a single replacement outperform the staged path?
4. How can a method registry preserve failed adapter experiences without overgeneralizing them?
5. How should threshold debt be recorded if a nonmandatory maintenance obligation is legitimately deferred?
6. What changes when four departments share the same rational anchor but have different local causes?

## 17. Next laboratory and references

Continue with [EX-002 — Active Intervention and MTE Path Lab](EX-002-Active-Intervention-and-MTE-Path-Lab.md), which introduces explicit intermediate states, checkpoint qualification and failed transition branches.

Relevant specifications: [SPEC-003](../specs/SPEC-003-CCC-and-Dual-Residual-Representation.md), [SPEC-004](../specs/SPEC-004-Dual-Residual-Driven-Alignment-Algorithm.md), [SPEC-005](../specs/SPEC-005-Intervention-Method-and-Execution-Contract.md), [SPEC-006](../specs/SPEC-006-MTE-Qualification-and-Intervention-Scoring.md), and [SPEC-012](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md).

Planned visual reference: `../figures/Fig-004-Two-Ways-CCC-and-Dual-Residuals.png` (repository-relative, pending figure integration).

**Closing principle:** Do not require reality to submit to rationality, nor rationality to surrender to reality. Learn the methods by which both can grow together.
