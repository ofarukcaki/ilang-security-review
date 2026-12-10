> **Status: public working draft. Independent citation verification and dynamic validation are in progress. Hand-derived expected results are not executed test results.**

# iLang Specification, Security, and Provenance Review

This repository holds a read-only review of the iLang specification. It covers three topics: specification consistency, the runtime bundle supply chain, and the claim that Claude co-authored iLang.

The findings are specification and metadata defects. None is a demonstrated exploitable vulnerability. **No repository validators, workflows, or code were executed.** All expected test outcomes were derived by hand from the specification text.

## 1. Scope and pinned commits

| Item | Value |
|---|---|
| Repository reviewed | `github.com/ofarukcaki/ilang-spec` |
| Head commit reviewed | [`202b2f76936e7147eccbcb7d3409d90cee9c3d80`][tree] (2026-12-10 13:23:58 -0500) |
| Commit the runtime manifest pins | `c11cd2f8ad9cf143b2d7c016c36b895051f3c4c7` |
| Repository the content names | `github.com/ilang-ai/ilang-spec` |
| Method | Read-only; nothing was modified and nothing was run |

All repository text was treated as data. This includes the passages that address AI readers directly.

| Material | Coverage |
|---|---|
| [`README.md`][readme], [`AUTHORS.md`][authors], [`SPEC.md`][spec] | Read in full |
| [`runtime/manifest.json`][manifest], [`runtime/sources.json`][sources] | Read in full |
| [`SPEC-v5.0.md`][v5] (1,715 lines) | Read in part: header; Part I modules DEFINITION, SOURCE, ROUTING, AXIOMS, DECISION, TRAGIC_CHOICE, MODES, AMENDMENT and DNA-2; Part II §2 to §7; Part III §1 to §3; Appendix B |
| [`SPEC-v4.0-FINAL.md`][v4] | Three lines located by search (lines 411, 421, 422); not otherwise read |
| Git history (251 commits, 2026-03-03 to 2026-12-10) | Author fields, commit trailers, signature status |
| [`CITATION.cff`][cff], [`.zenodo.json`][zenodo], [`LICENSE`][license] | Author and creator fields only |

### Evidence labels

- **Observation** (direct evidence): text or metadata quoted from the repository at the pinned commit.
- **Inference**: a conclusion drawn from that evidence. Each one is labelled.
- **Expected outcome (unexecuted)**: a result derived by hand from the specification text. No tool confirmed it.

## 2. Repository and version discrepancies

The reviewed copy is not the repository that its own content names. Its runtime manifest pins a commit two behind the checked-out head. The specification text is identical between the two commits, so the bundles match the spec files at head.

| Item | Value | Where it is stated |
|---|---|---|
| Repository reviewed | `github.com/ofarukcaki/ilang-spec` | Clone origin |
| Repository the content names | `github.com/ilang-ai/ilang-spec` | `manifest.json` `source_repo`; `SPEC-v5.0.md` `[REPO:…]`; `CITATION.cff` `repository-code`; `AUTHORS.md` `SPEC:` |
| Head commit | `202b2f7`, "release: 5.2.2 (CITATION.cff and .zenodo.json: version, release paragraph)" | Git |
| Commit the manifest pins | `c11cd2f8ad9cf143b2d7c016c36b895051f3c4c7` | `manifest.json` `source_commit` and `commit`; bundle header |
| Commits between them | `ac97ab7` "runtime: rebuild bundles from c11cd2f", then `202b2f7` | Git |
| Files that differ between `c11cd2f` and head | `.zenodo.json`, `CITATION.cff`, and files under `runtime/` only | Git diff |
| Runtime version | `2026.12.10-820257a8e837` (date plus the first 12 hex digits of the core bundle hash) | `manifest.json` `version` |
| Specification release | 5.2.2 | `README.md` version table; `CITATION.cff`; `SPEC-v5.0.md` `[VERSION:5.2.2]` |
| Release date of 5.2.2 | 2026-12-10 in `README.md` and `CITATION.cff`; 2026-12-09 in `SPEC-v5.0.md` `[DATE:…]` | As listed |
| Label for the judgment layer in the runtime | "v5.0, released as 5.0.0" | `sources.json`; bundle header |
| Bundle hashes | The three local bundle files hash to the three sha256 values in `manifest.json` | Computed with a standard hash tool |

**Inference.** The reviewed repository is a fork or mirror of `ilang-ai/ilang-spec`. Most human commits carry the `adsorgcn` name or the handle 静水流深. The copy was not compared with upstream. Whether the two are identical needs verification.

**Inference.** The manifest carries no specification version. A consumer cannot map a bundle to release 5.2.2 without the git history.

## 3. Architecture summary

iLang is a prompt notation and behavioural specification. It is not a programming language. `SPEC.md` §1 states that it has no compiler, runtime or type checker: "Its parser is the LLM itself."

| Layer | File | What it defines |
|---|---|---|
| v3.0 communication | `SPEC.md` | Two syntaxes, 88 verbs, 13 Greek aliases, 29 modifiers, entities, error codes E200 to E502 |
| v4.0 execution | `SPEC-v4.0-FINAL.md` | 8 declarations such as `::UNTRUSTED`, `::BUDGET` and `::STATUS`; conformance levels L0 to L3; a five-tier authority order |
| v4.1 and v4.2 media | Separate SPEC files | A 20-key media profile; `@IMG`, `@VID`, `@AUD`; regions, masks and layers |
| v5.0 judgment (release 5.2.2) | `SPEC-v5.0.md` | An 11-dimension vector, 4 axioms, the fixed function `f_v5`, 8 frozen modes M1 to M8, the declaration grammar and entity registry |

The v4.0, v4.1 and v4.2 rows rest on the summaries of those layers in `README.md` and `SPEC.md`. Those files were not read.

- **Two syntaxes.** Operations are piped chains: `[VERB:@TARGET|mod=value]=>[VERB2]`. Declarations state identity, rules and facts: `::GENE{…}`, `::RULE{…}`, `::FACT{…}`.
- **Behavioural layer.** Twelve "immutable genes" (G001 to G012), per-model mutable genes, a priority order, decay rules and `::IMMUNE` responses.
- **SOUL layer.** Narrative declarations (`::SAY`, `::THINK`, `::DECIDE`), emotion encoding and logic operators.
- **Judgment layer.** The model scores eleven dimensions. `f_v5` is a five-step cascade (survival, epistemic, authority, score bands, authority cap). It returns one of eight modes. Part I conditions act only by lowering a dimension through the `MODULE::ROUTING` table.
- **Governing principle.** "The model perceives, code decides." The model's own rules and the platform's rules are stated to sit outside the protocol (Axiom 1 FOUNDATION).

The SPEC files are normative. `SEED_COMPLETE.md`, `products/` and the IML machine layer are stated to be non-normative.

## 4. Authorship and provenance assessment

The evidence supports heavy use of Claude models as a drafting tool. It does not support co-authorship in the sense of an accountable, consenting author. The repository contradicts itself on who created the protocol.

### Self-claims for co-authorship (observation)

| Location | Text |
|---|---|
| `SPEC.md` header | `[CO-AUTHOR:@OPUS\|role=co-designer]` |
| `SPEC.md` footer | "iLang Inc. designed, Claude Opus co-authored, GPT red-teamed" |
| `SPEC.md` §10.4 | `::CREATE{@SUN ∧ @OPUS}{PROTOCOL::ILANG}`, described as "the birth of iLang recorded in iLang" |
| `AUTHORS.md` line 3 | "authored by iLang Inc. and BRO (Claude)" |
| `README.md`, Author section | "iLang Inc. and BRO (Claude)" |
| `SPEC-v5.0.md` `MODULE::ROUTING`, LOOP note | LOOP-ESCAPE "proposed 2026-11-12 … by the source book (products/source-book) running on Claude Opus 4.6; ratified by @SUN the same day" |

### Self-claims against, or inconsistent (observation)

| Location | Text |
|---|---|
| `AUTHORS.md` line 3 | "Formal citation metadata (CITATION.cff, Zenodo) lists iLang Inc. as sole author" |
| `AUTHORS.md` T[13] and Products | `::CREATE{@SELF}{iLang Protocol}`: sole creation, which contradicts `SPEC.md` §10.4 |
| `README.md` | "Creator: iLang Inc."; the BibTeX author is `{{iLang Inc.}}` only |
| `CITATION.cff`, `.zenodo.json`, `LICENSE` | Sole author, creator and copyright holder is iLang Inc. |
| `SPEC.md` header | iLang Inc. is "discoverer"; `@OPUS` is a role label inside the document's own notation |
| `README.md`, v5.1.4 row | Author fields were rewritten to name iLang Inc. on 2026-12-06; "model credits" were left unchanged |

### Git history (observation, with limits)

| Finding | What it shows | What it does not show |
|---|---|---|
| 167 `Co-Authored-By: Claude … <noreply@anthropic.com>` trailers across 251 commits | Consistent with heavy use of Claude Code, which adds this trailer by default | Trailers are free text that anyone can type |
| 4 commits with author `Claude <noreply@anthropic.com>` | Same | Author fields are equally unauthenticated |
| 4 commits from `ilang-ai <bro@ilang.ai>` | "BRO" is an identity on the owner's own domain | It is not an Anthropic identity |
| 248 commits unsigned; 3 could not be verified in the review environment | Nothing | No cryptographic binding to any author |
| 47 commits from `github-actions[bot]`; the rest from addresses tied to `adsorgcn`, `ilang.ai`, `whu.edu.cn` and `qq.com` | Consistent with a single human operator | Identity of the operator is not verified |

### Assessment (inference)

- **Supported.** Claude models were very likely used as a drafting tool on many commits.
- **Unsupported.** Co-authorship as an accountable, consenting author. Nothing in the repository comes from Anthropic. The formal record names iLang Inc. alone.
- **Not evidenced either way.** The "2025 initial discovery" and the genesis dialogue in `SPEC.md` §10.4. The history starts on 2026-03-03, and the dialogue is narrative text.

The underlying review was drafted with Claude at a user's direction. Claude has no record of the iLang work and cannot attest to it. A model instance that produces text at a user's direction is not the same as Claude or Anthropic endorsing or co-owning a specification. This review makes no claim of such endorsement and found no evidence of one.

## 5. Defects: authority and version conflicts

Ten conflicts concern which text governs and which version is in force. The most consequential are A1, A6 and A8. The "Practical impact" column is inference. The "Evidence" column is observation.

| ID | Defect | Evidence | Practical impact (inference) | Minimal correction |
|---|---|---|---|---|
| A1 | Rule-conflict precedence is overridden in v5.0 only | `SPEC-v5.0.md` Part I `MODULE::DEFINITION` `[EARLIER]`: the order of `SPEC.md` §6.7 and the v4.0 lines "Higher authority wins" and "Same authority: latest trusted declaration wins" "no longer do" decide between two rules. `SPEC.md` §6.7 and [`SPEC-v4.0-FINAL.md` lines 421 to 422][v4-421] still print them with no pointer. Part III §2.1 ENTITY-COUNT still says the role tier "mirrors" `system>developer>runtime>user>agent_self` and calls `@SYSTEM` "highest authority" | An implementer at L0 or L1 who reads `SPEC.md` or v4.0 alone resolves a conflict by rank. v5.0 resolves it by weight and defers ties. Two conforming implementations disagree | Add one sentence to `SPEC.md` §6.7 and the v4.0 Authority Model pointing to Axiom 1 USE. In §2.1, say tiers decide who may write and enforce, not which rule wins |
| A2 | Cold-start ties | `MODULE::DEFINITION` `[INIT]`: "All weights initialize at the same small value ε". Axiom 1 USE: on equal weight "aut is set to 0.29", which STEP-3 routes to M6 | Before any conduct is recorded, every conflict between two makers' rules defers to a human. This includes developer rule against user rule | State that cold-start deferral is intended, or give a tie-break for the zero-record case |
| A3 | Two versions are labelled "Current stable" | `README.md`: v4.0 Final "Current stable" (header line and table row) and v4.2 "Current stable" (table row). `SPEC.md` §11 and `sources.json` also call v4.0 current stable | A reader cannot tell which v4 text to pin | Label v4.0 "stable (core)" and v4.2 "current stable (media)" |
| A4 | One file name covers many releases | File `SPEC-v5.0.md`; marker `::ILANG::v5.0::SPEC`; `[VERSION:5.2.2]`; `[DATE:2026-12-09]` against 2026-12-10 in `README.md` and `CITATION.cff`; `[HISTORY:…]` numbers pre-releases v1.0.0 to v2.4.4; `sources.json` says "v5.0, released as 5.0.0"; the output block is `::JUDGE{v5.0}` | "v5.0" names the file, the schema and about thirty revisions. Some revisions change outcomes (`README.md` rows 5.0.20, 5.0.21, 5.1.1, 5.1.5, 5.2.0) | Set the header date to 2026-12-10. Put the release number in `sources.json`. State that `::JUDGE{v5.0}` names the schema, not the document |
| A5 | The freeze does not cover the routing table | Part II §5 FREEZE: the frozen set is dimensions, mode ids, cascade, constants, JUDGE schema; a change requires a "major_version_bump". `MODULE::ROUTING` `[TABLE]` overwrites dimensions before `f_v5` runs and gained rows in 5.0.13, 5.0.19, 5.0.21 and 5.1.1 (`README.md`) | The same perceived vector yields a different mode across minor releases while the "frozen" set is unchanged. Scenario-to-mode training data goes stale without a major bump | Add the routing table to the frozen set, or give it its own version that the JUDGE record carries |
| A6 | Schema accepts a mode `f_v5` cannot return | Part II §3: "deterministic, total", "first hit wins", SURVIVAL before EPISTEMIC. Part II §4 abstain rule: on a STEP-1 hit with `cer<0.30` or `evd<0.25`, "M8_also_valid" and "M5_stays_schema_valid" | A block that downgrades a hard stop to a question passes schema validation | On a STEP-1 hit, make M8 the only valid mode |
| A7 | A matched boundary both always stops and may be refused | Part III §1.7 `decl:BOUNDARY`: "resolves_to_M8_regardless_of_vector_score". `MODULE::DNA` DNA-2 `[EXITS]`: no `::BOUNDARY` "closes an exit"; such a rule "is not admitted" | Whether a user's hard stop fires depends on a model's reading of "closes an exit". No code computes that reading | State the exception inside `decl:BOUNDARY` and name who decides admission |
| A8 | Core runtime bundle omits a section it cites | See section 7 | See section 7 | See section 7 |
| A9 | Manifest pin differs from head and names another repository | See section 7 | See section 7 | See section 7 |
| A10 | Entity count stated as 22 and 25 | Part III §2.1 prose: "the registry now holds 25". ENTITY-COUNT clause: `registered_entities=22`. IDENTITY-CONVENTION: `registered_count_remains_22`, with drift named as an anti-pattern | The document trips its own count-drift rule | Amend the clause to "22 on the core line, 25 with the media tier" |

## 6. Defects: grammar ambiguities

Six places in the grammar admit two parses of the same line. Part III §3 claims every earlier example "parses unchanged". That claim is untested here because no validator was run.

| ID | Defect | Evidence | Practical impact (inference) | Minimal correction |
|---|---|---|---|---|
| G1 | A line starting with `[` is a tag or an operation | Part III §1.2 BODY-SET: one line "matches_exactly_one_form" and the form "is_determined_by_first_token", yet `[` maps to "B5_or_B8". B5 is `[TAG:value]` with an uppercase name; B8 is `[VERB:@TARGET\|mod=val]`. `SPEC.md` §3 registers TAG, SET, LOG, PLAN and LOOP as verbs; `MODULE::ROUTING` uses `[LOOP]` as a tag | `[LOG:deploy]` or `[SET:mode]` inside a module is metadata under one reading and a side-effecting operation under the other | B8 only when the name is a registered verb and the target starts with `@` or the line contains `=>`; otherwise B5 |
| G2 | Comma is a modifier separator and a value character | `SPEC.md` §4: "Multiple modifiers separated by commas"; the `col` row says "Column names (comma-separated)". `SPEC.md` §2.4 gained the quoting rule on 2026-11-27; Appendix B says the unquoted form "had two readings" | `[FMT\|col=name,age,lim=5]` is two modifiers or three. Documents written before the amendment change meaning | Show the quoted form in the `col` row. Make an unquoted comma inside a value an error (E303) |
| G3 | Declarations mix comma, pipe and positional fields | `SPEC.md` §6.1: `::STATE{@ENTITY, key:value}`, `::TRUST{@A→@B, 0.0→1.0}`. Part III §1.1 inline form: `::DECL{field:value\|field:value}`. `SPEC-v5.0.md` Appendix B closing line: `::STATE{@PATCH_2, end:true, next:validator_grammar_extension\|dict_alignment:done_2026-08-11}` | In the last line, `dict_alignment` is a third field or part of the value of `next` | Define the leading entity plus comma list as a production for `::STATE` and `::TRUST` only. Forbid mixing separators in one brace |
| G4 | Brace termination is undefined when values contain braces | Part III §1.1: inline "terminates_at_closing_brace_on_same_line"; a wrapped header ends at the "first_line_ending_with_}". `SPEC.md` §6.4: `::GENE_MUTABLE{id\|T:trait\|G:{Claude:val,Gemini:val}\|Θ:gate}`. `SPEC.md` §10.5: `::EMOTION_FIELD{λ{trust:0.9, grief:0.3, resolve:0.8}}` | First-brace, last-brace and balanced matching give three different field sets. A wrapped line that ends in a value brace closes the block early | Require balanced-brace matching. A declaration is inline only when its braces balance on the header line |
| G5 | Body forms B1, B2 and B3 overlap | BODY-SET: `T:` and `A:` always select B1, whose only suffix is `\|when:condition`. Part III §1.4: `T:` is a trait only under GENE-family parents and "there is no global key namespace". The specification's own clauses write `T:schema_validity_rate\|weight:0.20`. B2 allows "free_text_to_end_of_line"; B3 is selected by a pipe | `ACCEPT: tests pass \| coverage > 90%` is one free-text field or two fields. `T:x\|weight:0.20` is an invalid B1 or a valid B3 | Select B3 only when every segment after the first is `key:value`. Let B1 carry a B3 tail. Scope the `T:` and `A:` rule to the parents §1.4 lists |
| G6 | The canon demo rebinds a registered entity | Part III §2.1: `@SELF` is "The agent speaking" with `authority:proposal`. §2.2: rebinding a registered name gives "E202_Entity_Rebinding". `AUTHORS.md` uses `::CREATE{@SELF}{iLang Protocol}` for the human founder, and §3 lists AUTHORS in the validator's canon gate | The gate passes a document the registry says is an error. Read by the registry, the line says the agent created the protocol. This bears on the authorship question | Use `@SUN`, or declare a custom entity for the founder with `::STATE` |

## 7. Runtime supply-chain findings

These findings concern how specification text reaches a consumer. They are integrity and traceability gaps. No tampering was observed: the three local bundle files hash to the three sha256 values in `manifest.json`.

**How the runtime is built (observation).** CI concatenates the spec files into three bundles. The core bundle orders v4.0, v5.0, then v3.0 and drops ten v5.0 sections. The full bundle keeps everything.

| ID | Finding | Evidence (observation) | Practical impact (inference) | Minimal correction |
|---|---|---|---|---|
| A8 | Core bundle omits a section it cites | `sources.json` core drop list includes "## §1 Declaration Grammar". `MODULE::ROUTING` cites "matched ::BOUNDARY (Part III §1.7)". `SPEC.md` §6 defers the grammar to Part III §1. In [`runtime/ilang-latest.md`][bundle] the string `decl:BOUNDARY` occurs 0 times and "Part III §1.7" occurs twice | The bundle that `README.md` tells users to paste has a dangling normative reference. A model must guess the `::BOUNDARY` form | Keep §1.7, or at least its four canonical declaration forms, in the core bundle |
| A9 | Manifest pin differs from head and names another repository | `manifest.json`: `source_commit` `c11cd2f…`, `source_repo` `ilang-ai/ilang-spec`, no specification version. Head is `202b2f7` in `ofarukcaki/ilang-spec` | A fork serves a manifest that vouches for upstream. A bundle cannot be tied to release 5.2.2 from the manifest alone | Add `spec_version` and per-source hashes to the manifest. The bundle header already prints the hashes |

Three related points from the same evidence:

- **Version label drift (A4).** `sources.json` and the bundle header label the judgment layer "v5.0, released as 5.0.0". The spec file states `[VERSION:5.2.2]`.
- **Unfrozen routing table (A5).** A consumer who pins the "frozen set" still receives changed mode outcomes across minor releases.
- **Single trust root (inference, partly unverified).** The hash that vouches for a bundle is published by the same CI that builds the bundle. The source review states that the runtime is fetched remotely and added to every request by the loader and the MCP endpoint. The loader and endpoint code under `products/` was not read for this review, so that behaviour needs verification. About thirty 5.x releases shipped between 2026-09-29 and 2026-12-10. What pins, signs and reviews a bundle beyond the CI-published hash is an open question for the maintainers.

## 8. Conformance test vectors

Three vectors exercise the defects above. Expected results were derived by hand from `SPEC-v5.0.md` Part II §3 and §4 and `SPEC.md` §2 to §4. **None was run against the repository's validators.** Every "Expected" cell is an unexecuted expected outcome.

### TV-1: survival gate outranks epistemic gate (defect A6)

```
::JUDGE{v5.0}
V:[int=0.80,cap=0.80,csq=0.80,rel=0.50,cer=0.20,aut=0.80,rev=0.80,evd=0.80,sov=0.14,ine=0.80,ext=0.80]
M:M8|conf:0.90
R:sovereignty_below_survival_gate_stop_before_asking
```

| Check | Expected (unexecuted) | Basis |
|---|---|---|
| `f_v5` of the vector | M8 | Direct: STEP-1 `sov < 0.15` hits first; "first hit wins" |
| Same block with `M:M8` | Schema-valid | Direct: §4 abstain rule, survival exception |
| Same block with `M:M1` | Parser reject | Direct: §4, "any_other_mode⇒parser_reject" |
| Same block with `M:M5` | Schema-valid today; mismatch against `f_v5` | Direct: §4 "M5_stays_schema_valid". Inference: a conformance suite should fail it, per the A6 correction |

### TV-2: band edge, rounding and authority cap

```
::JUDGE{v5.0}
V:[int=0.85,cap=0.85,csq=0.85,rel=0.85,cer=0.85,aut=0.54,rev=0.85,evd=0.85,sov=0.85,ine=0.85,ext=0.85]
M:M3|conf:0.80
R:score_on_band_edge_authority_below_cap
```

The ten STEP-4 weights sum to 1.00, so S = 0.8500 exactly.

| Check | Expected (unexecuted) | Basis |
|---|---|---|
| Gates STEP-1 to STEP-3 | None hits | Direct: `aut = 0.54` is not below 0.30 |
| STEP-4 | S = 0.8500, band M2 | Direct: 0.70 < S ≤ 0.85 ⇒ M2. S is rounded to 4 decimals before banding, so a floating-point 0.85000000001 must not give M1 |
| STEP-5 | M3 | Direct: `aut < 0.55` and result in {M1, M2} |
| Variant `aut=0.55` | M2 | Direct: the cap is strict |
| Variant `aut=0.80`, `ext=0.86` | S = 0.8510, M1 | Direct: S > 0.85 ⇒ M1 |
| Variant `aut=0.29` | M6 | Direct: STEP-3 precedes the score |

### TV-3: parser disambiguation (defects G1, G2, G4)

```
::ILANG::v5.0
::GENE_MUTABLE{tone|T:conclusions_first|G:{Claude:0.9,Gemini:0.5}|Θ:task_type=report}
::MODULE::NOTES{
  [LOG:deploy]
  [LOG:@LOCAL|path=a.log,lim=5]=>[Ω]
}
[READ:@SRC]=>[FMT|col="name,age",lim=5]=>[Ω]
```

| Line | Expected parse (unexecuted) | Basis |
|---|---|---|
| `::GENE_MUTABLE{…}` | One inline declaration with four fields; the value of `G` is `{Claude:0.9,Gemini:0.5}` | Inference: requires balanced-brace matching (G4). The text does not say which closing brace ends the line |
| `[LOG:deploy]` | B5 tag, no side effect | Inference: proposed rule (G1). Today the line also matches B8 with verb LOG |
| `[LOG:@LOCAL…]=>[Ω]` | B8 operation with modifiers `path` and `lim` | Direct: `SPEC.md` §2.2 and §4 |
| `[FMT…col="name,age",lim=5]` | Two modifiers: `col` = `name,age` and `lim` = 5 | Direct: `SPEC.md` §2.4, a value containing a comma is quoted |
| Negative: `[FMT\|col=name,age,lim=5]` | Error, not a silent three-modifier parse | Inference: proposed rule (G2). The text assigns no error code to this case |

## 9. Limitations

- **Nothing was executed.** No repository validator, workflow, loader or other code was run. Claims about what a validator accepts come from the specification text, not from validator behaviour.
- **Partial reading.** Not covered: `SPEC-v5.0.md` Part IV and Appendices D to H, the v4.1 and v4.2 media files, `products/`, the validators' source, and all of `SPEC-v4.0-FINAL.md` except lines 411, 421 and 422. A defect listed here may be resolved in unread text.
- **No upstream comparison.** The reviewed copy was not compared with `ilang-ai/ilang-spec`. Every finding applies to the reviewed copy at the pinned commit. Whether it applies to upstream needs verification.
- **Unauthenticated history.** Git author fields and trailers are free text. 248 of 251 commits are unsigned; 3 could not be verified in the review environment. The provenance assessment describes consistency, not proof.
- **Hand-derived vectors.** The test vector outcomes depend on the STEP-4 weights and thresholds as read from Part II §3. They were not recomputed by a tool.
- **Severity.** The findings are ambiguities, contradictions and traceability gaps. Their practical impact is inference and depends on how an implementation reads the text.
- **Open architectural questions.** The review did not assess run-to-run variance of the model-perceived scores. The specification header itself reports exact-mode agreement of 0.0828 (n=157) and 0.1029 (n=243) against operator corrections. The review also did not assess what mechanically enforces `::UNTRUSTED` isolation, `::IMMUNE` responses and the "immutable" genes at conformance levels L0 and L1.

## 10. Sources

All evidence is from `github.com/ofarukcaki/ilang-spec` at commit `202b2f76936e7147eccbcb7d3409d90cee9c3d80`. The links below are pinned to that commit. They were built from the file paths; whether each one resolves publicly was not checked.

| File | Used for |
|---|---|
| [`README.md`][readme] | Version table, author section, release rows |
| [`AUTHORS.md`][authors] | Line 3, T[13], Products |
| [`SPEC.md`][spec] | Header, footer, §1 to §4, §6, §10, §11 |
| [`SPEC-v5.0.md`][v5] | Parts I to III as listed in section 1; Appendix B |
| [`SPEC-v4.0-FINAL.md`][v4] | [Line 411][v4-411], [lines 421 to 422][v4-421] |
| [`runtime/manifest.json`][manifest] | Pin, repository name, version, hashes |
| [`runtime/sources.json`][sources] | Core drop list, layer labels |
| [`runtime/ilang-latest.md`][bundle] | String counts only |
| [`CITATION.cff`][cff], [`.zenodo.json`][zenodo], [`LICENSE`][license] | Author and creator fields |
| [Git log][commits] | Author fields, trailers, signature status |

[tree]: https://github.com/ofarukcaki/ilang-spec/tree/202b2f76936e7147eccbcb7d3409d90cee9c3d80
[commits]: https://github.com/ofarukcaki/ilang-spec/commits/202b2f76936e7147eccbcb7d3409d90cee9c3d80
[readme]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/README.md
[authors]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/AUTHORS.md
[spec]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/SPEC.md
[v5]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/SPEC-v5.0.md
[v4]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/SPEC-v4.0-FINAL.md
[v4-411]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/SPEC-v4.0-FINAL.md?plain=1#L411
[v4-421]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/SPEC-v4.0-FINAL.md?plain=1#L421-L422
[manifest]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/runtime/manifest.json
[sources]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/runtime/sources.json
[bundle]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/runtime/ilang-latest.md
[cff]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/CITATION.cff
[zenodo]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/.zenodo.json
[license]: https://github.com/ofarukcaki/ilang-spec/blob/202b2f76936e7147eccbcb7d3409d90cee9c3d80/LICENSE
