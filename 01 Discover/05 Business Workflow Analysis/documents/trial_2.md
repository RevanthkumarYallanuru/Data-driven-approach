# Business workflow analysis: Talentra

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf, version NOT STATED, date NOT STATED |
| OSG version used | 1.0 (Dec 29, 2026 @TGL) |
| Prepared by | Gemini Neon, step5_trial_2 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

## 2. Requirement in numbers

Talentra is a unified operational and analytical job search, demand management, and gig marketplace platform built for Northbridge Workforce Systems to consolidate fragmented legacy hiring systems at a full-scale target of 10 million candidate profiles, 1 million job requirements, and 100 million applications. It serves candidates, gig workers, employers, client organisations, recruiters, freelance consultants, placement officers (TPOs), and platform administrators across 11 modules and 12 core business workflows. The biggest gap is that Sections 8 (KPIs), 10 (latency method and RTO target), and 12 (10 million profile laptop exclusion) are referenced in the Docket but absent from the PDF, alongside unstated failure/idempotency/ownership rules for all 9 external integration boundaries and internal conflicts between Core Workflows and Tier 2 domain classifications.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 11 |
| Q2 | Sub-modules | 0 |
| Q3 | Features | 28 |
| Q4 | Functional requirements | 36 |
| Q5 | Stakeholders | 10 |
| Q6 | Actors | 20 |
| Q7 | Roles | 9 |
| Q8 | Workflows | 12 |
| Q9 | Business requirements | 8 |
| Q10 | Business rules | 16 |
| Q11 | Data entities | 30 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 19 |
| Q13 | Scalability requirements | 2 |
| Q14 | Compliance requirements | 4 |
| Q15 | Security requirements | 5 |
| Q16 | User experience requirements | 2 |
| Q17 | Multi-tenancy requirements | 6 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 199 |
| Q20 | Items STATED | 175 |
| Q21 | Items INFERRED | 6 |
| Q22 | Items CONFLICTING | 18 |
| Q23 | Open gaps | 27 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | STATED | Sec 4 p. 3; Sec 7 p. 6 | Common Phase 1 module owned by Team. |
| MOD-02 | Profile | Whole system | STATED | Sec 4 p. 3; Sec 7 p. 6 | Common Phase 1 module owned by Team. |
| MOD-03 | Jobs and Applications | Whole system | STATED | Sec 4 p. 3; Sec 7 p. 6 | Common Phase 1 module owned by Team. |
| MOD-04 | Administration | Whole system | STATED | Sec 4 p. 3; Sec 7 p. 6, p. 8 | Individual Phase 2 module owned by Member A. |
| MOD-05 | Organisation and account | Whole system | STATED | Sec 4 p. 3; Sec 7 p. 6, p. 8 | Individual Phase 2 module owned by Member B. |
| MOD-06 | Gig marketplace | Whole system | CONFLICTING | Sec 2 p. 2; Sec 7 p. 6, p. 8 | Sec 7 p. 6 classifies Gig marketplace as Phase 3 (Member C), whereas Phase 2 Milestone 7 p. 8 places it in Phase 2 (Member C); Sec 2 p. 2 also leaves open whether gigs share the core job/application model or sit in a separate subsystem (GAP-05). |
| MOD-07 | Licences, seats, devices and sessions | Whole system | STATED | Sec 4 p. 3; Sec 7 p. 6, p. 9 | Individual Phase 3 module owned by Member A in Phase 3 Milestones 11–14. |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | Sec 4 p. 3; Sec 7 p. 6, p. 9 | Individual Phase 3 module owned by Member B in Phase 3 Milestones 11–14. |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | STATED | Sec 4 p. 3; Sec 7 p. 6, p. 9 | Individual Phase 3 module owned by Member C in Phase 3 Milestones 11–14. |
| MOD-10 | Notifications, preferences and community | Whole system | CONFLICTING | Sec 4 p. 3; Sec 7 p. 6, p. 10 | Sec 7 p. 6 classifies as Individual Phase 3 module (Assigned member), whereas Phase 4 Milestone 15 p. 10 assigns it to Team in Phase 4 (GAP-06). |
| MOD-11 | Analytics layer and reporting marts | Whole system | CONFLICTING | Sec 7 p. 6, p. 10 | Sec 7 p. 6 classifies as Individual Phase 3 module (Assigned member), whereas Phase 4 Milestone 15 p. 10 assigns it to Team in Phase 4 and references missing Section 8 KPIs (GAP-02, GAP-06). |

Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Candidate self-registration, login, and consent capture | MOD-04 | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3 | Covers candidate identity creation, credentials, and consent records. |
| FEA-02 | Candidate profile building, projects, and completion scoring | MOD-02 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Covers personal/contact details, education, experience, skills, languages, projects, and profile completion scoring. |
| FEA-03 | Resume creation, versioning, and templates | MOD-02 | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3 | Sec 2 Core Workflow 1 requires resume creation, while Sec 4 classifies resume versions and templates as Tier 2 Expected/omittable (GAP-07). |
| FEA-04 | Candidate self-assessment and scoring | MOD-02 | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3 | Sec 2 Core Workflow 1 requires self-assessment, while Sec 4 classifies assessments and scores as Tier 2 Expected/omittable (GAP-07). |
| FEA-05 | Job search and search history tracking | MOD-03 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Supports searching published job requirements across 8 job categories and recording candidate search history. |
| FEA-06 | Job application submission and status pipeline tracking | MOD-03 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Tracks applications across applied, shortlisted, interviewed, offered, joined, and rejected stages. |
| FEA-07 | Employer and client organisation registration and verification | MOD-05 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Captures company details, locations, tax/registration identifiers, and external verification status. |
| FEA-08 | Recruiter mapping and organisation account hierarchy | MOD-05 | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 7 p. 6, p. 8 | Manages effective-dated recruiter-to-organisation mappings, account admins, account status, and hierarchy. |
| FEA-09 | Job requirement posting, publish state, and consultant openness | MOD-03 | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3 | Manages requirement creation, positions, publish state, and consultant-openness flag. |
| FEA-10 | Job questionnaire creation and attachment | MOD-03 | STATED | Sec 2 p. 2; Sec 7 p. 6 | Allows employers and mapped recruiters to attach screening questionnaires to job requirements. |
| FEA-11 | Candidate sourcing, profile viewing, shortlisting, and bookmarking | MOD-08 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Enables employers and recruiters to search, view (logged), shortlist, and bookmark unblocked candidates. |
| FEA-12 | Candidate profile download with credit deduction | MOD-09 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4 | Records append-only profile downloads with actor, subject, timestamp, and wallet credit deduction. |
| FEA-13 | Bulk candidate outreach campaigns | MOD-08 | STATED | Sec 2 p. 2; Sec 7 p. 6, p. 9 | Manages bulk outreach batches, target candidate recipients, credit consumption, and messaging handoff. |
| FEA-14 | Consultant sourcing requests and employer acceptance/decline | MOD-08 | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3 | Allows consultants to request sourcing on consultant-open jobs and employers to accept or decline. |
| FEA-15 | User and company blocking and visibility exclusion | MOD-04 | CONFLICTING | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3 | Sec 2 Core Workflow 7 and Sec 3 mandate blocking, while Sec 4 classifies blocking lists as Tier 2 Expected/omittable (GAP-07). |
| FEA-16 | Subscription plan management and licence seat allocation | MOD-09 | STATED | Sec 4 p. 3; Sec 5 RG9–RG10 p. 4; Sec 7 p. 6 | Manages plans, non-overlapping subscription periods, renewals, cancellations, entitlements, and seat allocations. |
| FEA-17 | Wallet recharge, payment orders, invoices, and refunds | MOD-09 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4; Sec 6 p. 5 | Handles payment gateway handoff, order status, invoices, refunds, and append-only wallet credits. |
| FEA-18 | Wallet credit consumption ledger | MOD-09 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4 | Records append-only credit deductions for job postings, profile downloads, and bulk outreach. |
| FEA-19 | Notifications, job alerts, and delivery status tracking | MOD-10 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Dispatches notifications and job alerts via external messaging providers and tracks delivery status. |
| FEA-20 | Notification, job alert, language, and privacy preferences | MOD-10 | STATED | Sec 4 p. 3; Sec 7 p. 6 | Stores user-controlled preferences for channels, alerts, UI language, and privacy. |
| FEA-21 | Support tickets and FAQs | MOD-10 | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Sec 2 Core Workflow 10 lists support tickets and FAQs, while Sec 4 classifies both as Tier 2 Expected/omittable (GAP-07). |
| FEA-22 | Gig worker profile, availability, service offerings, and charge rates | MOD-06 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Maintains a separate gig worker profile distinct from permanent/temporary candidate profiles. |
| FEA-23 | Gig request posting, one-way application, and acceptance/rejection | MOD-06 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 8 | Supports short-duration gig requests with start/end windows, pricing, one-way worker bids, and non-overlapping assignment acceptance. |
| FEA-24 | Gig external fulfilment handoff, status/earnings reconciliation, and ratings | MOD-06 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Stores fulfilment handoff references, reconciles assignment status and estimated/total/projected earnings, and captures requester ratings. |
| FEA-25 | Gig worker favourite and blacklist management | MOD-06 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Enables gig requesters to maintain favourite and blacklisted gig worker lists. |
| FEA-26 | Licensed device registration, concurrent login control, and session revocation | MOD-07 | STATED | Sec 4 p. 3; Sec 5 RG2 & RG9 p. 4; Sec 7 p. 9 | Enforces maximum active devices per user at login under concurrency and audits limit violations and revocations. |
| FEA-27 | Master data, enumerations, and multilingual UI translations | MOD-01 | STATED | Sec 4 p. 3; Sec 5 RG3 & RG7 p. 4; Sec 7 p. 6 | Provides reference lookups (locations, skills, roles, types) and language-keyed UI translations with fallback. |
| FEA-28 | Append-only audit trail and system error logging | MOD-04 | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 5 RG4 & RG9 p. 4 | Records every sensitive action, failed device-limit login, revocation, and system error in append-only tables. |

Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Register a candidate only when initiated by the candidate, storing lowercase unique email, E.164 phone, hashed credential, and consent record. | Must | Candidate self-registration creates user, credential, and consent rows; any registration attempt by a Recruiter role is rejected at DB/access layer. | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 5 RG3 p. 4 | Enforces no proxy registration rule. |
| FR-02 | FEA-01 | Exchange national identity verification with the Identity Verification Service and store only verification outcome and token, never raw clear-text identity numbers. | Must | Verification record contains outcome and token; database scan confirms zero raw clear-text national ID values. | STATED | Sec 6 p. 5; Sec 5 RG6 p. 4 | Integration boundary requirement. |
| FR-03 | FEA-02 | Store candidate personal details, contact details, education, work experience, skills, languages, projects, and calculated profile completion score in UTF-8. | Must | All mandatory profile child records persist with valid master-data FKs and completion score updates on profile save. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG7 p. 4 | Covers Tier 1 profile core and projects. |
| FR-04 | FEA-03 | Allow candidates to create, template, and version resumes with language tagging for user-entered text. | Should | Creating or editing a resume inserts a new version row referencing a template without overwriting prior versions. | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG7 p. 4 | Core Workflow 1 vs. Tier 2 Expected classification (GAP-07). |
| FR-05 | FEA-04 | Allow candidates to complete self-assessments and store assessment scores linked to their profile. | Should | Completed assessment writes a score record linked to the candidate profile and displays in candidate activity log. | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3 | Core Workflow 1 vs. Tier 2 Expected classification (GAP-07). |
| FR-06 | FEA-05 | Allow candidates and guests to search published job requirements by master-data filters and optional geolocation coordinates, recording candidate search history. | Must | Search returns only published requirements matching filter criteria and logs a search history entry for authenticated candidates. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Supports 8 job categories. |
| FR-07 | FEA-06 | Allow candidates to submit an application with attached questionnaire responses and track status transitions across applied, shortlisted, interviewed, offered, joined, and rejected. | Must | Submitted application enters `applied` stage with questionnaire answers; only valid enum stages from lookup table are accepted. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG3 p. 4 | Enforces lookup-table enumeration. |
| FR-08 | FEA-07 | Register employer and client organisations with locations, country/type-coded tax and registration identifiers, and external verification status from the Company Registration and Tax Verification Service. | Must | Organisation record stores lookup identifiers and verification status; unverified organisations cannot publish job requirements until verified. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG3 p. 4; Sec 6 p. 5 | Tax/reg verification boundary. |
| FR-09 | FEA-08 | Maintain organisation hierarchy, account administrators, account status, and effective-dated mappings between recruiters and their owning organisation. | Must | Recruiter mapping requires valid start/end date range (`end >= start`) and restricts recruiter queries to mapped organisation IDs. | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 7 B34 p. 8 | Enforces effective-dated recruiter scope. |
| FR-10 | FEA-09 | Allow verified employers and own-company recruiters to create, publish, and manage job requirements with positions, salary range check (`min <= max`), date range check (`end >= start`), and `consultant_open` boolean flag. | Must | Job requirement fails DB insert/update if `min_salary > max_salary`, `end_date < start_date`, or acting recruiter is not mapped to owning company. | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 5 RG2–RG3 p. 4 | Enforces DB check constraints and own-company scope. |
| FR-11 | FEA-10 | Allow employers and own-company recruiters to create questionnaires and attach them to their organisation's job requirements. | Must | Questionnaire attaches only to a job requirement owned by the actor's organisation and is retrieved during candidate application. | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 7 p. 6 | Scoped by company ownership. |
| FR-12 | FEA-11 | Allow employers and own-company recruiters to search, view, shortlist, and bookmark candidates while recording append-only profile view history. | Must | Viewing a candidate profile inserts an append-only view history row with actor, candidate, and UTC timestamp; blocked candidates are excluded. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4 | Enforces view audit and blocking exclusion. |
| FR-13 | FEA-12 | Deduct wallet credits and write an append-only profile download history record whenever an employer or recruiter downloads a candidate profile. | Must | Download succeeds only with sufficient wallet balance; atomically inserts download history row and debit ledger entry referencing actor, subject, timestamp, and credit amount. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4 | Atomic credit deduction and download audit. |
| FR-14 | FEA-13 | Allow employers and recruiters to create bulk outreach batches targeting unblocked candidates, deduct outreach credits, and hand off messages to external messaging providers. | Must | Outreach batch excludes any candidate who blocked the sender, deducts credits via append-only ledger, and records per-recipient delivery status. | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 6 p. 5; Sec 7 p. 9 | Prevents contacting blocked candidates. |
| FR-15 | FEA-14 | Allow consultants to view and submit sourcing requests only for job requirements where `consultant_open` is true. | Must | Any query or sourcing request by a Consultant against a requirement with `consultant_open = false` is rejected at DB/access layer. | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 7 B46 p. 9 | Enforces consultant-open gate. |
| FR-16 | FEA-14 | Allow the owning employer to accept or decline a consultant sourcing request and enable candidate shortlisting only after acceptance. | Must | Sourcing request transitions from requested to accepted or declined; consultant shortlist inserts fail unless request status is accepted. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 9 | Controls consultant shortlisting lifecycle. |
| FR-17 | FEA-15 | Allow candidates to block employers, recruiters, or consultants and enforce at the DB or access layer that blocked parties cannot see or access that candidate. | Must | Once a blocking entry exists, all search, profile view, download, and outreach queries executed by the blocked party return zero rows for that candidate. | CONFLICTING | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3; Sec 7 B59 p. 10 | Mandatory in Sec 2–3 vs. Tier 2 in Sec 4 (GAP-07). |
| FR-18 | FEA-16 | Manage subscription plans, entitlements, renewals, cancellations, and seat allocations while preventing overlapping subscription periods for the same licence. | Must | DB constraint or exclusion rule rejects any subscription period insert/update whose date range overlaps an existing period for the same licence. | STATED | Sec 4 p. 3; Sec 5 RG10 p. 4; Sec 7 B47 p. 9 | Enforces non-overlapping subscription periods. |
| FR-19 | FEA-17 | Process wallet recharges and subscription payments via Payment Gateway, storing only transaction references, status, fixed-precision decimal amounts with currency code, invoices, and refunds (never card or bank data). | Must | Payment order stores gateway reference, status, decimal amount, and currency code; schema contains zero card/bank columns; refunds post as new compensating entries. | STATED | Sec 4 p. 3; Sec 5 RG3 & RG10 p. 4; Sec 6 p. 5 | Enforces payment boundary and money domain. |
| FR-20 | FEA-18 | Maintain payment and wallet ledgers as strictly append-only tables where corrections reference the original entry rather than updating or deleting it. | Must | Application database role receives permission-denied error on any `UPDATE` or `DELETE` against wallet or payment ledger tables. | STATED | Sec 5 RG10 p. 4; Sec 7 B47 p. 9 | Enforces financial ledger immutability. |
| FR-21 | FEA-19 | Dispatch notifications and job alerts through external messaging providers (email, SMS, messaging app) and persist delivery status without storing message bodies longer than audit requirements. | Must | Delivery record stores recipient, channel, timestamp, and delivery status; outbound dispatch respects user channel and alert preferences. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Enforces messaging integration boundary. |
| FR-22 | FEA-20 | Allow users to configure and update notification preferences, job alert preferences, UI language preference, and privacy settings. | Must | Updated preference rows persist per user and immediately govern subsequent alert dispatches and UI language resolution. | STATED | Sec 4 p. 3; Sec 7 p. 6, p. 10 | Drives notification and multilingual workflows. |
| FR-23 | FEA-21 | Allow users to browse multilingual FAQs and submit support tickets for Admin review and resolution. | Should | Ticket submission creates a tracked support record; Admin status update logs audit event and triggers user notification. | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 10 | Core Workflow 10 vs. Tier 2 Expected classification (GAP-07). |
| FR-24 | FEA-22 | Maintain a separate gig worker profile distinct from permanent/temporary candidate profiles, storing availability windows, service offerings, and fixed-precision charge rates with currency code. | Must | Gig worker profile persists independently of standard candidate profile with non-negative decimal charge rate and currency code. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG3 p. 4 | Enforces distinct gig worker profile rule. |
| FR-25 | FEA-23 | Allow gig requesters to post gig requests with start/end windows (`end >= start`) and fixed or rate-based price, and restrict bidding to one-way gig worker applications accepted or rejected by the requester. | Must | Gig request rejects `end < start`; schema supports only worker-to-request applications and requester accept/reject transitions (no reverse bidding). | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG2–RG3 p. 4 | Enforces one-way bidding and date range check. |
| FR-26 | FEA-23 | Enforce in the database that accepted gig assignment windows cannot overlap for the same gig worker. | Must | Attempting to accept a second gig assignment whose start/end window overlaps an existing accepted gig for the same worker fails with a DB constraint/exclusion violation. | STATED | Sec 7 B35 p. 8; Sec 5 RG2 p. 4 | Enforces non-overlapping gig windows. |
| FR-27 | FEA-24 | Hand off accepted gig assignments to the external Gig Fulfilment System, store the handoff reference, reconcile assignment status and estimated/total/projected earnings, and record requester ratings on completion. | Must | Accepted gig stores external handoff reference; reconciled status and decimal earnings update from external boundary; requester can rate only completed gigs. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Enforces external gig fulfilment boundary. |
| FR-28 | FEA-25 | Allow gig requesters to maintain favourite and blacklisted gig worker lists that filter or prioritize gig sourcing and applications. | Must | Requester can add/remove gig workers on favourite or blacklist tables; blacklisted workers are flagged or excluded for that requester. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Supports gig requester curation. |
| FR-29 | FEA-26 | Store `max_users` and `max_devices_per_user` as positive-integer columns on every licence and allocate seats up to `max_users` under DB concurrency control. | Must | Check constraints reject `<= 0` values; concurrent seat allocations cannot exceed `max_users`. | STATED | Sec 4 p. 3; Sec 5 RG2 & RG9 p. 4 | Enforces licence capacity limits. |
| FR-30 | FEA-26 | Enforce at login via DB constraints or transactional locking that a user's active non-expired, non-revoked sessions never exceed `max_devices_per_user`, and audit every limit-exceeded attempt. | Must | Under concurrent login attempts exceeding `max_devices_per_user`, excess login is rejected and an append-only audit trail entry is written. | STATED | Sec 5 RG2 & RG9 p. 4; Sec 7 B45 p. 9 | Prevents concurrent device limit bypass. |
| FR-31 | FEA-26 | Track sessions with `device_id`, `start_time`, `last_activity_time`, and `end_time`, exclude expired/revoked sessions from device counts, and audit every device or session revocation. | Must | Revoking a session sets `end_time`/revoked state, frees a device slot immediately, and inserts an append-only audit record. | STATED | Sec 5 RG9 p. 4; Sec 7 B36 p. 9 | Supports session release and revocation audit. |
| FR-32 | FEA-27 | Store all fixed enumerations in lookup tables with code, multilingual display name, active flag, and sort order, and resolve UI labels by translation key with default-language fallback. | Must | Zero free-text enumeration columns exist; missing language translation resolves cleanly to default language without exposing raw keys. | STATED | Sec 5 RG3 & RG7 p. 4; Sec 7 p. 6 | Enforces lookup-table and UI i18n rules. |
| FR-33 | FEA-28 | Record every sensitive action and system error in append-only tables that application users cannot update or delete, and stamp all business tables with `created_at`, `created_by`, `updated_at`, `updated_by` in UTC. | Must | Application DB user cannot `UPDATE` or `DELETE` audit records; all business tables contain UTC audit columns and documented soft/hard-delete rules. | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 5 RG4 p. 4 | Enforces platform-wide auditability. |
| FR-34 | FEA-01 | Enforce all role and attribute privileges in the database or access layer rather than only in the UI, and reject employer sub-roles in this version. | Must | Automated module access tests (B79) confirm users cannot read or mutate records outside their assigned role and scope. | STATED | Sec 3 p. 2; Sec 7 B79 p. 11 | Enforces defence-in-depth privilege model. |
| FR-35 | FEA-05 | Store outbound social sharing events without storing external post content, and store external company review/salary reference data with source attribution and refresh date. | Could | Share event logs outbound link event only; reference benchmark records include source attribution and refresh date. | STATED | Sec 6 p. 5; Sec 4 p. 3 | Covers social sharing and reference boundaries. |
| FR-36 | FEA-02 | Support periodic sync and migration conflict rules with Legacy Job and Candidate Systems without introducing sentinel values (`0`, `"NA"`, empty string) for missing data. | Must | Nullability justification distinguishes unknown vs. not applicable; legacy sync records conflict resolution metadata per field. | STATED | Sec 5 RG5 p. 4; Sec 6 p. 5 | Covers legacy integration boundary and nullability rules. |

### 3.2 Roles and actors (F2)

Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems (Platform Owner) | STATED | Cover p. 1; Sec 1 p. 2 | Operates legacy systems and sponsors Talentra. |
| STK-02 | Candidates and Gig Workers | STATED | Sec 1–2 p. 2 | Job seekers across permanent, staffing, campus, and gig categories. |
| STK-03 | Employers and Client Organisations | STATED | Sec 1–2 p. 2 | Demand owners posting jobs, hiring candidates, and requesting gigs. |
| STK-04 | Recruiters | STATED | Sec 1, 3 p. 2 | Company-mapped hiring staff managing requirements, sourcing, and outreach. |
| STK-05 | Freelance Consultants | STATED | Sec 1–3 p. 2 | External recruiters sourcing candidates for consultant-open jobs. |
| STK-06 | Placement Officers (TPOs) | STATED | Sec 1, 3 p. 2 | Campus and fresher hiring coordinators. |
| STK-07 | Platform and Account Administrators | STATED | Sec 1, 3 p. 2 | Super Admin, Admin, and Account Admin governing access, accounts, and licences. |
| STK-08 | External Integration Service Providers | STATED | Sec 6 p. 5 | Payment, identity, tax, gig fulfilment, messaging, social, geolocation, and reference data providers. |
| STK-09 | Legacy System Operations Teams | INFERRED | Sec 1 p. 2; Sec 6 p. 5 | Inferred from Northbridge operating legacy systems requiring migration and periodic sync with defined conflict rules. |
| STK-10 | Hackathon Evaluation Panel | STATED | Sec 1 p. 2; Sec 6 p. 5 | Reviews schema, integration boundary table, performance extrapolation, and security defence. |

Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | Govern platform-wide configuration, roles, master data, security, and audit oversight. | STATED | Sec 3 p. 2 | Highest-privilege platform actor. |
| ACT-02 | Admin | Person | ROL-02 | Verify employer organisations, manage support tickets/FAQs, moderate platform operations, and revoke sessions. | STATED | Sec 3 p. 2 | Operational administrator. |
| ACT-03 | Account Admin | Person | ROL-03 | Manage organisation account profile, hierarchy, subscriptions, licences, seat allocations, wallet recharges, and mapped recruiters. | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Tenant-level administrator. |
| ACT-04 | Guest | Person | ROL-04 | Browse public job listings, view FAQs, and initiate candidate or employer registration. | STATED | Sec 3 p. 2 | Unauthenticated visitor; exact guest permissions NOT STATED (GAP-25). |
| ACT-05 | Candidate | Person | ROL-05 | Register, build profile/resume, take self-assessments, search/apply for jobs or gigs, manage blocks, and receive alerts. | STATED | Sec 2–3 p. 2 | Also maintains separate gig worker profile when participating in Gig Marketplace. |
| ACT-06 | Employer | Person | ROL-06 | Register organisation, post job/gig requirements, review applications, accept/decline consultant requests, source candidates, and rate completed gigs. | STATED | Sec 2–3 p. 2 | Acts as Gig Requester in Gig Marketplace. |
| ACT-07 | Recruiter | Person | ROL-07 | Manage job requirements, questionnaires, candidate sourcing, downloads, and bulk outreach strictly within their mapped company. | STATED | Sec 2–3 p. 2 | Cannot register candidates on their behalf. |
| ACT-08 | Consultant | Person | ROL-08 | Request sourcing rights on consultant-open job requirements and submit candidate shortlists upon employer acceptance. | STATED | Sec 2–3 p. 2 | Restricted to `consultant_open = true` requirements. |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | Coordinate campus and fresher hiring workflows. | STATED | Sec 1–3 p. 2 | Named in Sec 1 & 3; detailed workflow steps NOT STATED (GAP-25). |
| ACT-10 | Payment Gateway | External system | NOT APPLICABLE | Process payment orders, wallet recharges, subscription renewals, and refunds; return transaction references and statuses. | STATED | Sec 6 p. 5 | Does not expose card/bank data to Talentra DB. |
| ACT-11 | Identity Verification Service | External system | NOT APPLICABLE | Execute national identity verification checks and return verification outcome and token. | STATED | Sec 6 p. 5 | Raw identity numbers never stored in clear text. |
| ACT-12 | Company Registration and Tax Verification Service | External system | NOT APPLICABLE | Validate employer/client registration and tax identifiers and return verification status. | STATED | Sec 6 p. 5 | Supports employer onboarding workflow. |
| ACT-13 | Gig Fulfilment System | External system | NOT APPLICABLE | Execute post-acceptance gig fulfilment and provide reconciled assignment status and estimated/total/projected earnings. | STATED | Sec 2 p. 2; Sec 6 p. 5 | Talentra stores handoff reference only. |
| ACT-14 | Legacy Job and Candidate Systems | External system | NOT APPLICABLE | Supply legacy job requirement, candidate profile, and application records for migration and periodic sync. | STATED | Sec 1 p. 2; Sec 6 p. 5 | Sync direction and conflict rules are participant decisions (GAP-08). |
| ACT-15 | Messaging and Notification Providers | External system | NOT APPLICABLE | Deliver outbound emails, SMS, and messaging-app notifications/outreach and return delivery statuses. | STATED | Sec 6 p. 5 | Used by alerts, workflow notifications, and bulk outreach. |
| ACT-16 | Social Sharing Platforms | External system | NOT APPLICABLE | Receive outbound share links initiated by users. | STATED | Sec 6 p. 5 | Talentra stores share events only. |
| ACT-17 | Mapping and Geolocation Service | External system | NOT APPLICABLE | Resolve place references and latitude/longitude coordinates for locations and job search. | STATED | Sec 6 p. 5 | Treated as optional boundary. |
| ACT-18 | Company Review and Salary Data Provider | External system | NOT APPLICABLE | Supply reference company review and salary benchmark data with source attribution and refresh dates. | STATED | Sec 6 p. 5 | Reference only. |
| ACT-19 | Data Retention and Session Expiry Job | Scheduled job | NOT APPLICABLE | Enforce candidate data retention deletion on inactivity/request and mark expired sessions inactive. | INFERRED | Sec 5 RG4 & RG9 p. 4 | Inferred from RG4 scheduled retention process and RG9 session expiry exclusion. |
| ACT-20 | External Reconciliation and Job Alert Dispatcher | Scheduled job | NOT APPLICABLE | Reconcile external gig status/earnings, run periodic legacy sync, match scheduled job alerts, and refresh analytics aggregates. | INFERRED | Sec 2 p. 2; Sec 6 p. 5; Sec 7 B58 p. 10 | Inferred from periodic sync, gig reconciliation, job alerts, and aggregate refresh requirements. |

Roles (F2.4)

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | STATED | Sec 3 p. 2 | Full platform administrative privileges. |
| ROL-02 | Admin | STATED | Sec 3 p. 2 | Operational administration, verification, and support privileges. |
| ROL-03 | Account Admin | STATED | Sec 3 p. 2; Sec 4 p. 3 | Organisation account, licence, subscription, wallet, and recruiter mapping privileges. |
| ROL-04 | Guest | STATED | Sec 3 p. 2 | Unauthenticated public browsing and registration initiation privileges. |
| ROL-05 | Candidate | STATED | Sec 3 p. 2 | Candidate and gig worker self-service privileges. |
| ROL-06 | Employer | STATED | Sec 3 p. 2 | Employer organisation hiring and gig requester privileges (no internal sub-roles in this version). |
| ROL-07 | Recruiter | STATED | Sec 3 p. 2 | Company-scoped job posting, sourcing, download, and outreach privileges; no proxy candidate registration. |
| ROL-08 | Consultant | STATED | Sec 3 p. 2 | Consultant-open job sourcing and shortlisting privileges. |
| ROL-09 | Placement Officer (TPO) | STATED | Sec 3 p. 2 | Campus and fresher hiring coordination privileges (exact matrix NOT STATED, GAP-25). |

Permissions (F2.5). Use one row for each role and feature.

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-27 | View, Create, Edit, Delete | Sec 3 p. 2; Sec 7 p. 6 |
| ROL-01 | FEA-28 | View | Sec 3 p. 2; Sec 5 RG4 p. 4 |
| ROL-01 | FEA-26 | View, Edit | Sec 3 p. 2; Sec 5 RG9 p. 4 |
| ROL-01 | FEA-07 | View, Edit, Approve | Sec 3 p. 2; Sec 4 p. 3 |
| ROL-01 | FEA-16 | View, Create, Edit, Approve | Sec 3 p. 2; Sec 4 p. 3 |
| ROL-02 | FEA-07 | View, Approve | Sec 2–3 p. 2; Sec 4 p. 3 |
| ROL-02 | FEA-21 | View, Create, Edit, Approve | Sec 2–3 p. 2; Sec 7 p. 10 |
| ROL-02 | FEA-26 | View, Edit | Sec 3 p. 2; Sec 5 RG9 p. 4 |
| ROL-02 | FEA-28 | View | Sec 3 p. 2; Sec 5 RG4 p. 4 |
| ROL-03 | FEA-08 | View, Create, Edit, Delete | Sec 3 p. 2; Sec 4 p. 3; Sec 7 p. 6 |
| ROL-03 | FEA-16 | View, Create, Edit | Sec 4 p. 3; Sec 7 p. 6 |
| ROL-03 | FEA-17 | View, Create | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-03 | FEA-18 | View | Sec 4 p. 3; Sec 5 RG10 p. 4 |
| ROL-03 | FEA-26 | View, Edit | Sec 4 p. 3; Sec 5 RG9 p. 4 |
| ROL-04 | FEA-01 | Create | Sec 2–3 p. 2 |
| ROL-04 | FEA-05 | View | Sec 2–3 p. 2 |
| ROL-04 | FEA-07 | Create | Sec 2–3 p. 2 |
| ROL-04 | FEA-21 | View | Sec 2–3 p. 2 |
| ROL-05 | FEA-01 | View, Create, Edit | Sec 2–3 p. 2 |
| ROL-05 | FEA-02 | View, Create, Edit, Delete | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-03 | View, Create, Edit, Delete | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-04 | View, Create | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-05 | View | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-06 | View, Create | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-15 | View, Create, Delete | Sec 2–3 p. 2 |
| ROL-05 | FEA-19 | View | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-20 | View, Create, Edit | Sec 4 p. 3; Sec 7 p. 6 |
| ROL-05 | FEA-21 | View, Create | Sec 2 p. 2; Sec 7 p. 10 |
| ROL-05 | FEA-22 | View, Create, Edit | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-23 | View, Create | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-24 | View | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-05 | FEA-26 | View, Edit | Sec 4 p. 3; Sec 5 RG9 p. 4 |
| ROL-06 | FEA-06 | View, Edit, Approve | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-07 | View, Create, Edit | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-09 | View, Create, Edit | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-10 | View, Create, Edit, Delete | Sec 2 p. 2; Sec 7 p. 6 |
| ROL-06 | FEA-11 | View, Create, Edit | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-12 | View, Create | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-13 | View, Create | Sec 2 p. 2; Sec 7 p. 9 |
| ROL-06 | FEA-14 | View, Approve | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-17 | View, Create | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-18 | View, Create | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-23 | View, Create, Edit, Approve | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-24 | View, Create | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-25 | View, Create, Edit, Delete | Sec 2 p. 2; Sec 4 p. 3 |
| ROL-06 | FEA-26 | View, Edit | Sec 4 p. 3; Sec 5 RG9 p. 4 |
| ROL-07 | FEA-06 | View, Edit | Sec 2–3 p. 2; Sec 4 p. 3 |
| ROL-07 | FEA-09 | View, Create, Edit | Sec 2–3 p. 2; Sec 4 p. 3 |
| ROL-07 | FEA-10 | View, Create, Edit | Sec 2–3 p. 2; Sec 7 p. 6 |
| ROL-07 | FEA-11 | View, Create, Edit | Sec 2–3 p. 2; Sec 4 p. 3 |
| ROL-07 | FEA-12 | View, Create | Sec 2–3 p. 2; Sec 4 p. 3 |
| ROL-07 | FEA-13 | View, Create | Sec 2–3 p. 2; Sec 7 p. 9 |
| ROL-07 | FEA-18 | View, Create | Sec 2 p. 2; Sec 5 RG10 p. 4 |
| ROL-07 | FEA-26 | View, Edit | Sec 4 p. 3; Sec 5 RG9 p. 4 |
| ROL-08 | FEA-09 | View | Sec 3 p. 2; Sec 7 B46 p. 9 |
| ROL-08 | FEA-11 | View, Create | Sec 2–3 p. 2; Sec 4 p. 3 |
| ROL-08 | FEA-14 | View, Create | Sec 2–3 p. 2; Sec 4 p. 3 |
| ROL-08 | FEA-26 | View, Edit | Sec 4 p. 3; Sec 5 RG9 p. 4 |
| ROL-09 | FEA-05 | View | Sec 1–3 p. 2 |
| ROL-09 | FEA-06 | View | Sec 1–3 p. 2 |

### 3.3 Workflows (F3)

Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate registration, login, profile building, resume creation, and self-assessment | Guest initiates candidate self-registration on Talentra. | Verified candidate account active with consented profile, completion score, versioned resume, and self-assessment score persisted. | CONFLICTING | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3 | Core Workflow 1 includes resume creation and self-assessment, which Sec 4 classifies as Tier 2 Expected/omittable (GAP-07). |
| WF-02 | Job search, application submission, and application status tracking | Authenticated Candidate or Guest searches published job requirements. | Candidate application submitted with questionnaire answers and tracked to terminal state (`joined` or `rejected`) with status notifications dispatched. | STATED | Sec 2 p. 2; Sec 4 p. 3 | Core Workflow 2 covering full application pipeline. |
| WF-03 | Employer and client registration, verification, and job requirement posting | Prospective Employer or Client initiates organisation registration. | Organisation verified externally and by Admin, recruiters mapped, and job requirement published with wallet credit deducted. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Core Workflow 3; full verification rejection/resubmission states NOT STATED (GAP-26). |
| WF-04 | Job questionnaire creation and attachment | Employer or company-mapped Recruiter adds screening questions to a job requirement. | Active questionnaire persisted and bound to the target job requirement for candidate applications. | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 7 p. 6 | Core Workflow 4. |
| WF-05 | Candidate sourcing, profile download, and bulk outreach | Employer or company-mapped Recruiter searches candidates for an open job requirement. | Unblocked candidates viewed, shortlisted, downloaded with credit deduction, and contacted via bulk outreach with delivery statuses recorded. | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4 | Core Workflow 5. |
| WF-06 | Consultant sourcing request and employer acceptance or decline | Consultant discovers a consultant-open job requirement and submits a sourcing request. | Sourcing request accepted (unlocking consultant shortlisting) or declined by Employer with audit record and notification. | STATED | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3; Sec 7 B46 p. 9 | Core Workflow 6. |
| WF-07 | User and company blocking and visibility enforcement | Candidate initiates a block against an Employer, Recruiter, or Consultant. | Blocking entry recorded and audited; blocked party is excluded at DB/access layer from seeing or contacting the candidate. | CONFLICTING | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3; Sec 7 B59 p. 10 | Core Workflow 7 and Sec 3 mandate blocking, while Sec 4 classifies blocking lists as Tier 2 Expected/omittable (GAP-07). |
| WF-08 | Subscription activation, wallet recharge, and credit consumption | Account Admin or Employer purchases a subscription/wallet recharge, or triggers a billable posting/download/outreach action. | Non-overlapping subscription period active or append-only wallet ledger credited/debited with invoice/refund references and audit trail. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4; Sec 6 p. 5 | Core Workflow 8 extended with Tier 1 subscriptions and payments. |
| WF-09 | Notifications and job alerts dispatch | Workflow state change occurs or scheduled alert matcher (`ACT-20`) finds matching jobs for user alert preferences. | Multilingual notification handed off to external messaging provider (`ACT-15`) and delivery status persisted. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Core Workflow 9. |
| WF-10 | Support tickets and FAQs resolution | User searches FAQs or submits a support ticket for an unresolved issue. | Support ticket triaged, resolved, and closed by Admin with user notified and audit logged. | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 10 | Core Workflow 10 lists support tickets and FAQs, while Sec 4 classifies both as Tier 2 Expected/omittable (GAP-07). |
| WF-11 | Gig marketplace end-to-end lifecycle (posting, one-way bidding, external fulfilment handoff, earnings reconciliation, and rating) | Gig Requester posts a project-based gig request with start/end window and pricing. | Non-overlapping gig assignment accepted, handed off to external Gig Fulfilment System (`ACT-13`), status and earnings reconciled, and completed gig rated. | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5; Sec 7 B35 p. 8 | Primary revenue category lifecycle. |
| WF-12 | Licensed device registration, concurrent login enforcement, and session revocation | Licensed user attempts login from a device, or User/Admin/Account Admin revokes a device or session. | Active session granted within `max_devices_per_user`, or excess login blocked and audited, or target session revoked/expired and released. | STATED | Sec 4 p. 3; Sec 5 RG2 & RG9 p. 4; Sec 7 B45 p. 9 | Enforces Rule Group 9 licensing and concurrency rules. |

Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Initiate candidate self-registration with lowercase email, E.164 phone, password, and consent acceptance. | ACT-04 | FEA-01 | If email is unique and actor is not a Recruiter (BR-04), create user, hashed credential, and consent record; else reject registration. | Unique constraint violation on lowercase email (`uq_user_email`) or DB/access-layer rejection if Recruiter attempts proxy registration. | Sec 2 p. 2; Sec 3 p. 2; Sec 5 RG3 p. 4 |
| WF-01.2 | Submit national identity check to Identity Verification Service and persist returned verification outcome and token. | ACT-11 | FEA-01 | If verification succeeds, mark identity verified with token; if declined, record failed outcome. | External service outage, retry, and idempotency behaviour NOT STATED (GAP-08); raw national ID must never be stored in clear text. | Sec 6 p. 5; Sec 5 RG6 p. 4 |
| WF-01.3 | Authenticate candidate credentials and establish an active session. | ACT-05 | FEA-26 | If credentials match and session count is within licence device limit (see WF-12), issue active session; else deny login. | Invalid credential hash or device-limit exceeded triggers login denial and append-only audit entry. | Sec 4 p. 3; Sec 5 RG9 p. 4 |
| WF-01.4 | Enter personal details, contact details, education, work experience, skills, languages, and profile projects using master-data lookups. | ACT-05 | FEA-02 | If all mandatory fields and FK lookups are valid (no sentinel values, BR-14), persist profile records and recalculate profile completion score; else return validation errors. | FK violation on master data, invalid date range (`end < start`), or nullability/sentinel violation rolls back save. | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG2–RG5 p. 4 |
| WF-01.5 | Create or update a resume from a template and save a new resume version with language tag. | ACT-05 | FEA-03 | If template exists, insert new immutable resume version linked to candidate profile; else reject. | Invalid template FK or storage failure logs system error; exact size/format limits NOT STATED (GAP-24). | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG7 p. 4 |
| WF-01.6 | Complete self-assessment and persist score linked to candidate profile. | ACT-05 | FEA-04 | If assessment completed, record score and append candidate activity log event; if abandoned, save no completed score. | Incomplete submission or timeout handling NOT STATED (GAP-24). | Sec 2 p. 2; Sec 4 p. 3 |
| WF-01.7 | Write candidate activity log and audit trail records for registration and sensitive profile updates. | ACT-05 | FEA-28 | Always append immutable audit event with UTC timestamp and actor ID. | Attempt to update/delete audit trail is blocked by DB privileges; error logged to system error log. | Sec 3 p. 2; Sec 5 RG4 p. 4 |
| WF-02.1 | Search published job requirements using master-data filters and optional geolocation coordinates (`ACT-17`). | ACT-05 | FEA-05 | If actor is authenticated Candidate, record job search history; if Guest (`ACT-04`), return public listings without search history. | Optional geolocation service (`ACT-17`) failure falls back to non-geo filters; exact fallback behaviour NOT STATED (GAP-08). | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 |
| WF-02.2 | View job requirement details and any attached screening questionnaire. | ACT-05 | FEA-05 | If requirement is published and employer is not blocked by candidate, display requirement and questionnaire; else deny/hide. | Unpublished requirement or invalid requirement ID returns not found. | Sec 2 p. 2; Sec 4 p. 3 |
| WF-02.3 | Submit job application with questionnaire responses. | ACT-05 | FEA-06 | If candidate has not already applied and required questionnaire answers are present, insert application in `applied` stage; else reject duplicate/incomplete submission. | Duplicate application unique constraint violation or missing mandatory questionnaire answers rejects insert. | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 6 |
| WF-02.4 | Screen candidate application and transition status through `applied -> shortlisted -> interviewed -> offered`. | ACT-06 | FEA-06 | If acting actor is owning Employer or company-mapped Recruiter (`ACT-07`, BR-01) and candidate has not blocked them (BR-03), persist stage transition; else deny. | Access-layer/DB error if Recruiter is outside owning company or blocked by candidate; invalid stage code rejected by lookup FK. | Sec 2–3 p. 2; Sec 4 p. 3; Sec 5 RG3 p. 4 |
| WF-02.5 | Finalise application outcome as `joined` or `rejected`. | ACT-06 | FEA-06 | If offer accepted and candidate joins, set stage `joined`; if declined or rejected at any stage, set stage `rejected`. | Invalid terminal transition or concurrent update conflict rolls back transaction. | Sec 4 p. 3; Sec 7 p. 6 |
| WF-02.6 | Trigger status change notification to candidate via Messaging Providers (`ACT-15`) and log audit trail. | ACT-15 | FEA-19 | If candidate notification preferences allow channel, dispatch alert and record delivery status; else skip external dispatch. | Messaging provider outage handling and retry policy NOT STATED (GAP-08). | Sec 2 p. 2; Sec 6 p. 5 |
| WF-03.1 | Register new employer or client organisation with company details, locations, tax/registration identifiers (country + type code), and initial Account Admin (`ACT-03`). | ACT-06 | FEA-07 | If tax/registration identifier format is valid and account email is unique, persist organisation in unverified state; else reject. | Unique constraint violation or invalid tax identifier format rejects registration. | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG3 p. 4 |
| WF-03.2 | Submit tax and registration lookup to Company Registration and Tax Verification Service (`ACT-12`). | ACT-12 | FEA-07 | If external lookup succeeds, store verification status and lookup identifiers; if lookup fails/mismatches, flag for manual review. | External verification outage, retry, and idempotency behaviour NOT STATED (GAP-08). | Sec 6 p. 5 |
| WF-03.3 | Review external verification result and approve or reject organisation verification status. | ACT-02 | FEA-07 | If approved, set organisation verified and enable job posting; if rejected, block publishing and record audit event. | Full rejection/resubmission state machine NOT STATED (GAP-26). | Sec 2–3 p. 2; Sec 4 p. 3 |
| WF-03.4 | Map recruiters (`ACT-07`) to the verified organisation with effective start/end dates and configure account hierarchy. | ACT-03 | FEA-08 | If date range satisfies `end >= start` and licence seats allow, activate recruiter mapping; else reject. | DB check constraint fails if `end_date < start_date`; seat exhaustion rejects new active seat (BR-08). | Sec 3 p. 2; Sec 4 p. 3; Sec 7 B34 p. 8 |
| WF-03.5 | Draft job requirement with positions, requirements, salary range, dates, and `consultant_open` boolean flag. | ACT-07 | FEA-09 | If actor is owning Employer (`ACT-06`) or mapped Recruiter (`ACT-07`, BR-01) and check constraints pass (`min_salary <= max_salary`, `end >= start`), save draft; else reject. | DB/access-layer rejects cross-company recruiter access; check constraint rejects inverted salary or date range. | Sec 2–3 p. 2; Sec 5 RG2–RG3 p. 4 |
| WF-03.6 | Verify wallet credit balance and deduct posting credits via append-only wallet ledger (see WF-08). | ACT-07 | FEA-18 | If wallet balance covers posting cost, insert append-only debit entry and proceed to publish; else halt publish and prompt recharge. | Insufficient wallet balance or transactional lock conflict aborts publish cleanly with zero partial debit. | Sec 2 p. 2; Sec 5 RG10 p. 4 |
| WF-03.7 | Set job requirement publish state to published, record audit event, and trigger matching job alerts (WF-09). | ACT-07 | FEA-09 | If published, expose requirement to Job Search (WF-02) and, if `consultant_open = true`, to Consultant Sourcing (WF-06). | Unverified organisation status blocks state transition to published. | Sec 2 p. 2; Sec 3 p. 2; Sec 4 p. 3 |
| WF-04.1 | Verify acting Employer (`ACT-06`) or Recruiter (`ACT-07`) has own-company authority over the target job requirement. | ACT-07 | FEA-10 | If actor's mapped organisation owns the job requirement (BR-01), allow questionnaire authoring; else deny. | DB/access-layer privilege violation blocks cross-company questionnaire creation. | Sec 2–3 p. 2 |
| WF-04.2 | Create questionnaire items, answer types (via master-data enumerations), and mandatory flags in UTF-8. | ACT-07 | FEA-10 | If all items reference valid lookup codes and non-empty prompts, persist questionnaire; else return validation error. | Invalid enumeration FK or null constraint violation rolls back insert. | Sec 2 p. 2; Sec 5 RG3 & RG7 p. 4 |
| WF-04.3 | Attach questionnaire to the job requirement and record audit metadata (`created_at`, `created_by`). | ACT-07 | FEA-10 | If job requirement exists and is owned by actor's company, link questionnaire so WF-02.3 enforces completion; else reject. | FK constraint failure if job requirement does not exist. | Sec 2 p. 2; Sec 5 RG4 p. 4 |
| WF-05.1 | Search candidate profiles by skills, experience, location, and master-data criteria. | ACT-07 | FEA-11 | DB/access-layer query automatically excludes any candidate who has blocked the acting employer or recruiter (BR-03). | Blocked candidates are silently excluded; cross-company access outside own scope is denied. | Sec 2–3 p. 2; Sec 7 B59 p. 10 |
| WF-05.2 | Open a candidate profile and append a profile view history entry. | ACT-07 | FEA-11 | If candidate has not blocked actor, display profile and insert append-only view record (actor, subject, UTC timestamp); else deny. | Direct ID access to a blocked candidate fails at DB/access layer; update/delete on view history denied (BR-12). | Sec 3 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4 |
| WF-05.3 | Shortlist or bookmark candidate against an own-company job requirement. | ACT-07 | FEA-11 | If job requirement belongs to actor's company (BR-01), insert shortlist/bookmark history record; else deny. | DB/access-layer rejects shortlist against another company's job requirement. | Sec 3 p. 2; Sec 4 p. 3; Sec 7 p. 6 |
| WF-05.4 | Request candidate profile download and execute atomic credit deduction. | ACT-07 | FEA-12 | If wallet balance is sufficient and candidate is unblocked, atomically insert append-only wallet debit (BR-11) and append-only profile download history record (BR-12); else deny download. | Insufficient credits or blocking entry rolls back transaction; no download record or debit created. | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4 |
| WF-05.5 | Create a bulk outreach batch selecting target recipients from shortlisted/searched candidates. | ACT-07 | FEA-13 | Filter out any candidate who blocked the sender (BR-03) and validate remaining recipient count against wallet balance; if valid, persist batch and recipient rows. | Zero eligible recipients after blocking filter or insufficient credits aborts batch creation. | Sec 2 p. 2; Sec 3 p. 2; Sec 7 p. 9 |
| WF-05.6 | Deduct bulk outreach credits via append-only wallet ledger and hand off batch messages to Messaging Providers (`ACT-15`). | ACT-15 | FEA-13 | If credit debit succeeds, dispatch messages via `ACT-15` and store per-recipient delivery status; else abort dispatch. | Messaging provider outage, partial batch failure, and idempotency rules NOT STATED (GAP-08). | Sec 2 p. 2; Sec 6 p. 5 |
| WF-06.1 | Browse job requirements filtered strictly to `consultant_open = true`. | ACT-08 | FEA-14 | DB/access layer returns only published requirements where `consultant_open = true` (BR-02). | Direct query by Consultant for a requirement where `consultant_open = false` returns zero rows / access denied. | Sec 2–3 p. 2; Sec 7 B46 p. 9 |
| WF-06.2 | Submit a consultant sourcing request for a selected consultant-open job requirement. | ACT-08 | FEA-14 | If requirement is `consultant_open = true` and no active duplicate request exists, insert sourcing request in requested state; else reject. | DB constraint rejects request against closed requirement or duplicate open request. | Sec 2–3 p. 2; Sec 4 p. 3; Sec 7 B46 p. 9 |
| WF-06.3 | Notify owning Employer (`ACT-06`) of pending consultant sourcing request via Messaging Providers (`ACT-15`). | ACT-15 | FEA-19 | Dispatch notification according to Employer notification preferences and log delivery status. | Messaging provider outage handling NOT STATED (GAP-08). | Sec 2 p. 2; Sec 6 p. 5 |
| WF-06.4 | Employer reviews sourcing request and records acceptance or decline decision. | ACT-06 | FEA-14 | If accepted, unlock consultant candidate shortlisting for that requirement; if declined, close request and notify Consultant. | Non-owning employer attempt is denied at DB/access layer; audit trail records decision. | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 9 |
| WF-06.5 | Upon acceptance, Consultant sources unblocked candidates and submits candidate sourcing shortlist referencing the job requirement shortlist. | ACT-08 | FEA-11 | If sourcing request is accepted and candidate has not blocked the consultant (BR-03), persist shortlist entry; else deny. | Blocked candidate or unaccepted/revoked sourcing request fails DB/access-layer validation. | Sec 2–3 p. 2; Sec 4 p. 3; Sec 7 p. 6 |
| WF-07.1 | Candidate selects an Employer, Recruiter, or Consultant to block. | ACT-05 | FEA-15 | If target entity exists and is not already actively blocked, insert blocking list entry with blocker ID and blocked party ID; else ignore duplicate. | Invalid target FK or duplicate active block constraint prevents redundant rows. | Sec 2–3 p. 2; Sec 7 B53 p. 10 |
| WF-07.2 | Record blocking action in append-only audit trail. | ACT-05 | FEA-28 | Always append immutable audit event with actor, blocked party, and UTC timestamp. | Audit write failure rolls back blocking transaction to preserve compliance. | Sec 3 p. 2; Sec 5 RG4 p. 4 |
| WF-07.3 | Enforce invisibility of the candidate to the blocked party across all search, profile view, download, sourcing, and bulk outreach queries. | ACT-07 | FEA-15 | DB/access-layer visibility predicate checks blocking table; if match exists, exclude candidate from results and deny direct access (BR-03). | Direct API/SQL access attempt by blocked Employer, Recruiter, or Consultant returns zero rows / access denied. | Sec 3 p. 2; Sec 7 B59 p. 10 |
| WF-07.4 | Optionally remove a block if candidate chooses to unblock the party. | ACT-05 | FEA-15 | Soft-delete or deactivate blocking entry and write append-only audit event; visibility resumes on subsequent queries. | Attempt by blocked party to remove their own block is rejected at DB/access layer. | Sec 3 p. 2; Sec 5 RG4 p. 4 |
| WF-08.1 | Account Admin or Employer selects a subscription plan/renewal or wallet recharge amount and creates a payment order. | ACT-03 | FEA-17 | If amount is positive decimal with valid currency code and (for subscriptions) period does not overlap an existing period for the same licence (BR-10), create pending payment order; else reject. | Overlap constraint violation on subscription period (`BR-10`) or non-positive amount check constraint rejects order. | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG3 & RG10 p. 4 |
| WF-08.2 | Hand off payment order to external Payment Gateway (`ACT-10`). | ACT-10 | FEA-17 | Transmit order reference and amount; Talentra stores zero card or bank data. | Payment gateway outage, timeout, and retry behaviour NOT STATED (GAP-08). | Sec 6 p. 5 |
| WF-08.3 | Receive Payment Gateway callback/status update and reconcile payment order idempotently. | ACT-10 | FEA-17 | If payment succeeded and event not already processed, mark order paid and issue invoice; if failed, mark order failed without crediting wallet. | Duplicate webhook idempotency mechanism NOT STATED (GAP-08); failed payment leaves wallet unchanged. | Sec 4 p. 3; Sec 6 p. 5 |
| WF-08.4 | On paid wallet recharge, insert append-only credit entry into wallet ledger; on paid subscription, activate non-overlapping subscription period and licence entitlements. | ACT-03 | FEA-16 | Insert new ledger entry or subscription period record (never update historical ledger rows, BR-11). | Exclusion/constraint violation if concurrent subscription renewal creates overlapping period for same licence (BR-10). | Sec 4 p. 3; Sec 5 RG10 p. 4; Sec 7 B47 p. 9 |
| WF-08.5 | On billable action (job posting WF-03.6, profile download WF-05.4, or bulk outreach WF-05.6), lock wallet balance and insert append-only debit entry. | ACT-07 | FEA-18 | If available balance >= required credits under transactional lock, insert debit entry; else reject billable action. | Insufficient balance or lock timeout aborts transaction; any `UPDATE`/`DELETE` on ledger is denied by DB privileges. | Sec 2 p. 2; Sec 5 RG2 & RG10 p. 4 |
| WF-08.6 | Process payment refund or ledger correction strictly as a new compensating entry referencing the original entry, and log audit trail. | ACT-10 | FEA-17 | Insert refund record and compensating append-only wallet ledger entry with FK to original entry; never mutate original row (BR-11). | Attempting to overwrite original payment/ledger row fails DB immutability rule; gateway refund failure handling NOT STATED (GAP-08). | Sec 4 p. 3; Sec 5 RG10 p. 4 |
| WF-09.1 | User configures notification preferences, job alert preferences, UI language preference, and privacy settings. | ACT-05 | FEA-20 | Persist user preference rows referencing valid master-data language and channel lookup codes. | Invalid lookup FK rejects preference update. | Sec 4 p. 3; Sec 7 p. 6 |
| WF-09.2 | Business event occurs (application update, sourcing decision, gig update) or scheduled job (`ACT-20`) matches newly published jobs against job alert preferences. | ACT-20 | FEA-19 | Identify eligible recipients whose preferences opt in to the event type and channel; if opted out, suppress notification. | High-volume delivery write path requires partitioning/indexing (B57, B73); batch failure retry policy NOT STATED (GAP-08). | Sec 2 p. 2; Sec 7 B57 p. 10, B73 p. 11 |
| WF-09.3 | Resolve notification UI labels via translation key lookup in user's preferred language with default-language fallback (BR-15). | ACT-20 | FEA-27 | If translation exists for user language, render in user language; else fall back to default language without exposing raw key. | Missing default-language translation key logs system error. | Sec 5 RG3 & RG7 p. 4 |
| WF-09.4 | Hand off formatted notification to Messaging and Notification Providers (`ACT-15`) and store delivery status. | ACT-15 | FEA-19 | Persist delivery status (`sent`/`delivered`/`failed`) without retaining message bodies longer than audit requirements. | External messaging provider outage, retry, and idempotency rules NOT STATED (GAP-08). | Sec 6 p. 5 |
| WF-10.1 | User browses multilingual FAQs resolved by translation keys. | ACT-05 | FEA-21 | If FAQ resolves user's question, end workflow; else proceed to ticket submission. | Missing translation falls back to default language (BR-15). | Sec 2 p. 2; Sec 5 RG7 p. 4 |
| WF-10.2 | User submits a support ticket with category and description. | ACT-05 | FEA-21 | Persist support ticket in open state with UTC audit columns and notify Admin queue. | Invalid category lookup FK or missing description rejects submission. | Sec 2 p. 2; Sec 4 p. 3; Sec 7 p. 10 |
| WF-10.3 | Admin (`ACT-02`) triages, responds to, and resolves/closes the support ticket. | ACT-02 | FEA-21 | Update ticket status to resolved/closed, dispatch notification via `ACT-15`, and write audit trail entry. | Non-Admin attempt to close another user's ticket is rejected at DB/access layer; exact SLA/escalation rules NOT STATED (GAP-24). | Sec 2–3 p. 2; Sec 7 p. 10 |
| WF-11.1 | Gig worker maintains a separate gig worker profile with availability windows, service offerings, and decimal charge rates with currency code. | ACT-05 | FEA-22 | Persist gig profile separately from standard candidate profile; validate charge rate >= 0 and availability `end >= start`. | Check constraint fails on negative charge rate or inverted availability window. | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG3 p. 4 |
| WF-11.2 | Gig requester (`ACT-06`) optionally maintains favourite and blacklisted gig worker lists. | ACT-06 | FEA-25 | Insert or update requester-to-gig-worker favourite or blacklist entries with audit metadata. | Duplicate entry on same requester and gig worker prevented by unique constraint. | Sec 2 p. 2; Sec 4 p. 3 |
| WF-11.3 | Gig requester posts a short-duration gig request with start/end window and defined fixed or rate-based price + currency code. | ACT-06 | FEA-23 | If `end >= start` and price is positive decimal with currency code, publish gig request; else reject. | Check constraint rejects `end < start` or non-positive price. | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG2–RG3 p. 4 |
| WF-11.4 | Gig worker applies (one-way bid) to an open gig request. | ACT-05 | FEA-23 | If worker is not blacklisted by requester and application is one-way from worker to request (BR-05), insert gig application; else reject. | Blacklisted worker rejection or duplicate application unique constraint violation; reverse bidding from requester is unsupported by schema. | Sec 2 p. 2; Sec 4 p. 3 |
| WF-11.5 | Gig requester accepts or rejects the gig application; on acceptance, database checks for overlapping gig windows for that gig worker. | ACT-06 | FEA-23 | If rejected, mark application `rejected`; if accepted and worker has zero overlapping accepted gig windows (BR-06), create gig assignment; else reject acceptance. | DB constraint/exclusion violation blocks acceptance if the gig window overlaps an existing accepted gig for the same gig worker (B35). | Sec 2 p. 2; Sec 7 B35 p. 8 |
| WF-11.6 | Hand off accepted gig assignment to external Gig Fulfilment System (`ACT-13`) and persist returned handoff reference. | ACT-13 | FEA-24 | Store external handoff reference and initial assignment status; Talentra does not execute fulfilment itself (BR-07). | External fulfilment system outage, timeout, and idempotency behaviour NOT STATED (GAP-08). | Sec 2 p. 2; Sec 6 p. 5 |
| WF-11.7 | Reconcile gig assignment status and estimated, total, and projected earnings from external Gig Fulfilment System (`ACT-13`) via scheduled job (`ACT-20`). | ACT-20 | FEA-24 | Update assignment status and decimal earnings reference figures with currency code and sync timestamp. | Reconciliation conflict/outage handling and sync frequency NOT STATED (GAP-08). | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 |
| WF-11.8 | Upon gig completion status, Gig Requester submits a rating for the completed gig and logs audit event. | ACT-06 | FEA-24 | If assignment status is completed and not yet rated, persist rating linked to assignment and gig worker; else reject. | Attempt to rate an uncompleted gig or submit duplicate rating fails validation/unique constraint. | Sec 2 p. 2; Sec 4 p. 3 |
| WF-12.1 | Licensed user submits login credentials and device identifier. | ACT-05 | FEA-26 | Validate credential hash and verify user holds an active licence seat (BR-08); if invalid, deny login. | Invalid credentials or unassigned/expired licence seat rejects login and logs login attempt. | Sec 4 p. 3; Sec 5 RG9 p. 4; Sec 7 B36 p. 9 |
| WF-12.2 | Register device if new and acquire DB transactional lock/constraint check on user's active sessions. | ACT-05 | FEA-26 | Count active sessions where `end_time IS NULL` and not expired/revoked against licence `max_devices_per_user` (BR-09). | Transactional lock prevents race conditions under concurrent logins (B45). | Sec 5 RG2 & RG9 p. 4; Sec 7 B45 p. 9 |
| WF-12.3 | Enforce device limit decision at point of login. | ACT-05 | FEA-26 | If active session count < `max_devices_per_user`, insert new active session (`device_id`, `start_time`, `last_activity_time`, `end_time = NULL`); if count >= limit, deny login and write append-only audit trail entry (BR-09). | Exceeding `max_devices_per_user` raises access-layer/DB limit exception and records mandatory audit event; auto-eviction vs. hard-block policy NOT STATED (GAP-27). | Sec 5 RG2 & RG9 p. 4 |
| WF-12.4 | Expire idle sessions via scheduled job (`ACT-19`) or release session on user logout. | ACT-19 | FEA-26 | Set `end_time` to UTC timestamp so expired/logged-out session no longer counts against `max_devices_per_user`. | Exact session inactivity timeout duration NOT STATED (GAP-27). | Sec 5 RG9 p. 4 |
| WF-12.5 | User, Account Admin (`ACT-03`), or Admin (`ACT-02`) explicitly revokes a registered device or active session. | ACT-03 | FEA-26 | Mark session/device revoked with `end_time`, immediately freeing device slot, and write mandatory append-only revocation audit event (BR-09). | Unauthorized user attempting to revoke another organisation's session is denied at DB/access layer; audit write failure rolls back revocation. | Sec 5 RG9 p. 4; Sec 7 B36 p. 9 |

### 3.4 Business requirements and rules (F4)

Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Consolidate Northbridge Workforce Systems' inconsistent legacy job, candidate, and application systems into one unified operational and analytical database. | NOT STATED | STATED | Sec 1 p. 2 | Numeric consolidation/cutover target NOT STATED (GAP-09). |
| BRQ-02 | Support full-scale transactional workflows and analytics across candidates, job requirements, and applications. | 10 million candidate profiles, 1 million job requirements, and 100 million applications | STATED | Sec 1 p. 2; Sec 6 p. 5 | Proven via measured laptop baseline plus extrapolation model. |
| BRQ-03 | Validate search and query performance directly on a laptop-scale synthetic seeded dataset. | 1 million candidate profiles, 100,000 job requirements, and 5 million applications | STATED | Sec 6 p. 5; Sec 7 B60–B61 p. 11 | Direct measurement basis required for full-scale extrapolation. |
| BRQ-04 | Support gig and project-based work as the primary revenue category alongside general staffing, professional staffing, permanent, apprentice, campus, consultant marketplace, and managed remote workforce hiring. | 8 job categories in scope | STATED | Sec 2 p. 2 | Gig work carries distinct business rules and external fulfilment boundary. |
| BRQ-05 | Improve candidate retention and establish a single view of the hiring pipeline. | NOT STATED | STATED | Sec 1 p. 2 | Retention percentage target NOT STATED (GAP-09). |
| BRQ-06 | Exceed data element coverage of major competitor job platforms in domains that matter to Talentra. | Coverage exceeds 3 benchmarked competitors: Naukri, Monster, and LinkedIn | STATED | Sec 4 p. 3 | Evaluated via competitive coverage benchmark. |
| BRQ-07 | Enforce uniform database standards, security classification, licensing, and financial ledger integrity across all modules. | 10 of 10 rule groups (RG1–RG10) compliant or documented with justified deviations | STATED | Sec 5 p. 4 | Verified via mandatory rule compliance table. |
| BRQ-08 | Deliver a defensible database design, seed generator, performance evidence, backup/restore log, and security design note within hackathon constraints. | 2 days duration; 23 milestones (B1–B82) completed across 5 phases | STATED | Cover p. 1; Sec 7 p. 6–11 | Engine: PostgreSQL or MySQL. |

Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | Recruiter own-company scope | A Recruiter (`ROL-07`) views, creates, edits, or acts on any job requirement, questionnaire, shortlist, or application. | DB or access layer permits access only to job requirements assigned to the recruiter's own mapped organisation. | None. | STATED | Sec 3 p. 2; Sec 7 B34 p. 8 | Enforced via effective-dated recruiter mapping. |
| BR-02 | Consultant-open gate | A Consultant (`ROL-08`) views or requests to source for a job requirement. | DB or access layer permits access only where `consultant_open = true`. | None. | STATED | Sec 3 p. 2; Sec 7 B46 p. 9 | Prevents unauthorized consultant visibility. |
| BR-03 | Candidate blocking invisibility | A Candidate has an active blocking entry against an Employer, Recruiter, or Consultant. | DB or access layer hides the candidate completely from the blocked party across search, profile view, download, sourcing, and bulk outreach. | None while block is active. | STATED | Sec 3 p. 2; Sec 7 B59 p. 10 | Mandatory privacy boundary. |
| BR-04 | No proxy candidate registration | A Recruiter attempts to create or register a candidate account. | System rejects registration; recruiters may only contact existing candidates. | None. | STATED | Sec 3 p. 2 | Enforced in WF-01.1. |
| BR-05 | Gig one-way bidding | A gig request is published in the Gig Marketplace. | Only gig workers may apply/bid on gig requests, and the requester accepts or rejects; bids never flow in both directions. | None. | STATED | Sec 2 p. 2 | Distinct gig marketplace rule. |
| BR-06 | Non-overlapping gig windows | A gig requester accepts a gig worker's application for a gig request with a start/end window. | Database constraint/exclusion rule prevents overlapping accepted gig windows for the same gig worker. | None. | STATED | Sec 7 B35 p. 8 | Enforced at assignment acceptance (WF-11.5). |
| BR-07 | External gig fulfilment and earnings boundary | A gig application is accepted. | Fulfilment executes in external Gig Fulfilment System (`ACT-13`); Talentra stores only handoff reference, reconciled status, and externally sourced earnings figures. | None. | STATED | Sec 2 p. 2; Sec 6 p. 5 | Talentra does not run fulfilment itself. |
| BR-08 | Positive integer licence capacities | A subscription licence is created or updated. | `max_users` and `max_devices_per_user` must be explicit positive integers enforced by DB check constraints. | None. | STATED | Sec 5 RG9 p. 4 | Governs seat allocation and device limits. |
| BR-09 | Concurrent login device limit and revocation audit | A licensed user logs in or a device/session is revoked. | Active non-expired, non-revoked sessions cannot exceed `max_devices_per_user` under DB locking/constraints; excess attempts and all revocations are written to the audit trail. | Expired or revoked sessions are excluded from the active count. | STATED | Sec 5 RG2 & RG9 p. 4; Sec 7 B45 p. 9 | Enforced at point of login (WF-12). |
| BR-10 | Non-overlapping subscription periods | A subscription period is created or renewed for a licence. | DB constraint or exclusion rule prevents overlapping subscription date ranges for the same licence. | None. | STATED | Sec 5 RG10 p. 4; Sec 7 B47 p. 9 | Prevents double-billing or conflicting entitlements. |
| BR-11 | Append-only payment and wallet ledgers | Any payment transaction, wallet credit/debit, refund, or correction occurs. | Records are strictly append-only; corrections and refunds are inserted as new entries referencing the original entry, never updates or deletes. | None. | STATED | Sec 5 RG10 p. 4; Sec 7 B47 p. 9 | Enforced by DB privileges. |
| BR-12 | Append-only profile download and view history | An employer or recruiter views or downloads a candidate profile. | Record is appended immutably with actor, subject, UTC timestamp, and credit deduction where applicable. | None. | STATED | Sec 5 RG10 p. 4 | Supports billing reconciliation and candidate privacy. |
| BR-13 | Append-only audit trail for sensitive actions | Any sensitive action, privilege change, blocking event, login limit breach, or revocation occurs. | Action is appended to the audit trail; application users cannot update or delete audit rows. | None. | STATED | Sec 3 p. 2; Sec 5 RG4 p. 4 | Platform-wide security rule. |
| BR-14 | Standard domains, check constraints, and no sentinel values | Any business table column is designed or populated. | Enforce surrogate PKs, FKs with update/delete rules, check constraints (`end >= start`, `min <= max`), UTC timestamps, fixed-precision money + currency code, E.164 phones, lookup enumerations, and zero sentinel values (`0`, `"NA"`, `""`) for missing data. | Documented and justified deviation in schema justification document. | STATED | Sec 5 RG1–RG3, RG5 p. 4 | Mandatory baseline across all 11 modules. |
| BR-15 | Multilingual UTF-8 and UI key fallback | Any text or UI label is stored or rendered. | Store all text in UTF-8; store UI strings by key per language with defined fallback to default language; store user-entered text once with language recorded where known. | None. | STATED | Sec 5 RG3 & RG7 p. 4 | Keys are never displayed to users. |
| BR-16 | No employer sub-roles in current version | Privileges are assigned inside an employer organisation. | Separate internal employer sub-roles (e.g., posting, interviewing, pipeline roles) are explicitly out of scope for this version. | Documented extensibility path for future versions. | STATED | Sec 3 p. 2 | Constrains RBAC design in Phase 1–2. |

### 3.5 Data entities (F5)

Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | User | id, email (lowercase unique), phone_e164, phone_country, full_name, status, deleted_at, audit_cols | active, inactive, soft_deleted | User entry | Personal | STATED | Sec 4 p. 3; Sec 5 RG3–RG4 p. 4 | Core identity record across all human actors. |
| ENT-02 | Credential | id, user_id, password_hash, hash_algorithm, rotated_at, audit_cols | active, rotated, revoked | User entry | Sensitive | STATED | Sec 4 p. 3; Sec 5 RG6 p. 4; Sec 7 B56 p. 10 | Requires hashing/encryption; unique constraint on credentials. |
| ENT-03 | Role and Permission | id, role_code, permission_code, module_scope, active_flag, audit_cols | active, inactive | Import | Internal | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 7 B24 p. 8 | Enforces RBAC across 9 named roles. |
| ENT-04 | Consent Record | id, user_id, consent_type_code, granted_at, withdrawn_at, audit_cols | granted, withdrawn | User entry | Personal | STATED | Sec 4 p. 3; Sec 7 B50 p. 10 | Exact consent purposes/withdrawal flow NOT STATED (GAP-15). |
| ENT-05 | Audit Trail Event | id, actor_user_id, action_code, entity_type, entity_id, occurred_at_utc, details | appended | Calculated | Internal | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 5 RG4 p. 4 | Strictly append-only; no update/delete by application users. |
| ENT-06 | Blocking List Entry | id, blocker_user_id, blocked_party_type, blocked_party_id, active_flag, audit_cols | active, removed | User entry | Personal | CONFLICTING | Sec 3 p. 2; Sec 4 p. 3; Sec 7 B59 p. 10 | Mandatory in Sec 3 vs. Tier 2 in Sec 4 (GAP-07). |
| ENT-07 | Candidate Profile | id, user_id, personal_details, contact_details, education, work_experience, skills, languages, projects, completion_score, audit_cols | draft, active, soft_deleted | User entry | Personal | STATED | Sec 4 p. 3; Sec 7 p. 6 | Core Tier 1 candidate entity; retention rules per entity. |
| ENT-08 | Resume Version | id, candidate_profile_id, template_id, version_no, resume_body, language_code, audit_cols | created, superseded | User entry | Personal | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG7 p. 4 | Core Workflow 1 vs. Tier 2 in Sec 4 (GAP-07). |
| ENT-09 | Assessment and Score | id, candidate_profile_id, assessment_id, score_value, taken_at_utc, audit_cols | started, completed | Calculated | Personal | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3 | Core Workflow 1 vs. Tier 2 in Sec 4 (GAP-07). |
| ENT-10 | Organisation and Client Account | id, parent_org_id, company_name, locations, tax_id_value, tax_id_country, tax_id_type, verification_status_code, account_status_code, audit_cols | unverified, verified | User entry | Sensitive | STATED | Sec 4 p. 3; Sec 5 RG3 & RG6 p. 4; Sec 7 p. 6 | Sensitive due to tax/registration identifiers; full verification states NOT STATED (GAP-26). |
| ENT-11 | Recruiter Mapping | id, organisation_id, recruiter_user_id, effective_start_date, effective_end_date, active_flag, audit_cols | active, ended | User entry | Internal | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 7 B34 p. 8 | Effective-dated mapping enforcing BR-01. |
| ENT-12 | Job Requirement | id, organisation_id, job_category_code, title, description, language_code, positions_count, min_salary, max_salary, currency_code, publish_state_code, consultant_open, start_date, end_date, audit_cols | draft, published, closed | User entry | Internal | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG2–RG3 p. 4 | Supports 8 job categories and consultant openness flag. |
| ENT-13 | Job Questionnaire | id, job_requirement_id, question_text, answer_type_code, mandatory_flag, sort_order, audit_cols | active, inactive | User entry | Internal | STATED | Sec 2 p. 2; Sec 7 p. 6 | Attached to job requirements for applicant screening. |
| ENT-14 | Application | id, job_requirement_id, candidate_profile_id, status_code, questionnaire_responses, applied_at_utc, audit_cols | applied, shortlisted, interviewed, offered, joined, rejected | User entry | Personal | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 B61 p. 11 | High-volume partitioned table (5M laptop / 100M full scale). |
| ENT-15 | Sourcing Request | id, job_requirement_id, consultant_user_id, decision_status_code, decided_by_user_id, decided_at_utc, audit_cols | requested, accepted, declined | User entry | Internal | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 B37 p. 9 | Governed by BR-02 (`consultant_open = true`). |
| ENT-16 | Bulk Outreach Batch and Recipient | id, organisation_id, sender_user_id, job_requirement_id, candidate_profile_id, delivery_status_code, credit_deduction, audit_cols | queued, sent, delivered, failed | User entry | Personal | STATED | Sec 2 p. 2; Sec 7 B37 p. 9 | Excludes blocked candidates; tracks external delivery status. |
| ENT-17 | Gig Worker Profile | id, user_id, availability_start, availability_end, service_offerings, charge_rate, currency_code, audit_cols | active, unavailable | User entry | Personal | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 7 B26 p. 8 | Separate from permanent/temporary candidate profile. |
| ENT-18 | Gig Request | id, requester_org_id, requester_user_id, start_window, end_window, pricing_type_code, price_amount, currency_code, status_code, audit_cols | open, assigned, completed, cancelled | User entry | Internal | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG3 p. 4 | Short-duration project-based work request. |
| ENT-19 | Gig Application | id, gig_request_id, gig_worker_profile_id, application_status_code, applied_at_utc, audit_cols | applied, accepted, rejected | User entry | Personal | STATED | Sec 2 p. 2; Sec 4 p. 3 | One-way worker-to-request bidding only (BR-05). |
| ENT-20 | Gig Assignment, Handoff and Rating | id, gig_request_id, gig_worker_profile_id, start_window, end_window, external_handoff_ref, fulfilment_status_code, estimated_earnings, total_earnings, projected_earnings, currency_code, rating_score, audit_cols | handed_off, in_progress, completed, rated | External system | Internal | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5; Sec 7 B35 p. 8 | Enforces non-overlapping worker windows (BR-06); earnings sourced externally. |
| ENT-21 | Gig Favourite and Blacklist | id, requester_org_id, gig_worker_profile_id, list_type_code, audit_cols | active, removed | User entry | Internal | STATED | Sec 2 p. 2; Sec 4 p. 3 | Distinguishes favourite vs. blacklisted gig workers per requester. |
| ENT-22 | Subscription Plan and Period | id, plan_id, licence_id, period_start, period_end, subscription_status_code, entitlements, audit_cols | active, renewed, cancelled, expired | User entry | Internal | STATED | Sec 4 p. 3; Sec 5 RG10 p. 4; Sec 7 B47 p. 9 | Non-overlapping periods per licence enforced by constraint/exclusion rule. |
| ENT-23 | Licence and Seat Allocation | id, organisation_id, max_users, max_devices_per_user, allocated_user_id, seat_status_code, audit_cols | allocated, released | User entry | Internal | STATED | Sec 4 p. 3; Sec 5 RG9 p. 4; Sec 7 B36 p. 9 | Positive integer check constraints on `max_users` and `max_devices_per_user`. |
| ENT-24 | Device and Active Session | id, user_id, device_identifier, start_time_utc, last_activity_time_utc, end_time_utc, session_status_code, audit_cols | active, expired, revoked | Calculated | Personal | STATED | Sec 4 p. 3; Sec 5 RG9 p. 4; Sec 7 B45 p. 9 | Active sessions counted against `max_devices_per_user` at login. |
| ENT-25 | Payment Order, Invoice and Refund | id, organisation_id, gateway_txn_ref, amount, currency_code, payment_status_code, invoice_number, refund_of_payment_id, audit_cols | pending, paid, failed, refunded | External system | Sensitive | STATED | Sec 4 p. 3; Sec 5 RG6 & RG10 p. 4; Sec 6 p. 5 | Sensitive due to payment references; zero card/bank data stored. |
| ENT-26 | Wallet and Credit Ledger Entry | id, wallet_id, organisation_id, entry_type_code, credit_amount, currency_code, reference_entry_id, occurred_at_utc, audit_cols | appended | Calculated | Internal | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 5 RG10 p. 4 | Strictly append-only; corrections reference original entry. |
| ENT-27 | Profile Download and View History | id, actor_user_id, candidate_profile_id, event_type_code, credit_deduction, wallet_ledger_id, occurred_at_utc | appended | Calculated | Personal | STATED | Sec 4 p. 3; Sec 5 RG10 p. 4 | Strictly append-only audit of profile views and credit-billed downloads. |
| ENT-28 | Notification Preference and Delivery | id, user_id, channel_code, alert_criteria, language_code, privacy_settings, delivery_status_code, sent_at_utc, audit_cols | queued, sent, delivered, failed | External system | Personal | STATED | Sec 4 p. 3; Sec 6 p. 5; Sec 7 B57 p. 10, B73 p. 11 | High-volume partitioned delivery table; message bodies not stored beyond audit need. |
| ENT-29 | Support Ticket and FAQ | id, user_id, category_code, subject, status_code, faq_translation_key, assigned_admin_id, audit_cols | open, in_progress, resolved, closed | User entry | Internal | CONFLICTING | Sec 2 p. 2; Sec 4 p. 3; Sec 7 B48 p. 10 | Core Workflow 10 vs. Tier 2 in Sec 4 (GAP-07). |
| ENT-30 | Master Data Lookup and UI Translation | id, domain_code, item_code, language_code, display_name, translation_key, active_flag, sort_order | active, inactive | Import | Public | STATED | Sec 4 p. 3; Sec 5 RG3 & RG7 p. 4; Sec 7 p. 6 | Cities, states, countries, skills, qualifications, industries, roles, types, and UI labels. |

Relationships (F5.3)

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-01 | One to many | ENT-02 | Sec 7 B53 p. 10 |
| ENT-01 | Many to many | ENT-03 | Sec 7 B27 p. 8 |
| ENT-01 | One to many | ENT-04 | Sec 7 B53 p. 10 |
| ENT-01 | One to many | ENT-05 | Sec 7 B53 p. 10 |
| ENT-01 | One to many | ENT-06 | Sec 7 B53 p. 10 |
| ENT-01 | One to one | ENT-07 | Sec 4 p. 3; Sec 7 p. 6 |
| ENT-07 | One to many | ENT-08 | Sec 4 p. 3; Sec 7 p. 6 |
| ENT-07 | One to many | ENT-09 | Sec 4 p. 3; Sec 7 p. 6 |
| ENT-10 | One to many | ENT-10 | Sec 4 p. 3; Sec 7 B28 p. 8 |
| ENT-10 | One to many | ENT-11 | Sec 7 B28 p. 8 |
| ENT-01 | One to many | ENT-11 | Sec 7 B28 p. 8 |
| ENT-10 | One to many | ENT-12 | Sec 4 p. 3; Sec 7 p. 6 |
| ENT-12 | One to many | ENT-13 | Sec 2 p. 2; Sec 7 p. 6 |
| ENT-12 | One to many | ENT-14 | Sec 4 p. 3; Sec 7 p. 7 |
| ENT-07 | One to many | ENT-14 | Sec 4 p. 3; Sec 7 p. 7 |
| ENT-12 | One to many | ENT-15 | Sec 7 B40 p. 9 |
| ENT-01 | One to many | ENT-15 | Sec 7 B40 p. 9 |
| ENT-12 | One to many | ENT-16 | Sec 7 B40 p. 9 |
| ENT-07 | One to many | ENT-16 | Sec 7 B40 p. 9 |
| ENT-01 | One to one | ENT-17 | Sec 2 p. 2; Sec 4 p. 3 |
| ENT-10 | One to many | ENT-18 | Sec 2 p. 2; Sec 7 B26 p. 8 |
| ENT-18 | One to many | ENT-19 | Sec 2 p. 2; Sec 7 B26 p. 8 |
| ENT-17 | One to many | ENT-19 | Sec 2 p. 2; Sec 7 B26 p. 8 |
| ENT-18 | One to one | ENT-20 | Sec 7 B29 p. 8 |
| ENT-17 | One to many | ENT-20 | Sec 7 B29 p. 8, B35 p. 8 |
| ENT-10 | One to many | ENT-21 | Sec 2 p. 2; Sec 4 p. 3 |
| ENT-17 | One to many | ENT-21 | Sec 2 p. 2; Sec 4 p. 3 |
| ENT-23 | One to many | ENT-22 | Sec 7 B41 p. 9 |
| ENT-10 | One to many | ENT-23 | Sec 4 p. 3; Sec 7 B39 p. 9 |
| ENT-01 | One to many | ENT-23 | Sec 7 B39 p. 9 |
| ENT-01 | One to many | ENT-24 | Sec 7 B39 p. 9 |
| ENT-22 | One to many | ENT-25 | Sec 7 B41 p. 9 |
| ENT-10 | One to many | ENT-26 | Sec 4 p. 3; Sec 7 B41 p. 9 |
| ENT-25 | One to many | ENT-26 | Sec 5 RG10 p. 4; Sec 7 B41 p. 9 |
| ENT-01 | One to many | ENT-27 | Sec 4 p. 3; Sec 5 RG10 p. 4 |
| ENT-07 | One to many | ENT-27 | Sec 4 p. 3; Sec 5 RG10 p. 4 |
| ENT-26 | One to many | ENT-27 | Sec 4 p. 3; Sec 5 RG10 p. 4 |
| ENT-01 | One to many | ENT-28 | Sec 7 B51 p. 10 |
| ENT-01 | One to many | ENT-29 | Sec 7 B48 p. 10 |
| ENT-30 | One to many | ENT-12 | Sec 4 p. 3; Sec 5 RG3 p. 4 |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | 10,000,000 candidate profiles (full-scale target); 1,000,000 candidate profiles (laptop-scale seed) | Whole system | STATED | Sec 1 p. 2; Sec 6 p. 5 | Full-scale validated via measured laptop baseline and extrapolation. |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | Sec 6 p. 5 | Concurrent peak user target not provided in Docket (GAP-10). |
| NFR-SCA-03 | N1.3 Data volume | Full scale: 10,000,000 candidate profiles, 1,000,000 job requirements, 100,000,000 applications; Laptop seed: 1,000,000 candidate profiles, 100,000 job requirements, 5,000,000 applications | Whole system | STATED | Sec 6 p. 5; Sec 7 B60–B61 p. 11 | Partitioning required for application and notification tables (B73). |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | Sec 6 p. 5 | Annual percentage growth rate not provided in Docket (GAP-11). |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | Sec 7 B70 p. 11 | B70 requires p50/p95/p99 latency measurement using missing Section 10; numeric latency SLA absent (GAP-03, GAP-12). |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | Sec 6 p. 5 | Monthly uptime SLA percentage not provided in Docket (GAP-13). |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | Sec 5 p. 4 | Docket names no external law or regulatory standard (GAP-14). |
| NFR-CMP-02 | N2.2 Obligation | Comply with all 10 mandatory Data Standards and Domain Rules (RG1–RG10) and record any justified deviation in the rule compliance table. | Whole system | STATED | Sec 5 p. 4 | Undocumented deviations are scored as defects. |
| NFR-CMP-03 | N2.3 Consent | Capture and store user consent records in Identity and accounts; exact consent purposes and withdrawal workflow NOT STATED. | MOD-04 | STATED | Sec 4 p. 3; Sec 7 B50 p. 10 | Missing purpose list and withdrawal mechanics logged (GAP-15). |
| NFR-CMP-04 | N2.4 Data retention | State retention rules per candidate entity covering deletion on request and deletion on inactivity, implemented in schema or scheduled process; exact durations NOT STATED. | MOD-02 | STATED | Sec 5 RG4 p. 4 | Missing numeric retention periods logged (GAP-16). |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | Sec 5 p. 4 | Data residency country/region not provided in Docket (GAP-17). |
| NFR-CMP-06 | N2.6 Audit evidence | Provide append-only audit trail of sensitive actions, completed rule compliance table, integration boundary table, seed validation report, and per-module access/audit test results. | Whole system | STATED | Sec 3 p. 2; Sec 5 p. 4; Sec 6 p. 5; Sec 7 B66, B79 p. 11 | Reviewed at Gate 2 and panel defence. |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password | MOD-04 | STATED | Sec 4 p. 3; Sec 7 B78 p. 11 | Password hashing explicitly required in B78; SSO/MFA/OTP not stated. |
| NFR-SEC-02 | N3.2 Access control | Both | Whole system | STATED | Sec 3 p. 2; Sec 7 B33 p. 8, B78–B79 p. 11 | Enforced by role (9 roles) and by attribute (own-company scope, consultant-open gate, blocking lists) in DB or access layer. |
| NFR-SEC-03 | N3.3 Encryption | At rest | Whole system | STATED | Sec 5 RG6 p. 4; Sec 7 B75–B77 p. 11 | Encryption, tokenisation, or masking required for Sensitive columns (national IDs, tax IDs, payment refs, credentials, contact details); in-transit TLS requirement NOT STATED (GAP-18). |
| NFR-SEC-04 | N3.4 Audit log | Every sensitive action, login attempt exceeding device limit, and device/session revocation must be recorded in an append-only audit trail immutable to application users. | Whole system | STATED | Sec 3 p. 2; Sec 5 RG4 & RG9 p. 4 | Enforced via DB permissions. |
| NFR-SEC-05 | N3.5 Threat protection | Produce a schema threat model with RBAC, audit trail, password hashing, and session controls, and execute per-module access and audit verification tests (B78–B79). | Whole system | STATED | Sec 7 B78–B79 p. 11 | Consolidated into Security Design Note (B81). |
| NFR-SEC-06 | N3.6 Backup and recovery | NOT STATED | Whole system | NOT STATED | Sec 7 B80 p. 11 | B80 requires backup/restore timed against RTO in missing Section 10; numeric RTO and RPO hours absent (GAP-03, GAP-19). |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | NOT STATED | Whole system | NOT STATED | Sec 1 p. 2 | UI build is out of scope; target client form factors (Web/Mobile/Tablet) not stated (GAP-20). |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | Sec 1 p. 2 | WCAG accessibility level not provided in Docket (GAP-21). |
| NFR-UX-03 | N4.3 Languages | UTF-8 end-to-end multilingual UI data support with translation keys per language and defined fallback to default language; exact language list NOT STATED. | MOD-01 | STATED | Sec 1 p. 2; Sec 5 RG3 & RG7 p. 4 | Specific supported language codes not listed (GAP-22). |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | Sec 1 p. 2 | Task completion time or click-count targets not provided (GAP-23). |
| NFR-UX-05 | N4.5 Notifications | Workflow notifications, job alerts, and bulk outreach delivered via Email, SMS, and Messaging app governed by user notification and alert preferences. | MOD-10 | STATED | Sec 2 p. 2; Sec 4 p. 3; Sec 6 p. 5 | Delivery status tracked per notification. |
| NFR-UX-06 | N4.6 Error help | NOT STATED | Whole system | NOT STATED | Sec 4 p. 3 | System error logging is Tier 1, but user-facing error help text is not stated (GAP-24). |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | Sec 3 p. 2; Sec 4 p. 3; Sec 5 RG9 p. 4 | Inferred because multiple employer/client organisations share one platform with strict own-company isolation, account hierarchies, and per-organisation licences. |
| NFR-MT-02 | N5.2 Tenant | Employer or client organisation account (including its organisation hierarchy) | MOD-05 | INFERRED | Sec 4 p. 3; Sec 7 p. 6 | Inferred from Organisation and account module owning company details, mapped recruiters, and account status. |
| NFR-MT-03 | N5.3 Data separation | Shared tables | Whole system | INFERRED | Sec 3 p. 2; Sec 5 RG2 & RG6 p. 4 | Inferred from unified operational database design enforcing organisation scoping via foreign keys and DB/access-layer privileges. |
| NFR-MT-04 | N5.4 Tenant settings | Organisation details, locations, effective-dated recruiter mappings, job `consultant_open` flags, and gig worker favourite/blacklist lists. | MOD-05 | STATED | Sec 2–4 p. 2–3; Sec 7 p. 6 | Controlled per employer/client organisation. |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin (`ROL-03`) manages account profile, account administrators, account status, organisation hierarchy, licences, and mapped recruiters (employer sub-roles explicitly out of scope). | MOD-05 | STATED | Sec 3 p. 2; Sec 4 p. 3; Sec 7 p. 6 | Constrained by BR-16. |
| NFR-MT-06 | N5.6 Tenant limits | Maximum users (seats) per subscription licence and maximum active devices/sessions per user enforced via positive-integer check constraints and transactional locking. | MOD-07 | STATED | Sec 4 p. 3; Sec 5 RG2 & RG9 p. 4 | Enforced by BR-08 and BR-09. |

## 5. Links

One row for each feature.

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-01, BRQ-02 | BR-04, BR-13, BR-14 | ENT-01, ENT-02, ENT-03, ENT-04, ENT-05 |
| FEA-02 | BRQ-01, BRQ-05, BRQ-06 | BR-14, BR-15 | ENT-01, ENT-07, ENT-30 |
| FEA-03 | BRQ-05, BRQ-06 | BR-14, BR-15 | ENT-07, ENT-08 |
| FEA-04 | BRQ-05, BRQ-06 | BR-14 | ENT-07, ENT-09 |
| FEA-05 | BRQ-02, BRQ-03, BRQ-04 | BR-03, BR-14, BR-15 | ENT-12, ENT-30 |
| FEA-06 | BRQ-01, BRQ-02, BRQ-05 | BR-01, BR-03, BR-14 | ENT-07, ENT-12, ENT-13, ENT-14 |
| FEA-07 | BRQ-01, BRQ-06 | BR-13, BR-14 | ENT-01, ENT-05, ENT-10 |
| FEA-08 | BRQ-07 | BR-01, BR-14, BR-16 | ENT-01, ENT-10, ENT-11 |
| FEA-09 | BRQ-02, BRQ-04 | BR-01, BR-02, BR-14, BR-15 | ENT-10, ENT-12, ENT-30 |
| FEA-10 | BRQ-04 | BR-01, BR-14, BR-15 | ENT-12, ENT-13, ENT-30 |
| FEA-11 | BRQ-05, BRQ-06 | BR-01, BR-03, BR-12 | ENT-07, ENT-12, ENT-14, ENT-27 |
| FEA-12 | BRQ-07 | BR-01, BR-03, BR-11, BR-12 | ENT-07, ENT-26, ENT-27 |
| FEA-13 | BRQ-04, BRQ-05 | BR-01, BR-03, BR-11 | ENT-07, ENT-12, ENT-16, ENT-26 |
| FEA-14 | BRQ-04 | BR-02, BR-03, BR-13 | ENT-01, ENT-12, ENT-15 |
| FEA-15 | BRQ-05, BRQ-07 | BR-03, BR-13 | ENT-01, ENT-05, ENT-06, ENT-10 |
| FEA-16 | BRQ-07 | BR-08, BR-10, BR-14 | ENT-10, ENT-22, ENT-23 |
| FEA-17 | BRQ-07 | BR-10, BR-11, BR-13, BR-14 | ENT-10, ENT-22, ENT-25, ENT-26 |
| FEA-18 | BRQ-07 | BR-11, BR-12, BR-14 | ENT-10, ENT-26, ENT-27 |
| FEA-19 | BRQ-05 | BR-14, BR-15 | ENT-01, ENT-28, ENT-30 |
| FEA-20 | BRQ-05 | BR-14, BR-15 | ENT-01, ENT-28, ENT-30 |
| FEA-21 | BRQ-05 | BR-13, BR-15 | ENT-01, ENT-05, ENT-29, ENT-30 |
| FEA-22 | BRQ-04, BRQ-06 | BR-14, BR-15 | ENT-01, ENT-17, ENT-30 |
| FEA-23 | BRQ-04 | BR-05, BR-06, BR-14 | ENT-10, ENT-17, ENT-18, ENT-19 |
| FEA-24 | BRQ-04 | BR-06, BR-07, BR-13, BR-14 | ENT-17, ENT-18, ENT-20 |
| FEA-25 | BRQ-04 | BR-14 | ENT-10, ENT-17, ENT-21 |
| FEA-26 | BRQ-07 | BR-08, BR-09, BR-13 | ENT-01, ENT-02, ENT-05, ENT-23, ENT-24 |
| FEA-27 | BRQ-07, BRQ-08 | BR-14, BR-15 | ENT-30 |
| FEA-28 | BRQ-07, BRQ-08 | BR-13, BR-14 | ENT-01, ENT-05 |

One row for each compliance obligation.

| Obligation | Entities covered |
| --- | --- |
| NFR-CMP-02 | ENT-01, ENT-02, ENT-03, ENT-04, ENT-05, ENT-06, ENT-07, ENT-08, ENT-09, ENT-10, ENT-11, ENT-12, ENT-13, ENT-14, ENT-15, ENT-16, ENT-17, ENT-18, ENT-19, ENT-20, ENT-21, ENT-22, ENT-23, ENT-24, ENT-25, ENT-26, ENT-27, ENT-28, ENT-29, ENT-30 |
| NFR-CMP-03 | ENT-01, ENT-04 |
| NFR-CMP-04 | ENT-01, ENT-07, ENT-08, ENT-09, ENT-14, ENT-17 |
| NFR-CMP-06 | ENT-05, ENT-24, ENT-25, ENT-26, ENT-27 |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | NOT STATED: Source document version and release date are absent from the Hackathon Docket PDF. | Section 1 Document details | What is the official version number and release date of the Talentra Hackathon Docket? | Northbridge Workforce Systems | NOT STATED |
| GAP-02 | NOT STATED: Section 8 (Analytics KPIs) is referenced in Section 7 (p. 6, p. 10) but is missing from the Docket PDF. | MOD-11 | Can Northbridge provide Section 8 with the exact KPI definitions, dimensions, and facts required for the Analytics layer? | Northbridge Workforce Systems | NOT STATED |
| GAP-03 | NOT STATED: Section 10 (Query latency measurement method and RTO target) is referenced in B70 and B80 (p. 11) but is missing from the Docket PDF. | NFR-SCA-05, NFR-SEC-06 | Can Northbridge provide Section 10 specifying the latency benchmark method and target RTO hours? | Northbridge Workforce Systems | NOT STATED |
| GAP-04 | NOT STATED: Section 12 (10 million profile laptop exclusion details) is referenced in Section 1 (p. 2) but is missing from the Docket PDF. | BRQ-02, NFR-SCA-01 | Can Northbridge provide Section 12 detailing the 10 million profile extrapolation constraints? | Northbridge Workforce Systems | NOT STATED |
| GAP-05 | CONFLICTING: Gig marketplace is listed as Phase 3 on p. 6 vs. Phase 2 Milestone 7 on p. 8, and Sec 2 p. 2 leaves open shared vs. separate gig schema architecture. | MOD-06 | Should Gig marketplace be delivered in Phase 2 or Phase 3, and does Northbridge prefer a shared job/application model or a separate gig subsystem? | Northbridge Workforce Systems | NOT STATED |
| GAP-06 | CONFLICTING: Notifications, preferences and community and Analytics layer are listed as Individual Phase 3 modules on p. 6 vs. Team Phase 4 modules on p. 10. | MOD-10, MOD-11 | Are MOD-10 and MOD-11 owned by individual members in Phase 3 or jointly by the Team in Phase 4? | Northbridge Workforce Systems | NOT STATED |
| GAP-07 | CONFLICTING: Core Workflows (Sec 2 p. 2) and Sec 3 require resumes, self-assessments, blocking lists, support tickets, and FAQs, whereas Sec 4 p. 3 classifies them as Tier 2 Expected/omittable. | FEA-03, FEA-04, FEA-15, FEA-21, WF-01, WF-07, WF-10, ENT-06, ENT-08, ENT-09, ENT-29 | Should blocking lists, resumes, self-assessments, support tickets, and FAQs be promoted to Tier 1 Mandatory to align with Core Workflows and Section 3 rules? | Northbridge Workforce Systems | NOT STATED |
| GAP-08 | NOT STATED: Data ownership, outage/failure behaviour, idempotency, and audit rules for all 9 external integration boundaries (`ACT-10` to `ACT-18`) are marked `(Participant decision)` in Sec 6 p. 5. | WF-01.2, WF-02.1, WF-02.6, WF-03.2, WF-05.6, WF-06.3, WF-08.2, WF-08.3, WF-08.6, WF-09.4, WF-11.6, WF-11.7 | What baseline SLA, retry, idempotency key, and degraded-mode rules must Talentra enforce when each external provider is unavailable? | Architecture Lead | NOT STATED |
| GAP-09 | NOT STATED: Numeric success measures are missing for legacy consolidation (`BRQ-01`) and candidate retention improvement (`BRQ-05`). | BRQ-01, BRQ-05 | What quantitative targets define successful legacy unification and candidate retention improvement? | Northbridge Workforce Systems | NOT STATED |
| GAP-10 | NOT STATED: Peak concurrent active users (`N1.2`) is not stated in the Docket. | NFR-SCA-02 | What peak concurrent user load must Talentra sustain during peak hiring or campus drives? | Northbridge Workforce Systems | NOT STATED |
| GAP-11 | NOT STATED: Annual data and user growth percentage (`N1.4`) is not stated in the Docket. | NFR-SCA-04 | What annual growth rate should be factored into capacity and partitioning projections? | Northbridge Workforce Systems | NOT STATED |
| GAP-12 | NOT STATED: Numeric maximum response time target (`N1.5`) at peak load is not stated. | NFR-SCA-05 | What p50, p95, and p99 latency targets (in seconds/milliseconds) apply to core transactional and search queries? | Northbridge Workforce Systems | NOT STATED |
| GAP-13 | NOT STATED: Monthly availability uptime percentage (`N1.6`) is not stated. | NFR-SCA-06 | What monthly availability percentage SLA is required for Talentra? | Northbridge Workforce Systems | NOT STATED |
| GAP-14 | NOT STATED: Applicable external laws, regulations, or compliance standards (`N2.1`) are not stated. | NFR-CMP-01 | Which privacy, employment, or financial regulations (e.g., data protection or tax laws) govern Talentra? | Legal / Compliance | NOT STATED |
| GAP-15 | NOT STATED: Specific consent purposes and consent withdrawal workflow mechanics (`N2.3`) are not stated. | NFR-CMP-03, ENT-04 | What consent purposes must be captured separately, and what downstream data actions occur when consent is withdrawn? | Legal / Compliance | NOT STATED |
| GAP-16 | NOT STATED: Numeric candidate data retention durations for inactivity and deletion-on-request (`N2.4`) are not stated. | NFR-CMP-04 | After how many months/years of inactivity must candidate data be purged or anonymised, and what is the SLA for deletion on request? | Legal / Compliance | NOT STATED |
| GAP-17 | NOT STATED: Data residency country or region (`N2.5`) is not stated. | NFR-CMP-05 | In which country or geographic region must Talentra operational and backup data reside? | Northbridge Workforce Systems | NOT STATED |
| GAP-18 | NOT STATED: Encryption in transit requirement (`N3.3`) is not stated alongside at-rest PII encryption/tokenisation/masking. | NFR-SEC-03 | What TLS version and transport encryption standards are mandatory for client-to-DB and external integration traffic? | Security Lead | NOT STATED |
| GAP-19 | NOT STATED: Numeric RPO (data loss hours) and RTO (downtime hours) (`N3.6`) are not stated. | NFR-SEC-06 | What exact RPO and RTO values govern database backup and restore validation in B80? | Northbridge Workforce Systems | NOT STATED |
| GAP-20 | NOT STATED: Target UI client devices (`N4.1`: Web, Mobile, Tablet) are not stated because UI is out of scope. | NFR-UX-01 | Which device classes will future Talentra front-ends support for session and device registration tracking? | Product Owner | NOT STATED |
| GAP-21 | NOT STATED: WCAG accessibility compliance level (`N4.2`) is not stated. | NFR-UX-02 | Which WCAG accessibility standard (A, AA, or AAA) will apply to the UI layer? | Product Owner | NOT STATED |
| GAP-22 | NOT STATED: Exact list of supported UI languages and default fallback language (`N4.3`) is not stated. | NFR-UX-03 | Which specific UI language codes must be seeded in the translation table, and which language is the default fallback? | Product Owner | NOT STATED |
| GAP-23 | NOT STATED: Ease-of-use targets (`N4.4`) in seconds or clicks are not stated. | NFR-UX-04 | Are there target completion times or click limits for core workflows such as job application or gig posting? | Product Owner | NOT STATED |
| GAP-24 | NOT STATED: User-facing error help text (`N4.6`), resume size limits, assessment timeout rules, and support ticket SLAs are not stated. | NFR-UX-06, WF-01.5, WF-01.6, WF-10.3 | What standardized user-facing error messages, file limits, and support resolution SLAs apply? | Product Owner | NOT STATED |
| GAP-25 | NOT STATED: Detailed workflow steps and permissions for Placement Officer (TPO) (`ACT-09`) and Guest (`ACT-04`) are not stated. | ACT-04, ACT-09, ROL-09 | What exact actions, data scopes, and workflows do Placement Officers (TPOs) perform in campus/fresher hiring? | Northbridge Workforce Systems | NOT STATED |
| GAP-26 | NOT STATED: Employer/client verification full state transitions and rejection/resubmission workflow are not stated. | WF-03.3, ENT-10 | What happens when external tax/company verification fails or Admin rejects an organisation (resubmission limit, appeal, suspension)? | Product Owner | NOT STATED |
| GAP-27 | NOT STATED: Session inactivity expiry duration and device-limit conflict policy (hard block new login vs. evict oldest session) are not stated. | WF-12.3, WF-12.4 | After how many minutes of inactivity does a session expire, and should exceeding `max_devices_per_user` always block the new login or allow revoking an existing session? | Security Lead | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| Cover p. 1 | Confidentiality notice, team size (3 to 5), and hackathon formatting metadata | Not a product requirement |
| Sec 1 p. 2 | Out-of-scope note excluding UI build, live external service integration, and ETL/migration execution | Explicitly out of scope for this version |
| Sec 4 p. 3; Sec 7 p. 6 | Tier 3 optional stretch domains (salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags) | Optional stretch coverage not assigned to a core module |
| Sec 6 p. 5 | Participant laptop hardware specification (16–32 GB RAM, 8 CPU cores, 512 GB SSD, Docker) | Hackathon execution environment, not a system requirement |
| Sec 7 p. 7–11 | Detailed Milestone 1–23 backlog execution order (B1–B82) and individual hackathon team member assignments | Project delivery plan; belongs to later design/build steps |
| Page 12 | Closing motivational message ("Good luck...") | Not a requirement |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| DB | Database (PostgreSQL or MySQL) |
| E.164 | International telephone numbering format including country code |
| ETL | Extract, Transform, and Load process for legacy data migration (issued separately) |
| FAQ | Frequently Asked Questions knowledge base |
| FK | Foreign key enforcing referential integrity between tables |
| Gig | Short-duration, project-based work request with a start/end window and fixed or rate-based price |
| KPI | Key Performance Indicator reported by the Analytics layer |
| OSG | Output Schema Graph |
| PII | Personally Identifiable Information |
| PK | Surrogate Primary Key (`id`) |
| RBAC | Role-Based Access Control |
| RG1–RG10 | Rule Groups 1 to 10 in Section 5 Data Standards and Domain Rules |
| RPO | Recovery Point Objective (maximum tolerable data loss window) |
| RTO | Recovery Time Objective (maximum tolerable downtime window) |
| SLA | Service Level Agreement |
| TPO | Training and Placement Officer (campus and fresher hiring coordinator) |
| UI | User Interface |
| UTC | Coordinated Universal Time standard for all stored timestamps |
| UTF-8 | Unicode character encoding required end-to-end for multilingual text |
| WCAG | Web Content Accessibility Guidelines |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-31 | First version | 199 items added (11 MOD, 0 SUB, 28 FEA, 36 FR, 10 STK, 20 ACT, 9 ROL, 12 WF, 8 BRQ, 16 BR, 30 ENT, 19 NFR) plus 27 GAPs, 62 permissions, 65 workflow steps, and 40 relationships | Phase 1 Step 5 Business Workflow Analysis Prompt 2 Trial Run 2 on exact unchanged mentor reference OSG | Gemini Neon, step5_trial_2 |