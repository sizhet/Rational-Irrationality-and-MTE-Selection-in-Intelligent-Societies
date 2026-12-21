# SPEC-001 — Dual-Space Representation

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; not implementation-validated  
**Scope:** MVP logical representation, identity, versioning, evidence, constraints, and interfaces

## 1. Purpose and normative language

This specification translates the conceptual dual-space architecture into a minimal implementable contract. It supports independently evolving Rational Spaces (RS) and Selection Spaces (SS), qualified perspective mapping, dual-residual computation, pairwise alignment, group residual discovery, and growing alignment method learning.

MUST, SHOULD, and MAY denote requirements, recommendations, and optional extensions within this proposed specification. They do not imply external standardization or empirical validation. The specification defines logical responsibilities rather than a mandatory storage engine, programming language, or centralized authority.

The central design principle is to standardize the interfaces through which intelligence can cooperate without standardizing away the differences through which intelligence can grow.

![Planned dual-space architecture](../figures/Fig-003-Rational-Space-and-Selection-Space.png)

*Figure 003 is a planned repository asset.*

## 2. Scope and non-goals

The MVP MUST support at least one RS and two independently versioned SS instances. It MUST permit more than one RS and allow a participant to maintain both roles. A space is an addressable representation of a bounded subject, not necessarily an entire organization or a physically separate database.

RS is not inherently superior to SS. RS represents proposed rationality under declared objectives and evidence; SS represents situated selection and execution conditions. Both can contain errors, omissions, and valuable intelligence. The system MUST NOT interpret an SS-originating residual as resistance that must be eliminated.

This specification does not define a universal utility function, infer human consent from behavior, mandate a shared ontology, or establish that a proposed intervention is causally effective. Mapping qualification, residual semantics, execution contracts, and learning policies are specified separately.

MTE means **Minimal Threshold Evolution**. It is distinct from MET, Method Evolution and Transfer.

## 3. Logical space models

### 3.1 Rational Space

The logical model is `RS_t = (O, K, M, P, E, C, V)_t`.

| Component | Responsibility | Example |
|---|---|---|
| O — Objectives | Desired outcomes and priorities | Certified analytics service |
| K — Knowledge | Domain assertions and assumptions | Capacity requirements |
| M — Methods | Candidate methods and alternatives | Local deployment or shared service |
| P — Perspectives | Comparison dimensions and interpretation contracts | Concurrent certified capacity |
| E — Evidence | Provenance-bearing observations and claims | Load test results |
| C — Constraints | Hard and soft restrictions | Privacy, budget, safety |
| V — Evaluation | Evaluation records and uncertainty | Estimated lifecycle cost |

An objective MUST identify its scope, owner, and revision. A method MUST reference its applicability conditions and execution contract or explicitly indicate that these are unknown. An evaluation MUST identify the objective and evidence versions it evaluates. Candidate methods MUST NOT be represented as verified merely because they are present in RS.

### 3.2 Selection Space

The logical model is `SS_i,t = (A, B, R, T, D, G, H)_i,t`.

| Component | Responsibility | Example |
|---|---|---|
| A — Acceptance | Explicit preferences, consent, refusal, conditional willingness | Willing to join a bounded pilot |
| B — Capabilities | Available skills, services, and executable functions | Certified workload execution |
| R — Resources | Quantities, availability, ownership and reservations | Six capacity units |
| T — Thresholds | Conditions for entry, acceptance or execution | At least eight capacity units |
| D — Dependencies | Technical, social, temporal and resource dependencies | Shared authentication service |
| G — Governance | Authority, permissions, obligations and rights | Data export prohibited |
| H — History | Prior outcomes, commitments and relevant experience | Previous migration failure |

Acceptance, capability, and authorization MUST be distinct. Willingness does not prove capacity; capacity does not imply permission; silence does not imply consent. A refusal MUST be preserved as an explicit state where disclosure is authorized. A participant MAY withhold information without that information being classified as false.

The seven components in each model are logical categories. Implementations MAY use normalized tables, graphs, documents, typed objects, or references to specialist Brain Units. A component can be empty or undisclosed; neither condition implies that its real-world contents are absent.

## 4. Identity, scope, and versioning

Every space MUST have a stable `space_id`, a `role`, an `owner_ref`, a `scope_ref`, and an immutable snapshot revision. The same owner MAY operate multiple spaces. Space identity MUST NOT be derived solely from a display name.

Each object MUST have an identity stable within its space and an object revision. The globally resolvable key is `(space_id, object_id, object_revision)`. A snapshot MUST resolve every referenced object revision consistently. Mutable aliases such as `latest` MAY be used for discovery but MUST be resolved before comparison or execution.

A compatible update creates a new revision. A material change of subject or scope SHOULD create a new identity or explicit lineage branch. Retired identities MUST NOT be silently reused. Snapshot revisions need not be synchronized across spaces: comparison contracts establish compatible observation windows and freshness requirements.

Minimum snapshot metadata:

| Field | Type | Requirement |
|---|---|---|
| space_id | string | Required, stable |
| role | RS or SS | Required |
| owner_ref | string | Required, authority reference |
| scope_ref | string | Required |
| revision | positive integer | Required, monotonic per space |
| parent_revision | integer or null | Required for linear history |
| schema_version | string | Required |
| recorded_at | timestamp | Required |
| effective_at | timestamp | Required |
| components | object | Required, role-specific keys |
| disclosure_policy_ref | string | Required |

Branching histories MAY use explicit parent snapshot identifiers instead of a single parent revision. The MVP MAY restrict updates to a linear history. Recorded time and effective time MUST remain distinguishable, particularly for late evidence.

## 5. Common structural object envelope

Every published object SHOULD use the following logical envelope:

```json
{
  "object_id": "CAPACITY-01",
  "object_revision": 1,
  "kind": "capability",
  "perspective_ref": "P-CAPACITY@1",
  "subject_ref": "analytics-pilot",
  "value_state": "KNOWN",
  "value": 6,
  "unit": "certified-capacity-unit",
  "evidence_refs": ["E-LOAD-01@1"],
  "valid_from": "2026-12-21T00:00:00Z",
  "valid_until": "2026-12-22T00:00:00Z",
  "disclosure": "AUTHORIZED_PARTNERS"
}
```

The example uses synthetic dates and values. A value may be scalar, categorical, interval, structured expression, or reference. The perspective defines the admissible value type. Numeric values MUST carry a unit or an explicit dimensionless declaration. Values with incompatible units MUST NOT be directly compared.

`value_state` is one of KNOWN, UNKNOWN, WITHHELD, NOT_APPLICABLE, or STALE. KNOWN means an assertion is available, not that it is true or qualified. WITHHELD MAY be projected as UNKNOWN for an unauthorized caller. Missing values MUST NOT be converted into zero, false, or refusal. The value-state vocabulary is separate from the alignment outcomes ALIGNED, UNALIGNED, UNKNOWN, and NOT_APPLICABLE.

## 6. Perspectives and cross-space comparison

A Perspective is a versioned interpretation and comparison contract. It MUST specify the subject type, property, value domain, unit, granularity, context, time window, comparison operation, and evidence requirements. A perspective may also specify tolerance, directionality, missing-value policy, and disclosure boundaries.

For example, certified concurrent capacity and average available compute capacity are distinct perspectives. Even if both use the same numeric unit, they cannot be equated without a qualified mapping and a compatible workload contract.

A comparison request MUST pin both snapshot revisions and the comparison perspective revision. Caller-side mapping, consistent with DSMEI and BUSI, MAY translate the counterparty's disclosed perspective into a canonical comparison perspective. The mapping MUST retain provenance, declared loss, applicability conditions, and qualification status. Mapping in one direction does not automatically qualify its inverse.

Raw RS and SS objects MUST NOT be intersected directly. SPEC-002 defines mapping qualification; SPEC-003 defines qualified comparable projections and residuals. This specification exposes the source structures and the information required by those operations.

## 7. Evidence and uncertainty

An evidence record MUST distinguish an observation from an assertion, inference, simulation, or forecast. Its minimum fields are identity, revision, evidence kind, source reference, observed time, recorded time, scope, and applicable object references. Evidence MAY include uncertainty intervals, method references, limitations, and access controls.

Evidence qualification MUST be independent of method generation. A synthetic observation MUST be labeled synthetic and MUST NOT be promoted to empirical evidence. Conflicting evidence SHOULD be retained with provenance instead of overwritten by the newest assertion. A stale observation MAY support historical analysis but cannot automatically qualify a current decision.

The MVP SHOULD use explicit categorical qualification (PASS, FAIL, UNKNOWN) rather than inventing numerical confidence values. If confidence scores are used, their interpretation, calibration, and aggregation rules MUST be declared. Absence of a score does not imply zero confidence.

## 8. Constraints, thresholds, and dependencies

A constraint record MUST declare whether it is hard or soft, its scope, source, effective interval, evaluation predicate, and responsible authority. Hard constraints MUST NOT be compensated for by favorable scores elsewhere. A soft constraint MAY participate in a scoring tree under a declared aggregation rule.

A threshold record defines an entry condition for a candidate method or cooperation arrangement. For a comparable scalar quantity, a lower-bound threshold can use `margin = observed_value - required_value`. A negative margin identifies a shortfall only when the observation, threshold, units, and context are qualified. An unknown margin MUST remain unknown. Upper bounds and categorical predicates require their own comparison operators.

Thresholds MAY be participant-specific, coalition-specific, method-specific, or time-dependent. A threshold MUST NOT be interpreted as a universal measure of intelligence. Acceptance thresholds cannot override rights, refusal, or mandatory safety conditions.

Dependencies MUST reference their source and target, dependency type, validity interval, and relevant quantity or condition. Resource records MUST distinguish total capacity, available capacity, reserved capacity, and simultaneous demand. Pairwise feasibility does not establish collective feasibility.

Threshold debt MAY record explicitly permitted deferred obligations, with owner, due date, expected cost, uncertainty, and repayment condition. It MUST NOT be used to waive mandatory requirements. See RIMTE-020 for the conceptual model.

## 9. Minimal synthetic representation

The following snapshots use inline records for readability. A production implementation may resolve the same logical fields through references. All identifiers and quantities are illustrative.

```json
{
  "space_id": "RS-ANALYTICS",
  "role": "RS",
  "owner_ref": "BU-STRATEGY",
  "scope_ref": "analytics-pilot",
  "revision": 1,
  "parent_revision": null,
  "schema_version": "0.1.0",
  "recorded_at": "2026-12-21T00:00:00Z",
  "effective_at": "2026-12-21T00:00:00Z",
  "disclosure_policy_ref": "POLICY-PILOT@1",
  "components": {
    "O": ["OBJ-CERTIFIED-SERVICE@1"],
    "K": ["KNOWLEDGE-WORKLOAD@1"],
    "M": ["METHOD-LOCAL@1", "METHOD-SHARED@1"],
    "P": ["P-CAPACITY@1"],
    "E": ["E-WORKLOAD-SYNTHETIC@1"],
    "C": ["C-PRIVACY@1", "C-CAPACITY-MIN-8@1"],
    "V": []
  }
}
```

```json
{
  "space_id": "SS-DEPT-A",
  "role": "SS",
  "owner_ref": "BU-DEPT-A",
  "scope_ref": "analytics-pilot",
  "revision": 1,
  "parent_revision": null,
  "schema_version": "0.1.0",
  "recorded_at": "2026-12-21T00:00:00Z",
  "effective_at": "2026-12-21T00:00:00Z",
  "disclosure_policy_ref": "POLICY-DEPT-A@1",
  "components": {
    "A": ["ACCEPTANCE-PILOT-CONDITIONAL@1"],
    "B": ["CAPACITY-01@1"],
    "R": ["RESOURCE-CERTIFIED-COMPUTE@1"],
    "T": ["THRESHOLD-PILOT@1"],
    "D": ["DEPENDENCY-AUTH@1"],
    "G": ["GOV-NO-EXPORT@1"],
    "H": []
  }
}
```

The references above are illustrative fixture identifiers, not a complete executable dataset. A conforming fixture MUST supply their referenced records. The following worked projection assumes those records are resolved and qualified:

| Perspective | RS requirement or model | SS-A disclosed condition | Candidate result |
|---|---|---|---|
| Certified capacity | 8 minimum | 6 available | UNALIGNED; shortfall 2 |
| Interface compatibility | Required | Verified compatible | ALIGNED |
| Audit evidence | Required | Not yet disclosed | UNKNOWN |
| Data export | Not represented in RS model | Prohibited by SS-A governance | SS-originating candidate residual |

The final row is a candidate residual pending confirmation that the RS model is closed with respect to the declared governance scope. The correct response may be to improve RS rather than change SS. The audit row cannot enter strict Unaligned AND merely because evidence is missing.

## 10. Logical interfaces

The following interface names are proposed and transport-independent.

| Operation | Input | Output |
|---|---|---|
| get_snapshot | space ID, revision, caller context | Authorized immutable snapshot or typed error |
| resolve_object | pinned object reference, caller context | Authorized object or typed unavailable state |
| list_perspectives | snapshot reference, caller context | Disclosed perspective descriptors |
| project | snapshot, perspective, mapping contract | Comparable projection with provenance and qualification |
| propose_patch | base revision, changes, authority context | Validated candidate patch; no execution implied |
| commit_patch | candidate patch, authorization, expected revision | New immutable revision or conflict |
| get_delta | old and new snapshot references | Added, revised, retired and invalidated references |
| subscribe_changes | authorized scope, cursor | Versioned change notifications |

A patch MUST NOT directly rewrite historical snapshots. Commit MUST verify authority and expected revision. Conflicts MUST be surfaced rather than resolved by silent last-write-wins. A projection MUST NOT disclose restricted information through metadata or error messages.

Recommended error categories include INVALID_SCHEMA, UNKNOWN_REFERENCE, ACCESS_DENIED, STALE_SNAPSHOT, VERSION_CONFLICT, INCOMPATIBLE_PERSPECTIVE, and INSUFFICIENT_EVIDENCE. A deployment MAY conceal reference existence where necessary for confidentiality.

## 11. Validation and incremental maintenance

```text
VALIDATE_SNAPSHOT(snapshot, resolver, caller):
    validate envelope, role and schema version
    validate component keys against role
    validate stable identities and revision lineage
    for each disclosed reference:
        resolve pinned revision within authorized scope
        validate kind, perspective and value state
        validate units, time interval and provenance
        validate applicable constraint and dependency references
    report structural errors separately from evidence uncertainty
    return structural validation report

COMMIT_UPDATE(space_id, base_revision, patch, authority):
    require authorized patch scope
    require current_revision == base_revision
    construct candidate immutable snapshot
    require structural validation passes
    atomically publish snapshot and change event
    invalidate dependent projections and pairwise records
    return new snapshot reference
```

Structural validity is not evidence qualification, method qualification, or execution authorization. An otherwise valid snapshot may contain unknowns, competing hypotheses, and unresolved constraints.

Maintain reverse indexes from objects and perspectives to projections, PARs, PAGs, and learning records. A changed source revision MUST invalidate affected derived results or trigger a documented requalification. An unaffected result MAY be reused when its dependency set and validity conditions remain satisfied. A change in mapping semantics may require broad recomputation even if source values are unchanged.

For n disclosed objects and e explicit dependency edges, basic structural validation can be O(n+e) with indexed references, excluding external resolution, semantic qualification, and expensive predicates. Incremental work depends on changed objects and affected dependency references; it is not guaranteed sublinear when dependencies are dense. Full recomputation SHOULD serve as the MVP correctness oracle.

## 12. Lifecycle, governance, and independence

Space lifecycle states MAY include PROPOSED, ACTIVE, SUSPENDED, and RETIRED. Object lifecycle states and evidence qualification are separate. A retired method may remain in history as negative evidence or a lineage ancestor.

Owners retain control of their spaces and disclosure policies. The system MUST distinguish reading a space, proposing an intervention, and authorizing execution. A group membership record MUST NOT confer authority over member spaces. Cross-space cooperation MUST use explicit permissions and applicable structural contracts.

Data minimization SHOULD be the default. A caller can request a qualified projection without obtaining an entire private space. Withdrawal of access MUST invalidate future access and affected derived results according to policy. Retention of historical evidence must comply with applicable obligations; immutability is not a license to retain restricted personal data indefinitely.

Alternative objectives, dissent, and independent method branches SHOULD remain representable. A reduction in residual count obtained by suppressing legitimate alternatives is not automatically intelligence growth.

## 13. Growth accounting and learning interfaces

Each committed change SHOULD carry a reason code and evidence references. Distinguish DISCOVERY, MAPPING_IMPROVEMENT, SUBSTANTIVE_GROWTH, QUALIFICATION_CHANGE, RETIREMENT, and SCOPE_CHANGE. These categories are not interchangeable: discovering a previously hidden constraint may increase residuals while improving intelligence.

Learning events SHOULD reference pre- and post-intervention snapshots, method lineage, comparison contract, costs, verified outcomes, counterexamples, and transfer permissions. A method learned from one space MAY be proposed in another, but local applicability and execution authority MUST be independently qualified.

The representation supports Per-Node Intelligence without requiring each node to run its own model. An object or residual node MAY reference specialist methods, evidence, and Brain Units through stable interfaces. Offline abstraction and online dispatch can evolve independently.

## 14. MVP conformance tests

| Test | Fixture | Expected result |
|---|---|---|
| T01 Identity | Same display name, different owners | Distinct space identities |
| T02 Snapshot | Compare RS v1 and SS v2 | Both revisions pinned |
| T03 Missing value | No disclosed capacity | UNKNOWN, not zero |
| T04 Units | Concurrent units versus average units | No direct comparison without qualification |
| T05 Evidence | Expired observation | Current qualification not automatically PASS |
| T06 Governance | Capability present, authorization absent | No execution permission |
| T07 Hard gate | High score, failed mandatory constraint | Candidate not executable |
| T08 Update | Patch based on outdated revision | VERSION_CONFLICT |
| T09 Dependency | Change source perspective revision | Affected projections invalidated |
| T10 Dual origin | SS discloses omitted constraint | Candidate RS improvement retained |
| T11 Collective capacity | Demand 6 and 5, shared capacity 10 | Individual capacity checks pass; concurrent group fails |
| T12 Disclosure | Unauthorized caller requests private record | No restricted value or metadata leakage |
| T13 Growth | New evidence reveals old residual | DISCOVERY, not necessarily substantive deterioration |
| T14 Oracle | Apply delta and recompute full state | Equivalent qualified derived results |

The tests are proposed acceptance criteria, not executed results. Implementers SHOULD add randomized version sequences, malformed records, partial disclosure, and mapping drift fixtures.

## 15. Integration with the research architecture

ALG-001 (DRDSA) consumes qualified projections and proposes localized interventions. ALG-002 (PSA) organizes pinned space relationships into Pairwise Alignment Records. ALG-003 (UA-AND) consumes qualified group projections of confirmed residuals, not raw space records. UGDT organizes shared and differential residual intelligence. GAML records and learns from qualified intervention outcomes.

These algorithms are composable; none requires a universal centralized representation of all intelligence. The logical interface can be implemented through SI-SQL, graph storage, typed services, FIUs, or hybrid systems. The choice of implementation substrate is an open engineering comparison.

For the canonical G0–G4 benchmark, all groups SHOULD receive equivalent initial evidence, constraints, authority, and evaluation budgets. Representation and indexing overhead MUST be included when comparing computational economy. This specification alone does not establish an advantage over a conventional optimizer or database.

## 16. Open residuals and next specification

Open issues include ontology alignment under partial disclosure, uncertainty propagation, temporal compatibility, efficient invalidation under dense dependencies, distributed snapshot consistency, and governance-aware method inheritance. The MVP deliberately leaves these as explicit interfaces rather than assuming solved general mechanisms.

Related papers:

- [RIMTE-006 — Rational Space and Selection Space](../papers/RIMTE-006-Rational-Space-and-Selection-Space.md)
- [RIMTE-007 — Cross-Space Perspective Mapping](../papers/RIMTE-007-Cross-Space-Perspective-Mapping.md)
- [RIMTE-010 — Growing Dual-Space Intelligence](../papers/RIMTE-010-From-Space-Alignment-to-Growing-Dual-Space-Intelligence.md)
- [RIMTE-020 — Threshold Debt and Evolutionary Freedom](../papers/RIMTE-020-Threshold-Debt-Lock-In-and-Evolutionary-Freedom.md)

Next: [SPEC-002 — Perspective Mapping and Qualification](SPEC-002-Perspective-Mapping-and-Qualification.md).

**Engineering principle:** Preserve the independence of spaces, qualify the interfaces between them, and make their growth observable without confusing representation, evidence, authority, and reality.
