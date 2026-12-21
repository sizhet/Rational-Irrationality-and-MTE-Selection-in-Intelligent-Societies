# RIMTE-002 — Heterogeneous Rationality in Intelligent Societies

**Subtitle:** From Distributed Knowledge and Unequal Transition Conditions to Structural Representation and Active Alignment  
**Research Series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Foundational research proposal; candidate representations and testable hypotheses, not validated empirical findings.

## Abstract

An intelligent society is not a homogeneous optimizer. Its participants possess different knowledge, perspectives, objectives, capabilities, resources, obligations, and horizons of action. Even when they understand the same proposal, they may rationally reach different decisions. Conversely, apparent agreement may conceal incompatible assumptions or insufficient execution capability. This paper treats heterogeneous rationality as a structural property of intelligent societies rather than merely a deviation from an ideal rational agent. It proposes a perspective-qualified representation of participant states, separates rational evaluation from selection and execution conditions, and identifies directional residuals as potential sources of learning on both sides of an alignment relationship. Minimal Threshold Evolution (MTE) is considered as a candidate mechanism for selecting qualified transitions under heterogeneous conditions. The resulting framework provides foundations for Dual-Residual Driven Space Alignment, Pairwise Space Alignment, and Unaligned AND of Pairwise Alignment Groups. A small enterprise example and a proposed experimental program illustrate how MBA researchers and AI engineers can investigate these mechanisms without presupposing their effectiveness.

**Keywords:** heterogeneous rationality, Structural Intelligence, Minimal Threshold Evolution, distributed knowledge, rational space, selection space, perspective mapping, dual residuals, Brain Unit Society, method learning.

## 1. From a Rational Agent to an Intelligent Society

Classical optimization begins with a specified objective, constraints, and a feasible action set. These abstractions are useful, but an intelligent society must frequently construct, revise, and negotiate the very objects that an optimization problem takes as given.

A participant may know a fact that another participant does not know. Two participants may agree on the facts while valuing outcomes differently. They may agree on both facts and objectives yet possess unequal resources or authorization to act. They may even agree on a desirable destination while disagreeing on the transition path.

The resulting heterogeneity is not necessarily a defect. Distributed specialization allows a society to possess knowledge and capabilities that no single member possesses. Independent judgment can expose model errors, provide alternatives, and protect against collective lock-in. At the same time, heterogeneity introduces translation, coordination, and verification costs.

The central question is therefore not how to eliminate heterogeneity, but how to organize it into productive intelligence.

**Research proposition:** an intelligent society should be able to learn from differences among its participants while discovering sufficient conditions for qualified collective action.

This proposition develops the foundational contradiction introduced in [RIMTE-001](RIMTE-001-Rational-Irrationality-and-MTE-Selection.md).

## 2. Dimensions of Heterogeneous Rationality

| Dimension | Structural difference | Potential engineering response |
|---|---|---|
| Knowledge and evidence | Different observations, confidence, or missing information | Evidence exchange and independent verification |
| Perspective | Different classifications, metrics, or representations | Qualified perspective mapping |
| Objectives and values | Different preferences, priorities, or non-negotiable commitments | Explicit trade-offs, alternatives, or preserved disagreement |
| Capability | Different computational, technical, or operational competence | Capability discovery, training, delegation |
| Resources | Different budgets, time, infrastructure, or access | Resource sharing, redesign, staged execution |
| Risk and time horizon | Different exposure to failure and delayed benefits | Risk allocation and transition design |
| Authority and obligations | Different permissions, contracts, and responsibilities | Authorization and governance checks |
| Trust and cooperation | Different expectations of reliability and reciprocity | Evidence-backed commitments and reversible trials |
| Learning state | Different experience, maturity, and adaptation capacity | Conditional method inheritance and local learning |

These dimensions are neither mutually exclusive nor reducible to a universal scalar intelligence score. A technically capable participant may lack authority; a resource-constrained participant may possess superior local knowledge. A participant's refusal may be evidence of a genuine constraint rather than insufficient intelligence.

### 2.1 Heterogeneity is relational

A capability is relevant only relative to a task and its conditions. A participant may be highly qualified for one alignment relationship and unqualified for another. Similarly, a perspective that is useful for cost estimation may be inappropriate for safety assessment.

The unit of evaluation should therefore be a participant–task–perspective relationship, not a permanent ranking of participants.

### 2.2 Heterogeneity is dynamic

Knowledge can grow, resources can be exhausted, objectives can change, and commitments can expire. A valid alignment at time t may cease to be valid at time t+1. Versioned state and incremental maintenance are consequently essential engineering requirements.

## 3. Five Levels of Rationality

The following analytical distinctions are proposed for organizing evidence and evaluation rather than defining five universally measurable faculties.

| Level | Evaluation question |
|---|---|
| Model-relative rationality | Which option is preferable under a stated model and evidence? |
| Individual rationality | Which option is reasonable under a participant's own conditions? |
| Collective rationality | Which arrangement produces qualified group outcomes? |
| Transitional rationality | Which intermediate states can be reached and sustained? |
| Evolutionary rationality | Which choices preserve or improve future adaptive capacity? |

These levels may conflict. A department may rationally protect its operating budget while preventing a beneficial enterprise investment. A collective plan may improve aggregate performance while imposing unacceptable burdens on a minority. A low-cost transition may create expensive future obligations.

No level is automatically authoritative. Collective benefit does not override consent or legitimate constraints, and individual preference does not establish factual correctness. The proposed SI architecture must expose the conflict and support qualified resolution where possible.

## 4. A Candidate Structural Representation

Let participant i have a time-indexed state:

```text
ParticipantState(i, t):
    knowledge_and_evidence
    perspectives_and_mapping_interfaces
    objectives_and_preferences
    capabilities_and_resources
    constraints_and_obligations
    risk_and_time_horizon
    acceptance_and_execution_conditions
    commitments_and_authorizations
    learning_history
    provenance, version, validity_interval
```

This is a conceptual record, not a finalized schema. A minimal implementation can begin with typed sets, numeric resource constraints, and explicit unknown values. More sophisticated representations can be introduced through Relay without changing the core distinction between evaluation and selection.

Each claim should retain its source, scope, confidence, and validity interval. Missing evidence must not be represented as negative evidence. Sensitive participant information should be disclosed only where authorized and necessary; a participant may expose a qualified capability or constraint without exposing its full internal state.

### 4.1 Rational and selection spaces

For a specified problem and perspective, let RS represent candidate methods, evidence, objectives, and model-relative evaluations. Let SS represent the conditions under which participants can select, authorize, execute, and sustain candidate methods.

Both spaces may be distributed across multiple Brain Units. Neither is inherently superior, and neither should be treated as a complete description of reality.

A participant can contribute to both spaces: a production department may provide evidence that improves the rational model while also reporting its execution constraints.

### 4.2 Minimal selection baseline

For a candidate method m, a participant's acceptance condition can be represented provisionally as:

$$
A_i(m,t)=\mathbf{1}[V_i(m,t)-C_i(m,t)\geq\theta_i(t)]
$$

Here V and C are model-relative perceived value and cost, and theta is a context-dependent acceptance threshold. This baseline assumes a meaningful local scalar representation; it is not suitable for every preference or obligation.

Execution capability E_i, authorization H_i, and mandatory safeguards G must be checked separately. Acceptance alone does not imply execution readiness or permission. Unknown conditions require an explicit unknown state rather than forced binary classification.

For a group requiring a specified coalition, feasibility is a predicate over the participating roles, resources, dependencies, and safeguards. A weighted acceptance score may be useful in some settings, but it cannot replace mandatory role coverage or consent.

## 5. Perspective Qualification Before Comparison

Two spaces cannot be compared simply because their records have similar labels. For example, one department's capacity may mean nominal machine throughput, while another means available throughput after maintenance and existing commitments.

A mapping into a common perspective must establish compatible object identity, meaning, units, temporal scope, and applicable constraints. Mapping uncertainty should remain visible. Non-comparable records should be retained as unresolved mapping work rather than silently discarded.

For a qualified set-based baseline, let X and Y denote mapped representations of two spaces. Then:

$$
CCC=X\cap Y,\qquad R_X=X\setminus Y,\qquad R_Y=Y\setminus X.
$$

This exact-set model is a simple starting point, not a universal definition of SI comparison. Approximate, relational, or metric comparisons require separately qualified methods. In an open-world setting, set absence alone does not establish confirmed disagreement.

The two directional residuals carry different possible intelligence:

- A rational-space residual may identify a promising method that cannot yet be realized.
- A selection-space residual may identify local knowledge, constraints, or alternatives omitted by the rational model.

Both can also contain errors, irrelevant differences, or unresolved evidence. Residual qualification precedes intervention.

## 6. Heterogeneity as a Source of Active Intelligence

Four intervention families follow naturally from the dual-space representation.

| Family | Example | Required verification |
|---|---|---|
| Rational-space intervention | Incorporate omitted maintenance constraints into a production model | Revised model remains evidence-supported |
| Selection-space intervention | Provide a compatible interface or additional training | Capability actually improves and participation remains voluntary |
| Cross-space translation | Map financial and engineering descriptions of the same resource | Semantic and numerical consistency |
| Intermediate-structure generation | Introduce a limited pilot or a shared adapter | Pilot is feasible, safe, reversible, and informative |

Interventions should be localized to the relevant residual rather than automatically modifying an entire participant or organization. A proposed intervention must distinguish expected benefit from observed effect, account for costs and uncertainty, and preserve the option of no intervention.

Some differences should remain unresolved. A legitimate conflict of values may require independent branches, negotiated coexistence, or refusal rather than greater alignment.

## 7. MTE Selection Under Heterogeneous Conditions

MTE denotes **Minimal Threshold Evolution**, not Method Evolution and Transfer (MET).

The MTE selection hypothesis suggests that a qualified transition satisfying sufficient entry conditions may be realized before a theoretically preferable but inaccessible transition. The threshold is not necessarily a single number, and minimal threshold does not mean minimal geometric change or minimum ethical standards.

A transition may require compatible interfaces, a sufficient coalition, resources, authorization, and safety qualification. The society can learn ways to satisfy these conditions through staged investment, alternative methods, or new cooperative structures.

A low-threshold option can nevertheless create lock-in or threshold debt by transferring costs to other participants or postponing obligations. Accordingly, the proposed architecture must evaluate both immediate feasibility and longer-term consequences.

MTE is a candidate evolutionary selection principle, not a proof that feasible choices are optimal or legitimate.

## 8. From Heterogeneous Participants to Three Core Algorithms

| Algorithm | Responsibility arising from heterogeneity |
|---|---|
| ALG-001 — Dual-Residual Driven Space Alignment | Identify directional differences, localize qualified interventions, and learn from both spaces |
| ALG-002 — Pairwise Space Alignment | Maintain independent alignment relationships with their own perspectives, evidence, and versions |
| ALG-003 — Unaligned AND of Pairwise Alignment Groups | Discover confirmed common unresolved structures across selected relationships |

For a selected group G of pairwise relationships, let U_p be the confirmed unaligned structures of a specified direction and type, and phi_p a qualified mapping into a common perspective. A strict baseline is:

$$
U_G^{AND}=\bigcap_{p\in G}\phi_p(U_p),\qquad G\ne\varnothing.
$$

Unknown states are not confirmed unaligned structures. A shared residual does not establish a shared cause or a transferable intervention. These require separate qualification.

Pairwise alignment also does not guarantee collective feasibility. Several independently feasible agreements may compete for the same resource. Higher-order conflicts remain an explicit research residual.

The three algorithms are composable responsibilities rather than a compulsory linear pipeline. Their implementations are developed in RIMTE-011, RIMTE-013, and RIMTE-015.

## 9. Bottom-Up MBA Example: A Shared Analytics Platform

Consider a hypothetical enterprise evaluating a shared analytics platform. The strategic model favors adoption because of expected reporting efficiency. Three departments contribute different local conditions.

| Participant | Confirmed unresolved conditions | Distinct knowledge or constraint |
|---|---|---|
| Production | Interface compatibility; training | Maintenance windows limit deployment |
| Sales | Interface compatibility; data quality | Customer records contain inconsistent identifiers |
| Finance | Interface compatibility; authorization | Audit controls require traceable data lineage |

Assume the interface condition has been mapped and confirmed as comparable across all three relationships. Strict Unaligned AND identifies interface compatibility as a shared residual. Training, data quality, and authorization remain local residuals.

A candidate shared intervention is a versioned adapter with traceable data transformations. However, each department may require a different connector, and finance may reject the adapter if audit controls are inadequate. Shared method qualification must therefore be followed by local adaptation and independent verification.

Production's maintenance information also changes the strategic model: a simultaneous rollout may be inferior to a staged deployment. This is a rational-space intervention arising from selection-space knowledge.

A small authorized pilot could establish a viable transition without requiring enterprise-wide adoption. If successful, its adapter design, qualification conditions, failure cases, and measured costs become candidate method-learning assets.

This is a constructed teaching example, not an empirical business case or a demonstrated performance result.

## 10. Brain Unit Societies and Distributed Responsibility

In a Brain Unit Society, specialized units may possess distinct schemas, methods, computational budgets, and learning histories. Their autonomy makes heterogeneous rationality an architectural condition rather than an exceptional event.

A caller may discover a partner's relevant capabilities through a limited handshaking profile and perform qualified perspective mapping. A partner can return evidence, constraints, alternatives, or refusal. The DSMEI and BUSI research directions provide candidate interaction and cooperation mechanisms for such exchanges.

RIMTE-SI adds the responsibility of organizing the resulting alignment relationships and learning interventions from their residuals. It does not require a central unit to possess every participant's internal knowledge.

A shared residual can become an independent intelligence task assigned to a qualified unit or cooperative group. Local units retain responsibility for verifying whether the returned method is applicable to their own conditions.

This is the proposed bridge from AI for Management to Management Intelligence as AI: some management responsibilities become explicit computational objects and learnable methods within the intelligent society itself.

## 11. Research Boundaries and Related Foundations

Bounded rationality, distributed knowledge, collective action, threshold models, and institutional governance provide relevant foundations. Simon's work emphasizes limitations on decision-making; Hayek examines dispersed knowledge; Granovetter models collective behavior through heterogeneous thresholds; Ostrom studies institutional arrangements for collective governance.

RIMTE-SI does not claim to replace these theories or establish priority over their findings. Its proposed contribution is an engineering synthesis: represent heterogeneous conditions explicitly, organize directional residuals and pairwise relationships, discover common unresolved structures, and learn qualified interventions.

A fuller literature comparison is reserved for RIMTE-005 and the research baseline document. The references below are orientation references; bibliographic details and the scope of comparative claims should be checked before release.

## 12. Testable Hypotheses and MVP Design

| ID | Hypothesis | Possible falsification |
|---|---|---|
| HET-H1 | Explicit heterogeneous state improves diagnosis over a single aggregate score | No improvement on held-out labeled residuals, or excessive overhead |
| HET-H2 | Dual-direction learning improves feasible outcomes over selection-side adaptation alone | One-sided adaptation performs equally well or better under matched budgets |
| HET-H3 | Qualified shared residual discovery reduces duplicated intervention work | Mapping and adaptation costs outweigh reuse savings |
| HET-H4 | Preserving independent alternatives improves recovery after environmental change | Alternative retention produces no recovery benefit relative to its cost |

A minimal experiment can use synthetic participants with known constraints, evidence, and resource dependencies. Vary the degree of heterogeneity, missing information, mapping error, and shared-cause prevalence independently. Compare aggregate scoring, static pairwise matching, one-sided intervention, and dual-residual intervention with and without group-level reuse.

Use matched computational and intervention budgets, repeated seeds, held-out tasks, and explicit failure cases. Measure residual identification precision and recall, qualified execution success, cumulative value under stated objectives, intervention cost, mapping overhead, method reuse, and preservation of mandatory safeguards. Report uncertainty and negative results.

Include adversarial cases in which identical residual labels have different causes, a participant withholds information, or individually feasible agreements exceed a shared resource budget. The purpose is to discover where the architecture works and where it fails, not to confirm it by construction.

## 13. Open Research Relay

MBA researchers can select a bounded organizational problem, document the participants' perspectives and constraints, distinguish acceptance from execution, and propose reversible interventions. They should retain dissent and local knowledge rather than treating them as noise.

AI engineers can implement versioned participant records, typed mapping interfaces, three-state residual qualification, and incremental pairwise alignment. A first implementation need not model all human rationality. A small transparent representation with reproducible tests is preferable to a comprehensive but unverifiable model.

Joint teams can compare interventions against explicit baselines and publish reusable method records containing preconditions, effects, costs, exceptions, and evidence. Unresolved differences should become Relay tasks rather than disappear from the evaluation.

## 14. Conclusion

Heterogeneous rationality is both a coordination challenge and a potential source of intelligence. A society can discover better methods by learning from the differences among its members, provided those differences are represented faithfully and compared under qualified perspectives.

The proposed SI direction is not to make every participant think alike. It is to build structural mechanisms through which distinct rational and selection spaces can discover common ground, preserve legitimate independence, and learn feasible transitions together.

This foundation leads directly to the separation of optimality and adoptability in RIMTE-003 and subsequently to the three core alignment algorithms.

## Orientation References

- Simon, H. A. (1955). A Behavioral Model of Rational Choice. *Quarterly Journal of Economics*, 69(1), 99–118.
- Hayek, F. A. (1945). The Use of Knowledge in Society. *American Economic Review*, 35(4), 519–530.
- Granovetter, M. (1978). Threshold Models of Collective Behavior. *American Journal of Sociology*, 83(6), 1420–1443.
- Ostrom, E. (1990). *Governing the Commons: The Evolution of Institutions for Collective Action*. Cambridge University Press.

## Repository Navigation

- Previous: [RIMTE-001 — Rational Irrationality and MTE Selection](RIMTE-001-Rational-Irrationality-and-MTE-Selection.md)
- Next: [RIMTE-003 — Optimality and Adoptability Separation](RIMTE-003-Optimality-and-Adoptability-Separation.md)
- Planned related papers: RIMTE-004, RIMTE-005, RIMTE-006–009, RIMTE-011, RIMTE-013, RIMTE-015, RIMTE-023.
- Planned engineering companions: SPEC-001–003, SPEC-006–010.

*Research seed for open verification, implementation, criticism, and Relay.*
