# SPEC-012 — Growing Alignment Learning Loop

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0 | **Status:** Proposed engineering specification  
**Primary research:** RIMTE-019; supporting papers RIMTE-010, 018, 020, 023 and 024.

## 1. Purpose and normative scope

Growing Alignment Method Learning (GAML) organizes the production, application, verification, inheritance and controlled evolution of methods that align independently evolving Rational Spaces (RS) and Selection Spaces (SS). It is a learning architecture, not a claim that a particular learner has already demonstrated autonomous improvement.

MTE means **Minimal Threshold Evolution**; MET means **Method Evolution and Transfer**. MTE governs qualified evolutionary entry; MET supplies the separation of method generation, execution and verification. Neither implies permission to override another participant's constraints.

MUST denotes a conformance requirement, SHOULD a recommended default, and MAY an optional implementation. The MVP uses finite typed sets, explicit predicates, versioned records and a simulated executor. Learned models MAY propose candidates but MUST NOT confer execution authority.

![Growing Alignment Method Learning](../figures/Fig-012-Growing-Alignment-Method-Learning.png)

*Planned Figure 012: three learning levels, online application, offline abstraction and independent verification.*

## 2. Three levels of learning

| Level | Learning object | Expected output | Independent evaluation |
|---|---|---|---|
| L1 — Learning to Align | Qualified mappings and alignment procedures | Improved comparison and localization | Correctness against reference comparisons |
| L2 — Learning to Intervene | Intervention methods and transition paths | Qualified local or collective method candidates | Verified outcomes, costs and side effects |
| L3 — Learning to Learn Alignment Methods | Search, inheritance, qualification and learning-control methods | Improved method-production procedures | Held-out transfer and complete learning cost |

These levels are logical responsibilities rather than mandatory sequential stages. An L3 learner may improve a retrieval policy without modifying any intervention method. Improvements at one level MUST NOT be counted as verified improvements at another without evidence.

## 3. Integration with the three core algorithms

| Component | Learning-loop responsibility |
|---|---|
| ALG-001 DRDSA | Localize dual residuals, diagnose causes and propose interventions |
| ALG-002 PSA | Persist pairwise relationships in PARs and organize qualified PAGs |
| ALG-003 UA-AND | Discover confirmed common directional residuals |
| UGDT | Organize root, subgroup and local differential intelligence |
| GAML | Learn and transfer methods used by all these components |

The algorithms are composable. A single pair can learn without forming a group; a group can learn a diagnostic method without executing a shared intervention. Group membership is not authority.

## 4. Eight method families

| Family | Candidate learning target | Required counterexample |
|---|---|---|
| Mapping | Semantic and metric translation, perspective dispatch | Identical labels with incompatible units |
| Localization | Residual indexing, tree traversal and calling paths | Missed boundary or stale dependency |
| Diagnosis | Cause hypotheses and discriminating probes | Same symptom, different cause |
| Intervention | RSI, SSI, CST and ISG method skeletons | Qualified method with unsuccessful outcome |
| Qualification | Gate evaluation and evidence acquisition | False PASS under missing evidence |
| Transition Path | Intermediate structures and checkpoint planning | Pilot fails or consumes remaining budget |
| Group Organization | PAG formation, subgroup search and UGDT organization | Overlapping groups double-count resources |
| Learning Control | Retrieval, transfer, branching, retirement and stopping | Negative transfer or uncontrolled proliferation |

RSI is Rational Space Intervention; SSI is Selection Space Intervention; CST is Cross-Space Translation; ISG is Intermediate Structure Generation. A method family is independent of its implementation medium: rules, SQL, optimization, FIUs, learned models and human procedures may implement the same contract.

## 5. Extended alignment state

For pair i at time t, define the candidate logical state:

`Z(i,t) = (RS(t), SS(i,t), C(i,t), L(i,t), J(i,t))`

C is qualified CCC; L is mapping intelligence; J is intervention intelligence. The five objects may evolve independently. A transition is represented as `Z(i,t+1) = T(Z(i,t), h(t), xi(t))`, where h is an authorized intervention or structural update and xi denotes external change. This notation is not an identified causal model.

Each state MUST reference immutable source versions, comparison contracts, evidence and governance scope. Changes in mapping, evidence or scope MUST be distinguished from changes in underlying capability. Unknown and not-applicable states MUST remain visible.

## 6. Learning episode and evidence contract

A Learning Episode Record (LER) is a proposed append-only envelope connecting a problem to method production and independently assessed outcomes. It MUST contain identity, context and snapshot references, residual signature, cause hypotheses, candidate methods, selection rationale, qualification records, execution and verification references, cost ledger, outcome classification, counterexamples and disclosure policy.

An episode can close without execution. A rejected candidate, inconclusive probe, failed transfer or revoked authorization can yield useful learning evidence. Absence of execution MUST NOT be recorded as intervention success. A verifier MUST be logically independent of the proposer and use predeclared criteria; organizational independence SHOULD be required for consequential deployments.

The following is a synthetic record, not a measured result:

```json
{
  "episode_id": "LER-AC-001",
  "version": 1,
  "status": "CLOSED_WITH_BLOCKER",
  "node_ref": "UGDT-AC@3",
  "group_ref": "PAG-AC@2",
  "comparison_ref": "GCC-COMPUTE-01@2",
  "member_refs": ["PAR-A@7", "PAR-C@9"],
  "residual_signature": {
    "key": "certified_concurrent_capacity",
    "direction": "RS_ORIGINATING",
    "type": "capacity_shortfall"
  },
  "method_ref": "SIM-CAPACITY@1",
  "local_qualification": {"A": "PASS", "C": "PASS"},
  "collective_qualification": "FAIL",
  "joint_demand": 11,
  "available_capacity": 10,
  "higher_order_residual": 1,
  "execution_authorized": false,
  "execution_ref": null,
  "verification_status": "NOT_EXECUTED",
  "learning_event": "COLLECTIVE_CAPACITY_COUNTEREXAMPLE",
  "sharing_mode": "METHOD_SHARING",
  "synthetic": true
}
```

## 7. Method registry and lifecycle

GAML MUST reuse the IMA and SIM contracts in SPEC-005 and SPEC-010. A method registry indexes identity, family, signature, applicability envelope, adaptation interface, lineage, qualification evidence, negative evidence, version and lifecycle. Qualification is context-specific, not a permanent global property of a method.

Recommended lifecycle: PROPOSED → LOCALLY_VERIFIED → TRANSFER_CANDIDATE. SUSPENDED and RETIRED are available from any applicable state. A transfer candidate MUST receive independent target-context qualification. A failed target application MUST NOT erase valid source-context evidence; it may narrow the envelope or create a specialized child. A revised method MUST receive a new version. Historical versions remain auditable subject to lawful retention and disclosure policies.

## 8. Multi-directional inheritance

UGDT nodes organize method references, not universal execution rights. Downward inheritance supplies mother-method seeds to subgroups and local nodes. Upward abstraction extracts reusable skeletons from verified local experiences. Lateral transfer searches compatible nodes or unrelated groups using qualified signatures.

Exact structural inheritance under a fixed comparison contract differs from weak method inheritance. Evidence transfer MUST preserve context and uncertainty. Execution authority MUST never be inherited. A mother method may contain branches for heterogeneous causes; common cause is not necessary for a common diagnostic procedure. Each branch must expose its own prerequisites and failure conditions.

A transfer proposal SHOULD record source and target signatures, changed assumptions, adaptation cost, expected benefit, negative evidence and a verification plan. A child MUST retain a lineage link even when its method core diverges substantially.

## 9. Online and offline learning planes

Online processing SHOULD retrieve existing qualified candidates first, localize changes, perform bounded probes and update dependent records. Offline processing MAY aggregate permitted episodes, abstract mother methods, train mapping or dispatch models, calibrate scoring and propose new branches.

Offline outputs enter the registry as proposals. They MUST pass held-out evaluation and applicable local qualification before promotion. Training and evaluation episodes SHOULD be split by context or time to prevent leakage from closely related child methods. Online dispatch MUST pin the model and policy version used for each decision. A rollback MUST restore a compatible prior policy without deleting historical evidence.

## 10. Reference learning procedure

```text
GAML_STEP(trigger, scope, budget, policy):
    pin current snapshots, contracts, registry and policy
    check disclosure rights and remaining learning budget
    locate affected PARs, PAGs and UGDT nodes
    refresh qualified mappings and directional residuals
    diagnose causes; preserve alternative hypotheses and UNKNOWN
    if useful and authorized: perform bounded diagnostic probe
    candidates = retrieve + weak_inherit + adapt + generate
    deduplicate candidates and enforce branching budget
    for each candidate:
        evaluate applicability and mandatory gates
        retain failures and unknowns with evidence
        score only PASS candidates under pinned scoring policy
    select qualified alternative or defer with explicit reason
    if collective execution proposed:
        independently qualify joint resources and commitments
    if execution selected and explicitly authorized:
        revalidate versions, permissions and resource reservations
        execute bounded EC; independently verify against VC
    else:
        record non-execution and its reason
    append learning episode and cost ledger
    invalidate dependent records; publish consistent new versions
    enqueue permitted experiences for offline abstraction
    return episode, updated references, remaining budget

OFFLINE_LEARN(episodes, family, budget):
    filter permitted evidence; partition train and held-out contexts
    extract reusable patterns and negative evidence
    propose mother methods, child branches or learning policies
    evaluate against frozen baselines and held-out cases
    if evidence supports promotion and governance permits:
        publish new candidate version with applicability envelope
    else:
        retain counterexample or retire candidate
    never transfer execution authority
```

Every recursive call MUST consume a finite budget or advance a declared stopping condition. Termination reasons include insufficient evidence, exhausted budget, no qualified alternative, legitimate refusal, revoked authority and no meaningful expected improvement. A legitimate disagreement is not a defect to be forcibly removed.

## 11. Qualification and scoring of learning methods

Learning methods themselves require qualification. A retrieval policy that is faster but omits mandatory constraints fails qualification. A model that reduces apparent residual count by hiding unknowns or dissent fails evaluation. The learning controller MUST NOT change mandatory safety, rights or authority thresholds without independent authorized policy revision.

For eligible candidates, a simple economy baseline is `E[delta V] / (Cost + lambda * Risk + epsilon)`, where units are normalized by an explicit scoring contract, epsilon is positive, and risk is not double-counted in cost. This is optional; a multi-perspective Scoring Tree with Uncertainty is preferred when tradeoffs are not commensurable. Hard gates are noncompensatory. Unknown critical evidence blocks execution. Overlapping score intervals do not establish robust dominance.

## 12. Bottom-up collective learning laboratory

Use the canonical synthetic analytics case under one qualified group contract:

| Residual | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | UNKNOWN |
| Evidence controls | A | U | A | U |

U means confirmed unaligned; A means aligned. The full group has common compute residual; AC additionally has interface; BD additionally has evidence controls. A and C have hardware shortages, B has a certification failure, D has unknown cause. A root diagnostic method can branch by cause; a hardware expansion method is a candidate for AC, not automatically for B or D.

A and C demand 6 and 5 concurrent units respectively. A shared resource of 10 units passes each isolated capacity check but fails joint capacity by 1. Preserve method sharing while blocking joint execution. Independent execution costs 16; shared execution would cost 14 plus coordination c, assuming equivalent outcomes and full cost accounting. At c=1 potential saving is 1; at c=3 potential loss is 1. Neither estimate authorizes execution.

When D's interface becomes confirmed U through new evidence, AD gains a common interface residual. This is discovery growth unless an underlying state change is independently established. If C reports an omitted retention constraint, update RS through an authorized RSI and report scope change separately.

## 13. Learning economy and controlled proliferation

For an illustrative transfer case, independent discovery costs 4 units; retrieval costs 1, adaptation a, and allocated maintenance m. Potential reuse saving is `3-a-m` under equivalent quality and verification costs. If a+m exceeds 3, reuse is not economically superior. Failed retrieval and unsuccessful transfer MUST be included in total cost.

The controller SHOULD limit candidate count, recursion depth, probe cost, concurrent branches and registry growth. Near-duplicate methods SHOULD be merged only after semantic and applicability checks. Rare but important failure branches MUST NOT be removed merely because they are infrequent. Retirement decisions SHOULD consider safety coverage, maintenance burden and alternative availability.

## 14. Growth accounting and evolutionary freedom

Report six distinct growth categories: discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. Use fixed comparison universes for longitudinal comparisons, or explicitly reconcile scope changes. Report unknowns and not-applicable states separately. Track verified benefit, harm, total cost, transfer success and counterexamples; do not equate fewer residuals with better society intelligence.

Maintain threshold debt by category and accountable party: `D_k(t+1)=D_k(t)+A_k(t)-R_k(t)+J_k(t)`, with consistent units, additions A, verified repayment R and revaluation or discovery J. Categories include resource, technical, noncritical evidence, organizational, nonmandatory governance review, dependency and externalized burden. Transfer is not repayment. Mandatory gates cannot be deferred as debt.

Track alternatives, reversibility, portability, exit rights, independent exploration and objective revision. MTE entry should not eliminate EFI evolutionary freedom. A successful short-term intervention may be rejected for unacceptable lock-in or externalized harm.

## 15. Logical interfaces and consistency

| Interface | Responsibility |
|---|---|
| `open_episode(trigger, scope)` | Pin context and establish learning budget |
| `retrieve_methods(signature, family)` | Return versioned candidates and provenance |
| `propose_transfer(source, target)` | Produce adaptation and verification plan |
| `qualify_candidate(candidate, context)` | Evaluate hard gates independently |
| `score_qualified(candidates, policy)` | Compare only eligible alternatives |
| `record_episode(outcome, evidence)` | Append verified or explicitly unresolved experience |
| `abstract_methods(episodes, budget)` | Generate offline proposals |
| `evaluate_transfer(candidate, heldout)` | Assess target-context performance |
| `promote_version(candidate, approval)` | Publish qualified registry revision |
| `invalidate_dependencies(delta)` | Mark affected products stale or refresh them |
| `get_growth_report(scope, baseline)` | Return disaggregated growth and cost measures |
| `retire_method(ref, reason)` | Withdraw candidate while preserving audit lineage |

All interfaces MUST enforce access scope. Use idempotency keys for episode ingestion and execution requests; use compare-and-swap or equivalent transactional protection for current-version pointers. Reverse indexes SHOULD connect methods, evidence, contracts, PARs, PAGs and UGDT nodes. Incremental results MUST match full recomputation under identical inputs. Index locality does not imply bounded total learning cost; model training, search, coordination and verification must be measured separately.

## 16. Benchmark and validation roadmap

Compare G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 GAML. Use identical tasks, initial evidence, hard constraints, budgets and competent implementations. Measure alignment quality, computational economy, intervention economy, method reuse, collective feasibility, evolutionary freedom and learning efficiency. Include mapping, indexing, qualification, generation, execution, coordination, verification, maintenance and recovery costs.

First implement deterministic comparison and a full-recomputation oracle; then persistent PAR/PAG and UA-AND; then UGDT and registry-based retrieval; finally weak inheritance and offline learning. Evaluate repeated tasks and held-out contexts separately. Ablate lineage, negative evidence, qualification, group discovery and learning control. Reject claims of advantage if equivalent outcomes require greater complete cost, if transfer fails on held-out contexts, or if governance violations increase. Report uncertainty and failed trials. No benchmark has been run for this specification.

## 17. Conformance tests

| ID | Fixture and expected result |
|---|---|
| T01 | Same snapshots and policy produce reproducible deterministic comparison |
| T02 | Unqualified mapping blocks substantive comparison |
| T03 | Missing evidence remains UNKNOWN |
| T04 | RS and SS residual directions remain distinct |
| T05 | Same residual with different causes retains separate hypotheses |
| T06 | A diagnostic probe without authorization is blocked |
| T07 | Failed hard gate cannot be compensated by score |
| T08 | Unknown mandatory gate blocks execution |
| T09 | Qualified candidate without authorization is not executed |
| T10 | Stale contract triggers requalification |
| T11 | Failed pilot prevents automatic continuation |
| T12 | Execution completion is not verification success |
| T13 | Duplicate episode ingestion is idempotent |
| T14 | Failed transfer preserves source evidence |
| T15 | Child method records mother lineage |
| T16 | Evidence transfer retains source scope |
| T17 | Method transfer does not transfer authority |
| T18 | Strict AND rejects empty group |
| T19 | ABCD common residual is compute only |
| T20 | AC and BD recover their respective additional residuals |
| T21 | Joint demand 11 exceeds capacity 10 despite local PASS |
| T22 | Method sharing remains possible when joint execution fails |
| T23 | Overlapping group resources are not double-counted |
| T24 | UNKNOWN to U through evidence is discovery growth |
| T25 | Omitted constraint is recorded as scope change |
| T26 | Debt transfer does not reduce total accountable debt |
| T27 | Unauthorized gate relaxation is rejected |
| T28 | Incremental result equals full-recomputation oracle |
| T29 | Held-out evaluation excludes training-context leakage |
| T30 | Negative transfer cost is included in economy ledger |
| T31 | Branch budget exhaustion terminates recursive learning |
| T32 | Revoked consent blocks future execution |
| T33 | Offline candidate cannot self-promote to authorized execution |
| T34 | Registry rollback preserves historical lineage |
| T35 | Legitimate refusal remains visible without punitive scoring |
| T36 | Lower residual count caused by hiding unknowns is rejected as growth |

These are proposed acceptance tests, not executed test results.

## 18. Open research and relay

Open questions include learned perspective translation, causal diagnosis under weak evidence, automatic mother-method abstraction, calibrated scoring trees, bounded subgroup search, privacy-preserving collective learning and long-horizon evolutionary freedom. MBA researchers can supply domain cases, constraints and independent outcome criteria; AI engineers can implement structural contracts, algorithms and learning registries. Their collaboration may itself serve as a BUSI research experiment, subject to independent evaluation.

Related specifications: SPEC-001–003 define representation and comparison; SPEC-004–006 define intervention and qualification; SPEC-007–009 define pairwise and group computation; SPEC-010–011 define shared methods and UGDT. EX-001–004 are planned minimal laboratories, and EX-012 is the planned management-to-AI capstone.

## 19. Guiding principle

> Do not require reality to submit to rationality, nor rationality to surrender to reality. Learn the methods by which both can grow together.

GAML seeks not only improved alignment but improved capacity to produce qualified alignment methods. Its proposed comparative advantages remain research hypotheses until independently verified.
