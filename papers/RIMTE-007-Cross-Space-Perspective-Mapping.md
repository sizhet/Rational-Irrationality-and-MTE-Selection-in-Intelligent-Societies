# RIMTE-007 — Cross-Space Perspective Mapping

**Research series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Part B:** Dual-Space Structural Representation  
**Version:** v0.1.0  
**Status:** Proposed research architecture and MVP design; not empirically validated.

![Proposed dual-space architecture](../figures/Fig-003-Rational-Space-and-Selection-Space.png)

*Figure 003 (planned repository asset). Rational Space and Selection Space retain independent representations and communicate through qualified perspective mappings.*

## Abstract

Rational Space (RS) and Selection Space (SS) represent different intelligence responsibilities. The former organizes objectives, knowledge, methods, evidence and evaluation; the latter organizes acceptance, capabilities, resources, thresholds, dependencies and governance. Their objects cannot be assumed comparable merely because they share a name or numerical representation. This paper proposes Cross-Space Perspective Mapping (CSPM), a secondary intelligence structure that establishes qualified comparison interfaces without requiring either space to surrender its independent organization. It separates semantic correspondence, metric conversion, granularity, contextual applicability, evidence quality and authorization. Directional mappings, explicit uncertainty and versioned comparison contracts support Two-Ways CCC, dual-residual localization, pairwise alignment and group-level Unaligned AND. Mapping failures are distinguished from substantive disagreement. The paper further proposes an offline–online division of intelligence, a mapping method learning loop, and a synthetic management laboratory. The objective is not universal semantic agreement but the growth of reliable, task-specific interoperability while preserving meaningful differences and evolutionary freedom.

**Keywords:** Structural Intelligence; Perspective Mapping; Dual-Space Alignment; Two-Ways CCC; UTN; MTE; Method Learning; Secondary Intelligence Structures; Brain Unit Societies.

## 1. The comparison problem precedes the alignment problem

RIMTE-006 establishes two independently evolving spaces. Their independence creates a computational challenge: a rational proposal and a selection condition may describe related realities using different objects, units, abstractions and decision responsibilities.

An engineering team may describe a system through throughput and reliability. A purchasing team may describe the same system through contract obligations and budget periods. An operating team may express its requirements through training time and service continuity. None of these perspectives is necessarily defective. Their differences can reveal information absent from the other spaces.

A comparison engine that treats every nonmatching field as an unaligned residual creates artificial disagreement. Conversely, a system that treats every similar label as agreement can conceal genuine conflicts.

The proposed ordering is therefore:

1. Establish the comparison purpose and scope.
2. Localize candidate perspective correspondences.
3. Qualify the correspondence and its transformation.
4. Compare only within the qualified domain.
5. Separate substantive residuals from mapping and evidence residuals.
6. Learn improved comparison and intervention methods from subsequent results.

The ordering describes logical dependencies, not a mandatory monolithic execution pipeline. Cached qualified mappings may permit incremental comparison directly.

## 2. Perspectives as structured comparison objects

A Perspective is a declared way of observing, representing or evaluating an object for a particular responsibility. A minimal descriptor is proposed as:

```text
PerspectiveDescriptor = (
    identity, subject_type, observed_property,
    purpose, metric_or_predicate, unit,
    granularity, context, time_scope,
    evidence_policy, authority, version
)
```

This descriptor is a candidate interface rather than a replacement for the broader SI Perspective organization. A Universal Type and Name (UTN) reference may assist identification and dispatch, but a shared type or name does not itself establish semantic equivalence.

For example, `cost` can mean acquisition cost, recurring expenditure, opportunity cost, total cost of ownership or cost borne by a particular participant. Comparing these as identical quantities is invalid even if all values are expressed in dollars.

Perspective identity must therefore be distinguished from the value observed under that Perspective. The mapping layer relates observation and evaluation interfaces; the comparison layer evaluates their instantiated values.

## 3. Directional mappings and comparison contracts

Let P_R and P_S denote the available perspective descriptors of RS and SS. A candidate mapping from p in P_R to q in P_S is represented by a partial transformation:

$$
f_{R\rightarrow S}^{p,q}:D_p\rightharpoonup D_q.
$$

Its domain is restricted to the conditions for which the transformation is meaningful. The reverse transformation, if available, is a separately qualified object. It need not be an inverse.

For instance, a detailed resource schedule can be aggregated into a monthly capacity estimate. The monthly estimate cannot reconstruct the original schedule. A mapping can support one direction of comparison while losing information necessary for the other.

A pairwise comparison may alternatively map both perspectives into a third comparison domain Z:

$$
z_R=\phi_R(x_R),\qquad z_S=\phi_S(x_S).
$$

The common domain is local to the comparison contract. It is not necessarily a global ontology or a universal metric space.

A contract records the source and target versions, comparison purpose, transformation, applicability conditions, tolerances, evidence requirements, information loss, authorization and invalidation triggers. The contract also declares whether the intended comparison concerns equivalence, compatibility, coverage, ordering or satisfaction of a threshold.

A numerical equality test cannot substitute for these distinct relations. A required capacity of 80 units and an available capacity of 100 units are compatible under a minimum-capacity predicate, although they are not equal.

## 4. Six dimensions of mapping qualification

| Dimension | Qualification question | Typical failure |
|---|---|---|
| Semantic | Do the objects express the intended property or relation? | Similar names, different meanings |
| Metric | Are units, scales, directions and transformations compatible? | Monthly cost compared with annual cost |
| Granularity | Can aggregation or decomposition preserve the required information? | Average capacity conceals peak shortages |
| Context and time | Do the values refer to compatible operating conditions and periods? | Historical capacity treated as a current commitment |
| Evidence | Is provenance, freshness and uncertainty sufficient for the decision? | Forecast treated as verified observation |
| Governance | Is the comparison and intended use authorized? | Confidential information reused beyond consent |

Qualification is purpose-specific. A coarse mapping may be sufficient for early localization but insufficient for contractual commitment. A mapping that passes all six dimensions for one decision may fail for another.

The MVP should use explicit predicates and documented tolerances. A learned similarity score may rank candidates, but it must not override mandatory qualification gates.

## 5. Comparison states and residual separation

A minimal implementation distinguishes the following states:

| State | Meaning |
|---|---|
| ALIGNED | Qualified evidence satisfies the declared comparison relation |
| UNALIGNED | Qualified evidence establishes failure of that relation |
| UNKNOWN | Mapping or evidence is insufficient to establish either result |
| NOT_APPLICABLE | The perspective is outside the declared comparison scope |

Mapping status is stored separately: candidate, qualified, rejected, expired or revoked. A rejected mapping is not evidence of substantive unalignment. An expired mapping cannot silently retain its previous conclusion.

Three residual families are useful:

- **Substantive residual:** a qualified comparison establishes an unmet requirement, incompatibility or unsupported selection condition.
- **Mapping residual:** a correspondence, transformation or comparison interface remains missing or inadequate.
- **Evidence residual:** a relevant observation is absent, stale, uncertain or insufficiently verified.

Governance restrictions may prevent further inquiry or execution. They should be represented explicitly rather than interpreted as a participant's lack of intelligence or willingness.

This distinction is fundamental to ALG-003. An unknown comparison cannot contribute affirmative evidence to a strict Unaligned AND.

## 6. Uncertainty and bounded comparison

Consider a qualified minimum-capacity comparison. Let the available capacity be represented by an interval [a,b] and the required capacity by [c,d]. Under a conservative interval rule:

- ALIGNED if a >= d;
- UNALIGNED if b < c;
- UNKNOWN otherwise.

The rule is appropriate when the intervals represent defensible bounds and the decision requires robust satisfaction. It is not a universal probability model. Correlated uncertainties, probabilistic commitments and different risk policies may require other comparison methods.

Mapping uncertainty must be distinguished from measurement uncertainty and uncertainty about future behavior. A highly reliable unit conversion does not make a forecast reliable. A well-calibrated forecast does not authorize its use in every decision.

For lossy mappings, the contract should record an error bound or a declared limitation. Where the error cannot be bounded adequately, the result remains unknown for decisions requiring that bound.

Round-trip consistency can be a useful diagnostic for mappings intended to preserve information. It is neither necessary for deliberately lossy transformations nor sufficient to establish semantic correctness.

## 7. Two-Ways CCC after qualified mapping

For a qualified set-based comparison, let X_R and X_S be mapped, scope-compatible structural assertions in a shared domain. The simplified baseline is:

$$
C=X_R\cap X_S,\qquad R_R=X_R\setminus C,\qquad R_S=X_S\setminus C.
$$

These expressions apply only where set membership and absence are interpretable under the contract. In an open-world setting, absence of a matching assertion does not prove disagreement. Unknown and nonapplicable objects must remain outside the confirmed residual sets.

For more general relations, the CCC computation must use qualified compatibility or coverage predicates rather than literal set intersection. Directional residuals retain the originating assertion, mapped representation, comparison result, evidence and mapping version.

The rational-side residual may identify a valuable method whose requirements are not yet satisfied. The selection-side residual may identify a local capability, constraint or practical method not represented adequately in RS. Both can generate learning.

Mapping intelligence thus protects the meaning of the Two-Ways CCC operation rather than merely providing preprocessing.

## 8. Mapping as an independent secondary intelligence structure

The SISL research direction motivates the separation of intelligence responsibilities between primary and secondary structures. Here the primary structure is the dual-space alignment system. CSPM is a candidate secondary structure with its own lifecycle and method registry.

Its responsibilities include candidate retrieval, transformation generation, qualification, uncertainty representation, comparison dispatch, version tracking and invalidation. It should not independently decide which substantive intervention is legitimate or desirable.

A useful division is:

| Component | Responsibility |
|---|---|
| Space owner | Maintain authoritative local objects and permissions |
| Mapping structure | Propose and qualify comparison interfaces |
| Comparison structure | Compute CCC and directional residuals |
| Intervention structure | Localize and qualify candidate actions |
| Independent verifier | Check mapping and intervention outcomes |

These are logical roles. A small MVP may implement them in one program with separate interfaces. A distributed implementation may assign them to different Brain Units.

## 9. Offline learning and online localization

Many mapping operations recur across tasks. A system need not rediscover a known unit conversion, schema adapter or domain translation every time a new alignment is requested.

The proposed offline plane accumulates qualified mappings, failed mappings, contextual restrictions, examples, counterexamples and verification results. Rule learning, retrieval, ANN models or Transformer-based candidate generation may support this plane. Their outputs remain proposals until qualified.

The online plane localizes relevant mappings using typed indexes, context filters and, where suitable, differential trees. It checks version compatibility, applicability, permissions and decision-specific evidence requirements before dispatch.

```text
compare(source, target, purpose, snapshot):
    candidates = localize_mapping_methods(source, target, purpose)
    for method in ranked(candidates):
        contract = qualify(method, source, target, purpose, snapshot)
        if not contract.passed:
            retain_mapping_diagnostic(contract)
            continue
        result = evaluate_relation(contract, source, target)
        if result.evidence_sufficient:
            return versioned_comparison_record(result, contract)
    return UNKNOWN_with_diagnostics()
```

Candidate ranking must not discard materially conflicting qualified results without review. When multiple valid mappings yield incompatible conclusions, the system should retain the conflict and investigate context, granularity or evidence differences.

Offline computation is economically attractive only when reuse savings exceed training, indexing, maintenance and qualification costs. This is an empirical question.

## 10. Caller-side mapping and Brain Unit cooperation

DSMEI and BUSI motivate caller-side localization and progressive handshaking. A calling Brain Unit can request a comparison interface by describing its purpose, relevant types, required precision and constraints. The responding unit may disclose a qualified projection of its local state rather than its entire internal representation.

A minimal handshake exchanges schema versions, supported perspectives, available comparison relations, evidence policies and disclosure restrictions. The caller bears responsibility for localizing and proposing the mapping; the responding owner retains authority over its own assertions and permitted use.

This is not a requirement that all translation computation occur physically on the caller. A professional mapping Brain Unit may be invoked under an explicit contract.

Progressive disclosure permits a coarse comparison to precede expensive verification. A failed handshake may yield an interface-development task, but does not establish unwillingness to cooperate. A refusal or withdrawal of permission must be respected.

## 11. Integration with the three core algorithms

### ALG-001 — Dual-Residual Driven Space Alignment (DRDSA)

CSPM establishes the comparison domain before residual extraction. Mapping and evidence residuals can dispatch interface repair or evidence collection rather than inappropriate substantive interventions. Changes to a mapping trigger re-evaluation of dependent comparisons.

### ALG-002 — Pairwise Space Alignment (PSA)

Each pair maintains its own mapping contracts, comparison scope, directional residuals and provenance. A mapping valid between RS and SS1 is not automatically valid between RS and SS2. Shared methods can be reused with local qualification.

### ALG-003 — Unaligned AND (UA-AND)

For a selected group G of pairwise records, let U_i denote confirmed unaligned residual signatures of the chosen direction and type, normalized into a qualified group comparison domain. Then:

$$
U_G^{AND}=\bigcap_{i\in G}U_i.
$$

Group-level normalization is itself a mapping task. Matching labels across pairwise records do not establish common residual identity. Unknown members cannot be silently dropped from a strict AND; a smaller qualified subgroup must be explicitly identified as a different group.

A common residual is evidence of a shared structural condition, not proof of a common cause or a universally applicable intervention. Shared intervention qualification remains a separate responsibility.

## 12. Synthetic MBA laboratory: enterprise analytics adoption

Consider an enterprise evaluating a shared analytics service across three departments. RS proposes a monthly operating budget ceiling of $12,000 and a minimum training allocation of eight hours per participating employee during rollout. All figures are invented for demonstration.

| Department | Local cost perspective | Local training perspective |
|---|---|---|
| A | $108,000 annual recurring cost | 6 hours per employee during rollout |
| B | $10,000 monthly recurring cost | 480 staff-hours for 80 employees |
| C | $8,000 monthly license fee | Training allocation not disclosed |

Assume the budget ceiling concerns comparable recurring service costs, not one-time migration costs. A's annual cost maps to $9,000 per month if the contract supports uniform monthly allocation. B's reported monthly cost maps directly. C's license fee excludes other recurring costs; its budget compatibility is unknown without additional evidence.

A's training allocation fails the eight-hour requirement. B's aggregate allocation implies six hours per employee on average. If all 80 employees must receive at least eight hours, 480 total hours cannot satisfy the requirement of 640 hours. The aggregate therefore establishes a shortfall of at least 160 hours, assuming the reported total covers the same employees and rollout period. It does not identify which employees are affected. C's training status remains unknown.

| Pair | Budget comparison | Training comparison |
|---|---|---|
| RS–A | ALIGNED | UNALIGNED |
| RS–B | ALIGNED | UNALIGNED |
| RS–C | UNKNOWN | UNKNOWN |

Strict Unaligned AND over A and B identifies a common training-allocation residual. Strict AND over A, B and C does not establish that residual for all three.

A shared modular training service is a candidate intervention. A may need two additional hours per employee; B needs at least 160 additional staff-hours and a distribution check. Local scheduling, costs and authorization must be verified separately. C may choose to provide a privacy-preserving training-capacity assertion, but is not required to disclose underlying personnel records.

The example illustrates the separation of semantic mapping, substantive comparison, shared residual discovery and intervention qualification. It does not demonstrate measured business benefit.

## 13. Mapping method learning and evolutionary entry

A mapping method can be generated, executed and verified as an independently versioned intelligence asset. A minimal learning record contains the source and target perspective families, context, transformation, qualification outcomes, counterexamples, execution cost and observed downstream errors.

Method Evolution and Transfer (MET) concerns the evolution and transfer of these methods. Minimal Threshold Evolution (MTE), by contrast, concerns the conditions under which a proposed mapping or intervention becomes eligible to enter practical use and further evolution. The terms are distinct.

A mapping may first qualify for a low-risk exploratory comparison, then for a pilot, and later for a higher-stakes decision after additional evidence. These are distinct permissions and validation thresholds, not automatic promotions.

Weak inheritance can suggest a mapping for a neighboring context. Inherited confidence is not equivalent to verified applicability. Failed transfers are useful evidence for refining method boundaries and growing differential trees of mapping contexts.

## 14. Candidate engineering record and invalidation

```json
{
  "mapping_id": "MAP-TRAIN-001",
  "version": "0.1.0",
  "source_perspective": "training.total_staff_hours",
  "target_perspective": "training.minimum_hours_per_employee",
  "purpose": "necessary_capacity_check",
  "relation": "minimum_threshold_satisfaction",
  "transformation": "compare_total_with_headcount_times_minimum",
  "preconditions": ["same_population", "same_rollout_period"],
  "information_loss": "individual_distribution_unobserved",
  "qualification_status": "candidate",
  "invalidation_triggers": ["population_change", "period_change", "policy_change"]
}
```

This illustrative record deliberately remains a candidate. The transformation can establish insufficient aggregate capacity, but sufficient aggregate capacity alone cannot establish that every employee receives the minimum. A production contract must encode this asymmetric inference explicitly.

Dependency indexes should connect mapping versions to pairwise records, group residuals and intervention decisions. When a contract expires or is corrected, dependent results become stale until recomputed. Historical records should retain their original provenance for audit rather than being silently overwritten.

## 15. Computational economy and evaluation

With n source and m target perspectives, naive candidate enumeration requires up to nm pair checks. Typed indexes and context filters may reduce the number of candidates to k, but no universal subquadratic guarantee follows: index construction, ambiguous matches and qualification costs matter.

For P pairwise records, shared mapping methods may reduce repeated discovery work. Local qualification still incurs costs for each relevant pair. Incremental invalidation can restrict recomputation to affected dependencies, while broad schema changes may invalidate most records.

The MVP should measure mapping precision and coverage, false-alignment and false-unalignment rates, unknown rate, qualification cost, reuse rate, downstream intervention error and invalidation latency. Unknown rates must be interpreted alongside accuracy; a system that abstains from every comparison is not useful.

Recommended baselines are exact-name matching, manually specified adapters, learned similarity without qualification, and qualified mappings with and without reuse. Evaluation should include held-out contexts and adversarially similar labels.

## 16. Testable hypotheses and counterexamples

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| H007-1 | Qualified mapping reduces false substantive residuals relative to name matching. | Comparable error rates or worse performance on held-out contexts |
| H007-2 | Explicit unknown states reduce inappropriate interventions. | Abstention delays cause greater verified harm or no reduction in errors |
| H007-3 | Reusable mapping methods reduce cumulative comparison cost. | Maintenance and qualification overhead exceed discovery savings |
| H007-4 | Group-level mapping qualification improves shared residual precision. | Normalization introduces more false commonality than it removes |

These are proposed hypotheses, not established findings. Counterexamples should include incompatible time periods, noninvertible aggregation, conflicting local definitions, stale mappings, hidden resource dependencies and intentionally withheld information.

## 17. Related work and research boundaries

Schema matching, ontology alignment, database integration and measurement theory provide relevant foundations. Rahm and Bernstein's survey of schema matching (2001) and Euzenat and Shvaiko's *Ontology Matching* (second edition, 2013) are useful starting points. The present proposal does not claim that semantic mapping or schema matching is novel. Its candidate contribution is the organization of qualified mappings as independently growing intelligence structures within dual-residual intervention, pairwise alignment and group-level shared residual learning.

Within SI, SISL supplies the secondary-structure responsibility perspective; DSMEI supplies cross-system calling and translation; LMSI supplies language-mediated representation; BUSI supplies autonomous cooperation and handshaking; MET supplies method evolution and transfer. These are conceptual research connections rather than claims of validated interoperability.

Bibliographic details and cross-repository interfaces should be checked before release.

## 18. Open research relay and conclusion

MBA researchers can investigate how departments express the same operational problem through different performance measures, budget rules and commitments. AI engineers can implement typed mapping contracts, explicit unknown states, dependency invalidation and reusable mapping methods. Joint teams can evaluate whether improved comparison quality actually produces better interventions rather than merely more apparent agreement.

Open questions include learning mapping granularity, selecting among conflicting valid mappings, privacy-preserving comparison, group-level semantic normalization, and the economic boundary between offline mapping learning and online discovery.

Cross-Space Perspective Mapping is the proposed bridge between independent intelligence spaces. Its purpose is not to eliminate heterogeneity, but to make selected aspects of heterogeneity computationally intelligible. A growing society should learn not only better decisions and interventions, but also better ways to understand and compare its members' independently evolving perspectives.

## Repository navigation

- Previous: [RIMTE-006 — Rational Space and Selection Space](RIMTE-006-Rational-Space-and-Selection-Space.md)
- Next: [RIMTE-008 — Two-Ways CCC and Dual Residuals](RIMTE-008-Two-Ways-CCC-and-Dual-Residuals.md)
- Planned engineering contract: [SPEC-002 — Perspective Mapping and Qualification](../specs/SPEC-002-Perspective-Mapping-and-Qualification.md)
- Planned extension: [EXT-006 — Offline Learning and Online Alignment](../extensions/EXT-006-Offline-Learning-and-Online-Alignment.md)

*Navigation targets and the figure are planned repository assets; their inclusion does not imply that they have already been generated or validated.*
