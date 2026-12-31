Part A.
```
2697	2697	All met
140	145	Missing live external services (p.2), RG6 Public/Internal/Personal definitions (p.4), Sec 6 boundary table (p.5).
29	29	All met
		NEEDS PEOPLE
149	187	FEA-06, FEA-07, FEA-08, FEA-10, FEA-11, FEA-13, FEA-18, FEA-20, FEA-22, FEA-24 and 28 more.
42	60	Missing: SCD, PDF, IT, A/AA/AAA, masking, sentinel value, enumeration, lookup table, foreign key, check constraint and 8 more.
		NEEDS PEOPLE
35	35	All met
10	20	Missing actor goals, role permissions, unconflicted modules, scalability, compliance, security, UX, multi-tenancy, workflow exceptions, entity stages.
49	50	FR-06 (referrer/referred, status, referral events wording not at cited p.3/p.4).
237	242	BR-48, BR-49, FEA-08, FR-08, ENT-45 overlap existing items.
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
45	50	FEA-06, FR-02, FR-06, ENT-24, ENT-36.
6	6	All met
89	90	Uncaught conflict: consultant openness dual ownership (MOD-03 vs MOD-08).
33	35	FR-26 (body limit NOT STATED), FR-29 (prefix and KPIs await gaps).
1	3	NFR-CMP-04, NFR-MT-06 lack number and unit (other measurable NFRs NOT STATED).
55	60	WF-03, WF-04, WF-08, WF-09, WF-10 have zero stated exceptions.
242	242	All met
242	242	All met
3	3	All met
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
10	10
11	11
6	6
49	49
48	48
15	15
1	1
3	3
5	5
2	2
4	4
0	0
242	242
199	199
16	16
27	27
50	50
```

Part C.

| ID | What the document says | What the source says | Type |
|---|---|---|---|
| FR-06 | AC states `referral events persist referrer, referred party, and UTC timestamp` and `course enrolments link to candidate profile with status` (cites p.3, p.4 RG10). | p.3 Tier 2 lists `referral tracking` and `course enrolments` without those attributes; p.4 RG10 covers ledgers, subscription periods, and download/view history only; `referral events` wording appears on p.6 MOD-10 (not cited). | invented |
| FEA-06 | Assigns `referral events` to `MOD-02` with Status `STATED` (cites p.3, p.6). | p.6 assigns `referral tracking` to `Profile` (MOD-02) and `referral events` to `Notifications, preferences and community` (MOD-10), conflicting with the single-owner rule (logged in GAP-43). | wrong meaning |
| FR-02 | AC requires every UI key to resolve "to one row per supported language with defined fallback" and calls "never showing keys to users" out of scope without citing p.2. | p.4 RG7 says "one row per key and language, and fallback to the default language" (fallback exists for missing language rows); p.4 RG3 states "Keys are never displayed to users." | wrong meaning |
| ENT-24 | Sets `Data source` to `External system` for all of `Gig assignment and handoff` (`gig_application_id, handoff_ref, start_at, end_at, reconciled_status`). | p.2 Sec 2 and p.5 Sec 6 state the platform stores the handoff reference and assignment window internally and reconciles status from the external fulfilment system (mixed source). | wrong meaning |
| ENT-36 | Sets `Data source` to `User entry` for `Payment order, invoice, and refund` (`gateway_ref, status, amount, currency_code`). | p.5 Sec 6 states transaction references and payment status come from the external payment gateway (mixed user/platform and external source). | wrong meaning |
| FR-26 | AC states stored payload "does not exceed the audit body length limit (maximum audit body length is NOT STATED; see GAP-50)". | p.5 Sec 6 says "Does not store message bodies longer than required for audit" with no numeric limit, leaving the AC untestable as written. | wrong meaning |
| FR-29 | AC embeds "exact prefix string awaits GAP-40" and "specific KPI checks await missing Section 8; see GAP-14". | p.4 RG8 requires prefixing without specifying the prefix string, and Section 8 is absent from the PDF. | missing |
| MOD-03, MOD-08, Section 6 | Marks `MOD-03` as `STATED` and omits any gap for `consultant openness` dual ownership (only logs referral conflict in GAP-43). | p.3 Tier 1 places `consultant openness` under `Job requirement lifecycle` (MOD-03), while p.6 also lists `consultant openness` under `Sourcing and consultant requests` (MOD-08), conflicting with p.6's single-owner rule. | missing |
| Section 3.5 Entities (B36) | No `Revocation event` entity exists in Table 14 (mentioned only in FR-20). | p.9 B36 explicitly lists "licences, seats, devices, sessions, login attempts and revocation events" as entities to identify. | missing |
| Section 3.5 / Section 5 (`ENT-09`, `ENT-33`, identity token) | No entity or attribute holds national identity verification outcome and token (only ACT-11 mentions it). Section 5 omits `ENT-09` (profile completion score) and `ENT-33` (shortlist) from `FEA-06`. | p.5 Sec 6 requires storing identity verification outcome and token; p.3 Tier 2 includes profile completion scoring and shortlist history under `FEA-06`'s scope. | missing |
| FEA-04, FR-04, FEA-05, FR-05, FEA-08, FR-08, FEA-12, FR-12, FEA-28, FR-28 | Sets `Priority: Must` for all 5 conflicting items despite `Status: CONFLICTING`. | p.2 lists these in core workflows, whereas p.3 Tier 2 defines them as "should be modelled, or the omission must be justified". | wrong meaning |
| BR-23, BR-24, BR-25, BR-26, BR-38, BR-39, BR-41 | Labels include sub-numbers `(RG2.1)`, `(RG2.2)`, `(RG2.3)`, `(RG2.5)`, `(RG4.1)`, `(RG4.2)`, `(RG7.3)`. | p.4 Sec 5 uses unnumbered bullet points under RG2, RG4, and RG7 (no `.1`/`.2`/`.3`/`.5` numbering). | invented |
| BR-48 | Restates employer sub-role out-of-scope rule separately from `BR-21` to add the extension-plan documentation clause. | p.2 Sec 3 states both in one paragraph. | repeated |
| BR-49 | Restates database/access-layer privilege enforcement separately from `BR-07` to add "describe where and how". | p.2 Sec 3 states both in one bullet. | repeated |
| Section 7 (row 2) | Lists "(seed data, panel defence, UI out of scope, ETL out of scope)" and omits live external service integration. | p.2 Sec 1 Scope explicitly lists "integrating with live external services" as out of scope. | missing |
| BR-40 | Lists only the four class names (`Public`, `Internal`, `Personal`, `Sensitive`) without the access definitions of `Public`, `Internal`, and `Personal`. | p.4 Sec 5 RG6 defines each class ("may be shown without restriction", "available to staff and to the owning organisation", "identifies a person and requires access control and audit"). | missing |
| Section 6 / BR | Logs missing boundary values in `GAP-18` but omits the requirement to document the 5-column integration boundary table reviewed at the panel. | p.5 Sec 6 states "Participants must document these in a table, and the table is reviewed at the panel." | missing |
| WF-03, WF-04, WF-08, WF-09, WF-10 (and 9 steps elsewhere) | All steps in `WF-03`, `WF-04`, `WF-08`, `WF-09`, and `WF-10` have `NOT STATED` exceptions (17 of 25 steps total). | Source does not define failure/exception handling for these workflows (logged in GAP-18 and GAP-36). | missing |
| NFR-CMP-04, NFR-MT-06 | Listed as active requirements without numeric values and units (retention months/years; max users/devices per plan). | Source omits numeric retention durations and numeric per-plan limits (logged in GAP-25 and GAP-47). | missing |
| Section 8 | Defines 42 terms, omitting 18 special terms/short forms used in Sections 1–7 (`SCD`, `PDF`, `IT`, `A/AA/AAA`, `masking`, `sentinel value`, `enumeration`, `lookup table`, `foreign key`, `check constraint`, `fixed-precision decimal`, `partitioning`, `reporting mart`, `buffer cache hit ratio`, `query plan`, `threat model`, `multi-tenancy`, `data dictionary`). | Terms are used directly in the document or drawn from the source without entries in Section 8. | missing |
| Section 5 (`FEA-23`, `FEA-24`, `FEA-25`) | Links platform-wide subscriptions, wallet/payments, and profile downloads solely to `BRQ-04` (gig and project-based work as primary revenue category). | p.2–3 covers wallets, subscriptions, and profile downloads across postings, downloads, and outreach generally, not only gig work. | wrong meaning |
| FEA-08, FR-08, ENT-45 | `FEA-08`/`FR-08` application history overlaps `FEA-09`/`FR-09` (both use `ENT-18`); `ENT-45` login events overlap `ENT-47` login history. | p.3 lists Tier 2 job search/application history and candidate activity log as separate bullets, creating overlap with Tier 1 items in the document. | repeated |
| ACT-01..04, 09; 17 ENT rows; NFR-SEC-03 | Actor goals `NOT STATED` (5 actors), entity lifecycle stages `NOT STATED` (17 entities), encryption transit vs rest `NOT STATED`. | Source does not state these values (logged in GAP-37, GAP-38, and GAP-27). | missing |

Part D.

1. **`FR-06`, `FEA-06`, `MOD-03`, `MOD-08`, and Section 6 (`GAP-43`, new `GAP-51`)**: Remove unstated attributes (`referrer`, `referred party`, course enrolment `status`) from `FR-06` or explicitly mark them inferred; change `FEA-06` wording from `referral events` to `referral tracking` (matching p.6 MOD-02), set `FEA-06` Status to `CONFLICTING` (referencing `GAP-43`), and add `p.6 (Sec 7)` if citing `referral events`. Re-tag `MOD-03` as `CONFLICTING` and add `GAP-51` for the `consultant openness` dual-ownership conflict between `MOD-03` (p.3 Tier 1) and `MOD-08` (p.6).
2. **`FR-02`, `FR-26`, and `FR-29` (Acceptance criteria)**: Rewrite `FR-02` AC to state "Each row stores a unique `(ui_key, language_code)` pair with a defined fallback to the default language when a language row is missing" and cite `p.2 (Sec 1 Scope)` for UI display being out of scope. Rewrite `FR-26` AC to test only the verifiable structural rule ("delivery status records store metadata without unbounded message body fields; numeric audit body limit awaits GAP-50") and keep the missing threshold in `GAP-50`. Rewrite `FR-29` AC to separate testable structural rules (consistent prefix, fact-to-dimension FK, aggregate-to-fact link) from missing Sec 8 KPIs (`GAP-14`) and prefix string (`GAP-40`).
3. **`ENT-24`, `ENT-36`, Table 14 (Data entities), and `Section 5 Links`**: Change `ENT-24` and `ENT-36` `Data source` to reflect mixed origin (internal assignment/order plus external fulfilment status / payment gateway response). Add a `Revocation event` entity (p.9 B36) and capture `identity verification outcome and token` (p.5 Sec 6). Update `Section 5` to link `ENT-09` (profile completion score) and `ENT-33` (shortlist) to `FEA-06`, and avoid linking platform-wide `FEA-23..25` solely to gig revenue `BRQ-04`.
4. **Row atomicity (Sections 3.1, 3.5, 4), deduplication (`BR-48`, `BR-49`), and `RGx.y` labels**: Split compound multi-domain rows (`FEA-06`/`FR-06`, `FEA-10`/`FR-10`, `FEA-20`/`FR-20`, `FEA-24`/`FR-24`, `FEA-26`/`FR-26`, `ENT-28`, `ENT-32`, `ENT-34`, `ENT-35`, `ENT-36`, `ENT-39`, `ENT-40`, `ENT-41`, `ENT-43`, `NFR-CMP-06`, `NFR-SEC-05`) into single-requirement rows. Merge `BR-48` into `BR-21` and `BR-49` into `BR-07`, and remove fabricated sub-numbers `(RG2.1/2.2/2.3/2.5, RG4.1/4.2, RG7.3)` from `BR` labels so they match p.4 (`RG2`, `RG4`, `RG7`).
5. **Missing source clauses (`BR-40`, `Section 7`, `Section 6`), `Section 8` glossary, and `Section 2` recount**: Add the p.4 RG6 access definitions for `Public`, `Internal`, and `Personal` to `BR-40`; add "integrating with live external services" (p.2 Sec 1 out of scope) to `Section 7`; record the p.5 Sec 6 requirement for a panel-reviewed 5-column integration boundary table; and add the 18 missing terms/short forms (`SCD`, `PDF`, `IT`, `A/AA/AAA`, `masking`, `sentinel value`, `enumeration`, `lookup table`, `foreign key`, `check constraint`, `fixed-precision decimal`, `partitioning`, `reporting mart`, `buffer cache hit ratio`, `query plan`, `threat model`, `multi-tenancy`, `data dictionary`) to `Section 8`. Recount `Section 2` (`Q1`–`Q23`) after all edits.