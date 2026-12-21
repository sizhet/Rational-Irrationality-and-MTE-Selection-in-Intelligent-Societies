# EXT-006 — Offline Learning and Online Alignment

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Version: v0.1.0 | Research extension | Status: Proposed architecture with synthetic reference tests

## Abstract

This extension separates reusable alignment intelligence from computations that must remain sensitive to current evidence, resources, consent, and context. Offline learning abstracts mappings, residual signatures, diagnostic hypotheses, intervention skeletons, and qualification procedures from accumulated episodes. Online alignment uses these assets to localize current residuals, dispatch candidate methods, qualify them independently, and verify authorized interventions. Online counterexamples return to offline learning. The objective is not merely faster inference but growing method intelligence with bounded computational cost and preserved evolutionary freedom. The architecture integrates DRDSA, PSA, UA-AND, UGDT and GAML, and connects to NCII, MET, SISL, DSMEI and BUSI. All performance advantages remain hypotheses.

## 1. The responsibility boundary

Offline means computation outside the latency-critical alignment transaction; it need not mean disconnected, centralized, or infrequent. Online means computation against a current qualified snapshot. Both may occur within an autonomous Brain Unit. Neither implies a particular model architecture.

A learned prediction of applicability is not a qualification decision. A cached historical PASS is not current authorization. An offline method can suggest how to verify a condition, but cannot establish a current fact without appropriate evidence.

| Responsibility | Offline | Online |
|---|---|---|
| Perspective mapping | Learn candidate translation and loss profiles | Resolve current schema, units, scope and mapping qualification |
| Residual localization | Learn indexes and search policies | Compute current CCC and directional residuals |
| Diagnosis | Abstract causal hypotheses and counterexamples | Test hypotheses against local evidence |
| Intervention | Generate reusable method skeletons | Retrieve, adapt and qualify candidates |
| Group organization | Learn useful grouping drivers | Pin PAR/PAG snapshots and compute qualified intersections |
| Transition paths | Learn intermediate structures and fallback patterns | Requalify each next step against actual state |
| Learning control | Estimate transfer value and maintenance cost | Bound calls, record outcomes, invalidate stale dependencies |

## 2. Dual-plane architecture

```mermaid
flowchart TD
  E[Online episodes and counterexamples] --> O[Offline abstraction and learning]
  O --> C[Candidate versioned method assets]
  C --> T[Held-out tests and release qualification]
  T --> R[Registry and dispatch indexes]
  R --> L[Online residual localization]
  S[Current RS and SS snapshots] --> L
  L --> Q[Local qualification and authorization]
  Q --> X[Authorized execution]
  X --> V[Independent verification]
  V --> E
  Q --> E
```

The registry is a logical interface, not a compulsory central service. Each BU may maintain independent registries, publish selected method seeds, and decline external updates. Offline publication and online adoption are separate decisions.

## 3. Eight families of offline method learning

The GAML families provide a common organization:

1. Mapping: learn translation candidates and explicit information-loss boundaries.
2. Localization: learn search order, index partitions, and residual signatures.
3. Diagnosis: learn discriminating probes and cause hypotheses.
4. Intervention: abstract reusable RSI, SSI, CST and ISG skeletons.
5. Qualification: learn evidence collection and efficient gate ordering, not permission to weaken mandatory gates.
6. Transition path: learn staged structures, fallback paths and checkpoint placement.
7. Group organization: learn useful PAG candidates and bounded subgroup search.
8. Learning control: learn when to reuse, adapt, explore, retire or defer.

A mother method is a reusable skeleton with an applicability envelope. Child methods retain local constraints and evidence. Upward abstraction and lateral weak inheritance produce candidate assets, not automatic generalization guarantees.

## 4. Offline learning episode and publication contract

An episode records pinned RS/SS versions, comparison contract, mapping versions, residual class and direction, cause hypotheses, candidate method versions, qualification results, authorized execution references, independent verification results, cost ledger, counterexamples and disclosure boundaries. Missing evidence remains unknown. Rejected and unsuccessful candidates must be retained when permitted to reduce survivorship bias.

A proposed publication manifest:

```json
{
  "asset_id": "IMA-OFFLINE-RESERVATION-001",
  "version": 2,
  "parent_version": 1,
  "status": "PROPOSED",
  "method_family": "INTERVENTION",
  "signature": "shared_resource_shortfall",
  "required_context": ["capacity", "demand", "duration", "deadline"],
  "negative_transfer": ["deadline_shorter_than_staged_duration"],
  "training_episode_refs": ["SYNTHETIC-AC-001"],
  "held_out_evidence_refs": [],
  "execution_authority": "NONE",
  "synthetic_fixture": true
}
```

The manifest is illustrative, not a new normative schema. Publication requires structural validation, provenance, permitted disclosure, versioned dependencies, and an explicit evidence status. Production promotion additionally requires appropriate held-out evaluation and approval. A candidate can remain useful for exploration without being promoted.

## 5. Online alignment and dispatch

Given current state Z, trigger and budget:

```text
ONLINE_ALIGN(Z, trigger, budget):
  pin current snapshots and comparison contracts
  localize affected PARs, PAGs and UGDT nodes
  qualify mappings and compute directional residuals
  retrieve bounded candidate methods by residual signature
  include local alternatives and permitted novel proposals
  adapt candidates to current context
  evaluate mandatory gates as PASS / FAIL / UNKNOWN
  score only qualified candidates under a fixed evaluation contract
  if no qualified candidate: defer or qualify a bounded probe
  recheck versions, consent, resources and authority
  execute only with independent authorization
  independently verify outcome and update affected structures
  append permitted learning episode, including failures
```

The online system may use a deterministic differential-tree index, SQL queries, approximate nearest-neighbor retrieval, or learned ranking. Approximate retrieval can omit useful methods; a bounded fallback or explicit incomplete-search status is necessary. A learned score is never a substitute for mandatory checks.

## 6. In-situ computation and cross-space Mountain-Echo

Caller-side mapping translates a qualified calling perspective into a respondent's supported perspective. The respondent computes permitted local facts in situ and returns qualified echoes with scope, evidence, version and expiry. Raw data need not leave the respondent. Nonresponse, refusal and withheld information remain distinct from confirmed absence.

Offline learning can improve calling drivers, routing and translation candidates. Online handshaking still establishes current disclosure and interface permissions. Grouping qualified echoes produces PARs and PAGs; UA-AND and UGDT organize common residuals. An alignment group is not a coalition, and a coalition is not execution authority.

## 7. Secondary structures and incremental maintenance

Following SISL, the primary alignment structures retain exact comparison semantics. Secondary structures may include signature indexes, reverse dependency indexes, mapping caches, learned dispatch policies, resource-time indexes and counterexample postings.

For k changed indexed entries, a affected dependencies and q requalification work, a candidate incremental cost is O(k+a+q), excluding mapping, communication, model inference, execution and global constraints. This is a conditional accounting expression, not a measured speedup. Dense dependencies may erase locality advantages.

A dependency change marks derived records stale or replaces them atomically. Group queries pin versions and never mix snapshots silently. Full recomputation provides a consistency oracle. Cache eviction and rollback must preserve provenance; a rollback does not restore expired consent or old resource availability.

## 8. Learning architectures and comparative responsibility

| Mechanism | Candidate comparative responsibility | Boundary |
|---|---|---|
| LLM | Narrative interpretation, method proposal, explanation | Outputs require qualification |
| ANN retrieval | Candidate semantic neighborhood search | Approximation and distribution shift |
| Transformer | Learn mapping, dispatch or scoring policies | No automatic evidence or authority |
| Differential tree | Localized exact structural comparison | Depends on qualified partitions and indexes |
| SQL / rules | Explicit predicates, joins and gate checks | Requires correct schema and semantics |
| Solver | Joint resource and scheduling feasibility | Model assumptions and complexity |
| Human / independent verifier | Domain evidence, consent and outcome review | Explicit responsibility and conflicts of interest |

A small stable problem may be best served by a direct solver. Hybridization is justified only by measured benefits under comparable conditions. Offline training data must not leak held-out cases into evaluation.

## 9. Computational economy and amortization

Let F be incremental offline investment, b the full per-query baseline cost, and o the full per-query online cost with learned assets. Under stationary equivalent outcomes and fixed costs:

`C_baseline(N) = N*b`

`C_hybrid(N) = F + N*o`

`Saving(N) = N*(b-o) - F`

If b > o, strictly positive savings require N > F/(b-o). If b <= o and F >= 0, no positive savings occur under this model. For F=12, b=4, o=2, six queries break even and seven yield a positive saving of 2 synthetic cost units.

Real accounting includes representation, data acquisition, mapping, training, index construction, retrieval, adaptation, verification, communication, maintenance, recovery, and amortized infrastructure. With drift, use time-indexed costs and equivalent outcome constraints. Do not count reduced verification or suppressed dissent as savings. Compare tail latency and resource use as well as total cost.

## 10. Canonical synthetic alignment experiment

| Predicate | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | UNKNOWN |
| Evidence controls | A | U | A | U |

The strict root contains compute. AC additionally shares interface; BD shares evidence. A and C have a stipulated hardware shortage, B a certification failure, and D an unknown cause. A learned hardware method is therefore a candidate for A/C only. D's newly qualified interface echo changes AD but not the root; this is evidence discovery, not substantive alignment growth.

A and C require 6 and 5 units of capacity for four hours each. Capacity is 10. Concurrent execution fails by one unit; nonoverlapping execution has peak 6 and duration eight hours. A four-hour deadline blocks the staged method. Offline learning records the deadline counterexample in version 2; online checks the current deadline regardless of the version's ranking. No execution is authorized in this fixture.

## 11. Dependency-free Python reference experiment

```python
from itertools import combinations

rows = {
    'A': {'compute':'U', 'interface':'U', 'evidence':'A'},
    'B': {'compute':'U', 'interface':'A', 'evidence':'U'},
    'C': {'compute':'U', 'interface':'U', 'evidence':'A'},
    'D': {'compute':'U', 'interface':'?', 'evidence':'U'},
}
keys = tuple(rows['A'])

def common(group):
    if not group or len(set(group)) != len(group):
        raise ValueError('nonempty unique membership required')
    return {k for k in keys if all(rows[i][k]=='U' for i in group)}

def oracle(group):
    return set.intersection(*[{k for k,v in rows[i].items() if v=='U'}
                              for i in group])

def check_groups():
    for n in range(1,5):
        for g in combinations(rows,n):
            assert common(g)==oracle(g)

check_groups()
assert common('ABCD')=={'compute'}
assert common('AC')=={'compute','interface'}
assert common('BD')=={'compute','evidence'}
assert common('AD')=={'compute'}
rows['D']['interface']='U'  # qualified synthetic echo
check_groups()
assert common('AD')=={'compute','interface'}
assert common('ABCD')=={'compute'}

causes={'A':'hardware','B':'certification','C':'hardware','D':None}
coverage={i for i,c in causes.items() if c=='hardware'}
assert coverage=={'A','C'}

def qualify(staged, capacity, deadline, evidence=True, authority=False):
    if capacity is None or deadline is None or evidence is None:
        return ('UNKNOWN', None, None, False)
    peak, duration = (6,8) if staged else (11,4)
    resource_gap=max(0,peak-capacity)
    time_gap=max(0,duration-deadline)
    status='FAIL' if resource_gap or time_gap or not evidence else 'PASS'
    return status,resource_gap,time_gap,status=='PASS' and authority

assert qualify(False,10,8)==('FAIL',1,0,False)
assert qualify(True,10,8)==('PASS',0,0,False)
assert qualify(True,10,4)==('FAIL',0,4,False)
assert qualify(True,None,8)[0]=='UNKNOWN'
assert qualify(True,10,8,evidence=None)[0]=='UNKNOWN'
assert qualify(True,10,8,evidence=False)[0]=='FAIL'
# Authority flag is only a simulated input, not actual permission.
assert qualify(True,10,8,authority=True)[3]

registry={1: {'status':'PROPOSED','counterexamples':()}}
registry[2]={'status':'PROPOSED','parent':1,
             'counterexamples':('deadline_4',)}
assert registry[1]['counterexamples']==()
assert registry[2]['parent']==1
# Current checks are mandatory for both versions.
for version in registry:
    assert qualify(True,10,4)[0]=='FAIL'

def saving(n, F=12, b=4, o=2):
    return n*(b-o)-F
assert saving(5)==-2 and saving(6)==0 and saving(7)==2
assert saving(100,b=2,o=2)==-12
print('Root:', sorted(common('ABCD')))
print('Method coverage:', sorted(coverage))
print('Staged:', qualify(True,10,8))
print('Deadline counterexample:', qualify(True,10,4))
print('Savings at N=6,7:', saving(6), saving(7))
print('All reference assertions passed.')
```

The code checks finite-set semantics, a stipulated cause partition, simplified resource/time gates and cost arithmetic. It does not train a model, implement a distributed registry, or establish actual method transfer. The authority flag is a fixture only. Production qualification requires all mandatory gate families; the simplified function is not a production qualification engine.

## 12. Release, drift and rollback

Use immutable method versions and a candidate-to-active promotion policy. Shadow evaluation must not dispatch interventions. A local adoption decision pins a version and records its applicable scope. Monitor mapping errors, missed candidates, qualification failures, latency, cost and negative transfer. Drift may trigger requalification, fallback to deterministic search, suspension or retirement. A version change is not itself evidence of improved intelligence.

Online learning may update local indexes or record candidate methods within bounded authority. Changes to mandatory safety or governance policies require their own legitimate review process. Offline learning must not silently redefine objectives, thresholds or evidence standards.

## 13. Growth accounting and evolutionary freedom

Distinguish discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. A faster search or newly discovered residual is not necessarily improved alignment. Maintain a fixed evaluation contract when comparing substantive growth.

Record threshold debt separately by category, owner, due date, and verified repayment. Deferred noncritical work may make an intermediate structure feasible; mandatory gates cannot be deferred. A learned dispatch policy should preserve alternative methods, portability, refusal, exit and independent exploration. Registry concentration and opaque rankings are possible sources of lock-in.

## 14. Comparative validation roadmap

Use G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 GAML. Within G4 compare cold-start online discovery, offline retrieval with fixed assets, and versioned feedback learning. Hold cases, evidence, mandatory constraints, budgets and outcome criteria constant. Separate training, validation and held-out transfer cases by lineage or domain to prevent leakage.

Measure full lifecycle cost, online p50/p95 latency, candidate recall, qualification error, verified outcomes, transfer failures, maintenance cost, stale-record detection, and freedom-preserving alternatives. Report uncertainty and negative results. Test sparse and dense dependencies, changing schemas, adversarial echoes, expired permissions and concurrent reservations. Compare with competent direct solvers and simple caches.

Hypotheses: reusable signatures reduce discovery cost after amortization; counterexamples improve held-out dispatch without weakening qualification; local dependency maintenance reduces work when changes are sparse; decentralized in-situ computation can reduce disclosure and communication under qualified contracts. Each may fail under drift, poor mapping, high maintenance cost or dense coupling.

## 15. Open residuals and relay

- How should offline abstraction choose granularity without erasing applicability boundaries?
- Can learned routing improve candidate recall at fixed communication budgets?
- When does index maintenance outweigh incremental search savings?
- How can independent BUs share negative evidence without disclosing protected information?
- How can method learning remain open-ended while bounding proliferation and preserving alternatives?
- Can successive MBA cohorts accumulate reusable method assets with independently measured transfer benefits?

## 16. Related repository assets

- [RIMTE-019 — Growing Alignment Method Learning](../papers/RIMTE-019-Growing-Alignment-Method-Learning.md)
- [SPEC-012 — Growing Alignment Learning Loop](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md)
- [EXT-004 — Cross-Space Mountain-Echo Intelligence](EXT-004-Cross-Space-Mountain-Echo-Intelligence.md)
- [EXT-005 — Weak Inheritance of Intervention Methods](EXT-005-Weak-Inheritance-of-Intervention-Methods.md)
- [EX-012 — From MBA Case to Self-Evolving AI System](../examples/EX-012-From-MBA-Case-to-Self-Evolving-AI-System.md)

Conceptual interfaces: NCII (weak inheritance), MET (Method Evolution and Transfer), SISL (secondary structures), DSMEI (cross-system calling), BUSI (collective learning), EFI (evolutionary freedom). MTE denotes Minimal Threshold Evolution, not MET. Repository links are planned relative references pending release-wide verification.

## Conclusion

Learn offline what can be reused; compute online what must be true now. Return current evidence and counterexamples to learning, without confusing learned applicability with present qualification or authority. The intended result is a growing society of method intelligence, not merely a faster static decision engine.
