# SPEC-007 — Pairwise Alignment Record

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Algorithm:** ALG-002 — Pairwise Space Alignment (PSA)  
**Status:** Proposed engineering specification; implementation and validation pending.

## 1. Purpose and scope

A Pairwise Alignment Record (PAR) is a persistent, versioned structural object representing a qualified comparison between two independently evolving spaces. It preserves commonality, directional residuals, uncertainty, dependencies, and intervention experience rather than reducing a relationship to a similarity score.

PSA organizes such records as edges of a typed multigraph. DRDSA (ALG-001) can operate on an individual edge; UA-AND (ALG-003) can compare qualified residuals across selected edges. Neither operation requires a global merger of the participating spaces.

This specification defines a logical contract, not a physical database schema. MUST denotes a conformance requirement, SHOULD a recommended default, and MAY an optional extension. The MVP uses finite typed keys, explicit predicates, and interval measurements.

## 2. Architectural position

![Pairwise Space Alignment architecture](../figures/Fig-008-Pairwise-Space-Alignment-Architecture.png)

*Planned figure reference; the illustration is a proposed architecture, not evidence of implementation.*

A PAR MUST distinguish the following responsibilities:

- Source-space ownership and independent evolution.
- Qualified perspective mapping and comparison.
- Persistent representation of the resulting relationship.
- Intervention proposal, qualification, authorization, execution, and verification.
- Learning from positive and negative experience.

A record is not a contract to cooperate. A graph edge does not confer authority over either endpoint. An alignment group is not necessarily a coalition or organization.

## 3. Logical record model

Define the candidate logical envelope

`PAR = (I, S, C, L, A, D, J, H, V, G)`.

| Component | Responsibility |
|---|---|
| I | Stable identity and lineage |
| S | Ordered endpoint references and pinned snapshots |
| C | Comparison contract and scope |
| L | Directional mapping references and qualification |
| A | CCC, directional residuals and alignment states |
| D | Dependencies and invalidation index |
| J | Intervention method intelligence references |
| H | Observation, intervention and verification history |
| V | Revision, lifecycle and freshness |
| G | Governance, disclosure and access boundaries |

These are logical responsibilities, not mandatory storage columns. A relational implementation MAY normalize them into separate tables; a graph implementation MAY attach references to an edge; a distributed implementation MAY expose authorized projections through service interfaces.

## 4. Identity, orientation and graph organization

Every PAR MUST have a stable `par_id` and immutable revision identifier. Endpoint identities MUST include their owning namespace and space identity. Endpoint snapshots MUST be pinned by revision, not resolved implicitly to the latest state during a calculation.

The canonical orientation in this project is RS to SS. RS-originating and SS-originating residuals refer to this orientation, not to the direction of a network request or the party responsible for an intervention. Reversing an edge requires an explicit transformation of direction labels and requalification of asymmetric predicates and mappings.

Multiple records MAY connect the same endpoints under distinct comparison contracts, perspectives, time windows or purposes. The graph is therefore a typed multigraph, not a simple undirected similarity graph. A compatible revision of a comparison contract MAY retain record identity; a material change of purpose or semantics MUST create a new lineage or explicitly linked successor. Historical revisions MUST remain distinguishable.

A lookup index SHOULD support endpoint, perspective, purpose, lifecycle and revision. Access to graph adjacency MUST respect disclosure policy; even the existence of a relationship may be restricted.

## 5. Comparison contract and mapping

The comparison contract MUST pin the canonical universe or key-generation rule, predicate semantics, orientation, units, granularity, tolerance, scope, effective time, evidence requirements, missing-value policy and governance policy.

Mapping MUST be qualified under SPEC-002. Semantic, metric, granularity, context/time, evidence and governance dimensions MUST be evaluated independently. A mandatory FAIL or UNKNOWN MUST NOT be converted into a positive comparison result by averaging scores.

A PAR MAY retain partially qualified comparisons. Qualification is per scope and key where necessary. An unresolved key MUST NOT invalidate unrelated qualified keys unless a declared dependency requires it. A failed mapping MUST be represented as a mapping residual, not automatically as a substantive mismatch.

Caller-side mapping responsibility does not authorize unrestricted access to another space. Only permitted projections may be exchanged. The caller MUST retain the mapping version, information-loss declaration and qualification evidence used to construct the record.

## 6. Alignment payload and invariants

For a finite, fully observed, symmetric membership contract, let X and Y denote qualified projections. Then

`CCC = X ∩ Y`, `R_RS = X \\ Y`, and `R_SS = Y \\ X`.

The three sets are pairwise disjoint and reconstruct X and Y by union with CCC. These identities apply only to the qualified, known membership domain. Unknown membership MUST remain outside the asserted decomposition.

For each canonical key the PAR MUST retain ALIGNED, UNALIGNED, UNKNOWN or NOT_APPLICABLE, together with the predicate and evidence references. Mutual absence may satisfy a symmetric predicate without producing positive CCC. Extra capacity may be an SS-originating residual without violating a minimum-capacity predicate.

Each residual MUST identify its origin, type, canonical key, scope, evidence, qualification, and metric or interval if applicable. Substantive, mapping and evidence residuals MUST be distinguishable. Only confirmed substantive UNALIGNED residuals with the required direction and type are eligible for strict UA-AND after second-level qualification.

For a lower-bound capacity requirement r and qualified capacity interval [l,u], with tolerance t, ALIGNED holds if l >= r-t; UNALIGNED holds if u < r-t; otherwise the state is UNKNOWN. Missing or unqualified evidence does not justify either definite outcome.

## 7. Illustrative machine-readable record

The following JSON is synthetic and illustrates the envelope rather than a complete JSON Schema. References are illustrative identifiers, not claims of existing registry entries.

```json
{
  "par_id": "PAR-A",
  "revision": 7,
  "schema_version": "0.1.0",
  "orientation": "RS_TO_SS",
  "endpoints": {
    "rs": {"space_id": "RS-ANALYTICS", "revision": 3},
    "ss": {"space_id": "SS-A", "revision": 5}
  },
  "comparison_contract": {
    "id": "CC-ANALYTICS", "revision": 2,
    "scope": "analytics-pilot",
    "missing_policy": "UNKNOWN",
    "keys": ["certified-compute", "compatible-interface", "evidence-controls"]
  },
  "mapping": {"id": "MAP-A", "revision": 4, "status": "PASS"},
  "alignment": {
    "positive_ccc": ["evidence-controls"],
    "entries": [
      {"key": "certified-compute", "state": "UNALIGNED", "residual_ref": "RES-A-1"},
      {"key": "compatible-interface", "state": "UNALIGNED", "residual_ref": "RES-A-2"},
      {"key": "evidence-controls", "state": "ALIGNED", "evidence_ref": "EV-A-3"}
    ],
    "residuals": [
      {"id": "RES-A-1", "origin": "RS_ORIGINATING", "class": "SUBSTANTIVE", "type": "CAPACITY_SHORTFALL", "key": "certified-compute", "required": 6, "observed_interval": [4, 4], "unit": "certified-capacity-unit", "evidence_ref": "EV-A-1"},
      {"id": "RES-A-2", "origin": "RS_ORIGINATING", "class": "SUBSTANTIVE", "type": "INTERFACE_GAP", "key": "compatible-interface", "evidence_ref": "EV-A-2"}
    ]
  },
  "dependencies": ["RS-ANALYTICS@3", "SS-A@5", "CC-ANALYTICS@2", "MAP-A@4", "EV-A-1", "EV-A-2", "EV-A-3"],
  "method_refs": [{"id": "IMA-CAPACITY-PILOT", "status": "PROPOSED"}],
  "history_refs": [],
  "lifecycle": "ACTIVE",
  "execution_authority": "NONE",
  "disclosure_policy_ref": "POL-A"
}
```

ACTIVE indicates an available comparison record, not that all keys are aligned or that intervention is authorized. The example uses a minimum-capacity predicate for compute and typed presence predicates for the other keys; positive CCC is explicitly defined by this illustrative contract rather than inferred from every ALIGNED state.

## 8. Lifecycle and consistency

Recommended lifecycle: PROPOSED → QUALIFYING → ACTIVE → STALE → REQUALIFYING → ACTIVE. SUSPENDED and RETIRED are additional states. A failed qualification MAY produce a blocked record with diagnostic evidence rather than deleting the record.

Published revisions MUST be immutable. Freshness is evaluated against the dependency versions, effective time and policy. A historical snapshot may remain valid for its historical question while being stale for current operational use.

A new revision MUST be published atomically with its dependency references and alignment payload. Concurrent writers MUST use an expected-revision check or equivalent transaction mechanism. A conflict requires reconciliation or recomputation, not silent last-writer replacement.

A stale record MUST NOT be used as current evidence for execution or group intersection. A group MAY deliberately pin historical revisions for reproducible analysis if its contract permits that time scope.

## 9. Logical interfaces

| Interface | Contract |
|---|---|
| `create_par(endpoints, contract)` | Create a proposed identity and pinned scope |
| `qualify_par(par_id, snapshots)` | Evaluate mapping and evidence qualifications |
| `compute_alignment(qualified_inputs)` | Produce CCC, residuals and explicit states |
| `publish_revision(expected_revision, payload)` | Atomically publish a consistent revision |
| `get_par(id, revision)` | Retrieve an authorized immutable snapshot |
| `find_pairs(query, policy)` | Search authorized graph edges |
| `get_delta(old_ref, new_ref)` | Return typed changes and scope differences |
| `invalidate(dependency_event)` | Mark affected operational results stale |
| `attach_experience(par_ref, event)` | Append provenance-linked learning evidence |
| `project_for_group(par_ref, group_contract)` | Produce a second-level qualified residual projection |

The interfaces MAY be local functions or remote services. Mutating calls SHOULD carry idempotency identifiers. No interface listed here grants execution authority.

## 10. Reference procedure

```text
REFRESH_PAR(id, requested_scope, budget):
    old = read_authorized_current_revision(id)
    inputs = pin_endpoint_snapshots_and_contract(old, requested_scope)
    mapping = qualify_mapping(inputs, budget)
    if mapping blocks entire scope:
        publish_diagnostic_revision(old, mapping)
        return BLOCKED
    affected = dependency_closure(old, inputs, mapping)
    if scope_changed or closure_unreliable:
        affected = all_keys(inputs.contract)
    result = reuse_only_still_valid_entries(old, affected)
    for key in affected:
        result[key] = compare_qualified_key(inputs, mapping, key)
        retain_evidence_and_unknown_reasons(result[key])
    payload = assemble_ccc_residuals_dependencies(result)
    assert_contract_invariants(payload)
    if inputs_changed_since_pin():
        return RETRY_OR_DEFER
    new = atomic_publish(old.revision, payload)
    emit_versioned_delta(old, new)
    invalidate_dependent_group_projections(old, new)
    return new
```

A DRDSA invocation MAY consume the published record and propose a bounded intervention. Any resulting change MUST be observed through a new snapshot and verified independently. The proposal itself MUST NOT overwrite the observed alignment state.

## 11. Incremental maintenance and computational economy

Maintain reverse indexes from endpoint objects, mapping revisions, evidence, contracts and policies to dependent PAR keys. Maintain a second reverse index from PAR revisions to dependent group projections. A change event SHOULD identify its source revision and affected scope.

For finite hash-indexed keys, initial decomposition has expected O(n+m) time for projection sizes n and m. With k affected keys and a traversed dependency references, indexed maintenance may require O(k+a) work, assuming constant-time key lookup and bounded per-key comparison. Tree summaries may add O(kd) work for depth d. These bounds exclude mapping generation, qualification, external evidence acquisition, execution, storage replication and unbounded dependency closure.

A full recomputation oracle MUST be retained for MVP tests. Incremental and full computation MUST agree on the same pinned inputs and comparison contract. If a dependency index is incomplete or a mapping change affects the canonical universe, the system MUST conservatively invalidate or recompute the broader scope.

Computational economy is a hypothesis to measure, not a consequence of merely storing records. Include indexing, maintenance, stale-result recovery and coordination in the cost ledger.

## 12. Pairwise intervention and learning intelligence

Each PAR MAY reference local method assets, diagnostic hypotheses, qualification records, execution contracts, verification contracts and counterexamples. The history SHOULD distinguish proposed, qualified, authorized, executed and independently verified events.

A method learned at one pair MAY seed another pair through weak inheritance. Transfer requires independent applicability qualification; execution authority never transfers automatically. A shared residual signature is a retrieval cue, not proof of a shared cause.

The record SHOULD support both downward adaptation of mother methods and upward abstraction of verified local experience. Negative transfer MUST remain visible. Method learning MUST NOT rewrite prior evidence or silently relax mandatory gates.

## 13. Group projection and canonical laboratory

Consider four PARs linking one analytics RS to four independently evolving departments. Under a qualified group contract the synthetic state matrix is:

| Canonical key | PAR-A | PAR-B | PAR-C | PAR-D |
|---|---|---|---|---|
| certified-compute | U | U | U | U |
| compatible-interface | U | A | U | ? |
| evidence-controls | A | U | A | U |

A = ALIGNED; U = confirmed UNALIGNED; ? = UNKNOWN. There are 3 aligned, 8 unaligned and 1 unknown entries out of 12. Assuming the U entries have compatible substantive residual types and orientations, the full group has certified-compute as its strict common residual. The A/C subgroup additionally shares compatible-interface; B/D additionally shares evidence-controls.

The group MUST pin member revisions and qualify the canonical residual projection independently of pairwise mapping. Unknown entries MUST NOT be silently dropped. If D's interface state becomes U, the full group's interface intersection still fails because B is aligned.

A and C may have hardware shortages while B has a certification problem and D's cause remains unknown. Their shared compute residual does not establish a shared cause or intervention. A/C may reuse a capacity-service method, but demands of 6 and 5 cannot be served concurrently by capacity 10. Both independent capacity checks may pass while collective feasibility fails. Group execution requires its own qualification and authorization.

## 14. Growth accounting and governance

A PAR SHOULD report discovery, mapping improvement, substantive growth, qualification change, retirement and scope change separately. Compare alignment rates on a fixed universe and contract; report unknown and not-applicable counts separately. A newly disclosed constraint is not automatically deterioration, and deleting a difficult key is not substantive growth.

The record MUST preserve legitimate dissent, refusal, exit and alternative objectives. Withheld information MUST NOT be treated as evidence of deficiency. Access revocation MUST invalidate operational use of affected projections while respecting applicable retention and audit obligations. Shared method references MUST NOT disclose restricted source evidence.

MTE (Minimal Threshold Evolution) qualification concerns viable entry into a transition; MET (Method Evolution and Transfer) concerns learning and transferring methods. A PAR may support both responsibilities without conflating them. Threshold debt and future freedom SHOULD be recorded through the relevant intervention and verification contracts.

## 15. MVP conformance tests

| ID | Fixture and required result |
|---|---|
| T01 | Same endpoints, different contracts: distinct typed edges. |
| T02 | Endpoint revision changes: historical revision remains immutable. |
| T03 | Reverse asymmetric edge: requalify rather than swap blindly. |
| T04 | Known finite sets: exact disjoint decomposition and reconstruction. |
| T05 | Unknown membership: no asserted substantive mismatch. |
| T06 | Mutual absence: aligned under symmetric predicate, no positive CCC. |
| T07 | Excess capacity: surplus retained without automatic task failure. |
| T08 | Unqualified mapping: diagnostic residual, not confirmed U. |
| T09 | Expired evidence: affected current entries become stale or unknown. |
| T10 | Unrelated object update: unaffected qualified entries remain reusable. |
| T11 | Changed canonical universe: invalidate affected comparison scope. |
| T12 | Concurrent revision conflict: reject or reconcile stale writer. |
| T13 | Duplicate event: no duplicate committed intervention history. |
| T14 | Partial publication failure: no mixed-version visible payload. |
| T15 | Incremental refresh: matches full recomputation oracle. |
| T16 | Proposed intervention: observed state remains unchanged. |
| T17 | Failed verification: preserve counterexample and actual outcome. |
| T18 | Transferred method: no inherited execution authority. |
| T19 | Pairwise PASS but group mapping FAIL: no strict group result. |
| T20 | Group member revision changes: invalidate current group projection. |
| T21 | Canonical matrix: full intersection contains compute only. |
| T22 | D interface becomes U: B still disproves full interface intersection. |
| T23 | Shared capacity 10, demands 6 and 5: collective concurrency fails. |
| T24 | Scope reduction: report scope change, not substantive improvement. |
| T25 | Disclosure revoked: prevent unauthorized current projection. |
| T26 | Budget exhausted: return deferred work without unbounded retries. |

These are proposed acceptance tests, not executed test results.

## 16. Implementation and benchmark relay

Start with an in-memory typed edge store, deterministic comparator, immutable revisions and reverse dependency indexes. Add a full recomputation oracle before optimizing incremental updates. Next add group projection adapters and a simulated intervention executor with an independent verifier. Distributed storage, learned mapping, approximate CCC and multi-party transactions remain extensions.

Compare global recomputation, independent pairwise matching and persistent indexed PSA under identical workloads, evidence, contracts and budgets. Vary edge density, update locality, mapping churn and group overlap. Measure correctness, latency, memory, total maintenance cost, stale-result incidence, reuse and negative transfer. Include workloads where persistent indexing costs more than recomputation. No comparative advantage is asserted without measurement.

## 17. Related specifications and research relay

- [SPEC-001 — Dual Space Representation](SPEC-001-Dual-Space-Representation.md)
- [SPEC-002 — Perspective Mapping and Qualification](SPEC-002-Perspective-Mapping-and-Qualification.md)
- [SPEC-003 — CCC and Dual Residual Representation](SPEC-003-CCC-and-Dual-Residual-Representation.md)
- [SPEC-004 — Dual Residual Driven Alignment Algorithm](SPEC-004-Dual-Residual-Driven-Alignment-Algorithm.md)
- [SPEC-005 — Intervention Method and Execution Contract](SPEC-005-Intervention-Method-and-Execution-Contract.md)
- [SPEC-006 — MTE Qualification and Intervention Scoring](SPEC-006-MTE-Qualification-and-Intervention-Scoring.md)
- [RIMTE-013 — Pairwise Space Alignment](../papers/RIMTE-013-Pairwise-Space-Alignment.md)
- [SPEC-008 — Pairwise Alignment Group](SPEC-008-Pairwise-Alignment-Group.md) (planned)
- [SPEC-009 — Unaligned AND Operator](SPEC-009-Unaligned-AND-Operator.md) (planned)

Open research includes automatic dependency discovery, learned pair selection, privacy-preserving group projections, cross-pair method transfer and the economics of persistent relationship intelligence. These are candidate research directions, not validated capabilities.

**Guiding principle:** Preserve the intelligence of each relationship as a growing structural asset, without confusing a qualified comparison with a shared cause, a shared method, or a right to act.
