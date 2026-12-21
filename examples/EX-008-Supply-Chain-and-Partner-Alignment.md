# EX-008 — Supply Chain and Partner Alignment

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Version: v0.1.0 | Type: MBA engineering laboratory | Status: synthetic, proposed

## 1. Purpose

This laboratory extends EX-001–007 from intra-enterprise alignment to cooperation among autonomous firms. It integrates Dual-Residual Driven Space Alignment (DRDSA), Pairwise Space Alignment (PSA), Unaligned AND (UA-AND), Unaligned Group Differential Trees (UGDT), and Growing Alignment Method Learning (GAML). DSMEI supplies the Calling–Echoing–Grouping interaction pattern; BUSI supplies progressive handshaking and structural cooperation contracts.

MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. A feasible entry is not necessarily optimal, legitimate, or sustainable. The laboratory follows Story + Rules + Algorithm + Verification + Relay Questions.

## 2. Story: a resilient replenishment network

A fictional manufacturer M wants reliable replenishment for a component family. Four independent suppliers A, B, C and D have different capacities, certification processes, interfaces, and willingness to disclose information. M proposes a replenishment service with a common delivery window, certified capacity and auditable evidence. Suppliers may decline participation or propose alternative terms. M does not own their resources or acquire authority by discovering their residuals.

The initial rational plan assumes simultaneous deliveries. A and C suggest staggered deliveries with a buffer. B reports that certification, rather than equipment, limits its usable capacity. D has not supplied enough evidence to diagnose its constraint. The objective is to discover a qualified, economical path while preserving supplier autonomy and service quality.

## 3. Rules: dual-space representation

The buyer's Rational Space RS contains objectives, knowledge, methods, perspectives, evidence, constraints and evaluation. Each supplier's Selection Space SS_i contains acceptance, capabilities, resources, thresholds, dependencies, governance and history. Each supplier may also maintain its own RS; the buyer has its own SS. The anchor is a comparison role, not an authority hierarchy.

Use contract SC-CMP-01@1: component family X, one planning week, certified lots per four-hour slot, same quality specification and delivery deadline. Compare only disclosed, qualified projections. Raw production capacity is not certified deliverable capacity. Calendar, lot size, certification scope, and transport constraints must be mapped explicitly.

Four alignment states are A (aligned), U (confirmed unaligned), ? (unknown), and N (not applicable). Unknown is not failure, and absence of disclosure is not absence of capability. Mandatory quality, safety, legal, and authority gates cannot be traded against savings.

## 4. Progressive digital handshaking

1. Calling: M publishes a scoped replenishment need and requests permitted capability descriptions.
2. Echoing: suppliers return versioned capability profiles, constraints, evidence references and disclosure permissions.
3. Mapping: the caller proposes translations from supplier schemas into SC-CMP-01; suppliers confirm or challenge their meaning.
4. Qualification: check semantics, metrics, granularity, time/context, evidence and governance.
5. Grouping: organize qualified pairwise records and common residuals. No commitment follows automatically.
6. Negotiation: propose methods and terms; obtain independent local and joint qualification before commitments.

A minimal handshaking profile includes party ID, schema version, supported perspectives, units, interface, validity window, evidence references, allowed uses, and revocation conditions. Commercially sensitive details may remain local; a qualified attestation may suffice. A withheld field remains unknown when no adequate attestation exists.

## 5. Pairwise alignment and common residuals

The following synthetic fixture assumes qualified comparison semantics. It does not assert real supplier performance.

| Perspective | A | B | C | D |
|---|---|---|---|---|
| Certified capacity | U | U | U | U |
| Order interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

Create PAR-A through PAR-D, each pinning RS, SS, mapping, contract and evidence versions. Form PAG-ROOT={A,B,C,D}, PAG-AC, PAG-BD and overlapping PAG-AD. Group membership is not a purchase commitment.

For nonempty qualified group G, C(G) is the intersection of confirmed substantive residual sets. ROOT={capacity}; AC={capacity,interface}; BD={capacity,evidence}; AD={capacity}. The interface state for AD is unresolved. If D subsequently provides qualified evidence of interface mismatch, AD gains interface; ROOT does not, because B is aligned. This is discovery, not necessarily physical deterioration.

Under the same pinned contract, D(H|G)=C(H) minus C(G) for subgroup H. AC inherits capacity exactly and adds interface. BD adds evidence. Overlapping groups must not double-count supplier capacity or costs. An empty group is invalid; N excludes the key from common scope rather than silently dropping the member.

## 6. DRDSA: from residual to method

| Supplier | Capacity cause fixture | Equipment expansion applicability |
|---|---|---|
| A | Equipment bottleneck | PASS |
| B | Certification bottleneck | FAIL |
| C | Equipment bottleneck | PASS |
| D | Unknown | UNKNOWN |

A common residual is a calling driver, not proof of a common cause. A generic diagnostic method can be shared across all four parties; an equipment method is locally applicable only to A and C in this fixture. D may authorize a bounded diagnostic probe. B needs certification remediation, not more equipment.

Four intervention families are available:

- RSI: revise the buyer's delivery design when evidence shows simultaneous delivery is unnecessary.
- SSI: improve supplier capacity or certification, with supplier approval.
- CST: translate order schemas and certification terminology.
- ISG: generate a staged replenishment arrangement with a verified buffer and separate delivery slots.

The supplier may propose an SS-originating capability, such as a reusable packaging system omitted from the buyer's design. Evaluate it as a candidate RSI opportunity, not automatically as an alignment defect.

## 7. Cooperation economy and higher-order residual

A and C need six and five certified lots respectively. A shared inspection and consolidation facility can process ten lots per slot. Each supplier passes its individual capacity check, but simultaneous use requires eleven lots. The collective margin is 10−11=−1; the higher-order residual is one lot.

Assume independent service costs eight units per supplier. Shared service costs twelve fixed units plus one per supplier plus coordination cost c. For equivalent verified service, potential savings are 16−(14+c)=2−c. At c=1, savings are one; at c=3, sharing costs one more. These are illustrative costs, not estimates from market data.

| Candidate | Cost | Peak demand | Capacity | Budget (16) |
|---|---:|---:|---:|---|
| Independent facilities | 16 | separate 6 and 5 | separate qualified facilities | PASS |
| Concurrent shared facility | 15 | 11 | 10 | PASS |
| Expanded shared facility | 17 | 11 | 12 | FAIL |
| Staggered shared facility | 15 | 6 | 10 | PASS |

The concurrent option fails capacity despite potential savings. The staggered option assumes two nonoverlapping four-hour slots within an eight-hour deadline and an approved buffer. It must independently pass delivery, quality, inventory, consent, and reservation gates. If the deadline is four hours, staggering fails. The cost of the buffer is assumed included in the fixture; in practice it must be measured, including spoilage and financing.

## 8. MTE entry and structural contract

A minimal sufficient execution coalition for the staggered plan contains A, C and the facility operator F, with buyer approval and independent quality verification as external gates. It is inclusion-minimal under the specified roles, not necessarily the globally smallest coalition. B and D remain free to pursue other arrangements.

Propose a one-week reversible pilot. Its contract pins the parties, resource reservations, delivery slots, cost allocation, quality criteria, acceptance evidence, expiration, abort rules, dispute process and compensation. Knowledge sharing, method sharing and joint execution are separate permissions. No party is authorized to execute merely because a method qualifies.

```json
{
  "id": "SC-EC-ACF-001",
  "version": 1,
  "status": "PROPOSED",
  "comparison_ref": "SC-CMP-01@1",
  "members": ["A", "C", "F"],
  "reservations": [
    {"party": "A", "start_hour": 0, "end_hour": 4, "lots": 6},
    {"party": "C", "start_hour": 4, "end_hour": 8, "lots": 5}
  ],
  "capacity_per_slot": 10,
  "deadline_hour": 8,
  "budget": 16,
  "estimated_cost": 15,
  "verification_ref": "SC-VC-001@1",
  "execution_authorized": false,
  "synthetic_fixture": true
}
```

The verification contract requires certified quality, delivery of all eleven lots by the deadline, measured total cost within budget, and no unauthorized disclosure or reservation conflict. A failed pilot triggers diagnosis, compensation or safe termination; expansion requires new qualification. Do not assume the pilot guarantees a future contract.

## 9. Reference algorithm

```text
ALIGN_SUPPLY_NETWORK(request, budget):
    call permitted partners; receive scoped echoes
    qualify caller-side mappings and pin snapshots
    compute dual residuals; publish versioned PARs
    form bounded PAG candidates; compute strict UA-AND
    organize subgroup differentials in UGDT
    diagnose member causes; retrieve/adapt/generate methods
    qualify local methods; preserve unknown and refusal
    propose execution coalitions and reservation schedules
    evaluate all mandatory joint gates
    if blocked: record higher-order residual; propose bounded ISG
    score only qualified alternatives using full costs
    obtain separate authorization; recheck snapshots and reservations
    execute only within the contract; independently verify outcomes
    record experience and counterexamples; invalidate dependencies
    publish permitted learning seeds and requalify next stage
```

Generation, execution and verification remain separate responsibilities. A stale reservation or withdrawn authorization blocks dispatch. Concurrent reservation updates require atomic conflict checking in a real implementation.

## 10. Executable Python laboratory

Python 3 standard library only. This deterministic model tests set operations, local method coverage, schedule capacity and selected gates. It does not perform actual procurement.

```python
from itertools import combinations

rows = {
    'A': ('U', 'U', 'A'), 'B': ('U', 'A', 'U'),
    'C': ('U', 'U', 'A'), 'D': ('U', '?', 'U')
}
keys = ('capacity', 'interface', 'evidence')

def common(group, data):
    if not group:
        raise ValueError('empty group')
    return {k for j, k in enumerate(keys)
            if all(data[i][j] == 'U' for i in group)}

def oracle(group, data):
    if not group:
        raise ValueError('empty group')
    return set.intersection(*[
        {k for k, s in zip(keys, data[i]) if s == 'U'}
        for i in group])

root = common('ABCD', rows)
assert root == {'capacity'}
assert common('AC', rows) - root == {'interface'}
assert common('BD', rows) - root == {'evidence'}
assert common('AD', rows) == {'capacity'}
for n in range(1, 5):
    for g in combinations(rows, n):
        assert common(g, rows) == oracle(g, rows)
        assert root <= common(g, rows)
updated = dict(rows, D=('U', 'U', 'U'))
assert common('AD', updated) == {'capacity', 'interface'}
assert common('ABCD', updated) == root
try:
    common('', rows)
except ValueError:
    pass
else:
    raise AssertionError('empty group accepted')

local = {'A': 'PASS', 'B': 'FAIL', 'C': 'PASS', 'D': 'UNKNOWN'}
coverage = {i for i, q in local.items() if q == 'PASS'}
assert coverage == {'A', 'C'}

def schedule(staggered, capacity=10, deadline=8, coord=1,
             budget=16, consent=True, quality=True, reserved=True,
             fresh=True, authorized=False):
    slots = [(0, 4, 6), (4 if staggered else 0,
                         8 if staggered else 4, 5)]
    times = sorted({t for start, end, _ in slots for t in (start, end)})
    peak = max(sum(q for s, e, q in slots if s <= t < e) for t in times)
    cost = 14 + coord
    gates = [peak <= capacity, max(e for _, e, _ in slots) <= deadline,
             cost <= budget, consent, quality, reserved, fresh]
    return {'peak': peak, 'residual': max(0, peak-capacity),
            'saving': 16-cost, 'qualified': all(gates),
            'dispatch_permitted_fixture': all(gates) and authorized}

concurrent = schedule(False)
staged = schedule(True)
assert concurrent['residual'] == 1 and not concurrent['qualified']
assert staged['peak'] == 6 and staged['qualified']
assert not staged['dispatch_permitted_fixture']
assert schedule(True, authorized=True)['dispatch_permitted_fixture']
assert not schedule(True, deadline=4)['qualified']
assert not schedule(True, coord=3)['qualified']
assert not schedule(True, consent=False)['qualified']
assert not schedule(True, quality=False)['qualified']
assert not schedule(True, reserved=False)['qualified']
assert not schedule(True, fresh=False)['qualified']
assert schedule(True, coord=2)['saving'] == 0
print('Root:', sorted(root))
print('Method coverage:', sorted(coverage))
print('Concurrent residual:', concurrent['residual'])
print('Staggered peak:', staged['peak'])
print('Staggered qualified:', staged['qualified'])
print('Dispatch permitted:', staged['dispatch_permitted_fixture'])
print('All laboratory assertions passed.')
```

## 11. Verification and counterexamples

| ID | Scenario | Expected result | Coverage |
|---|---|---|---|
| T01 | Root strict AND | capacity only | Code |
| T02 | AC differential | interface | Code |
| T03 | BD differential | evidence | Code |
| T04 | D unknown | AD interface not confirmed | Code |
| T05 | D evidence discovery | AD gains interface, root unchanged | Code |
| T06 | Empty group | reject | Code |
| T07 | All nonempty subgroups | oracle equality and monotonicity | Code |
| T08 | Heterogeneous causes | equipment coverage AC | Code fixture |
| T09 | Concurrent demand 11 | residual 1, blocked | Code |
| T10 | Staggered demand | peak 6 | Code |
| T11 | Deadline four hours | blocked | Code |
| T12 | Coordination cost three | budget fails | Code |
| T13 | Refusal | blocked | Code |
| T14 | Quality failure | blocked | Code |
| T15 | Reservation conflict | blocked | Code fixture |
| T16 | Stale snapshot | blocked | Code fixture |
| T17 | Missing authorization | no dispatch | Code fixture |
| T18 | Break-even cost | zero savings | Code |
| T19 | Incompatible lot units | mapping rejected | Future implementation |
| T20 | Actual pilot fails quality | compensation and learning event | Future implementation |
| T21 | Simultaneous reservation races | atomic conflict resolution | Future implementation |
| T22 | Supplier withdraws disclosure | invalidate dependent records | Future implementation |

Boolean gates are deliberately simplified. A production implementation must distinguish FAIL from UNKNOWN and retain evidence, validity and provenance. Code assertions verify only the stated synthetic model.

## 12. Management Method Asset and learning

Create MMA-SC-STAGGERED-001 as PROPOSED, with nine responsibilities: identity/version; problem signature (shared capacity conflict); applicability envelope (flexible delivery window, qualified buffer); method core (nonoverlapping reservation); adaptation interface (lot sizes, durations, deadlines); execution contract template; verification contract template; learning history; governance boundaries.

The mother method may generalize to inspection, warehouse docks or transport slots. Child methods adapt local deadlines and resource semantics. A four-hour deadline is a negative-transfer counterexample. Evidence from one facility is not proof for another; authority never inherits. Record a synthetic learning episode with the initial residual, method candidate, predicted outcome, fixture result, cost, counterexample and dependencies. Do not promote it to field-verified status.

GAML learns mapping, localization, diagnosis, intervention, qualification, transition paths, group organization and learning control. Offline abstraction may propose reusable scheduling patterns; online dispatch must requalify current constraints. Compare retrieval plus adaptation and maintenance costs with independent discovery.

## 13. Threshold debt and evolutionary freedom

A cheap exclusive facility contract may defer migration costs, create supplier dependency, or transfer inventory burden to a weaker partner. Record any actual deferred obligations by owner, units, due date, evidence and repayment condition. Do not treat all future costs as debt. Mandatory quality or legal compliance cannot be deferred. Evaluate portability, alternative suppliers, exit terms, buffer ownership and reversibility independently of cost savings. A supplier's refusal is a valid outcome, not a defect to eliminate.

## 14. Benchmark design

Compare G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 GAML on identical demand, evidence, authority, constraints and budgets. Include competent scheduling and constraint-programming baselines. Measure alignment quality, full computational cost, intervention economy, reuse, collective feasibility, evolutionary freedom and learning efficiency. Include mapping, coordination, reservation, verification, maintenance and recovery costs. Test held-out networks with different deadlines and failure modes. This laboratory supplies no measured performance advantage.

## 15. MBA and AI engineering relay

MBA participants specify supplier incentives, service-level equivalence, cost allocation, operational constraints and independent outcome criteria. AI engineers implement typed contracts, mapping qualification, PAR/PAG indexes, scheduling solvers, event logs and method lineage. Jointly compare conventional procurement optimization with the growing method architecture. Deliver a reproducible dataset, baseline, candidate MMA, negative cases and evidence report.

## 16. Relay questions

1. When does residual-driven partner discovery outperform conventional supplier segmentation after full costs?
2. Can caller-side mapping learn from permitted attestations without collecting sensitive raw data?
3. How should shared savings and buffer risks be allocated to sustain voluntary cooperation?
4. Can a learned scheduling mother method transfer to a new network without negative transfer?
5. How should overlapping coalitions reserve resources without double counting?
6. Which intermediate contracts preserve alternatives while meeting current delivery thresholds?

## 17. References within the repository

- [DRDSA specification](../specs/SPEC-004-Dual-Residual-Driven-Alignment-Algorithm.md)
- [MTE qualification](../specs/SPEC-006-MTE-Qualification-and-Intervention-Scoring.md)
- [UA-AND](../specs/SPEC-009-Unaligned-AND-Operator.md)
- [Shared method qualification](../specs/SPEC-010-Shared-Residual-and-Method-Qualification.md)
- [UGDT](../specs/SPEC-011-Unaligned-Group-Differential-Tree.md)
- [GAML](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md)
- [BUSI and growing organization intelligence](../papers/RIMTE-023-Brain-Unit-Societies-and-Growing-Organization-Intelligence.md)

These are planned repository-relative references; resolve them during release checks.

> Learn how independent partners can discover and verify cooperation without surrendering their independent choices or future paths of evolution.
