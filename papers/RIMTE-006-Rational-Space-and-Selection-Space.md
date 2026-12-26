# RIMTE-006 — Rational Space and Selection Space

## Structural Representation, Independent Evolution, and Interfaces for Growing Dual-Space Intelligence

**Research series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Date:** 2026-12-26  
**Part B:** Dual-Space Structural Representation  
**Evidence status:** Conceptual framework and proposed engineering model; not empirically validated.

## Abstract

A rationally desirable method and a realistically selectable method need not occupy the same region of an intelligent society's decision landscape. This paper proposes two independently maintained structural objects: the Rational Space (RS), representing qualified knowledge, objectives, candidate methods and their evaluation; and the Selection Space (SS), representing the conditions under which particular participants can understand, accept, authorize, resource, execute and sustain those methods. Neither space is assumed complete, infallible or intrinsically superior. Their comparison requires explicit perspective mapping, qualified evidence and preservation of directional residuals. The proposed representation supports three complementary computational primitives: Dual-Residual Driven Space Alignment (ALG-001), Pairwise Space Alignment (ALG-002), and Unaligned AND of Pairwise Alignment Groups (ALG-003). Active interventions may modify either space, improve their translation interfaces or generate intermediate structures. Minimal Threshold Evolution (MTE) provides a proposed entry-qualification mechanism for such interventions. The objective is not compulsory convergence, but the growth of qualified common structures and the preservation of independent evolutionary possibilities. A synthetic enterprise example, minimal data contract and validation agenda provide entry points for MBA researchers and AI engineers.

**Keywords:** Structural Intelligence; Rational Space; Selection Space; Two-Ways CCC; directional residuals; Minimal Threshold Evolution; active intervention; method learning; Brain Unit Society.

## 1. From a social contradiction to a structural object

RIMTE-001 through RIMTE-005 establish the distinction between rational optimality and realistic adoptability. A method can have strong evidence of value yet lack the resources, permissions or cooperation needed for execution. Conversely, a currently selectable practice may lack sufficient rational justification, or may encode local knowledge that a rational model has failed to represent.

The engineering question is therefore not merely which method wins a ranking. It is how to represent the two sides of the contradiction so that their differences can become explicit computational work.

We propose the following separation of intelligence responsibilities:

- RS maintains the reasons for considering a method desirable, defensible or worthy of investigation.
- SS maintains the conditions under which a participant or coalition can actually select and sustain a method.
- An alignment interface maintains qualified correspondences, directional residuals and the evidence supporting them.
- An intervention system proposes, executes and verifies changes to the spaces or their interfaces.

These are logical responsibilities, not necessarily separate servers or organizations. A Brain Unit may maintain both an RS and an SS, and different Brain Units may maintain competing rational spaces. The distinction is functional rather than a division between rational experts and irrational populations.

![Fig-003 — Rational Space and Selection Space](../figures/Fig-003-Rational-Space-and-Selection-Space.png)

*Figure placeholder: independent spaces, qualified perspective mapping, common structures and directional residuals. The figure is planned for this release.*

## 2. Rational Space

A Rational Space is a versioned structural representation of what an intelligence system currently considers relevant, defensible or desirable under explicitly declared objectives, perspectives and evidence.

A candidate representation is:

$$
RS_t=(O_t,K_t,M_t,P_t,E_t,C_t,V_t).
$$

| Component | Responsibility |
|---|---|
| O | Objectives, value commitments and their provenance |
| K | Knowledge, assumptions and explanatory models |
| M | Candidate methods, alternatives and transition paths |
| P | Evaluation perspectives and applicable metrics |
| E | Evidence, uncertainty and counterevidence |
| C | Rational, physical, legal and ethical constraints |
| V | Evaluation records, versions and qualification status |

RS is not a single scalar utility function. A method may be preferable under one perspective and inferior under another. Some objectives are incompatible; some constraints are noncompensatory. A useful implementation can retain a Pareto set, alternative models or a Scoring Tree rather than forcing all judgments into a single ranking.

A rational claim must be distinguishable from a verified fact. For example, a projected productivity improvement is a hypothesis until supported by an appropriate evaluation. Its confidence, assumptions and validity domain belong to RS.

RS may grow by adding methods, correcting assumptions, revising objectives through authorized processes, or incorporating previously missing local knowledge. Growth can also require removing an invalid claim. A larger space is not automatically a more intelligent space.

## 3. Selection Space

A Selection Space is a versioned representation of the conditions under which a specified participant or coalition can select, authorize, execute and sustain candidate methods in a particular context.

For participant i, a candidate representation is:

$$
SS_{i,t}=(A_{i,t},B_{i,t},R_{i,t},T_{i,t},D_{i,t},G_{i,t},H_{i,t}).
$$

| Component | Responsibility |
|---|---|
| A | Acceptance, preferences, consent and explicit refusals |
| B | Understanding, skills and operational capabilities |
| R | Available resources, budgets and capacity |
| T | Perspective-specific entry and continuation thresholds |
| D | Dependencies, partners and cooperation conditions |
| G | Authorization, governance, rights and safety constraints |
| H | Historical choices, commitments and observed outcomes |

Selection is not equivalent to preference. A participant may prefer a method but lack authority to execute it; another may comply with a decision without freely accepting it. An implementation must distinguish these states. Observed behavior is not sufficient evidence of consent.

SS is also not merely a list of barriers. It contains practical intelligence: local experience, tacit constraints, existing cooperation patterns and feasible alternatives. These may correct RS rather than simply being obstacles to its implementation.

A selection record should specify its owner, context, evidence source, validity interval and uncertainty. In a human organization, sensitive preferences and private information should be minimized, access-controlled and collected only with appropriate authority. In a Brain Unit Society, analogous controls apply to private state, capabilities and commitments.

## 4. Independent evolution and shared responsibility

RS and SS can change at different rates. New research may change the expected value of a method while its deployment resources remain unchanged. A new supplier may improve feasibility while the rational evaluation remains stable. Both changes should invalidate only the affected comparison records where possible.

A candidate state transition is:

$$
(RS_{t+1},SS_{t+1})=T(RS_t,SS_t,h_t,e_t),
$$

where h is an authorized intervention and e is an external event. The transition need not modify both spaces. Its effects should be recorded separately, including unexpected effects and rollback status.

The independence principle has three consequences. First, alignment does not grant one space authority to overwrite another. Second, a previously rejected method may remain available for future investigation. Third, a change in a common representation must not silently erase source-space distinctions.

This provides a structural connection to Evolutionary Freedom of Intelligence (EFI): preserve legitimate independent branches while enabling qualified cooperation. It also connects to BUSI, where participants retain their own intelligence and negotiate interfaces rather than surrendering all state to a central manager.

## 5. Minimal formal model: evaluation and feasibility

Let M be a finite candidate method set and let Q(m; RS) be a declared rational evaluation for a particular experiment. A theoretical optimum is

$$
m_R^*\in\arg\max_{m\in M} Q(m;RS).
$$

For a coalition C, define qualified feasibility as a conjunction of required conditions:

$$
F_C(s)=\{m\in M: \forall k\in K_{req},\ g_k(m,C,s)\geq\theta_k(m,C,s),\ G(m,C,s)=1\}.
$$

Here g and theta are comparable performance and threshold values for perspective k, and G is a governance and safety qualification predicate. The formula applies only to conditions with a justified ordered scale. Categorical conditions require explicit predicates. Unknown required conditions do not count as passes.

If the feasible set is nonempty, a feasible optimum can be selected under the same evaluation:

$$
m_F^*\in\arg\max_{m\in F_C(s)} Q(m;RS).
$$

If it is empty, the system must report infeasibility or insufficient evidence, not fabricate a feasible choice. A coalition's feasibility is not necessarily the sum of individual feasibility: shared resource constraints, dependencies and authorization can change the result.

This model is a baseline, not a complete definition of either space. Its purpose is to expose the difference between evaluation and entry qualification. MTE (Minimal Threshold Evolution) concerns the discovery of sufficiently qualified evolutionary entry paths; it is not a rule that the cheapest or least ambitious method always wins.

## 6. Perspective mapping before comparison

A rational objective and a selection condition may use different units, vocabulary, granularity or time horizons. Comparing them directly can create false agreement or false disagreement.

Let p be a declared common perspective with domain D_p. Define partial mappings

$$
\phi_R^p:RS\rightharpoonup D_p,\qquad
\phi_S^p:SS\rightharpoonup D_p.
$$

The mappings must retain source references, context, direction, transformation version and uncertainty. They may be partial: an unmappable object remains an explicit unresolved mapping problem.

For example, a rational target of reducing order-processing time by 20% and a department's available staffing hours are not directly subtractable. A validated workload model may connect them, but its assumptions must remain visible.

A minimal mapping qualification checks semantic compatibility, units, granularity, time horizon, evidence quality and permission to use the source data. A failed check yields Unknown or an explicit mapping residual, not a numerical zero.

RIMTE-007 develops this interface further. The initial MVP should use a small manually qualified vocabulary before introducing learned mappings.

## 7. CCC and directional residuals

For a restricted MVP, assume that mapped records have canonical identifiers and compatible predicates. Let X and Y be the sets of positively supported propositions from RS and SS under a qualified common perspective. Then

$$
CCC=X\cap Y,\qquad R_R=X\setminus Y,\qquad R_S=Y\setminus X.
$$

This set expression is a simplified candidate realization of Two-Ways CCC, not a general definition for all SI structures. It requires a declared comparison universe and explicit evidence semantics. Absence from Y does not by itself prove rejection by SS. Each residual must therefore retain a status: confirmed mismatch, unknown counterpart, or unresolved mapping. Only confirmed mismatches qualify as confirmed unaligned inputs to strict Unaligned AND.

The rational-side residual may identify a desirable capability that cannot yet be executed. The selection-side residual may identify a feasible practice that lacks rational support, or a valuable constraint omitted from the rational model. Both are learning signals.

For ordered threshold conditions, a separate residual can be computed as

$$
r_k=\max(0,\theta_k-g_k).
$$

Do not aggregate residual magnitudes across incompatible units without an explicit normalization and evaluation policy. Preserve provenance and direction even when several residuals are grouped under a common label.

## 8. Four intervention families

| Family | Target | Example |
|---|---|---|
| Rational Space Intervention | RS knowledge, model or candidate methods | Incorporate a previously omitted operational constraint |
| Selection Space Intervention | SS capability, resources or cooperation | Provide authorized training or additional capacity |
| Cross-Space Translation | Mapping and interpretation | Establish a shared definition of operational readiness |
| Intermediate Structure Generation | A new transition object or method | Introduce a limited pilot with independent verification |

An intervention is not merely an instruction to reduce a residual. It is a candidate method with preconditions, authorization, expected effects, costs, risks, uncertainty and verification criteria. Some residuals should remain unresolved because the proposed intervention is unsafe, coercive, excessively costly or unsupported by evidence.

The intervention lifecycle separates generation, execution and verification. A generated method is not a verified method. Successful execution is not sufficient evidence of sustained value. Verified outcomes can support conditional inheritance into future tasks, subject to context and requalification.

## 9. Interfaces to the three core algorithms

### 9.1 ALG-001 — Dual-Residual Driven Space Alignment (DRDSA)

Given two versioned spaces and a qualified mapping, identify directional residuals, localize candidate intervention methods, qualify an intervention under MTE and governance conditions, execute it if authorized, and verify its effects. Preserve the unaffected common structures and independent branches where possible.

### 9.2 ALG-002 — Pairwise Space Alignment (PSA)

Maintain selected pairwise relationships among independently evolving spaces. Each pair record contains its own perspective, mapping version, CCC, residuals, evidence and dependencies. A sparse task-relevant graph is preferable to mandatory all-pairs comparison when the application permits it. Pairwise success does not imply global consistency.

### 9.3 ALG-003 — Unaligned AND of Pairwise Alignment Groups (UA-AND)

Given a nonempty group of pair records and a qualified common residual vocabulary, intersect confirmed unaligned structures. Preserve direction and type; do not combine semantically incompatible residuals. Unknown states must not be silently converted to confirmed unaligned states. A common residual is a candidate for shared intervention intelligence, not proof of a common cause or a transferable method.

These three algorithms are independently callable and recursively composable. They are not required to execute as a rigid pipeline. A group-level discovery may trigger new local alignments, and a local intervention may invalidate a previously computed group result.

## 10. Minimal engineering representation

The following illustrative record is a candidate contract, not a normative schema. SPEC-001 through SPEC-003 will refine the fields and validation rules.

```json
{
  "space_id": "SS-production",
  "space_type": "selection",
  "owner_id": "BU-production",
  "version": 3,
  "context_id": "analytics-pilot",
  "records": [
    {
      "record_id": "capacity-001",
      "perspective_id": "implementation-hours",
      "subject_id": "pilot-v1",
      "predicate": "available_hours",
      "value": 40,
      "unit": "staff-hour",
      "status": "observed",
      "evidence_ref": "synthetic-capacity-record",
      "validity": "pilot-planning-period"
    }
  ],
  "governance": {
    "execution_requires_authorization": true,
    "private_state_export": false
  }
}
```

An RS record can use the same envelope while carrying a required-hours predicate, an evaluation claim or a candidate method. Shared envelopes simplify transport; they do not establish semantic equivalence. A separate mapping contract connects the predicates.

The minimal API should expose snapshot retrieval, perspective qualification, pair comparison, intervention proposal, authorized execution, independent verification and dependency invalidation. Writes should check source versions. Failed version checks trigger requalification rather than overwriting a newer state.

## 11. Bottom-up MBA laboratory: an enterprise analytics platform

Consider a synthetic enterprise with a proposed analytics platform. RS contains two methods: a full deployment F with evaluation score 90 and a limited pilot P with score 65. Scores are illustrative and use a fixed evaluation policy. The planning-period requirements and available resources are:

| Condition | Full deployment F | Pilot P | Production SS | Sales SS |
|---|---:|---:|---:|---:|
| Staff hours per department | 80 | 30 | 40 | 50 |
| Qualified data interface | Required | Required | Missing | Missing |
| Local approval | Required | Required | Granted for pilot only | Granted for pilot only |

For F, the capacity residuals are 40 and 30 hours respectively. For P, capacity is sufficient in both departments, but neither pair has a qualified interface. The full deployment also lacks approval; additional staffing alone cannot make it selectable.

ALG-001 identifies the directional residuals in each pair. ALG-002 maintains the production and sales comparisons independently. ALG-003 identifies the confirmed common interface residual for the pilot. A shared adapter becomes a candidate intervention only after checking that both departments' interface requirements and security conditions are compatible.

Suppose independent adapters cost 12 units each, while a shared adapter costs 15 units plus 3 units of adaptation per department. Under these synthetic assumptions, the shared method costs 21 rather than 24 units, before any additional qualification or coordination overhead. If such overhead exceeds 3 units, the apparent cost advantage disappears. The comparison must also include maintenance and failure costs.

If the adapter passes tests and the pilot receives final authorization, the pilot becomes selectable. Its score remains 65 until evidence justifies changing the evaluation. Pilot outcomes may subsequently improve RS estimates and SS capability. Full deployment remains a candidate, not an inevitable next step.

This example demonstrates a transition from a static optimality gap to an actionable structural residual, a shared method candidate and a qualified evolutionary entry path. It is not an empirical business case.

## 12. Growing alignment and evolutionary freedom

Three different outcomes must be distinguished:

- Compressive alignment removes alternatives or suppresses disagreement to increase apparent overlap.
- Adaptive alignment adjusts a method or interface to meet current conditions.
- Growing alignment expands qualified common capability while retaining legitimate independent alternatives and learning from residuals.

The third is the research objective. An alignment score alone cannot distinguish these outcomes. A system could increase overlap by deleting a valuable rational alternative or by suppressing a participant's refusal. Such a result must not be counted as successful intelligence growth.

Evaluation should therefore track verified common value, realized execution, intervention cost, uncertainty, unresolved residuals, preserved alternatives and governance compliance separately. Threshold debt — deferred or transferred burdens incurred to cross a present threshold — must remain visible. A locally successful intervention may otherwise create long-term lock-in or new residuals elsewhere.

## 13. Computational organization and limitations

With n spaces, exhaustive undirected pair construction requires n(n-1)/2 relationships; directed comparison can require twice that number. A task-selected graph with e edges limits the maintained pair records to e. This is an organizational bound, not a guarantee of lower end-to-end computation.

For canonical finite sets of total size L, hash-based intersection and difference have expected O(L) time under ordinary hashing assumptions. For a group of g residual sets with total size U, strict intersection can likewise be computed in expected O(U) time using membership counts, after deduplication within each pair. Semantic mapping, evidence qualification and intervention search may dominate these costs.

An incremental implementation should index source-record dependencies and residual membership. Updating one space invalidates affected incident pairs and dependent group results. If a mapping or shared constraint changes globally, broader recomputation may be necessary. Overlapping residual groups need not form a strict tree; a DAG or multiple trees may be more appropriate.

## 14. Validation agenda and falsifiable hypotheses

| Hypothesis | Proposed comparison | Failure condition |
|---|---|---|
| H006-1: Separate RS/SS records improve diagnosis | Unified decision record versus dual-space record on labeled cases | No improvement in residual classification after accounting for representation cost |
| H006-2: Directional residuals improve intervention selection | One-way adaptation versus dual-residual intervention | No improvement in verified outcomes, or increased harmful interventions |
| H006-3: Shared residual organization reduces repeated work | Independent pair processing versus qualified UA-AND | Mapping and coordination costs eliminate reuse benefits |
| H006-4: Independent evolution improves maintainability | Full recomputation versus dependency-based updates | Stale results, missed dependencies or no meaningful cost reduction |

Experiments should use identical candidate methods, evidence access, budgets and governance constraints where applicable. Include cases with contradictory mappings, unknown evidence, incompatible shared residual causes, competing resource commitments and legitimate refusal. Report failures and overhead, not only favorable cases. A small deterministic fixture should precede learned mapping or autonomous intervention experiments.

## 15. Open research relay

**MBA relay.** Choose a management case and construct independent RS and SS records. Identify which apparent disagreements are actually differences in perspective, resources, authority or evidence. Propose a reversible intervention and specify how its business value and effects on participants will be evaluated.

**AI engineering relay.** Implement versioned space records, a qualified mapping table, directional residual extraction and dependency-based invalidation. Add strict Unaligned AND over confirmed residuals. Compare against independent pair processing using reproducible fixtures. Do not automate execution until authorization and verification interfaces are in place.

**Joint relay.** Translate a business case into an executable test, then return the observed failures to the domain researchers. The resulting intervention methods and mapping corrections become candidate learning assets. This is a practical route from AI for Management toward Management Intelligence as AI, without assuming that all management responsibilities can or should be automated.

## 16. Conclusion

The separation of Rational Space and Selection Space turns a broad social contradiction into a concrete structural intelligence problem. Both spaces carry intelligence; both may be incomplete; both can evolve. Qualified mappings make their comparison meaningful, directional residuals make their differences actionable, and the three core algorithms provide a candidate architecture for local and collective alignment.

The central objective is not to force one space to conform to the other. It is to learn methods through which rationality and realistic selection conditions can grow together while preserving autonomy, evidence quality and evolutionary freedom.

## Related research assets

- RIMTE-003 — Optimality and Adoptability Separation.
- RIMTE-004 — MTE Selection and Evolutionary Entry Thresholds.
- RIMTE-007 — Cross-Space Perspective Mapping (planned next paper).
- RIMTE-008 — Two-Ways CCC and Dual Residuals.
- RIMTE-009 — Active Intervention in Dual Spaces.
- RIMTE-011, RIMTE-013, RIMTE-015 — the three Anchor Papers.
- SPEC-001 — Dual-Space Representation.
- EX-001 — Minimal Dual-Space Alignment Lab.
- Related SI research directions: NCII, EFI, SISL, DSMEI, BUSI and MET (Method Evolution and Transfer).

External conceptual background includes Herbert A. Simon, *Administrative Behavior* (1947); Friedrich A. Hayek, “The Use of Knowledge in Society” (1945); and Mark Granovetter, “Threshold Models of Collective Behavior” (1978). These are background connections rather than evidence validating the proposed architecture. Bibliographic details and the broader related-work comparison remain subject to release review.

---

**Research status:** Proposed structural representation and synthetic example. No empirical performance, causal effect or autonomous organizational capability is claimed as established.
