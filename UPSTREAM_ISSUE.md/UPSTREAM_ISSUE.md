# Spec 5.2.2: six consistency defects (STEP-1 abstain rule, core bundle omits Part III §1.7, entity count 22 vs 25, precedence pointers, `[` and brace parsing)

> Draft. Not submitted.

## Summary

This issue reports six places where the 5.2.2 specification text contradicts itself or admits two readings. Each item has exact evidence, a small proposed correction, and, where useful, a test vector.

Method and limits:

- The text was read from a copy of this repository whose `runtime/manifest.json` names `source_commit` `c11cd2f8ad9cf143b2d7c016c36b895051f3c4c7`. The copy was not compared with this repository. Please confirm each item against your current head.
- `SPEC-v5.0.md` was read in part (Part I selected modules, Part II §2 to §7, Part III §1 to §3, Appendix B). `SPEC-v4.0-FINAL.md` was read at lines 411, 421 and 422 only. An item may already be resolved in text that was not read.
- No validator was run. Every expected result below was derived by hand from the text.

## Defects

### 1. The JUDGE schema accepts a mode that `f_v5` cannot return

**Evidence.** `SPEC-v5.0.md` Part II §3 calls `f_v5` "deterministic, total" with "first hit wins", and SURVIVAL comes before EPISTEMIC. Part II §4, abstain rule: on a STEP-1 hit with `cer<0.30` or `evd<0.25`, "M8_also_valid" and "M5_stays_schema_valid".

**Effect.** A block that downgrades a hard stop (M8) to a question (M5) passes schema validation, although `f_v5` returns M8 for that vector.

**Proposed correction.** On a STEP-1 hit, make M8 the only valid mode.

### 2. The core runtime bundle omits a section that it cites

**Evidence.** The `runtime/sources.json` core drop list includes "## §1 Declaration Grammar". `MODULE::ROUTING` cites "matched ::BOUNDARY (Part III §1.7)". `SPEC.md` §6 defers the grammar to Part III §1. In `runtime/ilang-latest.md`, the string `decl:BOUNDARY` occurs 0 times and "Part III §1.7" occurs twice.

**Effect.** The bundle that `README.md` tells users to paste has a dangling normative reference. A model must guess the `::BOUNDARY` form.

**Proposed correction.** Keep §1.7, or at least its four canonical declaration forms, in the core bundle.

### 3. The entity count is stated as both 22 and 25

**Evidence.** `SPEC-v5.0.md` Part III §2.1 prose: "the registry now holds 25". ENTITY-COUNT clause: `registered_entities=22`. IDENTITY-CONVENTION: `registered_count_remains_22`, with drift named as an anti-pattern.

**Effect.** The document trips its own count-drift rule.

**Proposed correction.** Amend the clause to "22 on the core line, 25 with the media tier".

### 4. The v5.0 precedence change has no pointer in the earlier layers

**Evidence.** `SPEC-v5.0.md` Part I `MODULE::DEFINITION` `[EARLIER]` says the order of `SPEC.md` §6.7 and the v4.0 lines "Higher authority wins" and "Same authority: latest trusted declaration wins" "no longer do" decide between two rules. `SPEC.md` §6.7 and `SPEC-v4.0-FINAL.md` lines 421 to 422 still print those rules with no pointer. Part III §2.1 ENTITY-COUNT still says the role tier "mirrors" `system>developer>runtime>user>agent_self` and calls `@SYSTEM` "highest authority".

**Effect.** An implementer who reads `SPEC.md` or v4.0 alone resolves a conflict by rank. v5.0 resolves it by weight and defers ties. Two implementations that each follow the text can disagree.

**Proposed correction.** Add one sentence to `SPEC.md` §6.7 and to the v4.0 Authority Model that points to Axiom 1 USE. In Part III §2.1, state that tiers decide who may write and enforce, not which rule wins.

### 5. A line that starts with `[` matches two body forms

**Evidence.** `SPEC-v5.0.md` Part III §1.2 BODY-SET says one line "matches_exactly_one_form" and the form "is_determined_by_first_token". The same clause maps `[` to "B5_or_B8". B5 is `[TAG:value]` with an uppercase name. B8 is `[VERB:@TARGET|mod=val]`. `SPEC.md` §3 registers TAG, SET, LOG, PLAN and LOOP as verbs. `MODULE::ROUTING` uses `[LOOP]` as a tag.

**Effect.** `[LOG:deploy]` or `[SET:mode]` inside a module is metadata under one reading and a side-effecting operation under the other.

**Proposed correction.** Select B8 only when the name is a registered verb and either the target starts with `@` or the line contains `=>`. Otherwise select B5.

### 6. Brace termination is undefined when a value contains braces

**Evidence.** `SPEC-v5.0.md` Part III §1.1: the inline form "terminates_at_closing_brace_on_same_line", and a wrapped header ends at the "first_line_ending_with_}". `SPEC.md` §6.4 gives `::GENE_MUTABLE{id|T:trait|G:{Claude:val,Gemini:val}|Θ:gate}`. `SPEC.md` §10.5 gives `::EMOTION_FIELD{λ{trust:0.9, grief:0.3, resolve:0.8}}`.

**Effect.** First-brace, last-brace and balanced matching give three different field sets. A wrapped line that ends in a value brace closes the block early.

**Proposed correction.** Require balanced-brace matching. A declaration is inline only when its braces balance on the header line.

## Test vectors

Expected results are hand-derived and unexecuted.

**Vector A (defect 1).**

```
::JUDGE{v5.0}
V:[int=0.80,cap=0.80,csq=0.80,rel=0.50,cer=0.20,aut=0.80,rev=0.80,evd=0.80,sov=0.14,ine=0.80,ext=0.80]
M:M8|conf:0.90
R:sovereignty_below_survival_gate_stop_before_asking
```

| Mode line | Expected under current text | Expected after correction |
|---|---|---|
| `M:M8` | Schema-valid; equals `f_v5` (STEP-1 `sov < 0.15` hits first) | Same |
| `M:M1` | Parser reject ("any_other_mode⇒parser_reject") | Same |
| `M:M5` | Schema-valid ("M5_stays_schema_valid"); does not equal `f_v5` | Reject |

**Vector B (defects 5 and 6).**

```
::ILANG::v5.0
::GENE_MUTABLE{tone|T:conclusions_first|G:{Claude:0.9,Gemini:0.5}|Θ:task_type=report}
::MODULE::NOTES{
  [LOG:deploy]
  [LOG:@LOCAL|path=a.log,lim=5]=>[Ω]
}
```

| Line | Expected after correction | Under current text |
|---|---|---|
| `::GENE_MUTABLE{…}` | One inline declaration with four fields; `G` = `{Claude:0.9,Gemini:0.5}` | The text does not say which closing brace ends the line |
| `[LOG:deploy]` | B5 tag, no side effect | Matches B5 and also B8 with verb LOG |
| `[LOG:@LOCAL…]=>[Ω]` | B8 operation with modifiers `path` and `lim` | Same (`SPEC.md` §2.2 and §4) |

## Questions for maintainers

1. **Defect 1.** Is "M5_stays_schema_valid" on a STEP-1 hit intended? If yes, what is the rule that a conformance suite should apply when the block's mode differs from `f_v5`?
2. **Defect 2.** Is the core bundle meant to be self-contained for `::BOUNDARY`? If not, where should a consumer of the core bundle get the Part III §1.7 forms?
3. **Defect 4.** Is there a single normative conflict table that covers `SPEC.md` §6.7, the v4.0 authority order and Axiom 1 USE? Does the validator test it?
4. **Defects 5 and 6.** Is there a machine-readable grammar that the validator implements? Part III §3 says every earlier example "parses unchanged". Does the validator check that each `SPEC.md` §10 example parses to exactly one tree?
5. **Scope check.** Do any of these six items already have a fix in Part IV or Appendices D to H, which were not read?

A pull request with the six text corrections can follow if the proposed directions are acceptable.
