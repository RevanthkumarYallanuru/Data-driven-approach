# Project Directive — Talentra DDD Lifecycle

## Single Source of Truth
- **Primary requirements & scope source:** `resurces/Talentra-Database-Design-Hackathon-Docket.pdf` (read-only; never edit).
- **Methodology reference:** `resurces/Talencia Global - Data-Driven Development Lifecycle - Detailed Playbook.pdf` (read-only; never edit).
- Every stage and phase in this project must derive its requirements, rules, actors, modules, integration boundaries, sizing targets, and deliverables strictly from the Talentra Hackathon Docket (plus approved upstream frozen outputs in `final outputs/`).
- Do not invent external laws, SLAs, targets, or features not present in the docket. Mark missing values `NOT STATED` (with a row in Section 6 `Gaps to close`) and flag internal docket conflicts as `CONFLICTING` (e.g., missing Sections 8, 10, 12; Phase 2/3/4/5 ownership mismatches; Core Workflows vs. Tier 2 priority conflicts).

## Folder Structure & Deliverable Standard
- Follow the 8-stage, 46-phase hierarchy already created (`01 Discover/` through `08 Release/`).
- Inside every phase folder:
  - `documents/` — working files, research notes, prompts (`0, 3, 4, 7`), run logs (`trial_1/2/3`, `prompt1`, `prompt3`), drafts, intermediate scorecards, and `REVIEW.md`.
  - `final outputs/` — the **4 frozen, validated final documents**:
    1. `1 Output schema graph (OSG) - final.docx`
    2. `2 OSG scorecard - final.xlsx`
    3. `5 <Phase Name> - Talentra vX.Y.docx`
    4. `6 Output document scorecard - final.xlsx`

## Quality Gates & Skill
- Use the workspace skill `.agents/skills/ddd-osg-framework/SKILL.md` for researching, designing OSG packages, preparing/recalculating scorecards, running isolated Prompt 1/2/3 sessions (Prompt 3 on a different model), and validating deliverables.
- Never alter scorecard formulas, targets, or weights. Leave `People` checks empty (`NEEDS PEOPLE`), keep `Reviewed by` as `NOT REVIEWED`, and recalculate `.xlsx` scorecards via Excel before reporting results.
