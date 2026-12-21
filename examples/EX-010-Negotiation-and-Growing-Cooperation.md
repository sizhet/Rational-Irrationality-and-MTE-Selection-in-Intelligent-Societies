# EX-010 — Negotiation and Growing Cooperation

**RIMTE-SI | v0.1.0 | MBA and AI Engineering Laboratory**  
**Status:** Proposed teaching example with executable synthetic tests; not empirical evidence.

## 1. Story: From a price dispute to a growing partnership

A manufacturer M needs reliable component deliveries. Supplier S needs predictable demand, manageable working capital and freedom to serve other customers. M initially requests 100 units per period at a price of 9 credits per unit. S initially requests 11 credits. A conventional negotiation might concentrate on splitting the price difference. Neither offer, however, establishes whether the delivery schedule, payment timing, certification and capacity commitments are jointly feasible.

The parties discover that a smaller, independently useful pilot could establish delivery evidence before either commits to a larger relationship. A deposit can reduce S's working-capital requirement, while a nonexclusive, time-limited reservation can protect both parties' future choices. These are candidate methods, not reasons to compel agreement.

Two other suppliers T and U are potential partners. Their presence allows the laboratory to distinguish collective knowledge discovery from actual collective execution. All numbers, preferences and outcomes below are synthetic. Credits are abstract accounting units, not market prices.

## 2. Learning objectives

Students should be able to represent independent rational and selection spaces, qualify cross-system comparisons, identify directional residuals, discover shared residuals across partner relationships, generate alternative contract structures, test noncompensatory gates, and preserve independently verified experience as reusable management method assets.

The laboratory connects ALG-001 DRDSA, ALG-002 PSA and ALG-003 UA-AND with DSMEI Calling–Echoing–Grouping and BUSI progressive handshaking. MTE means **Minimal Threshold Evolution**; MET means **Method Evolution and Transfer**. They are distinct research concepts.

## 3. Independent dual spaces

| Perspective | M's rational objective | S's rational objective | Selection-space constraint |
|---|---|---|---|
| Delivery | Reliable supply | Predictable workload | Certified capacity and delivery window |
| Price | Affordable procurement | Sustainable margin | Budget and production cost |
| Cash flow | Preserve liquidity | Fund production | Deposit and working-capital limits |
| Evidence | Verified quality | Proportionate review burden | Certification and independent acceptance |
| Freedom | Alternative suppliers | Nonexclusive business | Exit and portability terms |

Each party owns its own RS and SS. A caller's rational anchor is a comparison role, not a claim of superior rationality. S may reveal information that changes M's original objective. Neither party is required to disclose confidential internal data: a qualified predicate or bounded attestation may suffice.

## 4. Progressive handshaking and mapping

The proposed protocol proceeds from discovery to profile exchange, qualified comparison, bounded exploration, negotiated proposal, independent authorization, execution and verification. Each step may stop without proceeding to the next. Silence is not consent.

A Digital Handshaking Profile identifies supported perspectives, units, time windows, disclosure permissions, evidence types, available interfaces and authority boundaries. M, as caller, bears responsibility for mapping its delivery and payment concepts to S's disclosed schema. S independently checks the meaning of commitments it receives. A reverse mapping is not assumed to be the inverse of the forward mapping.

Qualification covers semantics, metrics, granularity, context/time, evidence and governance. For example, 60 units per week cannot be compared directly with 60 units per month. An undisclosed capacity is UNKNOWN, not zero. A withdrawn permission invalidates dependent comparisons.

## 5. Pairwise alignment and directional residuals

Use a fixed pilot comparison contract with three predicates: financing readiness, order interface compatibility and evidence controls. The following matrix is a teaching fixture after qualified mapping.

| Predicate | PAR-M-S | PAR-M-T | PAR-M-U |
|---|---|---|---|
| Financing readiness | U | U | U |
| Order interface | U | A | U |
| Evidence controls | A | U | UNKNOWN |

A means aligned; U means confirmed unaligned. UNKNOWN is neither. Positive CCC and predicate alignment are separate concepts. Mutual absence may satisfy an equality predicate without creating positive commonality.

For S, the buyer's desired volume exceeds currently certified capacity: an RS-originating shortfall. S's disclosed ability to reserve a smaller production slot is a candidate SS-originating opportunity not represented in M's original plan. A surplus is not automatically a violation. Its interpretation depends on the comparison contract.

Each PAR pins space snapshots, mapping, evidence, contract, directional residuals, dependencies and history. Updating S's financing evidence invalidates PAR-M-S and groups referencing that version, not unrelated pair records.

## 6. UA-AND and group organization

Under a qualified second-level comparison contract, strict UA-AND over S,T,U yields financing readiness. The subgroup S,U additionally shares the order-interface residual. Evidence controls cannot be declared common: S is aligned and U is unknown.

The UGDT root contains financing readiness. The S,U child adds the interface residual relative to the root. The T leaf adds its evidence-control residual. Under fixed snapshots and contract, the parent common set union the edge differential reconstructs the child common set.

The shared financing residual has different synthetic causes: S and U lack working capital, while T lacks authorization to accept the proposed payment instrument. A deposit method may qualify for S and U but not T. Common residual, common cause, shared method and shared execution are distinct certificates. A method group is not a coalition.

## 7. Rules and contract candidates

The full contract requests 100 units. Current certified capacity is 60. A pilot of 40 units has independent business value. The price is 10 credits per unit, production cost is 8, buyer pilot budget is 450, buyer deposit limit is 120 and supplier available working capital is 220. The supplier requires enough cash to cover production cost before delivery. Deposits count toward total payment, not as an extra charge.

For quantity q, price p, deposit d and unit cost c:

- Buyer total obligation = q*p.
- Supplier upfront funding need = max(0,q*c-d).
- Supplier gross contribution = q*(p-c), before other costs.
- Capacity margin = certified capacity - q.

Mandatory gates include qualified evidence, capacity, buyer budget, deposit limit, supplier funding, nonnegative gross contribution, quality controls, voluntary agreement and governance approval. These are simplified fixture predicates, not a universal contract model. Real suppliers need full-cost and risk evaluation. Unknown evidence blocks execution-oriented qualification. A high score cannot compensate for a failed mandatory gate.

| Candidate | Quantity | Price | Deposit | Result under fixture |
|---|---:|---:|---:|---|
| Full order | 100 | 10 | 100 | Fails capacity, budget and funding |
| Pilot without deposit | 40 | 10 | 0 | Fails supplier funding by 100 |
| Pilot with deposit | 40 | 10 | 100 | Passes numeric gates |
| Excessive deposit | 40 | 10 | 150 | Fails buyer deposit limit |

The qualified pilot costs 400, leaves buyer budget margin 50, requires supplier cash 220, and yields gross contribution 80. This is a synthetic feasible agreement, not a claim of optimality or actual consent.

## 8. Four intervention families

RSI revises the buyer's original all-at-once volume objective after learning about capacity and uncertainty. SSI may improve supplier funding or certified capacity through separately authorized measures. CST translates delivery units, payment terms and acceptance evidence. ISG creates the bounded pilot and staged contract structure. A residual's direction does not determine the intervention family.

The deposit is a transfer of payment timing, not free capital. Its risk and opportunity cost belong in the buyer's evaluation. If the parties cannot agree on safeguards or independent value, the appropriate result may be no agreement.

## 9. MTE cooperation entry and transition paths

A minimal sufficient coalition for this bilateral pilot consists of M and S, with independent quality verification as a mandatory governance dependency. Neither party alone can perform the exchange. This is inclusion-minimal under the stated roles, not a general proof of minimum coalition size.

The transition graph is: discovery -> qualified pilot proposal -> independent authorization -> pilot execution -> verification -> expansion proposal. Failed or unknown verification leads to diagnosis, recovery or termination, not automatic expansion. Expansion requires a fresh capacity, budget, quality, consent and authority check. Pilot success creates evidence, not a binding promise to expand.

## 10. Structural contract and verification

A candidate structural contract separates commercial terms, execution authorization and verification. The following JSON is illustrative, not a legally operative agreement.

```json
{
  "id": "SC-NEG-PILOT-001",
  "version": 1,
  "status": "PROPOSED",
  "participants": ["M", "S"],
  "quantity": 40,
  "unit_price_credits": 10,
  "deposit_credits": 100,
  "balance_on_acceptance_credits": 300,
  "scope": "one pilot period",
  "exclusive": false,
  "automatic_renewal": false,
  "execution_authorized": false,
  "verification": {"accepted_units_min": 40, "quality_pass_required": true},
  "expansion_requires_new_authorization": true,
  "synthetic_fixture": true
}
```

A production contract must additionally specify dates, acceptance procedures, deposit protection, cancellation, remedies, allocation of loss, confidentiality, applicable law and dispute resolution. The laboratory does not implement these. Exit does not erase already accrued obligations. A verified outcome must be supplied by an independent acceptance process rather than by the method generator's forecast.

## 11. Collective feasibility and cooperation economy

Suppose S and U each qualify locally for a shared inspection method, requiring 6 and 5 slots in the same period. The facility has 10 slots. Each local check passes, but the collective check fails by one slot. This higher-order residual is a new DRDSA calling driver. Knowledge and method sharing may continue even if execution is blocked.

Independent inspection costs 8+8=16 credits. Shared inspection costs 12+1+1+c, where c is coordination cost. Potential savings are 2-c. At c=1, savings are 1; at c=3, shared execution costs more. These comparisons assume equivalent verified service and include only the stated synthetic cost components. Scheduling, risk, maintenance and distribution of savings must be evaluated in practice. Positive savings never confer authority.

## 12. Reference algorithm

```text
NEGOTIATE(caller, partners, budget):
    discover permitted profiles and pin snapshots
    qualify mappings and build directional PARs
    discover strict common residuals over qualified PAGs
    localize causes without treating unknown as failure
    retrieve, adapt or generate bounded contract candidates
    independently qualify each participant and joint dependencies
    score only qualified candidates under agreed evaluation contracts
    request explicit authorization; stop if refused or unavailable
    reserve resources and revalidate pinned versions
    execute only the authorized scope
    independently verify outcomes and record negative evidence
    update affected PARs, groups and method lineage
    propose a new transition only after fresh qualification
```

The method generator, executor and verifier have distinct responsibilities. Bounded search, disclosure and retry budgets prevent endless negotiation. An agreement is not required for the algorithm to terminate successfully as a learning process.

## 13. Executable Python laboratory

Python 3, standard library only. The program simulates qualification and verification; it does not communicate with suppliers, transfer money or execute contracts.

```python
from dataclasses import dataclass, replace
from itertools import combinations

A, U, UNKNOWN = 'A', 'U', '?'
rows = {'S': (U,U,A), 'T': (U,A,U), 'U': (U,U,UNKNOWN)}
keys = ('financing', 'interface', 'evidence')

def common(group):
    if not group or len(set(group)) != len(group):
        raise ValueError('invalid group')
    return {k for j,k in enumerate(keys)
            if all(rows[i][j] == U for i in group)}

@dataclass(frozen=True)
class Offer:
    q: int = 40
    price: int = 10
    deposit: int = 100
    capacity: int = 60
    budget: int = 450
    deposit_limit: int = 120
    cash: int = 220
    unit_cost: int = 8
    quality: bool | None = True
    consent: bool | None = True
    governance: bool | None = True
    evidence: bool | None = True

def qualify(o):
    gates = {
        'valid_terms': o.q > 0 and o.price >= 0 and o.unit_cost >= 0
                       and 0 <= o.deposit <= o.q*o.price,
        'capacity': o.q <= o.capacity,
        'budget': o.q*o.price <= o.budget,
        'deposit_limit': o.deposit <= o.deposit_limit,
        'funding': max(0,o.q*o.unit_cost-o.deposit) <= o.cash,
        'margin': o.price >= o.unit_cost,
        'quality': o.quality, 'consent': o.consent,
        'governance': o.governance, 'evidence': o.evidence}
    status = ('FAIL' if False in gates.values() else
              'UNKNOWN' if None in gates.values() else 'PASS')
    return status, gates

def dispatch(o, authorized=False, fresh=True):
    return qualify(o)[0] == 'PASS' and authorized and fresh

def verify(o, accepted, quality, executed=False):
    if not executed:
        return 'NOT_EXECUTED'
    if accepted is None or quality is None:
        return 'UNKNOWN'
    return 'PASS' if accepted >= o.q and quality else 'FAIL'

def minimal_coalitions(actors, required_roles):
    feasible = []
    for n in range(1,len(actors)+1):
        for group in combinations(actors,n):
            g = frozenset(group)
            roles = set().union(*(actors[i] for i in g))
            if required_roles <= roles and not any(h <= g for h in feasible):
                feasible.append(g)
    return feasible

pilot = Offer()
root = common(['S','T','U'])
child = common(['S','U'])
assert root == {'financing'}
assert child-root == {'interface'}
assert root | (child-root) == child
assert common(['U','S']) == child
try:
    common([])
    raise AssertionError('empty group accepted')
except ValueError:
    pass
assert qualify(pilot)[0] == 'PASS'
assert qualify(replace(pilot,q=100))[0] == 'FAIL'
assert not qualify(replace(pilot,deposit=0))[1]['funding']
assert not qualify(replace(pilot,deposit=150))[1]['deposit_limit']
assert qualify(replace(pilot,quality=None))[0] == 'UNKNOWN'
assert qualify(replace(pilot,consent=False))[0] == 'FAIL'
assert qualify(replace(pilot,governance=False))[0] == 'FAIL'
assert qualify(replace(pilot,evidence=None))[0] == 'UNKNOWN'
assert not dispatch(pilot)
assert not dispatch(pilot,True,False)
assert dispatch(pilot,True,True)
assert verify(pilot,40,True) == 'NOT_EXECUTED'
assert verify(pilot,39,True,True) == 'FAIL'
assert verify(pilot,None,True,True) == 'UNKNOWN'
assert verify(pilot,40,True,True) == 'PASS'
assert qualify(replace(pilot,q=80))[0] == 'FAIL'
assert minimal_coalitions({'M':{'buyer'},'S':{'seller'}},
                          {'buyer','seller'}) == [frozenset({'M','S'})]
assert 6 <= 10 and 5 <= 10 and 6+5 > 10
assert 16-(14+1) == 1 and 16-(14+3) == -1
print('Root:', sorted(root))
print('SU differential:', sorted(child-root))
print('Pilot qualification:', qualify(pilot)[0])
print('Dispatch without authorization:', dispatch(pilot))
print('Joint inspection residual:', max(0,6+5-10))
print('All laboratory assertions passed.')
```

The coalition function tests role coverage only; it is not a complete coalition qualification engine. Its exponential enumeration is appropriate only for small teaching instances. The program assumes already qualified comparison inputs and uses Python 3.10 or newer for union type annotations.

## 14. Growing management method asset

Candidate asset `MMA-NEGOTIATION-BOUNDED-PILOT-001`:

| Responsibility | Content |
|---|---|
| Identity/version | Proposed v1 |
| Problem signature | Mutually valuable exchange blocked by capacity or financing |
| Applicability | Divisible work, independently useful pilot, permitted deposit |
| Method core | Discover residuals; generate staged terms; qualify; verify; requalify |
| Adaptation interface | Quantity, price, funding, time, risk and acceptance predicates |
| Execution contract | Explicit bilateral authority, bounded obligations, reservations |
| Verification contract | Independent quantity and quality evidence |
| Learning history | Synthetic positive and negative fixtures only |
| Governance | No coercion, no inferred consent, no automatic expansion |

A mother method may generalize staged commitments. Child methods for procurement, research collaboration and service agreements require local adaptation and independent qualification. A deposit that violates policy is a negative-transfer counterexample, not a reason to weaken policy.

## 15. Threshold debt and evolutionary freedom

A low entry cost can conceal future obligations: nonportable interfaces, deferred noncritical review, or burdens shifted to a weaker partner. Record each debt in its own units with owner, due date, evidence and repayment condition. A deposit is not automatically threshold debt; it is an explicit payment-timing commitment. Hidden or deferred burdens require separate accounting. Mandatory quality, safety and authority gates cannot be deferred as debt.

Preserve alternative suppliers, nonexclusive terms, bounded disclosure, exit procedures and independent experimentation. Do not count coerced acceptance as rationality growth. Distinguish discovery, mapping improvement, substantive alignment, qualification change, retirement and scope change when reporting progress.

## 16. Verification and benchmark plan

The executable assertions cover strict intersection, subgroup reconstruction, permutation, empty group rejection, numeric gates, unknown evidence, refusal, authorization, stale snapshots, verification failure, expansion requalification, role coverage, joint capacity and cost sensitivity. Further engineering tests must cover mapping-unit mismatch, revoked disclosure, concurrent reservations, partial execution and compensation, independent verifier integrity and strategic misreporting.

Compare G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 growing alignment method learning. Use identical cases, permissions, evidence and budgets. Measure verified value, total cost including mapping and coordination, qualification errors, reuse cost, collective feasibility, freedom and negative-transfer rates. A competent conventional negotiation or optimization baseline may outperform this architecture. No comparative performance result is claimed.

## 17. MBA and AI engineering relay

MBA students should construct alternative contracts, explain incentives and identify the evidence needed to establish equivalent value. AI engineers should implement typed PAR/PAG records, dependency invalidation, independent qualification and verification interfaces. Both should agree on held-out cases and rejection criteria before evaluating performance.

Relay questions:

1. When does a shared residual reveal a new bargaining dimension rather than a compromise on an existing one?
2. How can partners disclose sufficient predicates without exposing proprietary cost structures?
3. When does a staged commitment create threshold debt rather than reduce uncertainty?
4. How can a group learn from a failed negotiation without violating confidentiality?
5. Which method components transfer across domains, and which require fresh evidence?
6. How can collective learning continue when a coalition dissolves?

**Research conclusion:** Learn how to discover new possibilities of cooperation, not merely how to divide existing benefits. Preserve independent choice while growing qualified shared methods.

Related repository assets: RIMTE-011, RIMTE-013, RIMTE-015 through RIMTE-020, RIMTE-023; SPEC-004 through SPEC-012; EX-004 and EX-008. Figure references: planned Fig-009, Fig-010, Fig-012 and Fig-016. These identifiers are navigation guidance, not claims that the full repository has been checked.
