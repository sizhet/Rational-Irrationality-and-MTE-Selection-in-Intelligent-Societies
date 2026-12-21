# Structural Object Registry

**Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)**  
Version: v0.1.0 | Status: Proposed engineering registry

## 1. Purpose and scope

This registry assigns stable local identities to structural objects that carry the responsibilities of dual-space alignment, active intervention, collective computation and growing method intelligence. It complements [CORE-CONCEPT-REGISTRY.md](CORE-CONCEPT-REGISTRY.md): a concept defines meaning; an object defines an addressable representation and computational responsibility. An algorithm operates on objects; a method asset preserves reusable intelligence. These categories may interact without being interchangeable.

The registry is a logical design, not a deployed database, globally qualified UTN namespace or normative wire schema. Existing specifications take precedence over abbreviated descriptions here. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer.

## 2. Identity and common envelope

Use `SO-NNN` for registry type identity, not runtime instance identity. A runtime reference consists of namespace, type ID, instance ID and immutable version. The common envelope includes schema version, provenance, scope, validity interval, owner or steward, disclosure policy, dependency references and lifecycle. Objects may be stored locally, federated or represented by a permitted reference. Identity does not imply centralized ownership.

```json
{"type_id":"SO-019","instance_id":"PAR-A","version":7,"schema_version":"0.1.0","scope":"synthetic-compute-case","dependencies":["RS@3","SS-A@2"],"lifecycle":"ACTIVE","synthetic_fixture":true}
```

The envelope is illustrative; references must resolve in a concrete implementation. Lifecycle, evidence state, qualification and authorization are independent dimensions.

## 3. Registered structural objects

All entries are candidate engineering types. Anchor identifiers refer to the corresponding numbered paper, specification or extension in this repository. The short names are local aliases, not global UTN assignments.

| ID | Object | Alias | Anchor | Logical payload | Interface responsibility | Boundary |
|---|---|---|---|---|---|---|
| SO-001 | Rational Space | RS | SPEC-001 | Objectives, knowledge, methods, perspectives, evidence, constraints, evaluation | Publish versioned projections; propose patches | Independent objective revision; no authority over SS |
| SO-002 | Selection Space | SS | SPEC-001 | Acceptance, capabilities, resources, thresholds, dependencies, governance, history | Publish permitted projections; qualify local transitions | Consent and local governance remain independent |
| SO-003 | Space Snapshot | SNAP | SPEC-001 | Space ID, version, scope, time, object references | Resolve immutable version; compute delta | Never silently substitute latest version |
| SO-004 | Perspective Contract | PC | SPEC-002 | Predicate, roles, units, granularity, scope, tolerance | Project and compare | Explicit semantics and missing-value policy |
| SO-005 | Mapping Record | MR | SPEC-002 | Source and target contracts, translation, loss, evidence, versions | Translate; qualify; invalidate | Directional mapping; reverse requires qualification |
| SO-006 | Evidence Record | ER | SPEC-003 | Source, observation, time, scope, uncertainty, provenance | Resolve evidence; assess freshness | Withheld or missing is not negative evidence |
| SO-007 | Comparison Contract | CCON | SPEC-003 | Qualified projections, canonical keys, direction, scope, tolerance | Evaluate comparable predicates | Pin mapping and evidence policy |
| SO-008 | CCC Record | CCR | SPEC-003 | Commonality type, key, source refs, qualification | Compute and reconstruct common part | Mutual absence is not positive CCC |
| SO-009 | Directional Residual Record | DRR | SPEC-003 | Key, class, direction, magnitude, state, evidence | Localize; update; resolve | Direction is not cause or blame |
| SO-010 | Residual Signature | RSIG | SPEC-003 | Perspective, predicate, role direction, type, scope class | Index and retrieve candidates | Signature equality does not establish shared cause |
| SO-011 | Diagnosis Record | DIAG | SPEC-004 | Residual refs, hypotheses, supporting and refuting evidence | Propose and test causes | Distinguish supported, refuted and unknown |
| SO-012 | Intervention Method Asset | IMA | SPEC-005 | Identity, family, signature, applicability, core, parameters, contracts, history, governance | Retrieve, adapt, propose child | Method reuse never transfers authority |
| SO-013 | Execution Contract | EC | SPEC-005 | Method version, participants, resources, preconditions, authorization, abort and compensation | Instantiate; authorize; execute | Recheck current state and reservations |
| SO-014 | Verification Contract | VC | SPEC-005 | Outcome predicates, baseline, evidence, verifier, window | Verify independently; report counterexamples | Execution completion is not verification |
| SO-015 | Qualification Record | QR | SPEC-006 | Pinned inputs, mandatory gates, margins, uncertainty, validity | Evaluate PASS FAIL UNKNOWN; invalidate | No compensatory scoring of failed gates |
| SO-016 | Evaluation Contract | EVAL | SPEC-006 | Objectives, weights, normalization, horizon, missing policy | Compare qualified candidates | Version policy; do not silently renormalize |
| SO-017 | Scoring Tree with Uncertainty | STU | SPEC-006 | Perspective leaves, aggregation nodes, bounds, dependencies | Propagate bounds; recompute affected nodes | Account for dependence and double counting |
| SO-018 | Transition Path | TP | SPEC-006 | States, candidate edges, checkpoints, fallback, costs | Search and requalify next edge | Forecast is not current qualification |
| SO-019 | Pairwise Alignment Record | PAR | SPEC-007 | Space refs, contract, mapping, alignment, dependencies, intervention, history, version, governance | Refresh; query; invalidate | Pin source versions and direction |
| SO-020 | Pairwise Alignment Group | PAG | SPEC-008 | Membership, canonical contract, direction policy, qualification, dependencies, history, version | Group; qualify; refresh | Nonempty explicit membership; no silent omission |
| SO-021 | Group Comparison Contract | GCC | SPEC-009 | Canonical cross-pair keys, scope, direction, type, mapping | Qualify second-level mapping | Pairwise qualification alone insufficient |
| SO-022 | Group Support Profile | GSP | SPEC-009 | Member states and counts U A UNKNOWN NA | Intersect; report unresolved keys | Strict common iff all members confirmed U |
| SO-023 | Shared Residual Certificate | SRC | SPEC-010 | Pinned PAG, PARs, key, evidence, disclosure | Certify strict shared residual | Not a shared cause or execution certificate |
| SO-024 | Shared Intervention Method | SIM | SPEC-010 | IMA specialization, hypotheses, branches, local qualification, contracts | Compute coverage; adapt locally | Knowledge, method and execution sharing separate |
| SO-025 | Collective Qualification Record | CQR | SPEC-010 | Local QR refs, joint predicates, reservations, consent | Check joint feasibility | Local PASS does not imply joint PASS |
| SO-026 | Unaligned Group Differential Tree | UGDT | SPEC-011 | Group nodes, parent edges, strict common sets, deltas | Reconstruct; localize; update | Fixed contract and pinned snapshots |
| SO-027 | UGDT Node | UGN | SPEC-011 | Identity, structure, localization, evidence, diagnosis, methods, qualification, execution refs, verification, history, boundaries | Dispatch local intelligence | Node placement does not confer authority |
| SO-028 | Group Differential Edge | GDE | SPEC-011 | Parent and child refs, contract, edge-relative delta | Reconstruct child; invalidate | Overlapping groups may require DAG |
| SO-029 | Learning Episode | LE | SPEC-012 | Context, method, decisions, outcome, costs, counterexamples | Append and retrieve permitted evidence | Retain failures; no fabricated verification |
| SO-030 | Method Lineage Record | MLR | SPEC-012 | Parent and child versions, adaptation, evidence, status | Branch; abstract; retire | Historical evidence remains contextual |
| SO-031 | Extended Alignment State | Z | SPEC-012 | RS, SS, CCC, mapping intelligence, intervention intelligence | Track independent evolution | No single distance metric substitutes for growth |
| SO-032 | Growth Accounting Record | GAR | SPEC-012 | Baseline, contract, change class, evidence, costs | Classify and report changes | Discovery is not substantive growth |
| SO-033 | Management Method Asset | MMA | RIMTE-022 | Identity, problem signature, applicability, core, adaptation, execution, verification, history, governance | Package management method; transfer | Specialization of method asset responsibilities |
| SO-034 | Threshold Debt Ledger | TDL | RIMTE-020 | Category, amount, units, owner, due date, additions, repayment, revaluation | Record and reconcile debt | Mandatory gates cannot be deferred |
| SO-035 | Higher-Order Alignment Residual | HOAR | EXT-002 | Group, joint predicate, interaction, magnitude, witnesses | Localize collective conflict | Do not infer from pairwise residual sum |
| SO-036 | Intermediate Structure Record | ISR | EXT-003 | Generated structure, entry and exit gates, utility, dependencies, fallback | Generate; qualify; verify | Preserve alternative paths and stop options |
| SO-037 | Calling Driver | CD | EXT-004 | Intent, perspective, scope, budget, expiry, response contract | Call qualified endpoints | No unrestricted access or recursive calls |
| SO-038 | Echo Record | ECHO | EXT-004 | Caller and responder refs, mapping, outcome, evidence, expiry | Return permitted local result | Silence, refusal and timeout are not alignment |
| SO-039 | Intervention Inheritance Record | IIR | EXT-005 | Source and target methods, mapping, applicability residuals, adaptation, evidence | Propose weak inheritance | No automatic local qualification |
| SO-040 | Method Registry Snapshot | MREG | EXT-006 | Versioned assets, dispatch indexes, provenance, release status | Retrieve; publish; rollback | Offline PASS is not current PASS |
| SO-041 | Evolution Control Record | ECR | EXT-008 | Budget, novelty, branching limits, stopping rules, evidence | Bound recursive learning | Cannot override governance or verification |

## 4. Object families and responsibility allocation

| Family | Type range | Responsibility |
|---|---|---|
| Representation and comparison | SO-001–010 | Preserve independently evolving spaces and qualified evidence |
| Intervention and evaluation | SO-011–018 | Separate proposal, qualification, execution and verification |
| Pairwise and collective structures | SO-019–028 | Localize shared residuals and higher-order constraints |
| Learning and temporal accounting | SO-029–034 | Preserve method lineage, growth and deferred burdens |
| Extension structures | SO-035–041 | Support higher-order discovery, calling, inheritance and controlled evolution |

These are logical families rather than mandatory storage partitions. A node may reference a method stored elsewhere. A secondary index may accelerate computation without becoming the authoritative evidence source.

## 5. Dependency and interface graph

- RS and SS snapshots feed perspective contracts and mapping records; qualified projections feed CCC and directional residual records.
- PAR pins these inputs. PAG pins PAR versions and a group comparison contract. Group support profiles feed strict UA-AND and SRC. UGDT organizes exact common sets and edge-relative differences.
- Diagnosis records and residual signatures dispatch IMA or SIM candidates. QR and CQR qualify local and joint conditions; evaluation contracts and scoring trees compare only eligible execution candidates. EC requires separate authorization; VC verifies outcomes independently.
- Learning episodes feed lineage and registry snapshots. ISR, calling drivers and inheritance records produce new candidate methods and structures. Growth accounting and debt ledgers preserve temporal consequences.

Dependencies are typed: `derived_from`, `requires`, `qualifies`, `references`, `supersedes`, `inherits_from`, `invalidates`. A learning feedback loop may be cyclic at the type level; immutable derivation references should point to already existing versions. Authority is never inherited through a dependency edge.

## 6. State and lifecycle contracts

Alignment states: ALIGNED, UNALIGNED, UNKNOWN, NOT_APPLICABLE. Qualification states: PASS, FAIL, UNKNOWN, explicitly justified NOT_APPLICABLE. Evidence availability can additionally distinguish WITHHELD and STALE. Missing evidence is not a confirmed residual.

General lifecycle: PROPOSED → QUALIFYING → ACTIVE → STALE → REQUALIFYING; SUSPENDED and RETIRED are explicit alternatives. Specialized lifecycles in SPEC-005 and SPEC-010 take precedence. Method maturity, local qualification, authorization, execution and verification must not be collapsed into one status. An authorized contract can expire or be revoked; a verified historical episode remains historical.

## 7. Exact reconstruction and collective boundaries

For a fixed qualified finite-set contract, positive CCC C and directional residuals R_RS and R_SS reconstruct the two projections as C union R_RS and C union R_SS. Mutual absence is separate. For a nonempty group G, strict common residuals are the intersection of confirmed unaligned sets. For H subset G under the same contract and snapshots, C(G) subset C(H), and the child is reconstructed from C(G) union (C(H) minus C(G)). Threshold variants need two-directional edge differences (EXT-001).

The SRC certifies a common residual, not common cause. SIM coverage identifies locally qualified members, not a coalition with execution authority. CQR evaluates collective constraints that may not appear in any local QR.

## 8. Incremental maintenance

Maintain reverse dependencies from source snapshots to PARs, PARs to PAGs, and group results to certificates, tree edges and candidate qualifications. A changed key may invalidate only a bounded neighborhood; a changed comparison contract may require full recomputation. Publish a consistent versioned result or mark affected results stale. Do not expose a mixed-version result as current. Full recomputation remains the correctness oracle. Measure mapping, indexing, qualification, communication and maintenance costs separately.

## 9. Canonical synthetic fixture

Four units A–D have qualified states for compute, interface and evidence respectively: A=(U,U,A), B=(U,A,U), C=(U,U,A), D=(U,?,U). The root common set is compute; AC additionally shares interface; BD additionally shares evidence. D's interface becoming confirmed U is evidence discovery, not automatically substantive alignment growth. AC demand 6+5 exceeds capacity 10 by one even if both local gates pass. A staged reservation can eliminate the resource residual but must satisfy deadline and other gates independently.

The following dependency-free reference check illustrates strict grouping and reconstruction only:

```python
from itertools import combinations
states = {'A': 'UUA', 'B': 'UAU', 'C': 'UUA', 'D': 'U?U'}
keys = ('compute', 'interface', 'evidence')
def common(group):
    if not group or len(set(group)) != len(group):
        raise ValueError('invalid membership')
    return {k for i,k in enumerate(keys) if all(states[m][i]=='U' for m in group)}
root = common('ABCD')
assert root == {'compute'}
assert common('AC') == {'compute','interface'}
assert common('BD') == {'compute','evidence'}
for n in range(1,5):
    for g in combinations(states,n):
        child = common(g)
        assert root <= child
        assert root | (child-root) == child
assert max(0,6+5-10)==1
print('Structural fixture assertions passed.')
```

## 10. Growth and inheritance policies

Distinguish discovery, mapping improvement, substantive growth, qualification change, retirement and scope change. Preserve fixed-contract comparisons alongside changing objectives. Structural inheritance requires compatibility; weak method inheritance requires local adaptation and qualification; evidence inheritance is contextual; execution authority is never automatic. New object types should have a demonstrated responsibility not already covered by an existing type. Prefer specialization or secondary structures over redundant types.

## 11. Governance and interoperability

Digital handshaking may disclose schema, capabilities, permitted perspectives and interface constraints without disclosing private payloads. Caller-side mapping remains the caller's responsibility, subject to responder consent. A refusal or timeout remains unresolved. Registry stewardship does not confer authority over participating Brain Units. Support export, revocation, independent alternatives and versioned semantic mappings. Mandatory safety and governance gates cannot be traded for higher scores or deferred as threshold debt.

## 12. Release checks and open relay

Before implementation, verify unique IDs, resolvable anchors, alias collisions, JSON synchronization, schema compatibility, lifecycle transitions, invalidation completeness and negative authorization tests. The proposed SO IDs are local assignments introduced in this registry; the future machine-readable registry should preserve them or explicitly record migrations. Cross-repository UTN mapping, distributed consistency, privacy-preserving evidence and automatic method generation remain open research tasks. No empirical performance or deployed implementation is claimed.

Related: [Core Concept Registry](CORE-CONCEPT-REGISTRY.md), [Algorithm Registry](ALGORITHM-REGISTRY.md), [Intervention Method Registry](INTERVENTION-METHOD-REGISTRY.md), [Research Relay Registry](RESEARCH-RELAY-REGISTRY.md), [Machine-readable registry](rimte-si-registry.json). Later registry files are planned references pending generation and release verification.
