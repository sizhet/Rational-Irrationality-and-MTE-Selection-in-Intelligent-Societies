# EX-006 — Product-Market Fit and Customer Alignment

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Version: v0.1.0 | Type: MBA and AI Engineering Laboratory | Status: Synthetic teaching example

## 1. Purpose

This laboratory treats product-market fit as an evolving relationship between product design intelligence and heterogeneous customer selection spaces. It demonstrates how Structural Intelligence (SI) can organize customer evidence, discover common adoption barriers, qualify interventions, and learn reusable product-management methods. It does not equate adoption with welfare, satisfaction, or commercial success.

Prerequisites: EX-001 through EX-004; RIMTE-021 and RIMTE-022; SPEC-003, SPEC-006 through SPEC-012. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer.

## 2. Story: a collaborative analytics product

A fictional vendor proposes an analytics workspace for four independent customer organizations: A (small consultancy), B (regulated service provider), C (research team), and D (distributed operations team). The vendor believes a comprehensive workspace will create value. Customers face different onboarding costs, security requirements, workflow constraints, and evidence gaps. All four have voluntarily agreed to a limited discovery exercise, not to purchase or deployment.

The product team must decide whether to build more functionality, improve adoption interfaces, revise its assumptions, or offer an intermediate product. The objective is verified customer value under legitimate constraints, not maximizing conversion at any cost.

## 3. Rules and dual-space representation

The product Rational Space RS contains intended outcomes, candidate capabilities, design assumptions, evidence, constraints, and evaluation perspectives. Each customer Selection Space SS_i contains local workflows, capabilities, acceptance conditions, resources, dependencies, governance, and experience. Both spaces may be revised by their respective owners. Neither is presumed correct.

Use a canonical comparison contract PMF-01@1 with three keys: onboarding readiness, compatible export, and evidence controls. Each key denotes a qualified predicate for the same pilot scope, not a raw feature name. Onboarding readiness means completing an agreed test workflow within the customer's approved effort limit; export means successful exchange using the agreed format; evidence controls mean the specified audit and retention checks pass. Local thresholds and mapping evidence must be recorded. The fixture assumes qualified mappings except where evidence is explicitly unknown.

A = aligned, U = confirmed unaligned, ? = unknown, N = not applicable. Missing data are unknown unless a qualified closed-world contract establishes absence. Refusal is not a defect to be corrected. Customer information must be collected with appropriate permission and minimized to the task.

## 4. Initial pairwise alignment

| Canonical predicate | A | B | C | D |
|---|---|---|---|---|
| Onboarding readiness | U | U | U | U |
| Compatible export | U | A | U | ? |
| Evidence controls | A | U | A | U |

Create PAR-A through PAR-D with pinned RS, SS, mapping, comparison and evidence versions. Each PAR retains CCC, directional residuals, unknowns, dependencies and intervention history. The table represents RS-originating unmet requirements only. A complete Two-Ways CCC comparison also retains SS-originating capabilities and requirements absent from the product design.

For example, C has an established local notebook workflow that the vendor did not model. This is a candidate SS-originating residual, not proof that the vendor should implement every requested feature. A qualified comparison and independent value assessment are required.

The initial table has three aligned, eight unaligned and one unknown cells. Report all three counts; do not treat the unknown as either success or failure.

## 5. Strict Unaligned AND and group differential organization

For a nonempty qualified group G, let U_i be the confirmed substantive residual keys of member i under the pinned contract. Define C(G) = intersection of U_i over G. For a subgroup H of G, D(H|G) = C(H) minus C(G). Under the same snapshots and contract, C(H) = C(G) union D(H|G).

| PAG | Common residuals | Differential from ABCD |
|---|---|---|
| ABCD | onboarding | empty |
| AC | onboarding, export | export |
| BD | onboarding, evidence | evidence |
| AD | onboarding | empty |

AD's export is unresolved, not disproven. ABCD's export is not common because B is aligned. If D later supplies qualified evidence of export failure, AD gains export as a common residual while ABCD does not. This is discovery growth, not a change in the actual product.

The UGDT root can retain a generic onboarding diagnostic method; AC can develop export adapters; BD can investigate evidence controls. Overlapping groups are permitted, but membership does not confer authority or justify double-counting resources. See Fig-009 through Fig-012 in the planned figure series.

## 6. Residual localization and heterogeneous causes

The common onboarding residual has different causes in this synthetic fixture:

| Customer | Cause hypothesis (assumed supported in fixture) | Guided template applicability |
|---|---|---|
| A | Setup complexity | PASS |
| B | Mandatory security review incomplete | FAIL |
| C | Setup complexity | PASS |
| D | Unknown | UNKNOWN |

A common residual is a calling driver, not a causal conclusion. The guided template method has local qualification coverage {A,C}. B needs security review support; D needs a separately authorized diagnostic probe. Even for A and C, method applicability is not execution authorization.

A general diagnostic questionnaire may be shared more broadly than the specialized template. Knowledge sharing, method sharing and joint execution are separate choices.

## 7. Four intervention families

- SSI (Selection Space Intervention): offer voluntary training or a guided setup template to customers whose workflow permits it.
- RSI (Rational Space Intervention): revise the product design to recognize C's notebook workflow after independent assessment.
- CST (Cross-Space Translation): translate customer export semantics into a canonical interface and test round-trip preservation.
- ISG (Intermediate Structure Generation): propose a limited, independently valuable pilot with portable exports and a clear exit path.

The source direction of a residual does not dictate the intervention target. A customer constraint may require product redesign rather than customer adaptation. No intervention may bypass mandatory security, privacy, accessibility, contractual or consent requirements.

## 8. MTE entry and transition path

For A and C, assume a synthetic onboarding effort limit of four hours, a minimum independently measured workflow value of 60 points for a pilot, and 80 points for the full target. Value points are a teaching rubric, not revenue or a validated utility scale.

| Candidate | Setup hours | Expected value | Cost units | Security gate |
|---|---:|---:|---:|---|
| Full workspace | 8 | 85 | 15 | PASS |
| Guided pilot | 3 | 65 | 5 | PASS |
| Expansion after pilot | 2 additional | 85 | 6 | PASS subject to recheck |

Budget is 12 units. The full workspace fails effort and budget gates. The pilot can be proposed for authorization. Its three hours must fit the initial effort limit; the expansion requires a separate approved effort window. A total-effort cap of four hours would block the combined five-hour path unless legitimately revised. The staged cost is 11, leaving one unit, conditional on actual cost and verified outcomes.

At the pilot checkpoint, measured value 65 passes the pilot threshold. Value 58 fails; missing measurement is UNKNOWN. Both prevent automatic expansion. Requalify budget, security, workflow compatibility, consent and the independent verification contract before the next action. A forecast is not verification.

## 9. Shared method economy and higher-order residuals

Suppose independent guided-template development for A and C costs eight units each. A reusable template costs 12 to develop, one to adapt per customer, and c units to coordinate and maintain. The total shared cost is 14+c, and the conditional saving is 2-c. At c=1, saving is one; at c=3, sharing costs one more than independent development. These are separate cost assumptions from the deployment budget in Section 8.

Suppose concurrent support demands are six and five certified support slots, while the shared service has ten slots. Both individual checks pass but the joint check fails by one slot. The higher-order residual becomes a new DRDSA input. Scheduling nonoverlapping support windows may help, but only if customer time constraints, service equivalence and consent are independently qualified. Shared methods can remain available even when joint delivery is blocked.

## 10. Algorithm: from discovery to growing product intelligence

```text
PRODUCT_ALIGNMENT(event, budget):
  pin authorized RS, SS, mapping, evidence and policy snapshots
  locate affected PARs through reverse dependencies
  compare qualified projections in both directions
  publish CCC, residuals, unknowns and mapping diagnostics
  refresh affected PAGs; compute strict UA-AND and UGDT edges
  diagnose residuals locally; preserve alternative hypotheses
  retrieve, weakly inherit, adapt or generate bounded method candidates
  qualify each local method; form explicit eligible subgroups
  qualify joint delivery separately when requested
  score only candidates passing mandatory gates
  request independent authorization for a bounded intervention
  execute only if current versions and permissions remain valid
  independently verify outcomes and adverse effects
  update affected structures; classify growth and record counterexamples
  publish permitted method seeds and stop when budget is exhausted
```

The procedure composes DRDSA, PSA and UA-AND rather than imposing a rigid pipeline. Unknown evidence may trigger a qualified probe, not automatic rollout.

## 11. Executable Python 3 laboratory

The following standard-library model uses synthetic states and deterministic gates. It performs no customer data collection or real execution.

```python
states = {
    'A': dict(onboarding='U', export='U', evidence='A'),
    'B': dict(onboarding='U', export='A', evidence='U'),
    'C': dict(onboarding='U', export='U', evidence='A'),
    'D': dict(onboarding='U', export='?', evidence='U'),
}
keys = ('onboarding', 'export', 'evidence')

def group_state(group, key):
    if not group or len(set(group)) != len(group):
        raise ValueError('invalid group')
    vals = [states[i][key] for i in group]
    if 'N' in vals:
        return 'OUT_OF_COMMON_SCOPE'
    if 'A' in vals:
        return 'NOT_COMMON'
    if all(v == 'U' for v in vals):
        return 'COMMON_CONFIRMED'
    return 'UNRESOLVED'

def common(group):
    return {k for k in keys if group_state(group, k) == 'COMMON_CONFIRMED'}

def oracle(group):
    return set.intersection(*[{k for k in keys if states[i][k]=='U'} for i in group])

def pilot_path(budget=12, measured=65, pilot_cost=5,
               consent=True, security=True, expansion_auth=True):
    if budget < pilot_cost or not consent or not security:
        return 'PILOT_BLOCKED', budget
    remaining = budget - pilot_cost
    if measured is None:
        return 'VERIFY_UNKNOWN', remaining
    if measured < 60:
        return 'VERIFY_FAIL', remaining
    if remaining < 6 or not expansion_auth:
        return 'EXPANSION_BLOCKED', remaining
    # Synthetic expansion outcome of 85 is stipulated, not predicted.
    return 'TARGET_VERIFIED_FIXTURE', remaining - 6

root = common('ABCD')
assert root == {'onboarding'}
assert common('AC') - root == {'export'}
assert common('BD') - root == {'evidence'}
assert group_state('AD', 'export') == 'UNRESOLVED'
assert group_state('ABCD', 'export') == 'NOT_COMMON'
for g in ('ABCD', 'AC', 'BD', 'AD', 'A'):
    assert common(g) == oracle(g)
    assert root <= common(g)
try:
    common('')
except ValueError:
    pass
else:
    raise AssertionError('empty group accepted')
states['D']['export'] = 'U'
assert common('AD') == {'onboarding', 'export'}
assert common('ABCD') == root
qualification = dict(A='PASS', B='FAIL', C='PASS', D='UNKNOWN')
coverage = {i for i, q in qualification.items() if q == 'PASS'}
assert coverage == {'A', 'C'}
assert 15 > 12 and 8 > 4
assert pilot_path() == ('TARGET_VERIFIED_FIXTURE', 1)
assert pilot_path(measured=58) == ('VERIFY_FAIL', 7)
assert pilot_path(measured=None) == ('VERIFY_UNKNOWN', 7)
assert pilot_path(pilot_cost=7) == ('EXPANSION_BLOCKED', 5)
assert pilot_path(consent=False) == ('PILOT_BLOCKED', 12)
assert pilot_path(security=False) == ('PILOT_BLOCKED', 12)
assert pilot_path(expansion_auth=False) == ('EXPANSION_BLOCKED', 7)
assert 16 - (14+1) == 1 and 16 - (14+3) == -1
assert 6 <= 10 and 5 <= 10 and 6+5 > 10
print('Root:', sorted(root))
print('Method coverage:', sorted(coverage))
print('Pilot path:', pilot_path())
print('Joint support residual:', max(0, 6+5-10))
print('All laboratory assertions passed.')
```

## 12. Management Method Asset

```json
{
  "id": "MMA-PMF-GUIDED-PILOT-001",
  "version": 1,
  "status": "PROPOSED",
  "problem_signature": "qualified onboarding shortfall",
  "applicability": {"cause": "setup_complexity", "exclude": ["unresolved_security_gate"]},
  "method_core": "guided_template_then_verified_pilot",
  "adaptation_interface": ["workflow", "effort_limit", "export_format"],
  "execution_contract": {"authorization_required": true, "portable_exit": true},
  "verification_contract": {"pilot_value_min": 60, "independent": true},
  "learning_history": {"synthetic_fixture": true, "real_evidence_refs": []},
  "governance": {"customer_refusal_preserved": true, "execution_authorized": false}
}
```

The asset is a candidate, not a verified commercial method. Its mother method may abstract guided onboarding; child methods may adapt to customer workflows. Transfer requires fresh qualification. Evidence of failed transfer must remain available within disclosure boundaries.

## 13. Learning and growth accounting

Distinguish discovery (D's export evidence), mapping improvement (corrected format semantics), substantive growth (verified onboarding improvement), qualification change (security approval), retirement (obsolete template), and scope change (new notebook capability in RS). Do not combine these into an unexplained fit score. Compare fixed-contract outcomes separately from changed-scope outcomes.

Track threshold debt: temporary manual support, deferred noncritical integration work, or portability obligations. Record owners, units, deadlines and repayment evidence. Mandatory controls cannot be deferred as debt. Avoid vendor lock-in; retain export, rollback and refusal options. MTE entry should preserve EFI evolutionary freedom.

## 14. Verification matrix

| Test | Expected result | Coverage |
|---|---|---|
| T01 Root intersection | onboarding only | code |
| T02 AC differential | export | code |
| T03 BD differential | evidence | code |
| T04 AD unknown | unresolved | code |
| T05 Aligned member | not common | code |
| T06 Empty group | rejected | code |
| T07 Oracle | equal confirmed sets | code |
| T08 Discovery | AD changes, root unchanged | code |
| T09 Method coverage | A,C only | code |
| T10 Direct entry | budget and effort fail | code |
| T11 Pilot success | one budget unit remains | code |
| T12 Low value | expansion stopped | code |
| T13 Missing value | unknown, stop | code |
| T14 Cost overrun | expansion blocked | code |
| T15 Refusal/security/authorization | blocked | code |
| T16 Shared cost reversal | saving changes sign | code |
| T17 Joint capacity | local pass, collective fail | code |
| T18 Mapping incompatibility | no substantive comparison | design task |
| T19 Privacy and portability | independent checks and exit | design task |
| T20 Negative transfer | preserve counterexample, requalify | design task |

## 15. Benchmark and MBA assignment

Compare G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 GAML on identical synthetic and held-out customer cases. Measure verified task value, adoption effort, retention with voluntary choice, computational and intervention cost, method reuse, collective feasibility, and exit/portability. Report unknown evidence, adverse effects, false qualifications and full maintenance costs. Do not infer causal product-market fit from conversion alone. Use consented experiments or appropriately designed observational comparisons, and report selection bias.

MBA participants should deliver a customer story, comparison contract, causal hypotheses, candidate methods, independent verification criteria, and failure case. AI engineers should implement typed PAR/PAG objects, strict group queries, versioned method assets and an independent oracle. Together they should evaluate whether inherited methods improve held-out outcomes at equivalent constraints and cost.

## 16. Relay questions

1. How can customer workflow perspectives be mapped without erasing meaningful differences?
2. When is a shared residual sufficient to justify a generic method but not a specialized one?
3. Can a learned intermediate product generator outperform a manually designed pilot under equal budgets?
4. How should negative transfer and customer refusal reshape method applicability?
5. Can customer-originating knowledge improve RS without uncontrolled feature proliferation?
6. How can long-term value, portability and threshold debt be measured without rewarding coercive adoption?

## 17. Evidence boundary and conclusion

All organizations, thresholds, causes, costs and outcomes are fictional. The executable model checks finite-set semantics and stipulated gates; it does not implement real mapping, causal inference, product delivery, independent authorization, or automatic method generation. No empirical commercial advantage is claimed. The proposed framework is a research relay from management knowledge toward AI-native, independently verifiable product-management intelligence.

> Learn not merely which customers fit the product, but which qualified methods allow products and customers to grow together while preserving their independent choices.

Next: [EX-007 — Organizational Change and Transition Paths](EX-007-Organizational-Change-and-Transition-Paths.md).
