# Stage 1 · Phase 3 (Feature Discovery) — Prompt 1 Independent OSG Review

Files read (exclusively, read-only): `3 Prompt 1 - score the OSG.docx`, `1 Output schema graph (OSG).docx`, `2 OSG scorecard.xlsx`, `Talentra-Database-Design-Hackathon-Docket.pdf`, and `competitor_research_notes.md`. No files were modified. No score, colour, or decision is stated here; the scorecard calculates them.

## Part A

```text
10	10	All met
34	43	9/43 failed: competitor benchmark, integration boundaries, legacy sync, gig trade-off, RG1/2/6/7/8, extrapolation model, partitioning (no sub-parameters).
60	60	All met
		NEEDS PEOPLE
		NEEDS PEOPLE
54	60	Overlap: N2.6/N3.4 (audit records), N5.6/F4.3 (usage/user limits), N5.5/F2.5 (tenant admin rights vs role permissions).
		NEEDS TRIAL RUN
22	60	38 free-prose: F1.1–1.4,1.6; F2.1–2.2,2.4,2.6; F3.1–3.6; F4.1,4.3–4.6; F5.1–5.2,5.4; N2.1–2.6; N3.4–3.5; N4.3,4.5–4.6; N5.2,5.4–5.6.
60	60	All met
18	18	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
8	12	4/12 unanswered: Q9 Naukri/Monster/LinkedIn parity; Q10 gig shared-vs-separate trade-offs; Q11 integration boundary contracts; Q12 user-journey pain points, priority rationale.
		NEEDS TRIAL RUN
56	60	N4.1, N4.2, N4.4, N4.6 are UI-layer sub-parameters; UI is out of scope, unused by Steps 5–6 or Stage 2 DB model.
10	10	All met
9	10	N5.6 says "limits on users, storage or usage" without asking for a number or unit.
```

## Part B

```text
9
10
5
5
60
30
30
6
6
6
6
6
6
6
6
6
6
48
12
13
18
23
```

*(Note on independent recount from OSG pages 1–9: G18 = 25 functional + 23 non-functional always-required; G19 = 5 functional [`F1.2, F2.6, F3.4, F4.6, F5.4`] + 7 non-functional [`N2.3, N4.5, N5.2–N5.6`] conditional; G20 = 6 functional [`F1.5, F2.3, F2.5, F5.3, F5.5, F5.6`] + 7 non-functional [`N3.1, N3.2, N3.3, N4.1, N4.2, N5.1, N5.3`] fixed-list; G21 = 13 tables in Section 3 + 5 tables in Section 4; G22 = Q1–Q23.)*

## Part C

### 1. Check 1.2 Docket requirement sentences that fit nowhere (9 of 43 sampled; Docket only)

Full 43-sentence audit summary from `Talentra-Database-Design-Hackathon-Docket.pdf`:
- **Fit (34):**
  - p.2 Overview/Scope (3): actor serving list (`F2.1/F2.2`); transactional + analytics at 10M profiles (`F1.1`, `N1.1/N1.3`); out-of-scope UI/live integrations/10M laptop load/ETL (`F1.5` Won't).
  - p.2 Job Categories (4): gig/project work (`F1.2/F1.3`); general & professional staffing (`F1.2/F1.3/F5.1`); permanent/apprentice/campus/managed remote (`F1.2/F1.3/F5.1`); consultant marketplace (`F1.1/F1.3/F2.2`).
  - p.2 Gig Rules (5): gig window + fixed/rate price (`F5.1/F5.2/F4.3–4.5`); one-way bidding + accept/reject (`F3.1–3.6/F4.3–4.5`); separate gig profile/availability/rates (`F5.1/F5.2`); favourite/blacklisted gig workers (`F1.3/F5.1`); external fulfilment handoff reference & status reconciliation (`F3.3/F5.1/F5.5`); plus requesters rating completed gigs (`F1.3/F1.4/F5.1`) = **6** gig rules fit.
  - p.2 Core Workflows (9): candidate reg/login/profile/resume/self-assessment; job search/apply/tracking; employer/client reg/verification/posting; job questionnaires; sourcing/bulk outreach; consultant sourcing request accept/decline; blocking users/companies; wallet recharge & credit consumption; notifications/job alerts & support tickets/FAQs (`F1.3/F3.1–3.4/F4.3–4.5/F5.1/F5.3–5.4/N4.5`).
  - p.2 Actors & Rules (7): 9 actors (`F2.2/F2.4`); recruiter own-company only (`F4.3–4.5/F2.5`); consultant-open jobs only (`F4.3–4.5`); candidate block invisibility (`F4.3–4.5`); no recruiter candidate registration (`F4.3–4.5`); audit trail for sensitive actions (`N3.4/N2.6`); out-of-scope employer sub-roles (`F1.5` Won't).
  - p.3 Domains (1): Tier 1 mandatory / Tier 2 expected domains (`F1.5/F5.1`).
  - p.4 RG9/RG10 (2): concurrent active-session <= licence limit, audited excess & revocation (`F4.3–4.5/N3.4/F5.1`); append-only ledgers/download-view history & non-overlapping subscriptions (`F4.3–4.5`).
  - p.5 Sizing (1): laptop 1M/100k/5M and full-scale 10M/1M/100M record counts (`N1.3`).
  - p.6 Modules (1): 11 modules across common/individual/stretch scope (`F1.1`).
  - *(Verify count: 3 + 4 + 6 + 9 + 7 + 1 + 2 + 1 + 1 = 34.)*

- **Fit nowhere (9):**
  1. **p.2 — Gig earnings integration boundary:** *"Earnings figures (estimated, total, and projected) are sourced from the external fulfilment system and must be modelled as an integration boundary."* (`F5.5` only tags `External system`; no sub-parameter captures boundary ownership, reconciliation contract, or stored-vs-referenced semantics.)
  2. **p.2 — Gig architecture trade-off decision:** *"Your design must decide whether gigs share the core job and application model with other job types, or sit in a separate subsystem. You must justify the decision, including the trade-offs for reporting, integrity, and future change."* (No architecture-decision / options-and-trade-offs table or sub-parameter exists.)
  3. **p.3 — Competitive coverage benchmark:** *"Participants must compare their data coverage against at least three competitor job platforms: Naukri, Monster, and LinkedIn. For each one, list the data elements the platform is known to capture on candidate and employer profiles, and show where your own design matches, exceeds, or falls short."* (No competitor benchmark table, platform column, or parity enum exists.)
  4. **p.4 — RG1, RG2, RG8 naming & physical object standards:** `snake_case`, singular table names, PK `id`, FK `referenced_table_id`, reserved-word checks across PostgreSQL/MySQL, `idx_table_column`/`uq_table_column`, and analytical prefixes for views/materialised views/partitions. (`F5.1/F5.2` hold names only, not DDL naming/reserved-word standards.)
  5. **p.4 — RG6 column-level sensitivity & protection method:** *"Every column is tagged with one of [Public, Internal, Personal, Sensitive]... Sensitive... Requires encryption, tokenisation, or masking."* (`F5.6` classifies at the *entity* level only, and `N3.3` only allows `In transit / At rest / Both` with no tokenisation or masking option.)
  6. **p.4 — RG7 encoding, keyed UI translations & fallback:** *"All text is stored in UTF-8 end to end. UI strings are stored by key in a translation table with one row per key and language, and fallback to the default language is defined... User-entered content... stored once in the language it was entered."* (`N4.3` only lists supported screen languages.)
  7. **p.5 — Section 6 integration boundary contract & legacy sync rules:** Nine external boundaries each require data ownership, stored-vs-referenced split, failure behaviour, idempotency, and audit; legacy systems additionally require per-field sync direction and conflict-resolution rules. (No integration-boundary sub-parameters exist.)
  8. **p.5 — Performance extrapolation model:** *"measure at laptop scale, then project to full scale using a stated model (for example, index size growth, buffer cache hit ratio change, and query plan changes at larger row counts). The projection must identify which query will degrade first and why."* (`N1.3` holds counts, not extrapolation method or first-query-to-degrade.)
  9. **p.11 — B73 physical partitioning strategy:** *"the partitioning strategy for the application and notification tables."* (No partitioning or physical storage sub-parameter exists in `F5` or `N1`.)

*(Note: Docket p.4 RG4 `created_at/created_by/updated_at/updated_by` and soft-vs-hard delete classification per entity also lack a dedicated `F5` field and are only awkwardly expressible as global `BR-xx` policies.)*

### 2. Phase 3 Feature Discovery & Competitor Benchmark elements that fit nowhere (from `competitor_research_notes.md`; separate from Check 1.2)
- **Competitor parity matrix:** no fields for platform (`Naukri`, `Monster`, `LinkedIn`), competitor capability/data element, parity status (`Matches / Exceeds / Falls short`), or external retrieval provenance (`source URL + date`). Worse, OSG Filling Rule 1 (*"Use only the requirement document. Add nothing from outside it"*) directly conflicts with inserting findings from `competitor_research_notes.md` into Sections 3–5.
- **Differentiation / discovery classification:** no tag for *Core / Parity / Differentiator / Competitor Gap* (only `MoSCoW` on `FR-xx`).
- **Benchmark elements absent or partial in Talentra Docket:** peer endorsements & written recommendations (LinkedIn); structured IT skill version / years used / last used (Naukri); explicit notice period & expected salary preference fields (Naukri/Monster); company culture / Life tab & employee advocacy (LinkedIn); confidential / anonymous resume mode (Monster); veteran status / diversity filters (Monster).
- **User journey & UX discovery fields:** no journey stage, actor pain point, touchpoint, drop-off, or discovery-evidence structure beyond linear workflow steps (`WF-xx.y`).
- **Internal Docket tension / structural fields:** no dedicated field to rank primary-revenue categories (Gig) vs. secondary workflows, reconcile Core Workflows vs. Tier 2 placement (e.g., Support tickets/FAQs, blocking lists), track Phase 2/3/4/5 module-ownership mismatches, or track dangling references to missing Sections 8, 10, and 12 (outside free-text `Section 6`).

### 3. Check 5.1 Reviewer Questions (12 listed; 8 answered, 4 unanswered)

**Answered by a filled OSG (8):**
- **Q1.** Which modules, sub-modules, and features cover all 8 job categories and 11 delivery-plan modules? *(Section 3.1 `MOD/SUB/FEA`, Section 2 `Q1–Q3`.)*
- **Q2.** Which features/workflows are Must, Should, Could, or Won't (Tier 1/2/3 and out-of-scope UI/ETL/sub-roles)? *(Section 3.1 `FR-xx` `F1.5` + Section 3.3 `WF`; priority rolls up from FR to Feature.)*
- **Q3.** Which of the 9 roles can View, Create, Edit, Approve, or Delete each feature? *(Section 3.2 `ROL` + `Permissions` `F2.5`.)*
- **Q4.** What are the triggers, ordered steps, decision branches, exceptions, and end states for core workflows (gig one-way bidding, consultant sourcing, candidate blocking)? *(Section 3.3 `WF` + `Steps` `F3.1–F3.6`.)*
- **Q5.** Which business rules enforce access restrictions (recruiter own-company, consultant-open jobs, candidate block invisibility, no recruiter candidate registration) and append-only/non-overlap rules? *(Section 3.4 `BR-xx` `F4.3–F4.6` + Section 5 Links.)*
- **Q6.** Which entities, key attributes, pipeline stages, relationships, data sources, and sensitivity tags support each feature? *(Section 3.5 `ENT` + `Relationships` `F5.1–F5.6` + Section 5 Links.)*
- **Q7.** What values are missing, dangling, or conflicting in the Docket (missing Sections 8/10/12; ownership mismatches; Core Workflows vs. Tier 2)? *(`Status = NOT STATED / CONFLICTING` + Section 6 `Gaps to close`.)*
- **Q8.** Which NFR targets are stated vs. missing for scale, latency, availability, security, audit, and multi-tenancy? *(Section 4.1–4.5 + Section 6.)*

**Unanswered by a filled OSG (4):**
- **Q9.** *How does Talentra's data and feature coverage compare against Naukri, Monster, and LinkedIn (matches, exceeds, falls short)?* — No comparison matrix, parity field, or allowed external-source slot; Rule 1 excludes outside notes.
- **Q10.** *Should gig requests/applications share the core job model or sit in a separate subsystem, and what are the reporting, integrity, and future-change trade-offs?* — No architecture-decision / trade-off structure exists in Sections 1–9.
- **Q11.** *For each of the 9 external integration boundaries, what are data ownership, stored-vs-referenced split, failure behaviour, idempotency, legacy per-field sync direction, and conflict rules?* — `F5.5` only labels an entity `External system`; no boundary contract fields exist.
- **Q12.** *What are each actor's user-journey pain points/touchpoints, and what structured priority rationale reconciles Gig revenue primacy and Core Workflows placed in Tier 2?* — OSG stores linear `WF` steps and an unstructured `Note`, not journey friction/touchpoints or structured prioritisation scoring.

## Part D — Top 5 Phase 3 Filling Instructions (OSG & Scorecards Stay Unchanged)

1. **Preserve Rule 1 provenance when handling competitor research and Docket conflicts.** Do not silently mix `competitor_research_notes.md` findings into Docket `STATED` rows. Cite competitor benchmark evidence in a separate Phase 3 annex/companion note (or clearly tagged `INFERRED` / `Note` lines referencing `competitor_research_notes.md (2026-12-31)` without inflating `Q1–Q23` counts), and log missing Sections 8, 10, 12, Phase 2/3/4/5 ownership mismatches, and Core-Workflow-vs-Tier-2 clashes as `CONFLICTING` rows in Section 6.
2. **Enforce disambiguation rules for the 3 overlapping pairs (Check 2.3).**
   - `N2.6` vs. `N3.4`: use `N2.6` for auditor reports/retention evidence; use `N3.4` for operational logged actions and append-only event capture.
   - `N5.6` vs. `F4.3`: use `N5.6` (with explicit numbers and units) only for per-tenant/account quotas when `N5.1 = Yes`; use `F4.3–F4.6` for global licence/device/business limits.
   - `N5.5` vs. `F2.5`: keep Account Admin feature CRUD in `F2.5 Permissions` and cross-reference `ROL-xx` from `N5.5` instead of duplicating permission lists.
3. **Apply consistent structured formats inside free-prose brackets (Check 3.2) and `N5.6` (Check 6.2).** Write `FR-xx` as *"The system shall [verb+object]"*; `F1.6` as boolean/Given-When-Then criteria; `F3.4` as `IF [cond] -> [path A]; ELSE -> [path B]`; `F5.4` as `Stage1 -> Stage2 -> ...`; `N2.4` as `[n months/years; then Delete|Anonymise|Archive]`; `N5.6` with explicit numbers and units; and record Docket B70's `p50/p95/p99` expectation in `N1.5 Note` (alongside max wait). Mark `N4.1, N4.2, N4.4, N4.6` `NOT STATED` / `NOT APPLICABLE` (UI out of scope) rather than inventing UI targets.
4. **Capture the 9 unmatched Docket requirements without dropping them.** Route `RG1/RG2/RG8` naming & B73 partitioning to `BR-xx` / `Section 7` cross-references; annotate column-level `RG6` classes in `F5.2` (rolling the strictest class into `F5.6`); record `RG7` UTF-8/translation keys/fallback in `N4.3 Note` + `BR-xx`; store the 9 Section 6 boundary contracts and legacy sync rules across `ENT Note` + `BR-xx` + `WF`; document the gig shared-vs-separate trade-off in `MOD/BRQ Note` (and `GAP-xx` until resolved); and enter laptop (`1M/100k/5M`) vs. full-scale (`10M/1M/100M`) rows in `N1.3` while noting the extrapolation-model deliverable in `Note`/`GAP`.
5. **Tighten Section 5 traceability and governance before freezing Phase 3 outputs.** Map every `FEA-xx` to at least one `BRQ-xx`, `BR-xx`, and `ENT-xx` (every `NONE` requires a `GAP-xx`). Align `FR-xx` MoSCoW consistently (Tier 1 = `Must`, Tier 2 = `Should`, Tier 3 = `Could`, out-of-scope UI/ETL/sub-roles = `Won't`, flagging conflicts), compute Section 2 `Q1–Q23` last from finished tables, keep Section 1 `Reviewed by` as `NOT REVIEWED`, and leave `People` and `Trial run` checks blank until actually run.