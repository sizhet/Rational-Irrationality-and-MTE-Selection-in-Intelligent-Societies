# Glossary

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
*From Heterogeneous Rationality and Collective Acceptance Thresholds to Dual-Space Alignment, Active Intervention, and Growing Society Intelligence*  
Version: v0.1.0

## 1. Purpose and conventions

This glossary provides a common semantic interface for researchers, engineers, management practitioners and future research relays. Definitions describe the proposed RIMTE-SI framework unless explicitly identified as mathematical properties. They do not establish empirical validity. The [Core Concept Registry](registry/CORE-CONCEPT-REGISTRY.md) is the intended source of stable concept identifiers; this glossary introduces no competing identifier namespace.

## 2. Foundational concepts

| Term | Working definition |
|---|---|
| Rational Irrationality | A structural tension in which locally rational or presently adoptable decisions can produce collectively or longitudinally undesirable outcomes. This project-specific usage is not identical to Bryan Caplan's theory of rational irrationality. |
| Heterogeneous Rationality | Differences in objectives, knowledge, capabilities, resources, horizons and decision criteria among intelligent participants. |
| Objective Rationality | Evaluation relative to explicitly stated objectives and evidence, not an assertion of universal correctness. |
| Individual Rationality | Evaluation relative to an individual participant's circumstances and objectives. |
| Collective Rationality | Evaluation relative to qualified collective objectives, including distributional effects and constraints. |
| Evolutionary Rationality | Evaluation of a decision's consequences for viability, adaptability and future alternatives. |
| Transitional Rationality | Evaluation of intermediate states and feasible paths rather than only final outcomes. |
| Optimality | Best performance under a specified objective, model and feasible domain. |
| Adoptability | Ability of a proposal to meet relevant acceptance, capability, resource and governance conditions. |
| MTE — Minimal Threshold Evolution | Evolution through entry conditions sufficient for a viable transition. A minimal threshold is not necessarily a minimal change or a globally optimal decision. |
| MTE Selection | Selection among candidates that meet applicable entry conditions. Its precedence over optimal selection in particular societies is a research hypothesis, not a universal law. |
| MET — Method Evolution and Transfer | A separate SI research direction concerned with the evolution and transfer of methods. Never expand MTE as Method Evolution and Transfer. |
| Minimal Sufficient Coalition | An inclusion-minimal set of consenting participants sufficient under a specified cooperation contract; not necessarily a majority or a minimum-cardinality coalition. |
| Method Adoption Intelligence | Intelligence for qualifying, adapting and organizing the adoption of methods, distinct from their generation, execution and verification. |

## 3. Dual-space representation

| Term | Working definition |
|---|---|
| RS — Rational Space | Versioned representation of objectives, knowledge, methods, perspectives, evidence, constraints and evaluation. Candidate model: RS = (O,K,M,P,E,C,V). |
| SS — Selection Space | Versioned representation of acceptance, capabilities, resources, thresholds, dependencies, governance and history. Candidate model: SS = (A,B,R,T,D,G,H). |
| Dual-Space Intelligence | Intelligence distributed across independently evolving RS and SS representations and their qualified relationships. Either space can expose deficiencies in the other. |
| Perspective | Explicit semantic and computational viewpoint defining what is observed and compared. |
| Perspective Mapping | Translation between representations under a stated semantic, metric, granularity, temporal, evidence and governance contract. |
| Caller-Side Mapping | Responsibility of a calling system to establish or qualify translation into a responding system's representation, without imposing its own semantics. |
| Comparison Contract | Versioned agreement on predicates, roles, scope, units, tolerances, time, evidence and mapping dependencies. |
| Qualified Projection | Representation derived from a source space that satisfies the applicable comparison contract. |
| Mapping Qualification | Assessment of whether a mapping is fit for a specified comparison; distinct from agreement between mapped values. |
| Mapping Residual | Unresolved incompatibility in representation or translation. |
| Evidence Residual | Missing, stale or insufficient evidence preventing a qualified conclusion. |
| Substantive Residual | Confirmed difference between comparable objects under a qualified contract. |
| Canonical Key | Stable comparison identity for a predicate, perspective, direction, residual type and scope class. |
| Snapshot | Version-pinned representation of a state at a specified observation boundary. |

## 4. CCC, alignment and residuals

CCC is retained as the established SI term. In the finite-set MVP, let X and Y be qualified projections restricted to a universe K where membership in both is determined.

| Term | Working definition |
|---|---|
| CCC | Qualified common structure; in the finite-set MVP, C = X ∩ Y. |
| Two-Ways CCC | Bidirectional comparison retaining commonality and both directional residuals rather than collapsing them into one distance. |
| RS-Originating Residual | X \\ C in the finite-set MVP; may indicate a rational requirement not yet realized in SS. |
| SS-Originating Residual | Y \\ C; may indicate local knowledge, capabilities or preferences missing from RS. |
| Dual Residuals | The two directional differences retained independently. |
| Mutual Absence | K \\ (X ∪ Y); not positive CCC. Under an equality predicate it can still represent agreement. |
| Alignment | Satisfaction of a specified comparison predicate; not synonymous with positive CCC or consensus. |
| ALIGNED (A) | Qualified evidence establishes satisfaction of the predicate. |
| UNALIGNED (U) | Qualified evidence establishes failure of the predicate. |
| UNKNOWN (?) | Evidence or mapping is insufficient to decide the predicate. |
| NOT_APPLICABLE (NA) | Explicit scope determination that a predicate does not apply. |
| Residual Signature | Typed canonical description of a residual, optionally including magnitude, uncertainty and dependencies; not proof of its cause. |
| Residual Localization | Identification of affected nodes, perspectives and dependencies for further diagnosis. |
| Metric Residual | Contract-defined discrepancy measured using compatible units, tolerances and uncertainty. |
| Higher-Order Alignment Residual (HOAR) | A collective constraint or interaction discrepancy not necessarily visible in individual or pairwise comparisons. |

For a higher-is-better requirement r, observed value s and tolerance τ, the shortfall is max(0, r − s − τ). A surplus is not automatically a violation under a one-sided predicate. Unknown membership must not be interpreted as absence.

## 5. Active intervention and qualification

| Term | Working definition |
|---|---|
| Active Intervention | Authorized action intended to improve a qualified relationship, capability, representation or transition path. |
| RSI — Rational Space Intervention | Revision or enrichment of RS objectives, evidence, methods or representations. |
| SSI — Selection Space Intervention | Improvement of SS capabilities, resources or other legitimate adoption conditions. |
| CST — Cross-Space Translation | Improvement of qualified mappings and mutual understanding. |
| ISG — Intermediate Structure Generation | Creation of viable intermediate states, interfaces or cooperation structures. |
| ISR — Intermediate Structure Record | Proposed record of an intermediate structure, dependencies, qualification and transition evidence. |
| Cause Hypothesis | Testable explanation of a residual, distinguished from the residual signature itself. |
| IMA — Intervention Method Asset | Versioned reusable method containing applicability, exclusions, adaptation, execution and verification templates, lineage and governance boundaries. |
| EC — Execution Contract | Concrete scope, resources, authority, constraints and operational responsibilities for an intervention. |
| VC — Verification Contract | Independently specified outcomes, evidence, acceptance tests and failure handling. |
| QR — Qualification Record | Version-pinned assessment of a method and its concrete contracts against applicable gates. |
| Hard Gate | Mandatory condition that cannot be compensated by a favorable score. |
| PASS / FAIL / UNKNOWN | Qualification outcomes: established satisfaction, established failure, or unresolved status. Explicitly inapplicable conditional gates are separately recorded. |
| Threshold Margin | Signed difference between a measured or bounded condition and its entry threshold, with the direction specified by the contract. |
| Intervention Scoring | Comparative evaluation of qualified candidates under explicit objectives, costs, risks and uncertainty. |
| Scoring Tree with Uncertainty | Hierarchical aggregation of qualified evidence with explicit uncertainty, dependency and weighting assumptions. |
| Viable Transition Path | Sequence of independently qualified intermediate transitions with verified outcomes and permitted recovery options. |
| Execution Authorization | Explicit permission to execute a concrete action. Qualification alone does not grant it. |
| Independent Verification | Assessment of actual outcomes against a verification contract, separated from method proposal and execution. |

Residual direction does not determine intervention family. Diagnosis and qualification precede dispatch. Forecast feasibility is not actual authorization or verification.

## 6. Core algorithms and collective structures

| Term | Working definition |
|---|---|
| DRDSA — Dual-Residual Driven Space Alignment (ALG-001) | Localizes directional residuals, diagnoses causes, retrieves or generates interventions, qualifies and verifies transitions, and updates method intelligence. |
| PSA — Pairwise Space Alignment (ALG-002) | Organizes qualified pairwise relationships as persistent, versioned records in a typed multigraph. |
| UA-AND — Unaligned AND (ALG-003) | Strict intersection of confirmed unaligned residual sets across a nonempty, qualified group under a common contract. |
| PAR — Pairwise Alignment Record | Persistent record of two spaces, comparison contract, mapping, CCC, residuals, dependencies, intervention history and governance. |
| PAG — Pairwise Alignment Group | Versioned organization of pinned PARs with a canonical group contract, qualification, scope and dependencies. |
| SRC — Shared Residual Certificate | Evidence-bearing certificate of a strict common residual under a qualified group snapshot. |
| COMMON_CONFIRMED | Every group member has a confirmed unaligned state for the key. |
| OUT_OF_COMMON_SCOPE | At least one member is explicitly outside the applicable common scope. |
| NOT_COMMON | No member is outside scope and at least one is confirmed aligned. |
| UNRESOLVED | Remaining group cases in which unknown states prevent a strict commonality conclusion. |
| UGDT — Unaligned Group Differential Tree | Organization of common residuals and edge-relative subgroup differences, with overlapping groups optionally represented as a DAG. |
| Per-Node Intervention Intelligence | Localized diagnosis, methods, qualification, execution references, verification and learning history attached to a structural node. |
| SIM — Shared Intervention Method | IMA specialization supporting qualified reuse across members, possibly with typed adaptation branches. |
| Shared Cause | Independently supported causal explanation applicable to specified members. |
| Shared Method | Method whose applicability has been qualified for specified members. |
| Collective Execution Feasibility | Satisfaction of local and joint constraints, including resources, timing, dependencies, consent and verification. |
| Dependency Index | Reverse references used to localize affected records and invalidate stale results after changes. |

For nonempty qualified G, C(G) = intersection of U_i for i in G. For nonempty H ⊆ G under the same contract and snapshots, C(G) ⊆ C(H). The edge differential D(H|G) = C(H) \\ C(G) reconstructs C(H) when united with C(G). These properties concern strict set intersection, not arbitrary weighted commonality operators.

## 7. Growing method intelligence

| Term | Working definition |
|---|---|
| GAML — Growing Alignment Method Learning | Learning loop that improves alignment, intervention and the methods of learning alignment methods. |
| Learning to Align | Learning mapping, localization, comparison and residual discovery methods. |
| Learning to Intervene | Learning diagnosis, intervention, adaptation, qualification and verification methods. |
| Learning to Learn Alignment Methods | Learning method discovery, inheritance, organization, proliferation and learning control. |
| Weak Inheritance | Conditional transfer of structural or method intelligence requiring target-local qualification. |
| IIR — Intervention Inheritance Record | Proposed record of source and target versions, inherited commonality, adaptation residuals, evidence and qualification boundaries. |
| Mother / Child Method | Lineage relationship between a reusable method and its specialized or adapted descendants. |
| Method Proliferation | Generation of method variants or descendants, controlled by evidence, cost and retirement policies. |
| Negative Transfer | Reuse that worsens outcomes, violates constraints or costs more than an appropriate alternative. |
| Offline Learning | Abstraction, indexing or method discovery outside a particular online execution episode. |
| Online Alignment | Context-specific mapping, comparison, dispatch and requalification during an operational episode. |
| Learning Control | Governance of learning budgets, evidence, promotion, branching, rollback and retirement. |
| Method Lineage | Versioned history of derivation, adaptation, evidence and known limitations. |
| Transfer Candidate | Method proposed for another context but not automatically qualified there. |

The eight proposed method families are mapping, localization, diagnosis, intervention, qualification, transition path, group organization and learning control. Method generation, execution and verification remain separate responsibilities.

## 8. Temporal and evolutionary intelligence

| Term | Working definition |
|---|---|
| Growing Dual-Space Intelligence | Joint evolution of RS, SS, qualified CCC, mapping intelligence and intervention intelligence. |
| Alignment State | Candidate extended state Z = (RS, SS, C, L, J), where L and J denote mapping and intervention intelligence. |
| Threshold Debt | Deferred or transferred burdens associated with crossing a present threshold; never a justification for bypassing mandatory gates. |
| MTE Lock-In | Loss of future alternatives caused by a presently viable selection and its dependencies. |
| Evolutionary Freedom | Capacity to preserve or develop meaningful alternatives, reversibility, portability, exit and independent exploration. |
| EFI — Evolutionary Freedom of Intelligence | Related SI research direction on open-ended intelligence evolution. |
| Compressive Alignment | Reduction of apparent discrepancies by narrowing representation or scope; not necessarily substantive improvement. |
| Adaptive Alignment | Context-specific adjustment that improves a qualified relationship. |
| Growing Alignment | Alignment that also develops reusable capabilities or methods for future episodes. |
| Growth Accounting | Separate reporting of discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. |
| Open-Ended Evolution | Continued opportunity to discover new structures and methods within accountable resource and governance boundaries; not unlimited autonomous action. |

## 9. Management and intelligent societies

| Term | Working definition |
|---|---|
| AI for Management | Application of AI to management tasks, recommendations or analyses. |
| Management Intelligence as AI | Structural expression of management knowledge as qualified, reusable and evolving method intelligence. |
| MMA — Management Method Asset | Management-oriented method asset with identity, problem signature, applicability, core, adaptation, execution, verification, history and governance. |
| K0–K5 | Candidate progression: narrative knowledge, structural expression, method proposal, operational qualification, independent verification, growing method asset. |
| BU — Brain Unit | Independently organized intelligence participant with its own capabilities, representations and governance. |
| BUSI — Brain Unit Society Intelligence | Related research on autonomous interaction, cooperation, structural contracts, collective learning and growing organizations. |
| DSMEI — Dual-System Mountain-Echo Intelligence | Related research on cross-system calling, echoing, grouping and perspective translation. |
| Calling–Echoing–Grouping | Interaction pattern in which a caller requests qualified responses and organizes returned evidence or capabilities. |
| Digital Handshaking Profile | Disclosed schema, capabilities, perspectives, interfaces and constraints supporting progressive interaction. |
| Structural Contract | Explicit, versioned representation of cooperation commitments, responsibilities and verification conditions. |
| Alignment Group | Group organized for comparison or residual discovery; not automatically a coalition. |
| Coalition | Consenting participants qualified for a particular joint objective and action. |
| Collective Learning | Production, qualification and inheritance of intelligence across autonomous participants. |
| Research Relay | Open research contribution that inherits qualified assets and limitations, produces independently assessable results and leaves further research questions. |

## 10. Research and engineering vocabulary

| Term | Working definition |
|---|---|
| MVP | Minimal viable prototype for testing specified structural and computational claims. |
| E0–E6 | Proposed engineering stages: representation, DRDSA kernel, PAR storage, UA-AND, UGDT, GAML and temporal/collective feasibility. |
| G0–G4 | Comparative configurations: global re-optimization, independent pairwise matching, DRDSA, PSA with UA-AND, and GAML. |
| HWM | Research High-Water Mark: a preserved research result or formulation with explicit evidence status. |
| Open Residual | Unresolved research or engineering question, not necessarily a substantive alignment residual. |
| Synthetic Fixture | Constructed input and expected outcome used to test specified behavior; not empirical evidence of real-world effectiveness. |
| Held-Out Transfer | Evaluation on target cases excluded from method development and tuning. |
| Computational Economy | Comparison of total computational costs, including representation, mapping, indexing, maintenance and verification. |
| Intervention Economy | Comparison of total intervention costs under equivalent qualified outcomes and constraints. |
| Research Compass | Navigation of research axes, high-water marks, priorities and open questions. |

## 11. Semantic guardrails

| Do not equate | Required distinction |
|---|---|
| MTE and MET | Entry-threshold evolution versus method evolution and transfer. |
| Adoptability and optimality | Feasible acceptance versus objective-relative best performance. |
| Acceptance and consent | Observed adoption does not establish voluntary authorization. |
| CCC and alignment | Positive commonality versus predicate satisfaction. |
| Unknown and unaligned | Insufficient evidence versus established discrepancy. |
| Residual and cause | Observed difference versus explanatory hypothesis. |
| Shared residual and shared method | Common discrepancy versus locally qualified reuse. |
| Pairwise feasibility and collective feasibility | Local constraints versus joint interaction constraints. |
| Qualification and authorization | Eligibility versus permission to execute. |
| Inheritance and authority | Reuse of intelligence does not transfer permission. |
| Scope retirement and resolution | Removing a predicate does not prove its discrepancy was corrected. |
| Apparent alignment and growing intelligence | Reduced measured difference does not establish new capability or freedom. |
| Synthetic verification and empirical validation | Correct behavior on fixtures versus evidence of effectiveness in real settings. |

## 12. Maintenance and research references

Consult [README](README.md), [Research Compass](RESEARCH-COMPASS.md), [Guiding Research Principles](research/GUIDING-RESEARCH-PRINCIPLES.md), [Structural Object Registry](registry/STRUCTURAL-OBJECT-REGISTRY.md), [Algorithm Registry](registry/ALGORITHM-REGISTRY.md), and [Intervention Method Registry](registry/INTERVENTION-METHOD-REGISTRY.md) for deeper definitions and contracts.

Future terminology changes should preserve stable identities where semantics remain compatible, record aliases and deprecated meanings, and introduce new versions or identities when meanings materially change. Conflicting definitions should be treated as research residuals rather than silently merged. Registry identifiers, cross-file links and terminology consistency require repository-wide release review.
