# RIMTE-SI Implementation

**Rational Irrationality and MTE Selection in Intelligent Societies**  
**Version:** v0.1.0 | **Status:** Proposed implementation roadmap

## 1. Purpose and scope

This directory is the engineering entry point for translating the RIMTE-SI research architecture into independently testable software. The initial objective is not a complete simulation of society, but a small, reproducible alignment kernel that can discover qualified directional residuals, propose interventions, evaluate entry thresholds, and learn from verified outcomes.

MTE means **Minimal Threshold Evolution**, not Method Evolution and Transfer (MET). Optimality and adoptability are separate evaluation responsibilities. Neither a successful adoption nor a reduction in measured residuals establishes legitimacy or improvement by itself.

This README specifies a proposed implementation. It does not claim that the modules, interfaces, benchmarks, or autonomous learning capabilities described below have already been implemented.

## 2. Engineering principles

- Represent Rational Space (RS) and Selection Space (SS) independently, with versioned snapshots.
- Qualify semantic, metric, granularity, context, evidence and governance compatibility before comparison.
- Preserve confirmed alignment, confirmed nonalignment, unknown and not-applicable states separately.
- Treat residual localization, causal diagnosis, method generation, execution and verification as distinct responsibilities.
- Apply mandatory qualification gates before scoring; never compensate for failed or unknown mandatory gates with a high score.
- Share methods without automatically sharing execution authority.
- Preserve refusal, exit, independent exploration and legitimate disagreement.
- Account for offline learning, maintenance, coordination, verification and recovery costs as well as online computation.

## 3. Proposed source organization

The following is a candidate layout for a future implementation contribution, not an inventory of existing files.

```text
implementation/
  README.md
  pyproject.toml
  src/rimte_si/
    spaces.py
    mapping.py
    residuals.py
    qualification.py
    intervention.py
    drdsa.py
    psa.py
    ua_and.py
    ugdt.py
    methods.py
    learning.py
    verification.py
    temporal.py
    storage.py
  tests/
    unit/
    property/
    integration/
    regression/
  fixtures/
  benchmarks/
  experiments/
```

Python 3, JSON and SQLite are suggested starting technologies. A standard-library-only reference kernel is sufficient for the earliest finite-set experiments. Database persistence, solvers, ANN, Transformer and LLM adapters can be introduced behind explicit interfaces when justified by measured needs. No particular framework or model provider is mandatory.

## 4. Core data contracts

| Object | Minimum responsibility |
|---|---|
| RS / SS snapshot | Stable identity, version, perspective, scope, values, evidence and governance boundaries |
| Comparison contract | Canonical keys, semantic roles, units, tolerance, mapping versions and evidence rules |
| Alignment result | Positive CCC, directional residuals, epistemic states, provenance |
| PAR | Pairwise Alignment Record with pinned snapshots, mapping, residuals and dependencies |
| PAG | Pairwise Alignment Group with pinned PAR versions and qualified group comparison contract |
| IMA | Intervention Method Asset with applicability, method core, adaptation, execution and verification templates |
| QR | Qualification Record with mandatory gate results and evidence references |
| EC / VC | Independently instantiated execution and verification contracts |
| UGDT node | Group identity, common residuals, edge-relative differences and method references |
| Learning episode | Before/after snapshots, proposed method, authorization, outcome, costs, counterexamples and lineage |

A snapshot or record must not silently change meaning after publication. Changes invalidate dependent qualifications and trigger requalification. Missing evidence must not be interpreted as absence or alignment. An explicit closed-world comparison contract may justify absence only within its declared scope.

## 5. Three composable core algorithms

The following signatures are conceptual interfaces, not a released Python API.

### ALG-001 — Dual-Residual Driven Space Alignment (DRDSA)

```text
align(rs_snapshot, ss_snapshot, comparison_contract) -> AlignmentResult
propose(alignment_result, method_registry, context) -> CandidateMethods
qualify(candidate, current_context) -> QualificationRecord
verify(execution_record, verification_contract) -> VerificationResult
```

Localize the directional residuals; distinguish mapping, evidence and substantive gaps; diagnose possible causes; retrieve, adapt or generate methods; qualify and score candidates; request independent authorization; execute bounded changes; verify outcomes; update affected records and learn.

Intervention families are RSI (Rational Space Intervention), SSI (Selection Space Intervention), CST (Cross-Space Translation), and ISG (Intermediate Structure Generation). Residual direction does not prescribe intervention direction.

### ALG-002 — Pairwise Space Alignment (PSA)

```text
upsert_pair(pinned_snapshots, comparison_contract) -> PAR
create_group(pinned_pairs, group_contract) -> PAG
invalidate(source_delta) -> AffectedRecordIDs
refresh(affected_records) -> NewRecordVersions
```

Maintain a typed multigraph of pairwise relations. Reverse indexes from source snapshots to PARs and from PARs to PAGs support targeted invalidation. Compare incremental results with a full recomputation oracle. Never publish a group result assembled from inconsistent snapshot versions.

### ALG-003 — Unaligned AND (UA-AND)

```text
common_unaligned(qualified_group, direction, residual_type) -> GroupResult
```

For a nonempty group under a fixed qualified comparison contract, the strict common residual set is the intersection of the confirmed unaligned sets of its members. Unknown values do not enter this intersection. Unqualified members must not be silently removed. An explicit subgroup is a separate query with its own membership and provenance.

The three algorithms can call and reuse one another; they are not a mandatory linear pipeline.

## 6. Minimal executable reference kernel

The following dependency-free Python example illustrates the finite-set portion of UA-AND and UGDT. All inputs are synthetic. The example assumes that mapping, scope and evidence qualification have already been completed; it does not implement those gates or authorize intervention.

```python
from itertools import combinations

A, U, UNKNOWN, NA = 'A', 'U', '?', 'NA'
keys = ('compute', 'interface', 'evidence')
rows = {
    'A': dict(zip(keys, (U, U, A))),
    'B': dict(zip(keys, (U, A, U))),
    'C': dict(zip(keys, (U, U, A))),
    'D': dict(zip(keys, (U, UNKNOWN, U))),
}

def common(group, snapshot):
    group = tuple(group)
    if not group or len(set(group)) != len(group):
        raise ValueError('Group must be nonempty and unique')
    return set.intersection(*(
        {k for k in keys if snapshot[i][k] == U}
        for i in group
    ))

def edge_delta(parent, child, snapshot):
    if not set(child) <= set(parent):
        raise ValueError('Child must be a subgroup')
    return common(child, snapshot) - common(parent, snapshot)

def gate(demand, capacity):
    if demand is None or capacity is None:
        return 'UNKNOWN'
    return 'PASS' if demand <= capacity else 'FAIL'

groups = [g for n in range(1, 5)
          for g in combinations(rows, n)]
for snapshot in (rows, {**rows, 'D': {**rows['D'], 'interface': U}}):
    for g in groups:
        oracle = {k for k in keys if all(snapshot[i][k] == U for i in g)}
        assert common(g, snapshot) == oracle
        for h in groups:
            if set(h) <= set(g):
                assert common(g, snapshot) <= common(h, snapshot)
                assert common(g, snapshot) | edge_delta(g, h, snapshot) == common(h, snapshot)
assert common('ABCD', rows) == {'compute'}
assert common('AC', rows) == {'compute', 'interface'}
assert common('BD', rows) == {'compute', 'evidence'}
assert gate(6, 10) == gate(5, 10) == 'PASS'
assert gate(6 + 5, 10) == 'FAIL'
assert gate(None, 10) == 'UNKNOWN'
assert 12 - 5 - 6 == 1
print('15 groups per snapshot; reconstruction passed; joint shortfall 1; staged budget 1.')
```

The shared compute residual does not establish a common cause. A and C might lack hardware capacity, B might lack certification, and D's cause might remain unknown. Even when A and C qualify individually, concurrent demand of 11 exceeds capacity 10. Knowledge sharing and method sharing may remain possible while joint execution is blocked.

## 7. Qualification and intervention control

Use PASS, FAIL and UNKNOWN for mandatory gates. Explicitly scoped nonapplicable conditions may be excluded only under a valid contract. FAIL dominates UNKNOWN; otherwise any unresolved mandatory condition yields UNKNOWN. Only PASS candidates enter execution-oriented scoring. A passing qualification is not authorization.

A minimal staged example uses initial certified capacity 50, target 80 and budget 12. A direct intervention costing 15 fails the budget gate. A pilot costing 5 may produce capacity 65, followed by an expansion costing 6 if the pilot independently verifies the required threshold of 60 and all other gates pass. Remaining budget is 1. These outcomes are synthetic assumptions, not measured effectiveness. Requalify the expansion using actual pilot evidence and current resources; do not treat forecasts as verified states.

Execution adapters must support bounded scope, explicit approval, audit records, cancellation where feasible, and compensation or recovery when rollback is impossible. Verification must use a separately specified outcome contract rather than the proposal generator's confidence alone.

## 8. Collective structure and method learning

For a fixed contract and pinned group G, let C(G) denote its strict common unaligned set. For a nonempty subgroup H of G, C(G) is a subset of C(H). Store the edge-relative difference D(H|G) = C(H) minus C(G). Reconstruction is C(H) = C(G) union D(H|G). Overlapping subgroups may form a DAG; differences are relative to each parent edge, not globally unique node labels.

UGDT nodes organize shared residuals and local differences, not authority hierarchies. Per-node intervention intelligence can retrieve shared methods, adapt them locally, and return independently verified outcomes. Shared residual, shared cause, shared method and shared execution feasibility require separate qualification.

Growing Alignment Method Learning (GAML) should support three responsibilities: learning to align, learning to intervene, and learning to learn alignment methods. Begin with explicit versioned method assets and deterministic retrieval. Record negative transfer, applicability boundaries and counterexamples. Promote a method only after appropriate verification. Weak inheritance transfers candidate intelligence, never automatic evidence validity or authority.

Offline abstraction and online dispatch may be separated. Measure the complete cost of both. Limit candidate generation and group enumeration by explicit budgets; exhaustive enumeration of n members has 2^n - 1 nonempty groups and is only suitable for small reference cases.

## 9. MVP stages and exit gates

| Stage | Deliverable | Exit gate |
|---|---|---|
| E0 | Typed snapshots, comparison contracts, finite-set residual kernel | Exact decomposition, explicit unknown/NA, mapping rejection tests |
| E1 | DRDSA and bounded intervention simulator | Failed/unknown gates block execution; independently checked staged transitions |
| E2 | PAR/PAG persistence and dependency indexes | Incremental updates equal full recomputation; stale records cannot dispatch |
| E3 | UA-AND and bounded subgroup search | Oracle agreement; empty/unqualified groups rejected; snapshot consistency |
| E4 | UGDT and per-node method references | Exact edge reconstruction; local and joint feasibility independently checked |
| E5 | GAML registry, transfer and learning experiments | Held-out transfer with full costs, negative cases and baseline comparison |
| E6 | Temporal and society intelligence | Debt accounting, alternative paths, consent, joint constraints and longitudinal evaluation |

E0–E3 constitute the initial core MVP. E4 extends collective structural intelligence; E5–E6 investigate growing evolutionary intelligence. No stage is declared complete by this README. Safety and autonomy constraints apply from E0 onward.

## 10. Testing and comparative evaluation

Use deterministic fixtures, property tests, adversarial cases and independent oracles. Include semantic mapping errors, unknown evidence, stale versions, incompatible causes, negative transfer, concurrent resource conflicts, higher-order conflicts, and threshold debt. A three-member example with demand 4 each and capacity 10 passes every pair but fails the triple by 2.

Compare G0 Global Re-Optimization, G1 Independent Pairwise Matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 GAML on the same tasks, evidence, constraints, resource budgets and outcome contracts. Use competent implementations and disclose tuning, hardware, seeds and exclusions. Report alignment quality, computational economy, intervention economy, method reuse, collective feasibility, evolutionary freedom and learning efficiency separately. Include setup, mapping, indexing, learning, coordination, verification, maintenance and recovery costs. Do not infer superiority from the reference assertions above.

For temporal evaluation, distinguish discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. Maintain separate debt ledgers with compatible units; transferring a burden is not repayment. Count only qualified alternative paths and preserve legitimate refusal and exit.

## 11. Research relay and contribution contract

A contribution may be a small verified operator, a counterexample, a mapping adapter, a new intervention method, a benchmark, or a complete domain case. It need not implement the entire architecture.

Each contribution should identify the problem and applicable perspective, pinned input versions, assumptions, method and execution boundaries, independent verification procedure, reproducible results, full costs, negative cases, open residuals and licensing/provenance. Use synthetic or appropriately authorized data; do not expose confidential organizational or personal information.

MBA contributors can supply domain cases, institutional constraints, outcome criteria and management methods. AI engineers can supply structural representations, algorithms, verification and learning infrastructure. Joint contributions can investigate Management Intelligence as AI and BUSI-style autonomous cooperation. Participation does not grant authority over other Brain Units or real-world organizational decisions.

## 12. Repository reading path

The following links target the planned repository layout and should be checked during release integration.

- [Dual-space representation](../specs/SPEC-001-Dual-Space-Representation.md)
- [DRDSA specification](../specs/SPEC-004-Dual-Residual-Driven-Alignment-Algorithm.md)
- [MTE qualification](../specs/SPEC-006-MTE-Qualification-and-Intervention-Scoring.md)
- [Pairwise alignment record](../specs/SPEC-007-Pairwise-Alignment-Record.md)
- [Unaligned AND](../specs/SPEC-009-Unaligned-AND-Operator.md)
- [Growing alignment learning loop](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md)
- [Active intervention lab](../examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md)
- [Brain Unit society lab](../examples/EX-011-Brain-Unit-Society-and-Shared-Residuals.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Benchmark and evaluation metrics](../research/BENCHMARK-AND-EVALUATION-METRICS.md)
- [Open residuals and relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
- [Research relay entry](../relay/README.md)

## 13. Engineering outlook

Build the smallest independently verifiable alignment loop. Grow its methods only when evidence warrants growth. Preserve local differences, collective feasibility and the freedom of independent intelligent systems to evolve.

The purpose of implementation is not to make reality submit to rationality, nor rationality surrender to reality, but to learn qualified methods by which both can grow together.
