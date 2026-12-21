# Core Concept Registry

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0 | **Status:** Initial research registry  
**Purpose:** Stable semantic identities for research, engineering, and cross-repository relay.

## 1. Registry contract

This registry is a semantic coordination structure, not a claim that every registered concept has been empirically validated. Each local identifier is stable within RIMTE-SI. Cross-repository equivalence requires explicit mapping; similar names alone do not establish identity. The identifiers below are proposed local identifiers, not globally assigned UTN identifiers.

Each entry supplies an identity, canonical name, operational meaning, and principal research anchor. The evidence classification applies to the stated definition or property, not to all possible applications.

- **D — Definition:** stipulated research vocabulary or interface semantics.
- **F — Formal:** a property derivable under explicit mathematical assumptions.
- **H — Hypothesis:** proposed explanatory or engineering claim requiring validation.
- **P — Proposal:** candidate structure, method, or research architecture.

A synthetic example may demonstrate consistency without establishing empirical effectiveness. See `../research/CLAIMS-AND-EVIDENCE.md` for the separate claim-level evidence ledger.

## 2. Foundational concepts

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-001 | Rational Irrationality | Locally defensible choices that may produce collectively or temporally undesirable outcomes under heterogeneous constraints; not a universal explanation of irrational behavior. | H | RIMTE-001 |
| CC-002 | Heterogeneous Rationality | Differences in objectives, knowledge, capabilities, resources, horizons and risk exposure across actors. | D | RIMTE-002 |
| CC-003 | Optimality | Relative superiority under a declared objective, feasible set and evaluation contract. | D | RIMTE-003 |
| CC-004 | Adoptability | Ability and willingness to adopt a method under current constraints and legitimate governance. | D | RIMTE-003 |
| CC-005 | Minimal Threshold Evolution (MTE) | Evolution through currently qualifying entry thresholds; not necessarily minimum numerical change or global optimization. | D/H | RIMTE-004 |
| CC-006 | MTE Selection | Selection among currently qualifying evolutionary opportunities; precedence over optimal selection is a contextual hypothesis, not a universal law. | H | RIMTE-004 |
| CC-007 | Minimal Sufficient Coalition | Inclusion-minimal coalition satisfying declared joint conditions; not necessarily smallest by cardinality or a majority. | D | SPEC-006 |
| CC-008 | Growing Rationality | Improvement of knowledge, methods and feasible choices through qualified transitions and objective revision. | P | RIMTE-010 |
| CC-009 | Method Adoption Intelligence | Intelligence for making methods legitimately adoptable, distinct from generating, executing and verifying them. | P | RIMTE-003 |

Rationality may be evaluated from objective-relative, individual, collective, evolutionary and transitional perspectives. These are analytical perspectives rather than a ranking of persons. Collective acceptance does not establish truth, legitimacy or safety; coercion is not consent.

## 3. Dual-space representation

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-010 | Rational Space (RS) | Versioned objectives, knowledge, methods, perspectives, evidence, constraints and evaluation. | P | SPEC-001 |
| CC-011 | Selection Space (SS) | Versioned acceptance, capabilities, resources, thresholds, dependencies, governance and history. | P | SPEC-001 |
| CC-012 | Independent Space Evolution | RS and SS may change independently; neither is intrinsically correct or subordinate. | P | RIMTE-010 |
| CC-013 | Perspective | Declared comparison or observation lens with semantic and operational scope. | D | SPEC-002 |
| CC-014 | Cross-Space Perspective Mapping | Qualified translation between space-specific representations. | P | SPEC-002 |
| CC-015 | Mapping Qualification | Assessment of semantic, metric, granularity, context/time, evidence and governance compatibility. | P | SPEC-002 |
| CC-016 | Comparison Contract | Versioned declaration of roles, universe, units, tolerance, scope, evidence and mapping requirements. | D | SPEC-003 |
| CC-017 | Qualified Projection | Comparable representation obtained under a qualified mapping and comparison contract. | D | SPEC-003 |
| CC-018 | Alignment State | ALIGNED, UNALIGNED, UNKNOWN or NOT_APPLICABLE under a specific contract. | D | SPEC-003 |
| CC-019 | Mapping Residual | Deficiency in translation or comparison compatibility, distinct from substantive mismatch. | D | SPEC-002 |
| CC-020 | Evidence Residual | Missing, stale or inadequate evidence preventing a qualified conclusion. | D | SPEC-003 |
| CC-021 | Substantive Residual | Confirmed discrepancy between qualified comparable representations. | D | SPEC-003 |

Candidate representations are RS=(O,K,M,P,E,C,V) and SS=(A,B,R,T,D,G,H). These are extensible responsibility sets, not mandatory physical schemas. A Brain Unit may maintain both spaces. Missing or withheld evidence must not be interpreted as confirmed absence.

## 4. CCC and directional residuals

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-022 | CCC | Qualified commonality between comparable projections; retain the established SI abbreviation. | D | SPEC-003 |
| CC-023 | Two-Ways CCC | Commonality and independently represented directional residuals under qualified comparison. | D | SPEC-003 |
| CC-024 | RS-Originating Residual | Rational-space content not matched by the selection-space projection. | D | RIMTE-008 |
| CC-025 | SS-Originating Residual | Selection-space content not matched by the rational-space projection; may reveal omitted knowledge. | D | RIMTE-008 |
| CC-026 | Dual Residuals | The two directional residual sets; direction does not determine cause, blame or intervention target. | D | SPEC-003 |
| CC-027 | Residual Signature | Canonical comparison key including perspective, predicate, direction, type and scope. | P | SPEC-003 |
| CC-028 | Metric Residual | Qualified numerical discrepancy with declared units, direction and tolerance. | D | SPEC-003 |
| CC-029 | Multi-Granularity CCC | Commonality computed at independently qualified abstraction levels. | P | EXT-001 |
| CC-030 | Multi-Perspective CCC | Commonality organized across declared perspectives without silently conflating their semantics. | P | EXT-001 |

For finite comparable sets X and Y restricted to a universe K with determined memberships:

- C = X ∩ Y; R_RS = X \\ Y; R_SS = Y \\ X.
- X = C ∪ R_RS and Y = C ∪ R_SS.
- Mutual absence K \\ (X ∪ Y) is not positive CCC.

These identities are formal (F) under the stated contract. A one-sided requirement may treat surplus as acceptable; set difference alone does not establish a failed requirement. CCC is not statistical covariance.

## 5. Active intervention and qualification

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-031 | Active Intervention | Authorized attempt to change a space, mapping or intermediate structure in response to diagnosed residuals. | P | RIMTE-009 |
| CC-032 | Rational Space Intervention (RSI) | Revision or growth of rational-space knowledge, objectives, methods or constraints. | P | SPEC-004 |
| CC-033 | Selection Space Intervention (SSI) | Legitimate change to capabilities, resources or other selection-space conditions. | P | SPEC-004 |
| CC-034 | Cross-Space Translation (CST) | Improvement of qualified cross-space understanding or representation. | P | SPEC-004 |
| CC-035 | Intermediate Structure Generation (ISG) | Generation of a useful intermediate structure that opens a candidate transition path. | P | EXT-003 |
| CC-036 | Residual Localization | Identification of the relevant discrepancy under a qualified contract. | P | SPEC-004 |
| CC-037 | Cause Localization | Evidence-based diagnosis of why a discrepancy exists; not inferred solely from its signature. | P | SPEC-004 |
| CC-038 | Intervention Localization | Retrieval, adaptation or generation of candidate methods addressing a diagnosed problem. | P | SPEC-004 |
| CC-039 | MTE Qualification | Evaluation of current mandatory entry conditions, with PASS, FAIL and UNKNOWN outcomes. | D/P | SPEC-006 |
| CC-040 | Threshold Margin | Signed distance to a declared qualification boundary in compatible units. | D | SPEC-006 |
| CC-041 | Noncompensatory Gate | Mandatory condition that cannot be offset by a high utility score. | D | SPEC-006 |
| CC-042 | Intervention Method Asset (IMA) | Versioned reusable method with applicability, execution and verification interfaces, history and governance. | P | SPEC-005 |
| CC-043 | Execution Contract (EC) | Instantiated scope, resources, authorization, dependencies and execution controls. | P | SPEC-005 |
| CC-044 | Verification Contract (VC) | Independently defined outcome and evidence requirements. | P | SPEC-005 |
| CC-045 | Qualified Transition Path | Sequence of candidate transitions with current qualification and independent checkpoints; future edges require requalification. | P | EXT-003 |
| CC-046 | Bounded Probe | Separately qualified, authorized evidence-producing action with limited scope and cost. | P | SPEC-006 |
| CC-047 | Scoring Tree with Uncertainty | Hierarchical comparison of qualified candidates using declared evaluation and uncertainty semantics. | P | EXT-007 |
| CC-048 | Evaluation Contract | Objectives, baseline, horizon, units, normalization, weights, uncertainty and decision rules. | D | SPEC-006 |

Mandatory gates include semantics/evidence, capability/resources, authority/governance, safety/risk, cooperation/dependencies, and execution/verification. A failed mandatory gate blocks execution; unresolved mandatory evidence does not pass. Qualification, authorization, execution and verification are distinct states.

## 6. Pairwise and collective alignment

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-049 | Dual-Residual Driven Space Alignment (DRDSA) | ALG-001: residual-driven diagnosis, intervention, qualification, verification and learning. | P | SPEC-004 |
| CC-050 | Pairwise Space Alignment (PSA) | ALG-002: persistent organization and computation of qualified pairwise relationships. | P | SPEC-007 |
| CC-051 | Pairwise Alignment Record (PAR) | Versioned pairwise comparison, evidence, residuals, dependencies and intervention history. | P | SPEC-007 |
| CC-052 | Pairwise Alignment Group (PAG) | Nonempty group of pinned PAR versions with qualified group comparison semantics. | P | SPEC-008 |
| CC-053 | Unaligned AND (UA-AND) | ALG-003: strict intersection of confirmed unaligned signatures across a qualified nonempty group. | D/P | SPEC-009 |
| CC-054 | Shared Residual Certificate (SRC) | Versioned evidence of confirmed shared residual under a group contract. | P | SPEC-010 |
| CC-055 | Shared Intervention Method (SIM) | Reusable intervention skeleton with independently qualified local applicability and separate joint execution conditions. | P | SPEC-010 |
| CC-056 | Unaligned Group Differential Tree (UGDT) | Hierarchical organization of strict shared residuals and subgroup differences. | P | SPEC-011 |
| CC-057 | Per-Node Intervention Intelligence | Addressable diagnosis, method and verification intelligence associated with a structural node. | P | RIMTE-018 |
| CC-058 | Higher-Order Alignment Residual (HOAR) | Discrepancy arising from collective composition, dependencies or interaction. | D/P | EXT-002 |
| CC-059 | Pure Interaction Witness | Collective failure with all relevant proper subgroups passing under a consistent contract. | D | EXT-002 |
| CC-060 | Threshold AND | Commonality based on declared support threshold and explicit uncertainty bounds. | D/P | EXT-001 |
| CC-061 | Weighted AND | Support aggregation under declared nonnegative weights and denominator policy. | D/P | EXT-001 |
| CC-062 | Conditional AND | Strict or threshold commonality within an explicitly qualified condition or scope. | D/P | EXT-001 |
| CC-063 | Generalized Group Differential | Two directional differences between group commonality sets when monotonicity is not guaranteed. | D | EXT-001 |

For a fixed qualified group contract, C(G)=intersection of confirmed residual sets U_i over i in G. If nonempty H is a subset of G, C(G) is a subset of C(H). This is a formal property of strict intersection, not of arbitrary threshold or weighted operators. Unknown evidence prevents confirmation unless another member already disproves commonality. Explicit out-of-scope cases remain distinct. Empty groups are invalid.

Shared residual, shared cause, shared method and collective execution feasibility are four separate propositions. Knowledge sharing, method sharing and execution sharing are separately qualified and governed.

## 7. Growing method intelligence

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-064 | Growing Alignment Method Learning (GAML) | Learning to align, intervene and improve alignment-method learning itself. | P | SPEC-012 |
| CC-065 | Weak Method Inheritance | Transfer of a candidate method seed subject to local adaptation and independent qualification. | P | EXT-005 |
| CC-066 | Mother Method | Reusable abstraction supporting candidate descendant methods. | P | EXT-005 |
| CC-067 | Child Method | Context-specific descendant with explicit adaptation and evidence history. | P | EXT-005 |
| CC-068 | Contextual Evidence Inheritance | Reuse of evidence only within its qualified context or explicitly justified transfer boundary. | D/P | EXT-005 |
| CC-069 | Negative Transfer | Failure or harm caused by inappropriate method reuse; retained as learning evidence. | D | EXT-005 |
| CC-070 | Method Lineage | Versioned ancestry, adaptation, counterexamples and provenance. | P | SPEC-012 |
| CC-071 | Controlled Proliferation | Budgeted generation, evaluation, retention and retirement of candidate methods. | P | EXT-008 |
| CC-072 | Offline Learning | Learning and abstraction of reusable intelligence outside the immediate execution path. | P | EXT-006 |
| CC-073 | Online Alignment | Current-state mapping, localization, qualification and intervention using available methods. | P | EXT-006 |
| CC-074 | In-Situ Intelligence | Computation at the responsible intelligence or data locus under declared interfaces. | P | EXT-004 |
| CC-075 | Learning Control Intelligence | Methods for allocating learning resources, selecting experiments and controlling method growth. | P | EXT-008 |
| CC-076 | Method Evolution and Transfer (MET) | Related SI research axis for method evolution and transfer; distinct from MTE. | D | EXT-005 |

GAML has eight candidate method families: mapping, localization, diagnosis, intervention, qualification, transition path, group organization and learning control. Method generation, execution and verification retain independent responsibilities. Execution authority is never inherited merely by inheriting a method.

## 8. Temporal and evolutionary intelligence

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-077 | Threshold Debt | Deferred or transferred burdens associated with crossing a present threshold; mandatory gates cannot be deferred. | P | RIMTE-020 |
| CC-078 | MTE Lock-In | Path dependence that restricts future alternatives after a qualifying entry decision. | H | RIMTE-020 |
| CC-079 | Evolutionary Freedom | Preservation of meaningful alternatives, portability, reversibility, exit and objective revision. | P | RIMTE-020 |
| CC-080 | Evolutionary Freedom of Intelligence (EFI) | Related SI research framework for open-ended intelligence evolution. | D | EXT-008 |
| CC-081 | Extended Alignment State | Joint versioned representation of RS, SS, qualified CCC, mapping intelligence and intervention intelligence. | P | RIMTE-010 |
| CC-082 | Growth Accounting | Separation of discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. | P | SPEC-012 |
| CC-083 | Open-Ended Evolution | Continued generation of new methods, structures and learning opportunities under bounded governance. | P | EXT-008 |
| CC-084 | Evolution Intelligence | Candidate higher-level intelligence for improving the capacity to evolve. | P | EXT-008 |

Debt categories include resource, technical, noncritical evidence, organizational, nonmandatory governance review, dependency and externalized burden. Keep units separate. Transferring debt does not repay it. Discovery of an existing burden is not necessarily new debt. Alignment growth must not be inferred from a reduced denominator or suppressed disagreement.

## 9. Cross-system and society intelligence

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-085 | Brain Unit (BU) | Independently evolving intelligence unit with declared interaction interfaces. | P | RIMTE-023 |
| CC-086 | Brain Unit Society Intelligence (BUSI) | Related framework for autonomous interaction, cooperation and collective learning. | D | RIMTE-023 |
| CC-087 | Dual-System Mountain-Echo Intelligence (DSMEI) | Related framework for cross-system calling, echoing and grouping. | D | EXT-004 |
| CC-088 | Generalized Calling Driver | Structured driver for discovering residuals, perspectives, evidence, methods or partners. | P | EXT-004 |
| CC-089 | Caller-Side Perspective Mapping | Caller responsibility for translating its request into qualified recipient perspectives. | P | EXT-004 |
| CC-090 | Digital Handshaking | Progressive exchange of permitted schema, capability, interface and constraint descriptions. | P | EXT-004 |
| CC-091 | Qualified Echo | Response with adequate mapping, provenance, scope and evidence for its declared use. | D/P | EXT-004 |
| CC-092 | Structural Contract | Explicit cooperative commitments, responsibilities, conditions and verification interfaces. | P | RIMTE-023 |
| CC-093 | Collective Learning | Production and exchange of reusable intelligence across independently evolving units. | P | RIMTE-023 |
| CC-094 | Growing Organization Intelligence | Learning of cooperation, governance and organizational methods over time. | P | RIMTE-023 |
| CC-095 | Flow Intelligence Unit (FIU) | Related SI abstraction for composable flow-method intelligence; candidate implementation interface. | D/P | EXT-008 |

A missing echo is not evidence of alignment. An alignment group is not automatically a coalition; a coalition is not automatically an organization. Structural hierarchy does not confer authority hierarchy.

## 10. Management intelligence and research relay

| ID | Canonical concept | Meaning and boundary | Class | Anchor |
|---|---|---|---|---|
| CC-096 | AI for Management | Use of AI to assist management tasks and decisions. | D | RIMTE-021 |
| CC-097 | Management Intelligence as AI | Representation and learning of management methods as qualified, executable or human-mediated intelligence assets. | P | RIMTE-022 |
| CC-098 | Management Method Asset (MMA) | Domain-specialized method asset with problem signature, applicability, core, adaptation, execution, verification, lineage and governance. | P | RIMTE-022 |
| CC-099 | Management Intelligence Maturity | K0 narrative, K1 structural, K2 candidate, K3 qualified, K4 verified, K5 growing method asset. | P | EX-012 |
| CC-100 | Cross-Cohort Collective Learning | Hypothesis that successive student cohorts can inherit, challenge and grow shared method assets. | H | EX-012 |
| CC-101 | Research Relay | Explicit transfer of open questions, candidate structures and evidence requirements to further research. | P | RIMTE-024 |

Maturity is not execution authority. K5 assets require fresh local qualification. The MBA relay is a proposed educational and engineering research program, not a demonstrated learning outcome.

## 11. Semantic relationship registry

| Source | Relation | Target | Condition |
|---|---|---|---|
| CC-003 | distinct_from | CC-004 | Same candidate and declared context |
| CC-005 | distinct_from | CC-076 | Never use MTE and MET interchangeably |
| CC-010 | independently_evolves_with | CC-011 | Versioned space identities |
| CC-014 | requires | CC-015 | Before substantive comparison |
| CC-023 | decomposes_into | CC-022, CC-024, CC-025 | Qualified finite-set projection |
| CC-049 | uses | CC-036–CC-046 | Composable responsibilities |
| CC-050 | persists | CC-051 | Versioned pairwise relationships |
| CC-053 | operates_on | CC-052 | Qualified nonempty group |
| CC-056 | organizes | CC-054 | Fixed strict group contract |
| CC-055 | requires | CC-039 | Local and joint qualification separately |
| CC-058 | may_trigger | CC-035, CC-049 | Diagnosed collective discrepancy |
| CC-064 | learns | CC-049, CC-050, CC-053 | Evidence and cost tracked |
| CC-065 | does_not_confer | CC-043 authorization | Independent local authorization |
| CC-072 | supplies_candidates_to | CC-073 | Versioned dispatch and requalification |
| CC-073 | supplies_evidence_to | CC-072 | Permitted, contextual feedback |
| CC-087 | supports | CC-086 | Qualified interaction interfaces |
| CC-098 | specializes | CC-042 | Compatible method contract |

Relations describe candidate semantic interfaces, not proven causal effects. A range denotes multiple entries, not a new concept identifier.

## 12. Alias and collision policy

| Term | Canonical resolution |
|---|---|
| MTE | Minimal Threshold Evolution (CC-005) |
| MET | Method Evolution and Transfer (CC-076) |
| Strict AND / UA-AND | CC-053 when applied to confirmed unaligned group residuals |
| Commonality | CC-022 only under a qualified CCC contract |
| Shared residual | CC-054 certificate when confirmed; otherwise a candidate claim |
| Method sharing | CC-055 applicability, not execution permission |
| Self-evolving AI | CC-083/084 research direction, not a claim of implemented autonomy |
| Rational irrationality | CC-001 local project definition; do not equate automatically with other authors' theories |

## 13. Registry evolution and qualification

1. Propose a concept with definition, scope, source and a counterexample or exclusion.
2. Search existing identities and aliases; qualify any proposed equivalence.
3. Review conflicts with specifications and neighboring SI repositories.
4. Assign a stable local ID only after semantic review.
5. Record version, evidence classification and dependencies.
6. Preserve old definitions and migration mappings when semantics change.
7. Retire rather than silently reuse an identifier.

A spelling correction may preserve identity. A materially different predicate, direction or scope may require a new identity or explicit versioned mapping. Candidate lifecycle: PROPOSED → REVIEWED → ACTIVE → DEPRECATED/RETIRED. Lifecycle is separate from evidence classification. All entries in this initial registry are proposed for release review.

## 14. Repository integration

The registry is intended to coordinate the following companion assets:

- `STRUCTURAL-OBJECT-REGISTRY.md`: object identities, fields and lifecycle contracts.
- `ALGORITHM-REGISTRY.md`: algorithm identities, interfaces and properties.
- `INTERVENTION-METHOD-REGISTRY.md`: method families, applicability and lineage.
- `RESEARCH-RELAY-REGISTRY.md`: open research interfaces and deliverables.
- `rimte-si-registry.json`: machine-readable registry projection.
- `../GLOSSARY.md`: reader-oriented terminology.

Anchor labels in the tables refer to the numbered papers, specifications, examples and extensions in their respective repository directories. They are stable shorthand rather than verified hyperlinks. Cross-file consistency, JSON synchronization and external UTN mappings remain release-review tasks.

## 15. Acceptance checks

- Unique IDs and canonical names; no silent identifier reuse.
- Explicit MTE/MET separation and independent RS/SS evolution.
- Unknown, unaligned and out-of-scope evidence remain distinct.
- Strict intersection properties are not attributed to arbitrary threshold operators.
- Shared residuals do not imply shared causes or execution authority.
- Hypotheses and candidate architectures are not described as empirical results.
- Registry revisions preserve provenance and backward interpretability.

**Research principle:** Do not require reality to submit to rationality, nor rationality to surrender to reality. Learn the methods by which both can grow together.
