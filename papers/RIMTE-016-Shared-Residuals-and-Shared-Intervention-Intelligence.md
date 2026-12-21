# RIMTE-016 — Shared Residuals and Shared Intervention Intelligence

**Research series:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Part C:** Three-Level Structural Alignment Algorithms  
**Status:** Proposed research architecture and candidate engineering design; not experimentally validated.

## Abstract

Unaligned AND (UA-AND) discovers qualified common residuals among pairwise alignment records. Such commonality is an opportunity for shared intelligence production, not proof of a common cause or a universally applicable remedy. This paper proposes an architecture that separates shared residual discovery, causal diagnosis, intervention method qualification, and collective execution feasibility. It organizes intervention intelligence at node, pair, group, and cross-group levels, and introduces a mother–child method lifecycle in which locally verified adaptations can contribute evidence to a growing shared method. The architecture integrates directional residuals, differential-tree localization, Minimal Threshold Evolution (MTE), independent generation–execution–verification responsibilities, and open-ended method learning. A synthetic enterprise laboratory illustrates when shared execution, shared method knowledge, or independent intervention is preferable. The principal research hypothesis is that qualified sharing can reduce repeated intelligence production while preserving local autonomy and improving future alignment capability.

**Keywords:** Structural Intelligence, Shared Residual, Residual-Level CCC, Unaligned AND, Shared Intervention Intelligence, MTE, Method Learning, Weak Inheritance, Brain Unit Society.

![Planned Figure 010 — Shared residuals and shared intervention methods](../figures/Fig-010-Shared-Residuals-and-Shared-Intervention-Methods.png)

*Figure 010. Proposed architecture; figure asset is planned for the repository's figure-generation phase.*

## 1. From common computation to common intelligence production

RIMTE-011 establishes dual-residual driven alignment (DRDSA). RIMTE-013 organizes independent pairwise alignment records (PARs). RIMTE-015 computes common unaligned residuals over qualified pairwise alignment groups (PAGs). The present paper addresses what happens after common residuals have been discovered.

A conventional system may report the same missing capability in ten departments and assign ten independent remediation tasks. A structural intelligence system can ask whether the repeated tasks contain reusable diagnostic knowledge, common method components, or opportunities for coordinated execution. These opportunities are distinct. A common diagnostic procedure may be useful even if every department ultimately requires a different remedy. A common intervention method may be reused independently without any joint execution. A shared execution service may provide economies of scale, but may also create coordination overhead, concentration risk, and new dependencies.

The proposed transition is therefore from **commonality of residuals to qualified commonality of intelligence production**. Its objective is not to eliminate local differences, but to avoid unnecessary repetition while learning from those differences.

## 2. Four independent qualification responsibilities

| Stage | Question | Output |
|---|---|---|
| Shared residual | What is confirmed unaligned across the selected pairs? | Qualified residual-level CCC |
| Shared cause | Which mechanisms or constraints explain the residuals? | Supported causal hypotheses and local exceptions |
| Shared intervention method | Which method components can be reused? | Qualified method family and applicability envelope |
| Collective execution feasibility | Can the proposed joint action actually be performed? | Authorized execution plan or rejection |

No stage automatically proves the next. These responsibilities form a dependency graph rather than a mandatory linear pipeline. A method may work across different causes, for example by supplying a standardized service that bypasses several distinct bottlenecks. Conversely, a common cause may require different remedies because of local regulations, resources, or preferences. A failed shared execution proposal does not invalidate shared method knowledge.

A common residual is a seed for investigation. It is not a mandate for collective action.

## 3. Qualified shared residual representation

Let G be a nonempty group of current PAR snapshots, d a residual direction, and r a residual type. Under a fixed qualified group comparison contract, define:

$$U_G^{AND}(d,r)=\bigcap_{i\in G}U_i^{d,r}.$$

Each set contains only confirmed UNALIGNED keys. ALIGNED, UNKNOWN and NOT_APPLICABLE remain separate states. Missing evidence cannot establish unalignment. Stale records require requalification. Empty groups are rejected; singleton groups are identity computations rather than evidence of cross-pair commonality.

For a key u in the intersection, retain the witness collection W(u) = {(i, residual_id, mapping_version, evidence_ref)}. This is essential: a canonical key must not erase the original residual magnitude, local context, uncertainty, or direction. Two residuals may share a capability label while differing substantially in severity and feasible remedy.

A shared residual record should carry its group snapshot, comparison contract, support members, witnesses, local magnitudes, exclusions, and invalidation dependencies. It should not carry an unconditional causal conclusion.

## 4. Cause localization and diagnostic intelligence

For each witness i, maintain a set of candidate causes C_i with evidence and uncertainty. A cause may be a missing resource, incompatible interface, misunderstood requirement, unmodeled constraint, insufficient trust, or an inappropriate rational-space objective. Several causes can coexist and interact.

Candidate cause commonality can be computed only after a separate cause-level mapping and evidence qualification. A shared label is not a causal identification result. Observational association, a successful probe, and a controlled intervention provide different kinds of evidence. The registry should record which kind is available.

A useful diagnostic workflow is:

1. Retrieve previously qualified cause hypotheses from the residual node.
2. Compare local evidence with positive applicability conditions and known exclusions.
3. Identify unresolved distinctions that would change the choice of intervention.
4. Select a low-cost, authorized probe when its expected information value justifies its cost and risk.
5. Preserve multiple hypotheses when evidence does not discriminate between them.

Shared diagnostic methods are themselves reusable intelligence. A group can learn a better test for distinguishing hardware scarcity from certification failure even when no shared remediation is possible.

## 5. Shared intervention intelligence as a structural object

A Shared Intervention Method (SIM) is proposed as a versioned method object with a reusable core, local adapters, an applicability envelope, and verification contracts. Its core may include a procedure, decision rule, diagnostic protocol, interface specification, training module, or composable FIU-like workflow. It need not be a shared executable service.

The method object contains:

- Identity, version, provenance, and responsible owner.
- Target residual signatures and supported cause hypotheses.
- Required and forbidden conditions, typed interfaces, and dependencies.
- Reusable core, configurable parameters, and local adaptation points.
- Expected effects, cost and risk estimates, and uncertainty.
- MTE entry gates, authorization requirements, and rollback conditions.
- Independent verification protocol and observed outcome records.
- Inheritance links, counterexamples, expiry conditions, and retirement status.

The applicability envelope is a claim supported by evidence, not a universal guarantee. It must be revised when new counterexamples or context changes appear.

## 6. Three modes of sharing

| Mode | Shared object | Local responsibility | Main risk |
|---|---|---|---|
| Knowledge sharing | Diagnosis, evidence, method seed | Local qualification and execution | Incorrect transfer |
| Method sharing | Reusable procedure or component | Adaptation, authorization, verification | Hidden incompatibility |
| Execution sharing | Joint service, resource, or coordinated action | Local acceptance and outcome verification | Resource contention and dependency concentration |

These modes can coexist. A group may share an interface standard, independently deploy local adapters, and jointly procure a certified service. The architecture should allow each participant to select an authorized mode rather than requiring all members to adopt one execution arrangement.

This distinction is central to computational economy: shared method intelligence may remain valuable even where shared execution is too expensive or prohibited.

## 7. Method localization through Two-Ways CCC

Given a candidate method h and a local context i, compare the method's required conditions with the qualified local capability and constraint representation. Positive commonality identifies reusable components. Directional differences identify missing prerequisites, incompatible assumptions, and local knowledge not represented by the method.

For a finite typed condition model, let P_h be required conditions, A_i confirmed available conditions, and F_h forbidden conditions. A preliminary filter is:

$$P_h\subseteq A_i,\qquad F_h\cap A_i=\varnothing.$$

This is sufficient only under a closed, qualified condition universe in which absence is meaningful. In open-world settings, each forbidden condition must be explicitly ruled out where required, and missing prerequisites may be UNKNOWN rather than false. The filter is not a replacement for governance, causal, or execution qualification.

Method localization can begin with direct retrieval, weak inheritance from related nodes, adaptation, or new generation. Search order is a configurable economic policy, not an invariant. A known counterexample can support low-cost exclusion; uncertain similarity supports only a candidate proposal.

## 8. MTE qualification and collective feasibility

MTE means Minimal Threshold Evolution, not Method Evolution and Transfer (MET). A candidate intervention must cross the relevant entry thresholds without bypassing hard constraints. For each member i and gate k, record a margin g_ik(h,s)-theta_ik(h,s) where a meaningful quantitative scale exists. Qualitative gates retain explicit PASS, FAIL, or UNKNOWN states.

Local qualification and group qualification are separate. For a proposed execution coalition H, require all mandatory local gates and all collective resource, dependency, safety, authorization, and verification gates to pass. A high predicted benefit cannot compensate for a failed mandatory gate.

For example, two individually qualified deployments each requiring six units of a shared resource cannot execute simultaneously when only ten units exist. The higher-order residual is two units. A scheduling method, capacity expansion, or smaller coalition may resolve it; no participant should be silently removed merely to make the group appear aligned.

MTE qualification may authorize a limited pilot without authorizing full deployment. Subsequent stages require fresh qualification and independent verification.

## 9. Intervention economy and uncertainty

For a common evaluation horizon and comparable service outcomes, define independent cost C_ind = sum_i c_i. A shared alternative has cost:

$$C_{shared}=c_{core}+\sum_i c_{adapt,i}+c_{coord}+c_{qual}+c_{maint}.$$

Net saving is C_ind minus C_shared. Include opportunity cost, transition costs, verification, maintenance, and exit costs consistently. Shared knowledge production and shared execution costs should be accounted for separately to avoid double counting.

A Scoring Tree with Uncertainty can compare expected verified benefit, coverage, cost, time, risk, reversibility, dependency concentration, and future method reuse. Report uncertain quantities as intervals or distributions where justified. Hard gates remain outside compensatory scoring. When outcomes are not comparable, report the trade-off rather than a misleading scalar saving.

A shared method may have higher initial cost but lower repeated production cost. Such a claim requires an explicit reuse horizon and evidence of future applicability. Speculative future savings should not be treated as realized value.

## 10. Mother–child intervention method organization

A Mother Intervention Method contains reusable intelligence that can generate or support locally adapted Child Intervention Methods. The mother is not necessarily the first method chronologically: it may be abstracted retrospectively from independently successful local methods.

The lifecycle is:

1. Local methods produce verified outcomes and failure records.
2. Group intelligence compares method structures and extracts qualified common components.
3. A candidate mother method is created with a bounded applicability envelope.
4. New contexts weakly inherit the mother as a seed and generate child adaptations.
5. Each child is independently qualified, executed, and verified.
6. Child evidence returns to the registry and may support revision, specialization, or retirement of the mother.

A child success does not establish universal validity. A child failure may indicate an adapter defect, a violated prerequisite, a mistaken causal hypothesis, or a limitation of the mother itself. These alternatives must remain distinguishable.

This design connects NCII-style weak inheritance with FIU-style generative method organization and MET-style separation of method generation, execution, and verification. EFI motivates retaining alternative branches rather than forcing premature consolidation.

## 11. Candidate algorithm: shared intervention discovery

```text
DISCOVER_SHARED_INTERVENTION(group_snapshot, contract, budget):
    require current_and_qualified(group_snapshot, contract)
    shared = UA_AND(group_snapshot, contract)
    for residual in prioritize(shared, budget):
        witnesses = retain_local_witnesses(residual)
        diagnoses = localize_causes(witnesses, budget)
        candidates = retrieve_adapt_or_generate(diagnoses, witnesses)
        for method in candidates:
            local_results = qualify_per_member(method, witnesses)
            record_failures_and_unknowns(local_results)
            for coalition in bounded_coalition_search(local_results):
                for mode in [knowledge, method, execution]:
                    proposal = construct_proposal(method, coalition, mode)
                    if mandatory_gates(proposal) != PASS:
                        retain_as_pending_or_rejected(proposal)
                        continue
                    score_with_uncertainty(proposal)
        compare_with_independent_interventions_and_no_action()
    return qualified_proposals, unresolved_questions, provenance

EXECUTE_AND_LEARN(proposal):
    require fresh_qualification_and_explicit_authorization(proposal)
    outcome = execute_with_monitoring(proposal)
    evidence = independent_verify(outcome, proposal.contract)
    update_affected_PARs_and_groups(evidence)
    update_method_registry_without_overgeneralization(evidence)
    return evidence
```

Discovery does not itself authorize execution. A budget bounds search and probing. The algorithm may return no qualified proposal; that is a valid result. Local DRDSA remains available when sharing is inappropriate.

## 12. Engineering representation

The following illustrative JSON is a candidate object, not a normative schema. Identifiers refer to synthetic records.

```json
{
  "method_id": "SIM-CERT-001",
  "version": "0.1.0",
  "status": "candidate",
  "group_snapshot": "PAG-ANALYTICS@4",
  "residual_key": "certified_compute_capacity",
  "direction": "RS_ORIGINATING",
  "witnesses": ["PAR-A@3:R1", "PAR-B@5:R2"],
  "cause_status": "heterogeneous",
  "core": "certified_compute_diagnostic_and_service_interface",
  "sharing_modes": ["knowledge", "method"],
  "local_adapters": ["hardware_capacity", "certification_workflow"],
  "local_qualification": {"A": "UNKNOWN", "B": "UNKNOWN"},
  "collective_execution_qualification": "UNKNOWN",
  "verification": {"metric": "certified_capacity", "unit": "capacity_unit"},
  "mother_method_id": null,
  "evidence_refs": [],
  "invalidation_dependencies": ["mapping_version", "certification_policy"]
}
```

The object intentionally does not claim PASS without evidence. Production implementations should add access control, typed evidence references, explicit time validity, and transactional version checks.

## 13. Bottom-up MBA laboratory: shared analytics capability

### Story

Four departments A, B, C and D are aligning with a corporate analytics strategy. Each needs certified compute capacity. A and C also lack compatible interfaces; B and D lack evidence controls. D's interface status is UNKNOWN. Strict UA-AND discovers certified compute as the full-group common residual, while subgroup analysis identifies additional opportunities.

### Rules and diagnosis

| Department | Compute residual | Candidate cause | Local remedy |
|---|---|---|---|
| A | U | Hardware shortage | Capacity allocation |
| B | U | Certification failure | Certification workflow |
| C | U | Hardware shortage | Capacity allocation |
| D | U | Unresolved | Diagnostic probe |

The full group has a common residual but no established universal cause. A and C are candidates for a shared capacity intervention. B can reuse the diagnostic protocol and certification interface without adopting the same capacity remedy. D remains pending until evidence is obtained.

### Synthetic economic comparison

Assume independent interventions cost 8, 7, 8 and 7 units, totaling 30. A hypothetical shared service with equivalent outcomes costs 12 for the core, 14 for all local adapters, and 3 for coordination and qualification, totaling 29. The apparent saving is one unit. The break-even coordination and qualification cost is four units, holding other assumptions fixed.

However, this full-group plan is not qualified because D's cause and applicability remain unresolved. It is a conditional estimate, not a realized saving. For A and C alone, assume a shared capacity core costs 9, adapters cost 2 each, and coordination costs 1. Total cost is 14 versus independent cost 16, a conditional saving of 2. B and D retain their independent pathways. The mixed plan costs 28 if their original estimates hold and all gates eventually pass.

The exercise demonstrates why group formation, shared method discovery, and execution coalition selection are distinct intelligence responsibilities.

### Relay questions

Which costs are missing? What evidence would distinguish D's causes? Can B reuse a method component without joining the shared service? What happens if a common provider creates an unacceptable dependency? Design an alternative intermediate structure that preserves local exit options.

## 14. Computational organization and incremental maintenance

With qualified canonical keys and expected constant-time hash operations, UA-AND support counting costs O(N) for N confirmed residual entries. This does not include mapping or diagnostic work. If q candidate methods are tested against p members and each qualification costs at most b, the direct local qualification stage costs O(qpb). Actual causal diagnosis and method generation may dominate these costs.

Unrestricted coalition search has up to 2^p subsets. The MVP should use predefined groups, bounded subgroups, or budgeted search. It must not claim globally optimal coalition selection. Index methods by typed residual signatures and applicability conditions; maintain reverse dependencies from local witnesses to group claims and method qualification records.

When a PAR changes, invalidate only affected claims where dependency coverage is sound. Global mapping or policy changes may require broad requalification. Cache reuse is an optimization, not permission to ignore changed evidence. Measure both online savings and offline maintenance costs.

## 15. Per-group intelligence and evolutionary freedom

Per-node intelligence localizes residuals and candidate methods. Per-pair intelligence maintains independent mapping, alignment, and intervention history. Per-group intelligence discovers common diagnostic and method structures. Cross-group intelligence transfers qualified method seeds between groups. None of these levels should monopolize the intelligence of the others.

A BUSI-compatible implementation allows autonomous Brain Units to exchange qualified capability descriptions, request evidence, propose shared methods, negotiate commitments, and decline participation. A shared registry can store references or permissioned summaries rather than exposing every local record. Governance and confidentiality remain explicit constraints.

Preserve rejected alternatives, legitimate disagreement, and independent exploration. Monitor threshold debt: a cheap shared service may defer costs or transfer risk to another participant. Monitor lock-in: a common method may become difficult to replace. The objective is growing qualified cooperation, not maximum uniformity.

## 16. Validation roadmap and falsifiable hypotheses

Use the repository's common comparison ladder: G0 global re-optimization; G1 independent pairwise matching; G2 DRDSA; G3 PSA plus UA-AND; G4 growing alignment method learning. For this paper, additionally ablate shared diagnosis, shared method retrieval, and shared execution to isolate their contributions.

| Hypothesis | Test | Falsifying outcome |
|---|---|---|
| H16-1: qualified sharing reduces repeated method-production cost | Repeated residual tasks with matched outcomes | Total cost including coordination is not lower |
| H16-2: independent cause qualification improves transfer reliability | Compare residual-only transfer with cause-aware qualification | No reduction in failed or unsafe transfers at comparable cost |
| H16-3: mother–child learning improves future reuse | Hold out new contexts and compare frozen versus growing registries | No improvement in qualified reuse or verified outcomes |
| H16-4: mixed sharing modes improve feasible coverage | Compare mandatory joint execution with optional knowledge/method/execution sharing | No coverage gain under matched autonomy and safety constraints |

Report mapping errors, false shared-cause claims, failed transfers, cost, latency, verified outcome quality, uncertainty calibration, exit costs, and preserved independent options. Include heterogeneous-cause counterexamples, stale records, conflicting shared-resource demands, and groups with no economically useful shared intervention. Use held-out contexts to avoid evaluating learning only on its training cases.

All hypotheses remain open. The synthetic laboratory is an explanatory design, not benchmark evidence.

## 17. Conclusion and research relay

Shared residual discovery is a structural opportunity for collective intelligence, but the opportunity must be converted into qualified diagnostic knowledge, reusable methods, or feasible cooperation through independent intelligent work. The most valuable shared product may be a better diagnostic method rather than a shared remedy. The most economical organization may combine group-level learning with local execution.

The proposed mother–child lifecycle turns repeated local alignment work into a potential source of growing collective method intelligence. Its success depends on evidence quality, transfer qualification, economic accounting, governance, and the freedom to retain alternatives.

For MBA researchers, the relay is to identify repeated organizational problems, distinguish shared symptoms from shared mechanisms, and compare cooperation structures. For AI engineers, it is to implement typed residual witnesses, method registries, qualification gates, bounded group search, and independently verified learning loops.

**Guiding principle:** Share what has earned the qualification to be shared; preserve what must remain local; learn from both.

### Repository navigation

- Previous: [RIMTE-015 — Unaligned AND of Pairwise Alignment Groups](RIMTE-015-Unaligned-AND-of-Pairwise-Alignment-Groups.md)
- Next: [RIMTE-017 — Unaligned Group Differential Trees](RIMTE-017-Unaligned-Group-Differential-Trees.md)
- Planned specification: [SPEC-010 — Shared Residual and Method Qualification](../specs/SPEC-010-Shared-Residual-and-Method-Qualification.md)
- Planned laboratory: [EX-004 — Unaligned AND and Shared Method Lab](../examples/EX-004-Unaligned-AND-and-Shared-Method-Lab.md)
- Related SI research directions: NCII, FIU, MET, SISL, EFI, DSMEI and BUSI. These are conceptual research connections, not claims of independently validated implementations.
