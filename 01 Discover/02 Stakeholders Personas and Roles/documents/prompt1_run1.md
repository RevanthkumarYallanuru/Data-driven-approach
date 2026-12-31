### Part A (Checks 1.1 to 6.2 — 17 tab-separated lines: Met, Out of, Evidence)

```text
6	6	All met
38	46	38/46 fit; missing: sub-role extension plan, org hierarchy, credit/download action, RG6 sensitivity class, sync/conflict, boundary ownership/idempotency, effective-dating, tenant separation.
13	36	13/36 met; 23 bare/echo or unbracketed: P1.1/3/5-6, P2.1/3-6, P3.1/3-5, G1.1/4-6, G2.5, G3.1/3-6.
		NEEDS PEOPLE
		NEEDS PEOPLE
23	36	23/36 distinct; overlaps: P1.5/P2.3, P2.1/P3.1, P2.2/P3.2, P2.6, P3.6(=Source), G1.2/G2.5/G3.4, G1.5/G1.6; Table3.2 Roles held duplicates Sec5.
		NEEDS TRIAL RUN
13	36	13/36 met; 22 free-text/hybrid-name; P3.2 enum conflicts (diagram omits Regulator); P2.4 lacks frequency enum/unit.
35	36	35/36 met; G1.2 uses Talentra-specific "Consultant-open" (Rule 1 & Sec 2 also hardcode Talentra).
6	6	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
7	10	7/10 answered; unanswered: Q8 sub-role extension path, Q9 RG6 sensitivity/masking by role, Q10 org hierarchy & effective-dated recruiter mapping.
		NEEDS TRIAL RUN
32	36	32/36 used; P1.3, P1.4, P1.6 unused in DB/security phases; P3.6 duplicates Source metadata. ("Steps 2 to 6" undefined in attached files.)
6	6	All met
0	2	0/2 met; P2.4 (Frequency of use) and G1.6 (Licence/device limit) do not ask for number and unit.
```

*(Note on Check 1.3 vs 3.2: 1.3 includes `P3.2` because Table 3.3 explicitly explains its bracket options, and excludes `G3.1` because `RST-01` has no bracket. Check 3.2 includes `G3.1` because Rule 3 defines its sequential ID format, and excludes `P3.2` because the Page 1 diagram omits `Regulator` while Table 3.3 includes it.)*

---

### Part B (Counts G1 to G22 — recounted independently in the OSG)

```text
9
6
3
3
36
18
18
6
6
6
6
6
6
29
7
8
6
0
14
6
3
5
```

*(Notes on independent recount: **G16 = 8**, not 9 — the 8 fixed-enum sub-parameters are `P1.2, P1.4, P2.2, P3.2, G1.2, G2.3, G2.4, G2.6`; `Status` is a metadata column repeated on all 6 tables, not a sub-parameter, and its table cell is `[status]`. **G18 = 0**, not 10 — the Page 1 diagram subtitle says "10 Links (R1–R10)", but the PNG (`1980×936`, uncropped) and XML contain zero R1–R10 definitions; Section 5 only has 4 unlabelled columns linking from `Actor`. **G5/G6/G9/G14/G15** count the 36 numbered sub-parameters in the OSG graph; Table 3.2 additionally includes an unnumbered `Roles held` column `[ROL-01 or NOT APPLICABLE]` that duplicates Section 5.)*

---

### Part C (Unfit sentences & Unanswered reviewer questions)

#### 1. Check 1.2 Sample — 46 sentences (37 Docket PDF + 9 unique Phase 1 v1.2): 38 FIT, 8 UNFIT

**8 UNFIT sentences (no clean dedicated sub-parameter; unsure counted as not met):**

1. **Docket p.2, Sec 3 (Rules)** — *"Explicitly out of scope for this version: sub-roles inside an employer organisation (for example separate posting, interviewing, and pipeline roles). Note this in your design and explain how you would extend it later."*
   - **Why unfit:** `G1.4` (`Sub-role exclusion note`: `[note, if any]`) covers noting the exclusion, not a dedicated slot for the future extension mechanism/design.
2. **Docket p.3, Sec 4 (Tier 1)** — *"Account and organisation: account profiles, account administrators, account status, and organisation hierarchy"*
   - **Why unfit:** `G1.3` (`Parent / inherits`) is **role** hierarchy (`ROL-xx or None`), not **organisation** hierarchy (parent/child companies/accounts).
3. **Docket p.3, Sec 4 (Tier 1)** — *"Profile download history: which recruiter or employer downloaded which candidate profile, when, and under which credit deduction"*
   - **Why unfit:** `G2.3` has no `Download`/`Export` action, and `G2` has no sub-parameter for credit/quota deduction required per action (only `Audit required`).
4. **Docket p.4, Sec 5 (RG6)** — *"Internal: available to staff and to the owning organisation. Personal: identifies a person and requires access control and audit. Sensitive: includes national identifiers, tax identifiers, bank or payment references, and credentials. Requires encryption, tokenisation, or masking, with the approach stated in the security design note."*
   - **Why unfit:** `G2` has no data-sensitivity class (`Public/Internal/Personal/Sensitive`) or column-level masking/tokenisation/encryption visibility slot.
5. **Docket p.5, Sec 6 (External boundaries)** — *"Legacy job and candidate systems: a source of migration and periodic sync. Participants must define the sync direction for each field and the rule for conflicts."*
   - **Why unfit:** `P3` has no sub-parameter for sync direction per field or conflict-resolution rules.
6. **Docket p.5, Sec 6 (Required for each boundary)** — *"Data ownership: which system is the source of truth ... Idempotency: how duplicate events are prevented"*
   - **Why unfit:** `P3` captures trigger, data exchanged, and failure/outage impact, but has no sub-parameter for data ownership or idempotency.
7. **Docket p.8, Phase 2 (B34)** — *"Add keys and constraints for Organisation and account, including effective-dated recruiter mapping"*
   - **Why unfit:** Neither `G1` nor `G2` has an effective-dating / temporal validity sub-parameter (`valid_from` / `valid_to`) for actor-to-organisation or role assignments.
8. **Phase 1 v1.2 p.25, Sec 4.5 (NFR-MT-03)** — *"Data separation: NOT STATED — Shared tables vs separate schemas vs separate databases not specified."*
   - **Why unfit:** Neither `G1` (`Scope`) nor `G2` (`Data / row scoping rule`) captures the multi-tenant isolation model (shared table vs separate schema vs separate DB).

**38 FIT sentences (compact audit trail):**
- *Docket PDF (30 fit):* p.2 Sec 1 platform stakeholder list → `P1.1/P1.2`; p.2 Sec 1 Northbridge operates legacy systems → `P1.1/P1.2`; p.2 Sec 1 low candidate retention/no single pipeline view → `P2.6/P1.3`; p.2 Sec 2 gig one-way bidding/accept-reject → `P2.5/G2.3/G3.3`; p.2 Sec 2 separate gig worker profile → `P2.1/P2.6`; p.2 Sec 2 favourite/blacklisted gig workers → `P2.5/G2.3`; p.2 Sec 2 requesters rate completed gigs → `P2.5/G2.3`; p.2 Sec 2 candidate registration/login/profile/resume/self-assessment → `P2.5/G2.2–G2.3`; p.2 Sec 2 sourcing & bulk outreach → `P2.5/G2.2–G2.3`; p.2 Sec 2 consultant sourcing request/accept/decline → `P2.5/G2.3`; p.2 Sec 2 blocking users/companies → `G2.2/G3.4`; p.2 Sec 3 nine listed actors → `P2.1/G1.1`; p.2 Sec 3 enforce privilege in DB/access layer → `G2.4`; p.2 Sec 3 recruiter own-company scoping → `G2.5/G3.3–G3.4`; p.2 Sec 3 consultant-open scoping → `G1.2/G2.5/G3.3–G3.4`; p.2 Sec 3 candidate blocking invisibility → `G3.2–G3.4`; p.2 Sec 3 recruiter cannot proxy-register candidates → `G3.2–G3.4`; p.2 Sec 3 every sensitive action audited → `G2.6`; p.4 Sec 5 RG4 append-only audit trail → `G3.2–G3.4`; p.4 Sec 5 RG4 retention in scheduled process → `P2.2/P3.2`; p.4 Sec 5 RG9 active session device limit + audit → `G1.5/G1.6/G2.6/G3.4–G3.5`; p.4 Sec 5 RG9 revoking device/session auditable → `G2.6`; p.5 Sec 6 payment gateway → `P3.1/P3.2/P3.4`; p.5 Sec 6 identity verification service → `P3.1/P3.2/P3.4`; p.5 Sec 6 company registration & tax verification → `P3.1/P3.2/P3.4`; p.5 Sec 6 gig fulfilment system → `P3.1/P3.2/P3.4`; p.5 Sec 6 messaging/notification providers → `P3.1/P3.2/P3.4`; p.5 Sec 6 social sharing → `P3.1/P3.2/P3.4`; p.5 Sec 6 mapping/geolocation service → `P3.1/P3.2/P3.4`; p.5 Sec 6 company review & salary data (reference, attribution, refresh) → `P3.1/P3.2/P3.4/P3.6`.
- *Phase 1 v1.2 (8 fit):* p.9 `STK-08` Gig workers inferred stakeholder → `P1.1/P1.2/Status/Note`; p.10 `ACT-19` Data retention scheduler → `P2.1–P2.3/P2.5/P3.1–P3.2`; p.11 `ROL-01..10` inferred RBAC roles → `G1.1/Status/Note`; p.13 `WF-03.2` / p.14 `WF-11.4` external outage handling `NOT STATED` → `P3.5`; p.24 `NFR-SEC-01` password sign-in/hashing, OTP/SSO/MFA unstated → `G1.5`; p.25 `NFR-MT-05` Account Admin as tenant admin → `P2.1/G1.1/G1.2/Sec 6 GAP`; p.25 `NFR-MT-06` licence max users/devices positive ints → `G1.6`; p.29 `GAP-45` separate Gig worker role question → `G1.1/Sec 6 GAP`.

#### 2. Check 5.1 — 10 Reviewer Questions (7 ANSWERED, 3 UNANSWERED)

**Unanswered (3):**
- **Q8:** *How will Talentra later extend its RBAC/schema design to support excluded sub-roles inside an employer organisation (posting, interviewing, pipeline)?*
  - **Why unanswered:** `G1.4` asks only for a `Sub-role exclusion note [note, if any]` — no sub-parameter or section asks for the future extension design required by Docket p.2 Sec 3.
- **Q9:** *Which data-sensitivity tier (`Public`, `Internal`, `Personal`, `Sensitive`) may each role access, and what masking, tokenisation, or encryption applies per role?*
  - **Why unanswered:** `G2` only has `Module / Feature` and `Data / row scoping rule`, with no slot for RG6 data classification or masking/encryption rules.
- **Q10:** *How are multi-tenant organisation hierarchies, tenant isolation, and effective-dated recruiter-to-company mappings governed over time?*
  - **Why unanswered:** `G1.3` covers *role* inheritance (`ROL-xx`), not parent/child organisations; neither `G1`, `G2`, nor Section 5 captures effective dates (`valid_from`/`valid_to`) or tenant separation strategy.

**Answered (7):**
- **Q1** (Stakeholders, types, concerns, influence, expectations, review/comm. needs) → `P1` (Sec 3.1).
- **Q2** (Person vs external system vs scheduled job actors, goals, frequency, tasks, pain points) → `P2` (Sec 3.2).
- **Q3** (Edge/system actor category, trigger, data exchanged, failure/outage impact) → `P3` (Sec 3.3).
- **Q4** (Roles, scope, parent/inherits hierarchy, employer sub-role exclusion note) → `G1` (Sec 4.1).
- **Q5** (Role × module/feature permissions, enforcement layer, row-scoping rule, audit required) → `G2` (Sec 4.2).
- **Q6** (Prohibited actions, guard/blocking conditions, violation outcomes, escalation/audit owner) → `G3` (Sec 4.3).
- **Q7** (Auth/session constraints and licence/device limits per role) → `G1.5`, `G1.6` (Sec 4.1) + `G3` (Sec 4.3).

---

### Part D (Top 5 Most Useful Fixes)

1. **Page 1 OSG Graphic (`image1.png`) & Section 5 (`Links`) — Clipping, Missing R1–R10 Links, and Enum/Column Mismatches**
   - **Problem:** Bottom borders of `G1/G2/G3` boxes cut right across `G1.5/G2.5/G3.5`, leaving `G1.6/G2.6/G3.6` outside the boxes; subtitle claims `10 Links (R1–R10)` with zero R-links drawn or tabulated anywhere (Section 5 has 4 unlabelled FK columns from `Actor`); `P3.2` in the graphic omits `Regulator`; `G2.3` says `Action` in the graphic vs `Permission` in Table 4.2; and Table 3.2 adds an unnumbered `Roles held` column absent from `P2` in the graphic.
   - **Exact change:** Increase Group B box heights in `image1.png` to enclose `G1.5–G1.6`, `G2.5–G2.6`, and `G3.5–G3.6`; add `Regulator` to `P3.2` in the graphic; align `G2.3` label to `Permission [View/Create/Edit/Approve/Delete]`; either drop `Roles held` from Table 3.2 (keep only in Sec 5) or add it to `P2` (updating Counts); and define/draw all 10 links `R1–R10` (`R1 ACT→STK`, `R2 ACT→ROL`, `R3 ACT→EDG`, `R4 ACT→RST`, `R5 ROL→ROL`, `R6 G2→ROL`, `R7 G2→MOD/FEA`, `R8 RST→ACT/ROL`, `R9 GAP→ID`, `R10 item→Source`) in both the diagram and Section 5.

2. **Sections 3 & 4 Brackets (`P1–G3`), `G1.2`, `P2.4`, `G1.6` — Instructional Brackets, Number+Unit Targets, and Project Neutrality**
   - **Problem:** 23 of 36 sub-parameters have bare/echo brackets or unbracketed IDs (`G3.1` has `RST-01` without brackets; `P1.1/P2.1/P3.1/G1.1` have unbracketed IDs); `P2.4` and `G1.6` do not ask for a number and unit; `G1.2` hardcodes Talentra-specific `Consultant-open` (and Filling Rule 1 / Sec 2 prompt hardcode `Talentra`).
   - **Exact change:** Bracket every ID (`[STK-01, sequential]`, `[RST-01, sequential]`, etc.); replace all echo brackets (`[concern]`, `[goal]`, `[data]`, `[outcome]`, etc.) with concrete prompts plus an example; change `P2.4` to `[numeric rate + unit, e.g., 5 times/day, or NOT STATED]` and `G1.6` to `[max users/licence (int); max devices/user (int), or NOT APPLICABLE]`; replace `Consultant-open` in `G1.2` with `[one of: Whole system, Organisation, Open pool / delegated, Self-only]` (mapping Talentra's consultant-open pool in Sec 8); and replace `Talentra` in Rule 1 and Sec 2 with `[project]`.

3. **Section 4 (`G1`, `G2`) — Missing Governance & Privilege Slots (Fixes Check 1.2 & Q8–Q10)**
   - **Problem:** No dedicated sub-parameter captures the employer sub-role future extension path (Q8), RG6 data-sensitivity tier and masking/tokenisation/encryption per role (Q9), organisation hierarchy / tenant isolation model (Q10), effective-dated recruiter mapping, or per-action credit deduction / `Download` & `Revoke` verbs.
   - **Exact change:** Rename `G1.4` to `Sub-role exclusion & extension note` (`[excluded sub-roles + how RBAC/schema extends later, or NOT APPLICABLE]`); add to `G2`: (a) `Data class & protection` (`[one of: Public, Internal, Personal, Sensitive] + masking/token/encrypt rule`), (b) `Validity / charge rule` (`[effective-dated window; credit deduction, or NOT APPLICABLE]`), and (c) clarify `Download`/`Revoke` mapping in `G2.3` (or add `Export/Revoke`); add `Tenant / org hierarchy note` to `G1` or `G2` (updating Counts G5/G7/G11–G16 accordingly).

4. **Section 3.3 (`P3`), Overlaps (`P2/P3`, `G1/G2/G3`), and Section 2 (`Q10`)**
   - **Problem:** `P3` omits Docket Sec 6 required fields (`Data ownership / source of truth`, `Idempotency`, legacy `sync direction / conflict rule`); `P3.6` duplicates Table 3.3's `Source` metadata column; `P2` and `P3` both capture `External system` and `Scheduled job` (risking double-counting in `Q10 = Q1+Q5+Q6+Q7+Q9`); and `P1.5/P2.3`, `G1.2/G2.5/G3.4`, `G1.5/G1.6` overlap.
   - **Exact change:** Replace `P3.6 Source reference` (keep `Source` as metadata only) with `Ownership, Sync & Idempotency` (`[source of truth; sync direction/conflict rule; duplicate-event guard, or NOT STATED]`); add a Filling Rule clarifying `P2` registers every actor once while `P3` holds edge/integration profiles only (and define `Q10` without double-counting `Q3+Q4` vs `Q6`); add short scope guards distinguishing `P1.5` (stakeholder outcome) vs `P2.3` (actor task goal), `G1.2` (role tier) vs `G2.5` (positive row filter) vs `G3.4` (negative blocking guard), and `G1.5` (auth/session expiry) vs `G1.6` (licence/device count cap).

5. **Tables 3.1–4.3 `Status` Cell & Alignment of Scorecard Metadata (`G16`, Check 5.3 `"steps 2 to 6"`)**
   - **Problem:** All six tables show `[status]` without listing the controlled enum options from Rule 4 (`STATED`, `INFERRED`, `CONFLICTING`), encouraging confusion with Rule 5 (`NOT STATED`, `NOT APPLICABLE`); scorecard `Counts!C17` (`G16`) states `9` fixed-enum sub-parameters instead of the `8` actually present; and `Checks!D16` references `"steps 2 to 6"`, which is undefined in the OSG/Docket.
   - **Exact change:** Replace `[status]` in all 6 tables with `[one of: STATED, INFERRED, CONFLICTING]`; add a Filling Rule note clarifying which downstream phases consume `P1.3, P1.4, P1.6` (stakeholder review/governance vs schema/RBAC/testing); and flag `G16` (`9` stated vs `8` actual) to the scorecard maintainer (without altering locked scorecard formulas/weights/targets) so either the OSG adds a 9th controlled sub-parameter (e.g., `P2.4` frequency enum or `G2` RG6 data class enum) or `G16` is reconciled to `8`.