# RIMTE-008 — Two-Ways CCC and Dual Residuals

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
*From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence*  
Version: v0.1.0 | Part B — Dual-Space Structural Representation  
Status: Research proposal and candidate engineering design

## Abstract

This paper introduces Two-Ways CCC and dual residuals as the computational foundation of growing alignment between Rational Space (RS) and Selection Space (SS). Rather than treating disagreement as a scalar distance or assuming that one space should converge toward the other, the proposed architecture extracts qualified common structures and preserves directional differences as independently addressable intelligence objects. A residual may reveal an unrealized rational opportunity, a missing resource, an inadequately represented local constraint, a superior alternative, or a failure of perspective mapping. Each possibility carries a different intervention responsibility. We propose a minimal set-based model, a typed residual representation, directional differential trees, uncertainty-aware qualification, incremental maintenance, and interfaces to three core algorithms: Dual-Residual Driven Space Alignment (DRDSA), Pairwise Space Alignment (PSA), and Unaligned AND (UA-AND). A synthetic enterprise laboratory illustrates how both spaces can learn and how shared residuals can support collective method discovery without assuming common causation. The central hypothesis is that localized, qualified dual-residual computation can improve intervention economy and method reuse while preserving autonomy and evolutionary freedom. No empirical superiority is claimed.

**Keywords:** Two-Ways CCC, dual residuals, differential trees, perspective mapping, MTE, structural intelligence, method learning, collective alignment.

## 1. From comparison to active intelligence

RIMTE-006 defines RS and SS as independently evolving structural objects. RIMTE-007 establishes the qualification of cross-space perspective mappings. The present paper asks what intelligence can be extracted after such a mapping has been qualified.

A conventional comparison may produce a similarity score, a discrepancy report, or a binary decision. These outputs are useful, but they do not necessarily identify which structures should be preserved, which differences require attention, or which party can learn from the other.

Two-Ways CCC is used here as a structural comparison primitive that preserves commonality and directional residuals. Its purpose is not simply to declare whether two spaces match. It provides a reusable decomposition for subsequent localization, intervention, execution, and verification.

![Fig-004 — Two-Ways CCC and Dual Residuals](../figures/Fig-004-Two-Ways-CCC-and-Dual-Residuals.png)

*Planned figure: qualified perspective mapping, common structure, two directional residuals, independent intervention responsibilities, and feedback into both spaces. The figure is a proposed architecture, not an experimental result.*

## 2. Comparison prerequisites

Let RS and SS retain the seven-component representations proposed in RIMTE-006:

- RS = (O, K, M, P, E, C, V): objectives, knowledge, methods, perspectives, evidence, constraints, and evaluation records.
- SS = (A, B, R, T, D, G, H): acceptance, capabilities, resources, thresholds, dependencies, governance, and history.

These tuples are not directly intersected. Their components are heterogeneous, and even apparently identical names may denote different objects.

A comparison contract q specifies object identity or correspondence, semantic scope, units, granularity, context, time, evidence requirements, tolerance, and authorization. Directional mappings may be asymmetric. A lossy mapping must not silently become an equivalence relation.

For a given pair and contract, construct comparable projections X and Y from RS and SS. The original spaces remain intact. Projection records retain source identifiers, versions, and provenance. Unmapped or insufficiently supported observations remain outside the qualified comparison domain.

For the MVP, use finite canonical keys with explicit values and an agreed comparison predicate. More general graph, metric, and probabilistic representations are extensions rather than prerequisites.

## 3. Minimal formal model

### 3.1 Qualified set decomposition

For a complete, exact, binary comparison of canonical propositions within a qualified domain, define:

```text
C     = X ∩ Y
R_RS  = X \ C
R_SS  = Y \ C
X     = C ⊔ R_RS
Y     = C ⊔ R_SS
```

Here C is the common component (CCC), and the disjoint-union identities apply only to the qualified binary set model. They are not claims about arbitrary heterogeneous spaces.

R_RS identifies rational-side propositions not supported by the selection-side projection. R_SS identifies selection-side propositions not supported by the rational-side projection. Neither residual is automatically false, undesirable, or actionable.

For example, a rational-side proposition may require a certified data interface; the selection side may support only an uncertified interface. Conversely, a selection-side proposition may identify a contractual data-residency constraint absent from the rational model. Both differences deserve independent treatment.

### 3.2 Partial evidence and typed comparisons

In realistic comparisons, absence from a projection is not necessarily evidence of absence. Use a contract-scoped key universe K_q and classify each comparison as:

| State | Meaning |
|---|---|
| ALIGNED | Qualified evidence establishes agreement within the contract tolerance. |
| UNALIGNED | Qualified evidence establishes a substantive difference. |
| UNKNOWN | Mapping, observation, or evidence is insufficient to decide. |
| NOT_APPLICABLE | The key lies outside the authorized comparison scope. |

For UNALIGNED records, retain the two endpoint values and their directional interpretations. A single disagreement can yield two linked residual records, but it must not be counted twice as independent evidence. An explicit contradiction is represented by both propositions and their relation, not by silently deleting either proposition.

If the contract is open-world, a missing endpoint defaults to UNKNOWN unless explicit negative evidence or a justified completeness guarantee establishes absence.

### 3.3 Metric residuals

For a scalar requirement with a qualified common unit, let x be the RS requirement and y the SS capability. When larger capability is preferable, define a shortfall r = max(0, x − y). A surplus max(0, y − x) may be a reusable resource rather than a defect. For upper-bound requirements, reverse the inequality. For interval requirements, evaluate the appropriate boundary distances.

For example, if a method requires 80 certified compute units and 50 are available, the shortfall is 30 units. The value 30 is not meaningful without the unit, measurement period, certification status, and uncertainty. A surplus in another resource cannot compensate for this shortfall unless a qualified substitution method exists.

## 4. Two directions, two intelligence responsibilities

### 4.1 Rational-side residuals

An RS residual may identify an unrealized opportunity, a missing capability, insufficient resources, an unmet acceptance threshold, or an execution dependency. The appropriate intervention may improve SS, adapt the proposed method in RS, translate perspectives, or construct an intermediate structure.

A high theoretical score does not establish a right to impose the method. Acceptance, governance, and execution feasibility remain independent conditions.

### 4.2 Selection-side residuals

An SS residual may reveal local knowledge, a practical constraint, a competing objective, an existing method, a previously unmodeled risk, or an unsupported belief. The appropriate intervention may update RS, obtain evidence, improve translation, or preserve a legitimate disagreement.

A currently accepted practice does not establish its long-term quality. Conversely, disagreement with the rational model does not establish that the practice is irrational.

### 4.3 Bidirectional learning

The direction of a residual identifies its source-side contribution, not the mandatory destination of intervention. A rational-side residual can be resolved by redesigning RS rather than changing SS. A selection-side residual can lead to an SS capability improvement rather than a change in RS.

This distinction prevents a directional decomposition from becoming a one-way persuasion mechanism.

## 5. Residual families and dispatch

Following RIMTE-007, distinguish three intelligence responsibilities before dispatching interventions:

| Family | Example | Candidate response |
|---|---|---|
| Substantive residual | Certified capacity below a requirement | Resource provision, method redesign, staged execution |
| Mapping residual | Different definitions of an active customer | Qualify semantic translation and aggregation |
| Evidence residual | No reliable measurement of adoption readiness | Authorized observation or independent verification |

Substantive residuals may be further typed as cognitive, resource, objective, interest, method, dependency, threshold, governance, or trust residuals. These are extensible tags, not mutually exclusive universal classes.

Mapping and evidence residuals must not be inserted into a confirmed substantive Unaligned AND merely because they are unresolved. Their own learning loops can be organized separately. A residual may remain deliberately unresolved when intervention would violate autonomy, privacy, safety, or a legitimate constraint.

## 6. Residual as a first-class structural object

A candidate record for the compute shortfall example follows. Identifiers and values are synthetic.

```json
{
  "residual_id": "RES-001",
  "pair_id": "PAIR-RS-SS-A",
  "contract_id": "QC-COMPUTE-v1",
  "source_versions": {"RS": 3, "SS": 5},
  "canonical_key": "certified_compute_capacity",
  "direction": "RS_TO_SS",
  "family": "SUBSTANTIVE",
  "type": "RESOURCE_SHORTFALL",
  "state": "UNALIGNED",
  "required": 80,
  "observed": 50,
  "unit": "certified_compute_units_per_day",
  "shortfall": 30,
  "evidence_refs": ["E-REQ-01", "E-CAP-01"],
  "cause_status": "UNVERIFIED",
  "intervention_status": "CANDIDATE_SEARCH",
  "linked_residual_ids": [],
  "validity_scope": "pilot-workload"
}
```

The direction convention denotes the RS-originating requirement compared against SS; SS_TO_RS denotes the reverse source perspective. The record must not imply that the intervention must target the destination endpoint.

Production records additionally require timestamps, access controls, uncertainty bounds where applicable, provenance, invalidation dependencies, and verification history. Unknown values should remain explicit rather than being encoded as zero. A confidence number without calibration or provenance is not a substitute for evidence.

## 7. Directional Residual Differential Trees

A flat list of residuals is sufficient for a minimal experiment but becomes inefficient when many methods, perspectives, and participants are involved. Organize directional residuals into independently maintained differential trees.

```text
RS-originating residual tree
  Resource shortfalls
    Certified compute capacity
      PAIR-A: shortfall 30
      PAIR-B: shortfall 20
  Capability gaps
    Interface certification
      PAIR-A: certification missing

SS-originating residual tree
  Local constraints absent from RS
    Data residency
      PAIR-B: regional processing required
  Alternative methods
    Existing local workflow
      PAIR-C: reusable adapter candidate
```

Each node carries a comparison scope, member references, aggregation rule, evidence status, and candidate intervention references. Internal nodes summarize differences; they do not establish a shared cause merely by grouping them.

Per-Node Intervention Intelligence can localize methods at a suitable granularity. A resource-family node may call a capacity-planning method, whereas a leaf may call a specific adapter or procurement method. A parent method must be qualified for each affected descendant before execution.

Overlapping classifications may require a DAG or multiple tree views. A single tree is an MVP indexing choice, not an ontological assertion. Use stable residual identifiers to avoid double counting across views.

## 8. Minimal computation procedure

```text
COMPARE(RS, SS, contract):
    validate contract and endpoint versions
    project authorized endpoint observations
    for key in contract-scoped comparison universe:
        qualify mapping and evidence
        if outside scope: record NOT_APPLICABLE
        else if insufficient evidence: record UNKNOWN
        else if comparison predicate passes:
            emit qualified CCC record
        else:
            emit linked directional residuals as applicable
    index substantive residuals by direction and type
    index mapping and evidence gaps separately
    return CCC, directional residuals, unknowns, provenance
```

For exact canonical keys, hash-based comparison has expected O(n + m) time and O(n + m) storage for n and m input records, assuming constant-cost hashing and qualification. Sorting-based comparison has O((n + m) log(n + m)) preprocessing cost. Mapping, evidence acquisition, graph matching, and intervention search are separate costs and may dominate. No general linear-time claim is made for heterogeneous semantic comparison.

The procedure is deterministic for fixed inputs, contract, and comparison rules. Learned mappings require explicit model versions and reproducibility controls.

## 9. Incremental maintenance and computational economy

CCC is a candidate reuse boundary. If a source update does not affect a qualified common record or its dependencies, the record need not be recomputed. A dependency index maps source records, mapping versions, and evidence records to affected comparison keys and tree nodes.

On update:

1. Identify affected keys and invalidate dependent comparison records.
2. Requalify the affected mapping and evidence.
3. Recompute local CCC and directional residuals.
4. Update affected tree ancestors and group memberships.
5. Invalidate intervention qualifications that relied on changed evidence.

For k changed keys in a balanced tree of height h, local tree maintenance may cost O(kh), excluding mapping and group fan-out. A global mapping change or shared resource constraint can invalidate much of the index; full recomputation remains a necessary fallback.

A key benchmark is equivalence between incremental and full recomputation under the same contract and snapshot. Computational savings are meaningful only if the result remains correct.

## 10. Residual-driven active intervention

The four intervention families introduced in RIMTE-006 operate on the decomposition:

- RS intervention: revise a method, objective representation, evidence model, or constraint model.
- SS intervention: improve capability, resources, cooperation, or voluntary adoption conditions.
- Cross-space translation: repair or extend the mapping and its evidence.
- Intermediate structure generation: create a pilot, adapter, local cooperation arrangement, or staged transition.

Each candidate intervention h has preconditions, intended residual targets, estimated cost, risk, expected effects, authorization, and verification criteria. MTE (Minimal Threshold Evolution) qualification asks whether the proposed transition crosses sufficient entry thresholds while respecting hard constraints. Minimal threshold is not synonymous with minimal change.

A candidate prioritization baseline is expected qualified alignment gain divided by cost plus a risk penalty and a positive regularizer. It is not a universal objective. Hard governance and safety constraints must be evaluated before scoring; uncertainty, reversibility, distributional effects, and threshold debt should be retained in a multi-perspective scoring tree.

The objective is not to erase every residual. It is to grow valuable, qualified, feasible common structure while preserving independent exploration and legitimate disagreement.

## 11. Interfaces to the three core algorithms

### ALG-001 — Dual-Residual Driven Space Alignment (DRDSA)

Consumes the qualified CCC, two residual indexes, and unresolved mapping/evidence records. Localizes candidate interventions, qualifies them under MTE and governance constraints, executes authorized changes, verifies outcomes, and updates the spaces. Generation, execution, and verification remain separate responsibilities.

### ALG-002 — Pairwise Space Alignment (PSA)

Maintains independent comparison records for each pair, including its contract, source versions, CCC, directional residuals, and intervention history. Pairwise records must not silently share incompatible metrics or collapse participant-specific constraints.

### ALG-003 — Unaligned AND (UA-AND)

For a nonempty selected group G of qualified pairwise records, let U_i(d,t) denote canonical keys with confirmed substantive unalignment of compatible direction d and type t. Then the strict MVP operator is:

```text
U_AND(G,d,t) = intersection of U_i(d,t) for every i in G
```

Cross-pair canonicalization must itself be qualified. UNKNOWN does not satisfy the intersection. An empty group is invalid rather than vacuously producing all keys. Preserve endpoint values and provenance after intersection.

The result is a shared residual structure — a residual-level CCC. It is not evidence of a common cause, a common threshold magnitude, or a universally applicable intervention. Those are separate qualification tasks. Subgroup discovery and higher-order resource conflicts are later extensions.

## 12. Bottom-up MBA laboratory: a shared analytics platform

Consider a proposed enterprise analytics platform and three autonomous departments. All values are synthetic and measured under an assumed qualified daily capacity contract.

| Pair | Required certified capacity | Available capacity | Shortfall | Other evidence |
|---|---:|---:|---:|---|
| RS–A | 80 | 50 | 30 | Existing interface lacks certification |
| RS–B | 80 | 60 | 20 | Regional data processing required |
| RS–C | 80 | 70 | 10 | Interface certification status unknown |

All three pairs share the confirmed resource-shortfall key. Only A has a confirmed interface certification gap; C is UNKNOWN and cannot join a strict AND on that key. B contributes an SS-originating data-residency constraint absent from the original RS.

Suppose an authorized shared optimization method reduces required capacity from 80 to 60 units per department without reducing the agreed output quality. This is a candidate RS intervention. If independently verified, the new shortfalls are 10, 0, and 0. B still requires regional processing, and A still requires certification. A shared intervention therefore reduces one common residual without resolving every adoption barrier.

A subsequent pilot may reduce A's required workload to 50 units for a narrower, explicitly agreed scope. This is an intermediate structure, not proof that the full platform is feasible. C's certification evidence must be obtained before a full deployment decision.

The initial aggregate capacity shortfall is 60 units; after the hypothetical optimization it is 10 units. This arithmetic assumes independent department capacity and identical units. It does not imply that 50 physical units were saved, that a shared infrastructure pool has enough capacity, or that realized business value increased. Those require separate measurement.

The laboratory demonstrates two-way learning: RS learns B's governance constraint and a lower-resource method; SS may learn new capabilities through qualified pilots. The common residual creates a method-discovery opportunity, while local residuals preserve specialized intelligence responsibilities.

## 13. Growing residual intelligence and method learning

A residual history is more than a log of failures. It can become a method-learning asset when linked to context, candidate interventions, execution outcomes, and independent verification.

The proposed lifecycle is:

```text
Residual observation → localization → method proposal
→ qualification → authorized execution → verification
→ retention / revision / rejection → incremental comparison
```

Successful interventions can be retained with applicability conditions and counterexamples. Failed interventions can produce negative evidence or new mapping questions. Weak inheritance, inspired by NCII, may transfer a candidate method to a neighboring context, but inherited confidence must not replace local qualification.

SISL provides a research direction for separating comparison, indexing, translation, and intervention responsibilities into secondary intelligence structures. DSMEI suggests cross-space Calling–Echoing–Grouping for obtaining qualified local responses. BUSI provides the setting in which autonomous Brain Units negotiate cooperation and retain the right to decline. EFI motivates preserving unselected methods and independent evolutionary branches. These connections are architectural proposals, not established interoperability results.

## 14. Failure modes and safeguards

| Failure mode | Safeguard |
|---|---|
| False commonality caused by coarse mapping | Retain source evidence and qualify granularity |
| Missing evidence treated as disagreement | Explicit UNKNOWN state and open-world semantics |
| Shared residual mistaken for shared cause | Separate causal and method qualification |
| Residual reduction achieved by suppressing dissent | Independent autonomy and governance checks |
| Local alignment creates global resource conflict | Higher-order feasibility check before commitment |
| Apparent improvement transfers costs into the future | Track threshold debt and delayed outcomes |
| Stale CCC reused after a mapping change | Versioned dependency invalidation |
| Overlapping tree nodes inflate evidence | Stable identifiers and deduplicated aggregation |

Threshold debt refers here to deferred or transferred costs and risks incurred to cross a present threshold. It is a candidate analytical concept, not a standardized financial measure. A transition that reduces residual magnitude today may worsen future feasibility. Verification must therefore include a suitable observation horizon.

## 15. Testable hypotheses and evaluation

**H1 — Localization economy.** Under sparse updates and stable mappings, incremental dual-residual comparison reduces comparison work relative to full recomputation while producing equivalent qualified outputs. Reject or narrow the claim when invalidation fan-out eliminates the savings or correctness diverges.

**H2 — Bidirectional learning.** Allowing both RS and SS interventions yields greater realized feasible value than a one-way adaptation baseline in tasks containing valid local constraints absent from RS. Reject if gains disappear after equalizing intervention budgets or if governance violations increase.

**H3 — Shared residual reuse.** Qualified group intersections improve intervention discovery or reuse relative to independent pairwise search in workloads with genuinely transferable methods. Reject if qualification overhead exceeds benefits or negative transfer increases.

**H4 — Uncertainty separation.** Explicit UNKNOWN and mapping/evidence residual states reduce false substantive interventions compared with a binary missing-equals-unaligned baseline. Measure the trade-off in delayed decisions and observation cost.

Use the repository-wide benchmark ladder: G0 global re-optimization; G1 independent pairwise matching; G2 dual-residual driven alignment; G3 pairwise alignment plus Unaligned AND; G4 growing alignment method learning. An additional one-way ablation isolates the contribution of bidirectionality.

Record qualified alignment quality, comparison work, intervention cost, realized value, method reuse, false residual rates, threshold debt, autonomy violations, and learning efficiency. Report mapping and verification costs rather than excluding them. Synthetic ground truth should include missing evidence, heterogeneous causes, shared resource conflicts, and changing contracts. Real-world claims require separately authorized field studies.

## 16. Open research relay

For MBA researchers: construct a case in which a rationally attractive strategy fails because of local constraints, and a second case in which current acceptance conceals long-term risk. Identify the two residual directions, the responsible parties, and feasible interventions. Specify what evidence would invalidate the proposed strategy.

For AI engineers: implement the finite-key comparison contract, four-state classification, directional residual records, and incremental dependency index. Test equivalence with full recomputation. Add strict group AND and demonstrate that a shared residual can have different causes. Keep the mapping and intervention modules replaceable.

For joint research: design a method-learning experiment that retains both successful and unsuccessful interventions, measures transfer across departments or Brain Units, and protects independent decision authority. Compare the benefits with the costs of maintaining the additional structures.

## 17. Conclusion

Two-Ways CCC provides a proposed computational separation between qualified commonality and directional differences. Dual residuals turn differences into addressable intelligence objects without assuming that either space is authoritative. Differential trees support localization; pairwise records preserve context; Unaligned AND exposes candidate shared intervention opportunities.

The research direction is not universal agreement, but growing dual-space intelligence: preserve qualified common structures, learn from both directions of residual evidence, and discover interventions that create new feasible and valuable structures under MTE qualification.

## Research connections and navigation

The following are internal research connections and planned repository documents, not claims of external validation:

- [RIMTE-006 — Rational Space and Selection Space](RIMTE-006-Rational-Space-and-Selection-Space.md)
- [RIMTE-007 — Cross-Space Perspective Mapping](RIMTE-007-Cross-Space-Perspective-Mapping.md)
- [RIMTE-009 — Active Intervention in Dual Spaces](RIMTE-009-Active-Intervention-in-Dual-Spaces.md)
- [RIMTE-011 — Dual-Residual Driven Space Alignment](RIMTE-011-Dual-Residual-Driven-Space-Alignment.md)
- [RIMTE-013 — Pairwise Space Alignment](RIMTE-013-Pairwise-Space-Alignment.md)
- [RIMTE-015 — Unaligned AND of Pairwise Alignment Groups](RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md)
- [SPEC-003 — CCC and Dual Residual Representation](../specs/SPEC-003-CCC-and-Dual-Residual-Representation.md)

**Evidence status:** All formal representations, algorithms, complexity conditions, and laboratory scenarios in this paper are proposed designs or analytical illustrations. No implementation benchmark or empirical validation has been performed for this paper. Forward references and the planned figure are to be completed and checked during repository assembly.
