# DISC-001 — Original Proposal on Rational Irrationality and MTE

**Research project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Subtitle:** From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence  
**Version:** v0.1.0  
**Discussion origin:** December 21, 2026  
**Document type:** Retrospective research discussion and intellectual-origin record  
**Status:** Conceptual research; empirical hypotheses remain open

## 1. Purpose and provenance

This discussion preserves the intellectual starting point of RIMTE-SI: the observation that an intelligent society may select a collectively actionable alternative that is not the rational optimum under a specified evaluation perspective.

The account reconstructs the research trajectory from the original proposal and subsequent conceptual agreements. It is not a verbatim transcript. The examples below are explanatory constructions, not documented historical case studies. Later formal distinctions are included explicitly as retrospective clarifications rather than attributed to the initial proposal.

The purpose of this record is to preserve the questions that generated the research, including those that remain unresolved. The companion papers develop the formal and engineering consequences.

## 2. The original research seed

An intelligent society is not a single intelligence. Its participants possess different knowledge, experiences, resources, time horizons, interests, capabilities, and degrees of intellectual maturity. A method that appears rational from one perspective may be incomprehensible, unaffordable, unacceptable, or impossible to execute from another.

The original proposal brought together three observations:

1. Biological evolution does not require an organism to discover a globally optimal future form before a viable variation can persist.
2. Collective action in human societies often depends on whether sufficient participants can accept and carry out a proposed change.
3. Under survival pressure, resource scarcity, or institutional constraints, a society may favor a presently attainable transition over a more desirable but presently inaccessible alternative.

These observations suggested a research hypothesis: **MTE selection often precedes optimal selection.** Here MTE means **Minimal Threshold Evolution**, not MET (Method Evolution and Transfer).

The proposition concerns the conditions of evolutionary entry. It does not assert that societies always choose the smallest change, that evolution has a conscious objective, or that every adopted alternative is justified.

## 3. The biological analogy and its limits

Biological evolution provided a useful intuition: a variation need not be globally optimal to persist under particular environmental conditions. Viability, reproduction, environmental interaction, and historical contingency matter.

This intuition invites a distinction between the quality of a possible future state and the accessibility of a transition toward that state. A potentially advantageous structure that cannot arise or persist through available transitions may remain inaccessible.

However, biological natural selection is not a conscious voting procedure or an explicit MTE qualification algorithm. It includes stochastic processes, changing environments, population dynamics, and multiple interacting selection pressures. A society of intelligent participants additionally involves deliberation, institutions, authority, consent, and intentional intervention.

The analogy is therefore a source of research questions, not a proof that biological and social evolution obey an identical mechanism.

## 4. Rational irrationality as a relational phenomenon

The phrase rational irrationality was introduced to capture an apparent contradiction: individually understandable choices can produce collectively undesirable outcomes, while a collectively selected alternative can be reasonable under immediate constraints but inferior under a broader or longer-term evaluation.

Consider an organization whose departments all prefer to preserve their current operating budgets. Each department may have legitimate reasons to resist a shared infrastructure investment. If every department resists, the organization may remain dependent on expensive duplicated infrastructure. The collective result can be inferior under a total-cost perspective even though individual decisions are understandable under local budget constraints.

The reverse possibility is equally important. A central planner may propose a supposedly optimal shared infrastructure while overlooking privacy, reliability, local workflow, or transition constraints known to individual departments. Resistance can reveal missing knowledge rather than irrationality.

Rationality must therefore be indexed by objectives, evidence, constraints, perspectives, and time horizons. A disagreement is not by itself evidence of intellectual deficiency.

### 4.1 Relation to existing terminology

Bryan Caplan's concept of rational irrationality concerns incentives to hold biased beliefs when the personal cost of such beliefs is low. RIMTE-SI uses a related phrase for a different, explicitly defined research problem: the relationship between evaluated rationality, heterogeneous local rationalities, collective selection thresholds, and feasible evolutionary transitions.

Bounded rationality, collective action, threshold models, distributed knowledge, institutional economics, and path dependence provide relevant intellectual foundations. This discussion does not claim that these traditions have neglected the problem, nor does it establish historical priority over them. A representative comparison is organized in `../research/BASELINES-AND-RELATED-WORK.md`.

## 5. Five perspectives on rationality

The discussion progressively distinguished five candidate perspectives. These are analytical roles rather than a ranking of persons or institutions.

| Perspective | Central question |
|---|---|
| Objective rationality | Which alternative performs best under a declared evaluation contract? |
| Individual rationality | Which choice is reasonable for a participant given its knowledge, objectives, and constraints? |
| Collective rationality | Which arrangement produces desirable and legitimately evaluated collective outcomes? |
| Evolutionary rationality | Which alternatives can persist, adapt, and preserve future opportunities? |
| Transitional rationality | Which next step can be qualified and executed from the present state? |

These perspectives may agree, conflict, or remain incomparable until their evaluation contracts are qualified. None is automatically entitled to override the others.

An important consequence is that the difference between a rationally preferred alternative and a selected alternative can itself become an object of intelligence.

## 6. From rational optimality to evolutionary entry

Let M be a finite nonempty candidate method set, Q a declared evaluation function, and s a current society state. Define F(s) as the subset of M satisfying the relevant acceptance, capability, resource, governance, and other mandatory execution constraints.

A rationally preferred method can be expressed as:

    m_R ∈ argmax_{m ∈ M} Q(m)

A currently feasible preferred method, when F(s) is nonempty, can be expressed as:

    m_F ∈ argmax_{m ∈ F(s)} Q(m)

The two may differ. If the preferred method belongs to F(s), the contradiction may disappear under this particular contract. If F(s) is empty, no feasible optimum exists; a system must not fabricate one.

This elementary constrained-optimization formulation is not itself a new mathematical result. Its research significance is the decision to treat the construction, diagnosis, intervention, and evolution of F(s), together with Q and its underlying knowledge, as explicit intelligence responsibilities.

MTE qualification concerns sufficient entry conditions. It is not a prescription to minimize every threshold, accept the least ambitious alternative, or bypass mandatory safeguards. A threshold may be legitimate, mistaken, poorly represented, or dependent on context. Learning about thresholds is distinct from having authority to change them.

## 7. A minimal synthetic example

Suppose a cooperative organization has a budget of 12 units and a certified concurrent processing capacity of 50. Its target is 80. A direct upgrade costs 15 units and is therefore currently infeasible.

| Alternative | Cost | Expected capacity | Initial status |
|---|---:|---:|---|
| Direct upgrade | 15 | 80 | FAIL: budget |
| Compatible pilot | 5 | 65 | Candidate for qualification |
| Subsequent expansion | 6 | 80 | Conditional on verified pilot and fresh qualification |

Assume the pilot must independently demonstrate at least 60 units of certified capacity, the expansion is compatible with the pilot, and all other mandatory conditions are satisfied. Under those stipulated conditions, the staged path costs 11 units and leaves one budget unit.

The example illustrates a possible difference between selecting a final state and selecting a viable transition path. It does not prove that staging is generally cheaper or that the predicted capacities will occur. If the pilot fails certification, the expansion must not proceed automatically. If compatibility is absent, the staged path may be invalid. If additional costs exceed the budget, it must be requalified.

The reference example is developed in `../examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md`.

## 8. Social selection is not merely majority selection

The original intuition about collective acceptance required an important refinement. An actionable coalition need not be a numerical majority. It may depend on complementary capabilities, authorized decision roles, resource ownership, affected parties, and mandatory consent.

A minimal sufficient coalition is inclusion-minimal under a declared cooperation contract: it satisfies the required conditions, and no proper subset does. It need not be the smallest coalition by cardinality, the cheapest coalition, or the most legitimate arrangement under every possible contract.

Moreover, participation, acquiescence, authorization, and informed consent are distinct. Coercion cannot be reclassified as consent merely because it makes a method executable. An implementation threshold may be lower than a comprehension threshold, but this does not remove requirements for informed authorization where applicable.

These distinctions protect the research from reducing society intelligence to techniques for overcoming resistance.

## 9. Survival pressure, time horizons, and threshold debt

The original discussion considered situations in which individuals or societies preserve present living conditions through borrowing, defer difficult reforms, or choose immediately available arrangements over longer-term alternatives.

Such examples suggest that survival pressure can alter objectives, feasible alternatives, discounting, and risk tolerance. Borrowing may be productive, necessary, imprudent, or harmful depending on its terms and context. No general judgment about debt or particular societies follows from the MTE hypothesis.

The later concept of **Threshold Debt** captures a more precise research concern: crossing a present entry threshold by deferring or transferring burdens that must be accounted for in subsequent states.

A cheap initial infrastructure choice, for example, may create migration costs or dependency on a single provider. A short-term organizational compromise may postpone a noncritical review. These burdens should be recorded with ownership, due conditions, uncertainty, and repayment or mitigation evidence. Mandatory safety, rights, and authorization requirements cannot be deferred by relabeling them as debt.

The corresponding risk is MTE Lock-In: repeated locally viable selections may progressively narrow future alternatives. This motivates the complementary role of Evolutionary Freedom of Intelligence (EFI). Entry feasibility and future freedom are separate evaluation responsibilities.

## 10. The decisive change in research direction

The initial question could have developed into a broad theory of social irrationality. Instead, the research was narrowed toward a Structural Intelligence problem with explicit engineering responsibilities.

The central question became: how can a system represent the difference between rational evaluation and actual selection, localize the remaining residuals, and learn interventions that allow both sides to improve?

This shift avoids treating rationality as a fixed external authority and society as a passive implementation obstacle. Both rational evaluation and selection conditions can contain missing knowledge, errors, opportunities, and legitimate constraints.

The later dual-space formulation expresses this distinction through Rational Space (RS) and Selection Space (SS). These are independently evolving analytical structures. A participant may maintain both spaces; they do not designate permanent classes of superior and subordinate intelligence.

Qualified perspective mapping is required before Two-Ways CCC and directional residuals can be computed. A residual originating on one side does not determine the side on which intervention should occur. Unknown evidence is not confirmed disagreement.

Four candidate intervention families subsequently emerged:

- Rational Space Intervention (RSI): revise objectives, knowledge, or candidate methods where warranted.
- Selection Space Intervention (SSI): develop legitimate capabilities or remove remediable constraints.
- Cross-Space Translation (CST): improve semantic comparability and mutual understanding.
- Intermediate Structure Generation (ISG): construct qualified transitional arrangements.

This is the bridge from the original social observation to the engineering architecture developed in DISC-002 and the core papers.

## 11. From selection to method learning

The original contradiction also revealed a distinction between knowing a method and knowing how to make that method applicable in a particular environment.

Method Adoption Intelligence includes discovering applicability conditions, translating requirements, adapting methods, qualifying transitions, and independently verifying outcomes. It complements rather than replaces method generation, execution, and verification.

A successful intervention episode can become a candidate reusable method asset. Its applicability envelope, negative evidence, adaptation costs, and verification contract must travel with it. Success in one organization does not confer authority or prove effectiveness in another.

The broader research opportunity is to learn methods for improving the relationship between rational evaluation and selection conditions. This is the conceptual origin of Growing Alignment Method Learning (GAML), not evidence that an autonomous GAML system already exists.

## 12. Research agreements and unresolved questions

The following table separates the conceptual agreements preserved by this discussion from the evidence still needed.

| Research agreement | Evidence boundary |
|---|---|
| Optimality and adoptability should be represented separately. | A modeling principle; comparative utility requires testing. |
| MTE selection may precede optimal selection. | Conditional empirical hypothesis, not a universal law. |
| Both rational and selection conditions can evolve. | Proposed structural architecture; operational benefit unverified. |
| Viable intermediate states may enable inaccessible targets. | Demonstrable in constructed cases; general effectiveness depends on domain conditions. |
| Present feasibility can create future burdens. | Conceptual accounting framework; measurement and predictive validity remain open. |
| Adoption methods can become learning assets. | Engineering proposal requiring held-out transfer and full-cost evaluation. |

Several questions remain particularly important:

- Under what conditions does MTE selection precede rationally preferred selection, and when does it not?
- How can legitimate disagreement be distinguished from missing knowledge or remediable constraints without imposing a single authority's preferences?
- When is direct optimization preferable to staged intervention?
- How can strategic behavior, asymmetric power, and externalized burdens be represented without reducing people to acceptance scores?
- Can accumulated adoption methods improve performance on unseen problems after all learning and verification costs are counted?
- Can collective intelligence grow while preserving independent exploration, refusal, exit, and revision of objectives?

These questions are research openings rather than omissions to conceal. They connect the original proposal to the later claims, hypotheses, benchmarks, and research relays.

## 13. Research relay and intellectual continuity

The original proposal is especially suitable for collaboration between management researchers and AI engineers. Management research can contribute realistic cases, institutional knowledge, evaluation perspectives, and evidence about transitions. AI engineering can contribute typed representations, qualified comparison, residual localization, method assets, and independent computational verification.

Neither discipline should be reduced to a supplier of examples for the other. The joint research problem is to turn domain intelligence into reusable and independently qualified computational intelligence while allowing domain knowledge itself to evolve.

Brain Unit Society Intelligence (BUSI) provides a complementary research setting in which independent intelligent units may discover shared residuals, qualify cooperation, and learn collective methods without surrendering their autonomy.

The original social contradiction thus opens a path from the study of collective selection to the engineering of growing collective intelligence.

## 14. Closing reflection

The research direction can be summarized in the following editorial formulation:

> Do not require reality to submit to rationality, nor rationality to surrender to reality. Learn the methods by which both can grow together.

The central ambition is not to eliminate all disagreement or maximize acceptance. It is to develop the intelligence needed to discover, understand, qualify, and improve the relationship between desirable possibilities and legitimate feasible transitions.

The next discussion records how this foundational contradiction was transformed into a dual-space intervention architecture.

## Companion documents

- `../papers/RIMTE-001-Rational-Irrationality-and-MTE-Selection.md`
- `../papers/RIMTE-002-Heterogeneous-Rationality-in-Intelligent-Societies.md`
- `../papers/RIMTE-003-Optimality-and-Adoptability-Separation.md`
- `../papers/RIMTE-004-MTE-Selection-and-Evolutionary-Entry-Thresholds.md`
- `../papers/RIMTE-005-From-Social-Science-to-Structural-Intelligence.md`
- `../research/CLAIMS-AND-EVIDENCE.md`
- `../research/TESTABLE-HYPOTHESES.md`
- `../research/RESEARCH-HIGH-WATER-MARKS.md`
- `DISC-002-From-Social-Contradictions-to-Dual-Space-Intervention.md`

Repository-relative references follow the planned v0.1.0 structure and require final repository-level link validation.
