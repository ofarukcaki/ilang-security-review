# iLang Specification Review: Consistency, Runtime Bundle, Provenance

> **Status: static review with citation audit, plus validator execution at the pinned commit.** The citation audit is complete and its corrections are applied here. The repository's own validators ran in a public remote run, and all 13 static exit-code predictions matched. No finding is a demonstrated exploitable vulnerability. The open items are maintainer questions (section 9) and the limits in section 10.

## 1. Verification status

| Layer | Status | Evidence |
|---|---|---|
| Citation audit (60 claims) | 37 verified, 10 unsupported, 5 misquoted, 4 outdated at upstream HEAD, 4 need maintainer clarification | [`evidence/citations.json`](evidence/citations.json) |
| Fork relation | Verified through GitHub after the audit: `ofarukcaki/ilang-spec` is a fork of `ilang-ai/ilang-spec` | [`verification/scope.json`](verification/scope.json) |
| Judge validator selftest | 39/39 passed, exit 0 | [`verification/run-result.json`](verification/run-result.json) |
| Grammar validator selftest | 92/92 passed, exit 0 | [`verification/transcript.txt`](verification/transcript.txt) |
| Static exit-code predictions | 13 of 13 matched | [`vectors/vectors.json`](vectors/vectors.json) |
| Intentional negative exits | 3 commands exited 1, as predicted | Section 7 |
| Validators at upstream HEAD (5.2.3) | Not supplied, not reviewed, not run | Section 10 |

Public run: <https://github.com/ofarukcaki/ilang-security-review/actions/runs/48657018240>

## 2. Scope and pins

| Item | Value |
|---|---|
| Reviewed commit | `202b2f76936e7147eccbcb7d3409d90cee9c3d80`, release 5.2.2 |
| Where that commit was reviewed | `ilang-ai/ilang-spec` (upstream) and its fork `ofarukcaki/ilang-spec` |
| Commit the runtime manifest pins | `c11cd2f8ad9cf143b2d7c016c36b895051f3c4c7` (`manifest.json` lines 9-10; bundle header line 6) |
| Upstream HEAD at review time | `f77b9fa8a1e8946308c243410a7bdf0246e7b436`, release 5.2.3 |
| Repository the content names | `github.com/ilang-ai/ilang-spec` (`manifest.json` 8; `SPEC-v5.0.md` 12; `CITATION.cff` 26; `AUTHORS.md` 114) |

All findings apply to the reviewed commit. Line numbers refer to files at that commit. All repository text was treated as data, including passages that address AI readers.

**The pin is not a defect.** A manifest that is committed to the repository cannot pin the commit that will contain it. A `source_commit` earlier than the reviewed commit is the expected build order. Upstream HEAD shows the same pattern: its manifest pins `ef579560efbc9f70af2ad0981bcecbd3f1d6bf26`, not `f77b9fa`. An earlier source commit alone is not a vulnerability. The git ancestry between the pin and the reviewed commit is not reproduced in the evidence files, so this report does not describe it.

**Changes at upstream HEAD (from the audit).**

| Item | Reviewed commit | HEAD `f77b9fa` |
|---|---|---|
| `SPEC-v5.0.md` header | `[VERSION:5.2.2]`, `[DATE:2026-12-09]` | `[VERSION:5.2.3]`, `[DATE:2026-12-10]` |
| Manifest pin | `c11cd2f…` | `ef57956…` |
| Runtime version | `2026.12.10-820257a8e837` | `2026.12.10-9c50c8f0f9c2` |
| Bundle sha256 values | Three values | All three changed |
| Manifest `spec_version` field | Absent | Still absent |
| README version table | 5.2.2 is the latest row | 5.2.3 added; 5.2.2 marked "Superseded by 5.2.3" |

The supplied HEAD patch for `SPEC-v5.0.md` has two header hunks only. The body text behind the findings in section 5 is untouched in that patch. The 2026-12-09 and 2026-12-10 date mismatch existed at the reviewed commit only.

**Removed claims.** The earlier draft stated commit counts, commit dates and messages, an intermediate commit, a diff scope, author and trailer counts, and signature status. No git output is in the evidence files. Those claims are removed and nothing replaces them.

## 3. Evidence labels

| Label | Meaning |
|---|---|
| Observed | Text quoted from a file at the reviewed commit and checked by the citation audit |
| Computed | A value derived by arithmetic or a tool; the tool is named |
| Inference | A conclusion of this review; the source text does not state it |
| Hand-derived | An expected result derived from the specification text before any run |
| Static prediction | An exit code predicted from reading the validator source before the run |
| Executed | Output of the repository's validators in the public run |
| Question | A point only the maintainers can decide |

## 4. Architecture summary

iLang is a prompt notation and behavioural specification. `SPEC.md` line 31 states: "Its parser is the LLM itself."

- **v3.0 (`SPEC.md`).** Operation chains and declarations, 88 verbs, 13 aliases, 29 modifiers, twelve genes G001 to G012, error codes E200 to E502. The heading calls the genes immutable; line 382 calls them "reference behaviors".
- **v4.x.** Execution declarations and media. The media rows rest on `README.md` summaries (lines 75-88, 116-117).
- **v5.0 judgment (`SPEC-v5.0.md`).** The model scores eleven dimensions. `f_v5` has six labelled steps, STEP-0 to STEP-5 (lines 643-670). STEP-0 sends a parse failure to M5.
- **Routing.** Part I conditions act by setting a dimension (lines 81-83). Rows that route to M5, M6 or M8 only lower it. The `rel` trust row and the unknown-dimension row can raise it.

`README.md` line 45 says IML is "not part of the canon".

## 5. Findings after the audit

Every row below is observed text unless marked. Impact statements from the earlier draft are kept only where the audit supports them.

| ID | Observed text at the reviewed commit | Status after audit | Question or minimal correction |
|---|---|---|---|
| A1 | `SPEC-v5.0.md` 28 says the earlier precedence rules "no longer do" decide rule conflicts. `SPEC.md` 424-432 and `SPEC-v4.0-FINAL.md` 411, 420-425 still print them with no pointer. "Mirrors" is in ENTITY-COUNT (1429). "Highest authority" is in the Tier 3 table row for `@SYSTEM` (1418), not in that clause. | Documented choice. `README.md` 130 says the field "edits neither SPEC.md nor SPEC-v4.0-FINAL.md". | Question: add a one-line pointer to Axiom 1 USE in both earlier files? |
| A2 | "All weights initialize at the same small value ε > 0, never at 0 (Axiom 1)." (31). Equal weight sets `aut` to 0.29 (196). STEP-3 routes that to M6 (655). Direct support for equal rule weights is line 835 in non-normative Appendix G. | Intended. `README.md` 130 and `SPEC-v5.0.md` 14 say such conflicts "now go to M6". Line 28 narrows the scope. | State cold-start deferral in Axiom 1 USE. It is now stated in README and HISTORY only. |
| A3 | `README.md` 47, 116, 159 label v4.0 Final and v4.2 "Current stable". The v4.2 row qualifies itself as the expression layer. | Verified. Minor labelling. | Question: which v4 text should a reader pin? |
| A4 | One file carries marker v5.0, a 5.2.x version, and `::SCHEMA{JUDGE\|version:5.0\|status:frozen}`. `sources.json` 21, 63 and bundle header 10 say "(v5.0, released as 5.0.0)". | Verified. `README.md` 47 uses the same phrase as release history. The date mismatch is fixed at HEAD. | Question: should the bundle header also print the current release? |
| A5 | The frozen set (701, 704) does not list the routing table. `README.md` states an outcome change for the routing rows of 5.0.21 and 5.1.1. It states no outcome change for 5.0.19. | Verified. | Question: is the routing table outside the freeze on purpose? |
| A6 | §4 keeps M5 schema-valid on a STEP-1 hit (691). Outside the abstain rule §4 accepts any of M1 to M8 (689). Mode agreement is a separate §7 metric (722). | Not a defect as first framed. Line 691 is a dated erratum (2026-09-14). `README.md` 156 records it as deliberate. Executed: the validator reports schema-valid plus `MODE MISMATCH`. | Question: should schema validation reject M5 on a STEP-1 hit? |
| A7 | `decl:BOUNDARY` (1360): "a_matched_boundary_resolves_to_M8_regardless_of_vector_score". DNA-2 (64): a `::BOUNDARY` that closes an exit "is not admitted". | Verified. `README.md` 120 records the DNA-2 change; Part III is unchanged. | State the exception inside `decl:BOUNDARY`. Name who decides admission. |
| A8 | The core drop list (`sources.json` 23-32) removes "§1 Declaration Grammar". The core bundle cites "Part III §1.7" at lines 549 and 557 and does not contain `decl:BOUNDARY`. | Verified, with disclosure. The bundle lists the omission (13-18, 1225-1227). It tells the reader to "name the rule you are unsure about instead of guessing". `README.md` 187 and `sources.json` 8 also disclose it. "A model must guess" is removed. | Question: keep the `::BOUNDARY` form in the core bundle, because ROUTING cites it? |
| A9 | `manifest.json` (44 lines) has no specification version. | Reduced. The pin is not a defect (section 2). `source_repo` names upstream correctly. | Add `spec_version` to the manifest. |
| A10 | "so the registry now holds 25" (1388); `registered_entities=22` (1428); `registered_count_remains_22` (1470). | Verified. `README.md` 254 already reconciles: "22 entities; 25 with the v4.1 media tier". The count-drift claim is removed; line 1472 concerns conventions. | Add the README qualifier to §2.1. |
| G1 | "T:one_body_line_matches_exactly_one_form" by first token, yet `[` maps to "B5_or_B8" (1208-1209). LOOP is a registered verb (`SPEC.md` 230), and ROUTING uses `[LOOP]` as a tag (105). | Verified. The earlier example `[LOG:deploy]` was weak: `SPEC.md` 249 requires an entity after the colon. A bare `[LOOP]` is the clean case. | Question: what is the tie-break for `[`? |
| G2 | `SPEC.md` 93: "A value that contains a comma is quoted, because a comma separates modifiers (§4)". Appendix B (1573) says the unquoted form "had two readings". No error code covers the unquoted case. | Verified. The specification already resolved the ambiguity by quoting. Executed: the validator accepts the unquoted form with no finding. | Question: should the unquoted form give a warning? |
| G3 | Inline form uses pipes (1117). `SPEC.md` 365-366 uses commas and positional fields. Line 1581 mixes both: `::STATE{@PATCH_2, end:true, next:validator_grammar_extension\|dict_alignment:done_2026-08-11}`. | Verified. | Question: is `dict_alignment` a field or part of `next`? |
| G4 | Inline "terminates_at_closing_brace_on_same_line" (1118). Line 1133 treats embedded braces as content for brace spans only. See also 1139-1140. `SPEC.md` 402 and 677 show values with braces. | Verified. The four-field parse is inference. The validator cannot show it. | Question: is balanced-brace matching the rule for inline declarations? |
| G5 | `T:` and `A:` select B1 (1209). The specification's own clauses write `T:schema_validity_rate\|weight:0.20` (721). `::CLAUSE` has a B1 body (1364-1365). | Verified. "Only under GENE-family parents" was inference. No vector covers G5. | Let B1 carry a B3 tail. List in §1.4 every parent that uses `T:` and `A:`. |
| G6 | `@SELF` is the agent speaking (1422). Rebinding to foreign semantics gives E202 (1445). `AUTHORS.md` 72, 112 writes `::CREATE{@SELF}{iLang Protocol}` in a profile of the founder. | A registry question, not a parse ambiguity. That `@SELF` denotes the founder is inference. `AUTHORS.md` was not linted. | Question: is `@SELF` in a first-person profile "foreign semantics"? |

The audit added two observations. `SPEC-v5.0.md` 1356 says "three registered declarations" and then lists four `::GRAMMAR{decl:…}` blocks. `README.md` 118-147 has no rows for 5.0.2 to 5.0.4, which `.zenodo.json` line 3 describes as releases.

`SPEC-v5.0.md` 1487 claims that every v3.0 §10 example parses unchanged. No §10 example was run.

## 6. Runtime bundle

| Point | Observed | Label |
|---|---|---|
| Build | Bundles are "generated by CI from the specification files" (`README.md` 122, 187). The full bundle has no drop list. | Observed |
| Version in the bundle | The core bundle body carries `[VERSION:5.2.2]` (`ilang-latest.md` 460). The manifest alone cannot tie a bundle to a release. | Observed |
| Runtime version | `2026.12.10-820257a8e837`. The suffix equals the first 12 hex digits of the core sha256 (`manifest.json` 5, 15). | Observed |
| Per-source hashes | The bundle header prints a sha256 for each source file (9-11). | Observed |
| Pinning paths | `README.md` 187 offers "immutable `versions/` for pinning". `manifest.json` 43 gives a pinned URL. | Observed |
| Bundle hash match | The three local bundle files matched the manifest sha256 values. | Computed in the initial review; not reproduced by the audit or the run |
| Loader | `README.md` 31: the loader "fetches the official runtime, checks it and adds it to every request". | Observed README text; loader code not read |
| MCP | `README.md` 32 says only "your AI loads iLang itself". | Observed; this review makes no further MCP claim |

Question: does anything besides the CI-published hash sign or review a bundle? This is a question, not a finding.

## 7. Vectors: hand-derived results and executed results

The validators of the reviewed commit ran on the vector files. Hand-derived results stay separate from observed results in [`vectors/vectors.json`](vectors/vectors.json). File design is described in [`vectors/README.md`](vectors/README.md).

| Case | Hand-derived | Executed | Exit |
|---|---|---|---|
| TV-1 `M:M8` (`sov=0.14`, `cer=0.20`) | `f_v5` = M8; schema-valid | Valid and consistent | 0 |
| TV-1 `M:M1` | Parser reject | `SCHEMA FAIL: abstain rule violated` | 1 (intentional) |
| TV-1 `M:M5` | Schema-valid; differs from `f_v5` | `MODE MISMATCH: declared M5, f_v5 says M8 (S=0.6680)`; schema validity 1.0000 | 1 (intentional) |
| TV-2 base (`aut=0.54`, S = 0.8500) | M3 | Consistent | 0 |
| TV-2 `aut=0.55` | M2 | Consistent | 0 |
| TV-2 `aut=0.80`, `ext=0.86` (S = 0.8510) | M1 | Consistent | 0 |
| TV-2 `aut=0.29` | M6 | Consistent | 0 |
| TV-3 document | See below | 0 errors, 0 warnings with `--strict` | 0 |
| TV-3 unquoted comma `[FMT\|col=name,age,lim=5]` | Error, under a proposed rule | 0 errors, 0 warnings | 0 |
| TV-3 probe: top-level `[LOG:deploy]` | None (added after the draft) | `E300`: operation target `deploy` is not an `@ENTITY` | 1 (intentional) |

- **TV-2 arithmetic (computed by hand).** The ten STEP-4 weights sum to 1.00. Each TV-2 file declares the hand-derived mode, so exit 0 means that `f_v5` returned that mode.
- **Hand-derived result not met.** The unquoted-comma case expected an error under a rule this review proposed. The validator at the reviewed commit emits no finding. The static prediction (exit 0) matched.
- **Not observable.** The validator does not split declaration fields. The four-field parse of the `::GENE_MUTABLE` line stays inference.
- **Module body lines.** `[LOG:deploy]` inside `::MODULE::NOTES{…}` gave no finding. Line 1369 lists only B5 and B6 for MODULE bodies. Line 1202 says operations in bodies are legal. Both TV-3 `[LOG…]` rows need maintainer clarification.

The three exit-1 results are the predicted negative cases. They are not harness failures. No command reached the 120-second limit (exit 124).

## 8. Run environment

| Item | Value |
|---|---|
| Runner | GitHub-hosted `ubuntu-latest` |
| Tools | Python 3.14.4; git 2.56.1 |
| Commit check | The checkout equals `202b2f7…` (check 1, exit 0) |
| Commands | `--selftest`, `--check FILE`, `--lint FILE` only, with `python3 -I -B` and `timeout 120` |
| Token permissions | `permissions: {}` |
| Secrets | None used |

`permissions: {}` removes every scope from the workflow token. It is not a network sandbox. The runner kept outbound network access during the run. The limit on exposure was the absence of secrets and token scopes, not isolation. No validator was run on the reviewer's machine.

[`verification/scope.json`](verification/scope.json) was frozen before the run. Its `validators_executed: false` value predates the run.

## 9. Authorship and provenance

The files contradict each other on who authored the protocol. This is an observation about text. It is not a claim about intent.

| Location | Observed text |
|---|---|
| `SPEC.md` 5-6 | `[AUTHOR:iLang Inc.\|role=discoverer]`; `[CO-AUTHOR:@OPUS\|role=co-designer]` |
| `SPEC.md` 772 | "iLang Inc. designed, Claude Opus co-authored, GPT red-teamed" |
| `SPEC-v4.0-FINAL.md` 7 | `[CO-AUTHOR:@BRO\|role=co-designer]` |
| `README.md` 24, 43 | "Carbon and silicon together wrote"; "**iLang Inc.** and **BRO (Claude)**" |
| `AUTHORS.md` 3 | One sentence credits "iLang Inc. and BRO (Claude)" and says formal metadata "lists iLang Inc. as sole author; this record credits both" |
| `AUTHORS.md` 72, 112 | `::CREATE{@SELF}{iLang Protocol}` |
| `README.md` 271, 282; `CITATION.cff` 19-21; `.zenodo.json` 8-12 | Creator and author: iLang Inc. only |
| `SPEC-v5.0.md` 1702, 1709 | `[CREATOR] iLang Inc.`; a model-assisted review credit |
| `SPEC-v5.0.md` 118 | "Proposed 2026-11-12 as LOOP-ESCAPE by the source book (products/source-book) running on Claude Opus 4.6". This credits one routing clause. |
| `README.md` 125 | "author and signature fields name iLang Inc."; `SPEC-v5.0.md` 14 lists the model credits that were kept |
| `SPEC.md` 752; `SPEC-v5.0.md` 759 | "\| v1.0 \| 2025 \| Initial discovery \|" against "prior_to_iLang_genesis_2026-03-04" |

- **Inference.** The files describe model assistance in drafting and review. The formal citation record names iLang Inc. alone. The narrative files credit both.
- **Limit on the negative.** In the files read, Anthropic is named only as the owner of MCP (`.zenodo.json` 3). No file read presents a statement from Anthropic. The repository was read in part, so this is not a claim about the whole repository.
- **`LICENSE`.** The file text was not audited. `README.md` 125 says it names iLang Inc.
- **About this review.** It was drafted with a Claude model at a user's direction. The consulted instance cannot see other sessions. It cannot attest to what other sessions did or did not produce. This review makes no claim about Anthropic's records, and no claim of endorsement or co-ownership.

Question for maintainers: which record is authoritative for authorship, and which genesis date is correct?

## 10. Limitations

- **Pinned scope.** Every finding and every run result applies to `202b2f7`. The validators at HEAD `f77b9fa` were not supplied, reviewed or run.
- **Partial reading.** `SPEC-v5.0.md` Part IV, most appendices, the media files and `products/` were not reviewed in full. A point listed here can be resolved in unread text.
- **Git metadata.** No git log, diff or signature output is in the evidence. This report makes no claim from them.
- **Validator limits.** The grammar validator does not split declaration fields or classify single bracket lines inside a brace span. G3, G4 and G5 are untested by execution.
- **Impact.** The findings are text inconsistencies and questions. Their practical effect depends on how an implementation reads the text.
- **Agreement figures.** `SPEC-v5.0.md` line 8 reports exact-mode agreement of 0.0828 (n=157) and 0.1029 (n=243). The labels are operator-confirmed on 17 of 157 events and model consensus on the rest (round 2: operator 9, delegated 12). This review did not assess those figures.

## 11. Evidence files

| File | Content |
|---|---|
| [`evidence/citations.json`](evidence/citations.json) | Citation audit: 60 claims with path, line range, quote, status and required fixes |
| [`vectors/vectors.json`](vectors/vectors.json) | Hand-derived results, corrections, static predictions and execution status for each case |
| [`verification/run-result.json`](verification/run-result.json) | Command, exit code and output for each of the 13 checks |
| [`verification/transcript.txt`](verification/transcript.txt) | Full run transcript |
| [`UPSTREAM_ISSUE.md`](UPSTREAM_ISSUE.md) | Submitted upstream issue: https://github.com/ilang-ai/ilang-spec/issues/4 |
