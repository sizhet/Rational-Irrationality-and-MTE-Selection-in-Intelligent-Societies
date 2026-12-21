# EXT-002 — Higher-Order Alignment Residuals

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Version: v0.1.0 | Research extension | Status: proposed architecture with synthetic reference tests

## 1. Motivation

Pairwise Space Alignment (PSA) establishes qualified comparisons between independently evolving spaces. Unaligned AND (UA-AND) discovers confirmed shared residuals. Neither operation, by itself, establishes the feasibility of simultaneous intervention. A society may contain individually qualified methods whose composition is unqualified. Conversely, cooperation may create capabilities that no individual possesses.

This extension proposes Higher-Order Alignment Residuals (HOAR) as explicit objects of Structural Intelligence. The objective is not to centralize every decision but to make interaction-dependent constraints, opportunities and evidence addressable by growing method intelligence.

## 2. From pairwise alignment to composition

Let G be a nonempty group of Brain Units, with local states z_i and proposed actions x_i. Let c denote a pinned collective comparison contract. Local predicates L_i(z_i,x_i) and collective predicates J_k(G,z,x,c) have different responsibilities.

A collective execution candidate qualifies only if all applicable mandatory local and collective predicates pass. A known failure blocks execution; unresolved evidence yields UNKNOWN unless another gate already fails. Explicit nonapplicability is not missing evidence. Qualification is not authorization.

For a qualified numerical upper-bound predicate J_k: f_k(x) <= b_k, define the residual magnitude r_k = max(0, f_k(x)-b_k). For lower-bound predicates reverse the difference. Magnitudes with different units must not be added without a qualified evaluation contract.

For bounded evidence f in [l,u], an upper-bound gate passes when u <= b, fails when l > b, and otherwise remains unknown. A missing or unqualified bound is unknown. These bounds are not automatically statistical confidence intervals.

A higher-order residual is a confirmed discrepancy of a collective predicate whose evaluation depends on a composition of actions, states or relationships. It may coexist with local failures. A **pure interaction witness** is the stronger case in which the relevant proper subcompositions pass under a consistent restriction of the contract, but the full composition fails. Do not label a residual irreducibly higher-order merely because it was detected in a large group.

## 3. Shared residuals versus interaction residuals

UA-AND computes an intersection of qualified local residual sets. HOAR evaluates predicates of a composed candidate. The former answers what problems members have in common; the latter asks what problems or opportunities arise from their interaction.

| Object | Responsibility |
|---|---|
| PAR | Qualified pairwise comparison and history |
| PAG | Pinned group of comparable PARs |
| UGDT | Shared residuals and subgroup differences |
| HOAR | Composition-dependent discrepancy |
| Execution coalition | Qualified participants, commitments and resources |

A shared residual does not prove a shared cause. A shared cause does not prove a shared method. A shared method does not prove joint feasibility. A HOAR can arise even when the strict shared residual set is empty. An execution coalition may include independent verifiers who are not members of the shared residual group.

## 4. Families of higher-order residuals

| Family | Example | Candidate intervention |
|---|---|---|
| Resource | Concurrent demand exceeds capacity | Reservation or capacity expansion |
| Temporal | Individually valid actions miss a joint deadline | Rescheduling or intermediate delivery |
| Dependency | Required predecessor unavailable | Dependency repair or alternative path |
| Method interference | Two valid changes overwrite the same state | Isolation or transactional composition |
| Risk | Correlated exposures exceed a portfolio limit | Qualified diversification or exposure reduction |
| Governance | Combined disclosures exceed permission | Minimize disclosure or seek legitimate authorization |
| Distribution | Aggregate benefit hides an unacceptable burden | Reallocate commitments or decline cooperation |
| Verification | Local evidence cannot establish end-to-end quality | Independent collective verification |

These are proposed families, not an exhaustive taxonomy. A predicate can belong to multiple families. Preserve causal hypotheses separately from observed discrepancies. Do not infer blame from residual direction or membership.

## 5. Canonical synthetic case

Four Brain Units A, B, C and D compare their readiness against a common analytics objective. Under the same qualified contract, the states are:

| Key | A | B | C | D |
|---|---|---|---|---|
| certified_compute | U | U | U | U |
| interface | U | A | U | UNKNOWN |
| evidence_controls | A | U | A | U |

Strict UA-AND returns certified_compute for the root; AC additionally shares interface; BD additionally shares evidence_controls. A and C have a stipulated hardware shortage; B has a certification failure; D's cause is unknown. The shared hardware allocation method is therefore a candidate for AC, not automatically for the root.

Suppose A needs six certified slots and C needs five, each for four hours. A shared facility has ten slots. Each local reservation fits independently; concurrent execution requires eleven slots. The collective capacity residual is one slot. The relevant local gates pass in this simplified fixture, but the collective gate fails.

Independent execution costs 16 resource units. Shared execution costs 14 plus coordination cost c. At c=1 the potential saving is one; at c=3 the shared option costs one more. These comparisons assume equivalent outcomes and complete cost accounting, not merely equal nominal workloads.

A staged candidate reserves A during [0,4) and C during [4,8). Peak demand becomes six. With an eight-hour deadline it passes the modeled capacity and deadline gates. With a four-hour deadline it fails the temporal gate by four hours. A successful intervention in one perspective can create a new residual in another. The time intervals are half-open to avoid double-counting boundary occupancy.

## 6. Genuine three-way interaction

Consider three independently qualified actions, each demanding four slots, with capacity ten. Every pair consumes eight and passes. The triple consumes twelve and fails by two. This is a minimal failing group under the fixed additive nonnegative resource contract. Pairwise feasibility cannot establish triple feasibility.

Minimality is contract-relative: removing a participant must not silently change the capacity, deadline, objective or accounting semantics. For nonmonotone predicates, testing immediate subsets alone is insufficient to establish that every proper subset passes. A minimal failing witness is a diagnostic object, not necessarily a minimal sufficient execution coalition.

## 7. Structural representation

A candidate HOAR record has identity/version, collective contract, pinned participant and action versions, predicate, direction and magnitude, evidence and uncertainty, dependency references, witness membership, diagnostic hypotheses, intervention references, lifecycle and governance boundary.

```json
{
  "id": "HOAR-AC-CAPACITY-001",
  "version": 1,
  "contract": "COLLECTIVE-RESERVATION@1",
  "members": ["BU-A", "BU-C"],
  "actions": ["RESERVE-A@1", "RESERVE-C@1"],
  "predicate": "peak_certified_slots <= 10",
  "observed_fixture": 11,
  "residual": {"value": 1, "unit": "certified_slot"},
  "state": "UNALIGNED",
  "qualification": "FAIL",
  "family": "RESOURCE",
  "diagnosis": "CONCURRENT_RESOURCE_CONFLICT",
  "evidence_status": "SYNTHETIC_FIXTURE",
  "execution_authorized": false,
  "lifecycle": "ACTIVE"
}
```

Real records require provenance, validity intervals, permitted disclosure, mapping qualification and evidence references. UNKNOWN and stale records must remain distinguishable from resolved records. Changing the scope or retiring an action is not proof that a substantive discrepancy was repaired.

## 8. Hypergraph and secondary structure

Represent participants and action instances as vertices, and collective predicates as typed hyperedges. A hyperedge may connect more than two vertices, and multiple predicates may connect the same vertices. Keep resource-time indexes and dependency graphs as secondary structures rather than forcing all relationships into UGDT.

UGDT remains an exact organization of strict shared residuals under its own contract. A HOAR index can attach references to relevant nodes, overlapping groups or independent coalition objects. It must not imply subset monotonicity for arbitrary collective predicates. Resource overload is monotone under fixed capacity and nonnegative additive demand; complementarity, deadlines and conditional governance need not be.

Maintain reverse dependencies from actions, resources, evidence, contracts and participants to affected predicates. A changed action invalidates all dependent qualifications, including previously passing ones. Recompute against pinned versions and publish atomically. Full recomputation is the correctness oracle.

## 9. Recursive DRDSA

The collective candidate can itself become a comparison object. Its Rational Space expresses joint objectives and mandatory constraints; its Selection Space expresses available commitments, resources, permissions and evidence. This does not replace the independent spaces of members or create new authority.

```text
ALIGN_COLLECTIVE(candidate, budget):
    pin local and collective contracts, evidence and action versions
    qualify mappings and permitted access
    evaluate local and collective gates
    localize confirmed residuals and unresolved evidence
    retrieve or generate bounded diagnostic probes
    diagnose interaction hypotheses; retain counterexamples
    retrieve, weakly inherit, adapt or propose intervention methods
    qualify each candidate across all affected perspectives
    score only qualified candidates under a fixed evaluation contract
    request independent authorization and atomic reservations
    execute only an authorized candidate; independently verify outcomes
    record results, invalidate dependencies and update method lineage
    stop, defer or recurse within explicit resource and depth limits
```

RSI can revise a legitimate joint objective; SSI can add capacity or skills; CST can repair incompatible units or time semantics; ISG can generate a staged reservation or a new coordination structure. Residual origin does not uniquely determine intervention family. Mandatory rights and safety gates cannot be relaxed merely to obtain a passing score.

## 10. MTE and transition paths

MTE (Minimal Threshold Evolution) identifies viable entry conditions, not necessarily minimum change or global optimality. A collective pilot must have independently meaningful value, explicit boundaries and a verification contract. Future expansion is a candidate edge, not a present authorization.

For the staged reservation, a first verified four-hour task may be a useful intermediate state only if its standalone value, cost and dependencies qualify. If the second task is blocked, the first must not silently impose an obligation to continue. Requalify the remaining path after each observed transition.

Maintain threshold debt separately: deferred integration, additional coordination or future migration obligations may be accepted only when permitted and explicitly accounted for. Mandatory safety, consent and authorization cannot be deferred. Preserve exit, alternative providers and portability subject to legitimate commitments.

## 11. Growing collective method intelligence

A candidate mother method is `IMA-QUALIFIED-NONOVERLAPPING-RESERVATION-001`. Its child methods may address compute slots, inspection stations or loading docks. The reusable core is a resource-time feasibility predicate and reservation procedure, not a universal guarantee of success.

The eight-hour success fixture and four-hour failure fixture define an initial applicability envelope. Transfer requires compatible capacity units, workload equivalence, timing, switching costs, authority and verification. Store negative transfer evidence and preserve previous versions. Learning to discover interaction predicates, learning to repair them, and learning to improve these learning methods are distinct GAML responsibilities.

Knowledge sharing, method sharing and execution sharing remain independently qualified. A failed coalition need not terminate permitted knowledge or method exchange. A new collective method asset never inherits execution authority from its mother method.

## 12. Executable reference laboratory

The following dependency-free Python 3 program tests finite synthetic predicates. It does not execute reservations or infer causes.

```python
from itertools import combinations


def gate_upper(bounds, limit):
    if bounds is None:
        return 'UNKNOWN'
    lo, hi = bounds
    if lo > hi:
        raise ValueError('invalid bounds')
    return 'PASS' if hi <= limit else 'FAIL' if lo > limit else 'UNKNOWN'


def aggregate(gates):
    if not gates or any(g not in ('PASS', 'FAIL', 'UNKNOWN') for g in gates):
        raise ValueError('invalid mandatory gates')
    return 'FAIL' if 'FAIL' in gates else 'UNKNOWN' if 'UNKNOWN' in gates else 'PASS'


def peak(tasks):
    if any(start >= end or demand < 0 for start, end, demand in tasks):
        raise ValueError('invalid task')
    times = {t for start, end, _ in tasks for t in (start, end)}
    return max((sum(d for s, e, d in tasks if s <= t < e) for t in times), default=0)


def qualify(tasks, capacity=10, deadline=8, coord=1, consent=True, authorized=False):
    p = peak(tasks)
    finish = max((e for _, e, _ in tasks), default=0)
    gates = [gate_upper((p,p),capacity), gate_upper((finish,finish),deadline),
             gate_upper((14+coord,14+coord),16),
             'UNKNOWN' if consent is None else 'PASS' if consent else 'FAIL']
    q = aggregate(gates)
    return q, max(0,p-capacity), max(0,finish-deadline), q == 'PASS' and authorized


def minimal_failures(demands, capacity):
    # Exhaustive oracle, valid for this fixed nonnegative additive predicate.
    keys = tuple(demands)
    groups = [frozenset(g) for n in range(1,len(keys)+1) for g in combinations(keys,n)]
    failed = [g for g in groups if sum(demands[i] for i in g)>capacity]
    return {g for g in failed if not any(h < g for h in failed)}


concurrent = [(0,4,6),(0,4,5)]
staged = [(0,4,6),(4,8,5)]
assert peak(concurrent)==11
assert peak(staged)==6
assert qualify(concurrent)==('FAIL',1,0,False)
assert qualify(staged)==('PASS',0,0,False)
assert qualify(staged,deadline=4)==('FAIL',0,4,False)
assert qualify(staged,coord=3)[0]=='FAIL'
assert qualify(staged,consent=False)[0]=='FAIL'
assert qualify(staged,consent=None)[0]=='UNKNOWN'
assert qualify(concurrent,consent=None)[0]=='FAIL'
assert qualify(staged,authorized=True)[3] is True  # simulated dispatch flag only
assert gate_upper((9,11),10)=='UNKNOWN'
assert gate_upper((11,12),10)=='FAIL'
assert gate_upper((8,10),10)=='PASS'
assert gate_upper(None,10)=='UNKNOWN'
assert minimal_failures({'A':4,'B':4,'C':4},10)=={frozenset('ABC')}
assert minimal_failures({'A':6,'C':5},10)=={frozenset('AC')}
assert minimal_failures({'A':4,'B':4,'C':4},12)==set()
assert 16-(14+1)==1 and 16-(14+3)==-1
print('Concurrent:', qualify(concurrent))
print('Staged:', qualify(staged))
print('Short deadline:', qualify(staged,deadline=4))
print('Minimal triple witness:', sorted(next(iter(minimal_failures({'A':4,'B':4,'C':4},10)))))
print('All reference assertions passed.')
```

The dispatch flag is illustrative, not a security control. Production code must independently validate all gates, authenticate authorization, reserve resources atomically, handle concurrency and verify actual results. The fixture omits setup time and assumes nonnegative time coordinates, equivalent outcomes and fixed costs.

## 13. Computational economy and limits

For n participants, exhaustive nonempty subgroup enumeration has 2^n-1 candidates. Arbitrary interaction predicates can require combinatorial search. Do not claim that pairwise indexing removes this complexity. Bound search by resource overlap, dependency locality, observed conflicts and explicit budgets. Use solver-based conflict extraction when suitable; distinguish a sufficient conflict witness from a minimal one.

For m fixed resource intervals, a sweep over sorted start/end events computes peak additive demand in O(m log m) time; the simple reference oracle above is quadratic in the worst case. An indexed update visits affected predicates and dependencies, but actual requalification, communication, scheduling and verification costs must be included. No measured speedup is claimed.

## 14. Verification and comparative research

| Test | Expected result | Status |
|---|---|---|
| Concurrent AC | capacity residual 1 | Reference code |
| Staged AC | capacity residual 0 | Reference code |
| Short deadline | temporal residual 4 | Reference code |
| Excess coordination cost | FAIL | Reference code |
| Refusal or missing consent | FAIL or UNKNOWN | Reference code |
| Uncertain capacity evidence | UNKNOWN | Reference code |
| Triple-only failure | minimal ABC witness | Reference code |
| No authorization | no dispatch | Reference code |
| Stale reservation or concurrent update | invalidate and requalify | Future integration test |
| Cross-domain method transfer | independent qualification | Future empirical test |
| Privacy and burden distribution | no unauthorized disclosure or transfer | Future governance test |

Compare G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 growing alignment method learning. Within G3/G4, ablate the explicit HOAR index and recursive collective qualification. Use the same constraints, instances, budgets and evidence; never allow a baseline to violate mandatory gates. Measure missed interaction failures, false conflict diagnoses, total computation and coordination costs, verified outcomes, method reuse and preserved alternatives. Include held-out nonmonotone predicates and failed transfers.

## 15. Research relay

1. Can interaction signatures predict which collective predicates require evaluation without missing mandatory checks?
2. Can qualified hyperedge decomposition reduce recomputation while preserving exact results?
3. How can complementary capabilities be represented without treating every potential benefit as a confirmed commonality?
4. Can Two-Ways CCC help localize common risk drivers while preserving a separately qualified covariance model?
5. Can collective method learning discover useful intermediate structures under bounded search and legitimate governance?
6. How should distributed Brain Units negotiate disclosure, reservation, verification and revocation without a mandatory central authority?

These are hypotheses and engineering questions, not established comparative advantages.

## 16. Integration and conclusion

Read alongside RIMTE-011 (DRDSA), RIMTE-016 (shared intervention intelligence), RIMTE-018 (per-node intelligence), SPEC-006 (qualification), SPEC-010 (shared method qualification), EX-008 (supply chain), EX-009 (capital allocation), EX-011 (Brain Unit society), and EXT-001 (multi-granularity CCC). The next extension develops Intermediate Structure Generation as an explicit method family.

The proposed architecture extends alignment from isolated spaces to their compositions while preserving independent choice. Collective residuals become new learning seeds rather than reasons to abandon all cooperation. The reference laboratory establishes only the stated finite synthetic properties; autonomous discovery, distributed execution and empirical superiority remain open.

> Learn to align not only independent intelligent spaces, but also the new structures and constraints that emerge when they cooperate.
