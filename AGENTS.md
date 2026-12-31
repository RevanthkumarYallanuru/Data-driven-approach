# Project Directive — Talentra DDD Lifecycle

## Single Source of Truth
- **Primary requirements & scope source:** `resurces/Talentra-Database-Design-Hackathon-Docket.pdf` (read-only; never edit).
- **Methodology reference:** `resurces/Talencia Global - Data-Driven Development Lifecycle - Detailed Playbook.pdf` (read-only; never edit).
- Every phase and step in this project must derive its requirements, rules, actors, modules, integration boundaries, sizing targets, and deliverables strictly from the Talentra Hackathon Docket (plus approved upstream frozen outputs in `final outputs/`).
- Do not invent external laws, SLAs, targets, or features not present in the docket. Mark missing values `NOT STATED` (with a row in Section 6 `Gaps to close`) and flag internal docket conflicts as `CONFLICTING` (e.g., missing Sections 8, 10, 12; Phase 2/3/4/5 ownership mismatches; Core Workflows vs. Tier 2 priority conflicts).

## Folder Structure & Deliverable Standard
- Follow the **8-phase, 46-step** hierarchy already created (**8 Phases**: `01 Discover/` through `08 Release/`; **46 Steps** inside them: `01 Requirement Analysis Docket/` through `46 Observe and Learn/`).
- Inside every step folder:
  - `documents/` — working files, research notes, prompts (`0, 3, 4, 7`), run logs (`trial_1/2/3`, `prompt1`, `prompt3`), drafts, intermediate scorecards, and `REVIEW.md`.
  - `final outputs/` — the **4 frozen, validated final documents**:
    1. `1 Output schema graph (OSG) - final.docx`
    2. `2 OSG scorecard - final.xlsx`
    3. `5 <Step Name> - Talentra vX.Y.docx`
    4. `6 Output document scorecard - final.xlsx`

## Quality Gates & Skill
- Use the workspace skill `.agents/skills/ddd-osg-framework/SKILL.md` for researching, designing OSG packages, preparing/recalculating scorecards, running isolated Prompt 1/2/3 sessions (Prompt 3 on a different model), and validating deliverables.
- Never alter scorecard formulas, targets, or weights. Leave `People` checks empty (`NEEDS PEOPLE`), keep `Reviewed by` as `NOT REVIEWED`, and recalculate `.xlsx` scorecards via Excel before reporting results.
- On every scorecard `Result` tab, NEVER overwrite the `Item` labels in `B7:B10` (`OSG version` / `Document version`, `Scored by`, `Date scored`, `Run number`). Always write metadata into the blue `Value` cells **`C7:C10`**: `C7` = short scorecard version (`1.01`, `1.02`, `1.03`, etc.), `C8` = `Y. Revanth Kumar`, `C9` = actual date (`YYYY-MM-DD`), `C10` = actual integer run count (number of prompt runs executed to reach that score, e.g. `3` for 3-trial OSG, `1`/`2`/`3`/`4` for output rounds).
