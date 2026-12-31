Part A.
```
10	10	All met
26	45	Sections 1-3, 5-7 failed 19 items: out-of-scope, boundaries, DB/domain standards, UTF-8, deletion, sync, seed sizing, OLAP; see Part C
60	60	All met
		NEEDS PEOPLE
		NEEDS PEOPLE
50	60	N2.6/N3.4 (audit), N2.2/N2.3 (obligation/consent), N5.5/F2.5 (tenant admin/permissions), N5.6/F4.3 (limits), F3.5/N4.6 (failure/error)
		NEEDS TRIAL RUN
22	60	F1.1-F1.4, F1.6; F2.1-F2.2, F2.4, F2.6; F3.1-F3.6; F4.1, F4.3-F4.6; F5.1-F5.2, F5.4; N2.1-N2.6; N3.4-N3.5; N4.3, N4.5-N4.6; N5.2, N5.4-N5.6
60	60	All met
18	18	All met
		NEEDS TRIAL RUN
		NEEDS TRIAL RUN
6	10	Q5 out-of-scope; Q6 integration boundaries/sync; Q7 DB/column/enforcement standards; Q10 analytics/OLAP, DB engine, seed scale; see Part C
		NEEDS TRIAL RUN
59	60	F4.2 not clearly consumed by Steps 2 to 6
10	10	All met
9	10	N5.6 omits number and unit for user, storage, or usage limits
```

Part B.
```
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

Part C.

### Requirement sentences that fit nowhere (19 of 45 sampled from Sections 1–7)

*(Sampled 45 requirement sentences across pages 2–6 of `Talentra-Database-Design-Hackathon-Docket.pdf`: 26 fit a sub-parameter — 1 from §1, 10 from §2, 5 from §3, 5 from §4, 4 from §5, 1 from §6 — and 19 fit nowhere, listed below.)*

1. **p. 2, §1:** "It must support both transactional workflows and analytics at a scale of 10 million candidate profiles." — `N1.3` covers the 10 million record count, not the combined OLTP plus analytical workload requirement.
2. **p. 2, §1:** "Out of scope: building the user interface, integrating with live external services, loading the full 10 million profiles on a laptop (see Section 12), ETL and data migration (to be issued as a separate requirement)." — No section or sub-parameter captures explicit product/project out-of-scope exclusions (Section 7 records source text skipped during extraction, not scope exclusions).
3. **p. 2, §2:** "Once a gig application is accepted, fulfilment happens in an external system. The platform stores the handoff reference and reconciles status; it does not run fulfilment itself" — `F2.3` and `F5.5` tag an external system, but no sub-parameter captures external handoff boundaries and status reconciliation.
4. **p. 2, §2:** "Earnings figures (estimated, total, and projected) are sourced from the external fulfilment system and must be modelled as an integration boundary" — `F5.5` records data source as External system, but no sub-parameter models an integration boundary contract.
5. **p. 2, §3:** "Every privilege must be enforced in the database or the access layer, not only in the interface." — `N3.2` only offers `By role`, `By attribute`, or `Both`; it has no enforcement-layer field.
6. **p. 2, §3:** "Explicitly out of scope for this version: sub-roles inside an employer organisation (for example separate posting, interviewing, and pipeline roles)." — `F2.4` Roles has no `Won’t` or out-of-scope flag, and no exclusion register exists.
7. **p. 4, §5 (Rule group 1):** "All table and column names use snake_case." — No sub-parameter covers schema or identifier naming conventions.
8. **p. 4, §5 (Rule group 2):** "Every entity has a surrogate primary key. The type must be stated in the design (for example, 64-bit integer or UUID) and applied consistently." — `F5.2` asks only for main field names, not primary-key strategy or data types.
9. **p. 4, §5 (Rule group 2):** "Every foreign key is enforced by a database constraint, with a stated rule for update and delete behaviour." — `F5.3` captures cardinality only, not foreign-key constraints or update/delete behaviour.
10. **p. 4, §5 (Rule group 2):** "Concurrency and licence limits must be enforced by the database through constraints or transactional locking, not only by the application." — No sub-parameter captures database concurrency or transactional locking enforcement mechanisms.
11. **p. 4, §5 (Rule group 3):** "Money: fixed-precision decimal, never floating point. Every money column has a companion currency code column." — No sub-parameter captures column data domains, numeric precision, or companion currency rules.
12. **p. 4, §5 (Rule group 4):** "Each entity is classified as soft-deleted or hard-deleted, with the rule stated in the design." — `F5` has no deletion-strategy field, and `N2.4` asks only for retention duration and subsequent action.
13. **p. 4, §5 (Rule group 6):** "Every column is tagged with one of the following classes in the data dictionary: Public, Internal, Personal, Sensitive." — `F5.6` tags sensitivity per entity, not per column; there is no column-level dictionary.
14. **p. 4, §5 (Rule group 7):** "All text is stored in UTF-8 end to end." — `N4.3` asks only which languages the screens must support, not character encoding.
15. **p. 5, §6:** "Payment gateway: stores transaction references, status, and amounts. Does not store card or bank data." — No integration-boundary table captures stored versus referenced data or excluded external fields.
16. **p. 5, §6:** "Legacy job and candidate systems: a source of migration and periodic sync. Participants must define the sync direction for each field and the rule for conflicts." — No sub-parameter captures periodic sync, per-field sync direction, or conflict resolution rules.
17. **p. 5, §6:** "Required for each boundary: Data ownership: which system is the source of truth; Stored versus referenced data; Failure behaviour: what the platform does when the external system is down; Idempotency: how duplicate events are prevented; Audit: how the exchange is recorded." — No integration-boundary contract sub-parameters exist in Section 3 or Section 4.
18. **p. 5, §6:** "Laptop-scale seed: the seeded dataset on the laptop is 1 million candidate profiles, 100,000 job requirements, and 5 million applications." — `N1.3` captures production entity volume, with no place for non-production/test/seed dataset sizing or hardware constraints.
19. **p. 6, §7:** "Analytics layer and reporting marts: Star schema, dimensions, facts, aggregates for the KPIs in Section 8" — No sub-parameter captures analytical/OLAP architecture (star schema, slowly changing dimensions, aggregate refresh rules, KPI mart design).

*(For audit completeness, the 26 sampled sentences that fit a sub-parameter were: p. 2 §1 "The platform serves candidates, employers, recruiters, consultants, placement officers, and administrators." [F2.2]; p. 2 §2 gig request window/price [F5.2], "Bids do not flow in both directions." [F4.3–F4.5], gig worker separate profile [F5.1/F5.2], favourite/blacklisted gig workers [F1.3], "Requesters rate completed gigs" [F1.3], candidate registration workflow [F3.1], job search/application workflow [F3.1], consultant requests workflow [F3.1/F3.4], wallet recharge workflow [F3.1], "Notifications and job alerts" [N4.5/F1.3]; p. 2 §3 recruiter company restriction [F4.3–F4.5], consultant openness restriction [F4.3–F4.5], candidate blocking rule [F4.3–F4.5], recruiters cannot register candidates [F4.3–F4.5], sensitive action audit trail [N3.4]; p. 3 §4 identity and accounts [F5.1/F5.2], applications pipeline stages [F5.4], licences and seats [F5.1/F5.2], profile download history [F5.1/F5.2], profile view history [F5.1/F5.2]; p. 4 §5 device limits at login [F4.3–F4.5], append-only audit records [F4.3–F4.5], append-only payment/wallet ledgers [F4.3–F4.5], revoking device/session is auditable [N3.4]; p. 5 §6 full-scale target [N1.3].)*

### Reviewer questions (10 listed; 6 answered, 4 unanswered)

**Questions a filled OSG would answer (6):**
- **Q1.** Who uses Talentra, what roles exist, and what actions can each role perform on each feature? *(Answered by Section 3.2: F2.2, F2.4, F2.5.)*
- **Q2.** What stages does a job application move through from applied to joined or rejected? *(Answered by Section 3.5: F5.4.)*
- **Q3.** What business rules restrict recruiters, consultants, and blocked parties from seeing or acting on candidates and jobs? *(Answered by Section 3.4: F4.3–F4.5.)*
- **Q4.** What is the full-scale data volume target (candidate profiles, job requirements, applications), and which scalability numbers (total/peak users, growth, response time, availability) are missing? *(Answered by Section 4.1: N1.1–N1.6, with missing values flagged `NOT STATED` in Section 6.)*
- **Q8.** Which security controls are required for sign-in, access control, encryption, audit logging, and backup/recovery — and which values are still missing (such as RTO/RPO from referenced Section 10)? *(Answered by Section 4.3: N3.1–N3.6, with missing values flagged `NOT STATED` in Section 6.)*
- **Q9.** Which compliance laws, consent rules, retention rules, data residency constraints, and audit evidence apply — and which are missing from the docket? *(Answered by Section 4.2: N2.1–N2.6, with missing values flagged `NOT STATED` in Section 6.)*

**Questions a filled OSG cannot answer (4):**
- **Q5.** What is explicitly out of scope for this version (UI, live external integrations, loading 10M profiles on a laptop, ETL/data migration, sub-roles inside an employer organisation)? — *Cannot answer:* no out-of-scope table exists, Section 7 is only for skipped source text, and `F2.4` Roles has no exclusion/`Won’t` flag.
- **Q6.** For each of the 9 external integration boundaries (payment gateway, identity verification, company/tax verification, gig fulfilment, legacy systems, messaging providers, social sharing, mapping, review/salary data), what is the source of truth, stored versus referenced data, failure behaviour, idempotency, exchange audit, sync direction, and conflict rule? — *Cannot answer:* `F2.3` and `F5.5` only tag an external system without boundary-contract fields.
- **Q7.** Which mandatory database and enforcement standards apply — naming conventions, surrogate PK type, FK update/delete rules, column data domains (money+currency, E.164 phone, UTF-8), nullability justification, soft vs hard delete, column-level sensitivity, DB vs UI privilege enforcement, tokenisation/masking, and DB locking for concurrency? — *Cannot answer:* Section 3.5 lacks schema/column-level standards, `N3.2` lacks enforcement layer, and `N3.3` omits tokenisation/masking.
- **Q10.** What analytical layer / reporting marts are required (star schema, dimensions, facts, SCD keys, aggregate refresh rules, KPIs referenced in Section 8), which database engine (PostgreSQL or MySQL) must be used, and what non-production/laptop seed dataset scale applies? — *Cannot answer:* no section captures OLAP/mart design, DB engine constraints, or seed/test environment sizing.

Part D.

1. **Section 3.5 (Data entities) — Add an External Integration Boundaries table**
   - *Problem:* `F2.3` and `F5.5` only mark something as `External system`; there is no place to record integration contracts (source of truth, stored vs referenced data, sync direction, conflict rule, failure behaviour, idempotency, exchange audit).
   - *Exact change:* Add a third table in Section 3.5 titled `External boundaries` (IDs `INT-01`, `INT-02`, …) with columns: `ID | External system | Data ownership (source of truth) | Stored vs referenced data | Sync direction and conflict rule | Failure behaviour | Idempotency | Exchange audit | Status | Source | Note`. Add a count row for external boundaries in Section 2 and update `Size of this OSG`.

2. **Section 3.5 (Data entities) — Add schema, key, deletion, and column-standard fields**
   - *Problem:* Section 3.5 captures entity names, main field names, stages, data source, entity-level sensitivity, and cardinality, leaving no place for naming rules, PK/FK constraints and update/delete behaviour, column domains/precision, nullability justification, soft vs hard delete, or column-level sensitivity.
   - *Exact change:* Add `Deletion rule` (`[one of: Soft delete, Hard delete]`) to `Entities`, add `Key type` and `Update / delete rule` (`[one of: Cascade, Restrict, Set null, No action]`) to `Relationships`, and add a `Data and schema standards` table in Section 3.5 with columns: `ID | Standard type [one of: Naming, Primary key, Foreign key, Column domain, Encoding, Nullability, Column sensitivity, Locking] | Rule [stated rule or format] | Status | Source | Note`.

3. **Section 1 (Document details) — Add Scope exclusions and Technical/workload context tables**
   - *Problem:* Explicit out-of-scope decisions, database/runtime engine constraints, workload types (transactional vs analytical, mart/star-schema requirements), and non-production/seed environment sizing have no home; Section 7 only records source text ignored during extraction.
   - *Exact change:* Add two tables after `Document details`: (a) `Scope exclusions` with columns `ID | Excluded item | Category [one of: Feature, Role, Integration, Data, Environment, Delivery] | Reason or future note | Status | Source | Note`; and (b) `Technical and workload context` with rows for `Database or platform engine`, `Workload types [any of: Transactional, Analytical, Batch, Streaming]`, `Analytical model requirements` (e.g., star schema, SCD, refresh cadence), and `Non-production / seed sizing [count, unit and environment]`, each with `Value | Status | Source | Note`.

4. **Sections 4.2, 4.3, 4.4, and 4.5 — Tighten missing units and controlled value lists**
   - *Problem:* `N5.6` omits number and unit for tenant limits; `N2.4` mixes duration with free-text action; `N3.2` omits enforcement layer; `N3.3` omits tokenisation and masking; `N4.3` omits character encoding; `N4.5` lacks a fixed channel list.
   - *Exact change:* Replace those brackets verbatim with:
     - `N2.4`: `[number of months or years kept]` and add a companion action list `[one of: Hard delete, Soft delete, Archive, Anonymise]`
     - `N3.2`: keep `[one of: By role, By attribute, Both]` and add `Enforcement layer` `[any of: Database, Access layer, Application, UI]`
     - `N3.3`: `[any of: In transit, At rest, Tokenisation, Masking]`
     - `N4.3`: `[languages the screens must support, and character encoding e.g. UTF-8]`
     - `N4.5`: `[event, and channel, any of: Email, SMS, Push, In-app, Messaging app, if any]`
     - `N5.6`: `[max users, storage in GB or TB, and usage limit with unit per period, if tenancy is Yes]`

5. **Sections 3.3, 3.4, 3.5, 4.2, 4.3, 4.4, and 4.5 — Eliminate sub-parameter overlaps and clarify `F4.2`**
   - *Problem:* Five overlapping pairs blur placement (`N2.6`/`N3.4`, `N2.2`/`N2.3`, `N5.5`/`F2.5`, `N5.6`/`F4.3`, `F3.5`/`N4.6`), and `F4.2` (business success measure) is not clearly used by Steps 2 to 6.
   - *Exact change:* Update brackets so each sub-parameter is mutually exclusive:
     - `N2.2`: `[legal or regulatory obligation not covered by N2.3 to N2.6]`
     - `N2.6`: `[report or attestation prepared for an external auditor; system event logs go in N3.4]`
     - `N5.5`: `[tenant-level powers beyond standard permissions in F2.5, if tenancy is Yes]`
     - `N5.6`: `[numeric per-tenant quotas with units; general policies go in F4.3]`
     - `F3.5`: `[system recovery or fallback action when the step fails; user-facing text goes in N4.6]`
     - `F4.2`: add a note stating how Step 4 NFRs or acceptance metrics consume `Success measure`, or move it to an optional KPI note outside Steps 2–6.