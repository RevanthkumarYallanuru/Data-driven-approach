# Business workflow analysis: Talentra

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf, Northbridge Workforce Systems, version NOT STATED, date NOT STATED |
| OSG version used | 1.0 (Dec 29, 2026, @TGL) |
| Prepared by | Gemini Neon, step5_trial_3 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

## 2. Requirement in numbers

Talentra is an operational and analytical job search, demand management, and gig marketplace database platform built by Northbridge Workforce Systems to unify fragmented legacy hiring systems at a full-scale target of 10 million candidate profiles and 100 million applications. It serves candidates, gig workers, employers, recruiters, freelance consultants, placement officers (TPO), and platform or account administrators across 12 end-to-end business workflows and 9 external integration boundaries. The biggest gaps are the missing Sections 8, 10, and 12 referenced by the docket (leaving KPI definitions, latency SLAs, RTO/RPO targets, and laptop-scale constraints unstated), unspecified external-boundary failure/idempotency rules, and internal conflicts between Core Workflows, Tier 2 domain classifications, and Phase 2–4 module ownership.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 12 |
| Q2 | Sub-modules | 6 |
| Q3 | Features | 32 |
| Q4 | Functional requirements | 36 |
| Q5 | Stakeholders | 9 |
| Q6 | Actors | 20 |
| Q7 | Roles | 10 |
| Q8 | Workflows | 12 |
| Q9 | Business requirements | 8 |
| Q10 | Business rules | 18 |
| Q11 | Data entities | 26 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 18 |
| Q13 | Scalability requirements | 2 |
| Q14 | Compliance requirements | 4 |
| Q15 | Security requirements | 5 |
| Q16 | User experience requirements | 2 |
| Q17 | Multi-tenancy requirements | 5 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 207 |
| Q20 | Items STATED | 180 |
| Q21 | Items INFERRED | 7 |
| Q22 | Items CONFLICTING | 20 |
| Q23 | Open gaps | 26 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

#### Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | STATED | Sec 7, p. 6 | Common module designed by Team in Phase 1 covering reference lookups, enumerations, and UI translation keys. |
| MOD-02 | Profile | Whole system | STATED | Sec 7, p. 6 | Common module designed by Team in Phase 1 covering candidate profiles, resumes, projects, assessments, and activity history. |
| MOD-03 | Jobs and Applications | Whole system | STATED | Sec 7, p. 6 | Common module designed by Team in Phase 1 covering job requirements, questionnaires, and application pipeline. |
| MOD-04 | Administration | Whole system | CONFLICTING | Sec 7, p. 6; Phase 2, p. 8; Phase 4 B50/B53/B56/B59, p. 10 | Sec 7 p. 6 assigns credentials, identity sessions, audit trail, consent records, and blocking lists to Member A in Phase 2, while Phase 4 p. 10 assigns them to Team as shared team items (GAP-01). |
| MOD-05 | Organisation and account | Whole system | STATED | Sec 7, p. 6; Phase 2, p. 8 | Individual module (Phase 2, Member B) covering employer/client organisations, verification, hierarchy, and effective-dated recruiter mapping. |
| MOD-06 | Gig marketplace | Whole system | CONFLICTING | Sec 2, p. 2; Sec 7, p. 6; Phase 2, p. 8 | Sec 7 p. 6 places Gig marketplace in Phase 3 (Member C), while Sec 7 p. 8 places it in Phase 2 (Member C); Sec 2 p. 2 also leaves shared vs. separate job/application model as a participant decision (GAP-02). |
| MOD-07 | Licences, seats, devices and sessions | Whole system | STATED | Sec 7, p. 6; Phase 3, p. 9 | Individual module (Phase 3, Member A) covering licences, seats, devices, active sessions, login limits, and revocations. |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | Sec 7, p. 6; Phase 3, p. 9 | Individual module (Phase 3, Member B) covering sourcing requests, consultant openness, employer decisions, and bulk outreach. |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | STATED | Sec 7, p. 6; Phase 3, p. 9 | Individual module (Phase 3, Member C) covering plans, subscription periods, payments, invoices, refunds, wallet ledger, and profile downloads. |
| MOD-10 | Notifications, preferences and community | Whole system | CONFLICTING | Sec 7, p. 6; Phase 4, p. 10 | Sec 7 p. 6 lists this as an Individual module in Phase 3 (Assigned member), while Sec 7 p. 10 places it in Phase 4 owned by Team (GAP-03). |
| MOD-11 | Analytics layer and reporting marts | Whole system | CONFLICTING | Sec 7, p. 6; Phase 4, p. 10 | Sec 7 p. 6 lists this as an Individual module in Phase 3 (Assigned member), while Sec 7 p. 10 places it in Phase 4 owned by Team and references missing Section 8 KPIs (GAP-03, GAP-04). |
| MOD-12 | Optional stretch coverage (Tier 3 reference domains) | Whole system | STATED | Sec 4, p. 3; Sec 7, p. 6 | Optional unassigned module for salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, and feature flags. |
| SUB-01 | Candidate profile core and projects | MOD-02 | STATED | Sec 4, p. 3; Sec 7, p. 6 | Personal details, contact details, education, work experience, skills, languages, and candidate projects. |
| SUB-02 | Resume, assessments and candidate activity | MOD-02 | STATED | Sec 4, p. 3; Sec 7, p. 6 | Resume versions/templates, assessments/scores, course enrolments, completion scoring, view history, activity log, bookmarks, and referrals. |
| SUB-03 | Job requirements and questionnaires | MOD-03 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Job postings, positions, publish state, consultant openness, and attached screening questionnaires. |
| SUB-04 | Applications and hiring pipeline | MOD-03 | STATED | Sec 4, p. 3; Sec 7, p. 6 | Candidate job search history, applications, and pipeline stages (applied, shortlisted, interviewed, offered, joined, rejected). |
| SUB-05 | Wallet, credit consumption and download history | MOD-09 | STATED | Sec 4, p. 3; Sec 5 RG10, p. 4; Sec 7, p. 6 | Wallet balances, recharges, append-only credit consumption ledger, and profile download history. |
| SUB-06 | Subscriptions, plans and payment orders | MOD-09 | STATED | Sec 4, p. 3; Sec 5 RG10, p. 4; Sec 7, p. 6 | Plans, non-overlapping subscription periods, renewals, cancellations, entitlements, payment orders, invoices, and refunds. |

#### Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Reference master data and multilingual UI translations | MOD-01 | STATED | Sec 4, p. 3; Sec 5 RG3/RG7, p. 4; Sec 7, p. 6 | Lookup tables for locations, skills, qualifications, industries, job roles, employment/work types, languages, enumerations, and UI label translations. |
| FEA-02 | Candidate registration and consent capture | MOD-04 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Self-registration of candidates with credential creation and consent recording; recruiters cannot register candidates on their behalf. |
| FEA-03 | User authentication and identity verification | MOD-04 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 | User login authentication and external national identity verification storing outcome and token without raw identity numbers. |
| FEA-04 | Candidate profile building and project history | SUB-01 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Creation and update of personal details, contacts, education, work experience, skills, languages, and profile projects. |
| FEA-05 | Resume creation, versioning and templates | SUB-02 | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3 | Listed in Core Workflows (Sec 2 p. 2), but classified as Tier 2 Expected (omissible with justification) in Sec 4 p. 3 (GAP-05). |
| FEA-06 | Candidate self-assessment and scoring | SUB-02 | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3 | Listed in Core Workflows (Sec 2 p. 2), but assessments and scores are classified as Tier 2 Expected in Sec 4 p. 3 (GAP-05). |
| FEA-07 | Profile completion scoring and candidate activity log | SUB-02 | STATED | Sec 4, p. 3; Sec 7, p. 6 | Tracks profile completion scores and candidate activity events (login, profile update, resume download). |
| FEA-08 | Job search and candidate search history | SUB-04 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Searching published job requirements across in-scope job categories and recording candidate search history. |
| FEA-09 | Job application submission and questionnaire response | SUB-04 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Submitting applications to open published job requirements including answers to attached questionnaires. |
| FEA-10 | Application pipeline status tracking | SUB-04 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Moving and tracking applications across applied, shortlisted, interviewed, offered, joined, and rejected stages. |
| FEA-11 | Employer and client organisation registration | MOD-05 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Registering employer and client organisations with company details, locations, and tax/registration identifiers. |
| FEA-12 | Company registration and tax verification | MOD-05 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 | Verifying company registration and tax identifiers via external verification service and updating verification status. |
| FEA-13 | Recruiter mapping and account hierarchy management | MOD-05 | STATED | Sec 3, p. 2; Sec 4, p. 3; Phase 2 B34, p. 8 | Managing organisation hierarchies, account administrators, account status, and effective-dated recruiter-to-organisation mapping. |
| FEA-14 | Job requirement posting and lifecycle management | SUB-03 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Creating, publishing, updating, and closing job requirements with positions, requirements, publish state, and consultant openness. |
| FEA-15 | Questionnaire creation attached to job requirements | SUB-03 | STATED | Sec 2, p. 2; Sec 7, p. 6 | Authoring and attaching screening questionnaires to job requirements. |
| FEA-16 | Candidate sourcing, profile views and shortlisting | MOD-08 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Searching candidates (excluding blocked candidates), recording append-only profile views, and maintaining shortlists and bookmarks. |
| FEA-17 | Profile download with credit deduction | SUB-05 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG10, p. 4 | Downloading candidate profiles by authorised employers/recruiters with credit deduction and append-only download history. |
| FEA-18 | Bulk outreach campaign execution | MOD-08 | STATED | Sec 2, p. 2; Sec 7, p. 6; Phase 3 B37, p. 9 | Creating bulk outreach batches and recipient lists with credit consumption and outbound messaging handoff. |
| FEA-19 | Consultant sourcing request and employer decision | MOD-08 | STATED | Sec 2, p. 2; Sec 3, p. 2; Sec 4, p. 3; Phase 3 B46, p. 9 | Allowing consultants to request sourcing access on consultant-open job requirements and employers to accept or decline. |
| FEA-20 | Blocking of users and companies | MOD-04 | CONFLICTING | Sec 2, p. 2; Sec 3, p. 2; Sec 4, p. 3; Phase 4 B59, p. 10 | Mandatory Core Workflow and access-control rule (Sec 2 & Sec 3 p. 2), but blocking lists are placed in Tier 2 Expected in Sec 4 p. 3 (GAP-05). |
| FEA-21 | Wallet recharge and payment order processing | SUB-05 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG10, p. 4; Sec 6, p. 5 | Recharging wallets via external payment gateway, recording payment orders, statuses, invoices, and wallet credit entries. |
| FEA-22 | Credit consumption and append-only wallet ledger | SUB-05 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG10, p. 4 | Deducting credits for postings, profile downloads, and outreach via append-only ledger entries with compensating corrections only. |
| FEA-23 | Subscriptions, plans, renewals and refunds | SUB-06 | STATED | Sec 4, p. 3; Sec 5 RG10, p. 4; Phase 3 B47, p. 9 | Managing subscription plans, non-overlapping subscription periods, renewals, cancellations, entitlements, and refunds. |
| FEA-24 | Notifications, job alerts and delivery preferences | MOD-10 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 | Managing notification, job alert, language, and privacy preferences and dispatching/tracking notifications via external providers. |
| FEA-25 | Support tickets and FAQ management | MOD-10 | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Listed in Core Workflows (Sec 2 p. 2), but classified as Tier 2 Expected in Sec 4 p. 3 (GAP-05). |
| FEA-26 | Gig worker profile, availability and rate management | MOD-06 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Managing separate gig worker profiles including availability windows, service offerings, charge rates, and gig projects. |
| FEA-27 | Gig request posting, one-way application and acceptance | MOD-06 | STATED | Sec 2, p. 2; Sec 4, p. 3; Phase 2 B35, p. 8 | Posting fixed or rate-based gig requests with start/end windows, accepting one-way gig worker applications, enforcing non-overlapping windows, and requester accept/reject. |
| FEA-28 | Gig external fulfilment handoff, earnings reconciliation and rating | MOD-06 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 | Storing external gig fulfilment handoff references, reconciling assignment status and estimated/total/projected earnings, and recording requester ratings on completed gigs. |
| FEA-29 | Gig worker favourite lists and blacklists | MOD-06 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Maintaining requester-specific favourite and blacklisted gig worker lists. |
| FEA-30 | Licence seat allocation and device registration | MOD-07 | STATED | Sec 4, p. 3; Sec 5 RG2/RG9, p. 4; Sec 7, p. 6 | Allocating user seats against subscription licences with positive max user/device limits and registering user devices. |
| FEA-31 | Concurrent session limit enforcement and device/session revocation | MOD-07 | STATED | Sec 4, p. 3; Sec 5 RG2/RG9, p. 4; Phase 3 B45, p. 9 | Enforcing per-user active session limits under concurrent logins via DB constraints/locking, auditing limit breaches, and supporting auditable device/session revocation. |
| FEA-32 | Audit trail, error logging and analytics reporting marts | MOD-11 | STATED | Sec 3, p. 2; Sec 4, p. 3; Sec 5 RG4, p. 4; Sec 7, p. 6 | Recording append-only audit trails and system errors and refreshing star-schema dimensions, facts, and aggregates for analytical reporting. |

#### Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Store all reference enumerations in lookup tables with code, language-specific display name, active flag, and sort order, and store UI labels by translation key with default-language fallback. | Must | Querying any enumeration returns a valid lookup code and translated display name; attempting to insert a free-text enumeration or display a raw UI key fails validation. | STATED | Sec 4, p. 3; Sec 5 RG3/RG7, p. 4 | Enforces RG3 and RG7 across all workflows. |
| FR-02 | FEA-02 | Allow a Guest to self-register as a Candidate with a unique lowercase email address, E.164 phone number with country code, credentials, and explicit consent record, while blocking Recruiters from registering candidates on a candidate's behalf. | Must | A Guest registration creates user, credential, and consent rows; a duplicate email fails unique constraint `uq_user_email`; a Recruiter attempting candidate registration is rejected at the DB/access layer and logged. | STATED | Sec 2, p. 2; Sec 3, p. 2; Sec 5 RG3, p. 4 | Enforces no-proxy registration rule (BR-05). |
| FR-03 | FEA-03 | Authenticate users against stored hashed credentials and record external national identity verification outcomes and tokens without storing raw national identity numbers in clear text. | Must | Valid credentials authenticate and create an identity session; verification stores outcome plus token/encrypted reference; raw clear-text national ID storage fails security inspection. | STATED | Sec 4, p. 3; Sec 5 RG6, p. 4; Sec 6, p. 5; Phase 5 B78, p. 11 | Enforces external identity verification boundary. |
| FR-04 | FEA-04 | Allow Candidates to create and update personal details, contact details, education, work experience, skills, languages, and profile projects with role, duration, and outcome. | Must | Saved profile records pass date-range check constraints (end >= start), UTF-8 name limits (<= 150 chars), and FK constraints to Master data lookups. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4 | Covers candidate profile core and profile projects. |
| FR-05 | FEA-05 | Allow Candidates to create, version, and associate resumes with templates. | Should | A Candidate can store multiple resume versions linked to their profile and a template; each version records creation metadata and language where known. | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3 | Core Workflow 1 (p. 2) vs. Tier 2 Expected (p. 3) (GAP-05). |
| FR-06 | FEA-06 | Allow Candidates to complete self-assessments and store assessment scores linked to their profile. | Should | Completed assessment records persist candidate ID, assessment reference, score within valid numeric range, and timestamp. | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3 | Core Workflow 1 (p. 2) vs. Tier 2 Expected (p. 3) (GAP-05). |
| FR-07 | FEA-07 | Calculate and store candidate profile completion scores and append login, profile update, and resume download events to the candidate activity log. | Should | Each login, profile edit, or resume download appends an immutable activity log row and updates completion score within 0–100%. | STATED | Sec 4, p. 3; Sec 7, p. 6 | Supports candidate retention and activity tracking. |
| FR-08 | FEA-08 | Allow Candidates and Guests to search published job requirements across all in-scope job categories and record candidate job search history. | Must | Search queries return only published, non-deleted job requirements matching filter criteria and log search events for authenticated candidates. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Excludes draft/soft-deleted requirements. |
| FR-09 | FEA-09 | Allow Candidates to submit job applications to published job requirements along with answers to any attached screening questionnaire. | Must | Submitting an application creates a pipeline row in stage `applied` linked to candidate and job requirement; missing mandatory questionnaire answers fail validation. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Links FEA-09 and FEA-15. |
| FR-10 | FEA-10 | Track application status transitions across `applied`, `shortlisted`, `interviewed`, `offered`, `joined`, and `rejected` and allow authorised actors to view and update pipeline stages. | Must | Stage updates succeed only for valid lookup stage codes and authorised company-scoped recruiters/employers; candidates can view their own application status history. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Enforces unified hiring pipeline. |
| FR-11 | FEA-11 | Allow Employers to register employer and client organisations with company details, locations, tax and registration identifiers (with country and type code), and initial account status. | Must | Organisation creation persists validated tax/registration identifier with country/type code, location FKs, and initial unverified status. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4 | Captures employer/client onboarding. |
| FR-12 | FEA-12 | Submit company registration and tax identifiers to the external verification service and store verification status and lookup identifiers. | Must | Verification callback/response updates organisation verification status and records an audit event; raw external processing remains outside Talentra. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 | Enforces company verification boundary. |
| FR-13 | FEA-13 | Maintain organisation hierarchies, account administrators, and effective-dated recruiter-to-organisation mappings. | Must | Recruiter mapping enforces valid effective start/end date range (`end >= start`) and restricts recruiter visibility to their currently mapped organisation. | STATED | Sec 3, p. 2; Sec 4, p. 3; Phase 2 B34, p. 8 | Enables own-company recruiter scope (BR-02). |
| FR-14 | FEA-14 | Allow verified Employers and mapped Recruiters to create, publish, update, and close job requirements specifying category, positions, salary range, publish state, and consultant openness flag. | Must | Job requirement enforces `min_salary <= max_salary`, positive position count, valid category lookup, and own-company recruiter scope. | STATED | Sec 2, p. 2; Sec 3, p. 2; Sec 5 RG2, p. 4 | Enforces recruiter scope and RG2 check constraints. |
| FR-15 | FEA-15 | Allow Employers and mapped Recruiters to create questionnaires and attach them to job requirements belonging to their organisation. | Must | Questionnaire links via FK to an owned job requirement; recruiters cannot attach or edit questionnaires on requirements belonging to another company. | STATED | Sec 2, p. 2; Sec 3, p. 2; Sec 7, p. 6 | Core Workflow 4. |
| FR-16 | FEA-16 | Enforce recruiter own-company scope at the database or access layer so a Recruiter can only read or act on job requirements assigned to their own company. | Must | A test query executed as Recruiter A against a job requirement owned by Company B returns zero rows and rejects updates/deletes. | STATED | Sec 3, p. 2; Phase 5 B79, p. 11 | Direct verification of BR-02. |
| FR-17 | FEA-16 | Allow Employers, Recruiters, and authorised Consultants to search candidate profiles, record append-only profile view history, and manage candidate shortlists and bookmarks. | Must | Viewing a candidate profile appends a view-history record with actor, candidate, and UTC timestamp; blocked candidates are excluded from results. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG10, p. 4 | Enforces RG10 append-only view history and blocking filter. |
| FR-18 | FEA-17 | Allow authorised Employers and Recruiters to download candidate profiles while deducting required wallet credits and recording an append-only profile download history entry. | Must | Download succeeds only if sufficient wallet balance/entitlement exists, atomically appends both a wallet debit ledger entry and a profile download history row with actor, candidate, timestamp, and credit deduction. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG10, p. 4 | Enforces atomic credit consumption + download log. |
| FR-19 | FEA-18 | Allow Employers and Recruiters to create bulk outreach batches targeting non-blocked candidates, deduct applicable credits, and hand off delivery to external messaging providers. | Must | Outreach batch excludes blocked candidates, records recipient rows and credit debit entry, and stores delivery status returned by messaging provider without retaining message bodies longer than required for audit. | STATED | Sec 2, p. 2; Sec 6, p. 5; Phase 3 B37, p. 9 | Core Workflow 5 + messaging boundary. |
| FR-20 | FEA-19 | Allow Consultants to view and submit sourcing requests only for job requirements flagged as open to consultants, and allow the owning Employer to accept or decline each request. | Must | A Consultant attempting to request or source on a requirement with `consultant_open = false` is rejected by DB/access layer; Employer acceptance grants sourcing access and logs an audit event. | STATED | Sec 2, p. 2; Sec 3, p. 2; Phase 3 B46, p. 9 | Direct verification of BR-03. |
| FR-21 | FEA-20 | Allow Candidates to block specific Employers, Recruiters, or Consultants (and support blocking lists for users/companies) and prevent any blocked party from viewing or contacting that candidate. | Must | Once a blocking entry is active, queries by the blocked party for candidate search, profile view, download, or outreach return zero rows for that candidate, enforced at DB/access layer. | CONFLICTING | Sec 2, p. 2; Sec 3, p. 2; Sec 4, p. 3; Phase 4 B59, p. 10 | Mandatory in Sec 2/3/Phase 4, but Tier 2 in Sec 4 p. 3 (GAP-05). |
| FR-22 | FEA-20 | Record blocking list creation and removal actions in the append-only audit trail. | Must | Every block or unblock action writes an immutable audit trail entry with actor, target, action, and UTC timestamp. | CONFLICTING | Sec 3, p. 2; Sec 4, p. 3; Phase 4 B59, p. 10 | Inherits Tier 2 vs. Core Workflow conflict on blocking lists (GAP-05). |
| FR-23 | FEA-21 | Initiate wallet recharge orders via the external payment gateway and store transaction references, payment statuses, amounts with currency codes, and invoices without storing card or bank details. | Must | Confirmed payment callback creates an invoice and appends a credit entry to the wallet ledger; no card or bank account columns exist in the schema. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3/RG10, p. 4; Sec 6, p. 5 | Enforces payment gateway boundary and money domain. |
| FR-24 | FEA-22 | Maintain payment and wallet ledgers as strictly append-only tables where corrections or refunds are stored as new entries referencing the original entry. | Must | Any `UPDATE` or `DELETE` attempt on payment or wallet ledger tables by an application user is rejected by DB permissions/triggers; corrections require a referencing entry. | STATED | Sec 5 RG10, p. 4; Phase 3 B47, p. 9 | Direct verification of BR-15. |
| FR-25 | FEA-23 | Manage subscription plans, entitlements, renewals, cancellations, and refunds while enforcing that subscription periods for the same licence never overlap. | Must | Attempting to insert or renew a subscription period that overlaps an existing period for the same licence fails a DB exclusion/check constraint; date ranges satisfy `end >= start`. | STATED | Sec 4, p. 3; Sec 5 RG10, p. 4; Phase 3 B47, p. 9 | Direct verification of BR-16. |
| FR-26 | FEA-24 | Store user notification preferences, job alert preferences, language preferences, and privacy settings, and dispatch event-driven alerts via external email, SMS, and messaging providers while storing delivery status. | Must | Preference updates persist per user; alert triggers send only to opted-in channels in the user's preferred language and record delivery status on a high-volume write path. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5; Phase 4 B57, p. 10 | Core Workflow 9 + high-volume delivery path. |
| FR-27 | FEA-25 | Allow users to submit and track support tickets and view published FAQs in their supported UI language. | Should | Ticket creation stores user ID, issue details, status, and timestamps; FAQ queries return active entries via multilingual lookup/translation support. | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Core Workflow 10 (p. 2) vs. Tier 2 Expected (p. 3) (GAP-05). |
| FR-28 | FEA-26 | Maintain a separate Gig Worker profile storing availability windows, service offerings, charge rates (fixed-precision decimal with currency code), and gig projects. | Must | Gig Worker profile is modelled separately from permanent/temporary candidate profiles and enforces valid availability date ranges (`end >= start`) and positive charge rates. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4 | Direct verification of BR-11. |
| FR-29 | FEA-27 | Allow requesters to post gig requests with start/end windows and fixed or rate-based pricing, allow gig workers to submit one-way applications, and allow requesters to accept or reject applications. | Must | Gig requests enforce `end_window >= start_window` and positive price with currency; requesters cannot submit reverse bids to workers; acceptance transitions gig application to `accepted`. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4 | Direct verification of BR-08. |
| FR-30 | FEA-27 | Prevent a Gig Worker from holding overlapping accepted gig assignment windows at the database level. | Must | Attempting to accept or assign a gig whose start/end window overlaps an existing active assignment for the same gig worker fails a DB constraint or transactional lock check. | STATED | Phase 2 B35, p. 8; Phase 5 B62, p. 11 | Direct verification of BR-09. |
| FR-31 | FEA-28 | Store external gig fulfilment handoff references upon gig acceptance, reconcile assignment status and estimated/total/projected earnings from the external fulfilment system, and allow requesters to rate completed gigs. | Must | Accepted gig stores external handoff reference; earnings updates store external source attribution and fixed-precision amounts with currency; ratings are allowed only after gig completion. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 | Enforces gig fulfilment boundary (BR-10). |
| FR-32 | FEA-29 | Allow gig requesters to add or remove gig workers on favourite lists and blacklists. | Must | Blacklisted gig workers are flagged/excluded per requester list rules; list changes record audit timestamps and actor IDs. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Supports gig requester curation. |
| FR-33 | FEA-30 | Store subscription licence limits (`max_users`, `max_devices_per_user`) as positive integers with check constraints, allocate seats within `max_users`, and register devices per user. | Must | Inserting non-positive limits or allocating seats exceeding `max_users` fails DB check/transactional constraints. | STATED | Sec 4, p. 3; Sec 5 RG2/RG9, p. 4 | Direct verification of BR-12. |
| FR-34 | FEA-31 | Enforce at the point of login, using database constraints or transactional locking, that a user's active session count never exceeds `max_devices_per_user`, excluding expired or revoked sessions, and record any limit-exceeded attempt in the audit trail. | Must | Under concurrent login attempts exceeding `max_devices_per_user`, the DB lock/constraint rejects excess sessions and writes an append-only audit event; expired/revoked sessions do not count toward the limit. | STATED | Sec 5 RG2/RG9, p. 4; Phase 3 B45, p. 9 | Direct verification of BR-13 and BR-14. |
| FR-35 | FEA-31 | Allow authorised users or administrators to revoke a registered device or active session and record the revocation in the append-only audit trail. | Must | Revoking a session sets `end_time`/revoked status, immediately releases the device slot, and appends an immutable audit record. | STATED | Sec 5 RG9, p. 4; Phase 3 B36, p. 9 | Direct verification of BR-14. |
| FR-36 | FEA-32 | Record every sensitive action and system error in append-only tables that application users cannot update or delete, and populate star-schema analytics marts with slowly changing dimensions and defined aggregate refresh rules. | Must | `UPDATE`/`DELETE` on audit trail by application roles fails; analytics marts refresh dimensions and facts cleanly from operational tables. | STATED | Sec 3, p. 2; Sec 4, p. 3; Sec 5 RG4/RG8, p. 4; Phase 4 B58, p. 10 | Covers audit trail and analytics layer. |

### 3.2 Roles and actors (F2)

#### Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems (Platform Owner) | STATED | Title, p. 1; Sec 1, p. 2 | Operates legacy systems and commissions the unified Talentra database platform. |
| STK-02 | Candidates and Gig Workers | STATED | Sec 1, p. 2; Sec 2, p. 2 | Job seekers across permanent, contract, apprentice, campus, and gig categories. |
| STK-03 | Employers and Client Organisations | STATED | Sec 1, p. 2; Sec 2, p. 2; Sec 4, p. 3 | Organisations posting job/gig requirements, subscribing to licences, and hiring talent. |
| STK-04 | Recruiters | STATED | Sec 1, p. 2; Sec 3, p. 2 | Company-mapped recruiting staff sourcing candidates and managing hiring pipelines. |
| STK-05 | Freelance Consultants | STATED | Sec 1, p. 2; Sec 2, p. 2; Sec 3, p. 2 | Independent recruiters sourcing candidates on consultant-open job requirements. |
| STK-06 | Placement Officers (TPO) and Educational Institutions | STATED | Sec 1, p. 2; Sec 2, p. 2; Sec 3, p. 2 | Campus/fresher hiring facilitators. |
| STK-07 | Platform and Account Administrators | STATED | Sec 1, p. 2; Sec 3, p. 2; Sec 4, p. 3 | Super Admins, Admins, and Account Admins governing access, verification, and accounts. |
| STK-08 | External Service Providers | STATED | Sec 6, p. 5 | Operators of payment, identity/tax verification, gig fulfilment, messaging, social, mapping, and salary/review services. |
| STK-09 | Hackathon Evaluation Panel and Audit Reviewers | STATED | Sec 1, p. 2; Sec 5, p. 4; Sec 6, p. 5 | Reviewers evaluating schema design, rule compliance, integration boundaries, and performance defence. |

#### Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | Govern platform-wide configuration, roles, licences, security, and audit oversight. | STATED | Sec 3, p. 2 | Highest platform privilege level. |
| ACT-02 | Admin | Person | ROL-02 | Manage operational verification, master data, support tickets, FAQs, and moderation. | STATED | Sec 3, p. 2 | Platform operations role. |
| ACT-03 | Account Admin | Person | ROL-03 | Manage employer/client account profile, hierarchy, recruiter mappings, subscriptions, licences, and wallets. | STATED | Sec 3, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Organisation-level administrator. |
| ACT-04 | Guest | Person | ROL-04 | Browse public jobs and FAQs and self-register as a Candidate or Employer. | STATED | Sec 3, p. 2 | Unauthenticated visitor. |
| ACT-05 | Candidate | Person | ROL-05 | Build profile/resume, take assessments, search and apply to jobs, track status, manage alerts, and block unwanted parties. | STATED | Sec 1, p. 2; Sec 2, p. 2; Sec 3, p. 2 | Standard job seeker. |
| ACT-06 | Employer | Person | ROL-06 | Register/verify organisation, post jobs/gigs, approve consultant requests, source candidates, manage wallets/subscriptions, and hire. | STATED | Sec 1, p. 2; Sec 2, p. 2; Sec 3, p. 2 | Hiring organisation / gig requester. |
| ACT-07 | Recruiter | Person | ROL-07 | Post/manage requirements, source/shortlist/download candidates, run bulk outreach, and progress applications for their mapped company only. | STATED | Sec 1, p. 2; Sec 3, p. 2 | Strictly scoped to own company (BR-02). |
| ACT-08 | Consultant | Person | ROL-08 | Request sourcing access on consultant-open job requirements and source/shortlist candidates once approved. | STATED | Sec 1, p. 2; Sec 2, p. 2; Sec 3, p. 2 | Restricted to consultant-open jobs (BR-03). |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | Facilitate campus and fresher hiring workflows (exact privilege matrix NOT STATED; GAP-06). | STATED | Sec 1, p. 2; Sec 2, p. 2; Sec 3, p. 2 | Listed in Sec 3 but detailed permissions not specified. |
| ACT-10 | Gig Worker | Person | ROL-10 | Maintain separate gig profile/availability/rates, submit one-way gig applications, and track reconciled earnings and ratings. | INFERRED | Sec 2, p. 2; Sec 4, p. 3 | Inferred as distinct actor/role because Sec 2 p. 2 requires a separate gig worker profile and distinct gig application workflow, though Sec 3 p. 2 omits Gig Worker from the actor list (GAP-07). |
| ACT-11 | Payment gateway | External system | NOT APPLICABLE | Process payment orders and return transaction references, statuses, and settlement/refund outcomes. | STATED | Sec 6, p. 5 | Does not expose card/bank data to Talentra. |
| ACT-12 | Identity verification service | External system | NOT APPLICABLE | Perform national identity verification and return outcome and token. | STATED | Sec 6, p. 5 | Raw national IDs are not stored in clear text in Talentra. |
| ACT-13 | Company registration and tax verification service | External system | NOT APPLICABLE | Validate employer registration and tax identifiers and return verification status. | STATED | Sec 6, p. 5 | Supports employer onboarding workflow. |
| ACT-14 | Gig fulfilment system | External system | NOT APPLICABLE | Execute accepted gig fulfilment and return assignment status updates and estimated/total/projected earnings. | STATED | Sec 2, p. 2; Sec 6, p. 5 | External system of record for gig fulfilment and earnings. |
| ACT-15 | Legacy job and candidate systems | External system | NOT APPLICABLE | Supply historical migration data and periodic sync updates for jobs and candidates. | STATED | Sec 1, p. 2; Sec 6, p. 5 | Sync direction and conflict rules are participant decisions (GAP-16). |
| ACT-16 | Messaging and notification providers | External system | NOT APPLICABLE | Deliver outbound email, SMS, and messaging-app notifications/outreach and return delivery status. | STATED | Sec 6, p. 5 | Talentra stores delivery status and preferences only. |
| ACT-17 | Social sharing platforms | External system | NOT APPLICABLE | Receive outbound job/profile share links triggered by users. | STATED | Sec 6, p. 5 | Talentra stores share events only, not external post content. |
| ACT-18 | Mapping and geolocation service | External system | NOT APPLICABLE | Provide optional coordinates and place references for locations. | STATED | Sec 6, p. 5 | Optional external boundary. |
| ACT-19 | Company review and salary data provider | External system | NOT APPLICABLE | Supply reference company ratings and salary benchmark data with source attribution and refresh date. | STATED | Sec 4, p. 3; Sec 6, p. 5 | Optional Tier 3 reference data boundary. |
| ACT-20 | Scheduled background jobs | Scheduled job | NOT APPLICABLE | Run scheduled candidate retention/inactivity purges, session expirations, job alert dispatches, legacy periodic syncs, and analytics mart refreshes. | INFERRED | Sec 5 RG4/RG9, p. 4; Sec 6, p. 5; Phase 4 B58, p. 10 | Inferred from scheduled retention process (RG4), session expiration (RG9), periodic sync (Sec 6), and aggregate refresh rules (B58). |

#### Roles (F2.4)

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | STATED | Sec 3, p. 2 | Full administrative and security governance rights. |
| ROL-02 | Admin | STATED | Sec 3, p. 2 | Operational administration, verification, master data, and support management. |
| ROL-03 | Account Admin | STATED | Sec 3, p. 2; Sec 4, p. 3 | Organisation account, hierarchy, licence, seat, and billing administration. |
| ROL-04 | Guest | STATED | Sec 3, p. 2 | Unauthenticated read-only access to public job listings/FAQs and registration entry. |
| ROL-05 | Candidate | STATED | Sec 3, p. 2 | Self-service profile, resume, assessment, job application, alert, ticket, and blocking rights. |
| ROL-06 | Employer | STATED | Sec 3, p. 2 | Organisation management, job/gig posting, consultant approval, sourcing, wallet/subscription, and hiring rights (sub-roles out of scope in v1). |
| ROL-07 | Recruiter | STATED | Sec 3, p. 2 | Company-scoped job posting, questionnaire, sourcing, download, outreach, and pipeline management; prohibited from candidate registration. |
| ROL-08 | Consultant | STATED | Sec 3, p. 2 | Sourcing request and candidate sourcing rights restricted to consultant-open requirements upon employer acceptance. |
| ROL-09 | Placement Officer (TPO) | STATED | Sec 3, p. 2 | Campus and fresher hiring role (detailed permissions unstated; GAP-06). |
| ROL-10 | Gig Worker | INFERRED | Sec 2, p. 2; Sec 4, p. 3 | Separate gig worker profile, availability, one-way gig application, and earnings view rights (GAP-07). |

#### Permissions (F2.5)

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-01 | View, Create, Edit, Approve, Delete | Sec 3, p. 2; Sec 7, p. 6 |
| ROL-01 | FEA-12 | View, Approve | Sec 3, p. 2; Sec 4, p. 3 |
| ROL-01 | FEA-23 | View, Create, Edit, Approve | Sec 3, p. 2; Sec 4, p. 3 |
| ROL-01 | FEA-30 | View, Create, Edit, Approve | Sec 3, p. 2; Sec 5 RG9, p. 4 |
| ROL-01 | FEA-31 | View, Edit, Delete | Sec 3, p. 2; Sec 5 RG9, p. 4 |
| ROL-01 | FEA-32 | View | Sec 3, p. 2; Sec 5 RG4, p. 4 |
| ROL-02 | FEA-01 | View, Create, Edit | Sec 3, p. 2; Sec 7, p. 6 |
| ROL-02 | FEA-12 | View, Approve | Sec 3, p. 2; Sec 4, p. 3 |
| ROL-02 | FEA-25 | View, Create, Edit, Approve | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-02 | FEA-31 | View, Edit | Sec 3, p. 2; Sec 5 RG9, p. 4 |
| ROL-02 | FEA-32 | View | Sec 3, p. 2; Sec 5 RG4, p. 4 |
| ROL-03 | FEA-11 | View, Create, Edit | Sec 3, p. 2; Sec 4, p. 3 |
| ROL-03 | FEA-13 | View, Create, Edit, Delete | Sec 3, p. 2; Sec 4, p. 3; Phase 2 B34, p. 8 |
| ROL-03 | FEA-21 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-03 | FEA-22 | View | Sec 4, p. 3; Sec 5 RG10, p. 4 |
| ROL-03 | FEA-23 | View, Create, Edit | Sec 4, p. 3; Sec 5 RG10, p. 4 |
| ROL-03 | FEA-30 | View, Create, Edit, Delete | Sec 4, p. 3; Sec 5 RG9, p. 4 |
| ROL-03 | FEA-31 | View, Edit | Sec 4, p. 3; Sec 5 RG9, p. 4 |
| ROL-04 | FEA-02 | Create | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-04 | FEA-08 | View | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-04 | FEA-11 | Create | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-04 | FEA-25 | View | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-05 | FEA-03 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-04 | View, Create, Edit, Delete | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-05 | View, Create, Edit, Delete | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-06 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-07 | View | Sec 4, p. 3 |
| ROL-05 | FEA-08 | View | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-09 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-10 | View | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-20 | View, Create, Delete | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-05 | FEA-24 | View, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-25 | View, Create, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-05 | FEA-31 | View, Edit | Sec 5 RG9, p. 4 |
| ROL-06 | FEA-03 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-11 | View, Create, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-12 | View, Create | Sec 2, p. 2; Sec 6, p. 5 |
| ROL-06 | FEA-13 | View, Create, Edit | Sec 4, p. 3; Sec 7, p. 6 |
| ROL-06 | FEA-14 | View, Create, Edit, Delete | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-15 | View, Create, Edit, Delete | Sec 2, p. 2; Sec 7, p. 6 |
| ROL-06 | FEA-10 | View, Edit, Approve | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-16 | View, Create, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-17 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-18 | View, Create | Sec 2, p. 2; Phase 3 B37, p. 9 |
| ROL-06 | FEA-19 | View, Approve | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-20 | View, Create, Delete | Sec 2, p. 2; Sec 7, p. 6 |
| ROL-06 | FEA-21 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-22 | View, Create | Sec 2, p. 2; Sec 5 RG10, p. 4 |
| ROL-06 | FEA-23 | View, Create, Edit | Sec 4, p. 3; Sec 5 RG10, p. 4 |
| ROL-06 | FEA-24 | View, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-25 | View, Create, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-27 | View, Create, Edit, Approve | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-28 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-06 | FEA-29 | View, Create, Delete | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-07 | FEA-03 | View, Create | Sec 3, p. 2; Sec 4, p. 3 |
| ROL-07 | FEA-10 | View, Edit | Sec 3, p. 2; Sec 4, p. 3 |
| ROL-07 | FEA-14 | View, Create, Edit | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-07 | FEA-15 | View, Create, Edit | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-07 | FEA-16 | View, Create, Edit | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-07 | FEA-17 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-07 | FEA-18 | View, Create | Sec 2, p. 2; Phase 3 B37, p. 9 |
| ROL-07 | FEA-20 | View, Create, Delete | Sec 2, p. 2; Sec 7, p. 6 |
| ROL-07 | FEA-22 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-07 | FEA-24 | View, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-07 | FEA-25 | View, Create, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-08 | FEA-03 | View, Create | Sec 3, p. 2; Sec 4, p. 3 |
| ROL-08 | FEA-16 | View, Create, Edit | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-08 | FEA-19 | View, Create | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-08 | FEA-20 | View, Create, Delete | Sec 2, p. 2; Sec 7, p. 6 |
| ROL-08 | FEA-24 | View, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-08 | FEA-25 | View, Create, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-09 | FEA-08 | View | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-09 | FEA-16 | View | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-09 | FEA-24 | View, Edit | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-09 | FEA-25 | View, Create | Sec 2, p. 2; Sec 3, p. 2 |
| ROL-10 | FEA-03 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-10 | FEA-24 | View, Edit | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-10 | FEA-26 | View, Create, Edit, Delete | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-10 | FEA-27 | View, Create | Sec 2, p. 2; Sec 4, p. 3 |
| ROL-10 | FEA-28 | View | Sec 2, p. 2; Sec 4, p. 3 |

### 3.3 Workflows (F3)

#### Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate registration, login, profile building, resume creation, and self-assessment | Guest initiates candidate registration on Talentra. | Verified candidate has an active session, completed profile with projects, versioned resume, self-assessment score, and updated activity log. | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3 | Core Workflow 1 includes resume creation and self-assessment (p. 2), which are Tier 2 Expected in Sec 4 p. 3 (GAP-05). |
| WF-02 | Job search, application, and application status tracking | Candidate or Guest searches published job requirements. | Application is submitted with questionnaire responses and tracked through applied, shortlisted, interviewed, offered, and joined or rejected stages. | STATED | Sec 2, p. 2; Sec 4, p. 3 | Core Workflow 2 covering all non-gig job categories. |
| WF-03 | Employer and client registration, verification, and job requirement posting | Guest or Account Admin registers an employer or client organisation. | Organisation is verified via external tax/registration check, recruiters are effective-dated mapped, and a published job requirement is live. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 | Core Workflow 3. |
| WF-04 | Questionnaire creation attached to job requirements | Employer or mapped Recruiter creates a screening questionnaire for a job requirement. | Validated questionnaire is attached to the owned job requirement and active for candidate applications. | STATED | Sec 2, p. 2; Sec 3, p. 2; Sec 7, p. 6 | Core Workflow 4. |
| WF-05 | Candidate sourcing by employers and recruiters, including bulk outreach | Employer or mapped Recruiter searches candidates for an owned job requirement. | Non-blocked candidates are viewed (logged), shortlisted, optionally downloaded (credits deducted), and contacted via bulk outreach with delivery status recorded. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5; Phase 3 B37, p. 9 | Core Workflow 5. |
| WF-06 | Consultant requests to source for a job, and acceptance or decline by the employer | Consultant discovers a job requirement marked open to consultants and submits a sourcing request. | Employer accepts (granting consultant sourcing access to the requirement) or declines the request, with decision audited and consultant notified. | STATED | Sec 2, p. 2; Sec 3, p. 2; Sec 4, p. 3; Phase 3 B46, p. 9 | Core Workflow 6. |
| WF-07 | Blocking of users and companies | Candidate (or authorised user) adds an Employer, Recruiter, or Consultant to their blocking list. | Blocking entry is active, audited, and enforced at the database/access layer so the blocked party cannot view, download, or contact the candidate. | CONFLICTING | Sec 2, p. 2; Sec 3, p. 2; Sec 4, p. 3; Phase 4 B59, p. 10 | Core Workflow 7 and mandatory Sec 3 rule, but blocking lists are Tier 2 Expected in Sec 4 p. 3 (GAP-05). |
| WF-08 | Wallet recharge and credit consumption for postings, profile downloads, and outreach | Account Admin or Employer initiates a wallet recharge or triggers a credit-consuming action (posting, profile download, bulk outreach). | Payment is settled via external gateway, invoice and append-only credit entry are recorded, and credit consumption atomically debits the wallet ledger. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG10, p. 4; Sec 6, p. 5 | Core Workflow 8. |
| WF-09 | Notifications and job alerts | User configures notification/alert/language preferences or a platform event (job match, pipeline update, sourcing decision) fires. | Notification is routed to opted-in channels in the user's preferred language via external messaging providers and delivery status is persisted. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5; Phase 4 B57, p. 10 | Core Workflow 9. |
| WF-10 | Support tickets and FAQs | User browses FAQs or submits a support ticket for an unresolved issue. | FAQ answers the query or support ticket is logged, triaged, resolved by Admin, and closed with user notification. | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Core Workflow 10 (p. 2), but support tickets and FAQs are Tier 2 Expected in Sec 4 p. 3 (GAP-05). |
| WF-11 | Gig marketplace end-to-end lifecycle | Gig Worker creates a gig profile and Employer posts a windowed gig request. | One-way gig application is accepted without window overlap, handed off to external fulfilment system, reconciled for status and earnings, rated upon completion, and optionally added to favourite/blacklist. | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5; Phase 2 B35, p. 8 | Primary revenue category lifecycle spanning internal DB and external fulfilment boundary. |
| WF-12 | Licensed device and session login, concurrent limit enforcement, and revocation | Licensed user attempts login from a device or user/admin initiates device/session revocation. | Active session is created within `max_devices_per_user` under transactional locking (or excess attempt rejected and audited), and any revocation releases the slot with an audit record. | STATED | Sec 4, p. 3; Sec 5 RG2/RG9, p. 4; Phase 3 B45, p. 9 | Enforces Rule Group 9 concurrency and auditability rules. |

#### Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Submit candidate registration with lowercase email, E.164 phone with country code, password, and consent record. | ACT-04 | FEA-02 | If actor is Recruiter attempting proxy registration -> reject at DB/access layer and audit; if Guest self-registering -> create user, hashed credential, and consent record. | Duplicate email violates `uq_user_email`; invalid E.164 phone or missing consent fails check/NOT NULL constraint; proxy registration rejected by access layer (BR-05). | Sec 2, p. 2; Sec 3, p. 2; Sec 5 RG3, p. 4 |
| WF-01.2 | Optionally submit national identity verification request to external Identity verification service. | ACT-05 | FEA-03 | If verified -> store verification outcome and token; if failed -> keep unverified status and allow retry. | External Identity verification service unavailable or duplicate webhook: failure behaviour and idempotency NOT STATED (GAP-13); raw national ID must never be stored in clear text. | Sec 4, p. 3; Sec 5 RG6, p. 4; Sec 6, p. 5 |
| WF-01.3 | Return verification outcome and token from Identity verification service and record audit trail. | ACT-12 | FEA-03 | If outcome is verified -> mark identity verified; else -> retain unverified flag. | Malformed or duplicate callback idempotency NOT STATED (GAP-13). | Sec 6, p. 5 |
| WF-01.4 | Authenticate candidate credentials and establish licensed session (invokes WF-12). | ACT-05 | FEA-03 | If credentials valid and within device limit -> create active session and append login activity event; else -> reject login and audit attempt. | Invalid credentials fail authentication; device limit exceeded rejected by DB lock and audited (RG9). | Sec 2, p. 2; Sec 5 RG9, p. 4 |
| WF-01.5 | Create and update candidate profile core (personal details, contact, education, work experience, skills, languages, and profile projects). | ACT-05 | FEA-04 | If optional geolocation lookup is used -> call ACT-18 for coordinates; else -> store Master data location FKs directly. | End date earlier than start date fails RG2/RG3 check constraint; invalid Master data FK fails referential integrity; ACT-18 outage treated as optional fallback. | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG2/RG3, p. 4; Sec 6, p. 5 |
| WF-01.6 | Create or update resume version using a selected template and record language tag where known. | ACT-05 | FEA-05 | If creating new version -> append version record; if editing existing -> update metadata and log candidate activity. | Invalid template FK fails constraint; resume storage size limit NOT STATED (GAP-19). | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG7, p. 4 |
| WF-01.7 | Complete self-assessment and persist score; recalculate profile completion score and append candidate activity log. | ACT-05 | FEA-06 | If assessment completed -> persist score and recalculate profile completion (FEA-07); if abandoned -> do not record final score. | Score outside valid decimal range fails RG3 check constraint; retake/expiry rules NOT STATED (GAP-19). | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4 |
| WF-02.1 | Search published job requirements by category, location, skills, employment type, and work type. | ACT-05 | FEA-08 | If actor is authenticated Candidate -> record job search history; if Guest -> return public search results without search history. | Soft-deleted or unpublished job requirements excluded from default queries (RG4); search latency SLA NOT STATED (GAP-08). | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG4, p. 4 |
| WF-02.2 | Select a published job requirement, complete any attached screening questionnaire, and submit application. | ACT-05 | FEA-09 | If questionnaire attached -> validate all required answers before creating application; if no questionnaire -> create application directly in stage `applied`. | Duplicate application rule for same candidate and job NOT STATED (GAP-20); applying to closed/unpublished job rejected by constraint/access layer. | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 |
| WF-02.3 | Review incoming applications and transition status from `applied` to `shortlisted`, `interviewed`, `offered`, `joined`, or `rejected`. | ACT-07 | FEA-10 | If Recruiter is mapped to owning company -> allow pipeline update; if Recruiter belongs to another company -> deny at DB/access layer (BR-02). | Invalid stage code fails lookup FK (RG3); disallowed stage transition rules (e.g., skipping stages) NOT STATED (GAP-20). | Sec 2, p. 2; Sec 3, p. 2; Sec 4, p. 3 |
| WF-02.4 | Trigger application status notification to Candidate (invokes WF-09) and allow Candidate to view updated pipeline status. | ACT-20 | FEA-24 | If Candidate opted in to status alerts -> dispatch via ACT-16; else -> update in-app status view only. | External messaging outage failure/retry behaviour NOT STATED (GAP-17). | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 |
| WF-03.1 | Register employer or client organisation with company details, locations, organisation hierarchy, and tax/registration identifiers (with country and type code). | ACT-06 | FEA-11 | If registering under parent account -> link to organisation hierarchy; else -> create root organisation in unverified status. | Invalid tax/registration identifier format or duplicate natural key fails unique/validation constraint (RG2/RG3). | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG2/RG3, p. 4 |
| WF-03.2 | Submit company registration and tax identifiers to external Company registration and tax verification service. | ACT-06 | FEA-12 | If verification succeeds -> set status to verified and audit; if verification fails -> keep unverified/rejected status and notify Account Admin. | External verification service outage, failure behaviour, and idempotency NOT STATED (GAP-14). | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 |
| WF-03.3 | Return verification status from Company registration and tax verification service and allow Admin approval if required. | ACT-13 | FEA-12 | If verified -> enable job requirement publishing; if unverified -> block publishing until verified. | Duplicate verification callback handling NOT STATED (GAP-14). | Sec 4, p. 3; Sec 6, p. 5 |
| WF-03.4 | Configure Account Admin and create effective-dated recruiter-to-organisation mappings. | ACT-03 | FEA-13 | If mapping date range valid (`end >= start`) -> activate recruiter company scope; else -> reject mapping. | End date earlier than start date fails RG2/RG3 check constraint; unmapped recruiter has zero company scope. | Sec 3, p. 2; Sec 4, p. 3; Phase 2 B34, p. 8 |
| WF-03.5 | Create and publish job requirement (category, positions, salary range, publish state, consultant openness flag) and consume posting credits if applicable (invokes WF-08). | ACT-06 | FEA-14 | If credit check passes (or plan entitlement covers posting) -> publish job requirement and audit; if insufficient credits -> keep in draft and prompt wallet recharge. | `min_salary > max_salary` or non-positive positions fail RG2 check constraint; recruiter attempting to post for another company rejected (BR-02). | Sec 2, p. 2; Sec 3, p. 2; Sec 5 RG2, p. 4 |
| WF-04.1 | Create screening questionnaire and define questions/options for an owned job requirement. | ACT-07 | FEA-15 | If Recruiter is mapped to owning company (BR-02) -> create questionnaire; else -> deny at DB/access layer. | Invalid job requirement FK or cross-company access attempt rejected and audited. | Sec 2, p. 2; Sec 3, p. 2; Sec 7, p. 6 |
| WF-04.2 | Attach validated questionnaire to the job requirement and record audit metadata. | ACT-06 | FEA-15 | If job requirement is active/draft -> attach questionnaire so WF-02.2 enforces answers; if closed/soft-deleted -> reject attachment. | Modifying a questionnaire after applications already exist: versioning/immutability rule NOT STATED (GAP-21). | Sec 2, p. 2; Sec 5 RG4, p. 4; Sec 7, p. 6 |
| WF-05.1 | Search candidate profiles for an owned job requirement using skills, experience, location, and availability filters. | ACT-07 | FEA-16 | If Candidate has blocked the Employer or Recruiter (BR-04) -> exclude candidate at DB/access layer; else -> return matching candidate summaries. | Cross-company job requirement access fails BR-02; soft-deleted profiles excluded (RG4). | Sec 2, p. 2; Sec 3, p. 2; Phase 4 B59, p. 10 |
| WF-05.2 | View candidate profile detail and shortlist or bookmark candidate against the job requirement. | ACT-07 | FEA-16 | If not blocked -> display profile, append profile view history row (actor, candidate, UTC timestamp), and save shortlist/bookmark; if blocked -> deny access. | Attempt to update/delete profile view history rejected (RG10 append-only); blocked access denied at DB/access layer. | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG10, p. 4 |
| WF-05.3 | Download candidate profile and atomically deduct required credits (invokes WF-08). | ACT-07 | FEA-17 | If wallet balance/entitlement sufficient and candidate not blocked -> deduct credits via append-only ledger and append profile download history row; else -> reject download. | Insufficient wallet balance rolls back transaction; blocked candidate rejected; duplicate download re-charge policy NOT STATED (GAP-22). | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG10, p. 4 |
| WF-05.4 | Create bulk outreach batch and recipient list, deduct outreach credits (invokes WF-08), and dispatch to Messaging and notification providers. | ACT-07 | FEA-18 | If recipients include blocked candidates -> filter out blocked candidates; if credits sufficient -> debit wallet, store batch/recipients, and send via ACT-16; else -> reject batch. | Insufficient credits abort batch; ACT-16 outage failure/retry/idempotency NOT STATED (GAP-17); recruiters cannot register non-existent candidates (BR-05). | Sec 2, p. 2; Sec 3, p. 2; Sec 6, p. 5; Phase 3 B37, p. 9 |
| WF-05.5 | Receive outbound delivery statuses from Messaging and notification providers and persist delivery records. | ACT-16 | FEA-24 | If delivery confirmed -> mark delivered; if failed -> record failure status without retaining message bodies longer than audit requirement. | Message body retention window and retry policy NOT STATED (GAP-17). | Sec 6, p. 5 |
| WF-06.1 | Browse job requirements filtered to those flagged as open to consultants (`consultant_open = true`). | ACT-08 | FEA-19 | If `consultant_open = true` -> display requirement to Consultant; if `false` -> hide at DB/access layer (BR-03). | Direct query by Consultant against a closed-to-consultants requirement returns zero rows. | Sec 2, p. 2; Sec 3, p. 2; Phase 3 B46, p. 9 |
| WF-06.2 | Submit sourcing request for a consultant-open job requirement. | ACT-08 | FEA-19 | If requirement is open and active -> create sourcing request in stage `requested` and notify owning Employer; else -> reject request. | Duplicate active request rule for same consultant and requirement NOT STATED (GAP-23); DB constraint rejects request if `consultant_open = false`. | Sec 2, p. 2; Sec 4, p. 3; Phase 3 B46, p. 9 |
| WF-06.3 | Review consultant sourcing request and record Employer acceptance or decline decision. | ACT-06 | FEA-19 | If accepted -> transition request to `accepted`, grant consultant sourcing/shortlist access for that requirement, and audit; if declined -> transition to `declined` and audit. | Non-owning Employer attempting decision fails company-ownership check; decision triggers notification to Consultant (WF-09). | Sec 2, p. 2; Sec 3, p. 2; Sec 4, p. 3 |
| WF-06.4 | Source and shortlist non-blocked candidates for the approved job requirement. | ACT-08 | FEA-16 | If candidate has blocked Consultant -> exclude candidate (BR-04); else -> allow shortlist submission linked to Jobs and Applications shortlist. | Sourcing attempted after Employer revokes consultant openness or declines request fails DB/access check (BR-03). | Sec 3, p. 2; Sec 7, p. 6; Phase 3 B46, p. 9 |
| WF-07.1 | Select target Employer, Recruiter, or Consultant (or user/company) to block and submit block action. | ACT-05 | FEA-20 | If active block does not already exist -> insert blocking list entry and write append-only audit event; if already blocked -> return idempotent confirmation. | Invalid blocker/blocked party FK fails constraint; audit write failure rolls back block transaction. | Sec 2, p. 2; Sec 3, p. 2; Phase 4 B53/B59, p. 10 |
| WF-07.2 | Enforce blocking invisibility across candidate search, profile view, profile download, and outreach queries at DB/access layer. | ACT-07 | FEA-20 | If active block exists between querying party (or their company) and candidate -> exclude candidate and deny direct profile/outreach access; else -> permit normal access. | Direct ID lookup by blocked party returns zero rows / access denied (BR-04). | Sec 3, p. 2; Phase 4 B59, p. 10 |
| WF-07.3 | Optionally remove block entry and record unblock event in the append-only audit trail. | ACT-05 | FEA-20 | If block entry exists -> deactivate/soft-delete block entry and append audit record; else -> return not found. | Unauthorized user attempting to remove another candidate's block rejected at DB/access layer. | Sec 3, p. 2; Sec 5 RG4, p. 4 |
| WF-08.1 | Initiate wallet recharge or subscription purchase order with fixed-precision amount and currency code. | ACT-03 | FEA-21 | If subscription purchase -> verify non-overlapping subscription period for licence (BR-16); create pending payment order and hand off to Payment gateway (ACT-11). | Non-positive amount or missing currency code fails RG3 check constraint; overlapping subscription period fails DB exclusion constraint (RG10). | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3/RG10, p. 4 |
| WF-08.2 | Process payment at external Payment gateway and return transaction reference and payment status. | ACT-11 | FEA-21 | If payment succeeded -> update payment order status, generate invoice, and append credit entry to wallet ledger; if failed -> mark payment order failed without crediting wallet. | Payment gateway outage, webhook retry, and idempotency key rules NOT STATED (GAP-12); no card/bank data stored in Talentra. | Sec 4, p. 3; Sec 5 RG10, p. 4; Sec 6, p. 5 |
| WF-08.3 | Execute credit consumption for job posting, profile download, or bulk outreach via append-only wallet ledger. | ACT-07 | FEA-22 | If available wallet balance >= required credits -> append debit ledger entry and complete action; if insufficient -> reject action and return insufficient-balance status. | Concurrent debits risking negative balance require transactional locking (exact balance check/lock mechanism NOT STATED, GAP-22); UPDATE/DELETE on ledger rejected (RG10). | Sec 2, p. 2; Sec 5 RG10, p. 4; Phase 3 B47, p. 9 |
| WF-08.4 | Process refund or ledger correction when a billing dispute or cancellation occurs. | ACT-03 | FEA-23 | If approved -> initiate refund via ACT-11 and append a new compensating ledger entry referencing the original entry; never update original ledger row. | Direct update/delete of original payment or wallet ledger row blocked by DB permissions (BR-15). | Sec 4, p. 3; Sec 5 RG10, p. 4 |
| WF-09.1 | Configure notification preferences, job alert criteria, preferred UI language, and privacy settings. | ACT-05 | FEA-24 | If language supported -> save language key; else -> fall back to default UI language (RG7). | Invalid channel or language FK fails lookup constraint (RG3). | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG7, p. 4 |
| WF-09.2 | Detect notification trigger (new matching job, pipeline status change, consultant request decision, outreach, or ticket update) and resolve user preferences and translated UI strings. | ACT-20 | FEA-24 | If user opted in for event and channel -> queue notification delivery with translated template; if opted out -> suppress delivery. | Missing translation key falls back to default language; raw UI keys never displayed (RG3/RG7). | Sec 2, p. 2; Sec 5 RG3/RG7, p. 4 |
| WF-09.3 | Dispatch notification to external Messaging and notification providers (email, SMS, messaging app) and persist delivery status on high-volume write path. | ACT-16 | FEA-24 | If provider accepts/delivers -> log delivered status; if delivery fails -> record failure status. | Provider outage fallback, retry schedule, and message body audit retention duration NOT STATED (GAP-17); high-volume partition strategy required (B57/B73). | Sec 6, p. 5; Phase 4 B57, p. 10; Phase 5 B73, p. 11 |
| WF-10.1 | Browse published FAQs in the user's preferred language. | ACT-04 | FEA-25 | If FAQ resolves issue -> end workflow; if unresolved and user authenticated -> proceed to create support ticket. | Missing translation falls back to default language (RG7). | Sec 2, p. 2; Sec 5 RG7, p. 4 |
| WF-10.2 | Submit support ticket linked to authenticated user account. | ACT-05 | FEA-25 | If required fields valid -> persist ticket in open state and notify Admin; else -> reject submission. | Unauthenticated ticket creation policy and ticket SLA/escalation rules NOT STATED (GAP-24). | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 |
| WF-10.3 | Triage, respond to, and resolve/close support ticket and notify requester (invokes WF-09). | ACT-02 | FEA-25 | If resolved -> set ticket status to closed/resolved and audit; if awaiting user input -> set pending state. | Non-Admin attempting to close another user's ticket rejected by RBAC. | Sec 2, p. 2; Sec 3, p. 2 |
| WF-11.1 | Create and maintain separate Gig Worker profile with availability windows, service offerings, charge rates (decimal + currency), and gig projects. | ACT-10 | FEA-26 | If availability window valid (`end >= start`) and rate > 0 -> save gig worker profile; else -> reject. | Overlapping availability or invalid currency code fails RG3 check/FK constraint. | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4 |
| WF-11.2 | Post short-duration gig request with start/end window and defined fixed or rate-based price (with currency code). | ACT-06 | FEA-27 | If `end_window >= start_window` and price > 0 -> publish gig request; else -> reject. | Invalid date range or missing currency code fails RG2/RG3 check constraints. | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG2/RG3, p. 4 |
| WF-11.3 | Submit one-way gig application from Gig Worker to published gig request (bids do not flow from requester to worker). | ACT-10 | FEA-27 | If Gig Worker is blacklisted by requester -> reject/filter per blacklist rule; if not blacklisted -> create gig application in stage `applied`. | Reverse bid attempt by requester rejected (BR-08); applying to closed gig request fails constraint. | Sec 2, p. 2; Sec 4, p. 3 |
| WF-11.4 | Review gig application and accept or reject; on acceptance, enforce non-overlapping gig assignment windows for the Gig Worker at the database level. | ACT-06 | FEA-27 | If accepted and no overlapping gig window exists for Gig Worker -> create assignment in stage `accepted`; if overlap exists -> reject acceptance; if requester declines -> set stage `rejected`. | Overlapping gig window violates DB exclusion/lock constraint (BR-09, Phase 2 B35). | Sec 2, p. 2; Phase 2 B35, p. 8 |
| WF-11.5 | Hand off accepted gig assignment to external Gig fulfilment system and store handoff reference. | ACT-14 | FEA-28 | If external system acknowledges handoff -> store handoff reference and set stage `handed_off`; else -> handle handoff failure. | External Gig fulfilment system outage, retry, and idempotency behaviour NOT STATED (GAP-15); Talentra does not execute fulfilment. | Sec 2, p. 2; Sec 6, p. 5 |
| WF-11.6 | Reconcile gig assignment status and estimated, total, and projected earnings from external Gig fulfilment system. | ACT-14 | FEA-28 | If status is completed -> transition assignment to `completed`, store reconciled earnings with currency and external source reference, and enable rating; else -> update in-progress status. | Reconciled earnings conflict/idempotency rules NOT STATED (GAP-15); floating-point money values prohibited (RG3). | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4; Sec 6, p. 5 |
| WF-11.7 | Rate completed gig and optionally add Gig Worker to requester's favourite list or blacklist. | ACT-06 | FEA-28 | If gig assignment stage is `completed` -> persist rating (stage `rated`) and optional favourite/blacklist update (FEA-29); if not completed -> reject rating. | Rating an uncompleted gig fails check/state constraint; duplicate rating prevention rule NOT STATED (GAP-25). | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 |
| WF-12.1 | Allocate user seat under an active organisation subscription licence with positive `max_users` and `max_devices_per_user` limits, and register user device. | ACT-03 | FEA-30 | If allocated seats < `max_users` -> allocate seat and register device; if seats full -> reject allocation and audit. | Non-positive `max_users` or `max_devices_per_user` fails RG9 check constraint; concurrent seat allocation exceeding `max_users` blocked by DB lock/constraint (RG2). | Sec 4, p. 3; Sec 5 RG2/RG9, p. 4 |
| WF-12.2 | Authenticate user login on registered device and enforce `max_devices_per_user` under concurrent logins using DB constraint or transactional locking. | ACT-05 | FEA-31 | Count non-expired, non-revoked active sessions for user: if active count < `max_devices_per_user` -> insert active session with `device_id`, `start_time`, `last_activity_time` (UTC); if active count >= limit -> reject login and append limit-exceeded attempt to audit trail. | Concurrent logins racing past `max_devices_per_user` prevented by DB transactional lock/constraint (Phase 3 B45); audit trail write mandatory on breach (RG9). | Sec 4, p. 3; Sec 5 RG2/RG9, p. 4; Phase 3 B45, p. 9 |
| WF-12.3 | Expire inactive sessions automatically via scheduled job or revoke an active device/session on user or admin request. | ACT-03 | FEA-31 | If revoked by user/admin -> set session `end_time` and revoked flag, immediately release device slot, and record auditable revocation event; if expired by ACT-20 -> set `end_time` and exclude from active device count. | Session idle timeout duration NOT STATED (GAP-26); revocation without audit record prohibited (RG9). | Sec 5 RG9, p. 4; Phase 3 B36, p. 9 |

### 3.4 Business requirements and rules (F4)

#### Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Consolidate fragmented legacy job, candidate, and application systems into a single unified hiring pipeline view. | NOT STATED (no numeric consolidation KPI or migration completeness percentage stated; GAP-04). | STATED | Sec 1, p. 2 | Stated in Problem Statement without numeric success threshold. |
| BRQ-02 | Support transactional workflows and analytical reporting at full enterprise scale. | 10,000,000 candidate profiles, 1,000,000 job requirements, and 100,000,000 applications (proven via measured extrapolation). | STATED | Sec 1, p. 2; Sec 6, p. 5; Phase 5 B74, p. 11 | Full-scale target validated via extrapolation from laptop baseline. |
| BRQ-03 | Prove query and search performance directly on a realistic seeded laptop-scale dataset. | 1,000,000 candidate profiles, 100,000 job requirements, and 5,000,000 applications benchmarked across ~12 fixed queries (top 10 p50/p95/p99). | STATED | Sec 6, p. 5; Phase 5 B60/B61/B65/B70, p. 11 | Direct laptop measurement basis required for extrapolation. |
| BRQ-04 | Enable gig and project-based work as the primary revenue category integrated with external fulfilment. | NOT STATED (no revenue or gig-volume KPI stated; GAP-04). | STATED | Sec 2, p. 2 | Gig work explicitly named primary revenue category. |
| BRQ-05 | Monetise platform hiring services through subscriptions, seat/device licences, wallet recharges, and credit consumption. | NOT STATED (no monetisation or conversion metric stated; GAP-04). | STATED | Sec 2, p. 2; Sec 4, p. 3 | Covers subscriptions, wallets, postings, downloads, and outreach. |
| BRQ-06 | Enforce role-based and data-level access controls, PII protection, and immutable auditing across every module. | 100% of sensitive actions recorded in append-only audit trail and 0 cross-role access violations in Gate 2 tests. | STATED | Sec 3, p. 2; Sec 5 RG4/RG6, p. 4; Phase 5 B79/B82, p. 11 | Verified in Phase 5 Milestone 22–23. |
| BRQ-07 | Exceed competitor data coverage on candidate and employer profiles in domains that matter to Talentra. | Coverage benchmarked against at least 3 competitors (Naukri, Monster, LinkedIn). | STATED | Sec 4, p. 3 | Competitive coverage benchmark required in Sec 4. |
| BRQ-08 | Improve candidate retention across hiring channels. | NOT STATED (no target retention percentage stated; GAP-04). | STATED | Sec 1, p. 2 | Problem Statement cites low candidate retention on existing channels. |

#### Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | Database or access-layer privilege enforcement | Any user or role attempts to read or modify platform data. | Privilege must be enforced in the database or access layer, never solely in the user interface. | NOT APPLICABLE | STATED | Sec 3, p. 2 | Core security invariant across all workflows. |
| BR-02 | Recruiter own-company requirement scope | A Recruiter views, creates, edits, or acts on a job requirement, questionnaire, or application pipeline. | Recruiter may only see and act on job requirements assigned to their own effective-dated mapped company. | NOT APPLICABLE | STATED | Sec 3, p. 2; Phase 2 B34, p. 8 | Controls WF-02, WF-03, WF-04, WF-05. |
| BR-03 | Consultant openness gate | A Consultant attempts to view, request sourcing for, or source candidates on a job requirement. | Consultant may only work on job requirements explicitly flagged as open to consultants (and approved by employer). | NOT APPLICABLE | STATED | Sec 3, p. 2; Phase 3 B46, p. 9 | Controls WF-06. |
| BR-04 | Candidate blocking invisibility | A Candidate has an active block against an Employer, Recruiter, or Consultant. | The blocked party must not see, view, download, or contact that candidate. | NOT APPLICABLE | CONFLICTING | Sec 3, p. 2; Sec 4, p. 3; Phase 4 B59, p. 10 | Mandatory rule in Sec 3 and Phase 4 B59, but blocking lists are Tier 2 Expected in Sec 4 p. 3 (GAP-05). |
| BR-05 | No proxy candidate registration | A Recruiter attempts to register a candidate account on a candidate's behalf. | Registration is denied; Recruiters may only contact existing candidates. | NOT APPLICABLE | STATED | Sec 3, p. 2 | Controls WF-01.1 and WF-05.4. |
| BR-06 | Mandatory append-only audit trail | Any sensitive action, device limit breach, or device/session revocation occurs. | An immutable audit trail entry is appended; application users cannot update or delete audit records. | NOT APPLICABLE | STATED | Sec 3, p. 2; Sec 5 RG4/RG9, p. 4 | Controls all sensitive workflow transitions. |
| BR-07 | Employer sub-roles out of scope in v1 | Employer organisation access is configured in v1. | Separate internal employer sub-roles (posting, interviewing, pipeline) are excluded in v1 and documented for future extension. | NOT APPLICABLE | STATED | Sec 3, p. 2 | Explicit scope boundary in Sec 3. |
| BR-08 | One-way gig bidding | A gig request is open for applications. | Only Gig Workers apply to gig requests; bids do not flow in both directions; the requester accepts or rejects applications. | NOT APPLICABLE | STATED | Sec 2, p. 2 | Controls WF-11.3 and WF-11.4. |
| BR-09 | Non-overlapping gig assignment windows | A Gig Worker is accepted or assigned to a gig request with a start and end window. | Gig windows cannot overlap for the same Gig Worker; overlapping assignments are rejected by DB constraint/locking. | NOT APPLICABLE | STATED | Phase 2 B35, p. 8; Phase 5 B62, p. 11 | Controls WF-11.4. |
| BR-10 | External gig fulfilment and earnings boundary | A gig application is accepted. | Fulfilment runs in the external Gig fulfilment system; Talentra stores only the handoff reference, reconciled status, and external earnings references (estimated, total, projected). | NOT APPLICABLE | STATED | Sec 2, p. 2; Sec 6, p. 5 | Controls WF-11.5 and WF-11.6. |
| BR-11 | Separate gig worker profile | A user registers to perform gig work. | Gig workers maintain a separate profile from permanent/temporary candidates with availability, service offerings, and charge rates. | NOT APPLICABLE | STATED | Sec 2, p. 2 | Controls WF-11.1. |
| BR-12 | Positive licence user and device limits | A subscription licence is created or updated. | Maximum users per licence and maximum devices per user must be stored as explicit columns with positive integer check constraints. | NOT APPLICABLE | STATED | Sec 5 RG9, p. 4 | Controls WF-12.1. |
| BR-13 | Concurrent active session device limit at login | A licensed user logs in from a device. | Active sessions cannot exceed `max_devices_per_user`, enforced at login via DB constraints or transactional locking; breach attempts are audited. | Expired or revoked sessions are excluded from the active count. | STATED | Sec 5 RG2/RG9, p. 4; Phase 3 B45, p. 9 | Controls WF-12.2. |
| BR-14 | Auditable session and device revocation | A user or administrator revokes a device or active session. | Session is marked ended/revoked, immediately released from the device limit count, and recorded in the audit trail. | NOT APPLICABLE | STATED | Sec 5 RG9, p. 4 | Controls WF-12.3. |
| BR-15 | Append-only financial and access ledgers | A payment, wallet, profile download, or profile view event occurs or requires correction. | Records are append-only; corrections are recorded as new entries referencing the original, never as updates or deletes. | NOT APPLICABLE | STATED | Sec 5 RG10, p. 4; Phase 3 B47, p. 9 | Controls WF-05.2, WF-05.3, WF-08.2–WF-08.4. |
| BR-16 | Non-overlapping subscription periods | A subscription period is created or renewed for a licence. | Subscription periods must not overlap for the same licence, enforced by a DB constraint or exclusion rule. | NOT APPLICABLE | STATED | Sec 5 RG10, p. 4; Phase 3 B47, p. 9 | Controls WF-08.1. |
| BR-17 | Date range and numeric integrity checks | Any entity stores a date range, salary range, or monetary value. | End date must not be earlier than start date; `min_salary <= max_salary`; money uses fixed-precision decimal with companion currency code. | Justified deviation documented in Rule Compliance Table (Sec 5, p. 4). | STATED | Sec 5 RG2/RG3, p. 4 | Controls WF-01, WF-03, WF-08, WF-11. |
| BR-18 | Unique lowercase email and no sentinel missing values | User email or nullable business attributes are stored. | Email (<= 254 chars) is stored lowercase with unique constraint per account; sentinel values (`0`, `"NA"`, `""`) must not represent missing data; unknown vs. not applicable must be distinct. | Justified deviation documented in Rule Compliance Table (Sec 5, p. 4). | STATED | Sec 5 RG3/RG5, p. 4 | Controls WF-01 and all data entry steps. |

### 3.5 Data entities (F5)

#### Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | User account | id, email (lowercase unique), phone_e164, phone_country_code, full_name, role_id, account_status, created_at, updated_at, deleted_at | active -> suspended -> deleted | User entry | Personal | STATED | Sec 4, p. 3; Sec 5 RG3/RG4/RG6, p. 4 | Core identity record across all human actors. |
| ENT-02 | User credential | id, user_id, password_hash, identity_verification_status, identity_verification_token, created_at, updated_at | unverified -> verified -> revoked | User entry | Sensitive | STATED | Sec 4, p. 3; Sec 5 RG6, p. 4; Sec 6, p. 5; Phase 4 B56, p. 10 | Credentials and identity tokens encrypted/hashed; never raw national IDs. |
| ENT-03 | Consent record | id, user_id, consent_type_code, granted_at, withdrawn_at, source_timezone, created_at | granted -> withdrawn | User entry | Personal | STATED | Sec 4, p. 3; Phase 4 B50, p. 10 | Tracks candidate/user consent lifecycle. |
| ENT-04 | Candidate profile | id, user_id, personal_details, contact_details, education, work_experience, skills, languages, profile_projects, completion_score, language_code, deleted_at | draft -> active -> inactive -> deleted | User entry | Personal | STATED | Sec 4, p. 3; Sec 7, p. 6 | Core candidate profile; may also be populated via legacy import (ACT-15). |
| ENT-05 | Resume version | id, candidate_profile_id, template_id, version_number, resume_body, content_language_code, created_at, deleted_at | draft -> active -> archived | User entry | Personal | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG7, p. 4 | Core Workflow 1 vs. Tier 2 Expected (GAP-05). |
| ENT-06 | Self-assessment | id, candidate_profile_id, assessment_code, score, max_score, completed_at | started -> completed | User entry | Personal | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3 | Core Workflow 1 vs. Tier 2 Expected (GAP-05). |
| ENT-07 | Employer and client organisation | id, parent_organisation_id, company_name, location_id, tax_registration_id, tax_country_code, tax_type_code, verification_status, account_status, deleted_at | unverified -> verified -> suspended | User entry | Sensitive | STATED | Sec 4, p. 3; Sec 5 RG3/RG6, p. 4; Sec 6, p. 5 | Classified Sensitive due to tax and registration identifiers (RG6). |
| ENT-08 | Recruiter mapping | id, user_id, organisation_id, effective_start_date, effective_end_date, is_active, created_at, updated_at | active -> ended | User entry | Internal | STATED | Sec 4, p. 3; Sec 7, p. 6; Phase 2 B34, p. 8 | Enforces effective-dated own-company recruiter scope (BR-02). |
| ENT-09 | Job requirement | id, organisation_id, job_category_code, job_role_id, positions_count, min_salary, max_salary, currency_code, publish_state_code, is_consultant_open, content_language_code, deleted_at | draft -> published -> closed | User entry | Public | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3/RG6, p. 4 | Published job listings are Public; internal drafts are Internal. |
| ENT-10 | Job questionnaire | id, job_requirement_id, title, questions_payload, is_active, created_at, updated_at | draft -> active -> archived | User entry | Internal | STATED | Sec 2, p. 2; Sec 7, p. 6 | Attached to job requirements in WF-04. |
| ENT-11 | Job application | id, job_requirement_id, candidate_profile_id, resume_version_id, questionnaire_responses, pipeline_stage_code, applied_at, updated_at | applied -> shortlisted -> interviewed -> offered -> joined | rejected | User entry | Personal | STATED | Sec 4, p. 3; Sec 7, p. 6 | High-volume partitioned table (100M full scale; Phase 5 B73). |
| ENT-12 | Sourcing request | id, job_requirement_id, consultant_user_id, decision_status_code, decided_by_user_id, decided_at, created_at | requested -> accepted | declined | User entry | Internal | STATED | Sec 4, p. 3; Phase 3 B37/B46, p. 9 | Governed by consultant openness gate (BR-03). |
| ENT-13 | Bulk outreach batch and recipient | id, organisation_id, initiator_user_id, job_requirement_id, recipient_candidate_id, delivery_status_code, credit_deduction, sent_at | queued -> sent -> delivered | failed | User entry | Personal | STATED | Sec 2, p. 2; Sec 6, p. 5; Phase 3 B37, p. 9 | Excludes blocked candidates; stores delivery status only. |
| ENT-14 | Blocking list entry | id, blocker_user_id, blocked_party_type_code, blocked_party_id, is_active, created_at, deleted_at | active -> removed | User entry | Personal | CONFLICTING | Sec 2, p. 2; Sec 3, p. 2; Sec 4, p. 3; Phase 4 B59, p. 10 | Mandatory Sec 3 rule vs. Tier 2 Expected in Sec 4 (GAP-05). |
| ENT-15 | Subscription plan and period | id, organisation_id, licence_id, plan_id, period_start_date, period_end_date, entitlements, status_code | active -> renewed | cancelled | expired | User entry | Internal | STATED | Sec 4, p. 3; Sec 5 RG10, p. 4; Phase 3 B47, p. 9 | Non-overlapping periods per licence enforced by DB constraint (BR-16). |
| ENT-16 | Wallet and ledger entry | id, organisation_id, wallet_id, entry_type_code, amount, currency_code, reference_entry_id, reason_code, created_at | posted | Calculated | Sensitive | STATED | Sec 4, p. 3; Sec 5 RG3/RG6/RG10, p. 4 | Strictly append-only; corrections reference original entry (BR-15). |
| ENT-17 | Payment order, invoice and refund | id, organisation_id, subscription_id, wallet_id, gateway_transaction_ref, amount, currency_code, payment_status_code, invoice_number, refund_ref_id, created_at | pending -> succeeded | failed -> refunded | External system | Sensitive | STATED | Sec 4, p. 3; Sec 5 RG6/RG10, p. 4; Sec 6, p. 5 | Stores gateway references/status only; no card or bank data. |
| ENT-18 | Profile download and view history | id, actor_user_id, organisation_id, candidate_profile_id, event_type_code, credit_deduction, wallet_ledger_entry_id, occurred_at | recorded | Calculated | Personal | STATED | Sec 4, p. 3; Sec 5 RG10, p. 4 | Strictly append-only per RG10. |
| ENT-19 | Notification preference and delivery | id, user_id, channel_code, alert_preferences, language_code, privacy_settings, delivery_status_code, delivered_at | queued -> delivered | failed | External system | Personal | STATED | Sec 4, p. 3; Sec 6, p. 5; Phase 4 B57, p. 10 | High-volume partitioned delivery path (Phase 5 B73). |
| ENT-20 | Support ticket and FAQ | id, user_id, ticket_category_code, subject, status_code, faq_key, language_code, created_at, resolved_at | open -> pending -> resolved -> closed | User entry | Personal | CONFLICTING | Sec 2, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Core Workflow 10 vs. Tier 2 Expected (GAP-05). |
| ENT-21 | Gig worker profile | id, user_id, service_offerings, availability_start, availability_end, charge_rate, currency_code, gig_projects, deleted_at | active -> unavailable -> deleted | User entry | Personal | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4 | Separate from standard Candidate profile (BR-11). |
| ENT-22 | Gig request | id, organisation_id, title, start_window, end_window, pricing_type_code, price_amount, currency_code, status_code, deleted_at | draft -> open -> assigned -> completed | cancelled | User entry | Public | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 5 RG3, p. 4 | Enforces `end_window >= start_window` and positive fixed/rate pricing. |
| ENT-23 | Gig application and assignment | id, gig_request_id, gig_worker_profile_id, status_code, external_handoff_ref, estimated_earnings, total_earnings, projected_earnings, currency_code, requester_rating, is_favourite, is_blacklisted | applied -> accepted | rejected -> handed_off -> completed -> rated | External system | Personal | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5; Phase 2 B35, p. 8 | Non-overlapping assignment windows per worker (BR-09); fulfilment and earnings reconciled from ACT-14. |
| ENT-24 | Licence and seat allocation | id, organisation_id, max_users, max_devices_per_user, allocated_user_id, seat_status_code, created_at | active -> revoked -> expired | User entry | Internal | STATED | Sec 4, p. 3; Sec 5 RG9, p. 4 | Enforces positive integer check constraints on limits (BR-12). |
| ENT-25 | Registered device and active session | id, user_id, licence_id, device_identifier, session_start_time, last_activity_time, session_end_time, session_status_code | active -> expired | revoked | Calculated | Sensitive | STATED | Sec 4, p. 3; Sec 5 RG6/RG9, p. 4; Phase 3 B45, p. 9 | Active sessions counted against `max_devices_per_user` under DB lock (BR-13). |
| ENT-26 | Audit trail and system error log | id, actor_user_id, action_code, target_entity_type, target_entity_id, outcome_code, error_details, occurred_at | recorded | Calculated | Internal | STATED | Sec 3, p. 2; Sec 4, p. 3; Sec 5 RG4/RG9, p. 4 | Strictly append-only; no UPDATE/DELETE by application users (BR-06). |

#### Relationships (F5.3)

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-01 | One to one | ENT-02 | Sec 4, p. 3; Phase 4 B53, p. 10 |
| ENT-01 | One to many | ENT-03 | Sec 4, p. 3; Phase 4 B53, p. 10 |
| ENT-01 | One to one | ENT-04 | Sec 4, p. 3; Sec 7, p. 6 |
| ENT-01 | One to one | ENT-21 | Sec 2, p. 2; Sec 4, p. 3 |
| ENT-04 | One to many | ENT-05 | Sec 4, p. 3; Sec 7, p. 6 |
| ENT-04 | One to many | ENT-06 | Sec 4, p. 3; Sec 7, p. 6 |
| ENT-07 | One to many | ENT-07 | Sec 4, p. 3; Phase 2 B28, p. 8 |
| ENT-07 | One to many | ENT-08 | Sec 4, p. 3; Phase 2 B28/B34, p. 8 |
| ENT-01 | One to many | ENT-08 | Sec 4, p. 3; Phase 2 B28/B34, p. 8 |
| ENT-07 | One to many | ENT-09 | Sec 4, p. 3; Sec 7, p. 6 |
| ENT-09 | One to many | ENT-10 | Sec 2, p. 2; Sec 7, p. 6 |
| ENT-09 | One to many | ENT-11 | Sec 4, p. 3; Sec 7, p. 6 |
| ENT-04 | One to many | ENT-11 | Sec 4, p. 3; Sec 7, p. 6 |
| ENT-09 | One to many | ENT-12 | Sec 4, p. 3; Phase 3 B40, p. 9 |
| ENT-01 | One to many | ENT-12 | Phase 3 B40, p. 9 |
| ENT-07 | One to many | ENT-13 | Phase 3 B37/B40, p. 9 |
| ENT-04 | One to many | ENT-13 | Phase 3 B40, p. 9 |
| ENT-01 | One to many | ENT-14 | Sec 3, p. 2; Phase 4 B53, p. 10 |
| ENT-07 | One to many | ENT-15 | Sec 4, p. 3; Phase 3 B41, p. 9 |
| ENT-24 | One to many | ENT-15 | Phase 3 B41, p. 9 |
| ENT-07 | One to many | ENT-16 | Sec 4, p. 3; Phase 3 B41, p. 9 |
| ENT-15 | One to many | ENT-17 | Phase 3 B41, p. 9 |
| ENT-16 | One to many | ENT-17 | Sec 4, p. 3; Phase 3 B41, p. 9 |
| ENT-04 | One to many | ENT-18 | Sec 4, p. 3; Sec 5 RG10, p. 4 |
| ENT-16 | One to one | ENT-18 | Sec 4, p. 3; Sec 5 RG10, p. 4 |
| ENT-01 | One to many | ENT-19 | Sec 4, p. 3; Phase 4 B51, p. 10 |
| ENT-01 | One to many | ENT-20 | Sec 2, p. 2; Sec 4, p. 3 |
| ENT-07 | One to many | ENT-22 | Sec 2, p. 2; Sec 4, p. 3 |
| ENT-22 | One to many | ENT-23 | Sec 2, p. 2; Phase 2 B29, p. 8 |
| ENT-21 | One to many | ENT-23 | Sec 2, p. 2; Phase 2 B29, p. 8 |
| ENT-07 | One to many | ENT-24 | Sec 4, p. 3; Phase 3 B39, p. 9 |
| ENT-24 | Many to many | ENT-01 | Sec 4, p. 3; Phase 3 B39, p. 9 |
| ENT-01 | One to many | ENT-25 | Sec 4, p. 3; Phase 3 B39, p. 9 |
| ENT-01 | One to many | ENT-26 | Sec 3, p. 2; Phase 4 B53, p. 10 |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | 10,000,000 candidate profiles at full scale (1,000,000 candidate profiles at laptop seed); non-candidate user counts NOT STATED. | Whole system | STATED | Sec 1, p. 2; Sec 6, p. 5 | Non-candidate user totals (employers, recruiters, consultants, gig workers) logged in GAP-09. |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | Sec 6, p. 5 | Peak concurrent user count not stated in docket (GAP-09); not counted. |
| NFR-SCA-03 | N1.3 Data volume | Full scale: 10,000,000 candidate profiles, 1,000,000 job requirements, 100,000,000 applications. Laptop seed: 1,000,000 candidate profiles, 100,000 job requirements, 5,000,000 applications. | Whole system | STATED | Sec 6, p. 5; Phase 5 B60/B61/B74, p. 11 | High-volume tables (applications, notification deliveries) require partitioning (B73). |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | Sec 6, p. 5 | Annual data/user growth percentage not stated in docket (GAP-09); not counted. |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | Phase 5 B70, p. 11 | B70 references p50/p95/p99 measurement method in Section 10, but Section 10 is missing from the docket (GAP-08); not counted. |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | Sec 6, p. 5 | Monthly uptime SLA percentage not stated in docket (GAP-08); not counted. |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | Sec 5 RG6, p. 4 | Docket requires PII/tax/national-ID protection and consent/retention controls but names no specific law or standard (GAP-10); not counted. |
| NFR-CMP-02 | N2.2 Obligation | Tag every column as Public, Internal, Personal, or Sensitive; encrypt, tokenise, or mask Sensitive data (national identifiers, tax identifiers, bank/payment references, credentials); never store raw identity numbers in clear text or card/bank data. | Whole system | STATED | Sec 5 RG6, p. 4; Sec 6, p. 5; Phase 5 B75–B77, p. 11 | Mandatory data classification and protection baseline. |
| NFR-CMP-03 | N2.3 Consent | Store user consent records linked to user accounts; specific consent purposes and withdrawal workflow NOT STATED. | MOD-04 | STATED | Sec 4, p. 3; Phase 4 B50/B53, p. 10 | Consent withdrawal rules logged in GAP-10. |
| NFR-CMP-04 | N2.4 Data retention | State and implement candidate data retention rules per entity, including deletion on request and on inactivity, via schema or scheduled process; exact retention durations NOT STATED. | MOD-02 | STATED | Sec 5 RG4, p. 4 | Exact retention months/years per entity logged in GAP-10. |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | Sec 5, p. 4 | Data residency country/region not stated in docket (GAP-10); not counted. |
| NFR-CMP-06 | N2.6 Audit evidence | Append-only audit trail of all sensitive actions, device limit breach attempts, and device/session revocations; completed Rule Compliance Table; and Security Design Note. | Whole system | STATED | Sec 3, p. 2; Sec 5 RG4/RG9/Compliance check, p. 4; Phase 5 B81, p. 11 | Required for Gate 2 sign-off and panel defence. |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password | MOD-04 | STATED | Sec 4, p. 3; Phase 5 B78, p. 11 | Password hashing stated in B78; MFA, SSO, and one-time codes not stated. |
| NFR-SEC-02 | N3.2 Access control | Both | Whole system | INFERRED | Sec 3, p. 2; Phase 2 B33, p. 8; Phase 5 B78–B79, p. 11 | Inferred as Both because RBAC (By role) is combined with attribute-based scoping (recruiter own-company mapping, consultant-open flag, candidate blocking lists, and licence device limits). |
| NFR-SEC-03 | N3.3 Encryption | At rest | Whole system | STATED | Sec 5 RG6, p. 4; Phase 5 B75–B77, p. 11 | Encryption, tokenisation, or masking required for stored Sensitive/PII columns; in-transit encryption (TLS) not explicitly stated (GAP-11). |
| NFR-SEC-04 | N3.4 Audit log | Record every sensitive action, every attempt to exceed active session device limits, every device or session revocation, and system errors in append-only tables. | Whole system | STATED | Sec 3, p. 2; Sec 4, p. 3; Sec 5 RG4/RG9, p. 4 | Application users cannot update or delete audit entries. |
| NFR-SEC-05 | N3.5 Threat protection | Produce a schema threat model covering RBAC, audit trail, password hashing, and session controls, and execute role-boundary access tests across every module. | Whole system | STATED | Phase 5 B78–B79, p. 11 | Penetration testing or WAF/DDoS controls not stated (GAP-11). |
| NFR-SEC-06 | N3.6 Backup and recovery | NOT STATED | Whole system | NOT STATED | Phase 5 B80, p. 11 | B80 requires backup/restore testing against RTO in missing Section 10, and RPO is not stated (GAP-08); not counted. |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | NOT STATED | Whole system | NOT STATED | Sec 1, p. 2; Sec 5 RG9, p. 4 | UI is out of scope; specific Web/Mobile/Tablet targets not stated (GAP-18); not counted. |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | Sec 1, p. 2 | WCAG level not stated as UI is out of scope (GAP-18); not counted. |
| NFR-UX-03 | N4.3 Languages | End-to-end UTF-8 text storage, keyed UI translation tables with defined default-language fallback, and language-tagged user-entered content; specific language list NOT STATED. | Whole system | STATED | Sec 1, p. 2; Sec 5 RG3/RG7, p. 4 | Exact list of supported UI languages logged in GAP-18. |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | Sec 1, p. 2 | Task click/second targets not stated as UI is out of scope (GAP-18); not counted. |
| NFR-UX-05 | N4.5 Notifications | Event-driven notifications and job alerts delivered via email, SMS, and messaging app providers according to user notification, alert, language, and privacy preferences. | MOD-10 | STATED | Sec 2, p. 2; Sec 4, p. 3; Sec 6, p. 5 | Covers WF-09 and outreach delivery tracking. |
| NFR-UX-06 | N4.6 Error help | NOT STATED | Whole system | NOT STATED | Sec 1, p. 2; Sec 5 RG3, p. 4 | RG3 forbids displaying raw UI keys, but user-facing error help text is not stated (GAP-18); not counted. |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | Sec 3, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Inferred because multiple employer/client organisations share the platform with isolated recruiter scopes, separate wallets, subscriptions, licences, and Account Admins. |
| NFR-MT-02 | N5.2 Tenant | Employer or client organisation account (including its organisation hierarchy). | Whole system | INFERRED | Sec 4, p. 3; Sec 7, p. 6; Phase 2 B28, p. 8 | Inferred from Organisation and account module scope. |
| NFR-MT-03 | N5.3 Data separation | Shared tables | Whole system | INFERRED | Sec 3, p. 2; Sec 5 RG1–RG2, p. 4; Sec 7, p. 6 | Inferred because the docket specifies a single PostgreSQL/MySQL schema with organisation foreign keys and DB/access-layer row scoping. |
| NFR-MT-04 | N5.4 Tenant settings | NOT STATED | MOD-05 | NOT STATED | Sec 4, p. 3 | Configurable per-organisation settings beyond profile/status are not stated (GAP-26); not counted. |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin managing organisation account profile, account status, organisation hierarchy, recruiter mappings, licences, and seats. | MOD-05 | STATED | Sec 3, p. 2; Sec 4, p. 3; Sec 7, p. 6 | Employer internal sub-roles are explicitly out of scope in v1 (BR-07). |
| NFR-MT-06 | N5.6 Tenant limits | Maximum users per subscription licence, maximum devices per user, and plan entitlements / wallet credit balances. | MOD-07 | STATED | Sec 4, p. 3; Sec 5 RG9/RG10, p. 4 | Enforced by positive integer check constraints and transactional locking. |

## 5. Links

### Feature links

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-01, BRQ-07 | BR-17, BR-18 | ENT-09, ENT-19 |
| FEA-02 | BRQ-01, BRQ-06, BRQ-08 | BR-01, BR-05, BR-06, BR-18 | ENT-01, ENT-02, ENT-03, ENT-26 |
| FEA-03 | BRQ-06 | BR-01, BR-06, BR-13 | ENT-01, ENT-02, ENT-25, ENT-26 |
| FEA-04 | BRQ-01, BRQ-07, BRQ-08 | BR-17, BR-18 | ENT-01, ENT-04 |
| FEA-05 | BRQ-07, BRQ-08 | BR-18 | ENT-04, ENT-05 |
| FEA-06 | BRQ-07, BRQ-08 | BR-17 | ENT-04, ENT-06 |
| FEA-07 | BRQ-08 | BR-17 | ENT-04, ENT-05, ENT-26 |
| FEA-08 | BRQ-01, BRQ-02, BRQ-03 | BR-01 | ENT-04, ENT-09 |
| FEA-09 | BRQ-01, BRQ-02, BRQ-03 | BR-01, BR-18 | ENT-04, ENT-05, ENT-09, ENT-10, ENT-11 |
| FEA-10 | BRQ-01, BRQ-02, BRQ-03 | BR-01, BR-02, BR-06 | ENT-09, ENT-11, ENT-26 |
| FEA-11 | BRQ-01, BRQ-07 | BR-17, BR-18 | ENT-07 |
| FEA-12 | BRQ-06, BRQ-07 | BR-06, BR-18 | ENT-07, ENT-26 |
| FEA-13 | BRQ-06 | BR-01, BR-02, BR-07, BR-17 | ENT-01, ENT-07, ENT-08 |
| FEA-14 | BRQ-01, BRQ-02, BRQ-03 | BR-01, BR-02, BR-17 | ENT-07, ENT-08, ENT-09 |
| FEA-15 | BRQ-01 | BR-01, BR-02 | ENT-09, ENT-10 |
| FEA-16 | BRQ-01, BRQ-03, BRQ-06 | BR-01, BR-02, BR-04, BR-15 | ENT-04, ENT-09, ENT-14, ENT-18 |
| FEA-17 | BRQ-05, BRQ-06 | BR-01, BR-02, BR-04, BR-15 | ENT-04, ENT-14, ENT-16, ENT-18 |
| FEA-18 | BRQ-05 | BR-01, BR-02, BR-04, BR-05, BR-15 | ENT-04, ENT-09, ENT-13, ENT-14, ENT-16 |
| FEA-19 | BRQ-01, BRQ-06 | BR-01, BR-03, BR-06 | ENT-01, ENT-09, ENT-12, ENT-26 |
| FEA-20 | BRQ-06, BRQ-08 | BR-01, BR-04, BR-06 | ENT-01, ENT-04, ENT-07, ENT-14, ENT-26 |
| FEA-21 | BRQ-05 | BR-06, BR-15, BR-17 | ENT-07, ENT-16, ENT-17, ENT-26 |
| FEA-22 | BRQ-05, BRQ-06 | BR-15, BR-17 | ENT-07, ENT-16, ENT-18 |
| FEA-23 | BRQ-05 | BR-06, BR-15, BR-16, BR-17 | ENT-07, ENT-15, ENT-17, ENT-24, ENT-26 |
| FEA-24 | BRQ-08 | BR-18 | ENT-01, ENT-19 |
| FEA-25 | BRQ-08 | BR-01 | ENT-01, ENT-20 |
| FEA-26 | BRQ-04, BRQ-07 | BR-11, BR-17 | ENT-01, ENT-21 |
| FEA-27 | BRQ-04 | BR-08, BR-09, BR-17 | ENT-07, ENT-21, ENT-22, ENT-23 |
| FEA-28 | BRQ-04 | BR-10, BR-17 | ENT-22, ENT-23 |
| FEA-29 | BRQ-04 | BR-06 | ENT-07, ENT-21, ENT-23, ENT-26 |
| FEA-30 | BRQ-05, BRQ-06 | BR-01, BR-12, BR-16 | ENT-01, ENT-07, ENT-15, ENT-24, ENT-25 |
| FEA-31 | BRQ-06 | BR-01, BR-06, BR-13, BR-14 | ENT-01, ENT-24, ENT-25, ENT-26 |
| FEA-32 | BRQ-02, BRQ-06 | BR-06, BR-15 | ENT-11, ENT-16, ENT-23, ENT-26 |

### Compliance obligation links

| Obligation | Entities covered |
| --- | --- |
| NFR-CMP-02 | ENT-01, ENT-02, ENT-04, ENT-07, ENT-16, ENT-17, ENT-21, ENT-25 |
| NFR-CMP-03 | ENT-01, ENT-03, ENT-04 |
| NFR-CMP-04 | ENT-01, ENT-03, ENT-04, ENT-05, ENT-06, ENT-11, ENT-19, ENT-21 |
| NFR-CMP-06 | ENT-14, ENT-16, ENT-17, ENT-18, ENT-25, ENT-26 |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | CONFLICTING: Administration ownership of credentials, identity sessions, audit trail, consent records, and blocking lists (Member A Phase 2 vs. Team Phase 4 shared items). | MOD-04 | Should credentials, consent records, identity sessions, audit trail, and blocking lists be delivered in Phase 2 by Member A or Phase 4 by the whole Team? | Northbridge Workforce Systems | NOT STATED |
| GAP-02 | CONFLICTING: Gig marketplace scheduled in Phase 3 (Sec 7 p. 6) vs. Phase 2 (Sec 7 p. 8), and shared vs. separate job/application schema left open. | MOD-06 | Confirm whether Gig marketplace is a Phase 2 or Phase 3 deliverable and approve the architectural decision on shared vs. separate job/application tables. | Northbridge Workforce Systems | NOT STATED |
| GAP-03 | CONFLICTING: Notifications/preferences/community and Analytics marts listed as Phase 3 individual modules (Sec 7 p. 6) vs. Phase 4 Team modules (Sec 7 p. 10). | MOD-10, MOD-11 | Confirm whether MOD-10 and MOD-11 are Phase 3 individual modules or Phase 4 whole-team modules. | Northbridge Workforce Systems | NOT STATED |
| GAP-04 | NOT STATED: Section 8 (Analytics KPIs) is referenced on pages 6 and 10 but missing from the docket, and BRQ-01/04/05/08 lack numeric success measures. | MOD-11, BRQ-01, BRQ-04, BRQ-05, BRQ-08 | Provide the missing Section 8 KPI definitions and numeric business targets for consolidation, gig revenue, monetisation, and candidate retention. | Northbridge Workforce Systems | NOT STATED |
| GAP-05 | CONFLICTING: Resumes, self-assessments, blocking lists, and support tickets/FAQs are listed as Core Workflows (Sec 2 p. 2, and blocking is a mandatory Sec 3 rule) yet classified as Tier 2 Expected (omissible with justification) in Sec 4 p. 3. | FEA-05, FEA-06, FEA-20, FEA-25, WF-01, WF-07, WF-10, BR-04, ENT-05, ENT-06, ENT-14, ENT-20 | Confirm whether blocking lists, resumes, self-assessments, and support tickets/FAQs are mandatory Tier 1 domains for v1. | Northbridge Workforce Systems | NOT STATED |
| GAP-06 | NOT STATED: Placement Officer (TPO) actor/role is listed in Sec 3 p. 2 without workflow steps or explicit permissions. | ACT-09, ROL-09 | What exact workflow actions and data-access boundaries apply to Placement Officers (TPO) for campus and fresher hiring? | Northbridge Workforce Systems | NOT STATED |
| GAP-07 | NOT STATED: Gig Worker has a separate profile and workflow in Sec 2 p. 2 but is omitted from the Actors list in Sec 3 p. 2. | ACT-10, ROL-10 | Should Gig Worker be formalised as a distinct role in Sec 3, and can a single user hold both Candidate and Gig Worker roles simultaneously? | Northbridge Workforce Systems | NOT STATED |
| GAP-08 | NOT STATED: Section 10 (latency measurement method and RTO) and Section 12 (laptop-scale 10M exclusion details) are referenced in the docket (p. 2, p. 11) but missing; availability SLA and RPO are also unstated. | NFR-SCA-05, NFR-SCA-06, NFR-SEC-06, WF-02.1 | Provide missing Sections 10 and 12 including target p50/p95/p99 response times, availability %, RTO, and RPO. | Northbridge Workforce Systems | NOT STATED |
| GAP-09 | NOT STATED: Peak concurrent users (N1.2), annual growth rate (N1.4), and total non-candidate user counts (employers, recruiters, consultants, gig workers). | NFR-SCA-01, NFR-SCA-02, NFR-SCA-04 | What are the expected peak concurrent users, annual data/user growth percentages, and total employer/recruiter/consultant/gig-worker counts? | Northbridge Workforce Systems | NOT STATED |
| GAP-10 | NOT STATED: Applicable privacy/tax laws or standards (N2.1), data residency region (N2.5), consent withdrawal workflow (N2.3), and exact retention durations per entity (N2.4). | NFR-CMP-01, NFR-CMP-03, NFR-CMP-04, NFR-CMP-05 | Which laws/standards govern Talentra, where must data reside, how is consent withdrawn, and what are the exact retention periods before deletion on inactivity or request? | Northbridge Workforce Systems | NOT STATED |
| GAP-11 | NOT STATED: Encryption in transit (TLS), MFA/SSO sign-in requirements, and external threat/penetration testing requirements. | NFR-SEC-01, NFR-SEC-03, NFR-SEC-05 | Are TLS in transit, MFA/SSO, and formal security/penetration testing required in addition to at-rest PII protection and RBAC? | Northbridge Workforce Systems | NOT STATED |
| GAP-12 | NOT STATED: Payment gateway outage failure behaviour, webhook retry, idempotency key strategy, and audit format (marked participant decision in Sec 6). | WF-08.2, ACT-11 | Confirm the approved failure behaviour, idempotency key contract, and reconciliation SLA when the Payment gateway is unavailable. | Northbridge Workforce Systems | NOT STATED |
| GAP-13 | NOT STATED: Identity verification service outage behaviour, retry, and callback idempotency rules. | WF-01.2, WF-01.3, ACT-12 | Confirm how candidate onboarding proceeds if the Identity verification service is down and how duplicate callbacks are deduplicated. | Northbridge Workforce Systems | NOT STATED |
| GAP-14 | NOT STATED: Company registration and tax verification outage behaviour, retry, and callback idempotency rules. | WF-03.2, WF-03.3, ACT-13 | Confirm whether unverified employers can draft jobs during verification service outages and how duplicate verification callbacks are handled. | Northbridge Workforce Systems | NOT STATED |
| GAP-15 | NOT STATED: Gig fulfilment system handoff failure behaviour, reconciliation frequency, and earnings-update idempotency/conflict rules. | WF-11.5, WF-11.6, ACT-14 | Confirm retry/queue behaviour if gig handoff fails and the exact idempotency/conflict rule for reconciled earnings updates. | Northbridge Workforce Systems | NOT STATED |
| GAP-16 | NOT STATED: Legacy job and candidate systems field-level sync direction, periodic sync schedule, and conflict resolution rules. | ACT-15 | Define field-level source of truth, sync direction, and conflict resolution rules for periodic sync with legacy systems. | Northbridge Workforce Systems | NOT STATED |
| GAP-17 | NOT STATED: Messaging and notification provider outage fallback, retry schedule, idempotency, and audit retention period for message bodies. | WF-02.4, WF-05.4, WF-05.5, WF-09.3, ACT-16 | Define failure retry behaviour, duplicate suppression, and exact retention duration for outbound message bodies required for audit. | Northbridge Workforce Systems | NOT STATED |
| GAP-18 | NOT STATED: Supported UI languages list (N4.3), target device types (N4.1), accessibility level (N4.2), ease-of-use targets (N4.4), and error-help messaging standards (N4.6). | NFR-UX-01, NFR-UX-02, NFR-UX-03, NFR-UX-04, NFR-UX-06 | Which specific UI languages must be seeded in translation tables, and what UX/accessibility standards apply once UI work begins? | Northbridge Workforce Systems | NOT STATED |
| GAP-19 | NOT STATED: Resume file/body size limits and self-assessment retake, expiry, or proctoring rules. | WF-01.6, WF-01.7 | What are the maximum size limits for resume bodies/versions and the business rules for retaking or expiring self-assessments? | Northbridge Workforce Systems | NOT STATED |
| GAP-20 | NOT STATED: Duplicate job application prevention rules and valid application pipeline stage-transition matrix (e.g., whether stages can be skipped or reversed). | WF-02.2, WF-02.3 | Can a candidate reapply to the same job requirement after rejection, and which stage transitions are permitted or prohibited? | Northbridge Workforce Systems | NOT STATED |
| GAP-21 | NOT STATED: Questionnaire edit/versioning behaviour when candidate applications already exist for a job requirement. | WF-04.2 | Should editing an attached questionnaire after applications exist be blocked or versioned to preserve historical responses? | Northbridge Workforce Systems | NOT STATED |
| GAP-22 | NOT STATED: Concurrency locking mechanism for wallet credit deductions and duplicate profile download re-charge policy. | WF-05.3, WF-08.3 | What transactional locking prevents negative wallet balances under concurrent downloads/outreach, and does re-downloading the same profile within a window deduct credits again? | Northbridge Workforce Systems | NOT STATED |
| GAP-23 | NOT STATED: Duplicate consultant sourcing request rules and behaviour when an employer revokes `consultant_open` after accepting a consultant. | WF-06.2, WF-06.4 | Can a declined consultant re-request sourcing for the same job, and does disabling `consultant_open` revoke already-accepted consultants? | Northbridge Workforce Systems | NOT STATED |
| GAP-24 | NOT STATED: Support ticket access for Guests, ticket priority/SLA rules, and escalation paths. | WF-10.2 | Can unauthenticated Guests submit support tickets, and what ticket statuses and resolution SLAs apply? | Northbridge Workforce Systems | NOT STATED |
| GAP-25 | NOT STATED: Gig rating scale, duplicate rating prevention, and whether gig workers can also rate requesters. | WF-11.7 | What numeric rating scale applies to completed gigs, is rating limited to one per completed assignment, and can gig workers rate requesters? | Northbridge Workforce Systems | NOT STATED |
| GAP-26 | NOT STATED: Session idle timeout duration for automatic expiration (WF-12.3), tenant-configurable settings (N5.4), and source document version/date (Sec 1). | WF-12.3, NFR-MT-04, Sec 1 | What idle timeout expires inactive sessions, what tenant-level settings can Account Admins configure, and what is the official version/date of the Hackathon Docket? | Northbridge Workforce Systems | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| Cover page, p. 1 | Hackathon duration (2 days), team size (3 to 5), and confidentiality notice. | Not a product or workflow requirement. |
| Sec 1 Scope (Out of scope), p. 2 | Exclusion of UI development, live external service integration, loading 10M profiles on a laptop, and ETL/data migration. | Not a functional requirement; noted as scope context only. |
| Sec 6 Environment and Sizing (Hardware), p. 5 | Recommended participant laptop hardware (16–32 GB RAM, 8 CPU cores, 512 GB SSD, Docker, scripting language) and synthetic data generator deliverable. | Belongs to implementation and performance testing steps, not business workflow requirements. |
| Sec 7 Milestones 1–23 Backlog tables, pp. 7–11 | Granular hackathon task assignments (B1–B82) and milestone delivery sequencing. | Project execution schedule; only domain/rule constraints embedded in B33–B35, B45–B47, B57–B59, B70–B81 were extracted. |
| Closing page, p. 12 | Participant encouragement and closing message ("Good luck..."). | Not a requirement. |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| E.164 | International standard phone number format including country code, paired with a separate country field. |
| ETL | Extract, Transform, and Load process for legacy data migration (issued as a separate requirement). |
| FAQ | Frequently Asked Questions knowledge base published for platform users. |
| KPI | Key Performance Indicator reported by the Analytics layer and reporting marts. |
| OSG | Output Schema Graph, the structured 9-section template used to capture validated requirements and workflows. |
| PII | Personally Identifiable Information requiring access control, audit, and encryption, tokenisation, or masking. |
| RBAC | Role-Based Access Control enforcing permissions by named role at the database or access layer. |
| RPO | Recovery Point Objective, maximum hours of data that may be lost during a failure. |
| RTO | Recovery Time Objective, maximum hours the system may be down during backup and restore. |
| SCD | Slowly Changing Dimension used in the Analytics layer star schema (Phase 4 B58). |
| SLA | Service Level Agreement defining measurable latency, availability, or support targets. |
| TPO | Training and Placement Officer, campus and fresher hiring actor. |
| UTC | Coordinated Universal Time, the mandatory storage time zone for all timestamps. |
| UTF-8 | Universal character encoding required end to end for multilingual data support. |
| UUID | Universally Unique Identifier, an optional surrogate primary key type alongside 64-bit integer. |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-31 | First version | 207 items added (12 modules, 6 sub-modules, 32 features, 36 functional requirements, 9 stakeholders, 20 actors, 10 roles, 12 workflows, 8 business requirements, 18 business rules, 26 data entities, 18 non-functional requirements) and 26 gaps logged | Phase 1 Step 5 Business Workflow Analysis Trial Run 3 on exact unchanged mentor reference OSG | Gemini Neon, step5_trial_3 |