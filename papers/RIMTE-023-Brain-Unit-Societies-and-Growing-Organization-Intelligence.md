# RIMTE-023 — Brain Unit Societies and Growing Organization Intelligence

**Research series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Research proposal and candidate engineering architecture; not an experimentally validated system.

## Abstract

Brain Unit Society Intelligence (BUSI) investigates how independently evolving intelligent units can discover partners, establish communication, negotiate cooperation, learn collectively, and develop organizations. RIMTE-SI investigates the complementary problem of aligning Rational Spaces and Selection Spaces under heterogeneous knowledge, resources, acceptance thresholds, and execution constraints. This paper proposes a bridge between the two research programs. Dual-Residual Driven Space Alignment (DRDSA), Pairwise Space Alignment (PSA), and Unaligned AND (UA-AND) provide candidate computational primitives for localized cooperation discovery and active intervention. Unaligned Group Differential Trees (UGDTs) organize common and differentiated residuals, while Growing Alignment Method Learning (GAML) enables qualified cooperation methods to accumulate, transfer, and evolve. Digital Handshaking Profiles, caller-side perspective mapping, progressive negotiation, and structural contracts provide interaction interfaces. The central hypothesis is that organization intelligence can grow from repeated, independently qualified cooperation rather than being entirely specified by a central planner. This hypothesis is bounded by collective feasibility, independent verification, legitimate authority, privacy, and evolutionary freedom. A synthetic Brain Unit society laboratory and a staged validation program are proposed.

**Keywords:** BUSI; Structural Intelligence; MTE; dual-space alignment; collective method learning; structural contracts; organization intelligence; autonomous cooperation.

![Planned Figure 016 — BUSI integration and open research relay](../figures/Fig-016-BUSI-Integration-and-Open-Research-Relay.png)

*Figure 016 is a planned conceptual illustration, not evidence of an implemented integration.*

## 1. Two Complementary Research Responsibilities

BUSI begins with the autonomous intelligent participant. Its research question is how a society of Brain Units can progress from simple queries to growing cooperation, collective learning, and organization. RIMTE-SI begins with the discrepancy between what is rationally proposed and what can be selected and realized under actual conditions.

The two questions meet whenever independently evolving units attempt to cooperate. A technically excellent proposal may be unacceptable, unaffordable, incompatible with another unit's interface, or impossible to execute jointly. Conversely, an easily accepted proposal may be poorly supported by evidence or may introduce future dependencies. Neither the caller nor the responding unit necessarily possesses a complete representation of the problem.

The proposed division of responsibility is:

| Research program | Primary responsibility | Candidate interface |
|---|---|---|
| DSMEI | Cross-system Calling–Echoing–Grouping | Calling drivers, perspective translation |
| BUSI | Autonomous social interaction and cooperation | Handshaking, negotiation, structural contracts |
| RIMTE-SI | Qualified alignment and intervention | Dual residuals, pairwise records, group AND |
| GAML | Learning the methods of alignment | Method assets, verification and lineage |
| EFI | Open-ended evolution | Alternative paths, exit and independent exploration |

These are complementary research responsibilities, not a claim that one repository implements the others. Their interfaces should be tested independently before integration.

## 2. Brain Units as Independently Evolving Spaces

A Brain Unit is treated here as an addressable intelligent participant with a bounded capability and governance envelope. It may be implemented by software, a specialized model, a human-assisted workflow, or a composite intelligence unit. The abstraction does not imply consciousness or unrestricted agency.

For participant i at time t, use the candidate representation:

- RS(i,t) = (O,K,M,P,E,C,V): objectives, knowledge, candidate methods, perspectives, evidence, constraints and evaluations.
- SS(i,t) = (A,B,R,T,D,G,H): acceptance, capabilities, resources, thresholds, dependencies, governance and history.

Both spaces belong to the participant's evolving state. Rational Space is not synonymous with a central authority, and Selection Space is not synonymous with a passive subordinate. Each participant can generate proposals, reject proposals, discover constraints and revise its own objectives.

A cooperation request from i to j may compare a projection of RS(i,t) with a projection of SS(j,t). The reverse request can compare RS(j,t) with SS(i,t). Additional comparisons may concern shared objectives, evidence, interface compatibility or resources. These are distinct typed relationships rather than interchangeable distances in a universal metric space.

A society-level rational proposal may itself be a temporary composite object produced by several units. Its authority, scope and provenance must be explicit. It does not automatically override the rational spaces of its contributors.

## 3. Progressive Handshaking and Caller-Side Mapping

The BUSI interaction model provides a natural entry point for alignment. A Digital Handshaking Profile (DHP) should expose only the information necessary for a qualified interaction: identity, schema and interface versions, capability descriptors, Localization Perspectives, accepted request types, evidence references, disclosure policies and relevant constraints.

The caller bears the initial responsibility for translating its calling perspective into the responder's advertised localization perspectives. The responder may return a correction, reject the mapping, request clarification, or offer a different interface. Caller-side responsibility is not permission to infer private state or to impose a semantic interpretation.

A candidate progressive protocol is:

1. Greeting and discovery: exchange minimal public capability descriptors.
2. Qualified inquiry: propose a typed comparison and negotiate its scope.
3. Calling and echoing: obtain relevant responses, conditions, uncertainty and alternatives.
4. Negotiation: localize residuals and propose interventions or revised terms.
5. Commitment: obtain independent authorization and establish a structural contract.
6. Execution and verification: perform only the authorized actions and record outcomes.
7. Learning and renewal: retain permitted method evidence, revise or terminate the contract.

This sequence elaborates the BUSI Protocol ABC idea of progressive interaction. It is not a mandatory linear workflow. A low-cost inquiry may end after discovery; an existing trusted relationship may reuse a still-valid comparison contract. A material version change may require renewed handshaking.

The DSMEI Calling–Echoing–Grouping mechanism can support discovery without requiring every participant to compare itself with every other participant. Echoes are candidate evidence, not automatically qualified facts. Silence, refusal and lack of disclosure must remain distinct from a negative capability assertion.

## 4. Three Composable Alignment Primitives

### 4.1 ALG-001: Dual-Residual Driven Space Alignment

For a qualified comparison, let X and Y be comparable projections of the relevant spaces. Under a finite set-based MVP contract:

```
CCC = X intersect Y
R_RS = X minus CCC
R_SS = Y minus CCC
```

Only confirmed presence and absence support these residuals. Unknown, stale and non-applicable information remains separately represented.

R_RS may expose a desirable capability that the prospective partner cannot currently supply. R_SS may expose a capability, constraint or local insight that the original proposal omitted. Both residual directions can drive learning. The four intervention families are Rational Space Intervention (RSI), Selection Space Intervention (SSI), Cross-Space Translation (CST), and Intermediate Structure Generation (ISG).

For example, a caller requesting a real-time service may discover that a partner supports only batch execution. The caller might revise its objective, the partner might voluntarily improve its capability, both might agree on a translation adapter, or an intermediate buffered service might be generated. No residual direction determines the intervention target by itself.

### 4.2 ALG-002: Pairwise Space Alignment

A Pairwise Alignment Record (PAR) preserves the relationship identity, pinned space versions, comparison contract, mapping, qualified CCC, directional residuals, evidence, dependencies and intervention history. Several PARs may connect the same participants under different perspectives.

The society is therefore a typed multigraph of independently evolving spaces. A PAR is an intelligence asset, not merely a scalar compatibility score. It can retain relationship-specific learning without requiring either participant to surrender its internal representation.

### 4.3 ALG-003: Unaligned AND

A Pairwise Alignment Group (PAG) selects a nonempty set of qualified PARs under a common group comparison contract c. For a selected residual direction and type, define:

```
CommonUnaligned(G,c) = intersection of U(e,c) for every e in G
```

Here U(e,c) contains only confirmed unaligned canonical residual keys. An aligned member disproves strict all-member commonality; unknown evidence prevents confirmation; non-applicability requires explicit scope handling. An unqualified requested member must not silently disappear from the group.

The result is a residual-level CCC. It is not proof of a common cause, a common intervention method, or collective execution feasibility. Each of these requires independent qualification.

The three algorithms may be called separately or composed dynamically. A society need not execute all three for every interaction.

## 5. From Pairwise Cooperation to Collective Organization

Repeated pairwise interactions may reveal a common need: a shared interface, an evidence verification service, a resource pool, or a translation method. A common residual is a useful discovery signal for such opportunities.

The proposed organization growth sequence is:

- Local interaction discovers a qualified cooperation opportunity.
- Repeated interactions produce persistent PARs.
- A qualified PAG identifies common residuals.
- Independent diagnosis distinguishes shared and local causes.
- Candidate shared methods are generated and qualified.
- A minimal sufficient coalition establishes a bounded structural contract.
- Verified cooperation produces reusable method intelligence.
- Repeated useful cooperation may justify a durable organization.

This is a candidate bottom-up route, not a necessary history of every organization. Existing organizations, central planning and externally specified roles remain legitimate alternatives and comparison baselines.

A minimal sufficient coalition is a set of willing, authorized participants satisfying the relevant execution and governance conditions. It need not be a majority or the smallest possible set by cardinality. MTE means Minimal Threshold Evolution: the relevant question is whether a qualified transition can enter reality, not whether the coalition is globally optimal or the intervention is minimally different.

A group formed for residual analysis is not automatically a coalition. A coalition is not automatically an organization. Durable organization requires additional evidence of continuing purpose, authority, resource commitments, maintenance responsibilities and exit conditions.

## 6. UGDT and Distributed Organization Intelligence

Under a fixed group comparison contract, a subgroup H contained in G satisfies C(G) subseteq C(H), where C denotes the strict common unaligned set. Its differential is D(H|G) = C(H) minus C(G).

An Unaligned Group Differential Tree can organize full-group, subgroup and local residuals. A node can reference shared diagnosis methods, candidate interventions, qualification records and learning history. It need not physically execute those methods. Specialized Brain Units may be called through qualified interfaces.

For overlapping groups, a DAG or several linked trees may be more appropriate. Differential information then belongs to the parent–child edge. Shared evidence must be deduplicated by provenance rather than counted once per path.

A structural hierarchy of commonality must not be confused with a hierarchy of command. A root node representing a common residual does not thereby acquire authority over its descendants. Structural inheritance may be exact under the comparison contract; method inheritance remains weak or conditional; execution authority is independently granted.

Group formation itself is a learning problem. Enumerating every nonempty subset of n members requires 2^n - 1 candidates. An MVP should use bounded groups, residual-to-member postings, known relationships and resource dependency indexes. Group creation should be justified by expected learning or intervention value relative to maintenance and coordination cost.

## 7. Structural Contracts and Collective Qualification

A structural contract is a machine-readable cooperation agreement linked to the actual participants and qualified methods. It should distinguish proposals, conditional commitments and active obligations. Its existence is not by itself proof of legal enforceability.

A candidate contract contains:

| Field | Responsibility |
|---|---|
| Identity and version | Stable reference and revision history |
| Parties and roles | Authorized participants and responsibilities |
| Scope and purpose | Bounded cooperation objectives |
| Method references | Qualified method versions and local adaptations |
| Preconditions | Evidence, resource and dependency requirements |
| Commitments | Explicit obligations and resource allocations |
| Verification | Independent outcome and failure criteria |
| Governance | Disclosure, authority, dispute and change rules |
| Lifecycle | Expiry, renewal, rollback and exit |
| Debt ledger | Deferred obligations and affected parties |

Pairwise qualification is necessary but may not be sufficient for joint execution. A resource can satisfy each pair independently while failing the sum of concurrent demands. Higher-order alignment residuals should represent such conflicts rather than forcing them into an incorrect pairwise interpretation.

Mandatory legal, safety, privacy and authorization conditions are hard gates. PASS, FAIL and UNKNOWN should be distinguished. Only qualified proposals may enter compensatory scoring; an attractive expected benefit cannot compensate for a failed mandatory gate.

## 8. A Candidate Society Cooperation Loop

```text
INPUT: authorized calling request, participant profiles, budget
1. Discover candidate partners through qualified Calling–Echoing.
2. Negotiate comparison contracts and map relevant perspectives.
3. Create or refresh versioned PARs using ALG-001 and ALG-002.
4. Localize dual residuals; preserve unknowns and refusals.
5. Form bounded qualified PAGs when commonality is relevant.
6. Apply ALG-003; organize useful results in UGDT nodes.
7. Localize causes and retrieve or generate intervention methods.
8. Qualify each local method and the proposed coalition jointly.
9. If a gate is unknown, request a permitted low-cost probe.
10. If a gate fails, revise, defer, or abandon the proposal.
11. Obtain explicit commitments and execution authorization.
12. Execute within the structural contract and resource limits.
13. Verify outcomes independently; record failures and burdens.
14. Update affected spaces, PARs, groups and method assets.
15. Requalify inherited methods and preserve alternative paths.
OUTPUT: verified outcomes, updated intelligence assets, open residuals
```

The loop is event-driven. It can stop at any stage without interpreting nonparticipation as failure. The generation, execution and verification responsibilities should remain logically independent, even if a small MVP uses one process to simulate them.

A learning controller may improve partner discovery, mapping, diagnosis, group formation and intervention selection. It must not autonomously weaken mandatory governance conditions or expand execution authority.

## 9. Bottom-Up Laboratory: A Four-Unit Analytics Society

Consider four synthetic Brain Units: A (research analytics), B (data validation), C (forecasting), and D (reporting). Each is independently governed. A temporary shared proposal requests certified analytics capability. The following table describes qualified RS-originating residuals relative to the proposal; U means confirmed unaligned, A means confirmed aligned, and ? means unknown.

| Residual | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | ? |
| Evidence controls | A | U | A | U |

The full-group AND contains certified compute. The AC subgroup additionally shares interface incompatibility; BD additionally shares evidence-control gaps. D's unknown interface status cannot be treated as alignment or confirmed nonalignment.

Diagnosis then establishes that A and C lack certified capacity, B has sufficient hardware but lacks certification, and D's underlying cause remains unknown. The full-group residual does not justify buying hardware for all four units. A and C may explore a shared resource service; B may use a certification method; D may authorize a diagnostic probe.

Suppose A needs six capacity units and C needs five concurrently. A shared service has ten units. Both individual checks pass, but the collective demand is eleven. The group must obtain an additional unit, negotiate a verified non-overlapping schedule, or choose independent execution. No shared execution contract should be activated until the collective condition passes.

For a separate cost comparison, independent interventions for A and C cost 16 units in total. A candidate shared intervention costs 14 plus coordination cost k. Its potential saving is 2 - k, conditional on equivalent service, all qualification gates passing, and no uncounted future burden. At k = 1, the saving is one unit. At k = 3, independent intervention is cheaper. These numbers are illustrative and not empirical measurements.

Even if joint execution is rejected, A and C may retain a shared diagnostic or capacity-planning method. B's certification experience may later provide a method seed for another unit. D's eventual diagnosis may change the group organization. The society can learn without requiring a single uniform solution.

## 10. Collective Learning and Mother–Child Cooperation Methods

Collective intelligence refers here to the ability of multiple units to produce a useful result together. Collective method learning additionally requires durable, qualified improvement in how future cooperation is discovered, organized and verified.

A reusable cooperation method may contain a problem signature, applicability envelope, method core, adaptation interface, execution and verification contracts, evidence, counterexamples and lineage. A mother method can generate local child methods. Conversely, independently verified child methods may support abstraction of a new mother method.

Three sharing modes remain independent: knowledge sharing, method sharing and execution sharing. A society may share diagnosis knowledge without sharing data, share a method without sharing execution resources, or execute a common service under a specific contract. Data access must be separately authorized.

Weak inheritance supports downward, upward and lateral learning. Evidence from one unit is a candidate for another unit, not a universal certificate. Negative outcomes and failed transfers should be retained with context and disclosure permission. A method registry should distinguish proposed, locally verified, transfer-candidate and retired assets.

The proposed GAML loop learns not only intervention methods but also partner discovery, handshaking, translation, qualification, coalition formation and learning-control methods. The learning objective is not merely a higher acceptance rate. It is improved verified cooperation and method production within legitimate constraints.

## 11. Threshold Debt and Evolutionary Freedom

An easily adopted cooperation arrangement may defer maintenance, migration or resource obligations. Such Threshold Debt should be attributed to the responsible party and tracked across contract revisions. Transferring a burden to another participant does not eliminate it. Mandatory conditions cannot be converted into debt to bypass qualification.

MTE Lock-In may arise when a useful initial shared service becomes difficult to replace. A society should retain portable interfaces, alternative providers or methods, independent exploration, and legitimate exit mechanisms where feasible. Reversibility and portability have costs and should be evaluated explicitly rather than assumed free.

Current CCC and future residuals can coexist. A shared interface may be aligned today while creating a future migration residual. Temporal PARs and group residuals can expose common dependency risks and support shared migration methods.

Evolutionary freedom does not mean freedom from commitments. It means preserving meaningful opportunities for lawful revision, refusal, exit and independent growth under transparent commitments. A reduction in disagreement achieved through suppression is not qualified alignment growth.

## 12. Engineering Representation and Incremental Maintenance

A minimal candidate cooperation record could be represented as follows:

```json
{
  "contract_id": "COOP-AC-001",
  "version": 1,
  "status": "PROPOSED",
  "participants": ["A", "C"],
  "group_ref": "PAG-AC@1",
  "comparison_contract": "CERT-COMPUTE@1",
  "method_ref": "CAPACITY-SHARING@1",
  "local_qualification": {"A": "PASS", "C": "PASS"},
  "joint_capacity": {"required": 11, "available": 10, "status": "FAIL"},
  "execution_authority": "NONE",
  "verification_ref": "VERIFY-CAPACITY@1",
  "debt_ledger": [],
  "exit_policy": "NEGOTIATED_BEFORE_ACTIVATION"
}
```

This example intentionally remains proposed. The failed collective gate prevents activation. The empty debt ledger means no entries have yet been recorded, not proof that no future debt exists.

For sparse qualified residual sets, group intersection can use hash sets or support counters with expected linear work in the projected entries. Updating a changed key across b affected groups costs expected O(b) counter operations, excluding mapping, evidence qualification, dependency traversal and downstream verification. Full recomputation is an appropriate correctness oracle for the MVP.

Reverse indexes from participants to PARs, PARs to groups, and methods to contracts support localized invalidation. A material capability or permission change should invalidate dependent qualification records before new execution. Versioned snapshots and atomic publication prevent a group result from mixing incompatible states.

## 13. Validation Roadmap

The first implementation should use simulated participants and reversible actions, not live organizational authority. Compare the canonical RIMTE-SI baselines under identical task sequences and information budgets:

| Baseline | Configuration |
|---|---|
| G0 | Global re-optimization |
| G1 | Independent pairwise matching |
| G2 | Dual-residual driven alignment |
| G3 | Pairwise alignment plus Unaligned AND |
| G4 | Growing alignment method learning |

Use an additional fixed-protocol BUSI ablation to isolate the value of progressive handshaking and persistent cooperation records. Hold mandatory governance gates constant across all comparisons.

Measure verified task quality, total computation and intervention costs, coordination overhead, method transfer success, collective feasibility violations, unresolved unknowns, threshold debt and meaningful alternative paths. Report both initial and repeated-task performance. Separate discovery and mapping improvements from substantive capability growth and scope changes.

Proposed testable hypotheses:

- H23-1: qualified progressive handshaking reduces unnecessary comparison and disclosure costs relative to exhaustive discovery without unacceptable loss of useful partners.
- H23-2: group residual localization reduces repeated diagnosis and method-generation costs when genuine commonality exists, after coordination overhead is included.
- H23-3: persistent qualified method assets improve held-out cooperation performance relative to independent rediscovery.
- H23-4: independent collective qualification reduces joint resource conflicts relative to pairwise-only qualification.
- H23-5: explicit portability, exit and debt accounting preserve more feasible future alternatives under changing conditions, at a measurable lifecycle cost.

Counterexamples include incompatible semantics, different causes behind identical residuals, adversarial or stale echoes, scarce shared resources, excessive registry overhead, and environments where central optimization is more economical. A failed hypothesis should narrow the applicability envelope rather than be hidden by changing the benchmark.

## 14. Open Research Relay

For MBA researchers, the proposed laboratory can be translated into supplier cooperation, interdepartmental services, alliance negotiation and organizational change. Their contribution is realistic constraints, competing objectives, institutional knowledge and independent outcome evaluation.

For AI engineers, the contribution is executable profile exchange, typed mapping, versioned PARs, group operators, method registries, qualification gates and reproducible benchmarks. The two groups can cooperate through the Management Method Asset interface proposed in RIMTE-022.

Open questions include how to discover useful partners under limited disclosure, how to learn trustworthy perspective mappings, how to identify higher-order resource conflicts economically, how to govern shared method assets, and how to preserve independent exploration without excessive fragmentation. The architecture should also be compared with multi-agent systems, distributed constraint optimization, coalition formation, contract-net protocols, organizational learning and mechanism design. This paper does not claim novelty over those literatures without a systematic comparison.

## 15. Conclusion

RIMTE-SI offers BUSI a candidate computational foundation for qualified cooperation discovery and active alignment. BUSI offers RIMTE-SI a social and organizational environment in which alignment methods can be repeatedly exercised, challenged and learned.

The central research opportunity is the transition from isolated intelligent cooperation to collective method intelligence, and from collective method intelligence to growing organization intelligence. Organization should be treated as an evolving intelligence structure, not merely a fixed arrangement of agents or a central optimization result.

> Let cooperation grow from qualified commonality, let differences remain independently intelligent, and let verified experience become the seed of the next generation of organization.

The proposed architecture is a research hypothesis. No implementation, empirical benchmark, or proof of general superiority is reported here.

## 16. Repository Navigation

- [RIMTE-013 — Pairwise Space Alignment](RIMTE-013-Pairwise-Space-Alignment.md)
- [RIMTE-015 — Unaligned AND](RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md)
- [RIMTE-017 — Unaligned Group Differential Trees](RIMTE-017-Unaligned-Group-Differential-Trees.md)
- [RIMTE-019 — Growing Alignment Method Learning](RIMTE-019-Growing-Alignment-Method-Learning.md)
- [RIMTE-020 — Threshold Debt, Lock-In and Evolutionary Freedom](RIMTE-020-Threshold-Debt-Lock-In-and-Evolutionary-Freedom.md)
- [RIMTE-022 — From Management Knowledge to AI-Native Intelligence](RIMTE-022-From-Management-Knowledge-to-AI-Native-Intelligence.md)
- Planned companion: [SPEC-012 — Growing Alignment Learning Loop](../specs/SPEC-012-Growing-Alignment-Learning-Loop.md)
- Planned laboratory: [EX-011 — Brain Unit Society and Shared Residuals](../examples/EX-011-Brain-Unit-Society-and-Shared-Residuals.md)
- Next: [RIMTE-024 — Comparative Advantages, Open Residuals and Research Relay](RIMTE-024-Comparative-Advantages-Open-Residuals-and-Research-Relay.md)
