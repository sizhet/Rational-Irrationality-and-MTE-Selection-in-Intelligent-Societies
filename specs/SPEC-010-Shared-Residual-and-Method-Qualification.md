# SPEC-010 — Shared Residual and Method Qualification

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0 | **Status:** Proposed engineering specification  
**Repository location:** `specs/SPEC-010-Shared-Residual-and-Method-Qualification.md`  
**Related algorithms:** ALG-001 DRDSA, ALG-002 PSA, ALG-003 UA-AND

## 1. Purpose and normative scope

This specification defines the interfaces between qualified common residual discovery, causal diagnosis, shared intervention method (SIM) qualification, and collective execution qualification. It turns the output of UA-AND into a candidate source of growing collective method intelligence without treating commonality as consent or authority.

MUST denotes a mandatory conformance requirement; SHOULD denotes a recommended default; MAY denotes an optional extension. These requirements describe a proposed MVP, not an implemented or empirically validated system. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer.

The specification builds on SPEC-003 through SPEC-009, particularly the IMA, Execution Contract (EC), Verification Contract (VC), PAR, PAG and strict UA-AND interfaces. It supplies the method qualification layer used by the Unaligned Group Differential Tree (UGDT) and the Growing Alignment Method Learning (GAML) loop.

Planned illustration: [Fig-010 — Shared Residuals and Shared Intervention Methods](../figures/Fig-010-Shared-Residuals-and-Shared-Intervention-Methods.png). The illustration is a planned repository asset, not a prerequisite for implementing this specification.

## 2. Four independent intelligence responsibilities

| Responsibility | Input | Output | Does not imply |
|---|---|---|---|
| Residual discovery | Qualified PAG projection | Common residual certificate | Common cause |
| Cause diagnosis | Residual and local evidence | Cause hypotheses and evidence | Effective intervention |
| Method qualification | Candidate IMA and local context | Qualified applicability envelope | Collective feasibility |
| Execution qualification | Local contracts and joint constraints | Joint qualification record | Authorization or verified success |

A shared residual is a common qualified predicate failure, not a claim that the underlying systems are identical. A common cause is a hypothesis supported independently in each claimed context. A shared method is a reusable intervention skeleton with qualified local applicability. A collective execution is a coordinated action under a separate contract.

A generic diagnostic method MAY be applicable to different causes. A parameterized remediation method MAY also address heterogeneous causes through explicitly qualified branches. Neither possibility permits a system to claim a common causal mechanism without evidence.

## 3. Shared residual certificate (SRC)

An SRC MUST reference a nonempty PAG snapshot, its exact member PAR versions, canonical comparison contract, direction, residual type, scope and canonical key. It MUST preserve source evidence references, qualification status and disclosure restrictions. Only COMMON_CONFIRMED results from strict UA-AND qualify as shared substantive residuals in the MVP.

UNKNOWN, NOT_APPLICABLE, mapping failure and evidence failure MUST remain distinguishable. A shared mapping or evidence problem MAY be organized separately, but MUST NOT be mislabeled as a substantive residual. A group with an unqualified member MUST NOT silently omit that member. A qualified subgroup requires an explicit new group snapshot.

The certificate is valid relative to its pinned inputs. Changes in mapping, evidence, scope or member versions trigger dependency invalidation. Historical certificates remain auditable but MUST NOT be represented as current without requalification.

## 4. Cause localization and qualification

For each member i and residual key k, maintain a set of cause hypotheses H(i,k). Each hypothesis records its mechanism, context, supporting and contradicting evidence, diagnostic procedure, uncertainty, and status: PROPOSED, SUPPORTED, REFUTED or UNKNOWN. SUPPORTED means supported under a stated evidence policy, not proven universally true.

A shared cause claim for group G requires a qualified mapping of causal semantics and supporting evidence for every claimed member. An absent diagnosis is not evidence of a common cause. Competing hypotheses MUST be retained when the evidence does not distinguish them.

Diagnostic probes MUST have bounded costs, authorized access, explicit stop conditions and independent evaluation. A probe that changes the environment is an intervention and requires its own EC and VC. Passive observation is also subject to disclosure and access controls.

The system SHOULD use cause-specific subgroups when evidence supports them, while preserving the original residual group. Residual grouping and cause grouping are different perspectives and MAY overlap.

## 5. Shared Intervention Method (SIM) asset

A SIM is an Intervention Method Asset (IMA) with an explicit cross-context applicability and adaptation interface. Its logical representation is:

`SIM = (I, S, H, M, A, Q, X, V, L, B)`

| Component | Responsibility |
|---|---|
| I | Stable identity, version and lineage |
| S | Residual signatures and comparison contracts |
| H | Cause assumptions, alternatives and exclusions |
| M | Reusable method skeleton and typed branches |
| A | Applicability envelope and local adaptation interface |
| Q | Local qualification policy and member results |
| X | Execution templates and coordination dependencies |
| V | Verification templates and outcome comparability |
| L | Positive evidence, counterexamples and learning history |
| B | Governance, disclosure, autonomy and resource boundaries |

SIM is a specialization of IMA, not a competing asset format. Implementations SHOULD reuse SPEC-005 identity, versioning and contract semantics. A method can be expressed as rules, SQL, optimization, a FIU, a human procedure or a hybrid workflow. Its representation does not establish its validity.

## 6. Three independent sharing modes

| Mode | Shared object | Minimum qualification |
|---|---|---|
| Knowledge sharing | Evidence, hypotheses, diagnostic experience | Disclosure permission and semantic compatibility |
| Method sharing | Method skeleton, parameters, adaptation experience | Local applicability and method qualification |
| Execution sharing | Resources, commitments and coordinated actions | Joint feasibility, EC/VC and explicit authorization |

Knowledge sharing does not require a common remediation method. Method sharing does not require a common executor. Collective execution MAY be feasible with different local methods if their interfaces and dependencies are compatible.

Each sharing mode MUST be independently selectable and revocable subject to existing lawful commitments. Refusal to participate in joint execution MUST NOT automatically remove access to otherwise permitted knowledge or methods. Computational membership is not an obligation to cooperate.

## 7. Local method qualification and coverage

For a candidate method m and member i, define Q_i(m) in {PASS, FAIL, UNKNOWN}. Evaluate the applicability envelope, cause assumptions where required, semantic compatibility, local resources, safety, authority requirements, dependencies and verification readiness under SPEC-005 and SPEC-006.

Define the qualified coverage set P(m,G) = {i in G : Q_i(m) = PASS}. Maintain separate failed and unknown sets F and W. These three sets partition the intended group. A method qualifies for the full group only if P = G. A nonempty proper P MAY support a separately identified qualified subgroup. The original failures and unknowns MUST remain visible to authorized reviewers.

A coverage ratio |P|/|G| is descriptive, not a substitute for mandatory qualification. A high ratio cannot authorize a failed member. The method's declared purpose MUST distinguish diagnostic qualification, local remediation qualification and readiness for joint execution.

## 8. Weak inheritance and local adaptation

A mother SIM supplies a reusable skeleton, typed parameters, constraints and evidence references. A child IMA binds those parameters to a local context and records all changed assumptions. Structural compatibility MAY support direct interface inheritance; method effectiveness and evidence transfer require contextual qualification. Execution authority MUST NOT be inherited.

The local adapter MUST identify required transformations, lost information, new dependencies and verification obligations. Negative transfer MUST be recorded as a counterexample, not hidden by deleting the child from the learning history.

Upward abstraction MAY generalize verified common method components. Lateral transfer MAY propose a child method to another PAR or PAG. Both produce candidates until independently qualified. A shared method registry SHOULD retain competing branches rather than forcing premature consolidation.

## 9. Collective execution and higher-order residuals

Let x_i denote the proposed local action of member i and x the joint action vector. Joint qualification evaluates all applicable local gates and additional joint predicates J_j(x,G). A joint PASS requires every mandatory local and joint gate to pass. A known failure blocks execution; unresolved mandatory evidence blocks qualification.

Joint predicates include shared resource capacity, scheduling, interface compatibility, conflicting writes, dependency order, consent, allocation of costs and risks, compensation readiness, and joint verification. Pairwise PASS does not imply joint PASS.

For concurrent resource demand d_i and available capacity B, a necessary capacity condition is sum(d_i) <= B, assuming comparable units and no double counting. If demands are time-dependent, the constraint MUST hold over each relevant time interval. A higher-order residual is a qualified failure of a joint predicate that is not necessarily visible in individual comparisons.

A joint EC MUST identify participants, reservations, commitments, time bounds, idempotency keys, abort conditions, compensation responsibilities and independent VC. Recheck versions, authority and resource reservations immediately before execution. Qualification is not authorization. A participant's refusal MUST be respected; any revised coalition requires requalification.

## 10. Cooperation economy and scoring

Compare independent and shared alternatives only under a qualified outcome contract. Let C_ind be total independent cost and C_share include shared production, local adaptation, coordination, verification, maintenance and recovery costs. Define potential savings S = C_ind - C_share.

Cost savings are conditional on comparable outcome quality, risk, time horizon and scope. S > 0 is not an execution permission. Distribution of savings and burdens MUST be represented separately from total savings. An aggregate advantage can coexist with an unacceptable burden on one participant.

Only candidates passing mandatory gates enter compensatory scoring. Use SPEC-006 multi-perspective scoring with uncertainty. Preserve raw units, normalization policy, dependencies and interval bounds. Where intervals overlap, report unresolved ranking unless an explicit decision policy resolves it. Include the value of independent alternatives and the cost of lock-in.

## 11. Machine-readable example

The following JSON is illustrative, not a complete production schema. All identifiers and values are synthetic.

```json
{
  "id": "SIM-CAPACITY-001",
  "version": 1,
  "status": "PROPOSED",
  "source_certificate": {
    "pag_ref": "PAG-COMPUTE-AC@3",
    "member_refs": ["PAR-A@7", "PAR-C@9"],
    "contract_ref": "GCC-COMPUTE-01@2",
    "key": "certified_concurrent_capacity",
    "direction": "RS_ORIGINATING",
    "type": "capacity_shortfall",
    "state": "COMMON_CONFIRMED"
  },
  "method_core": "qualify_and_allocate_certified_capacity",
  "cause_assumptions": ["hardware_capacity_shortage"],
  "local_method_qualification": {"A": "PASS", "C": "PASS"},
  "sharing_modes": ["KNOWLEDGE", "METHOD"],
  "joint_qualification": {
    "demand": {"A": 6, "C": 5},
    "capacity": 10,
    "unit": "certified_concurrent_capacity_unit",
    "capacity_gate": "FAIL",
    "shortfall": 1,
    "overall": "FAIL"
  },
  "execution_authorized": false,
  "verification_status": "NOT_EXECUTED",
  "evidence_refs": [],
  "synthetic_fixture": true
}
```

PASS values in this fixture are stipulated test inputs, not evidence of real qualification. Production records MUST carry evidence and policy references for each gate. A fixture with empty evidence MUST NOT be promoted into a production certificate.

## 12. Reference procedure

```text
QUALIFY_SHARED_METHODS(pag_ref, policy_ref, budget):
    pin group, member, mapping, evidence and policy versions
    verify access and group comparison qualification
    if group invalid: return BLOCKED with reasons
    srcs = strict_unaligned_and(group)
    for src in bounded_priority_order(srcs, budget):
        hypotheses = diagnose_locally(src, budget)
        cause_groups = qualify_causal_projections(hypotheses)
        candidates = retrieve_inherit_adapt_generate(src, cause_groups, budget)
        for m in bounded_candidates(candidates, budget):
            for i in intended_members(m):
                child = adapt(m, i)
                local[i] = qualify(child, i, pinned_policy)
            record PASS, FAIL and UNKNOWN coverage
            retain permitted knowledge-sharing opportunities
            propose explicit qualified method-sharing subgroups
            if joint execution requested:
                joint = qualify_joint_contract(local, dependencies, resources)
                if joint == PASS:
                    score qualified joint alternatives
                    request independent authorization
                else:
                    record higher_order_residuals(joint)
            score qualified local alternatives separately
            publish versioned qualification and counterexample records
    return qualified alternatives, unresolved cases, dependency references
```

This procedure proposes and qualifies methods; it MUST NOT execute them implicitly. Authorized execution uses SPEC-005. Independent verification then publishes outcome events for GAML. Budget exhaustion, stale inputs, refusal and missing evidence are explicit terminal or deferred states, not successful completion.

## 13. Bottom-up laboratory

Use the canonical four-member analytics-pilot fixture:

| Canonical key | A | B | C | D |
|---|---|---|---|---|
| Certified compute | U | U | U | U |
| Compatible interface | U | A | U | UNKNOWN |
| Evidence controls | A | U | A | U |

All entries are stipulated qualified states. The full group shares compute; AC shares compute and interface; BD shares compute and evidence. A and C have hardware capacity shortages, B has a certification failure, and D's cause is unknown. A common compute residual therefore does not establish a common cause.

A generic capacity-diagnosis method may be proposed to all four. A hardware remediation method may qualify for AC, fail for B, and remain unknown for D. Its full-group qualification is not PASS. The AC subgroup may share the method independently of the full group's diagnostic learning.

Assume A and C each have independent execution cost 8. Shared production costs 12, local adaptation costs 1 each, and coordination costs c. Under equal verified outcomes and no omitted costs, independent cost is 16 and shared cost is 14+c. Savings are 2-c. At c=1, savings are 1; at c=3, shared execution costs 1 more. At c=2, the alternatives tie on cost.

A demands 6 capacity units and C demands 5. Available concurrent capacity is 10. Each local capacity test passes when considered alone; the joint test fails by 1. The positive savings at c=1 do not override the failure. Alternatives include separately qualified scheduling, capacity expansion or independent execution. Each is a new candidate, not an automatic workaround.

If D's interface state changes from UNKNOWN to U through evidence discovery, AD gains a confirmed common interface residual, while ABCD does not because B is aligned. Record discovery growth, not substantive intervention success.

## 14. Lifecycle and incremental maintenance

SIM lifecycle states SHOULD include PROPOSED, QUALIFYING, LOCALLY_QUALIFIED, TRANSFER_CANDIDATE, STALE, SUSPENDED and RETIRED. These are asset-level states; local and joint qualification results remain separate versioned records. A locally qualified asset may still have failed or unknown results elsewhere.

Maintain reverse dependencies from SRC, PAR, PAG, mappings, evidence, policies, method versions, local contracts and joint resources to affected qualification records. Invalidate current claims when dependencies change; publish replacements atomically or expose STALE explicitly. Preserve historical versions and audit events.

With indexed dependencies, a local change can be processed in O(k+a+q) bookkeeping work for k changed entries, a traversed dependency references and q affected qualification records, excluding the actual cost of diagnosis, method generation, qualification predicates, external communication and verification. Joint constraints may require global recomputation. Compare incremental results against a full recomputation oracle under identical pinned inputs.

## 15. Logical interfaces

| Interface | Contract |
|---|---|
| `certify_shared_residual` | Validate strict UA-AND certificate |
| `diagnose_member_causes` | Return evidence-linked hypotheses |
| `qualify_cause_group` | Evaluate common causal semantics |
| `propose_shared_method` | Create candidate SIM and lineage |
| `adapt_shared_method` | Produce local child IMA |
| `qualify_local_method` | Return local gates and coverage |
| `qualify_collective_execution` | Evaluate joint EC/VC and dependencies |
| `compare_sharing_economy` | Compare qualified outcome-equivalent alternatives |
| `invalidate_qualification` | Mark affected current records stale |
| `record_verified_experience` | Append independent outcomes and counterexamples |

Every interface MUST return version references, status, reasons and authorized evidence references. Mutating interfaces SHOULD support idempotency and optimistic version checks. Access restrictions apply to outputs, indexes and diagnostic logs.

## 16. UGDT and growing method intelligence

UGDT nodes represent qualified residual commonality at different group granularities. A node MAY reference SIM candidates, diagnostic methods, local children and verified counterexamples. The parent node's common residual set is structurally inherited under the fixed comparison contract; its method qualification is not automatically inherited.

At a root node, learn generic diagnostic and reusable method components. At subgroup nodes, specialize according to additional residuals or causal evidence. At leaves, adapt to local constraints. Upward abstraction, downward weak inheritance and lateral transfer form distinct learning operations. Overlapping groups MUST preserve edge-relative context and avoid duplicate evidence counting.

Method learning SHOULD compare reuse against independent discovery on held-out contexts, including adaptation, maintenance and verification costs. Track negative transfer, abstention and the cost of failed candidates. Bound search depth, candidate count and retries. Do not treat more assets or more groups as evidence of improved intelligence.

## 17. Governance, threshold debt and freedom

A shared method MUST preserve local refusal, appropriate exit, disclosure restrictions and independently authorized execution. Group membership is not a governance hierarchy. Mandatory safety, rights and authority conditions cannot be deferred or traded against score improvements.

Record threshold debt arising from permitted deferred obligations, including owner, beneficiary, affected party, units, due condition and repayment evidence. A transfer of burden is not repayment. A shared solution that saves aggregate cost while externalizing unaccepted risk MUST NOT be declared qualified solely on economic grounds.

Maintain alternatives where practical: portable interfaces, independent execution paths, reversible commitments and local method branches. A method registry SHOULD support withdrawal and replacement without erasing historical evidence. MTE entry and evolutionary freedom are distinct objectives.

## 18. Conformance tests

| ID | Fixture or action | Expected result |
|---|---|---|
| T01 | Empty PAG | Reject certificate |
| T02 | Unqualified member | Block full-group claim |
| T03 | All qualified U | Confirm shared residual |
| T04 | U and UNKNOWN | Unresolved, not common |
| T05 | U and A | Not common |
| T06 | Incompatible direction | Reject projection |
| T07 | Identical label, different units | Require mapping qualification |
| T08 | Shared residual, different causes | Preserve separate hypotheses |
| T09 | Missing causal evidence | UNKNOWN cause |
| T10 | Generic diagnostic method across causes | Evaluate independently |
| T11 | Local PASS, FAIL, UNKNOWN | Preserve all coverage sets |
| T12 | Proper qualified subgroup | New explicit subgroup record |
| T13 | Child inherits mother method | Requalify local applicability |
| T14 | Child inherits authority token | Reject unauthorized inheritance |
| T15 | Negative transfer | Record counterexample |
| T16 | Knowledge allowed, execution refused | Preserve permitted sharing |
| T17 | Demand 6 and 5, capacity 10 | Joint FAIL, shortfall 1 |
| T18 | Capacity 11, other gate UNKNOWN | Joint UNKNOWN |
| T19 | Joint PASS without authorization | No execution |
| T20 | Coordination cost 1 | Conditional savings 1 |
| T21 | Coordination cost 3 | Conditional savings -1 |
| T22 | Unequal outcome contracts | Block direct cost comparison |
| T23 | Resource reservation changes | Invalidate joint qualification |
| T24 | Evidence discovery only | Discovery growth, not substantive growth |
| T25 | Incremental refresh | Match full oracle |
| T26 | Participant withdraws | Requalify revised coalition |
| T27 | Mandatory gate traded for score | Reject candidate |
| T28 | Burden transferred | Do not record debt repayment |
| T29 | Budget exhausted | Explicit deferred status |
| T30 | Synthetic evidence-free fixture | Reject production promotion |

## 19. Validation and open research relay

The MVP SHOULD use finite typed keys, deterministic qualification predicates, explicit uncertainty states, a small versioned registry, simulated executors and independent verification. Compare independent method discovery, shared diagnostic learning, shared remediation learning and joint execution under equivalent budgets and outcome criteria. Measure qualified coverage, false qualification, transfer success, complete cost, coordination failure, recovery and preservation of local alternatives.

Open research includes causal abstraction across heterogeneous domains, learned adaptation interfaces, privacy-preserving group diagnosis, multi-party scheduling, uncertain joint qualification, shared method discovery with incomplete evidence, and controlled proliferation of SIM families. These are research hypotheses, not established advantages.

Relevant conceptual dependencies: RIMTE-016 (shared residuals and shared intervention intelligence), RIMTE-018 (per-node intelligence), RIMTE-019 (GAML), RIMTE-020 (threshold debt), RIMTE-023 (Brain Unit societies), SPEC-011 (UGDT) and SPEC-012 (learning loop). The latter two are planned specifications in the current generation sequence.

**Guiding principle:** Discover common problems, qualify reusable methods independently, and let cooperation grow through verified experience without making shared intelligence an obligation to execute together.
