# RIMTE-004 — MTE Selection and Evolutionary Entry Thresholds

**Research series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Conceptual research and proposed engineering model; empirical validation pending.

## Abstract

Intelligent societies do not necessarily select the methods that achieve the highest rational evaluation. They select and retain methods under heterogeneous conditions of knowledge, resources, incentives, cooperation, execution capability, and institutional legitimacy. This paper develops Minimal Threshold Evolution (MTE) as a candidate engineering perspective on evolutionary entry: a method must acquire sufficient conditions to enter a viable process of execution, verification, and subsequent evolution. The research separates entry qualification from optimality, distinguishes minimal thresholds from minimal changes, and proposes active interventions that modify the relationship between Rational Space and Selection Space. A formal threshold model, a transition-path algorithm, and a synthetic enterprise example illustrate how initially inadmissible methods may become feasible through intermediate structures. The paper connects MTE qualification to dual-residual alignment, pairwise alignment, and Unaligned AND, while preserving autonomy, independent exploration, and the possibility of rejecting an intervention. Its principal contribution is a proposed computational interface between selection and growing method intelligence, rather than a universal explanation of social or biological evolution.

**Keywords:** Minimal Threshold Evolution; evolutionary entry; adoptability; dual-space alignment; active intervention; transition paths; method learning; Structural Intelligence.

## 1. Introduction: entering evolution is a distinct intelligence problem

RIMTE-003 separates rational optimality from practical adoptability. A method may be well supported by evidence yet remain inaccessible to the participants expected to execute it. Conversely, an easily adopted method may have weak evidence or undesirable long-term consequences.

The distinction suggests that discovering a method and enabling its entry into reality are different intelligence responsibilities. An intelligent system should be capable of learning both.

MTE is used here in its Structural Intelligence sense: **Minimal Threshold Evolution**. It must not be confused with MET, Method Evolution and Transfer. MTE concerns the conditions of evolutionary entry and continuation; MET concerns the learning, inheritance, adaptation, and transfer of methods.

The central hypothesis is that, in many heterogeneous societies, entry qualification acts as a gate on the realization of rational value. This does not imply that low-quality methods always prevail, that thresholds are the sole cause of selection, or that the selected method is legitimate merely because it succeeds.

## 2. Evolutionary entry and its boundaries

An evolutionary entry is a transition from a candidate method to a qualified opportunity for execution and learning. Entry may be local, temporary, reversible, or conditional. It need not imply organization-wide adoption.

The proposed model distinguishes five stages:

| Stage | Responsibility | Evidence of completion |
|---|---|---|
| Discovery | Generate a candidate | Explicit method representation |
| Rational qualification | Evaluate evidence, objectives, and constraints | Qualified evaluation record |
| Entry qualification | Establish sufficient adoption and execution conditions | Threshold and governance record |
| Execution and verification | Test the method in a declared scope | Observed outcomes and deviations |
| Retention or evolution | Retain, adapt, transfer, or retire the method | Versioned learning decision |

A method that crosses an entry threshold may still fail during execution. A successful pilot may still fail at scale. Consequently, entry, retention, and expansion require separate qualifications.

MTE is not a claim that every social process follows a single threshold law. It is a proposed way to expose and compute conditions that would otherwise remain implicit in adoption decisions.

## 3. A multi-perspective threshold model

Let `s` denote a versioned society state, `m` a candidate method, and `C` a proposed coalition of participants. For each applicable perspective `k`, define a capability or condition measure `g_k(m,C,s)` and a minimum sufficient requirement `theta_k(m,C,s)`.

The signed threshold margin is

$$d_k(m,C,s)=g_k(m,C,s)-\theta_k(m,C,s).$$

All measures must be oriented so that a nonnegative margin denotes satisfaction. For a maximum-cost constraint, for example, the margin is budget minus cost. Margins with different units must not be added without a qualified transformation.

Candidate perspectives include:

- evidence and technical readiness;
- participant understanding and voluntary commitment;
- available resources and execution capacity;
- coordination and interface compatibility;
- risk tolerance and recovery capacity;
- authorization, rights, and institutional legitimacy.

Let `K_hard` contain the applicable noncompensable requirements. Define the entry predicate

$$E(m,C,s)=G(m,C,s)\land\bigwedge_{k\in K_{hard}}[d_k(m,C,s)\geq0],$$

where `G` represents governance and safety qualification. The predicate is evaluated with three-valued evidence semantics: qualified, disqualified, or unknown. Unknown evidence cannot authorize execution. A confirmed violation disqualifies entry even if other requirements are satisfied.

Soft preferences may inform ranking among qualified candidates but must not compensate for failed hard requirements. In particular, participant rights are not merely negative terms in a utility function.

Thresholds are contextual, not universal constants. Each threshold record should identify its owner, rationale, unit, scope, evidence, uncertainty, and expiration condition.

## 4. Minimal sufficient coalitions

An organization need not obtain unanimous agreement before beginning every legitimate experiment. A pilot may require only a qualified subset of participants, provided that nonparticipants are not subjected to unauthorized effects.

A minimal sufficient coalition is an inclusion-minimal coalition satisfying `E`: no proper subset satisfies the same entry predicate for the declared scope. This differs from a minimum-cardinality coalition or a minimum-cost coalition. Several incomparable minimal sufficient coalitions may exist.

Coalition selection must include dependency checks. A participant may provide an indispensable resource, authorization, or capability even when the numerical participation threshold has already been reached.

For a small MVP, enumerate candidate coalitions or use a declared list of authorized teams. Larger coalition-search problems may be combinatorial and require pruning, constraint solving, or specialized localization methods. No polynomial-time general solution is asserted.

## 5. MTE selection versus optimal selection

Let `M` be a finite candidate method set and `Q(m,s)` a qualified rational evaluation under a declared perspective. Define

$$F(s)=\{m\in M:\exists C, E(m,C,s)=\mathrm{qualified}\}.$$

The rational benchmark is a maximizer over `M`, while the currently realizable benchmark is a maximizer over `F(s)`. If `F(s)` is empty, the system must abstain from execution and seek additional evidence or intervention.

MTE qualification does not require selecting the lowest-quality or lowest-cost method. It first establishes sufficient entry conditions. Rational ranking, uncertainty, long-term value, and alternative paths remain relevant after qualification.

The proposed MTE Selection Priority Hypothesis is therefore conditional: where entry conditions bind, a method that cannot enter execution cannot directly realize its predicted execution value. This logical observation is distinct from the empirical hypothesis that threshold-aware intervention produces better cumulative outcomes than competing policies.

## 6. Minimal threshold is not minimal change

Three concepts must remain separate.

| Concept | Meaning |
|---|---|
| Minimal sufficient threshold | The conditions necessary for a declared viable entry |
| Small-Change intervention | A bounded modification of the current state or method |
| Minimum-cost intervention | The least costly qualified intervention under a specified cost model |

A small interface adaptation may cross an entry threshold. In another case, a new shared infrastructure component may be required. Conversely, a large change may fail to cross the relevant threshold because it addresses the wrong residual.

The engineering objective is not change minimization in isolation. It is to discover qualified, economically justified transitions that preserve valuable options and enable learning. Small-Change is a useful candidate strategy, especially when reversibility and local verification matter, but it is not the definition of MTE.

## 7. Threshold residuals and dual-space intelligence

Rational Space (RS) represents candidate methods, evidence, goals, constraints, and evaluation perspectives. Selection Space (SS) represents actual capabilities, commitments, constraints, and adoption conditions. Neither space is presumed complete or intrinsically superior.

After qualified cross-space mapping, Two-Ways CCC identifies common structure and directional residuals. A rational residual may identify a valuable method requirement that the selection space cannot yet satisfy. A selection residual may reveal local knowledge or constraints omitted by the rational model.

A threshold deficit is a specialized residual:

$$r_k=\max(0,-d_k).$$

It is defined only when the relevant margin is known. Unknown margins remain evidence-acquisition tasks, not numerical zeros.

Not every structural residual is a threshold deficit. Some represent unexplored alternatives, legitimate disagreement, or incompatible perspectives. Preserving these distinctions prevents the alignment system from treating all differences as defects.

The residual record should carry direction, perspective, affected method, scope, evidence, uncertainty, dependencies, and possible intervention families.

## 8. Four families of active threshold intervention

| Family | Typical operation | Qualification question |
|---|---|---|
| Rational Space intervention | Revise a method, objective, or constraint model | Does the revision preserve justified value and evidence? |
| Selection Space intervention | Build capability, provide resources, or enable voluntary cooperation | Is the change authorized, sustainable, and beneficial? |
| Cross-space translation | Improve terminology, interface, or perspective mapping | Does translation preserve meaning and expose uncertainty? |
| Intermediate structure generation | Introduce a pilot, adapter, shared service, or staged method | Does the new structure genuinely enable a viable transition? |

Threshold revision is itself an intervention requiring authorization and evidence. Lowering a safety requirement merely to make a method admissible is not a qualified success. A legitimate scope reduction, by contrast, may change which requirements apply without weakening the requirements of the original full-scale method.

The four families may be composed. A shared adapter can reduce resource demand, while training increases execution capability and a pilot supplies missing evidence. The resulting method should record which change addressed which residual.

## 9. Growing transition paths

Let `h` be an intervention and `T(s,h)` a candidate state transition. A path is a sequence

$$s_0\xrightarrow{h_0}s_1\xrightarrow{h_1}\cdots\xrightarrow{h_{L-1}}s_L.$$

Each intervention must be independently qualified for its own scope. It is not sufficient to predict that the final state will be beneficial. Intermediate states may consume resources, expose participants to risk, or close future options.

A candidate path evaluation can include expected cumulative benefit, intervention cost, uncertainty, reversibility, resource contention, and option preservation. Hard governance requirements remain outside compensatory scoring.

The system may discover a new feasible method, improve an existing feasible method, or learn that the original target should be revised. Feasible sets need not grow monotonically: resource depletion, changing evidence, or new constraints can remove previously available methods. Growing intelligence therefore means improving the capacity to discover and qualify valuable paths, not guaranteeing perpetual expansion of a set.

## 10. Proposed engineering procedure

The following procedure is a candidate component of ALG-001, not a fourth core algorithm.

```text
MTE_QUALIFIED_INTERVENTION(state, target, scope, budget):
    map = qualify_perspective_mapping(state, target, scope)
    if map is not qualified:
        return EVIDENCE_OR_MAPPING_TASK

    residuals = compute_directional_residuals(map)
    deficits = extract_known_threshold_deficits(residuals)
    candidates = localize_interventions(residuals, deficits)

    for h in candidates:
        qualify h's own execution conditions and authority
        estimate state transition, costs, uncertainty and dependencies
        reject hard-constraint violations and unauthorized effects
        retain qualified candidates within budget

    if no qualified candidate exists:
        return ABSTAIN_WITH_OPEN_RESIDUALS

    h = rank_by_declared_scoring_tree(qualified_candidates)
    execute h only within authorized scope
    observe and verify the resulting state
    record evidence, cost, side effects and unexpected residuals
    re-evaluate target entry qualification
    retain, revise, roll back or escalate according to contract
    return updated_state_and_learning_record
```

Repeated execution requires a budget, iteration limit, progress criterion, and termination or escalation policy. The target need not become qualified within these limits. A failed search is an informative outcome, not permission to relax hard constraints.

With `K` threshold dimensions, `H` candidate interventions, and constant-time per-dimension evaluation, a simple screening pass costs `O(HK)` after mapping and candidate generation. This bound excludes simulation, coalition search, mapping, and real-world verification, which may dominate the computation.

## 11. Bottom-up example: an enterprise analytics platform

Consider a synthetic enterprise with a proposed analytics platform. The full deployment has a rational evaluation of 90 on an illustrative 0–100 scale. A limited pilot scores 65 under the same declared evaluation perspective. These numbers are invented for explanation, not empirical measurements.

| Entry condition | Full deployment requirement | Current capability | Initial margin |
|---|---:|---:|---:|
| Integration capacity (staff-days) | 12 | 8 | -4 |
| Trained operators | 6 | 3 | -3 |
| Qualified data connectors | 4 | 2 | -2 |
| Authorized funding (units) | 20 | 18 | -2 |

Assume the limited pilot requires 4 staff-days, 2 operators, 2 connectors, and 6 funding units, and that its safety and authorization requirements are independently satisfied. It can enter execution without claiming that the full deployment is qualified.

The pilot consumes 4 staff-days and 6 funding units. After the pilot, suppose verified learning and authorized replenishment provide 10 staff-days, 2 additional trained operators, and 10 funding units. The state now contains 14 staff-days, 5 trained operators, 2 connectors, and 22 funding units.

A shared connector adapter is then proposed. Assume it costs 2 staff-days and 2 funding units, adds 2 qualified connectors after testing, and is accompanied by authorized training of one additional operator at no further charge to these tracked budgets. The resulting state is 12 staff-days, 6 operators, 4 connectors, and 20 funding units. All four numerical margins are now zero.

The full deployment is eligible for entry only if its independent governance, safety, evidence, and coordination conditions also hold. If connector tests fail or replenishment is not authorized, the path does not qualify.

This example illustrates the difference between discovering an attractive target and discovering a viable path toward it. It also illustrates why resource accounting must be explicit: a pilot consumes resources and cannot be treated as a free improvement in capability.

## 12. From local thresholds to pairwise alignment groups

ALG-001 (Dual-Residual Driven Space Alignment) localizes deficits and proposes qualified interventions between two spaces. ALG-002 (Pairwise Space Alignment) maintains these relations across heterogeneous participants or organizations. ALG-003 (Unaligned AND of Pairwise Alignment Groups) discovers common confirmed residuals across selected relations after semantic and directional qualification.

For example, several departments may each report connector incompatibility. A qualified Unaligned AND can expose a shared residual and motivate a common adapter. However, common residual labels do not establish common causes or guarantee that a single adapter is suitable for every department.

Shared residual qualification must precede shared method qualification. Each local deployment still requires its own entry and verification record. A group-level resource check is also necessary when multiple qualified local interventions compete for a common resource.

These three algorithms are independently callable and composable. They need not execute as a rigid one-pass pipeline.

## 13. Threshold debt, lock-in, and evolutionary freedom

A method may cross its present entry threshold by deferring costs, transferring risks, or creating obligations for future participants. We call the resulting attributable future burden **Threshold Debt**, a proposed analytical construct rather than a standardized financial metric.

Debt is not necessarily undesirable. An authorized investment may create sufficient future capability to repay its costs. The research concern is hidden, unqualified, or unsustainable debt. A debt record should identify beneficiaries, burden bearers, timing, uncertainty, repayment conditions, and authorization.

MTE Lock-In denotes the possibility that an initially accessible method becomes difficult to replace because of accumulated dependencies, switching costs, or institutional commitments. The system should therefore preserve alternative methods, independent rational evaluation, and exit or rollback mechanisms where feasible.

Alignment must not be measured solely by agreement or residual reduction. Suppression of dissent can reduce reported residuals while damaging both autonomy and information quality. A qualified system must distinguish voluntary acceptance from compliance and protect legitimate disagreement.

## 14. Validation hypotheses and comparative experiments

| Hypothesis | Proposed test | Possible falsifying outcome |
|---|---|---|
| H004-1: Explicit entry qualification reduces infeasible execution attempts | Compare threshold-aware and rational-ranking-only policies on identical tasks | No reduction after accounting for screening overhead |
| H004-2: Residual-driven interventions improve transition economy | Compare targeted interventions with generic adaptation under equal budgets | Equal or worse verified benefit per unit cost |
| H004-3: Shared threshold interventions reduce repeated work | Compare independent pairwise interventions with qualified Unaligned AND reuse | Adaptation and qualification overhead exceeds savings |
| H004-4: Option-preserving paths improve long-horizon outcomes under changing conditions | Compare reversible staged paths with irreversible early commitments | Staging costs outweigh option value across the declared test distribution |

The MVP should include binding and nonbinding thresholds, incomplete evidence, heterogeneous coalitions, shared-resource conflicts, misleading common residual labels, and cases where direct deployment is superior to staging. Report cumulative realized value, failed attempts, total cost, latency, threshold debt, and retained options separately. No experimental superiority is claimed here.

## 15. Research relay: MBA and AI engineering

MBA researchers can select a real adoption problem, identify threshold owners, distinguish stated preferences from actual execution constraints, and design an ethically qualified transition path. Deliverables should include a structured case, evidence records, intervention alternatives, resource accounting, and explicit unresolved questions.

AI engineers can implement typed threshold records, three-valued qualification, residual localization, intervention contracts, and a small transition simulator. They should compare against static matching and direct constrained optimization before introducing more elaborate learning components.

A joint relay can test whether domain knowledge supplied by MBA researchers improves the localization and qualification of AI-generated interventions, and whether computational residual analysis exposes overlooked management constraints.

The larger research opportunity is to make adoption intelligence itself learnable: generation, execution, and verification of transition methods become separable responsibilities whose results can be inherited and adapted by future Brain Units.

## 16. Related work and research positioning

The proposed framework intersects with Herbert Simon's bounded rationality and satisficing, Mark Granovetter's threshold models of collective behavior, Thomas Schelling's micro-to-macro social mechanisms, and research on path dependence and institutional change. It also intersects with constrained optimization, staged planning, and organizational change management.

These traditions provide important conceptual and computational baselines. MTE does not replace them, and its terminology does not establish novelty by itself. The specific research contribution to be tested is the integration of explicit entry qualification with dual-direction residuals, active space intervention, shared residual discovery, and growing method learning.

Selected bibliographic anchors for later verification:

- Simon, H. A. (1955). A Behavioral Model of Rational Choice. *Quarterly Journal of Economics*, 69(1), 99–118.
- Granovetter, M. (1978). Threshold Models of Collective Behavior. *American Journal of Sociology*, 83(6), 1420–1443.
- Schelling, T. C. (1978). *Micromotives and Macrobehavior*. W. W. Norton.
- North, D. C. (1990). *Institutions, Institutional Change and Economic Performance*. Cambridge University Press.

Bibliographic details and the comparative literature review remain subject to release-stage verification.

## 17. Conclusion

The intelligence of selection is not exhausted by choosing among currently feasible methods. It also includes discovering how feasible entry conditions can be created, revised, shared, and learned without sacrificing evidence, autonomy, or future evolutionary freedom.

MTE provides a candidate qualification mechanism for such transitions. Dual-residual alignment supplies intervention targets; pairwise alignment organizes local relationships; Unaligned AND exposes opportunities for shared intervention intelligence. Together, these structures offer an engineering seed for management intelligence both as an AI application and as a component of AI-native societies.

**The objective is not merely to cross today's threshold, but to learn qualified methods through which tomorrow's valuable possibilities can become realizable.**

## Repository connections

- [RIMTE-003 — Optimality and Adoptability Separation](RIMTE-003-Optimality-and-Adoptability-Separation.md)
- [RIMTE-005 — From Social Science to Structural Intelligence](RIMTE-005-From-Social-Science-to-Structural-Intelligence.md)
- [RIMTE-011 — Dual-Residual Driven Space Alignment](RIMTE-011-Dual-Residual-Driven-Space-Alignment.md)
- [RIMTE-012 — Intervention Localization and MTE Qualification](RIMTE-012-Intervention-Localization-and-MTE-Qualification.md)
- [RIMTE-020 — Threshold Debt, Lock-In, and Evolutionary Freedom](RIMTE-020-Threshold-Debt-Lock-In-and-Evolutionary-Freedom.md)
- [SPEC-006 — MTE Qualification and Intervention Scoring](../specs/SPEC-006-MTE-Qualification-and-Intervention-Scoring.md)
- [EX-002 — Active Intervention and MTE Path Lab](../examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md)

**Planned figure:** Fig-002 — Optimality and Adoptability Separation (shared with RIMTE-003). Fig-007 — MTE Qualification and Growing Intervention Paths provides complementary engineering detail. Figures and forward references are planned repository assets, not completed evidence.
