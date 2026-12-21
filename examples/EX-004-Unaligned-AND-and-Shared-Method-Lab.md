# EX-004 — Unaligned AND and Shared Method Lab

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Version: v0.1.0 | Status: Synthetic engineering laboratory  
Algorithms: ALG-001 DRDSA, ALG-002 PSA, ALG-003 UA-AND  
Prerequisite: [EX-003](EX-003-Multi-Space-Pairwise-Alignment-Lab.md)

## 1. Learning objectives

This laboratory moves from persistent pairwise alignment records to collective method intelligence. It demonstrates how qualified differences can themselves become objects of CCC computation, how subgroup differences can be organized into an Unaligned Group Differential Tree (UGDT), and how shared problems can drive reusable methods without implying shared causes or execution authority.

The laboratory follows Story + Rules + Algorithm + Verification + Relay Questions. All data, costs, evidence decisions and outcomes are synthetic. The executable reference is a finite-state teaching model, not a deployed intelligent society.

## 2. Story: four autonomous departments

Four departments A, B, C and D are preparing an analytics pilot. A shared Rational Space (RS) specifies certified concurrent compute capacity, compatible interfaces and evidence controls. Each department maintains its own Selection Space (SS), local resources, knowledge and authority. A Pairwise Alignment Record (PAR) connects the shared anchor to each local space.

Management initially proposes one common compute upgrade. The departments discover that the same apparent compute residual has different causes: A and C lack hardware capacity, B has a certification failure, and D lacks sufficient diagnostic evidence. The challenge is to discover what can genuinely be shared while preserving local independence.

## 3. Rules and comparison contract

Use contract `GCC-PILOT@1`, a fixed analytics-pilot scope and a common observation window. All four PAR versions are pinned at version 1 initially. The three canonical keys below denote minimum requirements, not arbitrary labels. Direction is RS_ORIGINATING and residual class is SUBSTANTIVE. The fixture assumes qualified semantic, metric, granularity, temporal, evidence and governance mappings. In production these must be independently established under SPEC-002 and SPEC-008.

| Key | A | B | C | D |
|---|---|---|---|---|
| compute | U | U | U | U |
| interface | U | A | U | ? |
| evidence | A | U | A | U |

U = confirmed UNALIGNED; A = ALIGNED; ? = UNKNOWN; N = NOT_APPLICABLE. Missing entries are UNKNOWN unless an explicit closed-world contract establishes otherwise. Mapping failure is not substantive unalignment. No member may be silently dropped from a strict group query.

A group must be nonempty and all members must have qualified second-level projections. For each key, report COMMON_CONFIRMED if every member is U; otherwise OUT_OF_COMMON_SCOPE if any is N; otherwise NOT_COMMON if any is A; otherwise UNRESOLVED. Retain the underlying member states even when the summary has precedence rules. An unqualified group query is blocked rather than reported as an empty intersection.

The initial matrix contains three aligned, eight unaligned and one unknown entry. These counts describe this fixed comparison universe only.

## 4. Algorithm: strict Unaligned AND

For a nonempty group G and fixed contract c, define U_i(c) as the set of confirmed substantive residual keys of the selected direction and type for member i. Define:

$$C(G,c)=\bigcap_{i\in G} U_i(c).$$

The result is a set of common differences, not a set of common causes. It is a second-level CCC operation over qualified residual projections.

| Group | Confirmed common keys | Unresolved keys |
|---|---|---|
| ABCD | compute | none |
| AC | compute, interface | none |
| BD | compute, evidence | none |
| AD | compute | interface |

B's aligned interface disproves strict commonality for ABCD even though D is unknown. D's unknown interface prevents confirmation for AD. These are distinct conclusions.

![Planned UA-AND architecture](../figures/Fig-009-Unaligned-AND-of-Pairwise-Alignment-Groups.png)

## 5. Organize the group differential tree

For nonempty H contained in G under the same contract and snapshots, C(G,c) is a subset of C(H,c). Define the edge differential:

$$D(H\mid G,c)=C(H,c)\setminus C(G,c).$$

Then C(H,c) = C(G,c) union D(H|G,c). The following tree stores confirmed commonality at the root and additional commonality on edges:

```text
ABCD: {compute}
  +-- AC: +{interface}
  |     +-- A: +{}
  |     +-- C: +{}
  +-- BD: +{evidence}
        +-- B: +{}
        +-- D: +{}  [interface UNKNOWN retained separately]
```

AD is an additional overlapping group with an empty initial edge differential relative to ABCD. Empty differential does not mean the group has no intelligence or no unresolved questions. If multiple parents are used in a DAG extension, compute each edge relative to its own parent. Do not add overlapping resource totals twice.

Each node may retain diagnostic methods, intervention candidates, verification contracts and counterexamples. Structural commonality can be inherited exactly under the fixed contract; method suitability and evidence are conditional; authority is never inherited automatically.

![Planned UGDT architecture](../figures/Fig-011-Unaligned-Group-Differential-Tree.png)

## 6. Diagnose the common compute residual

| Member | Synthetic diagnostic result | Hardware expansion suitability |
|---|---|---|
| A | Hardware shortfall supported | PASS |
| B | Certification failure supported | FAIL |
| C | Hardware shortfall supported | PASS |
| D | Cause unresolved | UNKNOWN |

A shared residual certificate pins the group, contract, member versions, canonical key, direction and evidence references. It is a Calling Driver for diagnosis and method retrieval. It does not establish causation.

A generic diagnostic skeleton can be shared across all four departments: inspect workload compatibility, measure certified capacity, distinguish physical shortage from certification failure, and request evidence where necessary. Its branches differ. Hardware expansion is a candidate shared intervention method for AC only. B needs a certification-specific branch; D needs a separately authorized diagnostic probe. A common cause is not necessary for a reusable diagnostic skeleton.

## 7. Method qualification and sharing modes

A Shared Intervention Method (SIM) specializes the Intervention Method Asset of SPEC-005. Its identity, signature, applicability envelope, method core, adaptation interface, execution and verification templates, lineage and exclusions are versioned. Local qualification is evaluated independently for each member. For method m, the coverage set is P(m,G) = {i in G: Q_i(m) = PASS}.

For the hardware method, P(m,ABCD) = {A,C}. PASS here means method applicability in the synthetic fixture, not permission to deploy. Execution requires separate MTE (Minimal Threshold Evolution) qualification, authorization and independent verification.

Three sharing modes remain independent:

- Knowledge sharing: diagnostic evidence and counterexamples, subject to disclosure permission.
- Method sharing: reusable skeletons and locally qualified adaptations.
- Execution sharing: jointly authorized resource allocation and coordinated action.

A failed joint execution gate does not invalidate a locally suitable method. Conversely, a useful shared method does not create a right to access another department's resources.

## 8. Cooperation economy and higher-order residual

Assume equivalent certified service quality, time horizon and complete synthetic cost units. Independent upgrades cost 8 each, totaling 16. A shared service costs 12, with local adaptation costs 1 each and coordination cost c. Shared cost is 14+c; potential saving is 2-c. At c=1, shared cost is 15 and saving is 1. At c=3, shared cost is 17 and independent execution is cheaper by 1. Break-even is c=2.

However, A requires six concurrent capacity units and C requires five. The shared service provides ten. Each individual demand fits, but simultaneous demand is eleven. The collective capacity margin is 10-11=-1 and the higher-order residual is 1. A favorable cost score cannot compensate for this failed hard gate.

| Candidate | Cost | Capacity gate | Decision |
|---|---:|---|---|
| Independent upgrades | 16 | Assumed individually sufficient | Candidate, subject to local gates |
| Shared service, c=1 | 15 | FAIL: 10 < 11 | Block joint execution |
| Shared service, c=3 | 17 | FAIL: 10 < 11 | Block joint execution |

Increasing shared capacity to eleven removes this particular residual, but costs must be re-estimated and all other gates requalified. Scheduling may be another candidate only if concurrency requirements permit it; silently reducing required service is not alignment. The higher-order residual becomes a new DRDSA input. No spending or deployment is authorized by this lab.

## 9. Reference procedure

```text
pin PAR versions and group comparison contract
qualify every member projection; block invalid groups
compute strict UA-AND and retain four-state summaries
construct bounded candidate subgroups and edge differentials
for each common residual:
    create a versioned shared residual certificate
    localize causes independently; retain unknowns
    retrieve, weakly inherit, adapt or generate candidate methods
    qualify applicability for each member
    retain knowledge and method sharing where permitted
    if joint execution is proposed:
        check joint resources, dependencies, safety and authority
        score only qualified candidates under a fixed evaluation contract
        if blocked: record higher-order residual and stop execution
        otherwise: obtain explicit authorization and verify independently
append learning episodes, including negative evidence
invalidate affected dependencies and refresh relevant groups
```

Generation, execution and verification are distinct MET (Method Evolution and Transfer) responsibilities. The procedure is bounded by search, communication, cost and retry budgets.

## 10. Executable Python 3 laboratory

Save the following block as `lab.py` and run `python3 lab.py`. No third-party packages are required. The program models explicit state and qualification decisions; it does not infer real causes or perform real interventions.

```python
KEYS = ('compute', 'interface', 'evidence')
rows = dict(A=('U','U','A'), B=('U','A','U'),
            C=('U','U','A'), D=('U','?','U'))
qualified = dict.fromkeys(rows, True)

def group_states(members):
    members = tuple(members)
    if not members or len(set(members)) != len(members):
        raise ValueError('invalid membership')
    if not all(qualified.get(i, False) for i in members):
        raise ValueError('unqualified member')
    result = {}
    for j, key in enumerate(KEYS):
        s = [rows[i][j] for i in members]
        if not set(s) <= {'U','A','?','N'}:
            raise ValueError('invalid state')
        result[key] = ('COMMON' if all(x == 'U' for x in s)
                       else 'OUT_OF_SCOPE' if 'N' in s
                       else 'NOT_COMMON' if 'A' in s
                       else 'UNRESOLVED')
    return result

def common(members):
    return {k for k,v in group_states(members).items() if v == 'COMMON'}

def oracle(members):
    return set.intersection(*[{k for k,s in zip(KEYS, rows[i])
                               if s == 'U'} for i in members])

def differential(parent, child):
    if not set(child) <= set(parent):
        raise ValueError('not a subgroup')
    return common(child) - common(parent)

def joint_check(capacity, coordination):
    demand = 6 + 5
    return {'margin': capacity-demand,
            'residual': max(0, demand-capacity),
            'capacity_pass': capacity >= demand,
            'saving': 16-(14+coordination),
            'execution_authorized': False}

assert common('ABCD') == {'compute'}
assert common('AC') == {'compute','interface'}
assert common('BD') == {'compute','evidence'}
assert group_states('AD')['interface'] == 'UNRESOLVED'
assert group_states('ABCD')['interface'] == 'NOT_COMMON'
for g in ('ABCD','AC','BD','AD','A','B','C','D'):
    assert common(g) == oracle(g)
    assert common(g) == common(g[::-1])
for g in ('AC','BD','AD'):
    assert common('ABCD') | differential('ABCD',g) == common(g)
assert differential('ABCD','AC') == {'interface'}
assert differential('ABCD','BD') == {'evidence'}
for invalid in ('', 'AA'):
    try:
        common(invalid)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid group accepted')
qualified['D'] = False
try:
    common('AD')
except ValueError:
    pass
else:
    raise AssertionError('unqualified group accepted')
qualified['D'] = True
rows['D'] = ('U','N','U')
assert group_states('AD')['interface'] == 'OUT_OF_SCOPE'
rows['D'] = ('U','U','U')  # new qualified evidence, not an intervention
assert common('AD') == {'compute','interface'}
assert common('ABCD') == {'compute'}
assert common('AD') == oracle('AD')
method_q = dict(A='PASS', B='FAIL', C='PASS', D='UNKNOWN')
coverage = {i for i,q in method_q.items() if q == 'PASS'}
assert coverage == {'A','C'}
assert joint_check(10,1)['residual'] == 1
assert joint_check(10,1)['saving'] == 1
assert not joint_check(10,1)['capacity_pass']
assert joint_check(10,3)['saving'] == -1
assert joint_check(10,2)['saving'] == 0
assert joint_check(11,1)['capacity_pass']
assert not joint_check(11,1)['execution_authorized']
print('Root:', sorted(common('ABCD')))
print('AC differential:', sorted(differential('ABCD','AC')))
print('AD after discovery:', sorted(common('AD')))
print('Method coverage:', sorted(coverage))
print('Joint check:', joint_check(10,1))
print('All laboratory assertions passed.')
```

## 11. Expected output and interpretation

```text
Root: ['compute']
AC differential: ['interface']
AD after discovery: ['compute', 'interface']
Method coverage: ['A', 'C']
Joint check: {'margin': -1, 'residual': 1, 'capacity_pass': False, 'saving': 1, 'execution_authorized': False}
All laboratory assertions passed.
```

The independent set-intersection oracle checks confirmed commonality, not the entire four-state reporting logic. Explicit assertions check selected unknown and scope cases. The program does not implement persistent transactions, real mapping qualification or a full method registry.

## 12. Learning episode and incremental maintenance

```json
{
  "episode_id": "LE-EX004-001",
  "version": 1,
  "evidence_status": "SYNTHETIC",
  "contract_ref": "GCC-PILOT@1",
  "member_refs": ["PAR-A@1", "PAR-C@1"],
  "shared_residual": "compute",
  "method_ref": "SIM-HARDWARE@1",
  "local_applicability": {"A": "PASS", "C": "PASS"},
  "joint_capacity_gate": "FAIL",
  "joint_capacity_residual": 1,
  "potential_cost_saving": 1,
  "execution_authorized": false,
  "execution_performed": false,
  "learning_seed": "check simultaneous demand before shared allocation"
}
```

When D's interface evidence changes from UNKNOWN to UNALIGNED, create a new PAR-D version and refresh dependent PAGs ROOT, BD and AD; AC is unaffected. AD gains a confirmed common key, ROOT does not. Update affected edge differentials even when a child commonality is unchanged but its parent changes. Preserve the old snapshots for reproducibility.

This is Discovery Growth, not verified substantive improvement. Track mapping improvement, substantive growth, qualification change, retirement and scope change separately. No threshold debt is incurred by the blocked synthetic proposal. Future deferred burdens must be recorded explicitly; mandatory gates cannot be deferred.

## 13. Verification matrix

| Test | Expected result | Coverage |
|---|---|---|
| T01 Root intersection | compute only | Code |
| T02 AC subgroup | compute + interface | Code |
| T03 BD subgroup | compute + evidence | Code |
| T04 Unknown AD interface | unresolved | Code |
| T05 Aligned member disproves commonality | not common | Code |
| T06 Empty or duplicate membership | reject | Code |
| T07 Unqualified member | block | Code |
| T08 Explicit N/A | out of scope | Code |
| T09 Permutation invariance and oracle | equal sets | Code |
| T10 Edge reconstruction | exact | Code |
| T11 New evidence | AD changes, root unchanged | Code |
| T12 Method coverage | AC only | Code fixture |
| T13 Collective capacity | fail by one | Code |
| T14 Coordination break-even | c=2 | Code |
| T15 Capacity pass without authority | no execution | Code |
| T16 Incompatible mapping or direction | reject projection | Extension |
| T17 Overlapping resource reservations | no double counting | Extension |
| T18 Failed independent verification | no verified growth | Extension |
| T19 Concurrent version update | reject stale commit | Extension |
| T20 Withdrawal or revoked disclosure | invalidate affected access | Extension |

## 14. Benchmark design

Compare G1 independent pairwise matching, G2 DRDSA and G3 PSA + UA-AND on identical qualified inputs; add G0 global re-optimization as a competent baseline and G4 GAML for repeated held-out episodes. Count comparison operations, mapping and qualification costs, method discovery and adaptation costs, coordination, maintenance, failures and verification. For the finite fixture, dense root evaluation visits twelve member-key entries. This is an operation count, not a runtime measurement. Subgroup enumeration can grow as 2^n-1; use bounded candidate generation and posting indexes rather than assuming exhaustive search is economical.

Report common-residual precision and recall against a qualified oracle, unknown coverage, local method applicability, false qualification rates, joint feasibility, total cost and retained alternatives. A method-sharing advantage is a hypothesis until measured on held-out tasks with equivalent outcomes. Record negative results and cases where independent methods are cheaper.

## 15. Relay questions

1. Can a learned diagnostic skeleton distinguish physical capacity from certification failure with fewer qualified probes?
2. How can a residual posting index discover useful overlapping groups without exhaustive enumeration?
3. Can a node learn when to inherit a method versus generate a new branch, including negative transfer costs?
4. How can a higher-order capacity residual trigger a new cross-space calling path without violating local authority?
5. How should confidential evidence be summarized for collective learning while preserving withdrawal and disclosure boundaries?
6. Can repeated MBA case cohorts improve the same method registry on held-out cases rather than merely accumulate documents?

## 16. Related specifications and conclusion

- [SPEC-007 — Pairwise Alignment Record](../specs/SPEC-007-Pairwise-Alignment-Record.md)
- [SPEC-008 — Pairwise Alignment Group](../specs/SPEC-008-Pairwise-Alignment-Group.md)
- [SPEC-009 — Unaligned AND Operator](../specs/SPEC-009-Unaligned-AND-Operator.md)
- [SPEC-010 — Shared Residual and Method Qualification](../specs/SPEC-010-Shared-Residual-and-Method-Qualification.md)
- [SPEC-011 — Unaligned Group Differential Tree](../specs/SPEC-011-Unaligned-Group-Differential-Tree.md)
- [SPEC-012 — Growing Alignment Learning Loop](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md)
- Next: [EX-005 — Enterprise Strategy and Department Alignment](EX-005-Enterprise-Strategy-and-Department-Alignment.md)

Figure links refer to planned repository assets. The experiment establishes reproducible synthetic behavior only; comparative performance, real-world causal validity and autonomous collective learning remain open research questions.

**Discover common differences, learn reusable methods, and preserve the freedom to cooperate without requiring cooperation as a condition of learning.**
