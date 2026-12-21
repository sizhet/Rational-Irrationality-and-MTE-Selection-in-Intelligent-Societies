# SPEC-005 — Intervention Method and Execution Contract

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and validation pending  
**Dependencies:** SPEC-001 through SPEC-004  
**Related research:** RIMTE-009, RIMTE-012, RIMTE-016, RIMTE-018–023

## 1. Purpose and normative boundary

This specification defines the reusable intervention method asset and the context-bound contracts through which a proposed intervention becomes eligible for execution and independent verification. It connects Dual-Residual Driven Space Alignment (DRDSA) with Growing Alignment Method Learning (GAML), Method Evolution and Transfer (MET), Flow Intelligence Units (FIU), Node CCC Intelligence Inheritance (NCII), and Brain Unit Society Intelligence (BUSI).

MUST denotes a required property of a conforming MVP; SHOULD denotes a recommended property whose omission requires justification; MAY denotes an optional extension. These requirements are proposed, not an established industry standard. MTE means Minimal Threshold Evolution, not MET.

The specification is implementation-neutral. A method MAY be a rule, SQL operation, optimization routine, human procedure, FIU composition, or model-assisted workflow. A method description is not an executable authorization. A valid contract is not evidence that the intervention succeeded.

The central principle is to preserve reusable intelligence independently of the particular resources, authority, and evidence that qualify one execution.

## 2. Intelligence responsibility separation

| Responsibility | Input | Output | Boundary |
|---|---|---|---|
| Generation | Residual signatures, diagnostic evidence, method library | Candidate method and adaptation proposal | No execution authority |
| Qualification | Candidate, current snapshots, policy, dependencies | PASS, FAIL or UNKNOWN with reasons | No implied permission |
| Execution | Qualified instance and explicit authorization | Execution receipts and observed effects | Bounded by contract |
| Verification | Frozen evaluation contract, receipts, independent observations | Outcome and evidence record | Cannot silently redefine success |
| Learning | Verified outcomes, failures and counterexamples | Revised assets and lineage | Cannot inherit authority |

Logical independence MUST be preserved even when one service implements multiple responsibilities. Verification SHOULD use independent observations and, for consequential actions, a reviewer or service independent of the method proposer and executor. Conflicts of interest MUST be recorded. The executor MUST NOT unilaterally certify its own success.

## 3. Intervention families

The method registry MUST distinguish the following families. A method MAY belong to multiple families when its effects are explicitly represented.

| Code | Family | Typical intervention |
|---|---|---|
| RSI | Rational Space Intervention | Correct an objective, incorporate omitted constraints, revise a candidate method |
| SSI | Selection Space Intervention | Develop capability, allocate resources, improve operational readiness |
| CST | Cross-Space Translation | Qualify semantic or metric mapping, improve evidence exchange |
| ISG | Intermediate Structure Generation | Introduce an adapter, pilot, transitional coalition or staged path |

Residual origin MUST NOT mechanically determine intervention family. A rational-originating shortfall may reveal an unrealistic requirement. A selection-originating surplus may reveal an opportunity for rational-space growth. Mapping and evidence residuals SHOULD first receive translation or diagnostic treatment rather than an assumed substantive intervention.

A method MUST declare its intended target and its possible effects on other spaces. Legitimate disagreement, refusal, or a protected constraint MUST NOT be treated as a defect that the method is entitled to eliminate.

## 4. Intervention Method Asset (IMA)

The logical asset is defined as:

`IMA = (I, F, S, A, M, P, X, V, L, G)`

| Field | Meaning |
|---|---|
| I | Stable identity, version, owner and provenance |
| F | Intervention family and intended effect |
| S | Residual signature and diagnostic hypotheses |
| A | Applicability envelope and exclusions |
| M | Method core, typed steps and composition references |
| P | Adaptation parameters and permitted ranges |
| X | Execution contract template |
| V | Verification contract template |
| L | Learning history, evidence and lineage |
| G | Governance, disclosure and intellectual-property boundaries |

The IMA MUST reference immutable versions of its core and contract templates. The asset MAY be indexed by canonical residual keys, cause hypotheses, capability requirements, intervention family, or method similarity. Index similarity is a retrieval signal, not proof of applicability.

A method version MUST distinguish observed facts, assumptions, predicted effects, and verified effects. Missing evidence MUST remain visible. An asset MUST NOT label itself generally verified on the basis of a single local success.

### 4.1 Applicability envelope

The envelope MUST identify the problem scope, compatible perspectives and mapping versions, required capabilities, resource bounds, environmental assumptions, mandatory constraints, known exclusions, and evidence supporting each claimed condition. It SHOULD specify expected effect intervals and failure modes.

An exclusion is not simply a low score. A confirmed incompatible prerequisite MUST prevent qualification. An unknown prerequisite MUST trigger deferral or a separately qualified diagnostic probe. An optional preference MAY be scored after mandatory gates pass.

### 4.2 Method core and adaptation

The method core MUST declare typed inputs, outputs, dependencies, permitted effects, and error semantics. Adaptation parameters MUST be distinguishable from invariant method logic. A modification outside the declared adaptation envelope MUST create a new candidate version or child asset, with fresh qualification.

A composite method MUST identify component versions and inter-step dependencies. Qualification of individual components does not establish qualification of the composition. Shared resources, incompatible assumptions and cumulative side effects MUST be checked independently.

## 5. Mother–child methods and weak inheritance

A mother method represents a reusable skeleton, not a universally authorized operation. A child method binds or modifies that skeleton for a more specific environment. Lineage MUST preserve parent references, inherited components, local modifications, evidence scope and known counterexamples.

Inheritance is weak and conditional. Structural interfaces MAY be reused exactly when versions and semantics match. Applicability evidence MAY be transferred as a hypothesis or supporting evidence when its context is relevant. Local method qualification MUST be performed again. Execution authority MUST never be inherited from a parent method or a prior execution.

Upward abstraction MAY discover a mother method from independently verified children. Conflicting child evidence SHOULD narrow the envelope, produce separate branches, or trigger further experiments rather than be discarded. A retired method MAY remain accessible as historical evidence subject to disclosure policy.

The registry SHOULD distinguish PROPOSED, LOCALLY_VERIFIED, TRANSFER_CANDIDATE, SUSPENDED and RETIRED. These labels describe asset maturity, not permission to execute. Transfer candidates require evidence across their claimed envelope; local verification alone is insufficient.

## 6. Execution Contract (EC)

An EC is a context-bound instance of an IMA. It MUST pin the method version, comparison contract, input snapshots and relevant evidence versions. It MUST identify the responsible actors and the authority under which each side effect is permitted.

| Contract component | Required content |
|---|---|
| Identity | Contract ID, version, method reference, correlation and idempotency keys |
| Scope | Target objects, allowed changes, prohibited effects, purpose |
| Preconditions | Mandatory predicates, evidence references, freshness limits |
| Resources | Budget, capacity, reservations, time window, dependency constraints |
| Authority | Grant reference, issuer, authorized actor, scope, expiry and revocation check |
| Execution | Ordered or dependency-linked steps, checkpoints, retry policy |
| Safety | Stop conditions, risk bounds, containment and escalation |
| Recovery | Rollback or compensation plan, irreversibility declaration |
| Verification | Pinned verification contract and required observations |
| Audit | Receipts, timestamps, provenance, access and retention policy |

An EC MUST distinguish proposed resources from reserved resources. An estimate is not a reservation. A proposed authority grant is not a valid grant. For shared execution, the contract MUST identify each participant's commitments and the collective feasibility check.

### 6.1 Contract lifecycle

The proposed lifecycle is DRAFT → QUALIFYING → QUALIFIED → AUTHORIZED → RUNNING → EXECUTED → VERIFYING → CLOSED. BLOCKED, STALE, ABORTED and COMPENSATION_REQUIRED are explicit branches. CLOSED MUST carry an outcome classification rather than imply success.

QUALIFIED requires all mandatory qualification gates to pass. AUTHORIZED additionally requires a current, scoped grant and required resource commitments. Immediately before execution, the executor MUST recheck relevant versions, reservations, authority and stop conditions. A stale contract MUST be requalified, not silently rebound to newer snapshots.

If authorization is revoked during execution, the executor MUST stop further unauthorized effects and follow the permitted safe-stop or recovery procedure. A new grant is required for actions outside the original scope.

## 7. MTE qualification and intervention selection

MTE qualification asks whether a bounded intervention can cross a specified viable entry threshold without violating mandatory constraints. It does not require a globally optimal final state, nor does it license the relaxation of safety, legal, or consent requirements.

Mandatory gates MUST cover semantics and evidence, capability and resources, authority and governance, safety, cooperation dependencies, and execution and verification readiness. Each gate returns PASS, FAIL or UNKNOWN with a reason and evidence reference. NOT_APPLICABLE is allowed only when the contract explicitly establishes that the gate does not apply.

Aggregation is noncompensatory: any mandatory FAIL blocks execution; absent a FAIL, any unresolved mandatory UNKNOWN blocks execution. Only fully qualified candidates enter comparative scoring. Qualification does not replace explicit authorization.

A baseline score MAY be defined as `E[delta_value] / (cost + lambda*risk + epsilon)` with compatible normalized quantities and documented assumptions. SPEC-006 will specify multi-perspective scoring and uncertainty in greater detail. A score MUST NOT override a hard gate. The no-action alternative and independently viable alternatives SHOULD remain visible.

## 8. Verification Contract (VC)

The VC MUST be established before execution and identify the evaluation perspective, baseline snapshot, target predicate, observation window, evidence requirements, tolerances, attribution limitations and adverse-effect checks.

The verifier MUST distinguish execution completion from verified outcome. A successful API response is evidence of a reported operation, not necessarily of improved alignment. Outcomes are VERIFIED_SUCCESS, VERIFIED_FAILURE, PARTIAL, INCONCLUSIVE or NOT_EXECUTED. Partial outcomes MUST identify which predicates passed and which remain unresolved.

The verifier MUST examine newly introduced residuals, effects on other spaces, resource consumption, threshold debt, and relevant governance constraints. It SHOULD compare the outcome against a no-action or alternative baseline where feasible. Causal attribution MUST be qualified when external changes could explain the outcome.

Growth accounting MUST distinguish discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. Removing a requirement from a comparison contract is not automatically substantive growth. An approved scope revision is legitimate but MUST be recorded separately.

## 9. Execution semantics, recovery and concurrency

Every side-effecting step MUST have an idempotency strategy or a declared non-idempotent reconciliation procedure. A timeout MUST NOT be interpreted as proof that an action did not occur. Before retrying an ambiguous operation, the executor MUST reconcile receipts or actual state.

The MVP SHOULD use optimistic version checks for local records and explicit reservations for scarce shared resources. Where atomic cross-system transactions are unavailable, a sequence of bounded commitments and compensating actions MAY be used. Compensation is a new side effect and requires authority. It is not necessarily equivalent to restoring the original state.

Irreversible steps MUST be declared before authorization and require appropriate review. A method without a credible recovery or containment plan MUST NOT be treated as reversible. The executor MUST preserve evidence of partial effects and failed recovery.

Concurrent changes affecting a precondition MUST invalidate or pause the affected contract. Unrelated changes MAY be tolerated only if dependency analysis demonstrates that the pinned qualification remains valid. A full requalification oracle SHOULD be available for testing incremental invalidation.

## 10. Machine-readable example

The following synthetic JSON is an illustrative logical representation, not a complete production schema. The proposed pilot is intentionally not authorized.

```json
{
  "method": {
    "id": "IMA-CAPACITY-PILOT-001",
    "version": 1,
    "status": "PROPOSED",
    "families": ["SSI", "ISG"],
    "residual_signature": "CERTIFIED_CAPACITY_SHORTFALL",
    "cause_hypotheses": ["PHYSICAL_CAPACITY_LIMIT"],
    "applicability": {
      "required": ["COMPATIBLE_WORKLOAD", "CERTIFIED_RESOURCE"],
      "excluded": ["UNRESOLVED_CERTIFICATION_FAILURE"],
      "evidence_refs": []
    },
    "core": "bounded-capacity-pilot",
    "parent_refs": [],
    "adaptation": {"pilot_budget_max": 5, "pilot_threshold": 60},
    "execution_template": "ECT-PILOT-v1",
    "verification_template": "VCT-CAPACITY-v1"
  },
  "execution_contract": {
    "id": "EC-PILOT-001",
    "version": 1,
    "state": "DRAFT",
    "method_ref": "IMA-CAPACITY-PILOT-001@1",
    "snapshot_refs": ["RS-001@3", "SS-A@7"],
    "comparison_contract_ref": "CAPACITY-CONTRACT@1",
    "scope": "isolated pilot environment",
    "budget": {"limit": 5, "reserved": 0, "unit": "synthetic-cost-unit"},
    "mandatory_gates": {"resource": "UNKNOWN", "governance": "UNKNOWN"},
    "authority": {"status": "NONE", "grant_ref": null},
    "idempotency_key": "pilot-001-stage-1",
    "stop_conditions": ["BUDGET_EXCEEDED", "AUTHORITY_REVOKED"],
    "recovery": "release pilot reservation and restore isolated configuration",
    "verification_ref": "VC-PILOT-001@1"
  },
  "verification_contract": {
    "id": "VC-PILOT-001",
    "version": 1,
    "baseline_capacity": 50,
    "required_capacity": 60,
    "capacity_unit": "certified-capacity-unit",
    "observation_window": "one defined pilot test cycle",
    "required_checks": ["CERTIFICATION", "CAPACITY", "COST", "ADVERSE_EFFECTS"],
    "independent_verifier_ref": null,
    "outcome": "NOT_EXECUTED"
  }
}
```

A structural validator MAY accept this draft as well formed. An execution validator MUST reject it because authorization, reservations, required evidence and verifier readiness are not established.

## 11. Reference procedure

```text
INTERVENE(residual, snapshots, budget, policy):
    require qualified comparison or separately scoped diagnostic request
    diagnose residual using evidence and competing hypotheses
    candidates = retrieve_inherit_adapt_generate(residual, diagnosis)
    include no_action alternative
    for candidate in bounded(candidates):
        instantiate EC and VC with pinned versions
        gates = qualify(candidate, EC, VC, snapshots, policy)
        record gates and counterexamples
        if gates contain mandatory FAIL or UNKNOWN:
            defer candidate; optionally propose separately qualified probe
        else:
            add candidate to eligible set
    if eligible set is empty: return DEFERRED
    selected = rank_and_select(eligible, budget, policy)
    if selected is no_action: return NO_ACTION
    obtain explicit authorization and resource commitments
    if authorization absent: return BLOCKED
    revalidate versions, gates, authority and reservations
    if invalid: return STALE_OR_BLOCKED
    receipts = execute_bounded(selected.EC)
    if ambiguous effect: reconcile before any retry
    if stop condition: safe_stop_or_authorized_compensation()
    outcome = independently_verify(selected.VC, receipts)
    append immutable experience record
    update affected spaces and invalidate dependent comparisons
    classify growth, new residuals and threshold debt
    publish permitted method seeds and counterexamples
    return outcome
```

The procedure MUST be bounded by candidate count, probe budget, recursion depth and execution limits. No eligible method is a valid outcome. Repeated failure SHOULD trigger diagnosis or retirement rather than unlimited retries.

## 12. Bottom-up laboratory: staged capacity intervention

Assume initial certified capacity is 50 units, pilot entry requires 60, and full deployment requires 80. A direct deployment costs 15 synthetic cost units, while the current budget is 12. A pilot costs 5 and a conditional second stage is estimated to cost 6. These values are invented for illustration.

The direct method fails the budget gate. The staged method is a candidate, not a guaranteed solution. If the pilot independently verifies capacity 65, consumes 5 units of budget, and introduces no disqualifying effect, the second stage MAY enter fresh qualification with remaining budget 7. Its estimated cost 6 fits that budget, but its actual capacity, resource, governance and verification gates still need to pass.

If the pilot verifies only 58, the second-stage prerequisite fails. The system MUST record the failure, preserve the remaining budget, investigate the cause and consider an authorized recovery or alternative path. It MUST NOT continue simply because the original plan predicted 65.

A second example concerns shared execution. A and C each need 6 and 5 concurrent capacity units. A proposed shared service offers 10. Both individual checks pass, but the joint demand is 11; collective qualification fails by 1. A schedule change MAY resolve the conflict only if simultaneous operation is not mandatory and the revised schedule independently qualifies.

Independent execution costs 16; shared execution is estimated at `14 + coordination_cost`. Conditional savings are `2 - coordination_cost` under equivalent verified service. A positive saving cannot compensate for the collective capacity failure. Knowledge sharing and method sharing MAY continue even when joint execution is blocked.

## 13. Threshold debt and evolutionary freedom

A viable entry method MAY defer a nonmandatory cost or create a future migration obligation. Such threshold debt MUST be explicitly recorded with type, amount or qualitative exposure, owner, affected parties, repayment condition, horizon and uncertainty. Mandatory safety, authorization and rights constraints MUST NOT be deferred as debt.

The contract SHOULD preserve portability, alternative methods, exit conditions and independent exploration. An intervention that improves current alignment while creating an unacceptable lock-in MUST fail the relevant governance gate. Debt transfer MUST NOT be reported as repayment unless the obligation is actually discharged under the declared accounting boundary.

## 14. Logical interfaces and integration

| Interface | Responsibility |
|---|---|
| `retrieve_methods(signature, scope)` | Return candidates and retrieval evidence |
| `derive_child(parent_ref, adaptation)` | Create versioned candidate lineage |
| `instantiate_contract(method_ref, snapshots)` | Bind EC and VC without granting authority |
| `qualify_contract(contract_ref)` | Return gate decisions and reasons |
| `authorize_contract(contract_ref, grant_ref)` | Validate explicit scoped authorization |
| `execute_contract(contract_ref, key)` | Execute only within current authorized bounds |
| `verify_outcome(vc_ref, receipts)` | Produce independent outcome record |
| `recover_execution(contract_ref, evidence)` | Propose or perform authorized recovery |
| `record_experience(outcome_ref)` | Append evidence and lineage |
| `invalidate_dependents(change_event)` | Mark affected contracts and comparisons stale |

DRDSA consumes these interfaces at the intervention stage. PSA attaches execution and verification references to pairwise alignment records. UA-AND supplies shared residual candidates, not collective authorization. UGDT nodes MAY organize method assets at multiple granularities. BUSI structural contracts MAY wrap multiple local ECs with explicit commitments and collective qualification. FIU MAY implement method cores; NCII MAY support weak inheritance; MET supplies the generation–execution–verification separation.

## 15. Incremental maintenance and computational economy

An implementation SHOULD index method versions, residual signatures, precondition dependencies, authority grants and active contracts. A change event MUST identify affected references and invalidate their dependent qualifications. Historical receipts MUST remain immutable; corrections are appended with provenance.

With indexed dependencies, local invalidation has conditional cost O(k+a), where k is the number of changed indexed entries and a the number of affected references traversed. This excludes diagnosis, mapping, candidate generation, resource arbitration, external execution and verification. Dense dependency graphs can eliminate locality advantages. Full recomputation under the same snapshot and policy is the correctness baseline.

Method reuse economy MUST include retrieval, adaptation, requalification, maintenance, coordination and failed-transfer costs. A method library that increases these costs without equivalent verified benefit is not automatically an improvement.

## 16. MVP conformance tests

These are proposed acceptance tests; none is reported as executed.

| ID | Fixture | Required result |
|---|---|---|
| T01 | Valid draft with no authority | Structural pass; execution blocked |
| T02 | Mandatory gate UNKNOWN | Candidate deferred |
| T03 | High score with mandatory FAIL | Candidate excluded |
| T04 | Child inherits parent method | Fresh local qualification required |
| T05 | Child inherits prior grant reference | No automatic authorization |
| T06 | Adaptation outside declared envelope | New candidate version |
| T07 | Individually valid components conflict | Composition blocked |
| T08 | Snapshot changes relevant prerequisite | Contract stale |
| T09 | Unrelated snapshot change | Retain only with dependency proof |
| T10 | Expired or revoked grant | Stop unauthorized effects |
| T11 | Shared demand 11, capacity 10 | Collective FAIL |
| T12 | Pilot 65, threshold 60 | Eligible for fresh stage qualification |
| T13 | Pilot 58, threshold 60 | Stage two blocked |
| T14 | Timeout after possible side effect | Reconcile before retry |
| T15 | Duplicate idempotency key | No duplicate intended effect |
| T16 | Partial execution with recovery failure | Preserve effects and escalate |
| T17 | Executor reports success without evidence | INCONCLUSIVE verification |
| T18 | Target achieved with prohibited effect | Not VERIFIED_SUCCESS |
| T19 | Evaluation target changed after execution | Record scope change, no silent success |
| T20 | Mandatory constraint deferred as debt | Qualification FAIL |
| T21 | Participant refuses optional cooperation | Respect refusal; retain alternatives |
| T22 | Counterexample outside parent envelope | Preserve evidence and revise candidate lineage |
| T23 | Incremental invalidation vs full oracle | Equivalent affected qualification states |
| T24 | Candidate or retry budget exhausted | Bounded termination |

## 17. Research relay and open boundaries

The first MVP SHOULD implement deterministic contract validation, a small typed method registry, a simulated executor, independent predicate-based verification and explicit failure injection. No live organizational authority or financial transaction is required. Compare G0 Global Re-Optimization, G1 Independent Pairwise Matching, G2 DRDSA, G3 PSA plus UA-AND, and G4 GAML under equivalent evidence, constraints and evaluation budgets.

Open research includes learning applicability envelopes, uncertain causal diagnosis, distributed reservation protocols, strategic misreporting, privacy-preserving evidence exchange, compensation under irreversible effects, and learning when not to reuse a method. MBA researchers can contribute domain-specific methods and verification predicates; AI engineers can implement the contract machinery and test transfer economics. Neither role alone establishes empirical effectiveness.

This specification intentionally does not prescribe a universal workflow engine, production security protocol, or complete JSON Schema. The proposed interfaces and lifecycle require implementation review and adversarial testing before consequential use.

## 18. Navigation and guiding principle

- Previous: [SPEC-004 — Dual-Residual Driven Alignment Algorithm](SPEC-004-Dual-Residual-Driven-Alignment-Algorithm.md)
- Next: [SPEC-006 — MTE Qualification and Intervention Scoring](SPEC-006-MTE-Qualification-and-Intervention-Scoring.md)
- Related: [RIMTE-018 — Per-Node Intervention Intelligence](../papers/RIMTE-018-Per-Node-Intervention-Intelligence.md)
- Related: [RIMTE-022 — From Management Knowledge to AI-Native Intelligence](../papers/RIMTE-022-From-Management-Knowledge-to-AI-Native-Intelligence.md)
- Planned figure: [Fig-007 — MTE Qualification and Growing Intervention Paths](../figures/Fig-007-MTE-Qualification-and-Growing-Intervention-Paths.png)

> Let methods grow through inheritance and verified experience, but bind every execution to its own qualified reality, explicit authority, and independently verifiable consequences.
