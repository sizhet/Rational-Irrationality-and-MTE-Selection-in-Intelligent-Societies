# Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)

**From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence**

**Version:** v0.1.0 — initial research release candidate  
**Research family:** Structural Intelligence (SI)  
**Status:** Research framework, candidate specifications, and synthetic reference laboratories; full comparative and operational validation remains open.

![RIMTE-SI research overview](figures/Fig-001-RIMTE-SI-Overview.png)

## 1. Research motivation

A solution may be rationally preferable yet impossible to adopt. A less desirable solution may enter an evolving society because it satisfies the current acceptance, resource, capability, and coordination thresholds. Individually reasonable decisions can produce collectively undesirable outcomes; conversely, apparent collective irrationality may reveal missing local knowledge or an incomplete objective.

RIMTE-SI investigates the hypothesis that **Minimal Threshold Evolution (MTE) selection often precedes optimal selection** in heterogeneous intelligent societies. This is a conditional research hypothesis, not a universal law of biological or social evolution. MTE is distinct from Method Evolution and Transfer (MET).

The central question is not simply why societies depart from rational optima. It is how intelligent systems can express the gap, localize its causes, generate qualified interventions, and learn methods that enable rationality and feasibility to grow together.

> Do not require reality to submit to rationality, nor rationality to surrender to reality. Learn the methods by which both can grow together.

The term rational irrationality is used here in a structural research sense; it is not a claim that the established economic literature on rational irrationality is equivalent to this framework.

## 2. Research architecture

One foundational contradiction, two independently evolving spaces, three composable core algorithms, one growing method-learning loop, and two open research relay directions organize this repository.

```mermaid
flowchart TD
    R[Rational optimality] --> M[Qualified perspective mapping]
    S[MTE adoptability] --> M
    M --> C[Two-Ways CCC and directional residuals]
    C --> A[ALG-001 DRDSA]
    C --> B[ALG-002 PSA]
    B --> D[ALG-003 UA-AND]
    D --> U[UGDT and per-node intelligence]
    A --> Q[Qualified intervention]
    U --> Q
    Q --> V[Independent verification]
    V --> L[GAML]
    L --> R
    L --> S
    L --> M
    L --> E[MBA and management research]
    L --> F[AI engineering and BUSI research]
```

The diagram describes composable responsibilities, not a mandatory execution order or a validated autonomous system.

## 3. Dual-space representation

| Space | Candidate representation | Responsibility |
|---|---|---|
| Rational Space (RS) | Objectives, knowledge, methods, perspectives, evidence, constraints, evaluation | Express and revise what is desirable and why |
| Selection Space (SS) | Acceptance, capabilities, resources, thresholds, dependencies, governance, history | Express and revise what is presently feasible and acceptable |

Both spaces can evolve independently. Neither is inherently superior, and either may contain incomplete or mistaken knowledge. Each Brain Unit may possess both spaces. Comparison requires a qualified perspective mapping, including semantic, metric, granularity, contextual, evidential and governance compatibility.

For finite-set projections X and Y restricted to a qualified universe with known membership, define:

- Commonality (CCC): C = X ∩ Y.
- RS-originating residual: R_RS = X ∖ Y.
- SS-originating residual: R_SS = Y ∖ X.

These are directional set residuals, not causal explanations. Positive commonality is distinct from alignment by mutual absence. Whether a surplus constitutes misalignment depends on the comparison contract. Unknown and not-applicable states must not be silently classified as aligned or unaligned.

See [dual-space representation](specs/SPEC-001-Dual-Space-Representation.md), [mapping qualification](specs/SPEC-002-Perspective-Mapping-and-Qualification.md), and [CCC and residual representation](specs/SPEC-003-CCC-and-Dual-Residual-Representation.md).

## 4. Active intervention and MTE qualification

| Family | Responsibility |
|---|---|
| RSI — Rational Space Intervention | Revise objectives, assumptions, methods or evidence |
| SSI — Selection Space Intervention | Improve feasible capabilities, resources or coordination |
| CST — Cross-Space Translation | Improve qualified interpretation and mapping |
| ISG — Intermediate Structure Generation | Create viable intermediate states and transition paths |

Residual origin does not determine intervention direction. Diagnose before dispatch. A candidate intervention must pass applicable mandatory qualification gates before execution-oriented scoring; FAIL and UNKNOWN cannot be compensated by a high utility score. Qualification does not itself confer execution authority. Generation, execution and independent verification remain distinct responsibilities.

MTE can enable entry through a viable intermediate state rather than a direct jump to an infeasible target. It must not be used to bypass safety, consent, legal or other mandatory constraints. Threshold debt records deferred or transferred burdens; evolutionary freedom concerns viable alternatives, reversibility, portability, exit and independent exploration.

## 5. Three composable core algorithms

| ID | Algorithm | Core responsibility |
|---|---|---|
| ALG-001 | Dual-Residual Driven Space Alignment (DRDSA) | Localize residuals, diagnose causes, generate and qualify interventions, verify changes and learn |
| ALG-002 | Pairwise Space Alignment (PSA) | Organize persistent Pairwise Alignment Records (PARs), Pairwise Alignment Groups (PAGs), versions and dependencies |
| ALG-003 | Unaligned AND (UA-AND) | Discover confirmed common unaligned residuals across qualified, nonempty groups |

Read the anchor papers: [DRDSA](papers/RIMTE-011-Dual-Residual-Driven-Space-Alignment.md), [PSA](papers/RIMTE-013-Pairwise-Space-Alignment.md), and [UA-AND](papers/RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md).

### Group differential organization

Under a fixed qualified group comparison contract and pinned snapshots, let U_i be the confirmed unaligned residual set of member i. For a nonempty group G, C(G) = intersection of U_i over i in G. For a nonempty subgroup H of G, C(G) is a subset of C(H). The edge-relative differential D(H|G) = C(H) ∖ C(G) reconstructs C(H) when united with C(G).

This conditional mathematical property motivates the Unaligned Group Differential Tree (UGDT). Overlapping groups may require a directed acyclic graph rather than a single tree. The structure organizes evidence and methods, not authority. Exhaustive subgroup enumeration grows exponentially; bounded candidate search is an open engineering responsibility.

### A minimal synthetic example

| Qualified predicate | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

U = confirmed unaligned; A = confirmed aligned; ? = unknown.

The full group shares the compute residual. Subgroup AC additionally shares the interface residual; subgroup BD additionally shares the evidence-control residual. Unknown interface status for D is not evidence of a residual.

Shared residual, shared cause, shared method and shared execution feasibility are four distinct objects. For example, two members with demands 6 and 5 can each qualify against capacity 10, yet their concurrent execution fails by 1. Shared learning can remain useful even when shared execution is blocked.

## 6. Growing Alignment Method Learning (GAML)

GAML proposes three recursively connected learning responsibilities: learning to align, learning to intervene, and learning to learn alignment methods. Mapping, localization, diagnosis, intervention, qualification, transition paths, group organization and learning control are candidate method families.

Methods are versioned assets with applicability envelopes, execution and verification contracts, provenance, counterexamples and governance boundaries. Weak inheritance permits adaptation, not automatic transfer of evidence or authority. Offline abstraction and online dispatch should be compared using complete lifecycle costs. Per-node intelligence can grow locally, abstract upward and transfer laterally under independent qualification.

The research objective is verified growth in method capability, not merely an increasing number of stored methods or a decreasing alignment distance.

## 7. Management intelligence and intelligent societies

RIMTE-SI distinguishes **AI for Management** from **Management Intelligence as AI**. The former assists current tasks; the latter investigates how management knowledge can become qualified, reusable and evolving method assets. Both can coexist.

The candidate educational progression runs from narrative cases through structural expression, method proposals, operational qualification and independent verification to growing Management Method Assets. MBA researchers contribute domain knowledge, perspectives, constraints and outcome evaluation; AI engineers contribute representations, algorithms, learning structures and verification infrastructure.

Applications include strategy, product-market fit, organizational change, operations, capital allocation, negotiation and innovation. Human autonomy, privacy, consent and legitimate disagreement remain essential; the framework does not authorize manipulation or automated high-stakes decisions.

### Relationship to adjacent SI research

- **DSMEI — Dual-System Mountain-Echo Intelligence:** cross-system Calling–Echoing–Grouping, perspective translation and independent system growth.
- **BUSI — Brain Unit Society Intelligence:** progressive handshaking, autonomous cooperation, structural contracts, collective learning and growing organizations.
- **RIMTE-SI:** qualified alignment, residual-driven intervention, collective feasibility and learning the methods of co-evolution.

Together these research projects propose complementary responsibilities for interaction, organization and alignment in intelligent societies. Their integrated operational effectiveness remains to be tested.

## 8. Reading paths

| Reader | Recommended entry |
|---|---|
| New researcher | [Foundational paper](papers/RIMTE-001-Rational-Irrationality-and-MTE-Selection.md) and [high-water marks](research/RESEARCH-HIGH-WATER-MARKS.md) |
| Algorithm engineer | [Implementation guide](implementation/README.md) and [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |
| Experimental researcher | [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [hypotheses](research/TESTABLE-HYPOTHESES.md), [baselines](research/BASELINES-AND-RELATED-WORK.md), [metrics](research/BENCHMARK-AND-EVALUATION-METRICS.md) |
| MBA student | [Management paper](papers/RIMTE-021-Structural-Intelligence-for-MBA-and-Management.md) and [joint challenges](relay/RELAY-CHALLENGES-FOR-MBA-AND-AI-ENGINEERS.md) |
| Research contributor | [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md) and [relay guide](relay/README.md) |

## 9. Quick start: a dependency-free reference calculation

Run with Python 3. This is an illustrative finite-set calculation, not the full implementation.

```python
from itertools import combinations

rows = {
    'A': {'compute': 'U', 'interface': 'U', 'evidence': 'A'},
    'B': {'compute': 'U', 'interface': 'A', 'evidence': 'U'},
    'C': {'compute': 'U', 'interface': 'U', 'evidence': 'A'},
    'D': {'compute': 'U', 'interface': '?', 'evidence': 'U'},
}

def common(group):
    if not group or len(set(group)) != len(group):
        raise ValueError('Expected a nonempty group of distinct members')
    return set.intersection(*[
        {k for k, v in rows[i].items() if v == 'U'} for i in group
    ])

assert common('ABCD') == {'compute'}
assert common('AC') == {'compute', 'interface'}
assert common('BD') == {'compute', 'evidence'}
assert common('AD') == {'compute'}
for n in range(1, 5):
    for g in combinations(rows, n):
        for m in range(1, n + 1):
            for h in combinations(g, m):
                assert common(g) <= common(h)
                assert common(g) | (common(h) - common(g)) == common(h)
assert max(0, 6 + 5 - 10) == 1
print('Reference assertions passed.')
```

Continue with [EX-001](examples/EX-001-Minimal-Dual-Space-Alignment-Lab.md), [EX-002](examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md), and [EX-004](examples/EX-004-Unaligned-AND-and-Shared-Method-Lab.md).

## 10. Validation and comparative research

The proposed MVP progresses from E0 dual-space representation through E1 DRDSA, E2 PSA, E3 UA-AND, E4 UGDT and per-node intelligence, E5 GAML, and E6 temporal and society intelligence.

The G0–G4 comparative ladder consists of global re-optimization, independent pairwise matching, DRDSA, PSA plus UA-AND, and GAML. Compare competent implementations under equivalent information, constraints and outcome requirements. Measure alignment quality, computational economy, intervention economy, method reuse, collective feasibility, evolutionary freedom and learning efficiency. Include mapping, indexing, learning, coordination, verification and recovery costs. Small stable problems may favor direct computation.

Formal properties are conditional mathematical results. Synthetic laboratories clarify mechanisms and counterexamples; they do not establish real-world causal effects. Comparative performance, educational benefits, autonomous learning and longitudinal society evolution remain open research hypotheses. See [guiding principles](research/GUIDING-RESEARCH-PRINCIPLES.md).

## 11. Repository organization

| Directory | Planned contents for v0.1.0 |
|---|---|
| `papers/` | 24 research papers |
| `specs/` | 12 candidate engineering specifications |
| `examples/` | 12 reference laboratories and management cases |
| `extensions/` | 8 research extensions |
| `registry/` | 6 concept, object, algorithm, method and relay registry files |
| `research/` | 8 research governance and validation documents |
| `discussions/` | 4 retrospective research discussions |
| `figures/` | 16 planned research figures |
| `implementation/` | Engineering entry guide |
| `relay/` | 2 research relay guides |
| Root | 14 planned overview and release texts, plus license and overview PDF |

This is the intended release inventory, not an assertion that all files or illustrations have already been published. Figure production and release verification are separate tasks.

## 12. Open research invitation

Contributions may address a single residual, counterexample, mapping method, benchmark, management case or implementation module. No agreement with the entire framework is required. Provide a pinned research starting point, explicit assumptions, reproducible evidence, negative results, limitations and a next research question. Respect data permissions and independent participant autonomy.

See [research relay challenges](relay/RELAY-CHALLENGES-FOR-MBA-AND-AI-ENGINEERS.md) and [research relay registry](registry/RESEARCH-RELAY-REGISTRY.md).

## 13. Citation, release and license

Repository: `Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies`.

Use the final `CITATION.cff` and archived release metadata when available. No DOI is asserted before registration. The repository's final LICENSE governs reuse; this README does not independently grant or restrict rights. Verify release links, figure availability, metadata and license before publication.

**Human Author and Research Lead:** Sizhe Tan  
**AI Research Collaborator (acknowledged):** GPT-Obot (ChatGPT, OpenAI)

**Version:** v0.1.0 (conceptual research collection)  
**License:** Apache-2.0

**DOI:** TBD

---

## DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Research high-water marks are starting platforms, not finish lines.** Preserve verified intelligence, expose unresolved residuals, and enable the next generation of independent research.
