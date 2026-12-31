---
name: ddd-osg-framework
description: >-
  Run, adapt, research, and validate any phase or step of the 8-phase, 46-step
  Data-Driven Development (DDD) Lifecycle using the Output Schema Graph (OSG)
  7-artifact pattern and dual Excel scorecard quality gates. Use when researching
  a DDD step topic, designing step parameters or an OSG template, building or
  validating OSG/output scorecards, running Prompts 1/2/3 independently, or
  organizing files into documents/ and final outputs/.
---

# DDD OSG Analysis, Research & Validation Framework

Use this skill to apply the **Requirement Analysis OSG package** pattern consistently across all **8 phases and 46 steps** of the DDD Lifecycle (**8 Phases**: `01 Discover`–`08 Release`; **46 Steps** inside them).

## 1. The Universal 7-Artifact Pattern (Per Step)

Every step uses the same 7+1 artifact structure:

| # | Artifact | Role | Reused or New Per Project |
| :-: | :--- | :--- | :--- |
| 0 | `0 Student guide.docx` | Method manual: parameters, sub-parameters, value rules, cross-table links (`R1–Rn`) | Reusable per step |
| 1 | `1 Output schema graph (OSG).docx` | Empty master template: visual graph + filling rules + empty tables (Sections 1–9) | Reusable per step |
| 2 | `2 OSG scorecard.xlsx` | Validates the **empty OSG template** before filling (`Result`, `Checks`, `Counts`) | Scored per OSG version |
| 3 | `3 Prompt 1 - score the OSG.docx` | Strict independent reviewer prompt for the empty OSG (Parts A–D) | Reusable per step |
| 4 | `4 Prompt 2 - fill the OSG.docx` | Analyst prompt that fills the OSG from **only** the step's source inputs | Reusable per step |
| 5 | `5 <Step> - <Project> vX.Y.docx` | The filled **Output Document** (the deliverable passed to downstream steps) | New per project |
| 6 | `6 Output document scorecard.xlsx` | Validates the **filled Output Document** against the source (`Result`, `Checks`, `Counts`) | Scored per output version |
| 7 | `7 Prompt 3 - score the output document.docx` | Strict independent reviewer prompt (run on a **different model** from Prompt 2) | Reusable per step |

> **Core rule:** The Graph and Template in item `1` hold the exact same structure in two forms. Never change tables without updating the graph (if the graph is a static PNG, flag it to the user instead of silently diverging).

## 2. Folder Standard Inside Every Step Folder

Each step folder (`<phase>/<step number> <step name>/`) has exactly two subfolders:

- **`documents/`** — Working & intermediate files generated during processing:
  - Input copies/pointers, topic research notes, competitor/standard notes
  - `0 Student guide.docx`, `3 Prompt 1`, `4 Prompt 2`, `7 Prompt 3`
  - Isolated run logs (`prompt1_run*.md`, `trial_1.md`, `trial_2.md`, `trial_3.md`, `prompt3_round*.md`)
  - Draft output versions (`v1.0.md`, `v1.0.docx`, `v1.1.md`), earlier scorecard rounds (`- Round 1.xlsx`)
  - `REVIEW.md` (manual action guide, question sheets, `INFERRED`/`CONFLICTING`/`NOT STATED` review lists)
- **`final outputs/`** — **Only the 4 frozen, validated final documents** after all prompts and checks pass:
  1. `1 Output schema graph (OSG) - final.docx` *(validated template version used)*
  2. `2 OSG scorecard - final.xlsx` *(completed, Excel-recalculated, `Green`)*
  3. `5 <Step Name> - <Project> vX.Y.docx` *(frozen Output Document, `Reviewed by` signed off)*
  4. `6 Output document scorecard - final.xlsx` *(completed, Excel-recalculated, `Green`)*

## 3. End-to-End Execution & Research Workflow

1. **Research the phase topic (before designing the OSG):**
   - Identify **downstream consumers** (which later DDD steps read this phase's output?).
   - Extract **source inputs** strictly from approved upstream frozen deliverables (e.g., Step 1 reads raw brief; Steps 2–6 read Step 1's frozen output; Step 7+ read Steps 1–6).
   - Benchmark domain standards / ≥ 3 competitors / applicable regulations where the phase requires external grounding — record citations and dates, never invent facts.
2. **Design the phase OSG (Parameters -> Sub-parameters -> Tables -> Graph):**
   - Split content into **2 clear groups** (mirroring `Functional` vs `Non-functional`).
   - Choose **parameters** (main topics) and **atomic sub-parameters** (one fact per sub-parameter).
   - Define **controlled value types** for every sub-parameter: fixed enum list, number + unit, or concise single-line format. Mark optional ones explicitly ("If it applies").
   - Turn multi-instance parameters into row-per-item tables (e.g., modules, entities, rules) and single-target parameters into row-per-sub-parameter tables (e.g., NFRs).
   - Add auditability columns to every table: `ID`, `Status` (`STATED`/`INFERRED`/`CONFLICTING`), `Source`, `Note`.
   - Define **cross-table links** (`R1–Rn`) and **standard sections**: `1 Document details`, `2 Counts (Q1–Qn)`, `3–4 Core groups`, `5 Links`, `6 Gaps to close`, `7 Text left out`, `8 Glossary`, `9 Version history`.
3. **Validate the empty OSG (`Prompt 1` + 3 Trial Runs):**
   - Run **Prompt 1** in a fresh isolated session (attaching `1 Empty OSG`, `2 OSG scorecard`, `Source input`).
   - Run **Prompt 2** **3 separate times** in isolated sessions (`trial_1`, `trial_2`, `trial_3`) to test schema stability (`3.1`) and repeatability (`5.2`).
   - Paste Part A at `Checks!I2`, Part B at `Counts!D2`, then fill Trial Run checks (never paste *after* manual checks, as pasting clears them).
   - Recalculate via Excel COM (`CalculateFullRebuild`). Fix on a versioned copy if any LLM/trial check fails (max 3 rounds).
4. **Generate the final Output Document (`Prompt 2`):**
   - Run **Prompt 2** in a fresh isolated session using the validated OSG + approved source input.
   - If truncated (`CONTINUE FROM SECTION n`), reply `"Continue"` in that exact session and join cleanly.
   - Label `PROVISIONAL` if OSG human/token/time checks are still pending. Keep `Reviewed by` as `NOT REVIEWED`.
5. **Validate the Output Document (`Prompt 3`, different model):**
   - Run **Prompt 3** in a **fresh isolated session on a different model** than Prompt 2.
   - Paste Part A at `Checks!I2` and Part B at `Counts!C2` in a copy of `6 Output document scorecard.xlsx`.
   - Fix using Parts C & D, bump version in Section 9, and rescore in a new session (max 3 rounds).
6. **Human checks & Freeze:**
   - Complete `People` checks using ready-to-use question sheets in `documents/REVIEW.md`.
   - Once **both scorecards = `Green`** and the reviewer signs off `Reviewed by`, copy the 4 frozen files into `final outputs/`.

## 4. Scorecard Design & Validation Rules

### Scoring Formulas (Never Alter Formulas, Targets, or Weights)
- **Check score:** `MIN(100, (Met / Out_of) / Target * 100)`
- **Parameter score:** average of check scores inside that parameter
- **Total score:** weighted sum of parameter scores (weights must sum to `100`)
- **Decision rule:**
  - `Not ready`: any check still unscored (`Not scored` / `Check numbers`)
  - `Red`: total `< 75`
  - `Amber`: total `75–89.9`, **OR** total `>= 90` with **any** `Must-pass = Yes` check below target
  - `Green`: total `>= 90` **and** `0` must-pass checks below target

### Reference Weights & Must-Pass Checks
- **OSG Scorecard (`2`, 18 checks, 22 structural counts `G1–G22`):**
  - Completeness (`25`), Effectiveness (`20`), Simplicity (`15`), Implementation ease (`15`), Efficiency (`15`), Quantitative (`10`)
  - Must-pass (`6`): `1.1`, `1.2`, `3.1`, `4.1`, `5.1`, `6.3`
- **Output Document Scorecard (`6`, 26 checks, 23 counts `Q1–Q23` + 3 sum tests `T1–T3`):**
  - Completeness (`20`), Efficiency (`15`), Effectiveness (`15`), Testability (`15`), Simplicity (`10`), Implementation ease (`10`), Maintainability (`10`), Quantitative (`5`)
  - Must-pass (`7`): `1.1`, `1.2`, `4.1`, `5.1`, `6.1`, `7.1`, `8.2`

### Non-Negotiable Honesty & Independence Rules
- Never run Prompt 1, 2, or 3 with prior conversation history; never let Prompt 2 grade itself.
- Run Prompt 3 on a **different model** from Prompt 2.
- Never edit a reviewer's numbers or evidence.
- Never fill `People` checks (leave `Met` & `Out of` empty, write `NEEDS PEOPLE`).
- Never fabricate token counts, runtime minutes, budgets, or time limits; leave open if unmeasured or unset.
- Always recalculate `.xlsx` workbooks with Excel/LibreOffice and report the exact cached result.
- On every scorecard `Result` sheet, preserve the `Item` labels in `B7:B10` and write metadata ONLY into the blue `Value` cells `C7:C10` (`C7` = short scorecard version `1.01`/`1.02`/`1.03`, `C8` = `Y. Revanth Kumar`, `C9` = actual date `YYYY-MM-DD`, `C10` = actual integer run count used to obtain that score).

## 5. Additional Resources
- For adapting the OSG parameters, links, and tests to **all 8 DDD Phases & 46 Steps**, read [PHASE_ADAPTATION.md](PHASE_ADAPTATION.md).
