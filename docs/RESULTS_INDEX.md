# Which run directory is which

Seven result roots sit beside each other on disk and **KCNA2 appears in sixteen of their run
directories**, under eight different `config_sha256` / `code_version` combinations. None of it
is wrong — each run is a faithful record of the configuration that produced it — but nothing
on disk said which one to read, and quoting a number from the wrong one is the single easiest
mistake to make in this project. This file exists so that cannot happen silently.

Result roots are gitignored and never committed (they reach 69 GB each), so a copy of this
file is dropped into each root as `_READ_THIS_FIRST.txt` where a person browsing will meet it.

## The rule

**Cite `results_v3/` and nothing else.** A run is comparable to another one only if both the
`config_sha256` and the `code_version` in its `RUN_ID` match, and `RUN_ID` carries both, so
comparability is decidable from the directory name alone.

| root | date | `config_sha256` / `code_version` | genes | size | status |
|---|---|---|---|---|---|
| **`results_v3/`** | 2026-10-25 | **`ff721543` / `ac7cce0f`** | **70** | 60 GB | **THE REPORTED BATCH. Cite this.** 68 ACMG SF v3.2 + KCNA2 + MEFV, one identity throughout. TSC1 was re-run 2026-10-29 under the same identity after a transient ClinVar checksum failure |
| `results_stageE/` | 2026-12-12 | `ff721543` / `d6989021` | 1 | 900 MB | **Not a replacement — read the warning below.** KCNA2 only, re-run to pick up the domain-annotation fix |
| `results_v2/` | 2026-09-14 | `42e59721` / `f459f3a2` | 69 | 57 GB | SUPERSEDED. Produced under the retired multi-objective footprint search, before `DECISION-RFP-CONTAINMENT-0001`. **Do not cite** |
| `results/` | 2026-09-10 | `4ec9d6a8` / `902e1b03` | 75 | 69 GB | SUPERSEDED. Pre-`DECISION-FOOTPRINT-DOMAIN-0001` footprint domain. **Do not cite** |
| `results_domainfix/` | 2026-09-12 | `a16f2a3a` / `a030eb55` | 3 | 2.6 GB | Development probe on a configuration that was never frozen. Not a result set |
| `results_pinned/` | 2026-09-01 | `4ec9d6a8` / `eac88f86` | 1 | 869 MB | A pinned-`RUN_ID` reproduction check, not an analysis |
| `results_rename_test/` | 2026-08-19 | `4ec9d6a8` / `ad8f32d6` | 1 | 1.7 GB | A directory-naming test, not an analysis |

Nothing here is deleted. The superseded roots are the provenance for every claim about what
changed between configurations, and `CODE_AVAILABILITY.md`'s superseded-runs table points at
them by digest.

## The one trap worth spelling out: two valid KCNA2 results

`results_v3/` and `results_stageE/` were produced from the **same cohort** — verified
identical, the same 38 P/LP and 12 B/LB residues at the same positions, over the same
499-residue universe — under the **same frozen configuration** `ff721543`. Only the code
version differs, by the domain-annotation fix, which touches Stage E alone and no number
upstream of it.

They nonetheless disagree:

| | `results_v3/` | `results_stageE/` |
|---|---:|---:|
| `r_hot` | **10.0 Å** | **9.5 Å** |
| significant centres | 50 | 46 |
| hotspot regions | 1 | **2** |
| `r_fp` | 10.0 Å | 9.0 Å |
| footprint residues | 143 | 117 |
| footprint components | 1 | **2** |
| median Jaccard | 0.958 | 0.957 |
| domains annotated | **0** | **15** |

**Why.** Seeds derive from `sha256(master_seed | run_id | context)` and `RUN_ID` contains a
timestamp, so two runs of the same code at different times draw different permutations. KCNA2
carries a MAJOR near-tie: 10.0 Å and 9.5 Å are separated by 0.0139 % in distance-to-utopia in
the first run and 0.314 % in the second, with the order reversed. The reproducibility
guarantee this pipeline offers is **"same `RUN_ID` → same result"**, not "same code → same
result".

**What to do with that.** `results_v3/` is the reported batch and its KCNA2 numbers are the
ones the manuscript uses. `results_stageE/` exists for one thing: the domain annotation, which
is independent of `r_hot` because it comes from UniProt feature coordinates. Taking the 15
domains from it while quoting `results_v3/`'s radius is therefore legitimate, and it is the
intended use. **Do not mix any other number across the two.**

The disagreement is not a defect to hide; it is the clearest evidence in the project for the
open near-tie item, and the batch report records it as such.

## Generated outputs inside `results_v3/`

Rebuilt by `tools/batch_report/` (see its README for the run order), never committed:

| file | what it is |
|---|---|
| `BATCH_DATA_ACMG_SF_v3.2_v3.tsv` | one row per gene, 35 columns |
| `BATCH_DATA_ACMG_SF_v3.2_v3_classified.tsv` | the same plus `regime`, `tier`, `caveat` and the three `b1_*` columns |
| `BATCH_REPORT_ACMG_SF_v3.2_v3.md` | the consolidated report — regime key, every gene with its caveat, the B1 section, the pipeline assessment |
| `SHELL_TIE_AUDIT_v3.tsv` / `.md` | shell sparsity and the `>` vs `>=` sensitivity of the E criterion |
| `b1_confound.json` | the B1 null-against-null measurement |
| `sweep_plateau.json` | the footprint growth curve over `[5, 25]` for every gene with centres, used to evaluate and reject three candidate radius rules |

`sweep_plateau.json` and `b1_confound.json` are measurements, not results: no reported number
depends on them, and they are kept because they are the evidence for decisions that were taken
and for alternatives that were rejected.
