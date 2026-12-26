# Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)

**From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence**

**Version:** v0.1.0 — initial research release, prepared for publication  
**Research family:** Structural Intelligence (SI)  
**License:** [Apache-2.0](LICENSE)  
**Status:** Research framework, candidate specifications and synthetic reference laboratories; integrated implementation, comparative performance and real-world effectiveness remain open research questions.  
**Human Author and Research Lead:** Sizhe Tan · **AI Research Collaborator:** GPT-Obot (ChatGPT, OpenAI)

[Abstract](ABSTRACT.md) · [Executive Summary](EXECUTIVE-SUMMARY.md) · [Quickstart](QUICKSTART.md) · [Research Compass](RESEARCH-COMPASS.md) · [Glossary](GLOSSARY.md) · [Figure Index](FIGURE-INDEX.md) · [ResearchGate Overview (PDF)](RIMTE-SI-v0.1.0-ResearchGate-Overview.pdf)

![RIMTE-SI: qualified dual-space comparison, composable alignment algorithms, active intervention, verification and growing method intelligence](figures/Fig-001-RIMTE-SI-Overview.png)

*Figure 1. Proposed research architecture. The arrows describe candidate computational responsibilities and conditional learning paths, not a demonstrated autonomous system.*

## 1. Research motivation

A solution may be rationally preferable yet impossible to adopt. A less desirable solution may enter an evolving society because it satisfies the current acceptance, resource, capability, and coordination thresholds. Individually reasonable decisions can produce collectively undesirable outcomes; conversely, apparent collective irrationality may reveal missing local knowledge or an incomplete objective.

RIMTE-SI investigates the hypothesis that **Minimal Threshold Evolution (MTE) selection often precedes optimal selection** in heterogeneous intelligent societies. This is a conditional research hypothesis, not a universal law of biological or social evolution. MTE is distinct from Method Evolution and Transfer (MET).

The central question is not simply why societies depart from rational optima. It is how intelligent systems can express the gap, localize its causes, generate qualified interventions, and learn methods that enable rationality and feasibility to grow together.

> Do not require reality to submit to rationality, nor rationality to surrender to reality. Learn the methods by which both can grow together.

The term rational irrationality is used here in a structural research sense; it is not a claim that the established economic literature on rational irrationality is equivalent to this framework.

## 2. Research architecture

One foundational distinction (rational optimality versus practical adoptability), two independently evolving spaces, three composable core algorithms, one growing method-learning architecture, and two open research relay directions organize this repository. The point is not to make rationality submit to present feasibility, but to learn qualified paths by which both can grow.

The following compact map complements Figure 1. Each participant retains its own evolving spaces, comparison contracts and governance boundaries.

```mermaid
flowchart TD
    R["Versioned Rational Space(s)"] --> M["Qualify cross-space perspective mapping"]
    S["Versioned Selection Space(s)"] --> M
    M --> C["Two-Ways CCC and directional residuals"]
    M -.->|unqualified or unknown| X["Clarify, revise, defer or stop"]
    C --> A["ALG-001 DRDSA: local residuals"]
    C --> B["ALG-002 PSA: versioned PARs and PAGs"]
    B --> D["ALG-003 UA-AND: confirmed shared residuals"]
    D --> U["UGDT and per-node intelligence"]
    A --> J["Diagnose causes; generate or adapt candidate methods"]
    U --> J
    J --> Q{"Applicable mandatory MTE gates"}
    Q -->|PASS| T["Score eligible options"]
    Q -->|FAIL or UNKNOWN| X
    T --> P{"Separate execution authorization"}
    P -->|Granted| E["Authorized bounded execution"]
    P -->|Not granted| X
    E --> V["Independent outcome verification"]
    V --> L["GAML: versioned methods and counterexamples"]
    X -.->|permitted diagnostic evidence| L
    L -.->|qualified learning| R
    L -.->|qualified learning| S
    L -.->|mapping refinement| M
    L --> K["MBA / Management Science relay"]
    L --> I["SI / AI Engineering relay"]
    K -.->|cases and outcome evidence| L
    I -.->|tests and method assets| L
```

The algorithms are composable, rather than a mandatory global pipeline. UA-AND discovers residual commonality; it does not establish a shared cause, a qualified method, a coalition, or a feasible joint solution. Each needs its own evidence. An unknown gate may motivate a separately qualified and authorized probe, not unqualified execution. Verification records successes and failures; learning is not guaranteed to reduce residuals monotonically.

See the [core algorithms](registry/ALGORITHM-REGISTRY.md), [implementation guide](implementation/README.md), and [research roadmap](research/MVP-VALIDATION-ROADMAP.md).

## 3. Dual-space representation

| Space | Candidate representation | Responsibility |
|---|---|---|
| Rational Space (RS) | Objectives, knowledge, methods, perspectives, evidence, constraints, evaluation | Express and revise what is desirable and why |
| Selection Space (SS) | Acceptance, capabilities, resources, thresholds, dependencies, governance, history | Express and revise what is presently feasible and acceptable |

Both spaces can evolve independently. Neither is inherently superior, and either may contain incomplete or mistaken knowledge. Each Brain Unit may possess both spaces. Comparison requires a qualified perspective mapping, including semantic, metric, granularity, contextual, evidential and governance compatibility.

For finite-set projections X and Y restricted to a qualified comparison universe K with known membership on both sides, define:

- Commonality (CCC): C = X ∩ Y.
- RS-originating residual: R_RS = X ∖ Y.
- SS-originating residual: R_SS = Y ∖ X.
- Mutual absence: N = K ∖ (X ∪ Y), distinct from positive CCC.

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

MTE can enable entry through a viable intermediate state rather than a direct jump to an infeasible target. It must not be used to bypass safety, consent, legal or other mandatory constraints. Minimal threshold entry is not global optimality, minimal intervention distance or proof of long-term viability.

Threshold debt records deferred obligations and transferred burdens, not permission to ignore mandatory gates. Transferring a burden is not necessarily repaying it. Evolutionary freedom concerns qualified alternative paths, reversibility, portability, exit and independent exploration.

See [intervention contracts](specs/SPEC-005-Intervention-Method-and-Execution-Contract.md), [MTE qualification and scoring](specs/SPEC-006-MTE-Qualification-and-Intervention-Scoring.md), and [threshold debt and evolutionary freedom](papers/RIMTE-020-Threshold-Debt-Lock-In-and-Evolutionary-Freedom.md).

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

The full group shares the compute residual. Subgroup AC additionally shares the interface residual; subgroup BD additionally shares the evidence-control residual. Unknown interface status for D is neither confirmed alignment nor confirmed unalignment. This matrix is a synthetic reference fixture, not an observed enterprise.

Shared residual, shared cause, shared method and shared execution feasibility are four distinct qualification responsibilities. A and C may lack certified capacity, B may lack certification rather than hardware, and D's cause may remain unknown. Even if A and C separately satisfy a capacity-10 check with demands 6 and 5, concurrent demand is 11, so the joint check fails by 1. Shared learning can remain useful even when shared execution is blocked.

Use [EX-004](examples/EX-004-Unaligned-AND-and-Shared-Method-Lab.md) for a small falsification laboratory and [SPEC-009](specs/SPEC-009-Unaligned-AND-Operator.md) for the operator contract.

## 6. Growing Alignment Method Learning (GAML)

GAML proposes three recursively connected learning responsibilities: learning to align, learning to intervene, and learning to learn alignment methods. Mapping, localization, diagnosis, intervention, qualification, transition paths, group organization and learning control are candidate method families.

Methods are versioned assets with applicability envelopes, execution and verification contracts, provenance, counterexamples and governance boundaries. Weak inheritance permits adaptation, not automatic transfer of evidence or authority. Offline abstraction and online dispatch should be compared using complete lifecycle costs. Per-node intelligence can grow locally, abstract upward and transfer laterally under independent qualification.

The growing dual-space architecture retains five evolving objects: RS, SS, qualified CCC, mapping intelligence and intervention method intelligence. A mapping improvement can reveal an existing commonality without transforming either underlying space. Record discovery, mapping improvement, substantive growth, qualification change, retirement and scope change separately.

The research objective is verified growth in method capability, not merely an increasing number of stored methods or a decreasing alignment distance. Rejected intervention proposals, failed transfer, rising residuals and preserved alternatives can carry valuable intelligence.

See [growing dual-space intelligence](papers/RIMTE-010-From-Space-Alignment-to-Growing-Dual-Space-Intelligence.md), [GAML](papers/RIMTE-019-Growing-Alignment-Method-Learning.md) and [learning-loop specification](specs/SPEC-012-Growing-Alignment-Learning-Loop.md).

## 7. Management intelligence and intelligent societies

RIMTE-SI distinguishes **AI for Management** from **Management Intelligence as AI**. The former assists current tasks; the latter investigates how management knowledge can become qualified, reusable and evolving method assets. Both can coexist.

The candidate educational progression comprises six recursive research responsibilities (not an inevitable maturation sequence): K0 narrative knowledge, K1 structural expression, K2 method proposal, K3 operational qualification, K4 independent verification, and K5 growing Management Method Asset (MMA). The suggested teaching pattern is **Story + Rules + Algorithm + Verification + Relay Questions**. MBA researchers contribute domain knowledge, perspectives, constraints and outcome evaluation; AI engineers contribute representations, algorithms, learning structures and verification infrastructure.

See [management intelligence](papers/RIMTE-021-Structural-Intelligence-for-MBA-and-Management.md), [AI-native management knowledge](papers/RIMTE-022-From-Management-Knowledge-to-AI-Native-Intelligence.md), and the [cross-cohort case laboratory](examples/EX-012-From-MBA-Case-to-Self-Evolving-AI-System.md).

Application domains include strategy, marketing and product-market fit, human resources, organizational change, supply chains and operations, capital allocation, negotiation, and innovation. Human autonomy, privacy, consent and legitimate disagreement remain essential; the framework does not authorize manipulation or automated high-stakes decisions.

### Relationship to adjacent SI research

| Research program | Complementary research responsibility |
|---|---|
| [DSMEI — Dual-System Mountain-Echo Intelligence](https://github.com/sizhet/Dual-System-Mountain-Echo-Intelligence) | Cross-system Calling–Echoing–Grouping; calling drivers, caller-side perspective translation and independent growth |
| [BUSI — Brain Unit Society Intelligence](https://github.com/sizhet/Brain-Unit-Society-Intelligence) | Autonomous social cooperation; progressive handshaking, negotiation, structural contracts, collective learning and growing organizations |
| RIMTE-SI — this repository | Qualified alignment, dual-residual driven active intervention, collective feasibility and learning methods of co-evolution |

Each Brain Unit may have both RS and SS, along with its own Digital Handshaking Profile (DHP), disclosure permissions, objectives and governance. The caller bears the initial responsibility for mapping a request into the responder's advertised perspectives; the responder may correct, refuse or negotiate. A PAG organizes qualified records for analysis. A voluntary coalition requires independent willingness and joint feasibility qualification; a structural contract establishes authorized commitments. A durable organization requires further evidence of continuing purpose, resources, governance and exit conditions.

Together these research projects propose complementary responsibilities for interaction, organization and alignment in intelligent societies. Their integrated operational effectiveness remains to be tested. Shared intelligence does not entail shared authority.

![DSMEI, BUSI and RIMTE-SI integration, voluntary cooperation and two open research relays](figures/Fig-016-BUSI-Integration-and-Open-Research-Relay.png)

*Figure 16. Proposed complementary research interfaces and open relay, not a claim of completed system interoperability.*

See [RIMTE-023](papers/RIMTE-023-Brain-Unit-Societies-and-Growing-Organization-Intelligence.md) and [RIMTE-024](papers/RIMTE-024-Comparative-Advantages-Open-Residuals-and-Research-Relay.md).

## 8. Reading paths

| Reader | Recommended starting point |
|---|---|
| General reader | [Abstract](ABSTRACT.md), [Executive Summary](EXECUTIVE-SUMMARY.md), [ResearchGate overview](RIMTE-SI-v0.1.0-ResearchGate-Overview.pdf) |
| New researcher | [Foundational paper](papers/RIMTE-001-Rational-Irrationality-and-MTE-Selection.md), [Research Compass](RESEARCH-COMPASS.md), [high-water marks](research/RESEARCH-HIGH-WATER-MARKS.md) |
| Algorithm engineer | [Quickstart](QUICKSTART.md), [implementation guide](implementation/README.md), [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |
| Experimental researcher | [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [hypotheses](research/TESTABLE-HYPOTHESES.md), [baselines](research/BASELINES-AND-RELATED-WORK.md), [metrics](research/BENCHMARK-AND-EVALUATION-METRICS.md) |
| MBA student / teacher | [Management paper](papers/RIMTE-021-Structural-Intelligence-for-MBA-and-Management.md), [case-to-intelligence laboratory](examples/EX-012-From-MBA-Case-to-Self-Evolving-AI-System.md), [joint challenges](relay/RELAY-CHALLENGES-FOR-MBA-AND-AI-ENGINEERS.md) |
| BUSI / multi-agent researcher | [Brain Unit society paper](papers/RIMTE-023-Brain-Unit-Societies-and-Growing-Organization-Intelligence.md), [shared residuals lab](examples/EX-011-Brain-Unit-Society-and-Shared-Residuals.md) |
| Research contributor | [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md), [relay guide](relay/README.md), [future directions](FUTURE-DIRECTIONS.md) |
| Terminology and structural objects | [Glossary](GLOSSARY.md), [core concept registry](registry/CORE-CONCEPT-REGISTRY.md), [structural object registry](registry/STRUCTURAL-OBJECT-REGISTRY.md), [machine-readable registry](registry/rimte-si-registry.json) |
| Visual learner | [Figure Index](FIGURE-INDEX.md): Figs 001–005 (foundation), 006–011 (algorithms), 012–013 (growth), 014–016 (applications and relay) |

For research history and publication status, see [Authors' Reflection](AUTHORS-REFLECTION.md) and [Changelog](CHANGELOG.md).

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

Expected output: `Reference assertions passed.` The assertions test strict commonality, subgroup monotonicity, differential reconstruction and a joint resource conflict for this finite synthetic fixture, not the accuracy of a causal diagnosis or a production system.

Continue with [EX-001](examples/EX-001-Minimal-Dual-Space-Alignment-Lab.md), [EX-002](examples/EX-002-Active-Intervention-and-MTE-Path-Lab.md), and [EX-004](examples/EX-004-Unaligned-AND-and-Shared-Method-Lab.md).

## 10. Validation and comparative research

The proposed MVP progresses through independent acceptance milestones:

| Stage | Candidate validation milestone |
|---|---|
| E0 | Typed dual-space representation, explicit epistemic states and comparison contracts |
| E1 | DRDSA kernel and independently verified synthetic transitions |
| E2 | Persistent PAR store and dependency invalidation |
| E3 | Strict UA-AND and bounded subgroup search, compared with a small-instance oracle |
| E4 | UGDT reconstruction and per-node method references |
| E5 | GAML registry, held-out transfer experiments and full cost accounting |
| E6 | Temporal debt, evolutionary freedom and collective feasibility extensions |

The G0–G4 comparative ladder consists of competent global re-optimization, independent pairwise matching, DRDSA, PSA plus UA-AND (with DRDSA), and GAML. Compare competent implementations under equivalent information, constraints, budgets and outcome requirements. Measure alignment quality on a fixed qualified comparison universe, computational and intervention economy, verified reuse and negative transfer, joint feasibility, debt and recovery costs, evolutionary freedom and learning efficiency. Include mapping, indexing, learning, coordination, verification and recovery costs. Small stable problems may favor direct computation.

Formal properties are conditional mathematical results. Synthetic laboratories clarify mechanisms and counterexamples; they do not establish real-world causal effects. Comparative performance, educational benefits, autonomous learning and longitudinal society evolution remain open research hypotheses. See [guiding principles](research/GUIDING-RESEARCH-PRINCIPLES.md) and [benchmark and evaluation metrics](research/BENCHMARK-AND-EVALUATION-METRICS.md).

### Pre-release review record (2026-12-26)

These results refer to the reviewed ZIP and separately regenerated candidate assets, not a final tagged repository or integrated benchmark.

- **Reference computations:** 38/38 standalone Python blocks in the reviewed ZIP executed successfully with Python 3.12.16, including all twelve example laboratories. The original snapshot had 515 relative Markdown link occurrences outside fenced code with no missing targets. This does not establish integrated software correctness.
- **Registry:** the corrected JSON retains 242 primary records, 82 supplementary rows and 17 semantic relationships; SHA-256 provenance is reconciled for all five authoritative Markdown registry sources in the review snapshot. Reverify after any later source change.
- **Figures:** all sixteen candidate PNG revisions were produced under canonical filenames and individually checked for readability. Each is 1920 × 1350 pixels and below 300 KB; the complete revised set is approximately 2.08 MB. The new figures replace semantic errors and distinguish discovery, qualification, authority, execution and verification.
- **Metadata and overview:** regenerated citation and Zenodo metadata, and a ResearchGate overview with independently typeset schematics and an explicit evidence-status statement.

The final assembled tree, Git tag, archive metadata, reference checks and DOI still require publication-stage verification. No completed benchmark or enterprise deployment is claimed.

## 11. Repository organization

| Directory / asset family | Contents | Count |
|---|---|---:|
| `papers/` | RIMTE-001–024 | 24 |
| `specs/` | SPEC-001–012 candidate engineering specifications | 12 |
| `examples/` | EX-001–012 reference laboratories and management cases | 12 |
| `extensions/` | EXT-001–008 open research extensions | 8 |
| `registry/` | Five authoritative Markdown registries and one generated JSON registry | 6 |
| `research/` (core) | Research governance, claims, hypotheses, baselines, roadmap, metrics, open residuals and high-water marks | 8 |
| `discussions/` | DISC-001–004 retrospective research discussions | 4 |
| `implementation/` | Engineering entry guide | 1 |
| `relay/` | Relay entry and challenges for MBA and AI engineers | 2 |
| Root core texts | Nine overview / navigation / reflection documents, changelog, citation and Zenodo metadata | 12 |
| **Core text and metadata assets** | **Directory-level core assets plus root core texts** | **89** |
| `figures/` | Sixteen research figures | 16 |
| Root publication assets | License and ResearchGate overview PDF | 2 |
| Other tracked supporting files | Git ignore and two DBM-SI series navigation assets | 3 |
| **Total files in reviewed ZIP** | **Excludes directory entries** | **110** |

This inventory describes the reviewed source ZIP (2026-12-26), not an assertion that the final GitHub tag or Zenodo archival snapshot has already been published. The proposed replacement files preserve the same source-tree paths and counts, with the Zenodo metadata placed as `.zenodo.json` in the repository root.

GitHub release notes and the ResearchGate description are planned publication-side assets, separate from the reviewed source tree. If tracked in the repository instead, two additional root texts bring the core asset count to 91 and the total to 112, assuming no other additions. Confirm the final count when assembling the release.

Consult the [Figure Index](FIGURE-INDEX.md), [Changelog](CHANGELOG.md) and [ResearchGate overview](RIMTE-SI-v0.1.0-ResearchGate-Overview.pdf) for related release information.

## 12. Open research invitation

Contributions may address a single residual, counterexample, mapping method, benchmark, management case or implementation module. No agreement with the entire framework is required. Provide a pinned research starting point, explicit assumptions, reproducible evidence, negative results, limitations and a next research question. Respect data permissions and independent participant autonomy.

Two complementary open relays welcome independent contributions:

- **MBA / Management Science:** ground cases in stakeholder perspectives, constraints, operational practices and outcome evidence; turn usable knowledge into locally qualified Management Method Assets. A baseline management approach, alternative diagnosis, verification procedure and failure scenario are essential to a meaningful case.
- **SI / AI Engineering:** implement small deterministic kernels first, test finite-set contracts, counterexamples, dependency invalidation and transfer boundaries; compare with competent baselines and publish reproducible evidence. LLMs, ANN and Transformer components may later be introduced and tested independently.

A joint relay can itself investigate BUSI: independently evolving teams share qualified knowledge and methods without sharing authority, preserving the freedom to refuse, revise, exit or take an alternative path. A counterexample or a simpler competing method is a valuable contribution.

See [research relay challenges](relay/RELAY-CHALLENGES-FOR-MBA-AND-AI-ENGINEERS.md), [research relay registry](registry/RESEARCH-RELAY-REGISTRY.md) and [open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md).

## 13. Citation, release and license

**Human Author and Research Lead:** Sizhe Tan  
**AI Research Collaborator:** GPT-Obot (ChatGPT, OpenAI)  
**Version:** v0.1.0  
**License:** [Apache-2.0](LICENSE)  
**DOI:** Pending registration — use the version-specific DOI after archival publication.

**Repository:** [Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies](https://github.com/sizhet/Rational-Irrationality-and-MTE-Selection-in-Intelligent-Societies)

Suggested citation before registration:

> Tan, Sizhe; GPT-Obot (ChatGPT, OpenAI; AI Research Collaborator). *Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI): From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence*. Version 0.1.0. Structural Intelligence research repository.

GPT-Obot's credit acknowledges non-human collaborative contributions to conceptual development, structural synthesis, text and specification drafting, reference examples, diagrams and research review. It is not an institutional authorship claim by OpenAI. Human responsibility for research, verification and publication remains with Sizhe Tan.

Use [CITATION.cff](CITATION.cff) and the [Zenodo metadata](.zenodo.json) for versioned citation and archival description, subject to final platform metadata acceptance. This release is a conceptual research and engineering-specification collection with synthetic examples, not a mature installed software package. The actual publication date, release tag and version-specific DOI must be confirmed after publication. Cite the archived release rather than an evolving branch where reproducibility matters.

The repository's LICENSE governs reuse. See the [Changelog](CHANGELOG.md) for version history.

---

## DBM-SI Series Navigation

See the [DBM-SI Series of GitHub Repositories](research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md) for the broader research lineage and related Structural Intelligence projects.

---

**Research high-water marks are starting platforms, not finish lines.** Preserve verified intelligence, expose unresolved residuals, and enable the next generation of independent research.
