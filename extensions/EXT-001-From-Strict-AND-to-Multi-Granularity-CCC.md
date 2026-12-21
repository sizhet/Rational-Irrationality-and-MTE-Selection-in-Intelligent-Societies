# EXT-001 — From Strict AND to Multi-Granularity CCC

**Research program:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed research extension; formal properties conditional on stated assumptions; synthetic reference experiment  
**Dependencies:** RIMTE-015–019; SPEC-003, SPEC-008–012; EX-004, EX-011, EX-012

## Abstract

Strict Unaligned AND (UA-AND) discovers residuals confirmed across every member of a qualified Pairwise Alignment Group (PAG). Its precision is essential, but its output alone cannot express all useful commonality in heterogeneous intelligent societies. This extension proposes a family of explicitly typed operators for threshold support, weighted support, conditional comparison, perspective aggregation and granularity transformation. The family preserves strict intersection as an exact kernel rather than redefining it. It separates discovery of commonality from causal diagnosis, method applicability, collective execution and authority. The proposed organization combines exact group differential structures with qualified support profiles and learnable comparison methods. The central hypothesis is that richer commonality discovery can improve intervention-method reuse without introducing unacceptable false commonality, coordination cost or loss of evolutionary freedom.

## 1. Motivation: commonality beyond unanimity

An empty strict intersection does not imply that a society has no useful shared problems. A residual may occur in three of four partners, appear at different levels of abstraction, or be common only under a particular operating condition. Conversely, a high support ratio does not imply that a residual is important, that its cause is shared, or that any member should adopt a proposed intervention.

The engineering objective is to expose such opportunities while retaining the evidence and exceptions that make them interpretable. This is an extension of discovery intelligence, not a relaxation of mandatory execution gates. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. A support threshold used for discovery is not itself an MTE qualification threshold.

## 2. Exact kernel and comparison contract

Let G be a nonempty group of pinned, qualified PAR versions. Let c identify a canonical comparison contract, including perspective, predicate, role direction, residual type, scope, time, mapping versions and evidence policy. For each member i and key k, let s_i(k;c) be one of U (confirmed unaligned), A (aligned), ? (unknown), or N (not applicable).

Define U_i(c) as the set of confirmed substantive unaligned keys. Strict UA-AND is

$$C_\cap(G,c)=\bigcap_{i\in G} U_i(c).$$

All members must be U for a key to be confirmed common. N marks a key outside the common scope; absent N, any A disproves strict commonality; otherwise unresolved evidence prevents confirmation. Preserve the full state vector even when a summary decision is available. An unqualified mapping is not evidence of substantive misalignment. Missing keys default to unknown unless an explicit closed-world contract warrants another interpretation.

This operator concerns commonality of residuals, not positive CCC between the original Rational and Selection Spaces. Those products retain their separate identities and provenance.

## 3. Threshold AND: bounded support rather than strict intersection

For a fixed group and a key within common scope, let n=|G|, u be the number of U states and z the number of unknown states. Define the support interval

$$L=u/n,\qquad H=(u+z)/n.$$

For an inclusive threshold t in (0,1], classify a key as CONFIRMED_SUPPORT if L >= t, REJECTED_SUPPORT if H < t, and UNRESOLVED_SUPPORT otherwise. Any N produces OUT_OF_COMMON_SCOPE under this contract. A separate explicitly scoped subgroup query may exclude inapplicable members, but it must publish the new denominator and membership. Unknown members are never silently excluded.

The interval bounds possible support under the recorded state semantics; it is not a statistical confidence interval. At t=1, confirmed support coincides with strict intersection. For fixed evidence, raising t cannot enlarge the confirmed support set. Threshold selection is a research and governance decision, not a mechanism for converting dissent into consent.

## 4. Weighted AND

Let each member have a nonnegative, finite weight w_i, with positive total W. The weighted bounds are

$$L_w=\frac{\sum_{i:s_i=U}w_i}{W},\qquad H_w=\frac{\sum_{i:s_i\in\{U,?\}}w_i}{W}.$$

Apply the same inclusive threshold rule. Weights must have a documented purpose, such as workload exposure or resource demand, and must be fixed for a comparison. They must not be interpreted as personal worth or authority. Zero-weight members remain visible; weighted support at threshold one is equivalent to strict AND only when every member has positive weight and the same scope policy applies. Report unweighted counts alongside weighted results.

If weights are uncertain or depend on the residual, the simple formula is insufficient. A qualified uncertainty model or conservative optimization over admissible weights is needed. Do not silently substitute point estimates.

## 5. Conditional AND and scope formation

A condition q may define a relevant population or operating context: for example, partners serving a regulated workload during a particular window. A condition contract specifies its predicate, evidence, version and whether membership is known. Form G_q from members confirmed to satisfy q. Unknown eligibility must be reported; an incomplete population cannot be represented as a complete conditional result. Empty groups are invalid.

Conditional AND over G_q is an exact intersection over that explicit group, not a statement about all of G. Conditions may be discovered from evidence, but exploratory groups require held-out validation to control selection bias. A condition should not be chosen solely to remove inconvenient counterexamples.

## 6. Multi-granularity CCC

A residual may be represented at multiple levels: certified compute shortfall, resource readiness shortfall, and deployment readiness gap. Define a typed abstraction map phi from fine keys to coarse predicates. Its qualification must address semantics, units, granularity, time/context, evidence and governance.

A coarse predicate can use existential semantics (at least one qualifying child is U), universal semantics (all required children are U), or an independently defined metric predicate. These are different contracts. For existential aggregation, a confirmed U child suffices, all A children imply A when coverage is complete, and otherwise unresolved evidence remains unknown. For universal aggregation, all required children must be U; any A disproves it. Scope and completeness must be checked first.

In general, phi(intersection U_i) is a subset of intersection phi(U_i) for a deterministic total set-image map. Equality need not hold. If A lacks hardware and B lacks certification, both may lack readiness even though they share no identical fine residual. This coarse commonality supports a common diagnostic question, not a common repair. Coarse-to-fine drilldown must retain source keys and mapping loss.

## 7. Multi-perspective organization

Capacity, cost, evidence, latency and governance may describe the same intervention from different perspectives. Keep a vector of qualified support profiles rather than merging unlike quantities. A Boolean expression over typed predicates may define a new discovery contract. A scoring tree may rank candidates after relevant qualification, with explicit normalization, uncertainty and dependency handling. Correlated perspectives must not be counted as independent evidence without justification.

The Boolean AND of two residual predicates is not necessarily a shared causal mechanism. Likewise, a weighted score is not a substitute for a mandatory safety or authority gate. Preserve the distinction between discovery, diagnosis, qualification and scoring.

## 8. Synthetic four-unit laboratory

Use the canonical analytics-pilot fixture, with a fixed qualified comparison contract and equal member weights initially.

| Residual key | A | B | C | D | Support bounds |
|---|---|---|---|---|---|
| certified_compute | U | U | U | U | [1,1] |
| interface | U | A | U | ? | [0.5,0.75] |
| evidence_controls | A | U | A | U | [0.5,0.5] |

Strict AND returns certified_compute. At threshold 0.75, interface is unresolved and evidence_controls is rejected. At threshold 0.5, all three are confirmed supported, but only compute is strictly common. If D's interface becomes U through newly available evidence, its support becomes 0.75; this is discovery, not necessarily substantive alignment growth.

With weights A=3, B=1, C=3, D=1, interface has bounds [0.75,0.875] and evidence_controls [0.25,0.25]. This weighting is an illustrative policy, not a preferred policy. A and C have a supported hardware shortage hypothesis; B has a certification obstacle; D's cause remains unknown. Even the strict compute residual does not justify a universal hardware intervention.

## 9. Differential structures and an important counterexample

For strict AND, if H is a nonempty subgroup of G under the same contract and snapshots, C_cap(G) is a subset of C_cap(H). The edge differential C_cap(H) minus C_cap(G) reconstructs the child with the parent.

Threshold support does not inherit this subgroup monotonicity. At threshold 0.5, interface is confirmed in ABCD but rejected in singleton B. Therefore a threshold-support tree cannot use the strict UGDT positive-only differential rule. For a general edge G to H, record additions D+ = C(H) minus C(G) and removals D- = C(G) minus C(H). Reconstruct C(H) = (C(G) minus D-) union D+. Preserve state transitions, denominator changes, weights and contract versions separately. Overlapping groups form a DAG with edge-relative differences, not a unique additive decomposition of society-wide intelligence.

Keep strict UGDT as the exact structural backbone. Attach support profiles and typed extension edges as secondary intelligence structures. A change in abstraction or comparison semantics requires requalification rather than ordinary same-contract inheritance.

## 10. From commonality discovery to intervention intelligence

Each discovered support profile can call DRDSA to localize causes, retrieve candidate intervention methods, and generate bounded probes. Four intervention families remain available: RSI, SSI, CST and ISG. A common coarse readiness gap may call a diagnostic mother method with separate hardware and certification branches. A local method is eligible only after its own applicability checks. A shared execution proposal requires additional joint resource, timing, consent, governance and verification gates.

For example, A and C each require 6 and 5 units of concurrent capacity. A shared facility of capacity 10 passes each local demand independently but fails the joint demand by 1. A support threshold of 100% does not eliminate this higher-order residual. Knowledge sharing and locally qualified method sharing can remain available even when joint execution fails.

## 11. Reference algorithm

```text
DISCOVER_COMMONALITY(group, contract, operator, budget):
    pin group membership, PAR versions, mappings and evidence
    validate disclosure, scope and cross-pair comparison qualification
    validate operator parameters and abstraction contracts
    obtain canonical state vectors; preserve unknowns and exceptions
    compute strict intersection and requested typed support profiles
    if abstraction requested: qualify mapping and retain drilldown
    publish profiles with denominators, bounds and dependencies
    within budget, propose diagnostic calls and candidate subgroups
    independently qualify methods and any execution proposals
    record outcomes and counterexamples for GAML
```

No discovery result grants execution authority. Unqualified input produces a blocked or incomplete result rather than a fabricated support score.

## 12. Executable reference experiment

The following dependency-free Python 3 fixture tests operator semantics, not empirical intervention effectiveness.

```python
from fractions import Fraction as F
from itertools import combinations

rows = {
    'A': {'compute':'U','interface':'U','evidence':'A'},
    'B': {'compute':'U','interface':'A','evidence':'U'},
    'C': {'compute':'U','interface':'U','evidence':'A'},
    'D': {'compute':'U','interface':'?','evidence':'U'},
}
keys = tuple(rows['A'])

def profile(group, key, threshold=F(1), weights=None):
    group = tuple(group)
    if not group or len(set(group)) != len(group):
        raise ValueError('nonempty unique membership required')
    if not 0 < threshold <= 1:
        raise ValueError('invalid threshold')
    states = [rows[i].get(key, '?') for i in group]
    if any(s not in ('U','A','?','N') for s in states):
        raise ValueError('invalid state')
    w = [F(1) if weights is None else F(weights[i]) for i in group]
    if any(x < 0 for x in w) or sum(w) <= 0:
        raise ValueError('invalid weights')
    if 'N' in states:
        return ('OUT_OF_COMMON_SCOPE', None, None)
    lo = sum(x for x,s in zip(w,states) if s=='U') / sum(w)
    hi = sum(x for x,s in zip(w,states) if s in ('U','?')) / sum(w)
    status = 'CONFIRMED' if lo >= threshold else 'REJECTED' if hi < threshold else 'UNRESOLVED'
    return status,lo,hi

def common(group, threshold=F(1), weights=None):
    return {k for k in keys if profile(group,k,threshold,weights)[0]=='CONFIRMED'}

G = tuple(rows)
assert common(G) == {'compute'}
assert profile(G,'interface',F(3,4)) == ('UNRESOLVED',F(1,2),F(3,4))
assert common(G,F(1,2)) == set(keys)
assert common(G,F(3,4),dict(A=3,B=1,C=3,D=1)) == {'compute','interface'}
assert common(('A','C')) == {'compute','interface'}
assert common(('B','D')) == {'compute','evidence'}
for n in range(1,5):
    for H in combinations(G,n):
        oracle = set.intersection(*[{k for k in keys if rows[i][k]=='U'} for i in H])
        assert common(H) == oracle
        assert common(G) <= common(H)
        assert common(H,F(3,4)) <= common(H,F(1,2))
parent, child = common(G,F(1,2)), common(('B',),F(1,2))
assert not parent <= child
assert (parent - (parent-child)) | (child-parent) == child
rows['D']['interface'] = 'U'
assert common(G,F(3,4)) == {'compute','interface'}
assert common(G) == {'compute'}
rows['D']['interface'] = 'N'
assert profile(G,'interface',F(1,2))[0] == 'OUT_OF_COMMON_SCOPE'
rows['D']['interface'] = '?'
for bad in [(),('A','A')]:
    try:
        common(bad)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid group accepted')
assert 6 <= 10 and 5 <= 10 and 6+5 > 10
fine_a, fine_b = {'hardware'}, {'certification'}
phi = lambda S: {'readiness'} if S else set()
assert phi(fine_a & fine_b) < phi(fine_a) & phi(fine_b)
print('Strict root:', sorted(common(G)))
print('Threshold 0.5:', sorted(common(G,F(1,2))))
print('All reference assertions passed.')
```

## 13. Incremental computation and computational economy

For n members and r canonical keys, a dense full scan costs O(nr) state visits. Sparse postings and explicit unknown/default policies can reduce work when evidence is sparse. Maintain per-key U/A/?/N counters and weighted sums, with reverse dependencies from PAR versions to groups and profiles. For k changed member-key entries affecting b groups each, O(kb) counter updates are possible under fixed memberships, weights and contracts; mapping, qualification, communication, publication and method search are additional costs. Threshold changes can reuse counters but may require scanning or indexing all affected keys. Membership or weight changes may require broad recomputation. Use atomic snapshots and full recomputation as a correctness oracle. Enumerating all nonempty groups remains exponential; use bounded, purpose-driven group proposals.

## 14. Growing commonality-method intelligence

GAML can learn which comparison granularity, support threshold, conditional scope or perspective is useful for a particular diagnostic purpose. A method asset records the operator contract, applicability envelope, cost, observed false discoveries, missed opportunities, verification results and lineage. A successful local configuration is only a weak inheritance seed for another environment. Never learn to lower mandatory governance gates from observed adoption rates.

Distinguish discovery, mapping improvement, substantive growth, qualification change, retirement and scope change in growth accounting. More supported keys after lowering a threshold are not evidence of improved alignment. Retain strict baseline outputs and fixed-contract benchmarks. Bound candidate proliferation and retain negative transfer examples.

## 15. Testable hypotheses and research relay

- H1: threshold profiles recover useful diagnostic opportunities missed by strict AND, at acceptable false-discovery and verification cost. Reject if added candidates yield no net benefit on held-out cases.
- H2: qualified coarse abstraction improves mother-method retrieval while preserving fine-level exclusions. Reject if negative transfer increases beyond a preregistered tolerance.
- H3: incremental support indexes reduce total cost relative to full recomputation under localized updates. Reject if maintenance and qualification overhead erase savings.
- H4: typed support profiles improve collective learning without reducing independent choice. Reject if gains depend on suppressing unknowns, dissent or exit options.

Compare G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus strict UA-AND, and G4 growing alignment method learning. Within G3/G4, ablate threshold, weighting, abstraction and conditional grouping individually. Use identical evidence, objectives, budgets and mandatory constraints; measure precision of useful diagnostic opportunities, missed opportunities, verified method reuse, full lifecycle cost, collective feasibility and freedom-preserving outcomes. Include adversarial mapping errors, correlated evidence, strategic reporting and changing group membership. No comparative superiority is established by the fixture.

## 16. Proposed interface and governance boundaries

A CommonalityProfile should carry identity/version, operator type, pinned group and contract references, canonical key, direction/type, scope, member state vector or authorized aggregate, denominator, weight policy, support bounds, decision, evidence and mapping references, abstraction lineage, dependencies and disclosure policy. Its lifecycle may be proposed, qualified, stale, superseded or retired. Lifecycle is separate from the support decision. Suggested interfaces are compute_support, qualify_abstraction, propose_conditional_group, drill_down, update_profile and record_operator_experience. These are candidate interfaces, not implemented APIs.

Respect confidentiality, refusal, portability and exit. A group profile is not a vote, a causal certificate, a structural contract or an authorization. The operator family should increase the space of discoverable opportunities without reducing the space of legitimate independent choices.

## 17. Conclusion

Strict AND supplies a reliable exact kernel. Multi-granularity CCC extends discovery through explicit, independently qualified semantics. The engineering opportunity is to organize commonality and exceptions together, preserve precise differential structures where their algebra holds, and learn which representations lead to useful, verified intervention methods. The next extension examines higher-order alignment residuals that cannot be inferred from pairwise or shared-residual qualification alone.
