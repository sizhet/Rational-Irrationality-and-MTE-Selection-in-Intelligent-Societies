# Research High-Water Marks

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
*From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence*  
Version: v0.1.0 | Research synthesis | 2026-12-26

## 1. Purpose and evidence boundary

This document preserves the highest conceptual and engineering water marks reached by the initial RIMTE-SI research cycle. A high-water mark is a recoverable research insight, not a claim of empirical superiority, historical priority, or completed implementation. Its purpose is to prevent subsequent research from repeatedly rediscovering the same distinctions while leaving every substantive hypothesis open to revision.

MTE means **Minimal Threshold Evolution**, not MET (Method Evolution and Transfer). MTE concerns viable evolutionary entry and continuation; MET concerns the evolution and transfer of methods. Their interaction is a research opportunity rather than an identity.

The twelve HWM identifiers below preserve the synthesis established in RIMTE-024. Each records a contribution, its operational consequence, its evidence boundary, and a next research step. Formal results are conditional on their stated contracts. Synthetic examples are not observations of actual societies.

## 2. The foundational contradiction

An intelligent society need not select the option that appears optimal to a particular rational evaluator. Its members possess heterogeneous knowledge, capabilities, incentives, resources, time horizons and constraints. A collectively executable choice may therefore differ from a proposed rational optimum. Conversely, local acceptance may reveal relevant knowledge missing from the evaluator's model.

The research question is not how to compel acceptance of an allegedly superior solution. It is how to represent the difference, discover its causes, and learn authorized interventions that improve both rational understanding and feasible choice.

> Do not require reality to submit to rationality, nor rationality to surrender to reality. Learn the methods by which both can grow together.

## 3. Twelve preserved high-water marks

### HWM-01 — Separation of optimality and adoptability

**Insight.** Rational evaluation and evolutionary entry are distinct computational responsibilities. A high-scoring candidate may fail a mandatory resource, authority, capability or cooperation threshold. A readily adoptable candidate may have weak evidence or unacceptable long-term consequences.

**Engineering consequence.** Maintain a candidate method space M and a qualified feasible subset F(s) for state s. Under a fixed objective Q, compare the optimum over M with the optimum over F(s), provided the respective optima exist. Qualification precedes execution-oriented scoring. An empty feasible set is a research or planning residual, not permission to bypass constraints.

**Evidence boundary.** The distinction is definitional; the proposition that MTE selection frequently precedes optimal selection in actual societies is empirical and remains open. Acceptance is not legitimacy, and coercion is not consent.

**Next step.** Compare direct optimization, constrained optimization and staged intervention on matched cases with changing thresholds. See RIMTE-003 and RIMTE-004.

### HWM-02 — Independently evolving rational and selection spaces

**Insight.** Rational Space (RS) and Selection Space (SS) are independently evolving representations, not fixed social classes. Every autonomous Brain Unit may maintain both.

**Engineering consequence.** A candidate representation is RS=(O,K,M,P,E,C,V), covering objectives, knowledge, methods, perspectives, evidence, constraints and evaluation. SS=(A,B,R,T,D,G,H) covers acceptance, capabilities, resources, thresholds, dependencies, governance and history. These are extensible logical responsibilities, not a mandatory universal schema.

**Evidence boundary.** This is an architectural proposal. The adequacy of these representations across domains remains untested.

**Next step.** Implement versioned snapshots and explicit provenance in E0. Test whether omitted local constraints can be incorporated without confusing scope change with substantive alignment. See RIMTE-006 and SPEC-001.

### HWM-03 — Qualified mapping before comparison

**Insight.** Cross-space comparison requires a qualified perspective mapping. Identical labels do not guarantee identical meanings, and different labels do not necessarily imply different concepts.

**Engineering consequence.** Qualify semantic role, metric, granularity, context and time, evidence, and governance. Preserve mapping residuals separately from evidence and substantive residuals. Caller-side mapping can support autonomous cross-system interaction without requiring identical internal representations.

**Evidence boundary.** The qualification contract is proposed. Semantic accuracy, translation cost and cross-domain generalization require independent evaluation.

**Next step.** Construct adversarial mapping fixtures with aliases, incompatible units, stale evidence and withheld information. See RIMTE-007 and SPEC-002.

### HWM-04 — Two-Ways CCC and directional residuals

**Insight.** Commonality and the two directional residuals provide a structured starting point for intervention. The RS-originating residual may expose unrealized rational value; the SS-originating residual may expose missing rational knowledge or unsupported adoption.

**Engineering consequence.** For qualified finite-set projections X and Y on a common known universe K, define C=X∩Y, R_RS=X−Y and R_SS=Y−X. Mutual absence is K−(X∪Y). Preserve ALIGNED, UNALIGNED, UNKNOWN and NOT_APPLICABLE under the comparison contract. Positive commonality is not identical to alignment under every predicate.

**Evidence boundary.** The finite-set partition and reconstruction are mathematical properties. Their applicability depends on qualified mappings and known membership. Metric, uncertain and asymmetric comparisons require their own contracts.

**Next step.** Verify decomposition and incremental equivalence against independent full recomputation. See RIMTE-008 and SPEC-003.

### HWM-05 — Four families of active intervention

**Insight.** Alignment is not merely a passive matching operation. Residuals can call for rational revision, selection-space capability growth, translation, or generation of an intermediate structure.

**Engineering consequence.** Distinguish RSI (Rational Space Intervention), SSI (Selection Space Intervention), CST (Cross-Space Translation) and ISG (Intermediate Structure Generation). Residual direction does not determine intervention family. Localize plausible causes before selecting methods. Keep generation, execution and verification independently accountable.

**Evidence boundary.** The four-family taxonomy is a proposal. Intervention effectiveness, causal identification and completeness of the taxonomy remain open.

**Next step.** Compare cause-aware dispatch against direction-only dispatch, including counterexamples where revising RS is the appropriate action. See RIMTE-009 and RIMTE-012.

### HWM-06 — Three composable core algorithms

**Insight.** A local alignment problem can become a persistent multi-space organization problem and then a collective residual discovery problem.

| Algorithm | Responsibility | Primary output |
|---|---|---|
| ALG-001 DRDSA | Dual-Residual Driven Space Alignment | Qualified intervention candidates and verified transitions |
| ALG-002 PSA | Pairwise Space Alignment | Versioned Pairwise Alignment Records (PARs) |
| ALG-003 UA-AND | Unaligned AND | Qualified common residuals across a Pairwise Alignment Group (PAG) |

**Engineering consequence.** These algorithms compose through typed contracts, not a compulsory linear pipeline. A local DRDSA invocation may be sufficient; PSA can maintain records independently; UA-AND can call local diagnosis or group qualification after discovering commonality. Persistent records carry dependencies, evidence and intervention history.

**Evidence boundary.** The architecture is specified but not established as an integrated production system. Computational superiority is a hypothesis.

**Next step.** Implement E1–E3 with a full-recomputation oracle and explicit invalidation. See RIMTE-011, RIMTE-013–015 and SPEC-004, SPEC-007–009.

### HWM-07 — Strict Unaligned AND and subgroup monotonicity

**Insight.** Common confirmed unalignment is a computable collective object, provided every member is compared under a qualified canonical contract.

**Engineering consequence.** For a nonempty group G and fixed contract c, let U_i(c) be the confirmed unaligned residual keys of member i. Define C(G,c)=∩_{i∈G} U_i(c). For nonempty H⊆G, C(G,c)⊆C(H,c). Unknowns cannot be counted as confirmed residuals; unqualified members cannot be silently omitted.

**Evidence boundary.** Intersection and subgroup monotonicity are formal properties. They do not establish the usefulness of discovered groups or the scalability of unrestricted subgroup enumeration. Threshold and weighted variants do not automatically inherit strict-AND properties.

**Next step.** Test sparse postings, bounded group discovery and membership changes against exact enumeration on small instances. See RIMTE-015 and SPEC-009.

### HWM-08 — Unaligned Group Differential Trees

**Insight.** Collective commonality and subgroup-specific residuals can be organized as differential structures rather than repeatedly represented in full.

**Engineering consequence.** For H⊆G under a fixed contract and pinned snapshots, define D(H|G,c)=C(H,c)−C(G,c). Then C(H,c)=C(G,c)∪D(H|G,c). Root nodes preserve common residuals, subgroup nodes add differences, and leaves retain local intelligence. Overlapping groups may require a DAG with edge-relative differences.

**Evidence boundary.** Reconstruction is formal under the strict-AND assumptions. Storage economy, useful group selection and incremental maintenance advantages remain hypotheses. There are 2^n−1 nonempty subsets of n members; a tree representation does not eliminate that search space by itself.

**Next step.** Compare bounded group organizations with independent pairwise processing and full recomputation. See RIMTE-017–018 and SPEC-011.

### HWM-09 — Four distinct kinds of commonality

**Insight.** Shared residuals, shared causes, shared methods and shared execution feasibility are different objects. Their conflation is a major source of negative transfer and unsafe collective planning.

**Engineering consequence.** A Shared Residual Certificate can establish common confirmed unalignment. Cause hypotheses need member-specific evidence. A shared method requires local applicability qualification, and collective execution additionally requires joint resources, timing, dependencies, consent, authority and verification. Knowledge sharing may remain useful even when joint execution fails.

**Evidence boundary.** Logical non-implication can be demonstrated by counterexamples. The economic value of this separation in real organizations is not yet established.

**Next step.** Test heterogeneous causes and higher-order resource conflicts. See RIMTE-016, SPEC-010 and EXT-002.

### HWM-10 — Per-node and growing alignment method intelligence

**Insight.** The persistent product of alignment need not be only a corrected state. It can include a reusable, independently qualified method asset attached to a node, pair, group or cross-group structure.

**Engineering consequence.** Growing Alignment Method Learning (GAML) distinguishes learning to align, learning to intervene, and learning to learn alignment methods. Candidate method families cover mapping, localization, diagnosis, intervention, qualification, transition paths, group organization and learning control. Mother-child lineages support weak inheritance, adaptation, negative evidence and upward abstraction. Inherit intelligence, never automatic execution authority.

**Evidence boundary.** The learning architecture is proposed. A growing registry alone does not demonstrate learning. Held-out transfer, retention, negative-transfer rates and complete cost accounting are required.

**Next step.** Compare G4 with a frozen method library and independent discovery on held-out tasks. See RIMTE-018–019, SPEC-012 and EXT-005–008.

### HWM-11 — Threshold debt and evolutionary freedom

**Insight.** Crossing today's threshold may consume tomorrow's options. A locally viable step can create deferred costs, dependencies or lock-in. MTE entry and evolutionary freedom must therefore be evaluated together.

**Engineering consequence.** Track debt by compatible units and category: resource, technical, noncritical evidence, organizational, nonmandatory governance, dependency and externalized burden. Record additions, verified repayment and revaluation separately. Mandatory gates cannot be deferred as debt. Track feasible alternatives, reversibility, portability, exit, independent exploration and objective revision without collapsing them into a single unqualified score.

**Evidence boundary.** The debt model and freedom indicators are proposed. Their predictive validity and normative suitability require domain-specific study.

**Next step.** Compare short-horizon adoption with longitudinal staged paths under changing constraints. See RIMTE-010, RIMTE-020 and EXT-008.

### HWM-12 — MBA and Brain Unit Society research relays

**Insight.** Management knowledge can become AI-native method intelligence, while autonomous Brain Units can use shared residuals to discover opportunities for cooperation without surrendering their independence.

**Engineering consequence.** Distinguish AI for Management from Management Intelligence as AI. Transform cases into qualified Management Method Assets (MMAs) with applicability, adaptation, execution, verification, lineage and governance contracts. In BUSI, progressive handshaking, caller-side mapping and residual discovery can precede voluntary coalition formation and structural contracts. An alignment group is not a coalition; a coalition is not an organization; a differential tree is not an authority hierarchy.

**Evidence boundary.** Both educational transfer and growing organization intelligence are research hypotheses. No longitudinal learning advantage or autonomous society implementation is established by the initial corpus.

**Next step.** Conduct a joint MBA/AI relay with independent evaluation of successive cohorts and voluntary cross-unit cooperation. See RIMTE-021–023 and EX-012.

## 4. Integrated research architecture

The twelve marks can be recovered through one compact architecture:

```text
Heterogeneous rationality and MTE entry constraints
    -> Independently evolving RS and SS
    -> Qualified perspective mapping
    -> Two-Ways CCC and directional residuals
    -> DRDSA / PSA / UA-AND (composable)
    -> UGDT and per-node intervention intelligence
    -> Local and joint qualification
    -> Authorized execution and independent verification
    -> GAML: method assets, inheritance, counterexamples
    -> Revised spaces, mappings, methods and feasible paths
```

The extended alignment state Z_i,t=(RS_t,SS_i,t,C_i,t,L_i,t,J_i,t) contains five evolving objects: the two spaces, qualified commonality, mapping intelligence and intervention intelligence. The transition Z_(t+1)=T(Z_t,h_t,ξ_t) is a conceptual state model, not a fitted dynamical law. Separate discovery, mapping improvement, substantive growth, qualification change, retirement and scope change in growth accounting. A larger CCC produced by suppressing dissent or deleting requirements is not evidence of substantive growth.

## 5. Recoverable synthetic reference fixture

Use the canonical four-unit matrix to recover the distinction between group commonality, causal diagnosis and collective feasibility. U denotes confirmed unaligned, A confirmed aligned, and ? unknown.

| Residual key | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

The full group shares compute; AC additionally shares interface; BD additionally shares evidence controls. A and C may have hardware shortages while B has a certification failure and D's cause remains unknown. If A needs six capacity units and C five, each can pass a local check against capacity ten, while simultaneous execution fails by one. A shared reservation method may still be useful subject to time and authority constraints.

For independent costs 8+8 and shared costs 12+1+1+c, the saving is 2−c. This is positive only when coordination cost c is below two, assuming equivalent verified outcomes and no omitted costs.

The following dependency-free reference checks are illustrative, not an implementation of the complete algorithms.

```python
from itertools import combinations

states = {
    'A': ('U', 'U', 'A'), 'B': ('U', 'A', 'U'),
    'C': ('U', 'U', 'A'), 'D': ('U', '?', 'U'),
}
keys = ('compute', 'interface', 'evidence')

def verify(snapshot):
    groups = [frozenset(g) for n in range(1, 5)
              for g in combinations(snapshot, n)]
    residuals = {i: {k for k, s in zip(keys, row) if s == 'U'}
                 for i, row in snapshot.items()}
    common = {g: set.intersection(*(residuals[i] for i in g))
              for g in groups}
    for g in groups:
        oracle = {k for j, k in enumerate(keys)
                  if all(snapshot[i][j] == 'U' for i in g)}
        assert common[g] == oracle
        for h in groups:
            if h <= g:
                assert common[g] <= common[h]
                assert common[g] | (common[h] - common[g]) == common[h]
    assert common[frozenset('ABCD')] == {'compute'}
    assert common[frozenset('AC')] == {'compute', 'interface'}
    assert common[frozenset('BD')] == {'compute', 'evidence'}
    return len(groups)

assert verify(states) == 15
updated = dict(states, D=('U', 'U', 'U'))
assert verify(updated) == 15
assert max(0, 6 + 5 - 10) == 1
assert max(0, 4 + 4 + 4 - 10) == 2
assert all(4 + 4 <= 10 for _ in combinations('ABC', 2))
assert 16 - (14 + 1) == 1
assert 16 - (14 + 3) == -1
assert 12 - 5 - 6 == 1
print('Reference checks passed: 15 groups per snapshot; joint residuals 1 and 2; staged budget 1.')
```

## 6. Engineering handoff and comparative research

| Phase | Recoverable deliverable | Exit evidence |
|---|---|---|
| E0 | Typed dual spaces and comparison kernel | Exact decomposition; explicit unknowns |
| E1 | DRDSA and staged intervention simulator | Hard-gate enforcement; independent outcome checks |
| E2 | PSA store and dependency index | Incremental/full equivalence; stale-record detection |
| E3 | UA-AND and bounded group discovery | Exact oracle agreement |
| E4 | UGDT and per-node method references | Reconstruction; local and joint qualification separation |
| E5 | GAML registry and inheritance | Held-out transfer and complete learning costs |
| E6 | Temporal and society experiments | Debt, autonomy and longitudinal outcome evidence |

Use G0 global re-optimization, G1 independent pairwise matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 growing alignment method learning as the comparative architecture. Match tasks, evidence, constraints and budgets; include competent domain-specific baselines. Measure alignment quality, computational economy, intervention economy, method reuse, collective feasibility, evolutionary freedom and learning efficiency. Count offline preparation, mapping, indexing, maintenance, coordination, verification and recovery costs. Small stable problems may favor direct computation.

## 7. Open residuals as the next research starting point

Preserve OR-01–12 rather than inventing a competing numbering system: semantic comparability; unknown versus unaligned; residual-to-cause localization; intervention effectiveness; group search scalability; higher-order feasibility; method transfer; threshold debt; evolutionary freedom; strategic behavior; learning control; educational transfer.

The immediate engineering priority is a correct E0–E3 kernel. In parallel, MBA researchers can prepare domain cases, explicit constraints and independent outcome measures; AI engineers can prepare structural contracts, algorithms and reproducible evaluation harnesses. Joint relays should preserve dissent, negative outcomes, provenance and the right to decline participation. RR-001–030 remains the planned task registry; this synthesis does not assign new relay identifiers.

## 8. Preservation and revision contract

Each future high-water-mark revision should record its identifier, version, originating insight, assumptions, evidence references, counterexamples, affected specifications, unresolved residuals and successor marks. Distinguish a corrected definition from a new empirical finding. Retain superseded versions and negative results. A new claim of superiority requires comparative evidence; a new claim of operational autonomy requires actual authorized operation and independent verification.

Suggested evidence references: `CLAIMS-AND-EVIDENCE.md`, `TESTABLE-HYPOTHESES.md`, `BASELINES-AND-RELATED-WORK.md`, `MVP-VALIDATION-ROADMAP.md`, `BENCHMARK-AND-EVALUATION-METRICS.md`, `OPEN-RESIDUALS-AND-RELAY.md`, and `GUIDING-RESEARCH-PRINCIPLES.md`. Paper and specification identifiers in this document are intended cross-references; full repository link integrity and registry consistency remain release-check tasks.

## 9. Closing perspective

The initial contribution is a research architecture connecting one foundational contradiction, two independently evolving spaces, three composable algorithms, a growing method learning loop, and two complementary interdisciplinary relays. Its ambition is not to replace social science, management science or existing AI, but to make their useful intelligence structurally expressible, independently verifiable, reusable and capable of further growth.

The high-water mark is therefore a starting platform, not a finish line. Preserve what can be proved, test what has been proposed, and let the remaining residuals call for the next generation of research intelligence.
