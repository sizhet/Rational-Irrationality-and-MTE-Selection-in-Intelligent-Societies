# RIMTE-003 — Optimality and Adoptability Separation

## From Rationally Preferred Solutions to Feasible and Growing Selection Spaces

**Research project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Conceptual research and proposed engineering framework; empirical validation pending  
**Series:** Foundational Contradiction and Research Positioning

## Abstract

A solution may be rationally preferred under a specified objective and evidence model without being understandable, acceptable, affordable, executable, or sustainable within an intelligent society. Conversely, a readily adopted solution may lack adequate rational justification or may transfer costs into the future. This paper proposes the Optimality–Adoptability Separation Principle as a foundational engineering hypothesis of RIMTE-SI. It distinguishes Rational Space (RS), Selection Space (SS), and their qualified common structures, and formulates the discrepancy between them as a source of directional residual intelligence rather than merely a failure of decision making. Minimal Threshold Evolution (MTE) provides a perspective on feasible entry and transition paths without assuming that low-threshold choices are globally optimal or inevitably progressive. The paper introduces a minimal formal model, a reproducible illustrative business case, and a research agenda connecting dual-residual alignment, pairwise alignment, and Unaligned AND. The intended contribution is not a replacement for management science or economics, but a computational foundation through which adoption and intervention methods can become explicit, verifiable, transferable, and capable of growth.

**Keywords:** optimality, adoptability, MTE, Rational Space, Selection Space, dual residuals, active intervention, method learning, collective intelligence.

## 1. The foundational contradiction

An intelligent society contains participants with heterogeneous knowledge, objectives, resources, commitments, and capacities. Even when a candidate method is supported by strong evidence, its implementation depends on conditions that may not be represented in the model that produced it.

A technically superior production system may exceed a firm's available capital. A well-supported organizational reform may require incompatible departmental schedules. A useful AI service may require permissions that autonomous Brain Units cannot grant. These examples do not establish that participants are irrational; they demonstrate that rational evaluation and practical selection are different computational responsibilities.

The central proposition is:

> Optimality under a qualified rational model does not imply adoptability under a qualified selection model; adoptability does not imply optimality or legitimacy.

This separation is conditional on the models and perspectives employed. If an optimization model already includes every relevant adoption constraint, the distinction may be represented within a single mathematical program. RIMTE-SI nevertheless proposes separate structural objects when independent ownership, incomplete information, different update rates, or distributed learning make such separation useful.

The purpose is not to declare one space superior. It is to expose their interaction as an engineering object.

## 2. Distinguishing the responsibilities

| Responsibility | Principal question |
|---|---|
| Discovery | What candidate solutions can be generated? |
| Rational evaluation | Which candidates are supported by evidence and objectives? |
| Comprehension | Can relevant participants understand the required commitments? |
| Acceptance | Are participants willing and authorized to cooperate? |
| Affordability | Are the required resources available? |
| Execution | Can the commitments be jointly fulfilled? |
| Maintenance | Can the resulting structure remain viable over time? |
| Legitimacy | Are rights, consent, and governance constraints respected? |

These responsibilities need not be fulfilled by the same Brain Unit. Acceptance is not a proxy for comprehension; compliance is not consent; initial execution is not evidence of long-term sustainability.

The separation also distinguishes a rational recommendation from a prediction of what a society will choose. A descriptive selection model must not automatically become a normative justification for that choice.

## 3. A minimal formal model

Let M be a finite set of candidate methods, s the current societal state, and p a qualified evaluation perspective. Let Q(m; p, s) be a rational evaluation score for method m. For a scalar baseline, define:

$$m_R^* \\in \\arg\\max_{m\\in M} Q(m;p,s).$$

This is a model-relative optimum, not an assertion of universal rationality. Multiple objectives may instead require a Pareto frontier or a Scoring Tree with explicit uncertainty.

For each participant i, let V_i(m,s) be perceived net value, theta_i(s) an acceptance threshold, and w_i a declared nonnegative weight. A simplified acceptance indicator is:

$$a_i(m,s)=\\mathbf{1}[V_i(m,s)\\geq\\theta_i(s)].$$

For positive total weight, define:

$$A(m,s)=\\frac{\\sum_i w_i a_i(m,s)}{\\sum_i w_i}.$$

This is an illustrative aggregation rule, not a universal social choice mechanism. Required consent, veto rights, complementary roles, and interdependent resources must be modeled separately. Unknown acceptance should remain unknown rather than being silently encoded as rejection or approval.

Let E(m,s) represent execution feasibility and G(m,s) represent mandatory governance qualification. For declared thresholds tau and epsilon, a simple feasible set is:

$$F(s)=\\{m\\in M:A(m,s)\\geq\\tau,\\ E(m,s)\\geq\\epsilon,\\ G(m,s)=1\\}.$$

When F is nonempty, the constrained rational choice is:

$$m_F^*\\in\\arg\\max_{m\\in F(s)} Q(m;p,s).$$

If F is empty, the algorithm must report infeasibility or seek qualified interventions; it must not silently relax mandatory governance constraints.

The static optimality gap is:

$$D_Q(s)=Q(m_R^*;p,s)-Q(m_F^*;p,s).$$

For a fixed candidate set and comparable scores this gap is nonnegative. It is undefined when F is empty. It measures a modeled opportunity gap, not the total distance between rational and selection spaces. A zero gap does not prove that all structural residuals have disappeared.

## 4. Dual-space representation

Rational Space contains candidate methods, evidence, objectives, constraints, causal assumptions, and evaluation methods. Selection Space contains participant-specific conditions, available resources, willingness, authority, dependencies, and execution commitments.

Both spaces are independently versioned and capable of learning. A rational model may be corrected by local knowledge discovered in Selection Space. Selection Space may grow through training, resource acquisition, interface adaptation, or voluntary cooperation.

A minimal comparison contract records the perspective identifier, mapping version, scope, units, evidence provenance, uncertainty, and validity interval. Raw heterogeneous objects must not be intersected merely because their labels resemble one another.

![Optimality and Adoptability Separation](../figures/Fig-002-Optimality-and-Adoptability-Separation.png)

*Figure 002 (planned). Conceptual separation between rational evaluation, feasible selection, and transition thresholds. The illustration is not empirical evidence.*

## 5. Two-Ways CCC and directional residuals

Under a qualified common representation p, let R_p and S_p denote comparable structural propositions or conditions derived from RS and SS. A minimal exact-set baseline defines:

$$C_p=R_p\\cap S_p,\\quad U_R=R_p\\setminus C_p,\\quad U_S=S_p\\setminus C_p.$$

This is a simplified implementation of common-structure and directional-residual extraction, not a complete definition of Two-Ways CCC across all SI structures.

U_R may include rationally supported requirements that are not currently feasible. U_S may include local constraints, practical knowledge, or adopted practices that are not adequately represented in the rational model. A residual is not necessarily an error. It may be a justified disagreement, an unresolved mapping, a missing observation, or a valuable source of new intelligence.

The baseline requires explicit comparison states: confirmed aligned, confirmed unaligned, and unknown. Set subtraction is valid only within the qualified comparison domain; absent observations are not confirmed mismatches.

Each residual record should retain direction, perspective, affected objects, evidence, severity, uncertainty, and candidate intervention references. This permits localization without repeatedly recomputing every aspect of both spaces.

## 6. MTE and the evolution of feasibility

Minimal Threshold Evolution (MTE) concerns viable entry into an evolutionary transition. It is distinct from Method Evolution and Transfer (MET), which concerns the evolution and transfer of methods.

The MTE selection priority hypothesis proposes that, under certain resource and coordination constraints, a sufficiently viable transition can be selected before a higher-scoring but inaccessible alternative. This is not a universal law. Institutions may delay adoption, deliberately invest in a high-threshold alternative, or reject all available candidates.

Let h be an intervention and T(s,h) a proposed state transition. A transition is qualified only when its required resources, consent, safety, and execution conditions are satisfied. A growing path is a sequence:

$$s_0\\xrightarrow{h_0}s_1\\xrightarrow{h_1}\\cdots\\xrightarrow{h_{k-1}}s_k.$$

Every intermediate state must be assessed on its own merits. A low entry threshold is not necessarily a small structural change, nor does a sequence of locally viable steps guarantee a desirable endpoint.

The research objective is to learn interventions that expand useful feasible opportunities while preserving independent exploration and the right to decline cooperation. Feasible sets need not grow monotonically: new evidence, resource depletion, or revised safety requirements may legitimately remove options.

## 7. Active intervention as an independent intelligence responsibility

Four candidate intervention families follow from the dual-space model.

| Family | Example | Qualification question |
|---|---|---|
| Rational Space intervention | Incorporate a previously omitted operational constraint | Does the revised model improve evidential adequacy? |
| Selection Space intervention | Provide voluntary training or shared infrastructure | Does capability grow without coercion or hidden costs? |
| Cross-space translation | Translate a technical requirement into an operational contract | Is meaning preserved and independently understood? |
| Intermediate structure generation | Introduce a reversible pilot or compatible adapter | Is the intermediate state viable and useful? |

An intervention is not merely a persuasion strategy. It is a proposed transformation of a qualified structure. Method generation, execution, and verification should be separable responsibilities.

A simple candidate ranking heuristic is expected qualified alignment benefit divided by cost plus a risk penalty and a positive stabilizing constant. Such a ratio is appropriate only after mandatory constraints have been checked and quantities have been normalized. A richer implementation may use a multi-perspective Scoring Tree, uncertainty intervals, and explicit trade-offs.

Reducing residual counts alone is unsafe: deleting dissenting participants, suppressing evidence, or narrowing the rational model can create apparent alignment without producing useful intelligence.

## 8. Bottom-up MBA example

Consider a hypothetical enterprise selecting a data modernization method. The following values are synthetic, chosen solely to demonstrate the calculation. Scores use a common 0–100 evaluation scale; acceptance is an assumed fraction of equally weighted participants. All four candidates are assumed to satisfy the mandatory governance and execution checks for this simplified example.

| Candidate | Rational score | Acceptance | Feasible at tau = 0.70? |
|---|---:|---:|---|
| A: enterprise-wide replacement | 96 | 0.25 | No |
| B: modular migration | 83 | 0.55 | No |
| C: interoperable pilot | 69 | 0.78 | Yes |
| D: retain current system | 48 | 0.94 | Yes |

The rational optimum is A, while the feasible optimum is C. The modeled gap is 27 points. Selecting C need not mean abandoning A or B. The enterprise may retain them as candidates while learning whether a pilot can improve the conditions for a later transition.

Suppose a qualified shared-interface intervention costs six illustrative resource units and increases acceptance of B to 0.75, with execution and governance checks still satisfied. Holding rational scores fixed for this calculation, B becomes the feasible optimum and the gap falls to 13 points. This is a hypothetical state transition, not a measured causal effect. The pilot and interface costs must be included in any cumulative economic comparison.

A counterexample is equally important: if the pilot creates proprietary dependencies or exhausts the budget, it may make A less feasible. A direct investment in B could then be preferable. MTE-based intervention must be compared with direct investment and other transition strategies rather than assumed superior.

## 9. From individual adoption gaps to group intelligence

A single enterprise-wide acceptance score hides departmental structure. Instead, construct independent Pairwise Alignment records between the strategy space and the selection spaces of engineering, operations, finance, and other relevant participants.

Each pair can expose directional residuals, mapping uncertainty, and intervention candidates. Suppose engineering and operations both have a confirmed interface compatibility residual under a shared perspective, while finance has an unrelated budget residual. Strict Unaligned AND over all three pairs is empty; over the engineering–operations subgroup it returns the interface residual.

This result identifies a candidate common problem, not a proven common cause or reusable method. Shared residual qualification must precede shared method qualification. Local verification remains necessary after dispatch.

Pairwise feasibility also does not guarantee joint feasibility: two departments may independently commit the same shared resource. Group-level dependency and capacity checks are therefore required before execution. Higher-order residuals remain an explicit research extension.

## 10. The three core algorithms

| Algorithm | Responsibility in optimality–adoptability separation |
|---|---|
| ALG-001 — Dual-Residual Driven Space Alignment | Localize directional residuals, propose qualified interventions, and verify changes in both spaces. |
| ALG-002 — Pairwise Space Alignment | Organize independent, versioned alignment relations across multiple heterogeneous spaces. |
| ALG-003 — Unaligned AND of Pairwise Alignment Groups | Extract qualified common unresolved structures and identify opportunities for shared intervention intelligence. |

The three algorithms form composable computational levels, not an obligatory linear pipeline. A new shared residual can trigger ALG-001 on a particular pair; a local intervention can invalidate a group result and trigger incremental maintenance.

A minimal orchestration baseline is:

```text
for each selected pair:
    qualify perspective and evidence
    extract confirmed common structures, directional residuals, unknowns
    propose and qualify local interventions
for each selected group of pairs:
    map comparable directional residuals
    compute strict AND over confirmed unresolved structures
    qualify shared residuals and candidate shared methods separately
verify joint resource, governance, and execution constraints
execute only authorized interventions
observe effects, update affected records, retain method evidence
```

This is proposed pseudocode, not an implemented or benchmarked system.

## 11. Threshold debt and evolutionary freedom

An intervention can cross a current acceptance threshold by postponing costs, shifting risk to another participant, or making commitments that constrain future choices. RIMTE-SI proposes Threshold Debt as a research object for recording such deferred or transferred burdens.

Not every deferred cost is harmful. A financed investment may produce sufficient future value. Qualification should record who bears the obligation, when it matures, its uncertainty, and the available exit or rollback options. Unfunded commitments and unconsented risk transfers must not be hidden by a favorable adoption score.

MTE Lock-In denotes a proposed failure mode in which an initially viable transition makes superior future alternatives inaccessible. It motivates preserving rejected candidates, independent exploration, interoperable interfaces, and explicit transition costs.

The goal is growing qualified alignment, not compulsory consensus. A principled refusal may remain an appropriate residual indefinitely.

## 12. Related work and scope

Bounded rationality and satisficing (Simon) distinguish practical decision processes from idealized optimization. Threshold models of collective behavior (Granovetter) study how heterogeneous participation thresholds shape aggregate outcomes. Collective action (Olson), social choice (Arrow), and institutional economics (North) illuminate coordination, aggregation, and institutional constraints. Distributed knowledge (Hayek) provides an important counterpoint to treating a central rational model as complete. Diffusion of innovations (Rogers) addresses adoption over time.

RIMTE-SI does not claim that optimality–feasibility separation or adoption thresholds are new mathematical discoveries. Its proposed contribution is the integration of independently evolving structural spaces, directional residual extraction, active intervention, group residual organization, and explicit method learning into a reusable SI engineering architecture. Novelty relative to existing multi-agent planning, constraint optimization, process mining, and negotiation systems requires systematic comparison.

## 13. Testable hypotheses and evaluation

| ID | Proposed hypothesis | Falsification or adverse evidence |
|---|---|---|
| H-003-01 | Separate RS/SS representation improves diagnosis of adoption failures under heterogeneous information. | A unified baseline achieves equal or better diagnosis at lower cost. |
| H-003-02 | Dual-direction residuals reveal useful constraints missed by one-way adaptation. | Reverse residuals add no reliable information or introduce excessive noise. |
| H-003-03 | Qualified transition paths improve cumulative realized value in selected constrained settings. | Direct investment or static selection consistently dominates after full costs. |
| H-003-04 | Shared residual grouping reduces repeated intervention work when causes and methods are transferable. | Mapping, qualification, and adaptation overhead exceed savings. |

A controlled MVP should use identical candidate sets, initial states, resource budgets, information access, and governance rules across baselines. Compare static constrained optimization, independent pairwise matching, dual-residual intervention, group residual extraction, and growing method reuse. Include a strong integrated optimization baseline where feasible, and ablate reverse residuals and shared-method qualification separately.

Measure realized cumulative value, mapping accuracy, intervention cost, computation, execution success, uncertainty calibration, deferred obligations, and preserved autonomy. Report failures, not only successful trajectories. No empirical performance claims are made in this paper.

## 14. Open research relay

**MBA relay:** Select a real or synthetic organizational decision. Separate the rational recommendation from acceptance, affordability, execution, and maintenance conditions. Identify at least one residual in each direction, propose two competing interventions, and compare a staged transition with direct implementation. Record who benefits, who bears costs, and which conditions remain unknown.

**AI engineering relay:** Implement the finite candidate baseline and typed comparison records. Reproduce the synthetic example, then introduce missing evidence, changing thresholds, incompatible perspectives, and shared-resource conflicts. Implement the three algorithms incrementally and publish reproducible tests, failure cases, and cost measurements.

The two relays can cooperate: domain researchers provide meaningful objectives and constraints; engineers provide explicit computation and verification. Neither should be treated as a substitute for the other.

## 15. Conclusion

Optimality and adoptability are distinct but interacting intelligence responsibilities. Their separation creates an opportunity to represent the gap, localize its directional residuals, and learn methods that improve both rational understanding and practical feasibility.

MTE supplies a perspective on viable evolutionary entry, while the three core algorithms supply a proposed computational architecture for local and collective alignment. Method learning turns intervention experience into a potential reusable asset.

> Do not allow current rational aspirations to erase real evolutionary thresholds; do not allow current evolutionary thresholds to define the limits of future rational intelligence.

The objective is not simply to select a better method today, but to grow the intelligence through which better methods can become feasible tomorrow.

## References and further reading

The following foundational works are provided as orientation; bibliographic details and the broader comparative literature should be checked before release.

- Simon, H. A. (1955). A Behavioral Model of Rational Choice. *Quarterly Journal of Economics*, 69(1), 99–118.
- Granovetter, M. (1978). Threshold Models of Collective Behavior. *American Journal of Sociology*, 83(6), 1420–1443.
- Olson, M. (1965). *The Logic of Collective Action*. Harvard University Press.
- Arrow, K. J. (1951). *Social Choice and Individual Values*. Wiley.
- North, D. C. (1990). *Institutions, Institutional Change and Economic Performance*. Cambridge University Press.
- Hayek, F. A. (1945). The Use of Knowledge in Society. *American Economic Review*, 35(4), 519–530.
- Rogers, E. M. (2003). *Diffusion of Innovations*, 5th ed. Free Press.

## Internal research navigation

- Previous: [RIMTE-002 — Heterogeneous Rationality](RIMTE-002-Heterogeneous-Rationality-in-Intelligent-Societies.md)
- Next: [RIMTE-004 — MTE Selection and Evolutionary Entry Thresholds](RIMTE-004-MTE-Selection-and-Evolutionary-Entry-Thresholds.md)
- Structural foundation: [RIMTE-006](RIMTE-006-Rational-Space-and-Selection-Space.md), [RIMTE-008](RIMTE-008-Two-Ways-CCC-and-Dual-Residuals.md)
- Anchor papers: [RIMTE-011](RIMTE-011-Dual-Residual-Driven-Space-Alignment.md), [RIMTE-013](RIMTE-013-Pairwise-Space-Alignment.md), [RIMTE-015](RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md)
- Validation: [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Forward references are planned repository assets and may not yet exist during manuscript generation.
