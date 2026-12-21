# RIMTE-001 — Rational Irrationality and MTE Selection in Intelligent Societies

**Subtitle:** From the Separation of Rational Optimality and Collective Adoptability to Growing Structural Alignment Intelligence  
**Research Series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Foundational research proposal; conceptual architecture and candidate algorithms, not experimentally validated results.

![RIMTE-SI research architecture](../figures/Fig-001-RIMTE-SI-Overview.png)

*Figure 1. Proposed research architecture, from the foundational contradiction to dual-space representation, three core algorithms, method learning, and open research relay.*

## Abstract

Intelligent societies are heterogeneous. Their members differ in knowledge, computational capability, resources, objectives, risk tolerance, institutional authority, and readiness for cooperation. Consequently, a solution that is rationally preferable under a specified model is not necessarily a solution that a society can adopt, execute, or sustain. Conversely, a readily adoptable solution may contain valuable practical intelligence while remaining deficient under other rational perspectives.

This paper proposes a Structural Intelligence (SI) research framework for investigating this separation. Minimal Threshold Evolution (MTE) is introduced as a candidate selection principle: evolutionary entry may depend more immediately on satisfying sufficient transition conditions than on attaining a theoretically optimal destination. The principle does not imply that low thresholds guarantee beneficial outcomes or that selection confers legitimacy.

The engineering contribution proposed here is a three-stage architecture: (1) Dual-Residual Driven Space Alignment, (2) Pairwise Space Alignment, and (3) Unaligned AND of Pairwise Alignment Groups. These algorithms organize the differences between rational and selection spaces, localize qualified interventions, and discover shared unresolved structures across multiple alignment relationships. A method-learning loop is proposed to preserve, verify, adapt, and improve intervention intelligence. The framework is intended both as an AI-enabled management methodology and as a candidate computational component of autonomous Brain Unit Societies. Its comparative advantages remain hypotheses for open research relay.

**Keywords:** Structural Intelligence, Minimal Threshold Evolution, heterogeneous rationality, rational space, selection space, dual residuals, pairwise alignment, Unaligned AND, active intervention, method learning, MBA, Brain Unit Society.

## 1. The Foundational Contradiction

A society may possess sufficient intelligence to discover a promising solution without possessing sufficient collective capability to realize it. Discovery, understanding, acceptance, financing, execution, and maintenance are distinct achievements.

Consider an enterprise that identifies a technically superior production method. Its departments may lack compatible interfaces, available capital, operational experience, or confidence in the proposed transition. Rejecting immediate adoption may therefore be rational from a department's local perspective, even when the proposal is attractive under the enterprise's long-term model.

The central research problem is not simply how to persuade the departments. Their resistance may expose omitted constraints, incorrect assumptions, or a better alternative. The rational proposal and the practical selection conditions must both become objects of learning.

**Foundational proposition:** rational optimality and collective adoptability are structurally distinct, interacting, and evolving properties.

This proposition motivates an engineering question: can an intelligent system represent the distinction explicitly, localize its causes, and learn interventions that improve both spaces without eliminating their independence?

## 2. Rational Irrationality as a Cross-Level Phenomenon

The phrase *rational irrationality* is used here as a broad research framing, not as a claim to reproduce or replace Bryan Caplan's more specific theory of rational irrationality in political belief formation.

An action may be rational relative to an individual's available information, incentives, and survival horizon while producing an undesirable collective outcome. Conversely, a collective plan may be attractive under an aggregate objective while imposing unacceptable burdens on particular participants.

Five analytical perspectives are useful:

| Perspective | Principal question |
|---|---|
| Objective or model-relative rationality | What is preferable under the specified objectives and evidence? |
| Individual rationality | What is reasonable for a participant under its own conditions? |
| Collective rationality | What outcomes are beneficial and feasible for the group? |
| Transitional rationality | Which intermediate states can actually be reached and sustained? |
| Evolutionary rationality | Which choices preserve or expand future adaptive capability? |

These perspectives are not necessarily commensurable. A society can contain legitimate conflicts of value that additional information cannot resolve. Neither expert status nor numerical majority establishes correctness by itself.

Survival pressure, uncertainty, and institutional constraints may change a participant's feasible action set or time horizon. Such changes should not automatically be interpreted as a reduction in intelligence.

## 3. MTE Selection and Evolutionary Entry

MTE means **Minimal Threshold Evolution**. It is distinct from MET, Method Evolution and Transfer.

The proposed MTE selection hypothesis is that, under heterogeneous constraints, a sufficiently qualified transition may be selected before a theoretically superior but currently inaccessible transition. The relevant threshold is context-dependent and may include resources, competence, coordination, consent, safety, and institutional authorization.

Minimal threshold does not mean minimal geometric change, minimum effort at any cost, majority approval, or global optimality. A small change may fail a critical threshold; a larger structural change may satisfy it. Nor does crossing a threshold guarantee long-term survival or ethical acceptability.

Biological evolution provides a limited analogy: viable variations can persist without being globally optimal. Natural selection is not a conscious optimization or intervention algorithm, however, and the analogy does not establish the proposed computational mechanism.

### 3.1 A minimal formal baseline

Let $M$ be a finite candidate-method set, $s$ the current state, and $Q(m,s)$ a model-relative rational evaluation. Let $a(m,s)$ denote a qualified adoption measure, $e(m,s)$ execution feasibility, and $G(m,s)$ a predicate for mandatory governance and safety constraints.

Define the feasible selection set:

$$F(s)=\{m\in M:a(m,s)\geq\tau(s),\ e(m,s)\geq\epsilon(s),\ G(m,s)=1\}.$$

The theoretical and feasible choices can be represented as:

$$m_R\in\arg\max_{m\in M}Q(m,s),\qquad m_F\in\arg\max_{m\in F(s)}Q(m,s).$$

The second expression is defined only when the feasible set is nonempty. A system must report infeasibility rather than silently relax mandatory constraints. Ties, uncertainty, multiple objectives, and participant-specific authorization require explicit handling in richer implementations.

This is a static constrained-selection baseline, not the complete MTE algorithm. The distinctive research objective is to learn qualified transitions that change the state, improve the model, and potentially expand future feasible sets.

### 3.2 Selection is not justification

Low-entry-cost arrangements can also create harmful lock-in. A transition may cross today's threshold by deferring costs or transferring risks to others. We call this candidate diagnostic concept *Threshold Debt*. It requires explicit accounting of who bears costs, when obligations mature, and whether affected participants authorized them.

MTE-based intervention must therefore preserve independent verification, refusal, dissent, and appropriate exit rights. Acceptance, compliance, and informed consent must not be conflated.

## 4. Two Structural Spaces

The proposed framework distinguishes two independently evolving representations.

| Space | Typical contents |
|---|---|
| Rational Space (RS) | Objectives, evidence, candidate methods, model assumptions, constraints, predicted consequences and evaluation perspectives |
| Selection Space (SS) | Available resources, participant preferences, practical knowledge, adoption conditions, capabilities, authorization and execution constraints |

Neither space is intrinsically complete or superior. RS may contain infeasible aspirations or incorrect models; SS may contain practical intelligence that RS has not yet captured. A participant can maintain its own rational and selection spaces.

### 4.1 Perspective qualification

Spaces need not share a schema, vocabulary, granularity, or metric. Before comparison, a qualified perspective mapping must identify the objects and conditions that can meaningfully be compared. Mapping uncertainty, provenance, and unmapped objects must be retained.

A simple set-based MVP may map both spaces into a shared typed representation, yielding $A$ and $B$. Under exact matching in that representation:

$$C=A\cap B,\qquad R_A=A\setminus B,\qquad R_B=B\setminus A.$$

Here $C$ is an illustrative common structural component (CCC), and the two residuals are directional. This set formulation is a deliberately restricted baseline for Two-Ways CCC, not a universal definition of structural comparison. Missing evidence must not be interpreted as confirmed absence. Conflicting values, partial matches, and unknown mappings require typed records beyond simple set difference.

### 4.2 Residuals as intelligence drivers

A rational-side residual may indicate a promising method whose adoption conditions are not satisfied. A selection-side residual may indicate an existing practice, constraint, or local insight not adequately represented in the rational model.

Both can initiate learning. Residuals should not be treated solely as defects to eliminate. Some represent legitimate disagreement, alternative exploration, or valuable diversity.

## 5. Active Intervention: From Comparison to Growing Alignment

Static comparison identifies differences; active intervention attempts qualified changes to the conditions producing them.

Four candidate intervention families are proposed:

| Family | Responsibility | Illustrative action |
|---|---|---|
| Rational-space intervention | Improve the rational representation or candidate method | Incorporate a previously omitted operational constraint |
| Selection-space intervention | Improve practical capability or available choices | Provide a compatible interface or training with consent |
| Cross-space translation | Improve mutual interpretability | Translate technical requirements into operational conditions |
| Intermediate-structure generation | Construct a feasible transition or cooperation structure | Introduce a reversible pilot or shared service |

An intervention should have an explicit target, preconditions, expected effects, costs, risk bounds, verification procedure, and rollback or recovery policy. Its execution requires appropriate authority.

The objective is not to minimize residual magnitude indiscriminately. Deleting alternatives or suppressing dissent can produce apparent alignment without increasing intelligence. The preferred research objective is growth of qualified, feasible, independently verifiable common structure while preserving valuable residuals and future options.

## 6. The Three Core Algorithms

### 6.1 ALG-001 — Dual-Residual Driven Space Alignment (DRDSA)

The first algorithm is the local computational primitive. It identifies directional residuals, localizes candidate intervention methods, qualifies their feasibility, executes an authorized intervention, and verifies its effects.

```text
qualify a common comparison perspective
compute common structure and directional residuals
localize candidate intervention methods from both residual directions
qualify candidates against feasibility, safety, authority and evidence
if no candidate qualifies: preserve residuals and report the blockage
otherwise: select and execute an authorized candidate
verify outcomes, including unintended effects
update affected spaces and retain the intervention experience
```

The algorithm should support incremental updates and explicit termination or abstention. Its detailed design belongs to RIMTE-011 and SPEC-004.

### 6.2 ALG-002 — Pairwise Space Alignment (PSA)

The second algorithm organizes multiple local alignment relationships. Each selected pair maintains its own mapping, CCC, directional residuals, evidence, intervention history, and version dependencies.

A sparse relationship graph is preferable when only a subset of pairs is relevant. A complete undirected graph of $n$ spaces contains $n(n-1)/2$ pairs, so indiscriminate pair construction can become expensive. Selection and maintenance of relevant pairs are therefore part of the engineering problem.

Pairwise alignment does not imply global consistency. Shared resource limits, cyclic dependencies, and incompatible commitments can emerge only when multiple relationships are considered together.

Detailed design belongs to RIMTE-013 and SPEC-007/008.

### 6.3 ALG-003 — Unaligned AND of Pairwise Alignment Groups (UA-AND)

The third algorithm discovers common unresolved structures among selected pairwise alignment relationships. For a nonempty group $H$, let $U_p$ be the confirmed unaligned items of pair $p$ in a specified direction and perspective. Let $\phi_p$ be a qualified mapping into a shared residual vocabulary.

$$U_H^{AND}=\bigcap_{p\in H}\phi_p(U_p).$$

This is a strict, set-based MVP operator. Unknown status is not confirmed unalignment. Empty groups, mapping failures, stale evidence, and incompatible directions require explicit handling rather than vacuous positive results.

The output is a candidate shared residual structure, not proof of a shared cause or a universally applicable intervention. Separate method qualification and local verification remain necessary.

Detailed design belongs to RIMTE-015 and SPEC-009/010.

### 6.4 Composition rather than rigid sequencing

The three algorithms constitute a layered computational architecture, not a requirement that every task execute all three stages. A single pair may use ALG-001 alone. A society may maintain ALG-002 records asynchronously. ALG-003 may be invoked when sufficient comparable residual evidence is available. Shared interventions can then trigger local re-alignment and new group discovery.

## 7. A Bottom-Up Management Example

Consider a proposed enterprise reporting system and three departments. The following data are synthetic and illustrate the operator rather than measured organizational behavior.

| Pair | Confirmed unaligned items |
|---|---|
| Strategy ↔ Production | Data interface, equipment compatibility |
| Strategy ↔ Sales | Data interface, customer workflow |
| Strategy ↔ Finance | Data interface, budget authorization |

After qualified mapping, strict Unaligned AND returns `data interface`.

The enterprise can investigate whether a shared adapter would resolve the common issue. Production still requires equipment-specific validation; Sales retains its workflow concerns; Finance retains independent budget authority. A shared adapter must not be assumed suitable merely because the residual labels match.

If an authorized pilot succeeds, the system records the method, its applicable conditions, local adaptations, costs, and verified outcomes. If it fails, the failure becomes evidence for revising the mapping or intervention method.

The example illustrates the transition from repeated local problem solving to candidate shared intervention intelligence. It does not demonstrate a realized cost saving.

## 8. From Residual Organization to Method Learning

Common residuals can be organized at whole-group, subgroup, and local levels. An Unaligned Group Differential Tree is proposed where hierarchical decomposition is appropriate. Overlapping groups may instead require a DAG or another explicitly represented relationship structure.

Each node can carry intervention intelligence appropriate to its responsibility. Shared methods may be inherited conditionally, adapted locally, or rejected when qualification fails.

Method generation, execution, and verification should remain distinguishable. A method record should preserve its origin, applicability, expected and observed effects, failure cases, and version. Reuse is not evidence of correctness by itself.

The resulting learning loop is:

```text
Represent → Compare → Localize → Group → Intervene
    ↑                                      ↓
Update ← Learn and retain methods ← Verify outcomes
```

The loop may improve rational models, practical selection conditions, comparison mappings, and intervention methods independently. This is the proposed transition from static alignment to Growing Dual-Space Intelligence.

## 9. Management Intelligence as AI

Management education traditionally teaches people to reason about organizations, strategy, markets, resources, and cooperation. Many of these tasks contain alignment problems, although their domain knowledge cannot be reduced to a single generic algorithm.

RIMTE-SI proposes two complementary research directions:

- **AI for Management:** use structural alignment to support human analysis, negotiation, coordination, and organizational change.
- **Management Intelligence as AI:** embody selected management capabilities directly in computational structures that intelligent units can execute, verify, inherit, and improve.

The second direction is particularly relevant to Brain Unit Society Intelligence (BUSI). Autonomous Brain Units may maintain different objectives, capabilities, and selection conditions. Their cooperation requires more than message exchange: it requires qualified alignment, commitment, conflict detection, and learning.

RIMTE-SI is proposed as a complementary selection and intervention mechanism, not a replacement for BUSI's interaction and governance architecture. Its potential educational value for MBA programs is a research aspiration, not a claim of established curricular adoption.

## 10. Relationship to Existing Research

The proposal draws motivation from bounded rationality and satisficing, threshold models of collective behavior, collective action, distributed knowledge, institutional economics, evolutionary economics, and behavioral finance. These traditions provide important explanations and counterexamples to simplistic optimization assumptions.

The proposed SI contribution is narrower: an explicit dual-space representation, directional residual computation, pairwise organization, shared-residual extraction, and a learnable intervention loop. Set intersection, graph organization, constraint qualification, and incremental computation are established primitives; novelty, if demonstrated, would lie in their qualified composition and growing intelligence responsibilities rather than in claiming invention of those primitives.

Relevant computational baselines include constrained optimization, independent matching, constraint satisfaction, multi-agent coordination, and shared-method reuse. A systematic comparison is reserved for the related-work and benchmark documents.

Within the SI research program, RIMTE-SI connects to Two-Ways CCC, differential trees, NCII conditional inheritance, MET method transfer, FIU process composition, SISL intelligence responsibility, DSMEI cross-system interaction, BUSI organization, and EFI evolutionary freedom. These are conceptual dependencies and proposed interfaces, not evidence of integrated implementation.

## 11. Testable Hypotheses and Validation Boundaries

| ID | Candidate hypothesis | Potential falsifier |
|---|---|---|
| H1 | Dual-direction residual analysis improves intervention selection over one-sided analysis. | No improvement under matched budgets, or systematic harm from additional mapping errors. |
| H2 | Incremental pairwise organization reduces recomputation for localized changes. | Maintenance and dependency overhead exceed recomputation savings. |
| H3 | Qualified Unaligned AND enables useful shared-method discovery. | Shared labels rarely correspond to transferable methods, or qualification costs exceed reuse benefits. |
| H4 | MTE-qualified transition paths improve realized outcomes under adoption constraints. | Direct feasible optimization consistently achieves equal or better outcomes at lower cost. |
| H5 | Verified method inheritance improves performance across recurring tasks. | Negative transfer or accumulated maintenance costs prevent sustained improvement. |

The initial MVP should use finite typed spaces, deterministic comparison, synthetic scenarios, explicit intervention costs, and reproducible state transitions. It should compare global re-optimization, independent pairwise matching, dual-residual intervention, group residual discovery, and growing method learning. Comparisons must use equivalent information, authority, resource budgets, and evaluation horizons where possible.

Measure realized outcome quality, computational cost, intervention cost, mapping error, method reuse, collective feasibility, and preservation of independent choices. Report negative results and counterexamples, including shared labels with different causes, conflicting pairwise commitments, empty feasible sets, and threshold debt.

No performance improvement, universal convergence, or social optimality is established by this paper.

## 12. Open Research Relay

The repository intentionally concentrates on a small computational backbone rather than attempting a comprehensive theory of society.

MBA researchers are invited to select a real or synthetic management case, represent its rational and selection spaces, identify directional residuals, propose qualified interventions, and evaluate actual organizational consequences. AI engineers are invited to implement the three algorithms, expose their interfaces, construct reproducible benchmarks, and investigate incremental maintenance and method learning.

Joint relay projects can connect domain expertise to computational implementation. Suitable deliverables include structured cases, executable prototypes, intervention-method records, comparative experiments, failure analyses, and new research residuals.

Higher-order alignment, uncertain mappings, overlapping groups, strategic misrepresentation, privacy-preserving cooperation, and long-horizon threshold debt remain open research problems. They should not be hidden by an attractive initial demonstration.

## 13. Conclusion

The separation between rational optimality and practical selection is not merely an obstacle to intelligent action. It can become a structured source of learning.

MTE selection motivates the search for qualified evolutionary entry paths. Dual-residual alignment makes local differences computationally actionable. Pairwise alignment organizes heterogeneous relationships. Unaligned AND discovers candidate shared unresolved structures from which collective intervention intelligence may grow.

The central research ambition is neither to force reality to conform to rationality nor to force rationality to surrender to reality. It is to learn methods through which rationality and reality can grow together.

The proposed architecture is simultaneously an application direction for management and a candidate component of AI-native organizational intelligence. Its value must ultimately be established through implementation, comparative evaluation, and open research relay.

## Selected Foundational Reading

The following works provide conceptual background; this list is not an exhaustive or independently verified literature review.

- Simon, H. A. (1955). A Behavioral Model of Rational Choice. *Quarterly Journal of Economics*, 69(1), 99–118.
- Granovetter, M. (1978). Threshold Models of Collective Behavior. *American Journal of Sociology*, 83(6), 1420–1443.
- Schelling, T. C. (1978). *Micromotives and Macrobehavior*. W. W. Norton.
- Olson, M. (1965). *The Logic of Collective Action*. Harvard University Press.
- Hayek, F. A. (1945). The Use of Knowledge in Society. *American Economic Review*, 35(4), 519–530.
- North, D. C. (1990). *Institutions, Institutional Change and Economic Performance*. Cambridge University Press.
- Ostrom, E. (1990). *Governing the Commons*. Cambridge University Press.
- Caplan, B. (2007). *The Myth of the Rational Voter*. Princeton University Press.

## Research Navigation

- Next paper: [RIMTE-002 — Heterogeneous Rationality in Intelligent Societies](RIMTE-002-Heterogeneous-Rationality-in-Intelligent-Societies.md).
- Core algorithms: RIMTE-011, RIMTE-013, RIMTE-015.
- Method learning: RIMTE-019.
- Management and AI-native intelligence: RIMTE-021–023.
- Validation: `../research/MVP-VALIDATION-ROADMAP.md`.
- Open relay: `../relay/RELAY-CHALLENGES-FOR-MBA-AND-AI-ENGINEERS.md`.

*Repository development note: referenced companion assets and figures are planned for subsequent generation in v0.1.0.*
