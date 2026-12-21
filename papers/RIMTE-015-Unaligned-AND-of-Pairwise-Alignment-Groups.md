# RIMTE-015 — Unaligned AND of Pairwise Alignment Groups

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
**Part C — Three-Level Structural Alignment Algorithms**  
**Version:** v0.1.0 | **Algorithm:** ALG-003 — UA-AND  
**Status:** Proposed research and engineering design; not experimentally validated.

## Abstract

Independent pairwise alignment produces valuable local intelligence but can repeatedly encounter structurally comparable obstacles. This paper proposes Unaligned AND (UA-AND), an operator that discovers confirmed common unaligned residuals across a qualified group of Pairwise Alignment Records (PARs). Rather than recomputing the original spaces jointly, UA-AND treats their directional residuals as new comparison objects. A common residual is a second-order commonality, or Residual-Level CCC, which can support group-level localization, shared diagnosis, intervention method discovery, and collective method learning. The operator explicitly distinguishes confirmed unalignment from missing evidence, mapping failure, and inapplicability. It does not infer a common cause, a transferable intervention, or collective execution feasibility from common residual membership alone. The strict AND operator is specified as the initial MVP, with subgroup organization, incremental maintenance, and independently qualified downstream interventions. A synthetic management laboratory illustrates both potential economies and counterexamples. The objective is not uniformity but growing alignment intelligence under heterogeneous conditions and evolutionary freedom.

![Proposed UA-AND architecture](../figures/Fig-009-Unaligned-AND-of-Pairwise-Alignment-Groups.png)

*Figure 9. Planned illustration: qualified pairwise residuals, cross-pair mapping, strict AND, subgroup localization, and downstream intervention qualification. The figure is a conceptual architecture, not empirical evidence.*

## 1. Research position

RIMTE-SI separates rational optimality from practical adoptability. Its engineering objective is to learn interventions that bring independently evolving Rational Spaces (RS) and Selection Spaces (SS) into qualified, useful cooperation. Three complementary algorithms organize this work:

| Algorithm | Primary responsibility | Output |
|---|---|---|
| ALG-001 — DRDSA | Dual-residual driven intervention within a pair | Qualified local interventions and updated residuals |
| ALG-002 — PSA | Persistent organization of pairwise alignment | Versioned PARs and their dependency relations |
| ALG-003 — UA-AND | Common residual discovery across qualified pairs | Group residuals, witnesses and candidate shared work |

The algorithms are composable rather than a mandatory linear pipeline. UA-AND may run on existing PARs without initiating a new DRDSA execution. A group intervention may subsequently call multiple DRDSA units for local adaptation and verification.

The central research question is whether commonality among residuals can become a reusable intelligence object, reducing duplicated diagnostic and method-generation work without sacrificing local validity.

## 2. From first-order CCC to Residual-Level CCC

Let pair i have qualified projections X_i and Y_i under a comparison contract. For a finite set MVP:

$$C_i=X_i\cap Y_i,\qquad R_i^X=X_i\setminus C_i,\qquad R_i^Y=Y_i\setminus C_i.$$

These expressions apply only to the comparable, evidence-qualified domain. An absent observation is not automatically a negative fact. A raw set difference is therefore a candidate residual until its unaligned status is established under the contract.

First-order CCC concerns common structures within a pair. Residual-Level CCC concerns common structures among residuals produced by different pairs. Something can be absent from the first-order CCC of every pair while being present in their second-order CCC. This is not a contradiction: the comparison objects and intelligence responsibilities differ.

For example, four departments may each lack a qualified computing capability required by a common strategy. The capability gap is a local residual in each pair, but its qualified common signature is a group-level commonality. That signature can justify a shared investigation. It does not establish that the four departments lack the capability for the same reason.

## 3. Input contract and group qualification

A UA-AND invocation requires a nonempty Pairwise Alignment Group (PAG), a pinned membership snapshot, a group comparison contract, a residual direction and type, and a defined observation window. A singleton group is permitted as an identity case but offers no cross-pair discovery; an empty group is rejected rather than interpreted as a universal intersection.

Each PAR supplies endpoint identities and versions, local comparison contract, directional residual records, evidence, status, and dependency information. The group contract supplies canonical residual keys, permissible abstraction levels, units, contextual constraints, and freshness rules.

Cross-pair mapping is a second-level comparison responsibility. Local pairwise comparability does not imply group comparability. Mapping must preserve the semantic role of a residual, including which side supplies the requirement or observation. In a non-star network, endpoint orientation must be explicitly mapped to a common role; arbitrary reversal is prohibited.

A residual signature may include object type, perspective, direction, predicate, threshold definition, context class and granularity. A key such as `certified_compute_shortfall` must not silently combine raw compute shortage with certification failure. A broader parent key can be used only if the contract explicitly qualifies that abstraction and retains the child witnesses.

Membership is frozen for each invocation. Ineligible members must not be silently removed to manufacture a common result. A separately authorized subgroup may be evaluated with its own identity and membership record.

## 4. Four-state semantics

For canonical key k and member i, define a status q_i(k):

| State | Meaning |
|---|---|
| U — UNALIGNED | Qualified evidence confirms the residual under the specified contract |
| A — ALIGNED | Qualified evidence confirms that this residual predicate is false |
| ? — UNKNOWN | Evidence, freshness, mapping or qualification is insufficient |
| N — NOT_APPLICABLE | The predicate is outside the member's qualified scope |

Mapping and evidence residuals are retained separately from substantive residuals. They may themselves be grouped under a dedicated contract, but must not be mixed with substantive gaps. An absent key defaults to UNKNOWN unless the contract establishes a complete observation domain or explicit inapplicability.

For strict UA-AND, a key is emitted as a confirmed common residual if and only if every member is U. All other keys are excluded from the confirmed result. For diagnostic reporting, use the following mutually exclusive precedence: any N yields OUT_OF_SCOPE; otherwise any A yields NOT_COMMON; otherwise any ? yields UNRESOLVED; otherwise all U yields COMMON. Retain the full state vector so that precedence does not erase known counterevidence or unknowns. NOT_COMMON is not a claim that every member is aligned.

This is an evidence-qualified operator, not a conventional Boolean negation of alignment. In particular, NOT ALIGNED cannot be implemented as UNALIGNED when observation is incomplete.

## 5. Formal definition of ALG-003

Let G be a qualified group of p members, K_G its finite canonical key universe, d the selected direction and r the selected residual type. Define

$$U_i^{d,r}=\{k\in K_G:q_i^{d,r}(k)=U\}.$$

Then

$$U_G^{AND}(d,r)=\bigcap_{i\in G}U_i^{d,r}.$$

Equivalently, define the support count

$$c_G(k)=\sum_{i\in G}\mathbf{1}[q_i(k)=U].$$

The strict result is the set of keys with c_G(k)=p. The count is a discovery statistic, not a confidence score. Duplicate local witnesses for the same canonical key contribute at most one vote per PAR. Different PARs may share an endpoint or evidence source; their votes are not independent statistical observations.

Each emitted key carries a witness bundle containing the member IDs, local residual IDs, mapping versions, evidence references, observation windows, local magnitudes and group contract version. Magnitudes remain member-specific unless a separate aggregation rule is qualified. Intersection of predicates is not an instruction to add numerical shortfalls.

For H a nonempty subset of G under the same fixed contract and snapshot, U_G is a subset of U_H. For compatible groups G and H, U_(G union H) equals U_G intersect U_H. These properties support hierarchical computation and tests. They need not hold across changed mappings, time windows or canonical universes.

## 6. Candidate algorithm

```text
UA_AND(group, contract, direction, residual_type):
    snapshot = pin_membership_and_versions(group)
    require snapshot.members is nonempty
    validate_group_contract(snapshot, contract, direction, residual_type)
    if group_contract_invalid: return BLOCKED with diagnostics

    support = empty map
    witnesses = empty map
    states = qualified_sparse_state_index(snapshot, contract)
    for pair in snapshot.members:
        mapped = qualify_and_map(pair, contract, direction, residual_type)
        # Unavailable or ambiguous mappings remain UNKNOWN.
        for key in unique_confirmed_unaligned_keys(mapped):
            support[key] += 1
            witnesses[key][pair.id] = mapped.witnesses(key)
        states.record(pair.id, mapped)

    common = []
    for key in support:
        if support[key] == snapshot.member_count:
            common.append(make_group_residual(key, witnesses[key], snapshot))

    diagnostics = summarize_states(states, contract.key_universe)
    require snapshot_still_current_or_mark_historical(snapshot)
    return common, diagnostics, snapshot, dependency_references
```

A historical result remains useful for learning but cannot authorize present execution. Conflicting evidence must be resolved or marked UNKNOWN before a member contributes U. A blocked group may return diagnostic information but no current qualified common residuals.

The output is a discovery artifact, not an execution command. Subsequent method selection is outside the strict operator.

## 7. Structural output and engineering interface

Illustrative JSON for one confirmed group residual (identifiers are synthetic):

```json
{
  "algorithm": "ALG-003",
  "group_id": "PAG-STRATEGY-01",
  "group_version": 4,
  "contract_id": "GC-CAPABILITY-v1",
  "direction": "RS_ORIGINATING",
  "residual_type": "SUBSTANTIVE",
  "canonical_key": "certified_compute_shortfall",
  "status": "COMMON",
  "member_count": 4,
  "support_count": 4,
  "witnesses": [
    {"par_id": "A", "par_version": 2, "residual_id": "A-r1"},
    {"par_id": "B", "par_version": 3, "residual_id": "B-r1"},
    {"par_id": "C", "par_version": 2, "residual_id": "C-r1"},
    {"par_id": "D", "par_version": 5, "residual_id": "D-r1"}
  ],
  "cause_status": "UNQUALIFIED",
  "shared_method_status": "UNQUALIFIED",
  "collective_execution_status": "UNQUALIFIED"
}
```

A production record must resolve each witness to immutable evidence, mapping and contract versions, timestamps, and permitted access scopes. It should support invalidation and lineage rather than overwriting historical observations. Privacy-sensitive evidence may remain local, with authorized attestations or references exposed to the group. Such attestations require their own trust and verification policy.

## 8. Bottom-up MBA laboratory: enterprise analytics

Consider a rational strategy space proposing a certified analytics platform and four independent departmental selection spaces. Assume all observations below are synthetic and qualified under a single capability contract. A question mark denotes an unresolved observation.

| Residual predicate | A | B | C | D | Strict full-group result |
|---|---|---|---|---|---|
| Certified compute shortfall | U | U | U | U | COMMON |
| Compatible interface missing | U | A | U | ? | NOT_COMMON |
| Evidence controls missing | A | U | A | U | NOT_COMMON |
| Data residency incompatibility | U | N | ? | A | OUT_OF_SCOPE |
| Training qualification missing | U | U | U | ? | UNRESOLVED |

The full group has one confirmed common residual: certified compute shortfall. A and C share both compute and interface residuals; B and D share compute and evidence-control residuals. The training residual is common to the qualified subgroup A, B and C, but not confirmed common to the full group. D's unknown must not be converted to U or A. A diagnostic probe may clarify it.

Suppose independent compute interventions cost 7, 8, 6 and 9 units, totaling 30. A shared service costs 18, local adapters cost 2 each, and group coordination and qualification cost 3. Total shared cost is 29, giving a conditional saving of 1. The break-even coordination cost is 4. If it rises to 6, shared cost becomes 32 and independent intervention is cheaper.

The comparison assumes equivalent qualified service, consistent cost horizons, and no unaccounted transfer of risk. It is a constructed arithmetic example, not evidence of realized savings. A shared service with insufficient capacity, unacceptable data handling, or unavailable consent is not qualified even if cheaper.

## 9. Shared residual is not shared cause

Consider two members with the same certified compute shortfall. One has insufficient hardware; another has ample hardware but lacks certification. Their common residual is valid at the qualified parent level. Purchasing hardware for both would waste resources and fail to resolve the second gap.

Four separate intelligence responsibilities are therefore required:

1. **Shared Residual Discovery:** establish a common qualified predicate.
2. **Shared Cause Localization:** test whether underlying mechanisms are common, related or distinct.
3. **Shared Intervention Method Qualification:** establish whether a common method, mother method or component is applicable to each member.
4. **Collective Execution Feasibility:** establish whether simultaneous or coordinated execution satisfies aggregate constraints and authorization.

A common method may address different causes through a qualified modular interface; conversely, a common cause may require different local methods. Neither implication is automatic. UA-AND supplies a candidate work package to diagnosis and method learning, not a causal inference.

## 10. Subgroup localization and UGDT

Strict full-group intersection can hide useful subgroup structure. For each canonical key k, an inverted index records S(k)={i:q_i(k)=U}. A key with support set S(k) can seed a candidate subgroup. Group creation still requires purpose, comparison qualification and permitted membership.

In the laboratory, compute belongs to the root group; interface belongs to A,C; evidence controls belong to B,D; training belongs to A,B,C. The latter overlaps both other subgroups. A simple partition tree cannot represent all overlaps without duplication.

An Unaligned Group Differential Tree (UGDT) may organize a selected hierarchy of nested groups. At a child H of G, the newly discovered residuals are U_H minus U_G, assuming a fixed qualified contract. Root commonality is inherited by reference, not repeatedly counted as new intelligence. Overlapping groups require a DAG, multiple trees or explicit cross-links. The full design is developed in RIMTE-017.

Enumerating every possible subgroup is exponential in p. The MVP should use predeclared groups and support-signature candidates, with bounded subgroup search. A support threshold, weighted vote or conditional AND is a different operator and must not be labeled strict AND. These are open extensions, not required for the initial implementation.

## 11. Incremental maintenance and computational economy

Let N be the total number of mapped, deduplicated U entries across the group, K the canonical universe size and p the number of members. Given qualified mappings and hashable keys, the expected sparse intersection cost is O(N), with O(K) count storage and O(N) witness storage in the worst case. This excludes mapping, evidence qualification, dependency traversal and diagnostic materialization. A dense four-state matrix requires O(pK) time and space if fully materialized; sparse representations may reduce storage under explicit default semantics.

Maintain per-member key sets and a support counter per group key. A local update removes old U contributions and adds new ones, adjusting counts only for changed keys. For delta changed memberships of keys, expected counter maintenance is O(delta), plus witness updates and dependency propagation. A member joining or leaving changes p; previously noncommon keys can become common on removal. Maintain count buckets or rescan affected group keys to update the output correctly. Do not claim constant-time membership changes when the result itself can change substantially.

A mapping version change can invalidate many residuals and require a full recomputation. A shared RS update can invalidate multiple PARs. An inverted dependency index connects source objects to PARs, group mappings and group outputs. Stale outputs are marked non-actionable until requalified. Incremental results must equal a full recomputation on the same snapshot.

The potential economy is twofold: computational reuse of already qualified pairwise structures and intervention economy through shared diagnostic or method work. Neither is guaranteed when mapping overhead, group coordination or dense dependencies dominate.

## 12. Group-level intervention and MTE qualification

For a group residual, retrieve existing method candidates, weakly inherit from related residual nodes, or generate new methods. Compare independent local interventions, shared infrastructure, shared mother methods with local children, and hybrid solutions. The four intervention families defined in RIMTE-009 remain available: RSI, SSI, CST and ISG.

A shared candidate must pass local hard gates for each intended member and collective hard gates for resource contention, dependencies, governance and safety. For example, two locally feasible allocations of six units each cannot both execute against a shared capacity of ten. The collective residual is two units; it is a higher-order residual, not a failure of the strict AND computation.

MTE means Minimal Threshold Evolution. A qualified pilot or intermediate structure may establish a viable entry path without requiring immediate full-group deployment. Minimal threshold is not minimal change. Stage transitions require fresh evidence and authorization. A subgroup may proceed while others retain independent alternatives, provided externalities and dependencies are qualified.

Only qualified candidates enter comparative scoring. A Scoring Tree with Uncertainty can compare expected benefit, total lifecycle cost, risk, reversibility, learning value and distribution of effects. Unknown hard gates cannot be compensated by a high score. Shared cost savings must not conceal threshold debt or transfer burdens to nonconsenting members.

## 13. Collective method learning and intelligence responsibility

A group residual can accumulate diagnostic methods, candidate mother interventions, applicability boundaries, negative evidence and verified local child methods. This creates Per-Group Intelligence alongside Per-Pair and Per-Node Intelligence.

The learning loop is: discover group residual; localize causes; propose methods; qualify locally and collectively; execute with authorization; independently verify; update PARs; recompute group residuals; retain validated methods and failure conditions. Generation, execution and verification remain distinct responsibilities. A shared method's successful outcome in one member is weak evidence for another, not automatic qualification.

Record which part of the method was reused, which local adapter was needed, and which conditions invalidated transfer. Failed shared interventions may teach more useful boundaries than successful ones. Method retirement and rollback are first-class events. A group may dissolve while its validated method assets remain available for future qualified reuse.

This organization connects to SISL (secondary structure responsibility), NCII (weak intelligence inheritance), FIU (mother-child method organization), MET (Method Evolution and Transfer), DSMEI (cross-system calling and translation), BUSI (autonomous cooperation), and EFI (evolutionary freedom). These are conceptual interfaces within the SI research program, not claims of integrated implementations.

## 14. Failure modes and safeguards

| Failure mode | Required safeguard |
|---|---|
| Unknown treated as unaligned | Explicit four-state representation |
| Semantic collision across pairs | Second-level mapping qualification |
| Duplicate evidence counted as multiple independent confirmations | Per-member deduplication and evidence provenance |
| Common residual treated as common cause | Independent diagnosis |
| Cheap shared method violates local constraints | Local and collective hard gates |
| Stale group output authorizes execution | Version pinning, invalidation and requalification |
| Subgroup search explodes | Bounded search and explicit group purpose |
| Alignment metric rewards suppression of dissent | Preserve scope, alternatives, refusal and independent evidence |

A group must not become a mechanism for coercive homogenization. Dissent may be a legitimate difference, a source of local knowledge, or an unresolved normative conflict. A smaller residual set obtained by excluding inconvenient participants is not necessarily progress. Report membership changes separately from substantive growth, and retain the right to decline participation subject to legitimate contractual obligations.

## 15. MVP validation and falsifiable hypotheses

Use finite canonical predicates, versioned PARs, predeclared groups and synthetic interventions before moving to realistic management or autonomous-agent environments. Compare the repository's five benchmark families:

| Baseline | Design |
|---|---|
| G0 | Global re-optimization |
| G1 | Independent pairwise matching |
| G2 | Dual-residual driven alignment |
| G3 | Pairwise alignment plus Unaligned AND |
| G4 | Growing alignment method learning |

Keep information access, action budgets, qualification rules and evaluation horizons comparable. Measure residual discovery precision and recall against a labeled oracle; incremental/full recomputation equality; mapping and compute cost; diagnosis and intervention cost; verified benefit; reuse rate; collective feasibility; retained alternatives and learning efficiency. Report failures and overhead, not just successful cases.

**H1 — Qualified discovery.** Strict UA-AND with explicit unknown states reduces false common-residual discoveries relative to naive intersection of unqualified residual labels. Reject the hypothesis if controlled mapping and missingness experiments show no improvement or unacceptable loss of confirmed discovery.

**H2 — Incremental economy.** Sparse localized updates reduce total maintenance cost relative to full recomputation while preserving exact results. Reject in workloads where indexing and invalidation overhead consistently outweigh savings.

**H3 — Shared intervention opportunity.** Group residual discovery reduces repeated diagnostic or method-generation work when causes or reusable components are sufficiently shared. Reject if qualified group work fails to improve net cost or verified outcomes after coordination costs.

**H4 — Growing group intelligence.** Retaining qualified mother methods, local adapters and negative evidence improves future intervention efficiency under related but changing conditions. Reject if transfer produces persistent errors, excessive requalification cost, or no improvement over independent learning.

Test adversarial cases: empty groups, singleton groups, duplicate witnesses, all UNKNOWN, mixed direction, mapping collisions, stale versions, group membership changes, same residual with different causes, and locally feasible but jointly infeasible actions. Use repeated seeded scenarios and report uncertainty. No benchmark results are asserted in this paper.

## 16. Research relay

**MBA relay:** choose an organization with recurring cross-department obstacles. Define a rational strategy space and independent selection spaces. Build a qualified residual matrix. Identify full-group and subgroup common residuals, compare independent and shared interventions, and account for coordination, local autonomy and long-run costs. Explain when not to share an intervention.

**AI engineering relay:** implement the strict operator with four-state semantics, versioned witnesses and incremental support counters. Add property tests for permutation invariance, idempotence, subset monotonicity under fixed contracts, and incremental/full equivalence. Implement a downstream method-qualification interface without allowing discovery to authorize execution. Compare sparse and dense representations under controlled missingness and update locality.

**Joint relay:** investigate whether a common residual can become a stable method-learning node across organizations without losing context-specific qualification. Explore support-based subgroup discovery, uncertainty-aware scoring, higher-order residuals and privacy-preserving evidence exchange as separate extensions.

## 17. Conclusion

UA-AND completes the proposed three-level alignment architecture by making residual commonality an explicit group-level computational object. Its value is not that every common obstacle should be solved collectively, but that repeated local intelligence work can be localized, compared and potentially reused. Strict qualification, provenance, independent causal diagnosis and collective feasibility are essential to that transition.

The long-term objective is to learn how to create better feasible cooperation paths, rather than merely reduce differences. The three algorithms establish a candidate foundation for growing society intelligence while preserving independent evolution.

## Repository navigation

- Previous: [RIMTE-014 — Pairwise Alignment Group Organization](RIMTE-014-Pairwise-Alignment-Group-Organization.md)
- Next: [RIMTE-016 — Shared Residuals and Shared Intervention Intelligence](RIMTE-016-Shared-Residuals-and-Shared-Intervention-Intelligence.md)
- Companion: [RIMTE-013 — Pairwise Space Alignment](RIMTE-013-Pairwise-Space-Alignment.md)
- Planned specifications: [SPEC-009](../specs/SPEC-009-Unaligned-AND-Operator.md), [SPEC-010](../specs/SPEC-010-Shared-Residual-and-Method-Qualification.md)
- Planned laboratory: [EX-004](../examples/EX-004-Unaligned-AND-and-Shared-Method-Lab.md)
- Planned extension: [EXT-001](../extensions/EXT-001-From-Strict-AND-to-Multi-Granularity-CCC.md)

The finite-set intersection and inverted-index techniques are established computational primitives. The proposed contribution is their qualification-aware organization around directional residuals, active intervention and growing method intelligence. Comparative novelty and empirical advantages remain open research questions. Repository links to later assets are planned references for the v0.1.0 release.
