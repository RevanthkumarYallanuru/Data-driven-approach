# Phase 1 · Step 5 (Business Workflow Analysis) — Prompt 1 OSG Review

Independent review of the exact unchanged mentor reference OSG (`1 Output schema graph (OSG).docx`) using `2 OSG scorecard.xlsx` and `Talentra-Database-Design-Hackathon-Docket.pdf`. No files were modified. No score, colour, or decision is given.

---

## Part A (`Checks!I2:K18`, 17 tab-separated lines, no header, no check IDs)

```tsv
10	10	All met
29	34	F3/F5/N3 miss idempotency, stored-vs-referenced boundary, sync conflict rule, concurrency lock.
60	60	All met
		NEEDS PEOPLE
		NEEDS PEOPLE
58	60	N2.6 (audit evidence) and N3.4 (audit log) overlap in scope.
		NEEDS TRIAL RUN
23	60	37 free-text sub-params lack fixed list, unit, or format (e.g., F3.1-F3.6, N2.1-N2.3, N5.6).
60	60	All met
18	18	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
7	10	Unanswered: idempotency (Q8), boundary ownership/sync conflicts (Q9), concurrency locking mechanism (Q10).
		NEEDS TRIAL RUN
58	60	N4.2 (WCAG accessibility) and N4.4 (clicks/seconds) are UI-only for DB modeling.
10	10	All met
9	10	N5.6 (Tenant limits) omits explicit number and unit.
```

---

## Part B (`Counts!D2:D23`, G1–G22 independently recounted from OSG)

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

---

## Part C — Unmapped Sentences (Check 1.2) & Unanswered Reviewer Questions (Check 5.1)

### 1. Workflow / handoff / exception sentences from the Talentra Docket that fit nowhere cleanly (5 of 34 sampled)

1. **External gig fulfilment handoff & reconciliation contract (p.2, Sec 2 — Gig Work):** *"Once a gig application is accepted, fulfilment happens in an external system. The platform stores the handoff reference and reconciles status; it does not run fulfilment itself."* While F3.3/F2.3 can list the step and external actor, no sub-parameter captures ownership boundary (platform vs. external system) or reconciliation contract.
2. **External earnings integration boundary (p.2, Sec 2 — Gig Work):** *"Earnings figures (estimated, total, and projected) are sourced from the external fulfilment system and must be modelled as an integration boundary."* F5.5 only tags a single coarse value (`External system`); there is no field for stored-vs-referenced split or source-of-truth authority.
3. **Database concurrency / locking enforcement mechanism (p.4, Sec 5 — Rule group 2):** *"Concurrency and licence limits must be enforced by the database through constraints or transactional locking, not only by the application. The design must state which mechanism is used."* F4 captures policy condition/outcome, not locking or constraint enforcement mechanism.
4. **Legacy sync direction and conflict resolution rule (p.5, Sec 6 — Integration Boundaries):** *"Legacy job and candidate systems: a source of migration and periodic sync. Participants must define the sync direction for each field and the rule for conflicts."* No sub-parameter exists for sync direction or field-level conflict rules.
5. **Idempotency / duplicate-event prevention across external handoffs (p.5, Sec 6 — Integration Boundaries):** *"Idempotency: how duplicate events are prevented"* (required for all 9 external boundaries). No sub-parameter in F3, F4, F5, or N1–N5 captures idempotency keys or deduplication semantics.

*(Note: 29 of the 34 sampled sentences map cleanly to existing F1–F5/N1–N5 sub-parameters, covering all 10 Core Workflows, gig request/application/rating rules, actor privilege/blocking rules, login device limits, session revocation, append-only wallet/payment/download ledgers, non-overlapping subscriptions, payment gateway non-storage rule, and optional geolocation.)*

### 2. Phase 1 · Step 5 Business Workflow Reviewer Questions (7 answered / 10 asked)

| # | Reviewer Question | Answered by Filled OSG? | Where / Why Not |
|---|---|---|---|
| Q1 | What are all core end-to-end workflows, what event triggers each, and what is the terminal end state? | **Yes** | F3.1, F3.2, F3.6 |
| Q2 | Which actor executes each workflow step, which feature supports it (or is it `Manual`), and where do role handoffs occur across steps? | **Yes** | F3.3 (`Actor`, `Feature`, ordered `WF-xx.y` rows) |
| Q3 | What are the decision branches and both pass/fail outcomes at gates (e.g., employer accepting/declining a consultant request; requester accepting/rejecting a gig bid)? | **Yes** | F3.4 (`Decision`: condition and both paths) |
| Q4 | What happens when a step fails (e.g., external gig fulfilment unavailable, payment gateway down, or device limit hit at login)? | **Yes** | F3.5 (`Exception`) |
| Q5 | Which business rules, conditions, and exceptions govern each workflow step (recruiter company scoping, candidate blocking, non-overlapping gig windows)? | **Yes** | F4.3–F4.6 + Section 5 links |
| Q6 | Which external system actors participate in workflows and what is each actor's type (`Person`, `External system`, `Scheduled job`)? | **Yes** | F2.2, F2.3 |
| Q7 | What are the exact role permissions (`View`/`Create`/`Edit`/`Approve`/`Delete`) on each feature invoked by a workflow? | **Yes** | F2.5 Permissions table |
| Q8 | For external boundary handoffs, what is the idempotency / duplicate-event prevention mechanism so retried callbacks do not double-charge wallets or duplicate gig assignments? | **No** | No sub-parameter captures idempotency or deduplication |
| Q9 | Across external boundaries (gig fulfilment, payment gateway, legacy sync), which system is source of truth, which fields are stored vs. referenced, and what is the sync direction/conflict rule? | **No** | F5.5 only allows one coarse `Data source` enum |
| Q10 | At concurrent workflow gates (device limit at login, licence seat allocation, non-overlapping subscriptions/gigs), what database locking or constraint mechanism guarantees atomicity? | **No** | F4 records rule policy, not locking/constraint mechanism |

---

## Part D — Top 5 Step 5 Filling Instructions (OSG & Scorecards Remain Unchanged)

1. **Encode integration boundary details inside existing F3.5 and F4.3–F4.6 rows with a consistent Note tag.** Because the OSG has no dedicated Integration Boundary table, record `Owner / Stored-vs-Referenced / Failure behaviour / Idempotency / Sync conflict` inside `Exception` (F3.5) and `Note` columns on the corresponding external-system workflow step and `BR-*` rules, and flag every unspecified Docket decision as `NOT STATED` in Section 6 (`Gaps to close`).
2. **Model every cross-actor handoff explicitly as consecutive `WF-xx.y` rows.** Never collapse multi-actor workflows (e.g., Candidate → Recruiter → Employer → External Gig Fulfilment System) into one step; switch the `Actor` ID (`ACT-*`) explicitly at every handoff and mark external-system or manual steps accurately (`Manual` vs. `FEA-*`).
3. **Always populate both branches in F3.4 `Decision` and failure paths in F3.5 `Exception`.** For every gate (verification, consultant request accept/decline, gig accept/reject, login device limit check, wallet credit check, block-list visibility filter), state the exact condition, true path, false path, and what happens when the step fails or the external boundary is unavailable.
4. **Capture append-only and concurrency-sensitive rules as explicit `BR-*` rows linked in Section 5.** Put ledger immutability (wallet/payment/download/view history), audit-log append-only rules, non-overlapping subscription/gig windows, and login device-limit counting in Section 3.4 `Business rules` (with exact Docket references), link every governing `BR-*` to its `FEA-*` in Section 5, and note any missing DB mechanism (`NOT STATED` / participant decision) in Section 6.
5. **Distinguish `N2.6` (audit evidence) from `N3.4` (audit log) and log Docket gaps rigorously.** Keep `N3.4` strictly for runtime security actions logged in the audit trail (logins, device revocations, limit-exceeded attempts, sensitive actions) and `N2.6` for compliance reports/records an auditor would request; log Docket conflicts (e.g., missing Sections 8, 10, 12; Phase ownership mismatches; Core Workflows vs. Tier 2) as `CONFLICTING` in `Status` with a matching `GAP-*` row.