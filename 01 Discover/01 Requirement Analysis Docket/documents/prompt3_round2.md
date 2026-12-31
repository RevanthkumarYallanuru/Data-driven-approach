Part A.
```
2563	2563	All met
144	160	Missed: RG1 reserved words, RG2 release, RG5 unknown, RG5 sentinel, B57, B58, B73, B75, B77, Tier3 rule (+6 more).
27	29	FEA-15, FEA-16 linked to ROL-05 (Candidate) though ACT-20 (Gig worker) has Roles held NOT STATED.
		NEEDS PEOPLE
189	228	FEA-06, FEA-07, FEA-08, FEA-10, FEA-11, FEA-18, FEA-26, FEA-27, FEA-28, FR-06 (+29 more).
26	42	Missing: AC, UUID, SMS, SQL, DB, CPU, RAM, SSD, star schema, tokenisation (+6 more).
		NEEDS PEOPLE
35	35	All met
10	21	Missing: ACT goals, roles/permissions, MOD conflicts, N1, N2, N3, N4, N5, step exceptions, entity stages (+1 more).
48	50	ACT-03 ("organisation users" not in cited source); ENT-02 (credential_hash not on p.3/p.6/p.10; hashing on p.11).
228	228	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
44	50	MOD-09, FEA-12, ACT-03, ACT-14, BR-17, NFR-SEC-03 (status mismatch, added/dropped scope, misread fallback).
6	6	All met
82	88	Missing in Sec 6: ACT-20 role, ENT-19/20 data source, NFR-MT-06 limits, p.6 "Two further" vs 5 Tier 3, Gig worker omission.
30	35	FR-02 (UI out of scope), FR-06 (omits 3 domains), FR-08 (omits app history), FR-26 (undefined length), FR-29 (prefix/KPIs unstated).
1	3	NFR-CMP-04 (retention months/years NOT STATED); NFR-MT-06 (numeric licence/device limits per plan NOT STATED).
48	52	WF-03, WF-04, WF-09, WF-10 have zero defined step exceptions (all NOT STATED).
228	228	All met
228	228	All met
2	2	All met
		NEEDS TRIAL RUN
```

Part B.
```
11	11
0	0
29	29
35	35
8	8
20	20
9	9
11	11
6	6
41	41
43	43
15	15
1	1
3	3
5	5
2	2
4	4
0	0
228	228
193	193
15	15
20	20
44	44
```

Part C.

| ID | What the document says | What the source says | Type |
|---|---|---|---|
| ACT-03 | Goal is "Administer account profile and organisation users" (Status: STATED; cites p.2 Sec 3, p.3 Sec 4). | Lists "Account Admin" (p.2 Sec 3) and "account administrators" (p.3 Sec 4); does not state administering organisation users. | invented |
| FEA-12 | "Block users and companies from visibility and interaction". | "Blocking of users and companies" (p.2 Sec 2) and "a blocked party must not see that candidate" (p.2 Sec 3); "interaction" is not stated. | invented |
| p.19 stray paragraph | Raw text "CONTINUE FROM SECTION 3.5" appears above Section 3.5. | Not in the source document (editing leftover). | invented |
| BR-17 | Rule exception is "Engine lacking exclusion constraint support". | "Subscription periods must not overlap for the same licence, and this is enforced by a constraint or exclusion rule where the engine supports it." (p.4 RG10) — describes a fallback enforcement mechanism, not an exception allowing overlap. | wrong meaning |
| MOD-02, MOD-05, MOD-07, MOD-09 | Status is STATED although Notes cite owner/referral conflicts (`GAP-43`, `GAP-44`). | p.6 lists "Assigned member"/Team, p.8–9 list Member A/B/C, p.11 Phase 5 reassigns owners, and p.6 splits referral tracking (Profile) vs referral events (Notifications). | wrong meaning |
| FEA-08, FR-08 | Status is STATED even though `GAP-42` logs both as CONFLICTING. | p.2 Sec 2 lists job search and application as a core workflow; p.3 Sec 4 Tier 2 lists "Job search and application history for candidates" as expected (omission justifiable). | wrong meaning |
| Permissions (ROL-05 on FEA-15, FEA-16) | Assigns FEA-15 (gig worker profile) and FEA-16 (apply to gig) to ROL-05 (Candidate), while ACT-20 (Gig worker) has Roles held = NOT STATED. | p.2 Sec 2 states "Gig workers have a separate profile from permanent and temporary candidates"; p.2 Sec 3 lists only Candidate, omitting Gig worker. | wrong meaning |
| ENT-02 | Key attributes list `credential_hash, unique identifier`; cites p.3 (Sec 4), p.6 (Sec 7), p.10 (B50, B56). | Password hashing is on p.11 (B78, uncited), and p.10 (B59) specifies "the unique constraint on credentials", not a `unique identifier` attribute. | wrong meaning |
| ENT-36 | Data source is "External system" for "Payment order, invoice, and refund". | p.3 Sec 4 and p.5 Sec 6 state the payment gateway handles payment transactions and returns references/status; orders and invoices are platform records referencing the gateway. | wrong meaning |
| ACT-14 | Note says "Sync direction and conflict rules are participant decisions." | p.5 Sec 6 states "Participants must define the sync direction for each field and the rule for conflicts." (drops "for each field"). | missing |
| NFR-SEC-03 | Lists only national identifiers, tax identifiers, bank or payment references, and credentials, while citing p.4 (Sec 5 RG6) and p.11 (B75–B77). | p.11 B75 and B77 also require encryption, tokenisation, or masking for "contact details" and "candidate contact details in notifications and community". | missing |
| Entities table (T14) | No entity rows for candidate job search history, candidate activity log, bookmark history, login attempts/history, or outbound social share events. | p.3 Sec 4 Tier 1 (login history), Tier 2 (job search and application history, candidate activity log, shortlist and bookmark history), p.5 Sec 6 (share events), and p.9 B36 (login attempts). | missing |
| Business rules (T13) | Omits RG1 reserved keyword check (MySQL and PostgreSQL), RG2 "how a session is released", RG5 "unknown" vs "not applicable" storage, and RG5 ban on sentinel values (0, "NA", ""). | p.4 Sec 5 RG1 bullet 5 & Compliance check table, RG2 bullet 6, and RG5 bullets 2–3. | missing |
| Sections 3.4, 7 & notes | Omits Sec 1 "prove the design meets the stated non-functional requirements", Sec 2 central-vs-secondary workflow justification note, Sec 3 "Describe where and how" and sub-role "explain how you would extend it later", and Sec 7 single-owner rule and Tier 3 separate-module/justification rule. | p.2 Sec 1–3; p.6 Sec 7 Modules and Optional stretch coverage. | missing |
| Delivery rules B57, B58, B73 | Omits high-volume write path for notification deliveries, slowly changing dimension keys and aggregate refresh rules, and partitioning strategy for application and notification tables. | p.10 B57 and B58; p.11 B73. | missing |
| Section 6 (GAP-01 to GAP-44) | No gap rows for ACT-20 Roles held, ENT-19/ENT-20 Data source, NFR-MT-06 numeric limits per plan, p.6 "Two further items" vs 5 Tier 3 items conflict, or Gig worker omission from Sec 1 stakeholders / Sec 3 actors. | p.2 Sec 1–3; p.4 RG9; p.6 Sec 7 Modules prose vs Optional stretch coverage list. | missing |

Part D.

1. **Fix factual, citation, status, and role errors (`ACT-03`, `ENT-02`, `FEA-12`, `ACT-14`, `BR-17`, `NFR-SEC-03`, `MOD-02/05/07/09`, `FEA-08/FR-08`, `ROL-05`):** Set `ACT-03` Goal to `NOT STATED` (or mark `INFERRED` with reason); cite `p.11 (B78)` on `ENT-02` and clarify the unique constraint from `B59` instead of `unique identifier`; remove `"and interaction"` from `FEA-12`; add `"for each field"` to `ACT-14` Note; set `BR-17` Rule exception to `NOT APPLICABLE` and move the engine fallback to Note; add `"contact details"` (`B75`) and `"candidate contact details in notifications and community"` (`B77`) to `NFR-SEC-03`; re-tag `MOD-02`, `MOD-05`, `MOD-07`, `MOD-09`, `FEA-08`, and `FR-08` as `CONFLICTING`; update `ENT-36` Data source to reflect internal creation with external gateway status; remove `FEA-15`/`FEA-16` from `ROL-05` (or add an inferred Gig worker role linked to `ACT-20`).
2. **Add missing source requirements and backlog rules (Check 1.2):** Add `BR` rows for RG1 reserved keyword check (MySQL and PostgreSQL), RG2 `"how a session is released"`, RG5 `"unknown"` vs `"not applicable"` storage, and RG5 sentinel-value prohibition; add missing rule/deliverable text in BRs or Section 7 for Sec 1 NFR proof, Sec 2 central-vs-secondary workflow justification, Sec 3 `"describe where and how"` and sub-role extension plan, Sec 7 single-owner rule, and Tier 3 separate-module/justification rule; add `B57` high-volume delivery write path, `B58` SCD keys and aggregate refresh rules, and `B73` application/notification partitioning strategy (or record them in Section 7 with exclusion reasons).
3. **Make `FR-02`, `FR-06`, `FR-08`, `FR-26`, `FR-29` acceptance criteria testable and add missing `ENT` rows (Check 6.1):** Scope `FR-02` AC to database translation-table resolution (noting UI display is out of scope); expand `FR-06` AC to verify course enrolments, profile completion score, and referral events; expand `FR-08` AC to verify application history; replace `FR-26`'s `"longer than required for audit"` with a flagged `NOT STATED` max length; note in `FR-29` AC that prefix string and KPI checks await `GAP-40` and `GAP-14`. Add dedicated `ENT` rows for candidate job search history, candidate activity log, bookmark history, login attempts/history, and outbound social share events.
4. **Close missing Section 6 gaps and workflow exceptions (Checks 5.3 & 6.3):** Add gap rows in Section 6 for `ACT-20` `Roles held`, `ENT-19`/`ENT-20` `Data source`, `NFR-MT-06` numeric limits per plan, p.6 prose `"Two further items"` vs 5 Tier 3 items conflict, and Gig worker omission from Sec 1 stakeholders / Sec 3 actors. In Steps (`T11`), add failure/rejection exceptions (or source-backed validation exceptions) for `WF-03`, `WF-04`, `WF-09`, and `WF-10`, and clarify whether `WF-08.2` has a failure exception separate from its correction rule.
5. **Split bundled rows, complete Section 8 glossary, and clean draft leftovers (Checks 2.2 & 2.3):** Split multi-fact rows — especially `FEA-06`/`FR-06`, `FEA-07`/`FR-07`, `FEA-08`/`FR-08`, `FEA-10`/`FR-10`, `FEA-11`/`FR-11`, `FEA-18`/`FR-18`, `FEA-26`/`FR-26`, `FEA-27`/`FR-27`, `FEA-28`/`FR-28`, `WF-10`, `FR-13`/`16`/`20`/`22`/`23`/`24`, `BR-01`/`14`, `ENT-11`/`28`/`32`/`34`/`35`/`36`/`39`/`40`/`41`/`43`, `NFR-CMP-06`, and `NFR-SEC-05` — into one requirement or entity per row; add the 16 missing short forms and special terms (`AC`, `UUID`, `SMS`, `SQL`, `DB`, `CPU`, `RAM`, `SSD`, `star schema`, `surrogate primary key`, `natural key`, `exclusion rule`, `soft-deleted / hard-deleted`, `effective-dated`, `tokenisation`, `one-way bidding`) to Section 8; delete the stray `"CONTINUE FROM SECTION 3.5"` paragraph above Section 3.5. Then recount Section 2 and log the update in Section 9.