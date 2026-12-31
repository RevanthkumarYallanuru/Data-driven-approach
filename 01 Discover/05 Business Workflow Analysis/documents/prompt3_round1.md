# Prompt 3 Independent Review — Phase 1 · Step 5 (Business Workflow Analysis) v1.0
Reviewed by: `Gemini Helium` (strict independent reviewer; different model from Prompt 2 analyst `Gemini Neon`).
Files read: `7 Prompt 3 - score the output document.docx`, `5 Business Workflow Analysis - Talentra v1.0.docx`, `6 Output document scorecard.xlsx`, `Talentra-Database-Design-Hackathon-Docket.pdf`. No files were modified.

Note: No overall score, colour, or decision is given per Prompt 3 Rule 8.

## Part A (`Checks!I2:K24`, 23 tab-separated lines: `Met\tOut of\tEvidence`)
```text
2820	2820	All met
98	98	All met
29	29	All met
		NEEDS PEOPLE
45	50	FR-06, FR-24, FEA-06, FEA-24, FEA-18 bundle multiple domains/actions in one row
65	66	GB used in Section 8 text without its own glossary entry
		NEEDS PEOPLE
35	35	All met
9	10	17 entities lack lifecycle stages (GAP-38); external outage rules open (GAP-18)
50	50	All met
243	243	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
48	50	WF-07.2 narrows blocking to ACT-07 only; WF-10.1 narrows tickets/FAQs to ACT-05 only
6	6	All met
57	59	NFR-SEC-01 (OTP/SSO/MFA) and NFR-SEC-05 (attack classes) NOT STATED without GAP rows
33	35	FR-26 (GAP-50 audit body limit) and FR-29 (GAP-40 prefix, GAP-14 KPIs) lack full pass/fail
1	3	NFR-CMP-04 (retention duration) and NFR-MT-06 (plan limits) lack numbers and units
58	59	WF-09 lacks runtime failure exception; 25/39 steps have partial NOT STATED exceptions
243	243	All met
243	243	All met
1	1	All met
		NEEDS TRIAL RUN
```

## Part B (`Counts!C2:D24`, 23 tab-separated lines: `Stated\tRecounted`)
```text
11	11
0	0
29	29
35	35
8	8
20	20
10	10
12	12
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
243	243
197	197
16	16
30	30
57	57
```

## Part C (Wrong / Defective Items)
| ID | What the document says | What the source says | Type |
|---|---|---|---|
| `NFR-SEC-01` | Note states `OTP/SSO/MFA not stated.` with no `GAP-XX` reference | Docket p.11 (`B78`) mentions password hashing only; OTP/SSO/MFA are unstated | missing |
| `NFR-SEC-05` | Note states `Specific attack classes beyond access/session/credential controls are not stated.` with no `GAP-XX` reference | Docket p.11 (`B78`) names access control, audit trail, password hashing, and session controls only | missing |
| `WF-07.2` | Actor listed as `ACT-07` (`Recruiter`) only | Docket p.2 (Sec 3) and p.10 (`B59`): blocked party may be an employer, recruiter, or consultant (`ACT-06`, `ACT-07`, `ACT-08`) | wrong meaning |
| `WF-10.1` | Actor listed as `ACT-05` (`Candidate`) only | Docket p.2 (Sec 2): support tickets and FAQs are platform-wide workflows, not restricted to candidates | wrong meaning |
| `WF-12.2` | Actor listed as `ACT-05` (`Candidate`) only | Docket p.3 (Sec 4) and p.4 (Sec 5 RG9): device registration/login applies to any licensed user | wrong meaning |
| `FR-06` / `FEA-06` | Bundles 6 Tier 2 domains in a single row (course enrolments, profile completion score, view history, activity log, shortlist/bookmark history, referral tracking) | Docket p.3 (Sec 4 Tier 2) lists distinct data domains separately | wrong meaning |
| `FR-24` / `FEA-24` | Bundles payment orders, statuses, invoices, refunds, wallet balances, and append-only ledger entries in one row | Docket p.3 (Sec 4 Tier 1) and p.4 (Sec 5 RG10) list distinct financial entities and rules | wrong meaning |
| `FR-26` | Acceptance criterion defers numeric audit message body limit to `GAP-50` | Docket p.5 (Sec 6) states no numeric length limit | missing |
| `FR-29` | Acceptance criterion defers analytics object prefix to `GAP-40` and KPIs to `GAP-14` | Docket p.4 (Sec 5 RG8) gives no prefix string; Section 8 (KPIs) is missing from the PDF | missing |
| `WF-09` (`WF-09.1`, `WF-09.2`) | Runtime failure/outage handling is `NOT STATED` (`GAP-18`/`GAP-36`); only default-language fallback and message-body prohibition appear | Docket p.5 (Sec 6) leaves messaging-provider failure behaviour as a participant decision | missing |
| `GB` (Sec 8 glossary) | Used inside Section 8 definitions (`16 GB / 32 GB`, `512 GB free SSD space`) with no standalone `GB` row | Docket p.5 (Sec 6) uses `GB` | missing |

## Part D (Top 5 Most Useful Fixes)
1. **Log the two unlogged `NOT STATED` notes in Section 6 (`5.3`):** Add `GAP-58` for `NFR-SEC-01` (OTP/SSO/MFA requirement) and `GAP-59` for `NFR-SEC-05` (additional threat/attack classes beyond access, session, credential, and audit controls), and cite them in the `Note` column of Section 4.3.
2. **Broaden single-actor narrowing in `WF-07.2`, `WF-10.1`, and `WF-12.2` (`5.1`):** Update `WF-07.2` actor to `ACT-06 / ACT-07 / ACT-08` (employer, recruiter, consultant), `WF-10.1` to `All users / ACT-05 (example)`, and `WF-12.2` to `Any licensed user (ACT-03/05/06/07/08, pending GAP-55)`.
3. **Add `GB` to Section 8 glossary (`2.3`):** Add a single row `GB | Gigabyte; storage/memory unit referenced in the Docket p.5 (Sec 6) laptop specification.`
4. **Tighten `WF-09` exception & note `Table 10` exception column limitation (`6.3`):** Clarify in `WF-09.2` that delivery failure persists `Failed` status (as already shown in the `Decision` column) so the workflow has an explicit runtime failure path in addition to the external-outage gap reference (`GAP-18`).
5. **Decompose bundled Tier 2 / billing rows if aiming for strict atomicity (`2.2`):** Optionally split `FR-06`/`FEA-06` (6 distinct Tier 2 domains) and `FR-24`/`FEA-24` (payments vs invoices/refunds vs wallet ledger) into atomic single-requirement rows in v1.1 (note: this will change Q3/Q4/Q19–Q22 counts and require updating Section 2 and Section 9).

*(Note: `6.2` (`1/3`) and `6.1` (`33/35` for `FR-26` and `FR-29`) reflect genuine missing values in the Talentra Docket PDF; do **not** invent numbers—only resolve once Northbridge supplies `GAP-14`, `GAP-25`, `GAP-40`, `GAP-47`, and `GAP-50`.)*