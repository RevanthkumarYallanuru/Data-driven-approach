Part A.
```tsv
1258	1258	All met
163	166	Missing p.2 prove-NFRs sentence, p.4 Sec 5 deviation rule (BR-22), and p.5 optional cloud-credit bonus run.
0	29	All 29 FEA lack per-feature FR and BRQ links in Phase 2 (FR/BRQ reside in Phase 1).
		NEEDS PEOPLE
61	68	RST-10, ROL-05/FEA-06, ROL-05/FEA-08, ROL-05/FEA-28, ROL-06/FEA-18, ROL-06/FEA-24, ROL-06/FEA-28 mix multiple rules/domains.
41	52	Missing in Sec 8: CMP, SEC, comm., User entry, Public, Internal, Personal, Sensitive, atomicity, mutable, encryption.
		NEEDS PEOPLE
0	0	Not applicable: Phase 2 has no FR table or Priority column (35 FRs prioritised in Phase 1).
1	5	Blocked by source gaps on Steps 2 (GAP-06), 3 (GAP-11/12), 5 (GAP-07/08/10/18/26), 6 (GAP-13, RST-08).
45	50	Failed in 50-item sample: ROL-01/FEA-01, ROL-01/FEA-11, ROL-04/FEA-28, ROL-06/FEA-24, RST-08.
116	116	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
43	50	Failed in 50-item sample: ROL-01/FEA-01, ROL-01/FEA-11, ROL-04/FEA-28, ROL-06/FEA-18, ROL-06/FEA-24, ROL-09/FEA-08, RST-08.
6	6	All met
27	31	Unlogged: EDG-01 subscription/refund actor, ROL-04 Scope, RST-08 audit-fail atomicity, 12 non-Personal/Sensitive Audit Yes/No rows absent from GAP-26.
0	0	Not applicable: Phase 2 has no FR table (35 FRs with ACs reside in Phase 1).
0	0	Not applicable: Phase 2 has no NFR table (NFRs reside in Phase 1).
14	15	RST-08 outcome unresolved (reject/rollback vs escalate; audit-failure handling NOT STATED).
63	63	All met
116	116	All met
3	3	All met
		NEEDS TRIAL RUN
```

Part B.
```tsv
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

Part C. Remaining wrong items

| ID / Location | Field | Issue | Checks affected |
| --- | --- | --- | --- |
| RST-08 | Violation outcome / Note | States "if audit logging fails, revocation must be rejected/rolled back or escalated", not stated in Docket p.4 RG9 or Phase 1 NFR-SEC-04/FR-20. Mis-cites GAP-13 (which covers escalation/audit owners only) and leaves the outcome non-deterministic. | 4.1, 5.1, 5.3, 6.3 |
| RST-10 | Prohibition / Guard / Outcome | Combines two distinct rules in one row: (1) append-only UPDATE/DELETE prohibition and (2) 4 mandatory RG10 INSERT fields. | 2.2 |
| G2: ROL-06 / MOD-09 / FEA-24 | Data / row scoping rule / Note | Asserts "wallet balance (mutable)", "invoices/refunds (mutable status — ENT-36)", and "Only payment/wallet ledger entries... payment orders change status and wallet balances update"; Docket p.4 RG10 and Phase 1 ENT-35/36 do not state wallet balance or invoices/refunds are mutable. Also bundles wallet balance, orders/invoices/refunds, and ledger in one row. | 2.2, 4.1, 5.1 |
| G2: ROL-06 / MOD-06 / FEA-18 | Permission / Data / row scoping rule | Lists External-system entities ENT-24 (reconciled assignment status) and ENT-27 (external earnings references) under Employer `View, Create` without marking them read-only / populated by EDG-04 (ACT-13); mixes Employer-created and external-system data in one row. | 2.2, 5.1 |
| G2: ROL-09 / MOD-03 / FEA-08 | Status | Tagged `INFERRED` instead of `CONFLICTING`, although Note cites Phase 1 FEA-08/ENT-44 conflict (GAP-42), Scope is `NOT STATED`, and GAP-24 `Where` lists `ROL-09/FEA-08`. | 5.1 |
| G2: ROL-04 / MOD-03 / FEA-08 | Status / Audit required | Tagged `INFERRED` while GAP-24 `Where` lists `ROL-04/FEA-08` (unlike `ROL-04/FEA-28` tagged `CONFLICTING`). `Audit required = No` has no `GAP-26` deferral though ENT-16 is `Internal` and ENT-18/44 are `Personal`. | 4.1, 5.1, 5.3 |
| G2: ROL-01/FEA-01, ROL-01/FEA-02, ROL-01/FEA-19, ROL-03/FEA-19, ROL-06/FEA-23 | Audit required | Set to `Yes` on `Public` (ENT-19, ENT-20) or `Internal` (ENT-28, ENT-34) entities with no RG6/RG9/RG10 rule mandating audit of master-data, licence, or subscription CRUD, and no reason or GAP-26 listing. | 4.1, 5.1, 5.3 |
| G2: ROL-01/FEA-11, ROL-02/FEA-11, ROL-01/FEA-29, ROL-04/FEA-28, ROL-07/FEA-07, ROL-08/FEA-07 | Audit required | Set to `No` on `Internal` entities (ENT-06/07, ENT-43, ENT-41, ENT-16/17) with no Docket exemption or GAP-26 listing (notably viewing audit trail FEA-11 and analytics FEA-29). | 4.1, 5.1, 5.3 |
| G2: ROL-05/FEA-06, ROL-05/FEA-08, ROL-05/FEA-28, ROL-06/FEA-28 | Data / row scoping rule | Each mixes distinct read-only vs create/user-entry sub-domains or conflicting core-vs-Tier-2 scopes inside one row (e.g., Public FAQs `View` + own support tickets `View, Create`; User-entry ENT-12/42 + Calculated ENT-38/45). | 2.2 |
| EDG-01 | Trigger / interaction event | States "actor NOT STATED for subscription/refund", with no corresponding GAP row in Section 6 (GAP-11 covers ownership/failure/idempotency/audit only). | 5.3 |
| ROL-04 | Scope | `NOT STATED`, with no GAP row citing `ROL-04 (Scope)` (GAP-22 cites `ROL-09 (Scope)` only). | 5.3 |
| Sec 7 (Text left out) | Missing entries | Omits Docket p.2 Problem Statement clause ("prove the design meets the stated non-functional requirements"), p.4 Sec 5 mandatory deviation/reason/risk rule (Phase 1 BR-22; zero mentions of `deviation`), and p.5 optional cloud-credit bonus run sentence. | 1.2 |
| Sec 8 (Words and short forms) | Missing entries | Omits 11 terms/abbreviations used in Sec 1–7: `CMP`, `SEC`, `comm.`, `User entry`, `Public`, `Internal`, `Personal`, `Sensitive`, `atomicity`, `mutable`, `encryption`. | 2.3 |
| G2 (all 29 FEA) | Feature linking | No per-feature `FR-XX` or `BRQ-XX` link columns in Phase 2 (`BRQ-01..06` appears only on STK-01; `FR` IDs appear only in RST/Sec 7 citations). | 1.3 |

*Stratified 50-item sample used for 4.1 and 5.1 (evenly spaced across all 6 tables): STK-01, 03, 06, 08 (4); ACT-01, 03, 05, 07, 09, 11, 14, 17, 20 (9); EDG-01, 03, 05, 08, 10 (5); ROL-01, 03, 04, 06, 09 (5); G2 rows 1, 4, 7, 10, 13, 15, 17, 19, 22, 25, 28, 31, 33, 37, 40, 43, 46, 50, 53 (19); RST-01, 03, 05, 07, 08, 10, 13, 15 (8). Total = 50 items. Note also in the attached scorecard workbook: `Counts!E28:E30` still reference Phase 1 rows (`C13:C18`, `C2:C13`, `C20:C23`) instead of Phase 2 rows.*

Part D. Up to 5 remaining fixes
1. **Standardise `Audit required` on the 12 remaining non-Personal/non-Sensitive G2 rows:** Change `ROL-01/FEA-01, 02, 19, 29`, `ROL-01/02/FEA-11`, `ROL-03/FEA-19`, `ROL-04/FEA-08, 28`, `ROL-06/FEA-23`, and `ROL-07/08/FEA-07` to `NOT STATED` citing `GAP-26` (unless a specific Docket rule exempts or requires auditing) and list them in `GAP-26` `Where`.
2. **Fix `RST-08`, `RST-10`, `ROL-06/FEA-18`, `ROL-06/FEA-24`, and `ROL-09/04/FEA-08`:** Remove the invented rollback/reject/escalate mandate from `RST-08` and log audit-log failure/atomicity in a new GAP (not `GAP-13`); split `RST-10` into two single-rule rows (append-only UPDATE/DELETE vs 4 required RG10 INSERT fields); remove unstated mutability claims from `ROL-06/FEA-24`; mark `ENT-24`/`ENT-27` read-only external-system data on `ROL-06/FEA-18`; align `ROL-09/FEA-08` (and clarify `ROL-04/FEA-08`) status with Phase 1 `FEA-08` (`CONFLICTING`) and `GAP-24`.
3. **Close remaining Section 6 gaps and Section 7 omissions:** Add GAP entries for the `EDG-01` subscription/refund initiator, `ROL-04` Scope, and `RST-08` audit-log failure/atomicity handling; add Docket p.2 prove-NFRs sentence, p.4 Sec 5 mandatory deviation rule (`BR-22`), and p.5 optional cloud-credit bonus sentence to Section 7.
4. **Split multi-fact G2 rows and complete Section 8 glossary:** Split `ROL-05/FEA-06` (User-entry vs Calculated), `ROL-05/FEA-08`, `ROL-05/06/FEA-28` (Public FAQs vs support tickets), and `ROL-06/FEA-18, 24` into atomic rows; add definitions for `CMP`, `SEC`, `comm.`, `User entry`, `Public`, `Internal`, `Personal`, `Sensitive`, `atomicity`, `mutable`, and `encryption` to Section 8.
5. **Reconcile Phase 2 scorecard template:** Without altering weights or targets, fix `Counts!E28:E30` formulas to reference Phase 2 rows (`C2:C14`) and clarify/align Phase 1-inherited checks (`1.3`, `3.2`, `6.1`, `6.2`)—or add per-feature `FR-XX`/`BRQ-XX` cross-reference columns to G2 if check `1.3` must be met within Phase 2.