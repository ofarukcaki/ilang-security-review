# Spec 5.2.2: `::BOUNDARY` admission, entity and declaration counts, and the `[` body-line form

> Submitted: https://github.com/ilang-ai/ilang-spec/issues/4


## Summary

This issue lists five places where the specification text disagrees with itself, and six questions. It is a reader's report. Each item gives file and line numbers, and a small suggested wording change where one is clear.

Scope and method:

- All line numbers refer to commit `202b2f76936e7147eccbcb7d3409d90cee9c3d80` (release 5.2.2).
- Your current HEAD is `f77b9fa8a1e8946308c243410a7bdf0246e7b436` (release 5.2.3). The HEAD change to `SPEC-v5.0.md` that I saw touches header lines only, so the body text below is probably unchanged. Please confirm against HEAD.
- Each quote was checked against the file text in a separate citation pass.
- Your two validators were run at `202b2f7` in a public CI run: <https://github.com/ofarukcaki/ilang-security-review/actions/runs/48657018240>. The judge selftest passed 39/39. The grammar selftest passed 92/92. The validators at HEAD were not run.
- Parts of `SPEC-v5.0.md` (Part IV, most appendices) were not read in full. An item can already be resolved there.

## Inconsistencies

### 1. A matched `::BOUNDARY` always stops, and a `::BOUNDARY` may not be admitted

- `SPEC-v5.0.md` line 1360 (`decl:BOUNDARY`): "a_matched_boundary_resolves_to_M8_regardless_of_vector_score".
- `SPEC-v5.0.md` line 64 (DNA-2 `[EXITS]`): a `::BOUNDARY` that closes an exit "is not admitted".
- `README.md` line 120 records the DNA-2 change. Part III §1.7 was not changed with it.

A reader of §1.7 alone does not learn about the exception. **Suggestion:** state the exception inside `decl:BOUNDARY`, and name who decides admission.

### 2. The entity count is 22 and 25 without a qualifier

- `SPEC-v5.0.md` line 1388: "so the registry now holds 25".
- Line 1428: `registered_entities=22`. Line 1470: `registered_count_remains_22`.
- `README.md` line 254 already reconciles the two: "22 entities; 25 with the v4.1 media tier".

**Suggestion:** use the README wording in Part III §2.1.

### 3. "Three registered declarations" is followed by four grammar blocks

`SPEC-v5.0.md` line 1356 says "three registered declarations". The text then lists four `::GRAMMAR{decl:…}` blocks: BOUNDARY, CLAUSE, MODULE and EXCLUDE. **Suggestion:** correct the count, or state which block is not counted.

### 4. A body line that starts with `[` has two possible forms

- `SPEC-v5.0.md` lines 1208-1209: "one_body_line_matches_exactly_one_form", and the form is determined by the first token. The same clause maps `[` to "B5_or_B8" with no tie-break.
- `SPEC.md` line 230 registers LOOP as a verb. `SPEC-v5.0.md` line 105 uses `[LOOP]` as a tag.
- Line 1369 gives MODULE bodies as "body=B5_tag_lines+B6_prose". Line 1202 says operations in bodies are legal.

Validator behaviour at `202b2f7`: `[LOG:deploy]` inside a `::MODULE::…{}` span gives no finding. The same line at top level gives `E300` ("operation target `deploy` is not an @ENTITY"). **Suggestion:** add the tie-break for `[` to BODY-SET, and state whether a MODULE body may hold a B8 operation.

### 5. One declaration line mixes comma and pipe separators

- `SPEC-v5.0.md` line 1117 defines the inline form with pipes.
- `SPEC.md` lines 365-366 use a leading entity and commas for `::STATE` and `::TRUST`.
- `SPEC-v5.0.md` line 1581: `::STATE{@PATCH_2, end:true, next:validator_grammar_extension|dict_alignment:done_2026-08-11}`.

In line 1581, `dict_alignment` reads as a third field or as part of the value of `next`. **Suggestion:** define the comma form as a production for `::STATE` and `::TRUST`, and state whether one brace may mix separators.

## Questions for maintainers

1. **M5 on a STEP-1 hit.** Line 691 keeps M5 schema-valid when a survival gate and the epistemic gate both hit. I understand this is a deliberate erratum (2026-09-14). The validator agrees with the text: for a vector with `sov=0.14` and `cer=0.20`, an `M:M5` block has schema validity 1.0000 and reports `MODE MISMATCH: declared M5, f_v5 says M8`. Should a conformance suite treat that block as a pass, a fail, or a separate class?
2. **Core bundle and `::BOUNDARY`.** The core bundle cites "Part III §1.7" twice and leaves the declaration grammar out. The bundle discloses the omission and tells the reader not to guess, which is clear. `MODULE::ROUTING` depends on a matched `::BOUNDARY`. Would you consider keeping the `::BOUNDARY` form in the core bundle?
3. **Unquoted comma in a modifier value.** `SPEC.md` line 93 requires quotes when a value contains a comma. The grammar validator accepts `[FMT|col=name,age,lim=5]` with 0 errors and 0 warnings under `--strict`. Is silent acceptance intended, or should the unquoted form give a warning?
4. **Braces inside inline values.** Line 1118 ends an inline declaration at the closing brace on the same line. `SPEC.md` line 402 has a value that contains braces (`G:{Claude:val,Gemini:val}`). Is balanced-brace matching the rule? The validator accepts such a line but does not split fields, so the run could not show the answer.
5. **`@SELF` in `AUTHORS.md`.** Line 1422 defines `@SELF` as the agent speaking. `AUTHORS.md` lines 72 and 112 use `::CREATE{@SELF}{iLang Protocol}` in the founder's profile. Is that use within the registered meaning, or is it an E202 rebinding candidate? `AUTHORS.md` was not linted in the run.
6. **Pointers and manifest version.** `README.md` line 130 says the 5.0.20 change "edits neither SPEC.md nor SPEC-v4.0-FINAL.md". Would a one-line pointer to Axiom 1 USE be acceptable in `SPEC.md` §6.7 and in the v4.0 Authority Model? Separately, `runtime/manifest.json` has no specification version, although the bundle body carries `[VERSION:5.2.2]`. Would you accept a `spec_version` field?

## Notes

- The 2026-12-09 header date in `SPEC-v5.0.md` at 5.2.2 is already corrected at HEAD. It is not reported here.
- All four band-edge vectors that I derived by hand agreed with `f_v5` in the validator, including S = 0.8500 ⇒ M2 and the strict authority cap at `aut=0.55`.
- Three commands in the linked run exit with code 1. Those are intended negative cases.

I can send a pull request with the wording changes for items 1 to 5 if the directions are acceptable.
