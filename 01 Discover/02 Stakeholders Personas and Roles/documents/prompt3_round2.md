**Part A**

```text
1258	1258	All met
102	105	Missing BR-46 single-owner rule, BR-47 separate Tier-3 module rule, BR-49 describe-where-and-how text
0	0	Not applicable: Phase 2 OSG has no Features or BRQ table
		NEEDS PEOPLE
106	116	RST-10, ROL-05/FEA-06, ROL-05/FEA-08, ROL-05/FEA-27, ROL-02/FEA-28, ROL-05/FEA-28, ROL-06/FEA-28, ROL-06/FEA-18, ROL-06/FEA-24, ROL-06/FEA-23
31	41	Missing: F2.5, access layer, integration boundary, Calculated, tokenisation, masking, surrogate primary key, natural key, soft-delete/hard-delete, data dictionary
		NEEDS PEOPLE
0	0	Not applicable: Phase 2 OSG has no functional requirements table
0	0	Not applicable: scorecard defines Phase 1 step 2-6 inputs only
42	50	EDG-01 (unstated trigger); 7 G2 Internal Audit=Yes/No claims unstated (GAP-26): ROL-02/FEA-28, ROL-05/FEA-28, ROL-06/FEA-07,17,21, ROL-07/FEA-06, ROL-08/FEA-21
116	116	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
43	50	EDG-01 (trigger); ROL-04 (Self-only); ROL-04/FEA-28 (missing CONFLICTING); ROL-02/FEA-28, ROL-05/FEA-28, ROL-06/FEA-17, ROL-07/FEA-06 (Audit=No vs GAP-26)
0	0	Not applicable: Phase 2 OSG has no BRQ or Features table
27	28	ACT-01..04, ACT-09 Pain points & constraints NOT STATED (incl. Guest access boundaries) not covered in GAP-06
0	0	Not applicable: Phase 2 OSG has no FR table (must-pass needs review)
0	0	Not applicable: Phase 2 OSG has no NFR table
13	15	No workflows table; RST-07 uses equals and lacks session-release rule (GAP-25); RST-08 lacks unaudited-violation outcome
90	90	All met
116	116	All met
2	2	All met
		NEEDS TRIAL RUN
```

*(Checks 4.1 and 5.1 used an evenly spaced 50-item stratified sample across all 6 tables: 4 STK, 9 ACT, 4 EDG, 4 ROL, 23 G2, 6 RST.)*

**Part B**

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
47	47
15	15
1	1
27	27
```

**Part C**

| ID | Document says | Source says | Type |
| :--- | :--- | :--- | :--- |
| ROL-05 / MOD-02 / FEA-06 | `Permission = View` (`Create` removed citing Calculated `ENT-38`/`ENT-45`); `Status = INFERRED` | Phase 1 v1.2 F2.5 lists `View, Create`; `ENT-12` (course enrolments) and `ENT-42` (referral events) are `User entry`; `MOD-02`/`MOD-10` referral ownership is `CONFLICTING` (Phase 1 `GAP-43`, Docket p.6/p.10) | wrong meaning |
| ROL-04 / MOD-10 / FEA-28 | `Status = INFERRED`; Source omits `p.3 (Sec 4 Tier 2)` and `GAP-11` | FAQs appear in both Docket p.2 Sec 2 (core workflow) and p.3 Sec 4 Tier 2 (expected domain); Phase 1 v1.2 tags `FEA-28` `CONFLICTING` (`GAP-11`), matching `ROL-02/05/06/FEA-28` | wrong meaning |
| ROL-09 / MOD-03 / FEA-08 | `Data / row scoping rule = NOT STATED`, `Audit required = No`, `Status = INFERRED` | `FEA-08` covers Personal `ENT-18`/`ENT-44` (`CONFLICTING` per Phase 1 `GAP-42`, p.2 vs p.3 Tier 2); RG6 requires audit for Personal data (cf. `ROL-09/FEA-09`) | wrong meaning |
| ROL-04 (G1) | `Scope = Self-only` | Unauthenticated Guest has no self account or own records; G2 limits Guest to published job requirements and public FAQs (public read-only, exact scope `NOT STATED`) | wrong meaning |
| EDG-01 (P3) | `STATED` trigger: "Employer initiates wallet recharge, subscription payment, or refund" (cites only Docket p.5 Sec 6; Phase 1 `ACT-10`, `ENT-36`) | "subscription payment" does not appear in Docket PDF; "refund" appears on p.3/p.6/p.9/p.11 (not p.5), and Docket never states Employer alone initiates subscriptions or refunds | invented |
| ROL-02/FEA-28, ROL-05/FEA-28, ROL-06/FEA-28, ROL-06/FEA-17, ROL-06/FEA-06, ROL-07/FEA-06 | `Audit required = No` on Internal-entity write actions (support tickets `ENT-41`, gig worker blacklisting `ENT-25`, shortlists/bookmarks `ENT-46`) | Docket p.2 Sec 3 requires auditing every sensitive action without defining which Internal actions qualify (contradicts `ROL-06/FEA-14 = NOT STATED` and `GAP-26`) | invented |
| ROL-06/FEA-07, ROL-06/FEA-21, ROL-08/FEA-21 | `STATED` rows set `Audit required = Yes` over Internal entities (`ENT-16/17`, `ENT-31`) | Docket never states whether posting jobs/questionnaires or submitting/deciding consultant requests are "sensitive actions" requiring audit (`GAP-26`) | invented |
| ROL-06 / MOD-06 / FEA-18 | `Data / row scoping rule`: "Own gig handoff references and ratings of completed gigs" | Docket p.2 Sec 2, p.3 Sec 4, p.5 Sec 6, and Phase 1 `FEA-18` also include reconciled assignment status (`ENT-24`) and external earnings references (`ENT-27`, Sensitive) | missing |
| ROL-06 / MOD-09 / FEA-24 | `Data / row scoping rule`: "Own organisation wallet, payment orders, ledger (append-only)" | Docket p.4 RG10 defines only payment/wallet ledgers as append-only; payment orders (`ENT-36`) change status and wallet balances update | wrong meaning |
| ROL-04 / MOD-03 / FEA-08 | `Status = INFERRED` with no mention of `FEA-08` conflict | Phase 1 v1.2 tags `FEA-08` `CONFLICTING` (`GAP-42`: p.2 core job search vs p.3 Tier 2 search/application history); note should disclose why Guest view excludes Tier 2 history | missing |
| ROL-06/FEA-09, ROL-06/FEA-22, ROL-07/FEA-09, ROL-07/FEA-22 | `Enforcement layer = Access layer` despite "blocked candidates excluded" | `ROL-05/FEA-12` and `RST-04` cite Docket p.10 `B59` as `Database` enforcement; layer choice differs without row-level note beyond `GAP-18` | wrong meaning |
| GAP-06 & GAP-24 (Sec 6) | `GAP-06` asks only for `ACT-01..04, 09` goals/tasks; `GAP-24` omits `ROL-04/FEA-28`, `ROL-04/FEA-08`, `ROL-09/FEA-08` | `ACT-01..04, 09` `Pain points & constraints` (incl. Guest access boundaries) and `STK-06` `Key expectations` are `NOT STATED`; `FEA-28`/`FEA-08` also sit on `ROL-04`/`ROL-09` | missing |
| RST-07 & RST-08 (G3) | `RST-07` guard checks active session count "equals" licence limit; `RST-08` guard is "Device or session revocation triggered" | `RST-07` misses `>=` and awaits unstated session-release rule (`GAP-25`); `RST-08` omits the violation outcome when revocation is not audited | wrong meaning |
| RST-10 & G2 bundled rows | `RST-10` combines UPDATE/DELETE ban with 4 required RG10 insert fields; `ROL-05/FEA-06,08,27`, `ROL-02/05/06/FEA-28`, `ROL-06/FEA-18,23,24` bundle distinct sub-features | Distinct prohibitions, CRUD rights (User entry vs Calculated, public FAQs vs tickets), and mutable vs append-only records require one fact per row | wrong meaning |
| Sec 7 (Text left out) | Does not list `BR-46`, `BR-47`, or the Sec 3 `"Describe where and how"` documentation rule | Docket p.6 Sec 7 (every Sec 4 item owned by one module; Tier 3 added as a separate, clearly labelled module) and p.2 Sec 3 (`"Describe where and how"`) | missing |
| Sec 8 (Glossary) | 31 terms defined; 10 special terms/short forms used in Sections 1–7 omitted | Missing definitions for `F2.5`, `access layer`, `integration boundary`, `Calculated`, `tokenisation`, `masking`, `surrogate primary key`, `natural key`, `soft-delete/hard-delete`, `data dictionary` | missing |

**Part D**

1. **Sec 4.2 G2 (`Audit required`) + Sec 6 `GAP-26`:** Set `Audit required = NOT STATED` (instead of `Yes`/`No`) on every Internal-entity row lacking an explicit RG6/RG9/RG10 rule (`ROL-02/05/06/FEA-28`, `ROL-06/FEA-07`, `ROL-06/FEA-17`, `ROL-06/FEA-21`, `ROL-06/07/FEA-06`, `ROL-08/FEA-21`, plus `ROL-09/FEA-08` while scope is `NOT STATED`), and list all affected rows in `GAP-26`.
2. **Sec 4.2 G2 (`ROL-05/FEA-06`, `ROL-04/FEA-28`, `ROL-04/09/FEA-08`) + Sec 6 `GAP-24`:** Restore `Create` on `ROL-05/FEA-06` for User-entry `ENT-12`/`ENT-42` (or split `FEA-06` into Calculated read-only vs User-entry rows and flag referral `ENT-42` `CONFLICTING` per Phase 1 `GAP-43`); re-tag `ROL-04/FEA-28` as `CONFLICTING` citing `Docket p.3 (Sec 4 Tier 2)` and `GAP-11`; disclose the `FEA-08` conflict (`GAP-42`) on `ROL-04/09/FEA-08`; add all three rows to `GAP-24` `Where`.
3. **Sec 3.3 `EDG-01` & Sec 4.1 `ROL-04`:** Change `EDG-01` Trigger to remove the unstated claim that Employer alone initiates subscription payments/refunds (state `"Wallet recharge, subscription payment order, or refund transaction initiated; actor NOT STATED for subscription/refund"`) and add `p.2 (Sec 2), p.3 (Sec 4)` to Source; change `ROL-04` `Scope` from `Self-only` to `NOT STATED` (or `Public read-only — INFERRED`) consistent with G2.
4. **Sec 4.2 G2 (atomicity) & Sec 4.3 `RST-07/08/10`:** Split `RST-10` into append-only prohibition vs 4 required RG10 insert fields; split `ROL-02/05/06/FEA-28` (FAQs vs tickets), `ROL-05/FEA-08`, `ROL-05/FEA-27`, `ROL-06/FEA-18` (include `ENT-24` reconciled status and `ENT-27` earnings references in scope), `ROL-06/FEA-23`, and `ROL-06/FEA-24` (separate mutable wallet/payment orders from append-only ledger); change `RST-07` guard from `"equals"` to `">="` and state `RST-08`'s violation outcome if audit logging fails.
5. **Sec 6 `GAP-06`, Sec 7, and Sec 8:** Expand `GAP-06` to cover `STK-06`, `STK-07`, and `ACT-01..04, ACT-09` `Pain points & constraints = NOT STATED` (including Guest access boundaries); add `BR-46`, `BR-47`, and `BR-49` (`"Describe where and how"`) to Sec 7; add the 10 missing terms (`F2.5`, `access layer`, `integration boundary`, `Calculated`, `tokenisation`, `masking`, `surrogate primary key`, `natural key`, `soft-delete/hard-delete`, `data dictionary`) to Sec 8.

*(Factual workbook note: in `6 Output document scorecard.xlsx` `Counts!E28:E30`, the `Match` formulas for `T1–T3` reference stale ranges `C13:C18`, `C2:C13`, and `C20:C23` rather than `C28:D30`.)*