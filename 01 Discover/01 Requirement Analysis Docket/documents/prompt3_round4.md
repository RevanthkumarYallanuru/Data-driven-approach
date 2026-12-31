### Phase 1 Prompt 3 Round 4 Review — Talentra v1.3

All three attached files were read completely (`5 Requirement Analysis Docket - Talentra v1.3.docx`, `6 Output document scorecard.xlsx`, `Talentra-Database-Design-Hackathon-Docket.pdf`). No files were modified.

**Part A** (23 tab-separated lines: `Met`, `Out of`, `Evidence` for checks `1.1` to `7.4`):

```text
2715	2715	All met
168	171	Missing: p.4 RG2 general check-constraint rule; p.5 optional cloud-credit 10M run; p.11 B60 duplicate-profile seeding detail.
29	29	All met
		NEEDS PEOPLE
16	35	FR-03, FR-06, FR-07, FR-08, FR-10, FR-11, FR-13, FR-15, FR-16, FR-18 (+9 more bundled FRs)
60	62	UX (11 uses in NFR-UX IDs/text) missing from Sec 8; NFR also undefined standalone.
		NEEDS PEOPLE
35	35	All met
2	5	Missing: F5.3 ENT-22 links, NFR/SLA targets (GAP-19..34, 41, 47), Sec 6/8/10/12 (GAP-12..15, 18); step 2-6 list not attached.
43	50	Missing companion source citations: FEA-29, FR-20, FR-25, ACT-07, ENT-01, ENT-16, ENT-21.
240	242	FEA-06, FR-06 (shortlist tracking overlaps FEA-22, FR-22).
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
48	50	ENT-35 (Sensitive not listed in RG6 for wallet ledger), NFR-MT-06 (labels licence limits Tenant limits though tenancy inferred).
6	6	All met
49	54	Unlogged: system errors (p.3 vs p.6), questionnaires (p.2/6 vs p.3), shortlists (MOD-02/03/08), RG8 view/MV/partition pattern, B75/B77 vs RG6.
33	35	FR-06 (vague referral AC), FR-26 (four preference types untested in AC).
1	10	NFR-SCA-01, NFR-SCA-02, NFR-SCA-04, NFR-SCA-05, NFR-SCA-06, NFR-CMP-04, NFR-SEC-06, NFR-UX-04, NFR-MT-06 (no number/unit).
52	58	WF-03, WF-04, WF-07, WF-08, WF-09, WF-10 (no true exception stated).
242	242	All met
242	242	All met
4	4	All met
		NEEDS TRIAL RUN
```

*(Notes on Part A scope: `1.1` counts all 2,715 data cells across Tables 1–22 in Sections 1–5; `2.2` checks all 35 FR rows; `4.1` and `5.1` check 50 evenly spaced items across all 15 counted-item tables — `MOD-01, 06, 11`; `FEA-05, 10, 15, 20, 24, 29`; `FR-05, 10, 15, 20, 25, 30, 35`; `STK-05`; `ACT-02, 07, 11, 16`; `ROL-01, 06`; `WF-01, 06, 11`; `BRQ-05`; `BR-04, 09, 14, 19, 23, 28, 33, 38, 43`; `ENT-01, 06, 11, 16, 21, 26, 31, 35, 40, 45, 50`; `NFR-SEC-01`, `NFR-UX-03`, `NFR-MT-06`; `5.3` counts 49 source-gap/conflict rows in `GAP-01..51` [excluding internal `GAP-35` and inferred `GAP-45`] plus 5 unlogged source gaps/conflicts; `6.2` counts all 10 measurable NFR sub-parameters; `6.3` counts 47 BRs + 11 WFs.)*

**Part B** (23 tab-separated lines: `Stated`, `Recounted` for `Q1` to `Q23`):

```text
11	11
0	0
29	29
35	35
8	8
20	20
10	10
11	11
6	6
47	47
50	50
15	15
1	1
3	3
5	5
2	2
4	4
0	0
242	242
197	197
16	16
29	29
51	51
```

*(Note: Literal row counts in v1.3 match all 23 stated figures; `MOD-08` and `FR-06` are currently tagged `STATED` despite documenting conflicts in their Notes — see Part C. Also note `T2` row count matches `v1.3` Version History arithmetic and zero `BR-48`/`BR-49` stale links remain outside merge notes.)*

**Part C** (Remaining wrong / inconsistent items):

| ID / Location | Field | Issue | Source reference |
|---|---|---|---|
| `MOD-08` | Status | Tagged `STATED`, yet Note cites `GAP-51` (consultant openness dual ownership vs `MOD-03`) and `"Assigned member"` vs `"Member B"`. Should be `CONFLICTING`. | p.3 (Sec 4 Tier 1), p.6 (Sec 7), p.9 (Phase 3) |
| `FR-06` | Status, AC, Atomicity | Tagged `STATED` while parent `FEA-06` is `CONFLICTING` and Note cites `GAP-43` (referral split). AC `"linked to the platform"` is vague/untestable. Bundles 6 Tier 2 domains in one row. | p.3 (Sec 4 Tier 2), p.6 (Sec 7) |
| `FR-26` | Acceptance criterion | Only tests delivery status metadata (no unbounded body); leaves notification, job alert, language, and privacy preferences untested. | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6) |
| `ENT-13`, `ENT-22` | F5.3 Relationships | `ENT-13` covers `"candidate projects and gig projects"`, yet F5.3 links only `ENT-09 -> ENT-13` (missing `ENT-22 -> ENT-13`). `ENT-22` lists `user_id` with no `ENT-01 -> ENT-22` link. | p.2 (Sec 2), p.3 (Sec 4 Tier 1), p.6 (Sec 7) |
| `WF-01.2` | Exception | States `"Validation failure leaves profile incomplete"`, which is not stated in cited p.2 (Sec 2) or p.3 (Sec 4); should be `NOT STATED (see GAP-36)` or `INFERRED`. | p.2 (Sec 2), p.3 (Sec 4) |
| `GAP-44` | Where / scope | Lists `"MOD-04 to MOD-11"`, overstating reassignment: `MOD-08` is Member B on both p.9 and p.11 (`B63, B68, B72, B76`); `MOD-04` stays Member A on p.8 and p.11 (only its shared items shift to Team in `B50` and Member C in `B64, B69, B77`). | p.8–11 (`B50, B62–B64, B67–B69, B71–B73, B75–B77`) |
| Section 6 (`GAP-*`) | Missing gaps/conflicts | Five source gaps/conflicts lack GAP rows: (1) `system errors` missing from p.6 Sec 7 Modules despite p.3 Tier 1 single-owner rule; (2) `questionnaires` missing from p.3 Sec 4 Tiers 1–3; (3) `shortlist` split across `MOD-02`, `MOD-03`, `MOD-08`; (4) `RG8` naming pattern for partitions, views, materialised views (`GAP-40` covers analytics prefix only); (5) `B75/B77` contact-details encryption/tokenisation/masking vs `RG6` `Sensitive` list. | p.2 (Sec 2), p.3 (Sec 4), p.4 (Sec 5 RG6, RG8), p.6 (Sec 7), p.11 (B75, B77) |
| `FEA-29`, `FR-20`, `FR-25`, `ACT-07`, `ENT-01`, `ENT-16`, `ENT-21` | Source | Missing companion citations: `FEA-29` Note omits `p.4 RG8`; `FR-20` Note cites `RG9` rather than `p.4 RG2` for concurrency; `FR-25` omits `p.4 RG3` for `UTC`; `ACT-07` omits `p.3 Sec 4` for recruiter profile downloads; `ENT-01` omits `p.4 RG3/RG4` for `email/phone/audit columns`; `ENT-16` Note omits `p.4 RG2` for salary min/max; `ENT-21` omits `p.4 RG3` for `currency_code`. | p.3 (Sec 4), p.4 (Sec 5 RG2, RG3, RG4, RG8) |
| `ENT-35` | Sensitivity / Source | Tagged `Sensitive`, though `p.4 RG6` names national/tax IDs, bank/payment references, and credentials (not wallet balances/ledgers); lacks RG6 citation and rationale. | p.4 (Sec 5 RG6) |
| `NFR-MT-06` | Status / wording | Tagged `STATED` under `"Tenant limits"` even though tenancy itself (`NFR-MT-01/02`) is `INFERRED` and the docket never uses `"tenant"`. | p.3 (Sec 4), p.4 (Sec 5 RG9) |
| Section 8 | Glossary | `UX` (11 uses in `NFR-UX-*`, GAPs) and standalone `NFR` (60 uses) are not defined. | Doc Sections 4, 6 |
| `FR-03, 06, 07, 08, 10, 11, 13, 15, 16, 18, 19, 20, 21, 22, 23, 24, 26, 27, 28` | Row atomicity | 19 FR rows bundle 2+ independent requirements; `FEA-06`/`FR-06` shortlist tracking also overlaps `FEA-22`/`FR-22`. | Doc Section 3.1 |
| `Check 1.2` minor items | Omitted details | (1) `RG2` general check-constraint rule for DB-expressible business rules (only date/salary/licence examples exist); (2) optional cloud-credit 10M-profile run absent from Sec 7; (3) `B60` duplicate-profile seeding detail omitted; (4) `B59` unique constraint on credentials appears only in `ENT-02` Note rather than as a BR/FR. | p.4 (Sec 5 RG2), p.5 (Sec 6), p.10 (B59), p.11 (B60) |
| `WF-07.2` | Exception | `"Blocked party receives no candidate data"` is the normal enforcement outcome rather than an exception path. | p.2 (Sec 3), p.10 (B59) |

**Part D** (Up to 5 remaining fixes):

1. Re-tag `MOD-08` and `FR-06` from `STATED` to `CONFLICTING` (referencing `GAP-51` and `GAP-43`), narrow `GAP-44` so it excludes unchanged `MOD-08` and specifies `MOD-04` shared items only, and update Section 2 counts (`Q20 = 195`, `Q22 = 31`) and Version history.
2. Rewrite `FR-06` and `FR-26` ACs with explicit pass/fail checks covering referral tracking and all four preference types (notification, job alert, language, privacy); split `FR-06` (and optionally other bundled FRs) so each row captures one requirement and resolve shortlist overlap between `FEA-06`/`FR-06` and `FEA-22`/`FR-22`.
3. Add the missing F5.3 relationships (`ENT-22 -> ENT-13` for gig projects and `ENT-01 -> ENT-22` for gig worker user link) and update `WF-01.2` exception to `NOT STATED (see GAP-36)` (or mark `INFERRED`) and clarify `WF-07.2`.
4. Add Section 6 GAP rows for the 5 unlogged source gaps/conflicts (system errors on p.6, questionnaires on p.3, shortlist triple-listing across `MOD-02`/`03`/`08`, `RG8` partition/view/MV naming pattern, and `B75/B77` vs `RG6` contact-details protection), and capture `RG2`'s general check-constraint rule, `B59`'s unique credential constraint, `p.5`'s optional cloud-credit 10M run, and `B60`'s duplicate-profile seeding detail in BRs/Sec 7.
5. Add missing companion source citations (`FEA-29, FR-20, FR-25, ACT-07, ENT-01, ENT-16, ENT-21, ENT-35`), add an `RG6` rationale on `ENT-35` and clarify inferred-tenancy wording on `NFR-MT-06`, and define `UX` and `NFR` in Section 8.