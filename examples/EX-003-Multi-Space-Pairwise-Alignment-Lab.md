# EX-003 — Multi-Space Pairwise Alignment Lab

**Project:** Rational Irrationality and MTE Selection in Intelligent Societies (RIMTE-SI)  
**Version:** v0.1.0  
**Status:** Synthetic executable laboratory; proposed architecture  
**Primary algorithm:** ALG-002 — Pairwise Space Alignment (PSA)

## 1. Learning objectives

This laboratory extends EX-001 and EX-002 from one relationship to multiple independently evolving relationships. The student will construct persistent Pairwise Alignment Records (PARs), organize overlapping Pairwise Alignment Groups (PAGs), and compare dependency-driven refresh with full recomputation. The objective is not to impose one enterprise design on every department, but to preserve the intelligence of each relationship and discover opportunities for collective learning.

Prerequisites: SPEC-001 through SPEC-003, SPEC-007 and SPEC-008. SPEC-009 provides the strict group operator used here as a preview. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer.

## 2. Story: four departments, one proposed analytics service

An enterprise proposes a certified analytics pilot. Departments A, B, C and D have different infrastructure, interfaces and evidence controls. Each department retains its own objectives, resources, constraints and decision authority. The enterprise proposal is a Rational Space (RS) for this particular comparison, not an assertion that central management is universally more rational than departments.

Each department supplies a Selection Space (SS) describing its current qualified capabilities. A reports a compute shortage and incompatible interface. B reports a compute certification failure and missing evidence controls. C reports a compute shortage and incompatible interface. D reports missing evidence controls and a compute shortfall, but its interface evidence is unavailable. The cause of D's compute shortfall is not yet established.

The enterprise wishes to maintain four relationships rather than repeatedly reconstruct all comparisons from raw reports. Later, departments may share diagnosis or methods without sharing execution.

## 3. Rules and comparison contract

Use three canonical keys under contract `CMP-ANALYTICS@1`:

| Key | Required predicate | Canonical evidence |
|---|---|---|
| compute | Certified capacity meets local pilot demand | Workload-specific certification and capacity test |
| interface | Interface meets the agreed pilot contract | Compatibility test |
| evidence | Required evidence controls are operational | Control verification report |

The finite universe is fixed for this lab. Each key is required by RS. A qualified observation is A (aligned), U (confirmed unaligned), ? (unknown), or N (explicitly not applicable). Missing evidence is unknown, never automatically U. N requires a documented scope decision; it is not a convenient way to remove a failed requirement. A and U require qualified evidence. A mapping failure produces an unknown comparison with a separate mapping diagnostic.

The compute predicate is a normalized local sufficiency predicate, not a claim that departments require identical quantities or hardware. Group comparison requires a second-level contract that qualifies this common predicate, its direction, residual type and scope. Raw labels alone are insufficient.

The fixture assumes that all displayed A/U states and the second-level mappings are qualified. Real mapping, evidence and disclosure checks are outside the executable kernel.

## 4. Initial pairwise observations

| Canonical key | A | B | C | D |
|---|---|---|---|---|
| compute | U | U | U | U |
| interface | U | A | U | ? |
| evidence | A | U | A | U |

There are 3 aligned, 8 confirmed unaligned and 1 unknown comparisons among 12 required keys. Fixed-universe confirmed alignment is 3/12 = 25%; known-only alignment is 3/11, a different denominator that must be reported explicitly.

For each pair, positive CCC consists of aligned required capabilities. RS-originating residuals consist of confirmed unmet requirements. SS-originating residuals are separately recorded when qualified capabilities or knowledge exist outside the RS proposal. This initial fixture has no asserted SS-originating residuals; that does not establish their absence outside the declared comparison scope.

| PAR | Positive CCC | RS residual | Unknown |
|---|---|---|---|
| PAR-A | evidence | compute, interface | — |
| PAR-B | interface | compute, evidence | — |
| PAR-C | evidence | compute, interface | — |
| PAR-D | — | compute, evidence | interface |

## 5. Persistent relationship organization

![Planned pairwise space alignment architecture](../figures/Fig-008-Pairwise-Space-Alignment-Architecture.png)

The figure reference is reserved for the planned repository illustration.

A typed multigraph represents spaces as vertices and PARs as typed, oriented edges. Multiple edges between the same vertices are permitted when comparison contracts differ. Each record pins the RS and SS versions, comparison and mapping versions, evidence references, CCC, directional residuals, unknowns, dependencies and learning history. Reversing an edge is not automatically equivalent to a newly qualified reverse comparison.

A record identity is stable across compatible refreshes. A materially different comparison contract may require a new lineage. Old snapshots remain available for audit, but must not be presented as current.

Example logical record (illustrative, not a normative JSON schema):

```json
{
  "id": "PAR-D",
  "version": 1,
  "rs_ref": "RS-ANALYTICS@1",
  "ss_ref": "SS-D@1",
  "comparison_ref": "CMP-ANALYTICS@1",
  "mapping_ref": "MAP-D@1",
  "ccc": [],
  "rs_residuals": ["compute", "evidence"],
  "ss_residuals": [],
  "unknown": ["interface"],
  "evidence_refs": ["SYNTHETIC-D@1"],
  "dependencies": ["RS-ANALYTICS", "SS-D", "MAP-D"],
  "lifecycle": "ACTIVE",
  "execution_authorized": false
}
```

## 6. Group organization

Define four overlapping groups with pinned member versions under the qualified group contract `GCC-ANALYTICS@1`.

| PAG | Members | Confirmed common RS residuals |
|---|---|---|
| ROOT | A, B, C, D | compute |
| AC | A, C | compute, interface |
| BD | B, D | compute, evidence |
| AD | A, D | compute |

AD's interface commonality is unresolved. ROOT's interface is not common because B is aligned, even though D is unknown. These results use strict intersection of confirmed U sets, not majority voting. A group with an unqualified member is blocked until requalification or explicit creation of a different subgroup; the member cannot silently disappear.

Group membership conveys no authority. A and D may participate in AD while also participating in other groups. Shared resources must not be counted twice in later execution planning.

## 7. Algorithm: local refresh and group invalidation

```text
INITIALIZE(rs, selection_spaces, contracts):
    for each qualified pair:
        pin snapshots, mappings, evidence and contract
        compute CCC, directional residuals and unknowns
        publish immutable PAR version
        index source dependencies -> PAR
    for each qualified group:
        pin PAR versions and group contract
        compute group projection
        index PAR -> PAG

ON_CHANGE(event):
    locate affected PARs using reverse dependencies
    mark dependent current products stale or stage replacements atomically
    for each affected PAR:
        requalify changed inputs and recompute affected keys
        publish new immutable version
    for each dependent PAG:
        requalify group mapping and pin current member versions
        recompute affected group products
    compare with full recomputation oracle in test mode
    record change classification and evidence lineage
```

The laboratory implements whole-record refresh for an affected PAR, not key-level refresh. It also recomputes each affected group in full. This deliberately simple implementation demonstrates dependency locality before introducing posting indexes and counters.

## 8. Executable Python 3 laboratory

Copy the following block into `lab.py` and run `python3 lab.py`. It uses only the standard library. The fixture is an already-qualified projection; it is not a production evidence or authorization engine.

```python
from dataclasses import dataclass

KEYS = ("compute", "interface", "evidence")
OBS = {
    "A": ("U", "U", "A"),
    "B": ("U", "A", "U"),
    "C": ("U", "U", "A"),
    "D": ("U", "?", "U"),
}
GROUPS = {"ROOT": ("A", "B", "C", "D"),
          "AC": ("A", "C"), "BD": ("B", "D"),
          "AD": ("A", "D")}

@dataclass(frozen=True)
class PAR:
    member: str
    version: int
    states: tuple

    def keys(self, state):
        return frozenset(k for k, s in zip(KEYS, self.states)
                         if s == state)

def make_par(member, version, states):
    assert len(states) == len(KEYS)
    assert set(states) <= {"A", "U", "?", "N"}
    return PAR(member, version, tuple(states))

def group_result(records, members):
    if not members or len(set(members)) != len(members):
        raise ValueError("invalid membership")
    rows = [records[m].states for m in members]
    result = []
    for column in zip(*rows):
        if all(s == "U" for s in column):
            result.append("COMMON")
        elif "N" in column:
            result.append("OUT_OF_SCOPE")
        elif "A" in column:
            result.append("NOT_COMMON")
        else:
            result.append("UNRESOLVED")
    return tuple(result)

def full_oracle(observations):
    records = {m: make_par(m, 0, s) for m, s in observations.items()}
    return {g: group_result(records, ms) for g, ms in GROUPS.items()}

records = {m: make_par(m, 1, s) for m, s in OBS.items()}
history = {(m, p.version): p for m, p in records.items()}
reverse = {m: {g for g, ms in GROUPS.items() if m in ms} for m in OBS}
results = full_oracle(OBS)
pins = {g: tuple((m, records[m].version) for m in ms)
        for g, ms in GROUPS.items()}
assert results["ROOT"] == ("COMMON", "NOT_COMMON", "NOT_COMMON")
assert results["AD"][1] == "UNRESOLVED"
assert sum(len(p.keys("A")) for p in records.values()) == 3
assert sum(len(p.keys("U")) for p in records.values()) == 8
assert sum(len(p.keys("?")) for p in records.values()) == 1

# Stage a qualified observation change for D only.
new_obs = dict(OBS)
new_obs["D"] = ("U", "U", "U")
new_records = dict(records)
new_records["D"] = make_par("D", 2, new_obs["D"])
new_results, new_pins = dict(results), dict(pins)
for g in sorted(reverse["D"]):
    ms = GROUPS[g]
    new_results[g] = group_result(new_records, ms)
    new_pins[g] = tuple((m, new_records[m].version) for m in ms)
assert new_results == full_oracle(new_obs)
assert new_results["AD"][1] == "COMMON"
assert new_results["ROOT"] == results["ROOT"]
assert new_pins["ROOT"] != pins["ROOT"]
assert new_records["A"] is records["A"]
assert new_records["B"] is records["B"]
assert new_records["C"] is records["C"]
assert new_pins["AC"] == pins["AC"]
assert history[("D", 1)].states[1] == "?"
history[("D", 2)] = new_records["D"]

# Publish staged products together (single-process simulation only).
OBS, records, results, pins = new_obs, new_records, new_results, new_pins
assert group_result(records, ("D", "A")) == results["AD"]
try:
    group_result(records, ())
except ValueError:
    pass
else:
    raise AssertionError("empty group accepted")
print("Refreshed PARs: 1 of 4")
print("Refreshed PAGs:", sorted(reverse["D"]))
print("AD:", results["AD"])
print("ROOT:", results["ROOT"])
print("All laboratory assertions passed.")
```

## 9. Expected results and interpretation

D's interface changes from unknown to confirmed unaligned. The new evidence establishes a previously unknown residual; it does not prove that D's interface physically deteriorated.

- Only PAR-D receives a new version.
- ROOT, BD and AD receive updated member pins and refreshed projections.
- AC is unaffected.
- AD gains a confirmed common interface residual.
- ROOT does not gain it because B remains aligned.

The group may require a new version even when its common residual set is unchanged, because its evidence lineage has changed. A full oracle verifies semantic equality, not equality of version identifiers.

## 10. Computational economy

The fixture refreshes 3 pair-key comparisons instead of 12, a 75% reduction in this particular operation count. Group recomputation visits 8 member rows (4+2+2) instead of 10 (4+2+2+2), or 24 versus 30 member-key visits. These counts exclude index construction, mapping, evidence retrieval, copying, verification and publication. They are not measured runtime speedups.

For a dense group with n members and r keys, full projection requires O(nr) state visits. Indexed refresh can avoid unaffected groups. A later key-level implementation can maintain four-state counters and update affected postings, subject to dependency and qualification costs. A change to the shared RS may affect every pair; locality is conditional, not guaranteed.

## 11. Active intervention and dual-space growth

A and C may investigate a shared hardware expansion method. B requires a different certification diagnosis. D requires additional evidence. The common compute residual is not proof of a common cause.

Suppose C also reports an overlooked data-retention constraint. Record it as a candidate RS revision through RSI (Rational Space Intervention), not as an automatic failure of C. If accepted, create a new comparison contract or scope version and requalify affected pairs. Do not compare old and new alignment percentages as if the denominator were unchanged.

A scheduler or other local capability may become an SS-originating residual and a seed for rational-space learning. The executable fixture intentionally covers only required predicates; adding this second direction is a student extension using SPEC-003.

## 12. Verification and counterexamples

| Test | Expected result | Coverage |
|---|---|---|
| T01 Initial state counts | 3 A, 8 U, 1 unknown | Executable |
| T02 Unknown interface in AD | Unresolved | Executable |
| T03 D evidence refresh | AD interface common | Executable |
| T04 ROOT interface | Remains not common | Executable |
| T05 Unaffected AC | Same pins | Executable |
| T06 History | D@1 remains immutable | Executable |
| T07 Full oracle | All group results agree | Executable |
| T08 Empty group | Rejected | Executable |
| T09 Member permutation | Same result | Executable |
| T10 Incompatible mapping | Unknown or blocked; no false commonality | Extension |
| T11 Shared RS revision | All dependent records invalidated | Extension |
| T12 Concurrent evidence updates | Atomic consistent publication or retry | Extension |
| T13 Revoked disclosure | Dependent products requalified | Extension |
| T14 Duplicate resource across groups | No double allocation | Extension |

## 13. Learning episode and method asset

Record a synthetic episode with trigger `D-interface-evidence`, before/after PAR references, affected groups, full-oracle outcome and cost counters. Classify the newly confirmed residual as discovery growth. The dependency-refresh procedure is a candidate Group Organization/Localization method asset. Its local test success is not evidence of transfer to arbitrary graphs.

Generation proposes the refresh strategy; execution applies it to the fixture; verification compares its semantic result against an independently specified full recomputation. In production, use independently implemented verification where practical, rather than relying on the shared group evaluator used by this small lab.

## 14. Benchmark and student deliverables

Compare G0 global recomputation, G1 independent pairwise matching, and the PSA component of G3 (PSA + UA-AND) under identical snapshots and contracts. Include both local changes and shared-anchor changes, sparse and dense dependencies, and invalidation storms. Report full cost, semantic errors, stale-result exposure, unknown handling and memory overhead. G2 and G4 are integrated in later labs. No performance advantage is established by this fixture alone.

Deliver a typed relationship graph, versioned PAR store, reverse dependency index, group projections, executable oracle tests, cost ledger and at least one counterexample. Preserve the distinction between comparison membership and execution authority.

## 15. Relay questions

1. When does a new perspective require a new PAR identity rather than a new version?
2. How can second-level mapping be learned without silently changing group semantics?
3. When does maintaining reverse indexes cost more than full recomputation?
4. How can overlapping groups share method intelligence without double-counting resources?
5. How should stale products be exposed in a distributed Brain Unit society?
6. Can negative transfer experience improve future group formation and method retrieval?

## 16. Connections and next laboratory

Read RIMTE-013 and RIMTE-014 for the conceptual foundations; SPEC-007 and SPEC-008 for record and group contracts; SPEC-009 for strict UA-AND; SPEC-011 for group differential trees; and SPEC-012 for growing method learning. The next laboratory, [EX-004 — Unaligned AND and Shared Method Lab](EX-004-Unaligned-AND-and-Shared-Method-Lab.md), develops common residuals into independently qualified shared methods and collective execution tests.

**Research boundary:** This is a synthetic, single-process educational kernel. It does not implement distributed transactions, actual evidence qualification, authorization, automatic mapping, or complete DRDSA. Its results establish only the tested fixture behavior, not empirical organizational or computational superiority.
