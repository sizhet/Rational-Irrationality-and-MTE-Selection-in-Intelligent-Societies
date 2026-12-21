# EX-002 — Active Intervention and MTE Path Lab

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Synthetic teaching laboratory; not an empirical validation  
**Prerequisite:** EX-001 — Minimal Dual-Space Alignment Lab

## 1. Purpose

This laboratory demonstrates how an initially infeasible rational objective may become reachable through qualified intermediate structures. It separates the rational desirability of an outcome from the present qualification of an action and from the future feasibility of a transition path.

MTE means **Minimal Threshold Evolution**. MET means **Method Evolution and Transfer**. MTE concerns viable evolutionary entry; MET concerns the production, execution, verification and transfer of methods. Neither implies that the smallest change is always preferable or that an admissible action is optimal.

The laboratory follows Story + Rules + Algorithm + Verification + Relay Questions. Its numerical assumptions are deliberately synthetic and are not estimates of real enterprise costs.

## 2. Story: a staged analytics deployment

An enterprise analytics team needs certified concurrent processing capacity of 80 units. Its existing system provides 50. A direct upgrade costs 15 budget units, while the available budget is 12. Management does not authorize borrowing or unverified deployment.

An engineer proposes an intermediate pilot configuration providing 65 capacity units for a cost of 5. The pilot can support a separately useful limited workload requiring at least 60 units. If the pilot succeeds, a compatible expansion can reach 80 for an additional cost of 6.

The intermediate structure is not simply a reduced final objective. It is a distinct, useful and verifiable operational state that may enable a subsequent transition. Its compatibility, resource assumptions and safety properties must be independently established.

The team may decline the proposal. The laboratory assumes explicit authorization only in its simulated successful execution branch.

## 3. Dual-space representation

| Perspective | Rational Space (RS) | Selection Space (SS), initial |
|---|---|---|
| Final capacity | At least 80 certified units | 50 certified units |
| Pilot capacity | At least 60 for limited scope | 50 certified units |
| Budget | No unauthorized overspending | 12 units available |
| Security | Mandatory controls satisfied | Existing controls qualified; new configuration requires review |
| Deployment | Verified workload compatibility | Pilot and expansion compatibility to be qualified |
| Governance | Authorized execution only | No blanket authority for future stages |

The capacity comparison uses the same workload, certification definition, measurement window and unit. A nominal hardware rating cannot replace certified concurrent capacity. If mapping or evidence is insufficient, the result is UNKNOWN, not a confirmed shortfall.

For the initial qualified capacity observation, the final RS-originating shortfall is 30 and the pilot shortfall is 10. These are distinct predicates, not interchangeable residuals. A local scheduling capability discovered in SS may be represented as an SS-originating opportunity and investigated independently; it is not assumed to remove either shortfall.

## 4. Rules and invariants

1. Pin the RS, SS, comparison contract, evidence and method versions before computing residuals.
2. Use PASS, FAIL and UNKNOWN for applicable mandatory gates; NOT_APPLICABLE requires an explicit scope decision.
3. A mandatory FAIL blocks execution; an unresolved mandatory UNKNOWN also blocks execution. A probe must qualify separately.
4. Qualification, authorization, execution and verification are distinct events.
5. Do not spend more than the remaining authorized budget. Reserve resources atomically in a concurrent implementation.
6. Verify each intermediate state before using it as the basis for the next transition.
7. Preserve the final target unless an authorized Rational Space revision explicitly changes it.
8. Do not defer mandatory safety, governance or evidence gates as threshold debt.
9. Record actual costs, unsuccessful attempts and counterexamples, including failures that leave the original objective unmet.
10. Bound search depth, candidate generation and retries. A blocked path may be deferred or abandoned.

## 5. Candidate methods and transition graph

| Method | Family | Expected transition | Cost | Entry condition |
|---|---|---|---:|---|
| DIRECT | SSI | 50 → 80 | 15 | Initial configuration qualified |
| PILOT | ISG + SSI | 50 → 65 | 5 | Initial configuration qualified |
| EXPAND | SSI | 65 → 80 | 6 | Verified pilot capacity ≥60 and expansion compatibility |
| DIAGNOSE | CST / diagnostic probe | Resolve uncertainty | Separately budgeted | Probe-specific qualification |
| REVISE | RSI | Authorized revision of objective or scope | Separately assessed | Independent objective review |

The pilot and expansion are a composite candidate path, not a preauthorized transaction. The pilot's acceptance threshold is 60; 65 is its expected outcome. Expansion requires additional compatibility evidence and a fresh authorization. The example assumes that the expansion method can deliver 80 from any independently verified compatible pilot state at or above 60; this assumption must be tested in a real implementation.

```mermaid
flowchart TD
    A[Initial: capacity 50, budget 12] --> B[Direct upgrade: cost 15]
    B --> C[Blocked: budget FAIL]
    A --> D[Pilot: cost 5]
    D --> E{Independent pilot verification}
    E -->|Capacity 65, controls pass| F[Verified pilot: budget 7]
    E -->|Capacity below 60 or evidence unknown| G[Stop and diagnose]
    F --> H{Requalify expansion and authorize}
    H -->|PASS and authorized| I[Expansion: cost 6]
    H -->|FAIL or UNKNOWN| J[Retain qualified pilot or recover]
    I --> K{Independent final verification}
    K -->|PASS| L[Final capacity 80, budget 1]
    K -->|FAIL or UNKNOWN| M[Record failure and recover]
```

Figure reference (planned): `../figures/Fig-007-MTE-Qualification-and-Growing-Intervention-Paths.png`.

## 6. Threshold margins and scoring

For a lower-bound gate with observed value x and threshold theta, define margin d = x - theta and shortfall r = max(0, -d). For the budget gate use available budget minus required cost.

| Gate | Margin | Result |
|---|---:|---|
| Direct upgrade budget | 12 - 15 = -3 | FAIL |
| Pilot budget | 12 - 5 = 7 | PASS |
| Pilot capacity after expected outcome | 65 - 60 = 5 | PASS after verification |
| Expansion budget after pilot | 7 - 6 = 1 | PASS after requalification |
| Final capacity after expansion | 80 - 80 = 0 | PASS after verification |

If certified pilot capacity is bounded by [58, 63], the margin interval is [-2, 3], so the pilot capacity gate is UNKNOWN. If it is [58, 59], the gate is FAIL. If it is [60, 63], the inclusive capacity gate is PASS, subject to the validity of the bounds and other gates.

A score is used only among candidates with all mandatory gates passed. For illustration, a capacity-gain-per-cost score gives the pilot 15/5 = 3 and the expansion 15/6 = 2.5 at its expected entry state. These scores are not a complete path evaluation: they omit risk, time, maintenance, reversibility and uncertainty. The blocked direct upgrade must not enter an execution-oriented ranking merely because its expected gain is high.

## 7. DRDSA reference procedure

```text
ALIGN_BY_STAGED_INTERVENTION(snapshot, budget, search_limits):
    qualify comparison and compute directional residuals
    localize residuals and diagnose candidate causes
    retrieve, inherit, adapt or generate candidate methods
    construct bounded candidate transition paths
    for each candidate next action:
        evaluate mandatory gates against current evidence
        if FAIL or UNKNOWN: record blocking reasons; do not execute
        otherwise: evaluate qualified scoring criteria
    choose a qualified action or defer
    obtain explicit execution authorization and reserve resources
    execute within the bounded execution contract
    independently verify actual state and cost
    append evidence and learning episode
    invalidate affected comparison and method qualifications
    if verification is not PASS: stop or invoke qualified recovery
    refresh RS, SS and residuals; requalify next action
    stop at verified objective, refusal, exhausted budget or search limit
```

The procedure is receding-horizon rather than an unconditional commitment to a predicted path. Future gate results are forecasts until evaluated against the actual state.

## 8. Expected successful trajectory

| State | Verified capacity | Final shortfall | Pilot shortfall | Remaining budget |
|---|---:|---:|---:|---:|
| Initial | 50 | 30 | 10 | 12 |
| Pilot verified | 65 | 15 | 0 | 7 |
| Expansion verified | 80 | 0 | 0 | 1 |

Total staged cost is 11 versus the hypothetical direct cost of 15. The staged route fits the budget and saves 4 units under the stated assumptions. The direct route is infeasible at the initial budget; its cost is a counterfactual reference, not an observed saving. Comparable outcome quality, full lifecycle costs and timing must be established before making a real economic claim.

## 9. Executable Python 3 laboratory

The following dependency-free simulator tests deterministic capacity and budget gates, a simplified compatibility gate, independent simulated authorization and verification, and stopping behavior. It does not perform actual deployment or implement a complete qualification engine.

```python
from dataclasses import dataclass
from typing import Optional

@dataclass(frozen=True)
class State:
    capacity: Optional[int]
    budget: int
    verified: bool = True

@dataclass(frozen=True)
class Method:
    name: str
    cost: int
    entry: int
    target: int

DIRECT = Method('direct', 15, 50, 80)
PILOT = Method('pilot', 5, 50, 60)
EXPAND = Method('expand', 6, 60, 80)

def qualify(s, m, compatible=True):
    if s.budget < m.cost or compatible is False:
        return 'FAIL'
    if s.capacity is not None and s.capacity < m.entry:
        return 'FAIL'
    if not s.verified or s.capacity is None or compatible is None:
        return 'UNKNOWN'
    return 'PASS'

def attempt(s, m, observed, *, authorized=True,
            compatible=True, controls=True, actual_cost=None):
    q = qualify(s, m, compatible)
    if q != 'PASS':
        return s, q
    if not authorized:
        return s, 'NOT_AUTHORIZED'
    # Actual cost is a simulated pre-execution cost check.
    cost = m.cost if actual_cost is None else actual_cost
    if cost < 0 or cost > s.budget:
        return s, 'FAIL'
    if cost > m.cost:
        return s, 'REQUALIFY_COST'
    if observed is None or controls is None:
        return State(observed, s.budget-cost, False), 'UNKNOWN'
    if observed < m.target or controls is False:
        return State(observed, s.budget-cost, False), 'FAIL'
    return State(observed, s.budget-cost), 'PASS'

initial = State(50, 12)
assert qualify(initial, DIRECT) == 'FAIL'
pilot, q = attempt(initial, PILOT, 65)
assert q == 'PASS' and pilot == State(65, 7)
final, q = attempt(pilot, EXPAND, 80)
assert q == 'PASS' and final == State(80, 1)

failed, q = attempt(initial, PILOT, 58)
assert q == 'FAIL' and failed.budget == 7
assert qualify(failed, EXPAND) == 'FAIL'
unknown, q = attempt(initial, PILOT, None)
assert q == 'UNKNOWN' and qualify(unknown, EXPAND) == 'UNKNOWN'
assert attempt(pilot, EXPAND, 80, authorized=False)[1] == 'NOT_AUTHORIZED'
assert attempt(pilot, EXPAND, 80, compatible=None)[1] == 'UNKNOWN'
assert attempt(initial, PILOT, 65, actual_cost=7)[1] == 'REQUALIFY_COST'
# A separately approved revised pilot contract costs 7.
revised = Method('pilot-revised', 7, 50, 60)
expensive, q = attempt(initial, revised, 65)
assert q == 'PASS' and expensive.budget == 5
assert qualify(expensive, EXPAND) == 'FAIL'
assert attempt(initial, PILOT, 65, controls=False)[1] == 'FAIL'
print('Initial:', initial)
print('Pilot:', pilot)
print('Final:', final)
print('All laboratory assertions passed.')
```

## 10. Verification and counterexample matrix

| Test | Perturbation | Expected behavior |
|---|---|---|
| T01 | Direct cost 15, budget 12 | Block direct execution |
| T02 | Pilot 65, cost 5; expansion 80, cost 6 | Reach 80 with budget 1 |
| T03 | Pilot observation 58 | Stop expansion; retain failure evidence |
| T04 | Pilot observation missing | UNKNOWN; do not proceed |
| T05 | Expansion authorization refused | No execution or budget deduction |
| T06 | Expansion compatibility unknown | Block expansion |
| T07 | Pilot revised cost 7, separately approved | Remaining budget 5; expansion blocked |
| T08 | Pilot mandatory controls fail | Stop and recover |
| T09 | Capacity units incompatible | Comparison UNKNOWN; mapping repair required |
| T10 | Concurrent reservation consumes budget | Requalify against current available resources |
| T11 | Final objective changes to 90 | New comparison version; do not claim original path reaches 90 |
| T12 | Hidden mandatory review deferred | Reject the proposed path |

T01–T08 are represented by assertions in the simulator. T09–T12 are design-level acceptance scenarios requiring additional implementation. A failed simulated state retains the observed capacity for diagnosis but marks it unverified for operational use. Recovery costs and compensating actions are outside the simulator and must be budgeted separately in a real system.

## 11. Learning episode and method asset

```json
{
  "episode_id": "EX002-SUCCESS-001",
  "evidence_class": "SYNTHETIC",
  "method_id": "IMA-STAGED-CAPACITY",
  "method_version": 1,
  "family": ["ISG", "SSI"],
  "initial": {"capacity": 50, "budget": 12},
  "checkpoints": [
    {"capacity": 65, "cost": 5, "verification": "PASS"},
    {"capacity": 80, "cost": 6, "verification": "PASS"}
  ],
  "final": {"capacity": 80, "budget": 1},
  "applicability": "compatible certified analytics pilot",
  "transfer_status": "PROPOSED",
  "execution_authority": "NONE"
}
```

A reusable mother method may be abstracted as: discover a useful intermediate state, qualify its entry, independently verify its outcome, then requalify the next transition. Child methods supply domain-specific thresholds, cost models, compatibility checks and recovery procedures. Synthetic success is not sufficient to promote a method to real-world verified status. Negative episodes should narrow applicability rather than be discarded.

## 12. Threshold debt and evolutionary freedom

A staged path may create maintenance obligations, temporary interfaces or future migration costs. These should be recorded in a threshold-debt ledger with owner, unit, due date, evidence and repayment condition. No debt is assumed in the numerical fixture; this is a simplifying assumption, not a claim that intermediate structures are debt-free.

Preserve the option to retain the useful pilot, replace the expansion method, change the objective through authorized review, or exit the project. Compare alternatives using total costs, verified benefits, risk and future freedom. MTE qualification is an entry condition; EFI concerns the freedom of subsequent evolution.

## 13. Growth accounting

Separate substantive verified capacity growth (50 to 65 to 80) from discovery of a new path, mapping improvements, qualification changes, retirement and scope changes. The pilot shortfall reaching zero is not equivalent to final-target completion. A revised target must not be reported as physical capacity growth. Report unknown evidence and failed attempts separately.

## 14. Benchmark exercise

Compare G0 global re-optimization, G1 independent pairwise matching and G2 DRDSA on identical candidate methods, constraints and evidence. A competent global planner may discover the same staged path; this example does not establish superiority. Extend to G3 PSA + UA-AND with several departments and to G4 GAML with held-out transfer cases. Measure total planning and verification cost, feasible-path discovery, actual outcome, failure recovery, method reuse and preserved alternatives. Include cases where staging costs more or introduces unacceptable dependencies.

## 15. Relay questions

- How can useful intermediate structures be generated rather than manually enumerated?
- When does a local MTE path lose to global constrained optimization?
- How can uncertainty in future capacity and cost be represented without treating forecasts as verified facts?
- How should the system learn when to stop, recover, or revise its objective?
- Can a mother method for staged deployment transfer to organizational change or supply-chain qualification without negative transfer?
- How can threshold debt and future freedom be evaluated alongside immediate alignment gains?

## 16. Reading and implementation links

- RIMTE-009 — Active Intervention in Dual Spaces
- RIMTE-011 — Dual-Residual Driven Space Alignment
- RIMTE-012 — Intervention Localization and MTE Qualification
- RIMTE-020 — Threshold Debt, Lock-In and Evolutionary Freedom
- SPEC-004 — Dual-Residual Driven Alignment Algorithm
- SPEC-005 — Intervention Method and Execution Contract
- SPEC-006 — MTE Qualification and Intervention Scoring
- SPEC-012 — Growing Alignment Learning Loop
- Next: [EX-003 — Multi-Space Pairwise Alignment Lab](EX-003-Multi-Space-Pairwise-Alignment-Lab.md)

The research objective is not to make reality obey an ideal plan, but to learn qualified methods by which rational objectives and real capabilities can grow together.
