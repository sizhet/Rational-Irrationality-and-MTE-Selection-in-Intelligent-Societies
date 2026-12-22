# RIMTE-SI — Quick Start

**Rational Irrationality and MTE Selection in Intelligent Societies**  
*From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence*

Version: v0.1.0 | Status: executable synthetic reference laboratory, not a production implementation

## 1. Start here

This guide introduces the smallest independently checkable alignment loop. Allow approximately 20–40 minutes. You need Python 3.10 or later and a text editor; no external packages, API keys, LLM, ANN, or Transformer are required.

The central question is not simply which solution is optimal, but which qualified steps can bring rational objectives and feasible choices closer while preserving autonomy. MTE means **Minimal Threshold Evolution**, not Method Evolution and Transfer (MET).

Read [README](README.md) for the research overview and [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) for the larger implementation plan.

## 2. Story: four independent departments

Four departments A, B, C and D consider a shared analytics capability. Their common reference Rational Space (RS) specifies certified compute, compatible interfaces and evidence controls. Each department has its own Selection Space (SS), including capabilities, constraints, permissions and acceptance thresholds.

Assume that the comparison contract has already qualified the semantics, units, granularity, scope, evidence requirements and governance of these three predicates. This assumption is essential: the example does not implement general semantic mapping.

| Predicate | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

A = aligned; U = confirmed unaligned; ? = unknown; N = explicitly not applicable. Unknown is neither aligned nor unaligned. The matrix contains three aligned, eight unaligned and one unknown observation. These are fictional observations, not measured enterprise data.

## 3. Rules and algorithm responsibilities

- **ALG-001 DRDSA (Dual-Residual Driven Space Alignment):** identify directional residuals, diagnose causes, propose interventions, qualify and independently verify changes.
- **ALG-002 PSA (Pairwise Space Alignment):** organize persistent, versioned pairwise comparison records (PARs) and groups (PAGs).
- **ALG-003 UA-AND (Unaligned AND):** intersect confirmed unaligned residuals across a nonempty qualified group, under a fixed canonical contract.

These are composable responsibilities, not a mandatory linear pipeline. The script below implements only small reference kernels and illustrative intervention gates, not full algorithms or persistent storage.

For comparable finite sets X and Y, restricted to known memberships, positive CCC is X ∩ Y; RS-originating residual is X − Y; SS-originating residual is Y − X. Both absent is not positive CCC. A surplus is not necessarily an alignment failure under a one-sided contract. The matrix above uses a fixed RS-originating requirement perspective.

For a group G, C(G) is the intersection of its confirmed residual sets. For H ⊆ G, C(G) ⊆ C(H), and the UGDT edge differential is D(H|G) = C(H) − C(G). Reconstruct the child by union of parent commonality and edge differential. These properties require the same contract and pinned snapshots.

## 4. Run the reference laboratory

Save the following complete code block as `quickstart.py`, then run `python3 quickstart.py`. Use a normal Python interpreter, without the `-O` flag, so assertions remain enabled.

```python
from itertools import combinations

KEYS = ('compute', 'interface', 'evidence')
SNAPSHOT = {
    'A': dict(zip(KEYS, ('U', 'U', 'A'))),
    'B': dict(zip(KEYS, ('U', 'A', 'U'))),
    'C': dict(zip(KEYS, ('U', 'U', 'A'))),
    'D': dict(zip(KEYS, ('U', '?', 'U'))),
}

def decompose(x, y, known):
    x, y = set(x) & known, set(y) & known
    return x & y, x - y, y - x, known - (x | y)

def group_state(snapshot, members, key):
    if not members or len(set(members)) != len(members):
        raise ValueError('Expected a nonempty group of unique members')
    states = [snapshot[m][key] for m in members]
    if not set(states) <= {'U', 'A', '?', 'N'}:
        raise ValueError('Invalid alignment state')
    if 'N' in states:
        return 'OUT_OF_COMMON_SCOPE'
    if 'A' in states:
        return 'NOT_COMMON'
    if all(s == 'U' for s in states):
        return 'COMMON_CONFIRMED'
    return 'UNRESOLVED'

def common(snapshot, members):
    return {k for k in KEYS
            if group_state(snapshot, members, k) == 'COMMON_CONFIRMED'}

def groups(snapshot):
    return [g for n in range(1, len(snapshot) + 1)
            for g in combinations(sorted(snapshot), n)]

def check_groups(snapshot):
    gs = groups(snapshot)
    for g in gs:
        oracle = set.intersection(*[
            {k for k in KEYS if snapshot[m][k] == 'U'} for m in g])
        assert common(snapshot, g) == oracle
        for h in gs:
            if set(h) <= set(g):
                parent, child = common(snapshot, g), common(snapshot, h)
                assert parent <= child
                assert parent | (child - parent) == child
    return len(gs)

def threshold(lo, hi, minimum):
    if lo is None or hi is None:
        return 'UNKNOWN'
    if lo > hi:
        raise ValueError('Invalid interval')
    return 'PASS' if lo >= minimum else ('FAIL' if hi < minimum else 'UNKNOWN')

def joint_shortfall(demands, capacity):
    return max(0, sum(demands) - capacity)

if __name__ == '__main__':
    c, r_rs, r_ss, absent = decompose({'a', 'b'}, {'b', 'c'}, set('abcd'))
    assert (c, r_rs, r_ss, absent) == ({'b'}, {'a'}, {'c'}, {'d'})
    assert c | r_rs == {'a', 'b'} and c | r_ss == {'b', 'c'}
    assert check_groups(SNAPSHOT) == 15
    assert common(SNAPSHOT, 'ABCD') == {'compute'}
    assert common(SNAPSHOT, 'AC') == {'compute', 'interface'}
    assert common(SNAPSHOT, 'BD') == {'compute', 'evidence'}
    assert group_state(SNAPSHOT, 'AD', 'interface') == 'UNRESOLVED'
    updated = {m: dict(row) for m, row in SNAPSHOT.items()}
    updated['D']['interface'] = 'U'
    assert check_groups(updated) == 15
    assert common(updated, 'AD') == {'compute', 'interface'}
    assert common(updated, 'ABCD') == {'compute'}
    assert group_state(updated, 'ABCD', 'interface') == 'NOT_COMMON'
    updated['D']['interface'] = 'N'
    assert group_state(updated, 'AD', 'interface') == 'OUT_OF_COMMON_SCOPE'
    for bad in ('', 'AA'):
        try:
            common(SNAPSHOT, bad)
        except ValueError:
            pass
        else:
            raise AssertionError('Invalid group accepted')
    assert threshold(58, 63, 60) == 'UNKNOWN'
    assert threshold(58, 59, 60) == 'FAIL'
    assert threshold(60, 63, 60) == 'PASS'
    assert joint_shortfall([6], 10) == joint_shortfall([5], 10) == 0
    assert joint_shortfall([6, 5], 10) == 1
    assert joint_shortfall([4, 4, 4], 10) == 2
    assert 16 - (12 + 1 + 1 + 1) == 1
    assert 16 - (12 + 1 + 1 + 3) == -1
    assert 15 > 12 and 12 - 5 - 6 == 1
    print('Root:', sorted(common(SNAPSHOT, 'ABCD')))
    print('AC:', sorted(common(SNAPSHOT, 'AC')))
    print('BD:', sorted(common(SNAPSHOT, 'BD')))
    print('Groups checked: 15 per initial and revised snapshot')
    print('Joint capacity shortfall:', joint_shortfall([6, 5], 10))
    print('Staged budget remaining:', 12 - 5 - 6)
    print('All reference assertions passed.')
```

Expected output:

```text
Root: ['compute']
AC: ['compute', 'interface']
BD: ['compute', 'evidence']
Groups checked: 15 per initial and revised snapshot
Joint capacity shortfall: 1
Staged budget remaining: 1
All reference assertions passed.
```

## 5. Interpret the UGDT

```text
ABCD: compute
  AC: + interface
    A: no additional confirmed residual
    C: no additional confirmed residual
  BD: + evidence
    B: no additional confirmed residual
    D: no additional confirmed residual; interface unknown
```

This is one selected group organization, not an exhaustive hierarchy. Overlapping groups can form a DAG with edge-relative differences. The root is a common residual, not a common cause or an authority hierarchy. Unknowns must remain visible outside the confirmed residual sets.

## 6. Move from residual discovery to intervention

Suppose A and C lack hardware capacity, B lacks certification, and D has an unknown cause. Shared compute residuals do not establish shared diagnoses. A and C may reuse a capacity allocation method, but B needs a different branch and D needs an authorized diagnostic probe.

The four intervention families are RSI (Rational Space Intervention), SSI (Selection Space Intervention), CST (Cross-Space Translation) and ISG (Intermediate Structure Generation). If C reports an omitted retention requirement, revise the RS through RSI after evidence review. Do not count a scope change as substantive alignment growth. If A and C lack capability, SSI or ISG may be appropriate. CST may resolve a mapping discrepancy without changing either underlying capability.

Assume independent solutions cost 8 + 8 = 16 units. A shared service costs 12 plus two local adaptations of 1 each and coordination cost c. Savings are 2 − c. At c=1 the saving is 1; at c=3 the saving is −1. These are illustrative costs under assumed equivalent outcomes, not measured savings.

A requires six concurrent units and C five. Each individually fits capacity ten, but their joint demand eleven fails by one. A shared method can remain useful even when shared execution is infeasible. Nonoverlapping scheduling is a candidate only if deadlines, reservations, permissions and verification requirements also pass.

## 7. Discover a viable MTE path

In a separate synthetic case, initial certified capacity is 50, target 80, and budget 12. Direct expansion costs 15 and fails the budget gate. A pilot costs 5, must reach at least 60, and is expected to reach 65. A subsequent expansion costs 6 and is expected to reach 80, conditional on a compatible verified pilot. Remaining budget is 1 if both steps succeed at their assumed costs.

An interval [58,63] is UNKNOWN against the inclusive threshold 60, not PASS. A verified 58 fails; a verified 65 passes the capacity threshold only. Other mandatory gates must also pass. Forecasts do not establish actual execution qualification. Requalify after each independently verified step and obtain separate authorization before execution. Do not bypass safety, authority or mandatory evidence requirements by deferring them as threshold debt.

## 8. Turn the episode into a method-learning seed

Record a candidate Intervention Method Asset (IMA) with a pinned identity, residual signature, cause hypothesis, applicability envelope, method core, adaptation interface, execution and verification contracts, evidence history and governance boundaries. For example:

```json
{
  "id": "IMA-QUICKSTART-STAGED-CAPACITY-001",
  "version": 1,
  "status": "PROPOSED",
  "family": "ISG",
  "method": "qualify_verify_and_requalify_staged_capacity",
  "synthetic_fixture": true,
  "execution_authorized": false,
  "actual_execution": "NOT_EXECUTED",
  "negative_transfer_conditions": ["incompatible pilot", "insufficient remaining budget"],
  "evidence": []
}
```

This abbreviated example is not a complete production IMA contract. See [SPEC-005](specs/SPEC-005-Intervention-Method-and-Execution-Contract.md). GAML separates learning to align, learning to intervene and learning to learn alignment methods. Transfer the method skeleton, not execution authority or unqualified evidence. Preserve failed cases and test on held-out problems before claiming improvement.

## 9. Exercises and research relay

1. Change D's unknown interface to confirmed U, then to A or N. Explain the difference between discovery, scope change and substantive growth.
2. Add a fifth department and enumerate all 31 nonempty groups. Compare full recomputation with a proposed incremental index, including maintenance cost.
3. Add three departments with demand four each and capacity ten. Show why all pairs pass while the triple fails.
4. Replace the compute case with a supply-chain inspection or shared laboratory case. Identify which method components transfer and which require new qualification.
5. Compare a staged path with direct optimization using identical constraints, evidence and budgets. Include failure recovery, coordination, verification and offline learning costs.

For MBA readers, use Story + Rules + Algorithm + Verification + Relay Questions to turn a management case into a candidate Management Method Asset. For AI engineers, implement the deterministic kernel first and add versioned PAR/PAG storage, independent verification and learning interfaces later.

## 10. Continue reading

| Goal | Entry point |
|---|---|
| Dual residuals | [SPEC-003](specs/SPEC-003-CCC-and-Dual-Residual-Representation.md) |
| Active intervention | [EX-002](examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md) |
| Group computation | [SPEC-009](specs/SPEC-009-Unaligned-AND-Operator.md) |
| Shared method qualification | [SPEC-010](specs/SPEC-010-Shared-Residual-and-Method-Qualification.md) |
| Engineering | [Implementation guide](implementation/README.md) |
| Comparative evaluation | [Benchmark](research/BENCHMARK-AND-EVALUATION-METRICS.md) |
| Joint research | [MBA and AI challenges](relay/RELAY-CHALLENGES-FOR-MBA-AND-AI-ENGINEERS.md) |

## 11. Evidence boundary

The reference laboratory checks finite-set decomposition, strict intersection, subgroup monotonicity, edge-relative reconstruction, explicit unknown handling, and arithmetic counterexamples. It assumes qualified mappings and does not implement real-world intervention, persistent records, autonomous learning, or a full G0–G4 benchmark. The illustrative cost and capacity figures are stipulated. No empirical superiority or educational benefit is established. Relative links target the planned repository layout and require release-time verification.

> Build the smallest independently verifiable alignment loop, then learn how to grow its methods without sacrificing the freedom of its participants.
