# RIMTE-019 — Growing Alignment Method Learning

**Research series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed research architecture and candidate engineering design; not experimentally validated.

## Abstract

The preceding RIMTE-SI papers establish three composable algorithms: Dual-Residual Driven Space Alignment (DRDSA), Pairwise Space Alignment (PSA), and Unaligned AND (UA-AND). They further organize common residuals through Unaligned Group Differential Trees (UGDTs) and associate intervention intelligence with individual nodes. This paper develops a learning architecture in which these structures become producers, carriers, and consumers of growing method intelligence. Instead of treating each alignment task as an isolated optimization, the architecture preserves qualified common structure, localizes directional residuals, retrieves or generates interventions, independently qualifies and verifies their execution, and converts outcomes into reusable method assets. Method inheritance is weak and conditional; execution authority is never inherited automatically. The proposed loop learns mapping, diagnosis, intervention, qualification, group formation, and transition-path methods at multiple organizational granularities. It distinguishes improvements in substantive alignment from improvements in observation and comparison, and protects legitimate disagreement, independent exploration, and evolutionary freedom. A synthetic laboratory, candidate pseudocode, evaluation protocol, and research relay define a route toward implementation.

**Keywords:** Structural Intelligence; Method Learning; MTE; dual residuals; Two-Ways CCC; UGDT; weak inheritance; collective learning; evolutionary freedom.

![Planned architecture of growing alignment method learning](../figures/Fig-012-Growing-Alignment-Method-Learning.png)

*Figure 12. Planned illustration: the three alignment algorithms, independent method-generation, execution and verification responsibilities, and multi-granularity learning feedback. The figure is a conceptual architecture, not an experimental result.*

## 1. From Alignment Computation to Alignment Method Intelligence

An alignment computation answers a question about particular spaces at particular versions. An alignment method answers a more general question: how can a class of alignment problems be solved under specified conditions? A growing method-learning system additionally asks how its ability to discover, qualify, and improve those methods can itself develop.

The distinction matters because repeated alignment may otherwise reproduce the same expensive discovery process. A department encountering an interface mismatch may rediscover an adapter already tested elsewhere. A Brain Unit may repeatedly translate the same semantic distinction. A group may repeatedly attempt a shared intervention whose resource conflict has already been established.

The objective is not merely to cache answers. A method asset must describe why and where a procedure is applicable, what remains uncertain, what it costs, and how its outcomes can be verified. It should preserve negative evidence as well as successful experience. A cached answer is tied to a particular state; a qualified method may transfer to a new state after appropriate requalification.

Three levels of learning are proposed:

1. Learning to align: improve comparison and localization methods.
2. Learning to intervene: improve the methods that change the feasible state of either space.
3. Learning to learn alignment methods: improve retrieval, generation, experimentation, inheritance, and validation policies themselves.

The third level is an open research objective rather than an established autonomous capability.

## 2. Structural Foundation and the Growing State

Let RS denote a Rational Space and SS_i a Selection Space. Their respective objectives, evidence, capabilities, resources, and constraints may evolve independently. A qualified comparison contract establishes the perspective, units, granularity, direction, temporal validity, and governance conditions under which comparisons are meaningful.

For a pair i, retain the extended state introduced in RIMTE-010:

```text
Z_i,t = (RS_t, SS_i,t, C_i,t, L_i,t, J_i,t)
```

Here C is qualified CCC, L is mapping intelligence, and J is intervention intelligence. Directional residuals, unknowns, evidence references, and dependencies are maintained in the Pairwise Alignment Record (PAR).

At the network level, define a candidate learning state:

```text
W_t = (Spaces_t, PARs_t, PAGs_t, UGDTs_t, Registry_t, Policies_t, Ledger_t)
```

PAGs are Pairwise Alignment Groups. The registry contains versioned method assets. Policies control search, qualification, experimentation, and resource allocation. The ledger records observations, decisions, execution events, verification outcomes, and provenance.

These are logical responsibilities, not a requirement for seven physically separate databases. The registry may be distributed across autonomous Brain Units, while authorized references support collective computation. A change to one object should invalidate only the dependent claims whose qualification is affected, unless the dependency structure requires broader recomputation.

## 3. Three Algorithms as Composable Learning Producers

| Algorithm | Primary computation | Candidate learning output |
|---|---|---|
| ALG-001 — DRDSA | Dual-residual localization and qualified intervention | Mapping, diagnosis, intervention and transition-path methods |
| ALG-002 — PSA | Independent pairwise alignment and maintenance | Relationship-specific mapping, adaptation and scheduling methods |
| ALG-003 — UA-AND | Qualified common residual discovery | Group formation, shared diagnosis and shared method candidates |
| UGDT | Multi-granularity residual organization | Node-level dispatch, inheritance and abstraction methods |

These components need not form a rigid pipeline. A single pair may call DRDSA without group computation. A group may call UA-AND solely to identify a shared diagnostic question. A node may retrieve an existing method without generating a new one. A failed collective qualification may return control to independent pairwise interventions.

Each component produces evidence that can improve its own future behavior or the behavior of another component. For example, a mapping failure discovered during UA-AND may generate a new cross-pair translation task rather than a substantive intervention.

## 4. What Is Learned?

The proposed architecture distinguishes eight method families.

| Family | Learning object | Example |
|---|---|---|
| Mapping | Qualified perspective translation | Translate raw capacity into certified capacity only when evidence supports the conversion |
| Localization | Search and dispatch strategy | Locate affected dependency branches after a schema change |
| Diagnosis | Cause hypotheses and probes | Distinguish missing hardware from missing certification |
| Intervention | State-changing procedure | Adapt an interface without disrupting existing operations |
| Qualification | Gate evaluation and evidence acquisition | Determine whether a pilot has sufficient resources and authorization |
| Transition path | Sequence of qualified interventions | Pilot, verify, expand, and independently requalify |
| Group organization | Member selection and shared residual search | Form a subgroup from a qualified residual support index |
| Learning control | Search budget and experiment policy | Decide when reuse is cheaper than new method generation |

A qualification method may improve the efficiency of obtaining evidence, but it must not silently weaken a mandatory safety or governance requirement. Learning a scoring policy likewise does not grant authority to change the objectives of an autonomous participant.

## 5. Method Assets and Applicability Envelopes

A method should be represented as a versioned structural object rather than an unqualified instruction. A candidate asset contains:

```json
{
  "method_id": "IM-COMPUTE-ALLOC-001",
  "version": 1,
  "family": "intervention",
  "status": "locally_verified",
  "residual_signature": ["certified_compute_shortfall"],
  "cause_conditions": ["verified_capacity_shortfall"],
  "applicability_envelope": {
    "required_evidence": ["certification", "demand_profile"],
    "excluded_conditions": ["certification_failure_only"],
    "scope": "synthetic_lab"
  },
  "procedure_ref": "allocate_and_verify_capacity",
  "qualification_contract_ref": "Q-CAPACITY-001",
  "verification_contract_ref": "V-SERVICE-001",
  "parent_method_refs": [],
  "evidence_refs": ["SYNTHETIC-TRACE-A"],
  "authority_inherited": false
}
```

This example illustrates the representation, not a real verified method. The status describes a hypothetical local laboratory outcome. A production registry must distinguish synthetic, simulated, and real-world evidence explicitly.

An applicability envelope includes positive conditions, exclusion conditions, unknown conditions, and the evidence needed to resolve uncertainty. Two-Ways CCC supports retrieval by identifying shared preconditions and incompatible conditions. Similarity of residual signatures alone is insufficient for transfer.

Method identity and version identity should remain distinct. A change to the procedure or its qualification contract creates a new version; old evidence is retained with its original context rather than automatically relabeled as evidence for the new version.

## 6. Independent Generation, Execution, and Verification

Method generation proposes candidate procedures, adaptations, and experiments. Execution changes the state of a space under a specific authorization. Verification evaluates observed outcomes against a previously declared contract.

These responsibilities should be logically independent even if an MVP implements them in one process. A generator's confidence is not execution permission. An execution report is not independent proof of effectiveness. A verifier should not silently redefine success after observing the result.

A minimal verification contract specifies the baseline, intended effect, measurement window, protected constraints, cost accounting, uncertainty, and rollback conditions. Where causal attribution is important, a controlled comparison or other defensible identification strategy is required. A before-and-after observation alone does not establish that the intervention caused the change.

Negative results should be preserved. A failed method may reveal a previously unknown constraint, an invalid mapping, or an overly broad applicability envelope. The failure is potentially useful learning evidence even when it produces no substantive alignment improvement.

## 7. MTE Qualification and Growing Transition Paths

MTE means Minimal Threshold Evolution. It concerns the sufficient conditions for a candidate to enter a viable evolutionary process, not a guarantee of optimality and not necessarily the smallest physical change.

Let h be a proposed intervention in state W. For each mandatory gate j define a margin:

```text
margin_j(h,W) = available_j(h,W) - required_j(h,W)
```

This numerical form applies only to compatible quantitative gates. Boolean permissions, safety rules, and evidence requirements require their own predicates. Every mandatory gate must pass; an unknown gate requires evidence or deferral. A high aggregate score cannot compensate for a failed gate.

Among qualified candidates, a simple normalized baseline score is:

```text
score(h) = E[delta_qualified_value(h)] / (cost(h) + lambda*risk(h) + epsilon)
```

All denominator terms must be expressed in compatible normalized units. A richer Scoring Tree with Uncertainty should preserve separate benefit, cost, risk, autonomy, and evidence perspectives rather than concealing conflicts in a single scalar.

A transition path is a sequence of interventions whose individual stages are qualified against the state reached at that stage. An initially infeasible final method may become feasible after a pilot, capability growth, or an intermediate structure. Future qualification cannot be assumed from present qualification. The system should learn the path as a method asset, including alternative branches, stopping conditions, and rollback requirements.

## 8. Multi-Granularity Learning and UGDT

UGDT organizes qualified common residuals at full-group, subgroup, and local levels. For a fixed comparison contract c and nonempty child group H contained in G:

```text
C(G,c) = intersection of U_i(c) for i in G
D(H|G,c) = C(H,c) minus C(G,c)
```

The residual structure may be inherited exactly under the fixed contract. Method applicability is a separate question. A root method may provide a useful diagnostic seed for a child, but the child must establish local suitability. In a DAG, differential content belongs to the parent-child edge; method references must retain the source context and not depend on an ambiguous parent.

Per-Node Intelligence learns localized procedures. Per-Pair Intelligence learns relationship-specific translation and intervention. Per-Group Intelligence learns common methods and collective qualification. Cross-Group Intelligence transfers qualified abstractions between different organizations or problem families.

The organization location of intelligence need not be its execution location. A node can call a specialized Brain Unit or secondary structure while preserving its own responsibility for the result and provenance.

## 9. Weak Inheritance and Mother–Child Method Evolution

Three directions of method growth are supported:

- Top-down: a mother method supplies a reusable core, constraints, and test templates to a child method.
- Bottom-up: independently verified child methods supply evidence from which a more general mother method may be abstracted.
- Lateral: a related node transfers a method seed across a qualified structural relationship.

A mother method need not be chronologically older than its children. It may emerge from comparison of successful and unsuccessful local variants. The abstraction process should retain the common mechanism and explicitly represent the differences that require local adaptation.

Weak inheritance is not inheritance of correctness. The inherited method begins as a candidate in the new context. Evidence may be conditionally inherited only when its relevance is established. Execution authority is separately granted by the affected participants.

Controlled proliferation can use bounded mutation of interfaces, parameters, operation order, or component composition. Candidate branches are retained when their expected learning value justifies their maintenance cost. Duplicate branches may be consolidated without erasing provenance; failed branches remain searchable as negative evidence. Independent alternatives should not be retired solely because a dominant method is currently popular.

## 10. Candidate Growing Alignment Method Learning Algorithm

```text
GAML(task, W, budget):
    validate task scope, permissions, and comparison contracts
    while budget remains and task is active:
        refresh affected PARs using PSA or local DRDSA comparison
        retain qualified CCC; classify unknowns separately
        if group computation is relevant:
            qualify PAG and cross-pair mappings
            compute UA-AND; update affected UGDT nodes
        localize residuals, evidence gaps, and cause hypotheses
        choose a bounded set of learning or intervention tasks
        for each task:
            retrieve qualified method references and negative evidence
            propose direct reuse, weak inheritance, adaptation,
                new generation, or a separately qualified probe
            independently evaluate mandatory MTE gates
            defer unknowns; reject or redesign failed candidates
            compare passing candidates with uncertainty-aware scoring
            if authorized and selected:
                snapshot baseline and verification contract
                execute within approved resource and safety bounds
                independently verify outcomes and side effects
                update affected spaces, dependencies, and residuals
                record outcome, costs, uncertainty, and provenance
                update method evidence and applicability envelope
            else:
                record reason for deferral or exclusion
        propose bounded mother-child abstractions and transfers
        validate candidate learning-policy changes on held-out tasks
        account for growth, debt, maintenance, and remaining budget
        stop or escalate if no qualified action or useful probe remains
    return updated state, evidence ledger, unresolved tasks,
           method candidates, and growth accounting
```

The loop may be asynchronous across independent tasks, but conflicting interventions require coordination and version checks. A stale qualification cannot authorize execution against a materially changed state. The algorithm must allow a no-action outcome and must not treat an unresolved residual as a reason to bypass participant consent.

## 11. Synthetic Bottom-Up Laboratory

Consider four departments A, B, C, and D aligning with an enterprise analytics strategy. Each has a confirmed certified-compute residual. A and C have a verified capacity shortfall; B has sufficient hardware but lacks certification; D's cause is unknown.

UA-AND identifies the common residual. UGDT organizes the A/C subgroup after independent cause qualification. The learning registry initially contains a candidate capacity-allocation method and a separate certification workflow. D receives a low-cost diagnostic probe only after that probe is qualified.

Assume the following illustrative costs for equivalent service outcomes:

| Item | Cost units |
|---|---:|
| Independent capacity interventions for A and C | 16 |
| Shared capacity intervention before coordination | 14 |
| Coordination and qualification overhead | 1 |
| Total shared intervention | 15 |

The apparent saving is one cost unit. However, A requires six capacity units and C requires five. A shared service with capacity ten fails the collective gate despite passing both individual capacity checks. No shared execution is authorized. A capacity expansion to eleven would require a new cost estimate and qualification; the original saving cannot simply be carried forward.

The learning outcome is still valuable: the shared diagnostic method and the resource-conflict exclusion condition can be stored independently of execution success. B's certification method is not merged with the capacity method merely because the residual labels match. D remains unknown until evidence supports a cause.

In a later synthetic episode, a new department E presents the same residual. Suppose a qualified reuse search costs one unit and independent method discovery costs four. If reuse plus local requalification costs two additional units, the total is three rather than four. If adaptation costs exceed three additional units, the reuse advantage disappears. This illustrates a conditional learning economy, not an observed performance result.

## 12. Growth Accounting and Threshold Debt

A growing system must distinguish changes in the world from changes in its representation. Record at least six event types: discovery, mapping improvement, substantive growth, qualification change, retirement, and scope change.

An increase in measured CCC after correcting a mapping error is not necessarily substantive improvement. Conversely, discovering a previously hidden constraint may reduce measured alignment while improving knowledge. Report alignment coverage against a fixed benchmark universe, with unknown and not-applicable states separately visible.

Threshold debt arises when a present entry threshold is crossed by deferring or transferring costs, risks, or obligations. A pilot funded by a temporary subsidy may be viable today but unsustainable after the subsidy ends. A method registry should retain the debt owner, maturity or review date, assumptions, expected burden, and settlement conditions.

Learning should optimize qualified and sustainable value, not the number of methods executed or the apparent disappearance of residuals. Legitimate disagreement and alternative objectives may remain as protected residuals rather than intervention targets.

## 13. Computational Economy and Offline–Online Division

Qualified method retrieval can use residual signatures, typed conditions, dependency indices, and historical exclusion records. Under ordinary hash assumptions, exact key lookup has expected constant lookup cost excluding candidate-list traversal. Comparing a candidate's finite precondition set against a local indexed context is expected linear in the number of checked conditions, excluding semantic mapping and evidence acquisition.

These limited bounds do not establish the complexity of the complete learning loop. Candidate generation, causal diagnosis, group search, and qualification may dominate. Arbitrary subgroup enumeration is exponential. Dense dependencies may invalidate the advantage of local updates.

Offline work may abstract mother methods, build retrieval indices, learn dispatch policies, or test candidate mappings. Online work should use current evidence, current permissions, and current resource constraints. Offline confidence must not replace online qualification.

The economic hypothesis is that accumulated qualified methods reduce future discovery and verification effort sufficiently to offset registry, coordination, and maintenance costs. This hypothesis can fail in rapidly changing environments or when methods transfer poorly.

## 14. Learning Policy and Evolutionary Freedom

Learning-control policies may adapt retrieval depth, probe selection, search budgets, and candidate-generation strategies. Their changes should be evaluated against held-out tasks and monitored for distribution shift. A policy that reduces cost by suppressing difficult participants, excluding negative evidence, or redefining unknowns as aligned is not a successful learning policy.

Autonomous Brain Units should retain the ability to decline an intervention, maintain local methods, propose alternative perspectives, and exit voluntary cooperation subject to existing legitimate commitments. Shared learning should not require central ownership of every participant's private evidence. Authorized summaries and verifiable references may be sufficient for some tasks.

The architecture therefore separates the growth of common intelligence from the concentration of decision authority. Collective learning can be useful even when collective execution is not justified.

## 15. MVP Validation and Falsifiable Hypotheses

Use the repository-wide comparison groups:

| Group | Baseline |
|---|---|
| G0 | Global re-optimization |
| G1 | Independent pairwise matching |
| G2 | Dual-residual driven alignment |
| G3 | Pairwise alignment plus Unaligned AND |
| G4 | Growing alignment method learning |

Run repeated episodes with controlled changes to resources, perspectives, causes, and group membership. Use identical task distributions, hard gates, evaluation contracts, and resource budgets where feasible. Include both recurring and novel residuals. Separate training episodes from held-out transfer episodes.

**H1 — Learning economy.** G4 reduces total discovery and qualification cost on recurring task families relative to G3, including registry maintenance. Reject the hypothesis if the net cost is not lower at comparable verified outcomes.

**H2 — Qualified transfer.** Weak inheritance with local requalification improves successful transfer relative to unqualified reuse. Measure false applicability, failed execution, and total verification cost.

**H3 — Multi-granularity learning.** UGDT-based method organization improves retrieval or abstraction efficiency relative to a flat registry under matched evidence and search budgets. Test overlapping groups and heterogeneous causes as counterexamples.

**H4 — Sustainable growth.** G4 increases qualified feasible value over repeated episodes without increasing unacceptable threshold debt, rights violations, or unresolved collective resource conflicts. Report these dimensions separately; a gain in alignment coverage cannot compensate for a mandatory constraint violation.

Ablations should remove negative evidence, mother-child abstraction, local requalification, group localization, and learning-policy adaptation individually. Record computation time, intervention cost, transfer success, false qualification, evidence coverage, autonomy preservation, and maintenance overhead. No benchmark results are claimed in this paper.

## 16. Connections to the Structural Intelligence Research Program

MET (Method Evolution and Transfer) provides the broader research direction of separating method generation, execution, and verification. NCII motivates weak and conditional inheritance. FIU motivates mother-child method organization and recursive composition. SISL motivates secondary structures and explicit intelligence responsibility. DSMEI motivates cross-system calling, perspective translation, and qualified responses. EFI motivates open-ended evolution and the preservation of independent alternatives. BUSI supplies the setting of autonomous Brain Units, progressive cooperation, and collective learning.

These connections are conceptual research interfaces, not evidence that the proposed integrated architecture has already been implemented. MTE (Minimal Threshold Evolution) remains distinct from MET throughout this paper.

## 17. Open Residuals and Research Relay

The principal unresolved engineering questions concern causal attribution, learned applicability envelopes, transfer under distribution shift, controlled proliferation, privacy-preserving evidence exchange, and collective resource conflicts. The learning of qualification methods must also be distinguished from the governance process that establishes legitimate qualification requirements.

An MBA research relay can start from repeated organizational-change cases and extract explicit intervention methods, acceptance thresholds, and transition paths. An AI engineering relay can implement versioned PARs, strict UA-AND, a bounded UGDT, and a method registry with independent verification. The joint challenge is to transform a management case from a one-time recommendation into a reusable and testable learning episode.

A minimal implementation should begin with finite typed sets, explicit gate predicates, deterministic method procedures, and synthetic ground truth. Learned dispatch, semantic translation, and generative methods can be added only after the baseline contracts and evaluation metrics are stable.

## 18. Conclusion

Growing Alignment Method Learning turns the three RIMTE-SI algorithms into a candidate intelligence-production architecture. The central unit of progress is not simply an aligned pair or a removed residual, but a qualified, reusable, revisable method and the evidence that supports its use.

The system should preserve common structure, learn where differences matter, transfer intelligence conditionally, and protect the independence of its participants. Its long-term objective is to improve the ability of rational and selection spaces to grow together, rather than force either space to conform to the other.

> Learn not only how to align spaces, but how to grow the methods by which independently evolving spaces can align.

## Repository Navigation

- [RIMTE-010 — Growing Dual-Space Intelligence](RIMTE-010-From-Space-Alignment-to-Growing-Dual-Space-Intelligence.md)
- [RIMTE-011 — DRDSA](RIMTE-011-Dual-Residual-Driven-Space-Alignment.md)
- [RIMTE-013 — PSA](RIMTE-013-Pairwise-Space-Alignment.md)
- [RIMTE-015 — UA-AND](RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md)
- [RIMTE-017 — UGDT](RIMTE-017-Unaligned-Group-Differential-Trees.md)
- [RIMTE-018 — Per-Node Intervention Intelligence](RIMTE-018-Per-Node-Intervention-Intelligence.md)
- [RIMTE-020 — Threshold Debt, Lock-In, and Evolutionary Freedom](RIMTE-020-Threshold-Debt-Lock-In-and-Evolutionary-Freedom.md)
- [SPEC-012 — Growing Alignment Learning Loop](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md) (planned)
- [EXT-005 — Weak Inheritance of Intervention Methods](../extensions/EXT-005-Weak-Inheritance-of-Intervention-Methods.md) (planned)
- [EXT-008 — Open-Ended Evolution of Alignment Intelligence](../extensions/EXT-008-Open-Ended-Evolution-of-Alignment-Intelligence.md) (planned)
