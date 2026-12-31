Part A.
```text
1258	1258	All met
76	96	Missing: Scope, 5 job categories, RG2/RG4/RG6, referrals, consent, error log, login history, candidate projects, Tier 3, compliance check
0	0	No features in Phase 2 (live in Phase 1); Checks tab uses Phase 1 wording
		NEEDS PEOPLE
104	116	ROL-05/FEA-06, 08, 26, 27, 28; ROL-02/FEA-28; ROL-06/FEA-18, 24, 26, 28
23	43	Missing: DB, UI, SMS, KPI, ETL, RG, BRQ, FR, NFR, RTO, FAQ, RAM, CPU, SSD, PDF, idempotency, proxy-reg, exclusion, check constraint, locking
		NEEDS PEOPLE
0	0	No functional requirements in Phase 2 (live in Phase 1); Checks tab uses Phase 1 wording
0	7	Steps 2-6 list unstated; P1-P3, G1-G3, Links have blocking NOT STATED/conflicts (GAP-02..18, RST-07/09/14/15 link errors)
40	50	Sample 50. Failed: ACT-01, ACT-03, EDG-08, ROL-01, ROL-03, ROL-06, ROL-02/FEA-28, ROL-05/FEA-04, ROL-06/FEA-14, ROL-06/FEA-28
116	116	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
38	50	Sample 50. Failed (12): ACT-03, ROL-01, ROL-03, ROL-06, ROL-08, ROL-02/FEA-28, ROL-05/FEA-04, ROL-05/FEA-06, ROL-05/FEA-27, ROL-06/FEA-28
0	0	No business requirements in Phase 2 (live in Phase 1); Checks tab uses Phase 1 wording
19	31	Missed: FEA-04/05/08/28 conflicts, ROL-01..03/06/07 licence GAP-10, Sec 7 checklist, ROL-09 scope, STK-07 SoD, session release, sensitive audit, Tier 3 count
0	0	No functional requirements in Phase 2 (live in Phase 1); Checks tab uses Phase 1 wording
0	0	No measurable NFRs in Phase 2 (live in Phase 1); Checks tab uses Phase 1 wording
11	15	0 workflows; 15 RST rules. Failed (no runtime rejection/outcome): RST-01, RST-05, RST-11, RST-13
83	83	All met
116	116	All met
1	1	All met
		NEEDS TRIAL RUN
```

*(Note on 4.1 & 5.1 proportional 50-item sample across 116 items: STK [1,3,6], ACT [1,3,5,7,9,12,14,16,18], EDG [1,3,6,8], ROL [1,3,6,8], G2 rows [1,3,5,7,10,12,14,17,19,21,24,26,28,30,33,35,37,40,42,44,47,49,51], RST [1,3,5,7,9,11,13]. Additional 5.1 failures outside top-10 ID cap: `ROL-09/FEA-09`, `RST-13`. Additional 2.2 failures outside top-10 ID cap: `RST-10`, `RST-13`.)*

Part B.
```text
8	8
10	10
9	9
1	1
20	20
10	10
10	10
53	53
15	15
63	63
48	48
14	14
1	1
20	20
```

Part C.
| ID | Document says | Source says | Type |
|---|---|---|---|
| ACT-01 | Pain points cites `append-only` audit; Source lists only `Docket p.2 (Sec 3); Phase 1 ACT-01, ROL-01` | `append-only` rule is on Docket p.4 (Sec 5 RG4), not p.2 (Sec 3) or P1 ACT-01/ROL-01 | missing |
| ACT-03 | Core tasks: "managing account administrators and organisation hierarchy"; Pain points: "licence/device limits apply" (no RG9 citation) | Docket p.3 (Sec 4) & p.8 (B25) list those as domain items, not Account Admin tasks; RG9 does not state Account Admin is licensed | wrong meaning |
| STK-01 | States `1M jobs / 100M applications`; Source cites Docket p.1–3 (plus P1 `BRQ-01..06`) | `1M jobs / 100M applications` is on Docket p.5 (Sec 6) (present in cited P1 `BRQ-05`) | missing |
| STK-07 | Status `STATED`; expects admins to "Enforce role-based access, manage accounts/licences/sessions, and monitor append-only audit trails" | Docket p.2 (Sec 1, 3) lists administrators only; does not specify those exact admin duties | invented |
| ACT-06 | Core tasks omits bulk outreach, profile downloads, shortlist/bookmark history, and posting credit consumption | Docket p.2 (Sec 2) & p.3 (Sec 4) include employers for bulk outreach, profile downloads, credit consumption for postings, and shortlist/bookmark history | missing |
| EDG-08 | Specifies `Coordinates (latitude/longitude)` citing only `Docket p.5 (Sec 6); Phase 1 ACT-17` | `latitude and longitude` is on Docket p.4 (Sec 5 RG3), not p.5 (Sec 6) | missing |
| ROL-01, ROL-02, ROL-03, ROL-06, ROL-07 | `Licence / device limit rule` asserts `Active sessions <= licence max_devices_per_user...`; omitted from `GAP-10` | Docket p.4 (Sec 5 RG9) does not specify which roles require subscription licences (especially platform admins) | invented |
| ROL-01 to ROL-10 | `Parent / inherits` set to `None` | Role notes and `GAP-08` state inheritance hierarchy is `NOT STATED`, not confirmed as none | wrong meaning |
| ROL-04 (vs GAP-10) | G1 sets `Licence / device limit rule = NOT APPLICABLE`, while `GAP-10` lists `ROL-04` as `NOT STATED` | Internal contradiction; Docket does not state Guest licensing rule | wrong meaning |
| ROL-09 | G1 `Scope` set to `Organisation` | Note says "Exact scope (campus/organisation)... NOT STATED"; Docket does not define TPO scope | invented |
| ROL-02 / FEA-28 | Status `INFERRED`; Note cites `GAP-07` for Tier 2 conflict; Source omits p.3 Tier 2 | P1 `FEA-28` is `CONFLICTING` (Docket p.2 vs p.3 Tier 2); `GAP-07` is exact matrix, not Tier 2 conflict | wrong meaning |
| ROL-05 / FEA-04 | Status `INFERRED`; `Audit required = No`; Source omits p.3 Tier 2 | P1 `FEA-04` is `CONFLICTING` (P1 GAP-39); `ENT-10` is `Personal` (Docket p.4 RG6 requires audit) | wrong meaning |
| ROL-05 / FEA-05 | Status `STATED`; `Audit required = No`; Source omits p.3 Tier 2 | P1 `FEA-05` is `CONFLICTING` (P1 GAP-09); `ENT-11` is `Personal` (RG6 requires audit) | wrong meaning |
| ROL-05 / FEA-06 | `View, Create` on view history and activity log; drops referral events; `Audit required = No` | Docket p.3 defines profile view history as who viewed candidate (P1 `ENT-38`/`ENT-45` are `Calculated`); `ENT-12/38/42/45` are `Personal` (RG6 audit); referrals omitted | wrong meaning |
| ROL-05 / FEA-08 | Status `STATED`; `Audit required = No`; cites undefined Phase 2 `GAP-42` | P1 `FEA-08` is `CONFLICTING` (Docket p.2 vs p.3 Tier 2; P1 GAP-42); `ENT-18/44` are `Personal` (RG6 audit) | wrong meaning |
| ROL-05 / FEA-26, FEA-27; ROL-06 / FEA-26; ROL-09 / FEA-09 | `Audit required = No` | P1 `ENT-39, 40, 48, 18` are `Personal`; Docket p.4 RG6 requires access control and audit for `Personal` data | wrong meaning |
| ROL-05 / FEA-28; ROL-06 / FEA-28 | Status `STATED`; Source omits p.3 Tier 2 | P1 `FEA-28` is `CONFLICTING` (Docket p.2 core workflow vs p.3 Tier 2; P1 GAP-11) | wrong meaning |
| ROL-06 / FEA-14 | `Audit required = Yes`, Status `STATED` | Docket does not classify gig request posting as sensitive/audited (P1 `ENT-21` is `Internal`) | invented |
| RST-10 | Omits required attributes (actor, subject, timestamp, credit deduction) | Docket p.4 (Sec 5 RG10) requires actor, subject, timestamp, and applicable credit deduction on append-only history | missing |
| RST-13 | Assigns `ACT-06 / ROL-06 (Employer)` as restricted actor | Docket p.2 (Sec 3) employer sub-role exclusion is a design-time team modelling constraint, not a runtime Employer restriction | wrong meaning |
| RST-01, RST-05, RST-11 | Violation outcome restates rule ("must be enforced" / "Prohibited; ...") without runtime block/reject behaviour | Lacks testable pass/fail rejection outcome | missing |
| Links (Sec 5, T8) | Applies `RST-07` to `ACT-05/08/09/20` (and `01..03/06/07`); applies `RST-09` to external `ACT-10`; omits `RST-06/08/09/10` from `ACT-04` and `RST-14/15` from `ACT-04/05/07..09/20` | Contradicts G1 (`ROL-05/08/09/10` licence = `NOT STATED`) and G3 (`RST-06/09/10/14/15` = "All application users" / "All roles") | wrong meaning |
| Sec 6 (GAP table) | Only logs blocking conflict (`GAP-14`); omits 11 other gaps/conflicts | Missing `FEA-04/05/08/28` conflicts, `ROL-01..03/06/07` licence scope, Sec 7 checklist, `ROL-09` scope, `STK-07` SoD, RG2 session release, sensitive-action audit definition, Tier 3 count mismatch | missing |
| Sec 7 (Text left out) | Omits 13+ Docket items not modelled in Sec 3–5 | Missing p.2 Scope list, 5 job categories, gig/workflow trade-off prompts, consent records, error log, login history, candidate projects, referrals, 3 Tier 3 items, RG2, RG4 soft-delete/audit cols, RG6, Sec 5 Compliance check table | missing |
| Sec 8 (Glossary) | Lists 12 rows (`UTC` unused outside Sec 8) | 20 used acronyms/special terms lack definitions: `DB, UI, SMS, KPI, ETL, RG, BRQ, FR, NFR, RTO, FAQ, RAM, CPU, SSD, PDF, idempotency, proxy registration, exclusion rule, check constraint, transactional locking` | missing |
| Sec 9 (Version history) | Calls Phase 1 input "approved Phase 1 v1.2 output" | P1 v1.2 header/status says `PROVISIONAL` (reviewed by Revanth) | wrong meaning |
| Scorecard xlsx (`Counts!E28:E30` & `Checks` tab) | `Counts!E28:E30` reference stale Phase 1 cells (`C13:C18`, `C2:C13`, `C20:C23`); `Checks` `1.3, 2.2, 3.1–3.3, 5.2, 6.1–6.3` retain Phase 1 wording | Phase 2 `Counts` layout uses `C2:C15`, and Phase 2 contains no FEAs/FRs/BRQs/NFRs | wrong meaning |

Part D.
1. **`G1 (ROL-01..10)`, `ACT-03`, `GAP-08`, `GAP-10`**: Change `Parent / inherits` on `ROL-01..10` from `None` to `NOT STATED` (matching `GAP-08`). Change `ROL-09` `Scope` to `NOT STATED`. Change `Licence / device limit rule` on `ROL-01, 02, 03, 06, 07` to `NOT STATED` (and align `ROL-04` with `GAP-10`), expanding `GAP-10` to cover all roles whose licensing is unstated. Rewrite `ACT-03` Core tasks/Pain points to remove unsupported "managing account administrators" and unstated licence/device limit assertions, citing `Docket p.4 (Sec 5 RG9)` where RG9 applies.
2. **`G2 (53 rows)` & `Sec 6 (GAP)`**: Re-tag `ROL-02/FEA-28`, `ROL-05/FEA-04, 05, 08, 28`, and `ROL-06/FEA-28` as `CONFLICTING`, adding `Docket p.3 (Sec 4 Tier 2)` to Source and replacing `ROL-02/FEA-28`'s wrong `GAP-07` ref (and distinguishing `Phase 1 GAP-42` cleanly). Set `Audit required = Yes` on `Personal` entity rows (`ROL-05/FEA-04, 05, 06, 08, 26, 27`, `ROL-06/FEA-26`, `ROL-09/FEA-09`) per Docket p.4 RG6, remove `Create` from `ROL-05/FEA-06` for calculated view history/activity log (add referrals), and change `ROL-06/FEA-14` `Audit required` to `NOT STATED` or `INFERRED`. Add `GAP` rows for `FEA-04/05/08/28` conflicts, `STK-07` separation of duties, `ROL-09` scope, missing Sec 7 checklist, RG2 session release, sensitive-action audit definition, and Tier 3 count mismatch.
3. **`Links (Sec 5, T8)`, `G3 (RST-01, 05, 10, 11, 13, 14, 15)` & `Sec 3.2 (STK-01, STK-07, ACT-01, ACT-06, EDG-08)`**: Reconcile `Links` with G1/G3 (do not assign `RST-07` unconditionally to roles with `NOT STATED` licensing, remove `RST-09` from external `ACT-10`, align `ACT-04` and `RST-14/15` role scopes). Add explicit violation/rejection outcomes to `RST-01, 05, 11`, reframe `RST-13` as a design-time team constraint rather than an Employer actor restriction, and add the four RG10 fields (`actor, subject, timestamp, credit deduction`) to `RST-10`. Add missing citations (`p.4 RG4` on `ACT-01`, `p.4 RG3` on `EDG-08`, `p.5 Sec 6` on `STK-01`), mark `STK-07` `INFERRED` (or `NOT STATED`), and add bulk outreach, profile downloads, shortlist/bookmark history, and posting credit consumption to `ACT-06`.
4. **`Sec 7 (Text left out)` & `Sec 8 (Glossary)`**: Record all omitted Docket requirements in `Sec 7` (p.2 Scope list, 5 remaining job categories, gig/workflow justification prompts, consent records, error logging, login history, candidate projects, referral tracking, 3 Tier 3 domains, RG2, RG4 soft-delete/audit columns, RG6, and Sec 5 Compliance check table) or model the role/governance items in G2/G3. Add the 20 missing used acronyms/terms (`DB, UI, SMS, KPI, ETL, RG, BRQ, FR, NFR, RTO, FAQ, RAM, CPU, SSD, PDF, idempotency, proxy registration, exclusion rule, check constraint, transactional locking`) to `Sec 8`, and either use or remove `UTC`.
5. **`6 Output document scorecard.xlsx` & `Sec 9 (Version history)`**: Fix stale `Counts!E28:E30` formulas to reference `C2:C15` (`T1: C6=SUM(C3:C5)`, `T2: C11=C2+C6+C7+C8+C10`, `T3: C11=SUM(C12:C14)`), and adapt Phase-1-worded `Checks` rows (`1.3, 2.2, 3.1–3.3, 5.2, 6.1–6.3`) to Phase 2 constructs (STK, ACT, EDG, ROL, G2, RST, Links) before re-scoring. In `Sec 9`, change `"approved Phase 1 v1.2 output"` to `"reviewed PROVISIONAL Phase 1 v1.2 output"`.