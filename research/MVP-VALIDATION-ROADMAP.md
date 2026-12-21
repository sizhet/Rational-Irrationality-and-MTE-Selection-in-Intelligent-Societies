# MVP Validation Roadmap

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Version: v0.1.0 | Status: Proposed engineering and validation roadmap

## 1. Purpose and engineering philosophy

The objective is to establish a minimal, independently verifiable computational system for growing alignment intelligence, rather than to implement every proposed structural object and algorithm at once. The system should distinguish rational desirability from current adoptability, discover qualified directional residuals, locate candidate interventions, and learn from verified outcomes. Its collective extension should discover reusable intelligence without treating commonality as consent or execution authority.

MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. MTE qualification establishes whether a candidate transition satisfies its current entry conditions. MET concerns the evolution and transfer of methods. Neither implies the other.

The roadmap follows a bottom-up strategy: establish a correct finite-set kernel, add independently testable responsibilities, and introduce learning only after the evidence and verification interfaces are stable. The phases below are engineering gates, not calendar commitments or claims of completed implementation.

## 2. Minimal system boundary

The first implementation may be a single-process Python application with immutable JSON snapshots and a local SQLite registry. A distributed deployment, learned perspective translator, LLM integration, graphical interface, and autonomous agent society are not prerequisites.

The initial domain is a fictional shared analytics service. Four independent organizational units have distinct resource, interface, and evidence requirements. All initial observations are synthetic. The system must preserve unknown and not-applicable states and must never fabricate execution evidence.

The minimal closed loop is:

1. Read versioned Rational Space (RS) and Selection Space (SS) snapshots.
2. Qualify a comparison contract and mapping.
3. Compute positive CCC and directional residuals.
4. Localize a candidate cause and intervention method.
5. Qualify the method against mandatory gates; compare qualified alternatives.
6. Obtain separate execution authorization and simulate a bounded transition.
7. Verify the resulting state independently and record the learning episode.
8. Invalidate affected dependencies and recompute only where justified.

A simulator's authorization flag is not real-world permission. Simulated outcomes must be labelled as such.

## 3. Engineering phase overview

| Phase | Primary responsibility | Minimum deliverable | Exit gate |
|---|---|---|---|
| E0 | Typed dual-space representation | Snapshot and comparison kernel | Exact decomposition; explicit uncertainty |
| E1 | ALG-001 DRDSA | Local intervention loop | Qualified transitions and independent verification |
| E2 | ALG-002 PSA | Persistent PAR store | Correct versioning and invalidation |
| E3 | ALG-003 UA-AND | PAG and strict group query | Oracle equivalence and no silent omission |
| E4 | UGDT and per-node intelligence | Differential organization and shared methods | Exact reconstruction and joint qualification |
| E5 | GAML | Versioned method registry and learning loop | Held-out transfer evaluation and full cost accounting |
| E6 | Temporal and society intelligence | Debt, freedom and cooperation prototype | Longitudinal and collective safety checks |

E0–E3 constitute the core algorithm MVP. E4 establishes the collective structural MVP. E5–E6 are research extensions whose benefits must be measured rather than assumed. Work may proceed in parallel when dependencies are satisfied.

## 4. E0 — Representation and comparison kernel

Implement RS and SS as independently versioned snapshots. Preserve the seven logical responsibilities of each space without requiring a fixed physical layout. Each projected item carries a canonical key, perspective, semantic role, scope, evidence reference, and mapping version. A comparison contract fixes the universe, units, tolerance, time window and disclosure rules.

For finite sets, restrict X and Y to the qualified universe K where both memberships are known. Compute C = X intersect Y, R_RS = X minus Y, R_SS = Y minus X, and N = K minus (X union Y). These four sets partition K. Mutual absence is not positive CCC. Unknown and out-of-scope items remain outside this decomposition.

**Deliverables:** snapshot parser, comparison contract validator, mapping qualification record, finite-set oracle, directional residual record, and explicit alignment-state classifier.

**Exit tests:** reconstruction of X and Y; disjoint partition; reverse-role consistency under the same contract; rejection of incompatible units; unknown not interpreted as absence; explicit NOT_APPLICABLE; stale evidence invalidation. Include metric intervals as a secondary test: a required lower bound of 6 with observed interval [5,7] remains UNKNOWN, not PASS.

**Anchors:** SPEC-001 through SPEC-003; EX-001.

## 5. E1 — Dual-Residual Driven Space Alignment

Implement ALG-001 DRDSA as a bounded loop with separate residual localization, cause localization, and method localization. Search direct retrieval, weak inheritance, adaptation, and new generation in a configurable order. Initially use deterministic method templates rather than a learned generator.

Support four intervention families: RSI (Rational Space Intervention), SSI (Selection Space Intervention), CST (Cross-Space Translation), and ISG (Intermediate Structure Generation). Residual direction does not determine intervention target. A missing local constraint may require revising RS rather than changing SS.

Qualification uses mandatory gates for semantics/evidence, capability/resources, authority/governance, safety/risk, cooperation/dependencies, and execution/verification. FAIL dominates UNKNOWN; only PASS candidates enter execution-oriented scoring. Authorization, execution and verification are separate records. A diagnostic probe is itself an intervention requiring appropriate qualification.

**Fixture:** certified capacity starts at 50, target 80, budget 12. Direct expansion costs 15 and fails the budget gate. A pilot costs 5 and yields a stipulated verified capacity of 65; a compatible expansion costs 6 and yields 80. The remaining budget is 1. The pilot threshold is 60. A pilot outcome of 58 blocks expansion; a missing outcome remains unknown. A pilot costing 7 leaves only 5 and blocks the expansion. Future forecasts do not establish current qualification.

**Deliverables:** intervention method asset (IMA), qualification record (QR), execution contract (EC), verification contract (VC), bounded dispatcher, simulator, independent verifier and episode log.

**Exit tests:** no blocked or unknown method dispatch; no execution without authorization; stale inputs force requalification; failed verification cannot be reported as success; actual simulated cost is retained after failure; bounded retries; explicit recovery or deferral.

**Anchors:** RIMTE-011/012; SPEC-004 through SPEC-006; EX-002.

## 6. E2 — Pairwise Space Alignment

Implement ALG-002 PSA as a typed multigraph of persistent Pairwise Alignment Records (PARs). Each PAR pins two space snapshots, comparison contract, mapping, qualified CCC, directional residuals, unknowns, dependencies and intervention history. Multiple perspectives between the same spaces may coexist.

Maintain reverse indexes from source objects to affected PARs and from PARs to dependent groups. A source update must either atomically publish a consistent replacement or mark dependent records stale. Historical snapshots remain reproducible. Do not silently mix versions.

**Deliverables:** PAR store, dependency index, delta update interface, snapshot reader and full-recomputation oracle.

**Exit tests:** independent pairwise results equal direct comparison; one source change invalidates all and only declared dependents; a mapping revision triggers requalification even if raw values are unchanged; repeated updates are idempotent; unrelated PARs retain their versions. Measure mapping, index and invalidation costs separately.

**Anchors:** RIMTE-013/014; SPEC-007/008; EX-003.

## 7. E3 — Unaligned AND

Implement ALG-003 UA-AND over a nonempty qualified Pairwise Alignment Group (PAG) with pinned PAR versions and a canonical cross-pair contract. A common residual is confirmed only when every selected member has the same qualified substantive unaligned residual under the selected direction and type. Do not silently remove unknown, stale or unqualified members.

Use the canonical synthetic matrix:

| Residual key | A | B | C | D |
|---|---|---|---|---|
| compute | U | U | U | U |
| interface | U | A | U | ? |
| evidence | A | U | A | U |

U means confirmed unaligned, A aligned, and ? unknown. The full group shares compute; AC shares compute and interface; BD shares compute and evidence. When D's interface becomes confirmed U, AD gains a confirmed common interface residual, while the full group still does not. This is evidence discovery, not automatically substantive improvement or deterioration.

**Deliverables:** PAG store, strict intersection operator, per-key state counters, group qualification, dependency invalidation and bounded subgroup search.

**Exit tests:** all 15 nonempty subsets of four members match a direct set-intersection oracle; permutation invariance; singleton identity for confirmed residuals; subgroup monotonicity under fixed contract; explicit handling of NA; rejection of empty and duplicate membership; no commonality inferred from unknown. A group query with unqualified mapping must report incomplete qualification rather than a definitive result.

The number of nonempty subsets is 2^n - 1. Exhaustive enumeration is a small-fixture oracle, not the proposed production search strategy. Larger experiments must bound candidate generation and report missed groups or recall against a tractable oracle.

**Anchors:** RIMTE-015/016; SPEC-009/010; EX-004.

## 8. E4 — UGDT and collective intervention

Construct an Unaligned Group Differential Tree (UGDT) over qualified groups. For H contained in G, define D(H|G) = C(H) minus C(G). Under a fixed strict-AND contract, reconstruct C(H) as C(G) union D(H|G). Overlapping groups may later use a DAG with edge-relative differentials. The tree is an index, not an authority hierarchy.

Attach candidate method references, cause hypotheses, evidence and qualification interfaces to nodes. Distinguish common residual, common cause, shared method applicability and joint execution feasibility. For compute, A and C may have hardware shortages, B a certification failure and D an unknown cause. A hardware method may therefore cover AC without covering the full group.

**Joint fixture:** A demands 6 units, C demands 5, shared capacity is 10. Both pass individually but simultaneous execution fails by 1. Nonoverlapping reservations reduce peak demand to 6, but extend a stipulated four-hour operation to eight hours. A four-hour deadline blocks this alternative by 4 hours. Independent cost is 16; shared cost is 14 plus coordination cost c. Savings are 2-c, conditional on equivalent outcomes and all other costs being included. Knowledge or method sharing may continue even when joint execution fails.

**Deliverables:** UGDT node store, edge reconstruction, shared residual certificate, method coverage query, collective qualification record, resource-time checker and separate authorization records.

**Exit tests:** reconstruction on every qualified edge; parent update invalidates dependent edge; negative transfer retained; local PASS never implies joint PASS; no inherited execution authority; positive savings cannot override consent or safety.

**Anchors:** RIMTE-017/018; SPEC-010/011; EXT-002/005; EX-004/011.

## 9. E5 — Growing Alignment Method Learning

Implement GAML at three levels: learning to align, learning to intervene, and learning to learn alignment methods. The eight method families are mapping, localization, diagnosis, intervention, qualification, transition path, group organization and learning control.

Begin with explicit versioned assets and deterministic retrieval. Record successful and failed episodes with pinned input snapshots, cause hypotheses, method versions, qualification decisions, actual simulated outcomes and independent verification. Support mother-child lineage, lateral transfer, upward abstraction and counterexample indexing. Structural inheritance may be exact under a fixed contract; method inheritance is conditional, evidence contextual, and authority never automatic.

Offline work may cluster episodes, abstract reusable methods and train candidate dispatchers. Online work must requalify current mappings, evidence, resources and authorization. Learned scores cannot waive hard gates. Hold out complete problem families or organizations to avoid leakage. Compare direct retrieval, weak inheritance, adaptation and generation using equivalent outcome criteria.

**Deliverables:** method registry, episode store, lineage graph, negative-evidence index, bounded candidate search, offline evaluation harness and online dispatcher.

**Exit gates:** reproducible held-out protocol; no unqualified execution; traceable method versions; bounded proliferation; negative transfer and maintenance costs reported. A positive learning benefit is a hypothesis, not a required fabricated result. If reuse fails to reduce cost or quality deteriorates, record the result and revise the method or its applicability envelope.

**Anchors:** RIMTE-019; SPEC-012; EXT-005 through EXT-008.

## 10. E6 — Temporal intelligence and Brain Unit Society

Extend the state to Z = (RS, SS, C, L, J), where C is qualified CCC, L mapping intelligence and J intervention intelligence. Track their independent evolution. Separate discovery, mapping improvement, substantive growth, qualification change, retirement and scope change in growth accounting.

Maintain a threshold debt ledger with explicit units, owners, beneficiaries, due conditions, additions, verified repayment and revaluation. Debt transfer is not repayment; mandatory safety and authority gates cannot be deferred. Compare reversible and irreversible paths, portability, exit costs, alternative methods and independent exploration opportunities.

Introduce independent Brain Units through voluntary digital handshaking, caller-side perspective mapping, Calling–Echoing–Grouping, and progressively qualified cooperation. A PAG is not a coalition, and a coalition is not an organization. Structural contracts require separate commitments and verification. Missing or declined echoes are not negative evidence of capability.

**Deliverables:** temporal ledger, alternative-path evaluator, simulated multi-BU protocol, collective contracts, revocation and recovery tests, and longitudinal evaluation plan.

**Exit gates:** preserved refusal and exit rights; explicit debt accounting; independent verification; no forced convergence; higher-order constraints checked; failures and dissent retained. Real organizational pilots require separate ethics, privacy, governance and consent review.

**Anchors:** RIMTE-020/023/024; EX-011/012; EXT-004/008.

## 11. Executable reference gate

The following dependency-free Python fixture tests selected E0, E3 and E4 properties and the E1 budget arithmetic. It is not an implementation of the full roadmap.

```python
from itertools import combinations

K = {'audit', 'interface', 'capacity', 'unused'}
X = {'audit', 'interface'}
Y = {'audit', 'capacity'}
C, R, S, N = X & Y, X-Y, Y-X, K-(X|Y)
assert C|R == X and C|S == Y
assert C|R|S|N == K
assert sum(map(len, (C,R,S,N))) == len(K)

states = {
    'A': {'compute':'U','interface':'U','evidence':'A'},
    'B': {'compute':'U','interface':'A','evidence':'U'},
    'C': {'compute':'U','interface':'U','evidence':'A'},
    'D': {'compute':'U','interface':'?','evidence':'U'},
}
keys = set(states['A'])
groups = [frozenset(g) for n in range(1,5)
          for g in combinations(states,n)]
def common(g):
    if not g or len(g) != len(set(g)):
        raise ValueError('invalid membership')
    return {k for k in keys if all(states[i][k]=='U' for i in g)}
def oracle(g):
    return set.intersection(*[{k for k,v in states[i].items() if v=='U'}
                              for i in g])
def check():
    for g in groups:
        assert common(g) == oracle(g)
        for h in groups:
            if h <= g:
                assert common(g) <= common(h)
                assert common(g)|(common(h)-common(g)) == common(h)
check()
assert common('ABCD') == {'compute'}
assert common('AC') == {'compute','interface'}
assert common('BD') == {'compute','evidence'}
assert common('AD') == {'compute'}
states['D']['interface']='U'
check()
assert common('AD') == {'compute','interface'}
assert common('ABCD') == {'compute'}
for bad in ('','AA'):
    try: common(bad)
    except ValueError: pass
    else: raise AssertionError('invalid group accepted')
assert max(0,6+5-10)==1
assert max(0,max(6,5)-10)==0
assert max(0,8-4)==4
assert 16-(14+1)==1 and 16-(14+3)==-1
assert 15>12 and 12-5-6==1 and 12-7<6
print('Reference gates passed: 15 groups per snapshot; joint residual 1; deadline residual 4; staged budget 1.')
```

The oracle checks set-level consistency, not semantic mapping correctness or real-world intervention effectiveness. Production tests must additionally cover concurrency, stale evidence, permissions, independent verification and failure recovery.

## 12. Comparative benchmark and acceptance discipline

| Group | Architecture |
|---|---|
| G0 | Global Re-Optimization |
| G1 | Independent Pairwise Matching |
| G2 | Dual-Residual Driven Alignment |
| G3 | Pairwise Alignment + Unaligned AND |
| G4 | Growing Alignment Method Learning |

Use identical problem instances, evidence access, mandatory constraints, budgets, outcome definitions and comparable implementation effort. G0 must be a competent solver, not a deliberately inefficient baseline. Report quality and feasibility before economy. Record mapping, representation, indexing, search, offline training, coordination, verification, maintenance and recovery costs. Separate cold-start and amortized costs. Measure sparse and dense updates, common and heterogeneous residuals, stable and drifting contexts, and small and large groups.

Hard acceptance criteria concern correctness and safety invariants. Performance and learning advantages require predeclared effect sizes, repeated runs, uncertainty estimates and held-out evaluation. Do not select thresholds after observing results. Report null and negative findings, timeouts and excluded cases. The benchmark is specified here but has not been run.

## 13. Research deliverables and reproducibility

Each phase should produce a versioned implementation, fixture manifest, test suite, run instructions, dependency lock, machine-readable results, cost ledger, failure log and limitations statement. Record seeds, hardware, software versions, input hashes and method versions. Store expected outputs separately from observed outputs. An independent reviewer should be able to reproduce the tests without relying on the method generator's assertions.

Suggested implementation modules (not existing paths): `representation`, `comparison`, `drdsa`, `pairwise`, `groups`, `ugdt`, `qualification`, `methods`, `verification`, `learning`, `temporal`, and `benchmarks`. Start with simple interfaces and replace implementations only when evidence justifies the complexity. A release manifest should map every claimed capability to its test and evidence status.

## 14. MBA and AI engineering research relay

MBA researchers contribute domain cases, objectives, stakeholder perspectives, constraints, plausible interventions and independent outcome criteria. AI engineers contribute structural representations, qualified mappings, algorithms, registries and reproducible evaluation. Joint teams transform narrative knowledge into candidate Management Method Assets, progressing from K0 narrative through K1 structural expression, K2 method proposal, K3 operational qualification, K4 independent verification and K5 growing method assets. These levels are not a mandatory linear workflow.

A minimal student project should deliver one baseline, one structured case, one candidate method, an independent verification contract, a failure scenario and a clear evidence status. Later cohorts may inherit prior assets conditionally, test them in new contexts, and preserve counterexamples. Whether this improves intergenerational learning is an open empirical question.

## 15. Release boundary and next steps

The v0.1.0 research release proposes the architecture and validation plan. The embedded fixture supports only selected deterministic properties. It does not establish end-to-end DRDSA, PSA persistence, distributed cooperation, learned mapping, autonomous method generation, computational superiority or longitudinal societal benefit.

The immediate engineering priority is E0–E3 with explicit contracts and a full-recomputation oracle. E4 should follow once the pairwise and group semantics are stable. E5–E6 should proceed through independently reviewed experiments, not through claims of maturity based on the number of registered objects.

Related documents: [Guiding Research Principles](GUIDING-RESEARCH-PRINCIPLES.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Benchmark and Evaluation Metrics](BENCHMARK-AND-EVALUATION-METRICS.md), and [Algorithm Registry](../registry/ALGORITHM-REGISTRY.md). The benchmark metrics document is a planned companion; repository-wide link resolution remains a release task.

> Build the smallest independently verifiable alignment loop, then learn how to grow its methods, structures, and freedom of evolution.
