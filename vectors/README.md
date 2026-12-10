# iLang review: conformance vector pack

**Status: executed remotely.** Public run: https://github.com/ofarukcaki/ilang-security-review/actions/runs/48657018240. Hand-derived expectations and static predictions are preserved separately from observed results in `vectors.json`; all static exit-code predictions matched. Expected negative exits are intentional.

## Pin

| Item | Value |
|---|---|
| Commit | `202b2f76936e7147eccbcb7d3409d90cee9c3d80` |
| Repository named by the content | `github.com/ilang-ai/ilang-spec` |
| Repository linked by the report | `github.com/ofarukcaki/ilang-spec` (verified fork of ilang-ai/ilang-spec through the GitHub API) |
| Upstream HEAD per the audit | `f77b9fa8a1e8946308c243410a7bdf0246e7b436`, release 5.2.3 |

The vectors bind to the pin only. The audit states that the supplied HEAD patch changes header lines of `SPEC-v5.0.md` only. The validators at HEAD were not supplied and were not reviewed.

## Files

`vectors.json` is the machine-readable index. Each case has `hand_derived_expected`, `correction`, `static_prediction` and `execution_status`.

| Path | Case | Origin |
|---|---|---|
| `tv1/tv1-m8.md` | TV-1.a | Block as printed in the report |
| `tv1/tv1-m1.md` | TV-1.b | Same block, M line changed to M1 |
| `tv1/tv1-m5.md` | TV-1.c | Same block, M line changed to M5 |
| `tv2/tv2-base.md` | TV-2.a | Block as printed in the report |
| `tv2/tv2-aut055.md` | TV-2.b | Variant aut=0.55 |
| `tv2/tv2-ext086.md` | TV-2.c | Variant aut=0.80, ext=0.86 |
| `tv2/tv2-aut029.md` | TV-2.d | Variant aut=0.29 |
| `tv3/tv3-document.md` | TV-3.a to TV-3.d | Document as printed in the report |
| `tv3/tv3-negative-unquoted-comma.md` | TV-3.e | Negative row, built by this pack |
| `tv3/tv3-aux-log-toplevel.md` | TV-3.f | Added by this pack, not in the report |

## What this pack constructed

The report gives no full block for some rows. This pack built them. They are not report text.

- TV-2 variants: the report gives only the changed dimensions and the expected mode. The M line holds the expected mode, conf is 0.80, and the R line is new. With this design, exit 0 from `--check` means that f_v5 equals the hand-derived mode.
- TV-1 variants keep the V and R lines of the report block. Only the mode changes.
- TV-3.e: the report gives one bracket group. This pack put it in the chain of line 7 of the TV-3 document, with the quotes removed.
- TV-3.f: a probe for defect G1. It puts `[LOG:deploy]` at top level, after one declaration. The report has no expected result for it.

## Corrections from the citation audit

The original claims stay in `hand_derived_expected`. The corrections are in `correction`. No expected mode in TV-1 or TV-2 changed. The audit marks TV1 and TV2 as verified.

| Item | Original claim (kept) | Correction | Audit id |
|---|---|---|---|
| Cascade | Report section 3: five-step cascade | The text has six labelled steps, STEP-0 to STEP-5. STEP-0 sends a parse failure to M5. TV-1 and TV-2 results do not change. | S3-CASCADE |
| TV-1.c | A conformance suite should fail the M5 block | This is a question for the maintainers: should schema validation reject M5 on a STEP-1 hit? M5 validity is a dated erratum (2026-09-14). Mode agreement is a separate metric (SPEC-v5.0.md lines 689, 722). | A6-FRAME |
| TV-3.b | `[LOG:deploy]` is a B5 tag; today it also matches B8 | Needs maintainer clarification. SPEC.md line 249: after the colon an operation takes an entity, BATC excepted, so the line is not a well-formed operation. SPEC-v5.0.md line 1369 limits MODULE bodies to B5 and B6. | G1-EXAMPLE |
| TV-3.c | The LOG chain in the module is a B8 operation; basis direct | Basis changed to needs maintainer clarification. Line 1369 lists B5 and B6 only for MODULE bodies. Line 1202 says operations in bodies are legal. | TV3-MODULE-B8 |
| TV-3.a | One inline declaration with four fields (inference) | Stays an inference. The report omitted line 1133 (braces embedded in content lines are content, brace_span only) and lines 1139 to 1140. | G4 |
| TV-3.e | Error, not a silent three-modifier parse (inference) | Stays an inference. The text assigns no error code to this case. | G2 |
| Repository | Links point to ofarukcaki/ilang-spec | GitHub API verification confirms the fork parent is ilang-ai/ilang-spec. | S2-ORIGIN |

## Static predictions that differ from the hand-derived results

These come from the validator source. They are not executed.

1. TV-3.e: the grammar validator skips a modifier piece that has no equals sign, as a continuation of the previous value. Prediction: no finding, exit 0. The tool reads col=name,age and lim=5. The hand-derived result is an error under a proposed rule.
2. TV-3.b and TV-3.f: the validator does not read a single bracket line inside a brace span. At top level it checks a line with a verb head as an operation. Prediction: no finding for line 4 of the TV-3 document; ERROR E300 on line 3 of the probe.
3. TV-3.a: the validator counts braces on the header line and does not split fields. The four-field result cannot be observed with this tool.
4. TV-1.c: `--check` exits 1 with MODE MISMATCH. The block still passes the schema. Both parts agree with the report row.

## Predicted exit codes

| Input | Exit |
|---|---|
| `tv1-m8.md`, all four TV-2 files, `tv3-document.md`, `tv3-negative-unquoted-comma.md` | 0 |
| `tv1-m1.md`, `tv1-m5.md`, `tv3-aux-log-toplevel.md` | 1 |
| Any command | 124 means the 120 second limit was reached |

## Run rules

- Run only from a workspace that holds `upstream/` at the pin, `report/` and `out/`.
- Use only `--selftest`, `--check FILE` and `--lint FILE`. Do not run `runtime/build.py`.
- Do not edit the input files. The judge validator reads every line that starts with `::JUDGE`, and a line shaped like `key:` after the R line fails the block.
- After a run, record the observed result next to the prediction. Do not overwrite `hand_derived_expected`.

## Observed run

- Public transcript and per-command results: `../verification/run-result.json`
- Judge selftests: 39/39 passed.
- Grammar selftests: 92/92 passed.
- All 13 static exit-code predictions matched, including intentional negative cases.
- No validator ran on the Mac; the run used a zero-permission GitHub-hosted runner with no secrets.
