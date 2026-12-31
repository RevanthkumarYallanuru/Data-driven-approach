Part A.

```text
2327	2327	All met
98	125	Sec2: Gen/Prof staffing, Perm, Apprentice, Campus, Remote; Sec5: RG2.1-2.3, RG4.1; 17 more.
29	29	All met
		NEEDS PEOPLE
47	71	FR-01, FR-03, FR-06, FR-07, FR-08, FR-10, FR-11, FR-12, FR-13, FR-16 and 14 more.
10	26	RBAC, RPO, UTC, SLA, WCAG, DPDP, GDPR, PCI, OTP, SSO and 6 more.
		NEEDS PEOPLE
29	29	All met
9	18	Missing ACT-01/02/04/09 goals, permissions, 5 NFR areas, WF-03/04/09/10 exceptions, 17 ENT stages.
47	50	FR-10 (permissions uncited), ENT-05 (purpose unstated), ENT-20 (Import unstated).
199	201	NFR-SCA-01 repeats NFR-SCA-03; NFR-CMP-06 overlaps NFR-SEC-04 and NFR-SEC-05.
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
44	50	FR-06, FR-29, ACT-05, WF-01, ENT-10, NFR-SCA-01.
6	6	All met
45	82	ACT-01, ACT-02, ACT-04, ACT-09, WF-01.3, WF-02.1, ENT-01, ENT-05, referral, Phase 5 conflicts; 27 more.
21	29	FR-06, FR-11, FR-13, FR-22, FR-24, FR-26, FR-27, FR-29.
2	4	NFR-CMP-04 (no retention duration), NFR-MT-06 (no numeric user/device limits).
28	32	WF-03, WF-04, WF-09, WF-10 (exceptions NOT STATED).
201	201	All met
201	201	All met
1	1	All met
		NEEDS TRIAL RUN
```

Part B.

```text
11	11
0	0
29	29
29	29
8	8
19	19
9	9
11	11
6	6
21	21
43	43
15	15
2	2
3	3
4	4
2	2
4	4
0	0
201	201
171	171
14	14
16	16
35	35
```

Part C.

| ID | What the document says | What the source says | Type |
|---|---|---|---|
| FR-10 | States system shall store `permissions` and cites `p.2 (Sec 3), p.3 (Sec 4), p.11 (B79)` | `permissions` does not appear at `p.2 Sec 3`, `p.3 Sec 4`, or `p.11 B79` (only on `p.6 Sec 7` and `p.8 B24, B27`) | invented |
| ENT-05 | Lists `purpose` in Key attributes with Status `STATED` | `p.3 (Sec 4)`, `p.6 (Sec 7)`, and `p.10 (B50)` state only "consent records"; `purpose` is never stated (admitted in Note) | invented |
| ENT-19 | States `Data source: Import` with Status `STATED` | `p.3 (Sec 4)`, `p.4 (Sec 5 RG3)`, and `p.6 (Sec 7)` never state master data lookups come from import | invented |
| ENT-20 | States `Data source: Import` with Status `STATED` | `p.4 (Sec 5 RG3, RG7)` and `p.6 (Sec 7)` never state UI translations come from import | invented |
| FR-06 (also FEA-06, Permissions ROL-05) | Assigns `shortlist/bookmark history` to Candidate (`MOD-02`, `ROL-05`) and lists only "candidate activity log" | `p.3 (Sec 4 Tier 2)` specifies "Shortlist and bookmark history for employers and recruiters" and "Candidate activity log: login, profile update, and resume download events" | wrong meaning |
| ACT-05 | Note says Candidate "Covers permanent/temp candidates and gig workers"; Goal includes applying for gigs | `p.2 (Sec 2)` says "Gig workers have a separate profile from permanent and temporary candidates"; no separate Gig Worker actor row exists | wrong meaning |
| FR-29 | Acceptance criterion requires analytical objects to "follow the stated naming prefix" | `p.4 (Sec 5 RG8)` says only "Analytical objects are prefixed to distinguish them from transactional tables" and states no prefix string | wrong meaning |
| NFR-SCA-01 | Records "10 million candidate profiles (full scale); 1 million candidate profiles (laptop scale)" under `N1.1 Total users` | `p.2 (Sec 1)` and `p.5 (Sec 6)` give candidate profile counts, not total users (omits employers, recruiters, consultants, admins, TPOs, guests) | wrong meaning |
| WF-01 | Omits "login" and marks Status `STATED` while Note mentions self-assessment conflict with `p.3` | `p.2 (Sec 2)` lists "Candidate registration, login, profile building, resume creation, and self-assessment" vs `p.3 (Sec 4 Tier 2)` | wrong meaning |
| FEA-04, FR-04, ENT-10 | Marked `STATED` (and `FR-04` Priority `Should`) despite Note saying "Workflow on p.2; Tier 2 domain on p.3" | `p.2 (Sec 2)` lists "resume creation" as a core workflow while `p.3 (Sec 4 Tier 2)` lists "Resume versions and templates" as expected (same conflict marked `CONFLICTING` for `FEA-05`/`12`/`28`) | wrong meaning |
| ENT-40 | Tags "Community post and reaction" (`id, user_id, content, reaction_type`) as Sensitivity `Public` | `p.4 (Sec 5 RG6)` defines `Personal` as data that "identifies a person and requires access control and audit" | wrong meaning |
| NFR-SEC-03 | Leaves Requirement and Status as `NOT STATED` | `p.4 (Sec 5 RG6)` mandates "encryption, tokenisation, or masking" for Sensitive data (only in-transit vs at-rest scope is unstated) | wrong meaning |
| NFR-SCA-01 | Lists `10 million / 1 million candidate profiles` | Repeats the candidate profile volume figure already recorded in `NFR-SCA-03` | repeated |
| NFR-CMP-06 | Bundles "Append-only audit trail of sensitive actions" and "access/audit test results" | Partially repeats `NFR-SEC-04` (audit log) and `NFR-SEC-05` (access-rule tests per module) | repeated |
| Sec 3–7 (Job categories) | Only alludes to some categories in Sec 2 prose; omitted from requirement tables and Sec 7 | `p.2 (Sec 2)` lists 6 additional job categories: General staffing (blue/grey/semi-white collar), Professional staffing (white collar IT/non-IT), Permanent full-time, Apprentice, Campus and fresher, Managed remote workforce | missing |
| Sec 3–7 (Sec 5 rules) | Not captured in requirement tables and omitted from Sec 7 ("Text left out" lists only `RG1, RG5, RG8`) | `p.4 (Sec 5)` requires deviation recording (reason and risk in schema justification doc), `RG2.1–2.3/2.5`, 10 `RG3` standard domains, `RG4.1–4.2` audit columns and soft/hard delete, `RG6` per-column tags, and `RG7.3` user-entered content language | missing |
| Sec 3–7 (Sec 6 sizing & generator) | Mentions only "Extrapolation required" (`NFR-SCA-03` Note) and generic "seed data generation" (Sec 7) | `p.5 (Sec 6)` requires a stated extrapolation model identifying which query degrades first and why, plus a synthetic data generator respecting schema, data-quality issues, and stated distributions | missing |
| ENT-35, ENT-07 (Sec 3.5 Relationships) | Both entities have zero rows in the Relationships table | `p.9 (B41)` requires "ledger entry to wallet"; wallet/error logs belong to platform entities | missing |
| ACT-01/02/04/09, WF step exceptions, 17 ENT stages (Sec 6) | 4 actor goals, 12 non-outage step exceptions (`WF-01.3, 02.1, 02.2, 03.1, 03.3, 04.1, 05.2, 06.2, 07.1, 10.1, 11.3, 11.5`), and 17 entity stages (`ENT-01, 05, 09–12, 14–16, 21, 24, 28, 29, 32, 36, 39, 41`) are `NOT STATED` with no rows in Section 6 | Present as unresolved gaps in the output tables | missing |
| Sec 6 (Uncaught source conflicts) | No rows logged for 4 source conflicts | `p.2` vs `p.3` conflicts on resume creation and job search/application history; `p.6` splits "referral tracking" (`MOD-02`) vs "referral events" (`MOD-10`); `p.8–10` vs `p.11 (B62–B64, B67–B69, B71–B73, B75–B77)` conflicts on Member A/B/C module ownership in Phase 5 | missing |
| Sec 8 (Words and short forms) | Lists 10 terms only | Omits 16 short forms/special terms used in Sections 1–6: `RBAC, RPO, UTC, SLA, WCAG, DPDP, GDPR, PCI, OTP, SSO, MFA, FAQ, p50/p95/p99, TGL, idempotency, append-only` | missing |

Part D.

1. **Sections 3 & 7 (Lost source requirements)**: Add explicit FR/BR/NFR rows (or document them with justification in Section 7 if out of scope for analysis) for the 6 missing job categories from `p.2 Sec 2`, the omitted `p.4 Sec 5` rules (`RG` deviation rule, `RG2.1–2.3/2.5`, the 10 missing `RG3` field domains, `RG4.1–4.2` audit columns and soft/hard delete, `RG6` per-column classification, `RG7.3` user-entered content language), and the 2 `p.5 Sec 6` requirements (extrapolation model naming the first degrading query and why; synthetic data generator covering data-quality issues and distributions).
2. **`FR-10`, `ENT-05`, `ENT-19`, `ENT-20` (Citations and invented attributes)**: Add `p.6 (Sec 7), p.8 (B24, B27)` to `FR-10`'s `Source` cell for `permissions`; remove `purpose` from `ENT-05` Key attributes (or mark `purpose` as `INFERRED` pending `GAP-24`); change `Data source: Import` in `ENT-19` and `ENT-20` to `NOT STATED` (or mark `INFERRED` with reason).
3. **`FR-06`, `FR-29`, `ACT-05`, `WF-01`, `FEA-04`/`FR-04`/`ENT-10`, `NFR-SCA-01`, `ENT-40`, `NFR-SEC-03` (Meaning and status fixes)**: Update `FR-06` and `Permissions` (`ROL-06`/`ROL-07`) to attribute shortlist/bookmark history to employers and recruiters and add the 3 activity log events (`login, profile update, resume download`); remove `"stated"` from `FR-29`'s AC and log the missing prefix convention in Section 6; add a separate `Gig worker` actor (`ACT-20`) and remove gig workers from `ACT-05`; add `"login"` to `WF-01` and switch `WF-01`, `FEA-04`, `FR-04`, `ENT-10` to `CONFLICTING`; set `NFR-SCA-01` (`N1.1 Total users`) to `NOT STATED` (keeping candidate-profile scale only in `NFR-SCA-03`); change `ENT-40` Sensitivity to `Personal`; state in `NFR-SEC-03` that encryption/tokenisation/masking is required for Sensitive data while marking only transit-vs-rest scope `NOT STATED`.
4. **Sections 3.1 & 3.3 (Atomicity, ACs, and workflow exceptions)**: Split the 24 bundled requirement rows (`FR-01, 03, 06–08, 10–13, 16, 18–24, 26–28`, `BR-01`, `BR-14`, `NFR-CMP-06`, `NFR-SEC-05`) into one requirement per row; rewrite partial ACs on `FR-06, FR-11, FR-13, FR-22, FR-24, FR-26, FR-27, FR-29` so every requirement has a verifiable pass/fail criterion; add concrete failure/outage exceptions (or explicit gap links) to `WF-03`, `WF-04`, `WF-09`, and `WF-10`.
5. **Sections 3.5, 6, and 8 (Relationships, gaps, conflicts, glossary)**: Add relationships for `ENT-35` (wallet/ledger to account/organisation and payments) and `ENT-07` in Section 3.5. Add GAP rows in Section 6 for `ACT-01/02/04/09` goals, the 12 non-outage `NOT STATED` workflow step exceptions, the 17 `NOT STATED` entity stages, `NFR-SCA-01` total users, and the 4 uncaught source conflicts (resume creation `p.2` vs `p.3`, job search/app history `p.2` vs `p.3`, referral ownership `MOD-02` vs `MOD-10`, and Phase 5 `Member A/B/C` reassignment `p.8–10` vs `p.11 B62–B77`). Add the 16 missing terms (`RBAC, RPO, UTC, SLA, WCAG, DPDP, GDPR, PCI, OTP, SSO, MFA, FAQ, p50/p95/p99, TGL, idempotency, append-only`) to Section 8.