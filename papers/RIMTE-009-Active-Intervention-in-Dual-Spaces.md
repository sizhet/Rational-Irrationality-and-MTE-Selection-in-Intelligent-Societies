# RIMTE-009 — Active Intervention in Dual Spaces

**Research program:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0 | **Part B:** Dual-Space Structural Representation  
**Status:** Proposed research architecture; implementation and empirical validation pending.

## Abstract

The discovery of a difference does not itself supply the intelligence needed to resolve it. Rational Space (RS) and Selection Space (SS) may differ because of incomplete knowledge, incompatible representations, unavailable resources, conflicting objectives, or legitimate differences in autonomous preferences. This paper proposes an active intervention architecture that converts qualified directional residuals into localized opportunities for structural learning. Four intervention families are distinguished: rational-space intervention, selection-space intervention, cross-space translation, and intermediate-structure generation. Intervention generation, execution, and verification are separated so that methods can be independently evaluated, inherited, adapted, and improved. Minimal Threshold Evolution (MTE) supplies a qualification principle for feasible transitions, while evolutionary freedom constrains the use of alignment as an objective. The architecture provides the intervention interface for Dual-Residual Driven Space Alignment (DRDSA), Pairwise Space Alignment (PSA), and Unaligned AND (UA-AND). A synthetic enterprise example illustrates the distinction between shared residuals, shared causes, and reusable interventions. All proposed comparative advantages remain hypotheses.

**Keywords:** Structural Intelligence, active intervention, dual residuals, MTE, method learning, perspective mapping, growing alignment, Brain Unit societies.

## 1. From observation to active structural intelligence

RIMTE-006 establishes independently evolving Rational and Selection Spaces. RIMTE-007 establishes qualified comparison contracts. RIMTE-008 organizes commonality and directional residuals. The next responsibility is to determine what can legitimately and effectively be changed.

A conventional matching system may return a similarity score, a discrepancy list, or a recommendation. An active structural intelligence system must additionally discover interventions, determine their applicability, qualify their execution conditions, observe their consequences, and retain reusable method intelligence.

A residual is therefore neither an instruction nor a defect by definition. It is a localized research opportunity. A rational-side residual may represent unrealized value, an infeasible demand, or an incorrectly specified objective. A selection-side residual may represent missing local knowledge, an alternative method, or a legitimate preference. The intervention target must be discovered rather than inferred solely from residual direction.

> The objective is not to make reality obey rationality or rationality surrender to reality, but to learn methods through which both can grow together.

![Fig-005 — Four Families of Active Intervention](../figures/Fig-005-Four-Families-of-Active-Intervention.png)

*Planned figure: the four intervention families and their common qualification and verification interfaces.*

## 2. Intervention as an independent structural object

Let the system state be

$$s_t=(RS_t,SS_t,\Phi_t,L_t,G_t),$$

where $\Phi_t$ contains versioned comparison contracts, $L_t$ contains method and evidence records, and $G_t$ contains governance and dependency constraints. An intervention $h$ proposes a transition on a declared subset of this state:

$$s_{t+1}\sim T_h(\cdot\mid s_t).$$

The probabilistic notation acknowledges uncertain outcomes. A deterministic implementation is a special case. The proposal, authorization, execution, and observed transition are distinct records.

An intervention object contains its target, triggering residual, applicability conditions, predicted effects, resource requirements, responsible actor, authorization requirements, verification plan, and recovery conditions. It must also declare which other spaces or participants could be affected.

An intervention method is a reusable template; an intervention instance is a contextual application of that template. The success of one instance does not establish universal applicability of the method.

## 3. Four families of intervention

### 3.1 Rational Space Intervention (RSI)

RSI changes the rational representation, evaluation, or candidate method portfolio. It is appropriate when the rational model omits relevant evidence, underestimates constraints, or excludes valuable local alternatives.

Typical operations include incorporating local knowledge, revising a cost model, splitting an objective into independently verifiable objectives, adding a candidate method, or revising a decision horizon. A selection-side residual can trigger RSI, but so can a rational-side residual that exposes an unrealistic requirement.

RSI must not simply lower standards to make adoption statistics look better. Changes to safety requirements, rights, or hard constraints require their own legitimate review. Preserve the previous model and record why the new version is preferable.

### 3.2 Selection Space Intervention (SSI)

SSI changes actual feasibility conditions: capability, resources, coordination, interface readiness, or informed willingness. Examples include training, providing a compatible adapter, sharing infrastructure, reducing switching costs, and arranging voluntary cooperation.

The distinction between informing a participant and manipulating a participant is essential. Acceptance is not a variable that the system is entitled to maximize without restriction. Refusal, withdrawal, and disagreement remain valid outcomes. A resource subsidy must disclose its funding and downstream obligations.

SSI is qualified by actual capability and execution evidence, not by a promise that the participant will eventually comply.

### 3.3 Cross-Space Translation (CST)

CST improves the comparison and communication interface without necessarily changing either underlying substantive space. It can translate units, reconcile schemas, expose assumptions, explain a method in a local vocabulary, or establish a qualified comparison contract.

A mapping residual is a natural trigger for CST. An evidence residual may instead require measurement or observation before translation is possible. Translation must preserve uncertainty and identify information loss. It cannot manufacture agreement by merging semantically distinct concepts.

CST can be implemented as a secondary intelligence structure with its own method registry, qualification history, and offline learning process. Caller-side mapping in DSMEI and BUSI provides a related responsibility-allocation pattern: a caller may bear the cost of translating its request while the receiving unit retains authority over its own state.

### 3.4 Intermediate Structure Generation (ISG)

ISG creates a new structure that makes an otherwise inaccessible transition feasible. Examples include a pilot environment, compatibility layer, temporary coordination unit, staged contract, or shared service.

Unlike direct adaptation, ISG expands the candidate structure space. It may affect RS, SS, and their interfaces simultaneously. A pilot can reveal new evidence, build capability, and revise the rational evaluation of a full deployment.

Intermediate structures need explicit lifecycle conditions. A temporary adapter may become a permanent burden; a pilot may create lock-in; a shared service may concentrate power. Qualification must include maintenance, retirement, portability, and ownership.

The four families are composable, not mutually exclusive. A compound intervention should identify its component responsibilities and dependencies rather than conceal them under a single score.

## 4. Residual-to-intervention dispatch

The direction of a residual identifies its origin, not its cause or mandatory intervention target. A practical dispatch table is:

| Residual diagnosis | Candidate family | Required evidence |
|---|---|---|
| Missing local constraint in RS | RSI | Valid local constraint and scope |
| Insufficient execution capability | SSI or ISG | Capability measurement and resource availability |
| Incompatible units or schemas | CST | Qualified semantic and metric mapping |
| Missing observation | Evidence acquisition before dispatch | Measurement authorization and reliability |
| Infeasible all-at-once transition | ISG | Feasible intermediate states and exit plan |
| Legitimate disagreement | Preserve or negotiate voluntarily | Participant preferences and governance |
| Unknown cause | Diagnostic probe | Bounded cost and uncertainty reduction |

This table is a seed for method learning, not an exhaustive rule system. A residual may have multiple causes, and multiple interventions may be required. Diagnostic probes should be proportionate and authorized.

## 5. Intervention Method Localization

A directional residual differential tree provides a coarse-to-fine index over qualified residuals. Each node may hold candidate methods, applicability signatures, exclusion conditions, prior outcomes, and links to professional Brain Units or FIUs.

Localization begins at a relevant ancestor and progressively specializes according to the residual's type, context, scale, and constraints. Positive CCC can retrieve reusable conditions; negative or exclusion evidence can remove incompatible candidates before expensive evaluation.

For example, a resource-shortfall node may retrieve resource sharing, workload reduction, and staged deployment. A child node representing certified compute capacity can exclude methods that offer uncertified hardware. A local governance constraint may exclude cross-border hosting even if the parent method worked elsewhere.

Weak inheritance from an ancestor is a proposal mechanism, not a qualification certificate. Each inherited method must pass local checks. Failed candidates and their exclusion reasons should remain available for subsequent learning.

## 6. MTE qualification and intervention scoring

MTE means Minimal Threshold Evolution, not Method Evolution and Transfer (MET). Here it refers to the sufficient entry conditions for a viable evolutionary transition, not necessarily the smallest geometric change or cheapest action.

For intervention $h$, define a set of mandatory predicates $q_j(h,s)$ for authorization, safety, execution resources, dependency readiness, and verification readiness. An intervention is eligible only when all required predicates are established:

$$Eligible(h,s)=\bigwedge_j [q_j(h,s)=\mathrm{PASS}].$$

UNKNOWN is not PASS. A bounded diagnostic action may have its own independent qualification even when the substantive intervention remains unknown.

For eligible candidates, a proposed Scoring Tree may organize expected qualified alignment gain, rational value, feasibility growth, cost, risk, uncertainty, reversibility, and learning value. A simple baseline is

$$S(h)=\frac{\mathbb{E}[\Delta A_q(h)]}{C(h)+\lambda R(h)+\epsilon},$$

where $A_q$ measures qualified effective alignment on a fixed evaluation scope, $C$ and $R$ are normalized nonnegative cost and risk terms, and $\epsilon>0$. The ratio is illustrative and cannot replace hard constraints or a multi-objective decision. It can favor trivial cheap gains, so compare absolute benefits, opportunity costs, and longer-horizon effects as well.

When scope or objectives change, report both a fixed-reference comparison and the revised evaluation. Otherwise deleting a difficult requirement could be mistaken for genuine alignment growth.

## 7. Generation, execution, and verification

Separate three responsibilities:

- **Generation:** retrieve, adapt, compose, or propose intervention methods, including candidates from LLMs and specialized Brain Units.
- **Execution:** apply only authorized, qualified instances within declared resource and effect boundaries.
- **Verification:** independently assess outcomes against predeclared acceptance criteria, record adverse effects, and determine retention, revision, or recovery.

The generator cannot certify its own proposal merely by describing a plausible outcome. The executor cannot redefine success after acting. Verification may use a separate unit, a deterministic test, or an independently auditable evidence process appropriate to the risk.

A failed intervention may yield valuable method intelligence, but its harmful effects cannot be excused by learning value. Recovery may require compensation rather than rollback when effects are irreversible.

## 8. Growing transition paths

An initially unavailable target method can become feasible through a sequence of qualified transitions:

$$s_0\xrightarrow{h_1}s_1\xrightarrow{h_2}\cdots\xrightarrow{h_k}s_k.$$

Each step has its own MTE qualification and verification. The next step is replanned from observed state rather than assumed from a predicted trajectory. Intermediate structures may expose new objectives or invalidate the original target; the path must allow revision and termination.

Path selection should consider cumulative cost, maintenance burden, dependencies, irreversible effects, and the value of preserved alternatives. Greedy local improvement does not guarantee a globally beneficial path. A low entry threshold may hide substantial future obligations, creating Threshold Debt or MTE Lock-In.

## 9. Integration with the three core algorithms

**ALG-001 — DRDSA:** localize a qualified directional residual, retrieve intervention candidates, qualify and score them, execute an authorized instance, and update the affected structures and residuals.

**ALG-002 — PSA:** maintain pair-specific mapping, residual, intervention, and verification records. A change to a shared RS invalidates dependent comparisons across affected pairs. Independent pairwise execution does not establish group-level feasibility.

**ALG-003 — UA-AND:** identify confirmed common residuals across a qualified group of pairwise records. A common residual may justify shared diagnosis or method generation, but common cause and common intervention applicability require separate qualification. Shared execution is allowed only after group-level dependency, resource, and governance checks.

These algorithms are composable. A local problem need not invoke group organization; a group discovery can dispatch independent local instances instead of a centralized intervention.

## 10. Candidate engineering contract

```json
{
  "method_id": "IM-ADAPTER-001",
  "version": "0.1.0",
  "family": "INTERMEDIATE_STRUCTURE_GENERATION",
  "trigger": {"type": "interface_capability_gap", "direction": "RS_ORIGIN"},
  "targets": ["SS.capabilities", "mapping.contract"],
  "preconditions": ["schema_access_authorized", "sandbox_available"],
  "exclusions": ["prohibited_data_transfer"],
  "predicted_effects": ["qualified_interface_readiness"],
  "resource_budget": {"engineering_hours": 16},
  "verification": {"test": "contract_conformance", "required_pass_rate": 1.0},
  "recovery": {"strategy": "disable_adapter_and_restore_prior_route"},
  "status": "CANDIDATE"
}
```

The record is illustrative, not a finalized schema. Production records also require pair and state versions, evidence references, actor identities or roles, explicit authorization, affected dependencies, uncertainty, and an execution-instance identifier. A pass rate of 1.0 applies only to the declared test suite and does not imply universal correctness.

## 11. Reference procedure

```text
ACTIVE_INTERVENTION(pair, residual, budget):
    require current qualified comparison contract
    if residual is UNKNOWN or stale:
        return propose_qualified_diagnostic_probe(residual)
    diagnosis = localize_causes(residual, pair.evidence)
    candidates = retrieve_and_generate(diagnosis, pair.context)
    candidates = apply_exclusions(candidates, pair.constraints)
    eligible = qualify_MTE(candidates, pair.state, budget)
    if eligible is empty:
        return preserve_residual_and_record_open_conditions()
    proposal = select_with_scoring_tree(eligible)
    if not authorized(proposal):
        return preserve_residual_and_record_decision()
    require current_versions_and_dependency_checks(proposal)
    outcome = execute_bounded_instance(proposal)
    evidence = independently_verify(outcome, proposal.criteria)
    if evidence.requires_recovery:
        apply_authorized_recovery(proposal)
    update_affected_state_from_observations(evidence)
    invalidate_dependent_comparisons()
    recompute_qualified_residuals()
    record_method_outcome_and_scope(evidence)
    return evidence
```

This procedure omits concurrency control, distributed transactions, and domain-specific safety implementation. It is a reference for SPEC-005 and SPEC-006 rather than executable production code.

## 12. Bottom-up MBA laboratory: shared analytics platform

### Story

An enterprise proposes a shared analytics platform. Finance, operations, and customer service have independently maintained workflows. The rational model expects improved reporting consistency, but deployment requires local capability and legitimate data governance.

### Initial qualified observations

| Pair | Confirmed residual | Local condition |
|---|---|---|
| RS–Finance | Certified interface missing | Legacy ledger schema |
| RS–Operations | Certified interface missing | Legacy production schema |
| RS–Customer Service | Certified interface missing | Vendor API restrictions |

All three pairs share a residual label. They do not necessarily share a cause. Finance and operations may reuse a schema adapter framework; customer service may require a vendor-approved connector. Suppose finance also identifies an omitted audit retention requirement. This selection-side residual calls for RSI rather than pressure to accept the original design.

### Rules and interventions

1. Revise RS to incorporate the verified audit requirement (RSI).
2. Establish explicit semantic and unit mappings (CST).
3. Train local operators and provide test resources (SSI).
4. Build a shared adapter framework for the qualified subgroup, with separate local configurations (ISG).
5. Keep the vendor-restricted pair separate until its connector is independently qualified.

### Illustrative cost calculation

Assume two independent adapters would each require 24 engineering hours. A shared framework requires 20 hours plus 8 hours of local adaptation per department. Under these synthetic assumptions, the subgroup cost is 36 rather than 48 hours, a saving of 12 hours or 25%. If shared coordination and additional testing exceed 12 hours, the nominal advantage disappears. The third department is excluded from both sides of this comparison.

The example demonstrates why residual-level CCC is a discovery mechanism, not an automatic proof of reuse economy.

### Verification

Measure interface conformance, audit retention, operator capability, actual maintenance cost, and voluntary readiness. Recompute the pairwise records only after observed outcomes. A successful technical interface does not establish acceptance or organizational readiness by itself.

## 13. Growing intervention method intelligence

Each verified instance contributes a method-learning record: initial residual signature, context, candidate generation source, qualification results, actual cost, observed effects, counterevidence, and applicable scope.

A mother method may generate child methods specialized to local constraints. Weak inheritance proposes applicability; local verification establishes it. Repeated successes may justify broader qualification, while failures refine exclusion conditions. A method registry should retain negative evidence and distinguish independent replications from repeated observations of the same event.

Offline learning may discover useful method clusters, mapping candidates, or scoring weights. Online differential-tree localization can dispatch a small candidate set using current conditions. Learned scores remain subordinate to mandatory qualification and authorization.

The learning loop is not complete until the system can demonstrate improved method selection on held-out situations rather than merely accumulate records.

## 14. Computational economy and invalidation

For $N$ indexed residual records and $k$ retrieved candidates, a balanced index may support lookup in approximately $O(\log N+k)$ under favorable assumptions. This is not a general bound for semantic search, diagnosis, or arbitrary differential trees. Qualification and verification costs may dominate retrieval.

If an intervention changes only a small dependency neighborhood, incremental maintenance can avoid recomputing unrelated comparisons. However, shared resources, revised objectives, or mapping changes may invalidate many pairs. The worst case may require global recomputation.

Benchmark the total cost of localization, mapping, qualification, execution, verification, coordination, and maintenance. Reporting only retrieval latency would overstate the architecture's comparative advantage.

## 15. Failure modes and evolutionary freedom

| Failure mode | Safeguard |
|---|---|
| Suppressing disagreement to increase alignment | Preserve refusal, exit, dissent, and independent branches |
| Treating missing evidence as a confirmed residual | Explicit UNKNOWN state and qualified observation |
| Transferring a method solely because residual labels match | Independent cause and applicability qualification |
| Optimizing a short-term threshold while deferring costs | Threshold Debt accounting and lifecycle evaluation |
| Reusing stale comparison results | Versioned dependency invalidation |
| Shared intervention exhausting a common resource | Group-level feasibility and scheduling checks |
| Generator self-certifying success | Independent verification and auditable criteria |

Alignment is valuable only within legitimate objectives and constraints. Some residuals should remain unresolved. A system that preserves a justified disagreement may be more intelligent than one that reports perfect agreement.

## 16. Testable hypotheses and benchmark design

- **H9.1 — Localization economy:** residual-indexed intervention retrieval reduces total evaluation cost relative to global candidate search at comparable verified outcome quality. Test both sparse and dense dependency changes.
- **H9.2 — Responsibility separation:** explicit diagnosis and four-family dispatch reduce wrong-target interventions relative to selection-space-only adaptation. Include cases where RS is incorrect and mapping is invalid.
- **H9.3 — Staged feasibility:** qualified intermediate structures increase attainable long-horizon value relative to direct deployment in selected threshold-constrained tasks. Include cases where staging adds unnecessary overhead or lock-in.
- **H9.4 — Method reuse:** qualified subgroup reuse reduces total intervention cost relative to independent pairwise execution. Include shared-residual/different-cause counterexamples and resource conflicts.

Use the repository's G0–G4 benchmark progression: global re-optimization, independent pairwise matching, DRDSA, PSA plus UA-AND, and growing alignment method learning. Hold initial information and resource budgets comparable. Report realized alignment, computational and intervention economy, reuse, collective feasibility, evolutionary freedom, and learning efficiency. Use repeated trials and held-out contexts where appropriate. No benchmark results are claimed here.

## 17. Open research relay

MBA researchers can identify actual intervention responsibilities in strategy execution, product adoption, organizational change, supply chains, and negotiation. Their contribution includes realistic costs, institutional constraints, and counterexamples to simplistic alignment objectives.

AI engineers can implement versioned intervention records, residual indexes, qualification gates, independent verification, and method-learning loops. A minimal prototype should begin with deterministic finite structures before introducing learned mapping or proposal generation.

Joint research should ask whether an intervention improves the underlying capability of a society to cooperate and learn, rather than merely improving a static matching score. Important open questions include causal diagnosis, multi-party authorization, delayed effects, conflicting interventions, and the valuation of preserved alternatives.

## 18. Conclusion

Active intervention supplies the bridge from dual-space representation to growing dual-space intelligence. Four intervention families distribute the responsibility for change across rational models, actual selection conditions, translation interfaces, and newly generated intermediate structures. MTE qualification controls entry into feasible transitions; independent verification supplies evidence for method learning. Pairwise organization and Unaligned AND enable potential reuse without eliminating local qualification or autonomy.

The intended achievement is not a permanently aligned society. It is a society capable of discovering, qualifying, executing, verifying, and improving its own methods of alignment while retaining the freedom to disagree and evolve.

## Related research and navigation

Internal conceptual foundations: RIMTE-006 through RIMTE-008; follow-up RIMTE-010 through RIMTE-012; SPEC-005 and SPEC-006; EXT-003, EXT-004, EXT-005, and EXT-007. Related SI programs include SISL, DSMEI, BUSI, NCII, EFI, and MET. These are architectural connections, not evidence of validated performance.

External conceptual context includes Herbert A. Simon, *A Behavioral Model of Rational Choice* (1955); Chris Argyris and Donald A. Schön, *Organizational Learning* (1978); and Elinor Ostrom, *Governing the Commons* (1990). These references are orientation points, not claims of equivalence or novelty priority; bibliographic details should be checked before release.

**Previous:** [RIMTE-008 — Two-Ways CCC and Dual Residuals](RIMTE-008-Two-Ways-CCC-and-Dual-Residuals.md)  
**Next:** [RIMTE-010 — From Space Alignment to Growing Dual-Space Intelligence](RIMTE-010-From-Space-Alignment-to-Growing-Dual-Space-Intelligence.md)
